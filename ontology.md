# Ontology: Intelligence Development Ecosystem

> Domain Ontology based on SPF.SPEC.002.
> Complete Registry of entity kinds, key concepts, and relationships for the ECO Pack.
> Each concept maps to a parent concept in the base SPF Ontology (SPF.SPEC.002, section 2).

---

## 1. Entity Kinds

> This Pack uses base kinds from SPF and extended kinds that the Pack defines.
> The **required "FPF concept" column** lists the parent concept from the base SPF Ontology.

### 1.1. Base Kinds (from SPF)

| Code | Kind | FPF concept | Definition | ≠ (what it is NOT) |
|-----|-----|-------------|-------------|-----------------|
| `D` | Distinction | A.7 Strict Distinction | A conceptual boundary. Crossing it creates confusion that cannot be resolved. | ≠ fact, ≠ definition |

> SPF defines `M` (Method), `WP` (Work Product), `FM` (Failure Mode), `MAP` (Map), `CHR` (Characteristic), and `SOTA` (SoTA), but this Pack does not yet use them.

### 1.2. Extended Kinds (Planned)

> This Pack is at an early stage. Extended kinds appear here as the Pack grows.

---

## 2. Domain Glossary

> Key Domain concepts. For full definitions, see [01A-bounded-context.md](01A-bounded-context.md).
> The **required "Parent concept (SPF)" column** lists the universal concept in the base SPF Ontology to which each Domain term maps.

| Term | Definition | Parent concept (SPF) | Related to |
|--------|-------------|---------------------------|----------|
| **Ecosystem** | A connected set of organizations (including the Community of Engineer-Managers and Aisystant Corp), people, communities, and technical Systems (the IT Platform and personal and team AI Environments) that support the joint development of people and AI. Rules, Knowledge, and methodologies form the Ecosystem's normative context. Methodology is part of that context, not a Component. | U.System | D.ECO.001 |
| **Ecosystem Component** | A distinct resource, Service, or Community that performs a specific function within the Ecosystem. | U.Holon | D.ECO.002 |
| **Seamlessness** | The quality of Transitions: the absence of gaps and barriers between Ecosystem stages and Components. | U.Characteristic | D.ECO.003 |
| **Development Path** | An adaptive Trajectory through Ecosystem Components. The Creator's state determines the path. | U.Flow | D.ECO.004 |
| **Entry Point** | The first point of contact with the Ecosystem. It can be an event, a Community, or any other Component. | U.Boundary + U.Interaction | D.ECO.005 |
| **Transition** | A move from one Component to another along a Development Path. Transitions are the primary unit for measuring Seamlessness. | U.Interaction | — |
| **Ecosystem Quality** | How well the Ecosystem fits together and how often people complete Transitions. It depends on more than the quality of individual Components. | U.Characteristic | D.ECO.006 |
| **Ecosystem Culture** | Knowledge, Methods, norms, and patterns of thought and action that participants share and pass on. These include acting independently and creating, developing continuously, acting under uncertainty, applying Systems Thinking, collaborating with AI, and working with Knowledge. Ecosystem Culture is not a Component or a System. It is the normative context that shapes how participants act and interact. | U.Episteme | D.ECO.007 |

---

## 3. Relationships Between Kinds

| Subject | Relationship | Object | Example |
|---------|-----------|--------|--------|
| Ecosystem | contains → | Component | Ecosystem → course, Community, Service |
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
│   ├── Resource (course, book, knowledge base)
│   ├── Service (tool)
│   └── Community (club, group, forum)
├── Transitions (U.Interaction)
│   ├── Automatic (on completion)
│   └── Guided (based on state)
└── Entry Points (U.Boundary)
    ├── Event-based (webinar, event)
    ├── Content-based (article, post)
    └── Social (recommendation, Community)
```

---

## 5. Cross-Pack Relationships

| Concept in this Pack | Related Pack | Concept in that Pack |
|--------------------|---------------|-------------|
| Development Path | PD (Personal Development) | PD.ROLE.*, PD.STATE.001 — The Creator's state determines the Development Path. |
| Service (Component) | DP (Digital Platform) | DP.SYS.*, DP.AISYS.* — IT and AI Systems act as Ecosystem Services. |
| Seamlessness | DP (Digital Platform) | DP.ARCH.001 — The Platform provides technical Seamlessness. |
| Entry Point | PD (Personal Development) | PD.FORM.001 — Development programs provide routes from an Entry Point. |
| Component (IWE Workshop) | the Community of Engineer-Managers pack (not published in English) | MIM.FMT.*, MIM.PRG.* — The formats and programs of the Community of Engineer-Managers form an Ecosystem Subsystem. Its methodology is part of the normative context, not a Component. |
| Component (Environment) | DP (Digital Platform) | DP.CONCEPT.002 — Personal Environments (IWE) are Ecosystem Components that connect to the Platform. |

---

_Ontology based on SPF.SPEC.002. Pack ID: ECO_

