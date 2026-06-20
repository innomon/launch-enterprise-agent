# Vertex AI Agent Engine (Reasoning Engine) API and SDK Cheat Sheet

This document contains verified code blocks and `gcloud` CLI commands to deploy, manage, and query agents on **Google Vertex AI Agent Engine**.

---

## 1. Prerequisites & Initialization

To deploy reasoning engines, you need:
- A Google Cloud Platform (GCP) project.
- A Cloud Storage (GCS) staging bucket.
- The `google-cloud-aiplatform` python library installed.

### Initialization in Python:
```python
import vertexai

vertexai.init(
    project="YOUR_GCP_PROJECT",
    location="us-central1",
    staging_bucket="gs://YOUR_STAGING_BUCKET"
)
```

---

## 2. Defining and Deploying an Agent

Vertex AI Agent Engine serializes python class instances using `pickle`. Tools are defined as custom python functions with docstrings.

### Python Code (e.g., `agent.py`):
```python
import vertexai
from vertexai.preview import reasoning_engines

# Custom tool
def fetch_competitor_site(domain: str) -> str:
    """Fetches the landing page of a competitor domain for pricing audits."""
    import requests
    try:
        response = requests.get(f"https://{domain}", timeout=10)
        return response.text[:2000]
    except Exception as e:
        return f"Error fetching: {str(e)}"

# Reasoning Agent Class
class CompetitorDigestAgent:
    def __init__(self, model_name: str, never_dos: list):
        self.model_name = model_name
        self.never_dos = never_dos
        self.llm = None

    def set_up(self):
        # Initialized on the remote runtime instance
        from langchain_google_vertexai import ChatVertexAI
        self.llm = ChatVertexAI(model_name=self.model_name, temperature=0.2)

    def query(self, input_text: str) -> str:
        """Executes a research query."""
        prompt = f"""
        Objective: {input_text}
        Constraints (Never-Dos): {self.never_dos}
        Use the available tools to research and produce the competitor pricing digest.
        """
        response = self.llm.invoke(prompt)
        return response.content
```

### Deployment Script (`deploy.py`):
```python
import vertexai
from vertexai.preview import reasoning_engines
from agent import CompetitorDigestAgent

vertexai.init(
    project="acme-analytics-prod",
    location="us-central1",
    staging_bucket="gs://acme-analytics-agent-staging"
)

# Instantiate locally
agent_instance = CompetitorDigestAgent(
    model_name="gemini-2.5-flash",
    never_dos=["Never contact competitors directly", "Never post mock data"]
)

# Deploy to Vertex AI
remote_engine = reasoning_engines.ReasoningEngine.create(
    agent_instance,
    display_name="competitor-digest-agent",
    description="Researches and digests weekly competitor changes.",
    requirements=[
        "google-cloud-aiplatform[agent_engines,adk]>=1.48.0",
        "langchain>=0.1.0",
        "langchain-google-vertexai>=1.0.0",
        "requests",
        "beautifulsoup4"
    ]
)

print(f"Deployment completed!")
print(f"Resource Name: {remote_engine.resource_name}")
print(f"Reasoning Engine ID: {remote_engine.operation_name.split('/')[-1]}")
```

---

## 3. Querying the Deployed Agent

### Query via Python SDK:
```python
from vertexai.preview import reasoning_engines
import vertexai

vertexai.init(project="acme-analytics-prod", location="us-central1")

# Reference the deployed engine
remote_agent = reasoning_engines.ReasoningEngine(
    "projects/YOUR_PROJECT_NUM/locations/us-central1/reasoningEngines/YOUR_ENGINE_ID"
)

# Invoke the query
response = remote_agent.query(input_text="Generate competitor pricing report for competitor-list-01")
print(response)
```

### Query via REST API (`curl`):
```bash
# Get OAuth2 token
ACCESS_TOKEN=$(gcloud auth print-access-token)

# Query endpoint
curl -X POST \
  -H "Authorization: Bearer ${ACCESS_TOKEN}" \
  -H "Content-Type: application/json" \
  https://us-central1-aiplatform.googleapis.com/v1/projects/YOUR_PROJECT_ID/locations/us-central1/reasoningEngines/YOUR_ENGINE_ID:predict \
  -d '{
    "input": {
      "input_text": "Generate competitor pricing report for competitor-list-01"
    }
  }'
```

---

## 4. Managing Reasoning Engines via CLI

You can list, describe, or delete reasoning engines using `gcloud`:

### List reasoning engines:
```bash
gcloud ai reasoning-engines list \
  --project="YOUR_PROJECT_ID" \
  --region="us-central1"
```

### Delete a reasoning engine:
```bash
gcloud ai reasoning-engines delete "YOUR_ENGINE_ID" \
  --project="YOUR_PROJECT_ID" \
  --region="us-central1" \
  --quiet
```

---

## 5. Setting up Scheduled Deployments

To schedule the agent run (e.g. daily/weekly), we set up a Cloud Scheduler Job triggering a Pub/Sub topic or directly executing the HTTP REST API POST.

### CLI Setup (Pub/Sub Trigger):
```bash
# 1. Create a Pub/Sub Topic
gcloud pubsub topics create competitor-digest-run

# 2. Create the Cloud Scheduler Job
gcloud scheduler jobs create pubsub competitor-digest-weekly-job \
  --schedule="0 7 * * 1" \
  --timezone="America/Los_Angeles" \
  --topic="competitor-digest-run" \
  --message-body='{"input_text": "Execute competitor weekly pricing digest"}' \
  --description="Triggers the competitor digest agent every Monday at 7:00 AM"

# 3. Create a Cloud Function to listen to the topic and call the predict API (or configure HTTP Scheduler directly with service account OIDC auth).
```
