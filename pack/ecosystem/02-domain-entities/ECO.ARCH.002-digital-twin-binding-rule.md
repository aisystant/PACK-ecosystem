---
created: 2026-11-15
external_registries: []
id: ECO.ARCH.002
name: Digital Twin Binding Rule
name_en: Digital Twin Binding Rule
owner: pilot (the pilot made the decision on 14 November 2026 and approved revisions
  on 15 November 2026, 21 November 2026, and 23 November 2026)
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
summary: 'The records that make up a digital twin of any ecosystem subject and how
  they connect: the local meaning of "twin", the five subjects, record types, the
  relationship vocabulary from Need to evidence, recordkeeping rules, and acceptance.'
type: architecture
---

# Digital Twin Binding Rule

> **How to read this rule.** The rule specifies which records make up a digital twin of any ecosystem subject and how they connect. The same rule applies to all five twins. The ecosystem Pack contains the descriptions of the twins. The Platform Pack describes how the rule applies to the Platform and IWE (DP.ARCH.001 §11, §18). This rule does not specify implementations, collection programs, specific identifiers, or figures for the current year.

## 1. Purpose

A reviewer uses the twin to identify differences between what is intended, what is deployed, and what is observed for a specific promise and result. Architectural descriptions have their own acceptance criteria. The comparison informs acceptance but does not constitute acceptance on its own. Needs and promises define the development objective (document 2 and document 4, "Status by Need"). The results board tracks results and their stages. The twin replaces neither.

## 2. What a twin means in this rule

The term "digital twin" has several meanings. It can refer to a model, software, sensors, telemetry, a modelling Method, or the work of keeping a model up to date. This rule defines a local meaning without overriding other uses:

- A **digital twin of a subject** is a collection of descriptions of one named subject. It brings together assertions from three layers (§4) and observation results for a specific use: comparing what is intended with what actually happens.
- The programs that store, collect, and display these descriptions are Systems. The tables and files that contain the records are documents. Neither is a twin.
- The Platform store for a person's state (DP.ARCH.003; called a "digital twin" in DP.ARCH.001 §9.1) involves three distinct subjects: the programs that calculate and read the metrics are Systems; the table that contains the metrics is a document; and the metrics themselves are a description of the person. The metrics are one of the descriptions that make up the person's twin. The programs and the table are not the twin. In the Platform Pack, "twin" refers to this store. In this rule, it refers to the full collection of descriptions.

## 3. Five subjects

| Subject | Who maintains the primary Registries |
|---|---|
| Person | The maintainers of this pack (the pilot decided on 27 November 2026) |
| IWE installation | The maintainers of this pack (the pilot decided on 27 November 2026) |
| Platform | An agent (the pilot decided on 17 November 2026) |
| Aisystant | No maintainer assigned |
| Community of Engineer-Managers | No maintainer assigned |

The pilot deferred the Aisystant and Community of Engineer-Managers twins on 27 November 2026. For now, there are three twins: the person, the IWE installation, and the Platform. Revisit the deferred twins once the pilot grants full acceptance for the first case (§8). Then consider a narrowly scoped twin for one Role that already has a Registry. It answers one question: "Role → who performs it → what did they actually do?" Before describing the twin, define the instance boundary, the practical question, the owners of the primary Registries, and who maintains the description. Lists of organizational Roles and promises do not constitute a twin on their own. The "payment → subscription → access" path is an end-to-end test case, not a separate twin.

## 4. Record types

**Object.** Record a persistent local identifier, the kind from the kind Registry, and the authoritative Registry for the object's identity. The Role that maintains this Registry decides whether two references point to the same object.

If the expected authoritative Registry has no matching record, create a temporary reference using `local:` in the case record to point to the observed object. This reference is not an identifier in the primary Registry and does not establish identity. Record the expected Registry, its owner, the basis for the search, and a specific review deadline. The Registry owner creates the missing record after receiving a note about the incomplete chain. Once the record exists, record its address, the basis for matching it to the object, and the event that retires the temporary reference. Until then, the path through the object is incomplete. The absence of a record does not prove the absence of the object.

**Assertion.** An assertion describes an object or a relationship between two objects. Record the layer (intended / deployed / observed), the force if the wording sets an objective, prediction, or applicability condition, the value, the source record address (Registry code, record identifier, and revision or extraction date), the recording date, and the validity period. Either end of the validity period can be open. The layer is a property of the assertion, not the object. Record each relationship in the vocabulary (§5) as an assertion so that every link has a source and a date.

