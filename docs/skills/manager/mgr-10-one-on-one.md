# Skill: Manager: Weekly 1:1 Agenda

**Name:** Manager: Weekly 1:1 Agenda

**Persona:** First-line / district sales manager · **Area:** All

**When to use (description, max 255 characters):** Sales manager preparing a weekly 1:1 with a rep: last week's calls, wins, gaps vs goal, open tasks, next-week focus. Use for "prep my 1:1 with [rep]", "weekly one-on-one agenda", "rep weekly review".

## Steps

1. **Rep.** Resolve: `SELECT Id, Name FROM User WHERE LastName = '<rep last name>' AND IsActive = true`. The windows are last week (LAST_WEEK) and next week (NEXT_WEEK).
2. **Last week's activity.**
   - `SELECT Id, Account.Name, ActualVisitStartTime, Channel, Call_type__c FROM Visit WHERE OwnerId = '<rep user id>' AND Status = 'Completed' AND ActualVisitStartTime = LAST_WEEK ORDER BY ActualVisitStartTime`
   - Planned but not completed: `SELECT Id, Account.Name, PlannedVisitStartTime, Status, StatusRemarks FROM Visit WHERE OwnerId = '<rep user id>' AND PlannedVisitStartTime = LAST_WEEK AND Status IN ('Planned', 'Abandoned')`
3. **Wins and reactions.**
   - `SELECT Visit.Account.Name, MessageText, ReactionType, CapturedReaction FROM ProviderVisitDtlProductMsg WHERE Visit.OwnerId = '<rep user id>' AND Visit.ActualVisitStartTime = LAST_WEEK AND ReactionType = 'Positive'`
   - Also note the next-step objectives agreed: `SELECT ProviderVisitAccount.Name, Product.Name, NextPrvdVisitObjectives FROM ProviderVisitProdDetailing WHERE Visit.OwnerId = '<rep user id>' AND PrvdVisitPlannedStartTime = LAST_WEEK` and keep rows where `NextPrvdVisitObjectives` is not empty
4. **Gaps versus goal.**
   - `SELECT OwnerId, SUM(OverallGoal) goal, SUM(TotalActualActivityValue) actual, SUM(TotalScheduledActivityValue) scheduled FROM ProviderActivityGoal WHERE OwnerId = '<rep user id>' AND ActivityPlan.IsActive = true GROUP BY OwnerId`
   - Overdue targets (no call in 60 days): `SELECT Account.Name, LastProviderVisitDate FROM ProviderAcctTerritoryInfo WHERE IsTargetedAccount = true AND IsActive = true AND Territory2Id IN (<rep territory ids>) AND (LastProviderVisitDate < LAST_N_DAYS:60 OR LastProviderVisitDate = null) LIMIT 10`
5. **Open tasks.** `SELECT Subject, ActivityDate, Status, Priority, Account.Name FROM Task WHERE OwnerId = '<rep user id>' AND IsClosed = false ORDER BY ActivityDate ASC NULLS LAST LIMIT 20`. Overdue means `ActivityDate < TODAY`.
6. **Write the agenda.** One line of context ("12 calls last week vs 15 planned; attainment 58%"). Then five sections with time boxes for a 30-minute 1:1: (1) Wins (2 min), (2) Last week's numbers (5), (3) Gaps and blockers (10), (4) Open tasks (5), (5) Next-week commitments (8) with 3 proposed priorities taken from overdue targets and agreed objectives. Add 2 coaching questions for the manager to ask.

## Guidelines
- "Last week" is the calendar week before the current one; state the dates.
- Offer to draft tasks for the agreed commitments, but ask before creating any task or record.
- Off-label items go to Medical through a Medical Inquiry; possible adverse events are logged right away as an Adverse Event inquiry.
- Quote only approved key messages. Never write new promotional claims.
- If no calls, goals or tasks come back, say no such data is available to you. Do not invent values.
- If a query fails with "No such column" or "is not supported", that field or object is hidden from you. Rerun the query without that field, or skip that step, and say which data is not available to you. Do not explore metadata or guess other fields.

## Business value
Reference only; this section is not pasted into Coworker.

- **The problem:** 1:1s drift into status updates because the manager has no ready view of the week.
- **Value lever:** Productivity and retention through consistent, data-led coaching conversations.
- **KPIs to move:** Weekly call plan adherence; overdue tasks per rep (`Task.IsClosed = false` past `ActivityDate`); overdue targets.
- **Value math (illustrative):** If prep drops from 20 to 5 min per 1:1 (assumption) for 8 reps a week → 2 hours/week back per manager.
- **Who else benefits:** The rep, HR and training coordinator.

## Example prompts
- "Prep my 1:1 with Alex."
- "What happened with Jordan's calls last week?"
- "Give me a 1:1 agenda for my rep with open tasks and gaps."

## Objects used
`Visit`, `ProviderVisitDtlProductMsg`, `ProviderVisitProdDetailing`, `ProviderActivityGoal`, `ActivityPlan`, `ProviderAcctTerritoryInfo`, `Task`, `User`
