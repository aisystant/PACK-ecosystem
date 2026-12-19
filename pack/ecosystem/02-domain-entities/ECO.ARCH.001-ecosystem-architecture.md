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
summary: 'How the ecosystem works: participants and their state axes, pipeline roles
  and how to perform them, flows from method to recognition, types of economic relationships,
  and how shared rules change.'
type: architecture
---

# Intelligence Development Ecosystem Architecture

> **How to read this document.** This document describes how the ecosystem works as a type: who acts in it, what they do, what flows where, which relationships involve payment, and how shared rules change. The Intelligence Development Ecosystem Concept (ECO.CONCEPT.001) explains why the ecosystem exists. The Intelligence Development Ecosystem Principles (ECO.PRIN.001) set the rules for acting within it. The domain contract (ECO.BC.001) defines what is in scope and who owns the content. Specific products, prices, figures, and forms of participation for the current year belong in the organization’s strategy and the platform pack. The text is concise so an AI agent can use it: objects, relationships, and rules.

## 1. Participants and their state axes

The ecosystem has four types of participants (see ECO.BC.001, §3): organizations, people, communities, and technical systems. Four independent axes describe a participant’s state. None of them is a role.

| Axis | What it shows | Example values | What it does not show |
|---|---|---|---|
| Mastery stage | Which methods a person has mastered and how they apply them | The Creator pack (PACK-personal) defines the values | Membership or relationship with the platform |
| Membership state | How a person relates to the community | Outside the club, in the club, in the active core | Mastery or relationship with the platform |
| AI environment option | Where the person’s environment runs and what it supports | Vendor-hosted (the vendor’s chat or a Community of Engineer-Managers instance with platform MCP), template-based, or self-managed | Mastery stage, membership, or relationship with the platform |
| Relationship with the platform | Which platform services a person uses | No account, an account, or paid access to non-portable contributions (things the person cannot transfer to their own agent without losing functionality; see section 5) | Mastery or role |

The AI environment option depends on the person’s work requirements, not on their mastery stage or whether they pay (principle 3.5). The axes are independent: a value on one axis does not determine a value on another. Mastery stage remains an axis in its own right. The Creator pack defines its values, but it is not an access or payment tier.

### 1.1. Multiple organizations and a shared foundation

One team can support the ecosystem while working for several organizations under different operating conditions. The team builds a shared foundation and shares as much as possible. For example, it can maintain shared knowledge and the Method Library’s metadata and pointers in one place while the owners retain the source descriptions of their methods (section 3.1, ECO.BC.001 §4). Each organization handles what its own conditions require separately, such as knowledge access points. The operators differ, but the code can be shared.

## 2. Pipeline roles

An Iron Human is a hybrid system formed by a person and their AI environment working together (ECO.D.029). Unlike an “AI-enabled agent” in the MIMDEV kit, an Iron Human includes both the person as an actor and the environment, which is developed separately. The Iron Human pipeline is a set of roles that together create the conditions for the person and their AI environment to develop. A role is a Functional Position: it defines what to do and what authority the role carries. It is not a person or a program. A system with a boundary performs the role: a person, an AI agent, a program, a community, or a combination of these (principle 3.1).

**Pipeline roles** (eight):

| Role | Function |
|---|---|
| Leader | Sets the standard and shows what it looks like in practice, inspiring the learner |
| Promoter | Brings in new participants |
| Tutor | Guides the learner along their Development Trajectory |
| Subject Specialist | Identifies errors in thinking and practice within the subject area |
| Assessor | Measures the result |
| Certifier | Certifies what the participant has achieved |
| AI Environment Assembler | Assembles and configures the environment for the person’s work |
| Learning Group Organizer | Brings people together to work jointly |

**Pipeline creator roles** (these roles build the pipeline itself; the names describe the functions, and the organization decides who performs them):

| Role | Function |
|---|---|
| Culture Advocate | Spreads the culture of development |
| Methodologist | Develops methods and sets the rules for developing them |
| Instructional Method Specialist | Maintains the teaching methods shared by all programs in a single source in the organization’s pack. These methods cover lesson steps, checks, hints, and practice. The specialist checks how role performers apply them and advises course authors and mentors. The Methodologist sets the rules for developing methods. The Program Architect assembles the full program. In the Community of Engineer-Managers pack (not published in English), this role is the Program Designer (MIM.R.008). |
| Program Architect | Assembles methods and roles into a program |
| Dean | Oversees the construction and operation of the pipeline |
| Mentor Trainer | Prepares people to perform the roles |
| Component Supplier | Provides models, tools, and environments |

**Three ways to perform a role.** A participant performs the role themselves with their own AI, delegates it to the organization’s AI agent, or delegates it to a person such as a mentor or a Community Member. Section 5 rests on this observation: a capable person can perform almost any role themselves, but most people find it hard to get started. Delegation is where paid value arises.

