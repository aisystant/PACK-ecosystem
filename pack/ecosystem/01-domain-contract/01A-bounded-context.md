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

> **How to read this document.** A Pack is a knowledge repository for one Domain. This Pack covers the Intelligence Development Ecosystem. This file defines the boundaries of the Domain: what it covers, what it leaves out, and who owns the rest. Pack navigation tools use the metadata fields at the start of the file (id, s2r_families). Readers can ignore them.

## 1. Definition

The **Intelligence Development Ecosystem** brings together organizations, people, communities, and technical systems so that people and AI can develop together. The ecosystem is the whole, not any one of its parts. The organization, Community, and Platform all participate, but none of them is the ecosystem itself.

There are four participant types, and the list of participants in each type is open. Current examples include organizations (the Community of Engineer-Managers and Aisystant Corp), communities (the club and practice groups), technical systems (the Aisystant IT Platform, IWE, the open MCP server, and the Method Library), and people (Creators, specialists at the Community of Engineer-Managers, and Method authors). The Community of Engineer-Managers is an organization within the ecosystem. The IT Platform and IWE are technical Components of the ecosystem.

The Platform provides shared Knowledge and Services. IWE (Intelligent Working Environment) is the intelligent working environment of a specific person or team. It is one form of personal AI environment. The Platform can provide Services to it, but IWE also works without the Platform. MCP (Model Context Protocol) is the Protocol an AI client uses to call Platform Services. The open MCP server handles those calls without requiring an account.

This Pack describes the ecosystem as a **type**: its composition, Roles, Streams, participation economics, how it recognizes results, its development culture, its principles, and how it changes shared rules. The goals, figures, prices, and Priorities of a specific organization stay in that organization's own documents.

**When to use this context** (scope of application, FPF A.1.1):
- Question: Who and what make up the ecosystem? What Roles and Streams does it have? How does it recognize results and change shared rules?
- Permitted action: Use these definitions when writing public materials, organizational strategies, Methods, and documents in other Packs.
- When to stop or refer back: Refer claims about a specific organization, the Platform, personal Mastery, or specific figures and prices to the content owner listed in section 4.

## 2. Three systems and six levels

**Three systems develop:** the person, the person's AI environment, and the Iron Human (the hybrid system that the person and their AI environment form when they work together). The person participates under the type “people,” and their AI environment under “technical systems.” The Iron Human is not a separate participant type. It is the system they form by working together. Here, “develop” answers what changes, not who participates. The AI environment's development is therefore considered separately from the person's. Each system has its own characteristics and metrics. A shared name for a characteristic does not mean that the metrics are the same.

**Six levels of analysis:** individual, team, organization, Community, society, and civilization. These are levels at which to observe Change, not stages to pass through in order.

The Intelligence Development Ecosystem Concept (ECO.CONCEPT.001) describes the desired changes at each level, self-sustaining development, the six Components of development culture, and the competitive advantage hypothesis.

## 3. Composition: participant types

| Type | Examples | What distinguishes it |
|---|---|---|
| Organizations | Community of Engineer-Managers, Aisystant Corp, client companies | Legal entities with budgets and obligations |
| People | Creator, specialist at the Community of Engineer-Managers, Method author, team member | Possess Mastery and perform Roles |
| Communities | Club, practice groups | Connect people and share Experience without being organizations |
| Technical systems | IT Platform, IWE, AI environments, open MCP server, Method Library (a repository of Method descriptions and a Service that provides access to them) | Execute Methods and store and share Knowledge |

**External sources and providers** sit alongside the ecosystem but are not part of it. They include AI model providers (organizations) and open Knowledge collections, notably the FPF Library and the MIMDEV document set (the First Principles Framework and documents on the development of the Community of Engineer-Managers, by Anatoly Levenchuk). The Method Library links to these collections and converts their content. The owners edit the originals.

A participant type is not a Role. The forthcoming Intelligence Development Ecosystem Architecture section describes the pipeline Roles: who does what work. The key point here is that a person, an AI agent, or a program can perform a Role, and a person can perform several Roles. The Community includes the club, which anyone with an account can join without a purchase, and an active core, a subset of club members selected based on their involvement in shared work.

## 4. Boundaries and content ownership

Rule: Content stays with the owner who accepts the result and uses it to make a decision. Elsewhere, link to the specific revision instead of copying the content. This Pack adopted the rule from MIMDEV (MIMDEV52:11-12, revision of 13 October 2026).

| Content | Where it lives | Who is responsible | What this Pack does |
|---|---|---|---|
| The ecosystem as a whole: composition, Roles, Streams, types of economic relationships, recognition of results, principles, and Methods for creating the ecosystem | This Pack | The maintainers of this pack | Describes it |
| The Community of Engineer-Managers and its development Methods | The Community of Engineer-Managers pack (not published in English) | The maintainer named in that pack's Manifest | Refers to it |
| IT Platform, MCP, data | PACK-digital-platform | Maintainer of PACK-digital-platform | Links to it |
| Creator characteristics and states | PACK-personal | Maintainer of PACK-personal | Links to it |
| Pack structure and the process for adding content | SPF and FPF | Authors of SPF and FPF | Follows them |
| Methods for teams and companies, research programs | MIMDEV document set | Anatoly Levenchuk | Links to the specific revision without copying it |
| Strategy of a specific organization: goals, figures, prices, Priorities | That organization's strategy documents | The organization's leader | Does not include it; the strategy documents link to this Pack |
| Course and program content | Course materials | Course authors | Does not include it |

