---
created: 2026-11-15
external_registries: []
id: ECO.ARCH.002
name: Digital Twin Binding Rule
name_en: Digital Twin Binding Rule
owner: pilot (decision made on 14 November 2026; revisions approved on 15 November
  2026, 21 November 2026, and 23 November 2026)
related:
- ECO.ARCH.001
- ECO.MAP.BIND.001
- DP.ARCH.001
- DP.ARCH.003
- DP.ARCH.004
s2r_families:
- F0
- F5
source: C.30.AD.BA:2.4, A.7, A.2.4, A.4, A.6.M, A.10, SYSE.7
status: active
summary: 'What records make up a digital twin of any ecosystem subject and how they
  connect: the local meaning of "twin," the five subjects, record types, the relationship
  vocabulary from Need to evidence, recording rules, and acceptance.'
type: architecture
---

# Digital Twin Binding Rule

> **How to read this rule.** This rule defines what records make up a twin of any ecosystem subject and how they connect. The same rule applies to all five twins. The twin descriptions live alongside it in the ecosystem Pack. The platform Pack describes how the rule applies to the Platform and IWE (DP.ARCH.001 §11, §18). This rule does not cover implementations, data collection software, specific identifiers, or figures for the current year.

## 1. Purpose

A reviewer uses the twin to see where the intended, deployed, and observed layers differ for a specific promise and result. Architectural descriptions have their own acceptance criteria. Reconciliation is one source of evidence for acceptance, not acceptance itself. Needs and promises set the development objective (document 2 and document 4, "Status by Need"). The Results Board tracks results and their stages. The twin does not replace either of these functions.

## 2. What "twin" means in this rule

"Digital twin" can refer to a model, software, sensors, telemetry, a modelling Method, or the work of keeping a model up to date. This rule uses a local definition without overriding other meanings:
- **A digital twin of a subject** is a collection of descriptions of one named subject. It brings together statements from the three layers (§4) and observation results for a stated use: comparing what was intended with what actually happens.
- The programs that store, collect, and display these descriptions are Systems. The tables and files that hold the records are documents. Neither the Systems nor the documents are the twin.
- The store for a person's state on the Platform (DP.ARCH.003, called a "digital twin" in DP.ARCH.001 §9.1) breaks down into three subjects. The programs that calculate and read the indicators are Systems. The table that holds the indicators is a document. The indicators themselves describe the person. They form one of the descriptions in the person's twin. The programs and the table are not the twin. In the platform Pack, "twin" refers to the store. In this rule, it refers to the full collection of descriptions.

## 3. Five subjects

| Subject | Who maintains the primary registries |
|---|---|
| Person | The maintainers of this pack (the pilot decided this on 27 November 2026) |
| IWE installation | The maintainers of this pack (the pilot decided this on 27 November 2026) |
| Platform | An agent (the pilot decided this on 17 November 2026) |
| Aisystant | No maintainer assigned |
| Community of Engineer-Managers | No maintainer assigned |

The pilot deferred the Aisystant and Community of Engineer-Managers twins on 27 November 2026. For now, there are three twins: the person, the IWE installation, and the Platform. Revisit the deferred twins after the pilot grants full acceptance to the first case (§8). Then consider a narrow twin that answers one question for one Role that already has a Registry: "Role → who performs it → what they actually did." Before describing that twin, define the instance boundary and the practical question, identify the owners of the primary registries, and say who maintains the description. Coordinate this work without creating a separate tracking item. Lists of an organization's Roles and promises do not count as a twin on their own. The payment path "payment → subscription → access" is an end-to-end test case, not a separate twin.

## 4. Record types

**Object.** Record a persistent local identifier, the kind from the Kind Registry, and the Registry that serves as the primary source for identity. The Role that maintains that Registry decides whether two references identify the same object.

If you cannot find a record in the expected primary Registry, create a temporary `local:` reference to the observed object in the case record. This is not the object's identifier in the primary Registry and does not establish identity. Record the expected Registry, its owner, the basis for the search, and a specific review deadline. The Registry owner creates the missing record after receiving a note about the incomplete chain. Once the record exists, record its address, the basis for the match, and the event that retires the temporary reference. Until then, the path through the object is incomplete. A missing record does not prove that the object is absent.

**Statement.** A statement concerns an object or a relationship between two objects. Record the layer (intended / deployed / observed), the Strength if the wording sets a goal, a prediction, or a condition of applicability, the value, the source record address (Registry code, record identifier, revision or retrieval date), the date recorded, and the validity period. Either boundary may be open. The layer belongs to the statement, not the object. Record every relationship in the vocabulary (§5) as a statement so that each link has a source and a date.

