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
status: draft
summary: Each system has one shared description. Work that changes a system names
  it, updates its shared description, and links to the update instead of writing a
  separate description.
type: architecture
updated: 2026-12-02
---

# Work-to-System Description Rule

> **How to read this rule.** This rule is for anyone who produces or accepts a Work Product. It answers the question, “What must my work leave in the shared description?” ECO.MAP.004 shows where to find the registries and descriptions. ECO.ARCH.002 explains how to link Digital Twin records. This rule does not specify how to automate the checks.

## 1. Purpose

Different work items advance different areas of ecosystem development, but their results need to fit together. Each system therefore has one description. Any work that changes a system updates that description and links to the update. This connects results through shared system descriptions, not through summaries in individual work cards.

## 2. One description per system

1. Each system listed in ECO.MAP.004 §2 has one description. The index identifies where to find it and who maintains it. Work updates the shared description rather than creating a separate functional or module description.
2. The system description shows two ways to break down the same whole and specifies placement. The functional breakdown identifies parts by the function they perform for the whole. The structural breakdown identifies the parts that perform those functions: modules in a software system, or organizational units and people in roles in an organization. These are two views of the same whole, not two sets of parts. Placement identifies where the structural parts operate and who owns the resources they use.
3. For software systems (the Platform and IWE), DP.ARCH.001 §3 specifies what to describe: functions, modules, placement, data, interfaces, end-to-end paths, mappings, and other views. For other systems, only the two breakdowns and placement are required. Use §5 to determine when to add them.
4. The development and release pipeline describes the method and work of the system that creates the System of Interest. It is not another breakdown of the System of Interest. Describe a path that the system itself performs for a user under its functions. For the Platform and IWE, also describe it under end-to-end paths (DP.ARCH.001 §10).

## 3. Binding work to a system

1. Each Work Product and each of its phases names the system or systems it works with, using the names in ECO.MAP.004 §2. Work that does not change a system, such as research, review, or operational work, still names the system it concerns. Research clarifies a specific system’s promise. Operational work keeps a specific system running.
2. If a phase has a change code, the “System” column for that code in Document 4 already names the system. Do not repeat it in the card. Name the system separately in the card if there is no change code or if the work concerns a system not listed in that row. If a change updates a system description in a Pack or reference guide, the “System” column names the system being described, not the Pack itself. The pilot made this decision on 2 December 2026.
3. If a phase inherits links from its Work Product (`inherit`) and the inherited codes refer to multiple systems, do not infer the system from those codes. Name it explicitly in the phase or use change codes assigned to the phase itself. Choose the system whose description or behavior the result changes. If the phase works with software that is not yet described, such as a test server that is to become part of a system, name the system it is to join, mark it “module not described,” and notify the owner of the system description. Do not borrow a change code from another Work Product. Request a separate code from the maintainers of this pack.
4. Developer instance (the author’s IWE). If the software is part of the template, name the system “Template-based IWE” and mark it “developer instance,” as in Document 4 (DP.ARCH.001 §2). If the software is not part of the template, name the system “IWE (personal instance)” and state whose instance it is and where it runs.
5. A release pipeline phase names the system it releases. Instead of linking to a functional part (§4, item 2), it links to the system’s row in the “Systems, Releases, and Release Owners” table (DP.ARCH.001 §2). Record any change to the release path in that table or in DP.ARCH.001 §7.3.
6. Do not repeat the address of the system description in the card. The index provides it under the system name.

## 4. What a phase must leave behind

1. The phase identifies the Need, promise, Change, and System (§3). If the Work Product links to more than one Need, name the one the result directly serves. Do not repeat the other inherited links. Select the expected result type from the current result type registry and add a line to the phase section: “Result type: …”. If no type fits, write “not established” and send a request to the registry owner. Do not substitute the closest match. An example as of 18 November 2026 is the text of an MCP server instruction for an AI client.
2. If the result changes the system’s structure or behavior, link it to the affected functional parts of that system. If the behavior that changes is that of an external AI client, for example because it follows an instruction the system supplies, the client’s behavior change does not count as a change to the system. Name the functional part that supplies the instruction.
3. Record which structural part (module) performs the function and where it runs once these decisions are made. If no part is assigned yet, say so explicitly and name who is responsible for deciding.
4. At acceptance, link separately to the statements that change in the system description (DP.ARCH.001 or another description listed in the index) and to those that change in other primary sources (promises, methods, characteristics in DP.CHR.001, and registries listed in the index). If the system description does not change, record “no changes” and explain why, even if other primary sources change. If the description has no place for the result, record “description gap: …” and notify the owner of the system description listed in ECO.MAP.004 §2. Removing an outdated statement also counts as a change.
5. Provide evidence that verifies the promise. Use the result type and the stated scope of acceptance to determine which Digital Twin layers are required: intended, deployed, and observed (ECO.ARCH.002). Mark any missing layer and explain why: for “no data,” name who is responsible for resolving the gap; for “not yet applicable,” state when the layer becomes necessary. Use one line in the phase section: “Layers: intended — …; deployed — …; observed — …”. For each layer, give the record location or a status with a reason.
6. Link to the applicable development and release pipeline and its Release Owner. The primary source for the Release Owner is “Systems, Releases, and Release Owners” in DP.ARCH.001 §2. If the promise names a different Release Owner, report the discrepancy to the system description owner. Do not choose between them. The release channel in the promise tells you where the version comes from and where it goes. It does not identify the Release Owner.

