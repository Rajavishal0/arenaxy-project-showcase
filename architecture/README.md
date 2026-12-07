# Architecture assets

[← README](../README.md) · [Architecture documentation](../docs/architecture.md) · [Technology stack](../docs/technology-stack.md)

---

## Purpose

This folder holds **architecture diagrams** for the Arenaxy showcase. Diagrams should illustrate **conceptual** system shape at a recruiter-friendly level without exposing private infrastructure details or inventing microservices, schemas, security mechanisms, or performance results.

---

## Asset inventory

| File | Description | Status |
| --- | --- | --- |
| `system-context.png` | System context diagram (clients, API, data stores) | **Placeholder — add export** |
| `system-context.svg` | Vector version of system context | **Placeholder — add export** |
| `contest-lifecycle.png` | Contest join → draft → live score → settle | **Placeholder — add export** |
| `mermaid/system-context.mmd` | Mermaid source for system context | Included |
| `mermaid/contest-lifecycle.mmd` | Mermaid source for contest lifecycle | Included |

Editable Mermaid sources also appear inline in [`docs/architecture.md`](../docs/architecture.md).

---

## Guidance for adding diagrams

**Do**

- Show logical components from the declared stack (React clients, Spring Boot, MySQL, Redis, RabbitMQ, WebSockets, Docker)
- Label diagrams as *conceptual* unless drawn from confirmed private architecture docs
- Prefer PNG/SVG exports suitable for GitHub README embedding
- Keep AI-assisted development claims aligned with [Project overview](../docs/project-overview.md#development-approach-ai-assisted)

**Do not**

- Include production hostnames, IPs, VPC IDs, or credential paths
- Invent microservice counts, schemas, security mechanisms, SLAs, or traffic figures
- Copy internal network diagrams that reveal sensitive topology
- Fabricate screenshot-style images of the product UI

---

## Suggested root README embed (once real PNG exports exist)

These paths are examples for `README.md` at the repository root. Do not fabricate diagrams.

```markdown
![Arenaxy system context](architecture/system-context.png)
![Arenaxy contest lifecycle](architecture/contest-lifecycle.png)
```

---

## Related documentation

- [Architecture](../docs/architecture.md)
- [Screenshots](../screenshots/README.md)
