# AI Email & Order Data Extractor

[![Node.js](https://img.shields.io/badge/Node.js-339933?logo=node.js&logoColor=white)](https://nodejs.org/)
[![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![Express](https://img.shields.io/badge/Express.js-000000?logo=express&logoColor=white)](https://expressjs.com/)
[![LLM](https://img.shields.io/badge/LLM-Powered-8A2BE2)]()
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](./LICENSE)

An **event-driven pipeline** that turns messy, unstructured B2B inquiry and quotation emails into clean, validated structured data — automatically, in real time. Replaces manual order-entry by reading incoming emails and extracting **SKUs, quantities and pricing** into a validated JSON schema.

> Handles **500+ emails/day** with **94% parsing accuracy**, eliminating ~80% of manual data entry.

---

## 🎯 The Problem

B2B sales teams receive hundreds of inquiry and quotation emails daily — all in free-form text. Manually reading each one and keying the order details into a system is slow and error-prone. This project automates that end to end.

---

## ⚙️ How It Works

```mermaid
flowchart LR
    A[Incoming Email] -->|Gmail API push| B[Webhook Listener]
    B --> C[Ingestion Queue]
    C --> D[LLM Prompt Chains]
    D --> E[JSON Schema Validation]
    E --> F[(SQL Database)]
    E -->|on failure| G[Review / Retry]
```

1. **Capture** — Gmail API + Webhooks notify the service the moment a new email arrives (push, not polling).
2. **Ingest** — each email is queued for processing (event-driven, so bursts are handled gracefully).
3. **Extract** — LLM prompt chains parse the raw email body into a structured JSON schema (SKUs, quantities, pricing).
4. **Validate** — the output is validated against a strict schema before it's trusted.
5. **Store** — validated records are written to SQL; anything that fails validation is flagged for review/retry.

---

## ✨ Features

- **Real-time ingestion** via Gmail API push notifications + webhooks (no polling delay).
- **Event-driven architecture** — scales to 500+ emails/day without blocking.
- **LLM prompt chains** — multi-step prompting to reliably extract structured fields from free text.
- **Schema validation** — every extraction is validated before it's persisted (94% parsing accuracy).
- **Idempotent processing** — duplicate webhook deliveries don't create duplicate records.
- **Failure handling** — low-confidence or malformed extractions are routed for review instead of silently dropped.

---

## 🛠️ Tech Stack

| Layer | Technology |
|-------|-----------|
| Runtime | Node.js |
| Language | TypeScript |
| API / Server | Express.js |
| Email ingestion | Gmail API + Webhooks |
| Extraction | LLM prompt chains ([e.g., OpenAI GPT-4 / your provider]) |
| Validation | [e.g., Zod / JSON Schema] |
| Storage | SQL ([MySQL / PostgreSQL]) |

---

## 🚀 Getting Started

### Prerequisites
- Node.js >= 18
- A SQL database (MySQL/PostgreSQL)
- Google Cloud project with the **Gmail API** enabled (OAuth credentials)
- An LLM provider API key

### Installation

```bash
git clone https://github.com/amit-vis/ai-email-order-extractor.git
cd ai-email-order-extractor

npm install
npm run dev
```

### Environment variables

```env
# Server
PORT=8000

# Gmail API (OAuth)
GMAIL_CLIENT_ID=
GMAIL_CLIENT_SECRET=
GMAIL_REFRESH_TOKEN=
GMAIL_WEBHOOK_SECRET=

# LLM
LLM_API_KEY=
LLM_MODEL=[e.g., gpt-4o-mini]

# Database
DATABASE_URL=
```

> ⚠️ **Never commit real credentials.** Keep `.env` in `.gitignore`. If any key was ever committed, rotate it before making the repo public (it stays in git history otherwise).

---

## 📁 Project Structure

```
ai-email-order-extractor/
├── src/
│   ├── routes/            # Express routes (webhook endpoint, etc.)
│   ├── controllers/       # Request handlers
│   ├── services/
│   │   ├── gmail/         # Gmail API + webhook handling
│   │   ├── llm/           # Prompt chains & extraction logic
│   │   └── validation/    # JSON schema validation
│   ├── models/            # SQL models / queries
│   └── index.ts           # App entry
└── ...
```

> _Adjust to match your actual structure._

---

## 📊 Accuracy

Parsing accuracy is measured against a labeled set of real emails by comparing extracted fields (SKU, quantity, price) to the ground-truth values — currently **~94%**. Emails below a confidence threshold or failing schema validation are routed to manual review rather than stored blindly.

---

## 🔐 A Note on Data & Privacy

This pipeline processes business email content through an LLM. In production, ensure compliance with your provider's data-handling terms and your organization's privacy requirements before sending real customer data.

---

## 👤 Author

**Amit Vishwakarma** — Full Stack Software Engineer
[LinkedIn](https://linkedin.com/in/amit-vishwakarma-208583137) · [GitHub](https://github.com/amit-vis)

---

## 📄 License

MIT License — see [LICENSE](./LICENSE).