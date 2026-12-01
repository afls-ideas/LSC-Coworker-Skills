# Skill: Rare Disease: Diagnostic Journey Summary

**Name:** Rare Disease: Diagnostic Journey Summary

**Persona:** Rare disease rep or KAM · **Area:** Rare disease

**When to use (description, max 255 characters):** Rare disease rep or KAM: map the diagnostic journey around an account. Specialists vs referring HCPs, centers of excellence, disease-awareness-only contact, and aggregate patient-services referrals by status. No patient names or details.

## Steps

1. **Find the account and its clinicians.**
   - `SELECT Id, Name, RecordType.DeveloperName, BillingCity, BillingState FROM Account WHERE Name LIKE '<account name pattern>' AND IsPersonAccount = false LIMIT 10`. Put percent wildcards around the words the user typed.
   - `SELECT AccountId, AccountName, RelatedAccountId, RelatedAccountName, Role, AffiliationStrengthType, IsPrimary FROM ProviderAffiliation WHERE RelatedAccountId = '<account id>' AND IsActive = true AND IsAccountPersonAccount = true`
2. **Tier the clinicians by journey stage.** Rare disease is a patient-finding model: referring HCPs suspect, specialists diagnose and treat.
   - `SELECT AccountId, Specialty.Name, Specialty.SpecialtyType, SpecialtyRole, IsPrimarySpecialty FROM HealthcareProviderSpecialty WHERE AccountId IN (<HCP ids>) AND IsActive = true`
   - Tier 1 Diagnosers: `SpecialtyRole` is Specialist, in the specialties relevant to the disease (ask the user for the disease if unclear). Tier 2 Referrers: Primary Care, Pediatrics, Internal Medicine, or other likely first-contact clinicians. Tier 3 Other.
   - Treat the account as a center of excellence when 3 or more Tier 1 clinicians are affiliated with it. State this as your reading of the data, not as a certification.
3. **Disease-awareness contact.** Many early conversations are non-promotional.
   - `SELECT AccountId, ActualVisitStartTime, Call_type__c, Channel FROM Visit WHERE AccountId IN (<HCP ids>) AND Status = 'Completed' AND ActualVisitStartTime <= TODAY ORDER BY ActualVisitStartTime DESC LIMIT 100`
   - Show, per tier, how many HCPs were seen in the last 90 days and the share of calls with `Call_type__c` = Non-promotional.
   - Which HCPs have never been seen? Those are the diagnostic gap.
4. **Insights on recognition and referral.** `SELECT Id, Content, CreatedDate FROM MedicalInsight WHERE Id IN (SELECT MedicalInsightId FROM MedicalInsightAccount WHERE AccountId IN (<HCP ids>)) ORDER BY CreatedDate DESC LIMIT 20`. Summarise themes: time to diagnosis, testing access, misdiagnosis, referral barriers.
5. **Patient-services link (aggregate only).** Use the referring-physician link on enrollees and return counts only.
   - `SELECT LSDO_Enrollment_Status__c, COUNT(Id) c FROM CareProgramEnrollee WHERE LSDO_Referring_Physician__c IN (<HCP ids>) GROUP BY LSDO_Enrollment_Status__c`
   - Report the total and the count per status (for example Benefits Verification, Ongoing Support). If a count is below 5, say "fewer than 5". Never list a patient, an identifier, a date of birth, a diagnosis per person or a referring physician against a status. Enrollee data may not be visible to reps; if no rows come back, say no patient-services data is available to you.
6. **Write the diagnostic journey summary.**
   - Line 1: verdict, for example "2 diagnosers, 6 referrers, 4 never contacted, 3 referrals in progress (aggregate)".
   - Table: Tier | HCPs | Seen in 90 days | Never seen | Non-promotional share.
   - Blocks: **Where patients are likely to stall**, **Patient-services status (aggregate)**, **Next step**: the highest-yield referrer to educate.

## Guidelines
- Patient-identifiable data never appears in this summary. Aggregates only, with small counts masked.
- The disease name and diagnostic criteria are not stored in LSC. Ask the user, and do not infer a diagnosis for any HCP's patients.
- Unapproved or off-label questions go to Medical through a Medical Inquiry. Possible adverse events: log an Adverse Event inquiry right away.
- Awareness material must be approved. Never write new promotional claims.
- Do not lobby committee members. Ask before creating a Task or updating any record.
- If a query fails with "No such column" or "is not supported", that field or object is hidden from you. Rerun the query without that field, or skip that step, and say which data is not available to you. Do not explore metadata or guess other fields.

## Business value
- **The problem:** In rare disease the bottleneck is diagnosis, not persuasion, and a territory of 20 clinicians hides which first-contact clinicians have never heard from the company.
- **Value lever:** Time to therapy. Educating the right referrer shortens the diagnostic odyssey; one start is material in a small population.
- **KPIs to move:** Share of Tier 2 referrers contacted in 90 days (Visit); referrals per quarter by status (CareProgramEnrollee aggregate); never-seen target clinicians (ProviderAcctTerritoryInfo).
- **Value math (illustrative):** If 5 extra referrers are educated per account and 1 in 20 produces a diagnosis a year, 10 accounts give 2.5 new diagnoses a year (both are assumptions).
- **Who else benefits:** Patient-services hub, MSLs, medical affairs, marketing.

## Example prompts
- "Show me the diagnostic journey picture for the children's hospital."
- "Which referring doctors near this center have we never contacted?"
- "How many referrals are in each stage for my accounts?"

## Objects used
`Account`, `ProviderAffiliation`, `HealthcareProviderSpecialty`, `CareSpecialty`, `Visit`, `MedicalInsight`, `MedicalInsightAccount`, `CareProgramEnrollee`
