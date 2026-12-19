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
  types used to describe ecosystem systems, the authoritative registry for each type,
  its identifier format, who maintains it, and how to add an entry. It also shows
  where to find each system description.
type: map
updated: 2026-12-18
---

<!-- index-health: skip -->

# [ECO.MAP.004] Attention Objects Index

**Who it is for:** anyone responsible for a Work Product and the AI agent that checks it. **What question it answers:** what should I call the object I am working with, where is it already recorded, and how do I add a new one without creating my own vocabulary? **What not to look for here:** the entries themselves. The index only shows where to find them. ECO.ARCH.003 defines what each work item must record in the system descriptions.

The index does not introduce new concepts. If an object type is missing, do not create a registry. Ask the index owner.

<details open><!-- fold -->
<summary>
<a id="1-object-types"></a>

## 1. Object types and their registries

</summary>

| Object type | Kind (according to the concept and kind registry; “not established” means the term does not appear in the registry) | Authoritative registry | Identifier | Who maintains it | How to add an entry |
|---|---|---|---|---|---|
| System | system | Platform and IWE: DP.ARCH.001 §2 covers boundaries and what does not count as a system. Its “Systems, Releases, and Release Owners” table is the single list of systems for document 4. Ecosystem level: §2 below. | Name from the list. A permanent code remains an open question in ECO.ARCH.003. | The maintainers of this pack | Propose a row with the kind and boundary. The pilot resolves boundary disputes. |
| Functional Subsystem | system (functional decomposition) | Platform: architecture registries in the digital platform pack, [architecture-registry/](https://github.com/aisystant/PACK-digital-platform/tree/main/pack/digital-platform/architecture-registry) (readable copy: [architecture-registry.md](https://github.com/aisystant/PACK-digital-platform/blob/main/pack/digital-platform/architecture-registry.md)), file subsystems.yaml. DP.ARCH.001 §4.1 takes its rows and “Modules” column from this file. The “Contribution to the whole” column is maintained manually. IWE: DP.ARCH.001 §4.2 until the entries move to the registries. | Name based on the function (“Knowledge Router”), plus a permanent key in the registry | The maintainers of this pack | Send requests to the maintainers of this pack. The owner of the relevant section updates the registry. For IWE, the owner first checks the existing functions in DP.ARCH.001 §16. |
| Module | system (structural decomposition) | Platform: architecture registries in the digital platform pack, [architecture-registry/](https://github.com/aisystant/PACK-digital-platform/tree/main/pack/digital-platform/architecture-registry) (readable copy: [architecture-registry.md](https://github.com/aisystant/PACK-digital-platform/blob/main/pack/digital-platform/architecture-registry.md)), files modules.yaml and environment.yaml (systems in the environment). IWE: DP.ARCH.001 §5.2 and §5.4. DP.ARCH.001 §5.1 and §5.3 still use manually maintained tables. | Name of the program, service, or database | The maintainers of this pack | Send requests to the maintainers of this pack. The owner of the relevant section updates the registry. |
| Placement | not established | Platform: architecture registries in the digital platform pack, [architecture-registry/](https://github.com/aisystant/PACK-digital-platform/tree/main/pack/digital-platform/architecture-registry) (readable copy: [architecture-registry.md](https://github.com/aisystant/PACK-digital-platform/blob/main/pack/digital-platform/architecture-registry.md)). Hosting sites appear in environment.yaml, and the “hosted on” relationship appears in links.yaml. IWE: DP.ARCH.001 §6.2. DP.ARCH.001 §6.1 still uses a manually maintained table. | Hosting site name | The maintainers of this pack | Send requests to the maintainers of this pack. The owner of the relevant section updates the registry. |
| “Subsystem → Module” and “Need → Subsystem → Module” mappings | not established | Platform “Subsystem → Module”: architecture registries in the digital platform pack, [architecture-registry/](https://github.com/aisystant/PACK-digital-platform/tree/main/pack/digital-platform/architecture-registry) (readable copy: [architecture-registry.md](https://github.com/aisystant/PACK-digital-platform/blob/main/pack/digital-platform/architecture-registry.md)). The “runs on” relationship appears in links.yaml. DP.ARCH.001 §4.1 and §11.1a show generated views. IWE: DP.ARCH.001 §11.1. “Need → Subsystem → Module”: DP.ARCH.001 §11.2. | Pair of names | The maintainers of this pack | Send requests to the maintainers of this pack. The owner of the relevant section updates the registry. The program updates the views between the build markers. |
| Role | role (a class of systems grouped by their contribution to a work item); a role description is a description | DP.ROLE.001 and the DP.ROLE.* descriptions (Platform and IWE); ECO.ROLE.001 (ecosystem) | DP.ROLE.NNN, ECO.ROLE.NNN | The maintainers of this pack | Add a role description to the pack using the neighboring entries as examples. |
| Need | description | Document 2 (DP.MAP.005, ECO.MAP.003) | Need number | The maintainers of this pack | Send a request to the maintainers of this pack. |
| Promise | description | DP.SC.* (platform pack, section 08-service-clauses), ECO.SC.* (ecosystem pack) | DP.SC.NNN, ECO.SC.NNN | The maintainer named in the promise | The promise owner writes the text. The maintainers of this pack link it to the Need. |
| Change | description (a visible change to a system) | Document 4, “Status by Need” | Ts&lt;Need number&gt;-&lt;sequence number&gt; | The maintainers of this pack maintain the list. The owner of the change maintains its wording. | Send a request to the maintainers of this pack. |
| Result Kind | not established | Result kind registry (platform pack, result-kinds-registry.yaml) | Kind name | The registry owner | Add a new kind only if it has a recognition rule and a way to verify it. |
| Term Kind | not established | Concept and kind registry (platform pack, concept-kinds-registry.yaml) | Term | The registry owner | If the term is not in the registry, its kind is not established. The pilot decides whether to add a new term. |
| Assertion, Observation Result, Reconciliation Result, Identifier Map (digital twin records; a digital twin object has the same kind as its subject) | not established | ECO.ARCH.002 §4. See ECO.ARCH.002 §3 for ownership of subject registries. No owners are assigned yet. | As defined in the subject registry | The role that maintains the subject registry | Follow ECO.ARCH.002 §6. |
| Characteristic | characteristic | DP.CHR.001 (platform pack) | DP.CHR.001.N | The maintainers of this pack | Add a row to DP.CHR.001. |
| MCP server instructions for the client AI | description | The system description has no place for these instructions yet. DP.ARCH.001 §7 does not set one aside. The instructions currently appear in the pack and the Method Library repository. | — | The Open promise owner | Open question: whether to add a section in DP.ARCH.001 §7. |
| Work Product and Phase | Work Product: not established; Phase: work plan | Work Product registry and Work Product cards in the author’s strategizing repository | WP-N, Phase N | The author | Follow the Opening protocol to create a Work Product. Use the next available number for a new Phase. |
| Given–When–Then Verification Scenario | not established | The promise that the scenario verifies. There is no separate registry. | Promise number and scenario number within that promise | The promise owner | Add the scenario to the promise. |

</details><!-- /fold -->

<details open><!-- fold -->
<summary>
<a id="2-systems-and-their-descriptions"></a>

## 2. Systems and their descriptions

This section lists the systems to which work items link (ECO.ARCH.003 §3). The first table lists ecosystem-level systems. The second lists the systems used in the “System” column of document 4.

| System | Where to find the description | Who maintains the description | Description status |
|---|---|---|---|
| Intelligence Development Ecosystem | ECO.ARCH.001, ECO.CONCEPT.001 | The maintainers of this pack | The breakdown by type remains open. |
| Platform | DP.ARCH.001 (§4.1, §5.1, §6.1). See the architecture registries in the digital platform pack for names and relationships. | The maintainers of this pack | Both decompositions and the placement are documented. |
| IWE (a person’s instance) | DP.ARCH.001 (§4.2, §5.2, §6.2) | The maintainers of this pack | Both decompositions and the placement are documented. Sections 5.2 and 6.2 do not describe the author’s IWE modules running on the author’s server. They describe the server only as a platform hosting site. |
| Iron Human (a person and their IWE) | DP.ARCH.001 §2. See the boundary below. | The maintainers of this pack | Boundary only. |
| Person | DP.ARCH.003 describes the state store. This model does not describe the person. See the boundary below. | The maintainers of this pack (the person’s digital twin) | Boundary only. |
| Aisystant Corp | No description. See the boundary below. | The maintainers of this pack. On 2 December 2026, the pilot assigned them responsibility for the boundary and deferred the full description until work on organizational digital twins resumes (ECO.ARCH.002 §3). | Boundary only. The instance boundary for the digital twin remains undefined (ECO.ARCH.002 §3). |
| Community of Engineer-Managers | The Community of Engineer-Managers pack (not published in English). See the boundary below. | The maintainers of this pack. On 2 December 2026, the pilot assigned them responsibility for the boundary and deferred the full description until work on organizational digital twins resumes (ECO.ARCH.002 §3). | Boundary only. The instance boundary for the digital twin remains undefined (ECO.ARCH.002 §3). |
| Participant Community | ECO.ARCH.001 §1. See the boundary below. | The maintainers of this pack | Boundary only. |

**Author’s personal systems** (pilot decision of 2 December 2026): personal Work Products outside platform tracking also name their system (ECO.ARCH.003 §3). If the system does not match any system above, add a row to the first table and label it “author’s personal system.” Keep the description in the Work Product card. No Needs, Promises, or Changes are required.

“Template-based IWE” in document 4 and DP.ARCH.001 §2 refers to all installations built from the template as recipients of its Releases. “IWE (a person’s instance)” refers to one specific installation. Each digital twin subject in ECO.ARCH.002 §3 maps to a system in this table: “IWE installation” means a person’s instance, and “Platform” means the Platform. Name the developer instance according to ECO.ARCH.003 §3, item 4.

**Boundaries of systems without descriptions** (see ECO.ARCH.003 §5; the pilot accepted the boundaries on 18 November 2026):

| System | Inside the boundary | Outside the boundary | Open questions |
|---|---|---|---|
| Person | The person | Their IWE, descriptions of the person on the Platform (the state store in DP.ARCH.003), and communities and organizations they belong to | Use the Identifier Map in ECO.ARCH.002 §4 for the person’s identifier in the digital twin. Establish the basis for processing and the scope of access before implementation (ECO.ARCH.002 §6, item 4). |
| Iron Human | The person and their IWE instance working together | The Platform, whose services they use, and other people | — |
| Aisystant Corp | People in roles, contracts, and accounts. The organization publishes the global edition. | The Community, people outside those roles, and the Platform as a technical system (both organizations share it, DP.ARCH.001 §2) | The instance boundary, the practical need for a digital twin (ECO.ARCH.002 §3), and who maintains the description. |
| Community of Engineer-Managers | People in roles, programs, and regional subscriptions | Same as for Aisystant Corp | Same as for Aisystant Corp. |
| Participant Community | Participants, chats, and groups | Organizations and the Platform | The “membership state” axis defines the membership boundary (ECO.ARCH.001 §1). |

The “System” column of document 4 lists parts of the Platform or IWE. It also lists systems from the first table above, such as “Platform,” “Intelligence Development Ecosystem,” or “Community of Engineer-Managers,” when a Change affects the description or structure of the system as a whole. Do not list a Pack in this column: a Pack is a description, not a system. The pilot made this decision on 2 December 2026. DP.ARCH.001 §2, “Systems, Releases, and Release Owners,” maintains the list. The table below is a read-only copy that shows where to find the descriptions in DP.ARCH.001. Some names in document 4 refer to a group of systems, such as “Open (Open Aisystant, Open Community of Engineer-Managers).” If the work affects only one system in a group, use that system’s name from DP.ARCH.001 §2, such as “Open Aisystant,” and keep the group name in the column in document 4:

| System (as listed in document 4) | Description |
|---|---|
| Template-based IWE | DP.ARCH.001 §4.2, §5.2 |
| Open (Open Aisystant, Open Community of Engineer-Managers), Plus (Aisystant MCP, Community of Engineer-Managers MCP), transitional gateway mcp.aisystant.com | DP.ARCH.001 §7. The Method Library test MCP server and the module for the “Librarian” subsystem do not have descriptions yet. |
| Regional IWE Testbed | DP.ARCH.001 §2, §4.2 |
| Community of Engineer-Managers bot | DP.ARCH.001 §5.1 |
| Platform websites | DP.ARCH.001 §5.1. See the “Showcase” subsystem in §4.1 for the function. |
| Other platform programs (tracking, billing, sign-in, databases, event bus, AI executors, and the Method Library application) | DP.ARCH.001 §4.1, §5.1 |
| Global Platform Perimeter (GKE, Cloud SQL) | DP.ARCH.001 §2, §6.1 |

</details><!-- /fold -->

