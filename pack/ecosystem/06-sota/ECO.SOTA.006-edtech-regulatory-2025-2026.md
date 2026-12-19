---
created: 2026-03-24
id: ECO.SOTA.006
related:
- ECO.M.014
- ECO.D.006
s2r_families:
- F3
status: active
title: EdTech Regulatory Landscape (2025-2026)
type: sota
---

# ECO.SOTA.006: EdTech Regulatory Landscape (2025-2026)

## Context

EdTech regulation is tightening in three areas: children's data (COPPA 2.0), AI governance (EU AI Act), and personal data (GDPR and state laws). Schools use an average of 1,449 EdTech tools. Each tool must comply with the applicable rules.

---

## Key Regulations

### COPPA 2.0 (US, 2025-2026)

| Aspect | Before | After (June 2025) |
|--------|--------|-------------------|
| Consent model | Opt-out | **Opt-in** (explicit parental consent) |
| Data in scope | PII | Adds **geolocation and biometric data** |
| Penalties | Vary | Up to **$51,744 per child** |
| Third-party sharing | Allowed | Requires explicit parental permission |
| Full compliance deadline | — | **22 April 2026** |

**Impact on IWE:** If IWE serves children under 13, it must comply fully with COPPA. If it serves users over 13, COPPA does not apply, but state laws may still apply.

### EU AI Act (Phased Rollout, 2025-2026)

| Date | What Takes Effect |
|------|-------------------|
| February 2025 | Bans on certain AI practices (social scoring, real-time biometric identification) |
| August 2025 | Obligations for general-purpose AI |
| **August 2026** | **Full requirements for high-risk AI** |
| Penalties | Up to **€35 million or 7% of global turnover** |

**Classification:** AI in education falls into the **high-risk** category (Annex III). Requirements include risk management, data governance, transparency, human oversight, accuracy, and robustness.

**Impact on IWE:** Digital Twin and AI coaching fall into the high-risk category and require documentation, human oversight, and data governance.

### GDPR (EU, in Force)

| Requirement | Application to EdTech |
|-------------|-----------------------|
| Lawful basis | Consent or legitimate interest |
| Data minimization | Collect only what is necessary |
| Right to erasure | Delete data on request |
| Data portability | Export user data |
| DPO | Appoint a DPO for large-scale processing |

### FERPA (US, Educational Institutions)

FERPA applies to institutions that receive federal funding. An EdTech vendor acts as a "school official" with a legitimate educational interest. This arrangement does not require consent, but it does require a data agreement.

---

## State-Level Regulation (US)

- **121+ laws** protect student data beyond FERPA.
- Cybersecurity and privacy legislation has grown **620%** since 2020.
- States add their own requirements, such as California's CCPA/CPRA, the Colorado Privacy Act, and laws in Connecticut and Virginia.

---

## Multi-Layer Compliance Stack

```
EdTech platform
├── International: GDPR, EU AI Act
├── Federal (US): COPPA, FERPA
├── State (US): CCPA, state student privacy laws
└── Industry: SOC 2, ISO 27001 (voluntary but expected)
```

---

## Compliance Checklist for an EdTech Startup

### Minimum (Seed Stage)

- [ ] Publish a Privacy Policy and keep it up to date
- [ ] Obtain cookie consent (GDPR: opt-in for EU users)
- [ ] Put a Data Processing Agreement in place for B2B customers
- [ ] Encrypt data at rest and in transit
- [ ] Prepare at least a basic incident response plan

### When Scaling

- [ ] Complete a SOC 2 Type II Audit
- [ ] Appoint a DPO under GDPR if you serve EU users
- [ ] Comply with COPPA if you serve children under 13
- [ ] Prepare EU AI Act documentation if your AI is high-risk
- [ ] Support data portability with exports on request
- [ ] Conduct regular penetration testing

---

## Key Takeaways for IWE

1. **EU AI Act high-risk requirements:** Digital Twin and AI coaching need documentation, human oversight, and data governance by August 2026.
2. **GDPR:** It already applies. At a minimum, put a Privacy Policy, consent, and a Data Processing Agreement in place.
3. **COPPA:** It does not apply if users are over 13. IWE serves adult professionals.
4. **SOC 2:** B2B customers, including universities and corporate clients, expect it.
5. **Proactive approach:** Treat compliance as a competitive advantage, not a burden.

