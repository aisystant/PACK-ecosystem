---
domain: ECO
id: ECO.M.020
last_updated: 2026-07-23
name: Dual-channel distribution
status: draft
type: method
valid_from: 2026-05-27
---

# ECO.M.020: Dual-channel distribution — marketplace and sideloading fallback to avoid single-vendor lock-in

## Context

Marketplaces (Microsoft VS Code, Chrome Web Store, Apple App Store, npm, Slack App Directory, GitHub Apps) are a single point of failure for developers of extensions, plugins, and apps:
- A marketplace suspends publication under its security policy.
- An automated review produces a false positive, and the marketplace removes the account.
- A marketplace changes its distribution policy by introducing a paid subscription or new requirements.

Any of these events interrupts update delivery to existing users.

## Forces

_(Optional) The competing pressures this method balances._

| Force | Tension |
|-------|---------|
| One marketplace channel (trust, automatic updates) ↔ single point of failure | A marketplace provides trusted delivery. But when it is the only channel, a publication freeze or account removal (see “Context”) stops updates for all users at once. |
| Investment in a backup channel (about 4–8 hours; see “Cost”) ↔ payoff only if a rare event occurs | A backup channel costs time up front, and the likelihood that it will be needed is hard to gauge. That makes it harder to justify than a visible Feature. |
| Simplicity of one delivery channel ↔ reliability of an independent sideloading fallback | Step 2 of “Algorithm” makes the backup channel mandatory. Using only the marketplace is simpler, but it removes the fallback. |

## Algorithm

1. **Primary channel.** Publish through the marketplace (VS Code Extension Marketplace, Chrome Web Store, and so on).
2. **Backup channel — mandatory.** The CI pipeline also builds and publishes an Artifact for sideloading:
   - VS Code: a `.vsix` file.
   - Chrome: a `.crx` file or an unpacked extension.
   - iOS: TestFlight or an ad hoc IPA.
   - npm: a tarball on your own CDN.
3. **Backup Artifact distribution.**
   - Publish it in a signed, versioned GitHub Release.
   - Provide a changelog and installation instructions on your own domain.
   - Include sideloading instructions in the README. Do not wait until users need them.
4. **CI automation.** Configure CI to publish the Backup automatically with every Release. Do not wait for a crisis to publish it manually.

## Cost

Allow about 4–8 hours of extra work per extension or plugin for the first Release. CI handles ongoing publication, so no manual maintenance is required.

## Scope

**Use this method when:**
- The marketplace is the only official channel for delivering updates.
- An interruption in update delivery can cause existing users to lose data or disrupt their workflow.
- The marketplace policy is unclear or has changed in the past two years.

**Antipattern:** “We will figure it out when we get blocked.” By then, users already depend on the product. Set up the backup channel before an interruption, not in response to one.

## Applicability

VS Code, Chrome, Firefox, Slack, GitHub Apps, mobile app stores, npm / PyPI / RubyGems, and any extension, plugin, or app system that depends on a marketplace.

## Bias-Annotation (tentative)

This card is still a draft. It has not yet been calibrated in practice.

| Bias | Direction of distortion |
|------|--------------------------|
| A green result for the primary channel is taken to mean everything works | A successful marketplace publication draws attention away from checking whether CI also builds and publishes the backup Artifact with every Release (see “Algorithm,” step 4). |
| A rare disruption gets less weight than the immediate cost of the work | A publication freeze or account removal (see “Context”) feels abstract next to 4–8 hours of work (see “Cost”). That can make the risk of losing all users seem less significant than it is. |
| The “Applicability” list puts too much emphasis on the current stack | Readers focus on the platforms they use today and overlook that the pattern applies to any marketplace-dependent system (see “Applicability”). |

