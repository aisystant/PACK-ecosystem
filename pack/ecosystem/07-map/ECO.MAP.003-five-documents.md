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
  what it contains, where to find it, how often it changes, and what it passes to
  other documents.
type: map
updated: 2026-11-20
---

# [ECO.MAP.003] Five Ecosystem Documents

**Who this is for:** anyone who reads or edits descriptions of the ecosystem, the Platform, and the AI environment, including team members, authors, and their AI agents. **What question it answers:** what each document covers, where to find it, and how the documents relate. **What you will not find here:** the content itself. Follow the links to the five documents below.

<details><!-- fold -->
<summary>
<a id="why-five-documents"></a>

## Why five documents

</summary>

Do not describe the same thing in several places. One copy can go out of date while another stays current, leaving readers unsure which to trust. The five documents answer separate questions: why the ecosystem exists, what people need, how it works, what already works, and why decisions were made. Each document has one question and its own audience. Record each claim in one document and refer to it from the others.

</details><!-- /fold -->

<details><!-- fold -->
<summary>
<a id="five-documents"></a>

## The five documents

</summary>

| No. | Document | What question it answers | Who it is for | What it contains | Where to find it | How often it changes |
|---|---|---|---|---|---|---|
| 1 | Intelligence Development Ecosystem Concept | Why the ecosystem exists and what develops | Everyone, including external readers and their AI | The central idea: people create Systems using Systems Thinking and their own AI environment; three developing Systems (the person, the AI environment, and the Iron Human); Community culture and the Method Library; three types of Need owner and how to identify the owner; what the work creates and how to measure it; three states of the AI environment; six levels of Change; self-sustaining development and transitions between work and development; five dimensions of development; who creates the ecosystem; what the Concept does not claim | [Ecosystem Pack, ECO.CONCEPT.001](https://github.com/aisystant/PACK-ecosystem/blob/main/pack/ecosystem/02-domain-entities/ECO.CONCEPT.001-ecosystem-concept.md) | Rarely, when the vision changes |
| 2 | Needs | Whose Needs these are and which Platform and IWE Promises cover them | Product specialist, architect, tester, and Release Owner | 103 Needs in 12 groups, from exploring without registering to carrying out external work that goes through acceptance. For each Need: who has it and who owns it (the Iron Human, the person, or the Creators), what the person gets, which channels they use, and where the supporting capabilities will run. It also covers the procedure and promise for external work with acceptance, and missing functions linked to their Needs. The document is adding success criteria for each Need (what to measure, the target, the data source, and who is accountable) and the promises that cover it. | [Platform Pack, DP.MAP.005](https://github.com/aisystant/PACK-digital-platform/blob/main/pack/digital-platform/07-map/DP.MAP.005-mcp-scenarios.md) | When a new Need or promise arises |
| 3 | Platform and IWE Architecture | How the Platform and IWE are structured. This is the baseline Architecture. The development team maintains it through pull requests. | Development team and architect | Boundaries between the person, the AI environment, the Platform, and the surrounding environment; functional Subsystems of the Platform and IWE; Platform layers along the request path; Modules (specific programs and Services); Deployment; MCP; data; key mechanisms and end-to-end paths; mappings from functional Subsystem to Module and from Need to functional Subsystem to Module; architectural characteristics and principles; AI behavior rules; open questions; terms; three kinds of IWE where a Change is visible (Template-based IWE, Vendor-hosted IWE, and Developer IWE); Systems, their Releases, and their Release Owners; the transition from mcp.aisystant.com to four target MCP servers | [Platform Pack, DP.ARCH.001](https://github.com/aisystant/PACK-digital-platform/blob/main/pack/digital-platform/02-domain-entities/DP.ARCH.001-platform-architecture.md) | When the Architecture changes |
| 4 | Status by Need | What already works, what is in progress, what is planned, and what needs checking | Release Owner and testers; this document feeds the Release Dashboard | One row per Need (see below); the capabilities that support each Need; all visible Changes by Need, each with a permanent code | [Ecosystem Development Repository, Goals-State](https://github.com/aisystant/DS-ecosystem-development/blob/main/C.IT-Platform/C2.IT-Platform/C2.3.Operations/Goals-State/state-by-goals.md) | Continuously, with every Release and whenever the work changes |
| 5 | Working Records | Why decisions were made | The author and agents; the team does not need to read it | Decisions and reasons; discrepancies between earlier descriptions; status information removed from the Architecture; notes on Need ownership and the reasons for each assignment; drafts used to assemble documents 2–4; the basis for each claim in the Concept | [Ecosystem Development Repository, Goals-State/working-records](https://github.com/aisystant/DS-ecosystem-development/tree/main/C.IT-Platform/C2.IT-Platform/C2.3.Operations/Goals-State/working-records) | As work progresses; no other document copies these records |

The founder's documents about their life's work (the mission and charter) are outside this set. They remain the founder's own documents, and the Concept refers to them.

</details><!-- /fold -->

<details><!-- fold -->
<summary>
<a id="document-4-in-detail"></a>

## Document 4 in detail

</summary>

**What a row contains.** Each row represents one Need:

- the Need number from document 2 (document 2 maintains the wording; document 4 does not copy it);
- the state of the capabilities that support the Need: R — works; Ch — works partially; N — exists but is unverified; Z — exists but does not work; O — no capability exists. The number beside each letter shows how many capabilities are in that state;
- four work status columns: "Done," "In Progress," "Planned," and "Deferred." Each count shows how many Changes for the Need are at that stage. The letters apply only to capability states;
- the MCP tools that currently serve the Need;
- the Release on which testers verified the Need.

**Tracking chain.** Need → Platform and IWE Promise → Change → Release. A Need describes what a Role wants in a usage situation. Document 2 maintains Needs. A Platform and IWE Promise states the promised outcome, who receives it, how to verify it, and who is accountable for it. The Platform Pack maintains these promises in its promises section. A Change describes a difference in System behavior or documentation between two versions that a person can notice. It is a Feature, an Improvement, or a Fix. Link a Change to a promise only when the link is confirmed. Track the Change in a row in document 4. Document 3 maintains the single list of Systems in the "Systems, Releases, and Release Owners" table (DP.ARCH.001, §2): Template-based IWE; Open and Plus by region (Open Aisystant, Open for the Community of Engineer-Managers, Aisystant MCP, and the Community of Engineer-Managers MCP); the transitional gateway at mcp.aisystant.com; the regional IWE test environment; the Community of Engineer-Managers bot; Platform sites; and other Platform programs. Vendor-hosted IWE and Developer IWE are kinds of IWE where a Change is visible (the "Where Visible" column in document 4), not Systems. The IWE template stores the documents for Template-based IWE but is not itself a System. A Release is a verified version of a System's documents that people receive. Each System has its own Releases and Release Owner. One Change can serve several Needs, and one Need can require several Changes. Builds (release candidates) and pull requests are outside the chain. Document 4 tracks only the three types of Change. Handle other records, such as materials, metrics, and checks, separately.

**Change codes.** Each Change has a permanent code such as `C1-07`. It combines the Need number from document 2 with a sequence number for Changes to that Need. The code stays the same across snapshots, so readers can see which row changed.

**Change codes: labeling changelog entries (added 20 November 2026) — practice from one case, not a general rule.** The following rules applied to Release 0.42.0 only. The owner of document 4 did not adopt them as a general rule.

- Assign a changelog entry the code of a Change row in document 4 only if the row describes the same visible result. If no row matches, add a Change row with a new code. Do not force a match with a related row. That assigns the wrong result to the row and makes tracking unreliable.
- Mark an entry "Internal" only if the user cannot see its result, and always state why. In the tracking chain, a Change is a difference a person can notice. Marking a visible result "Internal" hides it from tracking.
- Do not create a Need just to assign a code. In one case, a visible result did not match any Need in document 2. The entry kept its "Internal" label with a reason, despite the preceding rule. The general handling of this case remains unresolved. Direct questions about the Need to the maintainer of document 2.

Case: IWE template Release 0.42.0 on 10 November 2026. The numbers describe this case, not a general rule. The [0.42.0] section of the template changelog contained 68 entries without codes. Some proposed codes described different visible results: locking Repository settings is not the same as delivering Knowledge through a publishing gate. The reverse problem also occurred: one "Internal" entry hid a visible result and received a new row, while two entries with codes turned out to be internal. One entry kept its "Internal" label with a reason: users gained the ability to invoke a Skill with phrases, but no existing Need covered this result. Creating a Need just to cover those phrases would have meant inventing one. In the end, 47 entries received codes and 21 were marked "Internal" with a reason. Document 4 gained six rows: C3-13, C23-13, C70-05, C78-09, C78-10, and C93-06.

**Who maintains it and how often.** The team maintains the document manually. The tester fills in "Verified on Release" after checking the Release, and the Release Owner sets the snapshot date for each Release. One date applies to the whole document. Automatic assembly from work cards will arrive with the Release Dashboard. Until then, the document does not rebuild automatically. The dashboard draws from this document: each dashboard row represents a Change with a C code. If the wording differs, this document takes precedence. Once the dashboard builder is in use, it will supply the "Verified on Release" values and the team will stop updating that column by hand.

**Limits.** Work stages come from work descriptions, not from code. A capability that "exists" has code. Only a Release check shows whether the code works.

</details><!-- /fold -->

<details><!-- fold -->
<summary>
<a id="which-document-answers-which-question"></a>

## Which document answers which question

</summary>

| If the question is | Document |
|---|---|
| "Why?" | 1. Intelligence Development Ecosystem Concept |
| "Who needs what?" | 2. Needs |
| "What supports it, and how?" | 3. Platform and IWE Architecture |
| "Does it exist yet?" | 4. Status by Need |
| "Why was this decision made?" | 5. Working Records |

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
    D4["4. Status by Need"]
    D5["5. Working Records"]
    D1 -- "three types of Need owner and how to identify the owner; what the work creates" --> D2
    D2 -- "Need number" --> D3
    D2 -- "Need number" --> D4
    D3 -- "System, Subsystem, and Module" --> D4
    D5 -. "reasons for decisions" .-> D1
    D5 -. "reasons for decisions" .-> D2
    D5 -. "reasons for decisions" .-> D3
    D5 -. "reasons for decisions" .-> D4
```

- **1 → 2.** The Concept defines three types of Need owner and identifies the owner by who produces the result. It also defines what the work creates. Document 2 uses these distinctions to label each Need.
- **2 → 3.** Document 3 takes the Need number from document 2 and links it to a Subsystem and Module: Need → functional Subsystem → Module.
- **2, 3 → 4.** Document 4 takes the Need number from document 2, and the System and its Subsystem or Module from document 3. It uses these references to record capability states, work stages, and the Release on which testers verified the Need.
- **5 → all.** The Working Records explain why decisions were made. They record decisions, discrepancies, and history.

</details><!-- /fold -->

<details><!-- fold -->
<summary>
<a id="rules-for-the-document-set"></a>

## Rules for the document set

</summary>

- Only document 2 maintains Need numbers. Documents 3 and 4 refer to those numbers without copying the wording of the Needs.
- Only document 4 tracks capability states by Need (what works, what works partially, and what is missing) and work stages by Need (done, in progress, planned, and deferred). Document 3 refers to document 4 for that information. Notes about the Architecture in documents 2 and 3, such as "no Module assigned" or "missing functions," do not describe capability states and stay where they are.
- The Pack does not take content from document 4. Document 4 refers to Need numbers in document 2 and to Subsystems and Modules in document 3.
- Record each claim in one document. Other documents refer to it by section number and title.
- Edit documents 1–3 only with the author's approval. The people doing the work maintain documents 4 and 5.
- Each of documents 1–3 begins with a section titled "Five Documents and How They Relate." It explains where the document sits in the chain, what it receives, and what it passes on.

</details><!-- /fold -->

