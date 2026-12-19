# Ontology: Intelligence Development Ecosystem

> Domain Ontology based on SPF.SPEC.002.
> Complete Registry of entity kinds, key concepts, and relationships for the ECO Pack.
> Each concept maps to a parent concept in the base SPF Ontology (SPF.SPEC.002, section 2).

---

## 1. Entity Kinds

> This section lists all kinds that the Pack uses: base kinds from SPF and extended kinds that this Pack defines.
> **Required column: "FPF concept"** — the parent concept from the base SPF Ontology.

### 1.1. Base Kinds (from SPF)

| Code | Kind | FPF concept | Definition | ≠ (what it is NOT) |
|------|------|-------------|------------|--------------------|
| `D` | Distinction | A.7 Strict Distinction | A conceptual boundary that creates irreconcilable confusion when crossed | ≠ fact, ≠ definition |

> SPF defines `M` (Method), `WP` (Work Product), `FM` (Failure Mode), `MAP` (Map), `CHR` (Characteristic), and `SOTA` (SoTA), but this Pack does not yet use them.

### 1.2. Extended Kinds (Planned)

> The Pack is at an early stage. Extended kinds will appear here as the Pack grows.

---

## 2. Domain Glossary

> Key Domain concepts. For full definitions, see [01A-bounded-context.md](01A-bounded-context.md).
> **Required column: "Parent concept (SPF)"** — the universal concept in the base SPF Ontology that this Domain term maps to.

| Term | Definition | Parent concept (SPF) | Related to |
|------|------------|----------------------|------------|
| **Ecosystem** | A connected set of organizations (including the Community of Engineer-Managers and Aisystant Corp), people, communities, and technical Systems (the IT Platform and personal and team AI Environments) that support the joint development of people and AI. Rules, Knowledge, and methodologies guide how the Ecosystem operates. Methodology is part of its normative context, not a Component. | U.System | D.ECO.001 |
| **Ecosystem Component** | A resource, Service, or community that performs a specific function within the Ecosystem. | U.Holon | D.ECO.002 |
| **Seamlessness** | The quality of Transitions between Ecosystem stages and Components: the absence of gaps and barriers. | U.Characteristic | D.ECO.003 |
| **Development Path** | An adaptive Trajectory through Ecosystem Components. The Creator's state determines the path. | U.Flow | D.ECO.004 |
| **Entry Point** | The point of first contact with the Ecosystem. An event, a community, or any Component can serve as an Entry Point. | U.Boundary + U.Interaction | D.ECO.005 |
| **Transition** | A move from one Component to another along a Development Path. Transitions are the main unit for measuring Seamlessness. | U.Interaction | — |
| **Ecosystem Quality** | How well the Ecosystem works as a whole and how often participants complete Transitions. It is not just the quality of individual Components. | U.Characteristic | D.ECO.006 |
| **Ecosystem Culture** | Shared Knowledge, Methods, norms, and patterns of thinking and acting that participants pass on: independence and creation, continuous development, action under uncertainty, Systems Thinking, collaboration between people and AI, and work with Knowledge. Ecosystem Culture is neither a Component nor a System. It is the normative context that shapes how participants act and interact. | U.Episteme | D.ECO.007 |

---

## 3. Relationships Between Kinds

| Subject | Relationship | Object | Example |
|---------|--------------|--------|---------|
| Ecosystem | contains → | Component | Ecosystem → course, community, Service |
| Component | connects via → | Transition | Component A → Transition → Component B |
| Development Path | passes through → | Component | Path → Entry Point → Component 1 → Component 2 |
| Seamlessness | is measured by ← | Transition | Seamlessness ← quality of a specific Transition |
| Entry Point | is a → | Component | A webinar is both an Entry Point and a Component |

---

## 4. Kind Hierarchy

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
    └── Social (referral, community)
```

---

## 5. Cross-Pack Relationships

| Concept in this Pack | Related Pack | Concept in the related Pack |
|----------------------|--------------|-----------------------------|
| Development Path | PD (Personal Development) | PD.ROLE.*, PD.STATE.001 — the Creator's state determines the path |
| Service (Component) | DP (Digital Platform) | DP.SYS.*, DP.AISYS.* — IT and AI Systems serve as Ecosystem Services |
| Seamlessness | DP (Digital Platform) | DP.ARCH.001 — the Platform makes Transitions technically seamless |
| Entry Point | PD (Personal Development) | PD.FORM.001 — development programs provide routes from an Entry Point |
| Component (Community of Engineer-Managers) | the Community of Engineer-Managers pack (not published in English) | MIM.FMT.*, MIM.PRG.* — the formats and programs of the Community of Engineer-Managers form an Ecosystem Subsystem. Its methodology is part of the normative context, not a Component. |
| Component (Environment) | DP (Digital Platform) | DP.CONCEPT.002 — personal Environments (IWE) are Ecosystem Components that connect to the Platform |

---

_Ontology based on SPF.SPEC.002. Pack ID: ECO_

