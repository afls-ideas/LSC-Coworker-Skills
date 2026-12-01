# Skill: KAM: Key Account List Review

**Name:** KAM: Key Account List Review

**Persona:** Key Account Manager · **Area:** All

**When to use (description, max 255 characters):** Key Account Manager: review my key account lists. Use for "my key accounts", "review my account list", "which key accounts have no plan", "tiering and last activity across my accounts".

## Steps

1. **My lists.** The UI label is *Account List*.
   - `SELECT Id, Name, Type, IsRoute, LastModifiedDate FROM LifeScienceAccountList ORDER BY Name`
   - `SELECT LifeScienceAccountListId, ObjectName, Name FROM LifeScienceAccountListObject WHERE LifeScienceAccountListId = '<list id>'`
   - These objects describe the list definition (the object it filters, a saved report or filter). They do not store the member accounts. If the list is a saved filter or report, tell the user the members must be opened in the list view and ask for the account names or use the fallback below.
2. **Fallback: key accounts from plans and targets.** When list members are not readable, use accounts with a plan or an alignment.
   - `SELECT AccountId, Account.Name, Status, EndDate, ActionPlanCompletedPct FROM AccountPlan ORDER BY Account.Name LIMIT 100`
   - `SELECT AccountId, Account.Name, IsTargetedAccount, YearToDatePrvdVisitCount FROM ProviderAcctTerritoryInfo WHERE IsTargetedAccount = true AND RecordType.DeveloperName = 'Health_Care_Organization' LIMIT 100`
   - Say which method you used. "My accounts" means territory alignment, never `OwnerId`.
3. **Tier and last activity.**
   - `SELECT Id, Name, Type, Tier__c FROM Account WHERE Id IN (<account ids from step 1 or 2>)`
   - `SELECT AccountId, MAX(ActualVisitStartTime) lastVisit FROM Visit WHERE AccountId IN (<account ids>) AND Status = 'Completed' AND ActualVisitStartTime <= TODAY GROUP BY AccountId`
   - `Tier__c` may be blank; show "untiered".
4. **Plan presence.** Join step 3 accounts to the plans in step 2. Plan current means `Status` = `Active` and `EndDate` on or after today.
5. **Write the list review.** One-line verdict ("12 key accounts, 4 without a current plan, 3 quiet over 90 days"). Then a table sorted by tier then last activity: Account | Tier | Last visit | Days since | Plan (Current, Expired, None) | Action. Close with the 5 accounts to prioritise and the reason.

## Guidelines
- Counts in the verdict must match the rows in the table.
- Quiet means no completed visit in 90 days.
- If LifeScienceAccountList or LifeScienceAccountListObject returns no rows, say no account list data is available to you (rows are visible mainly to admins; a field rep typically sees none) and use the fallback. If AccountPlan is also empty, say no account plan data is available to you. Do not invent values.
- Read only. Ask before creating or updating any record, including list membership.
- If a query fails with "No such column" or "is not supported", that field or object is hidden from you. Rerun the query without that field, or skip that step, and say which data is not available to you. Do not explore metadata or guess other fields.

## Business value
- **The problem:** KAMs keep key accounts in informal lists; plan presence and activity gaps are not checked regularly.
- **Value lever:** Coverage and productivity: a regular review makes sure every key account has a plan and recent engagement.
- **KPIs to move:** Key accounts with a current plan; quiet accounts over 90 days; tiered accounts share.
- **Value math (illustrative):** If 15 key accounts per KAM move from 60% to 90% with a current plan (assumption), that is 4 or 5 more plans per KAM.
- **Who else benefits:** Sales leadership, territory planners.

## Example prompts
- "Review my key account list."
- "Which of my key accounts have no plan?"
- "Which key accounts have gone quiet?"

## Objects used
`LifeScienceAccountList`, `LifeScienceAccountListObject`, `AccountPlan`, `ProviderAcctTerritoryInfo`, `Account`, `Visit`
