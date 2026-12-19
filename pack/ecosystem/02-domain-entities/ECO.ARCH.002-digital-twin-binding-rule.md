---
created: 2026-11-15
external_registries: []
id: ECO.ARCH.002
name: Digital Twin Binding Rule
name_en: Digital Twin Binding Rule
owner: pilot (decision on 14 November 2026; revisions approved on 15, 21, and 23 November
  2026)
related:
- ECO.ARCH.001
- ECO.MAP.BIND.001
- DP.ARCH.001
- DP.ARCH.003
- DP.ARCH.004
s2r_families:
- F0
- F5
status: active
summary: 'Which records make up the digital twin of any ecosystem subject and how
  they connect: the local meaning of "twin," the five subjects, record types, the
  relationship vocabulary from Need to evidence, recording rules, and acceptance.'
type: architecture
---

# Digital Twin Binding Rule

> **How to read this document.** This rule defines which records make up the twin of any ecosystem subject and how those records connect. The same rule applies to all five twins. The ecosystem Pack contains the descriptions of the twins. The platform Pack explains how the rule applies to the Platform and IWE (DP.ARCH.001 §11, §18). This rule does not cover implementations, data collection programs, specific identifiers, or figures for the current year.

## 1. Purpose

A reviewer uses the twin to see where the intended, deployed, and observed states differ for a specific promise and result. Architectural descriptions have their own acceptance criteria. The comparison provides one source of evidence, but it does not constitute acceptance. Needs and promises set the development objective (Document 2 and Document 4, "Status by Need"). The results board tracks results and their stages. The twin does not replace these sources.

## 2. What a twin means in this rule

The term "digital twin" has several meanings. It can refer to a model, a program, sensors, telemetry, a modelling Method, or the work of keeping a model up to date. This rule defines the term locally without ruling out other meanings:
- **Digital twin of a subject** — a collection of descriptions of one named subject: statements from the three layers (§4) and Observation Results about that subject. The collection serves a specific purpose: comparing what is intended with what actually happens.
- The programs that store, collect, and display these descriptions are Systems. The tables and files that hold records are documents. Neither is the twin.
- The Platform's store for a person's state (DP.ARCH.003; called a "digital twin" in DP.ARCH.001 §9.1) comprises three distinct subjects: the programs that calculate and read the indicators are Systems; the table that holds the indicators is a document; and the indicators themselves describe the person. The indicators are one of the descriptions that make up the person's twin. The programs and the table are not the twin. In the platform Pack, "twin" refers to this store. In this rule, it refers to the entire collection of descriptions.

## 3. Five subjects

| Subject | Who maintains the Primary Registries |
|---|---|
| Person | Responsibility assigned by the pilot on 27 November |
| IWE Installation | Responsibility assigned by the pilot on 27 November |
| Platform | Agent (pilot decision on 17 November) |
| Aisystant | Not assigned; twin deferred (pilot decision on 27 November) |
| Community of Engineer-Managers | Not assigned; twin deferred (pilot decision on 27 November) |

The pilot deferred the Aisystant and Community of Engineer-Managers twins on 27 November. For now, there are three twins: Person, IWE Installation, and Platform. Revisit the decision once the pilot confirms that the first case meets all acceptance criteria (§8). Then consider a twin limited to one question for one Role that already has a Registry: "Role → who performs it → what they actually do." Before describing such a twin, define the instance boundary, the practical question, the Primary Registry owners, and who maintains the description (14 November). Use the existing coordination process rather than creating a separate one. Lists of organizational Roles and promises do not count as twins on their own (14 November). The payment path "payment → subscription → access" is an end-to-end test case, not a separate twin.

## 4. Record types

**Object.** Record a permanent local identifier, the kind from the Kind Registry, and the Primary Registry for the object's identity. The Role that maintains this Registry decides whether two references point to the same object.

If the expected Primary Registry has no matching record, create a temporary `local:` reference to the observed object in the case record. This reference is not the object's identifier in the Primary Registry and does not establish identity. Specify the expected Registry, its owner, the basis for the search, and a specific review deadline. The Registry owner creates the missing record after receiving a note about the incomplete chain. Once the record exists, record its address, the basis for matching it, and the event that retires the temporary reference. Until then, the path through the object is incomplete. A missing record does not prove that the object is absent.

**Statement.** A statement describes an object or a relationship between two objects. Record its layer (intended / deployed / observed), its Strength when the wording sets a goal, makes a prediction, or specifies a condition for applicability, its value, the source record address (Registry code, record identifier, and revision or retrieval date), the recording date, and the validity period (either boundary may be open). The layer is a property of the statement, not the object. Record each relationship from the vocabulary (§5) as a statement so that every link has a source and a date.

