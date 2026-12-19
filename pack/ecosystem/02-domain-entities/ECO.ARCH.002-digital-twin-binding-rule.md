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
source: '14 November 2026: C.30.AD.BA:2.4, SYSE.7'
status: active
summary: Defines the records that make up the digital twin of any ecosystem subject
  and how they connect. Covers the local meaning of "digital twin", the five subjects,
  record types, relationships from Need to evidence, recording rules, and acceptance.
type: architecture
---

# Digital Twin Binding Rule

> **How to read this rule.** This rule defines the records that make up the digital twin of any ecosystem subject and how they connect. It applies to all five twins. The ecosystem pack contains the descriptions of the twins. The Platform pack explains how the rule applies to the Platform and IWE (DP.ARCH.001 §11, §18). This rule does not specify implementations, data collection programs, specific identifiers, or current-year figures.

## 1. Purpose

For a specific promise and result, the twin lets a reviewer see where the intended, deployed, and observed states differ. Architecture descriptions have their own acceptance criteria. Reviewers use the comparison as one source of evidence, but the comparison alone does not constitute acceptance. Needs and promises define the development objective (document 2 and document 4, "Status by Need"). The Results Board tracks results and their stages. The twin does not replace these documents or the board.

## 2. What a twin means in this rule

The term "digital twin" can refer to a model, a program, sensors, telemetry, a modelling Method, or the work of updating a twin. This rule defines the term locally without overriding other uses:
- **Digital twin of a subject** — a collection of descriptions of one named subject. It combines statements from three layers (§4) with observation results for a specific purpose: comparing what is intended with what actually happens.
- Programs that store, collect, and display these descriptions are Systems. Tables and files that hold the records are documents. Neither is the twin.
- The Platform store for a person's state (DP.ARCH.003, called a "digital twin" in DP.ARCH.001 §9.1) has three distinct parts: the programs that calculate and read the indicators are Systems; the table that stores them is a document; and the indicators themselves describe the person. The indicators form one of the descriptions that make up the person's twin. The programs and table are not the twin. In the Platform pack, "twin" refers to the store. In this rule, it refers to the full collection of descriptions.

## 3. Five subjects

| Subject | Who maintains the primary Registries |
|---|---|
| Person | The maintainers of this pack (pilot decision on 27 November 2026) |
| IWE installation | The maintainers of this pack (pilot decision on 27 November 2026) |
| Platform | An agent (pilot decision on 17 November 2026) |
| Aisystant | No maintainer assigned |
| Community of Engineer-Managers | No maintainer assigned |

The pilot deferred the Aisystant and Community of Engineer-Managers twins on 27 November 2026. For now, there are three twins: the person, the IWE installation, and the Platform. Revisit the deferred twins once the pilot grants full acceptance to the first case (§8). Then consider a narrowly scoped twin for one Role that already has a Registry. It answers one question: "What is the Role, who performs it, and what did they actually do?" Before describing such a twin, define the instance boundary and the practical question. Identify the owners of the primary Registries, and have the maintainers of this pack maintain the description. Coordinate this work within the existing process. Lists of an organization's Roles and promises do not constitute a twin. The "payment → subscription → access" path is an end-to-end verification case, not a separate twin.

## 4. Record types

**Object.** Record a persistent local identifier, the kind from the kind Registry, and the Registry that serves as the authoritative source for the object's identity. The Role that maintains this Registry decides whether two references identify the same object.

If you cannot find a record in the expected authoritative Registry, create a temporary `local:` reference to the observed object in the case record. This reference is not an identifier in the primary Registry and does not establish identity. Record the expected Registry, its owner, the basis for the search, and a specific review deadline. When the Registry owner receives a report of the incomplete chain, they create the missing record. Once the record exists, record its address, the basis for the match, and the event that retires the temporary reference. Until then, the path through the object remains incomplete. A missing record does not prove that the object does not exist.

**Statement.** A statement describes an object or a relationship between two objects. Its fields are: layer (intended / deployed / observed); Strength, when the wording specifies an objective, prediction, or applicability condition; value; source record address (Registry code, record identifier, and revision or extraction date); recording date; and validity period (either boundary may be open). The layer belongs to the statement, not to the object. Record every relationship in the relationship vocabulary (§5) as a statement, so every link has a source and a date.

