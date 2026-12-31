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
  roles and how to perform them, flows from method to recognition, types of economic
  relationships, and how shared rules change.'
type: architecture
---

# Intelligence Development Ecosystem Architecture

> **How to read this document.** This document describes how this type of ecosystem works: who acts in it, what they do, what flows where, which relationships involve payment, and how shared rules change. The Intelligence Development Ecosystem Concept (ECO.CONCEPT.001) explains why the ecosystem exists. The Intelligence Development Ecosystem Principles (ECO.PRIN.001) set out the rules for acting in it. The domain contract (ECO.BC.001) defines the scope and who owns the content. This document does not cover specific products, prices, figures, or forms of participation for the current year. Those belong in the organization's strategy and the platform pack. The text is compact enough to give to an AI agent: objects, relationships, and rules.

## 1. Participants and their state axes

The ecosystem has four types of participants (see ECO.BC.001, §3): organizations, people, communities, and technical systems. Four independent axes describe a participant's state. None of them is a role.

| Axis | What it shows | Example values | What it does not show |
|---|---|---|---|
| Mastery stage | Which methods a person has mastered and how they apply them | The creator pack (PACK-personal) defines the values | Membership or relationship with the platform |
| Membership state | How a person relates to the community | Outside the club, in the club, in the active core | Mastery or relationship with the platform |
| AI environment variant | Where the person's environment runs and how much of it runs there | At a provider (the provider's chat or the Community of Engineer-Managers test stand with the platform's MCP), from a template on the person's own computer, or in a custom setup; a person can use several variants at once | Mastery stage, membership, or relationship with the platform |
| Relationship with the platform | Which platform services a person uses | No account, an account, or paid access to a non-portable contribution (something the person cannot transfer to their own agent without losing functionality; section 5) | Mastery or role |

The AI environment variant depends on how the person works, not on mastery stage or payment (principle 3.5). The axes are independent: a value on one does not determine a value on another. Mastery stage remains an axis in its own right. The creator pack defines its values, but they are not access or payment tiers.

### 1.1. Multiple organizations and a shared foundation

One team can support the ecosystem while working for several organizations under different conditions. The team shares as much of the foundation as possible. It can maintain shared knowledge, information, and Method Library references in one place, while the owners retain the source versions of their method descriptions (section 3.1, ECO.BC.001 §4). Each organization handles separately what its own conditions require, such as access points to knowledge. Different operators run those access points, but they can share the code.

## 2. Pipeline roles

An Iron Human is a hybrid system made up of a person and their AI environment working together (ECO.D.029). It differs from the “agent with AI” in the MIMDEV document set because it includes both the person as an actor and the AI environment, which develops separately. The Iron Human pipeline is a set of roles that together create the conditions for the person and their AI environment to develop. A role is a functional position that defines what to do and what authority it carries. It is not a person or a program. A system with a boundary performs the role: a person, an AI agent, a program, a community, or a combination of these (principle 3.1).

**Pipeline roles** (eight):

| Role | Function |
|---|---|
| Leader | Sets an example and establishes the norm, inspiring the learner |
| Promoter | Brings in new participants |
| Tutor | Guides the development trajectory |
| Subject Specialist | Finds errors in thinking and work in the subject area |
| Assessor | Measures the result |
| Attestor | Attests to what the person has achieved |
| AI Environment Assembler | Assembles and configures the environment for the person's work |
| Study Group Organizer | Brings people together to work jointly |

**Pipeline creator roles** (the roles that build the pipeline itself; the names describe the functions, and the organization decides who performs them):

| Role | Function |
|---|---|
| Culture Advocate | Spreads the culture of development |
| Methodologist | Develops methods and the rules for developing them |
| Instructional Methods Specialist | Maintains a single source in the organization’s pack for the instructional methods shared by all programs, including session steps, checks, hints, and practice sessions. Checks how role performers apply these methods and advises course authors and mentors. The methodologist sets the rules for developing methods. The program architect assembles the program as a whole (the corresponding role in the Community of Engineer-Managers pack (not published in English) is Program Designer, MIM.R.008) |
| Program Architect | Assembles methods and roles into a program |
| Dean | Takes responsibility for building and running the pipeline |
| Mentor Trainer | Prepares people to perform roles |
| Component Provider | Provides models, tools, and environments |

**Three ways to perform a role.** A participant performs the role with their own AI, delegates it to an AI agent from the organization, or delegates it to a person, such as a mentor or community member. Section 5 rests on this observation: a skilled person can perform almost any role themselves, but most people find it hard to get started. What people pay for arises when they delegate.

**A community is a role performer, not a role.** It performs the leader role by setting the norm, the promoter role by bringing in new participants, and the subject specialist role during reviews.

