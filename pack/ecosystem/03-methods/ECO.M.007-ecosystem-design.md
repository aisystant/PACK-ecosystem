---
created: 2026-03-24
id: ECO.M.007
last_updated: 2026-07-23
related:
- ECO.M.006
- ECO.D.005
- ECO.SOTA.003
s2r_families:
- F5
status: active
title: Ecosystem Design (API-first, Platform Thinking)
type: method
---

# ECO.M.007: Ecosystem Design (API-first, Platform Thinking)

> **Purpose:** A method for designing an ecosystem as a connected system of components with API contracts, network effects, and extension points for third parties.

---

## 1. Definition

Ecosystem Design builds an ecosystem as a **system of interacting actors** around a shared platform, rather than as a monolithic product. The API contract comes first; the implementation comes second.

**Distinction:** Ecosystem Design ≠ System Architecture. Ecosystem Design defines *who interacts with whom and why* (the business level). System Architecture defines *how those interactions work technically* (the engineering level).

---

## Forces

_(Optional) The competing pressures the method balances._

| Force | Tension |
|-------|---------|
| API contract stability ↔ speed of feature iteration | API-First (§3) requires teams to define the contract before implementation, but early-stage products need to change quickly. Breaking changes without notice lead to FM.ED.002. |
| Platform openness (extension points) ↔ governance and quality control | Open extension points create network effects (§5, §6). Without a Governance Layer (§2), they also invite spam and low-quality integrations (FM.ED.004). |
| Product core ↔ premature scaling to an ecosystem | The Product → Platform → Ecosystem progression (§4) requires teams to go through the stages in order. Building an ecosystem before there is a product leads to FM.ED.001 and FM.ED.003. |

---

## 2. Three Ecosystem Layers

| Layer | Question | Artifact |
|------|--------|----------|
| **Value Layer** | What value does each participant create? | Value map, JTBD by role |
| **Interaction Layer** | How do participants interact? | API contracts, event schemas, integration patterns |
| **Governance Layer** | Who controls the rules? | Platform policies, SLA, revenue sharing |

---

## 3. API-First as an Ecosystem Strategy

**Principle:** Plan, document, and test the API **before** writing application code.

### Steps

1. **Identify the ecosystem's Bounded Contexts** (components and services).
2. **Design API contracts** between them (OpenAPI, or AsyncAPI for events).
3. **Publish the contracts** before implementation so consumers can start development in parallel.
4. **Implement each component** independently behind its contract.
5. **Monitor API usage** to see how participants actually interact.

### API-First checklist

- [ ] Document the contract (OpenAPI/AsyncAPI).
- [ ] Generate the SDK or client from the contract.
- [ ] Define the versioning scheme (URL path vs. header).
- [ ] Document rate limits and the SLA.
- [ ] Apply a deprecation policy to breaking changes (at least one cycle).

---

## 4. Platform Thinking: From Product to Ecosystem

**Progression:** Product → Platform → Ecosystem

| Stage | Who creates value | Scaling | Example (IWE) |
|--------|-------------------|-----------------|---------------|
| **Product** | The team creates value for users | Linear (more features require more people) | Systems Thinking course |
| **Platform** | The team and third parties create value through APIs | Through third-party contributions | LMS + API for agents |
| **Ecosystem** | All participants create value for one another | Network effects (each participant increases the value for everyone) | Methodology + AI agents + community + partners |

**Key transition (Product → Platform):** An API or extension point lets a third party create value without involving the core team.

**Key transition (Platform → Ecosystem):** Third parties start interacting *with one another* without the platform acting as an intermediary.

---

## 5. Network Effects

| Type | Mechanism | Example (IWE) |
|-----|----------|---------------|
| **Direct** | More users → more value for each user | Club: more members → richer discussions |
| **Indirect (cross-side)** | More participants on one side → more value for the other side | More students → more Mentor Coaches → a better learning experience |
| **Data** | More usage → better AI and personalization | More course completions → a more accurate Digital Twin |

**SOTA 2025-2026:** Platform companies command valuations **2–3× those of** standalone product businesses (network effects and retention).

---

## 6. Seamlessness Patterns

| Pattern | Description | Implementation |
|---------|----------|------------|
| **Single Sign-On** | One account for all components | OAuth/OIDC through a shared identity provider |
| **Unified Data Model** | Users can access their progress and context from any component | Shared data layer / API gateway |
| **Cross-component Navigation** | Users move between components without losing context | Deep linking, state passing |
| **Event-driven Sync** | A change in one component triggers a response in others | Webhooks, event bus (pub/sub) |

---

## 7. Application to IWE

| Aspect | Current | Target |
|--------|---------|---------|
| Identity | Ory (shared identity) | ✅ Unified authentication |
| Data | Neon (platform database) + separate data stores | API layer over the data, Digital Twin API |
| Integrations | Bot as the entry point | Bot + Web + Agent SDK as entry points |
| Third-party | None | Agent Marketplace, partner integrations |

---

## Bias-Annotation

_(Optional) Where a Practitioner's attention tends to drift. This section complements `## 8. Failure modes`: that section covers what goes wrong; this one covers what draws attention away._

| Bias | Direction of distortion |
|------|--------------------------|
| Technical contracts take priority over governance | Practitioners focus on tangible deliverables (the OpenAPI specification and the §3 checklist) and neglect the Governance Layer (§2). Policies and revenue sharing are harder to define, so practitioners defer them until FM.ED.004 occurs. |
| Practitioners overestimate network effects early on | The valuation figure of «2–3×» (§5 SOTA) draws attention to network effects before the Value Layer (§2) has a viable core product. This leads directly to FM.ED.003. |
| Integration count takes priority over integration quality | Practitioners can easily see the number of third parties grow (§7 Third-party). The quality of governance is less visible, so they underestimate its importance until the ecosystem deteriorates (FM.ED.004). |

---

## 8. Failure modes

| ID | Error | Consequence |
|----|--------|-------------|
| FM.ED.001 | Build an ecosystem without a product | No core value to build on |
| FM.ED.002 | Treat the API as an afterthought | Unstable contracts, breaking changes, and loss of partner trust |
| FM.ED.003 | Overdesign the ecosystem at the product stage | Complexity without users, premature abstraction |
| FM.ED.004 | Ignore governance | Declining ecosystem quality, spam, and low-quality integrations |
| FM.ED.005 | Close the platform to third-party extensions | No network effects, linear scaling |

---

## 9. Related Documents

- ECO.D.005: Platform ≠ Product ≠ Ecosystem
- ECO.SOTA.003: Platform Business Models (2025-2026)
- ECO.M.006: Product Strategy
- ECO.ROLE.001 §F5: Architecture

---

> 2026-07-23 — The method card adopts an expanded format (Forces + Bias-Annotation). Reference template: `SPF/pack-template/03-methods/_method-card-template.md`.

