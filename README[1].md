# Accessibility Baseline & Repository Architecture Audit

One-day internship task starter project.

## Audited website
National Portal of India – Services page: https://www.india.gov.in/services

## Important evidence note
This repository contains a **desk-review draft** based on the publicly visible page content and official Government of India website guidelines. It does **not** claim that Lighthouse or keyboard-only testing has already been run. Complete the marked evidence fields and add your own screenshots before submitting.

## Project structure
- `client/` – accessible frontend starter
- `server/` – Express API starter
- `docs/` – audit and architecture documentation
- `tests/` – starter test
- `screenshots/` – add Lighthouse and keyboard-navigation screenshots

## Requirements
- Node.js 18+
- npm

## Run
Open two terminals:

### API
```bash
cd server
npm install
npm run dev
```
API runs at http://localhost:4000

### Client
```bash
cd client
npm install
npm run dev
```
Client runs at http://localhost:5173

## Before submission
1. Run Chrome Lighthouse on the audited website and save the report/screenshot in `screenshots/`.
2. Perform a keyboard-only pass (Tab, Shift+Tab, Enter, Space) and record actual results in `docs/audit-report.md`.
3. Replace all `TO VERIFY` entries with observed evidence.
4. Push this folder to a public GitHub repository if the task requires a public repository.
