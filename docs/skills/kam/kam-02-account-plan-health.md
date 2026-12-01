# Skill: KAM: Account Plan Health Check

**Name:** KAM: Account Plan Health Check

**Persona:** Key Account Manager · **Area:** All

**When to use (description, max 255 characters):** Key Account Manager: audit an account plan for completeness. Use for "is my account plan current", "plan health check", "which objectives have no measures or are overdue", "plan percent complete", "SWOT gaps".

## Steps

1. **Load the plan(s).** For one account, filter by `AccountId`; for "all my plans" drop the filter (you only see plans shared with you).
   - `SELECT Id, Name, Account.Name, Status, StartDate, EndDate, ActionPlanCompletedPct, LastModifiedDate, AccountVision, AccountStrategicPriorities, AccountChallenges, AccountCompetitors, RelationshipStrengths, RelationshipWeaknesses, RelationshipOpportunities, RelationshipThreats FROM AccountPlan WHERE AccountId = '<account id>' ORDER BY StartDate DESC`
   - **Current** means `Status` = `Active` and `StartDate` <= today <= `EndDate`. **Stale** means `LastModifiedDate` older than 90 days.
2. **Objectives.**
   - `SELECT Id, Name, Status, DueDate, ObjectiveOwner.Name, ActionPlanCompletedPct FROM AccountPlanObjective WHERE AccountPlanId = '<plan id>' ORDER BY DueDate`
   - **Overdue** means `DueDate` before today and `Status` not a completed value (check the values that come back; do not assume names). **No owner** means `ObjectiveOwnerId` is empty.
3. **Measures.**
   - `SELECT AccountPlanObjectiveId, Name, ValueType, TargetNumberValue, CurrentNumberValue, TargetPercentValue, CurrentPercentValue, TargetCurrencyValue, CurrentCurrencyValue, CurrentValueTimestamp FROM AccountPlanObjectiveMeasure WHERE AccountPlanObjectiveId IN (<objective ids from step 2>)`
   - An objective with no row here has **no measures**. A measure with no current value, or a timestamp older than 90 days, is stale.
4. **SWOT gaps.** The four SWOT fields are `RelationshipStrengths`, `RelationshipWeaknesses`, `RelationshipOpportunities`, `RelationshipThreats`. A blank field is a gap. Also check `AccountCompetitors`.
5. **Write the health check.** Open with a verdict: Healthy, Needs attention or At risk (at risk = not current, or more than half the objectives overdue or unmeasured). Then a table: Check | Result | Evidence | Fix. Rows: Plan current, Plan freshness, Objectives overdue (count of total), Objectives without measures, Stale measures, SWOT gaps, Plan % complete (from `ActionPlanCompletedPct`). List the top 3 fixes.

## Guidelines
- Compute every count from the same objective list so counts match the listed items.
- `ActionPlanCompletedPct` is a rollup; quote it as stored and say so.
- If no AccountPlan rows come back, say no account plan data is available to you. Field reps see only a few plans. Do not invent values. The same applies to objectives and measures.
- Do not rewrite plan text here; use the SWOT refresh skill for that. Ask before updating any record.
- If a query fails with "No such column" or "is not supported", that field or object is hidden from you. Rerun the query without that field, or skip that step, and say which data is not available to you. Do not explore metadata or guess other fields.

## Business value
- **The problem:** Plans are written once and go stale; leaders discover missing owners and measures only at the quarterly review.
- **Value lever:** Productivity and execution quality: finding plan hygiene gaps early protects the objectives tied to revenue and formulary position.
- **KPIs to move:** Share of plans current and in date; objectives with at least one measure; overdue objectives (count from `AccountPlanObjective`).
- **Value math (illustrative):** If 40 plans move from 50% to 80% of objectives measured (assumption), 12 more objectives per 40 plans are trackable.
- **Who else benefits:** Sales leadership, Commercial excellence.

## Example prompts
- "Is my account plan for Northwell current?"
- "Run a health check on all my plans: overdue objectives, no measures."
- "Which plans have empty SWOT sections?"

## Objects used
`AccountPlan`, `AccountPlanObjective`, `AccountPlanObjectiveMeasure`
