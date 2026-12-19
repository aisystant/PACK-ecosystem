---
id: ECO.BC.001
s2r_families:
- F0
status: active
type: bounded-context
updated: 2026-10-25
valid_from: 2026-10-25
---

# Bounded Context: Intelligence Development Ecosystem

> **How to read this file.** A Pack is a Knowledge Repository for one Domain. This Pack covers the Intelligence Development Ecosystem. This file defines the Domain's boundaries: what it describes, what it does not describe, and who is responsible for the rest. Pack navigation tools use the metadata fields at the start of the file (id, s2r_families). Readers do not need them.

## 1. Definition

The **Intelligence Development Ecosystem** brings together organizations, people, communities, and technical Systems so that people and AI can develop together. The ecosystem is the whole, not any one of its parts. An organization, a community, and a Platform can all be part of it, but none is the ecosystem itself.

Participants fall into four types. The list of participants in each type is open-ended. Current examples include organizations (the Community of Engineer-Managers and Aisystant Corp), communities (the club and practice groups), technical Systems (the Aisystant IT Platform, IWE, the open MCP server, and the Method Library), and people (Creators, specialists from the Community of Engineer-Managers, and Method authors). The Community of Engineer-Managers is an organization within the ecosystem. The IT Platform and IWE are technical Components of the ecosystem.

The Platform provides shared Knowledge and Services. IWE (Intelligent Working Environment) is the intelligent working Environment of a particular person or team. It is one form of personal AI Environment. The Platform can support it, but it also works without the Platform. MCP (Model Context Protocol) is the Protocol an AI client uses to call Platform Services. The open MCP server is a System that responds to those calls without requiring an account.

The Pack describes the ecosystem as a **type**: its composition, Roles, Flows, participation economics, how it recognizes results, its development culture and principles, and how it changes shared rules. The goals, figures, prices, and Priorities of a specific organization stay in that organization's own documents.

**When to use this context** (application frame, FPF A.1.1):
- Question: Who and what make up the ecosystem? What Roles and Flows does it have? How does it recognize results and change shared rules?
- Permitted action: Use these definitions when writing public materials, organizational strategies, Methods, and documents in other Packs.
- When to stop or refer back: Refer claims about a specific organization, the Platform, personal Mastery, or specific figures and prices to the content owner identified in section 4.

## 2. Three Systems and six levels

**Three Systems develop:** the person, their AI Environment, and the Iron Human (the hybrid System that the person and their AI Environment form when they work together). The person participates in the ecosystem under the people type, and their AI Environment under the technical Systems type. The Iron Human is not a separate participant type. It is the System they form by working together. Here, “develop” answers the question of what changes, not who participates. The Pack therefore treats development of the AI Environment separately from development of the person. Each System has its own characteristics and metrics. Two characteristics can share a name without sharing the same metrics.

**Six levels of analysis:** individual, team, organization, community, society, and civilization. These are levels at which Change can be observed, not stages that participants pass through in order.

ECO.CONCEPT.001, “Intelligence Development Ecosystem Concept,” describes the desired Changes at each level, self-sustaining development, the six Components of development culture, and the competitive advantage hypothesis.

## 3. Composition: participant types

| Type | Examples | What sets them apart |
|---|---|---|
| Organizations | Community of Engineer-Managers, Aisystant Corp, client companies | Legal entities with budgets and obligations |
| People | Creator, specialist from the Community of Engineer-Managers, Method author, team member | Have Mastery and perform Roles |
| Communities | Club, practice groups | Build social ties and share Experience; are not organizations |
| Technical Systems | IT Platform, IWE, AI Environments, open MCP server, Method Library (a Repository of Method descriptions and a Service for accessing them) | Execute Methods and store and transmit Knowledge |

**External sources and providers** sit alongside the ecosystem but outside it. They include AI model providers (organizations) and open Knowledge collections, notably the FPF Library and the MIMDEV document set (First Principles Framework and documents by Anatoly Levenchuk on the development of the Community of Engineer-Managers). The Method Library links to and converts content from these collections. The owners edit the originals.

A participant type is not a Role. The “Intelligence Development Ecosystem Architecture” section, currently in preparation, describes the pipeline Roles: who does what work. The key point here is that a person, an AI agent, or a program can perform the same Role, and a person can perform several Roles. The Community includes a club (anyone with an account can join without making a purchase) and an active core (a subset of club members selected based on their involvement in shared work).

## 4. Boundaries and content ownership

Rule: Keep content with the owner who accepts the result, meaning the person whose decision the content supports. Elsewhere, link to the specific edition instead of copying the content. This Pack adopts the rule from the MIMDEV document set (MIMDEV52:11-12, edition dated 13 October 2026).

