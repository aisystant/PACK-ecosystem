---
created: 2026-11-18
id: ECO.MAP.004
name: Attention Objects Index
name_en: Attention Objects Index
owner: pilot
related:
- ECO.ARCH.003
- ECO.ARCH.002
- ECO.MAP.003
- DP.ARCH.001
s2r_families:
- F0
status: draft
summary: A one-page reference for anyone responsible for a Work Product. It lists
  the object types used to describe ecosystem systems, the authoritative Registry
  and identifier format for each type, who maintains each Registry, how to add an
  entry, and where to find each System description.
type: map
updated: 2026-12-18
---

<!-- index-health: skip -->

# [ECO.MAP.004] Attention Objects Index

**Who this is for:** Anyone responsible for a Work Product, and the AI agent that checks their work. **What this answers:** What do I call the object I am working with, where is it already recorded, and how do I add a new entry without creating my own vocabulary? **What you will not find here:** The entries themselves. The index only tells you where to find them. ECO.ARCH.003 sets out what the work must leave in the System descriptions.

The index does not introduce new concepts. If the object type you need is missing, ask the index owner instead of creating a new Registry.

<details open><!-- fold -->
<summary>
<a id="1-object-types"></a>

## 1. Object types and their Registries

</summary>

| Object type | Kind (from the Concept and Kind Registry; “not established” means the term is absent from that Registry) | Authoritative Registry | Identifier | Maintainer | How to add an entry |
|---|---|---|---|---|---|
| System | System | Platform and IWE: DP.ARCH.001 §2 covers boundaries, explains what does not count as a System, and contains “Systems, Releases, and Release Owners,” the single list of Systems for Document 4. Ecosystem level: see §2 below. | Name from the list. A stable code remains an open question in ECO.ARCH.003. | The maintainers of this pack | Propose a row with the kind and boundary. The pilot resolves disputed boundaries. |
| Functional Subsystem | System (functional decomposition) | Platform: the digital platform pack’s [architecture-registry/](https://github.com/aisystant/PACK-digital-platform/tree/main/pack/digital-platform/architecture-registry) ([architecture-registry.md](https://github.com/aisystant/PACK-digital-platform/blob/main/pack/digital-platform/architecture-registry.md) is the readable copy), specifically subsystems.yaml. DP.ARCH.001 §4.1 draws its rows and the “Modules” column from this file. The section owner writes “What it does for the whole” by hand. IWE: DP.ARCH.001 §4.2 until the entries move to the Registry. | Name based on the function, such as “Knowledge Router,” and a stable key in the Registry | The maintainers of this pack | Send requests to the maintainers of this pack. The relevant section owner updates the Registry. For IWE, the owner first checks existing functions against DP.ARCH.001 §16. |
| Module | System (structural decomposition) | Platform: the digital platform pack’s [architecture-registry/](https://github.com/aisystant/PACK-digital-platform/tree/main/pack/digital-platform/architecture-registry) ([architecture-registry.md](https://github.com/aisystant/PACK-digital-platform/blob/main/pack/digital-platform/architecture-registry.md) is the readable copy), specifically modules.yaml and environment.yaml (Environment Systems). IWE: DP.ARCH.001 §§5.2 and 5.4. The tables in DP.ARCH.001 §§5.1 and 5.3 are still maintained by hand. | Proper name of the program, Service, or database | The maintainers of this pack | Send requests to the maintainers of this pack. The relevant section owner updates the Registry. |
| Deployment location | Not established | Platform: the digital platform pack’s [architecture-registry/](https://github.com/aisystant/PACK-digital-platform/tree/main/pack/digital-platform/architecture-registry) ([architecture-registry.md](https://github.com/aisystant/PACK-digital-platform/blob/main/pack/digital-platform/architecture-registry.md) is the readable copy). Find hosting sites in environment.yaml and the “is hosted on” relationship in links.yaml. IWE: DP.ARCH.001 §6.2. The table in DP.ARCH.001 §6.1 is still maintained by hand. | Hosting site name | The maintainers of this pack | Send requests to the maintainers of this pack. The relevant section owner updates the Registry. |
| “Subsystem → Module” and “Need → Subsystem → Module” mappings | Not established | Platform “Subsystem → Module”: the digital platform pack’s [architecture-registry/](https://github.com/aisystant/PACK-digital-platform/tree/main/pack/digital-platform/architecture-registry) ([architecture-registry.md](https://github.com/aisystant/PACK-digital-platform/blob/main/pack/digital-platform/architecture-registry.md) is the readable copy), specifically the “runs on” relationship in links.yaml. DP.ARCH.001 §§4.1 and 11.1a contain the generated views. IWE: DP.ARCH.001 §11.1. “Need → Subsystem → Module”: DP.ARCH.001 §11.2. | Pair of names | The maintainers of this pack | Send requests to the maintainers of this pack. The relevant section owner updates the Registry. The program updates the views between the build markers. |
| Role | Role (type: a class of Systems grouped by their contribution to the work); a Role description is a description | DP.ROLE.001 and DP.ROLE.* descriptions (Platform and IWE); ECO.ROLE.001 (ecosystem) | DP.ROLE.NNN, ECO.ROLE.NNN | The maintainers of this pack | Add a Role description to the pack using nearby descriptions as examples. |
| Need | Description | Document 2 (DP.MAP.005, ECO.MAP.003) | Need number | The maintainers of this pack | Send a request to the maintainers of this pack. |
| Promise | Description | DP.SC.* (platform pack, section 08-service-clauses), ECO.SC.* (ecosystem pack) | DP.SC.NNN, ECO.SC.NNN | The owner named in the Promise | The Promise owner writes the text. The maintainers of this pack link it to the Need. |
| Change | Description (observable Change to a System) | Document 4, “State by Need.” Its working records map each code to a Work Product. | C&lt;Need number&gt;-&lt;sequence number&gt; | The maintainers of this pack maintain the list. The Change owner writes the entry. | Send a request to the maintainers of this pack. |
| Result Kind | Not established | Result Kind Registry (platform pack, result-kinds-registry.yaml) | Kind name | Registry owner | Add a new kind only if it has a recognition rule and a way to verify it. |
| Term Kind | Not established | Concept and Kind Registry (platform pack, concept-kinds-registry.yaml) | Term | Registry owner | If a term is absent from the Registry, its kind is not established. The pilot decides whether to add a new term. |
| Assertion, observation result, reconciliation result, and identifier map (digital twin records; a digital twin object has the same kind as its subject) | Not established | ECO.ARCH.002 §4. See ECO.ARCH.002 §3 for who maintains the subject Registries. These maintainers are not yet assigned. | As defined in the subject Registry | The Role that maintains the subject Registry | Follow ECO.ARCH.002 §6. |
| Characteristic | Characteristic | DP.CHR.001 (platform pack) | DP.CHR.001.N | The maintainers of this pack | Add a row to DP.CHR.001. |
| MCP server instructions for the client AI | Description | The System description has no dedicated place for these instructions yet (DP.ARCH.001 §7). They currently live in the pack and the Method Library Repository. | — | Open Promise owner | Open question: whether to add a section in DP.ARCH.001 §7. |
| Work Product and Phase | Work Product: not established. Phase: work plan. | Work Product Registry and Work Product cards in the author’s Strategizing Repository | WP-N, Phase N | Author | Follow the Opening Protocol to create a Work Product. Use the next available number for a new Phase. |
| Given–When–Then test scenario | Not established | In the Promise it checks. There is no separate Registry. | Promise number and scenario number within that Promise | Promise owner | Add the scenario to the Promise. |

</details><!-- /fold -->

<details open><!-- fold -->
<summary>
<a id="2-systems-and-their-descriptions"></a>

## 2. Systems and their descriptions

</summary>

This section lists the Systems that work links to (ECO.ARCH.003 §3). The first table lists ecosystem-level Systems. The second lists Systems that appear in the “System” column of Document 4.

| System | Where to find the description | Who maintains the description | Status of the description |
|---|---|---|---|
| Intelligence Development Ecosystem | ECO.ARCH.001, ECO.CONCEPT.001 | The maintainers of this pack | The inventory by type remains open. |
| Platform | DP.ARCH.001 (§§4.1, 5.1, and 6.1). Find names and links in the digital platform pack’s Architecture Registry. | The maintainers of this pack | Covers both decompositions and Deployment locations. |
| IWE (an individual installation) | DP.ARCH.001 (§§4.2, 5.2, and 6.2) | The maintainers of this pack | Covers both decompositions and Deployment locations. Sections 5.2 and 6.2 do not describe the Modules of the author’s IWE on their own server. They describe the server only as a Platform hosting site. |
| Iron Human (a person and their IWE) | DP.ARCH.001 §2. See the boundary below. | The maintainers of this pack | Boundary only. |
| Person | DP.ARCH.003 describes the state store. This model does not describe the person. See the boundary below. | The maintainers of this pack (for the person’s digital twin) | Boundary only. |
| Aisystant Corp | No description. See the boundary below. | On 2 December 2026, the pilot assigned the boundary to the maintainers of this pack. A full description waits until work on organization digital twins resumes (ECO.ARCH.002 §3). | Boundary only. The instance boundary for the digital twin is not defined (ECO.ARCH.002 §3). |
| Community of Engineer-Managers | The Community of Engineer-Managers pack (not published in English). See the boundary below. | On 2 December 2026, the pilot assigned the boundary to the maintainers of this pack. A full description waits until work on organization digital twins resumes (ECO.ARCH.002 §3). | Boundary only. The instance boundary for the digital twin is not defined (ECO.ARCH.002 §3). |
| Community of participants | ECO.ARCH.001 §1. See the boundary below. | The maintainers of this pack | Boundary only. |

**Authors’ personal Systems** (pilot decision of 2 December 2026): Personal Work Products outside Platform tracking also name their System (ECO.ARCH.003 §3). If the System does not match any entry above, add a row to the first table and mark it “author’s personal System.” Keep the description in the Work Product card. No Needs, Promises, or Changes are required.

“Template-based IWE” in Document 4 and DP.ARCH.001 §2 means all installations built from the template, taken together as recipients of its Releases. “IWE (an individual installation)” means one specific installation. Each digital twin subject in ECO.ARCH.002 §3 maps to a System in this table: “IWE installation” maps to an individual installation, and “Platform” maps to the Platform. Name a developer’s instance according to ECO.ARCH.003 §3, item 4.

**Boundaries of Systems without descriptions** (under ECO.ARCH.003 §5; the pilot accepted these boundaries on 18 November 2026, following decisions made on 31 October 2026):

| System | Inside the boundary | Outside the boundary | Open questions |
|---|---|---|---|
| Person | The person | Their IWE; descriptions of the person on the Platform (the state store in DP.ARCH.003); communities and organizations they belong to | The identifier map in ECO.ARCH.002 §4 covers how to identify a specific person for the digital twin. Resolve the basis for data processing and the scope of access before implementation (ECO.ARCH.002 §6, item 4). |
| Iron Human | The person and their IWE instance working together | The Platform, whose Services the Iron Human uses; other people | — |
| Aisystant Corp | People acting in Roles, contracts, accounts; publisher of the global edition | The Community; people outside their Roles; the Platform as a technical System shared by both organizations (DP.ARCH.001 §2) | The instance boundary and how to implement its digital twin in practice (ECO.ARCH.002 §3); who maintains the description |
| Community of Engineer-Managers | People acting in Roles, programs, regional subscriptions | Same as for Aisystant Corp | Same as for Aisystant Corp |
| Community of participants | Participants, chats, groups | Organizations; the Platform | The “membership state” axis defines the membership boundary (ECO.ARCH.001 §1). |

The “System” column in Document 4 lists parts of the Platform or IWE. It also lists Systems from the first table above, such as the Platform, the Intelligence Development Ecosystem, and the Community of Engineer-Managers, when a Change affects the description or structure of the whole System. Do not list a Pack in this column. The pilot decided on 2 December 2026 that a Pack is a description, not a System. DP.ARCH.001 §2, “Systems, Releases, and Release Owners,” maintains the authoritative list. The table below is a reading copy that points to the relevant sections of DP.ARCH.001. A name in Document 4 sometimes refers to a group of Systems, such as “Open (Open Aisystant, Open for the Community of Engineer-Managers).” If a Phase deals with one System in the group, use the name from DP.ARCH.001 §2, such as “Open Aisystant.” Keep the group name in the Document 4 column:

| System (as listed in Document 4) | Description |
|---|---|
| Template-based IWE | DP.ARCH.001 §§4.2 and 5.2 |
| Open (Open Aisystant, Open for the Community of Engineer-Managers), Plus (Aisystant MCP, MCP for the Community of Engineer-Managers), transitional gateway mcp.aisystant.com | DP.ARCH.001 §7. The Method Library test MCP and the Module for the Librarian Subsystem do not yet have descriptions. |
| Regional IWE test environment | DP.ARCH.001 §§2 and 4.2 |
| Community of Engineer-Managers bot | DP.ARCH.001 §5.1 |
| Platform websites | DP.ARCH.001 §5.1. See the Showcase Subsystem in §4.1 for their function. |
| Other Platform programs (recordkeeping, billing, sign-in, databases, event bus, AI executors, and the Method Library program) | DP.ARCH.001 §§4.1 and 5.1 |
| Global Platform environment (GKE, Cloud SQL) | DP.ARCH.001 §§2 and 6.1 |

</details><!-- /fold -->

