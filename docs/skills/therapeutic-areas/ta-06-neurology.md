# Skill: Neurology: Account Summary

**Name:** Neurology: Account Summary

**Persona:** Neurology rep or KAM · **Area:** Neurology (MS, migraine, Alzheimer's)

**When to use (description, max 255 characters):** Neurology rep or KAM: summarise an MS, migraine or Alzheimer's center. Infusion and facility capability, MRI or biomarker access from notes, sub-specialist referral links, care partners, trial or program sites, continuity and discontinuation themes.

## Steps

1. **Find the center, its neurologists and sub-specialties.**
   - `SELECT Id, Name, RecordType.DeveloperName, BillingCity, BillingState FROM Account WHERE Name LIKE '<account name pattern>' AND IsPersonAccount = false LIMIT 10`. Put percent wildcards around the words the user typed.
   - `SELECT AccountId, AccountName, Role, IsPrimary, AffiliationStrengthType FROM ProviderAffiliation WHERE RelatedAccountId = '<account id>' AND IsActive = true AND IsAccountPersonAccount = true`
   - `SELECT AccountId, Specialty.Name, IsPrimarySpecialty FROM HealthcareProviderSpecialty WHERE AccountId IN (<HCP ids>) AND IsActive = true AND Specialty.Name IN ('Neurology','Epilepsy','Neuroradiology','Internal Medicine')`
   - Specialty values stop at Neurology and Epilepsy, so MS, headache and cognition sub-specialties must come from notes or the user. Do not guess.
2. **Facility and infusion capability.**
   - `SELECT Id, Name, LicensedBedCount, LocationType, ParentHealthcareFacilityId FROM HealthcareFacility WHERE AccountId = '<account id>'`
   - `SELECT Id, Name, Status, Enrollment_Target__c, Target_Activation_Date__c, Activation_Delay_Reason__c FROM CareProgramSite WHERE HealthCareFacilityId IN (<facility ids from the previous query>)`
   - Use the facility row for size and parent system. A program site (research or access program) shows how active the center is in studies; report status and delay reason. Infusion chairs, MRI slots and biomarker or PET access are not fields; take them only from insights and visit remarks.
3. **Referral and care-partner network.**
   - Sub-specialist links: `SELECT AccountId, AccountName, RelatedAccountId, RelatedAccountName, Role, InfluenceType FROM ProviderAffiliation WHERE AccountId IN (<HCP ids>) AND IsActive = true AND IsRelatedAccountPersonAccount = true`
   - Care partners and office contacts: `SELECT ContactId, Contact.Name, Roles, IsDirect FROM AccountContactRelation WHERE AccountId = '<account id>' AND IsActive = true`
   - If the contact query returns nothing, say no contact-role data is available to you.
4. **Continuity and safety themes from insights.**
   - `SELECT Id, Content, CreatedDate FROM MedicalInsight WHERE Id IN (SELECT MedicalInsightId FROM MedicalInsightAccount WHERE AccountId IN (<HCP ids>)) ORDER BY CreatedDate DESC LIMIT 20`
   - Group: dose changes and wearing-off, discontinuation or missed doses, switch triggers, required safety monitoring (for example JC virus testing or MRI surveillance), infusion scheduling, care-partner burden.
5. **Contact and cadence.** `SELECT AccountId, ActualVisitStartTime, StatusRemarks FROM Visit WHERE AccountId IN (<HCP ids>) AND Status = 'Completed' AND ActualVisitStartTime <= TODAY ORDER BY ActualVisitStartTime DESC LIMIT 100`. Target cadence is every 3 to 6 weeks; flag anyone over 42 days.
6. **Write the account summary.**
   - Line 1: verdict, for example "MS center with infusion capacity, discontinuations are the open theme, 2 neurologists overdue".
   - Table: Capability | What LSC shows | Source. Rows: neurologists and sub-specialties, facility size, program sites, infusion and imaging access (from notes only), care partners.
   - Blocks: **Continuity and discontinuation**, **Safety monitoring mentioned**, **Referral links**, **Next step**.

## Guidelines
- Neurologists are conservative and switch for safety, not novelty. Present switch triggers from the data; never argue comparative efficacy beyond approved key messages.
- Safety monitoring requirements (for example JC virus testing, ARIA imaging) are label matters. Quote only approved material. Off-label questions go to Medical through a Medical Inquiry.
- Possible adverse events (for example infusion reaction, infection, brain-imaging findings): log an Adverse Event inquiry right away.
- Patient data is aggregate only. Never name a patient or care partner's relation to a patient.
- If no rows come back, say no <facility, program-site, contact or insight> data is available to you. Do not invent values.
- Ask before creating a Task or updating any record.
- If a query fails with "No such column" or "is not supported", that field or object is hidden from you. Rerun the query without that field, or skip that step, and say which data is not available to you. Do not explore metadata or guess other fields.

## Business value
- **The problem:** Neurology success depends on keeping patients on therapy and on site capability that is rarely recorded in one place.
- **Value lever:** Revenue protection through persistence, plus faster site activation.
- **KPIs to move:** Centers contacted within 42 days (Visit); program sites past target activation date (CareProgramSite); discontinuation themes actioned (MedicalInsight vs Task).
- **Value math (illustrative):** If one saved discontinuation is worth 12 months of therapy, 30 saves a year across a team at an assumed annual therapy value equals 30 x that value (assumption: you supply the value).
- **Who else benefits:** MSLs, clinical operations (site status), patient-services hub.

## Example prompts
- "Summarize this MS center before my call."
- "Does this account have infusion and MRI capacity?"
- "Which neurologists am I overdue to see?"

## Objects used
`Account`, `ProviderAffiliation`, `HealthcareProviderSpecialty`, `HealthcareFacility`, `CareProgramSite`, `AccountContactRelation`, `MedicalInsight`, `MedicalInsightAccount`, `Visit`
