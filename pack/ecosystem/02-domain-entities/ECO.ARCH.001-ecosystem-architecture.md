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
source: MIMDEV1:2.3, MIMDEV52:2.1, ECO.CONCEPT.001, ECO.PRIN.001
status: active
summary: 'How the ecosystem works: its participants and their state axes, the pipeline
  roles and how participants perform them, streams from method to recognition, types
  of economic relationships, and how shared rules change.'
type: architecture
---

# Intelligence Development Ecosystem Architecture

> **How to read this document.** This document describes how this type of ecosystem works: who acts in it, what they do, what flows where, which relationships involve payment, and how shared rules change. The Intelligence Development Ecosystem Concept (ECO.CONCEPT.001) explains why the ecosystem exists. The Intelligence Development Ecosystem Principles (ECO.PRIN.001) set the rules for action. The domain contract (ECO.BC.001) defines what is in scope and who owns the content. This document does not cover specific products, prices, figures, or forms of participation for the current year. Those belong in the organization’s strategy and the platform pack. The text is concise so that an AI agent can use it: objects, relationships, and rules.

## 1. Participants and their state axes

The ecosystem has four types of participants (see ECO.BC.001, §3): organizations, people, communities, and technical systems. Four independent axes describe a participant’s state. None of them is a role.

| Axis | What it shows | Example values | What it does not show |
|---|---|---|---|
| Mastery stage | Which methods a person has mastered and how they apply them | The Creator pack (PACK-personal) defines the values | Membership and relationship with the platform |
| Membership status | How a person relates to the community | Outside the club, in the club, in the active core | Mastery and relationship with the platform |
| AI environment option | Where the person’s environment runs and what it covers | Vendor-hosted (a vendor chat or a Community of Engineer-Managers setup with platform MCP), template-based, self-managed | Mastery stage, membership, and relationship with the platform |
| Relationship with the platform | Which platform services a person uses | No account, an account, paid access to non-portable contributions (what the person cannot move to their own agent without losing functionality; section 5) | Mastery and role |

The AI environment option depends on how the person works, not on their mastery stage or whether they pay (principle 3.5). The axes are independent: a value on one does not determine a value on another. Mastery stage is an axis in its own right, with values defined in the Creator pack. It is not an access or payment tier.

### 1.1. Multiple organizations and a shared foundation

One team can support the ecosystem while working for several organizations under different operating conditions. The team makes as much of the foundation shared as possible. It can maintain common knowledge, Method Library records, and pointers in one place, while the owners retain the source descriptions of their methods (section 3.1, ECO.BC.001 §4). Each organization handles what its own conditions require separately, such as knowledge access points. These have separate operators but can share code.

## 2. Pipeline roles

The **Iron Human** is a hybrid system formed by a person and their AI environment working together (ECO.D.029). It differs from the “agent with AI” in the MIMDEV-collection: it includes both the person as an actor and the AI environment, which develops separately. The Iron Human pipeline is a set of roles that together create conditions for the person and their AI environment to develop. A role is a Functional Position: it defines what to do and what authority it carries. It is not a person or a program. A system with a boundary performs the role: a person, an AI agent, a program, a community, or a combination of them (principle 3.1).

**Pipeline roles** (eight):

| Role | Function |
|---|---|
| Leader | Sets an example and establishes the norm that inspires the learner |
| Promoter | Brings in new participants |
| Tutor | Guides the Development Trajectory |
| Subject Specialist | Identifies errors in thinking and practice within the subject |
| Assessor | Measures the result |
| Certifier | Certifies what the participant achieves |
| AI Environment Assembler | Builds and configures the environment for the person’s work |
| Learning Group Organizer | Brings people together to work collaboratively |

**Pipeline creator roles** (the roles that build the pipeline itself; the names describe their functions, and the organization decides who performs them):

| Role | Function |
|---|---|
| Culture Advocate | Spreads the culture of development |
| Methodologist | Develops methods and the rules for developing them |
| Instructional Methods Lead | Maintains a single source in the organization’s pack for the teaching approach shared by all programs: lesson steps, checks, hints, and practice. Checks how Role Performers apply it and advises course authors and Mentors. The Methodologist sets the rules for developing methods. The Program Architect assembles the program as a whole. In the Community of Engineer-Managers pack (not published in English), this role is called Program Designer (MIM.R.008) |
| Program Architect | Assembles methods and roles into a program |
| Dean | Oversees the construction and operation of the pipeline |
| Mentor Trainer | Prepares people to perform roles |
| Component Provider | Supplies models, tools, and environments |

**Three ways to perform a role.** A participant performs the role with their own AI, delegates it to the organization’s AI agent, or delegates it to another person, such as a Mentor or a community member. Section 5 rests on this observation: a highly capable person can perform almost any role themselves, but most people struggle to get started. What they pay for arises from delegation.

