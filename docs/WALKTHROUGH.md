# JobRadar — Engineering Walkthrough & Verification

This walkthrough traces how a real job posting moves through JobRadar from discovery to application tracking, highlights empirical problems encountered during development, and summarizes verification gate evidence.

---

## 1. End-to-End Walkthrough: From Discovery to Tracked Application

### Step 1 — Bilingual CV Bootstrap & Evidence Indexing
On first startup (or CV upload), `cv_pdf_extractor.py` extracts text while preserving right-aligned date bands so single-column resumes are never mis-split into two columns. `cv_deterministic_parser.py` then:
- Deduplicates twin-page bilingual (DE + EN) resumes into a single canonical profile.
- Splits language lines on delimiters (`·`, `•`, `|`, `;`, `\n`) before mapping CEFR levels and IELTS bands (e.g., `IELTS 7.0 -> C1`).
- Indexes every skill, experience bullet, project, education entry, and certification under stable `evidence_id`s (`exp_*`, `proj_*`, `edu_*`, `cert_*`) and computes a `semantic_evidence_hash` so cached job scores automatically invalidate when the CV changes.

### Step 2 — Multi-Source Discovery & Normalization
Every 3 hours (or via `jobradar scan` / UI trigger), `ScanOrchestrator` fetches across configured connectors. Each raw listing passes through normalization:
- **Geospatial Resolution:** Extracts German 5-digit postal codes (PLZs) and resolves coordinates against the offline GeoNames DE centroid index (`10,815` PLZs), computing WGS84 Haversine distance to both home and university corridor anchors (`min(d_home, d_uni)`).
- **Work-Mode Classification:** Distinguishes `"Mobiles Arbeiten"` (classified as `HYBRID`, since German student contracts typically expect local presence) from genuine `REMOTE_DE` postings.
- **Wage & Hours Extraction:** Parses hourly EUR ranges, monthly-to-hourly conversions, and weekly lecture-period hours (`<= 20h/wk`), flagging statutory minimum wage compliance (`€13.90/h` in 2026, `€14.60/h` from Jan 1, 2027).

### Step 3 — Deduplication & 0–100 Scoring
Duplicate postings across boards (e.g., an employer's Workday feed and the Bundesagentur API) are merged into one canonical `jobs` row while preserving all source links in `job_listings` (in the live DB: `542` raw listings collapsed into `531` unique jobs, with `483` scored).

The scoring stage extracts structured requirements via `StructuredLLMClient` (or falls back to `deterministic_scorer.py` when offline or out of quota) and passes them to `compute_calibrated_score()` to produce an explainable 6-dimension breakdown with exact CV citations and gap warnings.

### Step 4 — Auto-Translation & Slide-Over Studio
In the React 19 UI, toggling **`AUTO -> EN`** translates German job titles and full descriptions on demand via `POST /api/v1/jobs/{job_id}/translate`, storing results in SQLite `translation_cache` so subsequent renders are instant.

Inside the **Slide-Over Job Studio**, the user can generate:
- **English or German DIN-5008 Cover Letters** grounded sentence-by-sentence to `evidence_id`s (with an inline English preview helper for German drafts).
- **CV Tailoring Checklists** (`REORDER_SECTION_OR_BULLETS`, `SURFACE_EXISTING_EVIDENCE`, `ATS_TERMINOLOGY_ALIGNMENT`, `CLARIFY_OR_QUANTIFY_PROMPT`).

Every draft must pass `DeterministicClaimAuditor` (Check 3A) and the entailment critic (Check 3B) before being marked `VERIFIED`.

### Step 5 — Immutable Snapshot Application Tracking
Moving a job to the **Kanban / Table Tracker** persists an immutable `job_snapshot` JSON payload in `applications`. Even if the employer later deletes the posting or edits requirements, the exact description, score breakdown, and tailored documents used at application time remain intact.

---

## 2. Real-World Engineering Problems Solved

| Issue Encountered | Root Cause | Engineered Fix |
| :--- | :--- | :--- |
| **Bundesagentur API `403` & missing student ads** | Legacy `/pc/v4/jobs` returned `403`, and filtering `angebotsart=34` missed 22% of student roles tagged as `1`. | Migrated to `GET /pc/v6/jobs` + `GET /pc/v4/jobdetails/{base64(ref)}`, omitted `angebotsart`, and added an explicit `"Working Student"` English query pass. |
| **Commercial job board anti-bot blocks** | StepStone, Glassdoor, Indeed, XING, and Workwise block scraping (`403` Akamai/Cloudflare or `robots.txt` disallow). | Replaced scraping with a passive stdlib `imaplib` Job Alert email parser (`IMAP_ALERT_INBOX`) plus a 1-click URL/raw-text paste importer. |
| **Brand-name skill false positives** | Substring matching tagged unrelated company names (e.g., `"Java Foods"`) as `Java` programming experience. | Added brand-context exclusion rules and normalized skill slug extraction in `skill_normalizer.py`. |
| **Single-column CV date splitting** | PDF text extractors split right-aligned date columns into separate layout blocks, breaking experience attribution. | Implemented right-aligned date band preservation in `cv_pdf_extractor.py` and twin-page bilingual deduplication. |
| **Cloud LLM quota exhaustion during batch scans** | Background scans could burn through daily free-tier RPD limits, leaving interactive cover-letter requests failing. | Built `AdaptiveQuotaGovernor` with a SQLite `ai_usage_ledger`, `20%` interactive reserve, `Retry-After` 429 cooldowns, and automatic deterministic fallback. |

---

## 3. Verification & Quality Gates

All six engineering verification gates were executed against the source codebase:

| Gate | Command / Check | Verified Result |
| :--- | :--- | :--- |
| **1. Build** | `make build` (Python deps + Vite production bundle) | Exit `0` (`frontend/dist/index.html` built in `1.99s`) |
| **2. Lint & Types** | `check_file_limits.py`, `ruff`, `mypy --strict`, `tsc`, `eslint` | Exit `0` (`215` files within LOC caps, `0` ruff errors, `0` mypy issues across `120` files, `0` TS/ESLint warnings) |
| **3. Backend Tests** | `pytest` (unit + integration: DB migrations/FTS5, connectors, geo, rubric, PII/auditor, translation, SSE) | **156/156 passed** (`91.74%` coverage across `7,031` statements) |
| **4. Frontend Tests** | `vitest` (`appJourneys.test.tsx`) | **2/2 passed** (critical user journeys) |
| **5. Live Runtime** | Isolated smoke DB + live upgraded SQLite DB (`531` jobs, `483` scored) | Confirmed live GTX translation + SQLite cache hits, commuter-corridor scoring, `VERIFIED` EN/DE cover letters, and live API connectivity |
| **6. Log Inspection** | FastAPI / uvicorn runtime logs | Zero unhandled exceptions or server errors |

---

## 4. What Is Intentionally Excluded From This Repo

To keep this showcase clean and privacy-safe, the following live workspace artifacts are excluded:
- Private source code and `.env` credentials (`GEMINI_API_KEY`, `GROQ_API_KEY`, IMAP app passwords).
- Personal candidate CV PDFs and local SQLite databases (`data/jobradar.db`, backups).
- Specific personal home/university postal codes and identity details.
