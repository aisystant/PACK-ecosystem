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
summary: One page for anyone responsible for a Work Product. It lists the object types
  used to describe ecosystem systems, the authoritative Registry for each type, the
  identifier format, who maintains the Registry, and how to add an entry. It also
  shows where each system is described.
type: map
updated: 2026-12-18
---

<!-- index-health: skip -->

# [ECO.MAP.004] Attention Objects Index

**Who it is for:** Anyone responsible for a Work Product and the AI agent that checks it. **What question it answers:** What do I call the object I work with, where is it already recorded, and how do I add a new entry without creating my own vocabulary? **What not to look for here:** The entries themselves. The index only shows where to find them. ECO.ARCH.003 specifies what each work must record in the system descriptions.

The index introduces no new concepts. If an object type is missing, do not create a new Registry. Ask the index owner.

<details open><!-- fold -->
<summary>
<a id="1-object-types"></a>

## 1. Object types and their Registries

</summary>

| Object type | Kind (from the Concept and Kind Registry; “not established” means the term is absent from the Registry) | Authoritative Registry | Identifier | Who maintains it | How to add an entry |
|---|---|---|---|---|---|
| System | system | Platform and IWE: DP.ARCH.001 §2 (boundaries, what does not count as a system, and the “Systems, Releases, and Release Owners” table, which is the single system list for document 4). Ecosystem level: §2 below | Name from the list (a permanent code remains an open question in ECO.ARCH.003) | The owner of the related work | Propose a row with the kind and boundary. The pilot resolves disputed boundaries |
| Functional Subsystem | system (functional decomposition) | Platform: the digital platform Pack's architecture registries at [architecture-registry/](https://github.com/aisystant/PACK-digital-platform/tree/main/pack/digital-platform/architecture-registry) (reader-friendly copy: [architecture-registry.md](https://github.com/aisystant/PACK-digital-platform/blob/main/pack/digital-platform/architecture-registry.md)), in subsystems.yaml. DP.ARCH.001 §4.1 generates its rows and “Modules” column from that file. The section owner writes “What it does for the whole” by hand. IWE: DP.ARCH.001 §4.2 until the entries move to the registries | Name based on function (for example, “Knowledge Router”); permanent key in the Registry | The owners of the related Platform and IWE work, respectively | Send the request to the owner of the related Platform or IWE work. The owner of the relevant section updates the Registry. For IWE, the owner first checks the existing functions against DP.ARCH.001 §16 |
| Module | system (structural decomposition) | Platform: the digital platform Pack's architecture registries at [architecture-registry/](https://github.com/aisystant/PACK-digital-platform/tree/main/pack/digital-platform/architecture-registry) (reader-friendly copy: [architecture-registry.md](https://github.com/aisystant/PACK-digital-platform/blob/main/pack/digital-platform/architecture-registry.md)), in modules.yaml and environment.yaml (environment systems). IWE: DP.ARCH.001 §5.2 and §5.4. DP.ARCH.001 §5.1 and §5.3 still use manually maintained tables | Name of the program, Service, or database | The owners of the related Platform and IWE work, respectively | Send the request to the owner of the related Platform or IWE work. The owner of the relevant section updates the Registry |
| Placement | not established | Platform: the digital platform Pack's architecture registries at [architecture-registry/](https://github.com/aisystant/PACK-digital-platform/tree/main/pack/digital-platform/architecture-registry) (reader-friendly copy: [architecture-registry.md](https://github.com/aisystant/PACK-digital-platform/blob/main/pack/digital-platform/architecture-registry.md)), with hosting sites in environment.yaml and the “hosted on” relation in links.yaml. IWE: DP.ARCH.001 §6.2. DP.ARCH.001 §6.1 still uses a manually maintained table | Hosting site name | The owners of the related Platform and IWE work, respectively | Send the request to the owner of the related Platform or IWE work. The owner of the relevant section updates the Registry |
| “Subsystem → Module” and “Need → Subsystem → Module” mappings | not established | Platform “Subsystem → Module” mapping: the digital platform Pack's architecture registries at [architecture-registry/](https://github.com/aisystant/PACK-digital-platform/tree/main/pack/digital-platform/architecture-registry) (reader-friendly copy: [architecture-registry.md](https://github.com/aisystant/PACK-digital-platform/blob/main/pack/digital-platform/architecture-registry.md)), with the “runs on” relation in links.yaml and generated views in DP.ARCH.001 §4.1 and §11.1a. IWE: DP.ARCH.001 §11.1. “Need → Subsystem → Module” mapping: DP.ARCH.001 §11.2 | Pair of names | The owners of the related Platform and IWE work, respectively | Send the request to the owner of the related Platform or IWE work. The owner of the relevant section updates the Registry. The program updates the views between the generation markers |
| Role | role (a class of systems defined by how they contribute to the work); a role description is a description | DP.ROLE.001 and the DP.ROLE.* descriptions (Platform and IWE); ECO.ROLE.001 (ecosystem) | DP.ROLE.NNN, ECO.ROLE.NNN | The owners of the related work for IWE roles and for Platform and ecosystem roles, respectively | Add a role description to the Pack using nearby entries as a Template |
| Need | description | Document 2 (DP.MAP.005, ECO.MAP.003) | Need number | The owner of the related work | Send a request to the owner of the related work |
| Promise | description | DP.SC.* (Platform Pack, section 08-service-clauses), ECO.SC.* (ecosystem Pack) | DP.SC.NNN, ECO.SC.NNN | The owner of the work named in the Promise | The Promise holder writes the text. The owner of the related work links the Promise to the Need |
| Change | description (a visible change to a system) | Document 4, “Status by Need” | C&lt;Need number&gt;-&lt;sequence number&gt; | The owner of the related work maintains the list. The owner of the work that makes the Change supplies the wording | Send a request to the owner of the related work |
| Result Kind | not established | Result Kind Registry (Platform Pack, result-kinds-registry.yaml) | Kind name | The Registry owner | Add a new kind only with a rule for recognizing it and a way to check it |
| Term Kind | not established | Concept and Kind Registry (Platform Pack, concept-kinds-registry.yaml) | Term | The Registry owner | If a term is absent, its kind is not established. The pilot decides whether to add a new term |
| Claim, observation result, reconciliation result, and identifier map (digital twin records; a digital twin object has the kind of its subject) | not established | ECO.ARCH.002 §4. See ECO.ARCH.002 §3 for ownership of the subject registries (not yet assigned) | As specified in the subject Registry | The Role that maintains the subject Registry | Follow ECO.ARCH.002 §6 |
| Characteristic | characteristic | DP.CHR.001 (Platform Pack) | DP.CHR.001.N | The owner of the related work | Add a row to DP.CHR.001 |
| MCP server instructions for the client AI | description | The system description has no place for these instructions yet (DP.ARCH.001 §7 does not set one aside). The instructions currently live in the Pack and the Method Library Repository | — | The holder of the Open Promise | Open question: whether to add a section in DP.ARCH.001 §7 |
| Work Product and Phase | Work Product: not established; Phase: work plan | The Work Product Registry and Work Product cards in the author's Strategizing Repository | WP-N, Phase N | The author | Follow the Opening Protocol to create a Work Product. Use the next available number for a new Phase |
| Given–When–Then verification scenario | not established | In the Promise it checks; there is no separate Registry | Promise number and scenario number within the Promise | The Promise holder | Add the scenario to the Promise |

