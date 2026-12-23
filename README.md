# Thesaurus CM Finances (v1)

> **Status: Superseded by [`cm-finance-hub`](https://github.com/e-gyan/cm-finance-hub)**  
> This repository preserves the initial v1 client-side architecture of **Thesaurus CM Finances**. Active development, multi-device PWA support, Node.js REST API + SQLite WAL fallback, and hardened Firestore security rules live in **[`e-gyan/cm-finance-hub`](https://github.com/e-gyan/cm-finance-hub)**.

---

## Overview

Thesaurus CM Finances (v1) is an interactive accounting web application built for a Children's Ministry treasury team to record income, expenses, and transfers, generate executive financial summaries, and share structured updates via WhatsApp, PDF, and Excel.

## Core Modules

- **Overview (`components/Overview.tsx`):** Real-time balance summary, cashflow charts (`recharts`), and key treasury metrics.
- **Transactions (`components/Transactions.tsx`):** Income, expenditure, and inter-account transfer ledger management.
- **Reports (`components/Reports.tsx`):** Automated financial reporting with PDF (`jspdf`), Excel (`xlsx`), and formatted WhatsApp message generation.
- **AI Financial Assistant (`components/ChatAssistant.tsx`):** Gemini-powered (`@google/genai`) conversational helper for querying financial summaries.
- **Auth & Cloud Sync (`auth.ts`, `driveSync.ts`, `components/Login.tsx`):** Firebase authentication and Google Drive spreadsheet synchronization.

## Tech Stack

- React 19, TypeScript, Vite 6
- Firebase (`firebase`), Google GenAI (`@google/genai`)
- Recharts, jsPDF, SheetJS (`xlsx`), Lucide Icons

## Run Locally

1. Install dependencies:
   ```bash
   npm install
   ```
2. Set `GEMINI_API_KEY` in `.env.local`.
3. Start the dev server:
   ```bash
   npm run dev
   ```

For the latest production architecture (v3+), see **[`e-gyan/cm-finance-hub`](https://github.com/e-gyan/cm-finance-hub)**.
