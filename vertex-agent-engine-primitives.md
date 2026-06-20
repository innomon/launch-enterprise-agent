# Vertex AI Agent Engine Primitives and Limits

This file documents the core components, runtime primitives, and execution limits of **Google Vertex AI Agent Engine** (also known as Vertex AI Reasoning Engine).

---

## 1. Core Primitives

### 🤖 Reasoning Engine (Agent Instance)
- **What it is**: The managed cloud resource that hosts your pickled python agent object.
- **Backend Model**: Uses Gemini models (e.g. `gemini-2.5-flash`, `gemini-2.5-pro`) for orchestrating function calling and reasoning steps.
- **Serialization**: Deployed via standard `pickle` serialization. The entire local python agent class instance is packaged, uploaded, and instantiated in the cloud runtime.

### 📦 Staging Storage (GCS Bucket)
- **What it is**: A Google Cloud Storage (`gs://...`) staging bucket.
- **Role**: Used to store the serialized python code (`.pkl` files) and library requirements before they are pulled into the isolated runtime environment.
- **Permission**: The deploying GCP identity/service account must have read/write access to this bucket.

### 🔌 Tools and Integrations
- **GCP Native Tools**: Integrates directly with Vertex AI Search (RAG datastores), BigQuery, and Google Search grounding.
- **Custom Functions**: Any custom Python function with standard docstrings can be registered as a tool. Docstrings act as the schema description for Gemini's function calling.

### 🧠 State & Sessions
- **Session ID**: Thread identifier tracking state during a single conversation session.
- **Memory Bank**: A built-in Firestore-backed memory manager that persists conversation history across multiple query sessions for a given user.

### 🔐 Secret Management
- **Secret Manager**: GCP Secret Manager acts as the vault. External API credentials (such as Slack tokens or database keys) are stored in Secret Manager and accessed via IAM-authenticated Service Accounts in the runtime.

### 🗓️ Triggers (Cloud Scheduler)
- **Cron Jobs**: Scheduled execution is implemented natively via Google Cloud Scheduler, which sends Pub/Sub triggers to execute agent queries on a clock.

---

## 2. Limits and Guardrails

| Limit | Quota Value | Details |
| :--- | :--- | :--- |
| **Max Execution Time** | 300 seconds | The execution timeout limit per single reasoning engine query. |
| **Pickle Compatibility** | Python 3.10/3.11 | Deployed reasoning engine runtime expects dependencies to match the runtime version (Python 3.10 is the default). |
| **Autoscaling Boundaries** | Fully managed | Scaled automatically by Vertex AI based on traffic, with sub-second cold starts. |
| **Tool Parameters** | String / Int / Boolean / Float / Arrays | Tool arguments must map to JSON schemas generated from docstrings. |
