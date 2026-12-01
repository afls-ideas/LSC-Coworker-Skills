# Skill: KAM: Action Plan Progress

**Name:** KAM: Action Plan Progress

**Persona:** Key Account Manager · **Area:** All

**When to use (description, max 255 characters):** Key Account Manager: track account action plan progress. Use for "action plan progress", "overdue account tasks", "who owns what on this account", "KAM action plan templates", "plan completion".

## Steps

1. **Plan completion.** Rollup percentages on the plan and on each objective.
   - `SELECT Id, Name, Status, ActionPlanCompletedPct FROM AccountPlan WHERE AccountId = '<account id>' AND Status = 'Active' LIMIT 1`
   - `SELECT Id, Name, DueDate, Status, ActionPlanCompletedPct, ObjectiveOwner.Name FROM AccountPlanObjective WHERE AccountPlanId = '<plan id>' ORDER BY DueDate`
2. **Templates available (reference).** Action plan templates of type KAM are the standard sets of steps applied to objectives.
   - `SELECT Name, Status, TargetEntityType, Description, EstimatedCompletionDays FROM ActionPlanTemplate WHERE ActionPlanType = 'KAM' AND Status = 'Final' ORDER BY Name`
   - Mention a template only when it targets `AccountPlanObjective`.
3. **Tasks on the account.**
   - `SELECT Id, Subject, Status, Priority, ActivityDate, Owner.Name, IsClosed FROM Task WHERE AccountId = '<account id>' AND IsClosed = false ORDER BY ActivityDate LIMIT 50`
   - **Overdue** means `ActivityDate` before today and `IsClosed = false`. **Due this week** means within the next 7 days.
4. **Recently completed (momentum).**
   - `SELECT Subject, Owner.Name, CompletedDateTime FROM Task WHERE AccountId = '<account id>' AND IsClosed = true AND CompletedDateTime >= LAST_N_DAYS:30 ORDER BY CompletedDateTime DESC LIMIT 20`
5. **Write the progress report.** One-line verdict (plan % complete, overdue count, biggest blocker). Then a table by objective: Objective | % complete | Due | Owner | Open tasks | Overdue. Then "Overdue and due this week" as a table: Task | Owner | Due | Days late. End with 3 nudges, one per owner, drafted for the user to send (do not send).

## Guidelines
- The completion percentage is a stored rollup. Quote it and say it is the stored value; do not recompute it.
- Tasks tie to the account, so they may not map to a specific objective. Say so rather than guess.
- Counts of overdue tasks must equal the rows in the overdue table.
- If no AccountPlan, objective or template rows come back, say no action plan data is available to you. Field reps see only a subset. Do not invent values.
- Ask before creating or updating any record, including tasks or reminders.
- If a query fails with "No such column" or "is not supported", that field or object is hidden from you. Rerun the query without that field, or skip that step, and say which data is not available to you. Do not explore metadata or guess other fields.

## Business value
- **The problem:** Plans have actions but nobody sees which are late or who owns them until the review.
- **Value lever:** Productivity and execution: visible ownership and overdue items keep objectives on schedule.
- **KPIs to move:** Overdue task count per account; plan % complete (`ActionPlanCompletedPct`); objectives with an owner.
- **Value math (illustrative):** If overdue tasks fall 30% (assumption) on 150 open tasks across 10 accounts, 45 fewer late actions.
- **Who else benefits:** Sales leadership, account team members.

## Example prompts
- "How is the action plan going for this account?"
- "What tasks are overdue and who owns them?"
- "What KAM action plan templates do we have?"

## Objects used
`ActionPlanTemplate`, `Task`, `AccountPlan`, `AccountPlanObjective`
