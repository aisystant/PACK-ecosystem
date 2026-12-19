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
summary: 'How the ecosystem works: its participants and their state axes, pipeline
  roles and how to perform them, flows from method to recognition, types of economic
  relationships, and how shared rules change.'
type: architecture
---

# Intelligence Development Ecosystem Architecture

> **How to read this document.** This document describes how this type of ecosystem works: who acts, what they do, what moves where, which relationships involve payment, and how shared rules change. The Intelligence Development Ecosystem Concept (ECO.CONCEPT.001) explains why the ecosystem exists. The Intelligence Development Ecosystem Principles (ECO.PRIN.001) set the rules for action. The domain contract (ECO.BC.001) defines the scope and identifies who owns the content. The organization's strategy and the platform pack cover specific products, prices, figures, and forms of participation for the current year. This document gives an AI agent a compact reference: objects, relationships, and rules.

## 1. Participants and their state axes

The ecosystem has four types of participants (see ECO.BC.001, §3): organizations, people, communities, and technical systems. Four independent state axes describe a participant. None is a role.

| Axis | What it shows | Example values | What it does not show |
|---|---|---|---|
| Mastery stage | Which methods a person has mastered and how they apply them | The Creator pack (PACK-personal) defines the values | Membership and platform relationship |
| Membership state | How a person relates to the community | Outside the club, in the club, in the active core | Mastery and platform relationship |
| AI environment option | Where a person's AI environment runs and what it covers | Vendor-hosted (the vendor's chat or a Community of Engineer-Managers setup with the platform's MCP), template-based, self-managed | Mastery stage, membership, and platform relationship |
| Platform relationship | Which platform services a person uses | No account, an account, or paid access to non-portable contributions (what a person cannot move to their own agent without losing functionality; section 5) | Mastery and role |

A person's AI environment option depends on how they work, not on their Mastery stage or whether they pay (principle 3.5). The axes are independent: the value on one axis does not determine the value on another. Mastery stage is an axis in its own right, with values defined in the Creator pack. It is not an access or payment tier.

### 1.1. Multiple organizations and a shared foundation

One team can support the ecosystem while working for several organizations under different operating conditions. The team shares as much of the foundation as possible. It can maintain shared knowledge, metadata, and Method Library references in one place, while the owners retain the source descriptions of their methods (section 3.1 and ECO.BC.001, §4). Each organization handles what its own conditions require separately, such as knowledge access points. The access points have different operators but can share the same code.

## 2. Pipeline roles

An Iron Human is a hybrid system that consists of a person and their AI environment working together (ECO.D.029). It differs from the "agent with AI" in the MIMDEV set: it includes both the person as an actor and the AI environment, which evolves separately. The Iron Human pipeline is a set of roles that together create the conditions for the person and their AI environment to develop. A role is a Functional Position: it defines what to do and what authority comes with it. It is not a person or a program. A system with a boundary performs the role. That system can be a person, an AI agent, a program, a community, or a combination of these (principle 3.1).

**Pipeline roles** (eight):

| Role | Function |
|---|---|
| Leader | Sets an example and establishes the norm; inspires the learner |
| Promoter | Brings in new participants |
| Tutor | Guides the participant along their Development Trajectory |
| Subject Specialist | Identifies errors in thinking and work in the subject area |
| Assessor | Measures the result |
| Certifier | Certifies what the participant has achieved |
| AI Environment Builder | Builds and configures the environment for the person's work |
| Learning Group Organizer | Brings people together to work jointly |

**Pipeline creator roles** (these roles build the pipeline itself; the role names describe functions, and the organization decides who performs them):

| Role | Function |
|---|---|
| Culture Advocate | Spreads the culture of development |
| Methodologist | Develops methods and sets rules for developing them |
| Instructional Specialist | Maintains a single source in the organization's pack for teaching practices shared by all programs: how to structure a lesson step, check performance, give hints, and run practice. Checks how role performers apply these practices and advises course authors and Mentors. The Methodologist sets the rules for developing methods. The Program Architect assembles the whole program. The Community of Engineer-Managers pack (not published in English) calls this role Program Designer (MIM.R.008). |
| Program Architect | Assembles methods and roles into a program |
| Dean | Oversees the design and operation of the pipeline |
| Mentor Trainer | Prepares people to perform roles |
| Component Supplier | Provides models, tools, and environments |

**Three ways to perform a role.** A participant performs the role with their own AI, delegates it to the organization's AI agent, or delegates it to another person, such as a Mentor or a community member. Section 5 rests on this observation: a highly capable person can perform almost any role themselves, but most people find it hard to get started. Delegation is where paid value arises.

