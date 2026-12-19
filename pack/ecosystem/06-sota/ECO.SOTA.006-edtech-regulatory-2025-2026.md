---
created: 2026-03-24
id: ECO.SOTA.006
related:
- ECO.M.014
- ECO.D.006
s2r_families:
- F3
source: 6B Education GDPR/COPPA/FERPA, AI Governance Group Compliance, BigID COPPA
  Updates, NEA Federal AI Regulations, Global Privacy Assembly DEWG 2025
status: active
title: EdTech Regulatory Landscape (2025-2026)
type: sota
---

# ECO.SOTA.006: EdTech Regulatory Landscape (2025-2026)

## Context

EdTech regulations are getting stricter in three areas: children's data (COPPA 2.0), AI governance (EU AI Act), and personal data (GDPR and state laws). Schools use an average of 1,449 EdTech tools. Each tool must comply with the applicable rules.

---

## Key Regulations

### COPPA 2.0 (US, 2025-2026)

| Aspect | Before | After (June 2025) |
|--------|--------|-------------------|
| Consent model | Opt-out | **Opt-in** (explicit parental consent) |
| Data in scope | PII | Adds **geolocation and biometric data** |
| Penalties | Vary | Up to **$51,744 per child** |
| Third-party sharing | Permitted | Requires explicit parental permission |
| Full compliance deadline | — | **22 April 2026** |

**Impact on IWE:** If we serve children under 13, we must comply fully with COPPA. If we serve users over 13, COPPA does not apply, but state laws may.

### EU AI Act (Phased Rollout, 2025-2026)

| Date | What takes effect |
|------|-------------------|
| February 2025 | Bans on certain AI practices (social scoring and real-time biometric identification) |
| August 2025 | Obligations for general-purpose AI |
| **August 2026** | **Full requirements for high-risk AI** |
| Penalties | Up to **€35 million or 7% of global turnover** |

**Classification:** The Act classifies AI in education as **high-risk** (Annex III). Requirements cover risk management, data governance, transparency, human oversight, accuracy, and robustness.

**Impact on IWE:** Digital Twin and AI coaching fall into the high-risk category and require documentation, human oversight, and data governance.

### GDPR (EU, in Force)

| Requirement | How it applies to EdTech |
|-------------|--------------------------|
| Lawful basis | Consent or legitimate interest |
| Data minimization | Collect only the data you need |
| Right to erasure | Delete data on request |
| Data portability | Export user data |
| DPO | Appoint a data protection officer for large-scale processing |

### FERPA (US, Educational Institutions)

FERPA applies to institutions that receive federal funding. An EdTech vendor acts as a "school official" with a legitimate educational interest. This arrangement does not require consent, but it does require a data agreement.

---

## State-Level Regulations (US)

- **121+ laws** protect student data beyond FERPA.
- Cybersecurity and privacy legislation has grown **620% since 2020**.
- Trend: States add their own requirements, such as California's CCPA/CPRA and the Colorado Privacy Act. Connecticut and Virginia also have their own requirements.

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

### Minimum Requirements (Seed Stage)

- [ ] Publish a Privacy Policy and keep it up to date.
- [ ] Implement cookie consent (GDPR: opt-in for EU users).
- [ ] Put a Data Processing Agreement in place for B2B customers.
- [ ] Encrypt data at rest and in transit.
- [ ] Prepare at least a basic incident response plan.

### When Scaling

- [ ] Complete a SOC 2 Type II audit.
- [ ] Appoint a data protection officer under GDPR if you serve EU users.
- [ ] Comply with COPPA if you serve children under 13.
- [ ] Prepare EU AI Act documentation if the AI is high-risk.
- [ ] Support data portability by exporting user data on request.
- [ ] Conduct regular penetration testing.

---

## Key Takeaways for IWE

1. **EU AI Act high-risk requirements:** Digital Twin and AI coaching need documentation, human oversight, and data governance by August 2026.
2. **GDPR:** GDPR already applies. At a minimum, have a Privacy Policy, obtain consent, and put a Data Processing Agreement in place.
3. **COPPA:** COPPA does not apply if the audience is over 13. IWE serves adult professionals.
4. **SOC 2:** B2B customers, including universities and corporate clients, expect SOC 2.
5. **Proactive approach:** Treat compliance as a competitive advantage, not a burden.

