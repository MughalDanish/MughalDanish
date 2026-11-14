<picture>
  <source media="(prefers-color-scheme: dark)" srcset="banner-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="banner-light.svg">
  <img src="banner-light.svg" alt="Muhammad Danish, Software Engineer | Backend Systems and Applied AI. A line diagram shows a client calling an API backed by Redis and PostgreSQL, with a real-time return path." width="100%">
</picture>

I build and run production backends. At Mindstorm Studios I built and own Helio, a multi-tenant support platform that replaced Helpshift across four live games, co-led the rebuild of the CMS that operators use to change and publish live game settings, and shipped server-side features for a live game on Nakama. 15+ months of professional experience as an Associate Software Engineer. BS Computer Science, UET Lahore (CGPA 3.67/4.00).

Open to backend and applied-AI engineering roles.

## Selected work

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="card-helio-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="card-helio-light.svg">
  <img src="card-helio-light.svg" alt="Helio, a multi-tenant customer support platform in production. 220+ REST endpoints, four live games, about 39 percent below the pricing of the vendor it replaced. NestJS, Next.js, PostgreSQL, Redis, BullMQ, Docker." width="100%">
</picture>

<details>
<summary>What I engineered</summary>

- **Full product ownership:** built Helio from backend to frontend as a complete in-house product, replacing Helpshift at running costs about 39% below its pricing.
- **Multi-tenant backend:** a 220+ endpoint REST API with workspace-scoped access controls and real-time messaging, including bot-to-human handoffs. Four live games, each a workspace of 10–15 agents, with about 1,000 tickets at release peaks.
- **Ticket assignment:** round-robin assignment over admin-defined priority lists, so tickets rotate only among the agents a workspace selects.
- **Support automation:** an SLA and rules engine that alerts assigned agents via Slack and email and closes tickets after 30 days without a player reply. Inactivity automation handles about 45% of monthly ticket closures.
- **AI support bot:** contributed to an n8n workflow that answers player questions from each workspace's knowledge base and escalates uncertain ones to human agents.
- **Delivery:** automated deploys to AWS EC2 on every merge to main (Docker Compose, Nginx), load-tested with k6 across about 5 workspaces with thousands of tickets each.
- Proprietary work, so there is no public repository.

</details>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="card-progolf-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="card-progolf-light.svg">
  <img src="card-progolf-light.svg" alt="ProGolf CMS, a live-publishing content platform in production. About 70 percent less manual verification per release, 23 AI-assisted pre-publish validators, version restore across about 25 modules. NestJS, Drizzle, PostgreSQL, Redis, Next.js." width="100%">
</picture>

<details>
<summary>What I engineered</summary>

- **CMS rebuild and live publishing:** co-led development of a new CMS from scratch with two teammates and owned the live publishing workflow, so operators change live game settings from an admin interface. Automated cross-module dependency checks cut manual verification time by about 70% per season release.
- **Release safeguards:** an AI-assisted pre-publish review with 23 validators prevents invalid configs from reaching live players. Fatal issues block the push, errors need an owner override, and a SHA-256 hash ties each review to the exact config published.
- **Version history and recovery:** versioned publish snapshots, and co-built reset-to-version across about 25 modules so operators can restore earlier configs.
- **A/B testing:** built Experiments, which lets operators run targeted configuration variants for chosen players and push them to the game server without code changes.
- **Publishing workflow:** bulk-push previews, push history, and dependency checks that block a push until every referenced item is live.
- **CMS frontend:** started the Next.js frontend and built its foundation: a reusable data table, permission-gated pages, and a server-action error pattern in every module.
- Proprietary work, so there is no public repository.

</details>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="card-gameserver-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="card-gameserver-light.svg">
  <img src="card-gameserver-light.svg" alt="ProGolf Game Server, live game backend features on Nakama. Inactivity deductions tested at about 10,000 players within the 25 second limit, and server-side blocking of cash play in restricted states. Nakama, TypeScript." width="100%">
</picture>

<details>
<summary>What I engineered</summary>

- **Inactivity deductions:** a module that charges the game wallets of players who have been away for a set period, after multiple warnings give them the chance to return. Operators set the schedule in the CMS and Nakama's tournament scheduler runs it. Tested with about 10,000 players within the 25-second limit.
- **Location compliance:** server-side blocking of cash play for players in restricted states, applied before any entry fee is charged on cash tournaments, 1v1 challenges and mini games.
- Proprietary work, so there is no public repository.

</details>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="card-canvas-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="card-canvas-light.svg">
  <img src="card-canvas-light.svg" alt="Canvas AI, an AI-powered no-code website builder. First place at the ITECH Project Exhibition 2025 among more than 100 projects. Next.js, TypeScript, PostgreSQL, Llama 3.2." width="100%">
</picture>

Conversational website generation, live editing, multi-page sites, Next.js code export and deployment. **1st place, ITECH Project Exhibition 2025**, among 100+ projects. [Live demo](https://asrar-iota.vercel.app/)

## Currently building

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="card-invoice-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="card-invoice-light.svg">
  <img src="card-invoice-light.svg" alt="Invoice Exception Desk, work in progress. Human review before posting, audit history, built on synthetic data and not deployed. FastAPI, PostgreSQL, Next.js, n8n." width="100%">
</picture>

Built and tested on synthetic invoices; not production software. The repository is private for now.

<details>
<summary>Working today and not yet done</summary>

**Working today**
- Upload and deduplication, extraction (mock adapter by default, optional Gemini adapter), and deterministic rule checks.
- Review flow: correct, revalidate, approve or reject, with an audit trail. Transactional ledger posting, a Next.js dashboard, and an n8n intake workflow.

**Not yet done**
- Live-model extraction accuracy is unmeasured.
- Slack, Gmail and Telegram notifications are built but not verified against live accounts.
- No public deployment.

</details>

## Core stack

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="stack-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="stack-light.svg">
  <img src="stack-light.svg" alt="Core stack. Languages: TypeScript, JavaScript, SQL, Python. Backend: Node.js, NestJS, FastAPI, REST, WebSockets, Webhooks, Nakama. Patterns: multi-tenant architecture, RBAC with CASL, BullMQ queues, Zod validation. Data: PostgreSQL, Redis, Drizzle ORM. Frontend: Next.js, React. Infrastructure: AWS EC2, Docker, Nginx, GitHub Actions, k6 load testing. Applied AI: LLM integrations, AI-assisted review, n8n workflows." width="100%">
</picture>

## Interests

Backend architecture, system design, distributed and event-driven systems, real-time infrastructure, database performance, cloud infrastructure, and applied AI that keeps a human in the loop.

## Contact

[LinkedIn](https://linkedin.com/in/muhammad-danish-54718a238)
