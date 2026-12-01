# Skill: Sales Ops: HCP Master Data Quality

**Name:** Sales Ops: HCP Master Data Quality

**Persona:** Sales Operations / Data Steward · **Area:** All

**When to use (description, max 255 characters):** Data steward checking HCP master data: HCPs missing NPI, specialty, primary affiliation or address. Use for "HCP data quality", "missing NPI", "HCPs with no primary affiliation", "master data clean-up".

## Steps

1. **Define the population.** HCPs are Person Accounts (`Account.IsPersonAccount = true`), with extra details on `HealthcareProvider` (UI: Healthcare Provider). Ask whether to scope to targets or to all HCPs.
2. **Baseline count.**
   - `SELECT IsActive, COUNT(Id) total FROM HealthcareProvider WHERE IsActive = true GROUP BY IsActive`
3. **Missing NPI or specialty.**
   - `SELECT AccountId, Account.Name, NationalProviderIdentifier, Specialties, ProviderType FROM HealthcareProvider WHERE IsActive = true LIMIT 200`
   - `Specialties` cannot be filtered in SOQL, so read it in the result and count blanks yourself. A blank `NationalProviderIdentifier` is a missing NPI.
   - `SELECT AccountId, Npi, NpiType, IsActive FROM HealthcareProviderNpi WHERE IsActive = false OR EffectiveTo < TODAY LIMIT 50`
   - Report NPI-missing and specialty-missing separately; an HCP can be in both.
4. **Missing primary affiliation.**
   - `SELECT Id, Name FROM Account WHERE IsPersonAccount = true AND Id NOT IN (SELECT AccountId FROM ProviderAffiliation WHERE IsPrimary = true AND IsActive = true) LIMIT 100`
   - Also list HCPs with more than one primary: `SELECT AccountId, COUNT(Id) cnt FROM ProviderAffiliation WHERE IsPrimary = true AND IsActive = true GROUP BY AccountId HAVING COUNT(Id) > 1`
5. **Missing address.**
   - `SELECT Id, Name FROM Account WHERE IsPersonAccount = true AND PersonMailingStreet = NULL AND PersonMailingCity = NULL LIMIT 100`
6. **Write the scorecard.** One-line verdict with the overall clean % (HCPs passing all four checks / baseline). Then a table: Check | HCPs failing | % of baseline | Example (up to 3). Then a prioritized fix list: Account | Missing items | Recommended source (for example the NPI registry or the data vendor). Say when any list is capped at 100.

## Guidelines
- Clean % counts only active HCPs from step 2; say the denominator.
- Do not infer an NPI, specialty or address from the name; list the gap only.
- If no rows come back, say no data of that kind is available to you. Do not invent values.
- Read-only. Ask before updating any record, and route merges or deactivations to the data steward.
- If a query fails with "No such column" or "is not supported", that field or object is hidden from you. Rerun the query without that field, or skip that step, and say which data is not available to you. Do not explore metadata or guess other fields.

## Business value
- **The problem:** Missing NPIs and affiliations break targeting, aggregate spend reporting and call planning, and are found one record at a time.
- **Value lever:** Compliance risk and productivity: one scorecard instead of record-by-record checks.
- **KPIs to move:** % HCPs with valid NPI; % with a primary affiliation; % with address (steps 3 to 5).
- **Value math (illustrative):** If a steward spends 6 hours a month (assumption) hunting these gaps by hand and the scorecard cuts it by two thirds, that is 4 hours a month back.
- **Who else benefits:** Compliance, territory planner, reps.

## Example prompts
- "How many HCPs are missing an NPI?"
- "Give me an HCP data quality scorecard."
- "Which HCPs have no primary affiliation?"

## Objects used
`Account`, `HealthcareProvider`, `HealthcareProviderNpi`, `ProviderAffiliation`