**Keep the terms distinct.** In this document, “pipeline” means only the role model. The Promotion Funnel (ECO.PIPE.001) and the Talent Development Funnel (ECO.PIPE.002) are funnels, not pipelines. A “leader” is a role. A Lead is a person who has provided contact details but has not yet paid (ECO.SYS.001).

## 3. Flows

Six things flow through the ecosystem. Each has a source, a recipient, and a condition.

| Flow | From | To | Condition and rule |
|---|---|---|---|
| Method | Author | Method Library | The author keeps the source. The Method Library holds information about the method, a reference to the source, and a copy of the released description for search and reading. The author edits the source. Authorship, revisions, and the license are preserved. |
| Application | Method Library | AI environment and person | The person or their environment selects a method that fits the task, conditions, and role performer. The role performer applies it in their work. |
| Evidence | Application | Method Library | Evidence records who applied the method, under what conditions, and with what result. Track only minimal usage information, without personal data. Comparison with a group requires the participant's consent. Distinguish between methods that are described, verified, or backed by evidence. |
| Recognition | Result | Record of the result | Only an authorized party grants recognition, using open criteria. The verifier is independent of the person whose result they verify. The person can take the record with them. |
| Money | Participant | Organization | Participants pay only for what they cannot transfer to their own agent (section 5). |
| Shared rules | Proposal | Pack and documents | Changes go through the section steward (section 6). |

### 3.1. Method Library

The Method Library is open and federated. It incorporates other authors' methods through links and format conversion. The owner edits the source. The Library distinguishes the method, its description, and evidence of its application. Information about an individual's use, such as which method they chose or mastered and which revision they used, is separate from the Library and stays under that person's control. A separate design effort defines how the Library works. The current decision is to use a single repository with one record per method. Each record points to the author's source. A release includes the full text of the description alongside the record and identifies the source. Changes from other authors follow the rules in section 6. To get started, users need an index organized by task and instructions on how to use the Library.

### 3.2. Evidence and verification

A description or a successful test does not prove that a method works. People verify methods. Different people optimize for different goals, and methods depend on context. The ecosystem therefore organizes testing and records the basis for verification, including who verified a method and how, rather than declaring one method the best. The hypothesis is that the best verified methods spread faster than the rest.

The community assigns each method description in the Library a status: described, verified, or backed by evidence. It uses evidence of application, open criteria, and verifiers independent of the method author (principle 8.2). Changes to the status rules go through the section steward (principle 9.1). This status does not recognize a person's result. An authorized party grants that recognition under the Recognition flow in section 3. Who acts on behalf of the community and how they gain that authority remain open questions.

### 3.3. Key distinctions from the MIMDEV document set

This document references the source rather than reproducing it. These five distinctions establish who pays and who develops, where a difficulty goes, what state a method is in, when help is sufficient, and who owns the content. They supply the conditions for sections 3.1–3.2 and 5. The person who pays is not always the person who develops (MIMDEV52:3-4). A difficulty goes back to the branch that can resolve it (MIMDEV52:2.1). A method may have been applied, have been developed, or still be in development (MIMDEV52:8). Help is sufficient when changes in behavior are visible (MIMDEV52:7.2). Conflicts arise between levels, and the gains and losses at each level are made explicit (MIMDEV1:2.3). The owner of the result that receives the content stores it (MIMDEV52:11-12).

## 4. Entering the ecosystem

There are several ways in, and none is mandatory. A person can get value through open access at an AI provider without creating an account. They can also create an account and join the club without buying anything, or pay for access to a non-portable contribution. The community selects members for its active core based on their involvement in collaborative work (principle 3.3). Collaborative formats for the active core, such as workshops, are for the core. The club is not the core, and the core controls access to these formats under its own rules. Buying something is not a condition of membership. There is no ladder to climb: no axis requires a specific value on another. Paid access is not necessary for membership, and joining the active core does not require a particular mastery stage. AI environment variants and platform relationships are not stages.

Participants do not disappear without anyone noticing. Each participant has a traceable state on the axes in section 1, so it is visible when someone gets stuck (principle 3.4).

## 5. Economics by type of relationship

Payment has one basis: a non-portable contribution, meaning something a person cannot transfer to their own agent without losing functionality. The table lists its types. The organization provides everything else for free or through an AI provider.

