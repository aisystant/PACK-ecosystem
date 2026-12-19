---
created: 2026-11-15
external_registries: []
id: ECO.ARCH.002
name: Digital Twin Binding Rule
name_en: Digital Twin Binding Rule
owner: Pilot (decision on 14 November 2026; revisions approved on 15 November 2026,
  21 November 2026, and 23 November 2026)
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
summary: 'Which records make up the Digital Twin of any ecosystem subject and how
  they connect: the local meaning of "twin", the five subjects, record types, relationships
  from Need to evidence, recording rules, and acceptance.'
type: architecture
---

# Digital Twin Binding Rule

> **How to read this rule.** The rule defines which records make up the twin of any ecosystem subject and how they connect. The same rule applies to all five twins. The ecosystem Pack holds the descriptions of the twins. The Platform Pack covers how the rule applies to the Platform and IWE (DP.ARCH.001 §11, §18). This rule does not specify implementations, data collection programs, concrete identifiers, or current-year figures.

## 1. Purpose

A reviewer uses the twin to see where what is intended, deployed, and observed differs for a specific promise and result. Architectural descriptions have their own acceptance criteria. The reviewer uses this comparison as one source of evidence, but the comparison itself does not constitute acceptance. Needs and promises set the development goals (Document 2 and Document 4, "Status by Need"). The Results Board tracks results and their stages. The twin does not replace them.

## 2. What a twin means in this rule

The term "Digital Twin" has several meanings. It can refer to a model, a program, sensors, telemetry, a modelling Method, or the work of updating a twin. This rule uses a local definition without replacing those other meanings:

- **Digital Twin of a subject** — a collection of descriptions of one named subject. It includes statements from three layers (§4) and observation results. The collection serves a specific purpose: comparing what is intended with what actually happens.
- The programs that store, collect, and display these descriptions are Systems. The tables and files that hold the records are documents. Neither is a twin.
- The Platform's store for a person's state (DP.ARCH.003, called a "Digital Twin" in DP.ARCH.001 §9.1) contains three distinct subjects. The programs that calculate and read the indicators are Systems. The table that holds the indicators is a document. The indicators themselves describe the person. They form one of the descriptions in the person's twin. The programs and the table do not. In the Platform Pack, "twin" means this store. In this rule, it means the whole collection of descriptions.

## 3. Five subjects

| Subject | Who maintains the source Registries |
|---|---|
| Person | The maintainers of this pack (the pilot decided on 27 November 2026) |
| IWE installation | The maintainers of this pack (the pilot decided on 27 November 2026) |
| Platform | Agent (the pilot decided on 17 November 2026) |
| Aisystant | No one assigned |
| Community of Engineer-Managers | No one assigned |

The pilot deferred the Aisystant and Community of Engineer-Managers twins on 27 November 2026. For now, there are three twins: person, IWE installation, and Platform. Revisit the deferred twins once the pilot grants full acceptance for the first case (§8). Then consider a narrow twin that answers one question for one Role with an existing Registry: "Role → who performs it → what did they actually do?" Before describing that twin, define the instance boundary, the practical question, the owners of the source Registries, and who maintains the description. Do not set up a separate coordination effort. Lists of organizational Roles and promises do not constitute a twin on their own. The path "payment → subscription → access" is an end-to-end verification case, not a separate twin.

## 4. Record types

**Object.** A stable local identifier, a kind from the kind Registry, and a source Registry for identity. The Role that maintains the identity Registry decides whether two references identify the same Object.

If the expected source Registry has no matching record, create a temporary `local:` reference to the observed Object in the case record. This reference is not an Object identifier in the source Registry and does not establish identity. Record the expected Registry, its owner, the basis for the lookup, and a specific date for reassessment. The Registry owner creates the missing record after receiving a note about the incomplete chain. When the record becomes available, record its address, the basis for the match, and the event that retires the temporary reference. Until then, the path through the Object is incomplete. A missing record does not prove that the Object is absent.

**Statement.** A statement describes an Object or a relationship between two Objects. Record the layer (intended / deployed / observed), the Strength when the wording sets a goal, a prediction, or a condition of applicability, and the value. Also record the source address (Registry code, record identifier, and revision or extraction date), the date recorded, and the validity period. Either end of the validity period may be open. The layer is a property of the statement, not of the Object. Record every relationship in the relationship vocabulary (§5) as a statement, so each link has a source and a date.

