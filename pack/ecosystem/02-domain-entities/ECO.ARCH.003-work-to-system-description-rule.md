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
summary: Each system has one shared description. Any work that changes a system names
  it, adds the change to that description, and links to the update instead of writing
  a separate description.
type: architecture
updated: 2026-12-02
---

# Work-to-System Description Rule

> **How to read this rule.** This rule is for anyone who produces or accepts a Work Product. It answers the question, “What must my work leave in the shared description?” ECO.MAP.004 shows where to find the registries and descriptions. ECO.ARCH.002 explains how digital twin records link to one another. This rule does not cover how automated checks work.

## 1. Purpose

Separate efforts develop different parts of the ecosystem, but their results need to form a coherent picture. Each system therefore has one description. Any work that changes the system updates that description and links to the update. This connects the results of separate efforts through shared system descriptions rather than through summaries in work cards.

## 2. One description per system

1. Each system listed in ECO.MAP.004 §2 has one description. The Attention Objects Index gives its location and identifies its maintainer. Do not write a separate functional or modular description for your work. Update the shared description instead.
2. The system description shows two ways to break down the same whole, plus where its parts run. The functional breakdown names each functional part for what it does for the whole. The structural breakdown identifies the parts that implement those functions: modules in a software system, or organizational units and people in roles in an organization. These are two views of the same whole, not two separate sets of parts. The deployment view shows where the structural parts operate and who owns the resources they use.
3. For software systems such as the Platform and IWE, DP.ARCH.001 §3 specifies the required views: functional, modular, deployment, data, interfaces, end-to-end paths, mappings, and others. For other systems, only the two breakdowns and the deployment view are mandatory. Follow §5 to fill them in.
4. The development and release pipeline describes the method and work of the system that creates the System of Interest. It is not another way to break down the System of Interest. Describe a path that the system itself runs for the user among its functions. For the Platform and IWE, also describe it among the end-to-end paths in DP.ARCH.001 §10.

## 3. Linking work to a system

