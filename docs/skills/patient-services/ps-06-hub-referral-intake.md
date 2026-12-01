# Skill: Patient Services: Hub Referral Intake Checklist

**Name:** Patient Services: Hub Referral Intake Checklist

**Persona:** Hub case manager · **Area:** All

**When to use (description, max 255 characters):** Hub case manager: validate a new patient referral. Use for "check this referral", "is the enrollment complete", missing prescriber, site, enrollment card, consent or required fields before moving a patient forward.

## Steps

1. **Check access first.** Referral, consent and enrollment card records are visible only to admins and patient-services users. If the enrollee is not found, say no referral data is available to you. Do not invent values.
2. **Load the referral.** The UI label is *Care Program Enrollee*:
   - `SELECT Id, Name, LSDO_Patient_Name__c, LSDO_Patient_DOB__c, LSDO_Diagnosis__c, LSDO_Prescribed_Date__c, LSDO_Referring_Physician__c, LSDO_Referring_Physician__r.Name, LSDO_Prescriber_Phone__c, LSDO_Insurance_Provider__c, LSDO_Member_ID__c, LSDO_Phone__c, LSDO_Patient_Email__c, LSDO_Address__c, AccountId, CareProgramId, LSDO_Enrollment_Status__c FROM CareProgramEnrollee WHERE Id = '<enrollee id>'`
   - Mark each field as present or blank. Do not show full values for date of birth or member ID unless the user asks.
3. **Enrollment card:**
   - `SELECT Id, Name, CardNumber, Status FROM CareProgramEnrollmentCard WHERE CareProgramEnrolleeId = '<enrollee id>'`
4. **Consent.** The patient account holds the authorization. Valid means `Status` is Signed and not expired:
   - `SELECT Id, Name, Status, ConsentCapturedDateTime, ConsentExpirationDateTime, ConsentCapturedSourceType FROM AuthorizationFormConsent WHERE ConsentGiverId = '<patient account id>' ORDER BY ConsentCapturedDateTime DESC`
5. **Prescriber and program site.** Confirm the prescriber is a known HCP and see which site serves them:
   - `SELECT Id, Name, Status, HealthCareFacility.Name, InvestigatorId FROM CareProgramSite WHERE CareProgramId = '<program id>'`
   - `SELECT Id, Name, Role, Status, Account.Name FROM CareProgramProvider WHERE AccountId = '<prescriber account id>'`
6. **Write the intake checklist.** Verdict line ("Ready to proceed" or "N items missing"). Table: Item | Status (Complete / Missing / Expired) | Evidence | Who fixes it. Items: patient contact details, diagnosis, prescriber, prescribed date, insurance details, enrollment card, signed consent, program site or provider. Put missing items first. Do not mark an item complete without a record.

## Guidelines
- No consent means no program activity beyond collecting consent. Say so plainly if consent is missing, revoked or expired.
- A referral that mentions a side effect or product complaint is logged right away as an Adverse Event inquiry.
- Diagnosis suitability, dosing or off-label use questions go to Medical through a Medical Inquiry.
- Ask before creating or updating any record, including marking intake complete.
- If a query returns no rows, say no <X> data is available to you. Do not invent values. Data is thin here: enrollment cards and consents have 0 rows, so most checks will show "Missing".
- If a query fails with "No such column" or "is not supported", that field or object is hidden from you. Rerun the query without that field, or skip that step, and say which data is not available to you. Do not explore metadata or guess other fields.

## Business value
- **The problem:** Incomplete referrals cause call-backs and delay the first fill.
- **Value lever:** Time to therapy and compliance: consistent intake and consent control.
- **KPIs to move:** Share of referrals complete at first review; days from referral to enrollment; referrals with valid consent at intake.
- **Value math (illustrative):** If 30% of 100 monthly referrals (assumption) need a call-back costing 30 minutes (assumption) → 15 case-manager hours a month recovered.
- **Who else benefits:** Field reimbursement managers, compliance and privacy officers.

## Example prompts
- "Is this referral complete?"
- "What is missing before I enroll this patient?"

## Objects used
`CareProgramEnrollee`, `CareProgramEnrollmentCard`, `AuthorizationFormConsent`, `CareProgramSite`, `CareProgramProvider`
