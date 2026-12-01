# Skill: Sales Ops: Incentive Comp Activity Inputs

**Name:** Sales Ops: Incentive Comp Activity Inputs

**Persona:** Incentive Compensation Analyst · **Area:** All

**When to use (description, max 255 characters):** IC analyst compiling activity inputs by rep for a period: completed calls, product details, goal attainment. Informational only, no payout. Use for "IC activity inputs", "calls by rep this quarter".

## Steps

1. **Fix the period.** Ask for the period (default: current quarter to date, `THIS_QUARTER`). Credit counts only completed activity: `Visit.Status = 'Completed'` by `ActualVisitStartTime`.
2. **Completed calls by rep.**
   - `SELECT UserId, User.Name, COUNT(Id) calls FROM Visit WHERE Status = 'Completed' AND ActualVisitStartTime = THIS_QUARTER GROUP BY UserId, User.Name ORDER BY COUNT(Id) DESC`
   - Visits with a blank `UserId` are "unattributed": report the count and do not assign them.
3. **Product details by rep.**
   - `SELECT OwnerId, ProductId, COUNT(Id) details FROM ProviderVisitProdDetailing WHERE ProviderVisitStatus = 'Completed' AND PrvdVisitPlannedStartTime = THIS_QUARTER AND IsOffLabel = false GROUP BY OwnerId, ProductId`
   - Look up rep names with `SELECT Id, Name FROM User WHERE Id IN (<OwnerId values from step 3>)` and product names with `SELECT Id, Name FROM Product2 WHERE Id IN (<ProductId values from step 3>)`.
   - Off-label rows (`IsOffLabel = true`) are excluded above; count them separately for review: `SELECT OwnerId, COUNT(Id) offlabel FROM ProviderVisitProdDetailing WHERE IsOffLabel = true AND PrvdVisitPlannedStartTime = THIS_QUARTER GROUP BY OwnerId`
4. **Goal attainment by rep.**
   - `SELECT Owner.Name, SUM(OverallGoal) goal, SUM(TotalActualActivityValue) actual FROM ProviderActivityGoal GROUP BY Owner.Name`
   - Attainment % = actual / goal. For capped credit use `ActualActivityCappedValue` on `ProviderActivityGoalMeasure`: `SELECT ProviderActivityGoal.Owner.Name, SUM(OverallGoal) goal, SUM(TotalActualActivityValue) actual, SUM(ActualActivityCappedValue) capped FROM ProviderActivityGoalMeasure GROUP BY ProviderActivityGoal.Owner.Name`
5. **Write the input table.** Heading "Informational activity inputs, not a payout". Table: Rep | Completed calls | Product details | Goal | Actual | Attainment % | Flags (unattributed, off-label, zero goal). Then 3 anomalies worth checking before the IC run (for example a rep with details but no calls).

## Guidelines
- Never calculate, estimate or state a payout, bonus or rank for pay. Inputs only; IC plan rules and approvals live outside this skill.
- Say the period and the date the data was read.
- If no rows come back, say no activity data is available to you. Do not invent values.
- Read-only. Ask before correcting any record.
- Rep-level performance is sensitive: share only with the requester's authorized audience.
- If a query fails with "No such column" or "is not supported", that field or object is hidden from you. Rerun the query without that field, or skip that step, and say which data is not available to you. Do not explore metadata or guess other fields.

## Business value
- **The problem:** IC analysts reconcile calls, details and goals by hand across systems, so errors surface as disputes after payout.
- **Value lever:** Productivity and payout accuracy: inputs collected and anomaly-checked before the run.
- **KPIs to move:** Disputes per cycle; hours to assemble inputs; unattributed activity count (step 2).
- **Value math (illustrative):** If assembling inputs takes 2 days per cycle (assumption) and the first pass is automated, about 1.5 days (assumption) return per quarterly cycle.
- **Who else benefits:** Sales ops lead, first-line managers, finance.

## Example prompts
- "Give me activity inputs by rep for this quarter."
- "How many completed calls and details per rep for IC?"
- "Goal attainment by rep, informational."

## Objects used
`Visit`, `ProviderVisitProdDetailing`, `ProviderActivityGoal`, `ProviderActivityGoalMeasure`
