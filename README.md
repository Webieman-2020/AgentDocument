# DocIntelligence — Agentic AI Document Processing Platform

## Quick Start

### 1. Start the Backend
```bash
cd backend
npm start
# API runs on http://localhost:3001
```

### 2. Start the Frontend
```bash
cd frontend
npm run dev
# UI runs on http://localhost:3000
```

## Demo Accounts

| Role     | Email                  | Password      |
|----------|------------------------|---------------|
| Admin    | admin@docai.com        | admin123      |
| Operator | operator@docai.com     | operator123   |
| Reviewer | reviewer@docai.com     | reviewer123   |
| Viewer   | viewer@docai.com       | viewer123     |

## Features

- **Dashboard** — Real-time stats, upload zone, activity charts
- **Documents** — Grid/list view, search/filter, drag-and-drop upload
- **Document Detail** — Extracted fields with confidence scores, processing logs, exceptions
- **Workflows** — Visual pipeline builder with step canvas
- **Exceptions** — Manual review console with resolution workflow
- **Analytics** — Processing metrics, agent performance, charts
- **Audit Log** — Full compliance trail with CSV export
- **Users** — RBAC management (Admin only)

## Architecture

```
Frontend (React + Vite + Tailwind)  →  Backend (Express + WebSocket)
                                              ↓
                                    AI Agent Pipeline:
                                    Classifier → Extractor → Validator → Router
                                              ↓
                                    SQLite (sql.js, no native deps)
```

## Supported Document Types
- KYC / Identity documents
- Invoices
- Contracts
- Insurance Claims
- Receipts
