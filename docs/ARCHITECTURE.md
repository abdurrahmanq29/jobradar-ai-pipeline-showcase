# JobRadar (`v0.3.0`) — System Architecture

This document details the internal architecture of JobRadar `v0.3.0`, a local-first FastAPI + SQLite + React 19 platform engineered to run on a single host at `€0.00/mo`.

---

## 1. Layer Architecture & Strict Code Ceilings

The backend (`Python 3.12+`, `FastAPI`, `Pydantic v2`, `httpx[http2]`, `fastembed`) is structured as feature vertical slices (`backend/app/features/`) over shared infrastructure (`backend/app/infra/`) and cross-cutting core primitives (`backend/app/core/`):

| Layer | Modules | Responsibilities |
| :--- | :--- | :--- |
| **Core** | `config`, `circuit_breaker`, `rate_limiter`, `pagination`, `security`, `errors`, `logging` | Settings validation, per-host token-bucket throttling, circuit breaking, structured `scan_run_id` logging. |
| **Infra** | `db/` (`WAL` + migrations `001`–`004`), `geo/` (`10,815` DE PLZ centroids), `http/`, `llm/` (6-provider pool), `notifications/` (SSE) | Single-writer SQLite transactions, offline Haversine commute math, resilient HTTP/2 client, multi-provider LLM router & quota governor. |
| **Features** | `sources/`, `scanner/`, `jobs/` (3-tier scorer + ONNX embedder), `profile/`, `studio/`, `applications/`, `translate/`, `system/` | 13 connectors, 6-stage orchestrator, bilingual requirement parser, 0–100 rubric scorer, claim-audited Studio, Kanban tracker, 3-tier translator, LLM health endpoint. |
| **Frontend** | `React 19`, `TypeScript 5.7` (`strict`), `Vite 6`, `Tailwind CSS v4`, `TanStack Query v5` | Radar feed with `AUTO -> EN` & `ScoringMethodBadge`, Slide-Over Job Studio, Kanban Tracker, and `LlmHealthPanel`. |

Hard file-size caps (`.py`/`.ts <= 300` lines, `.tsx <= 200` lines, tests `<= 400` lines) are enforced via `scripts/check_file_limits.py` alongside `mypy --strict` across `124` Python files.

---

## 2. 6-Stage Scan Pipeline & 3-Tier Scoring Engine

Scheduled every 3 hours via `APScheduler` (or triggered via CLI/UI) under `SingleFlightScanLock`, `ScanOrchestrator` processes all `13` connector types (`20` configured sources):

```mermaid
flowchart TD
    S0["Trigger (3h Scheduler / Manual UI / CLI)"] --> LOCK["SingleFlightScanLock"]
    LOCK --> S1["Stage 1: Fetch (Per-Host Rate Limit + Circuit Breaker)"]
    S1 --> S2["Stage 2: Normalize (Geo PLZ, CEFR Tier, MiLoV5 Wage/Hours, Work Mode)"]
    S2 --> S3["Stage 3: Deduplicate (Canonical URL + Fuzzy Company/Title Hash)"]
    S3 --> S4["Stage 4: Section-Aware Requirement Parser (DE/EN Tasks, Must/Nice)"]
    S4 --> S5["Stage 5: 3-Tier Scorer (Pass-1B -> HYBRID_LLM -> SEMANTIC_CPU -> DETERMINISTIC)"]
    S5 --> S6["Stage 6: Expiry Check, 3-Tier Translation Cache & SSE Notify"]
    S6 --> DB[("SQLite WAL + FTS5<br/>1,041 Jobs / 605 Scored")]

    classDef trigger fill:#1e3a5f,stroke:#60a5fa,color:#f8fafc,stroke-width:2px
    classDef guard fill:#5c340a,stroke:#fbbf24,color:#f8fafc,stroke-width:2px
    classDef core fill:#14453d,stroke:#34d399,color:#f8fafc,stroke-width:2px
    classDef ai fill:#3b1f5e,stroke:#c084fc,color:#f8fafc,stroke-width:2px
    classDef store fill:#1e293b,stroke:#94a3b8,color:#f8fafc,stroke-width:2px

    class S0,S1 trigger
    class LOCK guard
    class S2,S3,S4,S6 core
    class S5 ai
    class DB store
```

