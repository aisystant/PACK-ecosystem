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
  AI environment. The map shows what question each document answers, who it serves,
  what it contains, where it lives, how often it changes, and what it passes to the
  other documents.
type: map
updated: 2026-11-20
---

# [ECO.MAP.003] Five Ecosystem Documents

**Who this is for:** Anyone who reads or edits descriptions of the ecosystem, the platform, or the AI environment: team members, authors, and their AI agents. **What question this answers:** What does each document cover, where is it, and how do the documents connect? **What not to look for here:** The content itself. It is in the five documents linked below.

<details>
<summary>
<a id="why-five-documents"></a>

## Why five documents

</summary>

Do not describe the same thing in multiple places. If one copy falls out of date and another does not, readers cannot tell which to trust. The five documents answer separate questions: "Why?", "What do people want?", "How does it work?", "What already works?", and "Why did we decide this?" Each document answers one question for its own audience. Record each claim in one document and refer to it from the others.

</details>

<details>
<summary>
<a id="five-documents"></a>

## Five documents

</summary>

| No. | Document | What question it answers | Who it serves | What it contains | Where it lives | How often it changes |
|---|---|---|---|---|---|---|
| 1 | Intelligence Development Ecosystem Concept | Why does the ecosystem exist, and what develops? | Everyone, including external readers and their AI | The central idea: people create systems using systems thinking and their own AI environment. It covers three evolving systems (the person, the AI environment, and the Iron Human); community culture and the Method Library; three need owners and how to identify the owner; what work produces and how to measure it; three AI environment options; six scales of change; self-sustaining development and transitions between work and development; five dimensions of development; who creates the ecosystem; and what the concept does not claim. | [Ecosystem pack, ECO.CONCEPT.001](https://github.com/aisystant/PACK-ecosystem/blob/main/pack/ecosystem/02-domain-entities/ECO.CONCEPT.001-ecosystem-concept.md) | Rarely, when the core idea changes |
| 2 | Needs | Whose needs are they, and which Platform and IWE Promises address them? | Product specialist, architect, tester, and Release Owner | 103 needs in 12 groups, from exploring without registering to external work with acceptance. For each need, the document identifies who has it, who owns it (the Iron Human, the person, or the creators), what the person gets, which channels they use, and where the supporting capabilities will run. It also covers the procedure and promise for external work with acceptance and maps missing functions to needs. The success criterion for each need (what to measure, the target, the data source, and who is responsible) and the promises that cover it are still being filled in. | [Platform pack, DP.MAP.005](https://github.com/aisystant/PACK-digital-platform/blob/main/pack/digital-platform/07-map/DP.MAP.005-mcp-scenarios.md) | When a need or promise is added |
| 3 | Platform and IWE Architecture | How are the platform and IWE structured? This is the starting architecture. The development team maintains it through pull requests. | Development team and architect | Boundaries between the person, the AI environment, the platform, and their surroundings; functional subsystems of the platform and IWE; platform layers along the request path; modules (specific programs and services); deployment; MCP; data; key mechanisms and end-to-end paths; mappings from functional subsystem to module and from need to functional subsystem to module; architecture characteristics and principles; AI behavior rules; open questions; terms; three types of IWE where a change is visible (Template-based IWE, Vendor-hosted IWE, and Developer IWE); systems, their releases, and their Release Owners; and the transition from mcp.aisystant.com to four target MCP servers. | [Platform pack, DP.ARCH.001](https://github.com/aisystant/PACK-digital-platform/blob/main/pack/digital-platform/02-domain-entities/DP.ARCH.001-platform-architecture.md) | When the architecture changes |
| 4 | Status by Need | What already works, what is in progress, what is planned, and what needs checking? | Release Owner and testers. This document feeds the release board. | One row per need (see details below); the capabilities that support each need; and all visible changes by need, each with a permanent code. | [Ecosystem development repository, Goals-State](https://github.com/aisystant/DS-ecosystem-development/blob/main/C.IT-Platform/C2.IT-Platform/C2.3.Operations/Goals-State/state-by-goals.md) | With every release and whenever the work changes |
| 5 | Working Records | Why did we decide this? | The author and agents. The team does not need to read it. | Decisions and their rationale; discrepancies between earlier descriptions; status information moved out of the architecture; need ownership labels with explanations; drafts used to assemble documents 2–4; and the basis for each claim in the concept. | [Ecosystem development repository, Goals-State/working-records](https://github.com/aisystant/DS-ecosystem-development/tree/main/C.IT-Platform/C2.IT-Platform/C2.3.Operations/Goals-State/working-records) | As work progresses. Other documents do not copy these records. |

The documents about the founder's life work (the mission and charter) are not part of this set. They remain the founder's own documents, and the concept links to them.

</details>

<details>
<summary>
<a id="document-4-in-detail"></a>

## Document 4 in detail

</summary>

**What a row contains.** Each row covers one need:

- the need number from document 2, which maintains the need text; document 4 does not copy that text;
- the status of the capabilities that support the need: R = working, Ch = partly working, N = present but not checked, Z = present but not working, O = no capability; the number next to each letter shows how many capabilities have that status;
- the work stages for the need, in four columns with counts: "Done", "In progress", "Planned", and "Deferred"; each count shows how many changes for the need are at that stage (the letters indicate capability status only);
- the MCP tools that currently serve the need;
- the release on which the tester verifies the need.

**Tracking chain.** Need → Platform and IWE Promise → Change → Release. A need describes what a role wants in a usage situation. Document 2 maintains it. A Platform and IWE Promise states the promised outcome, who receives the promise, how to verify it, and who is responsible for keeping it. The promises section of the platform pack maintains it. A change describes a difference between two versions that a person notices in the system's behavior or in the content of its documents. A change is a feature, an improvement, or a fix. Link a change to a promise only when the link is confirmed. Track each change in a row in document 4. Use one list of systems: the "Systems, Releases, and Release Owners" table in document 3 (DP.ARCH.001, §2). It lists Template-based IWE; Open and Plus by region (Open Aisystant, Open for the Community of Engineer-Managers, Aisystant MCP, and the Community of Engineer-Managers MCP); the transitional gateway at mcp.aisystant.com; the regional IWE test stand; the Community of Engineer-Managers bot; platform sites; and other platform programs. Vendor-hosted IWE and Developer IWE are types of IWE where a change can be visible (the "Where visible" column in document 4), not systems. The IWE template stores the documents for the Template-based IWE system and does not count as a system itself. A release is a verified version of a system's documents made available to people. Each system has its own releases and Release Owner. One change can serve several needs, and one need can require several changes. Builds (release candidates) and pull requests are not part of the chain. Document 4 tracks only the three kinds of changes. It handles other records (materials, metrics, and checks) separately.

**Change codes.** Each change has a permanent code such as `C1-07`: the need number from document 2 followed by the sequence number of the change for that need. The code stays the same across snapshots, so readers can tell which row changed. The "Code → Work Product" table in Working Records ([result-codes.md](https://github.com/aisystant/DS-ecosystem-development/blob/main/C.IT-Platform/C2.IT-Platform/C2.3.Operations/Goals-State/working-records/result-codes.md)) shows which work implements each change. Document 4 itself does not list work product numbers.

**Change codes: labeling changelog entries (addendum of 20 November 2026) — a practice from one case, not a general rule.** On 10 November 2026, before labeling the entries for release 0.42.0, the writer set the three rules below. A peer partner and an independent check agreed. The decision applied only until release 0.42.0. The owner of document 4 did not adopt the rules as a general standard.

- A changelog entry gets the code of a change row in document 4 only if that row describes the exact visible result of the entry. If no row describes the same visible result, add a new change row with a new code. Do not force the entry to fit a related row. That would attribute the wrong result to the row and make the record inaccurate.
- The team marked an entry "internal" only if the user could not see its result, and always gave a reason. The rationale follows from the tracking chain: a change is a difference a person notices. Marking a visible result as internal hides it from tracking.
- The team did not create a need just to assign a code. One entry had a visible result that did not match any need in document 2. The team left it marked "internal" with a reason, contrary to the previous rule. The team deferred the entry and did not decide how to handle such cases. Refer the question about the need to the maintainer of document 2.

Case (IWE template release 0.42.0, 10 November 2026; the counts describe this case, not a standard). In the template changelog, 68 entries in the [0.42.0] section had no code. The peer partner first suggested codes for related changes. The writer showed that those codes described different visible results (locking repository settings is not the same as delivering knowledge through a publishing gate), and the peer partner agreed. The team also caught the reverse error: one "internal" entry hid a visible result and received a new row, while two entries with codes turned out to be internal. One entry stayed marked "internal" with a reason: people could now invoke a skill with words, but no need covered it. Creating a need just for the invocation phrases would have meant inventing one. In the end, 47 entries received codes and 21 were marked "internal" with reasons. The team added six rows to document 4.

**Who maintains it and how often.** The tester fills in "Verified on release" after testing a release. The Release Owner sets the snapshot date at each release. One date applies to the entire document. For now, the team maintains the document by hand. Automatic assembly from work cards comes with the release board. Document 4 feeds the board: each board row represents a change with a C code. If the text differs, document 4 takes precedence. Once the release board builder is in use, the "Verified on release" column will draw from the board, and the team will no longer maintain it by hand.

**Limits.** The work stages come from work descriptions, not from the code. "Capability present" means the code exists. Only testing the release shows whether it works.

</details>

<details>
<summary>
<a id="where-things-belong"></a>

## Where things belong

</summary>

| If the question is | Document |
|---|---|
| "Why?" | 1. Intelligence Development Ecosystem Concept |
| "What do people need, and who needs it?" | 2. Needs |
| "What supports it, and how does it work?" | 3. Platform and IWE Architecture |
| "Is it available yet?" | 4. Status by Need |
| "Why did we decide this?" | 5. Working Records |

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
    D4["4. Status by Need"]
    D5["5. Working Records"]
    D1 -- "three need owners, how to identify the owner, and what work produces" --> D2
    D2 -- "need number" --> D3
    D2 -- "need number" --> D4
    D3 -- "system, subsystem, and module" --> D4
    D5 -. "why we decided this" .-> D1
    D5 -. "why we decided this" .-> D2
    D5 -. "why we decided this" .-> D3
    D5 -. "why we decided this" .-> D4
```

- **1 → 2.** The concept defines three need owners, explains how to identify the owner (who produces the result), and defines what work produces. Document 2 uses these definitions to label each need.
- **2 → 3.** Document 3 takes the need number from document 2 and links it to a subsystem and a module (need → functional subsystem → module).
- **2, 3 → 4.** Document 4 takes the need number from document 2 and the system and subsystem or module from document 3. It records capability status, work stages, and the release on which the tester verifies the need.
- **5 → all.** Working Records explains why decisions were made. It records decisions, discrepancies, and their history.

</details>

<details>
<summary>
<a id="rules-for-the-set"></a>

## Rules for the set

</summary>

- Only document 2 maintains need numbers. Documents 3 and 4 reference those numbers without copying the need text.
- Only document 4 maintains capability status by need (what works, what partly works, and what is missing) and work stages by need (done, in progress, planned, and deferred). Document 3 links to it. Design notes in documents 2 and 3 ("module not assigned", "missing functions") do not describe capability status and stay where they are.
- The pack does not take content from document 4. Document 4 refers to the need numbers in document 2 and to the subsystems and modules in document 3.
- Record each claim in one document. Other documents refer to it by section number and title.
- Edit documents 1–3 only with the author's approval. The people doing the work maintain documents 4 and 5.
- Each of documents 1–3 starts with a "Five documents and how they connect" section. It explains where the document fits in the chain, what it receives, and what it passes on.

</details>