## 5. What this Pack covers and what it leaves out

**This Pack covers:** the ecosystem's definition and composition; the three systems and six levels; development culture; principles and their status (accepted, in practice, or hypothesis); participant types and pipeline Roles; Streams between participants; types of economic relationships involved in participation; recognition of results; how shared rules change; Methods for creating and designing an ecosystem; common promises to participants; common mistakes; and Domain Distinctions.

**This Pack leaves out:** organizational goals, figures, and deadlines; specific products, plans, and prices; Platform implementation; course content; feature lists for specific Platform versions; and specific ways to participate in the current year. Feature lists and current participation options change faster than this Pack, so they belong in the organization's strategy and the Platform Pack.

## 6. Relationship to MIMDEV

This Pack uses “ecosystem” more broadly than Anatoly Levenchuk's document set does. This section makes the difference explicit so readers do not mistake an agreed difference in scope for a contradiction.

| Question | This Pack | MIMDEV | How to read the difference |
|---|---|---|---|
| Meaning of “ecosystem” | A whole made up of organizations, people, communities, and technical systems | “Business ecosystem” means only the environment around an enterprise (MIMDEV1:2.3). Designing an ecosystem of independent participants is out of scope (MIMDEV1:6.1, MIMDEV15:7) | The Pack owner chose a broader scope |
| Levels | Six: individual, team, organization, Community, society, civilization | Five: employee; employee with AI; team with AI; group of teams with enterprise AI; external business ecosystem (MIMDEV1:2.3). A Community is not a level. Instead, MIMDEV describes people who hold and pass on Knowledge | The MIMDEV levels describe an enterprise and its environment. This Pack does not define a mapping between them and its six levels |
| Unit of development | Three systems, including the Iron Human | An agent that includes its AI environment (MIMDEV1:1, :2.3) | In this Pack, the AI environment develops as a separate system, so “Iron Human” and “agent with AI” are not synonyms |

**Ideas from MIMDEV** (paraphrased with references, not copied):

| Idea | Reference |
|---|---|
| Continuous development is a cycle: each capability you gain becomes the starting point for the next | MIMDEV1:1 |
| Working with a Method you have mastered is distinct from developing the ability to do the work | MIMDEV1:2.1-2.2 |
| Levels can come into Conflict: a gain at one level can be a loss at another | MIMDEV1:2.3 |
| The payer is not necessarily the agent being developed. Developing the Service, providing it, and developing the client are different kinds of work | MIMDEV52:3-4 |
| Content stays with the owner who accepts the result | MIMDEV52:11-12 |
| When a difficulty arises during use, route it back to the appropriate branch of work | MIMDEV52:2.1 |
| Distinguish applying a Method, developing one on a known basis, and creating a new one | MIMDEV52:8 |
| Check whether support is sufficient by looking for actual changes in behavior | MIMDEV52:7.2 |

## 7. Pack maintainer and change process

**Status: accepted. The Pack owner confirmed the decision on 25 October 2026.** The Pack maintainer approves changes to the **shared sections** (definition, boundaries, Concept, principles, Architecture, and Methods for creating the ecosystem). **Domain-specific sections** (for example, the promotion Service and its funnels) have a Domain owner who approves changes to that section. The Pack links to external sources instead of copying them. Other authors propose changes through pull requests. The maintainer or Domain owner accepts or rejects each proposal and explains why. If definitions from two Domain owners conflict, the maintainer of the shared sections decides and records the decision as a Distinction. Two points remain open: the criterion for transferring the maintainer Role and the complete list of Domain owners.

## 8. Verification criteria

A claim about the ecosystem is verifiable if it:
1. Names the participants and relationships it concerns.
2. Gives a source and a status: accepted (the Pack owner made a decision), in practice (people use it without a formal decision), or hypothesis (someone proposed it, but no evidence supports it yet).
3. For a claim about an effect, states what to measure: a project result, a change in a person's Mastery, a change in the AI environment, the ability to start the next cycle without external prompting, or the spread of applicable Methods.
4. Separates facts from targets: evidence that an advantage has been achieved is separate from evidence of its effects.

Subscriber counts and funnel conversion rates do not measure autonomy or quality. They count people and transitions, not a person's ability to manage their own development.

## Relationship to other Packs

| Pack | Relationship |
|---|---|
| PACK-personal | Creator development: characteristics, states, Mastery stages |
| PACK-digital-platform | Technical layer: Platform, MCP, data |
| The Community of Engineer-Managers pack (not published in English) | Community of Engineer-Managers: formats, programs, Roles |
| SPF, FPF | Pack structure and first principles |

