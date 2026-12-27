# JobRadar (`v0.3.0`) — Local-First AI Job Discovery & Zero-Fabrication Studio

> **Project Status:** Personal Build (`v0.3.0`, Dec 2026) — Private source code; public architecture, telemetry, and engineering walkthrough showcase.

JobRadar is a local-first job discovery, 3-tier compatibility scoring, translation, and application-drafting platform built for an engineering student searching for *Werkstudent*, *SHK*, and *WHK* roles across a regional commuter corridor (`<= 15.0 km`, `<= 30 min` transit) and Remote Germany.

It aggregates postings from **13 connector types** (`20` preconfigured sources) into SQLite (`WAL` + `FTS5`), scores roles out of `100` using a **3-tier engine** (`HYBRID_LLM` → local CPU ONNX `SEMANTIC_CPU` → `DETERMINISTIC_ONLY`), routes cloud calls through a **6-provider free LLM failover pool**, auto-translates German postings to English, and drafts zero-fabrication English and German DIN-5008 cover letters.

```mermaid
flowchart LR
    subgraph SRC["1. 13 Connectors (20 Sources)"]
        PUB["Official APIs<br/>Bundesagentur v6/v4<br/>WorkingStudentJobs"]
        ATS["Direct Employer ATS<br/>Workday · SmartRecruiters<br/>Greenhouse · Lever · Personio"]
        MAIL["Passive & Manual<br/>stdlib IMAP Alert Inbox<br/>University SSR + 1-Click URL"]
    end

    subgraph PIPE["2. 6-Stage Pipeline & 3-Tier Scorer"]
        CLEAN["Stages 1-4: Clean & Gate<br/>Geo PLZ (10,815) · Dedup<br/>CEFR + MiLoV5 + DE/EN Parser"]
        SCORE["Stage 5: 0-100 Rubric (605 Scored)<br/>Tier 1: HYBRID_LLM (28)<br/>Tier 2: SEMANTIC_CPU ONNX (534)<br/>Tier 3: DETERMINISTIC_ONLY (43)"]
        TRANS["Stage 6: Expiry, DE->EN Cache<br/>& Live SSE Push"]
    end

    subgraph UI["3. React 19 Zero-Fabrication Studio"]
        FEED["Radar Feed & Kanban<br/>AUTO -> EN Toggle Pills<br/>ScoringMethodBadge + LlmHealthPanel"]
        STUDIO["Zero-Fabrication Studio<br/>EN & DE DIN-5008 Letters<br/>Check 3A Claim Auditor + 3B Critic"]
    end

    subgraph STORE["4. Local Storage & Privacy Guard"]
        DB[("SQLite WAL + FTS5<br/>18 Tables · 1,041 Jobs<br/>59 Cached Translations")]
        PII["PII Redactor & Egress Guard<br/>untrusted_job_posting Sandbox<br/>PRIVACY_LOCAL_ONLY Lock"]
    end

    PUB --> CLEAN
    ATS --> CLEAN
    MAIL --> CLEAN
    CLEAN --> SCORE --> TRANS
    TRANS --> DB
    SCORE <--> PII
    TRANS -->|"SSE"| FEED
    DB --> FEED
    DB --> STUDIO

    classDef src fill:#1e3a5f,stroke:#60a5fa,color:#f8fafc,stroke-width:2px
    classDef pipe fill:#3b1f5e,stroke:#c084fc,color:#f8fafc,stroke-width:2px
    classDef ui fill:#14453d,stroke:#34d399,color:#f8fafc,stroke-width:2px
    classDef guard fill:#5c340a,stroke:#fbbf24,color:#f8fafc,stroke-width:2px
    classDef store fill:#1e293b,stroke:#94a3b8,color:#f8fafc,stroke-width:2px

    class PUB,ATS,MAIL src
    class CLEAN,SCORE,TRANS pipe
    class FEED,STUDIO ui
    class PII guard
    class DB store

    style SRC fill:none,stroke:#60a5fa,stroke-width:2px,stroke-dasharray:5 5
    style PIPE fill:none,stroke:#c084fc,stroke-width:2px,stroke-dasharray:5 5
    style UI fill:none,stroke:#34d399,stroke-width:2px,stroke-dasharray:5 5
    style STORE fill:none,stroke:#fbbf24,stroke-width:2px,stroke-dasharray:5 5
```

---

## Verified `v0.3.0` Snapshot & Metrics

| Metric | Verified Value |
| :--- | :--- |
| **Ingested Corpus** | **`1,041` jobs** across **`26` scan runs** and **`59` cached DE→EN translations** |
| **3-Tier Scoring Breakdown** | **`605` scored jobs**: `534` `SEMANTIC_CPU` (`88.3%`), `43` `DETERMINISTIC_ONLY` (`7.1%`), `28` `HYBRID_LLM` (`4.6%`) |
| **Free Cloud LLM Pool** | **6-provider failover** (`OpenRouter → Groq → Mistral → Cerebras → GitHub Models → Gemini` + local `Ollama`) |
| **Local Semantic Model** | CPU-only ONNX `fastembed` (`paraphrase-multilingual-MiniLM-L12-v2`, zero API cost) |
| **Automated Test Suite** | **`182 / 182` passing tests** (`180/180` `pytest` at `92%` coverage + `2/2` Vitest E2E journeys) |
| **Static Analysis & Limits** | `ruff` 0 errors, `mypy --strict` 0 errors across **`124` files**, `tsc` & `eslint` 0 errors |
| **Operating Cost** | **`€0.00/mo`** (free cloud failover + local ONNX embeddings + deterministic fallback) |

