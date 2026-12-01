# Skill: Patient Services: Program Performance

**Name:** Patient Services: Program Performance

**Persona:** Patient-services program manager · **Area:** All

**When to use (description, max 255 characters):** Program manager: patient program performance. Use for "how is the program doing", enrollment vs target, active and unenrolled counts, opt-out reasons, by product and site.

## Steps

1. **Check access first.** `CareProgramEnrollee`, `CareProgramEnrolleeProduct` and `CareProgramSite` are visible only to admins and patient-services users. `CareProgram` itself is visible to reps. If enrollee queries are empty, say no enrollment data is available to you. Do not invent values.
2. **Programs and targets:**
   - `SELECT Id, Name, Status, Category, StartDate, EndDate, CurrentEnrolleeCount, TargetEnrolleeCount FROM CareProgram WHERE Category = 'PatientServices' ORDER BY Name`
   - Attainment = `CurrentEnrolleeCount` divided by `TargetEnrolleeCount`. The rollup can lag, so also count live rows in step 3 and report both if they differ.
3. **Live enrollment by program and stage:**
   - `SELECT CareProgramId, LSDO_Enrollment_Status__c, IsActive, COUNT(Id) FROM CareProgramEnrollee GROUP BY CareProgramId, LSDO_Enrollment_Status__c, IsActive`
4. **Unenrolled and opt-outs with reasons:**
   - `SELECT Id, Name, LSDO_Enrollment_Status__c, OptOutReasonType, OptOutPeriodStartDateTime, CareProgram.Name FROM CareProgramEnrollee WHERE OptOutReasonType != null OR IsActive = false`
   - Count by `OptOutReasonType`. If blank, say "no reason recorded".
5. **By product:**
   - `SELECT CareProgramProductId, Status, COUNT(Id) FROM CareProgramEnrolleeProduct GROUP BY CareProgramProductId, Status`
   - Product status values: Available, Offered, Received, Declined, Cancelled. "Received" means the product reached the patient.
6. **By site:**
   - `SELECT Id, Name, Status, HealthCareFacility.Name, Enrollment_Target__c, Actual_Activation_Date__c, Target_Activation_Date__c, Activation_Delay_Reason__c FROM CareProgramSite WHERE CareProgramId = '<program id>'`
   - Sites carry targets and activation, not patient links. Do not allocate enrollees to sites unless a record links them.
7. **Write the performance review.** Verdict line ("Program X at 60% of target, 2 unenrolled, 1 site delayed"). Tables: (a) Program | Target | Enrolled | Active | Attainment; (b) Stage funnel; (c) Opt-out reasons; (d) Products by status; (e) Sites | Status | Target | Delay reason. Add 2 to 3 observations. Aggregates only; no patient names.

## Guidelines
- This is an aggregate view and is safe to share more widely, but do not add small cells (fewer than 5 patients, assumption) in outward-facing summaries.
- Do not claim causes for opt-outs beyond the recorded reason.
- Pricing and contract topics go to Market Access.
- Ask before creating or updating any record.
- If a query returns no rows, say no <X> data is available to you. Do not invent values. Data is thin: 6 enrollees, 3 care program products, 24 sites.
- If a query fails with "No such column" or "is not supported", that field or object is hidden from you. Rerun the query without that field, or skip that step, and say which data is not available to you. Do not explore metadata or guess other fields.

## Business value
- **The problem:** Program owners cannot easily tell whether enrollment, retention and site activation are on plan.
- **Value lever:** Access and productivity: a repeatable monthly review.
- **KPIs to move:** Enrollment attainment against `TargetEnrolleeCount`; opt-out rate; sites activated on time.
- **Value math (illustrative):** If a manager spends 4 hours a month (assumption) assembling the review → about 48 hours a year back.
- **Who else benefits:** Brand leadership, market access, finance.

## Example prompts
- "How is our patient support program performing?"
- "Why are patients unenrolling?"
- "Enrollment by product and site this quarter."

## Objects used
`CareProgram`, `CareProgramEnrollee`, `CareProgramEnrolleeProduct`, `CareProgramSite`
