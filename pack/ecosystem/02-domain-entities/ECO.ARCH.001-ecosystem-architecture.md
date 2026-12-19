---
created: 2026-10-25
id: ECO.ARCH.001
name: Intelligence Development Ecosystem Architecture
name_en: Intelligence Development Ecosystem Architecture
related:
- ECO.BC.001
- ECO.CONCEPT.001
- ECO.PRIN.001
s2r_families:
- F0
- F5
status: active
summary: 'How the ecosystem works: its participants and their state axes, the pipeline
  roles and how to perform them, the streams from method to recognition, the types
  of economic relationships, and how to change shared rules.'
type: architecture
---

# Intelligence Development Ecosystem Architecture

> **How to read this document.** This document describes the ecosystem as a type: who acts in it, what they do, what flows where, which relationships involve payment, and how shared rules change. The Intelligence Development Ecosystem Concept (ECO.CONCEPT.001) explains why the ecosystem exists. The Intelligence Development Ecosystem Principles (ECO.PRIN.001) set out the rules for acting in it. The domain contract (ECO.BC.001) defines what is in scope and who owns the content. This document does not cover specific products, prices, figures, or participation options for the current year. Those belong in the organization's strategy and the Platform Pack. The text is concise so that an AI agent can use it: objects, relationships, and rules.

## 1. Participants and their state axes

The ecosystem has four types of participants: organizations, people, communities, and technical systems. See ECO.BC.001, §3 for details. Four independent axes describe a participant's state. None of them is a Role.

| Axis | What it shows | Example values | What it does not show |
|---|---|---|---|
| Mastery stage | Which Methods a person has mastered and how they apply them | The Creator Pack (PACK-personal) defines the values | Membership and relationship with the Platform |
| Membership state | How a person relates to the community | Outside the club, in the club, in the active core | Mastery and relationship with the Platform |
| AI environment option | Where the person's AI Environment runs and what it covers | Provider-hosted (a provider's chat or a Community of Engineer-Managers setup with Platform MCP), template-based, self-managed | Mastery stage, membership, and relationship with the Platform |
| Relationship with the Platform | Which Platform Services a person uses | No account, an account, or paid access to a non-portable contribution (something they cannot move to their own agent without losing functionality; see section 5) | Mastery and Role |

The AI environment option depends on the person's work requirements, not on Mastery stage or payment (principle 3.5). The axes are independent: a value on one axis does not determine a value on another. Mastery stage is an axis in its own right. The Creator Pack defines its values, but they do not determine access or payment tiers.

### 1.1. Multiple organizations and a shared foundation

One team can support the ecosystem while working for several organizations under different operating conditions. The team shares as much of the foundation as possible. It can maintain shared Knowledge, Method Library records, and references in one place, while the owners retain the source descriptions of their Methods (section 3.1 and ECO.BC.001, §4). Each organization handles separately what its operating conditions require, such as its knowledge access points. These have different operators but can share the same code. Source: Pack owner's decision, 3 November 2026.

## 2. Pipeline roles

The “Iron Man” is a hybrid System formed by a person and their AI Environment working together (ECO.D.029). Unlike the “agent with AI” in the MIMDEV collection, it includes both the person who acts and the Environment, which people develop separately. The Iron Man pipeline is a set of Roles that together create the conditions for the person and their AI Environment to develop. A Role is a Functional Position: it defines what to do and with what authority. It is not a person or a program. A System with a boundary performs the Role. This can be a person, an AI agent, a program, a community, or a combination of them (principle 3.1).

**Pipeline roles** (eight):

| Role | Function |
|---|---|
| Leader | Sets an example and establishes the norm, inspiring the learner |
| Promoter | Brings in new participants |
| Tutor | Guides the learner along their Development Trajectory |
| Subject Specialist | Identifies errors in domain-specific thinking and work |
| Assessor | Measures the result |
| Certifier | Certifies what the participant achieves |
| AI Environment Assembler | Assembles and configures the Environment for the person's work |
| Study Group Organizer | Brings people together to work jointly |

**Pipeline builder roles** (the Roles that build the pipeline itself; the names describe their functions, and the organization decides who performs them):

| Role | Function |
|---|---|
| Culture Advocate | Spreads a culture of development |
| Methodologist | Develops Methods and the rules for developing them |
| Instructional Methods Lead | Maintains the teaching approach shared by all programs, including lesson Steps, checks, hints, and practice. The organization keeps it in one source in its Pack. The lead checks how people apply the approach and advises course authors and Mentors. The Methodologist sets the rules for developing Methods. The Program Architect assembles the full program. The Community of Engineer-Managers pack (not published in English) calls this Role Program Designer (MIM.R.008). |
| Program Architect | Assembles Methods and Roles into a program |
| Dean | Takes responsibility for building and operating the pipeline |
| Mentor Trainer | Prepares people to perform Roles |
| Component Supplier | Provides models, tools, and Environments |