**Configuration Fact.** Leave the Strength field empty for a confirmed description of what is deployed. The record must identify the instance, the version or revision of the deployed Configuration, the source address, the recording time, and the validity period. Either boundary of the period may be open. If there is not enough information, the fact awaits confirmation. For example, a record about an installed Module cites the Configuration version of the specific installation. Record a prediction about the Module's next run separately and check it against the Observation Result. The rule applies to Configuration Facts, including the "installed on" relationship (decision on I-139, 18 December 2026).

A relationship has one of two confirmation statuses: "confirmed" or "candidate." If a promise concerns a description rather than the operation of a Module, record the "requires" relationship to a Function as a candidate for review. Authors do not confirm their own candidate relationships. If the author also owns the description, a second agent confirms the relationship by default. Involve the pilot if there is a dispute. The pilot settles disputes about applying the rule but does not replace the source record. The owner records the confirmed relationship in their Registry, along with the date, the basis, and who confirmed it. Keep the independent reviewer's decision with a link to the Registry record. A candidate does not count toward a complete acceptance path.

**Observation Result.** A description obtained by making an observation, such as reading a log, collecting telemetry, or running a test. Record the object it concerns, the time, a link to the deployed-layer statement that describes the Configuration at the time of observation, and the address of the Record Medium. The observation activity, its result, and the Record Medium are distinct subjects. The existence of the Record Medium does not prove anything by itself.

**Comparison Outcome.** A comparison between the specific wording of a statement from the intended or deployed layer and an Observation Result about the same identified object. The record contains links to the items being compared, the criterion, the window, the observation Method and owner, the promise, and, if there is a discrepancy, the identifier of the result on the results board. Until the format is agreed, use a free-form link marked "format pending." The outcomes are "matches," "discrepancy," "no data," and "not comparable."

- "Matches" — the observation concerns the same instance, falls within the window, and matches the statement in both outcome and consequence.
- "Discrepancy" — the conditions are comparable, but the outcome or consequence differs. If the prediction's condition occurs during confirmed coverage and the predicted outcome does not occur, record a discrepancy.
- "No data" — under the recorded Method, the source exists and its start date is known, but it does not cover the required period. This includes time before logging starts. This outcome is not an event, confirmation, or refutation.
- "Not comparable" — the comparison cannot be made: the prediction's condition does not occur, the log or Configuration version is missing, the required indicator is missing, or the conditions differ.

First, check whether the chain of objects and relationships is complete. If it is incomplete, do not assign an outcome. The case remains "comparison incomplete" and identifies the missing link. This is not a fifth outcome. Record any mismatch in the description as a review note, not as a "discrepancy" outcome. Missing logs or data do not make the chain of objects and relationships incomplete. Assign an outcome for them under the rules above. Next, use the recorded observation Method and owner to check source coverage, then assign the outcome. The response to a discrepancy is a separate decision that this rule does not prescribe.

An outcome applies to a specific comparison. Evidence Strength is a separate field in the conclusion about the prediction as written. It does not replace the required polarity, scope, and window of the evidence relationship (§4). One independent event "limits" the prediction. Two or more independent events with the same outcome within the window "confirm" or "refute" it (I-54). Zero events provide no evidence. With mixed outcomes, record each event with its own outcome and the Strength "limits." The set neither confirms nor refutes the prediction. Independence means separate occurrences observed separately in time or through separate sources. Different records of the same occurrence are not independent. Manifestations of the same cause can be independent if they are separate occurrences with separate observations. The observation owner records the basis for independence. If independence is not established, count the events as one. A criterion set before the window starts may require stronger evidence for acceptance of a specific prediction, but it cannot relax the event count in I-54.

**Identifier Map.** Use this only to establish the identity of one object. Record two Registries, two identifiers, the "same object" criterion, the basis, the source, and the validity period. The outcome may be "not established." Keep the ambiguity explicit rather than silently resolving it. Keep the history of matches in the Identifier Map, not in a field on the object. A mapping between different objects, such as "Pack type ↔ table," is not an Identifier Map.

**Evidence is a relationship, not a record type.** An Observation Result or another description serves as evidence for a specific statement. This relationship requires polarity (confirms / refutes / limits), scope, and a time window. If any of these is missing, the evidence does not count.

## 5. Relationship vocabulary

A Module in the intended layer describes a type of program across all sites. A Module Instance is a running program at a particular site and is a System. The "deployed as" relationship connects the type description to the instance. It does not mean "is part of." A Function describes behavior that a promise requires. Only a System, the Module Instance, performs it. The relationship between a Function and a Module is a many-to-many assignment, not an identity. The "is supported by" relationship means that a Function improves the reliability or availability of the promised result but is not necessary to produce it. It does not replace "requires" (pilot decision on 21 November).

