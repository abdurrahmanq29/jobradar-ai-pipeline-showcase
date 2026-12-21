# JobRadar — AI-Assisted Working Student Job Discovery & Application Pipeline

> **Project Status:** Personal Build (December 2026) — Private source code; public architecture and technical walkthrough showcase.

JobRadar is a local-first job discovery, compatibility scoring, translation, and application-drafting platform built for a university engineering student searching for *Werkstudent*, *SHK*, and *WHK* roles across a regional commuter corridor (`<= 15.0 km`, `<= 30 min` transit) and Remote Germany.

It aggregates postings from 13 connector types (20 preconfigured sources), deduplicates and normalizes them into SQLite (`WAL` + `FTS5`), scores every role out of 100 using an evidence-cited 6-dimension rubric, auto-translates non-English job ads into English with a 3-tier cached translator, and generates zero-fabrication English and German DIN-5008 cover letters plus CV tailoring diffs.

---

## Author's Role

**Abdur Rahman** architected the modular FastAPI + SQLite + React system, directed AI-assisted implementation under strict file-size and type-safety gates, debugged real-world ATS/government API quirks (such as Bundesagentur v6 pagination and job-type codes), and verified every subsystem through automated test suites (`pytest`, `Vitest`, `ruff`, and `mypy --strict`).

---

## Verified Snapshot & Metrics

| Metric | Verified Value |
| :--- | :--- |
| **Ingested / Deduplicated Jobs** | 542 raw listings deduplicated into **531 unique jobs** (`483` scored) |
| **Connector Types / Configured Sources** | **13 connector types** powering **20 preconfigured sources** |
| **Database Schema** | SQLite 3.45+ (`WAL`, `FTS5`), **18 relational tables** + `jobs_fts` (migrations `001`–`003`) |
| **Automated Test Suite** | **158 passing tests** (`156` pytest at `91.74%` backend coverage + `2` Vitest E2E journeys) |
| **Static Analysis & Limits** | `ruff` 0 errors, `mypy --strict` 0 errors (`120` files), `tsc` & `eslint` 0 errors |
| **Operating Cost** | `€0.00/mo` (free-tier Gemini/Groq failover + local Ollama + deterministic fallback) |

---

## High-Level Architecture

```mermaid
flowchart LR
    subgraph Ingestion["13 Connectors (20 Sources)"]
        A1["Official APIs (Bundesagentur v6, WorkingStudentJobs)"]
        A2["Direct ATS (Workday, SmartRecruiters, Greenhouse, Lever, Personio, SAP RSS)"]
        A3["Passive & Manual (IMAP Job Alerts, Sitemap JSON-LD, University SSR, URL Paste)"]
    end

    subgraph Pipeline["6-Stage Scan Pipeline (SingleFlightScanLock)"]
        P1["Fetch & Rate Limit"] --> P2["Normalize (Geo, CEFR, Wage, Hours)"]
        P2 --> P3["Deduplicate (URL & Fuzzy Hash)"]
        P3 --> P4["Prefilter & Hard Rules"]
        P4 --> P5["6-Dimension 0-100 Scorer"]
        P5 --> P6["Expiry Check & SSE Notify"]
    end

    subgraph Storage["Local Storage"]
        DB[("SQLite WAL + FTS5\n(18 Tables + translation_cache)")]
    end

    subgraph AI["AI & Safety Layer"]
        RED["PII Redactor & Prompt Sandbox"]
        LLM["StructuredLLMClient\n(Gemini / Groq / Ollama)"]
        GOV["AdaptiveQuotaGovernor\n(20% Interactive Reserve)"]
        AUD["Deterministic Claim Auditor\n+ Entailment Critic"]
        TR["3-Tier DE-to-EN Translator\n(GTX -> LLM -> Glossary)"]
    end

    subgraph UI["React 19 + TypeScript UI"]
        U1["Radar Feed (AUTO -> EN)"]
        U2["Slide-Over Job Studio"]
        U3["Kanban & Table Tracker"]
    end

    Ingestion --> Pipeline
    Pipeline --> DB
    DB --> AI
    RED --> LLM
    GOV --> LLM
    LLM --> AUD
    DB --> UI
    AI --> UI
```

---

## Core Engineering Highlights

1. **13 Production Connectors Without Fragile Scraping:** Combines official APIs (`Bundesagentur v6`, `WorkingStudentJobs`), direct employer ATS feeds (`Workday CXS`, `SmartRecruiters`, `Greenhouse`, `Lever`, `Personio XML`, `SAP SuccessFactors RSS`, `Sitemap JSON-LD`), polite university SSR parsing, and a stdlib `imaplib` Job Alert inbox parser for commercial portals that block direct HTTP scraping.
2. **Deterministic 6-Dimension 0–100 Rubric:** Separates LLM requirement extraction from deterministic score math. Every matched skill or task must cite a valid `evidence_id` from the candidate's active CV bundle; uncited claims are downgraded to `missing` automatically.
3. **Zero-Fabrication Application Studio:** Cover letters and CV tailoring suggestions pass a zero-token **Deterministic Claim Auditor** (verifying citations, numeric metrics, quarantined skills, and honest growth-bridge phrasing) followed by a job-blind entailment check.
4. **Adaptive Multi-Provider LLM Routing & Privacy:** `StructuredLLMClient` normalizes strict Pydantic JSON schemas across Gemini, Groq, and local Ollama while `AdaptiveQuotaGovernor` tracks daily RPD limits in SQLite, holds a 20% interactive reserve, and enforces HTTP 429 cooldowns. `PRIVACY_LOCAL_ONLY` blocks all non-loopback egress.
5. **3-Tier Cached Auto-Translator:** Translates German job titles, descriptions, and cover-letter previews to English via free zero-key GTX → LLM fallback → offline German job-ad glossary, cached in SQLite `translation_cache`.

---

## Showcase Documentation

- [**System Architecture (`docs/ARCHITECTURE.md`)**](docs/ARCHITECTURE.md) — Connector registry, 6-stage pipeline, SQLite schema, 6-dimension rubric math, LLM quota governor, PII redaction, and claim auditor internals.
- [**Engineering Walkthrough (`docs/WALKTHROUGH.md`)**](docs/WALKTHROUGH.md) — End-to-end data flow, empirical German job-market edge cases solved, UI workflows, and verification gate evidence.

---

*Note: This repository intentionally contains architecture and walkthrough documentation only. Source code, candidate CV data, API keys, and local SQLite databases remain private.*
