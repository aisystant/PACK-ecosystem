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
summary: Each system has one shared description. Every Work Product and Phase that
  changes a system names it, updates its description with links to the changes, and
  leaves the existing description in place instead of writing a separate one.
type: architecture
updated: 2026-12-02
---

# Work-to-System Description Rule

> **How to read this rule.** This rule is for anyone who produces or accepts a Work Product. It answers the question: "What must my work leave in the shared description?" ECO.MAP.004 points to the registries and descriptions. ECO.ARCH.002 explains how Digital Twin records link to one another. This rule does not cover how automated checks work.

## 1. Purpose

Different work items advance different areas of ecosystem development. Their results need to fit together. Each system therefore has one description. Any work that changes a system updates that description and links to the update. Shared system descriptions connect the results of different Work Products without relying on summaries in their cards.

## 2. One Description per System

1. Each system listed in ECO.MAP.004 §2 has one description. The index identifies its location and owner. Work adds to the shared description instead of writing a separate functional or module description.
2. The system description includes two ways of breaking down the same whole and a deployment view. The functional decomposition identifies functional parts and names each one after the function it performs for the whole. The structural decomposition identifies structural parts: modules in a software system, or organizational units and people in roles in an organization. These are two views of the same whole, not two separate sets of parts. The deployment view shows where the structural parts operate and who owns the resources they use.
3. For software systems (the platform and IWE), DP.ARCH.001 §3 specifies the required views, including functions, modules, deployment, data, interfaces, end-to-end paths, and mappings. Other systems require only the two decompositions and the deployment view. Follow §5 when filling them in.
4. The development and release pipeline describes the Method and work of the creating system. It is not another decomposition of the System of Interest. Describe a path that the system itself follows for a user as part of its functions. For the platform and IWE, also describe it among the end-to-end paths in DP.ARCH.001 §10.

## 3. Linking Work to a System