**Configuration fact.** Leave the force field blank for a confirmed description of what is deployed. The record must identify the instance, the version or revision of the deployed Configuration, the source address, the recording time, and the validity period. The period can have an open end. If these details are insufficient, the fact remains pending confirmation. For example, a record about an installed Module points to the Configuration version of a specific installation. Record a prediction about the next Module launch separately and check it against the observation result. The decision of 18 December 2026 applied this rule to Configuration facts, including the "is installed on" relationship.

Each relationship has a confirmation status: "confirmed" or "candidate". If a promise concerns a description rather than the operation of a Module, record the "requires" relationship to a function as a candidate for review. The author of a candidate does not confirm their own relationship. If the author also owns the description, a second agent confirms the relationship by default. Involve the pilot if a dispute arises. The pilot resolves disputes about how to apply the rule but does not replace the authoritative record. The owner enters the confirmed relationship in their Registry with the date, the basis for confirmation, and who confirmed it. Keep the independent reviewer's decision with a link to the Registry record. A candidate does not count toward a complete acceptance path.

**Observation result.** This is a description produced by observation work such as reading a log, collecting telemetry, or running a test. Record the object it concerns, the time, a reference to the deployed-layer assertion that describes the Configuration in effect during the observation, and the address of the medium. The observation work, its result, and the medium are distinct subjects. The presence of a medium proves nothing on its own.

**Comparison outcome.** Compare the specific wording of an intended- or deployed-layer assertion with an observation result about the same identified object. The record contains references to the wording being compared, the criterion, the window, the observation Method and owner, the promise, and, if there is a discrepancy, the identifier of the result on the results board. Until the results board format is agreed, use a free-form reference and mark the format as pending. The outcomes are "matches", "discrepancy", "no data", and "not comparable".

- "Matches": The observation concerns the same instance, falls within the window, and matches the assertion in both outcome and consequence.
- "Discrepancy": The conditions are comparable, but the outcome or consequence differs. If the prediction condition occurs under confirmed coverage but the predicted outcome does not occur, record a discrepancy.
- "No data": Under the recorded Method, the source exists and its recording start time is known, but it does not cover the required period. This includes time before logging starts. This outcome is not an event, a confirmation, or a refutation.
- "Not comparable": The comparison is not possible because the prediction condition does not occur, the log or Configuration version is missing, the required indicator is absent, or the conditions differ.

First, check that the chain of objects and relationships is complete. If it is incomplete, do not assign an outcome. Leave the case in the "comparison incomplete" state and identify the missing link. This is not a fifth outcome. Record any mismatch in the description as a finding, not as a "discrepancy" outcome. A missing log or missing data does not make the chain of objects and relationships incomplete. Assign an outcome under the rules above. Next, check source coverage using the recorded Method and with the observation owner, then assign the outcome. How to respond to a discrepancy is a separate decision that this rule does not govern.

The outcome applies to a specific comparison. Evidence strength is a separate field in the conclusion about the wording of a prediction. It does not replace the required polarity, scope, or time window of the evidence relationship (§4). One independent event "limits" the prediction. Two or more independent events with the same outcome in the window "confirm" or "refute" it. Zero events produce no evidence. If outcomes are mixed, record each event with its own outcome and the strength "limits". The set does not "confirm" or "refute" the prediction. Independent events are distinct occurrences observed separately in time or through separate sources. Separate records of the same occurrence are not independent. Occurrences with the same cause can be independent if they are distinct and observed separately. The observation owner records the basis for independence. If independence is not established, count the events as one. A prediction criterion set before the window starts can require stronger evidence for acceptance, but it cannot lower the required event count.

**Identifier map.** Use the map only to establish that two identifiers refer to the same object. Record the two Registries, the two identifiers, the criterion for identifying the same object, the basis for the match, the source, and the validity period. The outcome can be "not established". Preserve ambiguity rather than resolving it silently. Keep the mapping history here, not in a field on the object. A mapping between different objects, such as "Pack type ↔ table", is not an identifier map.

**Evidence is a relationship, not a record type.** An observation result or another description serves as evidence for a specific assertion. The relationship requires polarity (confirms / refutes / limits), scope, and a time window. Without any one of these, the evidence does not count.

## 5. Relationship vocabulary

A Module in the intended layer describes a kind of program. The same description applies across all sites. A Module instance is a program running at a specific site, so it is a System. The "is deployed as" relationship connects the description of the kind to an instance. It does not mean "is part of". A function describes the behavior needed to deliver a promise. Only a System, such as a Module instance, performs it. The relationship between a function and a Module is a many-to-many assignment, not an identity. The "is supported by" relationship means the function improves the reliability or availability of the promised result, but the function is not necessary to produce it. The pilot decided on 21 November 2026 that "is supported by" does not replace "requires".