### 3-Tier Scoring Cascade (`evaluate_job_three_tier`)
1. **Tier 1 — `HYBRID_LLM` (`28` jobs):** Pass-1B semantic pre-ranking selects the highest-potential roles (`max_llm_jobs_per_scan`) for structured rubric extraction via the 6-provider free cloud pool.
2. **Tier 2 — `SEMANTIC_CPU` (`534` jobs, `88.3%`):** Lazy thread-safe ONNX `fastembed` (`sentence-transformers/paraphrase-multilingual-MiniLM-L12-v2`) computes cross-lingual DE/EN cosine similarity between parsed job requirements and indexed CV evidence on CPU with zero API spend.
3. **Tier 3 — `DETERMINISTIC_ONLY` (`43` jobs, `7.1%`):** Offline skill taxonomy + hard-rule fallback when embeddings or cloud keys are unavailable, plus a `45/100` cap on thin/bot-protected listings (`< 40` chars).

---

## 3. 6-Provider Free Cloud LLM Failover & Privacy Boundary

```mermaid
sequenceDiagram
    participant Caller as Scorer / Studio / Translator
    participant Redact as PII Redactor & Prompt Sandbox
    participant Client as StructuredLLMClient
    participant Gov as AdaptiveQuotaGovernor
    participant Pool as OpenRouter -> Groq -> Mistral -> Cerebras -> GitHub -> Gemini -> Ollama

    rect rgba(245, 158, 11, 0.12)
        Note over Caller,Client: Phase 1 — Recursive PII Redaction & Prompt Sandboxing
        Caller->>Redact: Profile dict + Raw job posting
        Redact->>Client: Scrubbed profile + untrusted_job_posting envelope
    end

    rect rgba(59, 130, 246, 0.12)
        Note over Client,Pool: Phase 2 — Quota Governance & 6-Provider Failover
        Client->>Gov: can_use_provider(provider, is_interactive)
        alt Configured, under RPD cap & not in 300s cooldown
            Gov-->>Client: Allowed
            Client->>Pool: POST (json_object + fence strip / Gemini JSON)
            Pool-->>Client: Structured JSON (or 401/402/404/429)
            Client->>Gov: Log ai_usage_ledger or record 300s cooldown
            Client-->>Caller: Validated Pydantic model
        else Exhausted / Cooldown / PRIVACY_LOCAL_ONLY
            Gov-->>Client: Cascade to next provider -> Ollama -> SEMANTIC_CPU
        end
    end
```

- **PII Redaction & Egress Guard:** Recursively strips identity/contact fields before any cloud call, wraps untrusted postings in `<untrusted_job_posting>` tags, and blocks all non-loopback URLs when `PRIVACY_LOCAL_ONLY` is active.
- **Health Telemetry (`GET /api/v1/system/llm-health`):** Exposes `ai_mode`, `semantic_model_name`, and per-provider configured status, daily RPD usage, cooldown state, and last HTTP error directly to `LlmHealthPanel` in the UI.

---

## 4. Calibrated 6-Dimension Rubric & SQLite Schema

- **Deterministic Score Math (`rubric_calculator.py`):** Evaluates **Skills Fit**, **Task Proof**, **Language Fit** (strict CEFR guard), **Academic Fit**, **Location & Commute** (`10,815` offline DE PLZ centroids + Haversine; unresolved/out-of-radius `ONSITE`/`HYBRID` triggers dealbreaker), and **Hours & Wage** (`<= 20h/wk` *Werkstudentenprivileg*, *MiLoV5* `€13.90/h` in 2026). Every claim requires a valid CV `evidence_id`; any triggered dealbreaker caps `total_score` at `39`.
- **SQLite `WAL` + `FTS5` (Migrations `001`–`004`):** `18` relational tables plus `jobs_fts`, including `ai_usage_ledger`, `translation_cache` (`59` cached translations), immutable `applications.job_snapshot` JSON, and migration `004_semantic_scoring_method.sql` enabling `SEMANTIC_CPU`.
- **Zero-Fabrication Studio:** Every generated EN/DE DIN-5008 cover letter and CV tailoring diff passes Check 3A (`DeterministicClaimAuditor`) and Check 3B (`auditor_entailment.py`) before receiving `VERIFIED` status.