**A community performs roles; it is not a role.** It acts as Leader by setting norms, as Promoter by bringing in new participants, and as Subject Specialist in Case Reviews.

**Keep the terms distinct.** In this document, "pipeline" refers only to the role model. The Promotion Funnel (ECO.PIPE.001) and Talent Development Funnel (ECO.PIPE.002) are funnels, not pipelines. A Leader is a role. A Lead (ECO.SYS.001) is a prospective participant.

## 3. Flows

Six things flow through the ecosystem. The table names the source, recipient, and conditions for each flow.

| Flow | From | To | Condition and rule |
|---|---|---|---|
| Method | Author | Method Library | The author keeps the source. The Method Library keeps metadata and a reference. Authorship, revisions, and the license are preserved. |
| Application | Method Library | AI environment and person | The person or their AI environment selects a method that fits the task, conditions, and role performer. The method is then applied in the work. |
| Evidence | Application | Method Library | Evidence records who applied the method, under what conditions, and with what result. Usage tracking is minimal and excludes personal data. Comparison with a group requires the participant's consent. A method can have one of three statuses: described, verified, or supported by evidence. |
| Recognition | Result | Record of the result | Only an authorized party grants recognition, using public criteria. The Verifier is independent of the person whose result is under review. The person can take the record with them. |
| Money | Participant | Organization | Participants pay only for what they cannot move to their own agent (section 5). |
| Shared rules | Proposal | Pack and documents | Proposals go through the Section Steward (section 6). |

### 3.1. Method Library

The Method Library is open and federated. It links to methods from other authors and converts them as needed. Owners edit their methods at the source. The Method Library distinguishes a method, its description, and evidence of its application. Records of which method a person selects or masters, and which revision they use, are not part of the Method Library. The person retains control of those records.

The Method Library's design is still in progress. The current design uses a single store, with one record per method. The record links to the author's source. Changes from other authors follow the rules in section 6. To get started, users need an index organized by task and instructions for using the Method Library.

### 3.2. Evidence and verification

Neither a description nor a successful test proves that a method works. People verify methods. Different people optimize for different objectives, and methods depend on context. The ecosystem therefore organizes testing and records who verifies a method and how, rather than declaring a single best method. The hypothesis is that the best verified methods spread faster than the others.

The community assigns a status to a method description in the Method Library: described, verified, or supported by evidence. It uses evidence of application, public criteria, and Verifiers who are independent of the method author (principle 8.2). Changes to the status rules go through the Section Steward (principle 9.1). Method status is not recognition of a person's result. An authorized party grants that recognition through the Recognition flow in section 3. Who acts on behalf of the community and how they receive authority remain open questions.

### 3.3. Key distinctions from the MIMDEV set

This section references the MIMDEV distinctions rather than reproducing them. They establish who pays and who develops, where difficulties go, what state a method is in, when help is sufficient, and who owns the content. These distinctions supply conditions for sections 3.1–3.2 and 5. The person who pays is not always the person who develops (MIMDEV52:3-4). A difficulty goes back to the branch that can resolve it (MIMDEV52:2.1). A method may be in use, fully developed, or still in development (MIMDEV52:8). Help is sufficient when changes in behavior are visible (MIMDEV52:7.2). Conflicts arise between levels. State what each level gains and loses (MIMDEV1:2.3). The party that owns the result receiving the content keeps that content (MIMDEV52:11-12).

## 4. Entering the ecosystem

The ecosystem has several points of entry. None is mandatory. A person can benefit from open access through an AI vendor without an account, create an account and join the club without buying anything, or pay for access to non-portable contributions. The community selects people for its active core based on their involvement in joint work (principle 3.3). The active core's ways of working together, such as workshops, are for the core. The club is not the active core. The core controls access under its own rules.

A purchase is not a condition of membership. Nothing in the ecosystem requires a person to move up a ladder. No axis requires a particular value on another axis. For example, membership does not require paid access, and joining the active core does not require a particular Mastery stage. AI environment options and platform relationships are not stages.

Participants do not drop out of sight. Each participant has a traceable state on the axes in section 1, so it is clear when someone gets stuck (principle 3.4).

## 5. Economic relationships

Payment has one basis: a non-portable contribution, meaning something a person cannot move to their own agent without losing functionality. The table lists the types of contribution. The organization provides everything else for free, either directly or through an AI vendor.

