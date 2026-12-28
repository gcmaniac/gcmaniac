# Aenurofiq — Finance Systems, Multi-Unit ERP & Applied AI Architect

15+ years building accounting controls, multi-tenant ERP platforms, and production AI workflows (B.Sc. Electrical Engineering, Universitas Gadjah Mada).

- **Portfolio & Case Studies:** [asamdb.com/portfolio.html](https://asamdb.com/portfolio.html)
- **ERP & Accounting Walkthrough Video:** [youtu.be/HxCdlWPBNX4](https://youtu.be/HxCdlWPBNX4)
- **Live ERP Sandbox:** [management.asamdb.com](https://management.asamdb.com) *(demo login & 2-minute tour on the portfolio page)*
- **LinkedIn:** [linkedin.com/in/aenurofiq](https://linkedin.com/in/aenurofiq)
- **Email:** `a3nurofiq@gmail.com` · Bekasi, Indonesia (Remote APAC & Global)

---

## 3 Signature Financial Controls in Production

1. **Raw Bank Statement → Automated Journal Entries**
   Parses raw bank statements, classifies GL accounts from 2-year historical ledger patterns (`MIN_SCORE_AUTO = 70`), links bank credits to receivables/payments, and detects bank reversals before posting.
2. **Controlled Mass Edit (`pos` / `acc_code`) with Dual Integrity Checks**
   Accelerates month-end reclassification and COA cleanup while enforcing deterministic **Journal vs. Bank Statement tie-outs (`variance = 0`)** plus **AI Balance Sheet continuity scans** across every balance-sheet account.
3. **Multi-Unit Financial Consolidation at 100% Parity**
   Consolidated 7 independent operating units into 66 composite-key `(id, dept)` tables — A/B audited at **100% financial parity** across **Rp 15.70B+** balance sheet and **24,904** journal entries with **0 cross-unit leaks**.

---

## Selected Systems & Repositories

| System | Scope & Verified Impact | Stack |
| --- | --- | --- |
| **AsamDB Multi-Tenant ERP** (`management.asamdb.com`) | 78 controllers, 46 models, 5 verticals (`basic`, `sekolah`, `laz`, `retail`, `pabrik`), offline-first POS PWA, Shopee v2 HMAC-SHA256 webhooks, WhatsApp RAG bot (`>= 0.60` confidence gating) | Laravel 12, PHP 8.2+, MySQL, IndexedDB, OpenAI/Gemini/Groq |
| **YNI 7-Unit Financial Suite** | 380 PHP modules, 288 COA accounts, 13-point H-1 monthly audit checklist, 4-tool HITL Agentic AI Co-Pilot with read-only SQL firewall | PHP 8, MariaDB, Python, Playwright |
| **Mini Market Retail BI** | 267 PHP modules, 13-column daily/monthly profitability, QRIS vs. bank reconciliation, 3-tier RBAC AI assistant | PHP 8, MariaDB, Chart.js, PhpSpreadsheet |
| **Applied AI & Systems Tools** | `wa-ocr-system` (receipt OCR → ledger with SHA-256 deduplication), `mpwa` multi-device WhatsApp gateway, `win10-file-mod` (pure C99 Windows CNG `AES-256-GCM`) | Python, TypeScript, Node.js, SQLite, C99 |

---

## Core Technical Stack

- **Finance & ERP:** Multi-unit consolidation, COA governance, Bank-to-GL automation, moving-average & split-weight COGS, AP/AR & consignment accounting, audit reconciliation
- **Backend & Data:** Laravel 12, PHP 8, Python 3, TypeScript / Node.js, MySQL / MariaDB (triggers, composite keys), SQLite, REST API Gateways
- **Applied AI & Systems:** RAG with confidence gating, HITL SQL agents, OpenAI / Gemini / Claude / Groq / OpenRouter failover pipelines, OCR workers, C99 / Windows CNG