**A community is a Role Performer, not a role.** It performs the Leader role by setting the norm, the Promoter role by bringing in new participants, and the Subject Specialist role in Case Reviews.

**Keep the terms distinct.** In this document, “pipeline” refers only to the role model. The Promotion Funnel (ECO.PIPE.001) and the Talent Development Funnel (ECO.PIPE.002) are funnels, not pipelines. A Leader is a role; a Lead is a potential participant (ECO.SYS.001).

## 3. Streams

Six things flow through the ecosystem. Each has a source, a recipient, and a condition.

| Stream | Source | Recipient | Condition and rule |
|---|---|---|---|
| Method | Author | Method Library | The author keeps the source. The Method Library keeps the record and a pointer. The record preserves authorship, revisions, and the license |
| Application | Method Library | AI environment and person | The person applies the method in their work. The person or their environment chooses a method that fits the task, conditions, and Role Performer |
| Evidence | Application | Method Library | Evidence records who applied the method, under what conditions, and with what result. The library tracks only essential usage information, without personal data. Group comparison requires participant consent. The library distinguishes between methods that are described, verified, or supported by evidence |
| Recognition | Result | Result record | Only an authorized party grants recognition, using open criteria. The reviewer is independent of the person under review. The person can take the record with them |
| Money | Participant | Organization | Payment covers only what a participant cannot move to their own agent (section 5) |
| Shared rules | Proposal | Pack and documents | Proposals go through the section steward (section 6) |

### 3.1. Method Library

The Method Library is open and federated. It adds methods from other authors by linking to them and converting them to the library’s format. The owners edit the originals. The library distinguishes between a method, its description, and evidence of its application. Records of an individual’s use, including which method and revision they chose and mastered, are separate from the Method Library and remain under the person’s control. The library’s design is still in progress. The current design calls for a single repository and one record per method. Each record links to the method at the author’s source. Changes from other authors follow the rules in section 6. To get started, users need an index organized by task and instructions for using the library.

### 3.2. Evidence and verification

Neither a description nor one successful test proves that a method works. People verify methods. Different people optimize for different objectives, and methods depend on context. The ecosystem therefore organizes testing and documents who verified a method and how, rather than declaring one method the best. The hypothesis is that the best verified methods spread faster than the rest.

The community assigns a status to a method description in the Method Library: described, verified, or supported by evidence. It uses evidence from application and open criteria. Reviewers are independent of the method author (principle 8.2). Changes to the status rules go through the section steward (principle 9.1). A method’s status is not recognition of a person’s result. An authorized party grants that recognition through the Recognition stream in section 3. The ecosystem has not yet defined who acts on behalf of the community or how they gain that authority.

### 3.3. Foundational Distinctions from the MIMDEV collection

Use references rather than copies. These Distinctions establish who pays and who develops, where a difficulty goes for resolution, what state a method is in, when help is sufficient, and who owns the content. Without them, sections 3.1–3.2 and 5 lack the conditions they rely on. The person who pays is not always the person who develops (MIMDEV52:3-4). A difficulty goes back to the branch that can resolve it (MIMDEV52:2.1). A method can be in use, fully developed, or still in development (MIMDEV52:8). Help is sufficient when behavior visibly changes (MIMDEV52:7.2). Conflicts arise between levels. Name the gains and losses they involve (MIMDEV1:2.3). The owner of the result that receives the content stores it (MIMDEV52:11-12).

## 4. Entering the ecosystem

There are several ways to enter, and none is mandatory. A person can get value through open access at an AI provider without an account, create an account and join the club without buying anything, or pay for access to non-portable contributions. The community selects people for the active core based on their involvement in collaborative work (principle 3.3). Collaborative formats such as workshops serve the active core. The club is not the active core, and the core sets and applies its own access rules for these formats. Membership does not require a purchase. The ecosystem has no ladder to climb. No axis requires a particular value on another: membership does not require paid access, and entry to the active core does not require a particular mastery stage. AI environment options and platform relationships are not stages.

The ecosystem does not silently lose track of participants. Each participant has a traceable state on the axes in section 1, so it is visible when someone gets stuck (principle 3.4).

## 5. Economic relationships

Payment has one basis: a non-portable contribution. This is something a person cannot move to their own agent without losing functionality. The table lists the types of contribution. The organization provides everything else for free or through an AI provider.

