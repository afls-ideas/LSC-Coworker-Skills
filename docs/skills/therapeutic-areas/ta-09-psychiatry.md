# Skill: Psychiatry: Account Summary

**Name:** Psychiatry: Account Summary

**Persona:** Psychiatry / CNS rep or KAM · **Area:** Psychiatry (schizophrenia, bipolar, depression)

**When to use (description, max 255 characters):** Psychiatry rep or KAM: summarise a community mental health center, LAI clinic or psychiatry practice. Care team and coordinators, adherence program use in aggregate, restrictive-formulary and logistics themes, psychiatrist versus PCP split.

## Steps

1. **Find the site and its care team.**
   - `SELECT Id, Name, RecordType.DeveloperName, BillingCity, BillingState FROM Account WHERE Name LIKE '<account name pattern>' AND IsPersonAccount = false LIMIT 10`. Put percent wildcards around the words the user typed.
   - `SELECT AccountId, AccountName, Role, IsPrimary FROM ProviderAffiliation WHERE RelatedAccountId = '<account id>' AND IsActive = true AND IsAccountPersonAccount = true`
   - `SELECT AccountId, Specialty.Name, Specialty.SpecialtyType, SpecialtyRole FROM HealthcareProviderSpecialty WHERE AccountId IN (<HCP ids>) AND IsActive = true`
   - Prescribers are HCPs with a Mental Health `SpecialtyType` (psychiatrists, psychiatric nurse practitioners). PCPs are a separate group; they manage depression and anxiety but not complex regimens. If no Mental Health specialty rows exist, say prescriber specialty is not recorded and ask the user who the prescribers are.
2. **Care coordinators and the wider team.** Adherence is won by case managers, not only prescribers.
   - `SELECT ContactId, Contact.Name, Contact.Title, Roles FROM AccountContactRelation WHERE AccountId = '<account id>' AND IsActive = true`
   - `SELECT Id, Name, PersonTitle FROM Account WHERE IsPersonAccount = true AND Id IN (<HCP ids>) AND PersonTitle != null`
   - List coordinators, nurses and clinic managers by title. If the access to contact roles is limited, say no care-team contact data is available to you.
3. **Adherence programs (aggregate only).**
   - `SELECT Id, Name, Category, Status, CurrentEnrolleeCount, TargetEnrolleeCount FROM CareProgram WHERE Category = 'PatientServices'`
   - `SELECT LSDO_Enrollment_Status__c, COUNT(Id) c FROM CareProgramEnrollee WHERE LSDO_Referring_Physician__c IN (<HCP ids>) GROUP BY LSDO_Enrollment_Status__c`
   - Report program names, enrollment against target, and counts per status for this site's prescribers. Mask counts below 5 as "fewer than 5". Never list people.
4. **Themes from insights.** `SELECT Id, Content, CreatedDate FROM MedicalInsight WHERE Id IN (SELECT MedicalInsightId FROM MedicalInsightAccount WHERE AccountId IN (<HCP ids>)) ORDER BY CreatedDate DESC LIMIT 20`. Group: missed doses and early discontinuation, long-acting injectable logistics (injection room, observation time, scheduling), step edits or prior authorization, formulary restriction at the center, side-effect worries, stigma or reluctance to start.
5. **Engagement.** `SELECT AccountId, ActualVisitStartTime, Channel FROM Visit WHERE AccountId IN (<HCP ids>) AND Status = 'Completed' AND ActualVisitStartTime <= TODAY ORDER BY ActualVisitStartTime DESC LIMIT 100`. Cycle is 4 to 8 weeks; flag over 56 days. Note which contacts were seen: prescriber, coordinator or PCP.
6. **Write the account summary.**
   - Line 1: verdict, for example "Community center, 4 prescribers, 2 coordinators never contacted, LAI logistics is the barrier".
   - Table: Person | Role (prescriber, coordinator, PCP) | Last contact | Days since | Next objective.
   - Blocks: **Adherence and discontinuation themes**, **Programs in use (aggregate)**, **Access and logistics**, **Next step**.

## Guidelines
- Use respectful, non-stigmatising language about patients and conditions.
- Controlled-substance products are promoted only within approved labeling. Never suggest or help work around prescription-monitoring rules.
- Boxed warnings (for example suicidality in young adults) and REMS-restricted in-office products: quote approved material only. Any possible adverse event, including suicidal thoughts reported by a patient to the HCP, is logged right away as an Adverse Event inquiry.
- Pricing, 340B and contracting go to Market Access. Off-label questions go to Medical through a Medical Inquiry.
- If no rows come back, say no <care-team, program or insight> data is available to you. Do not invent values.
- Ask before creating a Task or updating any record.
- If a query fails with "No such column" or "is not supported", that field or object is hidden from you. Rerun the query without that field, or skip that step, and say which data is not available to you. Do not explore metadata or guess other fields.

## Business value
- **The problem:** Psychiatry outcomes depend on adherence, and community centers decide through coordinators and budget-driven formularies that reps rarely map.
- **Value lever:** Adherence and persistence. Engaging the full care team (not only the prescriber) protects patient starts.
- **KPIs to move:** Care-team contacts seen per site per quarter (Visit, AccountContactRelation); enrollment against target in adherence programs (CareProgram); LAI logistics themes actioned (MedicalInsight).
- **Value math (illustrative):** If adding a coordinator contact lifts persistence by 2 points on 400 patients, that is 8 more patients staying on therapy per site (assumptions).
- **Who else benefits:** Patient-services hub, MSLs, Market Access.

## Example prompts
- "Summarize this community mental health center."
- "Who are the care coordinators at the LAI clinic and have we met them?"
- "What adherence programs are in use at my psychiatry accounts?"

## Objects used
`Account`, `ProviderAffiliation`, `HealthcareProviderSpecialty`, `AccountContactRelation`, `CareProgram`, `CareProgramEnrollee`, `MedicalInsight`, `MedicalInsightAccount`, `Visit`
