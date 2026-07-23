# HubSpot to MongoDB Integration - n8n Workflow

![n8n Workflow Diagram](assets/n8n-workflow-diagram.png)

Automated contact synchronization pipeline built in n8n. It receives contact IDs via Webhook events from HubSpot, fetches full contact details via API, normalizes the CRM payload into a unified JSON structure, upserts the record into a cloud-hosted MongoDB Atlas database, and triggers real-time confirmation notifications via Gmail and Slack.

## Business Problem

In modern sales and marketing operations, customer relationship management (CRM) data needs to be instantly accessible across microservices, custom web apps, or internal analytics platforms. Relying on manual updates or polling mechanisms leads to operational friction.

This disconnect leads to:

- **Data Silos:** Critical customer creations in HubSpot are not reflected instantly in internal application databases.
- **Operational Delays:** Lack of real-time pipeline visibility across external backend engineering services.
- **Data Inconsistency:** Inconsistent field formats and redundant records when syncing external CRM properties into internal NoSQL storage.

## Features

- **Real-Time Event Ingestion:** Dynamic listening for `contact.creation` events from HubSpot using an ephemeral HTTP reverse proxy (Pinggy).
- **Enriched Data Retrieval:** Fetches complete, up-to-date contact fields (`Name`, `Last Name`, `Email`, etc.) using HubSpot's API engine upon webhook triggering.
- **Data Normalization:** Employs n8n's native visual mapping engine (`Edit Fields`) to transform and flatten nested CRM payloads into standardized JSON documents without writing custom code.
- **Atomic MongoDB Upsert:** Performs clean upserts in MongoDB Atlas to avoid duplicate entries while maintaining updated records.
- **Multi-Channel Alerts:** Automatically dispatches instant confirmation emails via Gmail and operational notifications to Slack upon successful sync.

## Architecture & Technologies

- **n8n** (Self-hosted workflow automation via Docker)
- **Pinggy Tunnel** (Reverse proxy container for local webhook public exposure)
- **HubSpot Private App API** (CRM data source and webhook trigger)
- **MongoDB Atlas** (Cloud NoSQL database storage)
- **Gmail & Slack APIs** (Automated notification endpoints)
- **JavaScript / Node.js** (Payload transformation & data mapping)

## Repository Structure

```text
N8N-HUBSPOT-MONGODB-PIPELINE/
├── assets/
│   └── n8n-workflow-diagram.png
├── workflows/
│   └── n8n-hubspot-mongodb-pipeline.json
├── .env.example
├── .gitignore
├── docker-compose.yml
└── README.md
```

## Environment Variables Setup

Create a `.env` file in the root directory based on the `.env.example` template:

```env
# MongoDB Atlas Connection String
MONGO_CONNECTION_STRING=mongodb+srv://<username>:<password>@cluster.mongodb.net/<dbname>

# HubSpot Private App Access Token
HUBSPOT_API_KEY=pat-na1-your-hubspot-access-token-here
```

## How to Import and Run

To run this workflow in your local n8n instance:

1. **Start the Docker Stack:** Deploy the local environment containing both n8n and the Pinggy reverse proxy tunnel: `docker compose up -d`
2. **Retrieve the Webhook Public URL:** To get the active public HTTPS URL for your webhook, inspect the tunnel logs: `docker logs n8n-tunnel`
Copy the generated domain (e.g., https://xxxx.run.pinggy-free.link) and update your HubSpot App Webhook Target URL accordingly.
3. **Import Workflow into n8n:** Open your n8n editor, create a new workflow, click on **Settings** / **Import from File**, and select `workflows/n8n-hubspot-mongodb-pipeline.json` (or simply drag and drop the JSON file into the canvas).

## Core Normalization Logic (n8n Set Node)

The **Data: Map & Normalize Fields** node utilizes n8n's native expression mapping engine (`Manual Mapping` mode) to construct a clean JSON document from HubSpot's dynamic properties before persisting it into MongoDB Atlas:

| Target Field (MongoDB) | Expression / Source Field | Description |
| :--- | :--- | :--- |
| `hubspot_id` | `{{ $json.vid }}` | Unique HubSpot Contact Identifier |
| `name` | `{{ $json.properties.firstname.value }}` | Contact's first name |
| `lastname` | `{{ $json.properties.lastname.value }}` | Contact's last name |
| `email` | `{{ $json.properties.email.value }}` | Contact's primary email address |

> **Note:** Using n8n's built-in data transformation nodes avoids raw code maintenance and ensures lower latency during payload normalization.

---

## Technical Notes

- MongoDB Atlas Security: Requires `Use TLS` enabled in n8n's MongoDB credential settings and proper IP Access List rules configured in Atlas (`0.0.0.0/0` for dynamic local development).
- Ephemeral Tunneling: The free Pinggy tunnel instance renews its domain upon restart. Always verify the active subdomain via `docker logs n8n-tunnel` when re-testing local endpoints.