**Configuration fact.** Leave the Strength field blank for a confirmed description of what is deployed. The record must identify the instance, the version or revision of the deployed Configuration, the source address, the recording time, and the validity period. Either boundary of the period may be open. If these details are insufficient, the fact remains pending confirmation. For example, a record of an installed Module points to the Configuration version of the specific installation. Record a prediction about the Module's next run separately and check it against the observation result. This rule applies to Configuration facts, including the "installed on" relationship. That application was confirmed on 18 December 2026.

Each relationship has a confirmation status: "confirmed" or "candidate". If a promise concerns a description rather than the operation of a Module, record a "requires" relationship to a function as a candidate for review. Authors cannot confirm their own candidates. If the author also owns the description, a second agent confirms the relationship by default. Bring in the pilot if there is a dispute. The pilot resolves disputes about how to apply the rule but does not replace the authoritative record. The owner records the confirmed relationship in their Registry, with the date, the basis for confirmation, and who confirmed it. Keep the independent reviewer's decision with a link to the Registry record. A candidate does not count toward a complete acceptance path.

**Observation result.** Record the description that an observation produces, whether by reading a log, collecting telemetry, or running a test. Include the object, the time, a link to the deployed-layer statement that describes the Configuration at the time of observation, and the address of the record medium. The act of observing, its result, and the medium that holds it are distinct. The existence of the medium alone proves nothing.

**Comparison result.** Compare the exact wording of an intended- or deployed-layer statement with an observation result for the same identified object. Record links to the items being compared, the criterion, the time window, the observation Method and owner, the promise, and, if there is a discrepancy, the result identifier on the Results Board. Until the board's maintainers agree on a format, use a free-form link and mark the format as pending. The outcomes are "matches", "discrepancy", "no data", and "not comparable".

- "Matches" — the observation applies to the same instance, falls within the time window, and matches the statement in both outcome and consequence.
- "Discrepancy" — the conditions are comparable, but the outcome or consequence differs. If the prediction's condition occurs under confirmed observation coverage but the predicted outcome does not occur, record a discrepancy.
- "No data" — the source specified by the recorded Method exists and its start date is known, but it does not cover the required period. This includes time before logging began. No data is not an event and neither confirms nor refutes the statement.
- "Not comparable" — the comparison cannot be made. The prediction's condition did not occur, the log or Configuration version is missing, the required observation field is missing, or the conditions differ.

First check that the chain of objects and relationships is complete. If it is incomplete, do not assign an outcome. Leave the case in the "comparison incomplete" state and identify the missing link. This is not a fifth outcome. Record any mismatch in the description as a review note, not as a "discrepancy" outcome. A missing log or missing data does not make the chain of objects and relationships incomplete. Assign an outcome using the rules above. Then use the recorded observation Method and work with the observation owner to check source coverage before assigning the outcome. How to respond to a discrepancy is a separate decision that this rule does not cover.

The outcome applies to a specific comparison. Evidence Strength is a separate field in the conclusion about the wording of a prediction. It does not replace the required polarity, scope, or time window of the evidence relationship (§4). One independent event "limits" the statement. Two or more independent events with the same outcome within the window "confirm" or "refute" it. Zero events provide no evidence. If outcomes are mixed, record each event with its own outcome and a Strength of "limits". The set as a whole neither confirms nor refutes the statement. Independent events are separate occurrences observed at different times or through separate sources. Multiple records of the same occurrence are not independent. Occurrences with the same cause can be independent if they are distinct and observed separately. The observation owner records the basis for independence. If independence is not established, count the events as one. A criterion set for a specific prediction before the window opens may require stronger evidence for acceptance, but it cannot lower this event-count requirement.

**Identifier Map.** Use this map only to establish the identity of a single object. Record two Registries, two identifiers, the "same object" criterion, the basis for the match, the source, and the validity period. The outcome can be "not established". Preserve ambiguity rather than resolving it silently. Keep the history of identifier matches in this map, not in the object record. A mapping between different objects, such as "Pack type ↔ table", is not an Identifier Map.

**Evidence is a relationship, not a record type.** An observation result or another description serves as evidence for a specific statement. The relationship requires polarity (confirms / refutes / limits), scope, and a time window. Without all three, the evidence does not count.

## 5. Relationship vocabulary

A Module in the intended layer is a description of a kind of program. The same description applies across all sites. A Module instance is a program running at a specific site and is a System. The "deployed as" relationship connects the kind description to the instance. It does not mean "is part of". A function describes the behavior required to fulfill a promise. Only a System, in this case a Module instance, performs it. A function-to-Module relationship is a many-to-many assignment, not an identity match. "Supported by" means a function makes the promised result more reliable or available, but is not necessary to produce it. This relationship does not replace "requires" (pilot decision on 21 November 2026).

