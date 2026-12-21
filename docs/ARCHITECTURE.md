# JobRadar — System Architecture

This document details the internal architecture of JobRadar (`v0.2.0`), a local-first FastAPI + SQLite + React platform designed to run on a single host with zero recurring infrastructure cost.

---

## 1. Repository & Layer Design

The backend (`Python 3.12+`, `FastAPI`, `Pydantic v2`, `httpx[http2]`) is organized into feature vertical slices (`backend/app/features/`) backed by shared infrastructure (`backend/app/infra/`) and cross-cutting primitives (`backend/app/core/`):

| Layer | Modules | Responsibilities |
| :--- | :--- | :--- |
| **Core** | `config`, `circuit_breaker`, `rate_limiter`, `pagination`, `security`, `errors`, `logging` | Settings validation, per-host token-bucket throttling, circuit breaking, structured logging with `scan_run_id` correlation. |
| **Infra** | `db/` (WAL + migrator + atomic backup), `geo/` (10,815 DE PLZ centroids + Haversine + corridor estimator), `http/`, `llm/`, `notifications/` (SSE bus + desktop) | Single-writer SQLite transactions, offline geospatial distance/commute calculations, resilient HTTP/2 client, structured LLM routing. |
| **Features** | `sources/`, `scanner/`, `jobs/`, `profile/`, `studio/`, `applications/`, `translate/`, `system/` | 13 connectors, 6-stage scan orchestrator, 0–100 rubric scorer, bilingual CV parser, claim-audited Studio, Kanban tracker, 3-tier translator. |
| **Frontend** | `React 19`, `TypeScript 5.7` (`strict`), `Vite 6`, `Tailwind CSS v4`, `TanStack Query v5` | Radar feed with inline `AUTO -> EN`, Slide-Over Job Studio, Kanban/Table Tracker with immutable snapshots, Sources & Profile views. |

Hard file-size ceilings (`.py`/`.ts <= 300` lines, `.tsx <= 200` lines, tests `<= 400` lines) are enforced in CI/lint via `scripts/check_file_limits.py`.

---

## 2. Connector Registry & 6-Stage Scan Pipeline

`ConnectorRegistry.build_default()` maps all **13 schema-validated `connector_type` values** to concrete `JobConnector` implementations:

- **Public APIs:** `BUNDESAGENTUR_API` (`GET /pc/v6/jobs` + `GET /pc/v4/jobdetails/{base64(ref)}`), `WORKINGSTUDENTJOBS_API`.
- **Employer ATS Feeds:** `SMARTRECRUITERS_JSON`, `WORKDAY_CXS_JSON`, `SAP_SF_RSS`, `PERSONIO_XML`, `GREENHOUSE_JSON`, `LEVER_JSON`, `SITEMAP_JSONLD`.
- **University, Passive & Manual:** `STELLENWERK_SSR`, `IMAP_ALERT_INBOX` (stdlib `imaplib`), `LINKEDIN_GUEST`, `MANUAL_URL` (1-click URL or raw-text paste).

Scheduled every 3 hours via `APScheduler` (or triggered on demand via API/CLI), `ScanOrchestrator` runs under `SingleFlightScanLock` to prevent overlapping writes:

```mermaid
flowchart TD
    S0["Trigger (3h Scheduler / Manual UI / CLI)"] --> LOCK["SingleFlightScanLock"]
    LOCK --> S1["Stage 1: Fetch (Per-Host Rate Limit + Circuit Breaker)"]
    S1 --> S2["Stage 2: Normalize (HTML Clean, Geo PLZ, CEFR Tier, Wage/Hours, Job Type)"]
    S2 --> S3["Stage 3: Deduplicate (Canonical URL + Fuzzy Company/Title Hash)"]
    S3 --> S4["Stage 4: Prefilter (Work Mode, Radius, Language Tier)"]
    S4 --> S5["Stage 5: Score (LLM Rubric Extraction or Deterministic Fallback -> Rubric Calculator)"]
    S5 --> S6["Stage 6: Expiry Check & SSE / Desktop Notifications"]
    S6 --> DB[("SQLite WAL + FTS5")]
```

---

## 3. SQLite WAL & FTS5 Data Model

All state lives in a single SQLite file (`PRAGMA journal_mode=WAL`, `PRAGMA foreign_keys=ON`) managed by numbered SQL migrations (`001`–`003`):

- **18 Relational Tables:** `source_configs`, `scan_runs`, `scan_source_results`, `jobs`, `job_listings` (provenance for deduplicated ads), `job_scores`, `applications` (storing immutable `job_snapshot` JSON at apply time), `generated_documents`, `profiles`, `profile_skills`, `profile_experiences`, `profile_educations`, `profile_projects`, `profile_certifications`, `profile_languages`, `matching_preferences`, `ai_usage_ledger`, and `translation_cache`.
- **Full-Text Search:** `jobs_fts` (`FTS5` with `unicode61 remove_diacritics 2`) enables instant German/English diacritic-insensitive search across titles, companies, and descriptions.

---

## 4. Calibrated 6-Dimension 0–100 Rubric Scorer

