# Project overview

[← README](../README.md) · [Architecture](architecture.md) · [Features](features.md) · [Technology stack](technology-stack.md)

---

## Purpose

Arenaxy is a **Crypto Trading & Contest Management Platform** focused on **CryptoStack contests**: participants draft listed crypto assets, assign directional roles, and compete on live market-price scoring, with eligible prizes settling to an internal wallet.

This repository gives recruiters and technical reviewers a clear view of:

- What Arenaxy is and is not
- User Platform and Admin Dashboard surfaces
- Declared technology choices and conceptual architecture
- An honest description of AI-assisted product development

It does **not** contain the private application source code.

---

## Live product

| Item | Value | Status |
| --- | --- | --- |
| Product name | Arenaxy | Verified |
| Live website | [https://arenaxy.com](https://arenaxy.com) | Verified |
| Public tagline context | “Arenaxy — CryptoStack Contests” | Verified (page title / marketing) |
| Category | Crypto Trading & Contest Management Platform | Provided for this showcase |

---

## Development approach (AI-assisted)

Arenaxy was developed through **AI-assisted product development and implementation guidance**. The accurate division of responsibility is:

### My actual contribution

- Defined project requirements and expected functionality
- Instructed AI tools about what to develop and how the application should work
- Guided the overall project development process
- Performed some manual modifications
- Reviewed outputs and tested functionality with AI assistance

### What AI tools did

- Performed most of the coding
- Performed most of the debugging
- Carried out most of the technical implementation under human direction

### What this showcase does **not** claim

- Independent expert-level coding of the full application
- Independent debugging of all issues without AI assistance
- Independent architecture implementation of every technical detail
- Solo security reviews or solo production verification of every system concern

See also: [README — AI-assisted development workflow](../README.md#ai-assisted-development-workflow)

---

## Problem space

Crypto communities often want competitive, skill-oriented experiences tied to market movement without turning the product into a full exchange. Arenaxy’s public positioning centers on:

1. **Contest participation** with wallet-funded entry where configured
2. **Drafting** a contest-specific CryptoStack (not a permanent trading book)
3. **Role assignment** (Bull / Bear) that changes how price moves contribute to score
4. **Live scoring** derived from market prices versus lock
5. **Settlement** of eligible prizes into an internal Arenaxy wallet

Public disclaimer (from arenaxy.com): Arenaxy is **not** a crypto exchange and does **not** execute spot trades on the user’s behalf as part of drafting.

---

## Primary audiences

| Audience | What this showcase should communicate |
| --- | --- |
| Contest participants | How CryptoStack contests, scoring, wallet prizes, and AXYCoin work at a product level |
| Platform operators / admins | That an admin dashboard exists for contest and platform operations *(module detail requires confirmation)* |
| Recruiters / hiring managers | Product scope, declared stack, conceptual architecture, and the author’s actual AI-assisted role |

---

## Application surfaces

### 1. User Platform

Marketing site plus authenticated product flows for account creation/sign-in, contests, CryptoStack drafting, scoring context, wallet prize messaging, AXYCoin, profile/security (including KYC where required), and support.

Details: [Features — User Platform](features.md#user-platform)

### 2. Admin Dashboard

Operations-facing dashboard for contest and platform management. Exact modules are **not** taken from private source in this showcase.

Details: [Features — Admin Dashboard](features.md#admin-dashboard)

---

## What is verified vs. what needs confirmation

### Verified from public product messaging ([arenaxy.com](https://arenaxy.com))

- CryptoStack contest model (join → draft → compete → settle)
- Bull / Bear role concepts and live market-price scoring narrative
- LARGE / MID / SMALL market-cap tier weights publicly described as `1.0×` / `1.2×` / `1.5×`
- Internal wallet for entry fees and prize credits
- AXYCoin as an internal rewards layer (not used for contest entry fees)
- Account / profile / KYC-where-required / support entry points
- Explicit non-exchange positioning

### Provided for this documentation showcase (author / project brief)

- Declared technology stack: Java 21, Spring Boot, React, TypeScript, Vite, MySQL, Redis, RabbitMQ, WebSockets, Docker
- Presence of an admin dashboard as part of the product
- Confirmed AI-assisted development division of responsibility (see above)

### Requires confirmation before stronger claims

- Exact admin modules, permission model, and operational workflows
- Precise Bear role multiplier (public marketing copy shows variation; see [Features](features.md#scoring-notes))
- Concrete Redis / RabbitMQ / WebSocket usage patterns and topologies
- Deployment topology, scaling strategy, SLAs, and performance metrics
- Productivity metrics, coverage percentages, or tool-specific performance claims
- Any production infrastructure hostnames, vendors beyond the named stack, or secrets

---

## Scope of this showcase

**In scope**

- Recruiter-friendly overview and linked technical documentation
- Conceptual architecture based on the declared stack
- Feature documentation with verification labels
- Honest AI-assisted development description
- Placeholders for screenshots and architecture diagrams

**Out of scope**

- Private source code, private repos, or reconstructed implementation
- API keys, credentials, environment files, or sensitive infrastructure details
- Fabricated screenshots, benchmarks, or exaggerated engineering achievements
- Deployment commands or application code changes

---

## Related documentation

- [Architecture](architecture.md)
- [Features](features.md)
- [Technology stack](technology-stack.md)
- [Architecture assets](../architecture/README.md)
- [Screenshots](../screenshots/README.md)
- [README](../README.md)
