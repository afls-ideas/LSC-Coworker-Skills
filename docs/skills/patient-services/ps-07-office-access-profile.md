# Skill: FRM: Office Access Profile

**Name:** FRM: Office Access Profile

**Persona:** Field reimbursement manager · **Area:** All

**When to use (description, max 255 characters):** Field reimbursement manager: prepare for an office visit. Use for "office access profile", active enrollees at a practice, open cases, BV outcomes, recurring denial themes and the reimbursement education to deliver.

## Steps

1. **Check access first.** Enrollee and BV data are visible only to admins and patient-services users. If nothing comes back, say no program data is available to you for this practice. Do not invent values.
2. **Identify the practice.** Practices are Business Accounts; the prescriber on an enrollee is `LSDO_Referring_Physician__c` (an HCP account). Find the practice's HCPs through affiliation:
   - `SELECT Id, Name FROM Account WHERE Name = '<practice name>' LIMIT 5`
   - `SELECT AccountId, Account.Name, RelatedAccountId, RelatedAccount.Name FROM ProviderAffiliation WHERE (AccountId = '<practice account id>' OR RelatedAccountId = '<practice account id>') AND IsActive = true`
   - The HCP is whichever side is not the practice.
3. **Active enrollees tied to those prescribers.** Show counts by stage and a short list:
   - `SELECT Id, Name, LSDO_Enrollment_Status__c, LSDO_BenefitsVerified__c, LSDO_Financial_Assistance_Needed__c, LSDO_Prescribed_Date__c, LSDO_Referring_Physician__r.Name FROM CareProgramEnrollee WHERE IsActive = true AND LSDO_Referring_Physician__c IN (<HCP account ids from step 2>)`
4. **BV outcomes for those patients:**
   - `SELECT Id, Status, StatusReason, Payer.Name, CareProgramEnrolleeId FROM CareBenefitVerifyRequest WHERE CareProgramEnrolleeId IN (<enrollee ids from step 3>)`
   - Count by status and payer yourself.
   - Denial themes: group the `StatusReason` text (for example missing PA, plan inactive) and count each. Report a theme only if it appears at least twice (assumption).
5. **Open cases for the practice:**
   - `SELECT Id, CaseNumber, Subject, Priority, CreatedDate FROM Case WHERE IsClosed = false AND AccountId = '<practice account id>' ORDER BY CreatedDate ASC`
6. **Write the office profile.** One-line verdict ("12 active patients, 3 awaiting BV, top issue: missing PA"). Sections: Snapshot (counts by stage); BV outcomes by payer (table: Payer | Verified | Pending | Error/TimedOut); Recurring themes; Open cases; Education to deliver (3 bullets mapped to themes, for example PA documentation checklist, coding support, hub enrollment steps). End with a note to log the visit in AFLS.

## Guidelines
- You educate; you do not complete PA forms for the practice, guarantee coverage or make payer commitments.
- Non-promotional: no clinical or product claims. Clinical or off-label questions go to the rep or Medical through a Medical Inquiry.
- Patient-level lines are for the FRM only. When sharing with sales, give aggregates only.
- Possible adverse events are logged right away as an Adverse Event inquiry.
- Ask before creating or updating any record.
- If a query returns no rows, say no <X> data is available to you. Do not invent values.
- If a query fails with "No such column" or "is not supported", that field or object is hidden from you. Rerun the query without that field, or skip that step, and say which data is not available to you. Do not explore metadata or guess other fields.

## Business value
- **The problem:** FRMs walk into offices without a view of that practice's patients, delays and denial patterns.
- **Value lever:** Access and productivity: targeted education that resolves recurring denials.
- **KPIs to move:** PA approval rate and time to decision for supported offices; share of BVs verified first pass; hub enrollment rate.
- **Value math (illustrative):** If 6 FRMs each save 30 minutes of prep (assumption) for 8 visits a week (assumption) → 24 hours a week back.
- **Who else benefits:** Market access (field denial insight), reps (aggregates only), hub case managers.

## Example prompts
- "Give me the access profile for Riverside Oncology before my visit."
- "What are the recurring denial reasons at this office?"

## Objects used
`Account`, `ProviderAffiliation`, `CareProgramEnrollee`, `Case`, `CareBenefitVerifyRequest`
