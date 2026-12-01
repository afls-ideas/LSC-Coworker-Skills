# Skill: KAM: Key Account Summary

**Name:** KAM: Key Account Summary

**Persona:** Key Account Manager · **Area:** All

**When to use (description, max 255 characters):** Key Account Manager: one-page summary of an IDN, health system or academic center. Use for "summarize my key account", "account snapshot for X Health", "where do we stand with this IDN": plan, objectives, stakeholders, activity, pipeline.

## Steps

1. **Find the account and its plan.** Match the account by name (the UI label for AccountPlan is *Account Plan*).
   - `SELECT Id, Name, ParentId, Type, Tier__c FROM Account WHERE Name LIKE '<account name with % wildcards>' LIMIT 5`
   - `SELECT Id, Name, Status, StartDate, EndDate, AccountVision, AccountStrategicPriorities, ActionPlanCompletedPct, LastModifiedDate FROM AccountPlan WHERE AccountId = '<account id>' ORDER BY StartDate DESC LIMIT 3`
   - If several accounts match, ask which one. A plan is "current" when `Status` = `Active` and today falls between `StartDate` and `EndDate`.
2. **Objectives and stakeholders.**
   - `SELECT Name, Status, DueDate, ObjectiveOwner.Name, ActionPlanCompletedPct FROM AccountPlanObjective WHERE AccountPlanId = '<plan id>' ORDER BY DueDate`
   - `SELECT StakeholderName, RoleType, InfluenceLevel, Strength, Comment FROM AccountPlanStakeholder WHERE AccountPlanId = '<plan id>'`
3. **Affiliated HCPs.** Physicians linked to the institution (ontology: the facility is `RelatedAccountId`).
   - `SELECT AccountName, Role, AffiliationStrengthType, IsPrimary FROM ProviderAffiliation WHERE RelatedAccountId = '<account id>' AND IsActive = true LIMIT 50`
   - Report the count and the top roles. Do not list more than 10 names.
4. **Recent activity (last 90 days, up to today).**
   - `SELECT Id, Account.Name, Status, ActualVisitStartTime, RecordType.DeveloperName FROM Visit WHERE AccountId IN (<account id and affiliated HCP ids>) AND Status = 'Completed' AND ActualVisitStartTime >= LAST_N_DAYS:90 ORDER BY ActualVisitStartTime DESC LIMIT 25`
   - Count visits and name the most recent one.
5. **Open opportunities.**
   - `SELECT Name, StageName, Amount, CloseDate, NextStep, ForecastCategoryName FROM Opportunity WHERE AccountId = '<account id>' AND IsClosed = false ORDER BY CloseDate`
   - Total the `Amount` once, from this list only.
6. **Write the one-page summary.** Start with a one-line verdict (plan current or not, biggest risk, biggest opening). Then five short sections in this order: Plan status | Objectives (table: Objective | Status | Due | Owner) | Stakeholders (table: Name | Role | Influence | Stance) | Activity (count, last visit, gap) | Pipeline (count, total, next close). End with 3 recommended next actions. Maximum one page.

## Guidelines
- `Strength` (UI: stance) holds only Advocate or Neutral in this org. Never label a stakeholder "opposed" unless a comment says so.
- Stakeholders are institutional contacts; do not output patient information. Counts of patients are aggregates only.
- If no AccountPlan rows come back, say no account plan data is available to you (field reps can see very few plans; admins see more). Do not invent values. Still give the activity and pipeline sections.
- Pricing, contract and rebate questions go to Market Access. Off-label questions go to Medical through a Medical Inquiry.
- Read only. Ask before creating or updating any record.
- If a query fails with "No such column" or "is not supported", that field or object is hidden from you. Rerun the query without that field, or skip that step, and say which data is not available to you. Do not explore metadata or guess other fields.

## Business value
- **The problem:** KAMs assemble account status from five screens before every leadership or customer meeting; the picture is stale by the time it is built.
- **Value lever:** Productivity and account coverage. One consistent summary shortens prep and exposes plan gaps earlier.
- **KPIs to move:** Prep time per account review (survey); share of key accounts with a current plan (`AccountPlan` Active and in date); stakeholder count with a recent visit.
- **Value math (illustrative):** 10 KAMs x 12 account reviews per quarter x 45 min saved (assumption) = 90 hours per quarter returned to customer time.
- **Who else benefits:** Sales leadership, Market Access, MSLs joining the account team.

## Example prompts
- "Give me a one-page summary of Mercy Health System."
- "Where do we stand with this IDN? Plan, stakeholders, pipeline."
- "Account snapshot for my top academic center before tomorrow's review."

## Objects used
`Account`, `AccountPlan`, `AccountPlanObjective`, `AccountPlanStakeholder`, `ProviderAffiliation`, `Opportunity`, `Visit`
