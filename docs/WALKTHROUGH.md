# JobRadar (`v0.3.0`) — Engineering Walkthrough & Technical Proof

This walkthrough traces the end-to-end `v0.3.0` data flow, provides sanitized live API contracts (`llm-health` and 6-dimension rubric output), highlights empirical bugs solved, and documents verification gate proof.

---

## 1. End-to-End Flow (`1,041` Jobs, `605` Scored)

1. **Bilingual CV Indexing:** `cv_pdf_extractor.py` preserves right-aligned date bands on single-column resumes; `cv_deterministic_parser.py` deduplicates twin-page DE/EN resumes, maps CEFR/IELTS bands, indexes stable `evidence_id`s (`exp_*`, `proj_*`, `edu_*`, `cert_*`), and computes a `semantic_evidence_hash` for cache invalidation.
2. **13-Connector Discovery & Normalization:** Across `26` scan runs, `ScanOrchestrator` ingested `1,041` jobs from official APIs, direct employer ATS feeds, university SSR, and IMAP job-alert emails, resolving German PLZs offline against `10,815` centroids and separating `"Mobiles Arbeiten"` (`HYBRID`) from true `REMOTE_DE`.
3. **3-Tier Scoring & Transparency:** `score_stage.py` splits bilingual job sections via `requirement_parser.py`, runs Pass-1B semantic pre-ranking, and scores `605` roles across `SEMANTIC_CPU` (`534`), `DETERMINISTIC_ONLY` (`43`), and `HYBRID_LLM` (`28`). Each card renders a `ScoringMethodBadge` (`AI Rubric`, `Semantic CPU`, `Regex Fallback`).
4. **3-Tier Translation & Claim-Audited Studio:** On-demand `AUTO -> EN` translation caches `59` translations in SQLite (`GTX → LLM → Offline Glossary`). Inside the Slide-Over Studio, EN and DE DIN-5008 cover letters must pass `DeterministicClaimAuditor` (Check 3A) and the job-blind entailment critic (Check 3B) to become `VERIFIED`.

---

## 2. Sanitized `GET /api/v1/system/llm-health` Contract

```json
{
  "ai_mode": "HYBRID_FREE_POOL",
  "any_cloud_configured": true,
  "semantic_embeddings_enabled": true,
  "semantic_model_name": "sentence-transformers/paraphrase-multilingual-MiniLM-L12-v2",
  "providers": [
    { "provider": "openrouter", "configured": true,  "model": "openrouter/free", "in_cooldown": false, "today_requests": 14, "daily_cap": 200,  "last_status_code": 200, "last_error": null },
    { "provider": "groq",       "configured": true,  "model": "llama-3.3-70b",   "in_cooldown": false, "today_requests": 9,  "daily_cap": 1000, "last_status_code": 200, "last_error": null },
    { "provider": "mistral",    "configured": true,  "model": "mistral-small",   "in_cooldown": false, "today_requests": 5,  "daily_cap": 500,  "last_status_code": 200, "last_error": null },
    { "provider": "cerebras",   "configured": true,  "model": "llama3.1-8b",     "in_cooldown": false, "today_requests": 0,  "daily_cap": 500,  "last_status_code": null,"last_error": null },
    { "provider": "github",     "configured": true,  "model": "gpt-4o-mini",     "in_cooldown": false, "today_requests": 0,  "daily_cap": 150,  "last_status_code": null,"last_error": null },
    { "provider": "gemini",     "configured": true,  "model": "gemini-2.5-flash","in_cooldown": false, "today_requests": 0,  "daily_cap": 500,  "last_status_code": null,"last_error": null },
    { "provider": "ollama",     "configured": false, "model": "qwen2.5:7b",      "in_cooldown": false, "today_requests": 0,  "daily_cap": 0,    "last_status_code": null,"last_error": null }
  ]
}
```

---

## 3. Sanitized 6-Dimension Rubric Score Output (`JobScoreDetail`)

```json
{
  "job_id": "job_demo_0194",
  "scoring_method": "SEMANTIC_CPU",
  "total_score": 84,
  "skills_score": 29.6,
  "experience_score": 18.4,
  "language_score": 14.0,
  "academic_score": 10.0,
  "location_score": 7.5,
  "hours_wage_score": 4.5,
  "dealbreaker_triggered": false,
  "dealbreaker_reasons": [],
  "qualifying_reasons": [
    { "dimension": "skills", "evidence_id": "proj_02", "match_tier": "exact_demonstrated", "note": "Python + SQLite automation pipeline" },
    { "dimension": "location", "evidence_id": "geo_corridor", "match_tier": "within_15km", "note": "Hybrid role within commuter corridor" }
  ],
  "missing_requirements": [
    { "requirement": "SAP ERP module experience", "severity": "nice_to_have" }
  ],
  "model_used": "fastembed/paraphrase-multilingual-MiniLM-L12-v2",
  "scored_at": "2026-12-24T19:42:11Z"
}
```

---

## 4. Empirical Edge Cases Solved in `v0.3.0`

| Issue Encountered | Root Cause | Engineered Fix |
| :--- | :--- | :--- |
| **HTTP `400`/`404` on OpenAI-compat providers** | Free tiers rejected strict `json_schema` mode or wrapped JSON in markdown fences. | Switched to `response_format={"type": "json_object"}` with schema instructions, fence stripping, and `content: null` guards. |
| **Out-of-radius / high-CEFR false positives** | Unresolved city strings passed corridor checks, and `B2`/`C1` German roles scored too high. | Enforced strict radius rejection for unresolved `ONSITE`/`HYBRID` jobs and CEFR gap dealbreakers (`>= 2` levels above profile → cap `39`). |
| **Empty/bot-protected external descriptions** | `WorkingStudentJobs.de` returned dict locations and thin external stubs (`< 40` chars). | Extracted nested `location.city`/`postal_code`, synthesized structured requirements, and capped thin listings at `45/100`. |

---

## 5. Verification & Quality Gate Proof (`182 / 182` Passing)

```text
# Backend Unit & Integration Tests (LLM pool, parser, ONNX semantic scorer, 3-tier pipeline)
$ uv run pytest -q
180 passed in 11.2s (92% statement coverage)

# Frontend E2E User Journeys (Radar, AUTO->EN, Studio, Tracker)
$ cd frontend && npx vitest run
Test Files  1 passed (1)
     Tests  2 passed (2)

# Static Analysis & Strict Type Checking
$ uv run ruff check backend tests && uv run mypy --strict backend
ruff: 0 errors
mypy: Success: no issues found in 124 source files
check_file_limits.py: 100% pass
```

---

## 6. What Is Intentionally Excluded

Private source code, `.env` API keys, personal candidate CV PDFs, local SQLite databases (`data/jobradar.db`), and personal postal codes remain excluded from this showcase.