To prevent LLM score drift, `compute_calibrated_score()` (`rubric_calculator.py`) computes the final `0–100` score deterministically from verified CV evidence (`build_active_evidence_map()`):

| Dimension | Weighting & Verification Logic |
| :--- | :--- |
| **1. Skills Fit** | `exact_demonstrated` (`1.00`, requires `exp_`/`proj_`/`edu_`/`cert_` citation), `exact_listed_only` (`0.80`), `adjacent_transferable` (`0.55`), `missing` (`0.00`). Uncited claims are automatically downgraded to `missing`. 80/20 split between must-have and nice-to-have skills. |
| **2. Task Proof** | `direct_practical_experience` (`1.00`), `strong_project_proof` (`0.88`), `coursework_or_partial_proof` (`0.50`), `no_evidence` (`0.00`), each gated on valid `evidence_id`s. |
| **3. Language Fit** | Compares candidate CEFR levels against detected `language_tier` (`EN_ONLY`, `EN_PRIMARY_DE_OPTIONAL`, `DE_AD_FLEXIBLE`, `DE_FLUENCY_MANDATORY`). |
| **4. Academic Fit** | Verifies student enrollment (*Immatrikulation*), degree level (Master-only guard), and field alignment (`exact`, `comparable_stem`, `unrelated`). |
| **5. Location & Commute** | Offline GeoNames DE PLZ centroids (`10,815` PLZs) + WGS84 Haversine + dual-anchor corridor transit estimator (`min(d_home, d_uni) <= 15.0 km`). Classifies `"Mobiles Arbeiten"` as `HYBRID`, not `REMOTE_DE`. |
| **6. Hours & Wage** | Checks `<= 20h/wk` lecture-period cap (*Werkstudentenprivileg*) and *MiLoV5* statutory minimum wage (`€13.90/h` in 2026; `€14.60/h` from Jan 1, 2027). Unlisted corporate salaries (`SALARY_UNKNOWN`) receive a neutral `0.75` prior. |

Any triggered dealbreaker (e.g., 0 of 3+ must-have skills, out-of-radius onsite, mandatory C1 German unmet, wage below minimum, or `> 20h/wk` floor) caps `total_score` at `39`.

---

## 5. Multi-Provider LLM Client, Quota Governor & Privacy Boundary

```mermaid
sequenceDiagram
    participant Caller as Scorer / Studio / Translator
    participant Redact as PII Redactor & Sandbox
    participant Client as StructuredLLMClient
    participant Gov as AdaptiveQuotaGovernor
    participant Prov as Gemini / Groq / Ollama

    Caller->>Redact: Profile dict + Raw job posting
    Redact->>Client: Scrubbed profile + <untrusted_job_posting>
    Client->>Gov: can_use_provider(provider, is_interactive)
    alt Quota available & not in 429 cooldown
        Gov-->>Client: Allowed
        Client->>Prov: HTTP POST with provider-normalized JSON schema
        Prov-->>Client: Structured JSON response (or 429 Retry-After)
        Client->>Gov: log_usage() to ai_usage_ledger (or record_cooldown)
        Client-->>Caller: Validated Pydantic model
    else Quota exhausted / Cooldown / Local-Only Mode
        Gov-->>Client: Skip provider -> Failover to next tier / Ollama / Deterministic
    end
```

- **PII Redaction (`pii_redactor.py`):** Recursively strips `full_name`, `email`, `phone`, `street_address`, `linkedin_url`, and `matriculation_number` before any cloud request, scrubs inline email/phone patterns from free-text fields, and wraps untrusted job ads in tag-escaped `<untrusted_job_posting>` blocks with prompt-injection phrase filtering.
- **Hard Egress Guard:** In `PRIVACY_LOCAL_ONLY` mode, any non-loopback URL raises `CloudEgressForbiddenError`.
- **Quota Governor (`quota_governor.py`):** Enforces daily RPD caps (`500` Gemini, `1,000` Groq) queried from `ai_usage_ledger`, reserves `20%` of daily capacity exclusively for interactive Studio/user actions, and honors HTTP 429 `Retry-After` cooldowns.

---

## 6. Zero-Fabrication Studio & 3-Tier Auto-Translator

- **Check 3A (`DeterministicClaimAuditor`):** Zero-token post-generation check over `StructuredCoverLetterDraft` and `CVSuggestionOp` diffs. Rejects missing/invalid `evidence_id`s, unverified numbers/metrics (while allowing versioned tokens like `Python 3` or `React 19`), quarantined/unmatched skills, and overclaimed `honest_growth_bridge` sentences lacking explicit disclaimer phrasing.
- **Check 3B (`auditor_entailment.py`):** Job-blind entailment critic verifying each claim solely against the candidate's CV evidence map.
- **3-Tier Auto-Translator (`translate/service.py`):** Checks SQLite `translation_cache` first, then falls through: (1) free zero-key GTX endpoint (chunked `<= 2,400` chars, disabled in local-only/deterministic modes) -> (2) `StructuredLLMClient` -> (3) deterministic offline German job-ad glossary.
