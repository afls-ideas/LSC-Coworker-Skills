# Skill: Manager: Team Pipeline Review

**Name:** Manager: Team Pipeline Review

**Persona:** First-line / district sales manager · **Area:** All

**When to use (description, max 255 characters):** Sales manager reviewing team opportunity pipeline: open opportunities by rep and stage, amounts, forecast category, slipped or overdue close dates. Use for "team pipeline", "deals slipping", "pipeline by rep".

## Steps

1. **Scope.** Team = reps in my territories (see the territory lookup in the team activity snapshot skill). Opportunities may be owned by the rep (`OwnerId`) or sit in my territory (`Territory2Id`). Ask which if the answer differs.
2. **Open pipeline by rep and stage.**
   - `SELECT OwnerId, Owner.Name, StageName, COUNT(Id) deals, SUM(Amount) amount FROM Opportunity WHERE IsClosed = false AND OwnerId IN (<team user ids>) GROUP BY OwnerId, Owner.Name, StageName`
3. **Forecast by close period.** `SELECT ForecastCategoryName, COUNT(Id) deals, SUM(Amount) amount FROM Opportunity WHERE IsClosed = false AND CloseDate = THIS_QUARTER AND OwnerId IN (<team user ids>) GROUP BY ForecastCategoryName`
4. **Slipped and stalled deals.**
   - Past due: `SELECT Id, Name, Account.Name, Owner.Name, StageName, Amount, CloseDate, PushCount, LastStageChangeInDays, NextStep FROM Opportunity WHERE IsClosed = false AND CloseDate < TODAY AND OwnerId IN (<team user ids>) ORDER BY CloseDate ASC LIMIT 50`
   - Pushed more than once: add `PushCount > 1`. Stalled: `LastStageChangeInDays > 30`.
   - Without next step: `NextStep = null`.
5. **Closed this period.** `SELECT IsWon, COUNT(Id) deals, SUM(Amount) amount FROM Opportunity WHERE IsClosed = true AND CloseDate = THIS_QUARTER AND OwnerId IN (<team user ids>) GROUP BY IsWon`
6. **Write the review.** One-line verdict ("Open pipeline $X across N deals; M deals ($Y) are past their close date"). Table by rep: Rep | Open deals | Open amount | Commit / Best Case | Past due | Stalled. Then a "Deals to inspect" list: Opportunity | Account | Stage | Amount | Close date | Pushes | Next step | Suggested question for the rep.

## Guidelines
- Slipped means `IsClosed = false` and `CloseDate` before today, or `PushCount` above 1. State which rule you used.
- Opportunity amounts are in the org currency; state it.
- Pricing, discount and contracting questions go to Market Access. Do not propose terms.
- If no opportunity rows come back, say no pipeline data is available to you. Do not invent values.
- Ask before updating any opportunity (for example resetting a close date).
- If a query fails with "No such column" or "is not supported", that field or object is hidden from you. Rerun the query without that field, or skip that step, and say which data is not available to you. Do not explore metadata or guess other fields.

## Business value
Reference only; this section is not pasted into Coworker.

- **The problem:** Pipeline reviews depend on rep self-reporting; slipped deals are discovered at quarter end.
- **Value lever:** Revenue predictability and productivity through earlier intervention on at-risk deals.
- **KPIs to move:** Past-due open deals (count and amount); pushes per deal (`PushCount`); forecast accuracy (Commit vs closed won).
- **Value math (illustrative):** If reviewing slipped deals recovers 1 of 10 at-risk deals per quarter (assumption) at an average amount you supply, the recovered amount is that deal value times one.
- **Who else benefits:** Regional director, finance, account managers.

## Example prompts
- "Show my team's pipeline by rep and stage."
- "Which deals have slipped past their close date?"
- "What is in commit for this quarter?"

## Objects used
`Opportunity`, `Account`, `User`
