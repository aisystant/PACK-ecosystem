---
created: '2026-11-17'
epistemic_stage: forming
id: ECO.D.037
name: Method author versus author of the method description
name_en: Method author versus author of the method description
pack: PACK-ecosystem
related:
  see_also:
  - ECO.M.033
  - ECO.SC.007
  - ECO.ARCH.001
  - DP.FM.784
s2r_families:
- F8
schema_version: 1
status: draft
summary: A Method Library Card for someone else's method records two kinds of authorship
  and two legal bases. The license for the description does not cover the original
  source. Check distribution rights separately.
trust: medium
type: distinction
updated: '2026-11-17'
valid_from: '2026-11-09'
---

# ECO.D.037 — Method author versus author of the method description

## Distinction

- **Method author** — the person who devised the method (for example, Goldratt devised the Evaporating Cloud). Consult the original book or article, or the author's license, to determine what rights apply.
- **Author of the method description** — the person or team that writes the Method Library Card (for example, the pack team). The pack license (CC BY 4.0) applies only to this description.

## Rule

A Method Library Card for someone else's method has two authorship fields: the method author and the author of the method description. The license for the description does not cover the original source. To determine whether you can distribute the original text, check the original source separately. Do not infer permission from authorship or the pack license.

## Why it matters

Without this distinction, a card with just one source field reads as "our method under our license." The error becomes apparent as soon as you add a second method by someone else. If you import a large collection, such as Levenchuk's methods, you have to correct many records at once.

## Test

Use the Method Library record to answer four questions separately: Who devised the method? Who wrote the description? What license covers the description? What is known about the rights to the original source? If you answer any of these questions with "same as above" without checking, the record does not respect the distinction.

## Related entries

- ECO.M.033, step 4 — clarifies that "whose method, under which license" breaks down into two authorship fields and two legal bases.
- ECO.SC.007 — "the record lets you find the author, version, and license." The author and license are specific to the method or its description.
- ECO.ARCH.001 §3 — the "Method" stream preserves authorship, versions, and licensing separately for the method and its description.
- DP.FM.784 — the library schema used a fixed value in the "author" field and rejected every author after the first.

