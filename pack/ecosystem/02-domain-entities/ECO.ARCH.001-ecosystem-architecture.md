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
  roles and how participants perform them, flows from Method to Recognition, types
  of economic relationships, and how shared rules change.'
type: architecture
---

# Intelligence Development Ecosystem Architecture

> **How to read this document.** This document describes how this type of ecosystem works: who acts in it, what they do, what flows where, which relationships involve payment, and how shared rules change. The Intelligence Development Ecosystem Concept (ECO.CONCEPT.001) explains why the ecosystem exists. The Intelligence Development Ecosystem Principles (ECO.PRIN.001) set out the rules for acting within it. The domain contract (ECO.BC.001) defines the scope and who owns the content. This document does not cover specific products, prices, figures, or forms of participation for the current year. Those belong in the organization's strategy and the Platform Pack. The text is concise so that an AI agent can use it directly: objects, relationships, and rules.

## 1. Participants and their state axes

The ecosystem has four types of participants (see ECO.BC.001, §3): organizations, people, communities, and technical systems. Four independent axes describe a participant's state. None is a Role.

| Axis | What it shows | Example values | What it does not show |
|---|---|---|---|
| Mastery stage | Which methods a person masters and how they apply them | The Creator Pack (PACK-personal) defines the values | Membership and relationship with the Platform |
| Membership state | How a person relates to the community | Outside the club, in the club, in the active core | Mastery and relationship with the Platform |
| AI Environment option | Where the person's Environment runs and what it supports | Vendor-hosted (a vendor chat or a Community of Engineer-Managers test environment with Platform MCP), template-based, self-managed | Mastery stage, membership, and relationship with the Platform |
| Relationship with the Platform | Which Platform Services a person uses | No account, an account, paid access to non-portable contributions (what a person cannot move to their own agent without losing functionality; section 5) | Mastery and Role |

The AI Environment option depends on how the person works, not on Mastery stage or payment (principle 3.5). The axes are independent: a value on one axis does not determine a value on another. Mastery stage remains an axis in its own right, with values defined in the Creator Pack. It is not an access or payment tier.

### 1.1. Multiple organizations and a shared foundation

One team can support the ecosystem while working for several organizations under different operating conditions. The team shares as much of the foundation as possible. It can maintain shared Knowledge, information, and Method Library pointers in one place, while the owners retain the source material for Method descriptions (section 3.1; ECO.BC.001, §4). Each organization handles separately what its operating conditions require, such as access points to Knowledge. Different operators run these access points, but they can share the code.

## 2. Pipeline Roles

An Iron Human is a hybrid System that a person and their AI Environment form by working together (ECO.D.029). It differs from the “agent with AI” in the MIMDEV set: it includes both the person as an actor and the Environment, which develops separately. The Iron Human pipeline is a set of Roles that together create the conditions for a person and their AI Environment to develop. A Role is a Functional Position that defines what to do and with what authority. It is not a person or a program. A System with a boundary performs the Role: a person, an AI agent, a program, a community, or a combination of these (principle 3.1).

**Pipeline Roles** (eight):

| Role | Function |
|---|---|
| Leader | Sets an example and establishes the norm, inspiring the learner |
| Promoter | Brings in new participants |
| Tutor | Guides the Development Trajectory |
| Subject Specialist | Identifies errors in thinking and work in the Domain |
| Assessor | Measures the result |
| Certifier | Certifies what the participant achieves |
| AI Environment Assembler | Assembles and configures the Environment for the person's work |
| Study Group Organizer | Brings people together to work jointly |

**Pipeline creator Roles** (who builds the pipeline itself; the names describe the functions, and the organization decides who performs them):

| Role | Function |
|---|---|
| Culture Advocate | Spreads the culture of development |
| Methodologist | Develops methods and the rules for developing them |
| Instructional Method Specialist | Maintains shared teaching methods for all programs in a single source in the organization's Pack. These methods cover how to teach: lesson steps, checks, hints, and practice. The specialist checks how Role Performers apply them and advises course authors and Mentors. The Methodologist sets the rules for developing methods. The Program Architect assembles the full program. The Community of Engineer-Managers pack (not published in English) calls this Role Program Designer (MIM.R.008). |
| Program Architect | Combines methods and Roles into a program |
| Dean | Oversees the construction and operation of the pipeline |
| Mentor Trainer | Prepares people to perform Roles |
| Component Supplier | Provides models, tools, and Environments |

**Three ways to perform a Role.** A participant performs the Role themselves with their own AI, delegates it to the organization's AI agent, or delegates it to another person, such as a Mentor or Community Member. Section 5 builds on this observation: a highly capable person can perform almost any Role themselves, but most people find it hard to get started. Delegation is where paid value arises.