| Relationship | From | To |
|---|---|---|
| satisfies | promise | Need |
| requires | promise | Function |
| is supported by | promise | Function |
| is assigned to | Function | Module |
| deployed as | Module | Module Instance |
| performs | Module Instance | Function |
| concerns | Observation Result | Module Instance |
| is recorded on | Observation Result | Record Medium |
| serves as evidence for (confirms / refutes / limits) | Observation Result or other description | Statement |
| relates to a result | Comparison Outcome (discrepancy) | result on the results board (name and direction follow the board model) |

Additional data relationships follow the DP.ARCH.004 schemas: "stores," "reads," and "writes" are three separate relationships. In the intended layer, statements describe the Module. In the deployed layer, statements describe the Module Instance. An Observation Result records actual data access.

```mermaid
flowchart LR
  P[Promise] -- satisfies --> N[Need]
  P -- requires --> F[Function]
  P -. is supported by .-> F
  F -- is assigned to --> M[Module]
  M -- deployed as --> I[Module Instance]
  I -- performs --> F
  O[Observation Result] -- concerns --> I
  O -- is recorded on --> C[Record Medium]
  O -. serves as evidence for .-> S[Statement]
  X[Comparison Outcome: discrepancy] -- relates to a result --> R[Result on the results board]
  I -. stores / reads / writes .-> D[Data]
```

## 6. Recording rules

1. Change a subject record only in its Primary Registry. The twin contains a stable reference to the record, not a copy. The Role that maintains the object's identity Registry does not automatically own the statements and Observation Results about it.
2. Rebuild the shared graph from the Registries. The graph is never a primary source.
3. Do not create a separate graph store until the first case, involving one IWE Installation, is answered manually using the existing Registries (14 November).
4. A person's twin requires a basis for processing and a defined access scope. Check data security before implementation (14 November).

## 7. How a discrepancy reaches the results board

If the Comparison Outcome is a discrepancy, link it to the promise and to a result on the results board. Also record a "not comparable" outcome. It indicates a missing premise, not a match. Agree on the board row format with the Role that maintains the board. This rule only sets the Requirement.

### 7.1. Observation cost and channel

In each case record, log the start and end of the comparison, total agent work time, sources, access attempts, pilot intervention, and any reason for delay. Record time spent waiting for access or a response separately. Do not count it as agent work time. The threshold is one hour of agent work per case (pilot decision on 19 November). Exceeding the threshold calls for reviewing the cause. It does not automatically justify a new channel.

Do not create a shared telemetry channel (pilot decision on 19 November). Reconsider the channel if documented attempts to compare local logs show that the required events are lost or that their timestamps do not allow the recorded prediction to be tested. Respond to lost events first by extending retention or exporting the log. If the same type of failure recurs in a second case, raise it with the pilot. The number of installations is not a condition on its own. Address missing access by granting access, not by creating a channel.

## 8. Rule acceptance

An independent reader uses this rule and the first case record to trace the path "Need → promise → Function → Module → deployed instance → observation → evidence" (criterion dated 14 November). In the terms of this rule, the last links mean that the Observation Result concerns the instance and serves as evidence for a named Statement. The path follows a graph rather than a single chain. The reader can trace each edge back to its source and date. The first case covers one IWE Installation in five Steps: list what is installed; record a prediction based on DP.ARCH.001 §18 as a Statement with the Strength "prediction"; check it through a test or a failure event; record the outcomes of comparing the layers; and make one Change and repeat the observation.

"Repeat after a Change" and "check a prediction" are separate achievements. A Change made as part of other work can support a before-and-after observation. Record the window, criterion, and Method together with the prediction. Submit the prediction through a Change request. The merge time is the recording time and must precede the start of the window. The Git author and committer dates do not provide independent confirmation on their own. Editing a prediction after its window starts creates a new record and does not count retroactively. The new window starts no earlier than the merge time of its Change request. Without a prediction recorded this way, the observation neither confirms nor refutes the prediction and does not substitute for checking it.

For full case acceptance, show both the Change and the repeat observation after it. Also show that the predicted effect was recorded in advance with a window, criterion, and Method, and that the comparison has an outcome. One observation can support both results if it meets both sets of conditions.

## 9. External mappings (for reference)

This section is for reference. The definitions in this rule are normative. External terms identify the closest analogies and do not establish equivalence. If an external term differs from a term in this rule, use the term in this rule. The review uses primary sources as of 23 November 2026 and marks what it does not verify.

