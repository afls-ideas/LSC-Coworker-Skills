# Skill: Patient Services: Benefit Verification Status

**Name:** Patient Services: Benefit Verification Status

**Persona:** Hub case manager / field reimbursement manager · **Area:** All

**When to use (description, max 255 characters):** Hub case manager or FRM: benefit verification (BV) status. Use for "open BV requests", "what is missing for BV", coverage benefit items, deductibles, limits and PA requirements for a patient's plan.

## Steps

1. **Check access first.** `CareBenefitVerifyRequest`, `CoverageBenefit*` and `MemberPlan` are visible only to admins and patient-services users. If nothing comes back, say no benefit verification data is available to you. Do not invent values.
2. **List BV requests.** "Open" means `Status` is Pending, Partial, Error or TimedOut. Completed, Verified and Acknowledged are done. Copy is a duplicate.
   - `SELECT Id, Name, Status, StatusReason, RequestDate, VerificationMode, CareProgramEnrollee.Name, Payer.Name, Plan.Name, MemberPlan.Name, CoverageBenefitId, AssignedTo.Name FROM CareBenefitVerifyRequest WHERE Status IN ('Pending','Partial','Error','TimedOut') ORDER BY RequestDate ASC LIMIT 50`
   - For one patient, filter `WHERE CareProgramEnrolleeId = '<enrollee id>'` and drop the status filter.
   - Age = today minus the request date, in days. Flag any open request older than 5 days (assumption, ask the user for their service level).
3. **Coverage benefit for a request.** The UI label is *Coverage Benefit*:
   - `SELECT Id, CoverageType, IsActive, VerificationDate, BenefitPeriodStartDate, BenefitPeriodEndDate, PharmaCopayAmount, TotalBenefitAmount, IndividualInNetworkDeductibleLimit, IndividualInNetworkDeductibleRemaining, IndividualInNetworkOutofPocketLimit, IndividualInNetworkOutofPocketRemaining, InNetworkCoinsurancePercentage, BenefitNotes FROM CoverageBenefit WHERE Id = '<coverage benefit id>'`
4. **Benefit items and limits.**
   - `SELECT Id, BenefitCategory, ServiceType, CoverageLevel, IsInPlanNetwork, InNetworkCoverage, OutofNetworkCoverage, DoesDeductibleApply, IsPreauthorizationRequired, IsActive, Notes FROM CoverageBenefitItem WHERE CoverageBenefitId = '<coverage benefit id>'`
   - `SELECT CoverageBenefitItemId, NetworkType, CoverageLevel, TermType, AllowedLimit, AppliedLimit, LimitNotes FROM CoverageBenefitItemLimit WHERE CoverageBenefitItemId IN (<item ids from the previous query>)`
5. **Member plan check.** Confirm coverage is current:
   - `SELECT Id, Name, Status, VerificationStatus, LastVerification, EffectiveFrom, EffectiveTo, PrimarySecondaryTertiary, Payer.Name, Plan.Name FROM MemberPlan WHERE Id = '<member plan id>'`
6. **What is missing.** Check and list each gap: no `MemberPlan`; `VerificationStatus` not "Active - Verified"; `EffectiveTo` before today; no `CoverageBenefit`; no benefit item with a preauthorization-required answer; deductible or out-of-pocket remaining blank; request in Error or TimedOut.
7. **Write the BV status report.** Verdict line (for example "3 open BV requests, 1 older than 5 days"). Table: Patient | Payer / plan | Status | Age (days) | PA required | Patient responsibility | Missing. Then a short "what to collect next" list for each patient. Oldest first.

## Guidelines
- Report what the record says. Do not guarantee coverage or predict a payer decision; tell the office to confirm with the payer.
- Show patient identifiers only to the patient-services user; keep aggregates elsewhere.
- Coverage or pricing policy questions go to Market Access. Clinical questions go to Medical.
- Possible adverse events are logged right away as an Adverse Event inquiry.
- Ask before creating or updating any record, such as a new BV request.
- If a query returns no rows, say no <X> data is available to you. Do not invent values.
- If a query fails with "No such column" or "is not supported", that field or object is hidden from you. Rerun the query without that field, or skip that step, and say which data is not available to you. Do not explore metadata or guess other fields.

## Business value
- **The problem:** BV delays are the most common reason therapy start slips, and stale requests go unnoticed.
- **Value lever:** Time to therapy: surface stuck and incomplete BVs early.
- **KPIs to move:** Median days from request date to a Verified or Completed status; open BVs older than 5 days; share of BVs with PA status captured.
- **Value math (illustrative):** If 40 BVs/week (assumption) each save 1 day through earlier chasing (assumption) → 40 patient-days of earlier therapy per week.
- **Who else benefits:** Field reimbursement managers, market access (denial themes), prescriber offices.

## Example prompts
- "Which benefit verifications are still open?"
- "What is missing for the BV on patient Jones?"
- "Does the plan require PA, and what are the deductible and out-of-pocket remaining?"

## Objects used
`CareBenefitVerifyRequest`, `CoverageBenefit`, `CoverageBenefitItem`, `CoverageBenefitItemLimit`, `MemberPlan`
