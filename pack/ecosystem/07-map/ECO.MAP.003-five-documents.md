---
created: 2026-11-04
id: ECO.MAP.003
name: Five Ecosystem Documents
name_en: Five Ecosystem Documents
related:
- ECO.CONCEPT.001
- ECO.ARCH.001
s2r_families:
- F0
status: draft
summary: Five documents describe the ecosystem, its digital platform, and a person's
  AI environment. This map shows what question each document answers, who it is for,
  what it contains, where it lives, how often it changes, and what it passes to the
  other documents.
type: map
updated: 2026-11-20
---

# [ECO.MAP.003] Five Ecosystem Documents

**Who this is for:** Everyone who reads or edits descriptions of the ecosystem, the platform, and the AI environment: team members, authors, and their AI agents. **What question it answers:** What does each document cover, where does it live, and how does it relate to the others? **What is not here:** The contents themselves. See the five documents linked below.

<details>
<summary>
<a id="why-five-documents"></a>

## Why five documents

</summary>

Do not describe the same thing in several places. One description can go out of date while another stays current, and readers do not know which one to trust. The five documents answer separate questions: “Why?”, “What do people want?”, “How is it put together?”, “What already works?”, and “Why was this decision made?” Each document answers one question for a specific audience. Record each claim in one document and link to it from the others.

</details>

<details>
<summary>
<a id="five-documents"></a>

## Five documents

</summary>