**Configuration fact.** Leave the Strength field blank for a confirmed description of what is deployed. The record must identify the instance, the version or revision of the deployed Configuration, the source address, the time recorded, and the validity period. A period boundary may be open. If the record does not provide enough information, the fact remains pending confirmation. For example, a record about an installed Module refers to the Configuration version of a specific installation. Record any prediction about the Module's next run separately and check it against an observation result. This rule applies to Configuration facts, including the "is installed on" relationship, as decided on 18 December 2026.

A relationship has one of two confirmation statuses: "confirmed" or "candidate." If a promise concerns a description rather than how a Module operates, you can record its "requires" relationship to a function as a candidate for review. The candidate's author does not confirm their own relationship. If the author also owns the description, a second agent confirms the relationship by default. Involve the pilot if there is a dispute. The pilot resolves disputes about how to apply the rule but does not replace the primary source record. The owner enters the confirmed relationship in their Registry with the date, the basis, and who confirmed it. Keep the independent reviewer's decision with a link to the Registry record. A candidate does not count toward a complete acceptance path.

**Observation result.** Record the description produced by the observation work (reading a log, collecting telemetry, or running a test), the object observed, the time, a link to the deployed-layer statement that describes the Configuration at the time of observation, and the address of the medium that holds the result. The observation work, its result, and the medium are distinct subjects. The existence of the medium alone proves nothing.

**Reconciliation outcome.** Compare the exact wording of an intended- or deployed-layer statement with an observation result for the same identified object. The record links to the exact wording used in the comparison and specifies the criterion, time window, observation Method and owner, and promise. If there is a discrepancy, also record the result identifier on the Results Board. Until the board maintainer agrees on a format, use a free-form reference marked "format pending." The outcomes are "matches," "discrepancy," "no data," and "not comparable."

- "Matches" means the observation concerns the same instance, falls within the window, and agrees with the statement on both the outcome and the consequence.
- "Discrepancy" means the conditions are comparable, but the outcome or consequence differs. If the prediction's condition occurs under confirmed coverage and the predicted outcome does not occur, that is a discrepancy.
- "No data" means the source specified by the recorded Method exists and its start date is known, but it does not cover the required period. This includes periods before logging began. It is not an event, confirmation, or refutation.
- "Not comparable" means the statement cannot be compared with the observation. For example, the prediction's condition did not occur, the log or Configuration version is missing, the required indicator is missing, or the conditions differ.

First check that the chain of objects and relationships is complete. If it is incomplete, do not assign an outcome. Keep the case marked "reconciliation incomplete" and identify the missing link. This is not a fifth outcome. Record any mismatch in the description as a review note, not as a "discrepancy" outcome. A missing log or missing data does not make the chain of objects and relationships incomplete. Assign an outcome using the rules above. Next, use the recorded observation Method and owner to check source coverage, then assign the outcome. The response to a discrepancy is a separate decision that this rule does not prescribe.

The outcome applies to one specific comparison. The Strength of evidence is a separate field in the conclusion about the wording of the prediction. It does not replace the required polarity, scope, or time window of the evidence relationship (§4). One independent event "limits" the statement. Two or more independent events with the same outcome within the window "confirm" or "refute" it. Zero events produce no evidence. If outcomes differ, record each event with its own outcome and the Strength "limits." The set neither confirms nor refutes the statement. Independence means separate incidents observed separately in time or through different sources. Separate records of the same incident are not independent. Events with a common cause can be independent if they are separate incidents with separate observations. The observation owner records the basis for independence. If they cannot establish it, count the events as one. Before the window begins, the criterion for a specific prediction may require stronger evidence for acceptance, but it cannot lower the minimum event count set by this rule.

**Identifier Map.** Use the map only to establish the identity of a single object. Record two registries, two identifiers, the criterion for "same object," the basis, the source, and the validity period. The outcome can be "not established." Preserve ambiguity rather than resolving it silently. Keep the history of mappings here, not in an object field. A mapping between different objects, such as "Pack type ↔ table," is not an Identifier Map.

**Evidence is a relationship, not a record type.** An observation result or another description serves as evidence for a specific statement. The relationship must specify polarity (confirms / refutes / limits), scope, and a time window. If any of these is missing, the evidence does not count.

## 5. Relationship vocabulary

A Module in the intended layer describes a kind of program. The same description applies across all sites. A Module Instance is a running program at a specific site and is a System. "Is deployed as" connects the kind description to the instance. It does not mean "is part of." A function describes behavior that a promise requires. Only a System (a Module Instance) performs the function. The relationship between functions and Modules is a many-to-many assignment, not an identity. "Is supported by" means the function makes the result of a promise more reliable or available but is not necessary to produce it. It does not replace "requires," as the pilot decided on 21 November 2026.

