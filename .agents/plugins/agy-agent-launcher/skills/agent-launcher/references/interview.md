# Founder Interview → Vertex AI Agent Engine Config

This document outlines how to map the founder interview questions to **Vertex AI Agent Engine (Reasoning Engine)** primitives and configurations.

---

## Primitives Mapping Table

| Interview Area | Decided by | Lands in the Build Kit as | Card on Overview Dashboard | GCP API / Resource |
| :--- | :--- | :--- | :--- | :--- |
| **Agent Core** | Q1 job, Q6 behavior rules, Q8 model | `agent.py` (Class initialization) | Agent | `vertexai.preview.reasoning_engines.ReasoningEngine.create` |
| **Model Selection** | Q8 model/budget preferences | `deploy.py` (model parameter) | Model | Gemma model resource (`gemma-4-31b-it`) |
| **Custom Tools** | Q3 inputs, Q4 outputs, custom logic | Custom python functions inside `agent.py` | Tools | Registered as python function objects in `ReasoningEngine.create` |
| **Data Sources** | Q3 inputs (logins/enterprise docs) | GCS bucket URIs or Datastores | Connectors & Storage | Vertex AI Search data stores, Cloud Storage API |
| **API Credentials** | Q3 external app tokens | `SecretManager` settings | Secrets & Vault | Google Cloud Secret Manager (secrets and IAM bindings) |
| **Runtime Env** | Q3 packages requirements | `requirements.txt` / `deploy.py` config | Environment | Remote Reasoning Engine container dependencies config |
| **Schedules** | Q5 frequency (daily/weekly/etc.) | `deploy.py` / Cloud Scheduler scripts | Deployment | Google Cloud Scheduler Job + Pub/Sub |
| **State / History** | Q7 persistent memory | Memory settings | Memory Bank | Vertex AI Agent Engine native Memory Bank or Firestore |

---

## Iterative Interview Guide

Keep the opening simple: welcome the user, present 2-3 examples from `references/examples-bank.md`, and start with Q1. Let them answer in their own words before suggesting options.

### Q1: The Job
- **Prompt**: "Tell me what you'd like to build."
- **Focus**: Understand the workflow, tasks, inputs, and desired outputs.
- **Mapping**: Determines the display name, Gemini model, and core functions in `agent.py`.

### Q2: Definition of Done & Outcome
- **Prompt**: "What does a successful result look like? What checks should we perform to verify the output?"
- **Focus**: Binary criteria (e.g. "Report must include sources", "Formats file in Markdown").
- **Mapping**: Creates `outcome.md` and the assertion rubric for evaluation checks.

### Q3: Data Inputs & Tools
- **Prompt**: "Where does the agent get its information? Do you have enterprise docs, databases, or public websites it needs to query?"
- **Focus**: Web scraping requirements, GCS files, Vertex AI Search data stores, or Secret Manager integrations.
- **Mapping**: Configures custom tool functions and GCS bindings.

### Q4: Deliverables & Write-Actions
- **Prompt**: "What should the agent do with the final result? Write to a file, upload to GCS, or trigger a webhook?"
- **Focus**: Output destination and external write-actions (Slack, Email, linear).
- **Mapping**: Tool definitions and Secret Manager integrations. Recommended: v0 is read-only (drafts only); write-actions are deferred to v1.

### Q5: Run Cadence
- **Prompt**: "How often should this agent run? On-demand via command line, on a cron schedule, or triggered by an event?"
- **Focus**: Cadence, timezone, and execution payload.
- **Mapping**: Creates Cloud Scheduler setups or REST trigger shapes.

### Q6: Security & Credentials
- **Prompt**: "What external API tokens are required? (e.g., Slack Webhooks, GitHub PATs)"
- **Focus**: Secret Manager setup and IAM service account permissions.
- **Mapping**: Sourced during Phase 2 staging via GCP Secret Manager.

### Q7: Long-Term Memory
- **Prompt**: "Should the agent remember past runs? E.g., comparing this week's pricing to last week's."
- **Focus**: Persistent memory bank usage.
- **Mapping**: Configures Firestore/native Memory Bank.

### Q8: Multiagent Coordination
- **Prompt**: "Is this a single unified task, or a set of complex sub-tasks requiring specialist agents?"
- **Focus**: Architecture mapping.
- **Mapping**: Single reasoning engine class vs coordinating agent routing to multiple reasoning engines.

### Q8b: Model Selection & Budget
- **Prompt**: "The default model is `gemma-4-31b-it`. Would you like to change it?"
- **If Yes, present these choices (using ask_question)**:
  - `gemma-4-31b-it` — (Default) Model Garden GPU VMs or ~$0.15/1M tokens
  - `gemini-2.5-flash` — Input: $0.30/1M tokens | Output: $2.50/1M tokens
  - `gemini-2.5-pro` — Input: $1.25/1M tokens | Output: $10.00/1M tokens
- **Focus**: User budget and capability preferences.
- **Mapping**: Updates model field in `build-sheet.json` and its projections (`deploy.py`, `agent-overview.html`).

