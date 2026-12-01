# Skill: Rep: My Activity Goal Attainment

**Name:** Rep: My Activity Goal Attainment

**Persona:** Pharma sales rep · **Area:** All

**When to use (description, max 255 characters):** Pharma sales rep checking goals: "am I on track for my calls", "my goal attainment", "how many calls do I still need". Compares calls and details with activity goals this period, shows the gap and what to do in the remaining days.

## Steps

1. **Find my current plan.** The plan is the active `ActivityPlan` for the user's territory.
   - `SELECT Id, Name, Type, Status, AssigneeDueDate, WorkingDayCount, TimePeriod.StartDate, TimePeriod.EndDate FROM ActivityPlan WHERE IsActive = true AND OwnerId = '<my user id>'`
   - If none is found as the owner, search again without the owner filter and say the plan may be assigned to the user's territory.
2. **Overall goal per HCP.**
   - `SELECT AccountId, Account.Name, OverallGoal, ProratedOverallGoal, TotalActualActivityValue, TotalScheduledActivityValue, TotalProjectedActivityValue, ActivityAttainmentPercentage FROM ProviderActivityGoal WHERE ActivityPlanId = '<plan id from step 1>' ORDER BY ActivityAttainmentPercentage`
3. **Goals by measure (calls, details, and so on).**
   - `SELECT ProviderActivityGoal.Account.Name, ProviderActivityMeasureType.MasterLabel, OverallGoal, TotalActualActivityValue, TotalScheduledActivityValue, ActivityAttainmentPercentage, ActvtyAtmtDifferenceValue FROM ProviderActivityGoalMeasure WHERE ProviderActivityGoal.ActivityPlanId = '<plan id from step 1>'`
   - Total goal, actual and scheduled by `ProviderActivityMeasureType.MasterLabel`.
4. **Work out the gap.**
   - Attainment % = actual / goal for the period. Pace % = days elapsed / total days (from `TimePeriod`).
   - Gap = goal - (actual + scheduled). Remaining working days come from `WorkingDayCount` and the dates in step 1. Required rate = gap / remaining working days.
5. **Pick where to close the gap.** List the 10 HCPs with the largest unmet goal and nothing scheduled (`TotalScheduledActivityValue = 0`).
6. **Write the readout.** One-line status: "On track", "At risk" or "Behind" with attainment % vs. pace %. Then a table by measure: Measure | Goal | Actual | Scheduled | Gap | Required per day. Then a list "Where to find the gap": HCP | Goal | Actual | Gap. Close with 2 to 3 concrete actions for the remaining days.

## Guidelines
- Define "this period" from the plan's `TimePeriod`. State the dates you used.
- Scheduled activity is a plan, not attainment. Show it separately and never add it into "actual".
- Use the capped percentages (`ActvtyAttainmentCappedPct`) only if the user asks for the official score; otherwise use the uncapped one and say so.
- If no plan or goal rows come back, say no goal data is available to you. Do not invent values.
- Do not edit goals or request goal adjustments. Direct the rep to their manager for that.
- If a query fails with "No such column" or "is not supported", that field or object is hidden from you. Rerun the query without that field, or skip that step, and say which data is not available to you. Do not explore metadata or guess other fields.

## Business value
- **The problem:** Reps learn they are behind goal at period end, when it is too late to fix it.
- **Value lever:** Productivity and reach/frequency. Mid-period visibility lets reps and managers redirect calls early.
- **KPIs to move:** Goal attainment at period end (average `ActivityAttainmentPercentage`); share of reps at risk at mid-period; HCPs with zero activity against a goal.
- **Value math (illustrative):** If 10% more reps (assumption) reach goal through earlier visibility, on a team of 40 (assumption) that is 4 more reps at goal each period.
- **Who else benefits:** First-line managers (coaching), sales operations (goal design).

## Example prompts
- "Am I on track for my goals this quarter?"
- "How many calls do I still need to make?"
- "Which HCPs am I behind on?"

## Objects used
`ActivityPlan`, `ProviderActivityGoal`, `ProviderActivityGoalMeasure`, `ProviderActivityMeasureType`, `TimePeriod`
