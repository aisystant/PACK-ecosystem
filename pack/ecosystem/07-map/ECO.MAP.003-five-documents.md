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
  AI environment. This overview explains what question each document answers, who
  it is for, what it contains, where it lives, how often it changes, and what it passes
  to the other documents.
type: map
updated: 2026-11-20
---

# [ECO.MAP.003] Five Ecosystem Documents

**Who this is for:** Anyone who reads or edits descriptions of the ecosystem, the platform, or the AI environment: team members, authors, and their AI agents. **What question it answers:** What each document covers, where it lives, and how the documents relate. **What not to look for here:** The content itself. It lives in the five documents linked below.

<details><!-- fold -->
<summary>
<a id="why-this-set"></a>

## Why this set exists

</summary>

Do not describe the same thing in multiple places. One copy goes out of date while another stays current, and readers do not know which to trust. The five documents answer separate questions: “Why?”, “What do people want?”, “How is it built?”, “What already works?”, and “Why did we decide this?” Each document answers one question for a specific audience. Record each claim in one document and reference it from the others.

</details><!-- /fold -->

<details><!-- fold -->
<summary>
<a id="five-documents"></a>

## The five documents

</summary>

| No. | Document | What question it answers | Who it is for | What it contains | Where it lives | How often it changes |
|---|---|---|---|---|---|---|
| 1 | Intelligence Development Ecosystem Concept | Why the ecosystem exists and what develops | Everyone, including external readers and their AI agents | The central idea: people build systems using Systems Thinking and their own AI environment; three developing Systems (the person, the AI environment, and the Iron Human); community culture and the Method Library; three Need owners and how to identify them; what work produces and how to measure it; three states of the AI environment; six levels of Change; self-sustaining development and transitions between work and development; five dimensions of development; who builds the ecosystem; what the Concept does not claim | [Ecosystem Pack, ECO.CONCEPT.001](https://github.com/aisystant/PACK-ecosystem/blob/main/pack/ecosystem/02-domain-entities/ECO.CONCEPT.001-ecosystem-concept.md) | Rarely: when the underlying vision changes |
| 2 | Needs | Whose Needs the platform and AI environment serve, and which promises cover them | Product specialist, architect, tester, and Release Owner | 103 Needs in 12 groups, from exploring without registering to external work with acceptance; for each Need: who has it, who owns it (the Iron Human, the person, or the Creators), what the person receives, which channels they use, and where the supporting capabilities will live; the process and promise for external work with acceptance; missing functions mapped to Needs; a success criterion for each Need (measure, target, data source, and owner) and the promises that cover it (still being filled in) | [Platform Pack, DP.MAP.005](https://github.com/aisystant/PACK-digital-platform/blob/main/pack/digital-platform/07-map/DP.MAP.005-mcp-scenarios.md) | When a new Need or promise appears |
| 3 | Platform and IWE Architecture | How the platform and IWE are built. This document provides the initial Architecture. The development team maintains it through pull requests. | Development team and architect | Boundaries between the person, the AI environment, the platform, and the surrounding Environment; functional Subsystems of the platform and IWE; platform layers along the request path; Modules as concrete programs and Services; Deployment; MCP; data; key mechanisms and end-to-end paths; mappings from functional Subsystem to Module and from Need to functional Subsystem to Module; architectural characteristics and principles; AI behavior rules; open questions; terminology; three IWE variants where a Change can be visible (Template-based IWE, Vendor-hosted IWE, and Developer IWE); Systems, their Releases, and their Release Owners; migration from mcp.aisystant.com to four target MCP servers | [Platform Pack, DP.ARCH.001](https://github.com/aisystant/PACK-digital-platform/blob/main/pack/digital-platform/02-domain-entities/DP.ARCH.001-platform-architecture.md) | When the Architecture changes |
| 4 | Status by Need | What already works, what is in progress, what is planned, and what to check | Release Owner and testers; this document is the source for the Release Dashboard | One row per Need (see details below); capabilities by Need; all visible Changes by Need, each with a permanent code | [Ecosystem Development Repository, Goals-State](https://github.com/aisystant/DS-ecosystem-development/blob/main/C.IT-Platform/C2.IT-Platform/C2.3.Operations/Goals-State/state-by-goals.md) | Continuously: with every Release and whenever work status changes |
| 5 | Working Records | Why each decision was made | Author and agents; the team does not need to read it | Decisions and their rationale; discrepancies between earlier descriptions; status information moved out of the Architecture; Need ownership labels and explanations; drafts used to assemble documents 2–4; the source of every claim in the Concept | [Ecosystem Development Repository, Goals-State/working-records](https://github.com/aisystant/DS-ecosystem-development/tree/main/C.IT-Platform/C2.IT-Platform/C2.3.Operations/Goals-State/working-records) | As work progresses; other documents do not copy these records |

The founder's documents about their life's work (the mission and charter) are not part of this set. They remain the founder's own documents, and the Concept links to them.

</details><!-- /fold -->

<details><!-- fold -->
<summary>
<a id="document-4-in-detail"></a>

## Document 4 in detail

</summary>

**What a row contains.** Each row covers one Need:

- The Need number from document 2. Document 2 maintains the wording; document 4 does not copy it.
- The status of the capabilities that serve the Need: W = works, P = partly works, U = exists but is untested, F = exists but does not work, A = absent. The number next to a letter shows how many capabilities have that status.
- Four columns track work on the Need: “Done”, “In progress”, “Planned”, and “Deferred”. Each number counts the Changes at that stage. The letters refer only to capability status.
- The MCP tools that currently serve the Need.
- The Release against which the Need passes Verification.

**Tracking chain.** Need → Platform and IWE Promise → Change → Release. A Need describes what a Role wants in a usage situation. Document 2 tracks it. A Platform and IWE Promise states the promised outcome, who receives the promise, how to verify it, and who owns it. The promises section of the Platform Pack tracks it. A Change describes a difference between two versions that a person can notice, either in the System's behavior or in its documents. The three types are Feature, Improvement, and Fix. Link a Change to a promise only when the link is confirmed. Document 4 tracks each Change in a row. The “Systems, Releases, and Release Owners” table in document 3 (DP.ARCH.001, §2) is the single list of Systems: Template-based IWE; Open and Plus by region (Open Aisystant, Community of Engineer-Managers Open, Aisystant MCP, and Community of Engineer-Managers MCP); the transitional gateway at mcp.aisystant.com; the regional IWE test environment; the Community of Engineer-Managers bot; platform websites; and other platform programs. Vendor-hosted IWE and Developer IWE are IWE variants where a Change is visible (the “Where visible” column in document 4), not Systems. The IWE Template stores the documents for Template-based IWE and does not count as a System in its own right. A Release is a verified version of a System's documents that people receive. Each System has its own Releases and Release Owner. One Change can serve several Needs, and one Need can require several Changes. Builds (release candidates) and pull requests are not part of the chain. Document 4 tracks only the three types of Changes. Handle other records, such as materials, metrics, and checks, separately.

**Change codes.** Each Change has a permanent code such as “Ts1-07”: the Need number from document 2 followed by the sequence number of the Change for that Need. The code stays the same across snapshots, so readers can see which row changes. The Working Records link Changes to the work that implements them ([result-codes.md](https://github.com/aisystant/DS-ecosystem-development/blob/main/C.IT-Platform/C2.IT-Platform/C2.3.Operations/Goals-State/working-records/result-codes.md)).

**Change codes: labeling changelog entries (2026-11-20 addendum) — one case, not a general rule.** The writer set the three rules below on 2026-11-10 before labeling entries for Release 0.42.0. The Peer partner and an independent reviewer agreed to apply them until Release 0.42.0. The owner of document 4 did not approve them as general rules.

- Give a changelog entry the code from a Change row in document 4 only if the row describes that entry's visible result. If no row describes the same result, add a Change row with a new code. Do not force the entry to fit a similar row. That assigns the wrong result to the row and makes tracking inaccurate.
- The team used the “internal” label only for entries with no user-visible result and always gave a reason. The addendum adds the rationale: under the tracking chain, a Change is a difference a person can notice. Labeling a visible result as internal hides it from tracking.
- The team did not create a Need just to assign a code. One entry had a visible result that did not match any Need in document 2. It kept the “internal” label with a reason, contrary to the previous rule. The team deferred the entry and did not decide how to handle such cases. The maintainer of document 2 decides whether there is a Need.

Case (IWE Template Release 0.42.0, 2026-11-10; the numbers describe this case, not a general rule). In the template changelog, 68 entries in the [0.42.0] section had no code. The Peer partner initially suggested codes from similar rows. The writer showed that the rows described different visible results: a Repository settings lock is not the same as delivering Knowledge through a publishing gate. The Peer partner agreed. The team also found the reverse error: one entry labeled “internal” hid a visible result and got a new row, while two entries with codes turned out to be internal. One entry kept the “internal” label with a reason: people could now invoke a Skill with words, but no existing Need covered it. Creating a Need just for the invocation phrases would invent one. The result: 47 entries with codes and 21 labeled “internal” with reasons. Document 4 gained six rows: Ts3-13, Ts23-13, Ts70-05, Ts78-09, Ts78-10, and Ts93-06 (DS-ecosystem-development, commit 03c5735d; the code table then held 748 codes). Sources: capture `DS-my-strategy/inbox/captures/2026-11.md:4850` and Extraction Report `DS-my-strategy/inbox/extraction-reports/2026-11-20-inbox-check-4.md`, candidate 2. The extractor's text was not used because it confused this document with the Platform Pack's separate Registry of result types, `result-kinds-registry.yaml`. The pilot made the decision on 2026-11-20.

**Who maintains it and how often.** The tester fills in “Verified on Release” after checking the Release. The Release Owner sets one snapshot date for the entire document at every Release. The team maintains the document manually until the Release Dashboard can assemble it from work cards. Each dashboard row represents a Change with a Ts code. If the wording differs, document 4 is authoritative. Once the dashboard builder is running, the dashboard will supply the “Verified on Release” column, and the team will stop updating that column by hand.

**Limits.** Work stages come from work descriptions, not from code. A capability “exists” if its code exists. Only a Release check shows whether it works.

</details><!-- /fold -->

<details><!-- fold -->
<summary>
<a id="where-information-belongs"></a>

## Where information belongs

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
    D1 -- "three Need owners and how to identify them; what work produces" --> D2
    D2 -- "Need number" --> D3
    D2 -- "Need number" --> D4
    D3 -- "System, Subsystem, and Module" --> D4
    D5 -. "why the decision was made" .-> D1
    D5 -. "why the decision was made" .-> D2
    D5 -. "why the decision was made" .-> D3
    D5 -. "why the decision was made" .-> D4
```

- **1 → 2.** The Concept defines the three Need owners and how to identify them: the owner is whoever produces the result. It also defines what work produces. Document 2 uses these distinctions to label each Need.
- **2 → 3.** Document 3 uses the Need number from document 2 to link the Need to a functional Subsystem and a Module (Need → functional Subsystem → Module).
- **2, 3 → 4.** Document 4 gets the Need number from document 2 and the System and Subsystem or Module from document 3. It uses these references to record status, work stages, and the Release used for Verification.
- **5 → all.** The Working Records explain why decisions were made. They record decisions, discrepancies, and history.

</details><!-- /fold -->

<details><!-- fold -->
<summary>
<a id="document-set-rules"></a>

## Rules for the document set

</summary>

- Only document 2 maintains Need numbers. Documents 3 and 4 reference the Need number without copying the wording.
- Only document 4 tracks capability status by Need (what works, what partly works, and what is missing) and work stages by Need (done, in progress, planned, and deferred). Document 3 links to it. Design notes in documents 2 and 3, such as “Module not assigned” and “missing functions”, do not report capability status and stay where they are.
- The Pack does not take content from document 4. Document 4 references Need numbers from document 2 and Subsystems and Modules from document 3.
- Record each claim in one document. Other documents cite it by section number and title.
- Edit documents 1–3 only with the author's approval. The people doing the work maintain documents 4 and 5.
- Documents 1–3 each start with a section titled “The five documents and how they connect”. It explains where that document fits, what it receives, and what it passes on.

</details><!-- /fold -->

