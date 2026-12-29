---
created: 2026-11-15
id: ECO.ARCH.002
name: Digital Twin Binding Rule
name_en: Digital Twin Binding Rule
owner: pilot (decision on 14 November 2026; revisions approved on 15 November 2026,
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
summary: 'The records that make up a digital twin for any ecosystem subject and how
  they connect: the local meaning of “twin,” the five subjects, record kinds, relationships
  from need to evidence, recording rules, and acceptance.'
type: architecture
---

# Digital Twin Binding Rule

> **How to read this rule.** This rule defines which records make up a twin for any ecosystem subject and how those records connect. The same rule applies to all five twins. The ecosystem pack maintains the descriptions of the twins alongside this rule. The platform pack describes how the rule applies to the platform and IWE (DP.ARCH.001 §11, §18). This rule does not cover implementations, data collection programs, specific identifiers, or figures for the current year.

## 1. Purpose

A reviewer uses the twin to see where what is intended, what is deployed, and what is observed differ for a specific promise and result. Architecture descriptions have their own acceptance criteria. The comparison informs acceptance, but does not constitute acceptance on its own. Needs and promises set the development objective (document 2 and document 4, “Status by Need”). The results board tracks results and their stages. The twin does not replace either source.

## 2. What a twin means in this rule

“Digital twin” can mean a model, a program, sensors, telemetry, a modeling method, or the work of keeping it up to date. This rule gives it a local meaning without ruling out those other uses:
- A **digital twin of a subject** is a collection of descriptions of one named subject. It brings together assertions from three layers (§4) and observation results for one stated purpose: comparing what is intended with what actually happens.
- The programs that store, collect, and display these descriptions are systems. The tables and files that hold the records are documents. Neither is the twin.
- The platform's store of a person's state (DP.ARCH.003, called a “digital twin” in DP.ARCH.001 §9.1) comprises three distinct subjects: the programs that calculate and read the indicators are systems; the table that stores the indicators is a document; and the indicators themselves describe the person. The indicators are one of the descriptions that make up the person's twin. The programs and the table are not the twin. In the platform pack, “twin” refers to this store. In this rule, it refers to the entire collection of descriptions.

## 3. Five subjects

| Subject | Related work | Who maintains the primary registries |
|---|---|---|
| Person | Related work | Owner of the related work |
| IWE installation | Related work | Owner of the related work |
| Platform | Observed behavior of the platform and IWE | Agent |
| Aisystant | Not defined; twin deferred | Not assigned |
| Community of Engineer-Managers | Not defined; twin deferred | Not assigned |

The Aisystant and Community of Engineer-Managers twins are deferred. For now, there are three twins: person, IWE installation, and platform. Revisit the deferred twins once the pilot grants full acceptance of the first case (§8). At that point, consider a narrow twin for one role that already has a registry. It should answer one question: “What is the role, who performs it, and what did they actually do?” Before describing that twin, define the instance boundary, the practical question, the owners of the primary registries, and which work maintains the description. The pilot decided on 14 November 2026 not to create a separate work product for coordination and not to count lists of organizational roles and promises as twins in their own right. The payment path “payment → subscription → access” is an end-to-end verification case, not a separate twin.

## 4. Record kinds

**Object.** Record a permanent local identifier, a kind from the kind registry, and the registry that serves as the source of truth for identity. The role that maintains that registry decides whether two records refer to the same object.

If you cannot find a record in the expected source registry, create a temporary `local:` reference to the observed object in the case record. This reference is not a primary registry identifier and does not establish identity. Record the expected registry, its owner, the basis for the lookup, and a specific review deadline. The registry owner creates the missing record after receiving a note about the incomplete chain. Once the record exists, record its address, the basis for the match, and the event that retires the temporary reference. Until then, the path through the object is incomplete. A missing record does not prove that the object is absent.

**Assertion.** An assertion concerns an object or a relationship between two objects. Record its layer (intended / deployed / observed), its force when it states a goal, prediction, or applicability condition, its value, its source record address (registry code, record identifier, and revision or extraction date), the date recorded, and its validity period. Either end of the validity period can be open. The layer belongs to the assertion, not the object. Record every relationship in the vocabulary (§5) as an assertion so that each link has a source and a date.

**Configuration fact.** For a confirmed description of what is deployed, leave the force field blank. The record must identify the instance, the version or revision of the deployed configuration, the source address, the time recorded, and the validity period. Either end of the period can be open. If the record does not provide enough information, the fact awaits confirmation. For example, a record about an installed module refers to the configuration version of a specific installation. Record a prediction about the module's next run separately and check it against the observation result. On 18 December 2026, the pilot decided that the rule also applied to the “is installed on” relationship.

A relationship has a confirmation status: “confirmed” or “candidate.” If a promise concerns a description rather than a module's operation, you can record its “requires” relationship to a function as a candidate for review. The person or agent who proposes a relationship does not confirm it. If the proposer is also the description owner, a second agent confirms it by default. Call in the pilot if there is a dispute. The pilot resolves disputes about how to apply the rule, but does not substitute for a source record. The owner records the confirmed relationship in their registry, along with the date, the basis for confirmation, and who confirmed it. Keep the independent reviewer's decision with a link to the registry record. A candidate does not count toward a complete acceptance path.

**Observation result.** An observation result is a description obtained through observation, such as reading a log, collecting telemetry, or running a test. Record the object it concerns, the time, a link to the assertion in the deployed layer that describes the configuration under observation, and the location of the medium that holds the result. The observation work, its result, and the medium are distinct subjects. The existence of the medium alone proves nothing.

**Comparison result.** Compare the exact wording of an assertion from the intended or deployed layer with an observation result for the same identified object. The record links to the statements being compared and includes the criterion, the window, the observation method and owner, and the promise. If there is a discrepancy, include the identifier of the result on the results board. Until the related work's owner agrees on a format, use a free-form reference marked “format pending.” The outcomes are “matches,” “discrepancy,” “no data,” and “not comparable.”

- “Matches” means the observation concerns the same instance, falls within the window, and matches the assertion in both outcome and consequence.
- “Discrepancy” means the conditions are comparable, but the outcome or consequence differs. If the prediction's condition occurs under confirmed coverage but the predicted outcome does not, this is a discrepancy.
- “No data” means the source exists under the recorded method and its start date is known, but it does not cover the required period. This includes time before the log begins. “No data” is not an event, a confirmation, or a refutation.
- “Not comparable” means the comparison cannot be made: the prediction's condition did not occur, the log or configuration version is missing, the required indicator is missing, or the conditions differ.

First, check that the chain of objects and relationships is complete. If it is not, do not assign an outcome. Leave the case in the “comparison incomplete” state and identify the missing link. This is not a fifth outcome. Record any mismatch in the description as a review note, not as a “discrepancy” outcome. A missing log or missing data does not make the chain of objects and relationships incomplete. Assign the appropriate outcome using the rules above. Once the chain is complete, use the recorded method and the observation owner to check the source's coverage, then assign the outcome. How to respond to a discrepancy is a separate decision outside this rule.

An outcome applies to a specific comparison. The strength of evidence is a separate field in the conclusion about the wording of a prediction. It does not replace the required polarity, scope, and time window of the evidence relationship (§4). One independent event “constrains” the prediction. Two or more independent events with the same outcome within the window “support” or “refute” it. Zero events provide no evidence. If outcomes are mixed, record each event with its own outcome and the strength “constrains.” The set neither supports nor refutes the prediction. Independent events are distinct occurrences observed separately in time or through separate sources. Multiple records of the same occurrence are not independent. Occurrences with the same cause can be independent if they are distinct and the observations are separate. The observation owner records the basis for independence. If independence is not established, count the events as one. Before the window opens, the criterion for a specific prediction can require stronger evidence for acceptance, but it cannot relax the minimum event count.

**Identifier map.** The map records only the identity of a single object: two registries, two identifiers, a “same object” criterion, the basis for the match, the source, and the validity period. The outcome can be “not established.” Keep ambiguities explicit rather than resolving them silently. Keep the history of matches in the map, not in a field on the object. A mapping between different objects, such as “pack type ↔ table,” is not an identifier map.

**Evidence is a relationship, not a record kind.** An observation result or another description serves as evidence for a specific assertion. The relationship requires a polarity (supports / refutes / constrains), a scope, and a time window. Without any one of these, the evidence does not count.

## 5. Relationship vocabulary

In the intended layer, a module describes a kind of program and applies to all sites. A module instance is a running program at a specific site and is a system. The “is deployed as” relationship connects the description of the kind to an instance. It does not mean “is part of.” A function describes behavior needed to fulfill a promise. Only a system, in this case a module instance, performs the function. A function's relationship to a module is a many-to-many assignment, not an identity. The “is supported by” relationship means the function improves the reliability or availability of a promise's result but is not necessary to produce it. It does not replace “requires.”

| Relationship | From | To |
|---|---|---|
| satisfies | promise | need |
| requires | promise | function |
| is supported by | promise | function |
| is assigned to | function | module |
| is deployed as | module | module instance |
| performs | module instance | function |
| concerns | observation result | module instance |
| is recorded on | observation result | medium |
| serves as evidence for (supports / refutes / constrains) | observation result or another description | assertion |
| relates to a result | comparison result (discrepancy) | result on the results board (the board model defines the name and direction) |

Additional relationships to data follow the DP.ARCH.004 schemas: stores, reads, and writes are three distinct relationships. In the intended layer, the assertions concern the module. In the deployed layer, they concern the instance. An observation result records actual data access.

```mermaid
flowchart LR
  P[promise] -- satisfies --> N[need]
  P -- requires --> F[function]
  P -. is supported by .-> F
  F -- is assigned to --> M[module]
  M -- is deployed as --> I[module instance]
  I -- performs --> F
  O[observation result] -- concerns --> I
  O -- is recorded on --> C[medium]
  O -. serves as evidence for .-> S[assertion]
  X[comparison result: discrepancy] -- relates to a result --> R[result on the results board]
  I -. stores / reads / writes .-> D[data]
```

## 6. Recording rules

1. Change a record about a subject only in its source registry. The twin holds a stable reference to the record, not a copy. The role that maintains the object's identity registry does not automatically own assertions or observation results about the object.
2. Rebuild the shared graph from the registries. The graph itself is never a source of truth.
3. Do not create a separate graph store until someone completes the first case manually for one IWE installation using the existing registries. The pilot set this condition on 14 November 2026.
4. For a person's twin, record the basis for data processing and the scope of access. Check data security before implementation. The pilot set these requirements on 14 November 2026.

## 7. How a discrepancy reaches the results board

When a comparison finds a discrepancy, link it to the promise and the result on the results board. Also record a “not comparable” outcome. It signals a missing prerequisite, not a match. Agree on the board row format with the role that maintains the board. This rule sets only the requirement.

### 7.1. Observation cost and channel

In each case record, log the comparison start and end times, total agent work time, sources, access attempts, pilot intervention, and the reason for any delay. Record time spent waiting for access or a reply separately. Do not count it as agent work time. The threshold is one hour of agent work per case. Exceeding it calls for a review of the cause, not an automatic decision to create a channel.

Do not create a shared telemetry channel. Reconsider it if documented attempts to compare local logs show that necessary events are lost or that their timestamps do not let you verify the recorded prediction. First address lost events by extending retention or exporting the log. If the same kind of failure recurs in a second case, bring it to the pilot. The number of installations is not a condition on its own. Resolve lack of access by granting access, not by creating a channel.

## 8. Acceptance of the rule

Using the rule and the first case record, an independent reader can follow the path “need → promise → function → module → deployed instance → observation → evidence.” The pilot set this criterion on 14 November 2026. In this rule's terms, the last links mean that the observation result concerns the instance and serves as evidence for a named assertion. The path runs through a graph rather than a single chain. The reader can trace each edge to its source and date. The first case covers one IWE installation and has five steps: list the installation's components; record a prediction under DP.ARCH.001 §18 as an assertion with the force “prediction”; check it with a test or a failure event; record the results of comparing the layers; make one change and repeat the observation.

“Repeat after a change” and “verify a prediction” are separate achievements. You can use a change made as part of other work for a before-and-after observation. The prediction record includes the window, criterion, and method together. Record the prediction through a change request. Its recording time is the time the request merges. That time must precede the start of the window. The Git author and committer dates are not independent confirmation on their own. Editing a prediction after its window opens creates a new record and does not count retroactively. The new record's window starts no earlier than the merge time of its request. Without such a record, an observation neither supports nor refutes the prediction and does not replace its verification.

Full acceptance of the case requires separate evidence of the change and a repeat observation after it. It also requires a prediction of the effect, recorded in advance, with a window, criterion, method, and comparison result. One observation can serve both purposes if it meets both sets of conditions.

## 9. External analogues (for reference)

This section is for reference only. The definitions in this rule are normative. The external terms are the closest analogues and do not establish equivalence. If this rule's term and an external term differ, use this rule's term. The review checked primary sources on 23 November 2026 and marks anything it did not verify.

| Term in this rule | Closest external term | Difference | Basis for the comparison |
|---|---|---|---|
| agent | PROV-O: Agent | In PROV, an agent bears responsibility for an activity, for the existence of an entity, or for another agent's activity. Here, an agent is a system that acts: a person, an AI agent, or a team. | PROV-O, W3C Recommendation of 30 April 2013, reviewed |
| role | PROV-O: Role (via qualifiedAssociation and the hadRole property) | In PROV, a role is the function of an entity or agent with respect to an activity, in contexts such as usage, generation, and association. Here, a role is a functional position that exists even in the absence of work. | Same source |
| method description | PROV-O: Plan (hadPlan property) | A PROV Plan is a set of intended steps and a subtype of Entity. It is a description. PROV does not distinguish the method itself. | Same source |
| work | PROV-O: Activity | Close. Here, work is an action that a system performs using a method over a period. | Same source |
| observation result | PROV-O: Entity | Entity is broader and does not distinguish the result from its medium. This rule treats them as distinct subjects. | Same source |
| description of a module kind | SysML v2: definition | Close. | OMG SysML 2.0, Part 1, formal/2026-03-02, §7.6.1, reviewed |
| module instance | SysML v2: usage — not a match | A usage is the use of a definition in context. The specification does not call it a running program. The closest term for a specific instance is individual usage (§7.9.4), but the comparison is unverified. “Is deployed as” does not mean “usage of.” | Same source |
| observation time; assertion validity period | NGSI-LD: observedAt; expiresAt | observedAt means “became valid or was observed,” combining two fields that this rule keeps separate. Since version 1.9.1, expiresAt for entities and attributes applies to retention in the broker, not to the fact itself. The reviewed provisions do not specify a “valid from / valid to” pair. | ETSI GS CIM 009 V1.9.1 (July 2025), §4.8 and §4.22, reviewed |
| permanent object identifier | AAS: shell id, asset globalAssetId | globalAssetId has cardinality 0..1, but is required when partners exchange the shell and specificAssetId is absent (constraint AASd-131). The reviewed provisions do not specify a source registry for identity. This rule requires one. | IDTA-01001, Part 1, version 3.2 (July 2026), reviewed. The review checked id in the Identifiable class (cardinality 1), but did not separately check that the shell inherits it. |

**Candidates not included in the table.** ISO 23247-5:2026 (digital thread) is a candidate analogue for the “need → … → evidence” path (§8). ISO 23247-6:2026 (digital twin composition) is a candidate for rebuilding the shared graph from the registries (§6, item 2). An ISO catalog mirror listed both as published on 23 November 2026. An automated request could not open the iso.org page, and the paywalled texts were not reviewed. Their status in the official catalog and the meanings of their terms remain unverified, so neither counts as an established analogue. ISO/IEC 30188:2026 (“Digital twin — Reference architecture”) is a candidate general framework and is also unverified. The ISO 23247 series, “Digital twin framework for manufacturing,” applies to manufacturing.

**Shadow and twin.** External sources often do not distinguish a digital shadow from a digital twin. Here, the first case's acceptance criterion (§8) sets the distinction: without a prediction, verification, and a record of discrepancies, the collection is an inventory. An external term does not override that criterion.

**Not adopted**: DTDL and Azure as the implementation, an NGSI-LD broker, a shared telemetry channel, or a separate graph store. Do not duplicate these terms in the concept and kind registry.

## 10. Diagrams and schemas

Use Mermaid to show the relationships in the pack. Derive the diagram from the registries. Use the DP.ARCH.004 schemas for data (method DP.METHOD.040). ECO.MAP.BIND.001 is the existing “pack type ↔ table” mapping. Check its compatibility with the identifier map separately.

## 11. Maintenance

The pilot owns the rule. Review it when a new application arises or the relationship vocabulary changes. Log vocabulary changes at the end of this record.

## Open questions

- For the Aisystant and Community of Engineer-Managers twins, define the instance boundary, the practical question, the owners of the primary registries, and the work that maintains each description once the condition in §3 is met. The registry owners for the other three subjects are already designated: the respective owners of the related work for the person and the IWE installation, and the agent for the platform.
- Use the results board model to determine the name and direction of “relates to a result.”
- Define the criterion, window, and method for verifying the first case's prediction.

## What this record does not include

The implementation of the store or the collection programs, specific identifiers, or figures and products for the current year.