| Content | Where it lives | Who is responsible | What this Pack does |
|---|---|---|---|
| The ecosystem as a whole: composition, Roles, Flows, types of economic relationships, recognition, principles, and Methods for creating the ecosystem | This Pack | The maintainer of this Pack | Describes it |
| Organization and development Methods of the Community of Engineer-Managers | The Community of Engineer-Managers pack (not published in English) | The maintainer named in that Pack's Manifest | Refers to it |
| IT Platform, MCP, and data | PACK-digital-platform | The maintainer of PACK-digital-platform | Links to it |
| Creator characteristics and states | PACK-personal | The maintainer of PACK-personal | Links to it |
| Pack structure and the process for adding content | SPF and FPF | The authors of SPF and FPF | Follows them |
| Methods for teams and companies, and research programs | MIMDEV document set | Anatoly Levenchuk | Links to the specific edition instead of copying it |
| Strategy of a specific organization: goals, figures, prices, and Priorities | The organization's strategy documents | The organization's leader | Does not include it; those documents link to this Pack |
| Course and program content | Course materials | Course authors | Does not include it |

## 5. What the Pack covers and what it leaves out

**The Pack covers:** the ecosystem's definition and composition; the three Systems and six levels; development culture; principles and their statuses (accepted, in practice, or hypothesis); participant types and pipeline Roles; Flows between participants; types of economic relationships among participants; recognition of results; how shared rules change; Methods for creating and designing the ecosystem; typical promises to participants; common mistakes; and Domain Distinctions.

**The Pack does not cover:** organizational goals, figures, and deadlines; specific products, pricing tiers, and prices; Platform implementation; course content; the Feature list for a specific Platform version; or the specific ways to participate this year. These details change faster than the Pack and belong in the organization's strategy or the Platform Pack.

## 6. Relationship to MIMDEV

This Pack uses “ecosystem” more broadly than Anatoly Levenchuk's document set does. The distinction is explicit so readers do not mistake an agreed difference in scope for a contradiction.

| Question | This Pack | MIMDEV | How to read the difference |
|---|---|---|---|
| The word “ecosystem” | The whole made up of organizations, people, communities, and technical Systems | The “business ecosystem” refers only to the enterprise's surroundings (MIMDEV1:2.3). Designing an ecosystem of independent participants is out of scope (MIMDEV1:6.1, MIMDEV15:7). | The Pack owner chose a broader scope. |
| Levels | Six: individual, team, organization, community, society, and civilization | Five: an employee; an employee with AI; a team with AI; a group of teams with enterprise AI; and the external business ecosystem (MIMDEV1:2.3). A community is not a level in MIMDEV: its members pass on what they know through their relationships. | MIMDEV levels describe the enterprise and its surroundings. This Pack does not define a mapping to its six levels. |
| Unit of development | Three Systems, including the Iron Human | An agent, which includes the AI Environment (MIMDEV1:1, :2.3) | In this Pack, the AI Environment develops as a separate System. “Iron Human” and “agent with AI” are therefore not synonyms. |

**Ideas from MIMDEV** (paraphrased and cited, not copied):

| Idea | Reference |
|---|---|
| Development is a continuous cycle: each capability gained becomes the starting point for the next. | MIMDEV1:1 |
| Working with a Method one has mastered is distinct from developing the ability to work. | MIMDEV1:2.1-2.2 |
| Levels can conflict: a gain at one level can mean a loss at another. | MIMDEV1:2.3 |
| The payer is not necessarily the agent undergoing development. Developing a Service, providing it, and developing the client are separate kinds of work. | MIMDEV52:3-4 |
| Content stays with the owner who accepts the result. | MIMDEV52:11-12 |
| When a difficulty emerges in use, send it back to the relevant branch of work. | MIMDEV52:2.1 |
| A Method is applied, developed on a known basis, or created. | MIMDEV52:8 |
| Check whether the help is sufficient by looking for actual Changes in behavior. | MIMDEV52:7.2 |

## 7. Pack maintainer and change process

**Status: accepted. The Pack owner confirmed it on 25 October 2026.** The Pack maintainer accepts Changes to the **shared sections** (definition, boundaries, Concept, principles, Architecture, and Methods for creating the ecosystem). Each **Domain-specific section** (for example, the promotion service and its funnels) has a Domain owner who accepts Changes to that section. The Pack links to external sources instead of incorporating their content. Other authors submit proposals as pull requests. The Pack maintainer or Domain owner accepts or rejects each proposal and explains why. If two Domain owners use conflicting definitions, the maintainer of the shared sections decides and records the decision as a Distinction. Two questions remain open: the criterion for handing over the maintainer Role and the full list of Domain owners.

## 8. Truth criteria

A claim about the ecosystem is verifiable if:
1. It names the participants and relationships it refers to.
2. It gives the source and status (accepted: the Pack owner approved it; in practice: people use it without a formal decision; hypothesis: someone proposed it, but there is no evidence yet).
3. If it claims an effect, it names what to measure: project results; Change in a person's Mastery; Change in the AI Environment; the ability to start the next cycle without external prompting; or the spread of applicable Methods.
4. It distinguishes facts from targets: claims about an advantage already gained or effects already observed need their own evidence.

Subscriber counts and funnel conversion rates do not measure autonomy or quality. They count people and transitions, not a person's ability to manage their own development.

## Relationship to other Packs

| Pack | Relationship |
|---|---|
| PACK-personal | Creator development: characteristics, states, and Mastery stages |
| PACK-digital-platform | Technical layer: Platform, MCP, and data |
| The Community of Engineer-Managers pack (not published in English) | The organization: formats, programs, and Roles |
| SPF, FPF | Structure and first principles |