**A community is a Role Performer, not a Role.** It performs the Leader Role by setting norms, the Promoter Role by bringing in new participants, and the Subject Specialist Role in Case Reviews.

**Keep the terms distinct.** In this document, “pipeline” refers only to the Role model. The Promotion Funnel (ECO.PIPE.001) and the Talent Development Funnel (ECO.PIPE.002) are funnels, not pipelines. A Leader is a Role. A Lead is a prospective participant (ECO.SYS.001).

## 3. Flows

Six things flow through the ecosystem. Each has a source, a recipient, and a condition.

| Flow | From | To | Condition and rule |
|---|---|---|---|
| Method | Author | Method Library | The author retains the source. The Method Library keeps the information and a pointer. It preserves authorship, revisions, and the license. |
| Application | Method Library | AI Environment and person | The person or their Environment selects a Method that fits the task, conditions, and performer. The performer applies it in their work. |
| Evidence | Application | Method Library | Evidence shows who applied the Method, under what conditions, and with what result. The Library keeps minimal usage records without personal data. Comparison with a group requires the participant's consent. Method statuses distinguish “described,” “verified,” and “supported by evidence.” |
| Recognition | Result | Record of the result | Only an authorized party grants Recognition against open criteria. The Verifier is independent of the person they assess. The person can take the record with them. |
| Money | Participant | Organization | Payment covers only what the participant cannot move to their own agent (section 5). |
| Shared rules | Proposal | Pack and documents | The Section Maintainer handles the proposal (section 6). |

### 3.1. Method Library

The Method Library is open and federated. It links to and converts methods from other authors. Owners edit their methods at the source. The Method Library distinguishes the Method, its description, and evidence of its application. Information about a person's own use—which Method they choose, which they master, and which revision they use—is separate from the Method Library and remains under their control. The Method Library Architecture is still in development. The current design uses one Repository and one record per Method. Each record points to the author's source, and the rules in section 6 govern changes from other authors. Getting started requires a task-based index and instructions for using the Method Library.

### 3.2. Evidence and Verification

A description or a successful test does not prove that a Method works. People act as Method Verifiers. Different people optimize for different objectives, and methods depend on context. The ecosystem therefore organizes testing and documents who verifies each Method and how. It does not declare a best Method. The hypothesis is that the best verified methods spread faster than the rest.

The community assigns a Method description its status in the Method Library: “described,” “verified,” or “supported by evidence.” It uses evidence of application, open criteria, and Verifiers who are independent of the Method author (principle 8.2). The Section Maintainer handles changes to the status rules (principle 9.1). This is separate from Recognition of a person's result, which an authorized party grants through the Recognition flow in section 3. Who acts on behalf of the community and how they receive that authority remain open questions.

### 3.3. Key Distinctions from the MIMDEV set

Use the references rather than copying the source. These five Distinctions establish who pays and who develops, where a difficulty goes back, what state a Method is in, when help is sufficient, and who owns the content. Without them, sections 3.1–3.2 and 5 leave out essential conditions. The person who pays is not always the person receiving development support (MIMDEV52:3-4). A difficulty goes back to the branch that can resolve it (MIMDEV52:2.1). A Method can be in use, fully developed, or under development (MIMDEV52:8). Help is sufficient when changes in behavior are visible (MIMDEV52:7.2). Conflicts arise between levels; state what each level gains and loses (MIMDEV1:2.3). The owner of the receiving result keeps the content (MIMDEV52:11-12).

## 4. Entering the ecosystem

The ecosystem has several entry points. None is mandatory. A person can get value through open access with an AI vendor without creating an account. They can also create an account and join the club without buying anything, or pay for access to non-portable contributions. The community selects members of its active core based on their involvement in joint work (principle 3.3). The active core's joint work formats, such as Workshops, are for the core. The club is not one of these formats. The core sets and applies its own access rules. Membership does not require a purchase. Nothing in the ecosystem requires people to “move up a ladder.” No axis requires a particular value on another: membership does not require paid access, and joining the active core does not require a particular Mastery stage. AI Environment options and relationships with the Platform are not stages.

No participant drops out of view without anyone noticing. Each participant has a traceable state along the axes in section 1, so it is visible when someone gets stuck (principle 3.4).

## 5. Economics by relationship type

Payment has one basis: a non-portable contribution, meaning something a person cannot move to their own agent without losing functionality. The table lists the types. The organization provides everything else for free or through an AI vendor.

