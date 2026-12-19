---
created: 2026-11-18
external_registries: []
id: ECO.ARCH.003
name: Work-to-System Description Rule
name_en: Work-to-System Description Rule
owner: pilot
related:
- ECO.ARCH.001
- ECO.ARCH.002
- ECO.MAP.003
- ECO.MAP.004
- DP.ARCH.001
s2r_families:
- F0
- F5
- F8
source: Codex
status: draft
summary: Each system has one shared description. Every Work Product and Phase that
  changes a system names it, updates its shared description, and links to the update
  instead of writing a separate description.
type: architecture
updated: 2026-12-02
---

# Work-to-System Description Rule

> **How to read this rule.** This rule is for anyone who produces or accepts a Work Product. It answers the question, “What must my work leave in the shared description?” The Attention Objects Index (ECO.MAP.004) points to the Registries and descriptions. The Digital Twin Binding Rule (ECO.ARCH.002) explains how to link digital twin records. This rule does not describe how automated checks work.

## 1. Purpose

Different work items advance different areas of ecosystem development. Their results need to form one coherent picture. Each system therefore has one description. Any work that changes the system updates that description and links to the update. Shared system descriptions connect the results of different Work Products without relying on summaries in individual cards.

## 2. One description per system

1. Each system listed in ECO.MAP.004 §2 has one description. The index gives its location and names its owner. Update the shared description instead of writing a separate functional or module description.
2. The system description includes two ways to break down the same whole, plus a Deployment description. The functional breakdown names each part by the function it performs for the whole. The structural breakdown identifies modules in a software system, or organizational units and people in Roles in an organization. These are two views of the same whole, not two independent sets of parts. The Deployment description states where the structural parts operate and who owns the resources they use.
3. For software systems such as the Platform and IWE, DP.ARCH.001 §3 defines the required descriptions: functions, modules, Deployment, data, Interfaces, end-to-end paths, mappings, and others. For other systems, only the two breakdowns and the Deployment description are mandatory. Complete them as described in §5.
4. The development and release pipeline describes the Method and activities of the system that creates the System of Interest. It is not another breakdown of the System of Interest. Describe a path the system itself follows for the user among its functions. For the Platform and IWE, also describe it among the end-to-end paths (DP.ARCH.001 §10).

## 3. Linking work to a system

1. Every Work Product and every Phase names one or more systems it works with, using the names in ECO.MAP.004 §2. Work that does not change a system, such as research, a review, or operational work, still names the system it concerns. Research clarifies a specific system's Promise. Operational work keeps a specific system running.
2. If a Phase has a Change code, the **System** column for that code in document 4 already names the system. Do not repeat it in the card. Name the system separately in the card if there is no Change code or if the work concerns a system not listed in that code's row. If a Change updates a system description in a Pack or reference guide, the **System** column names the system being described, not the Pack. The pilot decided this on 2 December 2026.
3. If a Phase inherits Work Product links (`inherit`) and the inherited codes refer to several systems, do not infer the system from those codes. The Phase names the system directly or uses its own codes. Choose the system whose description or behavior the result of the Phase changes. If the software involved does not yet appear in a system description, such as a test server that will become part of a system, name the system it will join, mark it “module not described,” and notify the owner of that system description. Do not use another Work Product's Change code. Request a separate code from the maintainers of this pack.
4. For an author's own IWE instance, if the software involved is in the Template, name the system “Template-based IWE” and add the note “developer instance,” as in document 4 (DP.ARCH.001 §2). If the software is not in the Template, name the system “IWE (individual instance)” and state who owns the instance and where it runs.
5. A release pipeline Phase names the system being released. Instead of naming a functional part (§4, item 2), link to the system's row in the “Systems, Releases, and Release Owners” table (DP.ARCH.001 §2). Record any Change to the release path in that table or in DP.ARCH.001 §7.3.
6. Do not repeat the location of the system description in the card. Look it up by system name in the index.

## 4. What a Phase must leave behind

1. A Phase identifies its Need, Promise, Change, and system (§3). If the Work Product links to several Needs, name the one the result directly serves. Do not repeat the other inherited Needs. Use the current Registry of result types to name the expected result in the Phase section: “Result type: …”. If no type fits, write “not established” and send a request to the Registry owner. Do not substitute the closest match. One example on 18 November 2026 was the text of an MCP server instruction for an AI client.
2. If the result changes the structure or behavior of the system, link it to every affected functional part. A Change in the behavior of an external AI client does not by itself change the system. For example, if the client follows an instruction from the system, name the functional part that supplies the instruction.
3. Record which structural part (Module) performs the function and where it runs once those decisions are made. If no part performs the function yet, state this explicitly and name the person responsible for deciding.
4. At acceptance, link to changed statements in the primary sources. List links to the system description (DP.ARCH.001 or another description listed in the index) separately from links to other primary sources, such as Promises, Methods, characteristics in DP.CHR.001, and Registries listed in the index. If the system description does not change, write “no changes” and give the reason separately, even if other primary sources change. If there is nowhere in the description to record the result, write “description gap: …” and notify the system description owner listed in ECO.MAP.004 §2. Removing an outdated statement also counts as a Change.
5. Support each Promise check with evidence. Determine which digital twin layers (intended, deployed, observed; ECO.ARCH.002) the result type and stated acceptance scope require. For a missing layer, write “no data” and name the person responsible for filling the gap, or write “not yet applicable” and state when the layer becomes necessary. Use one line in the Phase section: “Layers: intended — …; deployed — …; observed — …”. For each layer, give the record location or the reason for its absence.
6. Link to the applicable development and release pipeline and its Release Owner. The authoritative source for the Release Owner is the “Systems, Releases, and Release Owners” table in DP.ARCH.001 §2. If the Promise names a different Release Owner, report the discrepancy to the system description owner. Do not choose between them. The release channel named in the Promise says where the version comes from and where it goes. It does not identify the Release Owner.

