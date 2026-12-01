# Group-7
Final Project - Subscription Tracker

Project Purpose:
   - A responsive full-stack FinTech web application that normalizes recurring subscription costs across diverse billing frequencies to track annualized cash outflows and calculate reclaimed annual savings from currently canceled services. The application solves the problem of users underestimating their total annual subscription spend by providing immediate visibility into active annual financial drain, and helps users reclaim lost cash flow by quantifying the exact savings of canceling specific services.

Essential Features:
  - Subscription creation modal with strict input validation.
  - Server-side financial calculation converting varied billing cycles into standardized annual and monthly costs.
  - Lifecycle controls via PATCH (status toggle), PUT (edit), and DELETE (removal).
  - Real-time dashboard metric cards displaying active annual outflows, monthly equivalent, total projected savings, and active subscriptions.
  - Filter subscriptions on the dashboard by tag (e.g., Entertainment, Fitness, Other).

Member Responsibilities:
  - Remington Budzinski: Lead on Initial Repo Setup & Database Schema; Supporting on Frontend Dashboard & Modal UI.
  - Brendan Fuller: Lead on Full Stack Integration & Testing; Supporting on Initial Repo Setup & Database Schema.
  - Shena Parks: Lead on API Endpoints (GET, POST); Supporting on Financial Logic & Status Toggle.
  - Pushpa Rathina: Lead on Financial Logic & Status Toggle; Supporting on API Endpoints (GET, POST).
  - Ivette Touzalin-Awadallah: Lead on Frontend Dashboard & Modal UI; Supporting on Full Stack Integration & Testing.

  ## Setup and Running Locally

Requirements: Node.js 22 (run `nvm use` if you have nvm) and npm.

1. Install dependencies:
   `npm install`
2. Create your local environment file:
   - Mac/Linux: `cp .env.example .env`
   - Windows (PowerShell): `Copy-Item .env.example .env`
3. (Optional) Load fictional sample data and start the server:
   `npm run seed`
   Warning: this deletes all existing subscriptions and reloads the sample records.
4. Start the server:
   `npm start`
5. Open http://localhost:3000 in your browser. Press Ctrl+C in the terminal to stop the server.

## Running the Tests

Run the automated tests (12 validation unit tests and 32 end-to-end API tests) with:

`npm test`

The tests start their own server on a temporary database, so they do not change your local data. Use Node.js 22; `npm install` fails on newer Node versions that `better-sqlite3` does not yet support.

Test inputs, expected and observed results, and screenshots are recorded in [test-report.md](test-report.md).

The SQLite database is created automatically in `data/` on first start.
Do not commit `.env`, `node_modules/`, or files in `data/`.
  