1. Each Work Product and each of its Phases names one or more systems it works with, using names from ECO.MAP.004 §2. This also applies to work that does not change a system, such as research, Case Review, or operations. Research clarifies a specific system's promise. Operations keep a specific system running.
2. If a Phase has a Change code, the "System" column for that code in Document 4 already names the system. Do not repeat it in the card. Name the system in the card only if there is no Change code or the work concerns a system not listed in the row for that code. If a Change updates a system description, such as a Pack or reference guide, the "System" column names the system it describes, not the Pack itself (pilot decision, 2 December 2026).
3. If a Phase inherits Work Product links ("inherit") and those codes refer to several systems, do not infer the system from the codes. The Phase names the system explicitly or uses its own codes. Choose the system whose description or behavior the result changes. If the software the Phase works on has no description yet, such as a test server that is due to become part of a system, name the system it will join, add "module not described," and notify the owner of that system description. Do not reuse another Work Product's Change code. Submit a request for a new one.
4. Developer instance (the author's IWE). If the software the Phase works on is part of the template, name "Template-based IWE" and mark it as "developer-hosted," as in Document 4, DP.ARCH.001 §2. If the software is not part of the template, name "IWE (personal instance)" and specify whose instance it is and where it runs.
5. A Phase in the release pipeline names the system whose Release it delivers. Instead of naming a functional part (§4, item 2), it links to the system's row in the "Systems, Releases, and Release Owners" table (DP.ARCH.001 §2). Record any Change to the release path in that table or in DP.ARCH.001 §7.3.
6. Do not repeat the location of the system description in the card. The index gives its location by system name.

## 4. What a Phase Must Leave Behind

1. A Phase specifies the Need, promise, Change, and system (§3). If the Work Product links to several Needs, name the one the result directly addresses. Do not repeat the other inherited Needs. Select the expected result type from the current Result Type Registry and record it in the Phase section as "Result type: …". If no type fits, write "not set" and submit a request to the Registry owner. Do not substitute the closest match. One example as of 18 November 2026 is the text of an MCP server instruction for an AI client.
2. If the result changes the structure or behavior of a system, link it to the affected functional parts of that system. Name all that apply. A change to the behavior of an external AI client, for example because it follows an instruction from the system, does not itself change the system. Name the functional part that supplies the instruction.
3. Record which structural part (module) performs the function and where it runs once those decisions are in place. If no part performs the function yet, say so and name the person responsible for deciding.
4. At acceptance, link separately to changed statements in the system description (DP.ARCH.001 or another description listed in the index) and in other primary sources (promises, Methods, characteristics in DP.CHR.001, and registries listed in the index). If the system description does not change, record "no changes" and give the reason separately, even if other primary sources change. If the description has no place for the result, treat that as a gap: write "description gap: …" and notify the system description owner listed in ECO.MAP.004 §2. Removing an obsolete statement also counts as a Change.
5. Provide evidence that verifies the promise. Check which Digital Twin layers (Intended, Deployed, Observed; ECO.ARCH.002) the result type and declared acceptance scope require. For any missing layer, record the reason: "no data" with the person responsible for addressing the gap, or "not yet applicable" with the condition that makes the layer necessary. Use one line in the Phase section: "Layers: Intended — …; Deployed — …; Observed — …". For each layer, give the record location or explain why it is missing.
6. Link to the applicable development and release pipeline and its Release Owner. The primary source for the Release Owner is "Systems, Releases, and Release Owners" in DP.ARCH.001 §2. If the promise names a different Release Owner, report the discrepancy to the system description owner rather than choosing one. The release channel in the promise identifies where the version comes from and where it goes. It does not identify the Release Owner.

Changes from the wording the pilot adopts on 18 November 2026: item 1 identifies the "named subject of the work" as a system (§3); item 4 counts removal of obsolete statements as a Change; item 6 names the Release Owner; and the second half of the former item 6 ("describe the path the system itself follows among its functions") now appears in §2, item 4.

This rule does not prescribe the structure of the result itself. The Result Type Registry defines a structure for each result type. This rule requires only links to the Need, promise, Change, and system, plus links to the update at acceptance.

## 5. Systems That Do Not Yet Have a Description in This Model

These include the person, the Iron Human, the organizations aisystant and the Community of Engineer-Managers, and the community. Set a boundary for each and give it an identifier in the system list from the start. Add promises and functions when the work designs or changes the system's behavior. Describe structural parts and deployment as those decisions take shape. A subject of observation is not necessarily a system under design. A person can be the subject of a Digital Twin without being the subject of design.

## 6. Relationship to Digital Twins

System descriptions updated under this rule supply the Intended layer for ECO.ARCH.002. Without an update to the description, the Digital Twin has nothing to compare the Deployed and Observed layers against. The results of the comparison under ECO.ARCH.002 provide one source of evidence for accepting the update (§4, item 5). The two rules cover different things: this rule specifies what the work leaves behind, and ECO.ARCH.002 specifies how records about the subject link to one another.

## 7. Rollout

1. Do not apply the rule retroactively. Leave closed Phases as they are.
2. First, test the rule manually on three Phases from different Work Products. Revise it based on the results.
3. After the trial, the owner of the admission check extends automated checks at Phase opening and acceptance, with permission from the rule owner.
4. Add system names to open Work Products in a single pass through the list. Name the system for new Work Products when creating them.

## 8. Acceptance Criteria for the Rule

Keep a record of the trial. Using the rule, the index, and the trial records, an independent reader can find the following for each of the three trial Phases: the system, its description, the Need and promise, changed statements in the description or an explanation for "no changes," the evidence, and any notes on missing Digital Twin layers.

## 9. First Trial (18 November 2026)

The manual trial covers three Phases: Open instructions for AI, the first Digital Twin case, and a bot Release. One of the three fully meets the criterion in §8. This revision addresses the ambiguities the trial exposes in §3, items 3–5, and §4, items 1, 4, 5, and 6: inheriting codes for several systems, identifying a developer instance, handling release pipeline Phases, recording the result type and layer status, linking separately to the system description and other primary sources, and identifying the primary source for the Release Owner. The estimated manual effort drops from 20–60 minutes per Phase to 10–15 minutes for Phases with their own codes. After the revisions, a second trial of the Open instructions meets the criterion in §8, with one caveat about system selection. It takes 25–30 minutes for the Phase with inherited links. Revision 0.11.2 addresses the remaining ambiguities in §3, item 3, and §4, items 1, 2, 4, and 6.

## 10. How to Describe a System, with Examples

Use this section when describing a complete system or a new subsystem. For an update to an existing system description, §4 is enough. This section does not require a common result structure. For an IWE subsystem, first check whether it extends an existing one (DP.ARCH.001 §16).

Two pilot decisions set the order. Describe functional parts first, then physical objects, and check that something performs each function (13 November 2026). Use pipelines to describe the work the system itself performs (18 November 2026). The remaining items below draw on the examples and can change based on further trials.

1. **System of Interest and its Environment.** Identify the system, the Supersystem it belongs to, the systems that create and support it, and what counts as its output.
2. **Functional parts.** Describe what needs to happen without assigning who or what does it. Name each part for its contribution to the whole and briefly state what it does. List neighboring parts that interact with the system separately.
3. **Physical objects and the functional parts they implement.** For each physical object (software, database, server, person, or organization), list the functional parts it implements. These objects are the structural parts in §2, item 2. Where they operate is part of the deployment view in the same item. Check the mapping at the end: identify what performs each function or explicitly note that nothing does yet (§4, item 3). Multiple possible performers for the same function are alternatives, not joint performers.
4. **Pipelines for the work the system itself performs.** Describe one pipeline per item the system processes. For example, a rule and a notification Release are different items with different lifetimes. For each stage, identify the Input, action, output, functional part that performs the action, and log entry. Describe the path the system itself follows (§2, item 4), not how the system is developed and released.
5. **Usage scenarios and Verification Method.** Describe what a person does and how to verify that the system keeps its promise. Keep the Verification scenarios in the promise (ECO.MAP.004 §1).

Item 3 depends on agreement on item 2. Assigning functions to physical objects does not by itself make the functional description correct.

**Examples** (drafts that illustrate the format; none covers all five items):
- Open MCP and Method Library Concept — items 1, 2, 3, and 5: the System of Interest and its Supersystem, functional parts of a Case Review session and of the systems that create it, physical objects with a mapping check, usage scenarios, and the Verification Method. See parts 1, 2, 3, 5, and 6 in the team's DS-ecosystem-development Repository.
- Description of Herald (notification subsystem), the platform's functional subsystem for notifications — items 2, 3, and 4: the functional parts of the subsystem and its neighbors, the modules and the parts they implement, and four pipelines (rule lifecycle, Release lifecycle, targeted notification, and viewing and response) with a stage table. The files `ARCH-notification-center-2026-11-18.md` and `PIPELINE-notification-center-2026-11-18.md` are in the author's personal Strategizing Repository (DS-my-strategy), which the team Pack's readers cannot access. The author prepares the description as an update to DP.ARCH.001 and adds it to the shared platform description under §2, item 1.

## Open Questions

- Permanent system identifiers: use names from the system list for now. Decide whether systems need codes based on the trial results.

