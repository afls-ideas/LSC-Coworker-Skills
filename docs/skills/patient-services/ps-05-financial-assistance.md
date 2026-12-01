# Skill: Patient Services: Financial Assistance Eligibility

**Name:** Patient Services: Financial Assistance Eligibility

**Persona:** Hub case manager / field reimbursement manager · **Area:** All

**When to use (description, max 255 characters):** Hub case manager or FRM: financial assistance. Use for "does this patient need copay or bridge help", program assistance records, eligibility rules and what documents to collect. No guarantees.

## Steps

1. **Check access first.** `CareProgramAssistance`, `CareProgramEligibilityRule` and `CareProgram` enrollee data are visible only to admins and patient-services users. If nothing comes back, say no assistance or eligibility data is available to you. Do not invent values.
2. **The patient's need.** The UI labels are *Financial Assistance Needed* and *Benefits Verified*:
   - `SELECT Id, Name, LSDO_Enrollment_Status__c, LSDO_Financial_Assistance_Needed__c, LSDO_BenefitsVerified__c, LSDO_Insurance_Provider__c, CareProgramId, CareProgram.Name, PrimaryMemberPlan.Name, PrimaryMemberPlan.Plan.PlanType FROM CareProgramEnrollee WHERE Id = '<enrollee id>'`
   - Plan type matters: government plans (Medicare, Medicaid) are normally excluded from manufacturer copay support. State that as a general rule to check against the program terms, not as a decision.
3. **Assistance offered by the program:**
   - `SELECT Id, Name, CareProgramProduct.Name, CareProgram.Name FROM CareProgramAssistance WHERE CareProgramId = '<program id>'`
4. **Eligibility rules:**
   - `SELECT Id, Name, Type, Status, IsRequired, IsInclusionRule FROM CareProgramEligibilityRule WHERE CareProgramId = '<program id>' AND Status = 'Active'`
   - Required rules (`IsRequired` = true) are documents or conditions the patient must meet. Inclusion rules (`IsInclusionRule` = true) widen eligibility; the others exclude.
5. **Other open items.** Check an unverified benefit and open cases that may block assistance:
   - `SELECT Id, Name, Status, StatusReason FROM CareBenefitVerifyRequest WHERE CareProgramEnrolleeId = '<enrollee id>' AND Status IN ('Pending','Partial','Error','TimedOut')`
6. **Write the eligibility worksheet.** Verdict line: "Assistance flagged as needed / not needed; N rules to confirm; BV open or complete". Then a table: Rule | Required? | Inclusion or exclusion | What to collect | Status (unknown unless a record says). Close with a checklist of documents to collect (for example proof of income, insurance card, prescription) taken only from the rule names. If no rules are loaded, say so and refer the user to the program terms.

## Guidelines
- Never promise or imply approval. Use "may be eligible, subject to program terms and verification".
- Do not complete forms on behalf of the practice or patient; explain what is needed.
- Drug pricing, contracts or copay-card economics go to Market Access.
- Possible adverse events are logged right away as an Adverse Event inquiry.
- Ask before creating or updating any record.
- If a query returns no rows, say no <X> data is available to you. Do not invent values. Current data is thin: assistance has about 1 row and eligibility rules 0.
- If a query fails with "No such column" or "is not supported", that field or object is hidden from you. Rerun the query without that field, or skip that step, and say which data is not available to you. Do not explore metadata or guess other fields.

## Business value
- **The problem:** Patients abandon therapy when out-of-pocket cost surprises them and staff do not know which support applies.
- **Value lever:** Access and adherence: matching the right support early.
- **KPIs to move:** Share of enrollees flagged for assistance who reach Enrolled; days from need flagged to assistance in place.
- **Value math (illustrative):** If 15% of 100 monthly referrals (assumption) need assistance and early support saves 1 in 10 of them from dropping out (assumption) → about 1.5 patients retained a month.
- **Who else benefits:** Nurse educators, market access (affordability themes).

## Example prompts
- "Does this patient need financial assistance and what do I collect?"
- "What assistance does the program offer for this product?"

## Objects used
`CareProgramEnrollee`, `CareProgramAssistance`, `CareProgramEligibilityRule`, `CareProgram`, `CareBenefitVerifyRequest`