| Relationship type | What payment covers | What payment does not cover |
|---|---|---|
| Ongoing contribution from the organization | A result that counts; Recognition; comparison with a group; organized joint work; and maintenance of a template-based Environment that the organization operates (principle 7.4). The basis for charging for maintenance may change: vendors are starting to give AI assistants their own compute resources. If these resources can reproduce the maintenance without loss of functionality, remove maintenance from paid access. Check this at each Review of this section. | Methods, configured Roles, the Environment Template, and assignment checks by the person's own agent are free. |
| Another person's time and commitment | Mentoring, learning streams, and Workshops. The participant pays for a person's attention and commitment. | The subscription does not include these. |
| Organizational contract | Taking responsibility for the process and bringing people together to build a pipeline for a client organization. The client's own agent cannot replace the provider. | The organization does not sell this to individual participants. |
| Author compensation | Payments to authors for methods they publish in the Method Library. The organization's strategy defines the mechanism. | Publication is open. |

**Points and bonuses.** Points recognize active participation. A person can tally their own points, but only the issuer can officially recognize them and accept them as payment. The issuer is the organization that issues the points and has the authority to accept them. Bonuses are separate: people can use them to pay. The Platform awards points in game mode so people can see how their activity changes over time. A free account is enough for this (principle 7.3). A person can sign in to see their points, including from an AI vendor's chat. The Platform Pack describes how this works. Paid access adds bonuses and the option to join a shared list and compare results with a group. A person appears on the list only with their consent. Points show activity and Recognition. They do not replace the five dimensions of development (ECO.CONCEPT.001, §9, “How development is assessed”; principle 8.6).

**Data.** A person owns their data and can always export or delete it, whether or not they pay (principle 5.3). On request, the organization deletes its copy of the person's materials and their search index, anonymizes event records, and confirms the deletion to the person. The Platform Pack describes the procedure. When a person changes AI vendor or AI Environment option, the organization transfers everything it is responsible for and makes sure it works at least as well with the new vendor. The person transfers anything the vendor itself stores, such as chat history. The organization collects data from multiple people for comparison only with their consent.

**The Platform contributes in five ways:** computation without a model, data storage, maintenance and convenience, Recognition, and people's time and attention. An authorized organization grants Recognition. Payment for people's contributions covers their time.

## 6. Changing shared rules

The Shared Sections Maintainer accepts or rejects proposals and explains why. The shared sections cover the definition, boundaries, Concept, principles, Architecture, and creation methods. Domain owners maintain Domain-specific sections, such as those on promotion funnels. Submit proposals as pull requests and link to external sources. If two owners use conflicting definitions, the maintainer decides and records the decision as a Distinction (ECO.BC.001, §7).

The Environment can propose improvements to itself within its authority. A person decides whether to accept them (principle 9.3). For shared ecosystem rules, the agent prepares the proposal and the maintainer decides.

The rule that a person decides also applies to agents that run on a schedule on the Platform on someone's behalf. This is separate from improvements to the Environment itself. The agent delivers its result as a proposal in the person's AI Environment, and the person accepts or rejects it. The basis for charging for this Service is the organization's non-portable contribution under section 5. Running on a schedule on the Platform does not by itself prove that the contribution is non-portable (principle 7.1).

## 7. Document readiness criterion

A reader who knows only this document and the documents it references can answer these questions: Who are the participants, and what are their four independent state axes? What are the eight pipeline Roles, and what are the three ways to perform them? The pipeline creator Roles are listed separately. What are the six flows, and what can participants not take with them? What do they pay for, and what is free? How does someone propose a change to a shared rule?

## Open questions

- What criterion governs the handover of the Shared Sections Maintainer Role, and who are all the Domain owners (ECO.BC.001, §7)?
- How should the lifetime of a Method affect payments to its author? The organization's strategy defines the mechanism.
- Local chapter: the only established split is between the shared core (standards, Platform, and classification schemes) and local edges (language, cases, compliance with local rules, and local partners). It remains open who maintains the shared parts, who owns the local parts, how local cases return to the Method Library, and how the arrangement fits AI vendors' app directory rules. No Method exists until there is practical experience. Section 1.1 gives the general principle for multiple organizations but does not define local chapters.
- How do participant groupings based on several characteristics, such as novice, expert, or professional, relate to the axes in section 1? The Platform Pack describes these groupings. They do not introduce additional stages.

## What this document does not cover

- The Platform and IWE as Systems: see [Platform and IWE Architecture DP.ARCH.001](https://github.com/aisystant/PACK-digital-platform/blob/main/pack/digital-platform/02-domain-entities/DP.ARCH.001-platform-architecture.md) (PACK-digital-platform). A separate section will describe the Systems that make up the ecosystem by type and link to their descriptions.
- Specific participation paths for the current year, Environment configurations, prices, rates, figures, or timelines. See the organization's strategy, annual plan, and PACK-digital-platform.
- The Registry of subscription Features and the list of AI Environment options. See PACK-digital-platform.
- Tokens, issuance, and the reward hierarchy.
- The Community of Engineer-Managers and its methods. See the Community of Engineer-Managers pack (not published in English).

