# Skill: Sales Ops: Target List Quality Check

**Name:** Sales Ops: Target List Quality Check

**Persona:** Sales Operations Analyst · **Area:** All

**When to use (description, max 255 characters):** Sales ops analyst checking target list quality: targets missing NPI or specialty, inactive HCPs, duplicates. Use for "target list clean-up", "bad targets", "target list quality" before call plans or goals are set.

## Steps

1. **Pull the target list.** Targets are `ProviderAcctTerritoryInfo` rows with `IsTargetedAccount = true` (UI: Provider Account Territory Information). Ask for a territory if the user wants one.
   - `SELECT Id, AccountId, Account.Name, Territory2.Name, IsActive, AssignmentApprovalStatus FROM ProviderAcctTerritoryInfo WHERE IsTargetedAccount = true LIMIT 200`
   - Note the total returned; every later check is a share of that total.
2. **Missing or inactive provider record.**
   - `SELECT AccountId, Status, IsActive, NationalProviderIdentifier, ProviderType, Specialties FROM HealthcareProvider WHERE AccountId IN (<account ids from step 1>)`
   - Targets with no `HealthcareProvider` row, `IsActive = false` or `Status` Inactive are "inactive HCP" findings.
   - `NationalProviderIdentifier` blank is a "missing NPI" finding; `Specialties` blank is a "missing specialty" finding.
3. **Confirm NPI records.**
   - `SELECT AccountId, Npi, NpiType, IsActive, EffectiveTo FROM HealthcareProviderNpi WHERE AccountId IN (<account ids from step 1>)`
   - A target is "NPI verified" only if it has an active `HealthcareProviderNpi` row. An NPI on `HealthcareProvider` without this row is "unverified".
4. **Duplicates.**
   - `SELECT AccountId, Territory2Id, COUNT(Id) cnt FROM ProviderAcctTerritoryInfo WHERE IsTargetedAccount = true GROUP BY AccountId, Territory2Id HAVING COUNT(Id) > 1`
   - `SELECT Npi, COUNT(Id) cnt FROM HealthcareProviderNpi WHERE IsActive = true GROUP BY Npi HAVING COUNT(Id) > 1`
   - Duplicate targets on the same account/territory, and one NPI shared by two accounts, are duplicate findings.
5. **Write the report.** One-line verdict with the clean share, for example "172 of 200 targets are clean (86%)". Then a table: Check | Targets failing | % of list | Example (up to 3 names). Then a "Fix first" list of the 10 worst records: Account | Territory | Problems found. Close with who should fix each class (Data Steward for NPI/specialty, Territory Planner for duplicates).

## Guidelines
- Missing NPI is judged on `HealthcareProvider.NationalProviderIdentifier` and `HealthcareProviderNpi`; do not guess from the name.
- If no rows come back, say no data of that kind is available to you. Do not invent values.
- Read-only. Ask before updating or deactivating any record.
- Do not recommend removing an HCP from targets on quality grounds alone; recommend a review.
- If a query fails with "No such column" or "is not supported", that field or object is hidden from you. Rerun the query without that field, or skip that step, and say which data is not available to you. Do not explore metadata or guess other fields.

## Business value
- **The problem:** Dirty target lists send reps to inactive or duplicate HCPs and break compliance reporting that depends on NPI.
- **Value lever:** Productivity and compliance risk: fewer wasted calls and cleaner regulatory data.
- **KPIs to move:** Clean-target share (step 5); targets missing NPI; duplicate target rows.
- **Value math (illustrative):** If 8% of 3,000 targets (assumption) are inactive or duplicate and each would take 4 calls per year (assumption), 960 calls per year are redirected to valid HCPs.
- **Who else benefits:** Data stewards, reps, compliance.

## Example prompts
- "How clean is our target list?"
- "Which targets are missing an NPI?"
- "Find duplicate or inactive HCPs on target lists."

## Objects used
`ProviderAcctTerritoryInfo`, `HealthcareProvider`, `HealthcareProviderNpi`, `Account`, `Territory2`