| Relationship | From | To |
|---|---|---|
| satisfies | promise | Need |
| requires | promise | function |
| supported by | promise | function |
| assigned to | function | Module |
| deployed as | Module | Module instance |
| performs | Module instance | function |
| relates to | observation result | Module instance |
| recorded on | observation result | record medium |
| used as evidence for (confirms / refutes / limits) | observation result or other description | statement |
| relates to result | comparison result (discrepancy) | result on the Results Board (the board model defines the name and direction) |

Additional relationships to data (see the schemas in DP.ARCH.004) are "stores", "reads", and "writes". These are three distinct relationships. Intended-layer statements apply them to a Module. Deployed-layer statements apply them to an instance. An observation result records actual data access.

```mermaid
flowchart LR
  P[promise] -- satisfies --> N[Need]
  P -- requires --> F[function]
  P -. supported by .-> F
  F -- assigned to --> M[Module]
  M -- deployed as --> I[Module instance]
  I -- performs --> F
  O[observation result] -- relates to --> I
  O -- recorded on --> C[record medium]
  O -. used as evidence for .-> S[statement]
  X[comparison result: discrepancy] -- relates to result --> R[result on the Results Board]
  I -. stores / reads / writes .-> D[data]
```

## 6. Recording rules

1. Change a subject's record only in its authoritative Registry. The twin contains a stable link to the record, not a copy. The Role that maintains the object's identity Registry does not automatically own statements or observation results about that object.
2. Rebuild the shared graph from the Registries. The graph is never an authoritative source.
3. Do not create a separate graph store until the team completes the first case manually for one IWE installation using the existing Registries.
4. For a person's twin, record the basis for processing the data and the scope of access. Review data security before implementation.

## 7. How a discrepancy reaches the board

If a comparison finds a discrepancy, link the comparison result to the promise and to a result on the Results Board. Record "not comparable" outcomes too: they indicate a missing premise, not a match. Agree on the board row format with the Role that maintains it. This rule specifies only what must be recorded.

### 7.1. Observation cost and channel

For each case, record the start and end of the comparison, total agent work time, sources, access attempts, pilot intervention, and reasons for any delays. Record time spent waiting for access or a response separately. Do not count it as agent work time. The pilot set a threshold of one hour of agent work per case on 19 November 2026. If a case exceeds the threshold, investigate why. This does not automatically justify a new channel.

The pilot decided on 19 November 2026 not to create a shared telemetry channel. Revisit that decision if documented attempts to compare local logs show that the required events are lost or that their timestamps cannot support a check of the recorded prediction. If events are lost, first extend retention or export the log. If the same type of failure occurs in a second case, bring it to the pilot. The number of installations alone does not trigger a review. If access is missing, grant access rather than creating a channel.

## 8. Acceptance of the rule

An independent reader uses this rule and the first case record to follow the path "Need → promise → function → Module → deployed instance → observation → evidence". In the terminology of this rule, the last links mean that the observation result relates to the instance and serves as evidence for a named statement. The path runs through the graph, not through a single chain. The reader can trace every edge back to its source and date. The first case covers one IWE installation and has five Steps: list what is installed; record a statement based on DP.ARCH.001 §18 with a Strength of "prediction"; check it using a test or a failure event; record the results of comparing the layers; and make one Change and observe again.

"Observe again after a Change" and "check a prediction" are separate achievements. A Change from other work can support a before-and-after observation. The prediction record includes the time window, criterion, and Method. Record the prediction through a change request. The merge time is the recording time and must precede the start of the window. Git author and committer dates do not provide independent confirmation on their own. Editing a prediction after the window opens creates a new record and does not count retroactively. The new window starts no earlier than the merge time of the new request. Without a prediction recorded this way, an observation neither confirms nor refutes the prediction and cannot substitute for checking it.

For full acceptance of a case, show both the Change with a follow-up observation and a prediction of the effect recorded in advance. Include the window, criterion, Method, and comparison result. The same observation can serve both purposes if it meets both sets of conditions.

## 9. External analogues (for reference)

The definitions in this rule are authoritative. The external terms are the closest analogues, not exact equivalents. If an external term differs from a term in this rule, use this rule's definition. The review checked primary sources on 23 November 2026. The table notes what the review did not verify.

