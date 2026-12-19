---
domain: ECO
id: ECO.M.020
last_updated: 2026-07-23
name: Dual-channel distribution
status: draft
type: method
valid_from: 2026-05-27
---

# ECO.M.020: Dual-channel distribution — marketplace + sideloading fallback to avoid single-vendor lock-in

## Context

Marketplaces (Microsoft VS Code, Chrome Web Store, Apple App Store, npm, Slack App Directory, GitHub Apps) are a single point of failure for extension, plugin, and app developers:
- The marketplace suspends publishing under its security policy.
- An automated review flags an account incorrectly, and the marketplace removes it.
- The marketplace changes its distribution policy, for example by introducing a paid subscription or new requirements.

Any of these events interrupts updates for existing users.

## Forces

_(Optional) Competing pressures that the method balances._

| Force | Tension |
|-------|---------|
| One marketplace channel (trust, automatic updates) ↔ single point of failure | The marketplace provides a trusted delivery channel. If it is the only channel, a publishing suspension or account removal stops updates for ALL users at once (see “Context”). |
| Investment in a backup channel (~4–8 hours, see “Cost”) ↔ payoff only if a rare event occurs | A backup channel costs time up front, and the likelihood of needing it is hard to gauge. That makes it harder to justify than a visible Feature. |
| Simplicity of one delivery channel ↔ reliability of an independent sideloading fallback | Step 2 of “Algorithm” makes the backup mandatory. Using only the marketplace is simpler, but removes the fallback. |

## Algorithm

1. **Primary channel.** Publish through the marketplace (VS Code Extension Marketplace, Chrome Web Store, etc.).
2. **Mandatory backup channel.** The CI pipeline also builds and publishes an Artifact for sideloading:
   - VS Code: a `.vsix` file.
   - Chrome: a `.crx` file or an unpacked extension.
   - iOS: TestFlight or an ad hoc IPA.
   - npm: a tarball on your own CDN.
3. **Backup Artifact distribution.**
   - Publish a signed, versioned GitHub Release.
   - Use your own domain to host the changelog and installation instructions.
   - Include sideloading instructions in the README from the start.
4. **CI automation.** CI publishes the backup automatically with every Release. Do not wait for a crisis to publish it manually.

## Cost

Allow about 4–8 hours of additional work per extension or plugin for the first Release. CI handles ongoing publication, so it requires no manual maintenance.

## When to use this method

**Use it when:**
- The marketplace is the only official channel for delivering updates.
- Existing users could lose data or have their workflows disrupted if updates stop.
- The marketplace policy is unclear or has changed in the past two years.

**Antipattern:** “We will figure it out if the marketplace blocks us.” By then, users already depend on the product. Set up the backup channel before you need it.

## Applicability

VS Code, Chrome, Firefox, Slack, GitHub Apps, mobile app stores, npm / PyPI / RubyGems, and any extension, plugin, or app system that depends on a marketplace.

## Bias-Annotation (tentative)

This card is still a Draft. These observations have not yet been calibrated in practice:

| Bias | Direction of distortion |
|------|--------------------------|
| A green result on the primary channel is taken to mean that everything works | The Release process focuses on successful publication to the marketplace and overlooks whether CI also builds and publishes the backup Artifact (see step 4 of “Algorithm”). |
| The likelihood of disruption gets too little weight compared with the cost of the work | When setting priorities, the abstract risk of a publishing suspension or account removal (see “Context”) loses out to a concrete 4–8 hours of work (see “Cost”). This downplays the scale of the potential impact: losing all users. |
| The applicability list draws too much attention to the current stack | Readers focus on the platforms they use today and overlook that the pattern applies to any marketplace-dependent system (see “Applicability”). |

---

> Method card format: `SPF/pack-template/03-methods/_method-card-template.md`.

