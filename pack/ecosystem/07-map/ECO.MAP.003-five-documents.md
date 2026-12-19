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
summary: Five documents describe the ecosystem, its digital Platform and a person's
  AI Environment. This guide explains what question each document answers, who it
  is for, what it contains, where it lives, how often it changes and what it passes
  to other documents.
type: map
updated: 2026-11-20
---

# [ECO.MAP.003] Five Ecosystem Documents

**Who this is for:** Anyone who reads or edits descriptions of the ecosystem, the Platform or the AI Environment: team members, authors and their AI agents. **What question this answers:** What does each document cover, where does it live and how do the documents relate? **What you will not find here:** The content itself. Follow the links below to the five documents.

<details><!-- fold -->
<summary>
<a id="why-five-documents"></a>

## Why five documents

</summary>

Do not describe the same thing in multiple places. When one description goes stale and another stays current, readers do not know which to trust. The five documents answer separate questions: “Why?”, “What do people want?”, “How is it built?”, “What already works?” and “Why did we decide this?” Each document answers one question for its own audience. Each claim appears in one document. The others link to it.

</details><!-- /fold -->

<details><!-- fold -->
<summary>
<a id="five-documents"></a>

## Five documents

</summary>

| No. | Document | What question it answers | Who it is for | What it contains | Where it lives | How often it changes |
|---|---|---|---|---|---|---|
| 1 | Intelligence Development Ecosystem Concept | Why the ecosystem exists and what develops | Everyone, including external readers and their AI agents | The central idea: a person creates Systems using Systems Thinking and their own AI Environment; three Systems that develop (the person, the AI Environment and the Iron Human); Community culture and the Method Library; three types of Need owners and how to identify the owner; what the work produces and how to measure it; three AI Environment states; six levels of Change; self-sustaining development and transitions between work and development; five dimensions of development; who creates the ecosystem; what the Concept does not claim | [Ecosystem Pack, ECO.CONCEPT.001](https://github.com/aisystant/PACK-ecosystem/blob/main/pack/ecosystem/02-domain-entities/ECO.CONCEPT.001-ecosystem-concept.md) | Rarely, when the overall intent changes |
| 2 | Needs | Whose Needs these are and which Platform and IWE Promises address them | Product specialists, architects, testers and the Release Owner | 103 Needs in 12 groups, from exploring without registering to doing work for an external client with formal acceptance; for each Need: who has it, who owns it (the Iron Human, the person or the creators), what the person gets, which channels they use and where the tools will run; the procedure and Promise for external work with formal acceptance; missing Features mapped to Needs; for each Need, a success criterion (what to measure, the target, the data source and who is responsible) and the Promises that cover it (still being filled in) | [Platform Pack, DP.MAP.005](https://github.com/aisystant/PACK-digital-platform/blob/main/pack/digital-platform/07-map/DP.MAP.005-mcp-scenarios.md) | When a Need or Promise is added |
| 3 | Platform and IWE Architecture | How the Platform and IWE are built. This is the starting Architecture. The development team maintains it through pull requests. | Development team, architects | Boundaries between the person, the AI Environment, the Platform and the surrounding Environment; functional Subsystems of the Platform and IWE; Platform layers along the request path; Modules (specific programs and Services); Deployment; MCP; data; key mechanisms and end-to-end paths; mappings from functional Subsystem to Module and from Need to functional Subsystem to Module; Architecture characteristics and principles; AI behavior rules; open questions; terms; three types of IWE where a Change can be visible (Template-based IWE, Vendor-hosted IWE and Developer IWE); Systems, their Releases and Release Owners; the transition from mcp.aisystant.com to four target MCP servers | [Platform Pack, DP.ARCH.001](https://github.com/aisystant/PACK-digital-platform/blob/main/pack/digital-platform/02-domain-entities/DP.ARCH.001-platform-architecture.md) | When the Architecture changes |
| 4 | State by Need | What already works, what is in progress, what is planned and what to verify | Release Owner and testers; this document is the source for the Release Board | One row per Need (see below); tools for each Need; all visible Changes by Need, each with a permanent code | [Ecosystem development Repository, Goals-State](https://github.com/aisystant/DS-ecosystem-development/blob/main/C.IT-Platform/C2.IT-Platform/C2.3.Operations/Goals-State/state-by-goals.md) | Continuously, with each Release and whenever the work changes |
| 5 | Working Records | Why the decisions were made | The author and agents; the team does not need to read it | Decisions and their rationale; discrepancies between earlier descriptions; state information moved out of the Architecture; labels and explanations for who owns each Need; Drafts used to assemble documents 2–4; sources for each claim in the Concept | [Ecosystem development Repository, Goals-State/working-records](https://github.com/aisystant/DS-ecosystem-development/tree/main/C.IT-Platform/C2.IT-Platform/C2.3.Operations/Goals-State/working-records) | As work progresses; the other documents do not copy these records |

Documents about the founder's life work, such as the mission and charter, are not part of the set. The author retains control of them, and the Concept links to them.

</details><!-- /fold -->

<details><!-- fold -->
<summary>
<a id="document-4-in-detail"></a>

## Document 4 in detail

</summary>

**What each row contains.** One row represents one Need:

- The Need number from document 2. Do not copy the Need text. Document 2 maintains it.
- The status of tools for the Need: W = works, P = works partially, U = exists but is unverified, F = exists but does not work, A = absent. The number next to each letter shows how many tools have that status.
- Work stages for the Need, in four columns: “Done,” “In progress,” “Planned” and “Deferred.” Each column counts the Changes for that Need at that stage. The letters apply only to tool status.
- The MCP tools that currently address the Need.
- The Release on which the tester verifies the Need.

**Tracking chain.** Need → Platform and IWE Promise → Change → Release. A Need is what a Role wants in a usage situation. Document 2 records it. A Platform and IWE Promise specifies the promised outcome, who receives it, how to verify it and who is responsible for keeping it. The Platform Pack records it in the promises section. A Change describes a difference in System behavior or in the content of its documents that a person can notice between two versions. It is a Feature, Improvement or Fix. Link a Change to a Promise only when the link is confirmed. Document 4 records each Change in a row. Keep a single System list: the “Systems, Releases and Release Owners” table in document 3 (DP.ARCH.001, §2). It lists Template-based IWE; Open and Plus by region (Open Aisystant, Community of Engineer-Managers Open, Aisystant MCP and Community of Engineer-Managers MCP); the transitional mcp.aisystant.com Gateway; the regional IWE test environment; the Community of Engineer-Managers bot; Platform sites; and other Platform programs. Vendor-hosted IWE and Developer IWE are types of IWE where a Change can be visible (the “Where visible” column in document 4), not Systems. The IWE Template stores the documents for the Template-based IWE System. The Template is not itself a System. A Release is a verified version of a System's documents that people receive. Each System has its own Releases and Release Owner. One Change can address several Needs, and one Need can require several Changes. Builds (Release candidates) and pull requests are outside the chain. Document 4 tracks only Features, Improvements and Fixes. Handle other records, such as materials, metrics and verification checks, separately.

**Change codes.** Each Change has a permanent code such as “Ts1-07”: the Need number from document 2 followed by the sequence number of the Change for that Need. The code stays the same across snapshots, so readers can see which row changed. The [code table](https://github.com/aisystant/DS-ecosystem-development/blob/main/C.IT-Platform/C2.IT-Platform/C2.3.Operations/Goals-State/working-records/result-codes.md) in the Working Records maps each code to the work that implements the Change. Document 4 does not track the implementing work.

**Change codes: labeling changelog entries (addition dated 20 November 2026) — one case, not a general rule.** The team used the following three rules to label entries for Release 0.42.0. The owner of document 4 did not approve them as a general rule.

- A changelog entry received a Change code from document 4 only if that row described the same visible result. If no row matched, the team added a row with a new code rather than forcing the entry to fit a similar row. Using a near match attributes the wrong result to the row and makes tracking unreliable.
- The team labeled an entry “internal only” only if users could not see its result, and always gave a reason. Under the tracking chain, a Change is a difference a person notices. Labeling a visible result “internal only” hides it from tracking.
- The team did not create a Need just to assign a code. One entry had a visible result but matched no Need in document 2. It kept the “internal only” label with a reason, despite the previous rule. How to handle such cases remains unresolved. Refer the question about the Need to the maintainers of document 2.

Case: IWE Template Release 0.42.0, 10 November 2026. The figures describe this case, not a general rule. The [0.42.0] section of the Template changelog had 68 entries without codes. Some similar rows described different visible results: locking Repository settings was not the same as delivering Knowledge through a publication gate. The reverse error also occurred. One entry labeled “internal only” hid a visible result and received a new row, while two entries with codes turned out to be internal only. One entry kept the “internal only” label with a reason: users gained the ability to invoke a Skill with a phrase, but no Need covered it. Adding a Need just for those phrases would have meant inventing one. In the end, 47 entries received codes, and 21 received the “internal only” label with a reason. The team added six rows to document 4: Ts3-13, Ts23-13, Ts70-05, Ts78-09, Ts78-10 and Ts93-06.

**Who maintains it and how often.** The team maintains the document by hand. After verifying a Release, a tester fills in “Verified on Release.” The Release Owner sets the snapshot date for each Release. One snapshot date applies to the entire document. Automatic assembly from work cards arrives with the Release Board. Until then, the team does not rebuild the document automatically. This document is the source for the Release Board. Each Board row represents a Change with a Ts code. If the wording differs, this document takes precedence. Once the Board builder is in use, the Board supplies the “Verified on Release” column, and the team stops maintaining that column by hand.

**Limits.** Work stages come from work descriptions, not from code. “The tool exists” means the code exists. Only a Release check shows whether it works.

</details><!-- /fold -->

<details><!-- fold -->
<summary>
<a id="what-goes-where"></a>

## What goes where

</summary>

| If the question is | Document |
|---|---|
| “Why?” | 1. Intelligence Development Ecosystem Concept |
| “What does each person get?” | 2. Needs |
| “What does it use, and how does it work?” | 3. Platform and IWE Architecture |
| “Does it exist yet?” | 4. State by Need |
| “Why did we decide this?” | 5. Working Records |

</details><!-- /fold -->

<details><!-- fold -->
<summary>
<a id="how-the-documents-relate"></a>

## How the documents relate

</summary>

```mermaid
flowchart LR
    D1["1. Intelligence Development Ecosystem Concept"]
    D2["2. Needs"]
    D3["3. Platform and IWE Architecture"]
    D4["4. State by Need"]
    D5["5. Working Records"]
    D1 -- "three types of Need owners and how to identify the owner; what the work produces" --> D2
    D2 -- "Need number" --> D3
    D2 -- "Need number" --> D4
    D3 -- "System, Subsystem and Module" --> D4
    D5 -. "why the decisions were made" .-> D1
    D5 -. "why the decisions were made" .-> D2
    D5 -. "why the decisions were made" .-> D3
    D5 -. "why the decisions were made" .-> D4
```

- **1 → 2.** The Concept defines three types of Need owners and what the work produces. The owner is whoever produces the result. Document 2 labels each Need accordingly.
- **2 → 3.** Document 2 supplies the Need number. Document 3 links it to a Subsystem and Module through the chain “Need → functional Subsystem → Module.”
- **2, 3 → 4.** Document 2 supplies the Need number. Document 3 supplies the System and the Subsystem or Module. Document 4 uses these references to record tool status, work stages and the Release on which the tester verifies the Need.
- **5 → all.** The Working Records explain why the decisions were made and record discrepancies and history.

</details><!-- /fold -->

<details><!-- fold -->
<summary>
<a id="rules-for-the-set"></a>

## Rules for the set

</summary>

- Only document 2 maintains Need numbers. Documents 3 and 4 use the numbers without copying the Need text.
- Only document 4 tracks tool status by Need (what works, what works partially and what is missing) and work stages by Need (Done, In progress, Planned and Deferred). Document 3 links to document 4. Architecture notes in documents 2 and 3, such as “no Module assigned” or “missing Features,” do not describe tool status and stay where they are.
- The Pack does not take content from document 4. Document 4 refers to Need numbers in document 2 and to Subsystems and Modules in document 3.
- Each claim appears in one document. Other documents refer to it by section number and title.
- Edit documents 1–3 only with the author's approval. The people doing the work maintain documents 4 and 5.
- Documents 1–3 each start with a “Five documents and how they relate” section. It explains where the document fits in the chain, what it takes from the other documents and what it passes on.

</details><!-- /fold -->

