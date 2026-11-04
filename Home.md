# Agent Control Plane wiki

**Agent Control Plane (ACP)** supplies a durable, self-hostable research context across the Quantum Platform browser, notebooks, terminal and future editor clients. It coordinates authorised agents, models and task/run history without becoming a superuser, a scheduler or a second scientific workflow engine.

**Published source:** reviewed `dev` documentation. M4c/M4e schema and interface implementations in source may be ahead of the **live** PostgreSQL schema or deployed image. A Wiki publication is not a live acceptance result. Health endpoints are not proof of feature conformance.

## Navigation

| Goal | Article |
|---|---|
| Understand the architecture and source of truth | [Architecture](https://github.com/nyameko/agent-control-plane/wiki/Architecture) |
| Use projects, conversations and memory | [Researcher guide](https://github.com/nyameko/agent-control-plane/wiki/Researcher-guide) |
| Integrate Quantum Guide/Jupyter/terminal | [Clients and integrations](https://github.com/nyameko/agent-control-plane/wiki/Clients-and-integrations) |
| Configure open-weight models and harnesses | [Models and runtimes](https://github.com/nyameko/agent-control-plane/wiki/Models-and-runtimes) |
| Run ACP, inspect schemas, promote releases | [Operator runbook](https://github.com/nyameko/agent-control-plane/wiki/Operator-runbook) |
| Build APIs, migrations, tests and workers | [Developer guide](https://github.com/nyameko/agent-control-plane/wiki/Developer-guide) |
| Follow endpoint and authorization contracts | [API and data contracts](https://github.com/nyameko/agent-control-plane/wiki/API-and-data-contracts) |
| Diagnose continuity and permission failures | [Troubleshooting](https://github.com/nyameko/agent-control-plane/wiki/Troubleshooting) |
| Apply security, isolation and approval rules | [Security and tenancy](https://github.com/nyameko/agent-control-plane/wiki/Security-and-tenancy) |
| Request features or fix docs | [Contributing](https://github.com/nyameko/agent-control-plane/wiki/Contributing) |

Start with [README](https://github.com/nyameko/agent-control-plane/blob/main/README.md), [reference architecture](https://github.com/nyameko/agent-control-plane/blob/main/docs/02-reference-architecture.md), [M4 specification](https://github.com/nyameko/agent-control-plane/blob/main/docs/M4-PERSISTENT-AGENTS.md) and [live release gates](https://github.com/nyameko/agent-control-plane/blob/main/docs/conformance/m4c-m4g-live-release-gates.md).

## Guide discovery and support

[Guide integration, issue routing and safe agent retrieval](https://github.com/nyameko/agent-control-plane/wiki/Guide-assistance) · [machine-readable page index](https://github.com/nyameko/agent-control-plane/blob/dev/docs/wiki/guide-index.json). Neither documentation nor its index grants resource permissions.


## Detailed engineering and reliability references

- [Database RLS and migrations](https://github.com/nyameko/agent-control-plane/wiki/Database-RLS-and-migrations)
- [Memory lifecycle and provenance](https://github.com/nyameko/agent-control-plane/wiki/Memory-lifecycle-and-provenance)
- [Harness lifecycle and continuity](https://github.com/nyameko/agent-control-plane/wiki/Harness-lifecycle-and-continuity)
- [ACP release and conformance](https://github.com/nyameko/agent-control-plane/wiki/ACP-release-and-conformance)
- [Agent security checklists](https://github.com/nyameko/agent-control-plane/wiki/Agent-security-checklists)