1. Each Work Product and each of its phases names one or more systems it works on, using the names in ECO.MAP.004 §2. Work that does not change a system, such as research, a review, or operations, still names the system it concerns. Research clarifies a specific system's promise. Operations keep a specific system running.
2. If a phase has a change code, the **System** column in Document 4 already names the system for that code. Do not repeat it in the card. Name the system separately in the card if there is no change code or if the work concerns a system not listed in the row for that code. On 2 December 2026, the pilot decided that when a change updates a system description, such as a Pack or reference guide, the **System** column names the system being described, not the Pack itself.
3. If a phase inherits its Work Product's links (“inherit”) and the inherited codes refer to multiple systems, do not infer the system from those codes. Name the system explicitly in the phase or use codes specific to the phase. Choose the system whose description or behavior the result changes. If the software is not yet documented, such as a test server that will become part of a system, name the system it will join, mark it “module not documented,” and notify the owner of that system description. Do not reuse another Work Product's change code. Request a separate code from the owner of the related work.
4. For a developer instance (the author's IWE), check whether the software is in the template. If it is, name the system “Template-based IWE” and add the label “developer instance,” as in Document 4 (DP.ARCH.001 §2). If it is not, name the system “IWE (personal instance)” and state whose instance it is and where it runs.
5. A release pipeline phase names the system it releases. Instead of naming a functional part (§4, item 2), link to that system's row in the “Systems, Releases, and Release Owners” table (DP.ARCH.001 §2). Record any change to the release path in that table or in DP.ARCH.001 §7.3.
6. Do not repeat the location of the system description in the card. Use the system name to find it in the Attention Objects Index.

## 4. What a phase must leave behind

1. State the Need, promise, Change, and system (§3). If the Work Product links to several Needs, name the one the result directly serves. Do not repeat the other inherited Needs. Choose the expected result type from the current Result Type Registry and record it in the phase section as “Result type: …”. If none fits, write “not established” and send a request to the registry owner. Do not use the closest match. An example on 18 November 2026 was the text of the MCP server instructions for the AI client.
2. If the result changes the system's structure or behavior, link it to every affected functional part. A change in the behavior of an external AI client does not change the system itself, even if the client follows an instruction from the system. In that case, name the functional part that supplies the instruction.
3. Record which structural part (module) implements the function and where it operates once those decisions are made. If no part or Role Performer is assigned yet, say so explicitly and name who is responsible for the decision.
4. At acceptance, link separately to changed statements in two sets of primary sources: the system description (DP.ARCH.001 and others listed in the index) and other primary sources (promises, methods, characteristics in DP.CHR.001, and registries listed in the index). If the system description does not change, record “no changes” and give the reason separately, even if other primary sources change. If there is nowhere in the description to record the result, this is a gap in the description. Write “description gap: …” and notify the owner of the system description listed in ECO.MAP.004 §2. Removing an outdated statement also counts as a change.
5. Provide evidence that verifies the promise. Match the required digital twin layers (intended, deployed, and observed; ECO.ARCH.002) to the result type and what is submitted for acceptance. Give a reason for each missing layer. For “no data,” name who is responsible for obtaining it. For “not yet applicable,” state when the layer becomes necessary. Use one line in the phase section: “Layers: intended — …; deployed — …; observed — …”. For each layer, give the record location or the reason it is missing.
6. Show how development and release work by linking to the applicable pipeline and its Release Owner. The primary source for the Release Owner is the “Systems, Releases, and Release Owners” table in DP.ARCH.001 §2. If a promise names a different Release Owner, report the discrepancy to the owner of the system description. Do not choose between them yourself. The release channel in a promise identifies where a version comes from and where it goes. It does not identify the Release Owner.

Compared with the wording the pilot accepted on 18 November 2026, item 1 now calls the “named subject of the work” the system (§3). Item 4 now counts the removal of an outdated statement as a change. Item 6 now includes the Release Owner. The second half of the former item 6 (“describe the path that the system itself runs among its functions”) moves to §2, item 4.

This rule does not prescribe the structure of the result itself. Each result type has its own structure in the Result Type Registry. The rule requires only links to the Need, promise, Change, and system, plus links to the update at acceptance.

## 5. Systems that do not yet have a description in this model

The list includes a person, an Iron Human, the organizations Aisystant and the Community of Engineer-Managers, and the Community. Define a boundary and give each an identifier in the system list from the start. Add promises and functions when a phase designs or changes the system's behavior. Describe structural parts and where they operate as those decisions are made. A subject of observation is not necessarily a system under design. A person can be the subject of a digital twin without being the subject of design.

## 6. Relationship to digital twins

The system descriptions maintained under this rule provide the “intended” layer for ECO.ARCH.002. Without an update to the system description, the digital twin has no basis for checking what is deployed or observed. The comparison of layers under ECO.ARCH.002 is one source of evidence for accepting the update (§4, item 5). The rules serve different purposes: this rule specifies what the work leaves behind, while ECO.ARCH.002 specifies how records about the same subject link to one another.

## 7. Rollout

1. Apply the rule prospectively. Do not relabel completed phases.
2. Start with a manual trial on three phases from different Work Products. Revise the rule based on the results.
3. After the trial, the owner of the admission check extends the automated checks at phase opening and acceptance, with permission from the owner of this rule.
4. Add system names to open Work Products in one pass through the list. Name the system for each new Work Product when you create it.

## 8. Acceptance criteria for the rule

For each of the three trial phases, an independent reader can use the rule, the Attention Objects Index, and the trial records to find the system and its description, the Need and promise, the changed statements in the description or the reason for “no changes,” the evidence, and any notes on missing digital twin layers.

## 9. First trial (18 November 2026)

The manual trial covered three phases: the Open instructions for AI, the first digital twin case, and a bot release. One of the three phases fully met the criterion in §8. The revisions in §3, items 3–5, and §4, items 1, 4, 5, and 6, address the ambiguities the trial exposed: inherited codes for multiple systems, developer instances, release pipeline phases, where to record the result type and layer status, how to link separately to the system description and other primary sources, and which source identifies the Release Owner. The estimated manual effort was 20–60 minutes per phase before the revisions and 10–15 minutes afterward for phases with their own codes. The repeat trial for the Open instructions for AI met the §8 criterion, with a caveat about system selection. The phase with inherited links took 25–30 minutes. Revision 0.11.2 addressed the remaining ambiguities in §3, item 3, and §4, items 1, 2, 4, and 6.

## 10. How to describe a system, with examples

This section applies when you describe an entire system or a new Subsystem. For an individual update to an existing system description, §4 is sufficient. This section does not prescribe a common structure for all results. Before describing a new IWE Subsystem, check whether the work extends an existing one (DP.ARCH.001 §16).

The pilot made two decisions about this sequence. On 13 November 2026, the pilot decided to describe functional parts before physical objects and to check that every part has an implementer. On 18 November 2026, the pilot decided to describe the system's own operation as pipelines. The remaining items summarize the examples below and may change based on trial results.

1. **System of Interest and its Environment.** Identify the system, the Supersystem it belongs to, the systems that create and support it, and what counts as its output.
2. **Functional parts.** Describe what needs to happen without specifying who or what does it. Name each part for its contribution to the whole and briefly state what it does. List separately the neighboring parts that interact with the system.
3. **Physical objects and the functional parts they implement.** For each physical object (program, database, server, person, or organization), name the functional parts it implements. These objects are the structural parts in §2, item 2. Where they operate belongs in the deployment view. Finally, check the mapping: every functional part has an implementer or an explicit note that none is assigned (§4, item 3). Multiple possible implementers for one part are alternatives, not joint implementers.
4. **Pipelines the system itself runs.** Use one pipeline for each kind of item the system processes. For example, a rule and a notification release are different items with different lifespans. For each step, state the input, action, output, functional part that performs it, and what goes into the log. Describe paths the system itself runs (§2, item 4), not how it is developed and released.
5. **Use cases and how to verify them.** Describe what the person does and how to check that the system keeps its promise. Keep verification scenarios in the promise (ECO.MAP.004 §1).

Item 3 relies on agreement about item 2. Assigning functions to physical objects does not by itself make the functional description correct.

**Examples** (drafts that illustrate the format; none covers all five items):
- Concept for Open MCP and the Method Library — items 1, 2, 3, and 5: the System of Interest and Supersystem, the functional parts of a review session and of the systems that create it, physical objects with a mapping check, use cases, and how to verify them.
- Description of the Herald (notification subsystem), a functional Subsystem of the Platform — items 2, 3, and 4: functional parts of the Herald and its neighbors, modules and the parts they implement, and four pipelines (rule lifecycle, release lifecycle, targeted notification, and viewing and responding), with a table of steps. The person doing the work adds the new Subsystem description to the shared Platform description in DP.ARCH.001, following §2, item 1.

## Open questions

- Permanent system identifiers: the current approach uses names from the system list. Use the trial results to decide whether systems also need codes.

