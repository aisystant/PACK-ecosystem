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
summary: A one-page guide for anyone responsible for a Work Product. It lists the
  object types used to describe ecosystem systems, the authoritative registry for
  each type, its identifier format, who maintains it, and how to add an entry. It
  also shows where each system is described.
type: map
updated: 2026-12-18
---

<!-- index-health: skip -->

# [ECO.MAP.004] Attention Objects Index

**Who this is for:** anyone responsible for a Work Product, and the AI agent that checks their work. **Question it answers:** what should I call the thing I am working with, where is it already recorded, and how do I add something new without creating my own vocabulary? **What you will not find here:** the entries themselves. The index only shows where to find them. ECO.ARCH.003 specifies what each work item must record in the system descriptions.

The index does not introduce new concepts. If an object type is missing, do not create a new registry. Ask the index owner.

<details open><!-- fold -->
<summary>
<a id="1-object-types"></a>

## 1. Object types and their registries

</summary>

| Object type | Kind (from the Concept and Kind Registry; “not established” means the term is absent from the registry) | Authoritative registry | Identifier | Who maintains it | How to add an entry |
|---|---|---|---|---|---|
| System | system | For the Platform and IWE, see DP.ARCH.001 §2 for boundaries, what does not count as a system, and the “Systems, Releases, and Release Owners” table, the single list of systems for Document 4. For ecosystem-level systems, see §2 below. | Name from the list (a permanent code remains an open question in ECO.ARCH.003) | — | Propose a row with the kind and boundary. The pilot decides disputed boundaries. |
| Functional Subsystem | system (functional decomposition) | For the Platform, see the digital platform Pack’s [architecture-registry/](https://github.com/aisystant/PACK-digital-platform/tree/main/pack/digital-platform/architecture-registry) (readable copy: [architecture-registry.md](https://github.com/aisystant/PACK-digital-platform/blob/main/pack/digital-platform/architecture-registry.md)), file subsystems.yaml. DP.ARCH.001 §4.1 draws its rows and the “Modules” column from that file. The section owner writes “What it does for the whole” by hand. For IWE, see DP.ARCH.001 §4.2 until the entries move to the registry. | Name based on the function (for example, “Knowledge Router”) and a permanent registry key | Owner of the relevant section | Send the request to the owner of the Platform or IWE section, as appropriate. The section owner updates the registry. For IWE, the owner first checks existing functions against DP.ARCH.001 §16. |
| Module | system (structural decomposition) | For the Platform, see the digital platform Pack’s [architecture-registry/](https://github.com/aisystant/PACK-digital-platform/tree/main/pack/digital-platform/architecture-registry) (readable copy: [architecture-registry.md](https://github.com/aisystant/PACK-digital-platform/blob/main/pack/digital-platform/architecture-registry.md)), files modules.yaml and environment.yaml (environment systems). For IWE, see DP.ARCH.001 §5.2 and §5.4. The tables in DP.ARCH.001 §5.1 and §5.3 are still maintained by hand. | Name of the program, service, or database | Owner of the relevant section | Send the request to the owner of the Platform or IWE section, as appropriate. The section owner updates the registry. |
| Deployment placement | not established | For the Platform, see the digital platform Pack’s [architecture-registry/](https://github.com/aisystant/PACK-digital-platform/tree/main/pack/digital-platform/architecture-registry) (readable copy: [architecture-registry.md](https://github.com/aisystant/PACK-digital-platform/blob/main/pack/digital-platform/architecture-registry.md)). Sites are in environment.yaml, and the “hosted on” relation is in links.yaml. For IWE, see DP.ARCH.001 §6.2. The table in DP.ARCH.001 §6.1 is still maintained by hand. | Site name | Owner of the relevant section | Send the request to the owner of the Platform or IWE section, as appropriate. The section owner updates the registry. |
| “Subsystem → Module” or “Need → Subsystem → Module” mapping | not established | For the Platform’s “Subsystem → Module” mapping, see the “runs on” relation in links.yaml in the digital platform Pack’s [architecture-registry/](https://github.com/aisystant/PACK-digital-platform/tree/main/pack/digital-platform/architecture-registry) (readable copy: [architecture-registry.md](https://github.com/aisystant/PACK-digital-platform/blob/main/pack/digital-platform/architecture-registry.md)). DP.ARCH.001 §4.1 and §11.1a show generated views. For IWE, see DP.ARCH.001 §11.1. For “Need → Subsystem → Module,” see DP.ARCH.001 §11.2. | Pair of names | Owner of the relevant section | Send the request to the owner of the Platform or IWE section, as appropriate. The section owner updates the registry. The program updates the views between the build markers. |
| Role | role (type: a class of systems grouped by their contribution to the work); a role description is a description | DP.ROLE.001 and DP.ROLE.* descriptions (Platform and IWE); ECO.ROLE.001 (ecosystem) | DP.ROLE.NNN, ECO.ROLE.NNN | — | Add a role description to the Pack using neighboring entries as examples. |
| Need | description | Document 2 (DP.MAP.005, ECO.MAP.003) | Need number | — | Submit a request. |
| Promise | description | DP.SC.* (Platform Pack, section 08-service-clauses), ECO.SC.* (ecosystem Pack) | DP.SC.NNN, ECO.SC.NNN | The Promise Holder named in the promise | The Promise Holder writes the text. The maintainer of the Needs list links it to the Need. |
| Change | description (a visible change to a system) | Document 4, “Status by Need”; its working records map each code to its Work Product. | Ts&lt;Need number&gt;-&lt;sequence number&gt; | The list maintainer maintains the list; the Work Product owner maintains the wording. | Submit a request. |
| Result kind | not established | Result Kind Registry (Platform Pack, result-kinds-registry.yaml) | Kind name | Registry owner | Add a new kind only if it has a recognition rule and a way to verify it. |
| Word kind | not established | Concept and Kind Registry (Platform Pack, concept-kinds-registry.yaml) | Word | Registry owner | If a word is absent from the registry, its kind is not established. The pilot decides whether to add a new word. |
| Assertion, observation result, reconciliation result, Identifier Map (twin records; a twin object takes the kind of its subject) | not established | ECO.ARCH.002 §4. See ECO.ARCH.002 §3 for who maintains each subject registry. No maintainers are assigned yet. | As specified by the subject registry | Role that maintains the subject registry | Follow ECO.ARCH.002 §6. |
| Characteristic | characteristic | DP.CHR.001 (Platform Pack) | DP.CHR.001.N | — | Add a row to DP.CHR.001. |
| MCP server instructions for an AI client | description | The system description does not yet have a dedicated place for these instructions in DP.ARCH.001 §7. For now, see the Pack and the Method Library Repository. | — | Open Promise Holder | Open question: add a section in DP.ARCH.001 §7. |
| Work Product and Phase | Work Product: not established; Phase: work plan | Work Product Registry and Work Product Cards in the author’s Strategizing Repository | WP-N, Phase N | Author | Follow the Opening protocol to create a Work Product. Use the next available number for a new Phase. |
| Given–When–Then Check Scenario | not established | In the promise it checks. There is no separate registry. | Promise number and scenario number within the promise | Promise Holder | Add the scenario to the promise. |

</details><!-- /fold -->

<details open><!-- fold -->
<summary>
<a id="2-systems-and-their-descriptions"></a>

## 2. Systems and their descriptions

</summary>

This section lists the systems that work items link to (ECO.ARCH.003 §3). The first table lists ecosystem-level systems. The second lists the systems that appear in the “System” column of Document 4.

| System | Where to find the description | Who maintains the description | Description status |
|---|---|---|---|
| Intelligence Development Ecosystem | ECO.ARCH.001, ECO.CONCEPT.001 | — | The breakdown by type remains open. |
| Platform | DP.ARCH.001 (§4.1, §5.1, §6.1). Names and relations are in the digital platform Pack’s architecture registries. | — | Both decompositions and deployment placement are documented. |
| IWE (a person’s instance) | DP.ARCH.001 (§4.2, §5.2, §6.2) | — | Both decompositions and deployment placement are documented. §5.2 and §6.2 do not describe the author’s IWE Modules on the tsekh-1 server (Workshop). They describe the server only as a Platform site. |
| Iron Man (a person and their IWE) | DP.ARCH.001 §2; see the boundary below. | — | Boundary only. |
| Person | See DP.ARCH.003 for the state store. This model does not describe the person. See the boundary below. | — | Boundary only. |
| Aisystant Corp | No description. See the boundary below. | The pilot’s decision of 2 December 2026 covers boundary maintenance only. The full description waits until work on organization twins resumes (ECO.ARCH.002 §3). | Boundary only. The instance boundary for the twin remains undefined (ECO.ARCH.002 §3). |
| Community of Engineer-Managers | The Community of Engineer-Managers pack (not published in English). See the boundary below. | The pilot’s decision of 2 December 2026 covers boundary maintenance only. The full description waits until work on organization twins resumes (ECO.ARCH.002 §3). | Boundary only. The instance boundary for the twin remains undefined (ECO.ARCH.002 §3). |
| Participant Community | ECO.ARCH.001 §1; see the boundary below. | — | Boundary only. |
| Piano practice tool | Work Product Card | Work Product owner | Personal system of the author, not tracked by the Platform. The owner develops the description as work progresses. |
| Payment channel through an Armenian sole proprietorship | Work Product Card | Work Product owner | Personal system of the author, not tracked by the Platform. The owner develops the description as work progresses. |

**Personal systems of the author** (pilot decision of 2 December 2026): Personal Work Products that the Platform does not track still name their system (ECO.ARCH.003 §3). If the system does not match any system above, add a row to the first table and label it “personal system of the author.” Maintain the description in the Work Product Card. Needs, promises, and Changes are not required.

“Template-based IWE” in Document 4 and DP.ARCH.001 §2 means all installations built from the Template, taken together as the recipient of its Releases. “IWE (a person’s instance)” means one specific installation. Each twin subject in ECO.ARCH.002 §3 maps to a System in this table: “IWE Installation” maps to a person’s instance, and “Platform” maps to the Platform. Name a developer instance as specified in ECO.ARCH.003 §3, item 4.

**Boundaries of systems without descriptions** (under ECO.ARCH.003 §5; the pilot adopts them on 18 November 2026 based on the decisions of 31 October 2026):

| System | Inside the boundary | Outside the boundary | Open questions |
|---|---|---|---|
| Person | The person | Their IWE; descriptions about them on the Platform (the state store in DP.ARCH.003); the communities and organizations they belong to | Use the Identifier Map in ECO.ARCH.002 §4 to identify a specific person for the twin. Determine the basis for processing and the scope of access before implementation (ECO.ARCH.002 §6, item 4). |
| Iron Man | A person and their IWE instance working together | The Platform (the person uses its Services); other people | — |
| Aisystant Corp | People in Roles, contracts, and accounts; publisher of the global version | The community; people outside those Roles; the Platform as a technical System (shared by both organizations, DP.ARCH.001 §2) | Instance boundary and the practical question of the twin (ECO.ARCH.002 §3); who maintains the description |
| Community of Engineer-Managers | People in Roles, programs, and subscriptions in Russia | Same as for Aisystant Corp | Same as for Aisystant Corp |
| Participant Community | Participants, chats, and groups | Organizations; the Platform | The “Membership State” axis defines the membership boundary (ECO.ARCH.001 §1). |

The “System” column of Document 4 lists parts of the Platform or IWE. It also lists systems from the first table above (for example, “Platform,” “Intelligence Development Ecosystem,” or “Community of Engineer-Managers”) when a Change affects the description or structure of that System as a whole. Do not put a Pack in this column: a Pack is a description, not a System (pilot decision of 2 December 2026). DP.ARCH.001 §2, “Systems, Releases, and Release Owners,” maintains the list. The table below is a read-only copy that only shows where to look in DP.ARCH.001. Document 4 sometimes names a group of systems, such as “Open (Open Aisystant, Open Community of Engineer-Managers).” If the work concerns only one System in the group, use the name from DP.ARCH.001 §2 (for example, “Open Aisystant”) and keep the group name in the Document 4 column:

| System (as listed in Document 4) | Description |
|---|---|
| Template-based IWE | DP.ARCH.001 §4.2, §5.2 |
| Open (Open Aisystant, Open Community of Engineer-Managers), Plus (Aisystant MCP, Community of Engineer-Managers MCP), transitional gateway mcp.aisystant.com | DP.ARCH.001 §7. The Method Library’s test MCP server and the Librarian Subsystem’s Module do not yet have descriptions. |
| Regional IWE Test Environment | DP.ARCH.001 §2, §4.2 |
| Community of Engineer-Managers bot | DP.ARCH.001 §5.1 |
| Platform sites | DP.ARCH.001 §5.1; see the Showcase Subsystem in §4.1 for their function. |
| Other Platform programs (tracking, billing, sign-in, databases, event bus, AI executors, Method Library program) | DP.ARCH.001 §4.1, §5.1 |
| Global Platform perimeter (GKE, Cloud SQL) | DP.ARCH.001 §2, §6.1 |

</details><!-- /fold -->

