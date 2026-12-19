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
  AI environment. This map shows what question each document answers, who it serves,
  what it contains, where it lives, how often it changes, and what it passes to other
  documents.
type: map
updated: 2026-11-20
---

# [ECO.MAP.003] Five Ecosystem Documents

**Who this is for:** Anyone who reads or edits descriptions of the ecosystem, the platform, and the AI environment: team members, authors, and their AI agents. **What question this answers:** What does each document cover, where is it, and how does it relate to the others? **What not to look for here:** The content itself. It is in the five documents linked below.

<details><!-- fold -->
<summary>
<a id="why-five-documents"></a>

## Why five documents

</summary>

Do not describe the same thing in several places. When one copy goes out of date and another does not, readers cannot tell which to trust. The five documents answer different questions: Why does this exist? What do people want? How does it work? What already works? Why did we decide this? Each document answers one question and serves its own audience. Record each claim in one document and link to it from the others.

</details><!-- /fold -->

<details><!-- fold -->
<summary>
<a id="five-documents"></a>

## Five documents

</summary>

| No. | Document | What question it answers | Who it is for | What it contains | Where it lives | How often it changes |
|---|---|---|---|---|---|---|
| 1 | Intelligence Development Ecosystem Concept | Why does the ecosystem exist, and what develops? | Everyone, including external readers and their AI agents | The core idea: people create systems through Systems Thinking and with the help of their own AI environment; three systems that develop (the person, the AI environment, and the Iron Human); community culture and the Method Library; three Need owners and how to identify the owner; what the work produces and how to measure it; three AI environment states; six levels of change; self-sustaining development and transitions between work and development; five dimensions of development; who creates the ecosystem; what the Concept does not claim | [Ecosystem Pack, ECO.CONCEPT.001](https://github.com/aisystant/PACK-ecosystem/blob/main/pack/ecosystem/02-domain-entities/ECO.CONCEPT.001-ecosystem-concept.md) | Rarely, when the core idea changes |
| 2 | Needs | Whose Needs are these, and which Platform and IWE Promises address them? | Product specialist, architect, tester, Release Owner | 103 Needs in 12 groups, from exploring without registering to doing external work that goes through acceptance; for each Need: who has it, who owns it (the Iron Human, the person, or the Creators), what the person gets, which channels they use, and where the means to meet the Need will be deployed; the procedure and promise for external work that goes through acceptance; missing functions mapped to Needs; for each Need, a success criterion (what to measure, the target, the data source, and who is responsible) and the Promises that cover it (entries in progress) | [Platform Pack, DP.MAP.005](https://github.com/aisystant/PACK-digital-platform/blob/main/pack/digital-platform/07-map/DP.MAP.005-mcp-scenarios.md) | When a Need or Promise is added |
| 3 | Platform and IWE Architecture | How are the Platform and IWE organized? This is the initial Architecture. The development team maintains it through pull requests. | Development team, architect | Boundaries between the person, the AI environment, the Platform, and its surroundings; functional Subsystems of the Platform and IWE; Platform layers along the request path; Modules (specific programs and Services); Deployment; MCP; data; key mechanisms and end-to-end paths; mappings from functional Subsystem to Module and from Need to functional Subsystem to Module; architectural characteristics and principles; AI behavior rules; open questions; terms; three types of IWE in which a Change can be visible (Template-based IWE, Vendor-hosted IWE, and Developer IWE); Systems, their Releases, and their Release Owners; the transition from mcp.aisystant.com to four destination MCP servers | [Platform Pack, DP.ARCH.001](https://github.com/aisystant/PACK-digital-platform/blob/main/pack/digital-platform/02-domain-entities/DP.ARCH.001-platform-architecture.md) | When the Architecture changes |
| 4 | Status by Need | What already works, what is in progress, what is planned, and what needs testing? | Release Owner and testers; this document feeds the Release Dashboard | One row per Need (see below); the means that address each Need; all visible Changes by Need, each with a permanent code | [Ecosystem development Repository, Goals-State](https://github.com/aisystant/DS-ecosystem-development/blob/main/C.IT-Platform/C2.IT-Platform/C2.3.Operations/Goals-State/state-by-goals.md) | Continuously, with every Release and whenever the work changes |
| 5 | Working Records | Why did we decide this? | The author and agents; the team does not need to read it | Decisions and their rationale; discrepancies between earlier descriptions; status information moved out of the Architecture; labels that identify each Need's owner, with explanations; drafts used to assemble documents 2–4; the basis for each claim in the Concept | [Ecosystem development Repository, Goals-State/working-records](https://github.com/aisystant/DS-ecosystem-development/tree/main/C.IT-Platform/C2.IT-Platform/C2.3.Operations/Goals-State/working-records) | As work progresses; do not copy these records into other documents |

The documents about the founder's life work (the mission and charter) are not part of this set. They remain the author's own documents, and the Concept links to them.

</details><!-- /fold -->

<details><!-- fold -->
<summary>
<a id="document-4-in-detail"></a>

## Document 4 in detail

</summary>

**What a row contains.** One row covers one Need:

- The Need number from document 2. Document 2 maintains the wording, so document 4 does not copy it.
- The status of the means that address the Need: W = works, P = works partially, U = exists but is untested, F = exists but does not work, and M = missing. The number next to each letter shows how many are in that state.
- Four columns count Changes for the Need at each stage: “Done,” “In Progress,” “Planned,” and “Deferred.” The letters indicate only the status of the means, not the stage of the work.
- The MCP tools that currently address the Need.
- The Release on which testers verified the Need.

**Tracking chain.** Need → Platform and IWE Promise → Change → Release. A Need describes what a Role wants in a usage situation. Document 2 maintains it. A Platform and IWE Promise specifies the promised outcome, who receives it, how to verify it, and who owns the Promise. The promises section of the Platform Pack maintains it. A Change describes a difference that a person notices between two versions of a System, either in its behavior or in its documentation. A Change is a Feature, Improvement, or Fix. Link a Change to a Promise only after confirming the link. Record the Change as a row in document 4. Use one list of Systems: the “Systems, Releases, and Release Owners” table in document 3 (DP.ARCH.001, §2). It lists Template-based IWE; Open and Plus by region (Open Aisystant, Open for the Community of Engineer-Managers, Aisystant MCP, and MCP for the Community of Engineer-Managers); the transitional gateway at mcp.aisystant.com; the regional IWE test environment; the Community of Engineer-Managers bot; Platform sites; and other Platform programs. Vendor-hosted IWE and Developer IWE are types of IWE in which a Change can be visible (the “Where Visible” column in document 4), not separate Systems. The IWE template stores the documents for Template-based IWE and does not count as a System itself. A Release is a verified version of a System's documents that the Release Owner makes available to people. Each System has its own Releases and its own Release Owner. One Change can address several Needs, and one Need can require several Changes. Builds (release candidates) and pull requests are not part of this chain. Document 4 tracks only the three kinds of Changes. Handle other entries, such as materials, metrics, and checks, separately.

**Change codes.** Each Change has a permanent code such as `Ts1-07`: the Need number from document 2 and the Change's sequence number for that Need. The code stays the same across snapshots, so readers can tell which row changed.

**Change codes: labeling changelog entries (20 November 2026) — one case, not a standard.** The team used the following three rules for Release 0.42.0. The owner of document 4 did not approve them as a general standard.

- Assign a changelog entry the Change code from document 4 only if the row describes that entry's visible outcome. If no row describes the same outcome, add a Change row with a new code instead of forcing the entry into a related row. A mismatched code credits the wrong row and makes the record inaccurate.
- The team used the “Internal” label only when the user could not see the outcome, and always gave a reason. The tracking chain defines a Change as a difference a person notices. Labeling a visible outcome “Internal” hides it from the record.
- The team did not create a Need just to assign a code. One entry had a visible outcome but matched no Need in document 2. It kept the “Internal” label with a reason, despite the previous rule. The team deferred the decision on how to handle such cases. Direct questions about the Need to the maintainers of document 2.

Case: IWE template Release 0.42.0 (10 November 2026). These figures describe the case, not a standard. The template changelog had 68 entries without codes in the [0.42.0] section. Existing codes that looked related sometimes described a different visible outcome. For example, locking Repository settings is not the same as delivering Knowledge through a publishing gate. The reverse error also occurred: one “Internal” entry hid a visible outcome and received a new row, while two entries with codes turned out to be internal. One entry kept the “Internal” label with a reason: users could now invoke a Skill with words, but no Need covered it. Creating a Need just for the invocation phrases would invent one. In the end, 47 entries received codes and 21 were labeled “Internal” with a reason. Document 4 gained six rows: Ts3-13, Ts23-13, Ts70-05, Ts78-09, Ts78-10, and Ts93-06.

**Who maintains it and how often.** The team maintains the document by hand. The tester fills in “Verified on Release” after testing the Release. The Release Owner records the snapshot date for each Release. One date applies to the entire document. Automatic assembly from work cards comes with the Release Dashboard. Until then, the team does not rebuild the document automatically. The Release Dashboard uses document 4 as its source. Each dashboard row represents a Change with a `Ts` code. If the wording differs, document 4 takes precedence. Once the dashboard builder is operational, the dashboard feeds the “Verified on Release” column, and the team no longer updates that column manually.

**Limits.** Work stages come from work descriptions, not from code. “The means exists” means the code exists. Only testing on a Release shows whether it works.

</details><!-- /fold -->

<details><!-- fold -->
<summary>
<a id="where-each-question-belongs"></a>

## Where each question belongs

</summary>

| If the question is | Document |
|---|---|
| “Why?” | 1. Intelligence Development Ecosystem Concept |
| “Who needs what?” | 2. Needs |
| “What does it use, and how does it work?” | 3. Platform and IWE Architecture |
| “Is it available yet?” | 4. Status by Need |
| “Why did we decide this?” | 5. Working Records |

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
    D4["4. Status by Need"]
    D5["5. Working Records"]
    D1 -- "three Need owners, how to identify the owner, and what the work produces" --> D2
    D2 -- "Need number" --> D3
    D2 -- "Need number" --> D4
    D3 -- "System, Subsystem, and Module" --> D4
    D5 -. "why we decided this" .-> D1
    D5 -. "why we decided this" .-> D2
    D5 -. "why we decided this" .-> D3
    D5 -. "why we decided this" .-> D4
```

- **1 → 2.** The Concept defines three Need owners and identifies the owner by who produces the outcome. It also defines what the work produces. Document 2 uses these definitions to label each Need.
- **2 → 3.** Document 3 takes the Need number from document 2 and maps it to a functional Subsystem and a Module (Need → functional Subsystem → Module).
- **2, 3 → 4.** Document 4 takes the Need number from document 2 and the System and Subsystem or Module from document 3. It records the corresponding status, work stages, and Release on which testers verified the Need.
- **5 → all.** The Working Records explain the rationale behind the decisions and record discrepancies and history.

</details><!-- /fold -->

<details><!-- fold -->
<summary>
<a id="rules-for-the-document-set"></a>

## Rules for the document set

</summary>

- Only document 2 maintains Need numbers. Documents 3 and 4 use those numbers without copying the Need text.
- Only document 4 tracks the status of the means that address each Need (what works, what works partially, and what is missing) and the work stages for each Need (Done, In Progress, Planned, and Deferred). Document 3 links to it. Notes about the Architecture in documents 2 and 3, such as “no Module assigned” or “missing functions,” do not describe the status of the means and stay where they are.
- The Pack does not take content from document 4. Document 4 references Need numbers in document 2 and Subsystems and Modules in document 3.
- Record each claim in one document. Other documents reference it by section number and title.
- Edit documents 1–3 only with the author's approval. The people who do the work maintain documents 4 and 5.
- Each of documents 1–3 starts with a “Five documents and how they connect” block. It explains the document's place in the chain, what it receives, and what it passes on.

</details><!-- /fold -->

