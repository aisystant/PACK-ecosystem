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
summary: Each system has one shared description. Every work product and phase names
  the system it concerns. When the work changes that system, it updates the shared
  description and links to the update instead of writing a separate description.
type: architecture
updated: 2026-12-30
---

# Work-to-System Description Rule

> **How to read this rule.** This rule is for anyone who delivers or accepts a work product. It answers the question “What must my work leave in the shared description?” ECO.MAP.004 shows where to find the registries and descriptions. ECO.ARCH.002 explains how to link digital twin records. This rule does not describe how to automate the checks.

## 1. Purpose

Different work products support different areas of ecosystem development, but their results must form a coherent picture. Each system therefore has one description. Any work that changes the system updates that description and links to the change. This connects results through shared system descriptions rather than through summaries in work product cards.

## 2. One description per system

1. Each system listed in ECO.MAP.004 §2 has one description. The index gives its location and names its maintainer. Instead of writing a separate functional or module description, update the shared one.
2. A system description shows two ways to break down the same whole and states where the parts operate. The functional breakdown identifies parts by what they do for the whole. The constructional breakdown identifies what makes up the system: modules in a software system; units and people in roles in an organization; and software, equipment, external services, and people in roles in a system where people and software work together, such as a session or a shoot. These are two views of the same whole, not two sets of parts. The placement view shows where the constructional parts operate and who owns the resources.
3. For software systems such as the platform and IWE, DP.ARCH.001 §3 specifies what the description covers: functions, modules, placement, data, interfaces, end-to-end paths, mappings, and other views. For other systems, only the two breakdowns and placement are mandatory. Fill them in as described in §5.
4. The development and release pipeline describes the method and work of the system that creates the system of interest. It is not another breakdown of the system of interest. Describe a path that the system itself performs for the user under its functions. For the platform and IWE, also describe it under end-to-end paths (DP.ARCH.001 §10).
5. A temporary system, such as a session, shoot, or concert, includes whoever performs a step and responds as the work unfolds. The customer remains outside the system. People brought in and external software are parts of the system while they perform a role in it. For the video studio, the decision was that they also count as parts of the studio during that time, but not as permanent parts. Decide this separately for each other permanent system. The description should identify who assembles the temporary system and when it disbands.

## 3. Linking work to a system

1. Each work product and each of its phases names one or more systems from the list in ECO.MAP.004 §2. Work that does not change a system, such as research, analysis, or operations, still names the system it concerns. Research clarifies the promise of a specific system. Operations keep a specific system running.
2. If a phase has a change code, the code's row in document 4 already names the system in the “System” column. Do not repeat it in the card. Name the system separately in the card if there is no change code or the work concerns a system that the code's row does not list. If the change updates a system description in a pack or reference guide, the “System” column names the system being described, not the pack itself.
3. If a phase inherits the work product's links (“inherit”) and its change codes refer to several systems, do not infer the system from those codes. Name the system explicitly or assign the phase its own codes. Choose the system whose description or behavior the phase result changes. If the phase works on software that does not yet have a description, such as a test server that will become part of a system, name the system the software will join, add “module not described,” and notify the owner of that system description. Do not borrow a change code from another work product. Request a code for the phase from the owner of the related work.
4. For a developer instance, such as the author's IWE, check whether the software the phase works on is part of the template. If it is, use “Template-based IWE” and mark it as “developer-hosted,” as in document 4 (DP.ARCH.001 §2). If it is not, use “IWE (personal instance)” and state whose instance it is and where it runs.
5. A release pipeline phase names the system being released. Instead of linking to a functional part (§4, item 2), link to the system's row in “Systems, Releases, and Release Owners” (DP.ARCH.001 §2). Record any change to the release path in that table or in DP.ARCH.001 §7.3.
6. Do not repeat the system description's location in the card. Look it up by system name in the index.

## 4. What a phase must leave behind

1. The phase specifies the need, promise, change, and system (§3). If the work product links to several needs, name the one the phase result serves directly. Do not repeat the other inherited needs. Select the expected result kind from the current result kind registry and add the line “Result kind: …” to the phase section. If no kind fits, write “not established” and submit a request to the registry owner. Do not substitute the closest match. One example as of 18 November 2026 is the text of an MCP server instruction for the client's AI.
2. If the result changes the system's structure or behavior, link the result to every functional part it affects. If the change affects only the behavior of an external AI client, for example through an instruction the system delivers, the system itself does not change. Name the functional part that delivers the instruction.
3. Record the assignment of a constructional part, such as a module, and its placement once both are known. If nothing implements the functional part yet, say so explicitly and name who is responsible for deciding.
4. At acceptance, link separately to changed statements in the primary sources: those in the system description (DP.ARCH.001 or another description listed in the index) and those in other primary sources (promises, methods, characteristics in DP.CHR.001, and registries listed in the index). If the system description does not change, record “no changes” and give the reason, even if other primary sources change. If the reason is that the description has no place for the phase result, record “description gap: …” and notify the system description owner listed in ECO.MAP.004 §2. Removing an outdated statement also counts as a change.
5. Provide evidence that the promise holds. Check which digital twin layers (intended, deployed, observed; ECO.ARCH.002) the result kind and the stated scope of acceptance require. For a missing layer, write either “no data” and name who is responsible for filling the gap, or “not yet applicable” and state when the layer will be required. Use one line in the phase section: “Layers: intended — …; deployed — …; observed — …”. For each layer, give the record location or the status and its reason.
6. Link to the applicable development and release pipeline and its Release Owner. The primary source for the Release Owner is “Systems, Releases, and Release Owners” (DP.ARCH.001 §2). If the promise names a different Release Owner, report the discrepancy to the system description owner rather than choosing between them. A release channel named in a promise tells you where the version comes from and where it goes, not who the Release Owner is.