</details><!-- /fold -->

<details open><!-- fold -->
<summary>
<a id="2-systems-and-their-descriptions"></a>

## 2. Systems and their descriptions

</summary>

These are the systems that work items link to (ECO.ARCH.003 §3). The first table lists ecosystem-level systems. The second lists systems that appear in the “System” column of document 4.

| System | Where to find the description | Who maintains the description | Description status |
|---|---|---|---|
| Intelligence Development Ecosystem | ECO.ARCH.001, ECO.CONCEPT.001 | The owner of the related work | Which system types it includes remains open |
| Platform | DP.ARCH.001 (§4.1, §5.1, §6.1). Names and relations: the digital platform Pack's architecture registries | The owner of the related work | Both decompositions and Placement are documented |
| IWE (a person's instance) | DP.ARCH.001 (§4.2, §5.2, §6.2) | The owner of the related work | Both decompositions and Placement are documented. Sections §5.2 and §6.2 do not describe the Modules of the author's IWE on the author's server. They cover the server only as a Platform hosting site |
| Iron Human (a person and their IWE) | DP.ARCH.001 §2; see the boundary below | The owner of the related work | Boundary only |
| Person | State store: DP.ARCH.003. This model does not describe the person. See the boundary below | The owner of the related work on the person's digital twin | Boundary only |
| Aisystant Corp | No description; see the boundary below | On 2 December 2026, the pilot assigned the boundary to the owner of the related work. A full description is due when work on organization digital twins resumes (ECO.ARCH.002 §3) | Boundary only. The instance boundary for the digital twin remains undefined (ECO.ARCH.002 §3) |
| Community of Engineer-Managers | The Community of Engineer-Managers pack (not published in English); see the boundary below | On 2 December 2026, the pilot assigned the boundary to the owner of the related work. A full description is due when work on organization digital twins resumes (ECO.ARCH.002 §3) | Boundary only. The instance boundary for the digital twin remains undefined (ECO.ARCH.002 §3) |
| Participant Community | ECO.ARCH.001 §1; see the boundary below | The owner of the related work | Boundary only |

**Author's personal systems** (pilot decision of 2 December 2026): Authors name the system for each personal Work Product, even when the Platform does not track it (ECO.ARCH.003 §3). If the system does not match any system above, add a row to the first table and mark it “author's personal system.” Keep the description in the Work Product card. No Needs, Promises, or Changes are required.

“Template-based IWE” in document 4 and DP.ARCH.001 §2 refers to all installations built from the Template, taken together as the recipients of its Releases. “IWE (a person's instance)” refers to one specific installation. Each digital twin subject in ECO.ARCH.002 §3 matches a system in this table: “IWE installation” matches a person's instance, and “Platform” matches the Platform. Name a Developer IWE instance as specified in ECO.ARCH.003 §3, item 4.

**Boundaries of systems without descriptions** (under ECO.ARCH.003 §5; the pilot accepted these boundaries on 18 November 2026, based on the decisions of 31 October 2026):

| System | Inside the boundary | Outside the boundary | Open questions |
|---|---|---|---|
| Person | The person | Their IWE; descriptions of them on the Platform (the DP.ARCH.003 state store); communities and organizations they belong to | The identifier for a specific person in the digital twin: see the identifier map in ECO.ARCH.002 §4. Establish the basis for processing and the scope of access before implementation (ECO.ARCH.002 §6, item 4) |
| Iron Human | The person and their IWE instance working together | The Platform, whose Services they use; other people | — |
| Aisystant Corp | People in Roles, contracts, and accounts; publishes the global version | The Community; people outside those Roles; the Platform as a technical system (one Platform serves both organizations, DP.ARCH.001 §2) | The instance boundary, the practical question of the digital twin (ECO.ARCH.002 §3), and who maintains the description |
| Community of Engineer-Managers | People in Roles, programs, and regional subscriptions | Same as for Aisystant Corp | Same as for Aisystant Corp |
| Participant Community | Participants, chats, and groups | Organizations; the Platform | The “membership status” axis defines the membership boundary (ECO.ARCH.001 §1) |

The “System” column of document 4 lists parts of the Platform or IWE. It also lists systems from the first table (for example, “Platform,” “Intelligence Development Ecosystem,” or “Community of Engineer-Managers”) when a Change affects the description or structure of the system as a whole. The pilot decided on 2 December 2026 to exclude Packs from this column: a Pack is a description, not a system. The authoritative list is the “Systems, Releases, and Release Owners” table in DP.ARCH.001 §2. The reference table below only shows where to look for descriptions in DP.ARCH.001. A name in document 4 sometimes refers to a group of systems, such as “Open (Open Aisystant, Open for the Community of Engineer-Managers).” If a Phase concerns just one system in that group, use its name from DP.ARCH.001 §2 (for example, “Open Aisystant”). Keep the group name in the document 4 column:

| System (as listed in document 4) | Description |
|---|---|
| Template-based IWE | DP.ARCH.001 §4.2, §5.2 |
| Open (Open Aisystant, Open for the Community of Engineer-Managers), Plus (Aisystant MCP, Community of Engineer-Managers MCP), transitional gateway mcp.aisystant.com | DP.ARCH.001 §7. The test MCP server for the Method Library and the Module of the “Librarian” Subsystem do not have descriptions yet |
| Regional IWE Testbed | DP.ARCH.001 §2, §4.2 |
| Community of Engineer-Managers Bot | DP.ARCH.001 §5.1 |
| Platform websites | DP.ARCH.001 §5.1. The “Showcase” Subsystem describes their function in §4.1 |
| Other Platform programs (recordkeeping, billing, sign-in, databases, event bus, AI executors, and the Method Library program) | DP.ARCH.001 §4.1, §5.1 |
| Global Platform perimeter (GKE, Cloud SQL) | DP.ARCH.001 §2, §6.1 |

</details><!-- /fold -->

