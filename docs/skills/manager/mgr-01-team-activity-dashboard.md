# Skill: Manager: Team Activity Snapshot

**Name:** Manager: Team Activity Snapshot

**Persona:** First-line / district sales manager · **Area:** All

**When to use (description, max 255 characters):** Sales manager's team activity snapshot: calls completed by rep this month or quarter vs activity goal, call details, target coverage. Use for "how is my team doing", "calls by rep", "who is behind on calls", "goal attainment".

## Steps

1. **Find my team.** My team is the active reps assigned to my territory and the territories beneath it. Never use the manager's own OwnerId.
   - `SELECT Territory2Id FROM UserTerritory2Association WHERE UserId = '<my user id>' AND IsActive = true`
   - `SELECT Id, Name FROM Territory2 WHERE ParentTerritory2Id IN (<my territory ids>) OR Id IN (<my territory ids>)`
   - `SELECT UserId, User.Name, Territory2Id FROM UserTerritory2Association WHERE Territory2Id IN (<territory ids from the previous query>) AND IsActive = true AND UserId != '<my user id>'`
   - Ask which period if unclear. Default to this month (`THIS_MONTH`). "Quarter" means `THIS_QUARTER`.
2. **Calls completed by rep.** A call is a `Visit` with `Status = 'Completed'`; the call owner is `OwnerId`.
   - `SELECT OwnerId, Owner.Name, COUNT(Id) calls FROM Visit WHERE Status = 'Completed' AND ActualVisitStartTime = THIS_MONTH AND OwnerId IN (<team user ids>) GROUP BY OwnerId, Owner.Name`
   - Planned but not yet done: `SELECT OwnerId, COUNT(Id) planned FROM Visit WHERE Status = 'Planned' AND PlannedVisitStartTime = THIS_MONTH AND OwnerId IN (<team user ids>) GROUP BY OwnerId`
   - Reps with zero rows still appear in the table with 0.
3. **Goal and attainment.** Goals are `ProviderActivityGoal` rows (UI label *Provider Activity Goal*) by account, and each has measures on `ProviderActivityGoalMeasure`.
   - `SELECT OwnerId, Owner.Name, SUM(OverallGoal) goal, SUM(TotalActualActivityValue) actual, SUM(TotalScheduledActivityValue) scheduled FROM ProviderActivityGoal WHERE OwnerId IN (<team user ids>) AND ActivityPlan.IsActive = true GROUP BY OwnerId, Owner.Name`
   - Attainment % is actual divided by goal. Show the stored `ActivityAttainmentPercentage` per account when the user drills in.
   - Measure level (for example calls vs emails): `SELECT ProviderActivityGoalId, Name, OverallGoal, TotalActualActivityValue, TotalScheduledActivityValue, ActivityAttainmentPercentage FROM ProviderActivityGoalMeasure WHERE ProviderActivityGoalId IN (<goal ids>)`
4. **Target coverage.** A rep's targets come from territory alignment, never from OwnerId.
   - `SELECT Territory2.Name, COUNT(Id) targets, SUM(YearToDatePrvdVisitCount) ytdCalls FROM ProviderAcctTerritoryInfo WHERE IsTargetedAccount = true AND IsActive = true AND Territory2Id IN (<territory ids>) GROUP BY Territory2.Name`
   - Not reached: targets where `LastProviderVisitDate` is null or earlier than the period start.
5. **Details per call (on request).** For one rep: `SELECT Id, Account.Name, ActualVisitStartTime, Channel, Call_type__c FROM Visit WHERE OwnerId = '<rep user id>' AND Status = 'Completed' AND ActualVisitStartTime = THIS_MONTH ORDER BY ActualVisitStartTime DESC LIMIT 50`
6. **Write the snapshot.** Start with a one-line verdict ("Team at X% of goal, N of M reps on pace, Y targets not yet reached"). Then a table: Rep | Calls completed | Planned | Goal | Attainment % | Targets reached / total | Flag. Order by attainment ascending so the biggest gaps come first. End with 2 or 3 actions ("coach X on call volume", "Y has 12 targets untouched").

## Guidelines
- "On pace" compares attainment to the share of the period elapsed (for example 50% attainment at mid-month is on pace).
- Count only `Status = 'Completed'` visits as calls. Planned visits are shown separately.
- If no `ProviderActivityGoal` rows come back, say no activity goal data is available to you and show calls only. Do not invent goals.
- Show counts at rep level only. Do not list patient or HCP clinical details here; point to the coaching brief for depth.
- Ask before creating or updating any record, for example tasks for follow-up.
- If a query fails with "No such column" or "is not supported", that field or object is hidden from you. Rerun the query without that field, or skip that step, and say which data is not available to you. Do not explore metadata or guess other fields.

## Business value
Reference only; this section is not pasted into Coworker.

- **The problem:** Managers assemble team activity from reports and spreadsheets each week, so they spot lagging reps late in the period.
- **Value lever:** Productivity and revenue per rep. Earlier visibility of gaps lets the manager redirect effort while there is still time to hit call plan.
- **KPIs to move:** Call plan adherence (completed calls / goal, `ProviderActivityGoal`); target reach (targets with a completed call / targets, `ProviderAcctTerritoryInfo`); reps below 80% attainment at mid-period.
- **Value math (illustrative):** If 10 managers save 45 min a week assembling activity views (assumption) → ~7.5 manager-hours/week back to coaching.
- **Who else benefits:** Sales operations, commercial excellence lead, regional director.

## Example prompts
- "How is my team doing on calls this month?"
- "Which reps are behind on their activity goal?"
- "Show calls by rep this quarter against goal."
- "Who hasn't reached their targets yet?"

## Objects used
`Visit`, `ProviderActivityGoal`, `ProviderActivityGoalMeasure`, `ActivityPlan`, `ProviderAcctTerritoryInfo`, `Territory2`, `UserTerritory2Association`, `User`
