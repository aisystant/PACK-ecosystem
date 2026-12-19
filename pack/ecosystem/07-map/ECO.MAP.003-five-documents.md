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
  what it contains, where it lives, how often it changes, and what it passes to other
  documents.
type: map
updated: 2026-11-20
---

# [ECO.MAP.003] Five Ecosystem Documents

**Who it is for:** Anyone who reads or edits descriptions of the ecosystem, the platform, or the AI environment: team members, authors, and their AI agents. **What question it answers:** What each document covers, where it lives, and how the documents connect. **What it does not contain:** The content itself. See the five documents linked below.

<details><!-- fold -->
<summary>
<a id="why-five-documents"></a>

## Why five documents

</summary>

Do not describe the same thing in several places. One description can go stale while another stays current, leaving readers unsure which one to trust. The five documents therefore answer separate questions: why the ecosystem exists, what people want, how the systems are built, what already works, and why decisions were made. Each document answers one question for a specific audience. Record each claim in one document and link to it from the others.

</details><!-- /fold -->

<details><!-- fold -->
<summary>
<a id="five-documents"></a>

## Five documents

</summary>

| No. | Document | What question it answers | Who it is for | What it contains | Where it lives | How often it changes |
|---|---|---|---|---|---|---|
| 1 | Intelligence Development Ecosystem Concept | Why the ecosystem exists and what develops | Everyone, including external readers and their AI agents | The central idea: a person creates systems through Systems Thinking and their own AI environment; three systems that develop (the person, the AI environment, and the Iron Human); community culture and the Method Library; three Need owners and how to identify the owner; what work produces and how to measure it; three states of the AI environment; six levels of Change; self-sustaining development and transitions between work and development; five dimensions of development; who creates the ecosystem; what the Concept does not claim | [Ecosystem Pack, ECO.CONCEPT.001](https://github.com/aisystant/PACK-ecosystem/blob/main/pack/ecosystem/02-domain-entities/ECO.CONCEPT.001-ecosystem-concept.md) | Rarely, when the underlying intent changes |
| 2 | Needs | Whose Needs these are and which Platform and IWE Promises address them | Product specialist, architect, tester, and Release Owner | 103 Needs in 12 groups, from exploring without registering to external work with acceptance; for each Need: who has it, who owns it (the Iron Human, the person, or the Creators), what the person gets, which channels they use, and where the supporting capabilities will run; the procedure and promise for external work with acceptance; missing functions mapped to Needs; for each Need, a success criterion (what to measure, the target, the data source, and who is responsible) and the promises that cover it (still being filled in) | [Platform Pack, DP.MAP.005](https://github.com/aisystant/PACK-digital-platform/blob/main/pack/digital-platform/07-map/DP.MAP.005-mcp-scenarios.md) | When a new Need or promise appears |
| 3 | Platform and IWE Architecture | How the Platform and IWE are built. This document provides the starting Architecture; the development team maintains it through pull requests. | Development team and architect | Boundaries between the person, the AI environment, the Platform, and its surroundings; functional Subsystems of the Platform and IWE; Platform layers along the request path; Modules (specific programs and Services); Deployment; MCP; data; key mechanisms and end-to-end paths; mappings from functional Subsystem to Module and from Need to functional Subsystem to Module; architectural characteristics and principles; rules for AI behavior; open questions; terms; three types of IWE where a Change is visible (Template-based IWE, Vendor-hosted IWE, and Developer IWE); Systems, their Releases, and their Release Owners; the transition from mcp.aisystant.com to four target MCP servers | [Platform Pack, DP.ARCH.001](https://github.com/aisystant/PACK-digital-platform/blob/main/pack/digital-platform/02-domain-entities/DP.ARCH.001-platform-architecture.md) | When the Architecture changes |
| 4 | Status by Need | What already works, what is in progress, what is planned, and what to check | Release Owner and testers. This document feeds the Release Board. | One row per Need (see below); supporting capabilities by Need; all visible Changes by Need, each with a permanent code | [Ecosystem development Repository, Goals-State](https://github.com/aisystant/DS-ecosystem-development/blob/main/C.IT-Platform/C2.IT-Platform/C2.3.Operations/Goals-State/state-by-goals.md) | Continually, with every Release and whenever the work changes |
| 5 | Working Records | Why decisions were made | The author and agents. The team does not need to read it. | Decisions and their rationale; discrepancies between earlier descriptions; status information moved out of the Architecture; Need ownership labels and explanations | [Ecosystem development Repository, Goals-State/working-records](https://github.com/aisystant/DS-ecosystem-development/tree/main/C.IT-Platform/C2.IT-Platform/C2.3.Operations/Goals-State/working-records) | As work progresses. Other documents do not copy these records. |

The founder's documents on their life's work (the mission and charter) are not part of this set. They remain the founder's own documents, and the Concept links to them.

</details><!-- /fold -->

<details><!-- fold -->
<summary>
<a id="document-4-in-detail"></a>

## Document 4 in detail

</summary>

**What a row contains.** Each row covers one Need:

- The Need number from document 2. Document 2 maintains the Need text; document 4 does not copy it.
- The status of the capabilities that support the Need: R — works; Ch — works partially; N — exists but is not verified; Z — exists but does not work; O — no capability exists. The number next to each letter shows how many capabilities have that status.
- The stages of work on the Need, shown as counts in four columns: "Done", "In Progress", "Planned", and "Deferred". Each count shows how many Changes for that Need are at that stage. The letters apply only to capability status.
- The MCP tools that currently support the Need.
- The Release on which the tester verified the Need.

**Tracking chain.** Need → Platform and IWE Promise → Change → Release. A Need describes what a Role wants in a usage situation. Document 2 tracks it. A Platform and IWE Promise states the promised outcome, who it is for, how to verify it, and who is responsible for it. The promises section of the Platform Pack tracks it. A Change describes a difference between two versions that a person notices in the System's behavior or in the content of its documents. Its type is Feature, Improvement, or Fix. Link a Change to a promise only when the link is confirmed. Document 4 tracks each Change in a row. The "Systems, Releases, and Release Owners" table in document 3 (DP.ARCH.001, §2) is the single list of Systems: Template-based IWE; Open and Plus by region (Open Aisystant, Open for the Community of Engineer-Managers, Aisystant MCP, and the Community of Engineer-Managers MCP); the transitional gateway mcp.aisystant.com; the regional IWE test environment; the Community of Engineer-Managers bot; Platform sites; and other Platform programs. Vendor-hosted IWE and Developer IWE are types of IWE where a Change is visible (the "Where Visible" column of document 4), not Systems. The IWE Template stores the documents for the Template-based IWE System and does not count as a System itself. A Release is a version of a System's documents that passes Verification and goes out to users. Each System has its own Releases and its own Release Owner. One Change can serve several Needs, and one Need can require several Changes. Builds (release candidates) and pull requests are not part of the chain. Document 4 tracks only the three types of Change. Handle other entries, such as materials, metrics, and checks, separately.

**Change codes.** Each Change has a permanent code such as "C1-07": the Need number from document 2 and the sequence number of the Change for that Need. The code stays the same across snapshots, so readers can see which row changed.

**Change codes: labeling changelog entries (added on 20 November 2026) — an example, not a rule.** The team used the following approach for Release 0.42.0. The owner of document 4 did not adopt it as a general rule.

- The team assigned a changelog entry the code of a Change row in document 4 only if that row described the same visible result. If no row matched, the team added a row with a new code instead of assigning a similar code. Reusing a similar code attributes the wrong result to the row and makes the record inaccurate.
- The team labeled an entry "internal" only if users could not see the result, and always gave a reason. Under the tracking chain, a Change is a difference a person notices. Labeling a visible result "internal" hides it from tracking.
- The team did not create a Need just to assign a code. One entry described a visible result that matched no Need in document 2. The team left it marked "internal" and gave a reason, despite the previous rule. How to handle such cases remains unresolved. The team deferred the entry; the maintainer of document 2 handles the question of whether it represents a Need.

**Example: IWE Template Release 0.42.0, 10 November 2026.** The figures describe this case, not a standard. The [0.42.0] changelog section had 68 entries without codes. At first, the team considered reusing similar codes, but those codes described different visible results. For example, locking Repository settings is not the same as delivering Knowledge through a publishing gate. The team also found the reverse error: one "internal" entry hid a visible result and got a new row, while two entries with codes were actually internal. One visible result stayed "internal" with a reason: users could now invoke a Skill by using certain phrases, but no Need covered that behavior. Creating a Need just for those phrases would have meant inventing one. In the end, 47 entries received codes and 21 stayed "internal" with reasons. The team added six rows to document 4: C3-13, C23-13, C70-05, C78-09, C78-10, and C93-06.

**Who maintains it and how often.** The tester fills in "Verified on Release" after checking a Release. The Release Owner sets the snapshot date at each Release. The whole document shares one snapshot date. Until the Release Board is in place, the team maintains the document by hand. The board will bring automatic assembly from work cards. Each Release Board row represents a Change with a C code. If the text differs, document 4 takes precedence. Once the board generator is in use, the board will supply the "Verified on Release" column, and the team will stop updating it by hand.

**Limits.** Work stages come from work descriptions, not from code. "A capability exists" means that the code exists. Only a check on the Release shows whether it works.

</details><!-- /fold -->

<details><!-- fold -->
<summary>
<a id="where-each-question-belongs"></a>

## Where each question belongs

</summary>

| If the question is | Document |
|---|---|
| "Why?" | 1. Intelligence Development Ecosystem Concept |
| "What, and for whom?" | 2. Needs |
| "What supports it, and how?" | 3. Platform and IWE Architecture |
| "Does it exist yet?" | 4. Status by Need |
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
    D4["4. Status by Need"]
    D5["5. Working Records"]
    D1 -- "three Need owners and how to identify the owner; what work produces" --> D2
    D2 -- "Need number" --> D3
    D2 -- "Need number" --> D4
    D3 -- "System, Subsystem, and Module" --> D4
    D5 -. "why decisions were made" .-> D1
    D5 -. "why decisions were made" .-> D2
    D5 -. "why decisions were made" .-> D3
    D5 -. "why decisions were made" .-> D4
```

- **1 → 2.** The Concept defines three Need owners and what work produces. The owner is whoever produces the result. Document 2 uses these distinctions to label each Need.
- **2 → 3.** Document 3 uses the Need number from document 2 to link the Need to a functional Subsystem and a Module: Need → functional Subsystem → Module.
- **2, 3 → 4.** Document 4 takes the Need number from document 2 and the System and Subsystem or Module from document 3. It uses these references to record capability status, work stages, and the Release on which the tester verified the Need.
- **5 → all.** The Working Records explain why decisions were made. They cover decisions, discrepancies, and history.

</details><!-- /fold -->

<details><!-- fold -->
<summary>
<a id="rules-for-the-document-set"></a>

## Rules for the document set

</summary>

- Only document 2 maintains Need numbers. Documents 3 and 4 use the Need number without copying the Need text.
- Only document 4 tracks the status of capabilities by Need (what works, what works partially, and what does not exist) and the stages of work by Need (done, in progress, planned, and deferred). Document 3 links to it. Architecture notes in documents 2 and 3, such as "no Module assigned" or "missing functions", do not count as capability status and stay where they are.
- The Pack does not copy content from document 4. Document 4 refers to Need numbers in document 2 and to Subsystems and Modules in document 3.
- Record each claim in one document. When another document refers to the claim, give the section number and title.
- Edit documents 1–3 only with the author's approval. The people doing the work maintain documents 4 and 5.
- Each of documents 1–3 starts with a "Five documents and how they connect" block. It explains the document's place in the chain, what it receives, and what it passes on.

</details><!-- /fold -->

