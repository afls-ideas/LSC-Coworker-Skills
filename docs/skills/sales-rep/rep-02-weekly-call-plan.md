# Skill: Rep: Weekly Call Plan

**Name:** Rep: Weekly Call Plan

**Persona:** Pharma sales rep · **Area:** All

**When to use (description, max 255 characters):** Pharma sales rep planning the week: "who should I see this week", "build my call plan", "my overdue targets". Ranks my targeted HCPs by overdue visits vs. goal and advocacy, with next objective, grouped by city.

## Steps

1. **Get my territories and targets.** "My targets" means territory alignment through `ProviderAcctTerritoryInfo`, never `OwnerId`.
   - `SELECT Territory2Id FROM UserTerritory2Association WHERE UserId = '<my user id>' AND IsActive = true`
   - `SELECT AccountId, Account.Name, Account.BillingCity, LastProviderVisitDate, NextProviderVisitDate, NextProviderVisitObjective, YearToDatePrvdVisitCount, Advocacy_Score__c FROM ProviderAcctTerritoryInfo WHERE Territory2Id IN (<territory ids from step 1>) AND IsTargetedAccount = true AND IsActive = true AND Account.IsPersonAccount = true`
   - If the user has no territory rows or no target rows, say no territory alignment data is available to you. Do not invent values.
2. **Get the visit-frequency goal per HCP.** Goals are per account on the current activity plan.
   - `SELECT AccountId, OverallGoal, TotalActualActivityValue, TotalScheduledActivityValue, ActivityAttainmentPercentage FROM ProviderActivityGoal WHERE AccountId IN (<account ids from step 1>) AND ActivityPlan.IsActive = true`
3. **Confirm the last real visit.** `LastProviderVisitDate` is a rollup that can lag. Verify for the top candidates:
   - `SELECT AccountId, MAX(ActualVisitStartTime) lastVisit FROM Visit WHERE AccountId IN (<top account ids>) AND Status = 'Completed' AND ActualVisitStartTime <= TODAY GROUP BY AccountId`
4. **Check what is already booked this week.**
   - `SELECT AccountId, PlannedVisitStartTime FROM Visit WHERE AccountId IN (<account ids from step 1>) AND Status = 'Planned' AND PlannedVisitStartTime >= TODAY AND PlannedVisitStartTime <= NEXT_WEEK`
5. **Score and rank.**
   - Overdue: days since last completed visit, or never visited.
   - Goal gap: `OverallGoal` minus (`TotalActualActivityValue` + `TotalScheduledActivityValue`). Bigger gap ranks higher.
   - Advocacy: higher `Advocacy_Score__c` breaks ties. Skip HCPs already booked this week.
   - Take the top 10 to 15 and group by `BillingCity` so the rep can cluster the route.
6. **Write the call plan.** One line verdict ("12 targets overdue, 7 recommended this week"), then a table sorted by city, then rank: Rank | HCP | City | Days since last visit | Goal gap | Next objective (from `NextProviderVisitObjective`). Close with a list of HCPs left out and why.

## Guidelines
- Ask the user for their own user id if it is unknown; never assume the signed-in user owns the HCPs.
- A visit counts only if `Status = 'Completed'`. Planned visits are "booked", not "done".
- If no goal rows exist for an HCP, show the goal as unavailable and rank on overdue days only.
- This skill proposes a plan only. Ask before creating any Visit or Task.
- Never suggest a message here; messages come from approved key messages in the pre-call brief.
- If a query fails with "No such column" or "is not supported", that field or object is hidden from you. Rerun the query without that field, or skip that step, and say which data is not available to you. Do not explore metadata or guess other fields.

## Business value
- **The problem:** Reps plan weeks from memory or a long list, so high-value HCPs go overdue while easy-to-reach ones are over-called.
- **Value lever:** Call-plan adherence and reach/frequency. Ranking by gap and advocacy puts calls where they matter.
- **KPIs to move:** Call-plan adherence (completed `Visit` against `ProviderActivityGoal.OverallGoal`); reach (targets seen in period over targets); days-since-last-visit for top targets.
- **Value math (illustrative):** 10 reps x 30 minutes of weekly planning saved (assumption) = 5 hours/week; if reach on top-tier targets rises 5 points (assumption), that is about 5 more top HCPs seen per 100 targets.
- **Who else benefits:** First-line managers (adherence coaching), sales operations (goal calibration).

## Example prompts
- "Build my call plan for this week."
- "Which of my targets are overdue?"
- "Who should I visit in Boston this week?"

## Objects used
`ProviderAcctTerritoryInfo`, `UserTerritory2Association`, `ProviderActivityGoal`, `ActivityPlan`, `Visit`, `Account`