| No. | Document | What question does it answer? | Who is it for? | What does it contain? | Where does it live? | How often does it change? |
|---|---|---|---|---|---|---|
| 1 | Intelligence Development Ecosystem Concept | Why does the ecosystem exist, and what develops? | Everyone, including external readers and their AI agents | The main idea: people create systems using systems thinking and their own AI environments; three developing systems: the person, the AI environment, and the Iron Human; community culture and the Method Library; three need owners and how to identify the owner; what people create through work and how to measure it; three AI environment variants; six levels of change; self-sustaining development and transitions between work and development; five dimensions of development; who creates the ecosystem; what the concept does not claim | [Ecosystem pack, ECO.CONCEPT.001](https://github.com/aisystant/PACK-ecosystem/blob/main/pack/ecosystem/02-domain-entities/ECO.CONCEPT.001-ecosystem-concept.md) | Rarely: when the underlying idea changes |
| 2 | Needs | Whose needs are these, and which platform and IWE promises address them? | Product specialist, architect, tester, and Release Owner | 103 needs in 12 groups, from exploring without registering to external work with acceptance; for each need: who has it, who owns it (the Iron Human, the person, or the creators), what the person gets, which channels they use, and where the supporting tools will be deployed; the sequence and promise for external work with acceptance; missing functions mapped to needs; for each need, a success criterion (what to measure, the target, the data source, and who is responsible) and the promises that cover it (still being documented) | [Platform pack, DP.MAP.005](https://github.com/aisystant/PACK-digital-platform/blob/main/pack/digital-platform/07-map/DP.MAP.005-mcp-scenarios.md) | When a need or promise is added |
| 3 | Platform and IWE Architecture | How are the platform and IWE put together? This document describes the initial architecture. The development team maintains it through pull requests. | Development team and architect | Boundaries between the person, the AI environment, the platform, and its surroundings; functional subsystems of the platform and IWE; platform layers along the request path; modules implemented as specific programs and services; deployment; MCP; data; key mechanisms and end-to-end paths; mappings from functional subsystem to module and from need to functional subsystem to module; architectural characteristics and principles; rules for AI behavior; open questions; terms; three types of IWE in which changes are visible (Template-based IWE, Vendor-hosted IWE, and Developer IWE); systems, their releases, and their Release Owners; migration from mcp.aisystant.com to four target MCP servers | [Platform pack, DP.ARCH.001](https://github.com/aisystant/PACK-digital-platform/blob/main/pack/digital-platform/02-domain-entities/DP.ARCH.001-platform-architecture.md) | When the architecture changes |
| 4 | State by Need | What already works, what is in progress, what is planned, and what needs checking? | Release Owner and testers; this document feeds the release dashboard | One row per need (see below); supporting tools by need; all visible changes grouped by need, each with a permanent code | [Ecosystem development repository, Goals-State](https://github.com/aisystant/DS-ecosystem-development/blob/main/C.IT-Platform/C2.IT-Platform/C2.3.Operations/Goals-State/state-by-goals.md) | Continuously: with every release and whenever the work changes |
| 5 | Working Records | Why were these decisions made? | Author and agents; the team does not need to read it | Decisions and their rationale; discrepancies between earlier descriptions; state information moved out of the architecture; need ownership labels and explanations; drafts used to assemble documents 2–4; the basis for each claim in the concept | [Ecosystem development repository, Goals-State/working-records](https://github.com/aisystant/DS-ecosystem-development/tree/main/C.IT-Platform/C2.IT-Platform/C2.3.Operations/Goals-State/working-records) | As work progresses; the records are not copied into the other documents |

The founder's Lifework documents (mission and charter) are not part of this set. They remain the founder's own documents, and the concept links to them.

</details>

<details>
<summary>
<a id="document-4-in-detail"></a>

## Document 4 in detail

</summary>

**What goes in a row.** Each row covers one need:

- The need number from document 2. Document 2 maintains the text of the need; document 4 does not copy it.
- The state of the tools that address the need: R means working, Ch means partially working, N means present but unchecked, Z means present but not working, and O means no tool is available. The number next to a letter shows how many tools are in that state.
- Progress on the need across four columns: “Done,” “In Progress,” “Planned,” and “Deferred.” Each number counts the changes for that need at that stage. The letters apply only to tool state.
- The MCP tools that currently address the need.
- The release on which the tester verified the need.

**Tracking chain.** Need → Platform and IWE Promise → change → release. A need describes what a role wants in a usage situation. Document 2 maintains it. A Platform and IWE Promise specifies the promised outcome, who receives it, how to verify it, and who owns it. The promises section of the platform pack maintains it. A change describes a difference between two versions that a person notices in the system's behavior or in the contents of its documents. A change is a feature, improvement, or fix. Link a change to a promise only after confirming the link. Record each change as a row in document 4. Use one list of systems: the “Systems, Releases, and Release Owners” table in document 3 (DP.ARCH.001, §2). It lists Template-based IWE; Open and Plus by region (Open Aisystant, Open for the Community of Engineer-Managers, Aisystant MCP, and Community of Engineer-Managers MCP); the transitional gateway at mcp.aisystant.com; the regional IWE test stand; the Community of Engineer-Managers bot; platform websites; and other platform programs. Vendor-hosted IWE and Developer IWE are types of IWE in which a change is visible (the “Where Visible” column in document 4), not systems. The IWE template holds the documents for Template-based IWE but is not itself a system. A release is a verified version of a system's documents that reaches users. Each system has its own releases and Release Owner. One change can serve several needs, and one need can require several changes. A build (release candidate) and a pull request are not part of the chain. Document 4 tracks only features, improvements, and fixes. Handle other records, such as materials, metrics, and checks, separately.

**Change codes.** Each change has a permanent code such as “C1-07.” The code combines the need number from document 2 with a sequence number for changes to that need. The code stays the same across snapshots, so readers can see which row changed. The Working Records show which work implements each change. Document 4 does not include work product numbers.

**Change codes: labeling changelog entries (addition on 20 November 2026) — one case, not a general rule.** The team used the following rules for release 0.42.0. The document 4 owner did not adopt them as a general rule.

- A changelog entry gets the code of a change row in document 4 only if the row describes that entry's exact visible outcome. If no row matches, add a change row with a new code. Do not assign the entry to a similar row. Doing so attributes the wrong outcome to that row and makes the records inaccurate.
- The team marked an entry as “internal” only if users could not see its outcome, and always gave a reason. In the tracking chain, a change is a difference a person notices. Marking a visible outcome as internal hides it from tracking.
- The team did not create a need just to assign a code. One entry had a visible outcome that did not match any need in document 2. It stayed marked “internal,” with a reason, despite the previous rule. How to handle such cases remains open. The entry was deferred. Direct questions about the need to the maintainer of document 2.

Case: IWE template release 0.42.0, 10 November 2026. These figures describe that case, not a general rule. The [0.42.0] section of the template changelog had 68 entries without codes. The team initially considered similar codes but found that they described different visible outcomes. For example, locking repository settings is not the same as delivering knowledge through a publishing gate. The team also found the reverse error: one entry marked “internal” had a visible outcome and received a new row, while two entries with codes turned out to be internal. One entry stayed marked “internal,” with a reason: users could now invoke a skill with words, but no existing need covered it, and creating one just for those phrases would have meant inventing a need. In the end, 47 entries received codes and 21 were marked “internal” with a reason. The team added six rows to document 4: C3-13, C23-13, C70-05, C78-09, C78-10, and C93-06.

**Who maintains it and how often.** The team maintains the document by hand. The tester fills in “Verified on Release” after checking the release, and the Release Owner sets the snapshot date at each release. One snapshot date applies to the whole document. The team plans to generate the document from work cards when it introduces the release dashboard. Until then, the document does not rebuild automatically. The release dashboard draws on this document: each dashboard row represents a change with a C code. If the wording differs, this document takes precedence. Once the dashboard builder is operational, the “Verified on Release” column will draw from the dashboard and no longer require manual updates.

**Limits.** The work stages come from descriptions of the work, not from the code. “Tool present” means that code exists. Only a check on the release shows whether it works.

</details>

<details>
<summary>
<a id="which-document-to-use"></a>

## Which document to use

</summary>

| If the question is | Document |
|---|---|
| “Why?” | 1. Intelligence Development Ecosystem Concept |
| “Who needs what?” | 2. Needs |
| “What supports it, and how?” | 3. Platform and IWE Architecture |
| “Is it available yet?” | 4. State by Need |
| “Why was this decision made?” | 5. Working Records |

</details>

<details>
<summary>
<a id="how-the-documents-connect"></a>

## How the documents connect

</summary>

```mermaid
flowchart LR
    D1["1. Intelligence Development Ecosystem Concept"]
    D2["2. Needs"]
    D3["3. Platform and IWE Architecture"]
    D4["4. State by Need"]
    D5["5. Working Records"]
    D1 -- "three need owners and how to identify the owner; what the work produces" --> D2
    D2 -- "need number" --> D3
    D2 -- "need number" --> D4
    D3 -- "system, subsystem, and module" --> D4
    D5 -. "decision rationale" .-> D1
    D5 -. "decision rationale" .-> D2
    D5 -. "decision rationale" .-> D3
    D5 -. "decision rationale" .-> D4
```

- **1 → 2.** The concept defines three possible need owners, identifies ownership by who produces the result, and describes what the work produces. Document 2 applies these definitions to each need.
- **2 → 3.** Document 3 uses the need number from document 2 to link the need to a subsystem and a module: need → functional subsystem → module.
- **2, 3 → 4.** Document 4 uses the need number from document 2 and the system and subsystem or module from document 3. It records tool state, work stages, and the release on which the tester verified the need.
- **5 → all.** Working Records explain why decisions were made and document discrepancies and history.

</details>

<details>
<summary>
<a id="rules-for-the-document-set"></a>

## Rules for the document set

</summary>

- Only document 2 maintains need numbers. Documents 3 and 4 reference the need number without copying the text of the need.
- Only document 4 tracks tool state by need (what works, what partially works, and what is missing) and work stages by need (done, in progress, planned, and deferred). Document 3 links to it. Design notes in documents 2 and 3, such as “no module assigned” and “missing functions,” do not describe tool state and stay where they are.
- The pack does not take content from document 4. Document 4 references need numbers in document 2 and subsystems and modules in document 3.
- Record each claim in one document. In other documents, refer to it by section number and title.
- Edit documents 1–3 only with the author's approval. The people doing the work maintain documents 4 and 5.
- Documents 1–3 each open with a section titled “Five Documents and How They Connect.” It explains where the document fits in the chain, what it receives, and what it passes on.

</details>