| Term in this rule | Closest external term | Difference | Verification basis |
|---|---|---|---|
| agent | PROV-O: Agent | In PROV, an Agent bears responsibility for an activity, for the existence of an entity, or for another agent's activity. In this rule, an agent is a System that acts: a person, an AI agent, or a team. | PROV-O, W3C Recommendation of 30 April 2013, reviewed |
| Role | PROV-O: Role (via qualifiedAssociation and the hadRole property) | In PROV, a Role is the function of an entity or agent in relation to an activity, in the context of use, generation, association, or another relationship. In this rule, a Role is a Functional Position that exists even without an activity. | Same source |
| Method description | PROV-O: Plan (hadPlan property) | In PROV, a Plan is a set of intended Steps and a subtype of Entity. It is therefore a description. PROV does not distinguish the Method itself. | Same source |
| work | PROV-O: Activity | The terms are close. In this rule, work is an action a System performs using a Method over a period of time. | Same source |
| Observation Result | PROV-O: Entity | Entity is broader and does not distinguish the result from its Record Medium. This rule treats them as different subjects. | Same source |
| Module type description | SysML v2: definition | The terms are close. | OMG SysML 2.0, Part 1, formal/2026-03-02, §7.6.1, reviewed |
| Module Instance | SysML v2: usage — no match | A usage is a use of a definition in context. The specification does not call it a running program. The closest term for a specific instance is "individual usage" (§7.9.4), but the mapping is unverified. "Deployed as" is not the same as "usage of." | Same source |
| observation time; Statement validity period | NGSI-LD: observedAt; expiresAt | observedAt means "became valid or was observed" and combines two fields that this rule keeps separate. According to the standard, expiresAt (for entities and attributes, starting with version 1.9.1) concerns storage in the broker, not the fact itself. The reviewed provisions do not show a "valid from / valid to" pair. | ETSI GS CIM 009 V1.9.1 (2025-07), §§4.8 and 4.22, reviewed |
| permanent object identifier | AAS: shell id, asset globalAssetId | globalAssetId has multiplicity 0..1 but is required when partners exchange the shell and when specificAssetId is absent (constraint AASd-131). The reviewed provisions do not identify a Primary Registry for identity. This rule requires one. | IDTA-01001, Part 1, version 3.2 (July 2026), reviewed. The review covers id in the Identifiable class (multiplicity 1), but does not separately verify that the shell inherits it. |

**Candidates not included in the table.** ISO 23247-5:2026 (digital thread) is a candidate for the path "Need → … → evidence" (§8), and ISO 23247-6:2026 (digital twin composition) is a candidate for rebuilding the shared graph from Registries (§6, item 2). A mirror of the ISO catalog lists both as published as of 23 November 2026. The iso.org page does not open in response to the automated request, and the texts are paywalled and remain unread. The official catalog status and the meanings are therefore unverified. Neither counts as a verified mapping. ISO/IEC 30188:2026 ("Digital twin — Reference architecture") is a candidate for a general framework and also remains unverified. The ISO 23247 series, "Digital twin framework for manufacturing," applies to manufacturing.

**Shadow and twin.** External sources often do not distinguish a Digital Shadow from a Digital Twin. The acceptance criterion here makes the Distinction: without a prediction, its test, and a record of discrepancies, the collection is an inventory. An external term does not replace that criterion.

**Out of scope** (pilot decisions on 14 and 19 November): DTDL and Azure as the implementation, an NGSI-LD broker, a shared telemetry channel, and a separate graph store. Do not duplicate the terms from this rule in the Registry of Concepts and Kinds.

## 10. Diagrams

The relationship diagram uses Mermaid in the Pack text and derives from the Registries. Data follows the DP.ARCH.004 schemas (Method DP.METHOD.040). ECO.MAP.BIND.001 is the existing "Pack type ↔ table" mapping. Check its compatibility with the Identifier Map separately.

## 11. Maintenance

The pilot owns the rule. Review it when a new use of the rule arises or the relationship vocabulary changes. Log changes to the vocabulary at the end of this record.

## Open questions

- Aisystant and Community of Engineer-Managers twins: define the instance boundary, the practical question, the Primary Registry owners, and responsibility for the description once the condition for revisiting the decision is met (§3). Responsibility for the Registries of the other three subjects is settled. The agent maintains the Platform's Primary Registries.
- The name and direction of the "relates to a result" relationship follow the results board model.
- The criterion, window, and Method for checking the first case's prediction.

## What this record does not cover

The implementation of the store and data collection programs, specific identifiers, or figures and products for the current year.

