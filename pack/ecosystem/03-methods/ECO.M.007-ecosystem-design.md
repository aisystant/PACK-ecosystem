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

> **Purpose:** Design the ecosystem as a coherent system of components with API contracts, network effects, and extension points for third parties.

---

## 1. Definition

Ecosystem Design builds an ecosystem as a **system of interacting actors** around a shared platform rather than as a monolithic product. The core principle: the API contract comes first, and the implementation comes second.

**Distinction:** Ecosystem Design ≠ System Architecture. Ecosystem Design defines *who interacts with whom and why* (the business level). System Architecture defines *how those interactions work* (the engineering level).

---

## Forces

_(Optional) The competing pressures this method balances._

| Force | Tension |
|-------|---------|
| API contract stability ↔ speed of feature iteration | API-First (§3) requires teams to define the contract before implementation, but an early-stage product needs to change quickly. Breaking changes without notice lead to FM.ED.002. |
| Platform openness (extension points) ↔ governance and quality control | Open extension points generate network effects (§5, §6). Without a Governance Layer (§2), they also attract spam and low-quality integrations (FM.ED.004). |
| Product core ↔ premature ecosystem scaling | The Product → Platform → Ecosystem progression (§4) requires teams to go through the stages in order. Trying to build an ecosystem before there is a product leads to FM.ED.001 and FM.ED.003. |

---

## 2. Three layers of the ecosystem

| Layer | Question | Artifact |
|------|--------|----------|
| **Value Layer** | What value does each participant create? | Value map, JTBD by role |
| **Interaction Layer** | How do participants interact? | API contracts, event schemas, integration patterns |
| **Governance Layer** | Who sets and enforces the rules? | Platform policies, SLA, revenue sharing |

---

## 3. API-First as an ecosystem strategy

**Principle:** Plan, document, and test the API **before** writing application code.

### Steps

1. **Identify the ecosystem's Bounded Contexts** (components, services).
2. **Design API contracts** between them (OpenAPI, or AsyncAPI for events).
3. **Publish the contracts** before implementation so consumers can start development in parallel.
4. **Implement each component** independently behind its contract.
5. **Monitor API usage** to see how participants actually interact.

### API-First checklist

- [ ] The contract uses OpenAPI or AsyncAPI.
- [ ] The build generates the SDK or client from the contract.
- [ ] The contract defines versioning (URL path vs header).
- [ ] The contract documents rate limiting and the SLA.
- [ ] The deprecation policy requires at least one cycle before a breaking change.

---

## 4. Platform Thinking: from product to ecosystem

**Progression:** Product → Platform → Ecosystem

| Stage | Who creates value | How it scales | Example (IWE) |
|--------|-------------------|-----------------|---------------|
| **Product** | The team creates value for users | Linear scaling (more features require more people) | Systems Thinking course |
| **Platform** | The team and third parties create value through APIs | Third-party contributions expand what the platform offers | LMS + API for agents |
| **Ecosystem** | All participants create value for one another | Network effects (each participant increases value for everyone) | Methodology + AI agents + Community + partners |

**Key transition (Product → Platform):** A third party can use an API or extension point to create value without involving the core team.

**Key transition (Platform → Ecosystem):** Third parties begin interacting *with one another* without the platform acting as an intermediary.

---

## 5. Network effects

| Type | Mechanism | Example (IWE) |
|-----|----------|---------------|
| **Direct** | More users → more value for each user | Club: more members → richer discussions |
| **Indirect (cross-side)** | More participants on one side → more value for the other | More students → more Mentor Coaches → a better learning experience |
| **Data** | More usage → better AI and personalization | More completions → a more accurate Digital Twin |

**SOTA 2025-2026:** Companies that use a platform model command valuations **2–3 times those of** standalone product companies (network effects and retention).

---

## 6. Seamlessness Patterns

| Pattern | Description | Implementation |
|---------|----------|------------|
| **Single Sign-On** | One account for all components | OAuth/OIDC through a shared identity provider |
| **Unified Data Model** | Every component can access progress and context | Shared data layer / API gateway |
| **Cross-component Navigation** | Users move between components without losing context | Deep linking, state passing |
| **Event-driven Sync** | A change in one component triggers a response in others | Webhooks, event bus (pub/sub) |

---

## 7. Application to IWE

| Aspect | Current state | Target state |
|--------|---------|---------|
| Identity | Ory (shared identity) | ✅ Unified authentication |
| Data | Neon (platform database) + separate data stores | API layer over the data, Digital Twin API |
| Integrations | Bot as the entry point | Bot + Web + Agent SDK as entry points |
| Third-party | None | Agent Marketplace, partner integrations |

---

## Bias-Annotation

_(Optional) Where the Practitioner's attention tends to drift. `## 8. Failure modes` describes what goes wrong. This section describes where attention goes instead._

| Bias | Direction of distortion |
|------|--------------------------|
| The technical contract matters more than governance | Practitioners focus on concrete deliverables (the OpenAPI specification and the §3 checklist) and pay less attention to the Governance Layer (§2). Policies and revenue sharing take more effort to define, so practitioners put them off until FM.ED.004 appears. |
| Practitioners overestimate early network effects | The 2–3× valuation figure (§5 SOTA) draws attention to network effects before the Value Layer (§2) has a viable product core. This leads directly to FM.ED.003. |
| The number of integrations matters more than their quality | Practitioners can easily track the growing number of third parties (§7 Third-party), but they cannot see governance quality as readily. They underestimate its importance until the ecosystem deteriorates (FM.ED.004). |

---

## 8. Failure modes

| ID | Error | Consequence |
|----|--------|-------------|
| FM.ED.001 | Build an ecosystem without a product | No core value to build on |
| FM.ED.002 | Treat the API as an afterthought | Unstable contracts, breaking changes, and loss of partner trust |
| FM.ED.003 | Overdesign the ecosystem at the product stage | Complexity without users and premature abstraction |
| FM.ED.004 | Ignore governance | Lower ecosystem quality, spam, and low-quality integrations |
| FM.ED.005 | Close the platform to extensions | No network effects and linear scaling |

---

## 9. Related documents

- ECO.D.005: Platform ≠ Product ≠ Ecosystem
- ECO.SOTA.003: Platform Business Models (2025-2026)
- ECO.M.006: Product Strategy
- ECO.ROLE.001 §F5: Architecture

---

> Format reference: `SPF/pack-template/03-methods/_method-card-template.md`.

