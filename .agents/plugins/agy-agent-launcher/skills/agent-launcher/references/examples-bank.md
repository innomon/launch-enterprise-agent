# Vertex AI Agent Engine Archetypes and Examples

Use these templates and recipes to spark ideas and accelerate building agents on **Vertex AI Agent Engine (Reasoning Engine)**.

---

## Archetype 1: Weekly Competitor Pricing Monitor (Ops Chore)

- **Problem**: Founder spends hours weekly checking competitor pages, parsing pricing, and compiling updates for the product team.
- **v0 Design**:
  - **Model**: `gemini-2.5-flash`
  - **Tools**: Google Search Tool + `web_fetch` (HTTP GET scraper).
  - **Memory**: Firestore-backed memory storing last week's raw JSON price database.
  - **Flow**: Agent searches competitor domains, scrapes their pricing pages, compares the results to last week's Firestore state, writes a markdown diff, and uploads it to a Cloud Storage bucket (`gs://acme-pricing-digests/digest-YYYY-MM-DD.md`).
- **v1/v2 Extensions**:
  - Automatically post the weekly summary to Slack (credentials in Secret Manager, tool using incoming Webhook).
  - Set up Cloud Scheduler to run it every Monday at 8:00 AM.

---

## Archetype 2: Support Ticket Triage and Routing (Customer/Ops Assistant)

- **Problem**: Sorting customer tickets from a CRM and routing them to the correct engineering or support tier is slow and prone to errors.
- **v0 Design**:
  - **Model**: `gemini-2.5-flash` (low cost, high speed).
  - **Tools**: Custom tool to read unassigned tickets via REST API (token fetched from Secret Manager) + Custom ticket classification routing tool.
  - **Flow**: Agent fetches unassigned tickets, evaluates ticket summary, assigns a priority and category (e.g. `Billing`, `Bug`, `General`), drafts a response, and updates the CRM ticket metadata via API.
- **v1/v2 Extensions**:
  - RAG integration: Connect the agent to a **Vertex AI Search** data store containing internal documentation, allowing it to automatically insert relevant documentation links into the drafted response.

---

## Archetype 3: Enterprise Data Analyst (Internal Analyst)

- **Problem**: Executing query reports across multiple BigQuery datasets to find anomaly spikes in business metrics.
- **v0 Design**:
  - **Model**: `gemini-2.5-pro` (high reasoning capability).
  - **Tools**: `execute_bigquery_query` (IAM-authenticated query runner).
  - **Flow**: User sends a natural language question (e.g. "Which products had a drop in sales of over 10% in the last month?"). The agent translates the query into SQL, runs it against BigQuery, parses the results, and writes a detailed analysis report to a staging Cloud Storage bucket.
- **v1/v2 Extensions**:
  - Generate visual charts using a Python charting library (`matplotlib` or `plotly`) and attach the images to the final report.
