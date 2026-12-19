---
created: 2026-11-15
external_registries: []
id: ECO.ARCH.002
name: Digital Twin Binding Rule
name_en: Digital Twin Binding Rule
owner: pilot (decision of 14 November 2026; revisions approved on 15 November 2026,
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
source: C.30.AD.BA:2.4, A.7, A.2.4, A.4, A.6.M, A.10, SYSE.7
status: active
summary: 'The records that make up the digital twin of any ecosystem subject and how
  they connect: the local meaning of "twin", the five subjects, record types, the
  relationship vocabulary from Need to evidence, recording rules, and acceptance criteria.'
type: architecture
---

# Digital Twin Binding Rule

> **How to read this document.** This rule specifies which records make up the twin of any ecosystem subject and how those records connect. It applies to all five twins. The ecosystem Pack contains the descriptions of the twins. The platform Pack explains how the rule applies to the Platform and IWE (DP.ARCH.001 §11, §18). This document does not cover implementations, data collection programs, specific identifiers, or current-year figures.

## 1. Purpose

The twin lets a reviewer see where what is intended, deployed, and observed differs for a specific promise and result. Architectural descriptions have their own acceptance criteria. The comparison informs acceptance but does not constitute acceptance on its own. Needs and promises define the development objective (document 2 and document 4, "Status by Need"). The results board tracks results and their stages. The twin does not replace these documents or the board.

## 2. What "twin" means in this rule

"Digital twin" can mean a model, a program, sensors, telemetry, a modelling Method, or the work of keeping a model up to date. This rule uses a local definition without ruling out other meanings:
- A **digital twin of a subject** is a collection of descriptions of one named subject: assertions across three layers (§4) and observation results. The collection serves a named use: comparing what is intended with what actually happens.
- Programs that store, collect, and display these descriptions are systems. Tables and files that contain records are documents. Neither the systems nor the documents are the twin.
- The store for a person's state on the Platform (DP.ARCH.003, called a "digital twin" in DP.ARCH.001 §9.1) contains three distinct things. The programs that calculate and read the indicators are systems. The table that holds the indicators is a document. The indicators themselves describe the person. They are one of the descriptions that make up the person's twin. The programs and the table are not the twin. In the platform Pack, "twin" refers to this store; in this rule, it refers to the full collection of descriptions.

## 3. Five subjects

| Subject | Status | Who maintains the source registries |
|---|---|---|
| Person | In scope | The owner of the related work (pilot decision of 27 November 2026) |
| IWE installation | In scope | The owner of the related work (pilot decision of 27 November 2026) |
| Platform | In scope | An agent (pilot decision of 17 November 2026) |
| Aisystant | Twin deferred (pilot decision of 27 November 2026) | Not assigned |
| Community of Engineer-Managers | Twin deferred (pilot decision of 27 November 2026) | Not assigned |

The pilot deferred the Aisystant and Community of Engineer-Managers twins on 27 November 2026. For now, there are three twins: the person, the IWE installation, and the Platform. Revisit the deferred twins once the pilot gives the first case full acceptance (§8). At that point, consider a narrow twin for one Role that already has a Registry, to answer one question: "Role → who performs it → what did they actually do?" Before describing such a twin, define the instance boundary, the practical question, the owners of the source registries, and the work that maintains the description. The pilot decided on 14 November 2026 not to create a separate work item for coordination. Lists of organizational roles and promises do not count as twins on their own. The "payment → subscription → access" path is an end-to-end verification case, not a separate twin.

## 4. Record types

**Object.** Record a persistent local identifier, an Entity kind from the kind registry, and the authoritative Registry for the object's identity. The Role that maintains that Registry determines whether two records refer to the same object.

If the expected source registry has no matching record, create a temporary `local:` reference to the observed object in the case record. This reference is not an object identifier in the source registry and does not establish identity. Record the expected Registry, its owner, the basis for the search, and a specific review deadline. The Registry owner creates the missing record after receiving a note about the incomplete path. Once the record exists, record its address, the basis for the match, and the event that ends the use of the temporary reference. Until then, the path through the object remains incomplete. A missing record does not prove that the object is absent.

**Assertion.** An assertion describes an object or a relationship between two objects. The layer (intended / deployed / observed) belongs to the assertion, not the object. Record the Strength when the wording states an objective, a prediction, or a condition for applicability. Also record the value, the source record address (Registry code, record identifier, and revision or retrieval date), the recording date, and the validity period. Either bound of the validity period can be open. Record each relationship from the vocabulary (§5) as an assertion so that every link has a source and a date.

**Configuration fact.** Leave the Strength field empty for a confirmed description of what is deployed. The record must identify the instance, the version or revision of the deployed Configuration, the source address, the recording time, and the validity period. An open bound is allowed. If the record lacks any information needed to establish these details, the fact remains pending confirmation. For example, an installed Module record points to the Configuration version of a specific installation. Record a prediction about the Module's next run separately and check it against an observation result. The rule applies to Configuration facts, including the "is installed on" relationship (decision on I-139 of 18 December 2026).

A relationship has one of two confirmation statuses: "confirmed" or "candidate". If a promise concerns a description rather than the operation of a Module, record the "requires" relationship to a function as a candidate for review. Authors do not confirm their own candidate relationships. If the author also owns the description, a second agent confirms the relationship by default. Ask the pilot to resolve disputes. The pilot decides how the rule applies but does not replace the source record. The owner enters the confirmed relationship in their Registry with the date, the basis for confirmation, and the name of the confirming party. Keep the independent decision together with a link to the Registry record. A candidate does not count toward a complete acceptance path.

**Observation result.** This is a description produced by observation work, such as reading a log, collecting telemetry, or running a test. Record the object it concerns, the time, a link to the deployed-layer assertion that describes the Configuration in use during the observation, and the address of the medium. The observation work, its result, and its medium are distinct. The existence of the medium alone proves nothing.

**Comparison outcome.** Compare the specific wording of an intended- or deployed-layer assertion with an observation result about the same identified object. Record links to the wording under comparison, the criterion, the time window, the observation Method and owner, the promise, and, if there is a discrepancy, the identifier of the result on the results board. Until the format is agreed with the owner of the related work, use a free-form reference marked "format pending agreement with the owner of the related work". The outcomes are "matches", "discrepancy", "no data", and "not comparable".

- "Matches" means the observation concerns the same instance, falls within the window, and agrees with the assertion in both outcome and consequence.
- "Discrepancy" means the conditions are comparable, but the outcome or consequence differs. If the prediction's condition occurs within confirmed observation coverage but the predicted outcome does not occur, record a discrepancy.
- "No data" means the recorded Method identifies an existing source with a known start date, but the source does not cover the required period. This includes periods before logging starts. This outcome is not an event and neither confirms nor refutes the assertion.
- "Not comparable" means the comparison cannot be made: the prediction's condition does not occur, the log or Configuration version is missing, the required indicator is absent, or the conditions differ.

First, check that the path through the objects and relationships is complete. If the path is incomplete, do not assign an outcome. Leave the case in the "comparison incomplete" state and name the missing link. This is not a fifth outcome. Record any mismatch in the description as a note, not as a "discrepancy" outcome. A missing log or missing data does not make the object and relationship path incomplete. Assign an outcome using the rules above. Next, check source coverage using the recorded observation Method and owner, then assign the outcome. How to respond to a discrepancy is a separate decision outside this rule.

The outcome applies to a specific comparison. The Strength of evidence is a separate field in the conclusion about the wording of a prediction. It does not replace the required polarity, scope, and time window of the evidence relationship (§4). One independent event "limits" the prediction. Two or more independent events with the same outcome in the window "confirm" or "refute" the specific prediction (I-54). Zero events provide no evidence. If outcomes differ, record each event with its own outcome and a Strength of "limits". Such a set neither confirms nor refutes the prediction. Independent events are distinct occurrences that are observed separately in time or through separate sources. Separate records of one occurrence are not independent. Events with the same cause can be independent if they are distinct occurrences with separate observations. The observation owner records the basis for independence. If independence is not established, count the events as one. A criterion set for a specific prediction before the window starts can require stronger evidence for acceptance, but it cannot lower the event count required by I-54.

**Identifier map.** This map records identity only: one object, two registries, two identifiers, the "same object" criterion, the basis for the match, its source, and its validity period. The outcome can be "not established". Preserve ambiguity instead of resolving it silently. Keep the history of matches in the map, not in an object field. A mapping between different objects, such as "Pack type ↔ table", is not an identifier map.

**Evidence is a relationship, not a record type.** An observation result or another description serves as evidence for a specific assertion. The relationship requires a polarity (confirms / refutes / limits), a scope, and a time window. Without all three, the evidence does not count.

## 5. Relationship vocabulary

A Module in the intended layer describes a program type and is the same across all sites. A Module instance is a running program at a specific site and is a System. "Deployed as" connects the type description to the instance and does not mean "is part of". A function describes behaviour that a promise requires. Only a System (a Module instance) performs the function. The link between a function and a Module is a many-to-many assignment, not an identity relationship. "Supported by" means the function improves the reliability or availability of the promised result but is not necessary to produce it. It does not replace "requires" (pilot decision of 21 November 2026).

| Relationship | From | To |
|---|---|---|
| satisfies | promise | Need |
| requires | promise | function |
| supported by | promise | function |
| assigned to | function | Module |
| deployed as | Module | Module instance |
| performs | Module instance | function |
| concerns | observation result | Module instance |
| recorded on | observation result | medium |
| serves as evidence for (confirms / refutes / limits) | observation result or another description | assertion |
| relates to result | comparison outcome (discrepancy) | result on the results board (the board model determines the name and direction) |

The data schemas in DP.ARCH.004 define three separate relationships: stores, reads, and writes. In the intended layer, assertions describe the Module. In the deployed layer, they describe the instance. An observation result records actual data access.

```mermaid
flowchart LR
  P[promise] -- satisfies --> N[Need]
  P -- requires --> F[function]
  P -. supported by .-> F
  F -- assigned to --> M[Module]
  M -- deployed as --> I[Module instance]
  I -- performs --> F
  O[observation result] -- concerns --> I
  O -- recorded on --> C[medium]
  O -. serves as evidence for .-> S[assertion]
  X[comparison outcome: discrepancy] -- relates to result --> R[result on the results board]
  I -. stores / reads / writes .-> D[data]
```

## 6. Recording rules

1. Change a subject record only in its source registry. The twin keeps a stable reference to the record, not a copy. The Role that maintains a Registry for an object's identity does not automatically own the assertions or observation results about that object.
2. Rebuild the shared graph from the registries. The graph itself is never an authoritative source.
3. Do not create a separate graph store until the first case (one IWE installation) has been answered manually using existing registries. The pilot made this decision on 14 November 2026.
4. The twin of a person requires a basis for data processing and a defined scope of access. Check data security before implementation. The pilot made this decision on 14 November 2026.

## 7. How a discrepancy reaches the results board

If the comparison finds a discrepancy, link it to the promise and to a result on the results board. Record "not comparable" as well: it signals a missing prerequisite for comparison, not a match. Agree on the row format with the Role that maintains the board. This rule only sets the Requirement.

### 7.1. Observation cost and channel

In each case record, log the start and end of the comparison, total time the agent spent working, the sources, access attempts, any pilot intervention, and the reason for delays. Log time spent waiting for access or a response separately. Do not count it as agent work time. The threshold is one hour of agent work per case (pilot decision of 19 November 2026). Going over the threshold calls for a review of the cause. It does not automatically justify a new channel.

The pilot decided on 19 November 2026 not to create a shared telemetry channel. Reconsider it if documented attempts to compare local logs show that the required events are lost or that their timestamps do not support checking the recorded prediction. First address event loss by extending retention or exporting the log. If the same type of failure recurs in a second case, raise it with the pilot. The number of installations alone is not a trigger. If access is missing, grant access rather than creating a channel.

## 8. Rule acceptance

An independent reader uses this rule and the first case record to follow the path "Need → promise → function → Module → deployed instance → observation → evidence". In this rule's vocabulary, the last links mean that the observation result concerns the instance and serves as evidence for a named assertion. The reader follows a graph, not a single chain, and can recover the source and date for each edge. The first case covers one IWE installation in five steps: record the installation's components; state a prediction based on DP.ARCH.001 §18 as an assertion with a Strength of "prediction"; check it against a test or failure event; record the outcomes of comparing the layers; make one Change and repeat the observation.

"Repeating the observation after a Change" and "checking a prediction" are distinct achievements. A Change made as part of other work can support a before-and-after observation. The prediction record contains the window, criterion, and Method. Record the prediction through a change request. Use the time the request merges as the recording time. This time must precede the start of the window. Git author and committer dates alone do not provide independent confirmation. Editing a prediction after the window starts creates a new record. It does not count retroactively. The new record's window cannot start before its change request merges. Without such a record, the observation neither confirms nor refutes the prediction and does not substitute for checking it.

For full case acceptance, show the Change and the repeated observation after it. Separately, show an advance record of the predicted effect with its window, criterion, Method, and comparison outcome. One observation can support both results if it meets both sets of conditions.

## 9. External parallels (for reference)

This section is for reference only. The definitions in this rule are authoritative. The external terms are the closest parallels and do not establish equivalence. Where a term in this rule differs from an external term, use the term in this rule. The review used primary sources on 23 November 2026. The table marks what remains unverified.

| Term in this rule | Closest external term | Difference | Basis for verification |
|---|---|---|---|
| agent | PROV-O: Agent | In PROV, an agent bears responsibility for an activity, for the existence of an entity, or for another agent's activity. In this rule, an agent is a System that acts: a person, an AI agent, or a team. | PROV-O, W3C Recommendation of 30 April 2013, reviewed |
| Role | PROV-O: Role (through qualifiedAssociation and the hadRole property) | In PROV, a role is the function of an entity or agent with respect to an activity, in the context of usage, generation, association, or other relationships. In this rule, a Role is a Functional Position that exists even without work. | Same source |
| Method description | PROV-O: Plan (hadPlan property) | In PROV, Plan is a set of intended steps and a subtype of Entity, so it is a description. PROV does not distinguish the Method itself. | Same source |
| work | PROV-O: Activity | Close. In this rule, work is an action a System performs according to a Method over a period of time. | Same source |
| observation result | PROV-O: Entity | Entity is broader and does not distinguish the result from the medium. This rule treats them as distinct. | Same source |
| Module type description | SysML v2: definition | Close. | OMG SysML 2.0, Part 1, formal/2026-03-02, §7.6.1, reviewed |
| Module instance | SysML v2: usage — not equivalent | A usage is the use of a definition in context. The specification does not define it as a running program. The closest term for a specific instance is individual usage (§7.9.4); the correspondence remains unverified. "Deployed as" is not the same as "usage of". | Same source |
| observation time; assertion validity period | NGSI-LD: observedAt; expiresAt | observedAt means "became valid or was observed" and combines two fields that this rule keeps separate. The standard defines expiresAt for entities and attributes as of version 1.9.1. It concerns retention in the broker, not the fact itself. The reviewed clauses do not define a "valid from — to" pair. | ETSI GS CIM 009 V1.9.1 (July 2025), §§4.8 and 4.22, reviewed |
| persistent object identifier | AAS: shell id, asset globalAssetId | globalAssetId has a multiplicity of 0..1 but is required when partners exchange the shell and no specificAssetId exists (constraint AASd-131). The reviewed clauses do not identify an authoritative Registry for identity. This rule requires one. | IDTA-01001, Part 1, version 3.2 (July 2026), reviewed. The Identifiable class defines id with multiplicity 1. The shell's inheritance of id was not independently checked. |

**Candidates not included in the table.** ISO 23247-5:2026 (digital thread) is a candidate parallel for the "Need → … → evidence" path (§8). ISO 23247-6:2026 (digital twin composition) is a candidate parallel for rebuilding the shared graph from the registries (§6, item 2). A mirror of the ISO catalogue listed both as published on 23 November 2026. An automated request could not retrieve the iso.org page, and the paywalled texts were not reviewed. Neither status in the official catalogue nor semantics were verified, so neither counts as a confirmed parallel. ISO/IEC 30188:2026 ("Digital twin — Reference architecture") is a candidate general framework and also remains unverified. The ISO 23247 series, "Digital twin framework for manufacturing", applies to manufacturing.

**Shadow and twin.** External sources often do not distinguish a digital shadow from a digital twin. This rule uses the first case's acceptance criterion: without a prediction, a check, and a record of discrepancies, the collection is an inventory. External terminology does not replace this criterion.

**Not adopted** (pilot decisions of 14 November 2026 and 19 November 2026): DTDL and Azure as the implementation, an NGSI-LD broker, a shared telemetry channel, and a separate graph store. The concept and kind registry does not duplicate terms from this document.

## 10. Diagrams

Use Mermaid to show the relationships in the Pack text. Derive the diagram from the registries. Use the DP.ARCH.004 schemas for data (method DP.METHOD.040). ECO.MAP.BIND.001 is the existing "Pack type ↔ table" mapping. Check its compatibility with the identifier map separately.

## 11. Maintenance

The pilot owns the rule. Review it when it has a new application or when the relationship vocabulary changes. Keep a log of vocabulary changes at the end of this record.

## Open questions

- Aisystant and Community of Engineer-Managers twins: once the condition in §3 is met, define the instance boundary, the practical question, the source registry owners, and the work that maintains each description. The other three subjects already have Registry owners: the owners of the respective related work for the person and the IWE installation, and an agent for the Platform.
- The results board model determines the name and direction of "relates to result".
- The criterion, time window, and Method for checking the first case's prediction remain open.

## What this record does not cover

Implementations of storage and data collection programs, specific identifiers, current-year figures, and current-year products.

