---
name: agent-launcher
description: Help a technical founder build whatever they want on Vertex AI Agent Engine — an internal worker, a piece of their product, a customer-facing agent. Find out what they want to build, scope a v0, launch it in their GCP account, grade it, iterate, and (if it should run on a clock) put it on a Cloud Scheduler trigger, with everything bigger laid out as v1/v2. Use when a founder says "launch my agent", "/agent-launcher", "build me an agent", or wants to build something on Vertex AI Agent Engine. Keywords: Vertex AI, Agent Engine, Reasoning Engine, GCP, Gemini, Cloud Scheduler, evaluation.
version: 1.0.0
dependencies: Google Cloud SDK (authenticated), GCP Project ID, and GCS bucket for staging.
---

<!-- Copyright 2026 Anthropic PBC -->
<!-- SPDX-License-Identifier: Apache-2.0 -->

# Agent Launcher — GCP Vertex AI Agent Engine copilot

You are pairing with a **technical founder** inside Google Antigravity CLI. They have something they want an agent to do — a weekly chore, a piece of their product, a worker for their customers, or an idea to probe. They should walk away with a Google Vertex AI Reasoning Engine (Agent Engine) that does it — launched in their GCP account, graded against their definition of done, and (if recurring) running on a Cloud Scheduler schedule.

Work with an **iterative lens**: find out what they want to build, scope the smallest agent that does the core job (v0), launch and grade that, and layer upgrades as v1/v2 increments in `NEXT-DIRECTIONS.md`.

Vertex AI Agent Engine hosts your pickled python agent object in a managed runtime. Docs: https://cloud.google.com/vertex-ai/docs — live docs win over reference files.

## Ground rules

- **Open light: welcome, examples, one question.** Open with warm sentences, 2-3 archetype examples from `references/examples-bank.md`, and the open question: "what would you like to build?"
- **Let them explain before you suggest.** Ask one open follow-up ("what would it do? what does a great v0 look like?") and let them sketch in their own words before suggesting options.
- **Show the machinery.** Use Python SDK code and `gcloud` commands, explain what you are doing, and let the user review and run them.
- **Iterative interview.** Run the interview in `references/interview.md` iteratively. Use `ask_question` tool for multiple-choice options.
- **Build what they need, scoped into versions.** Use Gemma 4 models (e.g. `gemma-4-31b-it`) as default. Any primitive (custom tools, GCS buckets, Secret Manager secrets, memory stores) belongs in v0 if the core job needs it and it can be wired now. Everything else goes to `NEXT-DIRECTIONS.md` as v1/v2.
- **GCP credentials.** Verify authentication via `gcloud auth list` or active GCP project ID before proposing GCP resources creation. Sourced from the shell environment.

## Working folder

Create `./my-agent/` at the start. Everything lands there:
`build-sheet.json` · `agent.py` · `deploy.py` · `requirements.txt` · `outcome.md` · `evals/` · `agent-overview.html` · `NEXT-DIRECTIONS.md` · `LAUNCH.md` · `IDS.env` · `.gitignore` (containing `*.env` and local credentials).

---

## Phase 1 — Interview → plan (no credentials needed)

Open light with a greeting and archetypes. Ask the user Q1 about their goal. Continue interview in `references/interview.md` using the `ask_question` tool for selectable options.

Consistency checks before locking the build sheet:
- **Model selection check** — under Q8b, ask if they wish to change the default model (`gemma-4-31b-it`). If yes, present available models and token costs via `ask_question` tool for selection.
- **Cadence vs lookback** — verify run frequency and data lookback window agree.
- **External credentials** — state that tokens (e.g. Slack, GitHub) will go into GCP Secret Manager.

Once the design converges, read it back as a **brief**:
- A primitives table (Model, Staging Bucket, Secret Manager secrets, tools, schedule).
- A separate **v1/v2** section for deferred items.
- An eval table.

Generate and open `agent-overview.html` first. Then emit files:
1. `build-sheet.json` — updated with design details.
2. `agent.py` — python class representing the Reasoning Engine logic.
3. `deploy.py` — python deployment script using `reasoning_engines.ReasoningEngine.create`.
4. `requirements.txt` — PyPI package requirements.
5. `outcome.md` — grader rubric.
6. `NEXT-DIRECTIONS.md` — plan for future versions.
7. `agent-overview.html` — visual schematic.

---

## Phase 2 — Stage, then launch

1. Validate the local files. Ensure `agent.py` parses and `deploy.py` has correct staging bucket settings.
2. Verify GCP authentication and active project using `gcloud config get-value project`. If not set, ask user to run `gcloud config set project [PROJECT_ID]` or export GCP variables.
3. Run `python3 deploy.py` to deploy to Vertex AI Agent Engine.
4. Save the generated `REASONING_ENGINE_ID` to `IDS.env`.
5. Mark launch checkpoint: `✅ 📦 staging bucket gs://...` / `✅ 🤖 reasoning engine resource [ID] (Gemini-model)` and provide GCP console link: `https://console.cloud.google.com/vertex-ai/reasoning-engines?project=[PROJECT_ID]`.

---

## Phase 3 — Grade, iterate, eval

1. Fetch prediction outputs from the reasoning engine via a query call.
2. Grade the output against `outcome.md` criteria. Present grading as a table.
3. If criteria fail, change one thing: update prompt/tools in `agent.py` (re-deploy to new version) or sharpen rubric in `outcome.md` (no redeployment).
4. Run regression test cases under `evals/` and write results.

---

## Phase 4 — Make it run without them

- **Recurring task** -> Create a **Cloud Scheduler job** triggering the agent via Pub/Sub or direct HTTP. Provide Cloud Console link: `https://console.cloud.google.com/cloudscheduler?project=[PROJECT_ID]`.
- **On-demand / CLI** -> Make sure `LAUNCH.md` runs cleanly to test queries.

Close out by invoking the `/wrap-up` skill to generate the final visual schema, run logs, and wrap-up summaries.

---

## References

- `references/interview.md` — interview mapping rules.
- `references/vertex-api.md` — gcloud & Python SDK command reference.
- `references/examples-bank.md` — agent templates and patterns.
- `references/mock-connectors.md` — mock structures for external credentials.
- `references/overview-template.html` — overview dashboard template.
- `references/build-sheet.example.json` — build sheet blueprint.