**Configuration Fact.** Leave the Strength field empty for a confirmed description of what is deployed. The record must identify the instance, the version or revision of the deployed Configuration, the source address, the time recorded, and the validity period. Either end of the period may be open. If these details are insufficient, the fact awaits confirmation. For example, a record about an installed Module refers to the Configuration version for a specific installation. Record a prediction about the Module's next run separately and verify it against an observation result. The decision of 18 December 2026 applied this rule to Configuration Facts, including the "is installed on" relationship.

A relationship has a confirmation status: "confirmed" or "candidate". If a promise concerns a description rather than the operation of a Module, record the "requires" relationship to a function as a candidate for review. The author of a candidate does not confirm their own relationship. If the author also owns the description, a second agent confirms the relationship by default. Involve the pilot if there is a dispute. The pilot resolves disputes about applying the rule but does not replace the source record. The owner records the confirmed relationship in their Registry, together with the date, the basis for confirmation, and who confirmed it. Keep the independent reviewer's decision with a link to the Registry record. A candidate does not count toward a complete acceptance path.

**Observation Result.** A description produced by observation work, such as reading a log, collecting telemetry, or running a test. Record the Object it concerns, the observation time, a link to the deployed-layer statement that describes the Configuration in use during the observation, and the address of the medium that holds the result. The observation work, its result, and the medium are distinct subjects. The existence of the medium proves nothing on its own.

**Comparison Outcome.** A comparison of the exact wording of an intended- or deployed-layer statement with an Observation Result about the same identified Object. The record links to the wording being compared and includes the criterion, window, Method, observation owner, and promise. For a discrepancy, it also includes the identifier of the result on the Results Board. Until the board format is agreed, use a free-form reference and mark it "format pending". The outcomes are "matches", "discrepancy", "no data", and "not comparable".

- "Matches" — the observation concerns the same instance, falls within the window, and matches the statement in both outcome and consequence.
- "Discrepancy" — the conditions are comparable, but the outcome or consequence differs. If the prediction's condition occurs under confirmed observation coverage and the predicted outcome does not occur, record a discrepancy.
- "No data" — the source specified by the recorded Method exists and its start date is known, but it does not cover the required period. This includes time before logging begins. This outcome is not an event and neither confirms nor refutes the statement.
- "Not comparable" — the comparison cannot be made. The prediction's condition does not occur, the log or Configuration version is missing, the required indicator is missing, or the conditions differ.

First check that the chain of Objects and relationships is complete. If it is incomplete, do not assign an outcome. Leave the case in the "comparison incomplete" state and identify the missing link. This is not a fifth outcome. Record any mismatch in the description as a review note, not as a "discrepancy" outcome. Missing logs or data do not make the chain of Objects and relationships incomplete. Assign an outcome for them using the rules above. Next, check the source's coverage using the recorded Method and observation owner, then assign the outcome. The response to a discrepancy is a separate decision that this rule does not define.

The outcome applies to a specific comparison. Evidential Strength is a separate field in the conclusion about a prediction. It does not replace the required polarity, scope, and time window of the evidence relationship (§4). One independent event "limits" the prediction. Two or more independent events with the same outcome within the window "confirm" or "refute" that prediction. Zero events provide no evidence. If outcomes are mixed, record each event with its own outcome and the Strength "limits". The set neither "confirms" nor "refutes" the prediction. Independent events are distinct incidents observed separately by time or source. Different records of the same incident are not independent. Incidents with the same cause can be independent if they occur separately and have separate observations. The observation owner records the basis for independence. If independence is not established, count the events as one. A prediction criterion set before the window opens may require stronger evidence for acceptance, but it cannot lower the required event count.

**Identifier Map.** The map records only the identity of a single Object. Record two Registries, two identifiers, the "same Object" criterion, the basis for the match, the source, and the validity period. The outcome may be "not established". Preserve ambiguity rather than resolving it silently. Keep the history of matches in the map, not in a field on the Object. A mapping between distinct Objects, such as "Pack type ↔ table", is not an Identifier Map.

**Evidence is a relationship, not a record type.** An Observation Result or another description serves as evidence for a specific statement. The relationship requires polarity (confirms / refutes / limits), scope, and a time window. If any of these is missing, the evidence does not count.

## 5. Relationship vocabulary

A Module in the intended layer describes a type of program across all sites. A Module instance is a program running at a specific site, and is a System. The "deploys as" relationship connects the type description to the instance. It does not mean "is part of". A function describes the behavior a promise calls for. Only a System (a Module instance) performs it. The relationship from a function to a Module is a many-to-many assignment, not an identity. The "is supported by" relationship means that a function improves the reliability or availability of the result promised but is not necessary to produce that result. It does not replace "requires". The pilot made this distinction on 21 November 2026.

