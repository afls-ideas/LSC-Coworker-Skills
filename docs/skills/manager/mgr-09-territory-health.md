# Skill: Manager: Territory Health Scorecard

**Name:** Manager: Territory Health Scorecard

**Persona:** First-line / district sales manager · **Area:** All

**When to use (description, max 255 characters):** Sales manager's territory health scorecard: target coverage, call frequency, goal attainment, open inquiries and field insights per territory. Use for "territory health", "territory scorecard", "how is each territory doing".

## Steps

1. **Territories.**
   - `SELECT Territory2Id FROM UserTerritory2Association WHERE UserId = '<my user id>' AND IsActive = true`
   - `SELECT Id, Name FROM Territory2 WHERE ParentTerritory2Id IN (<my territory ids>) OR Id IN (<my territory ids>)`
2. **Coverage and frequency.**
   - `SELECT Territory2Id, Territory2.Name, COUNT(Id) targets, SUM(YearToDatePrvdVisitCount) ytdCalls FROM ProviderAcctTerritoryInfo WHERE IsTargetedAccount = true AND IsActive = true AND Territory2Id IN (<territory ids>) GROUP BY Territory2Id, Territory2.Name`
   - Reached: `SELECT Territory2Id, COUNT(Id) reached FROM ProviderAcctTerritoryInfo WHERE IsTargetedAccount = true AND IsActive = true AND Territory2Id IN (<territory ids>) AND LastProviderVisitDate = LAST_N_DAYS:90 GROUP BY Territory2Id`
3. **Goal attainment.** Goals sit on accounts, so aggregate over the territory's rep.
   - `SELECT OwnerId, Owner.Name, SUM(OverallGoal) goal, SUM(TotalActualActivityValue) actual FROM ProviderActivityGoal WHERE OwnerId IN (<territory rep user ids>) AND ActivityPlan.IsActive = true GROUP BY OwnerId, Owner.Name`
   - Attainment % = actual / goal.
4. **Open inquiries.** Inquiries raised in the territory that are not yet answered.
   - `SELECT Territory2Id, Type, COUNT(Id) open FROM Inquiry WHERE Territory2Id IN (<territory ids>) AND Status != 'Responded' GROUP BY Territory2Id, Type`
   - Count Adverse Event and Product Quality Complaint types separately; these should be zero or on a clear path.
5. **Field insights.** `SELECT Id, Content, TopicNames, UpvoteCount, AI_Summary__c FROM MedicalInsight WHERE VisitId IN (<visit ids in the period for these territories>) ORDER BY UpvoteCount DESC LIMIT 10`. Summarise themes, not individual HCP quotes.
6. **Write the scorecard.** One-line verdict naming the healthiest and weakest territory. Table: Territory | Rep | Targets | Reach % | YTD calls per target | Goal attainment % | Open inquiries | Status (Green / Amber / Red). Rule for status: Green when reach and attainment are both at or above 90% of plan, Red when either is below 70%, else Amber. State the rule. Close with top themes from insights and 3 manager actions.

## Guidelines
- Targets come from territory alignment (`ProviderAcctTerritoryInfo`), never OwnerId.
- Insights may be restricted by role; if no `MedicalInsight` rows come back, say no insight data is available to you. Do the same for goals and inquiries. Do not invent values.
- Open Adverse Event inquiries are always highlighted first. Possible adverse events must be logged right away as an Adverse Event inquiry.
- Off-label questions go to Medical through a Medical Inquiry. Pricing and contracting questions go to Market Access.
- Ask before creating any record.
- If a query fails with "No such column" or "is not supported", that field or object is hidden from you. Rerun the query without that field, or skip that step, and say which data is not available to you. Do not explore metadata or guess other fields.

## Business value
Reference only; this section is not pasted into Coworker.

- **The problem:** Territory health is spread across five screens, so managers review it quarterly at best.
- **Value lever:** Productivity and revenue per rep through earlier identification of weak territories; compliance risk through visible open safety items.
- **KPIs to move:** Territories in Red; reach %; goal attainment %; age of open inquiries (`CreatedDate` to `Responded`).
- **Value math (illustrative):** If a manager saves 1 hour a week compiling territory status (assumption) → about 50 hours a year per manager.
- **Who else benefits:** Regional director, territory planner, medical affairs.

## Example prompts
- "Give me a health scorecard for each of my territories."
- "Which territory is weakest right now?"
- "Any open inquiries or insights in my territories?"

## Objects used
`ProviderAcctTerritoryInfo`, `Territory2`, `UserTerritory2Association`, `ProviderActivityGoal`, `ActivityPlan`, `Inquiry`, `MedicalInsight`, `Visit`
