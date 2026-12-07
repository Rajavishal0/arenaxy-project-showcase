# Architecture

[← README](../README.md) · [Project overview](project-overview.md) · [Features](features.md) · [Technology stack](technology-stack.md) · [Architecture assets](../architecture/README.md)

---

## Intent of this document

This document describes Arenaxy’s **conceptual high-level architecture** for recruiter and technical review.

It is based on:

1. The **declared technology stack** for this showcase
2. Public product behavior visible on [arenaxy.com](https://arenaxy.com) (contest entry, drafting, live scoring messaging, wallet settlement messaging, AXYCoin, accounts)

It is **not** derived from private source code, infrastructure inventories, or production configs.

**Important labels used below**

| Label | Meaning |
| --- | --- |
| **Conceptual** | Logical view for communication; not a verified production topology |
| **Declared** | Named in the project stack for this showcase |
| **Requires confirmation** | Not asserted as a verified implementation detail |

This document does **not** claim that architecture was designed solely by the author without AI assistance. See [Development approach](project-overview.md#development-approach-ai-assisted).

---

## System context (conceptual)

> The diagram below is **conceptual**. It organizes declared technologies into a readable shape. It does **not** invent microservices counts, database schemas, security mechanisms, or performance characteristics.

```text
┌────────────────────────────────────────────────────────────┐
│                     External actors                        │
│   Participants · Admins/operators · Support · Market data  │
└───────────────┬───────────────────────────────┬────────────┘
                │                               │
                ▼                               ▼
     ┌────────────────────┐          ┌─────────────────────┐
     │   User Platform    │          │  Admin Dashboard    │
     │  React / TS / Vite │          │  React / TS / Vite  │
     └─────────┬──────────┘          └──────────┬──────────┘
               │ HTTPS / WebSockets             │
               └──────────────┬─────────────────┘
                              ▼
               ┌──────────────────────────────┐
               │   Spring Boot (Java 21)      │
               │   Application / API layer    │
               │   (conceptual grouping)      │
               └───┬──────────┬──────────┬────┘
                   │          │          │
                   ▼          ▼          ▼
               ┌───────┐  ┌───────┐  ┌──────────┐
               │ MySQL │  │ Redis │  │ RabbitMQ │
               └───────┘  └───────┘  └──────────┘
```

> **Confirmation notes:** Whether User Platform and Admin Dashboard share one frontend app or multiple apps **requires confirmation**. Market-data ingestion path and providers are **not shown** above because they are undocumented in this showcase and must not be invented.

---

## Major components

| Component | Conceptual role | Evidence basis |
| --- | --- | --- |
| User Platform client | Marketing + authenticated contest / wallet / rewards UX | Public site + declared React / TypeScript / Vite stack |
| Admin Dashboard client | Contest and platform operations UI | Project brief (admin surface exists); UI details require confirmation |
| Spring Boot backend | Application / API layer on Java 21 | Declared Java 21 / Spring Boot stack |
| MySQL | Durable relational persistence | Declared stack; schema requires confirmation |
| Redis | Caching and/or ephemeral state | Declared stack; exact usage requires confirmation |
| RabbitMQ | Asynchronous messaging | Declared stack; exact topologies require confirmation |
| WebSockets | Realtime client updates (for example live scoring UX) | Declared stack + public live-scoring messaging |
| Docker | Packaging / portable runtime units | Declared stack; orchestration platform requires confirmation |

---

## Logical flows (product-aligned, not code-level)

### Contest participation (public product narrative)

1. User creates an account / signs in
2. User opens Contests and joins a contest (entry fee from Arenaxy wallet when configured)
3. User drafts a CryptoStack under size / LARGE–MID–SMALL rules and assigns Bull / Bear before lock
4. While live, scores update from market-price movement versus lock
5. After end, settlement ranks credit eligible prizes to the Arenaxy wallet

### Realtime scoring (conceptual)

Public product messaging describes live scores driven by market prices. A conceptual reading of the declared stack is that quote updates, score recalculation, and client refresh (WebSockets and/or APIs) may participate in that experience.

Exact pipeline stages, consistency model, and update cadence **require confirmation**. This section does **not** invent a verified scoring microservice design.

### Wallet and rewards (conceptual)

Public messaging describes:

- Internal wallet for entry fees and prize credits
- AXYCoin as an internal rewards layer with claim / track / optional conversion flows

Ledger design, reconciliation rules, and payout provider integration **are not documented here** and must not be invented.

### Admin operations (conceptual)

Admins are expected to manage contest and platform operations through an admin dashboard. Concrete workflows (contest creation, payout tables, asset listing, KYC review queues, and similar) **require confirmation**.

---

## Cross-cutting concerns

| Concern | Documentation stance |
| --- | --- |
| Authentication / authorization | Sign-in and profile/security exist in the public product. Protocols, session model, and permission design **require confirmation** and are not invented here |
| KYC / verification | Publicly referenced where required for account/security and withdrawals |
| Secrets management | **Out of scope** for this public repo — never publish keys or credentials |
| Observability | Logging / metrics / tracing stack **requires confirmation** |
| Deployment topology | Docker is declared; cloud provider / orchestration **requires confirmation** |

---

## Architecture diagrams

| Asset | Status |
| --- | --- |
| Mermaid system context (conceptual) | Included below |
| Mermaid contest lifecycle (product-level) | Included below |
| Exported PNG/SVG diagrams | Placeholders in [`architecture/`](../architecture/README.md) |

### Mermaid — system context (conceptual)

```mermaid
flowchart TB
  actorUser[Participant]
  actorAdmin[Admin / Operator]

  userApp[User Platform<br/>React / TypeScript / Vite]
  adminApp[Admin Dashboard<br/>React / TypeScript / Vite]
  api[Spring Boot application layer<br/>Java 21]
  mysql[(MySQL)]
  redis[(Redis)]
  mq[RabbitMQ]
  ws[WebSockets]

  actorUser --> userApp
  actorAdmin --> adminApp
  userApp -->|HTTPS| api
  adminApp -->|HTTPS| api
  userApp <-->|Realtime| ws
  ws --- api
  api --> mysql
  api --> redis
  api --> mq
```

### Mermaid — contest lifecycle (product-level)

```mermaid
sequenceDiagram
  actor User
  participant Web as User Platform
  participant API as Spring Boot API
  participant Data as MySQL Redis RabbitMQ

  User->>Web: Sign in and open Contests
  Web->>API: Join contest wallet fee when configured
  API->>Data: Persist entry
  User->>Web: Draft CryptoStack and Bull Bear
  Web->>API: Submit draft before lock
  API->>Data: Persist locked stack
  Note over API,Data: Live scoring while contest is open
  API-->>Web: Score and rank updates WebSocket or API
  API->>Data: Settlement
  API-->>Web: Prize credit to Arenaxy wallet when eligible
```

---

## Explicit non-goals for this document

- No private service inventory, hostname list, or VPC diagram
- No API route catalogs copied from private code
- No database schema dumps
- No claim of microservices versus monolith without confirmation
- No invented security mechanism details
- No performance numbers, uptime SLAs, or capacity figures
- No claim that architecture was produced solely without AI assistance

---

## Related documentation

- [Technology stack](technology-stack.md) — declared technologies and conceptual purpose
- [Features](features.md) — product capabilities mapped to surfaces
- [Project overview](project-overview.md) — verification policy and development approach
- [Architecture assets](../architecture/README.md) — file placeholders for exported diagrams
