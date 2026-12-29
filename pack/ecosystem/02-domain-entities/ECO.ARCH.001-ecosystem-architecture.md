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
source: MIMDEV1:2.3, MIMDEV52:2.1, :3-4, :7.2, :8, :11-12, ECO.CONCEPT.001, ECO.PRIN.001
status: active
summary: 'How the ecosystem works: its participants and their state axes, pipeline
  roles and how participants perform them, streams from method to recognition, types
  of economic relationships, and how shared rules change.'
type: architecture
---

# Intelligence Development Ecosystem Architecture

> **How to read this document.** This document describes the ecosystem as a type: who acts in it, what they do, what flows where, which relationships involve payment, and how shared rules change. The Intelligence Development Ecosystem Concept (ECO.CONCEPT.001) explains why the ecosystem exists. The Intelligence Development Ecosystem Principles (ECO.PRIN.001) set out the rules for acting in it. The domain contract (ECO.BC.001) defines what is in scope and who owns the content. This document does not cover specific products, prices, figures, or forms of participation for the current year. Those details belong in the organization's strategy and the platform pack. The text is compact so it can serve as input for an AI agent: objects, relationships, and rules.

## 1. Participants and their state axes

The ecosystem has four types of participants (see ECO.BC.001, §3): organizations, people, communities, and technical systems. Four independent axes describe a participant's state. None of them is a role.

| Axis | What it shows | Example values | What it does not show |
|---|---|---|---|
| Mastery stage | Which methods a person has mastered and how they apply them | The creator pack (PACK-personal) defines the values | Membership or relationship with the platform |
| Membership state | How a person relates to the community | Outside the club, in the club, or in the active core | Mastery or relationship with the platform |
| AI environment option | Where the person's environment runs and what it covers | Vendor-hosted (the vendor's chat or a Community of Engineer-Managers test stand with the platform's MCP), template-based on the person's computer, or self-built; a person can use several options at once | Stage, membership, or relationship with the platform |
| Relationship with the platform | Which platform services a person uses | No account, an account, or paid access to non-portable contributions (those a person cannot move to their own agent without losing functionality; see section 5) | Mastery or role |

The choice of AI environment depends on how the person works, not on their mastery stage or whether they pay (principle 3.5). The axes are independent: a value on one does not determine a value on another. Mastery stage remains an axis in its own right, with values defined in the creator pack. It is not a stage of access or payment.

### 1.1. Multiple organizations and a shared foundation

One team can support the ecosystem while working for several organizations under different conditions. The team shares as much of the foundation as possible. It can maintain shared knowledge, records, and references for the Method Library in one place, while the sources of method descriptions stay with their owners (section 3.1, ECO.BC.001 §4). The team handles separately what each organization's conditions require, such as its access points for knowledge. Different operators run those access points, but they can share the same code.

## 2. Pipeline roles

An Iron Human is a hybrid system that consists of a person and their AI environment working together (ECO.D.029). Unlike the "agent with AI" in the MIMDEV document set, it includes both the person who acts and the environment that develops separately. The Iron Human pipeline is a set of roles that together create the conditions for the person and their AI environment to develop. A role is a functional position: it defines what to do and what authority the performer has. It is not a person or a program. A system with a boundary performs the role: a person, an AI agent, a program, a community, or a combination of these (principle 3.1).

**Pipeline roles** (eight):

| Role | Function |
|---|---|
| Leader | Sets an example and establishes the norm, inspiring the learner |
| Promoter | Brings in new participants |
| Tutor | Guides the learner along their development trajectory |
| Subject Specialist | Finds errors in thinking and work in the subject area |
| Assessor | Measures the outcome |
| Attestor | Attests to what the learner achieves |
| AI Environment Builder | Assembles and configures the environment for the person's work |
| Study Group Organizer | Brings people together to work jointly |

**Pipeline creator roles** (the roles that build the pipeline itself; the names describe the functions, and the organization decides who performs them):

| Role | Function |
|---|---|
| Culture Advocate | Spreads the culture of development |
| Methodologist | Develops methods and sets rules for developing them |
| Instructional Specialist | Maintains a single source in the organization's pack for the teaching procedures shared by all programs: how to structure a session step, check work, give a hint, and run a practice session. Checks how role performers apply these procedures and advises course authors and mentors. The methodologist sets the rules for developing methods. The program architect assembles the program as a whole. The corresponding role in the Community of Engineer-Managers pack (not published in English) is Program Designer (MIM.R.008). |
| Program Architect | Assembles methods and roles into a program |
| Dean | Oversees the design and operation of the pipeline |
| Mentor Trainer | Prepares people to perform roles |
| Component Provider | Supplies models, tools, and environments |

