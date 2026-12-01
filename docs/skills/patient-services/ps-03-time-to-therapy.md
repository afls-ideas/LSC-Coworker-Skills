# Skill: Patient Services: Time to Therapy Tracker

**Name:** Patient Services: Time to Therapy Tracker

**Persona:** Hub case manager / program manager · **Area:** All

**When to use (description, max 255 characters):** Hub or program manager: time to therapy. Use for "who is stuck", "enrollees by stage", "days in stage", "patients waiting too long" and the escalation list across enrolled, BV, PA and shipped.

## Steps

1. **Check access first.** `CareProgramEnrollee` and `CarePgmEnrolleeWorkOrder` are visible only to admins and patient-services users. If no enrollee rows come back, say no enrollee data is available to you. Do not invent values.
2. **Stage the active enrollees.** The stage is `LSDO_Enrollment_Status__c` (Patient Referral & Enrollment, Validation & Eligibility, Benefits Verification, Financial Assistance, Continuation of Care, Ongoing Support, Program Complete, Not Accepted, Enrolled):
   - `SELECT Id, Name, LSDO_Enrollment_Status__c, LSDO_Prescribed_Date__c, CreatedDate, LastModifiedDate, LSDO_BenefitsVerified__c, LSDO_Financial_Assistance_Needed__c, CareProgram.Name, CurrentWorkOrderId FROM CareProgramEnrollee WHERE IsActive = true ORDER BY CreatedDate ASC`
   - Days in stage is approximated as today minus `LastModifiedDate` (no stage-entry date exists). Say so in the answer.
   - Total days since referral = today minus `LSDO_Prescribed_Date__c` (fall back to `CreatedDate`).
3. **Work order progress.** Only if `CurrentWorkOrderId` values exist:
   - `SELECT ParentEnrolleeWorkOrderId, Name, Status, SequenceNumber, StartDateTime FROM CarePgmEnrolleeWkOrdStep WHERE ParentEnrolleeWorkOrderId IN (<work order ids>) AND Status IN ('NotStarted','InProgress') ORDER BY SequenceNumber`
   - If none, say no work order steps are recorded, and rely on the enrollment stage only.
4. **Open service cases for the same patients.** Cases hold the hub inquiries:
   - `SELECT Id, CaseNumber, Subject, Priority, Status, CreatedDate, Account.Name FROM Case WHERE IsClosed = false AND RecordType.DeveloperName = 'LSDO_PH_PSP_Patient' ORDER BY CreatedDate ASC`
5. **Flag stuck enrollees.** Default thresholds (assumption; ask the user for their service-level targets): stuck if days in stage is above 7, or total days since referral above 14 and the stage is not Ongoing Support or Program Complete. Exclude Program Complete and Not Accepted.
6. **Write the tracker.** Verdict line ("N active enrollees, M stuck"). Table 1: Stage | Enrollees | Median days in stage | Stuck. Table 2, the escalation list, oldest first: Patient | Stage | Days in stage | Days since referral | Blocker (open BV, assistance needed, open case) | Suggested owner action. Keep the list to 15 rows and offer the rest.

## Guidelines
- "Stuck" depends on the threshold; state the threshold you used.
- The data has no stage history, so durations are estimates. Never present them as exact.
- Patient names stay inside this skill. For rep audiences, give counts only.
- Possible adverse events found in case text are logged right away as an Adverse Event inquiry.
- Ask before creating or updating any record, such as an escalation task.
- If a query returns no rows, say no <X> data is available to you. Do not invent values.
- If a query fails with "No such column" or "is not supported", that field or object is hidden from you. Rerun the query without that field, or skip that step, and say which data is not available to you. Do not explore metadata or guess other fields.

## Business value
- **The problem:** Delays between referral and first shipment are invisible until a prescriber calls.
- **Value lever:** Time to therapy and patient abandonment risk.
- **KPIs to move:** Median days from `LSDO_Prescribed_Date__c` to Enrolled; number of active enrollees past threshold; abandonment (opt-out) rate.
- **Value math (illustrative):** If 20 patients/month (assumption) start 3 days sooner (assumption) → 60 patient-days of earlier therapy a month.
- **Who else benefits:** Field reimbursement managers, brand and access leadership.

## Example prompts
- "Who is stuck in the program right now?"
- "Show enrollees by stage with days in stage."
- "Build my escalation list for patients waiting more than two weeks."

## Objects used
`CareProgramEnrollee`, `CarePgmEnrolleeWorkOrder`, `CarePgmEnrolleeWkOrdStep`, `Case`
