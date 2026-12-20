<h1 align="center">Vignesh Gopikrishnan</h1>

<h3 align="center">Software Engineer · AI Infrastructure · Open Source Maintainer</h3>

<p align="center">
  I build developer infrastructure, reliable AI agents, and full-stack products.<br>
  Based in Bengaluru, India · MCA graduate · Open to software engineering opportunities
</p>

<p align="center">
  <a href="https://www.vignxsh.dev"><img alt="Portfolio" src="https://img.shields.io/badge/Portfolio-111827?style=flat-square&logo=vercel&logoColor=white"></a>
  <a href="https://www.linkedin.com/in/vigneshgopikrishnan/"><img alt="LinkedIn" src="https://img.shields.io/badge/LinkedIn-0A66C2?style=flat-square&logo=linkedin&logoColor=white"></a>
  <a href="https://x.com/Vignesh7123"><img alt="X" src="https://img.shields.io/badge/X-111827?style=flat-square&logo=x&logoColor=white"></a>
  <a href="mailto:vigneshgopikrishnan.7@gmail.com"><img alt="Email" src="https://img.shields.io/badge/Email-111827?style=flat-square&logo=gmail&logoColor=white"></a>
</p>

<p align="center">
  <a href="https://github.com/pulls?q=is%3Apr+is%3Amerged+author%3A7vignesh+-user%3A7vignesh"><img alt="57 external merged pull requests as of December 2026" src="https://img.shields.io/badge/57-external_merged_PRs-167D5A?style=flat-square"></a>
  <a href="https://www.npmjs.com/package/fossel"><img alt="Fossel npm weekly downloads" src="https://img.shields.io/npm/dw/fossel?style=flat-square&label=Fossel%20weekly%20downloads&color=167D5A"></a>
  <a href="https://github.com/7vignesh/fossel"><img alt="Fossel repository" src="https://img.shields.io/github/stars/7vignesh/fossel?style=flat-square&label=Fossel%20stars&color=475569"></a>
</p>

---

## About me

I'm a software engineer working at the intersection of backend systems, AI infrastructure and product engineering. I take projects from architecture and implementation through testing, deployment, documentation, and maintenance.

My current focus is making AI coding agents more reliable: giving them persistent project memory, helping them understand codebases efficiently, enforcing evidence-based execution, and investigating failures that traditional observability misses.

