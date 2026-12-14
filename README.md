# ApexGear Support RAG Agent

An AI customer support automation built in **n8n** powered by **Claude Sonnet 4.6**, **RAG (Retrieval-Augmented Generation)**, **Google Sheets**, and **Slack**.

## Overview

The workflow decouples policy knowledge ingestion from live customer support execution and human escalation:

1. **Knowledge Ingestion (`1. Knowledge Ingestion`):** Triggered manually (`Manual Trigger - Load Policies`), builds the ApexGear Store policy handbook (`Build Policies Text`), and inserts it into an in-memory Vector Store (`vector_store_key`) using OpenAI embeddings.
2. **AI Support Agent (`2. AI Support Agent`):** Uses **Claude Sonnet 4.6** with session memory (`Memory - Support Session`, window of 10 messages) to answer policy questions via `Vector Store Tool - Policies` and look up live orders by `order_id` in `Google Sheets Tool - Orders`.
3. **Human Escalation (`3. Human Escalation`):** Uses `Slack Tool - Escalation` to send structured escalation alerts to `#support-escalations2` when a customer reports a damaged/missing/wrong item, needs a policy exception, or requests human support.

## Live Demo

Watch the end-to-end walkthrough (policy ingestion, RAG policy lookup, live order check, and Slack escalation):

- **Demo Video:** `[YOUR_VIDEO_URL]`

## Repository Contents

- `05 Apexgear-support-rag-agent.json` — Exported n8n workflow definition.
- `01 Workflow-overview.png` — Full n8n workflow canvas across ingestion, support agent, and escalation blocks.
- `02 Rag-policy-chat.webp` — Web chat response grounded in the return/refund policy handbook.
- `03 Order-lookup-chat.webp` — Live order lookup for `ORD-1001` (*Sarah Jenkins*, *Pro Pulse Smart Watch*) and execution logs.
- `04 Slack-escalation.png` — Escalation notification posted to `#support-escalations2`.

## Screenshots

### Workflow Architecture
![Workflow Overview](./01%20Workflow-overview.png)

### RAG Policy Lookup
![RAG Policy Chat](./02%20Rag-policy-chat.webp)

### Live Order Lookup & Execution Logs (`ORD-1001`)
![Order Lookup Chat](./03%20Order-lookup-chat.webp)

### Automated Slack Escalation (`#support-escalations2`)
![Slack Escalation](./04%20Slack-escalation.png)

## Tech Stack

- **Workflow Orchestration:** n8n
- **LLM:** Anthropic Claude (`claude-sonnet-4-6`)
- **Embeddings & Vector Store:** OpenAI Embeddings + n8n In-Memory Vector Store (`vector_store_key`)
- **Session Memory:** n8n Window Buffer Memory (`contextWindowLength: 10`)
- **Order Data Source:** Google Sheets (`order_id` lookup)
- **Escalation Notifications:** Slack (`#support-escalations2`)

## Setup & Usage

1. Import `05 Apexgear-support-rag-agent.json` into your n8n instance.
2. Connect your credentials for **Anthropic**, **OpenAI** (embeddings), **Google Sheets**, and **Slack**.
3. Run the **Knowledge Ingestion** branch manually (`Manual Trigger - Load Policies`) to populate the policy Vector Store.
4. Open **Web Chat - Customer Support** to test policy questions and order lookups (such as `ORD-1001`).
