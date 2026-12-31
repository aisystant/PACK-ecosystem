> **English edition.** Generated from the source by a translation pipeline; this copy is not the source of truth and is not edited by hand. See [TRANSLATION.md](TRANSLATION.md).

# PACK-ecosystem

> **Repository type:** `Pack`

> Pack (domain passport) for the Intelligence Development Ecosystem domain

## What this is

This pack is the **source of truth** for the Intelligence Development Ecosystem domain. The **Intelligence Development Ecosystem** brings together organizations, people, communities, and technical systems so that people and AI can develop together. It includes the Community of Engineer-Managers, the community, the IT platform, Aisystant Corp, personal and team AI environments, and other participants. The Community of Engineer-Managers is an organization within the ecosystem. The IT platform and IWE are technical components of the ecosystem.

**At the individual scale, three systems develop: the person, their AI environment, and the Iron Human, the system they form by working together. The ecosystem has six scales: individual, team, organization, community, society, and civilization.** For a full description of the scales and what the culture includes, see [domain boundaries](pack/ecosystem/01-domain-contract/01A-bounded-context.md).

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
        ├── 04-work-products/          # Work products
        ├── 05-failure-modes/          # Common mistakes
        ├── 06-sota/                   # SoTA annotations
        └── 07-map/                    # Relationship maps
```

## Key concepts

| Concept | Description |
|---------|-------------|
| **Ecosystem** | A system of connected components that support intelligence development |
| **Seamlessness** | The absence of barriers between components |
| **Component** | A resource, service, or community within the ecosystem |
| **Development path** | A trajectory through the components |

## Upstream

- [TserenTserenov/SPF](https://github.com/TserenTserenov/SPF) — Second Principles Framework
- [ailev/FPF](https://github.com/ailev/FPF) — First Principles Framework

## Downstream

- [DS-ecosystem-development](https://github.com/aisystant/DS-ecosystem-development) — ecosystem management

## Non-goals

- Does not contain course content
- Does not describe the IT implementation (see PACK-digital-platform)
- Does not describe personal development (see PACK-personal)

---

*This pack follows SPF (Second Principles Framework).*

## For subscribers (access through the pack catalog)

The subscription gives you **read-only** access to this pack. Use it without editing it. Get updates with `git pull`. To adapt material, copy it into your own pack and credit the source.

**What to look for (example prompts for your agent):**
- “How is the ecosystem positioned? Find the wording in the ecosystem pack.”
- “Describe the user's path from first contact to joining the community.”
- “What services and resources are part of the ecosystem?”
- “Find out how our funnel differs from a traditional course.”

**What this pack does not cover:** presentation techniques (see PACK-rhetoric) and event formats (see the Community of Engineer-Managers pack (not published in English)).

