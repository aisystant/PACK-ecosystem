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

**Who this is for:** Anyone who reads or edits descriptions of the ecosystem, the platform, or the AI environment: team members, authors, and their AI agents. **What question this answers:** What does each document cover, where does it live, and how does it relate to the others? **What this does not contain:** The content itself. See the five linked documents below.

<details><!-- fold -->
<summary>
<a id="why-five-documents"></a>

## Why five documents

</summary>

Do not describe the same thing in several places. One copy can go out of date while another stays current, leaving readers unsure which one to trust. The five documents separate five questions: "Why?", "What do people want?", "How does it work?", "What already works?", and "Why did we decide this?" Each document answers one question for its own audience. One document records each statement; the others link to it.

</details><!-- /fold -->

<details><!-- fold -->
<summary>
<a id="five-documents"></a>

## Five documents

</summary>

| No. | Document | What question it answers | Who it is for | What it contains | Where it lives | How often it changes |
|---|---|---|---|---|---|---|
| 1 | Intelligence Development Ecosystem Concept | Why does this exist, and what develops? | Everyone, including external readers and their AI agents | The central idea: a person creates systems with Systems Thinking and their own AI environment; three systems that develop (the person, the AI environment, and the Iron Human); community culture and the Method Library; three Need owners and how to identify the owner; what work produces and how to measure it; three states of the AI environment; six levels of change; self-sustaining development and transitions between work and development; five dimensions of development; who creates the ecosystem; and what the Concept does not claim. | [Ecosystem Pack, ECO.CONCEPT.001](https://github.com/aisystant/PACK-ecosystem/blob/main/pack/ecosystem/02-domain-entities/ECO.CONCEPT.001-ecosystem-concept.md) | Rarely, when the underlying intent changes. |
| 2 | Needs | Whose Needs are they, and which Platform and IWE Promises address them? | Product specialist, architect, tester, Release Owner | 103 Needs in 12 groups, from exploring without registration to external work with acceptance. For each Need: who has it, who owns it (the Iron Human, the person, or the creators), what the person gets, which channels they use, and where the supporting capabilities will run. Also includes the procedure and promise for external work with acceptance; missing functions linked to Needs; and a success criterion for each Need (what to measure, the target, the data source, and who is responsible). The promises that cover each Need are still being filled in. | [Platform Pack, DP.MAP.005](https://github.com/aisystant/PACK-digital-platform/blob/main/pack/digital-platform/07-map/DP.MAP.005-mcp-scenarios.md) | When a Need or promise is added. |
| 3 | Platform and IWE Architecture | How are the Platform and IWE structured? This document defines the initial Architecture. The development team maintains it through pull requests. | Development team, architect | Boundaries between the person, AI environment, Platform, and surrounding environment; functional Subsystems of the Platform and IWE; Platform layers along the request path; Modules, meaning specific programs and Services; hosting; MCP; data; key mechanisms and end-to-end paths; mappings from functional Subsystems to Modules and from Needs through functional Subsystems to Modules; architectural characteristics and principles; AI behavior rules; open questions; terms; three IWE variants where a Change is visible (Template-based IWE, Vendor-hosted IWE, and Developer IWE); Systems, their Releases, and Release Owners; and the transition from mcp.aisystant.com to four target MCP servers. | [Platform Pack, DP.ARCH.001](https://github.com/aisystant/PACK-digital-platform/blob/main/pack/digital-platform/02-domain-entities/DP.ARCH.001-platform-architecture.md) | When the Architecture changes. |
| 4 | State by Need | What already works, what is in progress, what is planned, and what needs checking? | Release Owner and testers. The document feeds the Release Dashboard. | One row per Need (see below); capabilities that address each Need; and all visible Changes by Need, each with a permanent code. | [Ecosystem development Repository, Goals-State](https://github.com/aisystant/DS-ecosystem-development/blob/main/C.IT-Platform/C2.IT-Platform/C2.3.Operations/Goals-State/state-by-goals.md) | Continuously, with each Release and whenever the work changes. |
| 5 | Working Records | Why did we decide this? | The author and agents. The team does not need to read it. | Decisions and their rationale; discrepancies between earlier descriptions; state information moved out of the Architecture; Need ownership labels and their rationale; drafts used to assemble documents 2–4; and the basis for each statement in the Concept. | [Ecosystem development Repository, Goals-State/working-records](https://github.com/aisystant/DS-ecosystem-development/tree/main/C.IT-Platform/C2.IT-Platform/C2.3.Operations/Goals-State/working-records) | As work proceeds. Other documents do not copy these records. |

The founder's documents about their life's work (the mission and charter) are not part of the set. They remain the founder's documents, and the Concept links to them.

</details><!-- /fold -->

<details><!-- fold -->
<summary>
<a id="document-4-in-detail"></a>

## Document 4 in detail

</summary>

**What each row contains.** One row covers one Need:

- The Need number from document 2. Document 2 maintains the text of the Need; document 4 does not copy it.
- The state of the capabilities that address the Need: R = works; Ch = partially works; N = exists but has not been checked; Z = exists but does not work; O = no capability exists. The number next to a letter shows how many capabilities are in that state.
- The stages of work on the Need, shown as counts in four columns: "Done", "In progress", "Planned", and "Deferred". Each count shows how many Changes are at that stage. The letters indicate only capability states.
- The MCP tools that currently address the Need.
- The Release used to verify the Need.

**Tracking chain.** Need → Platform and IWE Promise → Change → Release. A Need describes what a Role wants in a usage situation. Document 2 tracks it. A Platform and IWE Promise specifies the promised outcome, who receives the promise, how to verify it, and who is responsible for keeping it. The Platform Pack tracks it in the promises section. A Change describes a difference between two versions that a person can notice in a System's behavior or documentation. Its type is Feature, Improvement, or Fix. Link a Change to a promise only when the relationship is confirmed. Document 4 tracks each Change in its own row.

Document 3 contains the single list of Systems, in the "Systems, Releases, and Release Owners" table (DP.ARCH.001, §2): Template-based IWE; Open and Plus by region (Open Aisystant, Open for the Community of Engineer-Managers, Aisystant MCP, and the Community of Engineer-Managers MCP); the transitional gateway at mcp.aisystant.com; the regional IWE test environment; the Community of Engineer-Managers bot; Platform websites; and other Platform programs. Vendor-hosted IWE and Developer IWE are IWE variants where a Change can be visible, not Systems. Document 4 lists these variants in the "Where visible" column. The IWE template stores the documentation for the Template-based IWE System and does not count as a System itself.

A Release is a verified version of a System's documentation that people receive. Each System has its own Releases and Release Owner. One Change can address several Needs, and one Need can require several Changes. Builds (Release candidates) and pull requests are not part of the chain. Document 4 tracks only the three types of Changes. Other records, such as materials, metrics, and checks, are handled separately.

**Change codes.** Each Change has a permanent code such as "C1-07": the Need number from document 2 followed by the sequence number of the Change for that Need. The code stays the same across snapshots, so readers can see which row changed.

**Change codes: labeling changelog entries (addition dated 20 November 2026) — practice from one case, not a standard.** The following rules applied to the labeling of entries for Release 0.42.0. The owner of document 4 did not adopt them as general rules.

- Assign a changelog entry the code of a Change row in document 4 only if the row describes that entry's visible result. If no row describes the same result, add a Change row with a new code. Do not force the entry into a nearby row. That would attribute the wrong result to the row and make tracking inaccurate.
- The team marked an entry "internal" only if the user could not see its result, and always gave a reason. The tracking chain defines a Change as a difference a person can notice. Marking a visible result as internal hides it from tracking.
- The team did not create a Need just to assign a code. One entry had a visible result that matched no Need in document 2. It kept its "internal" label with a reason, despite the previous rule. How to handle this case remains undecided. Refer the question about the Need to the maintainer of document 2.

In IWE template Release 0.42.0 on 10 November 2026, 68 entries in the [0.42.0] changelog section lacked codes. Nearby codes turned out to describe different results: a lock on Repository settings is not the same as delivery of Knowledge through a publishing gate. The reverse problem also occurred. One entry marked "internal" hid a visible result and received a new row, while two entries with codes turned out to be internal. One entry stayed "internal" with a stated reason: users could invoke a Skill with phrases, but no Need covered that result. The team did not invent a Need to account for the phrases. In this case, 47 entries received codes and 21 were marked "internal" with a reason. Document 4 gained six rows: C3-13, C23-13, C70-05, C78-09, C78-10, and C93-06.

**Who maintains it and how often.** The tester fills in "Verified in Release" after checking the Release. The Release Owner sets one snapshot date for the entire document at each Release. The document is maintained manually until the Release Dashboard introduces assembly from work cards. The dashboard uses this document as its source: each dashboard row represents a Change with a C code. If the wording differs, this document takes precedence. Once the dashboard generator is in use, the "Verified in Release" column will draw from the dashboard instead of being updated manually.

**Limits.** Work stages come from work descriptions, not from the code. "The capability exists" means code exists. Only a Release check shows whether it works.

</details><!-- /fold -->

<details><!-- fold -->
<summary>
<a id="where-each-question-belongs"></a>

## Where each question belongs

</summary>

| If the question is | Document |
|---|---|
| "Why?" | 1. Intelligence Development Ecosystem Concept |
| "What do people need, and who needs it?" | 2. Needs |
| "What supports it, and how?" | 3. Platform and IWE Architecture |
| "Does it exist yet?" | 4. State by Need |
| "Why did we decide this?" | 5. Working Records |

</details><!-- /fold -->

<details><!-- fold -->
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
    D1 -- "three Need owners and how to identify them; what work produces" --> D2
    D2 -- "Need number" --> D3
    D2 -- "Need number" --> D4
    D3 -- "System, Subsystem, and Module" --> D4
    D5 -. "why we decided this" .-> D1
    D5 -. "why we decided this" .-> D2
    D5 -. "why we decided this" .-> D3
    D5 -. "why we decided this" .-> D4
```

- **1 → 2.** The Concept defines three Need owners and how to identify the owner: look at who produces the result. It also defines what work produces. Document 2 uses these distinctions to label each Need.
- **2 → 3.** Document 2 supplies the Need number. Document 3 maps it to a Subsystem and Module (Need → functional Subsystem → Module).
- **2, 3 → 4.** Document 2 supplies the Need number. Document 3 supplies the System and the Subsystem or Module. Document 4 uses these references to record the state, work stages, and Release used for verification.
- **5 → all.** Working Records explain why decisions were made. They capture decisions, discrepancies, and history.

</details><!-- /fold -->

<details><!-- fold -->
<summary>
<a id="document-set-rules"></a>

## Rules for the document set

</summary>

- Only document 2 maintains Need numbers. Documents 3 and 4 reference the numbers without copying the Need text.
- Only document 4 tracks the state of capabilities by Need (what works, what works partially, and what is missing) and the stages of work by Need (done, in progress, planned, or deferred). Document 3 links to document 4. Design notes in documents 2 and 3, such as "no Module assigned" or "missing functions", do not describe capability states and stay where they are.
- The Pack does not take content from document 4. Document 4 references Need numbers from document 2 and Subsystems and Modules from document 3.
- Record each statement in one document. Other documents reference it by section number and title.
- Edit documents 1–3 only with the author's approval. The people doing the work maintain documents 4 and 5.
- Documents 1–3 each start with a "Five documents and how they connect" block. It explains where the document fits in the chain, what it receives, and what it passes on.

</details><!-- /fold -->

