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

> **How to read this file.** A pack is a knowledge repository for one domain. This pack covers the intelligence development ecosystem. This file sets the boundaries of the domain: what it describes, what it does not describe, and who is responsible for the rest. The metadata fields at the start of the file (id, s2r_families) support pack navigation tools. Readers do not need them.

## 1. Definition

The **intelligence development ecosystem** brings together organizations, people, communities, and technical systems so that people and AI can develop together. It is the whole, not one of its parts. An organization, a community, and a platform can all participate without being the ecosystem itself.

Participants fall into four types. Each type can include participants beyond those listed here. Current examples are organizations (the Community of Engineer-Managers and Aisystant Corp); communities (the club and practice groups); technical systems (the Aisystant IT platform, IWE, the open MCP server, and the Method Library); and people (Creators, Community of Engineer-Managers specialists, and method authors). The Community of Engineer-Managers is an organization within the ecosystem. The IT platform and IWE are technical components of the ecosystem.

The platform provides shared knowledge and services. An Intellectual Work Environment (IWE) is the work environment of a specific person or team. It is one form of personal AI environment. The platform can support it, but it also works without the platform. MCP (Model Context Protocol) is the protocol an AI client uses to call platform services. The open MCP server responds to these calls without requiring an account.

The pack describes the ecosystem as a **type**: its composition, roles, flows, economics of participation, how it recognizes results, its culture of development, its principles, and how it changes shared rules. Each organization keeps its own goals, figures, prices, and priorities in its own documents.

**When to use this context** (scope of applicability, FPF A.1.1):
- question: who and what make up the ecosystem, what roles and flows it contains, how it recognizes results, and how it changes shared rules;
- permitted action: use these definitions when writing public materials, organizational strategies, methods, and documents in other packs;
- when to stop or refer back: refer claims about an organization, the platform, personal mastery, or specific figures and prices to the content owner listed in section 4.

## 2. Three systems and six scales

**Three systems develop:** the person, their AI environment, and the Iron Human (the hybrid system the person and their AI environment form by working together). The person participates as a person, and their AI environment participates as a technical system. The Iron Human is not a separate participant type. It is the system they form when they work together. Here, “develop” answers what changes, not who participates. The pack therefore considers the development of the AI environment separately from the development of the person. Each system has its own characteristics and indicators. Two characteristics can have the same name and still use different indicators.

**Six scales of observation:** individual, team, organization, community, society, and civilization. These are scales at which changes are visible, not stages to pass through in order.

ECO.CONCEPT.001, “Intelligence Development Ecosystem Concept,” describes the desired changes at each scale, self-sustaining development, the six components of the culture of development, and the competitive advantage hypothesis.

## 3. Composition: participant types

| Type | Examples | What sets them apart |
|---|---|---|
| Organizations | Community of Engineer-Managers, Aisystant Corp, client companies | Legal entities with budgets and obligations |
| People | Creator, Community of Engineer-Managers specialist, method author, team member | They possess mastery and perform roles |
| Communities | Club, practice groups | They sustain social ties and share experience; they are not organizations |
| Technical systems | IT platform, IWE, AI environments, open MCP server, Method Library (a repository of method descriptions and a service for accessing them) | They execute methods and store and convey knowledge |

**External sources and providers** sit alongside the ecosystem but remain outside it. These include AI model providers (organizations) and open knowledge collections, notably the FPF Library and Anatoly Levenchuk's MIMDEV document set (First Principles Framework and documents on the development of the Community of Engineer-Managers). The Method Library connects to these collections through links and format conversion. Their owners maintain the originals.

A participant type is not a role. The forthcoming “Intelligence Development Ecosystem Architecture” section describes the pipeline roles: who does what. The key point here is that a person, an AI agent, or a program can perform a role, and one person can perform several roles. The community includes the club (open to anyone with an account, with no purchase required) and an active core (a subset of club members selected for their involvement in joint work).

## 4. Boundaries and content ownership

Rule: The owner who accepts the result keeps the content. That is the person whose decision the content supports. Other locations link to a specific revision instead of keeping a copy. This pack adopts the rule from the MIMDEV document set (MIMDEV52:11-12, revision of 13 October 2026).

| Content | Where it lives | Who is responsible | What this pack does |
|---|---|---|---|
| The ecosystem as a whole: composition, roles, flows, types of economic relationships, recognition, principles, and methods for creating the ecosystem | This pack | This pack's keeper | Describes it |
| The Community of Engineer-Managers and its development methods | The Community of Engineer-Managers pack (not published in English) | The keeper named in that pack's manifest | Refers readers to that pack |
| IT platform, MCP, and data | PACK-digital-platform | The keeper of PACK-digital-platform | Refers readers to that pack |
| Creator characteristics and states | PACK-personal | The keeper of PACK-personal | Refers readers to that pack |
| Pack structure and the process for filling it in | SPF and FPF | The authors of SPF and FPF | Follows them |
| Methods used by teams and companies, and research programs | MIMDEV document set | Anatoly Levenchuk | Cites a specific revision without copying |
| An organization's strategy: goals, figures, prices, and priorities | The organization's strategy documents | The organization's leader | Does not include it; those documents link to this pack |
| Course and program content | Course materials | Course authors | Does not include it |

