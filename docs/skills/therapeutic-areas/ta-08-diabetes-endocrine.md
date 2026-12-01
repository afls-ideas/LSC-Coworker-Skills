# Skill: Diabetes and Endocrine: Account Summary

**Name:** Diabetes and Endocrine: Account Summary

**Persona:** Diabetes and endocrine sales rep · **Area:** Diabetes / endocrinology

**When to use (description, max 255 characters):** Diabetes or endocrine rep: triage a large primary-care and endo universe. Volume practices ranked by reach and recency, sample use per practice, formulary tier, CGM and device themes, PCP versus endocrinologist split. Account or territory view.

## Steps

1. **Pull the practices and classify prescribers.** PCPs manage most type 2 diabetes, so the universe is wide and shallow.
   - `SELECT Id, Name, RecordType.DeveloperName, BillingCity, BillingState FROM Account WHERE Name LIKE '<account name pattern>' AND IsPersonAccount = false LIMIT 10`. Put percent wildcards around the words the user typed.
   - `SELECT AccountId, AccountName FROM ProviderAffiliation WHERE RelatedAccountId = '<account id>' AND IsActive = true AND IsAccountPersonAccount = true`
   - `SELECT AccountId, Specialty.Name, SpecialtyRole FROM HealthcareProviderSpecialty WHERE AccountId IN (<HCP ids>) AND IsActive = true`
   - Label Endocrinologist or Diabetes specialty, PCP (Internal Medicine, Family Medicine), or other.
2. **Reach and recency (the volume view).**
   - `SELECT AccountId, IsTargetedAccount, YearToDatePrvdVisitCount, LastProviderVisitDate, NextProviderVisitDate FROM ProviderAcctTerritoryInfo WHERE AccountId IN (<HCP ids>) AND IsActive = true`
   - Rank targeted HCPs by days since last visit. Cycle is every 4 to 8 weeks; over 56 days is "dark". Report the account's coverage as "x of y targeted HCPs seen in 56 days".
   - For a territory view, ask for the territory name and use `SELECT AccountId, IsTargetedAccount, LastProviderVisitDate FROM ProviderAcctTerritoryInfo WHERE Territory2.Name = '<territory name>' AND IsTargetedAccount = true AND IsActive = true`.
3. **Samples.** Sample compliance matters in primary care.
   - `SELECT DisbursementToAccountId, ProductName, QuantityDisbursed, DisbursementDate, Status FROM ProductDisbursement WHERE DisbursementToAccountId IN (<HCP ids>) ORDER BY DisbursementDate DESC LIMIT 50`
   - Annual limits live on `ProviderSampleLimit`; for limit questions point the user to the sample management skill instead of computing them here.
   - Total units per product and per HCP. If no rows come back, say no sample data is available to you for these HCPs.
4. **Formulary and tier.** `SELECT Id, Name, FormularyType, Status FROM Formulary WHERE Status = 'Active'` and, if rows exist, `SELECT Formulary.Name, ItemId, TierType, CopayAmount, PriorAuthorizationRequiredType, StepTherapyLimitType FROM FormularyItem WHERE Status = 'Active'`. This org often has none. Then say no formulary data is available to you and send tier and PBM questions to Market Access.
5. **Device and ecosystem themes.** `SELECT Id, Content, CreatedDate FROM MedicalInsight WHERE Id IN (SELECT MedicalInsightId FROM MedicalInsightAccount WHERE AccountId IN (<HCP ids>)) ORDER BY CreatedDate DESC LIMIT 20`. Group into: pen or auto-injector handling, CGM or pump pairing, dose titration and tolerability, supply or stock-outs, affordability and copay, and CV or renal endpoint interest.
6. **Write the account summary.**
   - Line 1: verdict, for example "12 prescribers, 8 targeted, 5 dark over 56 days, samples concentrated in 2 offices, no formulary data".
   - Table: HCP | Type | Targeted | Days since | YTD visits | Samples (units).
   - Blocks: **Dark and high-volume offices first**, **Device and affordability themes**, **Formulary**, **Next 5 calls**.

## Guidelines
- Samples are controlled: a rep summary only reports what was disbursed and never recommends exceeding limits. Do not suggest sample quantities.
- Supply status, pricing, copay caps and PBM contracting go to Market Access. Off-label questions go to Medical through a Medical Inquiry.
- Possible adverse events (for example severe hypoglycemia, pancreatitis symptoms): log an Adverse Event inquiry right away.
- Quote only approved key messages. Never write new promotional claims.
- If no rows come back, say no <sample, formulary or territory> data is available to you. Do not invent values.
- Ask before creating a Task or updating any record.
- If a query fails with "No such column" or "is not supported", that field or object is hidden from you. Rerun the query without that field, or skip that step, and say which data is not available to you. Do not explore metadata or guess other fields.

## Business value
- **The problem:** A diabetes rep has 200 to 400 HCPs and cannot manually see which offices are dark or where samples are being concentrated.
- **Value lever:** Productivity and reach. Dark-office triage lifts coverage at constant headcount.
- **KPIs to move:** Targeted HCPs seen in 56 days (ProviderAcctTerritoryInfo, Visit); samples disbursed per call (ProductDisbursement); calls per day.
- **Value math (illustrative):** If coverage rises from 70% to 80% on 300 targets, that is 30 more HCPs reached per cycle per rep (assumption).
- **Who else benefits:** Sales operations, sample compliance, Market Access.

## Example prompts
- "Which of my diabetes targets have I not seen in two months?"
- "Summarize this primary care group for diabetes."
- "How many samples went to this practice?"

## Objects used
`Account`, `ProviderAffiliation`, `HealthcareProviderSpecialty`, `ProviderAcctTerritoryInfo`, `ProductDisbursement`, `ProviderSampleLimit`, `Formulary`, `FormularyItem`, `MedicalInsight`, `MedicalInsightAccount`