**Three ways to perform a role.** A participant performs the role with their own AI, delegates it to an AI agent run by the organization, or delegates it to another person, such as a mentor or community member. Section 5 rests on this observation: a capable participant can perform almost any role themselves, but most people find it hard to get started. Delegation is where something worth paying for emerges.

**A community performs roles. It is not a role.** The community acts as leader by setting the norm, as promoter by bringing in new participants, and as subject specialist during reviews.

**Keep the terms distinct.** In this document, "pipeline" refers only to the role model. The Promotion Funnel (ECO.PIPE.001) and Talent Development Funnel (ECO.PIPE.002) are funnels, not pipelines. A leader is a role, not a lead, which is a potential participant (ECO.SYS.001).

## 3. Streams

Six things flow through the ecosystem. Each has a source, a recipient, and a condition.

| Stream | From | To | Condition and rule |
|---|---|---|---|
| Method | Author | Method Library | The author keeps the source. The Method Library holds the method record, a reference to the source, and a copy of the released description for search and reading. The author makes edits. The record preserves authorship, versions, and the license. |
| Application | Method Library | AI environment and person | The person or their environment selects a method for the task, conditions, and performer. The performer applies it in their work. |
| Evidence | Application | Method Library | Record who applies the method, under what conditions, and with what outcome. Keep usage records to a minimum and exclude personal data. Comparison with a group requires the participant's consent. Distinguish between a described method, a tested method, and a method with supporting evidence. |
| Recognition | Outcome | Outcome record | Only an authorized party grants recognition, using open criteria. The reviewer is independent of the person under review. The record is portable. |
| Money | Participant | Organization | Pay only for what the participant cannot move to their own agent (section 5). |
| Shared rules | Proposal | Pack and documents | Changes go through the section steward (section 6). |

### 3.1. Method Library

The Method Library is open and federated. It brings in methods from other authors by linking to their sources and converting their descriptions. The owners edit the sources. The Method Library distinguishes the method, its description, and evidence of its application. Records about an individual's use, such as which method they chose, which they mastered, and which version they used, are separate from the Method Library and remain under that person's control. The Method Library design is a separate effort and is still in draft. The current design calls for a single repository with one record per method. The record links to the method at the author's source. Each release includes a full copy of the description alongside the record, with source attribution. Changes from other authors follow the rules in section 6. An index by task and instructions for using the Method Library help people get started.

### 3.2. Evidence and verification

A description or a successful test does not prove that a method works. People verify methods. Different people optimize for different goals, and methods depend on context. The ecosystem therefore organizes testing and documents who verifies a method and how, rather than declaring one method the best. The hypothesis is that the best tested methods spread faster than the rest.

The community assigns a status to the method description in the Method Library: described, tested, or supported by evidence. It uses evidence of application, open criteria, and reviewers independent of the method author (principle 8.2). Changes to the status rules go through the section steward (principle 9.1). Method status is not recognition of a person's outcome. An authorized party grants that recognition under the Recognition stream in section 3. Who acts on behalf of the community and how they gain that authority remain open questions.

### 3.3. Key distinctions from the MIMDEV document set

This section refers to the source rather than reproducing it. These five distinctions clarify who pays and who develops, where to route a difficulty, what state a method is in, when help is sufficient, and who owns the content. Sections 3.1–3.2 and 5 depend on these conditions. The person who pays is not always the person who develops (MIMDEV52:3-4). Route a difficulty back to the branch that can resolve it (MIMDEV52:2.1). A method can be in use, fully developed, or still in development (MIMDEV52:8). Help is sufficient when changes in behavior become visible (MIMDEV52:7.2). Conflicts arise between levels; state the gains and losses involved (MIMDEV1:2.3). The owner of the receiving outcome keeps the content (MIMDEV52:11-12).

## 4. Entry into the ecosystem

There are several ways to enter, and none is mandatory. A person can get value through open access from an AI vendor without an account, create an account and join the club without buying anything, or pay for access to non-portable contributions. Entry to the community's active core depends on involvement in joint work (principle 3.3). Joint work formats such as workshops are for the active core. Club membership does not make someone part of the active core, which sets its own rules for access to those formats. A purchase is not a condition of membership. The ecosystem has no single ladder to climb. No axis requires a particular value on another: membership does not require paid access, and joining the active core does not require a particular mastery stage. AI environment options and relationships with the platform are not stages.

Participants do not drop out of sight without notice. Each has a traceable state across the axes in section 1, so it is visible when someone gets stuck (principle 3.4).

## 5. Economic relationships

There is one basis for payment: a non-portable contribution, meaning something a person cannot move to their own agent without losing functionality. The table lists the types of contribution. The organization provides everything else for free or through an AI vendor.

