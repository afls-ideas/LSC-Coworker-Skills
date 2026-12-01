# Skill: Patient Services: Adherence Risk Review

**Name:** Patient Services: Adherence Risk Review

**Persona:** Nurse educator / hub case manager · **Area:** All

**When to use (description, max 255 characters):** Nurse educator or case manager: adherence risk. Use for "who may drop off therapy", enrollees who opted out or unenrolled, stalled work orders, an outreach plan and routing any possible adverse event.

## Steps

1. **Check access first.** Enrollee and work order data are visible only to admins and patient-services users. If nothing comes back, say no enrollee data is available to you. Do not invent values.
2. **Find at-risk enrollees.** Risk signals are: an opt-out reason or period, inactive or not-accepted status, or a stalled stage:
   - `SELECT Id, Name, LSDO_Patient_Name__c, LSDO_Enrollment_Status__c, IsActive, OptOutReasonType, OptOutPeriodStartDateTime, OptOutPeriodEndDateTime, LastModifiedDate, LSDO_Financial_Assistance_Needed__c, LSDO_BenefitsVerified__c, CurrentWorkOrderId FROM CareProgramEnrollee WHERE OptOutReasonType != null OR IsActive = false OR LSDO_Enrollment_Status__c = 'Not Accepted' OR LastModifiedDate < LAST_N_DAYS:14`
3. **Stalled work orders.** Steps still open and started more than 7 days ago (assumption):
   - `SELECT ParentEnrolleeWorkOrderId, Name, Status, SequenceNumber, StartDateTime FROM CarePgmEnrolleeWkOrdStep WHERE Status IN ('NotStarted','InProgress') AND ParentEnrolleeWorkOrderId IN (<current work order ids from step 2>)`
   - If there are no work orders, say so; rely on the enrollee signals only.
4. **Open cases and safety.** Open patient cases for these patients:
   - `SELECT Id, CaseNumber, Subject, Priority, CreatedDate, Account.Name FROM Case WHERE IsClosed = false AND RecordType.DeveloperName = 'LSDO_PH_PSP_Patient' AND AccountId IN (<patient account ids from step 2>)`
   - Check for possible adverse events already logged:
   - `SELECT Id, Name, Type, Status, Priority, SubmittedDateTime, AccountId FROM Inquiry WHERE Type = 'Adverse Event' AND AccountId IN (<patient account ids from step 2>)`
5. **Score each patient.** Count signals: opt-out reason (2 points), inactive (2), stalled step (1), open high-priority case (1), financial assistance needed but not resolved (1). Show the points; call 3 or more "high" and 1 to 2 "watch" (assumption, adjustable).
6. **Write the review.** Verdict line ("N high-risk enrollees, M watch"). Table: Patient | Stage | Signals | Score | Suggested outreach (for example call to confirm shipping, review assistance, re-offer education session). Highest first. Close with an outreach plan: who calls, what to ask, by when. Outreach content is supportive and non-promotional.

## Guidelines
- If the user or any record mentions a side effect, symptom or product complaint, stop. Log it right away as an Adverse Event inquiry (or Product Quality Complaint) and tell the user to follow the safety process. Do not judge causality.
- Clinical questions go to Medical through a Medical Inquiry. Do not give medical advice.
- Patient-identifiable data stays in this skill. Sales audiences get counts only.
- Ask before creating or updating any record, including outreach tasks.
- If a query returns no rows, say no <X> data is available to you. Do not invent values.
- If a query fails with "No such column" or "is not supported", that field or object is hidden from you. Rerun the query without that field, or skip that step, and say which data is not available to you. Do not explore metadata or guess other fields.

## Business value
- **The problem:** Drop-off is visible only after the patient is gone.
- **Value lever:** Adherence and persistence: earlier outreach to those showing risk signals.
- **KPIs to move:** Opt-out rate; share of flagged patients contacted within 3 days; persistence at 90 days.
- **Value math (illustrative):** If 40 patients are flagged a quarter (assumption) and outreach retains 1 in 5 (assumption) → 8 patients retained a quarter.
- **Who else benefits:** Program managers, pharmacovigilance (AE capture), brand teams.

## Example prompts
- "Which patients are at risk of dropping off therapy?"
- "Build an outreach plan for enrollees who opted out or stalled."

## Objects used
`CareProgramEnrollee`, `CarePgmEnrolleeWorkOrder`, `CarePgmEnrolleeWkOrdStep`, `Case`, `Inquiry`
