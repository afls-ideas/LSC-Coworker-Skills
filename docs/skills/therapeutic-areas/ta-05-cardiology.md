# Skill: Cardiology: Account Summary

**Name:** Cardiology: Account Summary

**Persona:** Cardiology sales rep · **Area:** Cardiology / cardiometabolic

**When to use (description, max 255 characters):** Cardiology rep: cover a practice or heart failure program. Which cardiologists and PCPs I am under-calling against a 4 to 8 week cycle, GDMT gaps and barriers from field insights, the PCP-to-cardiology referral network, cath lab context.

## Steps

1. **Find the practice and rank its prescribers.** Cardiology is a volume model, so rank and triage rather than profile everyone.
   - `SELECT Id, Name, RecordType.DeveloperName, BillingCity, BillingState FROM Account WHERE Name LIKE '<account name pattern>' AND IsPersonAccount = false LIMIT 10`. Put percent wildcards around the words the user typed.
   - `SELECT AccountId, AccountName, Role, IsPrimary FROM ProviderAffiliation WHERE RelatedAccountId = '<account id>' AND IsActive = true AND IsAccountPersonAccount = true`
   - `SELECT AccountId, Specialty.Name, SpecialtyRole FROM HealthcareProviderSpecialty WHERE AccountId IN (<HCP ids>) AND IsActive = true`
   - Label each HCP Cardiologist (Cardiology, Interventional Cardiology), PCP-type (Internal Medicine, Family Medicine, Primary Care role) or Other. Their messages differ: cardiologists want outcomes data, PCPs want simplicity and safety.
2. **Coverage against the cycle.** The target frequency is every 4 to 8 weeks, so "under-called" means more than 56 days since the last completed visit.
   - `SELECT AccountId, IsTargetedAccount, YearToDatePrvdVisitCount, LastProviderVisitDate, NextProviderVisitDate, Advocacy_Score__c FROM ProviderAcctTerritoryInfo WHERE AccountId IN (<HCP ids>) AND IsActive = true`
   - Cross-check with `SELECT AccountId, ActualVisitStartTime FROM Visit WHERE AccountId IN (<HCP ids>) AND Status = 'Completed' AND ActualVisitStartTime <= TODAY ORDER BY ActualVisitStartTime DESC LIMIT 200`. The Visit list is the truth, the territory rollup can lag.
   - Sort targeted HCPs (`IsTargetedAccount = true`) by days since last visit, longest first.
3. **GDMT and treatment gaps from insights.**
   - `SELECT Id, Content, CreatedDate FROM MedicalInsight WHERE Id IN (SELECT MedicalInsightId FROM MedicalInsightAccount WHERE AccountId IN (<HCP ids>)) ORDER BY CreatedDate DESC LIMIT 20`
   - Pull out: guideline-directed therapy not started or not titrated, dose or strength confusion, tolerability (for example dizziness), pharmacy substitution or stock-outs, and copay or coverage complaints. Quote the insight date.
4. **Referral network.** PCPs refer to cardiologists. `SELECT AccountId, AccountName, RelatedAccountId, RelatedAccountName, Role, InfluenceType FROM ProviderAffiliation WHERE AccountId IN (<HCP ids>) AND IsActive = true AND IsRelatedAccountPersonAccount = true`. List cardiologists who have PCP links and name the PCP offices around them.
5. **Cath lab and facility context.** `SELECT Name, LicensedBedCount, LocationType FROM HealthcareFacility WHERE AccountId = '<account id>'`. The cath lab itself is not a field; mention it only if an insight does.
6. **Write the account summary.**
   - Line 1: verdict, for example "5 of 8 targeted prescribers over 56 days, GDMT titration is the recurring theme".
   - Table sorted by priority: HCP | Type | Targeted | Last visit | Days since | Advocacy.
   - Blocks: **Gaps and barriers (from insights)**, **Referral map**, **This week**: the 3 calls to make.

## Guidelines
- "Recent" means up to today: filter on dates less than or equal to TODAY. Planned visits are "upcoming".
- Formulary tier and copay drive primary-care cardiology but are not visible in this org (no Formulary rows). Say no formulary data is available to you and refer pricing and access questions to Market Access.
- Only quote approved key messages. Use hard-endpoint versus surrogate wording only as the approved material states it. Off-label questions go to Medical through a Medical Inquiry.
- Possible adverse events (for example hypotension, bleeding): log an Adverse Event inquiry right away.
- If no rows come back, say no <visit, insight or affiliation> data is available to you. Do not invent values.
- Ask before creating a Task or updating any record.
- If a query fails with "No such column" or "is not supported", that field or object is hidden from you. Rerun the query without that field, or skip that step, and say which data is not available to you. Do not explore metadata or guess other fields.

## Business value
- **The problem:** A cardiology rep covers 150 to 300 prescribers and cannot see who has quietly drifted past the cycle or where titration problems cluster.
- **Value lever:** Productivity and revenue. Triage by days-since-visit plus insight themes puts calls where leakage is.
- **KPIs to move:** Share of targets seen within 56 days (Visit); calls per rep per day; insights tagged to targeted HCPs (MedicalInsightAccount).
- **Value math (illustrative):** If 10% of 200 targets drift past 56 days and a recovered target is worth 2 extra starts a year, that is 40 starts a rep a year (assumptions).
- **Who else benefits:** Sales managers, brand team, MSLs.

## Example prompts
- "Which cardiologists in my territory am I under-calling?"
- "Summarize the heart failure program at this hospital."
- "What are PCPs saying about titration at this practice?"

## Objects used
`Account`, `ProviderAffiliation`, `HealthcareProviderSpecialty`, `ProviderAcctTerritoryInfo`, `Visit`, `MedicalInsight`, `MedicalInsightAccount`, `HealthcareFacility`
