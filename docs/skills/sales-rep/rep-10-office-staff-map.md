# Skill: Rep: Practice and Office Map

**Name:** Rep: Practice and Office Map

**Persona:** Pharma sales rep · **Area:** All

**When to use (description, max 255 characters):** Pharma sales rep visiting a practice or clinic: "who works at this practice", "map the office", "who should I see first at Riverside Clinic". Lists HCPs by affiliation, primary or secondary, with the order to see them.

## Steps

1. **Find the practice.** Search the organization Account by name. If several match, ask which, showing city.
   - `SELECT Id, Name, BillingCity, BillingState FROM Account WHERE IsPersonAccount = false AND Name = '<practice name>' LIMIT 5`
2. **List who is affiliated.** Affiliations point from the HCP (`AccountId`) to the organization (`RelatedAccountId`).
   - `SELECT AccountId, AccountName, Role, IsPrimary, AffiliationStrengthType, InfluenceType, AffiliationType FROM ProviderAffiliation WHERE RelatedAccountId = '<practice account id>' AND IsActive = true AND IsAccountPersonAccount = true ORDER BY IsPrimary DESC, AffiliationStrengthType`
   - Primary means `IsPrimary = true` (this is their main practice). Others are secondary.
3. **Add specialty and target status.**
   - `SELECT AccountId, Specialty.Name, IsPrimarySpecialty FROM HealthcareProviderSpecialty WHERE AccountId IN (<HCP account ids from step 2>) AND IsPrimarySpecialty = true`
   - `SELECT AccountId, IsTargetedAccount, LastProviderVisitDate, Advocacy_Score__c FROM ProviderAcctTerritoryInfo WHERE AccountId IN (<HCP account ids from step 2>) AND Territory2Id IN (<my territory ids>) AND IsActive = true`
4. **Add non-prescriber contacts (office staff).**
   - `SELECT Contact.Name, Roles, IsDirect, IsActive FROM AccountContactRelation WHERE AccountId = '<practice account id>' AND IsActive = true`
   - If the query returns nothing, say no office-staff contacts are available to you. Do not invent values.
5. **Rank who to see first.** Order: (1) targeted HCPs with primary affiliation here, longest since last visit first; (2) targeted with secondary affiliation; (3) non-targeted HCPs with High affiliation strength; (4) office staff with a decision role (Decision Maker, Influencer).
6. **Write the map.** One-line summary ("7 HCPs, 4 are my targets, 3 primary here"), then a table: Order | Name | Role | Primary here? | Specialty | Target? | Last visit | Why this order. Close with a short suggestion on the route through the office.

## Guidelines
- Names of HCPs come from Person Accounts. Do not search Contact for an HCP.
- Do not infer an HCP is at the practice today. Affiliation shows where they practice, not their schedule.
- Share staff roles as given. Do not guess names or titles for staff that are not in the data.
- Do not log gifts or provide hospitality here; follow the company's rules on what may be offered to office staff.
- If no rows come back, say no affiliation data is available to you. Do not invent values.
- If a query fails with "No such column" or "is not supported", that field or object is hidden from you. Rerun the query without that field, or skip that step, and say which data is not available to you. Do not explore metadata or guess other fields.

## Business value
- **The problem:** A visit to a multi-HCP practice is often a single conversation with whoever is at the front desk, and key prescribers or gatekeepers are missed.
- **Value lever:** Reach and productivity. Seeing the right people per stop raises calls per trip.
- **KPIs to move:** Distinct targeted HCPs seen per practice visit; share of practices with all primary targets seen in 90 days; calls per day.
- **Value math (illustrative):** If one extra HCP is seen on 30% of 100 practice trips per quarter (assumption), that is 30 extra calls per quarter per rep without extra driving.
- **Who else benefits:** Key account managers, first-line managers, sales operations (alignment checks).

## Example prompts
- "Who works at Riverside Medical Group?"
- "Map the office at Lakeside Clinic."
- "Who should I see first at this practice?"

## Objects used
`ProviderAffiliation`, `HealthcareProvider`, `HealthcareProviderSpecialty`, `ProviderAcctTerritoryInfo`, `AccountContactRelation`, `Account`
