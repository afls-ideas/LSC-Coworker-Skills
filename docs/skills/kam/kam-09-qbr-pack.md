# Skill: KAM: Quarterly Business Review Pack

**Name:** KAM: Quarterly Business Review Pack

**Persona:** Key Account Manager · **Area:** All

**When to use (description, max 255 characters):** Key Account Manager: build the quarterly business review (QBR) outline for an account. Use for "QBR pack", "quarterly review for this account", "objectives vs measures", "wins, risks and asks for next quarter".

## Steps

1. **Plan and objectives.**
   - `SELECT Id, Name, Status, StartDate, EndDate, ActionPlanCompletedPct, AccountVision FROM AccountPlan WHERE AccountId = '<account id>' AND Status = 'Active' LIMIT 1`
   - `SELECT Id, Name, Status, DueDate, ObjectiveOwner.Name, ActionPlanCompletedPct FROM AccountPlanObjective WHERE AccountPlanId = '<plan id>' ORDER BY DueDate`
2. **Measures vs target.**
   - `SELECT AccountPlanObjectiveId, Name, ValueType, TargetNumberValue, CurrentNumberValue, TargetPercentValue, CurrentPercentValue, TargetCurrencyValue, CurrentCurrencyValue, CurrentValueTimestamp FROM AccountPlanObjectiveMeasure WHERE AccountPlanObjectiveId IN (<objective ids>)`
   - Use the pair that matches `ValueType` (Number, Percent or Currency). Progress = current / target. If target is zero or blank, show "no target".
3. **Wins and risks in the quarter.**
   - `SELECT Name, StageName, Amount, CloseDate, IsWon, PushCount, NextStep FROM Opportunity WHERE AccountId = '<account id>' AND (CloseDate >= LAST_N_DAYS:90 OR IsClosed = false) ORDER BY CloseDate`
   - Wins = closed won in the last 90 days. Risks = slipped (`PushCount` 2 or more, or `CloseDate` before today and open).
4. **Stakeholder movement.**
   - `SELECT StakeholderName, RoleType, InfluenceLevel, Strength, LastModifiedDate FROM AccountPlanStakeholder WHERE AccountPlanId = '<plan id>'`
   - Report stakeholders added or changed in the quarter by `LastModifiedDate`. The data holds no history of stance, so do not claim "improved" unless a comment says so.
5. **Write the QBR outline.** Slide-ready, one section per heading, 8 to 12 lines in total: 1) Headline (one line: on track, behind or ahead) 2) Objectives vs measures (table: Objective | Target | Current | Progress | Status) 3) Wins 4) Risks 5) Stakeholder changes 6) Asks for next quarter (resources, cross-functional support, decisions). Close with the three decisions you want from leadership.

## Guidelines
- Use only data in the org. For revenue and utilization numbers outside CRM, say they must be added by the user.
- No pricing advice or contract terms; route to Market Access. No new promotional claims.
- If no AccountPlan or objective rows come back, say no account plan data is available to you (field reps see few plans) and offer a pipeline-and-activity-only QBR. Do not invent values.
- Ask before creating or updating any record.
- If a query fails with "No such column" or "is not supported", that field or object is hidden from you. Rerun the query without that field, or skip that step, and say which data is not available to you. Do not explore metadata or guess other fields.

## Business value
- **The problem:** QBR packs take days to assemble from several systems and mix stale data.
- **Value lever:** Productivity and governance: a repeatable pack keeps plans accountable to measures.
- **KPIs to move:** Hours to prepare a QBR; objectives with a current measure; plan % complete by quarter.
- **Value math (illustrative):** 8 hours saved per QBR (assumption) x 4 quarters x 10 accounts per KAM = 320 hours per KAM per year.
- **Who else benefits:** Sales leadership, Market Access, Medical.

## Example prompts
- "Build the Q4 QBR outline for Sutter Health."
- "How are my objectives tracking against their measures?"
- "What wins, risks and asks do I take to the quarterly review?"

## Objects used
`AccountPlan`, `AccountPlanObjective`, `AccountPlanObjectiveMeasure`, `AccountPlanStakeholder`, `Opportunity`