| Relationship | From | To |
|---|---|---|
| satisfies | promise | Need |
| requires | promise | function |
| is supported by | promise | function |
| is assigned to | function | Module |
| deploys as | Module | Module instance |
| performs | Module instance | function |
| concerns | Observation Result | Module instance |
| is recorded on | Observation Result | medium |
| serves as evidence for (confirms / refutes / limits) | Observation Result or another description | statement |
| relates to result | Comparison Outcome (discrepancy) | result on the Results Board (name and direction follow the board model) |

Additional relationships to data follow the DP.ARCH.004 schemas: "stores", "reads", and "writes" are three distinct relationships. In the intended layer, statements assert them about the Module. In the deployed layer, statements assert them about the instance. An Observation Result records actual data access.

```mermaid
flowchart LR
  P[promise] -- satisfies --> N[Need]
  P -- requires --> F[function]
  P -. is supported by .-> F
  F -- is assigned to --> M[Module]
  M -- deploys as --> I[Module instance]
  I -- performs --> F
  O[Observation Result] -- concerns --> I
  O -- is recorded on --> C[medium]
  O -. serves as evidence for .-> S[statement]
  X[Comparison Outcome: discrepancy] -- relates to result --> R[result on the Results Board]
  I -. stores / reads / writes .-> D[data]
```

## 6. Recording rules

1. Change a subject record only in its source Registry. The twin holds a stable link to the record, not a copy. The Role that maintains an Object's identity Registry does not automatically own the statements and Observation Results about that Object.
2. Rebuild the shared graph from the Registries. The graph itself is not a source of truth.
3. Do not create a separate graph store until a reviewer can complete the first case manually for one IWE installation using the existing Registries.
4. For a person's twin, record the basis for processing and the scope of access. Verify data security before implementation.

## 7. How a discrepancy reaches the board

If the Comparison Outcome is a discrepancy, link it to the promise and a result on the Results Board. Also record "not comparable". It indicates a missing prerequisite, not a match. Agree on the board row format with the Role that maintains the board. This rule specifies only the Requirement.

### 7.1. Observation cost and channel

In each case record, log the start and end of the comparison, the agent's total working time, the sources, access attempts, any pilot intervention, and the reason for any delay. Log time spent waiting for access or a response separately. Do not include it in the agent's working time. The pilot set a threshold of one hour of agent work per case on 19 November 2026. Exceeding it prompts a review of the cause. It does not automatically justify a new channel.

The pilot decided on 19 November 2026 not to create a shared telemetry channel. Reconsider this decision if documented attempts to compare local logs show that required events are lost or that their timestamps cannot verify the recorded prediction. If events are lost, first extend retention or export the log. If the same type of failure occurs in a second case, take it to the pilot. The number of installations is not a trigger on its own. If access is missing, grant access rather than creating a channel.

## 8. Acceptance of the rule

Using this rule and the first case record, an independent reader traces the path "Need → promise → function → Module → deployed instance → observation → evidence". In this rule's terms, the final links mean that the Observation Result concerns the instance and serves as evidence for a named statement. The path runs through a graph rather than a single chain. The reader can recover the source and date for each edge. The first case covers one IWE installation in five Steps: record what is installed; record a prediction based on DP.ARCH.001 §18 as a statement with Strength "prediction"; check it using a test or a failure event; compare the layers and record the outcomes; make one Change and repeat the observation.

"Repeat after a Change" and "verify a prediction" are different achievements. A Change made as part of other work can support a before-and-after observation. Record the window, criterion, and Method together with the prediction. Record the prediction through a change request. Use the merge time as the recording time. It must precede the start of the window. Git author and committer dates do not provide independent confirmation on their own. Editing a prediction after the window starts creates a new record. Do not count it retroactively. The new window starts no earlier than the merge time of its change request. Without such a record, an observation neither confirms nor refutes the prediction and does not replace its verification.

Full acceptance of the case requires both a Change with a repeat observation after it and a prediction of the effect recorded in advance with its window, criterion, Method, and Comparison Outcome. One observation can serve both purposes if it meets both sets of conditions.

## 9. External mappings (for reference)

This section is for reference only. The definitions in this rule govern. The external terms are the closest analogues and do not establish identity. If an external term differs from this rule's term, use this rule's term. The comparison used primary sources on 23 November 2026. The table marks points that were not verified.

