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
summary: One page for anyone responsible for a work product. It shows which kinds
  of objects ecosystem system descriptions use, where to find the authoritative registry
  for each kind, what its identifiers look like, who maintains it, how to add an entry,
  and where to find each system description.
type: map
updated: 2026-12-18
---


# [ECO.MAP.004] Attention Objects Index

**Who this is for:** Anyone responsible for a work product, their AI agent, and reviewers. **What question it answers:** What do I call the object I am working with, where is it already recorded, and how do I add something new without creating my own vocabulary? **What you will not find here:** The entries themselves. The index only tells you where to find them. ECO.ARCH.003 specifies what each instance of work must record in the descriptions.

The index introduces no new concepts. If the kind of object you need is not listed here, do not create a registry. Ask the owner of the index.

<details open>
<summary>
<a id="1-object-kinds"></a>

## 1. Object kinds and their registries

</summary>

| Object kind | Kind (according to the concept and kind registry; “not established” means the term is not in the registry) | Authoritative registry | Identifier | Maintainer | How to add an entry |
|---|---|---|---|---|---|
| System | system | For the platform and IWE: DP.ARCH.001 §2 (boundaries, “what is not a system,” and the “Systems, Releases, and Release Owners” table, the single list of systems for document 4). For ecosystem-level systems: §2 below. | Name from the list (a permanent code is an open question in ECO.ARCH.003) | The owner of the related work | Propose a row with the kind and boundary. The pilot decides disputed boundaries. |
| Functional subsystem | system (functional decomposition) | Platform: the digital platform pack's [architecture-registry/](https://github.com/aisystant/PACK-digital-platform/tree/main/pack/digital-platform/architecture-registry) (readable copy: [architecture-registry.md](https://github.com/aisystant/PACK-digital-platform/blob/main/pack/digital-platform/architecture-registry.md)), file subsystems.yaml. DP.ARCH.001 §4.1 generates the rows and the “Modules” column from this file. The “What it does for the whole system” column is written by hand. IWE: DP.ARCH.001 §4.2 until the entries move to the registries. | Name based on the function (for example, “Knowledge Router”) and a permanent registry key | The respective owners of the related platform and IWE work | Send requests to the owner of the related platform or IWE work. The owner of the relevant section updates the registry. For IWE, the owner first checks existing functions against DP.ARCH.001 §16. |
| Module | system (structural decomposition) | Platform: the digital platform pack's [architecture-registry/](https://github.com/aisystant/PACK-digital-platform/tree/main/pack/digital-platform/architecture-registry) (readable copy: [architecture-registry.md](https://github.com/aisystant/PACK-digital-platform/blob/main/pack/digital-platform/architecture-registry.md)), files modules.yaml and environment.yaml (environment systems). IWE: DP.ARCH.001 §5.2 and §5.4 until the entries move to the registries. The tables in DP.ARCH.001 §5.1 and §5.3 are still maintained by hand. | Name of the program, service, or database | The respective owners of the related platform and IWE work | Send requests to the owner of the related platform or IWE work. The owner of the relevant section updates the registry. |
| Deployment location | not established | Platform: the digital platform pack's [architecture-registry/](https://github.com/aisystant/PACK-digital-platform/tree/main/pack/digital-platform/architecture-registry) (readable copy: [architecture-registry.md](https://github.com/aisystant/PACK-digital-platform/blob/main/pack/digital-platform/architecture-registry.md)). Hosting sites are in environment.yaml, and the “is hosted on” relation is in links.yaml. IWE: DP.ARCH.001 §6.2. The table in DP.ARCH.001 §6.1 is still maintained by hand. | Hosting site name | The respective owners of the related platform and IWE work | Send requests to the owner of the related platform or IWE work. The owner of the relevant section updates the registry. |
| “Subsystem → module” and “need → subsystem → module” mappings | not established | Platform “subsystem → module”: the “runs on” relation in links.yaml in the digital platform pack's [architecture-registry/](https://github.com/aisystant/PACK-digital-platform/tree/main/pack/digital-platform/architecture-registry) (readable copy: [architecture-registry.md](https://github.com/aisystant/PACK-digital-platform/blob/main/pack/digital-platform/architecture-registry.md)). DP.ARCH.001 §4.1 and §11.1a contain generated views. IWE: DP.ARCH.001 §11.1. “Need → subsystem → module”: DP.ARCH.001 §11.2. | Pair of names | The respective owners of the related platform and IWE work | Send requests to the owner of the related platform or IWE work. The owner of the relevant section updates the registry. A program updates the views between the build markers. |
| Role | role (a class of systems grouped by their contribution to the work); a role description is a description | DP.ROLE.001 and DP.ROLE.* descriptions (platform and IWE); ECO.ROLE.001 (ecosystem) | DP.ROLE.NNN, ECO.ROLE.NNN | The owner of the related IWE work for IWE roles; the owner of the related ecosystem work for platform and ecosystem roles | Add a role description to the pack using the neighboring entries as examples. |
| Need | description | Document 2 (DP.MAP.005, ECO.MAP.003) | Need number | The owner of the related work | Submit a request to the owner of the related work. |
| Promise | description | DP.SC.* (platform pack, section 08-service-clauses), ECO.SC.* (ecosystem pack) | DP.SC.NNN, ECO.SC.NNN | The owner of the related work named in the promise | The promise holder writes the text. The owner of the related ecosystem work links it to the need. |
| Change | description (a visible change to a system) | Document 4, “Status by Need.” Its working records map change codes to work products. | C&lt;need number&gt;-&lt;sequence number&gt; | The owner of the related work maintains the list; the work product owner maintains the wording. | Submit a request to the owner who maintains the list. |
| Result kind | not established | Result kind registry (platform pack, result-kinds-registry.yaml) | Kind name | Registry owner | Add a kind only if it has a rule for recognizing it and a way to verify it. |
| Kind of a term | not established | Concept and kind registry (platform pack, concept-kinds-registry.yaml) | Term | Registry owner | “Not in the registry” means the kind is not established. The pilot decides whether to add a term. |
| Claim, observation result, reconciliation result, identifier map (digital twin records; the twin object has the kind of its subject) | not established | ECO.ARCH.002 §4. ECO.ARCH.002 §3 covers who maintains the subject registries; no one is assigned yet. | As specified in the subject registry | The role that maintains the subject registry | Follow ECO.ARCH.002 §6. |
| Characteristic | characteristic | DP.CHR.001 (platform pack) | DP.CHR.001.N | The owner of the related work | Add a row to DP.CHR.001. |
| MCP server instructions for the client's AI | description | The system description has no designated place for these instructions yet (DP.ARCH.001 §7). They are currently in the pack and in the Method Library repository. | — | Open promise holder | Open question: whether to add a section in DP.ARCH.001 §7. |
| Work product (WP) and phase | work product: not established; phase: work plan | WP-Registry and work product cards in the author's strategizing repository | WP-N, Phase N | Author | Follow the opening protocol to create a work product. Use the next available number for a new phase. |
| Given–when–then check scenario | not established | In the promise it checks; there is no separate registry. | Promise number and scenario number within the promise | Promise holder | Add the scenario to the promise. |

