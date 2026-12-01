# Skill: Sales Ops: Account Score and Segment Review

**Name:** Sales Ops: Account Score and Segment Review

**Persona:** Sales Operations / Territory Planner · **Area:** All

**When to use (description, max 255 characters):** Sales ops reviewing territory account scores: score distribution, top-scoring accounts not targeted, targets with low scores. Use for "account scores", "segmentation review", "high score not targeted".

## Steps

1. **Pick the scope.** Ask for a territory and product if the user wants one. `TerritoryAccountScore` (UI: Territory Account Score) holds `TotalScore`, `Rank`, `ScoreDimension` (AccountOnly or AccountProduct) and `ProductId` per account and territory.
2. **Distribution.**
   - `SELECT Territory.Name, ScoreDimension, COUNT(Id) n, MIN(TotalScore) lo, AVG(TotalScore) mean, MAX(TotalScore) hi FROM TerritoryAccountScore GROUP BY Territory.Name, ScoreDimension`
   - Describe the spread (for example how many in the top quartile of the observed range).
3. **Top accounts.**
   - `SELECT AccountId, Account.Name, Territory.Name, Product.Name, TotalScore, Rank, LSDO_Score_Summary__c FROM TerritoryAccountScore ORDER BY TotalScore DESC LIMIT 25`
4. **Top-scoring accounts that are not targeted.**
   - `SELECT AccountId, Territory2Id FROM ProviderAcctTerritoryInfo WHERE IsTargetedAccount = true AND AccountId IN (<account ids from step 3>)`
   - Accounts from step 3 absent from this result are scored high but not targeted.
5. **Targeted accounts with low scores.**
   - `SELECT AccountId, Account.Name, TotalScore, Rank FROM TerritoryAccountScore WHERE AccountId IN (SELECT AccountId FROM ProviderAcctTerritoryInfo WHERE IsTargetedAccount = true) ORDER BY TotalScore ASC LIMIT 25`
6. **Write the review.** One-line verdict ("N high-scoring accounts are not targeted; M targets are in the bottom of the range"). Then two tables: "Add-to-target candidates" and "Review for removal", each Account | Territory | Score | Rank | Score summary. Close with distribution facts and what to confirm with the brand team.

## Guidelines
- Scores are model output: report them as given and say what `LSDO_Score_Summary__c` states; never explain the model beyond it.
- Data is thin: `TerritoryAccountScore` has about 20 rows visible to a field rep and 98 to an admin. If few or no rows come back, say no score data is available to you. Do not invent values.
- Read-only. Ask before changing any target flag; recommendations are for the territory planner.
- A "snoozed" score (`SnoozeUntilDate` in the future) is a rep decision; mention but do not override.
- If a query fails with "No such column" or "is not supported", that field or object is hidden from you. Rerun the query without that field, or skip that step, and say which data is not available to you. Do not explore metadata or guess other fields.

## Business value
- **The problem:** Target lists and account scores drift apart, so reps spend time on low-value accounts while high-potential ones are untouched.
- **Value lever:** Revenue and productivity: reallocating calls to high-score accounts.
- **KPIs to move:** High-score accounts not targeted (step 4); targets in the bottom of the range (step 5); average score of targeted accounts.
- **Value math (illustrative):** If 20 high-score accounts (assumption) each receive 4 incremental calls a year (assumption), that is 80 calls shifted from low-value targets.
- **Who else benefits:** Brand team, managers, commercial excellence.

## Example prompts
- "Show the account score distribution for my territory."
- "Which top-scoring accounts are not targeted?"
- "Which targets have low scores?"

## Objects used
`TerritoryAccountScore`, `ProviderAcctTerritoryInfo`, `Account`, `Territory2`
