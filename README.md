# HubSpot to MongoDB Integration - n8n Workflow

<!-- ![n8n Workflow Diagram](assets/n8n_workflow_diagram.png) -->

Automated CRM integration workflow built in n8n. It dynamically listens to HubSpot webhook events, normalizes and cleans incoming contact or deal data payloads using native JavaScript, and synchronizes the records into a cloud-hosted MongoDB Atlas database.

## Business Problem

In modern sales and marketing operations, customer relationship management (CRM) data needs to be readily available across specialized microservices, custom web stores, or proprietary analytics dashboards. Relying on manual exports or delayed synchronization leads to operational inefficiencies.

This disconnect leads to:

- **Data Silos:** Critical customer updates or closed-won deals in HubSpot are not reflected instantly in internal application databases.
- **Operational Delays:** Lack of real-time pipeline visibility across external backend engineering services.
- **Scalability Bottlenecks:** API rate limits or messy payload structures when trying to read raw data directly from external platforms.

## Features

- **Real-Time Event Ingestion:** Captures instant updates (such as contact creation or property changes) directly from HubSpot via a webhook trigger.
- **Data Payload Normalization:** Uses a native JavaScript code stage to map, filter, and flatten deeply-nested JSON properties into standardized object structures.
- **Secure Cloud Persistence:** Efficiently handles connections to MongoDB Atlas via secure TLS/SSL protocols to insert or update operational records.
- **NoSQL Schema Adaptability:** Dynamically initializes and updates target database collections automatically upon data insertion without rigid relational constraints.

## Architecture & Technologies

- **n8n** (Self-hosted via Docker)
- **JavaScript** (Native engine for payload cleaning and mapping)
- **HubSpot API** (CRM data engine)
- **MongoDB Atlas** (Cloud NoSQL database storage)

## Environment Variables Setup

Create a `.env` file in the root directory based on the `.env.example` template:

```env
N8N_ENCRYPTION_KEY=your_secure_encryption_key
MONGO_CONNECTION_STRING=mongodb+srv://<username>:<password>@cluster...
HUBSPOT_API_KEY=your_hubspot_private_app_token
```

## How to Import and Run

To run this workflow in your local n8n instance:

1. **Download the JSON:** Download the `hubspot_to_mongodb_sync.json` file from the `workflows/` folder once finalized.
2. **Import into n8n:** Open your n8n editor, create a new workflow, and click on **Import from File** (or simply drag and drop the JSON file into the canvas).
3. **Configure Credentials:** Set up your credentials for MongoDB (using Connection String with TLS enabled) and your HubSpot Private App token.
4. **Test:** Trigger a test payload from your CRM or execute the workflow manually to establish your first automated collection entry.

## Core Normalization Logic (JavaScript)

_Note: This section will be populated with the final payload mapping script once the exact HubSpot incoming keys are analyzed during development._

---

## Technical Notes

- The workflow requires the `Use TLS` option to be enabled in n8n's MongoDB credential settings to comply with MongoDB Atlas cloud security requirements.
- Network access requires your environment's gateway to be properly whitelisted or configured via an open inbound policy (`0.0.0.0/0`) within the Atlas Network Access panel during development phases.
