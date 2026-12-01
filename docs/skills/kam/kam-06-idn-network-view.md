# Skill: KAM: IDN Network View

**Name:** KAM: IDN Network View

**Persona:** Key Account Manager · **Area:** All

**When to use (description, max 255 characters):** Key Account Manager: see an IDN as a network. Use for "IDN network view", "child hospitals of this health system", "HCPs per site", "where do we have activity and where is it blank".

## Steps

1. **Parent and child sites.** Sites are Accounts linked by `ParentId`.
   - `SELECT Id, Name, ParentId, Type, Tier__c FROM Account WHERE ParentId = '<parent account id>' OR Id = '<parent account id>'`
   - For a second level, repeat with `ParentId IN (<child ids>)`. Stop at 3 levels.
2. **Facility detail (where used).**
   - `SELECT Name, AccountId, ParentHealthcareFacilityId, LicensedBedCount FROM HealthcareFacility WHERE AccountId IN (<site ids>)`
   - This object may be sparse; use it only to add bed counts.
3. **HCPs per site.**
   - `SELECT RelatedAccountId, COUNT(Id) hcps FROM ProviderAffiliation WHERE RelatedAccountId IN (<site ids>) AND IsActive = true GROUP BY RelatedAccountId`
4. **Activity per site (90 days, up to today).** Visits are on the HCP, so roll up through step 3.
   - `SELECT AccountId, COUNT(Id) visits, MAX(ActualVisitStartTime) lastVisit FROM Visit WHERE ParentOrganizationId IN (<site ids>) AND Status = 'Completed' AND ActualVisitStartTime >= LAST_N_DAYS:90 GROUP BY AccountId`
   - If `ParentOrganizationId` returns nothing, query by `AccountId IN (<HCP ids from step 3>)` and map each HCP back to its site. State which method you used.
5. **Write the network view.** One-line verdict ("5 of 8 sites have activity; 2 sites have HCPs but no visit"). Then a table: Site | Level | HCPs affiliated | Visits (90 days) | Last visit | Status (Active, Quiet, No activity). Finish with a "White space" list: sites with HCPs and no visit, and sites with no affiliated HCPs.

## Guidelines
- A site is **Quiet** when its last visit is more than 90 days ago, and **No activity** when it has none. Define these in the answer.
- Hierarchy comes only from `ParentId`; do not infer parent-child from names.
- Counts must come from the same HCP list used for visits so the table adds up.
- If no child accounts or affiliations come back, say no network data is available to you. Do not invent values.
- Read only. Ask before creating or updating any record.
- If a query fails with "No such column" or "is not supported", that field or object is hidden from you. Rerun the query without that field, or skip that step, and say which data is not available to you. Do not explore metadata or guess other fields.

## Business value
- **The problem:** IDNs have many sites and the KAM cannot see which are covered and which are blank.
- **Value lever:** Revenue and reach: finding uncovered sites and HCPs within an already-won IDN is cheaper than new accounts.
- **KPIs to move:** Share of IDN sites with a visit in 90 days; affiliated HCPs reached; sites with HCPs but no call.
- **Value math (illustrative):** If 30% of 200 affiliated HCPs are in uncovered sites (assumption), that is 60 HCPs to route to territory reps.
- **Who else benefits:** Field reps, territory planners.

## Example prompts
- "Show the network view for Advocate Health."
- "Which hospitals in this IDN have no activity?"
- "How many HCPs do we cover at each site?"

## Objects used
`Account`, `ProviderAffiliation`, `Visit`, `HealthcareFacility`
