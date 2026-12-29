---
created: 2026-11-18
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
summary: How the result of each work product and phase becomes part of the shared
  description of the system it changes. Each system has one description. The work
  names the system, updates that description, and links to the update instead of writing
  a new description.
type: architecture
updated: 2026-12-02
---

# Work-to-System Description Rule

> **How to read this rule.** This rule applies to anyone who delivers or accepts a work product (WP). It answers the question, "What must my work leave in the shared description?" ECO.MAP.004 shows where to find the registries and descriptions. ECO.ARCH.002 explains how digital twin records link to one another. This rule does not describe how automated checks work.

## 1. Purpose

Different work products advance different parts of ecosystem development, but their results must fit together. Each system therefore has one description. Any work that changes the system updates that description and links to the update. This connects the results of different work products through shared system descriptions rather than through summaries repeated in work product cards.

## 2. One description per system

1. Each system listed in ECO.MAP.004 §2 has one description. The index gives its location and names its maintainer. Instead of writing a separate functional or module description, update the shared description.
2. The system description covers two ways to break down the same whole, plus placement. The functional breakdown identifies functional parts and names them by what they do for the whole. The structural breakdown identifies structural parts: modules for a software system, or organizational units and people in roles for an organization. These are two ways to break down the same whole, not two separate inventories of parts. Placement shows where the structural parts operate and who owns the resources they use.
3. For software systems such as the platform and IWE, DP.ARCH.001 §3 specifies what to describe: functions, modules, placement, data, interfaces, end-to-end paths, mappings, and more. For other systems, only the two breakdowns and placement are required. Add those details as described in §5.
4. A development and release pipeline describes the method and activities of the system that builds the system of interest. It is not another breakdown of the system of interest. Describe the path the system itself follows for the user under its functions. For the platform and IWE, also document it under end-to-end paths (DP.ARCH.001 §10).

## 3. Linking work to a system