| Type of relationship | What payment covers | What payment does not cover |
|---|---|---|
| Ongoing organizational contribution | Credit for a result, recognition, group comparison, organized collaborative work, and maintenance of a template-based environment managed by the organization (principle 7.4). The basis for charging for maintenance can change: providers are starting to give AI assistants their own computing resources. If those resources can provide the same maintenance without losing functionality, remove it from paid access. Check this each time this section is reviewed | Methods, configured roles, the environment template, and assignment checks by the person’s own agent are free |
| Another person’s time and commitment | Mentoring, learning cohorts, and practicums. The buyer pays for a person’s attention and commitment | A subscription does not include these |
| Organizational contract | Responsibility for the process and bringing people together to build a pipeline for the client organization. The client’s own agent cannot replace the party that does this work | The organization does not sell this to individual participants |
| Author compensation | Royalties for methods published in the Method Library. The organization’s strategy defines the mechanism | The right to publish is open |

**Points and bonuses.** Points recognize what a person does. Anyone can track their own points, but only the issuer, the organization that issues them and has the right to accept them, can officially recognize them and accept them as payment. Bonuses are separate: people can use them to pay. The platform awards points as part of a game so people can see how their activity changes over time. A free account is enough (principle 7.3). People can sign in to see their points, including from an AI provider’s chat. The platform pack describes how this works. Paid access adds bonuses and the option to appear on a shared list and take part in group comparison. The platform lists a person only with their consent. Points show activity and recognition. They do not replace the five measures of development (ECO.CONCEPT.001 §9, “How development is verified”; principle 8.6).

**Data.** People own their data and can always export or delete it, whether or not they pay (principle 5.3). When a person requests deletion, the organization deletes its copy of their materials and the search index for those materials, anonymizes event records, and sends confirmation. The platform pack describes the procedure. When a person changes AI providers or AI environment options, the organization transfers everything it is responsible for and makes sure it works at least as well with the new provider. The person transfers what the provider stores, such as their chat history. The organization collects data from multiple people for comparison only with their consent.

**The platform makes five types of contribution:** computing other than model inference, data storage, maintenance and convenience, recognition, and people’s time and attention. An authorized organization grants recognition. Payment for people’s involvement covers their time.

## 6. Changing shared rules

The shared-section steward accepts or rejects proposals and explains why. The shared sections cover the definition, boundaries, concept, principles, architecture, and design methods. Domain-specific sections, such as those on promotion funnels, have domain owners. Submit proposals as pull requests and link to external sources. If two owners’ definitions conflict, the steward decides and records the decision as a Distinction (ECO.BC.001, §7).

The environment can propose improvements to itself within its authority. The person decides (principle 9.3). For shared ecosystem rules, the agent drafts the proposal and the steward decides.

The rule that the person decides also applies to agents that run on a schedule on the platform on a person’s behalf. This mechanism is distinct from improvements to the environment itself. The person receives the agent’s result as a proposal in their AI environment and accepts or rejects it. Payment for this service requires a non-portable contribution from the organization, as defined in section 5. Running on the platform on a schedule does not by itself establish that the contribution is non-portable (principle 7.1).

## 7. Document readiness criterion

A reader who knows only this document and the documents it references can answer these questions: Who participates, and what are the four independent state axes? What are the eight pipeline roles, distinct from the pipeline creator roles, and what are the three ways to perform them? What are the six streams, and what is non-portable? What does payment cover, and what does it not cover? How does someone propose a change to a shared rule?

## Open questions

- What qualifies someone to take over as shared-section steward, and who are all the domain owners (ECO.BC.001, §7)?
- How should a method’s lifetime relate to the author’s role in royalty payments? The organization’s strategy defines the mechanism.
- For local chapters, the only established distinction is between a shared core (standards, platform, classification schemes) and local edges (language, case studies, compliance with local rules, local partners). It remains unclear who stewards the shared material and who owns the local material, how local case studies flow back into the Method Library, and how chapters comply with providers’ app marketplace rules. There is no method yet; it awaits the first practical experience. Section 1.1 describes the general principle for multiple organizations but does not define local chapters.
- How do participant profiles such as beginner, expert, and professional, each based on several characteristics, map to the axes in section 1? The platform pack currently describes these profiles. This document does not introduce them as stages.

## What this document does not cover

- How the platform and IWE work as systems: see [Platform and IWE Architecture DP.ARCH.001](https://github.com/aisystant/PACK-digital-platform/blob/main/pack/digital-platform/02-domain-entities/DP.ARCH.001-platform-architecture.md) (PACK-digital-platform). A future section will describe the systems that make up the ecosystem by type and link to their descriptions.
- Specific participation paths for the current year, environment configurations, prices, plans, figures, and timelines (the organization’s strategy, annual plan, and PACK-digital-platform).
- The subscription feature registry and the list of AI environment options (PACK-digital-platform).
- Tokens, issuance, and the reward hierarchy.
- A description of the Community of Engineer-Managers and its teaching approaches (the Community of Engineer-Managers pack (not published in English)).

