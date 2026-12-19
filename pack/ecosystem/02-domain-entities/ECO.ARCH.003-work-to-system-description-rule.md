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
summary: Each system has one shared description. Every piece of work names the system
  it changes, adds its result to that description, and links to the update instead
  of writing a separate description.
type: architecture
updated: 2026-12-02
---

# Work-to-System Description Rule

> **How to read this rule.** This rule is for anyone who produces or accepts a Work Product. It answers one question: “What must my work leave in the shared description?” ECO.MAP.004 shows where the registries and system descriptions are. ECO.ARCH.002 explains how to link digital twin records. This rule does not cover how software performs the checks.

## 1. Purpose

Separate work items advance different areas of the ecosystem. Their results need to add up to a coherent picture. Each system therefore has one description. Any work that changes the system updates that description and links to the update. This connects the results of different Work Products through shared system descriptions instead of relying on summaries in individual cards.

## 2. One description per system

1. Each system listed in ECO.MAP.004 §2 has one description. The index gives its location and names its maintainer. A work item updates that shared description instead of writing its own functional or module description.
2. A system description includes two breakdowns of the same whole and a description of where its parts run. The functional breakdown identifies functional parts by what they do for the whole. The structural breakdown identifies structural parts: modules in a software system, or organizational units and people in roles in an organization. These are two ways to break down the same whole, not two independent sets of parts. The placement description says where the structural parts operate and who owns the resources they use.
3. For software systems such as the Platform and IWE, DP.ARCH.001 §3 specifies what the description covers: functions, modules, placement, data, interfaces, end-to-end paths, mappings, and more. For other systems, only the two breakdowns and placement are required. Follow §5 to fill them in.
4. The development and release pipeline describes the Method and work of the system that creates the System of Interest. It is not another breakdown of the System of Interest. Describe paths that the system itself executes for the user among its functions. For the Platform and IWE, also describe them among the end-to-end paths in DP.ARCH.001 §10.

## 3. Linking work to a system

