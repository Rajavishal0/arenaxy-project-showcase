# Technology stack

[← README](../README.md) · [Project overview](project-overview.md) · [Architecture](architecture.md) · [Features](features.md)

---

## Declared vs verified

| Category | Meaning |
| --- | --- |
| **Declared** | Named for Arenaxy in this showcase project brief |
| **Conceptual purpose** | Why the technology commonly fits this product shape |
| **Verified implementation detail** | Confirmed private-system fact — **not claimed below unless marked** |

This page documents the **declared stack** and **conceptual purpose** only. It is not a private dependency audit, schema dump, or production inventory.

Development of the implementation itself was **AI-assisted** under human product direction. See [Development approach](project-overview.md#development-approach-ai-assisted).

---

## Stack summary (declared)

| Technology | Layer | Status |
| --- | --- | --- |
| Java 21 | Backend language / runtime | Declared |
| Spring Boot | Backend application framework | Declared |
| React | User and admin UI library | Declared |
| TypeScript | Typed frontend language | Declared |
| Vite | Frontend build / dev tooling | Declared |
| MySQL | Relational database | Declared |
| Redis | In-memory data store | Declared |
| RabbitMQ | Message broker | Declared |
| WebSockets | Realtime client communication | Declared |
| Docker | Container packaging | Declared |

Exact library versions, cloud services, CI tooling, and production usage patterns beyond this list **require confirmation**.

---

## Backend

### Java 21

**Declared.** Modern LTS Java for typed server-side application code.

**Conceptual purpose:** Fits rule-heavy product domains such as contests, scoring, and wallet-related flows where maintainable server logic matters.

**Requires confirmation:** Exact modules, package layout, and runtime deployment shape.

### Spring Boot

**Declared.** Application framework commonly used for APIs and service wiring on the JVM.

**Conceptual purpose:** Supports HTTP APIs and integrations with persistence, messaging, and other application components.

**Requires confirmation:** Module boundaries (for example monolith vs multiple deployables), security library choices, and API style (REST-only vs mixed). Security mechanisms are **not invented** here.

---

## Frontend

### React + TypeScript

**Declared.** Component UI library with typed application code.

**Conceptual purpose:** Supports marketing pages, authenticated contest experiences, and admin operations surfaces, including forms such as drafting and role assignment.

**Requires confirmation:** Whether user and admin UIs are one app with role-gated routes or separate frontends.

### Vite

**Declared.** Frontend build and local development tooling.

**Conceptual purpose:** Fast local iteration and production asset builds for React / TypeScript clients.

---

## Data and messaging

### MySQL

**Declared.** Relational database.

**Conceptual purpose:** Durable storage for application data that must survive restarts and support transactional workflows.

**Requires confirmation:** Schema design, tables, sharding/replication, and migration tooling. No schema is published in this showcase.

### Redis

**Declared.** In-memory data store.

**Conceptual purpose:** Often used for caching, short-lived state, or related ephemeral needs.

**Requires confirmation:** Exact Arenaxy usage patterns. Common Redis use cases above are **conceptual examples**, not verified claims.

### RabbitMQ

**Declared.** Message broker.

**Conceptual purpose:** Often used for asynchronous work and decoupling background processing from request/response paths.

**Requires confirmation:** Exchanges, queues, consumers, and message contracts.

---

## Realtime

### WebSockets

**Declared.** Realtime browser communication channel.

**Conceptual purpose:** Supports pushing live contest or score-related updates without relying only on polling — aligned with Arenaxy’s public “compete live” messaging.

**Requires confirmation:** Event catalog, channel authorization model, and fan-out strategy.

---

## Delivery

### Docker

**Declared.** Container packaging.

**Conceptual purpose:** Packages runnable units for more consistent local and deployed environments.

**Requires confirmation:** Orchestration platform, registry, and environment promotion model.

---

## Stack map (conceptual)

> Conceptual only — organizes declared technologies; not a verified production diagram.

```text
React + TypeScript + Vite
        │
        │  HTTPS + WebSockets
        ▼
Spring Boot on Java 21
        │
        ├── MySQL    (durable state — schema TBD)
        ├── Redis    (ephemeral / cache — usage TBD)
        └── RabbitMQ (async work — topology TBD)

Docker packages the runnable units above
```

See also: [Architecture](architecture.md)

---

## What is intentionally omitted

- Private dependency lockfiles
- Cloud account identifiers, regions, or hostnames
- Secret stores, API keys, or credential filenames
- Invented microservices, schemas, or security designs
- Unverified claims about QPS, latency, or uptime

---

## Related documentation

- [Architecture](architecture.md)
- [Features](features.md)
- [Project overview](project-overview.md)
- [README](../README.md)
