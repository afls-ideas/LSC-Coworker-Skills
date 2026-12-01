# Skill: Patient Services: Coverage by Payer Plan

**Name:** Patient Services: Coverage by Payer Plan

**Persona:** Hub case manager / field reimbursement manager · **Area:** All

**When to use (description, max 255 characters):** Hub case manager or FRM: a patient's payer plan. Use for "what plan is this patient on", payer, plan type, member plan status, primary or secondary coverage and the coverage benefits on file.

## Steps

1. **Check access first.** `MemberPlan`, `PurchaserPlan` and `CoverageBenefit` are visible only to admins and patient-services users. If nothing comes back, say no plan data is available to you. Do not invent values.
2. **Member plans for the patient.** The patient is a Person Account (`MemberId`). Primary, secondary and tertiary plans are separate rows:
   - `SELECT Id, Name, Status, VerificationStatus, LastVerification, EffectiveFrom, EffectiveTo, PrimarySecondaryTertiary, PriorityOrder, RelationshipToSubscriber, MemberNumber, GroupNumber, Payer.Name, Plan.Name, Plan.PlanType FROM MemberPlan WHERE MemberId = '<patient account id>' ORDER BY PriorityOrder ASC`
   - If you only have the enrollee, take `AccountId` from `CareProgramEnrollee`.
3. **Plan details.** The UI label is *Purchaser Plan*:
   - `SELECT Id, Name, PlanType, PlanStatus, PlanNumber, ServiceType, LineOfBusiness, SponsorType, EffectiveFrom, EffectiveTo, Payer.Name, Notes FROM PurchaserPlan WHERE Id IN (<plan ids from step 2>)`
   - Plan types are PPO, HMO, Medicare, Medicaid, Workers Comp.
4. **Coverage benefits on each member plan:**
   - `SELECT Id, MemberPlanId, CoverageType, IsActive, VerificationDate, BenefitPeriodStartDate, BenefitPeriodEndDate, IndividualInNetworkDeductibleRemaining, IndividualInNetworkOutofPocketRemaining, InNetworkCoinsurancePercentage, PharmaCopayAmount FROM CoverageBenefit WHERE MemberPlanId IN (<member plan ids>)`
5. **Check currency.** A plan is current when `MemberPlan.Status` = Active, `EffectiveTo` is blank or in the future, and `VerificationStatus` = Active - Verified. Anything else is a gap to re-verify with the payer.
6. **Write the coverage view.** Verdict line (for example "Primary: Aetna PPO, active, verified 12 days ago; no secondary on file"). Table: Order | Payer | Plan | Plan type | Member plan status | Verification | Effective to | Benefit on file (yes/no). Then a short gap list.

## Guidelines
- Do not state that a drug is covered. These records show plan and benefit data, not formulary or prior authorization decisions; point the user to the BV status skill or to the payer.
- Formulary, contract and pricing questions go to Market Access.
- Member and group numbers are patient-identifiable; show them only if the user asks.
- Ask before creating or updating any record.
- If a query returns no rows, say no <X> data is available to you. Do not invent values.
- If a query fails with "No such column" or "is not supported", that field or object is hidden from you. Rerun the query without that field, or skip that step, and say which data is not available to you. Do not explore metadata or guess other fields.

## Business value
- **The problem:** Wrong or expired plan data causes rejected claims and restarted BVs.
- **Value lever:** Access and productivity: catching coverage gaps before shipment.
- **KPIs to move:** Share of enrollees with an active, verified primary plan; BVs reopened for plan errors.
- **Value math (illustrative):** If 5% of 200 enrollees (assumption) have an expired plan caught early and each rework costs 1 hour (assumption) → 10 hours saved.
- **Who else benefits:** Field reimbursement managers and market access analysts.

## Example prompts
- "What insurance is Mr. Patel on?"
- "Which plan type and payer does this enrollee have, and is it still active?"

## Objects used
`MemberPlan`, `PurchaserPlan`, `CoverageBenefit`, `CareProgramEnrollee`