</details>

<details open>
<summary>
<a id="2-systems-and-their-descriptions"></a>

## 2. Systems and their descriptions

</summary>

This section lists the systems that work is linked to (ECO.ARCH.003 §3). The first table lists ecosystem-level systems. The second lists the systems that appear in the “System” column of document 4.

| System | Where to find the description | Who maintains the description | Description status |
|---|---|---|---|
| Intelligence Development Ecosystem | ECO.ARCH.001, ECO.CONCEPT.001 | The owner of the related work | The breakdown by type remains open. |
| Platform | DP.ARCH.001 (§4.1, §5.1, §6.1). Names and relations are in the digital platform pack's architecture registries. | The owner of the related work | Both decompositions and deployment locations are documented. |
| IWE (a person's instance) | DP.ARCH.001 (§4.2, §5.2, §6.2) | The owner of the related work | Both decompositions and deployment locations are documented. Sections 5.2 and 6.2 do not describe the author's IWE modules on the author's server. They describe the server only as a platform hosting site. |
| Iron Human (a person and their IWE) | DP.ARCH.001 §2; see the boundary below. | The owner of the related work | Boundary only. |
| Person | State storage: DP.ARCH.003. This model has no description of the person. See the boundary below. | The owner of the related work on the person's digital twin | Boundary only. |
| Aisystant Corp | No description. See the boundary below. | The owner of the related work maintains the boundary. The full description waits until work on organization digital twins resumes (ECO.ARCH.002 §3). | Boundary only. The instance boundary for the digital twin is not defined (ECO.ARCH.002 §3). |
| Community of Engineer-Managers | The Community of Engineer-Managers pack (not published in English). See the boundary below. | The owner of the related work maintains the boundary. The full description waits until work on organization digital twins resumes (ECO.ARCH.002 §3). | Boundary only. The instance boundary for the digital twin is not defined (ECO.ARCH.002 §3). |
| Participant community | ECO.ARCH.001 §1; see the boundary below. | The owner of the related work | Boundary only. |

**The author's personal systems:** Personal work products outside platform tracking also name their system (ECO.ARCH.003 §3). If that system does not match any system above, add a row to the first table and label it “author's personal system.” Maintain its description in the work product card. It does not need needs, promises, or changes.

“Template-based IWE” in document 4 and DP.ARCH.001 §2 denotes all installations built from the template, taken together as the recipient of its releases. “IWE (a person's instance)” denotes one specific installation. Each digital twin subject in ECO.ARCH.002 §3 corresponds to a system in this table: “IWE installation” refers to a person's instance, and “Platform” refers to the platform. Name a developer's instance as specified in ECO.ARCH.003 §3, item 4.

**Boundaries of systems without descriptions** (under ECO.ARCH.003 §5; accepted on 18 November 2026, following decisions made on 31 October 2026):

| System | Inside the boundary | Outside the boundary | Open questions |
|---|---|---|---|
| Person | The person | Their IWE; descriptions of them on the platform (state storage in DP.ARCH.003); communities and organizations they belong to | Use the identifier map in ECO.ARCH.002 §4 to identify the person for the digital twin. Establish the basis for processing and the scope of access before implementation (ECO.ARCH.002 §6, item 4). |
| Iron Human | The person and their IWE instance working together | The platform, whose services the Iron Human uses; other people | — |
| Aisystant Corp | People in roles, contracts, and accounts; publisher of the global edition | The community; people outside those roles; the platform as a technical system (one platform for both organizations, DP.ARCH.001 §2) | The instance boundary and the practical question of the digital twin (ECO.ARCH.002 §3); who maintains the description. |
| Community of Engineer-Managers | People in roles, programs, and regional subscriptions | Same as for Aisystant Corp | Same as for Aisystant Corp. |
| Participant community | Participants, chats, and groups | Organizations; the platform | The “membership state” axis defines the membership boundary (ECO.ARCH.001 §1). |

The “System” column of document 4 lists parts of the platform or IWE. It also lists systems from the first table above (for example, “Platform,” “Intelligence Development Ecosystem,” or “Community of Engineer-Managers”) when a change affects the description or structure of the whole system. Do not list a pack in this column: a pack is a description, not a system. DP.ARCH.001 §2, “Systems, Releases, and Release Owners,” maintains the list. The table below is a reference copy that shows where to find descriptions in DP.ARCH.001. Some names in document 4 refer to a group of systems, such as “Open (Open Aisystant, Open for the Community of Engineer-Managers).” If a phase concerns one system in the group, use its name from DP.ARCH.001 §2 (for example, “Open Aisystant”) for that phase. Keep the group name in the document 4 column:

| System (as in document 4) | Description |
|---|---|
| Template-based IWE | DP.ARCH.001 §4.2, §5.2 |
| Open (Open Aisystant, Open for the Community of Engineer-Managers), Plus (Aisystant MCP, Community of Engineer-Managers MCP), transitional gateway mcp.aisystant.com | DP.ARCH.001 §7. The Method Library at open.aisystant.com is the method-library module of the Librarian subsystem, DP.ARCH.001 §4.1, §5.1. |
| Regional IWE test stand | DP.ARCH.001 §2, §4.2 |
| Community of Engineer-Managers bot | DP.ARCH.001 §5.1 |
| Platform websites | DP.ARCH.001 §5.1. The Showcase subsystem provides the function (§4.1). |
| Other platform programs (tracking, billing, sign-in, databases, event bus, AI role performers, and the Method Library program) | DP.ARCH.001 §4.1, §5.1 |
| Global platform perimeter (GKE, Cloud SQL) | DP.ARCH.001 §2, §6.1 |

</details>

