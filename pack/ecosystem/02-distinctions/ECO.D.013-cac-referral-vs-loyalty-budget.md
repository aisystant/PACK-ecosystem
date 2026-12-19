---
created: 2026-05-27
epistemic_stage: formalized
id: ECO.D.013
name: Referral CAC budget ≠ loyalty budget for existing users
trust: established
type: distinction
---

# ECO.D.013: Referral CAC budget ≠ loyalty budget for existing users

## Distinction

| Parameter | Referral budget | Loyalty budget |
|----------|--------------------|----------------|
| **Purpose** | Acquire new users | Reward active users |
| **Economic category** | CAC (Customer Acquisition Cost) | Retention cost / reward cost |
| **Budget line** | Marketing | Operations / product |
| **Source** | X% of revenue (marketing pool) | Y% of revenue (separate pool) |
| **Effect on bonus exchange rate** | None | Direct (a larger budget improves the rate) |

## Antipattern

Including referral rewards in `loyalty_budget`:

- As the referral program grows, it leaves less money to reward loyal users.
- When the referral campaign succeeds, existing users get a worse exchange rate or lower limits.
- Systemic conflict: success in acquisition comes at the expense of retention.

## Rule

```
loyalty_budget = X% of revenue  # rewards for activity by existing users
referral_budget = Y% of revenue  # CAC line item in the marketing budget
# Both use revenue as the calculation base, but draw from separate pools
```

## Applicability

Any digital platform that runs both a loyalty program and a referral program.

## Related

- See also: DP.ECON.001 — Points Engine (implements `loyalty_budget`)
- See also: ECO.D.005 — Platform vs Product vs Ecosystem

