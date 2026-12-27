# JobRadar (`v0.3.0`) — Local-First AI Job Discovery & Zero-Fabrication Studio

> **Project Status:** Personal Build (`v0.3.0`, Dec 2026) — Private source code; public architecture, telemetry, and engineering walkthrough showcase.

JobRadar is a local-first job discovery, 3-tier compatibility scoring, translation, and application-drafting platform built for an engineering student searching for *Werkstudent*, *SHK*, and *WHK* roles across a regional commuter corridor (`<= 15.0 km`, `<= 30 min` transit) and Remote Germany.

It aggregates postings from **13 connector types** (`20` preconfigured sources) into SQLite (`WAL` + `FTS5`), scores roles out of `100` using a **3-tier engine** (`HYBRID_LLM` → local CPU ONNX `SEMANTIC_CPU` → `DETERMINISTIC_ONLY`), routes cloud calls through a **6-provider free LLM failover pool**, auto-translates German postings to English, and drafts zero-fabrication English and German DIN-5008 cover letters.

![JobRadar v0.3.0 Pipeline Architecture](assets/01_jobradar_pipeline.png)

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

![6-Provider LLM Failover and 3-Tier Scoring](assets/02_llm_failover_and_scoring.png)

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
