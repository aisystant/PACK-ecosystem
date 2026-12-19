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

> **How to read this document.** A Pack is a knowledge repository for one Domain. This Pack covers the Intelligence Development Ecosystem. This file sets the boundaries of the Domain: what it covers, what it does not cover, and who is responsible for the rest. The metadata fields at the top of the file (id, s2r_families) support navigation tools. Readers do not need them.

## 1. Definition

The **Intelligence Development Ecosystem** brings together organizations, people, communities, and technical systems so that people and AI can develop together. It is the whole, not any one of its parts. An organization, a community, and a platform can each take part without being the ecosystem itself.

Participants fall into four types. Each type can include other participants beyond the current examples: organizations (the Community of Engineer-Managers and Aisystant Corp); communities (the club and practice groups); technical systems (the Aisystant IT platform, IWE, the open MCP server, and the Method Library); and people (Creators, specialists from the Community of Engineer-Managers, and method authors). The Community of Engineer-Managers is one organization within the ecosystem. The IT platform and IWE are technical components of the ecosystem.

The Platform provides shared knowledge and services. IWE (Intelligent Working Environment) is the intelligent working environment of a particular person or team. It is one form of personal AI environment. The Platform can support it, but it also works without the Platform. MCP (Model Context Protocol) is the protocol an AI client uses to call Platform services. The open MCP server answers these calls without requiring an account.

The Pack describes the ecosystem as a **type**: its composition, Roles, streams, participation economics, how it recognizes results, its development culture, its Principles, and how it changes shared rules. The goals, figures, prices, and Priorities of a specific organization stay in that organization's own documents.

**When to use this context** (scope of application, FPF A.1.1):
- Question: Who and what make up the ecosystem? What Roles and streams does it have? How does it recognize results and change shared rules?
- Allowed action: Use these definitions when writing public materials, organizational strategies, Methods, or documents for other Packs.
- When to stop or refer back: Refer claims about a specific organization, the Platform, personal Mastery, or specific figures and prices to the content owner listed in Section 4.

## 2. Three Systems and Six Levels

**Three systems develop:** a person, their AI environment, and the Iron Human (the hybrid system the person and their AI environment form when they work together). The person participates under the people type, and their AI environment under the technical systems type. The Iron Human is not a separate participant type. It is the system they form by working together. Here, development is about what changes, not who participates. The Pack therefore treats the development of the AI environment separately from the development of the person. Each system has its own characteristics and metrics. Two characteristics can share a name without sharing a metric.

**Six levels of analysis:** individual, team, organization, community, society, and civilization. These are levels at which to observe Change, not stages to complete in order.

The Intelligence Development Ecosystem Concept (ECO.CONCEPT.001) describes the desired changes at each level, self-sustaining development, the six components of development culture, and the competitive advantage hypothesis.

## 3. Composition: Participant Types

| Type | Examples | What sets it apart |
|---|---|---|
| Organizations | Community of Engineer-Managers, Aisystant Corp, client companies | Legal entities with budgets and obligations |
| People | Creator, specialist from the Community of Engineer-Managers, method author, team member | Possess Mastery and perform Roles |
| Communities | Club, practice groups | Build social ties and share Experience; distinct from organizations |
| Technical systems | IT platform, IWE, AI environments, open MCP server, Method Library (a repository of method descriptions and a service for accessing them) | Execute Methods, store Knowledge, and share it |

**External sources and providers** support the ecosystem but sit outside it. They include AI model providers (organizations) and open Knowledge collections, notably the FPF Library and the MIMDEV document set (First Principles Framework and documents on the development of the Community of Engineer-Managers). The Method Library links to these collections and converts their content for use. The source owners make edits.

A participant type is not a Role. The Intelligence Development Ecosystem Architecture section is in preparation. It describes the pipeline Roles: who does what work. The key point here is that a person, an AI agent, or a program can perform the same Role, and one person can perform several Roles. The Community includes a club (anyone with an account can join without making a purchase) and an active core (a subset of club members selected for their involvement in shared work).

## 4. Boundaries and Content Ownership

The rule is to store content with the owner who accepts the result: the person whose decision the content supports. Elsewhere, link to the specific revision rather than copying it. This Pack adopted the rule from the MIMDEV document set (MIMDEV52:11-12, revision of 13 October 2026).

| Content | Where it lives | Who is responsible | What this Pack does |
|---|---|---|---|
| Ecosystem as a whole: composition, Roles, streams, types of economic relationships, recognition, Principles, and creation Methods | This Pack | Maintainer of this Pack | Describes it |
| The Community of Engineer-Managers and its development Methods | The Community of Engineer-Managers pack (not published in English) | The maintainers of that Pack | Refers to it |
| IT platform, MCP, and data | PACK-digital-platform | Maintainer of PACK-digital-platform | Links to it |
| Creator characteristics and states | PACK-personal | Maintainer of PACK-personal | Links to it |
| Pack structure and the process for adding content | SPF and FPF | SPF and FPF authors | Follows them |
| Methods for teams and companies, and Research Development Programs | MIMDEV document set | Author of the document set | Links to the specific revision without copying it |
| Strategy for a specific organization: goals, figures, prices, and Priorities | The organization's strategy documents | Head of the organization | Does not include it; the strategy documents link to this Pack |
| Course and program content | Course materials | Course authors | Does not include it |