Compared with the wording the pilot accepted on 18 November 2026, item 1 now identifies the subject of the work as the system (§3). Item 4 makes clear that removing an outdated statement counts as a Change. Item 6 adds the Release Owner. The instruction to describe paths the system itself follows among its functions moves to §2, item 4.

This rule does not prescribe the structure of the result itself. Each result type has its own structure in the Registry of result types. The rule only requires links to the Need, Promise, Change, and system, plus links to the updates at acceptance.

## 5. Systems not yet described in this model

These include a person, an Iron Human, the organizations Aisystant and the Community of Engineer-Managers, and the Community. Give each a boundary and an identifier in the system list from the start. Add Promises and functions when a Phase designs or changes its behavior. Describe structural parts and Deployment as the relevant decisions are made. The subject of observation is not necessarily the system being designed. A person can be the subject of a digital twin without being the subject of design.

## 6. Link to digital twins

The system descriptions updated under this rule supply the intended layer for ECO.ARCH.002. Without an update to the system description, the digital twin has no basis for checking the deployed and observed layers against what was intended. The comparison under ECO.ARCH.002 provides one source of evidence when accepting the update (§4, item 5). The rules serve different purposes: this rule specifies what the work leaves behind, while ECO.ARCH.002 specifies how records about the same subject link together.

## 7. Rollout

1. Apply the rule prospectively. Do not relabel closed Phases.
2. First, test the rule manually on three Phases from different Work Products. Revise it based on the results.
3. After the trial, the owner of the admission check extends the automated checks at Phase opening and acceptance, with permission from the rule owner.
4. Add system names to open Work Products in a single pass using the system list. Name the system for each new Work Product when creating it.

## 8. Acceptance criteria for the rule

For any of the three trial Phases, an independent reader can use the rule, the index, and the trial records to find the system, its description, the Need and Promise, the changed statements in the description or an explanation for “no changes,” the evidence, and notes on any missing digital twin layers.

## 9. First trial (18 November 2026)

The manual trial covered three cases: the Open instructions for AI, the first digital twin case, and a bot release. One of the three fully met the criterion in §8. The revisions in §3, items 3–5, and §4, items 1, 4, 5, and 6 address the ambiguities the trial exposed: inherited codes for multiple systems, developer instances, release pipeline Phases, where to record the result type and layer notes, separate links to system descriptions and other primary sources, and the authoritative source for the Release Owner. Estimated manual effort was 20–60 minutes per Phase before the revisions and 10–15 minutes after them for Phases with their own codes. In a repeat trial, the Open instructions case met the §8 criterion, with one caveat about system selection. The Phase with inherited links took 25–30 minutes. Section 3, item 3, and §4, items 1, 2, 4, and 6 address the remaining ambiguities in revision 0.11.2.

## 10. How to describe a system, with examples

Use this section when describing an entire system or a new Subsystem. For a single update to a system that already has a description, §4 is enough. This section does not impose a common structure on all results. Before describing a new IWE Subsystem, check whether it is an extension of an existing one (DP.ARCH.001 §16).

On 13 November 2026, the pilot decided to describe functional parts first, then physical objects, and to check that something performs each function. On 18 November 2026, the pilot decided to use pipelines to describe the system's own operation. The remaining steps draw on the examples below and may change after further trials.

1. **System of Interest and its Environment.** Name the system and the Supersystem it belongs to. Identify the systems that create and support it. State what counts as a result of its operation.
2. **Functional parts.** Describe what needs to happen without saying who does it. Name each part by its contribution to the whole and briefly state what it does. List neighboring parts that the system interacts with separately.
3. **Physical objects and the functional parts they implement.** For each physical object, such as a program, database, server, person, or organization, name the functional parts it implements. These objects are the structural parts in §2, item 2. Where they operate is their Deployment. Finally, check the mapping: each functional part has an implementer, or the description explicitly notes that none exists (§4, item 3). Several possible implementers for one part are alternatives. They do not necessarily work together.
4. **Pipelines for the system's own operation.** Use one pipeline for each kind of item the system handles. For example, a rule and a notification release are different items with different lifetimes. For each stage, specify the input, action, output, functional part responsible, and what goes into the log. Describe the path the system itself follows (§2, item 4), not how the system is developed or released.
5. **Use cases and how to check them.** Describe what the person does and how to check that the system keeps its Promise. Store the verification scenarios in the Promise (ECO.MAP.004 §1).

Agree on the functional breakdown in item 2 before mapping it to physical objects in item 3. The mapping alone does not make the functional description correct.

**Examples** (drafts that illustrate the format; none covers all five items):
- Open MCP and Method Library Concept — items 1, 2, 3, and 5: the System of Interest and Supersystem, the functional parts of the review Session and the systems that create it, the physical objects and a check of their mapping, plus scenarios and a verification Method.
- Description of the Herald (notification subsystem), a functional Subsystem of the Platform — items 2, 3, and 4: the Herald's functional parts and those of its neighbors, the Modules and the functions they implement, and four pipelines with a stage table (rule lifecycle, release lifecycle, targeted notification, and viewing and responding). This description is an update to DP.ARCH.001. The person doing the work adds the new Subsystem description to the shared Platform description under §2, item 1.

## Open questions

- Permanent system identifiers: the rule currently uses names from the system list. Decide whether systems also need codes based on the trial results.

