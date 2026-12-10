# Hi, I'm Lay (Kanokporn Hudsree)

Automation and integration engineer. I connect systems through **Python and APIs**: signed REST calls, webhooks, retries, and logs you can trust. SAP and RPA are where most of it runs in production.

**Portfolio:** https://portfolio-lay-ya-alpha.vercel.app/ | **Code:** [Portfoliolayya](https://github.com/LayKanokporn/Portfoliolayya)

## Python and API work

| Project | What it does |
|---|---|
| Multi-source inventory sync | HMAC-signed REST sync every 10 minutes, retry with a dead-letter queue, alerts on failure. Zero overselling incidents, 99.9% reliability |
| LINE bot suite | Async webhook that replies 200 first, idempotent dedup cache, deferred queue for OCR jobs. 16 weeks in daily use, p95 under 1.5s, zero silent failures |
| Float earned report | OCR + LLM extraction that ends in an SAP-ready CSV |
| Traffic detection | YOLOv5 + OCR + GPS computer-vision pipeline |
| Pill dispenser backend | C# REST API between an IoT device and PostgreSQL |
| [sunrise-admin](https://github.com/LayKanokporn/sunrise-admin) | React client over a REST-style Apps Script API, with typed API layer, tests and CI |

How I build API integrations:

1. Authenticate properly (HMAC signatures, tokens), never rely on a hidden URL
2. Make calls idempotent and retry with backoff, park failures in a queue
3. Log every request with timestamp, level, function and params, so a failure explains itself

## Featured repos

- [sunrise-admin](https://github.com/LayKanokporn/sunrise-admin): React + TanStack Query + LINE LIFF dashboard used daily by a cafe team. TypeScript API layer, 25 Vitest tests, GitHub Actions CI.
- [sunrise-cake-mini-app](https://github.com/LayKanokporn/sunrise-cake-mini-app): LINE Mini App for customers (React, Vite).
- [kaija-dashboard](https://github.com/LayKanokporn/kaija-dashboard): sales, expense and stock back-office (React 19, TanStack Query).
- [Portfoliolayya](https://github.com/LayKanokporn/Portfoliolayya): this portfolio (Next.js 15, TypeScript, Tailwind 4).

## Tech

**Python:** `Python` `Pandas` `FastAPI` `Pydantic` `pytest` `requests / httpx` `asyncio`

**APIs:** `REST / JSON` `HMAC auth` `Webhooks` `LINE Messaging API` `Claude API` `OpenAI API` `Google Apps Script`

**Automation:** `SAP S/4HANA` `UiPath` `Blue Prism` `Power Automate` `AI Builder`

**Web:** `TypeScript` `React` `Next.js` `TanStack Query` `Vitest` `GitHub Actions`

## Now

Moving from "bots that run" to observable, SLO-driven automation: every integration measured, every failure visible.