## 5. What This Pack Covers and What It Does Not

**This Pack covers:** the ecosystem's definition and composition; three systems and six levels; development culture; Principles and their status (accepted, in practice, or hypothesis); participant types and pipeline Roles; streams between participants; types of economic relationships involved in participation; recognition of results; the process for changing shared rules; Methods for creating and designing an ecosystem; standard promises to participants; common mistakes; and Distinctions within the Domain.

**This Pack does not cover:** an organization's goals, figures, or deadlines; specific products, pricing plans, or prices; Platform implementation; course content; feature lists for a particular Platform version; or specific ways to participate in the current year. These details change faster than the Pack does and belong in the organization's strategy or the Platform Pack.

## 6. Relationship to MIMDEV

This Pack uses the word “ecosystem” more broadly than the MIMDEV document set does. The comparison makes the agreed difference in scope explicit so readers do not mistake it for a contradiction.

| Question | This Pack | MIMDEV | How to read the comparison |
|---|---|---|---|
| The word “ecosystem” | The whole made up of organizations, people, communities, and technical systems | “Business ecosystem” means only the environment around an enterprise (MIMDEV1:2.3). Designing an ecosystem of independent participants is out of scope (MIMDEV1:6.1, MIMDEV15:7). | This Pack takes a broader view by decision of its owner. |
| Levels | Six: individual, team, organization, community, society, and civilization | Five: employee; employee with AI; team with AI; group of teams with enterprise AI; and external business ecosystem (MIMDEV1:2.3). A community is not a level; it is a group of people connected through what they pass on to one another. | The MIMDEV levels describe an enterprise and its environment. This Pack does not define a mapping between the two sets of levels. |
| Unit of development | Three systems, including the Iron Human | An agent that includes the AI environment (MIMDEV1:1, :2.3) | This Pack treats the AI environment as a system that develops in its own right, so “Iron Human” and “agent with AI” are not synonyms. |

**Ideas this Pack draws from MIMDEV** (paraphrased and cited, not copied):

| Idea | Reference |
|---|---|
| Development is an ongoing cycle: each new capability becomes the starting point for the next. | MIMDEV1:1 |
| Working with a Method you have mastered is different from developing the ability to do that work. | MIMDEV1:2.1-2.2 |
| Levels can conflict: a gain at one level can mean a loss at another. | MIMDEV1:2.3 |
| The payer is not necessarily the agent who develops. Developing a Service, providing it, and developing the client are separate activities. | MIMDEV52:3-4 |
| Content stays with the owner who accepts the result. | MIMDEV52:11-12 |
| A difficulty that surfaces during use goes back to the relevant branch of work. | MIMDEV52:2.1 |
| A Method is either applied, developed on an established basis, or created. | MIMDEV52:8 |
| Actual changes in behavior show whether the help is sufficient. | MIMDEV52:7.2 |

## 7. Pack Maintainer and Change Process

**Status: accepted (the Pack owner confirmed it on 25 October 2026).** The Pack maintainer accepts changes to **shared sections** (definition, boundaries, Concept, Principles, Architecture, and creation Methods). **Domain-specific sections** (such as the promotion service and its funnels) have Domain owners who accept changes to their sections. This Pack links to external sources rather than incorporating them. Other authors submit proposals as pull requests. The maintainer or Domain owner accepts or rejects each proposal and explains why. If definitions from two Domain owners conflict, the maintainer of the shared sections resolves the conflict and records the decision as a Distinction. Two questions remain open: the criterion for handing over the maintainer Role and the complete list of Domain owners.

## 8. Criteria for Verifiability

A claim about the ecosystem is verifiable if:
1. It names the participants and relationships it refers to.
2. It specifies the source and status (accepted: the Pack owner has made a decision; in practice: people use it without a formal decision; hypothesis: someone has proposed it, but no evidence supports it yet).
3. If it claims an effect, it names what to measure: a project result, a change in a person's Mastery, a change in the AI environment, the ability to start the next cycle without external prompting, or the spread of applicable Methods.
4. It separates fact from target: claims about gains already achieved or effects already observed need their own evidence.

Subscriber counts and funnel conversion rates do not measure independence or quality. They count people and transitions, not a person's ability to direct their own development.

## Relationship to Other Packs

| Pack | Relationship |
|---|---|
| PACK-personal | Creator development: characteristics, states, and Mastery stages |
| PACK-digital-platform | Technical layer: Platform, MCP, and data |
| The Community of Engineer-Managers pack (not published in English) | Community of Engineer-Managers: formats, programs, and Roles |
| SPF, FPF | Pack structure and first principles |

