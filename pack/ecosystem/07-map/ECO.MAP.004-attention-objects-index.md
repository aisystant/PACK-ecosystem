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
summary: A single page for anyone responsible for a Work Product. It lists the object
  types used to describe ecosystem systems, the authoritative Registry for each type,
  the identifier format, who maintains the Registry, and how to add an entry. It also
  shows where to find each System description.
type: map
updated: 2026-12-18
---

<!-- index-health: skip -->

# [ECO.MAP.004] Attention Objects Index

**Who this is for:** Anyone responsible for a Work Product, their AI agent, and the Verifier. **What question it answers:** What do I call the object I work with, where is it already recorded, and how do I add a new entry without creating my own vocabulary? **What not to look for here:** The entries themselves. The index only shows where to find them. ECO.ARCH.003 defines what each piece of work must leave in the System descriptions.

The index does not introduce new concepts. If the object type you need is missing, ask the index owner instead of creating a new Registry.

<details open><!-- fold -->
<summary>
<a id="1-object-types"></a>

## 1. Object Types and Their Registries

</summary>

| Object type | Kind (from the Concept and Kind Registry; “not established” means the term is absent) | Authoritative Registry | Identifier | Who maintains it | How to add an entry |
|---|---|---|---|---|---|
| System | System | Platform and IWE: DP.ARCH.001 §2 covers boundaries and what does not count as a System. Its “Systems, Releases, and Release Owners” table is the single list of systems for document 4. For ecosystem-level systems, see §2 below. | Name from the list. A permanent code remains an open question in ECO.ARCH.003. | The maintainers of this pack | Propose a row with the kind and boundary. The pilot resolves boundary disputes. |
| Functional Subsystem | System (functional decomposition) | Platform: the digital platform pack’s [architecture-registry/](https://github.com/aisystant/PACK-digital-platform/tree/main/pack/digital-platform/architecture-registry) (readable copy: [architecture-registry.md](https://github.com/aisystant/PACK-digital-platform/blob/main/pack/digital-platform/architecture-registry.md)), file subsystems.yaml. DP.ARCH.001 §4.1 generates its rows and “Modules” column from this file. Maintainers write “What it does for the whole” manually. IWE: DP.ARCH.001 §4.2, pending migration to the architecture registries. | Name based on function (“Knowledge Router”); permanent key in the Registry | The maintainers of this pack for the Platform and IWE | Send requests to the maintainers of this pack. The relevant section owner updates the Registry. For IWE, the owner first checks existing functions against DP.ARCH.001 §16. |
| Module | System (structural decomposition) | Platform: the digital platform pack’s [architecture-registry/](https://github.com/aisystant/PACK-digital-platform/tree/main/pack/digital-platform/architecture-registry) (readable copy: [architecture-registry.md](https://github.com/aisystant/PACK-digital-platform/blob/main/pack/digital-platform/architecture-registry.md)), files modules.yaml and environment.yaml (environment systems). IWE: DP.ARCH.001 §5.2 and §5.4. DP.ARCH.001 §5.1 and §5.3 still use manually maintained tables. | Name of the program, service, or database | The maintainers of this pack for the Platform and IWE | Send requests to the maintainers of this pack. The relevant section owner updates the Registry. |
| Hosting placement | Not established | Platform: the digital platform pack’s [architecture-registry/](https://github.com/aisystant/PACK-digital-platform/tree/main/pack/digital-platform/architecture-registry) (readable copy: [architecture-registry.md](https://github.com/aisystant/PACK-digital-platform/blob/main/pack/digital-platform/architecture-registry.md)), with hosting locations in environment.yaml and the “hosted on” relation in links.yaml. IWE: DP.ARCH.001 §6.2. DP.ARCH.001 §6.1 still uses a manually maintained table. | Hosting location name | The maintainers of this pack for the Platform and IWE | Send requests to the maintainers of this pack. The relevant section owner updates the Registry. |
| “Subsystem → Module” and “Need → Subsystem → Module” mappings | Not established | Platform “Subsystem → Module” mapping: the digital platform pack’s [architecture-registry/](https://github.com/aisystant/PACK-digital-platform/tree/main/pack/digital-platform/architecture-registry) (readable copy: [architecture-registry.md](https://github.com/aisystant/PACK-digital-platform/blob/main/pack/digital-platform/architecture-registry.md)), with the “runs on” relation in links.yaml and generated views in DP.ARCH.001 §4.1 and §11.1a. IWE: DP.ARCH.001 §11.1. “Need → Subsystem → Module”: DP.ARCH.001 §11.2. | Pair of names | The maintainers of this pack for the Platform and IWE | Send requests to the maintainers of this pack. The relevant section owner updates the Registry. A program updates the views between the build markers. |
| Role | Role (a class of systems defined by their contribution to the work); a Role description is a description | DP.ROLE.001 and DP.ROLE.* descriptions (Platform and IWE); ECO.ROLE.001 (ecosystem) | DP.ROLE.NNN, ECO.ROLE.NNN | The maintainers of this pack for IWE, Platform, and ecosystem roles | Add a Role description to the pack. Follow the neighboring entries. |
| Need | Description | Document 2 (DP.MAP.005, ECO.MAP.003) | Need number | The maintainers of this pack | Send a request to the maintainers of this pack. |
| Promise | Description | DP.SC.* (Platform pack, section 08-service-clauses), ECO.SC.* (ecosystem pack) | DP.SC.NNN, ECO.SC.NNN | The owner named in the Promise | The Promise owner writes the text. The maintainers of this pack link it to the Need. |
| Change | Description (a visible Change to a System) | Document 4, “Status by Need” | C&lt;Need number&gt;-&lt;sequence number&gt; | The maintainers of this pack keep the list. The Change owner writes the wording. | Send a request to the maintainers of this pack. |
| Result kind | Not established | Result Kind Registry (Platform pack, result-kinds-registry.yaml) | Kind name | Registry owner | Add a kind only if it has a recognition rule and a way to verify it. |
| Term kind | Not established | Concept and Kind Registry (Platform pack, concept-kinds-registry.yaml) | Term | Registry owner | An absent term has no established kind. The pilot decides whether to add a new term. |
| Assertion, observation result, reconciliation result, identifier map (Digital Twin records; a Digital Twin object has the same kind as its subject) | Not established | ECO.ARCH.002 §4. ECO.ARCH.002 §3 covers who maintains the subject registries; no one is assigned yet. | As specified by the subject Registry | The Role that maintains the subject Registry | Follow ECO.ARCH.002 §6. |
| Characteristic | Characteristic | DP.CHR.001 (Platform pack) | DP.CHR.001.N | The maintainers of this pack | Add a row to DP.CHR.001. |
| MCP server instructions for the client AI | Description | DP.ARCH.001 §7 does not yet assign a place for these instructions in the System description. They currently live in the pack and the Method Library Repository. | — | Owner of the Open Promise | Open question: whether to add a section in DP.ARCH.001 §7. |
| Work Product and Phase | Work Product: not established; Phase: work plan | Work Product Registry and Work Product cards in the author’s Strategizing Repository | WP-N, Phase N | Author | Follow the Opening protocol to create a Work Product. Use the next available number for a new Phase. |
| Given–When–Then verification scenario | Not established | In the Promise it verifies. There is no separate Registry. | Promise number and scenario number within it | Promise owner | Add the scenario to the Promise. |

</details><!-- /fold -->

<details open><!-- fold -->
<summary>
<a id="2-systems-and-their-descriptions"></a>

## 2. Systems and Their Descriptions

</summary>

This section lists the systems that work links to (ECO.ARCH.003 §3). The first table lists ecosystem-level systems. The second lists the systems that appear in the “System” column of document 4.

| System | Where to find the description | Who maintains it | Description status |
|---|---|---|---|
| Intelligence Development Ecosystem | ECO.ARCH.001, ECO.CONCEPT.001 | The maintainers of this pack | The breakdown by type remains open. |
| Platform | DP.ARCH.001 (§4.1, §5.1, §6.1). Names and relations are in the digital platform pack’s architecture registries. | The maintainers of this pack | Both decompositions and hosting placement are documented. |
| IWE (a person’s instance) | DP.ARCH.001 (§4.2, §5.2, §6.2) | The maintainers of this pack | Both decompositions and hosting placement are documented. §5.2 and §6.2 do not describe the author’s IWE modules on the author’s own server. They describe the server only as a Platform hosting location. |
| Iron Human (a person and their IWE) | DP.ARCH.001 §2; see the boundary below. | The maintainers of this pack | Boundary only |
| Person | State store: DP.ARCH.003. This model does not include a description of the person. See the boundary below. | The maintainers of this pack (Digital Twin of the person) | Boundary only |
| Aisystant Corp | No description. See the boundary below. | On 2 December 2026, the pilot assigned the boundary to the maintainers of this pack. The full description waits until work on organization Digital Twins resumes (ECO.ARCH.002 §3). | Boundary only. The instance boundary for the Digital Twin remains undefined (ECO.ARCH.002 §3). |
| Community of Engineer-Managers | The Community of Engineer-Managers pack (not published in English); see the boundary below. | On 2 December 2026, the pilot assigned the boundary to the maintainers of this pack. The full description waits until work on organization Digital Twins resumes (ECO.ARCH.002 §3). | Boundary only. The instance boundary for the Digital Twin remains undefined (ECO.ARCH.002 §3). |
| Participant community | ECO.ARCH.001 §1; see the boundary below. | The maintainers of this pack | Boundary only |

**Authors’ personal systems** (pilot decision on 2 December 2026): Personal Work Products that the Platform does not track still name their System (ECO.ARCH.003 §3). If the System does not match any System above, add a row to the first table and mark it “author’s personal System.” Keep the description on the Work Product card. No Needs, Promises, or Changes are required.

“Template-based IWE” in document 4 and DP.ARCH.001 §2 refers to all installations built from the template, taken together as the recipient of template Releases. “IWE (a person’s instance)” refers to one particular installation. Every Digital Twin subject in ECO.ARCH.002 §3 corresponds to a System in this table: “IWE installation” means a person’s instance, and “Platform” means the Platform. Name the developer’s instance according to ECO.ARCH.003 §3, item 4.

**Boundaries of systems without descriptions** (under ECO.ARCH.003 §5; the pilot accepted these boundaries on 18 November 2026):

| System | Inside the boundary | Outside the boundary | Open questions |
|---|---|---|---|
| Person | The person | Their IWE; descriptions of the person on the Platform (DP.ARCH.003 state store); communities and organizations they belong to | How to identify a specific person for the Digital Twin: see the identifier map in ECO.ARCH.002 §4. Establish the basis for processing and the scope of access before implementation (ECO.ARCH.002 §6, item 4). |
| Iron Human | The person and their IWE instance working together | The Platform (the Iron Human uses its services); other people | — |
| Aisystant Corp | People in roles, contracts, and accounts; publishes the global edition | The community; people outside those roles; the Platform as a technical System (shared by both organizations, DP.ARCH.001 §2) | The instance boundary and how to implement its Digital Twin (ECO.ARCH.002 §3); who maintains the full description |
| Community of Engineer-Managers | People in roles, programs, and regional subscriptions | Same as for Aisystant Corp | Same as for Aisystant Corp |
| Participant community | Participants, chats, and groups | Organizations; the Platform | The “membership state” axis defines the membership boundary (ECO.ARCH.001 §1). |

The “System” column in document 4 lists parts of the Platform or IWE. It also lists systems from the first table above (for example, “Platform,” “Intelligence Development Ecosystem,” or “Community of Engineer-Managers”) when a Change affects the description or structure of the System as a whole. Do not list a pack in this column. A pack is a description, not a System (pilot decision on 2 December 2026). DP.ARCH.001 §2, “Systems, Releases, and Release Owners,” maintains the authoritative list. The table below is a reference copy that shows where to find the descriptions in DP.ARCH.001. A name in document 4 sometimes refers to a group of systems, such as “Open (Open Aisystant, Open Community of Engineer-Managers).” When work concerns only one System in the group, use its name from DP.ARCH.001 §2, such as “Open Aisystant.” Keep the group name in the column in document 4:

| System (as listed in document 4) | Description |
|---|---|
| Template-based IWE | DP.ARCH.001 §4.2, §5.2 |
| Open (Open Aisystant, Open Community of Engineer-Managers), Plus (Aisystant MCP, Community of Engineer-Managers MCP), transitional gateway mcp.aisystant.com | DP.ARCH.001 §7. The Method Library test MCP server and the Librarian Subsystem module do not yet have descriptions. |
| Regional IWE test environment | DP.ARCH.001 §2, §4.2 |
| Community of Engineer-Managers bot | DP.ARCH.001 §5.1 |
| Platform websites | DP.ARCH.001 §5.1. The Showcase Subsystem provides this function (§4.1). |
| Other Platform programs (tracking, billing, sign-in, databases, event bus, AI executors, and Method Library software) | DP.ARCH.001 §4.1, §5.1 |
| Global Platform deployment (GKE, Cloud SQL) | DP.ARCH.001 §2, §6.1 |

</details><!-- /fold -->