Changes from the wording accepted on 18 November 2026: item 1 now calls the “named subject of the work” the system (§3); item 4 now counts the removal of an outdated statement as a change; item 6 now identifies the Release Owner; and the second half of former item 6, which places paths the system itself performs under its functions, now appears in §2, item 4.

This rule does not prescribe the structure of the result itself. Each result kind has its own structure, as specified in the result kind registry. The rule requires only links to the need, promise, change, and system, plus links to the updates at acceptance.

## 5. Systems not yet described in this model

These include a person, an Iron Human, the organizations Aisystant and the Community of Engineer-Managers, and the community. Give each a boundary and an identifier in the system list from the start. Add promises and functions when a phase designs or changes the system's behavior. Describe constructional parts and placement as those decisions are made. A subject of observation is not necessarily a system being designed: a person can be the subject of a digital twin without being the subject of design.

## 6. Link to digital twins

System descriptions updated under this rule provide the intended layer for ECO.ARCH.002. Without an update to the system description, the digital twin has no basis for checking the deployed and observed layers. The comparison under ECO.ARCH.002 provides one source of evidence for accepting the update (§4, item 5). The rules serve different purposes: this rule specifies what the work leaves behind; ECO.ARCH.002 specifies how records about the subject link to one another.

## 7. Adoption

1. Do not apply the rule retroactively. Leave closed phases as they are.
2. First, test the rule manually on three phases from different work products. Then revise the rule based on the results.
3. After the trial, the owner of the admission check extends the automated checks at phase opening and acceptance, with permission from the rule owner.
4. Assign system names to all open work products in one pass using the system list. Name the system for each new work product when you create it.

## 8. Acceptance criteria for the rule

For any of the three trial phases, an independent reader can use the rule, the index, and the trial records to find the system and its description, the need and promise, the changed statements in the description or the reason for “no changes,” the evidence, and the statuses of any missing digital twin layers.

## 9. First trial (18 November 2026)

The manual trial covered three phases: the Open instructions for AI, the first digital twin case, and a bot release. One phase out of three fully met the criterion in §8. The revisions in §3, items 3–5, and §4, items 1, 4, 5, and 6 address the ambiguities the trial revealed: inheriting codes for multiple systems, identifying a developer instance, handling release pipeline phases, recording the result kind and layer statuses, linking separately to the system description and other primary sources, and identifying the primary source for the Release Owner. Estimated manual effort was 20–60 minutes per phase before the revisions and 10–15 minutes afterward for phases with their own codes. A repeat trial of the Open instructions for AI met the criterion in §8, with one qualification about system selection. The phase with inherited links took 25–30 minutes. Version 0.11.2 addresses the remaining ambiguities in §3, item 3, and §4, items 1, 2, 4, and 6.

## 10. How to describe a system, with examples

Use this section when you describe a whole system or a new subsystem. For an update to a system that already has a description, §4 is enough. This section does not impose a common structure on every result. For an IWE subsystem, first check whether it extends an existing subsystem (DP.ARCH.001 §16).

The pilot decided on 13 November 2026 to start with functional parts, then identify the physical objects, and check whether each functional part has an implementer. On 18 November 2026, the pilot decided to describe the system's own operation through pipelines. The other items below draw on the examples and may change after further trials.

1. **System of interest and its environment.** Name the system you are describing, the supersystem it belongs to, the systems that create and support it, and the results it produces. There can be several results, and one can be a person in a new state. For each result, state how to recognize it.
2. **Functional parts.** Describe what needs to happen, not who does it. Name each part by its contribution to the whole and briefly state what it does. List neighboring parts the system interacts with separately.
3. **Physical objects and the functional parts they implement.** For each physical object, such as a program, database, server, person, or organization, name the functional parts it implements. These objects are the constructional parts in §2, item 2. Where they operate is their placement, also described there. Finally, check the mapping: each functional part has an implementer, or the description explicitly says it does not (§4, item 3). Several possible implementers for one part are alternatives, not collaborators.
4. **Pipelines for the system's own operation.** Describe one pipeline per item the system handles. For example, a rule and a notification release are different items with different lifetimes. For each step, state the input, action, output, functional part that performs it, and what the system logs. Describe the path the system itself performs (§2, item 4), not how the system is developed or released.
5. **Use cases and how to check them.** Describe what the person does and how to check that the system keeps its promise. Keep the check scenarios in the promise (ECO.MAP.004 §1).

Agree on item 2 before starting item 3. Mapping functional parts to physical objects does not make the functional description correct.

**Examples** (drafts that illustrate the format; none covers all five items):
- Open MCP and Method Library concept — items 1, 2, 3, and 5: the system of interest and its supersystem, functional parts of the review session and the systems that create it, physical objects and a check of the mapping, and use cases with a method for checking them.
- Description of the Herald (notification subsystem), a functional subsystem of the platform — items 2, 3, and 4: functional parts of the Herald and its neighbors, modules and the parts they implement, and four pipelines (rule lifecycle, release lifecycle, targeted notification, and viewing and responding), with a table of steps. The description is an update to DP.ARCH.001. The person responsible for the subsystem description adds it to the shared platform description as specified in §2, item 1.

## Open questions

- Permanent system identifiers: for now, use the names in the system list. Use the trial results to decide whether systems also need codes.

