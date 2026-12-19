> **English edition.** Generated from the source by a translation pipeline; this copy is not the source of truth and is not edited by hand. See [TRANSLATION.md](TRANSLATION.md).

# PACK-ecosystem

> **Repository type:** `Pack`

> Pack (domain passport) for the Intelligence Development Ecosystem domain

## What this is

This Pack is the **source of truth** for the Intelligence Development Ecosystem domain. The **Intelligence Development Ecosystem** brings together organizations, people, communities, and technical systems so that people and AI can develop together. It includes the Community of Engineer-Managers, the community, the IT Platform, Aisystant Corp, personal and team AI environments, and other participants. The Community of Engineer-Managers is an organization within the ecosystem. The IT Platform and IWE are technical components of the ecosystem.

**At the individual level, three systems develop: the person, their AI environment, and the “iron person,” the system they form by working together. The ecosystem has six levels of analysis: individual, team, organization, community, society, and civilization.** See the [domain boundaries](pack/ecosystem/01-domain-contract/01A-bounded-context.md) for a full description of the levels and what makes up the ecosystem's culture.

## Repository type

- **Type**: Pack
- **Source of truth**: Yes
- **Domain**: Intelligence Development Ecosystem

## Structure

```
PACK-ecosystem/
├── README.md
├── REPO-TYPE.md
└── pack/
    └── ecosystem/
        ├── 00-pack-manifest.md        # Pack metadata
        ├── 01-domain-contract/        # Domain contract
        │   ├── 01A-bounded-context.md
        │   └── 01B-distinctions.md
        ├── 02-domain-entities/        # Domain entities
        ├── 03-methods/                # Assessment methods
        ├── 04-work-products/          # Work Products
        ├── 05-failure-modes/          # Common failure modes
        ├── 06-sota/                   # SoTA annotations
        └── 07-map/                    # Relationship maps
```

## Key concepts

| Concept | Description |
|---------|-------------|
| **Ecosystem** | A system of connected components that support intelligence development |
| **Seamlessness** | The absence of barriers between components |
| **Component** | A resource, service, or community in the ecosystem |
| **Development Path** | A trajectory through the components |

## Upstream

- [TserenTserenov/SPF](https://github.com/TserenTserenov/SPF) — Second Principles Framework
- [ailev/FPF](https://github.com/ailev/FPF) — First Principles Framework

## Downstream

- [DS-ecosystem-development](https://github.com/aisystant/DS-ecosystem-development) — ecosystem management

## Non-goals

- Does NOT contain course content
- Does NOT describe the IT implementation (see PACK-digital-platform)
- Does NOT describe personal development (see PACK-personal)

---

*This Pack follows SPF (Second Principles Framework)*

## For subscribers (access through the Pack catalog)

Your subscription gives you **read-only** access to this Pack. Use it without editing it. To get updates, run `git pull`. To make your own adaptations, copy the material into your own Pack and credit the source.

**What to look for here (example prompts for your agent):**
- “How do we position the ecosystem? Find the wording in the ecosystem Pack.”
- “Describe the user's path from first contact to joining the community.”
- “What services and resources are part of the ecosystem?”
- “Find out how our funnel differs from a traditional course.”

**What you will not find here:** presentation techniques (see PACK-rhetoric) or event formats (see the Community of Engineer-Managers pack (not published in English)).