**A Community is a Role Performer, not a role.** It performs the Leader role by setting the standard, the Promoter role by bringing in new participants, and the Subject Specialist role in Case Reviews.

**Keep these terms distinct.** In this document, “pipeline” refers only to the role model. The Promotion Funnel (ECO.PIPE.001) and the Talent Development Funnel (ECO.PIPE.002) are funnels, not pipelines. A Leader is a role; a Lead is a prospective participant (ECO.SYS.001).

## 3. Flows

Six things flow through the ecosystem. Each has a source, a recipient, and a condition.

| Flow | From | To | Condition and rule |
|---|---|---|---|
| Method | Author | Method Library | The author keeps the source. The Method Library keeps the metadata and a pointer. The record preserves authorship, versions, and the license. |
| Application | Method Library | AI environment and person | The person or their environment selects a method that fits the task, conditions, and performer. The performer applies it to the work. |
| Evidence | Application | Method Library | Record who applied the method, under what conditions, and with what result. Track only the minimum usage information and retain no personal data. Group comparison requires the participant’s consent. A method can be described, tested, or supported by evidence. |
| Recognition | Result | Result record | Only an authorized party grants recognition, using open criteria. The reviewer is independent of the person they assess. The participant can take the record with them. |
| Money | Participant | Organization | The organization charges only for what participants cannot transfer to their own agent (section 5). |
| Shared rules | Proposal | Pack and documents | Changes go through the section steward (section 6). |

### 3.1. Method Library

The Method Library is open and federated. It incorporates methods by other authors through links and conversion. The owners make edits at the source. The Method Library distinguishes the method, its description, and evidence of its application. Information about how a specific person uses a method—which method they choose or master and which version they use—is separate from the Method Library and remains under the person’s control. A separate initiative designs the Method Library. The current design calls for one repository and one record per method. Each record points to the method at the author’s source. Changes from other authors follow the rules in section 6. To get started, users need a task-based index and instructions for using the Method Library.

### 3.2. Evidence and verification

A description or a successful test does not prove that a method works. People act as method reviewers. Different people optimize for different objectives, and methods depend on context. The ecosystem therefore organizes testing and documents who verified a method and how, rather than declaring one method the best. The hypothesis is that the best tested methods spread faster than the rest.

The Community assigns each method description in the Method Library a status: described, tested, or supported by evidence. It uses evidence of application, open criteria, and reviewers who are independent of the method author (principle 8.2). Changes to the status rules go through the section steward (principle 9.1). This status is not recognition of a person’s result. An authorized party grants that recognition through the Recognition flow in section 3. Who acts on behalf of the Community and how they gain that authority remain open questions.

### 3.3. Foundational distinctions from the MIMDEV kit

Refer to the source rather than copying it. These distinctions identify who pays and who develops, where a difficulty goes, what state a method is in, when help is sufficient, and who owns the content. Without them, sections 3.1–3.2 and 5 lack the conditions needed to apply their rules. The person who pays is not always the person whose development the work supports (MIMDEV52:3-4). Route a difficulty back to the branch that can resolve it (MIMDEV52:2.1). A method can be in use, fully developed, or under development (MIMDEV52:8). Help is sufficient when behavior visibly changes (MIMDEV52:7.2). Conflicts arise across levels; name the gains and losses involved (MIMDEV1:2.3). The owner of the receiving result keeps the content (MIMDEV52:11-12).

## 4. Entry into the ecosystem

There are several ways to enter, and none is mandatory. A person can get value through open access at an AI vendor without an account, create an account and join the club without buying anything, or pay for access to non-portable contributions. The active core selects people based on their involvement in shared work (principle 3.3). Its collaborative formats, such as workshops, are for the active core. Club membership does not grant access to them. The active core controls access under its own rules. A purchase is not a condition of membership. There is no ladder to climb: no axis requires a specific value on another. For example, membership does not require paid access, and joining the active core does not require a specific mastery stage. AI environment options and platform relationships are not stages.

Participants do not quietly fall through the cracks. Each participant has a traceable state on the axes in section 1, so it is visible when someone gets stuck (principle 3.4).

## 5. Economics: types of relationships

There is one basis for payment: a non-portable contribution, meaning something a person cannot transfer to their own agent without losing functionality. The table lists the types. The organization provides everything else for free or through an AI vendor.