1. Each work product and each phase names one or more systems it works with, using the names in ECO.MAP.004 §2. Work that does not change a system also names the system it concerns. For example, research clarifies a specific system's promise, and operational work keeps a specific system running.
2. If a phase has a change code, the "System" column for that code in Document 4 already names the system. Do not repeat it in the card. Name the system separately in the card if there is no change code or if the work concerns a system not listed in the row for that code. If a change updates a system description in a pack or reference guide, the "System" column names the system whose description changes, not the pack itself.
3. If a phase inherits the work product's links ("inherit") and its codes apply to multiple systems, do not infer the system from those codes. The phase names the system or uses its own codes. Choose the system whose description or behavior the phase result changes. If the phase works with software that does not yet have a description, such as a test server that will become part of a system, name the system it will join, add "module not described", and notify the owner of that system's description. Do not reuse another work product's change code. If the phase needs its own code, send a request to the intake queue for the related work.
4. Developer instance (the author's IWE). If the template includes the software the phase works with, use "Template-based IWE" and add the qualifier "developer-hosted", as in Document 4 and DP.ARCH.001 §2. If the template does not include it, use "IWE (personal instance)" and state whose instance it is and where it runs.
5. A release pipeline phase names the system being released. Instead of naming a functional part (§4, item 2), link to the system's row in the "Systems, Releases, and Release Owners" table (DP.ARCH.001 §2). Record any change to the release path in that table or in DP.ARCH.001 §7.3.
6. Do not repeat the location of the system description in the card. Look it up in the index by system name.

## 4. What a phase must leave behind

1. State the need, promise, change, and system (§3). If the work product links to several needs, name the one the phase result directly serves. Do not repeat the other inherited needs. Use the current Result Kind Registry to identify the expected kind and add a line to the phase section: "Result kind: …". If no kind fits, write "not established" and send a request to the registry owner. Do not substitute the closest match. One example as of 18 November 2026 is the text of an MCP server instruction for an AI client.
2. If the result changes the system's structure or behavior, link it to every affected functional part. A change in an external AI client's behavior does not change the system, even when the client follows an instruction the system provides. In that case, name the functional part that provides the instruction.
3. Record which structural part (module) implements the function and where it operates once those details are known. If no performer is assigned yet, say so explicitly and name who is responsible for the decision.
4. At acceptance, link separately to the changed statements in two sets of primary sources: the system description (DP.ARCH.001 or another description listed in the index) and other primary sources (promises, methods, characteristics in DP.CHR.001, and registries listed in the index). If the system description does not change, record "no changes" and explain why, even if other primary sources change. If there is nowhere in the description to record the phase result, that is a gap. Write "description gap: …" and notify the owner of the system description listed in ECO.MAP.004 §2. Removing an outdated statement also counts as a change.
5. Support verification of the promise with evidence. Identify which digital twin layers are required (intended, deployed, observed; ECO.ARCH.002) based on the kind of result and what the phase submits for acceptance. For each missing layer, state why. For "no data", name who is responsible for resolving the gap. For "not yet applicable", say when the layer will be required. Use one line in the phase section: "Layers: intended — …; deployed — …; observed — …". For each layer, give the record location or a note explaining its absence.
6. Link to the applicable pipeline and its Release Owner to show how development and release work. The primary source for identifying the Release Owner is "Systems, Releases, and Release Owners" in DP.ARCH.001 §2. If the promise names a different Release Owner, report the discrepancy to the owner of the system description. Do not choose between them. The release channel in a promise says where a version comes from and where it goes. It does not identify the Release Owner.

Changes from the wording accepted on 18 November 2026: Item 1 now calls the "named subject of the work" the system (§3). Item 4 now counts the removal of an outdated statement as a change. Item 6 now names the Release Owner. The second half of the former item 6 ("describe the path the system itself follows under its functions") is now in §2, item 4.

This rule does not prescribe the structure of the result itself. Each kind of result has its own structure, as specified in the Result Kind Registry. The rule requires only links to the need, promise, change, and system, plus links to the update at acceptance.

## 5. Systems not yet described in this model

These include a person, an Iron Human, the organizations Aisystant and the Community of Engineer-Managers, and the community. Define a boundary and add an identifier to the system list for each one from the start. Add promises and functions when a phase designs or changes the system's behavior. Describe structural parts and placement as those decisions are made. Observation and design are different: a person can be the subject of a digital twin without being the subject of design.

## 6. Relationship to digital twins

The system descriptions updated under this rule provide the "intended" layer for ECO.ARCH.002. Without an update to the system description, the digital twin has no basis for checking what is deployed and observed. The comparison of layers under ECO.ARCH.002 is one source of evidence for accepting the update (§4, item 5). The two rules serve different purposes: this rule covers what the work leaves behind, and ECO.ARCH.002 covers how records about the same subject link to one another.

## 7. Adoption

1. Do not apply the rule retroactively. Leave closed phases as they are.
2. First, run a manual trial on three phases from different work products. Revise the rule based on the findings.
3. After the trial, the owner of the admission check extends the automated checks at phase opening and acceptance, with approval from the rule owner.
4. Add system names to open work products in one pass through the list. Name the system for each new work product when creating it.

## 8. Acceptance criteria for the rule

An independent reader uses the rule, the index, and the trial records to find the following for any of the three trial phases: the system and its description, the need and promise, the changed statements in the system description or the reason for "no changes", the evidence, and notes on any missing digital twin layers.

## 9. First trial (18 November 2026)

The manual trial covered three phases: the Open instructions for AI, the first digital twin case, and a bot release. One of the three phases fully met the criterion in §8. This revision addresses the gaps the trial found: inheriting codes for multiple systems, handling a developer instance, documenting release pipeline phases, recording the result kind and layer notes, linking separately to the system description and other primary sources, and identifying the primary source for the Release Owner. The changes are in §3, items 3–5, and §4, items 1, 4, 5, and 6. Estimated manual effort was 20–60 minutes per phase before the revisions and 10–15 minutes afterward for phases with their own change codes. A repeat trial of the Open instructions for AI phase met the criterion in §8, with a caveat about system selection. That phase used inherited links and took 25–30 minutes. Revision 0.11.2 addresses the remaining ambiguities in §3, item 3, and §4, items 1, 2, 4, and 6.

## 10. How to describe a system, with examples

Use this section when describing a whole system or a new subsystem. For an individual update to a system that already has a description, §4 is enough. This section does not impose a common structure on results. For an IWE subsystem, first check whether the proposal extends an existing subsystem (DP.ARCH.001 §16).

On 13 November 2026, the pilot decided to describe functional parts before physical objects and then check whether each part has a performer. On 18 November 2026, the pilot decided to describe how the system itself operates as pipelines. The other items below draw on the examples and may change after further trials.

1. **System of interest and its environment.** Identify the system, the supersystem it belongs to, the systems that create and support it, and what counts as a result of its operation.
2. **Functional parts.** Describe what needs to happen without assigning who or what does it. Name each part by its contribution to the whole and briefly state what it does. List neighboring parts the system interacts with separately.
3. **Physical objects and the functional parts they implement.** For each physical object (program, database, server, person, or organization), list the functional parts it implements. These objects are the structural parts in §2, item 2. Where they operate is their placement. Finally, check that every functional part has a performer or is explicitly marked as having none (§4, item 3). Multiple possible performers for one part are alternatives, not performers working together.
4. **Pipelines the system itself runs.** Describe one pipeline for each item the system handles. For example, a rule and a notification release are different items with different lifetimes. For each step, state the input, action, output, functional part that performs the action, and what the system logs. Describe the path the system itself follows (§2, item 4), not how the system is developed or released.
5. **Use scenarios and verification method.** Describe what the person does and how to check that the system keeps its promise. Keep the verification scenarios in the promise (ECO.MAP.004 §1).

Agree on item 2 before doing item 3. Mapping functions to physical objects does not by itself make the functional description correct.

**Examples** (drafts that show the form; none covers all five items):
- Open MCP and Method Library Concept — items 1, 2, 3, and 5: the system of interest and its supersystem, the functional parts of the review session and of the systems that create it, physical objects and a check of their mapping to functions, plus scenarios and a verification method.
- Description of Herald (notification subsystem), the platform's functional subsystem for notifications — items 2, 3, and 4: the functional parts of Herald and its neighbors, the modules and the parts they implement, and four pipelines (rule lifecycle, release lifecycle, targeted notification, and viewing and responding), with a table of pipeline steps. The description is an update to DP.ARCH.001. The person responsible for the related work adds the new subsystem to the shared platform description as specified in §2, item 1.

## Open questions

- Stable system identifiers: Use names from the system list for now. Decide after the trial whether systems need codes.

