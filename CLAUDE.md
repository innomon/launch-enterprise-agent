# agy-agent-launcher — "launch your reasoning engine" skill

## What this project is
A Google Antigravity CLI **plugin** (`agy-agent-launcher`) that helps a **technical founder** build whatever they want on **Vertex AI Agent Engine (Reasoning Engine)** — an internal worker, a piece of their product, a customer-facing agent: interview → build kit → launch → eval → iterate → scheduled deployment (when it should run on a clock).

## Repo map
| Path | What it is |
|---|---|
| `vertex-agent-engine-primitives.md` | Full inventory of Vertex AI Agent Engine primitives/limits from the live docs |
| `.agents/plugins/agy-agent-launcher/skills/agent-launcher/references/examples-bank.md` | Sourced-only archetypes, production proof-point links, other-ideas backlog |
| `ui/agent-overview-example.html` + `ui/build-sheet.example.json` | The overview page example (kept identical to the skill's `overview-template.html`) + example build sheet |
| `.agents/plugins/agy-agent-launcher/` | **The plugin**: plugin.json + skills/ |
| ├─ `skills/agent-launcher/` | **The skill**: SKILL.md (4 phases) + references/ (interview, vertex-api, examples-bank, overview-template, build-sheet example). |
| └─ `skills/wrap-up/` | **Companion skill** `/wrap-up`: close-out / status check for a built agent. Reuses agent-launcher's references. |

## Key decisions
- Audience: technical founder, self-directed, inside Antigravity CLI. Show the machinery (gcloud/Python SDK), don't hide it.
- Model: Gemini 2.5 models by default (e.g. `gemini-2.5-flash`), full toolset, Google Cloud environment, staging bucket deployment.
- Credentials: API keys and external apps' tokens are securely stored in GCP Secret Manager and accessed via service account bindings.
- Scheduled deployments: Triggered via native Google Cloud Scheduler Pub/Sub setups.
- Visualizations: Local `agent-overview.html` page representing a live schema dashboard of triggers, agents, environments, outputs, and run metrics.