| Relationship type | What payment covers | What payment does not cover |
|---|---|---|
| Ongoing contribution from the organization | Credited results, recognition, group comparison, organized collaboration, and maintenance of a Template-based IWE that the organization operates (principle 7.4). The basis for charging for maintenance can change: vendors are starting to give AI assistants their own compute resources. If those resources can provide the same maintenance without loss of functionality, remove it from the paid offering. Check this whenever this section is reviewed. | Methods, configured roles, the environment template, and assignment checks by the participant’s own agent are free. |
| Another person’s time and commitment | Mentoring, learning streams, and practicums: the buyer pays for a person’s attention and commitment. | The subscription does not include these services. |
| Organizational contract | Responsibility for the process and for bringing people together to build a pipeline for a client organization. The client cannot replace the provider with its own agent. | Individual participants cannot buy this service. |
| Author compensation | Royalties for methods published in the Method Library. The organization’s strategy defines the mechanism. | The right to publish is open. |

**Points and bonuses.** Points recognize active participation. People can count their own points, but only the issuer—the organization that issues the points and has the authority to accept them—can officially recognize them and accept them as payment. Bonuses are separate: people can use them to pay. The platform awards points in a gamified mode so people can track how their activity changes over time. A free account is enough (principle 7.3). People can sign in to see their points, including from an AI vendor’s chat. The platform pack explains how this works. Paid access adds bonuses and the option to appear on a shared list and compare with the group. People appear on the list only if they consent. Points show activity and recognition. They do not replace the five dimensions of development (ECO.CONCEPT.001 §9, “How development is assessed”; principle 8.6).

**Data.** People own their data. They can always export or delete it, regardless of payment (principle 5.3). On request, the organization deletes its copy of the person’s materials and their search index, anonymizes event records, and sends confirmation. The platform pack describes the procedure. When a person switches AI vendors or environment options, the organization transfers everything it is responsible for and makes sure it works at least as well with the new vendor. The person transfers anything the vendor itself keeps, such as chat history. The organization collects data from multiple people for comparison only with their consent.

**The platform provides five types of contribution:** compute that does not use a model, data storage, maintenance and convenience, recognition, and people’s time and attention. An authorized organization grants recognition. Payment for human contributions covers people’s time.

## 6. Changing shared rules

The steward for shared sections (definition, boundaries, concept, principles, architecture, and methods for building the ecosystem) accepts or rejects proposals and explains why. Domain-specific sections, such as the Promotion Funnel, have a domain owner. Submit proposals as pull requests and link to external sources. If two owners’ definitions conflict, the steward decides and records the decision as a Distinction.

The environment can propose improvements to itself within its authority, but a person decides (principle 9.3). For shared ecosystem rules, the agent prepares the proposal and the steward decides.

The rule that a person decides also applies to agents that run on the platform on a schedule on a person’s behalf. This differs from improvements to the environment itself. The person receives the scheduled agent’s result as a proposal in their AI environment and accepts or rejects it. The basis for charging for this service is the organization’s non-portable contribution under section 5. Running on the platform on a schedule does not by itself make the contribution non-portable (principle 7.1).

## 7. Document readiness criterion

A reader who knows only this document and the documents it cites must be able to answer: Who participates, and what are the four independent axes? What are the eight pipeline roles, apart from the roles of its creators, and what are the three ways to perform them? What are the six flows, and what can participants not transfer to their own agent? What do people pay for, and what is free? How does someone propose a change to a shared rule?

## Open questions

- What criteria govern the transfer of the shared-section steward role, and who are all the domain owners (ECO.BC.001, §7)?
- How should the lifetime of a method affect the author’s role in receiving royalties? The organization’s strategy defines the mechanism.
- Local branches: only the split is clear. The shared core covers standards, the platform, and classification schemes. The local edges cover language, cases, compliance with local rules, and local partners. It remains unclear who stewards the shared core, who owns the local parts, how local cases return to the Method Library, and how local branches fit with vendor app catalog rules. There is no method until the first practical experience. Section 1.1 gives the general principle for multiple organizations, but it does not define a local branch.
- How should profiles based on several characteristics, such as beginner, expert, or Professional, relate to the axes in section 1? The platform pack currently describes these profiles. This document does not introduce them as stages.

## What this document does not cover

- The design of the platform and IWE as systems: see [Platform and IWE Architecture DP.ARCH.001](https://github.com/aisystant/PACK-digital-platform/blob/main/pack/digital-platform/02-domain-entities/DP.ARCH.001-platform-architecture.md) (PACK-digital-platform). A section on the systems that make up the ecosystem will cover system types and link to their descriptions.
- Specific participation options for the current year, environment configurations, prices, pricing plans, figures, or deadlines. See the organization’s strategy, annual plan, and PACK-digital-platform.
- The subscription feature registry and list of AI environment options. See PACK-digital-platform.
- Tokens, issuance, or the reward hierarchy.
- A description of the Community of Engineer-Managers and its teaching methods. See the Community of Engineer-Managers pack (not published in English).

