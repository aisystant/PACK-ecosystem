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
| **Purpose** | Attract new users | Reward active users |
| **Economic category** | CAC (Customer Acquisition Cost) | Retention cost / reward cost |
| **Budget line** | Marketing | Operations / Product |
| **Source** | X% of revenue (marketing pool) | Y% of revenue (separate pool) |
| **Effect on the reward point exchange rate** | None | Direct (a larger budget improves the rate) |

## Antipattern

Including referral rewards in `loyalty_budget`:

- As the referral program grows, it leaves less money to reward loyal users.
- When a referral campaign succeeds, existing users get a worse exchange rate or lower limits.
- Systemic conflict: success in acquisition undermines retention.

## Rule

```
loyalty_budget = X% of revenue  # rewards for activity by existing users
referral_budget = Y% of revenue  # CAC line item in the marketing budget
# Calculate both budgets from revenue, but fund them from separate pools.
```

## Applicability

Any digital platform that runs both a loyalty program and a referral program.

## Related entries

- See also: DP.ECON.001 — Points Engine (implements `loyalty_budget`)
- See also: ECO.D.005 — Platform vs Product vs Ecosystem