| Relationship type | What payment covers | What payment does not cover |
|---|---|---|
| Ongoing organizational contribution | Results that count toward progress; recognition; comparison with a group; organized joint work; and maintenance of a template-based environment managed by the organization (principle 7.4). The case for charging for maintenance can change. Vendors are starting to give AI assistants dedicated compute resources. If those resources can provide the same maintenance without losing functionality, remove maintenance from the paid offering. Check this each time this section comes up for review. | Methods, configured roles, the environment template, and assignment checks by the person's own agent are free. |
| Another person's time and commitment | Mentoring, learning streams, and practicums. The participant pays for a person's attention and commitment. | The subscription does not include these services. |
| Organizational contract | Responsibility for the process and for bringing people together to build a pipeline for a client organization. The client's own agent cannot replace the provider. | This offering is not for individual participants. |
| Author compensation | Payments for methods published in the Method Library. The organization's strategy defines the mechanism. | The right to publish is open. |

**Points and bonuses.** Points recognize active participation. People can tally their own points, but only the issuer can recognize them and accept them as payment. The issuer is the organization that issues the points and has the authority to accept them. Bonuses are separate: people can use them to pay. The platform awards points as a game mechanic so people can see how their activity changes over time. A free account is enough (principle 7.3). People can sign in to see their points, including from an AI vendor's chat. The platform pack describes how this works. Paid access adds bonuses and lets people join a shared list and compare their results with a group. The platform lists people only with their consent. Points reflect activity and recognition. They do not replace the five measures of development (ECO.CONCEPT.001, §9, "How development is assessed"; principle 8.6).

**Data.** People own their data. Export and deletion are always available, regardless of payment (principle 5.3). When a person requests deletion, the platform deletes its copy of the person's materials and their search index, anonymizes event records, and sends confirmation. The platform pack describes the procedure. When a person switches AI vendors or environment options, the organization migrates everything it is responsible for and ensures that the new setup works at least as well as before. The person transfers anything the vendor stores, such as chat history. The organization collects data from multiple people for comparison only with their consent.

**The platform contributes in five ways:** compute that does not involve a model, data storage, maintenance and convenience, recognition, and people's time and attention. An authorized organization grants recognition. Payment for people's involvement covers their time.

## 6. Changing shared rules

The Section Steward for shared sections (definition, boundaries, concept, principles, architecture, and creation methods) accepts or rejects proposals and explains the decision. Domain-specific sections, such as the Promotion Funnel, have a domain owner. Submit proposals as pull requests and reference external sources by link. If two owners' definitions conflict, the Section Steward decides and records the decision as a Distinction (ECO.BC.001, §7).

The AI environment can propose improvements to itself within its authority. The person decides (principle 9.3). For shared ecosystem rules, the agent drafts the proposal and the Section Steward decides.

The rule that the person decides also applies to scheduled agents that run on the platform on someone's behalf. This mechanism differs from improvements to the AI environment itself. The agent delivers its result as a proposal in the person's AI environment, and the person accepts or rejects it. Payment for this service must rest on a non-portable contribution from the organization, as described in section 5. Running on the platform on a schedule does not by itself make the service non-portable (principle 7.1).

## 7. Document readiness criterion

A reader who knows only this document and the documents it references can answer these questions: Who are the participants, and what are their four independent axes? What are the eight pipeline roles, separate from the pipeline creator roles, and what are the three ways to perform them? What are the six flows, and what is non-portable? What is paid and what is free? How does someone propose a change to a shared rule?

## Open questions

- What criteria govern the handover of the shared Section Steward role, and who are all the domain owners? (ECO.BC.001, §7)
- How should author compensation account for a method's lifespan and the author's role? The organization's strategy defines the mechanism.
- Local chapter: Only the split between a shared core (standards, platform, classification schemes) and local edges (language, cases, compliance with local rules, and local partners) is defined. Who stewards the shared core and who owns the local content? How do local cases return to the Method Library? How does this arrangement fit vendors' app catalog rules? No method is in place. The first implementation will inform it. Section 1.1 gives the general principle for multiple organizations but does not define a local chapter.
- How do participant segments based on several characteristics, such as novice, expert, or professional, relate to the axes in section 1? The platform pack describes these segments but does not introduce them as stages.

## What this document does not cover

- The internal structure of the platform and IWE as systems: see [Platform and IWE Architecture DP.ARCH.001](https://github.com/aisystant/PACK-digital-platform/blob/main/pack/digital-platform/02-domain-entities/DP.ARCH.001-platform-architecture.md) (PACK-digital-platform). This document will cover the system types that make up the ecosystem and link to their descriptions.
- Specific participation paths, environment configurations, prices, plans, figures, and timelines for the current year. See the organization's strategy, the annual plan, and PACK-digital-platform.
- The subscription feature registry and the list of AI environment options. See PACK-digital-platform.
- Tokens, issuance, and the reward hierarchy.
- The Community of Engineer-Managers and its teaching practices. See the Community of Engineer-Managers pack (not published in English).

