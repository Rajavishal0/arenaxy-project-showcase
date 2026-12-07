# Features

[← README](../README.md) · [Project overview](project-overview.md) · [Architecture](architecture.md) · [Technology stack](technology-stack.md)

---

## How to read this page

This page lists Arenaxy capabilities for recruiters without exaggerating engineering scope. Each capability is labeled:

| Label | Meaning |
| --- | --- |
| **Verified (public site)** | Described on [arenaxy.com](https://arenaxy.com) at the time this showcase was authored |
| **Project brief** | Stated for this documentation showcase (for example stack or admin surface existence) |
| **Requires confirmation** | Plausible or expected, but not asserted as a verified implementation detail |

No performance metrics, user counts, or unverified achievements are listed. Implementation was AI-assisted under human product direction — see [Development approach](project-overview.md#development-approach-ai-assisted).

Naming note: **User Platform** and **Admin Dashboard** match the root README.

---

## User Platform

### Contests & CryptoStack drafting

| Capability | Status |
| --- | --- |
| Browse / open contests after account access | Verified (public site) |
| Join a contest using Arenaxy wallet entry fee (when configured) | Verified (public site) |
| Draft a CryptoStack of listed assets for a single contest | Verified (public site) |
| Respect portfolio size and LARGE / MID / SMALL tier rules | Verified (public site) |
| Assign Bull and Bear roles before contest lock | Verified (public site) |
| Compete while scores move with market prices | Verified (public site) |

**Public flow summary (arenaxy.com):** Join a contest → Draft your CryptoStack → Compete live until settlement credits eligible prizes.

### Scoring & leaderboards

| Capability | Status |
| --- | --- |
| Live scoring from percent change versus lock price | Verified (public site) |
| Role multipliers (Bull / Bear) and default seats | Verified (public site) — see [scoring notes](#scoring-notes) |
| Market-cap tier weights: LARGE `1.0×`, MID `1.2×`, SMALL `1.5×` | Verified (public site) |
| Leaderboard / ranking presentation during/after contests | Verified (public site) at messaging level; UI capture requires screenshot |

Public formula narrative (marketing / FAQ):

```text
points = % change × multiplier × tier weight
Bear: then invert sign
CryptoStack score = sum of asset points
```

#### Scoring notes

Public copy on arenaxy.com describes Bull as **2×** (follows price direction) and Bear as points **direction-inverted**. Marketing and FAQ wording for the Bear multiplier is **not fully consistent** across sections observed during showcase authoring (Bear shown as **2×** in one product section and **1.5×** in FAQ copy). Treat the exact Bear factor as **requires confirmation** before citing a single number externally.

Other seats are described as **1×** without inversion.

Tier weights scale points by market-cap tier and are explicitly **not** returns or guarantees.

### Wallet & prizes

| Capability | Status |
| --- | --- |
| Internal Arenaxy wallet for entry fees and prize credits | Verified (public site) |
| Contest-specific prize structures / payout tables | Verified (public site) |
| Optional fixed GTD prize-pool amount when configured | Verified (public site) |
| Settled prizes credit Arenaxy wallet (not described as on-chain payout by default) | Verified (public site) |
| Withdrawals depend on verification and platform payout settings | Verified (public site) |

### AXYCoin (Arenaxy Coin)

| Capability | Status |
| --- | --- |
| Internal rewards / engagement coin (AXY) | Verified (public site) |
| Earn via eligible activity (e.g., login streak milestones, contest participation when configured) | Verified (public site) |
| Claim pending rewards (“Claim Tokens”) | Verified (public site) |
| Track balance and history in Arenaxy Coin hub | Verified (public site) |
| Convert to USDT bonus balance where enabled and eligible | Verified (public site) |
| Not used to pay contest entry fees; not an on-chain cryptocurrency | Verified (public site) |
| Contests may distribute AXY prizes when configured | Verified (public site) |

### Account, trust & support

| Capability | Status |
| --- | --- |
| Create account / sign in | Verified (public site) |
| Profile for account and security settings | Verified (public site) |
| KYC where required | Verified (public site) |
| Chat support / email support entry points | Verified (public site) |
| Published Privacy Policy and Terms & Conditions | Verified (public site) |

### Explicit non-features (public positioning)

| Statement | Status |
| --- | --- |
| Arenaxy is **not** a cryptocurrency exchange | Verified (public site) |
| Spot trading is **not** executed as part of drafting | Verified (public site) |
| CryptoStack is **not** a permanent wallet of holdings | Verified (public site) |

---

## Admin Dashboard

| Topic | Status |
| --- | --- |
| Admin / operations dashboard exists as a product surface | Project brief |
| Contest configuration tooling | Requires confirmation |
| Asset / listing / tier configuration | Requires confirmation |
| Prize pool / payout table management | Requires confirmation |
| User / KYC operational queues | Requires confirmation |
| Wallet / rewards operations tooling | Requires confirmation |
| Roles & permissions model | Requires confirmation |
| Audit logging for admin actions | Requires confirmation |

Placeholder path once approved: [`screenshots/admin/overview.png`](../screenshots/README.md)

> Do not invent admin feature lists for resumes or interviews until confirmed by the project author or private product docs (not this public repo’s guesses).

---

## Screenshot checklist

| Feature area | Suggested file | Status |
| --- | --- | --- |
| Landing / product story | `screenshots/user/landing.png` | Needed |
| Contest join / draft | `screenshots/user/contest-draft.png` | Needed |
| Live scoring / ranks | `screenshots/user/live-scoring.png` | Needed — redact balances / PII |
| Wallet / prizes | `screenshots/user/wallet.png` | Needed — redact balances / transactions |
| AXYCoin hub | `screenshots/user/axycoin.png` | Needed |
| Profile / security | `screenshots/user/profile-security.png` | Needed — redact PII |
| Admin overview | `screenshots/admin/overview.png` | Needed — sanitized ops only |
| Admin contest config | `screenshots/admin/contest-config.png` | Needed — sanitized |

OTP Monitor and infrastructure monitors are excluded. Capture guidance: [screenshots/README.md](../screenshots/README.md)

---

## Related documentation

- [Project overview](project-overview.md)
- [Architecture](architecture.md)
- [Technology stack](technology-stack.md)
- [README](../README.md)