| Relationship type | What people pay for | What people do not pay for |
|---|---|---|
| Ongoing contribution from the organization | Credited outcomes; recognition; comparison with a group; organized joint work; maintenance of a template-based environment managed by the organization (principle 7.4). The basis for charging for maintenance may change: vendors are starting to give AI assistants their own compute resources. If those resources can provide equivalent maintenance without loss of functionality, the organization stops charging for it. Check this whenever this section is reviewed. | Methods, configured roles, the environment template, and assignment checks by the participant's own agent are free. |
| Another person's time and commitment | Mentoring, cohorts, and practicums: the participant pays for a person's attention and commitment. | The subscription does not cover these services. |
| Organization contract | Accountability for the process and bringing people together to build a pipeline for a client organization. The client's own agent cannot replace the provider. | The organization does not sell this service to individual participants. |
| Author compensation | Royalties for methods published in the Method Library. The organization's strategy defines the mechanism. | The right to publish is open. |

**Points and bonuses.** Points recognize activity. A person can count their own points, but only the issuer, the organization that issues the points and is authorized to accept them, can recognize them and accept them as payment. Bonuses are separate: people can use them to pay. The platform awards points as a game mechanic so people can see how their activity changes over time. A free account is enough (principle 7.3). People can see their points when they sign in, including from an AI vendor's chat. The platform pack explains how this works. Paid access adds bonuses and the option to appear in a shared list and compare results with a group. The platform lists a person only with their consent. Points show activity and recognition. They do not replace the five dimensions of development (ECO.CONCEPT.001 §9, "How development is verified"; principle 8.6).

**Data.** People own their data. They can always export or delete it, whether or not they pay (principle 5.3). When a person requests deletion, the organization deletes its copy of their materials and the corresponding search index, anonymizes event records, and sends confirmation. The platform pack describes the procedure. When a person switches AI vendors or environment options, the organization transfers everything it is responsible for and makes sure it works at least as well with the new vendor. The person transfers anything the vendor itself stores, such as their chat history. The organization combines data from multiple people for comparison only with their consent.

**The organization makes five types of contribution:** through the platform, it provides compute apart from the model, data storage, maintenance and convenience, and recognition tracking; directly, it grants recognition in its capacity as an authorized organization and provides people's time and attention, which participants pay for as people's time.

## 6. Changing shared rules

The steward of the shared sections (definition, boundaries, concept, principles, architecture, and creation methods) accepts or rejects proposals and gives reasons. Domain-specific sections, such as promotion funnels, have a domain owner. Submit proposals as pull requests and link to external sources. If two owners' definitions conflict, the steward decides and records the decision as a distinction.

The environment can propose its own improvements within its authority, but the person decides (principle 9.3). For shared ecosystem rules, the agent prepares the proposal and the steward decides.

The rule that the person decides also applies to agents that run on the platform on a schedule on someone's behalf. This is a different mechanism from improving the environment itself. The person receives the agent's result as a proposal in their AI environment and accepts or rejects it. The basis for charging for this service is the organization's non-portable contribution under section 5. Running on the platform on a schedule does not, by itself, make the service non-portable (principle 7.1).

## 7. Document readiness criterion

A reader who knows only this document and the documents it references should be able to answer these questions: Who participates, and what are the four independent axes? What are the eight pipeline roles, and what are the three ways to perform them? The pipeline creator roles are listed separately. What are the six streams, and what is non-portable? What do people pay for, and what do they get for free? How does someone propose a change to a shared rule?

## Open questions

- The criteria for handing over the shared-section steward role and the full list of domain owners (ECO.BC.001, §7).
- How to link a method's lifetime to the author's role in royalty payments. The organization's strategy defines the mechanism.
- Local chapter: the only established distinction is between a shared core (standards, platform, and classification schemes) and local edges (language, cases, compliance with local rules, and local partners). It remains unclear who stewards the shared core, who owns the local work, how local cases make their way back into the Method Library, and how this fits with vendors' app catalog rules. There is no method yet; it needs to wait for the first experience. Section 1.1 gives the general principle for multiple organizations but does not define a local chapter.
- How to relate participant segments based on multiple characteristics (beginner, expert, professional) to the axes in section 1. For now, the platform pack describes the segments and does not introduce them as stages.

## What this document does not cover

- The architecture of the platform and IWE as systems: see [Platform and IWE Architecture DP.ARCH.001](https://github.com/aisystant/PACK-digital-platform/blob/main/pack/digital-platform/02-domain-entities/DP.ARCH.001-platform-architecture.md) (PACK-digital-platform). A section on which systems make up the ecosystem is planned at the level of system types, with links to those systems.
- Specific participation paths, environment configurations, prices, plans, figures, and timelines for the current year (the organization's strategy, annual plan, and PACK-digital-platform).
- The subscription feature registry and the list of AI environment options (PACK-digital-platform).
- Tokens, issuance, and the hierarchy of rewards.
- A description of the Community of Engineer-Managers and its teaching procedures (see the Community of Engineer-Managers pack (not published in English)).