**Three ways to perform a Role.** A participant performs the Role with their own AI, delegates it to an AI agent from the organization, or delegates it to a person such as a Mentor or community member. Section 5 builds on this observation: a highly capable person can perform almost any Role themselves, but most people find it hard to get started. What people pay for arises from delegation.

**A community performs Roles. It is not a Role.** The community acts as Leader by setting norms, as Promoter by bringing in new participants, and as Subject Specialist during Case Reviews.

**Keep the terms distinct.** In this document, “pipeline” refers only to the role model. The promotion and production funnels (ECO.PIPE.001, ECO.PIPE.002) are funnels, not pipelines. A “Leader” is a Role; a “lead” is a potential participant (ECO.SYS.001).

## 3. Streams

Six things flow through the ecosystem. Each has a source, a recipient, and a condition.

| Stream | From | To | Condition and rule |
|---|---|---|---|
| Method | Author | Method Library | The author keeps the source. The Method Library keeps a record and a reference. It preserves attribution, revisions, and the license. |
| Application | Method Library | AI Environment and person | The person applies the Method in their work. The person or their Environment selects a Method that fits the task, conditions, and Role Performer. |
| Evidence | Application | Method Library | Record who applied the Method, under what conditions, and with what result. Keep usage records to a minimum and exclude personal data. Comparison with a group requires participant consent. Distinguish between Methods that are described, verified, or backed by evidence. |
| Recognition | Result | Record of the result | Only an authorized party grants recognition, using open criteria. The Verifier is independent of the person whose result they verify. The record is portable. |
| Money | Participant | Organization | Participants pay only for what they cannot move to their own agent (section 5). |
| Shared rules | Proposal | Pack and documents | Changes go through the section keeper (section 6). |

### 3.1. Method Library

The Method Library is open and federated. It incorporates Methods from other authors by linking to them and converting them as needed. The owner makes edits at the source. The Library distinguishes between a Method, its description, and Evidence from applying it. Records of a specific person's use, such as which Method they selected or mastered and in which revision, are separate from the Library and remain under that person's control. A separate project develops the Library's design. The current decision calls for one Repository and one record per Method. Each record points to the Method at the author's source. Changes from other authors follow the rules in section 6. Users need a task-based index and instructions for using the Library.

### 3.2. Evidence and verification

A description or a successful test does not prove that a Method works. People serve as Method Verifiers. Different people optimize for different objectives, and Methods depend on context. The ecosystem therefore organizes testing and documents who verifies each Method and how. It does not declare any Method the best. The hypothesis is that the best verified Methods spread faster than the rest.

The community assigns a Method description its status in the Library: described, verified, or backed by evidence. It uses Evidence from applying the Method and open criteria. The Verifiers are independent of the Method author (principle 8.2). Changes to the rules for assigning status go through the section keeper (principle 9.1). This is not recognition of a person's result. An authorized party grants that recognition through the Recognition stream in section 3. Who acts on behalf of the community and how they receive authority remain open. Source: Pack owner's decision, 3 November 2026.

### 3.3. Key Distinctions from the MIMDEV collection

These Distinctions are referenced, not copied. They establish who pays and who develops, where a difficulty goes back for resolution, what state a Method is in, when help is sufficient, and who owns the content. Without these Distinctions, sections 3.1–3.2 and 5 lose their conditions. The person who pays is not always the person who develops (MIMDEV52:3-4). A difficulty goes back to the branch that can resolve it (MIMDEV52:2.1). A Method can be in use, developed, or under development (MIMDEV52:8). Help is sufficient when changes in behavior are visible (MIMDEV52:7.2). Conflicts arise between levels; make the gains and losses explicit (MIMDEV1:2.3). The owner of the result that receives the content stores it (MIMDEV52:11-12).

## 4. Entry into the ecosystem

There are several ways to enter, and none is mandatory. A person can benefit from open access through an AI provider without an account, create an account and join the club without buying anything, or get paid access to a non-portable contribution. The community selects people for its active core based on their involvement in joint work (principle 3.3). Joint work formats for the active core, such as Workshops, serve the core. The club is not the active core, and the core sets and applies the rules for access to those formats. Membership does not require a purchase. Nothing in the ecosystem requires a person to “climb a ladder.” No axis requires a particular value on another axis: membership does not require paid access, and joining the active core does not require a particular Mastery stage. AI environment options and relationships with the Platform are not stages.

The ecosystem does not silently lose track of participants. Each participant has a traceable state on the axes in section 1, so it is visible when someone gets stuck (principle 3.4).

## 5. Economic relationships

There is one basis for payment: a non-portable contribution, meaning something a person cannot move to their own agent without losing functionality. The table lists the types of contribution. The organization provides everything else for free or through an AI provider.