---

## 6-Provider LLM Failover Pool & 3-Tier Scoring

```mermaid
flowchart LR
    GOV["AdaptiveQuotaGovernor<br/>20% Interactive Reserve<br/>300s Cooldown on 401/402/404/429"]

    subgraph CLOUD["6-Provider Free Cloud Failover Cascade (€0.00/mo)"]
        P1["1. OpenRouter<br/>openrouter/free"] --> P2["2. Groq<br/>Llama 3.3"] --> P3["3. Mistral<br/>DE/EN Strong"] --> P4["4. Cerebras<br/>Fast Free Tier"] --> P5["5. GitHub Models<br/>Token-Scoped"] --> P6["6. Gemini<br/>500 RPD Native JSON"]
    end

    subgraph LOCAL["Zero-Egress Local Fallbacks"]
        OLL["7. Local Ollama<br/>127.0.0.1"] --> ONNX["SEMANTIC_CPU (88.3%)<br/>ONNX fastembed MiniLM-L12-v2"] --> DET["DETERMINISTIC_ONLY (7.1%)<br/>Offline Taxonomy + Rubric"]
    end

    GOV --> P1
    P6 -->|"Pool Exhausted / Cooldown"| OLL

    classDef gov fill:#5c340a,stroke:#fbbf24,color:#f8fafc,stroke-width:2px
    classDef cloud fill:#1e3a5f,stroke:#60a5fa,color:#f8fafc,stroke-width:2px
    classDef local fill:#14453d,stroke:#34d399,color:#f8fafc,stroke-width:2px
    classDef det fill:#1e293b,stroke:#94a3b8,color:#f8fafc,stroke-width:2px

    class GOV gov
    class P1,P2,P3,P4,P5,P6 cloud
    class OLL,ONNX local
    class DET det

    style CLOUD fill:none,stroke:#60a5fa,stroke-width:2px,stroke-dasharray:5 5
    style LOCAL fill:none,stroke:#34d399,stroke-width:2px,stroke-dasharray:5 5
```

---

## Core Engineering Highlights (`v0.3.0`)

1. **6-Provider Free Cloud Failover + Live Health Panel:** `StructuredLLMClient` cascades across `OpenRouter → Groq → Mistral → Cerebras → GitHub Models → Gemini` (plus local `Ollama`) with per-provider daily RPD caps, `20%` interactive reserve, `300s` cooldowns on HTTP `401`/`402`/`404`/`429`, `json_object` + markdown-fence stripping, and live observability via `GET /api/v1/system/llm-health` and `LlmHealthPanel`.
2. **Local CPU Multilingual Semantic Matching (`SEMANTIC_CPU`):** Combines a bilingual DE/EN section-aware `requirement_parser.py` with lazy thread-safe ONNX `fastembed` embeddings (`paraphrase-multilingual-MiniLM-L12-v2`) to score `88.3%` of jobs cross-lingually on CPU at `$0` API spend, reserving cloud LLM quota for Pass-1B top pre-ranked candidates.
3. **13 Production Connectors Without Fragile Scraping:** Official APIs (`Bundesagentur v6`, `WorkingStudentJobs`), direct employer ATS feeds (`Workday CXS`, `SmartRecruiters`, `Greenhouse`, `Lever`, `Personio XML`, `SAP SuccessFactors RSS`, `Sitemap JSON-LD`), university SSR, and a passive `imaplib` Job Alert inbox parser.
4. **Calibrated 6-Dimension 0–100 Rubric & Dealbreaker Guards:** Separates requirement extraction from deterministic math. Every matched skill or task must cite a valid CV `evidence_id`; out-of-radius onsite/hybrid roles or unmet German CEFR levels (`B1`–`C2`) cap scores at `39/100`, while thin/bot-protected listings (`< 40` chars) cap at `45/100`.
5. **Zero-Fabrication Application Studio:** Drafts EN and DE DIN-5008 cover letters and CV tailoring diffs verified by a zero-token **Deterministic Claim Auditor** (Check 3A) and a job-blind **Entailment Critic** (Check 3B) before marking any document `VERIFIED`.

---

## Showcase Documentation

- [**System Architecture (`docs/ARCHITECTURE.md`)**](docs/ARCHITECTURE.md) — 6-provider LLM pool, 3-tier semantic/LLM scorer, SQLite `WAL`+`FTS5` migrations (`001`–`004`), PII redaction, and claim auditor internals.
- [**Engineering Walkthrough & Proof (`docs/WALKTHROUGH.md`)**](docs/WALKTHROUGH.md) — End-to-end flow, sanitized `GET /api/v1/system/llm-health` and 6-dimension rubric JSON contracts, empirical fixes, and `182/182` test proof.

---

## Author & Role

**Abdur Rahman** — Systems Builder & Developer.
Architected the modular FastAPI + SQLite + React 19 platform, engineered the 6-provider free LLM failover pool and local ONNX `fastembed` semantic scorer, enforced strict file-size and `mypy --strict` gates across `124` Python files, and verified all releases with `182` automated tests.