## 5. What the pack covers and what it does not

**The pack covers:** the ecosystem's definition and composition; the three systems and six scales; the culture of development; principles and their status (accepted, in practice, or hypothesis); participant types and pipeline roles; flows between participants; types of economic relationships between participants; how the ecosystem recognizes results; how shared rules change; methods for creating and designing the ecosystem; common promises to participants; common mistakes; and distinctions in the domain.

**The pack does not cover:** an organization's goals, figures, or timelines; specific products, plans, or prices; platform implementation; course content; feature lists for a specific platform version; or specific ways to participate in the current year. These details change faster than the pack does and belong in the organization's strategy and the platform pack.

## 6. Relationship to MIMDEV

This pack uses “ecosystem” more broadly than Anatoly Levenchuk's document set does. The distinction makes the agreement explicit so readers do not mistake the difference for a contradiction.

| Question | This pack | MIMDEV | How to read the difference |
|---|---|---|---|
| The word “ecosystem” | A whole made up of organizations, people, communities, and technical systems | “Business ecosystem” refers only to the enterprise's surroundings (MIMDEV1:2.3); designing an ecosystem of independent participants is out of scope (MIMDEV1:6.1, MIMDEV15:7) | The pack owner chose the broader scope |
| Scales | Six: individual, team, organization, community, society, civilization | Five: employee; employee with AI; team with AI; group of teams with corporate AI; external business ecosystem (MIMDEV1:2.3). A community is not a scale here. It consists of people who hold and pass on knowledge and experience | The MIMDEV scales describe the enterprise and its surroundings. The pack does not define a mapping to its six scales |
| Unit of development | Three systems, including the Iron Human | An agent that includes the AI environment (MIMDEV1:1, :2.3) | In this pack, the AI environment develops as a separate system, so “Iron Human” and “agent with AI” are not synonyms |

**Ideas from MIMDEV** (paraphrased and cited, not copied):

| Idea | Reference |
|---|---|
| Development is an ongoing cycle: each capability gained is the starting point for the next | MIMDEV1:1 |
| Working with a method you have mastered is distinct from developing the capability to do the work | MIMDEV1:2.1-2.2 |
| Levels can conflict: a gain at one level can mean a loss at another | MIMDEV1:2.3 |
| The payer is not necessarily the agent that develops. Developing the service, delivering it, and developing the client are distinct instances of work | MIMDEV52:3-4 |
| The owner who accepts the result keeps the content | MIMDEV52:11-12 |
| When a difficulty surfaces during use, it goes back to the relevant branch of work | MIMDEV52:2.1 |
| You apply an existing method, develop one on a known basis, or create one | MIMDEV52:8 |
| Actual changes in behavior show whether the support is sufficient | MIMDEV52:7.2 |

## 7. Pack keeper and change process

**Status: accepted (the pack owner confirmed this on 25 October 2026).** The keeper accepts changes to the **shared sections** (definition, boundaries, concept, principles, architecture, and methods for creating the ecosystem). Each **domain-specific section** (such as the promotion service and its funnels) has a domain owner who accepts changes to that section. The pack links to external sources rather than copying them. Other authors submit proposals as pull requests. The keeper or domain owner accepts or rejects each proposal and explains why. If definitions from two domain owners conflict, the keeper of the shared sections decides and records the decision as a distinction. Open questions: the criterion for handing over the keeper role and the full list of domain owners.

## 8. Truth criteria

A claim about the ecosystem is verifiable if it:
1. names the participants and relationships it concerns;
2. states its source and status (accepted: the pack owner made a decision; in practice: people use it without a formal decision; hypothesis: someone proposes it, but there is no evidence);
3. specifies what to measure if it claims an effect: a project result; a change in a person's mastery; a change in the AI environment; the ability to start the next cycle without prompting; or the spread of applicable methods;
4. separates fact from target: claims of an achieved advantage or observed effects require separate evidence.

Subscriber counts and funnel conversion rates do not measure independence or quality. They measure how many people subscribe or move between funnel steps, not whether people can direct their own development.

## Links to other packs

| Pack | Relationship |
|---|---|
| PACK-personal | Creator development: characteristics, states, stages |
| PACK-digital-platform | Technical layer: platform, MCP, data |
| The Community of Engineer-Managers pack (not published in English) | The Community of Engineer-Managers: formats, programs, roles |
| SPF, FPF | Structure and first principles |

