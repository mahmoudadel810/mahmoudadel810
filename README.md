<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0E5E57,100:1F3A5F&height=190&section=header&text=Mahmoud%20Adel%20Abdulwahab&fontSize=40&fontColor=FFFFFF&fontAlignY=36&desc=Software%20Engineer%20%C2%B7%20Backend%20%26%20AI%20Systems&descSize=17&descAlignY=58" width="100%" alt="Mahmoud Adel Abdulwahab, Software Engineer" />

<a href="https://github.com/mahmoudadel810">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=500&size=19&duration=3200&pause=900&color=14B8A6&center=true&vCenter=true&width=640&lines=Distributed+Node.js+%26+NestJS+backends;AI+agents%2C+RAG+and+tool+calling+in+production;Multi-tenant+SaaS+in+.NET%2C+Rust+and+TypeScript;Arabic-first+products+for+the+Gulf+and+Egypt" alt="What I build" />
</a>

<p>
  <a href="https://www.linkedin.com/in/mahmoud-adel--"><b>LinkedIn</b></a> &nbsp;·&nbsp;
  <a href="mailto:ma.adel.810@gmail.com"><b>ma.adel.810@gmail.com</b></a> &nbsp;·&nbsp;
  Riyadh, Saudi Arabia
</p>

</div>

## About me

I'm a backend-focused software engineer with three years of building server-side systems in **Node.js and TypeScript** (NestJS, Express). Day to day I work on a 50+ repository enterprise content platform: distributed microservices over NATS and ActiveMQ, Keycloak-based access control, workflow automation with Temporal and Camunda, and an AI assistant built from domain-scoped sub-agents.

Outside work I build complete products end to end, usually Arabic-first, always deployed, and tested properly.

```ts
const mahmoud = {
  focus: ['Backend architecture', 'AI agents & RAG', 'Multi-tenant SaaS'],
  languages: ['TypeScript', 'C#', 'Rust', 'Python', 'Go'],
  currently: 'Building production AI features: tool-calling agents, evals, human-in-the-loop',
  speaks: ['Arabic (native)', 'English (professional)'],
};
```

## Featured projects

<table>
<tr>
<td width="50%" valign="top">

### [Saknly](https://saknly-ruddy.vercel.app)
**AI-powered Arabic real estate marketplace**

A LangGraph tool-calling agent on Gemini with RAG search over listing embeddings, SSE streaming and human approval before it acts. Also AI pre-moderation of listings and semantic saved-search alerts on a RabbitMQ worker. 260+ live listings, 220+ API tests.

`Node.js` `Next.js 15` `LangChain` `LangGraph` `MongoDB` `RabbitMQ`

[Live](https://saknly-ruddy.vercel.app) · [API](https://github.com/mahmoudadel810/Saknly-server) · [Web](https://github.com/mahmoudadel810/Saknly-client)

</td>
<td width="50%" valign="top">

### [NexDesk](https://github.com/mahmoudadel810/nexdesk-api)
**Multi-tenant help desk & SLA management SaaS**

An SLA engine on business hours and holidays per workspace time zone, rule-based automation, email-to-ticket, real-time SignalR notifications and signed webhooks. Web and mobile clients; 450+ unit and integration tests.

`C#` `ASP.NET Core 10` `PostgreSQL` `Angular` `Flutter` `SignalR`

[API (live)](https://nexdesk-api.onrender.com/health) · [API](https://github.com/mahmoudadel810/nexdesk-api) · [Web](https://github.com/mahmoudadel810/nexdesk-web) · [Mobile](https://github.com/mahmoudadel810/nexdesk-mobile)

</td>
</tr>
<tr>
<td width="50%" valign="top">

### [Contora](https://contora-web.vercel.app)
**Multi-tenant document management system**

Organizations design their own document types in a drag-and-drop form builder and keep records with version history, check-out and trash. Strict tenant isolation, Arabic-aware search and Azure OpenAI extraction; 1,700+ tests.

`NestJS` `Angular` `MongoDB` `Azure OpenAI` `Docker`

[Live](https://contora-web.vercel.app) · [API](https://github.com/mahmoudadel810/contora-api) · [Web](https://github.com/mahmoudadel810/contora-web)

</td>
<td width="50%" valign="top">

### [Biblio](https://biblio-lms.pages.dev)
**Bilingual library management platform**

A Rust API with transactional loans, reservations and fines, role-based access, multi-branch transfers, procurement and inventory, plus a bilingual React front end. 105 integration tests on PostgreSQL.

`Rust` `Axum` `SQLx` `PostgreSQL` `React` `TypeScript`

[Live](https://biblio-lms.pages.dev) · [Web](https://github.com/mahmoudadel810/biblio-system-frontend) · API repo private

</td>
</tr>
<tr>
<td width="50%" valign="top">

### [Pionner](https://pionner-v21.vercel.app)
**Bilingual e-commerce store for Saudi Arabia**

RTL storefront with SAR pricing, search suggestions, cart, wishlist and Stripe checkout with webhooks, on an 80-endpoint REST API with an admin dashboard and sales analytics.

`React` `Tailwind` `Node.js` `MongoDB` `Stripe` `Redis`

[Live](https://pionner-v21.vercel.app) · [API](https://github.com/mahmoudadel810/Pionner-Server-Prod-V0.1) · [Web](https://github.com/mahmoudadel810/Pionner-EcommerceProject)

</td>
<td width="50%" valign="top">

### [Testly](https://testly-sand.vercel.app)
**Online examination platform**

Role-based exams for students, teachers and admins, with server-side grading that enforces time limits and never exposes answers to the client. Per-role dashboards with Redis caching.

`Node.js` `Angular 19` `NgRx` `MongoDB` `Redis`

[Live](https://testly-sand.vercel.app) · [API](https://github.com/mahmoudadel810/Testly-Server) · [Web](https://github.com/mahmoudadel810/Testly)

</td>
</tr>
</table>

<p align="center">
  Also: <a href="https://github.com/mahmoudadel810/rust-vs-node-benchmark"><b>rust-vs-node-benchmark</b></a>, the same REST service in Rust (axum) and Node.js, measured head to head (Rust served 2.3–3.4× the requests).
</p>

## Tech stack

| Area | Technologies |
|---|---|
| **Languages** | TypeScript, JavaScript, C#, Rust, Python, Go, Dart, SQL |
| **Backend** | Node.js, NestJS, Express, ASP.NET Core (.NET), Axum, REST, GraphQL, SSE, SignalR, microservices, event-driven architecture |
| **AI** | LangChain, LangGraph, Vercel AI SDK, Azure OpenAI, OpenAI, Anthropic Claude, Google Gemini, RAG and embeddings, tool calling, human-in-the-loop, LLM evals, MCP |
| **Frontend & mobile** | Angular (signals, zoneless), NgRx, React, Next.js, Flutter, Tailwind CSS, MUI, Arabic RTL |
| **Data** | MongoDB, PostgreSQL, MySQL, SQL Server, Redis, Elasticsearch, vector search |
| **Messaging & workflow** | NATS, ActiveMQ, RabbitMQ, Temporal, Camunda Zeebe (BPMN), Hangfire |
| **Identity & security** | Keycloak, OAuth 2.0, OpenID Connect, JWT, RBAC |
| **Cloud & DevOps** | AWS, Azure, Vercel, Render, Docker, Kubernetes, CI/CD, Nginx, Linux |
| **Testing** | Jest, Vitest, Supertest, xUnit, Testcontainers, Playwright |

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:1F3A5F,100:0E5E57&height=100&section=footer" width="100%" alt="" />
