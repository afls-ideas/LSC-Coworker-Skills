# Skill: Sales Ops: Activity Goal Setup Review

**Name:** Sales Ops: Activity Goal Setup Review

**Persona:** Sales Operations Analyst · **Area:** All

**When to use (description, max 255 characters):** Sales ops analyst reviewing activity goal setup: goals and measures configured per account, territory and product; missing goals, zero goals, weights. Use for "goal setup review", "missing goals", "goal measures check".

## Steps

1. **Understand the model.** `ProviderActivityGoal` (UI: Provider Activity Goal) is one row per account goal under an `ActivityPlan`. `ProviderActivityGoalMeasure` (UI: Provider Activity Goal Measure) is one row per measure (such as calls) with `OverallGoal`. `PrvdActvtyGoalMeasureProdt` links a measure to products with `ProductWeightage`.
2. **Goals present and sized.**
   - `SELECT ActivityPlanId, ActivityPlanType, COUNT(Id) goals, SUM(OverallGoal) total FROM ProviderActivityGoal GROUP BY ActivityPlanId, ActivityPlanType`
   - `SELECT Id, Name, Account.Name, OverallGoal, ActivityAttainmentPercentage, ActivityPlanType FROM ProviderActivityGoal WHERE OverallGoal = 0 OR OverallGoal = NULL LIMIT 50`
   - Zero or blank goals are setup gaps.
3. **Measures per goal.**
   - `SELECT ProviderActivityGoalId, COUNT(Id) measures FROM ProviderActivityGoalMeasure GROUP BY ProviderActivityGoalId`
   - `SELECT ProviderActivityMeasureType.MasterLabel, COUNT(Id) n, SUM(OverallGoal) total FROM ProviderActivityGoalMeasure GROUP BY ProviderActivityMeasureType.MasterLabel`
   - Goals with no measure row are "goal without measures". List up to 10.
4. **Product weighting.**
   - `SELECT ProviderActvtyGoalMeasureId, Product.Name, ProductWeightage FROM PrvdActvtyGoalMeasureProdt LIMIT 50`
   - Flag measures where weights are blank, or where `IsProductWeightagePopulated = false` on the measure: `SELECT Id, Name, IsProductWeightagePopulated, Type FROM ProviderActivityGoalMeasure WHERE IsProductWeightagePopulated = false LIMIT 50`
5. **Targets without goals.**
   - `SELECT AccountId, Account.Name, Territory2.Name FROM ProviderAcctTerritoryInfo WHERE IsTargetedAccount = true AND AccountId NOT IN (SELECT AccountId FROM ProviderActivityGoal) LIMIT 50`
6. **Write the review.** One-line verdict ("X of Y targeted accounts have a goal; Z measures lack product weights"). Then a table: Check | Records affected | Example | Fix owner. Close with a go/no-go for the goal-setting cycle.

## Guidelines
- This is a configuration review, not attainment performance; do not rank reps.
- If no rows come back (some org tiers have few product-weight rows), say no data of that kind is available to you. Do not invent values.
- Read-only. Ask before creating or updating any goal.
- Goals are an input to compensation but are not a payout; do not state or imply payouts.
- If a query fails with "No such column" or "is not supported", that field or object is hidden from you. Rerun the query without that field, or skip that step, and say which data is not available to you. Do not explore metadata or guess other fields.

## Business value
- **The problem:** Goals are set late or incompletely, and gaps are found only when attainment reports look wrong.
- **Value lever:** Productivity and IC fairness: complete goals before the cycle starts.
- **KPIs to move:** Targets with a goal %; goals with zero value; measures lacking product weights.
- **Value math (illustrative):** If 5% of 3,000 targets (assumption) have no goal, 150 accounts go unmeasured; finding them in minutes saves a manual reconciliation of about a day (assumption).
- **Who else benefits:** IC analyst, territory planner, managers.

## Example prompts
- "Review our activity goal setup."
- "Which targets have no goal or a zero goal?"
- "Are all goal measures weighted by product?"

## Objects used
`ProviderActivityGoal`, `ProviderActivityGoalMeasure`, `PrvdActvtyGoalMeasureProdt`, `ProviderActivityMeasureType`, `ProviderAcctTerritoryInfo`