| Term in this rule | Closest external term | Difference | Source checked |
|---|---|---|---|
| agent | PROV-O: Agent | In PROV, an agent bears responsibility for an activity, the existence of an entity, or another agent's activity. In this rule, an agent is a System that acts: a person, an AI agent, or a team. | PROV-O, W3C Recommendation of 30 April 2013 |
| Role | PROV-O: Role (through qualifiedAssociation and the hadRole property) | In PROV, a role is the function of an entity or agent in relation to an activity, for example in usage, generation, or association. In this rule, a Role is a Functional Position that exists independently of a specific activity. | Same source |
| Method description | PROV-O: Plan (hadPlan property) | A PROV Plan is a set of intended steps and a subtype of Entity, so it is a description. PROV does not distinguish the Method itself. | Same source |
| work | PROV-O: Activity | Close. In this rule, work is an action a System performs according to a Method over a period of time. | Same source |
| observation result | PROV-O: Entity | Entity is broader and does not distinguish a result from its record medium. This rule treats them as distinct. | Same source |
| description of a Module kind | SysML v2: definition | Close. | OMG SysML 2.0, Part 1, formal/2026-03-02, §7.6.1 |
| Module instance | SysML v2: usage — not equivalent | A usage uses a definition in context. The specification does not define it as a running program. The closest term for a specific instance is individual usage (§7.9.4), but the review did not verify that comparison. "Deployed as" does not mean "usage of". | Same source |
| observation time; statement validity period | NGSI-LD: observedAt; expiresAt | observedAt means "became valid or was observed", combining two fields that this rule keeps separate. The standard defines expiresAt for entities and attributes, as of version 1.9.1, in terms of broker retention rather than the validity of the fact itself. The review found no "valid from / valid until" pair in the clauses it checked. | ETSI GS CIM 009 V1.9.1 (July 2025), §§4.8 and 4.22 |
| persistent object identifier | AAS: shell id, asset globalAssetId | globalAssetId has multiplicity 0..1, but is required when partners exchange the shell and there is no specificAssetId (constraint AASd-131). The review found no authoritative identity Registry in the provisions it checked. This rule requires one. | IDTA-01001, Part 1, version 3.2 (July 2026). The review checked id in the Identifiable class (multiplicity 1) but did not separately verify that the shell inherits it. |

**Candidates not included in the table.** ISO 23247-5:2026 (digital thread) is a candidate analogue for the "Need → … → evidence" path (§8). ISO 23247-6:2026 (digital twin composition) is a candidate analogue for rebuilding the shared graph from Registries (§6, item 2). An ISO catalog mirror listed both as published on 23 November 2026. The automated request to iso.org failed, and the review did not access the paywalled texts. The official catalog status and the meaning of the terms remain unverified, so neither counts as an established analogue. ISO/IEC 30188:2026 ("Digital twin — Reference architecture") is a candidate for the general framework, also unverified. The ISO 23247 series, "Digital twin framework for manufacturing", applies to manufacturing.

**Digital shadow and digital twin.** External sources often do not distinguish a digital shadow from a digital twin. This rule uses the first-case acceptance criteria to draw the distinction: without a prediction, a check, and a record of discrepancies, the description is an inventory. External terminology does not override that criterion.

**Out of scope** (pilot decisions on 14 November 2026 and 19 November 2026): an implementation using DTDL and Azure, an NGSI-LD broker, a shared telemetry channel, and a separate graph store. Do not duplicate the terms from this rule in the Registry of concepts and kinds.

## 10. Diagrams

Use Mermaid to show relationships in the pack. Derive these views from the Registries. Data follows the schemas in DP.ARCH.004 (Method DP.METHOD.040). ECO.MAP.BIND.001 is the existing "Pack type ↔ table" mapping. Check its compatibility with the Identifier Map separately.

## 11. Maintenance

The pilot owns this rule. Review it when it gains a new application or when the relationship vocabulary changes. Log changes to the vocabulary at the end of this record.

## Open questions

- Aisystant and Community of Engineer-Managers twins: define the instance boundaries, practical questions, and primary Registry owners once the condition for revisiting these twins is met (§3). Have the maintainers of this pack maintain the descriptions. For the other three subjects, the maintainers of this pack maintain the primary Registries for the person and the IWE installation, and an agent maintains the Platform Registries.
- The name and direction of the "relates to result" relationship follow the Results Board model.
- The criterion, window, and Method for checking the first case's prediction remain open.

## What this record does not cover

Storage and data collection implementations, specific identifiers, and current-year figures or products.