| Term in this rule | Closest external term | Difference | Source checked |
|---|---|---|---|
| agent | PROV-O: Agent | In PROV, an agent bears responsibility for an activity, the existence of an entity, or another agent's activity. Here, an agent is a System that acts: a person, an AI agent, or a team. | PROV-O, W3C Recommendation of 30 April 2013, reviewed |
| Role | PROV-O: Role (through qualifiedAssociation and the hadRole property) | In PROV, a Role is the function of an entity or agent in relation to an activity, in the context of usage, generation, association, or another relationship. Here, a Role is a Functional Position that exists even when no work takes place. | Same source |
| Method description | PROV-O: Plan (hadPlan property) | A PROV Plan is a set of intended Steps and a subtype of Entity, so it is a description. PROV does not distinguish the Method itself. | Same source |
| work | PROV-O: Activity | Close. Here, work is an action that a System carries out using a Method over a period. | Same source |
| Observation Result | PROV-O: Entity | Entity is broader and does not distinguish the result from the medium. Here, they are distinct subjects. | Same source |
| Module type description | SysML v2: definition | Close. | OMG SysML 2.0, Part 1, formal/2026-03-02, §7.6.1, reviewed |
| Module instance | SysML v2: usage — no match | A usage is the use of a definition in context. The specification does not describe it as a running program. The closest term for a specific instance is individual usage (§7.9.4), but that mapping was not verified. "Deploys as" is not the same as "usage of". | Same source |
| observation time; statement validity period | NGSI-LD: observedAt; expiresAt | observedAt means "became valid or was observed" and combines two fields that this rule keeps separate. Under the standard, expiresAt (for entities and attributes since version 1.9.1) concerns retention in the broker, not the fact itself. The reviewed provisions do not specify a valid-from/valid-to pair. | ETSI GS CIM 009 V1.9.1 (July 2025), §§4.8 and 4.22, reviewed |
| stable Object identifier | AAS: shell id, asset globalAssetId | globalAssetId has cardinality 0..1 but is required when partners exchange the shell and when specificAssetId is absent (constraint AASd-131). The reviewed provisions do not specify a source Registry for identity. This rule requires one. | IDTA-01001, Part 1, version 3.2 (July 2026), reviewed. The Identifiable class specifies id with cardinality 1. Whether the shell inherits it was not checked separately. |

**Candidates not included in the table.** ISO 23247-5:2026 (digital thread) is a candidate for the path "Need → … → evidence" (§8). ISO 23247-6:2026 (digital twin composition) is a candidate for rebuilding the shared graph from Registries (§6, item 2). An ISO catalog mirror listed both as published on 23 November 2026. An automated request did not retrieve the iso.org page, and the paywalled texts were not reviewed. The official catalog status and the semantics remain unverified, so neither counts as a mapping. ISO/IEC 30188:2026 ("Digital twin — Reference architecture") is a candidate for a general framework and also remains unverified. The ISO 23247 series, "Digital twin framework for manufacturing", applies to manufacturing.

**Shadow and twin.** External sources often do not distinguish a digital shadow from a Digital Twin. This rule uses the first-case acceptance criterion: without a prediction, a check, and a record of discrepancies, the result is an inventory. External terminology does not replace that criterion.

**Out of scope.** In decisions on 14 November 2026 and 19 November 2026, the pilot ruled out DTDL and Azure as the implementation, an NGSI-LD broker, a shared telemetry channel, and a separate graph store. Do not duplicate terms from this rule in the concept and kind Registry.

## 10. Diagrams

Show the relationships in Mermaid in the Pack. Derive the diagram from the Registries. Data follows the DP.ARCH.004 schemas (DP.METHOD.040). ECO.MAP.BIND.001 is an existing "Pack type ↔ table" mapping. Verify its compatibility with the Identifier Map separately.

## 11. Maintenance

The pilot owns the rule. Revisit it when a new use for the rule arises or the relationship vocabulary changes. Log changes to the vocabulary at the end of this record.

## Open questions

- Aisystant and Community of Engineer-Managers twins: define the instance boundary, the practical question, the owners of the source Registries, and who maintains each description once the condition for revisiting them is met (§3). The other three subjects already have Registry maintainers: the maintainers of this pack for the person and IWE installation, and an agent for the Platform.
- The name and direction of the "relates to result" relationship follow the Results Board model.
- The criterion, window, and Method for verifying the first case's prediction remain open.

## What this record does not include

Storage and data collection implementations, concrete identifiers, or current-year figures and products.