| Relationship | From | To |
|---|---|---|
| satisfies | promise | Need |
| requires | promise | function |
| is supported by | promise | function |
| is assigned to | function | Module |
| is deployed as | Module | Module Instance |
| performs | Module Instance | function |
| concerns | observation result | Module Instance |
| is recorded on | observation result | medium |
| serves as evidence for (confirms / refutes / limits) | observation result or other description | statement |
| relates to result | reconciliation outcome (discrepancy) | result on the Results Board (the board model determines the name and direction) |

Additional data relationships follow the DP.ARCH.004 schemas: "stores," "reads," and "writes" are three separate relationships. In the intended layer, they apply to a Module. In the deployed layer, they apply to a Module Instance. An observation result records actual data access.

```mermaid
flowchart LR
  P[promise] -- satisfies --> N[Need]
  P -- requires --> F[function]
  P -. is supported by .-> F
  F -- is assigned to --> M[Module]
  M -- is deployed as --> I[Module Instance]
  I -- performs --> F
  O[observation result] -- concerns --> I
  O -- is recorded on --> C[medium]
  O -. serves as evidence for .-> S[statement]
  X[reconciliation outcome: discrepancy] -- relates to result --> R[result on the Results Board]
  I -. stores / reads / writes .-> D[data]
```

## 6. Recording rules

1. Change a subject record only in its primary Registry. The twin holds a stable reference to the record, not a copy. The Role that maintains the Registry for an object's identity does not automatically own statements or observation results about it.
2. Rebuild the shared graph from the registries. The graph is never a primary source.
3. Do not create a separate graph store until you answer the first case for one IWE installation manually using the existing registries.
4. A person's twin must specify the basis for processing and the scope of access. Review data security before implementation.

## 7. How a discrepancy reaches the Results Board

If reconciliation finds a discrepancy, link the outcome to the promise and to the result on the Results Board. Also record "not comparable." It identifies a missing prerequisite for comparison, not a match. Agree on the board row format with the Role that maintains the board. This rule sets only the Requirement.

### 7.1. Observation cost and channel

In each case record, log when reconciliation begins and ends, total agent work time, sources, access attempts, pilot intervention, and the reason for any delay. Log time spent waiting for access or a reply separately. Do not count it as agent work time. On 19 November 2026, the pilot set a threshold of one hour of agent work per case. If a case exceeds the threshold, investigate the cause. Do not create a new channel on that basis alone.

On 19 November 2026, the pilot decided not to create a shared telemetry channel. Reconsider it if documented attempts to reconcile local logs show that required events are lost or that their timestamps do not allow the recorded prediction to be checked. If events are lost, first extend log retention or export the log. If the same type of failure happens in a second case, bring it to the pilot. The number of installations is not a criterion on its own. If the problem is missing access, grant access rather than creating a channel.

## 8. Acceptance of the rule

An independent reader uses the rule and the first case record to follow the path "Need → promise → function → Module → deployed instance → observation → evidence." In the vocabulary of this rule, the observation result concerns the instance and serves as evidence for a named statement. The path runs through a graph rather than a single chain. The reader can trace every edge to its source and date. The first case covers one IWE installation in five Steps: list what the installation contains; record a prediction under DP.ARCH.001 §18 as a statement with Strength "prediction"; check it with a test or failure event; record the reconciliation outcomes across the layers; make one Change and repeat the observation.

"Repeat after a Change" and "check a prediction" are separate achievements. You can use a Change made as part of other work for a before-and-after observation. The prediction record specifies the window, criterion, and Method together. Record the prediction through a change request. The merge time is the time of record and must precede the start of the window. Git author and committer dates are not independent confirmation on their own. Editing a prediction after its window starts creates a new record and does not count retroactively. The new window starts no earlier than the time its request merges. Without such a record, an observation neither confirms nor refutes the prediction and cannot substitute for checking it.

Full case acceptance requires separate evidence of a Change and a repeat observation after it, as well as a prediction of the effect recorded in advance with a window, criterion, Method, and reconciliation outcome. One observation can serve both purposes if it meets both sets of conditions.

## 9. External parallels (for reference)

This section is for reference. The definitions in this rule govern. External terms are the closest parallels in meaning and do not establish equivalence. If an external term differs from a term in this rule, use the term in this rule. The comparison used primary sources on 23 November 2026 and marks anything it did not verify.