The pilot accepted the previous wording on 18 November 2026. In this version, item 1 identifies the System (§3) instead of the “named subject of the work”; item 4 counts removal of an outdated statement as a change; and item 6 adds the Release Owner. The instruction to describe the path the system itself performs under its functions now appears in §2, item 4.

This rule does not prescribe the structure of the result itself. Each result type has its own structure, as specified in the result type registry. The rule requires only links back to the Need, promise, Change, and System, and a link to the update at acceptance.

## 5. Systems this model does not yet describe

A person, an Iron Human, the organizations Aisystant and the Community of Engineer-Managers, and a community. Define the boundary and add an identifier to the system list for each as soon as it is named. Add promises and functions when the work designs or changes the system’s behavior. Describe structural parts and placement as decisions are made. A subject of observation is not necessarily a system being designed. A person can be the subject of a Digital Twin without being the subject of design.

## 6. Relationship to Digital Twins

The system descriptions maintained under this rule provide the intended layer for ECO.ARCH.002. If work does not update the system description, the Digital Twin has nothing to check the deployed and observed layers against for that change. The comparison under ECO.ARCH.002 provides one source of evidence when accepting the update (§4, item 5). The two rules serve different purposes: this rule specifies what work leaves behind, and ECO.ARCH.002 specifies how records about the same subject link to each other.

## 7. Rollout

1. Apply the rule prospectively. Do not relabel closed phases.
2. Run a manual trial on three phases from different Work Products. Adjust the rule based on the results.
3. After the trial, the owner of the admission check extends the automated checks at Opening and acceptance, with permission from the rule owner.
4. Add the system name to all open Work Products in one pass. Add it to new Work Products when they are created.

## 8. Acceptance criteria for the rule

For each of the three trial phases, an independent reader uses the rule, the index, and the trial records to find the system and its description, the Need and promise, the statements that changed or an explanation of “no changes,” the evidence, and the notes on missing Digital Twin layers.

## 9. First trial (18 November 2026)

The manual trial covered three cases: Opening instructions for an AI, the first use of a Digital Twin, and a bot release. One of the three fully met the criterion in §8. The revisions in §3, items 3–5, and §4, items 1, 4, 5, and 6, addressed the ambiguities the trial exposed: inherited codes for several systems, developer instances, release pipeline phases, where to record the result type and layer statuses, how to link separately to the system description and other primary sources, and where to find the authoritative record of the Release Owner. Estimated manual effort was 20–60 minutes per phase before the revisions and 10–15 minutes afterward for phases with their own codes. A repeat of the Opening instructions trial met the criterion in §8, with a caveat about system selection. The phase with inherited links took 25–30 minutes. Revision 0.11.2 addressed the remaining ambiguities in §3, item 3, and §4, items 1, 2, 4, and 6.

## 10. System description sequence and examples

Use this section when describing an entire system or a new subsystem. For an update to a system that already has a description, §4 is enough. This section does not impose a common structure on all results. For an IWE subsystem, first check whether it is an extension of an existing subsystem (DP.ARCH.001 §16).

On 13 November 2026, the pilot decided to describe functional parts before physical objects and to check whether each part has an implementer. On 18 November 2026, the pilot decided to use pipelines to describe how the system itself operates. The remaining points below generalize from the examples and can be refined through trials.

1. **System of Interest and its environment.** Identify the system, the Supersystem it is part of, the systems that create and support it, and what counts as the result of its operation.
2. **Functional parts.** Describe what needs to happen without specifying who or what does it. Name each part for its contribution to the whole and briefly state what it does. Separately identify neighboring parts that interact with the system.
3. **Physical objects and the functional parts they implement.** For each physical object (software, database, server, person, or organization), list the functional parts it implements. These are the structural parts in §2, item 2. Where they operate is their placement. Finally, check that each functional part has an implementer or that the description explicitly notes that none is assigned (§4, item 3). Several possible implementers for one part are alternatives, not a joint assignment.
4. **Pipelines the system runs.** Use one pipeline per item the system processes. For example, a rule and a notification release are different items with different lifetimes. For each stage, specify the Input, action, output, functional part that performs it, and what the system records in the log. Describe the path the system itself performs (§2, item 4), not how the system is developed or released.
5. **Use cases and verification method.** Describe what the person does and how to verify that the system keeps its promise. Keep verification scenarios in the promise (ECO.MAP.004 §1).

Item 3 depends on agreement on item 2. Assigning functions to physical objects does not by itself make the functional description correct.

**Examples** (drafts that illustrate the format; neither covers all five items):
- Open MCP and Method Library Concept — items 1, 2, 3, and 5: the System of Interest and Supersystem, functional parts of the Case Review Session and the systems that create it, physical objects with a check that they cover the functional parts, and scenarios with a verification method.
- Description of the Herald (notification subsystem), the Platform’s functional subsystem for notifications — items 2, 3, and 4: functional parts of the Herald and neighboring subsystems, modules and the parts they implement, and four pipelines with a table of stages (rule lifecycle, release lifecycle, targeted notification, and viewing and responding). The description is an update to DP.ARCH.001. The person doing the work adds the new subsystem to the shared Platform description under §2, item 1.

## Open questions

- Permanent system identifiers: for now, use names from the system list. Use the trial results to decide whether systems also need codes.

