# Screenshots

[← README](../README.md) · [Features](../docs/features.md) · [Architecture assets](../architecture/README.md)

---

## Purpose

Visual proof of Arenaxy’s **User Platform** and **Admin Dashboard**.

**Current state:** placeholders only. Approved screenshots will be **added manually later** by the project owner. Do not fabricate images to fill these slots.

Do **not**:

- Fabricate or AI-regenerate product UI images
- Publish OTP Monitor screens
- Publish infrastructure, internal database, or API-monitor screens
- Publish credentials or security-sensitive screens
- Publish personal information, account balances, transaction details, financial metrics, or confidential operational data

---

## Folder layout

```text
screenshots/
  README.md          ← this inventory
  user/              ← User Platform captures
  admin/             ← Admin Dashboard captures
```

---

## Publication policy

A screenshot may be added to this repository only when **all** of the following are true:

1. It is an authentic product capture (not generated artwork pretending to be UI)
2. It has been manually approved for public recruiter viewing
3. Sensitive values are permanently redacted (not recoverable from layers/metadata)
4. Captions describe only what is visibly present
5. It is not OTP Monitor, infrastructure monitoring, or confidential ops tooling

---

## Inventory — User Platform (`screenshots/user/`)

| File | Suggested caption | Status |
| --- | --- | --- |
| `user/landing.png` | Arenaxy marketing / CryptoStack contests landing | **Needed** |
| `user/contest-draft.png` | Contest entry and CryptoStack draft with Bull / Bear | **Needed** |
| `user/live-scoring.png` | Live scoring / leaderboard view | **Needed — requires redaction** of balances, prizes tied to a real account, and any PII |
| `user/wallet.png` | Wallet and prize-settlement UI | **Needed — requires redaction** of balances, transaction rows, and financial metrics |
| `user/axycoin.png` | Arenaxy Coin hub | **Needed — requires redaction** if balances or claim amounts are visible |
| `user/profile-security.png` | Profile / security / KYC entry points | **Needed — requires redaction** of username, email, phone, referral codes, and device identifiers |

No User Platform images are published in this repository yet.

---

## Inventory — Admin Dashboard (`screenshots/admin/`)

| File | Suggested caption | Status |
| --- | --- | --- |
| `admin/overview.png` | Admin overview / contest operations | **Needed** — sanitize any user lists or money figures |
| `admin/contest-config.png` | Contest configuration surface | **Needed** — avoid secrets and unsanitized operator data |

### Explicitly excluded admin / ops captures

| Subject | Reason |
| --- | --- |
| OTP Monitor | Forbidden for this public showcase |
| Infrastructure Dashboard | Internal monitoring — excluded |
| RabbitMQ / Redis / Database monitors | Internal monitoring — excluded |
| JVM & Application Monitor / API Monitor | Internal monitoring — excluded |
| Scheduler / outbox operational tools | Confidential operational tooling — excluded |
| Any screen showing real OTPs, emails, phones, or user IDs | PII — must not be published |

No Admin Dashboard images are published in this repository yet.

---

## Candidate review (local Desktop captures — not added)

The following local Desktop files were reviewed for this update and **were not copied** into the showcase:

| Local file (Desktop) | Decision | Notes |
| --- | --- | --- |
| `Screenshot 2026-12-07 at 9.12.20 PM.png` | **Exclude** | OTP Monitor; also shows admin system nav and partial user contact data |
| `Screenshot 2026-11-28 at 12.20.45 AM.png` | **Exclude** | Cloudflare R2 / infrastructure billing and account details |
| `Screenshot 2026-11-28 at 1.34.56 AM.png` | **Exclude** | Third-party API-key deletion dialog; incomplete credential redaction risk |
| `Screenshot 2026-12-01 at 3.22.50 AM.png` | **Exclude** | SSH / host-key infrastructure troubleshooting |
| `Screenshot 2026-12-01 at 3.28.06 AM.png` | **Exclude** | VPS rescue console / infrastructure access |
| `Screenshot 2026-12-01 at 4.43.14 AM.png` | **Exclude** | Cloudflare compliance settings — infrastructure, not Arenaxy product UI |
| `Img.png` | **Not added yet** | Marketing banner only; no PII found, but still needs explicit manual approval before publish |

---

## Capture and redaction checklist

Before dropping a file into `user/` or `admin/`:

1. Capture at a consistent desktop width when possible
2. Redact or avoid: emails, phones, government IDs, usernames tied to real people, referral codes, wallet addresses, balances, transaction tables, ROI / win-rate figures tied to a real account, OTPs, API keys, hostnames, IPs, and internal monitor metrics
3. Prefer empty-state, demo, or staging data that does not expose real users
4. Keep original screenshot appearance aside from necessary redaction (do not restyle or regenerate the UI)
5. Update this inventory **Status** column and embed the image in the root [README](../README.md) with a descriptive caption
6. Caption only what is visible — do not claim unseen features

---

## Example README embeds (after approved files exist)

Paths are relative to the repository root:

```markdown
### User Platform

![Arenaxy landing page](screenshots/user/landing.png)

*Marketing / CryptoStack contests landing.*

![CryptoStack draft](screenshots/user/contest-draft.png)

*Contest entry and CryptoStack draft with Bull / Bear assignment.*

### Admin Dashboard

![Admin contest operations](screenshots/admin/overview.png)

*Admin overview for contest and platform operations (sanitized).*
```

---

## Related documentation

- [README — User Platform](../README.md#user-platform)
- [README — Admin Dashboard](../README.md#admin-dashboard)
- [README — Screenshot gallery](../README.md#screenshot-gallery-placeholders)
- [Features](../docs/features.md)
- [Project overview](../docs/project-overview.md)