| Term in this rule | Closest external term | Difference | Basis for the comparison |
|---|---|---|---|
| agent | PROV-O: Agent | In PROV, an Agent bears responsibility for an Activity, for the existence of an Entity, or for another Agent's Activity. Here, an agent is a System that acts: a person, an AI agent, or a team. | Reviewed the PROV-O W3C Recommendation of 30 April 2013. |
| Role | PROV-O: Role (via qualifiedAssociation and the hadRole property) | In PROV, a Role is the function of an Entity or Agent with respect to an Activity, in the context of usage, generation, association, and other relationships. Here, a Role is a Functional Position that exists even when no work takes place. | Same source. |
| Method description | PROV-O: Plan (hadPlan property) | In PROV, a Plan is a set of intended steps and a subtype of Entity, so it is a description. PROV does not represent the Method itself separately. | Same source. |
| work | PROV-O: Activity | The terms are close. Here, work is what a System does by following a Method over a period of time. | Same source. |
| observation result | PROV-O: Entity | Entity is broader and does not distinguish the result from its medium. Here, they are distinct subjects. | Same source. |
| description of a Module kind | SysML v2: definition | The terms are close. | Reviewed OMG SysML 2.0, Part 1, formal/2026-03-02, §7.6.1. |
| Module Instance | SysML v2: usage — not equivalent | A usage is the use of a definition in context. The specification does not call it a running program. The closest term for a specific instance is individual usage (§7.9.4), but the comparison did not verify that parallel. "Is deployed as" is not "usage of." | Same source. |
| observation time; statement validity period | NGSI-LD: observedAt; expiresAt | observedAt means "became valid or was observed" and combines two fields that this rule keeps separate. Under the standard, expiresAt (for entities and attributes, as of version 1.9.1) concerns retention in the broker, not the fact itself. The provisions reviewed did not specify a "valid from–to" pair. | Reviewed ETSI GS CIM 009 V1.9.1 (July 2025), §4.8 and §4.22. |
| persistent object identifier | AAS: shell id, asset globalAssetId | globalAssetId has a multiplicity of 0..1, but is required when partners exchange the shell and specificAssetId is absent (constraint AASd-131). The provisions reviewed did not identify a primary Registry for identity. This rule requires one. | Reviewed IDTA-01001, Part 1, version 3.2 (July 2026), including id in the Identifiable class (multiplicity 1). The comparison did not separately verify that the shell inherits it. |

**Candidates not included in the table.** ISO 23247-5:2026 (digital thread) is a possible parallel for the path "Need → … → evidence" (§8). ISO 23247-6:2026 (digital twin composition) is a possible parallel for rebuilding the shared graph from registries (§6, item 2). An ISO catalog mirror listed both as published on 23 November 2026. The iso.org page did not respond to an automated request, and the paywalled texts were not reviewed. The official catalog status and the meaning of the terms remain unverified, so neither counts as a confirmed parallel. ISO/IEC 30188:2026 ("Digital twin — Reference architecture") is a possible general framework, also unverified. The ISO 23247 series, "Digital twin framework for manufacturing," applies to manufacturing.

**Shadow and twin.** External sources often do not distinguish a digital shadow from a digital twin. The first-case acceptance criterion (§8) draws the distinction here. Without a prediction, a check, and a record of discrepancies, the collection is an inventory. External terminology does not replace that criterion.

**What this rule does not adopt.** On 14 and 19 November 2026, the pilot decided against DTDL and Azure as the implementation, an NGSI-LD broker, a shared telemetry channel, and a separate graph store. Keep terms in the concept and kind Registry rather than duplicating them here.

## 10. Diagrams

The Pack uses Mermaid to show the relationships. The diagrams derive from the registries. Data follows the DP.ARCH.004 schemas (Method DP.METHOD.040). ECO.MAP.BIND.001 is the existing "Pack type ↔ table" mapping. Check its compatibility with the Identifier Map separately.

## 11. Maintenance

The pilot owns this rule. Review it when it has a new application or when the relationship vocabulary changes. Log vocabulary changes at the end of this record.

## Open questions

- For the Aisystant and Community of Engineer-Managers twins, define the instance boundary and practical question, identify the owners of the primary registries, and assign a maintainer for each description once the condition in §3 is met. Registry maintenance for the other three subjects is settled: the maintainers of this pack cover the person and the IWE installation, and an agent covers the Platform.
- The Results Board model determines the name and direction of the "relates to result" relationship.
- The first case still needs a criterion, window, and Method for checking its prediction.

## What this record does not cover

Store or data collection software implementations, specific identifiers, or figures and products for the current year.

