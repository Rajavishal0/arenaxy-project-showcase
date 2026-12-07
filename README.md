# Arenaxy

**Crypto Trading & Contest Management Platform**

[Live website](https://arenaxy.com) · [Project overview](docs/project-overview.md) · [Architecture](docs/architecture.md) · [Features](docs/features.md) · [Technology stack](docs/technology-stack.md)

---

## Project introduction

This repository is a **public documentation showcase** for Arenaxy. It is intended for software engineering recruiters and technical reviewers.

Arenaxy is a live product at **[https://arenaxy.com](https://arenaxy.com)**. The application source code remains in **private repositories**. This showcase documents product purpose, major capabilities, declared technologies, and conceptual architecture — without publishing private implementation.

| Included | Not included |
| --- | --- |
| Product overview and documented capabilities | Application source code |
| Conceptual architecture narrative | Private backend, frontend, or infrastructure repos |
| Declared technology stack and rationale | API keys, credentials, or production secrets |
| Screenshot and diagram placeholders | Deployment runbooks or environment configs |

---

## Project objectives

Arenaxy’s public product focus is **CryptoStack contests**:

1. Let participants join contests using an internal Arenaxy wallet where entry fees are configured
2. Let participants draft listed crypto assets into a contest-specific CryptoStack
3. Let participants assign **Bull** and **Bear** roles that affect how price movement contributes to score
4. Compete on **live market-price scoring** while a contest is open
5. Settle eligible prizes to the Arenaxy wallet according to contest payout rules
6. Provide platform operators an **Admin Dashboard** for contest and platform operations

Public positioning on [arenaxy.com](https://arenaxy.com):

- Arenaxy is **not** a cryptocurrency exchange
- Contests do **not** execute spot trades on behalf of users
- Entry fees and prize credits use an **internal wallet**
- **AXY (Arenaxy Coin)** is an internal rewards / engagement coin, not an on-chain cryptocurrency used for contest entry fees

> Product claims in this showcase come from public website messaging plus the declared stack below. Anything else is marked *requires confirmation*.

---

## User Platform

The User Platform is the public marketing site and authenticated product experience at [arenaxy.com](https://arenaxy.com), including:

- Account creation and sign-in
- Contest discovery and entry
- CryptoStack drafting with Bull / Bear assignment
- Live scoring context and contest results messaging
- Wallet-related prize settlement messaging
- AXYCoin hub
- Profile / security flows (including KYC where required)
- Support entry points

Screenshot placeholders: [`screenshots/user/`](screenshots/user/) · inventory: [`screenshots/README.md`](screenshots/README.md)

---

## Admin Dashboard

Arenaxy includes an **Admin Dashboard** for contest and platform operations. Exact modules, permissions, and workflows are **not documented from private source** here and require confirmation before interview claims.

Screenshot placeholders: [`screenshots/admin/`](screenshots/admin/) · inventory: [`screenshots/README.md`](screenshots/README.md)

Excluded from publication: OTP Monitor, infrastructure/internal monitoring screens, credentials, and unredacted personal or financial data.

---

## Major capabilities

| Area | Status | Notes |
| --- | --- | --- |
| CryptoStack contest entry and drafting | Verified (public site) | Join contest, draft listed assets, assign Bull / Bear before lock |
| Live market-price scoring and leaderboards | Verified (public site) | Scores derived from % change vs lock × role × tier weight |
| Internal wallet (fees and prize settlement) | Verified (public site) | Prizes credit Arenaxy wallet; withdrawals depend on platform settings |
| AXYCoin rewards layer | Verified (public site) | Earn / claim / track AXY; conversion to USDT bonus where enabled |
| Account, profile, and KYC surfaces | Verified (public site) | Sign-in, profile/security settings, KYC where required |
| Admin Dashboard | Present in product scope | Detailed admin capabilities **require confirmation** |
| Support channels | Verified (public site) | Chat and email support linked from the product site |

Full detail: [Features](docs/features.md)

---

## Technology stack

**Declared technologies** for this showcase (not a private dependency audit):

| Layer | Declared technologies |
| --- | --- |
| Backend | Java 21, Spring Boot |
| Frontend | React, TypeScript, Vite |
| Data and messaging | MySQL, Redis, RabbitMQ |
| Realtime | WebSockets |
| Delivery | Docker |

Exact versions, service topology, and production usage patterns **require confirmation**. See [Technology stack](docs/technology-stack.md).

---

## High-level architecture (conceptual)

This view is **conceptual**. It maps the **declared stack** into a recruiter-friendly shape. It is **not** reverse-engineered from private code and does **not** invent microservices, schemas, security mechanisms, or performance results.

```text
[ React / TypeScript / Vite clients ]
        |  HTTPS + WebSockets
[ Spring Boot (Java 21) application layer ]
        |---------------+---------------+
     [ MySQL ]       [ Redis ]     [ RabbitMQ ]
```

| Declared technology | Conceptual role | Verification |
| --- | --- | --- |
| MySQL | Durable relational storage | Declared; schema details require confirmation |
| Redis | Caching / short-lived state | Declared; exact usage requires confirmation |
| RabbitMQ | Asynchronous messaging | Declared; topologies require confirmation |
| WebSockets | Realtime contest / scoring updates | Declared; event catalog requires confirmation |
| Docker | Containerized packaging | Declared; orchestration requires confirmation |

Architecture write-up: [docs/architecture.md](docs/architecture.md)

### Architecture diagram references

| Asset | Location | Status |
| --- | --- | --- |
| System context (Mermaid) | [`architecture/mermaid/system-context.mmd`](architecture/mermaid/system-context.mmd) · also in [docs/architecture.md](docs/architecture.md) | Included (conceptual) |
| Contest lifecycle (Mermaid) | [`architecture/mermaid/contest-lifecycle.mmd`](architecture/mermaid/contest-lifecycle.mmd) · also in [docs/architecture.md](docs/architecture.md) | Included (product-level) |
| Exported PNG/SVG diagrams | [`architecture/`](architecture/README.md) | Placeholders — add exports later |

---

## Screenshot gallery (placeholders)

Screenshots will be added **manually later** after approval and sanitization. No fabricated images are included.

### User Platform

| Caption | Path | Status |
| --- | --- | --- |
| Marketing / landing page | `screenshots/user/landing.png` | Placeholder — awaiting approved capture |
| Contest join and CryptoStack draft | `screenshots/user/contest-draft.png` | Placeholder — awaiting approved capture |
| Live scoring / leaderboard (sanitized) | `screenshots/user/live-scoring.png` | Placeholder — redact balances and PII first |
| Wallet / prizes (sanitized) | `screenshots/user/wallet.png` | Placeholder — redact balances and transactions first |
| AXYCoin hub (sanitized) | `screenshots/user/axycoin.png` | Placeholder — awaiting approved capture |
| Profile / security (sanitized) | `screenshots/user/profile-security.png` | Placeholder — redact PII first |

### Admin Dashboard

| Caption | Path | Status |
| --- | --- | --- |
| Admin overview / contest operations (sanitized) | `screenshots/admin/overview.png` | Placeholder — awaiting approved capture |
| Contest configuration (sanitized) | `screenshots/admin/contest-config.png` | Placeholder — awaiting approved capture |

Instructions: [`screenshots/README.md`](screenshots/README.md)

---

## AI-assisted development workflow

Arenaxy was built through **AI-assisted product development and implementation guidance**.

### My actual contribution

- I defined project requirements and expected functionality
- I instructed AI tools about what to develop and how the application should work
- I guided the overall project development process
- I performed some manual modifications
- I reviewed outputs and tested functionality with AI assistance

### What AI tools did

- Performed most of the coding
- Performed most of the debugging
- Carried out most of the technical implementation under my direction

### What this showcase does not claim

- Independent expert-level coding of the full application
- Independent debugging of all issues without AI assistance
- Independent architecture implementation of every technical detail
- Solo security reviews or solo production verification of every system concern

More detail: [Project overview — Development approach](docs/project-overview.md#development-approach-ai-assisted)

---

## Documentation navigation

| Document | Description |
| --- | --- |
| [Project overview](docs/project-overview.md) | Purpose, objectives, role, and verification policy |
| [Architecture](docs/architecture.md) | Conceptual system shape and confirmation gaps |
| [Features](docs/features.md) | User Platform and Admin Dashboard capabilities |
| [Technology stack](docs/technology-stack.md) | Declared stack and conceptual purpose |
| [Architecture assets](architecture/README.md) | Diagram placeholders and Mermaid source |
| [Screenshots](screenshots/README.md) | Screenshot inventory and capture instructions |

---

## Repository policy

- Documentation-only public showcase
- No private source code access, copy, or reconstruction
- No secrets, credentials, or sensitive infrastructure details
- No invented metrics, achievements, or unverified technical claims
- Prefer placeholders and “requires confirmation” labels over speculation

---

## Links

- Live website: [https://arenaxy.com](https://arenaxy.com)
- This repository: public documentation only
