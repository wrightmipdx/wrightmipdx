# Michael Wright

Analyst who builds AI-native finance and analytics tools with Claude. More than 15 years in financial analysis, business systems analysis and running my own businesses. Portland, Oregon.

Since November 2025 I have worked mainly on agentic development: Claude agents, skills and workflows on Supabase/Postgres, built in Claude Code. I start from the decision a number should drive, and I test AI output against known answers before anyone relies on it.

---

## Projects

### ReportMe: sales analytics for beverage producers
Producers upload messy distributor exports and get clean reports, plus a Claude agent that answers questions about their sales in plain English.

- **Agent:** Claude tool-using agent over the reporting database. Starts on Haiku and moves to Sonnet for harder questions. Hard limits on steps, tokens and response time. Usage is logged per customer.
- **Data:** Supabase/Postgres with row-level security, reporting functions and 67 schema migrations. Joins exports from many distributors into one model.
- **Metrics:** velocity, reorder rate, lost accounts, points of distribution, brand health.
- **Stack:** FastAPI, React, Supabase/Postgres, Stripe.
- Code is private. [Walkthrough with screenshots (PDF)](reportme-overview.pdf)

### KanriWorks: production and inventory management for beverage producers
- Lot tracking, MRP, production scheduling, landed cost, cost of goods manufactured, and margin analysis by item, batch and order.
- QuickBooks Online integration.
- **AI management narratives:** Claude writes current status, opportunities, risks and recommended actions from the operating data, in three report formats, with caching and token logging.
- **Stack:** React, TypeScript, Supabase (Postgres, edge functions, row-level security).
- Code is private.

### Harbor: retirement decision calculators
[harborcalc.com](https://harborcalc.com) is live and free. It has calculators for Roth conversions, Social Security timing, drawdown and retirement tax. Each tool gives a verdict and shows how sensitive that verdict is to its assumptions. More than 2,000 automated tests.

### cc-supervisor-framework: structured agent work in Claude Code
[Repository](https://github.com/wrightmipdx/cc-supervisor-framework)

A supervisor model keeps the judgment calls. Tiered agents do search, building and review in separate contexts. It has 10 on-demand skills, 7 hooks, an on-disk task ledger, an acceptance gate and 207 hook test cases.

### LCM-1: teaching a small model to think
Self-directed research. Can a small model learn to reason one step at a time, and keep working on problems longer than any it trained on?

- Trained on scenarios with 2 to 6 events. Tested on scenarios with 8 to 16.
- A standard transformer got 20% of the long scenarios fully right. My combined design got 96%.
- That design came from two ideas that looked like failures on their own. Each one fixed a different weakness.
- Code is private. [Two-page summary (PDF)](lcm-1-summary.pdf)

---

## How I work

- **Ask why before moving on.** A disappointing result is a question, not a verdict.
- **Compare against a baseline first.** Every idea is measured against a standard approach under the same conditions.
- **Change one thing at a time.** Write down the target before each experiment.
- **Mind the cost.** Pick the cheapest model or machine that gives the right answer.
- **Work with AI as a team.** I set the questions, the direction and the judgment calls. Agents write specifications, code and reviews under that direction.

---

## Contact

[LinkedIn](https://linkedin.com/in/michael-ramsay-wright) · wrightmi@gmail.com
