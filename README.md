# Hi, I'm Lay (Kanokporn Hudsree)

Automation and integration engineer. I connect systems through **Python and APIs**: signed REST calls, webhooks, retries, and logs you can trust. SAP and RPA are where most of it runs in production.

**Portfolio:** https://portfolio-lay-ya-alpha.vercel.app/ | **Site code:** [Portfoliolayya](https://github.com/LayKanokporn/Portfoliolayya)

## Python and API repos (open source, tested, CI)

Production work is under NDA, so these are clean-room versions written from scratch with invented data. Each one documents its limits.

| Repo | What it shows | Tests |
|---|---|---|
| [inventory-hmac-sync](https://github.com/LayKanokporn/inventory-hmac-sync) | FastAPI service with HMAC-signed requests, replay protection, idempotent retries, and race-safe stock updates (20 threads, 10 units, exactly 10 sold) | 35 |
| [llm-code-review-action](https://github.com/LayKanokporn/llm-code-review-action) | GitHub Action for advisory LLM review of pull requests: secret redaction, prompt-injection guards, findings validated against the real diff. Not yet run against the live API (stated in the README) | 63 |
| [batch-receipt-processor](https://github.com/LayKanokporn/batch-receipt-processor) | Batch robot pattern: retry with backoff, per-row checkpoint so a crash never sends twice, review folder, run summary | 15 |
| [payment-advice-pipeline](https://github.com/LayKanokporn/payment-advice-pipeline) | OCR confidence gate and validation, exactly-once posting; doubtful items go to a human | 12 |
| [pill-adherence-sql](https://github.com/LayKanokporn/pill-adherence-sql) | SQL data layer: adherence, stock and sensor queries with a guarded dose life cycle (tested on SQLite) | 19 |

## Web apps

- [sunrise-admin](https://github.com/LayKanokporn/sunrise-admin): React + TanStack Query + LINE LIFF dashboard used daily by a cafe team. TypeScript API layer, Vitest tests, GitHub Actions CI.
- [sunrise-cake-mini-app](https://github.com/LayKanokporn/sunrise-cake-mini-app): LINE Mini App for customers (React, Vite).
- [kaija-dashboard](https://github.com/LayKanokporn/kaija-dashboard): sales, expense and stock back-office (React 19, TanStack Query).
- [Portfoliolayya](https://github.com/LayKanokporn/Portfoliolayya): my portfolio site (Next.js 15, TypeScript, Tailwind 4).

## In production (details on my portfolio)

- Multi-source inventory sync: HMAC-signed REST, retry with dead-letter queue. Zero overselling incidents, 99.9% reliability
- LINE bot suite: reply-200-first webhook, idempotent dedup, deferred OCR queue. 16 weeks in daily use, p95 under 1.5s, zero silent failures
- SAP and RPA automations at enterprise scale, with structured logging and audit trails

## How I build API integrations

1. Authenticate properly (HMAC signatures, tokens), never rely on a hidden URL
2. Make calls idempotent and retry with backoff, park failures in a queue
3. Log every request with timestamp, level, function and params, so a failure explains itself
4. Break the code on purpose and confirm a test fails, before trusting the tests

## Tech

**Python:** `Python` `Pandas` `FastAPI` `Pydantic` `pytest` `requests / httpx` `asyncio` `SQL`

**APIs:** `REST / JSON` `HMAC auth` `Webhooks` `LINE Messaging API` `Claude API` `OpenAI API` `Google Apps Script`

**Automation:** `SAP S/4HANA` `UiPath` `Blue Prism` `Power Automate` `AI Builder`

**Web:** `TypeScript` `React` `Next.js` `TanStack Query` `Vitest` `GitHub Actions`

## Now

Moving from "bots that run" to observable, SLO-driven automation: every integration measured, every failure visible.
