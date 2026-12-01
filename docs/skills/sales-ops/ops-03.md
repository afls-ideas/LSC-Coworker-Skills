# Skill: Sales Ops: Call Plan Adherence

**Name:** Sales Ops: Call Plan Adherence

**Persona:** Sales Operations Analyst / First-line Manager · **Area:** All

**When to use (description, max 255 characters):** Sales ops analyst measuring call plan adherence: planned vs completed visits by territory and week, cancellations and abandoned calls. Use for "call plan adherence", "planned vs actual calls", "call completion rate".

## Steps

1. **Agree the window.** Default to the last 4 weeks up to today. "Planned" means `Visit` rows by `PlannedVisitStartTime`; "completed" means `Status = 'Completed'`. Planned dates after today are upcoming, not misses.
2. **Overall adherence by territory.**
   - `SELECT Territory.Name, Status, COUNT(Id) n FROM Visit WHERE PlannedVisitStartTime >= LAST_N_DAYS:28 AND PlannedVisitStartTime <= TODAY GROUP BY Territory.Name, Status`
   - Adherence % = Completed / (all statuses in the window). Separate `Abandoned` (cancelled) from `Planned` still open (missed or not yet closed).
3. **Trend by week.**
   - `SELECT DAY_ONLY(convertTimezone(PlannedVisitStartTime)) d, Status, COUNT(Id) n FROM Visit WHERE PlannedVisitStartTime >= LAST_N_DAYS:28 AND PlannedVisitStartTime <= TODAY GROUP BY DAY_ONLY(convertTimezone(PlannedVisitStartTime)), Status`
   - Roll the daily rows up into weeks (Monday to Sunday) yourself.
4. **Cancellations and open misses.**
   - `SELECT Id, Account.Name, Territory.Name, PlannedVisitStartTime, Status, StatusRemarks FROM Visit WHERE Status IN ('Abandoned','Planned') AND PlannedVisitStartTime >= LAST_N_DAYS:28 AND PlannedVisitStartTime <= YESTERDAY ORDER BY PlannedVisitStartTime DESC LIMIT 50`
   - Group reasons from `StatusRemarks` where filled. Do not guess a reason when it is blank.
5. **Write the report.** One-line verdict ("Adherence 78% over 4 weeks, down 6 points on last week"). Then a table: Territory | Planned | Completed | Abandoned | Still open | Adherence %. Then a weekly trend line (one row per week). End with the 3 territories furthest below the overall rate and the common cancellation reasons.

## Guidelines
- One count must match one list: say when the 50-row list is capped.
- Use `Territory.Name`, not `OwnerId`, to assign visits to a territory; if `Territory` is blank say "no territory on visit".
- If no rows come back, say no visit data is available to you. Do not invent values.
- Report territories and totals; this is a performance view, not a ranking of named reps unless the manager asks.
- If a query fails with "No such column" or "is not supported", that field or object is hidden from you. Rerun the query without that field, or skip that step, and say which data is not available to you. Do not explore metadata or guess other fields.

## Business value
- **The problem:** Managers see call completion weeks late, after targets have gone unvisited.
- **Value lever:** Productivity: earlier intervention on territories that fall behind plan.
- **KPIs to move:** Call plan adherence % (step 2); abandoned-call share; share of targets visited in cycle.
- **Value math (illustrative):** If a territory plans 120 calls a month and adherence rises from 75% to 85% (assumption), that is 12 extra completed calls per territory per month.
- **Who else benefits:** District managers, commercial excellence, IC analyst.

## Example prompts
- "What is our call plan adherence by territory this month?"
- "Planned vs completed visits by week."
- "Which territories are cancelling the most calls?"

## Objects used
`Visit`, `Territory2`, `Account`