| Relationship | From | To |
|---|---|---|
| satisfies | promise | Need |
| requires | promise | function |
| is supported by | promise | function |
| is assigned to | function | Module |
| is deployed as | Module | Module instance |
| performs | Module instance | function |
| concerns | observation result | Module instance |
| is recorded on | observation result | medium |
| serves as evidence for (confirms / refutes / limits) | observation result or another description | assertion |
| relates to result | comparison outcome (discrepancy) | result on the results board (name and direction follow the board model) |

Additional data relationships follow the DP.ARCH.004 schemas: stores, reads, and writes are three separate relationships. In the intended layer, assertions describe the Module. In the deployed layer, assertions describe the instance. An observation result records actual data access.

```mermaid
flowchart LR
  P[promise] -- satisfies --> N[Need]
  P -- requires --> F[function]
  P -. is supported by .-> F
  F -- is assigned to --> M[Module]
  M -- is deployed as --> I[Module instance]
  I -- performs --> F
  O[observation result] -- concerns --> I
  O -- is recorded on --> C[medium]
  O -. serves as evidence for .-> S[assertion]
  X[comparison outcome: discrepancy] -- relates to result --> R[result on the results board]
  I -. stores / reads / writes .-> D[data]
```

## 6. Recordkeeping rules

1. Change a record about a subject only in its authoritative Registry. The twin contains a stable reference to the record, not a copy. The Role that maintains the Registry for an object's identity does not automatically own the assertions or observation results about it.
2. Rebuild the shared graph from the Registries. The graph is never an authoritative source.
3. Do not set up a separate graph store until you answer the first case, which covers one IWE installation, manually using the existing Registries.
4. For a person's twin, record the basis for processing and the scope of access. Check data security before implementation.

## 7. How a discrepancy reaches the results board

If the comparison outcome is a discrepancy, link it to the promise and to the result on the results board. Record "not comparable" outcomes too. They indicate a missing prerequisite for comparison, not a match. Agree on the row format with the Role that maintains the results board. This rule specifies only the Requirement.

### 7.1. Observation cost and channel

For each case, record when the comparison starts and ends, the agent's total working time, the sources, access attempts, any pilot intervention, and the reason for any delay. Record time spent waiting for access or a response separately. Do not add it to the agent's working time. On 19 November 2026, the pilot set a threshold of one hour of agent work per case. Exceeding it calls for investigating the cause. It does not automatically justify a new channel.

The pilot decided on 19 November 2026 not to create a shared telemetry channel. Revisit that decision if documented attempts to compare local logs show that required events are lost or that their timestamps do not allow the recorded prediction to be checked. If events are lost, first extend retention or export the log. If the same type of failure occurs in a second case, raise it with the pilot. The number of installations is not a sufficient condition. If access is missing, grant access rather than creating a channel.

## 8. Acceptance of the rule

Using the rule and the first case record, an independent reader can follow the path "Need → promise → function → Module → deployed instance → observation → evidence". In this rule's terms, the final links mean that an observation result concerns the instance and serves as evidence for a named assertion. The path traverses a graph rather than a single chain. The reader can trace every edge to its source and date. The first case covers one IWE installation in five steps: record the installation's components; record a prediction under DP.ARCH.001 §18 as an assertion with the force "prediction"; check it through a test or a failure event; record the outcomes of comparing the layers; and make one Change and repeat the observation.

"Repeat observation after a Change" and "check a prediction" are distinct achievements. A Change made in other work can support a before-and-after observation. The prediction record includes the window, criterion, and Method. Record the prediction through a change request. The merge time is the recording time, and it must precede the start of the window. The author and committer timestamps in git do not provide independent confirmation on their own. An edit to the prediction after the window starts creates a new record and does not count retroactively. The new record's window starts no earlier than the merge of its request. Without a prediction recorded in this way, an observation neither confirms nor refutes the prediction and cannot substitute for checking it.

Full acceptance of the case requires both a Change with a repeat observation after it and a prediction of the effect recorded in advance, with a window, criterion, Method, and comparison outcome. The same observation can support both results if it meets both sets of conditions.

## 9. External comparisons (for reference)

The definitions in this rule are normative. The external terms below are the closest analogies, not equivalents. If an external term differs from a term in this rule, use the rule's term. The comparison used primary sources on 23 November 2026. The table notes what remains unverified.

