---
domain: ECO
id: ECO.M.020
last_updated: 2026-07-23
name: Dual-channel distribution
status: draft
type: method
valid_from: 2026-05-27
---

# ECO.M.020: Dual-channel distribution — marketplace + sideloading fallback against single-vendor lock-in

## Context

Marketplaces (Microsoft VS Code, Chrome Web Store, Apple App Store, npm, Slack App Directory, GitHub Apps) are a single point of failure for extension, plugin, and app developers:
- A security policy can suspend publishing.
- An automated review can remove an account based on a false positive.
- A distribution policy can change, for example by introducing a paid subscription or new requirements.

Any of these events interrupts update delivery to existing users.

## Forces

_(Optional) Competing pressures the method balances._

| Force | Tension |
|-------|---------|
| A single marketplace channel (trust, automatic updates) ↔ single point of failure | A marketplace provides trusted delivery, but a publishing suspension or account removal (see “Context”) stops updates for ALL users at once. |
| Investment in a backup channel (~4–8 hours, see “Cost”) ↔ payoff only if a rare event occurs | A backup channel takes time to set up, and the likelihood of needing it is hard to gauge. That makes it harder to justify than a visible Feature. |
| Simplicity of a single delivery channel ↔ reliability through an independent sideloading fallback | Step 2 of “Algorithm” makes the backup mandatory. Using only the marketplace simplifies delivery but removes the fallback. |

## Algorithm

1. **Primary channel.** Publish through the marketplace (VS Code Extension Marketplace, Chrome Web Store, etc.).
2. **Mandatory backup channel.** The CI pipeline also builds and publishes an Artifact for sideloading:
   - VS Code: a `.vsix` file.
   - Chrome: a `.crx` file or an unpacked extension.
   - iOS: TestFlight or an ad hoc IPA.
   - npm: a tarball on your own CDN.
3. **Backup Artifact distribution.**
   - A signed, versioned GitHub Release.
   - Your own domain with a changelog and installation instructions.
   - Include sideloading instructions in the README. Do not wait until users need them.
4. **CI automation.** CI publishes the backup automatically with every Release. Do not wait for a crisis to publish it manually.

## Cost

About 4–8 hours of additional work per extension or plugin for the first Release. CI handles all ongoing work.

## When to use it

**Use this method when:**
- The marketplace is the only official channel for delivering updates.
- Existing users risk losing data or having their workflow disrupted if updates stop.
- The marketplace policy is unclear or has changed in the past two years.

**Anti-pattern:** “We will figure it out when we get blocked.” By then, users already depend on the software. Set up the backup channel before an interruption, not in response to one.

## Applicability

VS Code, Chrome, Firefox, Slack, GitHub Apps, mobile app stores, npm / PyPI / RubyGems, and any extension, plugin, or app system that depends on a marketplace.

## Source

Mitigation discussion, 2026-05-27.

## Bias-Annotation (tentative)

Tentative — this card is still a draft. Practice has not yet validated it:

| Bias | Direction of distortion |
|------|--------------------------|
| A green result on the primary channel looks like an all-clear | The CI and Release process focuses on successful marketplace publishing and overlooks whether CI also builds and publishes the backup Artifact with every Release (see “Algorithm”, Step 4). |
| The setup cost outweighs the perceived risk | The concrete cost of 4–8 hours (see “Cost”) takes priority over the abstract risk of a publishing suspension or account removal (see “Context”). This underestimates the impact: all users can lose access to updates. |
| The applicability list gives too much weight to the current stack | Attention stays on the platforms in use today, even though the pattern applies to any system that depends on a marketplace (see “Applicability”). |

---

> 2026-07-23 — The card moves to an expanded format (Forces + Bias-Annotation). Format reference: `SPF/pack-template/03-methods/_method-card-template.md`.

