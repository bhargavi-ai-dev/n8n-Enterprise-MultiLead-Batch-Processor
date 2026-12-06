# Enterprise Multi-Lead Batch Processor & Modular CRM Router (n8n)

## 📌 Project Overview
An enterprise-grade, modular workflow automation built in **n8n** designed to ingest bulk JSON lead payloads, validate and score records using custom JavaScript, dynamically route leads across three distinct business tiers, and execute reusable sub-workflows to eliminate logic duplication.

## 🏗️ Architecture & Workflow Logic
1. **Batch Ingestion (`Webhook` / Trigger):** Receives bulk JSON arrays containing multiple incoming business leads.
2. **Array Decomposition (`Split Out` Node):** Splits nested JSON arrays (`body.leads`) into individual execution items for granular processing.
3. **Data Validation & Lead Scoring (`JavaScript Code` Node):**
   - Validates email formatting to prevent bad data from entering downstream CRM systems.
   - Scores leads based on budget thresholds and assigns dynamic routing tiers (`VIP`, `Standard`, or `Invalid`).
4. **3-Way Smart Routing (`Switch` Node):**
   - **VIP Tier (`>= $5,000`):** Triggers a reusable **Sub-workflow (`Execute Workflow`)** for immediate high-priority logging and escalation.
   - **Standard Tier (`< $5,000`):** Combines records back into a single consolidated daily digest payload using the **`Aggregate` Node** to prevent notification spam.
   - **Invalid Tier:** Quarantines malformed records with structured error reasons for data hygiene.

## 🛠️ Tech Stack & Advanced n8n Features Used
- **Platform:** n8n (Self-Hosted / Local Community Edition)
- **Data Transformation:** `Split Out`, `Aggregate`, `Switch`, `Edit Fields (Set)`
- **Custom Scripting:** JavaScript (`Code` Node with `.map()`, email validation, ISO timestamps)
- **Modular Architecture:** Parent-Child Sub-workflow execution (`Execute Workflow` & `Execute Workflow Trigger`)

## 🚀 How to Import & Run
1. Download `Enterprise_MultiLead_Batch_Processor.json` and `Child_Logger_Workflow.json` from this repository.
2. Open your n8n instance (`http://localhost:5678`) and import both workflows via **Menu (`...`) -> Import from File**.
3. Link `Child_Logger_Workflow` inside the `Execute Workflow` node of the main workflow and click **Execute Workflow**.