| Term in this rule | Closest external term | Difference | Source checked |
|---|---|---|---|
| agent | PROV-O: Agent | In PROV, an agent bears responsibility for work, for the existence of an entity, or for another agent's activity. Here, an agent is a System that acts: a person, an AI agent, or a team. | PROV-O, W3C Recommendation of 30 April 2013 |
| Role | PROV-O: Role (through qualifiedAssociation and the hadRole property) | In PROV, a Role is the function of an entity or agent in relation to work, in the context of usage, generation, association, or another relationship. Here, a Role is a Functional Position that exists independently of any specific work. | Same source |
| Method description | PROV-O: Plan (hadPlan property) | A PROV Plan is a set of intended steps and a subtype of Entity, so it is a description. PROV does not distinguish the Method itself. | Same source |
| work | PROV-O: Activity | Close. Here, work is a System's action using a Method over a period. | Same source |
| observation result | PROV-O: Entity | Entity is broader and does not distinguish the result from its medium. Here, they are distinct subjects. | Same source |
| description of a Module kind | SysML v2: definition | Close. | OMG SysML 2.0, Part 1, formal/2026-03-02, §7.6.1 |
| Module instance | SysML v2: usage — not equivalent | A usage is the use of a definition in context. The specification does not call it a running program. An individual usage (§7.9.4) is the closest term for a specific instance, but that comparison is unverified. "Is deployed as" does not mean "usage of". | Same source |
| observation time; assertion validity period | NGSI-LD: observedAt; expiresAt | observedAt means "became valid or was observed" and combines two fields that this rule keeps separate. expiresAt, which applies to entities and attributes as of version 1.9.1, concerns retention in the broker rather than the fact itself. The provisions reviewed do not specify a pair of fields for "valid from" and "valid through". | ETSI GS CIM 009 V1.9.1 (July 2025), §§4.8 and 4.22 |
| persistent object identifier | AAS: shell id, asset globalAssetId | globalAssetId has cardinality 0..1, but it is required when partners exchange the shell and no specificAssetId exists (constraint AASd-131). The provisions reviewed do not specify an authoritative identity Registry. This rule requires one. | IDTA-01001, Part 1, version 3.2 (July 2026). The Identifiable class specifies id with cardinality 1. Whether the shell inherits it was not checked separately. |

**Other candidates.** ISO 23247-5:2026 (digital thread) is a candidate for the relationship path "Need → … → evidence" (§8). ISO 23247-6:2026 (digital twin composition) is a candidate for rebuilding the shared graph from Registries (§6, item 2). An ISO catalog mirror listed both as published on 23 November 2026. The official catalog page did not respond to an automated request, and the texts are paywalled and were not reviewed. Their official publication status and meanings remain unverified, so this rule does not treat them as matches. ISO/IEC 30188:2026 ("Digital twin — Reference architecture") is a possible general framework, also unverified. The ISO 23247 series, "Digital twin framework for manufacturing", applies to manufacturing.

**Shadow and twin.** External sources often do not distinguish a digital shadow from a digital twin. This rule draws the distinction through its acceptance criterion: without a prediction, a check, and a record of discrepancies, the result is an inventory. External terminology does not override this criterion.

**Excluded options.** On 14 November 2026 and 19 November 2026, the pilot ruled out DTDL and Azure as implementation choices, an NGSI-LD broker, a shared telemetry channel, and a separate graph store. Do not duplicate terms from this rule in the Registry of concepts and kinds.

## 10. Diagrams

Draw the relationship view in Mermaid in the Pack. Derive it from the Registries. Use the DP.ARCH.004 schemas for data (Method DP.METHOD.040). ECO.MAP.BIND.001 is the existing "Pack type ↔ table" mapping. Check its compatibility with the identifier map separately.

## 11. Maintenance

The pilot owns the rule. Review it when it has a new application or when the relationship vocabulary changes. Log changes to the vocabulary at the end of this record.

## Open questions

- Aisystant and Community of Engineer-Managers twins: after the condition in §3 is met, define the instance boundary, the practical question, the primary Registry owners, and who maintains the description. For the other three subjects, Registry responsibilities are set: the maintainers of this pack handle the person and IWE installation Registries, and an agent handles the Platform Registries.
- The name and direction of the "relates to result" relationship follow the results board model.
- The criterion, window, and Method for checking the first case's prediction remain open.

## What this record does not contain

Storage and collection software implementations, specific identifiers, or figures and products for the current year.