| Relationship type | What payment covers | What payment does not cover |
|---|---|---|
| Ongoing organizational contribution | A result that counts toward progress, Recognition, group comparison, organized joint work, and maintenance of a template-based Environment that the organization manages (principle 7.4). The case for charging for maintenance may change: providers are starting to give AI assistants their own computing resources. If those resources can provide the same maintenance without loss of functionality, remove maintenance from the paid offering. Check this whenever you review this section. | Methods, configured Roles, the Environment Template, and assignment checks by the person's own agent are free. |
| Another person's time and commitment | Mentoring, organized streams, and Workshops. The buyer pays for a person's attention and commitment. | The subscription does not include these. |
| Organizational contract | Accountability for the process and bringing people together when building a pipeline for a client organization. The client's own agent cannot replace the provider. | The organization does not sell this to individual participants. |
| Author compensation | Royalties for Methods published in the Method Library. The organization's strategy defines the mechanism. | Publication is open. |

**Points and bonuses.** Points recognize active participation. A person can tally their own points, but only the issuer can recognize them and accept them as payment. The issuer is the organization that issues the points and has the authority to accept them. Bonuses are separate: people can use them to pay. The Platform awards points as part of a game to help people see how their activity changes over time. A free account is enough (principle 7.3). A person can view their points by signing in, including from an AI provider's chat. The Platform Pack describes how this works. Paid access adds bonuses and the option to join a shared list and compare results with a group. A person appears on the list only with their consent. Points show activity and Recognition. They do not replace the five dimensions of development (ECO.CONCEPT.001, §9, “How development is verified”; principle 8.6).

**Data.** People own their data and can always export or delete it, whether or not they pay (principle 5.3). When a person requests deletion, the Platform deletes its copy of their materials and the corresponding search index, anonymizes event records, and sends confirmation. The Platform Pack describes the procedure. When a person changes AI providers or AI environment options, the organization moves everything it is responsible for and makes sure it works at least as well with the new provider. The person moves whatever the provider stores, such as their chat history. The Platform collects data from multiple people for comparison only with their consent.

**The Platform makes five types of contribution:** computation without a model, data storage, maintenance and convenience, Recognition, and people's time and attention. An authorized organization grants Recognition. Payment for human contributions covers people's time.

## 6. Changing shared rules

The keeper of shared sections (definition, boundaries, Concept, principles, Architecture, and creation Methods) accepts or rejects proposals and explains why. Domain-specific sections, such as the promotion funnels, have a domain owner. Contributors submit proposals as pull requests and link to external sources. If two owners use conflicting definitions, the keeper decides and records the decision as a Distinction. Source: Pack owner's decision, 25 October 2026 (ECO.BC.001, §7).

The Environment can propose its own Improvements within its authority. A person decides (principle 9.3). For shared ecosystem rules, the agent drafts the proposal and the keeper decides.

The rule that a person decides also applies to agents that run on the Platform on a schedule on someone's behalf. This mechanism differs from improving the Environment itself. The person receives the agent's result as a proposal in their AI Environment and accepts or rejects it. Payment for this Service rests on a non-portable contribution from the organization, as defined in section 5. Running on the Platform on a schedule does not in itself show that the contribution is non-portable (principle 7.1). Source: Pack owner's decision, 3 November 2026.

## 7. Document readiness criterion

A reader with only this document and the documents it references must be able to answer these questions: Who are the participants, and what are their four independent axes? What are the eight pipeline Roles, separate from the builder Roles, and the three ways to perform them? What are the six streams, and what is non-portable? What do people pay for, and what is free? How does someone propose a change to a shared rule?

## Open questions

- What qualifies someone to take over as keeper of shared sections, and who are all the domain owners (ECO.BC.001, §7)?
- How should royalty payments reflect a Method's lifespan and the author's Role? The organization's strategy defines the mechanism.
- For a local chapter, only the split is clear: a shared core (standards, Platform, classification schemes) and local edges (language, cases, compliance with local rules, local partners). It remains open who keeps the shared material, who owns the local material, how local cases make their way back into the Method Library, and how local chapters comply with providers' app catalog rules. There is no Method until there is practical experience. Section 1.1 gives the general principle for multiple organizations but does not define local chapters.
- How should groupings based on multiple characteristics (beginner, expert, professional) relate to the axes in section 1? For now, the Platform Pack describes these groupings and does not treat them as stages.

## What this document does not cover

- The design of the Platform and IWE as Systems: see [Platform and IWE Architecture DP.ARCH.001](https://github.com/aisystant/PACK-digital-platform/blob/main/pack/digital-platform/02-domain-entities/DP.ARCH.001-platform-architecture.md) (PACK-digital-platform). A separate section covers the types of Systems that make up the ecosystem and links to their descriptions.
- Specific participation paths for the current year, Environment Configurations, prices, plans, figures, and timelines (the organization's strategy, the annual plan, PACK-digital-platform).
- The Registry of subscription functions and the list of AI environment options (PACK-digital-platform).
- Tokens, issuance, and the reward hierarchy.
- A description of the Community of Engineer-Managers and its teaching approaches (the Community of Engineer-Managers pack (not published in English)).

