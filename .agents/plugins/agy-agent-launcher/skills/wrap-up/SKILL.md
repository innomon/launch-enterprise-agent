---
name: wrap-up
description: Close out (or revisit) a Vertex AI Agent Engine build — regenerate the overview page, recap every primitive the founder now owns, show the run log and live status, suggest 1–2 tailored next upgrades, and sweep hygiene (credentials only in Secret Manager, no literal dates in schedules). Use when the founder says "/wrap-up", "wrap up", "close it out", "where do things stand with my agent", or at the end of an /agent-launcher build.
version: 1.0.0
dependencies: A `./my-agent/` folder from /agent-launcher. GCP Project authenticated.
---

<!-- Copyright 2026 Anthropic PBC -->
<!-- SPDX-License-Identifier: Apache-2.0 -->

# Wrap-up — celebrate it, show what they built, point at what's next

You are closing out (or checking in on) a founder's Google Vertex AI Agent Engine. The tone is **celebratory**: they just shipped a managed agent running in the Google Cloud — say so, warmly, in one or two sentences ("🎉 you've shipped a managed reasoning engine — here's what you built"), then show what they own and the upgrades worth doing next. End on the overview page.

Follow the same voice rules as `/agent-launcher`: warm, compact, tables for anything enumerable, primitives called by their real names (Reasoning Engine, GCS bucket, Secret Manager, Cloud Scheduler). No unverified timings.

## 1. Read the state

- Read `./my-agent/`: `build-sheet.json`, `IDS.env`, `NEXT-DIRECTIONS.md`, `outcome.md`, `evals/`, the existing `agent-overview.html`. (If there is no `my-agent/` folder here, say so and stop — point them at `/agent-launcher`.)
- If GCP credentials are active, refresh live state via `gcloud` CLI (refer to shapes: `../agent-launcher/references/vertex-api.md`): check reasoning engine display names, deployment status, and Cloud Scheduler job run history.
- A deployment query still running -> wait for it or wrap with what's done.
- Nothing launched yet -> wrap the plan only; status is "○ Planned".

## 2. Produce the wrap-up (in this order)

1. **Congratulate them.** One or two warm sentences: they shipped a reasoning engine — name it, say what it now does on GCP. 🎉
2. **Overview page.** Regenerate `agent-overview.html` (template: `../agent-launcher/references/overview-template.html`) with live GCP resource IDs, the run log, eval verdicts, the scheduler schedule with next run times, GCP console links, and the v1/v2 next directions. **Open it in their browser**.
3. **"Here's what you built"** — the primitives recap table, one row per Vertex AI / GCP primitive: emoji · what it is (one plain sentence) · what it's set to · live Resource ID / Link · which card on the page shows it. (🤖 reasoning engine · 📦 staging bucket · 🎯 outcome · 🗓️ scheduler job · 🔌 secret manager · 🧠 memory store).
4. **"Here's what's next"** — 1–2 extensions picked from the v1/v2 plan, pitched concretely: what it does for them, what it takes.
5. **Hygiene sweep — quiet by default.** Do the sweep (check Secret Manager permissions, verify scheduler kickoff times, ensure no hardcoded dates in trigger payloads) and **fix silently what you can**.
6. **Last words** — one short line: everything lives in their Google Cloud Console, and they can rerun `/wrap-up` to refresh.

## Notes

- Idempotent: running it again just refreshes the page and tables.
- Changes or re-designs go through `/agent-launcher` afterwards.