1. Every Work Product and each of its phases names one or more systems using the names in ECO.MAP.004 §2. Work that does not change a system, such as research, case review, or operations, still names the system it concerns. Research clarifies a specific system's promise; operations keep a specific system running.
2. If a phase has a Change code, the “System” column in Document 4 already names the system for that code. Do not repeat it in the card. Name the system in the card if there is no Change code or if the work concerns a system not listed in the code's row. If a Change updates a system description in a Pack or reference guide, the “System” column names the system being described, not the Pack itself. The pilot made this decision on 2 December 2026.
3. If a phase inherits a Work Product's links (“inherit”) and the Work Product's codes cover multiple systems, do not infer the system from those codes. The phase names the system itself or uses its own codes. Choose the system whose description or behavior the result changes. If the software the phase works on is not yet described, such as a test server that will become part of the system, name the system it will join, add “module not described,” and notify the owner of the system description. Do not reuse a Change code from another Work Product. Request a separate code from the maintainers of this pack.
4. Developer IWE (the author's instance). If the template includes the software the phase works on, name the system “Template-based IWE” and add “developer instance,” as in Document 4 (DP.ARCH.001 §2). If the template does not include it, name the system “IWE (personal instance)” and state whose instance it is and where it runs.
5. A release pipeline phase names the system being released. Instead of naming a functional part (§4 item 2), it links to the system's row in “Systems, Releases, and Release Owners” (DP.ARCH.001 §2). Record any change to the release path in that table or in DP.ARCH.001 §7.3.
6. Do not repeat the location of the system description in the card. Look it up in the index by system name.

## 4. What a phase must leave behind

1. The phase identifies the Need, promise, Change, and system (§3). If the Work Product links to several Needs, name the one the result directly serves. Do not repeat the other inherited Needs. Select the expected result type from the current result type registry and record it in the phase section as “Result type: …”. If none fits, write “not established” and send a request to the registry owner. Do not substitute the closest match. One example, as of 18 November 2026, is the text of an MCP server instruction for an AI client.
2. If the result changes the structure or behavior of the system, link it to every affected functional part. If only an external AI client's behavior changes, for example because the client follows an instruction the system provides, the system itself does not change. Name the functional part that provides the instruction.
3. Record which structural part (module) implements the function and where it operates once these are known. If no implementer is assigned yet, say so explicitly and name who is responsible for the decision.
4. At acceptance, link separately to changed statements in the system description (DP.ARCH.001 or another description listed in the index) and in other primary sources (promises, Methods, characteristics in DP.CHR.001, and registries listed in the index). If the system description does not change, record “no changes” and explain why, even if other primary sources change. If there is no place in the system description for the result, write “description gap: …” and notify the owner listed in ECO.MAP.004 §2. Removing an outdated statement also counts as a change.
5. Provide evidence that the system meets the promise. Determine which digital twin layers are required (intended, deployed, and observed; see ECO.ARCH.002) based on the result type and what is up for acceptance. Explain any missing layer: for “no data,” name who is responsible for addressing the gap; for “not yet applicable,” state when the layer becomes necessary. Use one line in the phase section: “Layers: intended — …; deployed — …; observed — …”. For each layer, give the record location or a status with a reason.
6. Link to the applicable development and release pipeline and its Release Owner. The authoritative source for the Release Owner is “Systems, Releases, and Release Owners” in DP.ARCH.001 §2. If the promise names a different Release Owner, notify the owner of the system description rather than choosing between them. A release channel named in a promise tells readers where the version comes from and where it goes, not who the Release Owner is.

This rule does not prescribe the structure of the result itself. The result type registry defines the structure for each type. The rule only requires links to the Need, promise, Change, and system, plus links to the update at acceptance.

## 5. Systems that do not yet have a description in this model

These include a person, an Iron Human, the organizations Aisystant and the Community of Engineer-Managers, and the Community. Start by defining a boundary and assigning an identifier in the system list. Add promises and functions when work designs or changes the system's behavior. Describe structural parts and placement as decisions are made. A subject of observation is not necessarily a system being designed. A person can be the subject of a digital twin without being the System of Interest for design.

## 6. Relationship to digital twins

System descriptions updated under this rule provide the intended layer for ECO.ARCH.002. Without the update to the system description, the digital twin has no basis for comparing what is deployed and observed with what is intended. The comparison under ECO.ARCH.002 provides evidence for accepting the update (§4 item 5). The rules serve different purposes: this rule specifies what the work leaves behind; ECO.ARCH.002 specifies how records about the same subject link to one another.

## 7. Rollout

1. Do not apply the rule retroactively. Leave completed phases as they are.
2. First, test the rule manually on three phases from different Work Products. Revise it based on the results.
3. After the trial and with the rule owner's permission, the owner of the admission check extends the automated checks for phase start and acceptance.
4. Assign system names to open Work Products in a single pass using the system list. Assign names to new Work Products when they are created.

## 8. Accepting the rule

For any of the three trial cases, an independent reader can use the rule, the index, and the trial records to find the system, its description, the Need and promise, the changed statements in the description or an explanation of “no changes,” the evidence, and any notes on missing digital twin layers.

## 9. First trial (18 November 2026)

The manual trial covered three cases: instructions for AI at Opening, the first digital twin case, and a bot release. One of the three fully met the criterion in §8. The trial prompted clarifications in §3 items 3–5 and §4 items 1, 4, 5, and 6. They cover inherited codes for multiple systems, developer instances, release pipeline phases, where to record the result type and digital twin layers, separate links to the system description and other primary sources, and the authoritative source for the Release Owner.

The estimated time for a manual check fell from 20–60 minutes per phase to 10–15 minutes for phases with their own codes. A repeat check of the Opening instructions met the criterion in §8, with a caveat about system selection. The phase with inherited links took 25–30 minutes. Section 3 item 3 and §4 items 1, 2, 4, and 6 address the ambiguities it exposed.

## 10. How to describe a system, with examples

Use this section when describing an entire system or a new Subsystem. For an update to an existing description, §4 is enough. This section does not prescribe a single structure for every result. For an IWE Subsystem, first check whether the proposed Subsystem extends an existing one (DP.ARCH.001 §16).

On 13 November 2026, the pilot decided to describe functional parts before physical objects and check that each part has an implementer. On 18 November 2026, the pilot decided to describe how the system itself operates using pipelines. The remaining steps draw on the examples below and may change after further trials.

1. **System of Interest and its surroundings.** Name the system, the Supersystem it belongs to, and the systems that create and support it. State what counts as the result of its operation.
2. **Functional parts.** Describe what needs to happen without assigning who or what does it. Name each part for its contribution to the whole and briefly say what it does. List neighboring parts that the system interacts with separately.
3. **Physical objects and the functional parts they implement.** For each physical object, such as a program, database, server, person, or organization, list the functional parts it implements. These objects are the structural parts in §2 item 2. Where they operate is their placement. Check the mapping: every functional part has an implementer or is explicitly marked as having none (§4 item 3). Multiple possible implementers for one part are alternatives, not joint implementers.
4. **Pipelines the system itself runs.** Use one pipeline for each kind of item the system processes. For example, a rule and a notification release are different items with different lifetimes. For each stage, specify the input, action, output, functional part that performs the action, and what goes in the log. Describe the path the system itself executes (§2 item 4), not how the system is developed or released.
5. **Use scenarios and verification.** Describe what the person does and how to check that the system meets its promise. Keep the verification scenarios in the promise (ECO.MAP.004 §1).

Agree on the functional parts in item 2 before mapping them in item 3. Assigning functions to physical objects does not by itself make the functional description correct.

**Examples** (these drafts illustrate the format; none covers all five items):
- Open MCP and Method Library Concept — items 1, 2, 3, and 5: the System of Interest and Supersystem, the functional parts of a Case Review session and the systems that create it, physical objects with a mapping check, and scenarios with a verification Method.
- Description of Herald (notification subsystem), the Platform's functional Subsystem for notifications — items 2, 3, and 4: functional parts of Herald (notification subsystem) and its neighbors, modules and the parts they implement, and stage tables for four pipelines (rule lifecycle, release lifecycle, precisely timed notification, and viewing and responding). The example updates the shared Platform description in DP.ARCH.001, as required by §2 item 1.

## Open questions

- Permanent system identifiers: the system list currently identifies systems by name. Use the trial results to decide whether codes are necessary.

