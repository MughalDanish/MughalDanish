<picture>
  <source media="(prefers-color-scheme: dark)" srcset="banner-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="banner-light.svg">
  <img src="banner-light.svg" alt="Muhammad Danish, Software Engineer | Backend Systems and Applied AI. A line diagram shows a client calling an API backed by Redis and PostgreSQL, with a real-time return path." width="100%">
</picture>

I build backend systems that people rely on every day: real-time messaging, access control, automation workflows and AI features, deployed and running in production. About 16 months of professional experience, most recently as an Associate Software Engineer at Mindstorm Studios. BS Computer Science, UET Lahore.

Open to backend and applied-AI engineering roles.

## Selected work

### Helio: customer support platform
An in-house support platform built to replace a third-party helpdesk across the studio's games, so support teams work in a tool shaped around their own workflow.

- NestJS backend with 220+ REST endpoints, plus real-time messaging over WebSockets and server-sent events.
- Role-based access control with CASL; Redis-backed features; PostgreSQL for storage.
- Automated ticket handling and resolution workflows, AI-assisted support replies, Slack and email integrations, HMAC-authenticated help-center embedding.
- Docker on AWS EC2 behind Nginx, shipped through CI/CD.
- In use across six workspaces with 10–15 agents each, handling roughly 1,000 tickets at peak releases.

`NestJS` `PostgreSQL` `Redis` `WebSockets` `AWS` `Docker`

*Proprietary work; no public repository.*

### ProGolf CMS: game configuration management
A backend-driven CMS for managing and publishing live game configuration, designed so a bad change is caught before it ships and can be traced afterwards.

- Versioned configuration with publishing workflows and full history.
- Schema validation on every change (Zod), with role-based permissions on who can edit and publish.
- A/B testing support and AI-assisted configuration review.
- Integrated with the game backend infrastructure.

`NestJS` `TypeScript` `PostgreSQL` `Drizzle ORM`

*Proprietary work; no public repository.*

### Canvas AI: website builder
A no-code platform that generates multi-page websites from a conversation, with live editing, Next.js code export and deployment. **Winner, ITECH 2025** (about 100 projects exhibited).

`Next.js` `TypeScript` `PostgreSQL` `LLMs` · [Live demo](https://asrar-iota.vercel.app/)

## Currently building

### Invoice Exception Desk
Invoice processing that catches mistakes before they reach the ledger. Built and tested on synthetic invoices; not deployed and not production software.

**Working today**
- Upload and deduplication, extraction (mock adapter by default, optional Gemini adapter), and deterministic rule checks.
- Human review: correct, revalidate, approve or reject, with an audit trail. Nothing posts automatically.
- Transactional ledger posting, a Next.js review dashboard, and an n8n intake workflow.

**Not yet done**
- Live-model extraction accuracy is unmeasured.
- Slack, Gmail and Telegram notifications are built but not verified against live accounts.
- No public deployment.

`FastAPI` `PostgreSQL` `Next.js` `n8n` · *Repository is private for now.*

## Core stack

- **Languages:** TypeScript, JavaScript, Python
- **Backend:** Node.js, NestJS, FastAPI, REST, WebSockets, Server-Sent Events
- **Data:** PostgreSQL, Redis, Drizzle ORM
- **Frontend:** Next.js, React
- **Infrastructure:** AWS (EC2, S3), Docker, Nginx, Git, CI/CD
- **Applied AI:** LLM integrations, AI-assisted business workflows, n8n

## Interests

Backend architecture, system design, distributed and event-driven systems, real-time infrastructure, database performance, cloud infrastructure, and applied AI that keeps a human in the loop.

## Contact

[LinkedIn](https://linkedin.com/in/muhammad-danish-54718a238)
