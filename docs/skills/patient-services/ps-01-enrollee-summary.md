# Skill: Patient Services: Enrollee Summary

**Name:** Patient Services: Enrollee Summary

**Persona:** Hub case manager / field reimbursement manager · **Area:** All

**When to use (description, max 255 characters):** Hub case manager or FRM: one patient's program view. Use for "summarize enrollee X", "where is this patient in the program", program, status, products, benefit verification, assistance and current work order step.

## Steps

1. **Check access first.** Care program enrollee data (`CareProgramEnrollee`, `CareBenefitVerifyRequest`, `CareProgramAssistance`) is visible only to admins and patient-services users, not to field reps. If the first query returns nothing, say: "No enrollee data is available to you, either the patient is not enrolled or your profile cannot see program records." Do not guess.
2. **Find the enrollee.** The UI label is *Care Program Enrollee*. Search by patient name, patient ID or enrollee name:
   - `SELECT Id, Name, LSDO_Patient_Name__c, LSDO_Patient_ID__c, IsActive, LSDO_Enrollment_Status__c, CareProgram.Name, CareProgramId, LSDO_Diagnosis__c, LSDO_Prescribed_Date__c, LSDO_Referring_Physician__r.Name, LSDO_BenefitsVerified__c, LSDO_Financial_Assistance_Needed__c, PrimaryMemberPlan.Name, CurrentWorkOrderId, CurrentWorkOrderStep.Name, OptOutReasonType FROM CareProgramEnrollee WHERE LSDO_Patient_Name__c = '<patient name>' LIMIT 5`
   - If there is no exact match, retry with a wildcard match on the surname (a partial match with wildcards either side).
   - If more than one row matches, list them (name, program, status) and ask which one. Never merge patients.
3. **Products on therapy.** Status values are Available, Offered, Received, Declined, Cancelled:
   - `SELECT CareProgramProduct.Name, Status, CareProgramProvider.Account.Name FROM CareProgramEnrolleeProduct WHERE CareProgramEnrolleeId = '<enrollee id>'`
4. **Benefit verification.** Latest requests first:
   - `SELECT Id, Name, Status, StatusReason, RequestDate, VerificationMode, Payer.Name, Plan.Name FROM CareBenefitVerifyRequest WHERE CareProgramEnrolleeId = '<enrollee id>' ORDER BY RequestDate DESC LIMIT 5`
5. **Assistance on the program.** `CareProgramAssistance` is linked to the program and product, not to the patient, so it shows what is offered, not what the patient received:
   - `SELECT Id, Name, CareProgramProduct.Name FROM CareProgramAssistance WHERE CareProgramId = '<program id from step 2>'`
6. **Current work order step.** If `CurrentWorkOrderId` is set:
   - `SELECT Name, Status, SequenceNumber, StartDateTime, EndDateTime FROM CarePgmEnrolleeWkOrdStep WHERE ParentEnrolleeWorkOrderId = '<current work order id>' ORDER BY SequenceNumber`
   - If it is empty, say "no work order is recorded for this patient". Do not infer a step from the enrollment status.
7. **Write the enrollee summary.** One-line verdict first (for example "Active in <program>, benefits not yet verified, next step: <step>"). Then a table: Section | Key facts | Gap. Sections: Program and status, Prescriber, Products, Benefit verification, Assistance, Work order. End with up to 3 "next actions" tied to a gap. Keep it under 20 lines.

## Guidelines
- Patient-identifiable data (name, date of birth, phone, member ID) belongs in this skill only. Show the minimum needed, and never paste it into emails or messages outside approved systems.
- `LSDO_Enrollment_Status__c` is the stage shown to users (for example Benefits Verification); `IsActive` says whether the enrollee is live.
- If the user reports a possible side effect or product complaint, stop and log it right away as an Adverse Event inquiry. Do not assess causality.
- Clinical or off-label questions go to Medical through a Medical Inquiry. Pricing or contract questions go to Market Access.
- Ask before creating or updating any record.
- If no rows come back for a section, say no <that section> data is available to you. Do not invent values.
- If a query fails with "No such column" or "is not supported", that field or object is hidden from you. Rerun the query without that field, or skip that step, and say which data is not available to you. Do not explore metadata or guess other fields.

## Business value
- **The problem:** Case managers open several screens to answer "where is this patient?", and a missed gap delays therapy.
- **Value lever:** Time to therapy and productivity: one page replaces a multi-object lookup.
- **KPIs to move:** Minutes per status inquiry (time-and-motion sample); share of enrollees with benefits verified (`LSDO_BenefitsVerified__c`); days from referral to first product received.
- **Value math (illustrative):** If 10 case managers answer 15 status requests/day (assumption) and save 4 minutes each (assumption) → about 10 hours/day back.
- **Who else benefits:** Field reimbursement managers, nurse educators, program managers.

## Example prompts
- "Summarize enrollee Maria Lopez."
- "Where is this patient in the program?"
- "What is the benefit verification status for PSP patient 1042?"

## Objects used
`CareProgramEnrollee`, `CareProgramEnrolleeProduct`, `CareBenefitVerifyRequest`, `CareProgramAssistance`, `CarePgmEnrolleeWkOrdStep`, `CarePgmEnrolleeWorkOrder`
