<!-- Copyright 2026 Anthropic PBC -->
<!-- SPDX-License-Identifier: Apache-2.0 -->

# agy-agent-launcher (Vertex AI Agent Engine Plugin)

An [Antigravity CLI](https://antigravity.google/docs) plugin and custom skill set that helps a technical founder build whatever they want on **Google Vertex AI Agent Engine** — an internal worker, a piece of their product, a customer-facing agent. It interviews you about what you want to build, scopes a v0, launches it in your GCP account, grades it against your definition of done, iterates, and (if it should run on a clock) puts it on a Cloud Scheduler trigger — with everything bigger laid out as an explicit v1/v2 plan.

> [!NOTE]
> This project is a port of the original Anthropic Claude Code skill [launch-your-agent](https://github.com/anthropics/launch-your-agent) adapted for Google Vertex AI Agent Engine.

---

## Features

- 🤖 **Interactive Design**: Scopes a core version (v0) of your managed agent using targeted question clusters.
- 📦 **Staged Creation**: Generates python code (`agent.py`), dependencies (`requirements.txt`), and GCP deployment scripts (`deploy.py`) locally before launching.
- 🎯 **Verdicts & Evals**: Launches the agent and runs live predictions, grading results, and eval checks against a rubric.
- 🗓️ **Scheduled Deployments**: Sets up native Google Cloud Scheduler triggers for recurring runs.
- 📊 **Overview Dashboard**: Generates a local dashboard representing a live schema of your agent ecosystem.

---

## Installation

The plugin is named `agy-agent-launcher`. You can install it either at the project/workspace level or globally.

### 1. Workspace-Level Installation (Recommended for Local Dev)
To use this plugin inside this specific repository, place the plugin files under the `.agents/plugins/` directory:
```text
.agents/plugins/agy-agent-launcher/
```
*(This is already pre-configured in the current workspace).*

### 2. Global Installation
To make the plugin commands available globally across all of your workspaces, copy the plugin folder to your global Antigravity configuration directory:

```bash
mkdir -p ~/.gemini/config/plugins/
cp -r .agents/plugins/agy-agent-launcher ~/.gemini/config/plugins/
```

Verify the installation in your terminal:
```bash
agy plugin list
```

---

## How to Use

Launch the Antigravity interactive terminal:
```bash
agy
```

Use the following slash commands within the TUI:

*   `/agent-launcher` - Starts the interview and setup flow to build and deploy your agent on Vertex AI Agent Engine.
*   `/wrap-up` - Summarizes the live run log, grading verdict, scheduled execution state, and outlines next-version increments.

---

## Prerequisites

- **Google Antigravity CLI** (`agy`) installed and authenticated.
- **Google Cloud Platform (GCP)**: A GCP project and GCS bucket for staging. The deploying CLI identity must have appropriate IAM permissions for Vertex AI, Cloud Storage, and Secret Manager.

---

## Output Deliverables

Upon running `/agent-launcher`, a local directory named `my-agent/` will be generated with:
- `build-sheet.json` — The single source of truth configuration.
- `agent.py` — The Python class representing your agent logic and tools.
- `deploy.py` — Deployment script utilizing `vertexai.preview.reasoning_engines`.
- `requirements.txt` — PyPI package requirements.
- `outcome.md` — Grader rubric defining the agent's outcome requirements.
- `LAUNCH.md` — Resumable terminal-friendly runner instructions.
- `evals/` — Iterative test cases (input files + expected verdicts).
- `agent-overview.html` — The visual diagram representing the live agent schema.
- `NEXT-DIRECTIONS.md` — Plan for future upgrades (v1, v2, etc.).

---

## Repository Structure

| Path | Description |
| :--- | :--- |
| [`.agents/plugins/agy-agent-launcher/`](file:///.agents/plugins/agy-agent-launcher/) | The Antigravity plugin folder |
| [├─ plugin.json](file:///.agents/plugins/agy-agent-launcher/plugin.json) | Plugin metadata declaration |
| [├─ skills/agent-launcher/](file:///.agents/plugins/agy-agent-launcher/skills/agent-launcher/) | `/agent-launcher` skill files (Phase 1-4 instructions & references) |
| [└─ skills/wrap-up/](file:///.agents/plugins/agy-agent-launcher/skills/wrap-up/) | `/wrap-up` companion skill |
| [`vertex-agent-engine-primitives.md`](file:///vertex-agent-engine-primitives.md) | Official inventory of Vertex AI Agent Engine primitives and limits |
| [`ui/`](file:///ui/) | Example overview visual template and configuration sheets |
| [`README.md`](file:///README.md) | This guide |

---

## Credits

This project is a port of the [Anthropic launch-your-agent](https://github.com/anthropics/launch-your-agent) cookbook reference implementation.
For detailed documentation on Vertex AI Reasoning Engines, refer to the [Google Cloud Vertex AI Docs](https://cloud.google.com/vertex-ai/docs).