- Creator and primary maintainer of **[Fossel](https://fossel.app)**, an open-source memory and context layer for AI coding agents.
- Contributor to AgentField, OpenSRE and CodeAF across SDKs, control planes, observability, security, and reliability.
- I build CLI tools, MCP servers, backend services, distributed-system components, and full-stack web applications.
- Interested in full-stack, backend, AI infrastructure, and developer-tooling engineering roles.

## Flagship project

### [Fossel](https://github.com/7vignesh/fossel) — Local-first memory infrastructure for AI coding agents

<p>
  <a href="https://www.npmjs.com/package/fossel"><img alt="Fossel npm version" src="https://img.shields.io/npm/v/fossel?style=flat-square&color=167D5A&logo=npm"></a>
  <a href="https://github.com/7vignesh/fossel/actions/workflows/ci.yml"><img alt="Fossel CI" src="https://img.shields.io/github/actions/workflow/status/7vignesh/fossel/ci.yml?branch=main&style=flat-square&label=CI"></a>
  <a href="https://github.com/7vignesh/fossel"><img alt="MIT license" src="https://img.shields.io/github/license/7vignesh/fossel?style=flat-square"></a>
</p>

Coding agents shouldn't have to relearn a repository's conventions, fixes, decisions and context every time a new session starts. Fossel stores that knowledge locally and retrieves relevant memories across sessions and tools, without requiring a cloud account.

- **Retrieval:** SQLite FTS5, entity matching, optional vector retrieval and reciprocal rank fusion.
- **Memory lifecycle:** deduplication, contradiction flags, stale-reference detection, project scoping, and session handoffs.
- **Developer experience:** CLI onboarding, diagnostics, MCP tools and lifecycle-hook integrations for Claude Code, Codex CLI, Pi, Cursor and other clients.
- **Engineering:** reproducible benchmarks, cross-platform CI, regression tests, npm releases and public documentation.

| Committed benchmark | Result |
| :--- | ---: |
| Retrieval hit@5 (33 queries, 45 memories; default FTS5) | **93.9%** |
| Median FTS query latency (1,000 memories) | **0.76 ms** |
| FTS index build (1,000 memories) | **88 ms** |

<sub>Measured on the repository's documented benchmark workloads and hardware; not a universal performance guarantee. See the <a href="https://github.com/7vignesh/fossel#benchmarks">benchmark methodology and limitations</a>.</sub>

**TypeScript · Node.js · SQLite · FTS5 · MCP · CLI · GitHub Actions**

[Website](https://fossel.app) · [Source code](https://github.com/7vignesh/fossel) · [Documentation](https://fossel.app/docs/) · [npm](https://www.npmjs.com/package/fossel)

## Selected engineering projects

### AI infrastructure & developer tools

| Project | What it does |
| :--- | :--- |
| **[Context Autopsy](https://github.com/7vignesh/context-autopsy)** | Forensic debugger for silent AI agent failures. Captures context and tool execution, runs controlled counterfactual replays, separates operational and semantic outcomes, and traces investigations with Sentry. Built for the Sentry Agent Tracing Challenge. **[Demo (simulated data)](https://7vignesh.github.io/context-autopsy/)** |
| **[Skannr](https://github.com/7vignesh/skannr)** | Code intelligence CLI and MCP server. Multi-language structural skeletons, symbol-level reads, hybrid retrieval, and pre-commit review tooling. **[npm](https://www.npmjs.com/package/skannr)** |
| **[SpecTruth](https://github.com/7vignesh/spectruth)** | Deterministic spec-conformance auditor for Kiro workflows. Checks agent completion claims against acceptance criteria and static evidence. **[npm](https://www.npmjs.com/package/spectruth)** |
| **[loop-engine](https://github.com/7vignesh/loop-engine)** | LLM-free execution infrastructure for coding agents: dependency-ordered milestones, real test and lint gates, iteration limits and durable SQLite state. |
| **[StackForge](https://github.com/7vignesh/stackforge)** | Multi-stage LLM orchestration that turns product ideas into full-stack architectural blueprints, data models, API contracts and optional source files, with SSE progress streaming. **[Demo](https://stackforge-web.vercel.app)** |

### Backend systems & full-stack products

| Project | What it does |
| :--- | :--- |
| **[PgPulse](https://github.com/7vignesh/pgpulse)** | Multi-tenant API analytics backend on PostgreSQL 16, using row-level security, partitioning, lag-aware read replicas, PgBouncer and incremental rollups. |
| **[landlord.exe](https://github.com/7vignesh/landlord.exe)** | AWS Amplify rental evidence platform with client-side SHA-256 fingerprints, tamper-evident records, deterministic deduction checks and independently verifiable evidence bundles. Built for the AWS Amplify Your Ideas challenge. **[Live app](https://handoverproof.amplify.app)** |
| **[Folio](https://github.com/7vignesh/folio)** | Privacy-oriented browser PDF workspace for document viewing, annotation, forms, merging and splitting; no backend required by default. |
| **[Trace AI](https://github.com/7vignesh/Trace_AI)** | AI-powered code execution explainer with line-by-line visualization, built with Bun, Hono, React and Turborepo. |
| **[MedXplain](https://github.com/7vignesh/medxplain)** | Educational medical-report explanation prototype with asynchronous analysis jobs, a modular AI pipeline, structured explanations and simulated analysis components. |

[Explore all repositories →](https://github.com/7vignesh?tab=repositories)

## Open-source contributions

**57 external merged pull requests found on GitHub as of December 2026**, including 56 across AgentField, OpenSRE and CodeAF. I contribute to existing codebases as well as maintaining my own projects.

| Project | Merged PRs | Engineering areas |
| :--- | ---: | :--- |
| [AgentField](https://github.com/Agent-Field/agentfield/pulls?q=is%3Apr+is%3Amerged+author%3A7vignesh) | **37** | Go/Python/TypeScript SDKs, agent execution, control plane, storage, security and reliability |
| [OpenSRE](https://github.com/Tracer-Cloud/opensre/pulls?q=is%3Apr+is%3Amerged+author%3A7vignesh) | **12** | Agentic observability, integrations, scheduled messaging, tooling and tests |
| [CodeAF](https://github.com/Agent-Field/CodeAF/pulls?q=is%3Apr+is%3Amerged+author%3A7vignesh) | **7** | Agent permissions, session isolation, tool approvals and spending guardrails |

<details>
<summary><b>Selected merged contributions — implementation evidence</b></summary>

| Area | Pull request |
| :--- | :--- |
| Multi-language SDKs | [AgentField #1092](https://github.com/Agent-Field/agentfield/pull/1092) — configurable prompt templates across Python, TypeScript and Go |
| Provider integrations | [AgentField #1057](https://github.com/Agent-Field/agentfield/pull/1057) — Cursor CLI harness provider for the Go SDK |
| Reliability | [AgentField #1009](https://github.com/Agent-Field/agentfield/pull/1009) — AI rate limiter with backoff and circuit breaker |
| Concurrency | [AgentField #799](https://github.com/Agent-Field/agentfield/pull/799) — resolve Python ResultCache cross-loop deadlock |
| Storage | [AgentField #996](https://github.com/Agent-Field/agentfield/pull/996) — avoid disk payload writes in PostgreSQL storage mode |
| Security | [AgentField #790](https://github.com/Agent-Field/agentfield/pull/790) — SSRF protection for approval callbacks |
| Webhooks | [AgentField #717](https://github.com/Agent-Field/agentfield/pull/717) — timestamp freshness checks against replay attacks |
| Lifecycle | [AgentField #715](https://github.com/Agent-Field/agentfield/pull/715) — graceful shutdown on SIGTERM / SIGINT |
| Architecture | [AgentField #975](https://github.com/Agent-Field/agentfield/pull/975) — split large execution handlers into focused modules |
| Scheduling | [OpenSRE #2222](https://github.com/Tracer-Cloud/opensre/pull/2222) — cron-driven messaging deliveries |
| Agent identity | [OpenSRE #1714](https://github.com/Tracer-Cloud/opensre/pull/1714) — identity model, DM pairing and approval metadata |
| Observability integrations | [OpenSRE #1007](https://github.com/Tracer-Cloud/opensre/pull/1007) — Azure Monitor Logs tool tests |
| Agent safety | [CodeAF #2852](https://github.com/Agent-Field/CodeAF/pull/2852) — recursive-delete approval enforcement |
| Workspace isolation | [CodeAF #2097](https://github.com/Agent-Field/CodeAF/pull/2097) — prevent workers from replacing workspace Git metadata |
| Budget enforcement | [CodeAF #1842](https://github.com/Agent-Field/CodeAF/pull/1842) — enforce daily spend ceilings across task turns |

</details>

**Other contribution work:** [Supabase](https://github.com/supabase/supabase/pulls?q=is%3Apr+author%3A7vignesh), [supabase-js](https://github.com/supabase/supabase-js/pulls?q=is%3Apr+author%3A7vignesh), [Rocket.Chat EmbeddedChat](https://github.com/RocketChat/EmbeddedChat/pulls?q=is%3Apr+author%3A7vignesh), and [tracer](https://github.com/tsperf/tracer/pulls?q=is%3Apr+author%3A7vignesh). These include submitted work and are not counted as merged unless GitHub records a merge.

[All merged contributions](https://github.com/pulls?q=is%3Apr+is%3Amerged+author%3A7vignesh+-user%3A7vignesh) · [Open pull requests](https://github.com/pulls?q=is%3Apr+is%3Aopen+author%3A7vignesh+-user%3A7vignesh)

## Engineering toolkit

| Domain | Technologies and capabilities |
| :--- | :--- |
| **Languages** | TypeScript, JavaScript, Python, SQL; Go through SDK contributions; C/C++ fundamentals |
| **Frontend** | React, Next.js, Vite, Tailwind CSS, HTML, CSS, Zustand, D3.js |
| **Backend & APIs** | Node.js, Bun, Express, Fastify, FastAPI, Hono, REST, WebSockets, Server-Sent Events |
| **Data & storage** | PostgreSQL, SQLite, FTS5, MongoDB, MySQL, Redis, Prisma, PgBouncer |
| **AI engineering** | Model Context Protocol (MCP), LLM integration, agent orchestration, memory systems, hybrid retrieval, context engineering, structured output, evaluation and replay |
| **Systems & reliability** | Async execution, concurrency, caching, rate limiting, circuit breakers, retry policies, multi-tenancy, database migrations, lifecycle management |
| **Security** | Authentication and authorization, row-level security, SSRF mitigation, webhook replay protection, validation and secret redaction |
| **Observability** | Sentry, distributed tracing, structured logging, telemetry, metrics, and failure analysis |
| **Cloud & delivery** | AWS, Amplify, Docker, Vercel, Firebase, Supabase, GitHub Actions, Git, Turborepo, npm publishing |
| **Quality engineering** | Vitest, Playwright, pytest, unit/integration/E2E tests, regression suites, static analysis and reproducible benchmarks |

## What I'm working on

- Evolving Fossel into an interoperable context and memory layer for agentic development.
- Exploring evidence-based agent execution, context provenance, controlled replay and reliable tool use.
- Contributing to open-source agent infrastructure and backend systems.
- Building and shipping full-stack applications with measurable behavior, clear documentation and maintainable architecture.

---

<p align="center">
  <b>Let's build something useful.</b><br>
  Open to full-time software engineering roles, remote opportunities, and open-source collaboration.<br><br>
  <a href="https://www.vignxsh.dev">Portfolio</a> · <a href="https://www.linkedin.com/in/vigneshgopikrishnan/">LinkedIn</a> · <a href="mailto:vigneshgopikrishnan.7@gmail.com">Email</a>
</p>
