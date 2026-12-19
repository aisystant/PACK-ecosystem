# Ontology: Intelligence Development Ecosystem

> Domain Ontology based on SPF.SPEC.002.
> Complete Registry of entity kinds, key concepts, and relationships for the ECO Pack.
> Each concept maps to a parent concept in the base SPF Ontology (SPF.SPEC.002, Section 2).

---

## 1. Entity Kinds

> This Pack uses base kinds from SPF and extended kinds that it defines.
> **Required column: "FPF concept"** — the parent concept in the base SPF Ontology.

### 1.1. Base Kinds (from SPF)

| Code | Kind | FPF concept | Definition | ≠ (what it is NOT) |
|-----|-----|-------------|-------------|-----------------|
| `D` | Distinction | A.7 Strict Distinction | A conceptual boundary. Crossing it creates confusion that cannot be resolved. | ≠ fact, ≠ definition |

> SPF defines `M` (Method), `WP` (Work Product), `FM` (Failure Mode), `MAP` (Map), `CHR` (Characteristic), and `SOTA` (SoTA), but this Pack does not use them yet.

### 1.2. Extended Kinds (Planned)

> The Pack is at an early stage. This section lists extended kinds as the Pack adds them.

---

## 2. Domain Glossary

> Key Domain concepts. For full definitions, see [01A-bounded-context.md](01A-bounded-context.md).
> **Required column: "Parent concept (SPF)"** — the universal concept in the base SPF Ontology to which the Domain term belongs.

| Term | Definition | Parent concept (SPF) | Related to |
|--------|-------------|---------------------------|----------|
| **Ecosystem** | A connected set of organizations (including the Community of Engineer-Managers and Aisystant Corp), people, communities, and technical Systems (the IT Platform and personal and team AI Environments) that support the joint development of people and AI. Rules, Knowledge, and methodologies guide the Ecosystem. Methodology is part of its normative context, not a Component. | U.System | D.ECO.001 |
| **Ecosystem Component** | A distinct resource, Service, or community that performs a specific function within the Ecosystem. | U.Holon | D.ECO.002 |
| **Seamlessness** | The quality of Transitions between Ecosystem stages and Components: how well they avoid gaps and barriers. | U.Characteristic | D.ECO.003 |
| **Development Path** | An adaptive Trajectory through Ecosystem Components. The Creator's state determines the path. | U.Flow | D.ECO.004 |
| **Entry Point** | The first point of contact with the Ecosystem. It can be an event, a community, or any Component. | U.Boundary + U.Interaction | D.ECO.005 |
| **Transition** | A move from one Component to another along a Development Path. Transitions are the main basis for measuring Seamlessness. | U.Interaction | — |
| **Ecosystem Quality** | How well the Ecosystem fits together and how often participants complete Transitions. The quality of individual Components alone does not determine it. | U.Characteristic | D.ECO.006 |
| **Ecosystem Culture** | The Knowledge, Methods, norms, and patterns of thought and action that participants share and pass on. These include autonomy and creation, continuous development, acting under uncertainty, Systems Thinking, collaboration between people and AI, and working with Knowledge. Ecosystem Culture is not a Component or a System. It is the normative context that shapes how participants act and interact. | U.Episteme | D.ECO.007 |

---

## 3. Relationships Between Kinds

| Subject | Relationship | Object | Example |
|---------|-----------|--------|--------|
| Ecosystem | contains → | Component | Ecosystem → course, community, Service |
| Component | connects via → | Transition | Component A → Transition → Component B |
| Development Path | passes through → | Component | Development Path → Entry Point → Component 1 → Component 2 |
| Seamlessness | is measured by ← | Transition | Seamlessness ← quality of a specific Transition |
| Entry Point | is a → | Component | A webinar is both an Entry Point and a Component |

---

## 4. Type Hierarchy

```
Ecosystem (U.System)
├── Components (U.Holon)
│   ├── Platform (shared System)
│   ├── Environment / IWE (personal System)
│   ├── Resource (course, book, Knowledge base)
│   ├── Service (tool)
│   └── Community (club, group, forum)
├── Transitions (U.Interaction)
│   ├── Automatic (on completion)
│   └── Guided (based on state)
└── Entry Points (U.Boundary)
    ├── Event-based (webinar, event)
    ├── Content-based (article, post)
    └── Social (recommendation, community)
```

---

## 5. Cross-Pack Relationships

| Concept in This Pack | Related Pack | Concept in the Related Pack |
|--------------------|---------------|-------------|
| Development Path | PD (Personal Development) | PD.ROLE.*, PD.STATE.001 — the Creator's state determines the path |
| Service (Component) | DP (Digital Platform) | DP.SYS.*, DP.AISYS.* — IT Systems and AI Systems serve as Ecosystem Services |
| Seamlessness | DP (Digital Platform) | DP.ARCH.001 — the Platform makes technical Transitions seamless |
| Entry Point | PD (Personal Development) | PD.FORM.001 — Development Programs provide paths from an Entry Point |
| Component (Community of Engineer-Managers) | the Community of Engineer-Managers pack (not published in English) | MIM.FMT.*, MIM.PRG.* — the formats and programs of the Community of Engineer-Managers form an Ecosystem Subsystem. Its methodology is part of the normative context, not a Component. |
| Component (Environment) | DP (Digital Platform) | DP.CONCEPT.002 — personal Environments (IWE) are Ecosystem Components that connect to the Platform |

---

_Ontology based on SPF.SPEC.002. Pack ID: ECO_