| Type of relationship | What people pay for | What they do not pay for |
|---|---|---|
| Ongoing organizational contribution | Results that count toward progress, recognition, group comparison, organized collaborative work, and maintenance of a Template-based IWE that the organization runs (principle 7.4). Providers are starting to give AI assistants their own computing resources. If those resources can reproduce the maintenance service without loss of functionality, the organization removes it from paid access. Check this each time this section is reviewed. | Methods, configured roles, the environment template, and having one's own agent check an assignment are free. |
| Another person's time and commitment | Mentoring, cohorts, and practicums: the buyer pays for a person's attention and commitment. | The subscription does not include these. |
| Organizational contract | Taking responsibility for the process and bringing people together to build a pipeline for a client organization. The client's own agent cannot replace the provider. | The organization does not sell this service to individual participants. |
| Author compensation | Royalties for methods published in the Method Library. The organization's strategy defines the mechanism. | The right to publish is open. |

**Points and bonuses.** Points recognize active participation. Anyone can count their own points, but only the issuer can recognize them and accept them as payment. The issuer is the organization that issues the points and has the authority to accept them. Bonuses are separate: participants can use them to pay. The platform awards points in a game-like mode so people can see how their activity changes over time. A free account is enough for this (principle 7.3). People can sign in to see their points, including from an AI provider's chat. The platform pack describes how this works. Paid access adds bonuses and the option to appear on a shared list and compare results with the group. A person appears on the list only with their consent. Points show activity and recognition. They do not replace the five dimensions of development (ECO.CONCEPT.001 §9 “How development is verified”; principle 8.6).

**Data.** A person's data belongs to them. Export and deletion are always available, regardless of payment (principle 5.3). When a person requests deletion, the platform deletes its copy of their materials and the associated search index, anonymizes event records, and sends confirmation. The platform pack describes the procedure. When a person changes AI providers or switches AI environment variants, the organization transfers everything it is responsible for and ensures that the new setup works at least as well as the old one. The person transfers anything the provider stores itself, such as chat history. The platform combines data from multiple people for comparison only with their consent.

**The organization makes five types of contribution:** through the platform, it provides model-free computation, data storage, maintenance and ease of use, and recognition tracking. The organization itself grants recognition under its authority and provides people whose time and attention are paid for as human time.

## 6. Changing shared rules

The steward of the shared sections (definition, boundaries, concept, principles, architecture, and creation methods) accepts or rejects proposals and explains the decision. Domain owners are responsible for domain-specific sections such as the Promotion Funnel. Proposals come in as merge requests. References to external sources use links. If two owners use conflicting definitions, the steward decides and records the decision as a distinction.

The environment can propose improvements to itself within its authority, but the person decides (principle 9.3). For shared ecosystem rules, the agent prepares the proposal and the steward decides.

The rule that a person decides also applies to agents that run on the platform on a schedule on someone's behalf. This differs from improving the environment itself. The person receives the agent's result as a proposal in their AI environment and accepts or rejects it. Payment for this service rests on the organization's non-portable contribution under section 5. Running on the platform on a schedule does not, by itself, prove that the contribution is non-portable (principle 7.1).

## 7. Document readiness criterion

A reader who knows only this document and the documents it references must be able to answer these questions: Who are the participants, and what are their four independent axes? What are the eight pipeline roles, apart from the pipeline creator roles, and what are the three ways to perform them? What are the six flows, and what cannot be transferred to one's own agent? What involves payment, and what does not? How does someone propose a change to a shared rule?

## Open questions

- The criterion for handing over the steward role for the shared sections and the complete list of domain owners (ECO.BC.001, §7).
- How to connect a method's lifespan to the author's role when paying royalties. The organization's strategy defines the mechanism.
- Local chapters: only the division between a shared core (standards, platform, and classification schemes) and local edges (language, case studies, compliance with local rules, and local partners) is known. Open questions include who stewards the shared material, who owns the local material, how local cases feed back into the Method Library, and how the arrangement fits providers' app catalog rules. There is no method until the first practical experience. Section 1.1 gives the general principle for multiple organizations but does not define a local chapter.
- How to relate groupings based on several characteristics (beginner, expert, professional) to the axes in section 1. For now, the platform pack describes these groupings without introducing them as stages.

## What this document does not cover

- The design of the platform and IWE as systems: [Platform and IWE Architecture DP.ARCH.001](https://github.com/aisystant/PACK-digital-platform/blob/main/pack/digital-platform/02-domain-entities/DP.ARCH.001-platform-architecture.md) (PACK-digital-platform). A section on the systems that make up the ecosystem is to describe them by type and link to their descriptions.
- Specific participation paths for the current year, environment configurations, prices, pricing tiers, figures, or timelines (the organization's strategy, annual plan, and PACK-digital-platform).
- The registry of subscription features and the list of AI environment variants (PACK-digital-platform).
- Tokens, issuance, or the reward hierarchy.
- A description of the Community of Engineer-Managers and its instructional methods (the Community of Engineer-Managers pack (not published in English)).

