# Skill: Hematology and Cell Therapy: Center Readiness Summary

**Name:** Hematology and Cell Therapy: Center Readiness Summary

**Persona:** Hematology or cell-therapy rep, KAM · **Area:** Hematology / Oncology (CAR-T, bispecifics)

**When to use (description, max 255 characters):** Heme or cell-therapy rep or KAM: is a treatment center ready? Certified-center readiness scorecard, community referrers sending patients, step-up dosing and observation logistics, hand-back to the referring hematologist. Not solid tumor.

## Steps

1. **Identify the center and its facility record.**
   - `SELECT Id, Name, RecordType.DeveloperName, BillingCity, BillingState FROM Account WHERE Name LIKE '<account name pattern>' AND IsPersonAccount = false LIMIT 10`. Put percent wildcards around the words the user typed.
   - `SELECT Id, Name, AccountId, LicensedBedCount, LocationType, ParentHealthcareFacilityId FROM HealthcareFacility WHERE AccountId = '<center account id>'`
   - A center with a facility row has inpatient capacity on record (beds, parent hospital). If none comes back, say "no facility record is available to you" and continue.
2. **Split the network into treaters and referrers.** A "center" treats and monitors. A "referrer" is a community hematologist who sends patients and receives them back.
   - `SELECT AccountId, AccountName, RelatedAccountId, RelatedAccountName, Role, AffiliationStrengthType, IsPrimary FROM ProviderAffiliation WHERE RelatedAccountId = '<center account id>' AND IsActive = true AND IsAccountPersonAccount = true`
   - `SELECT AccountId, Specialty.Name FROM HealthcareProviderSpecialty WHERE AccountId IN (<HCP ids>) AND IsActive = true`
   - Treaters: HCPs with Role Attending or Admitting at the center. Referrers: affiliated HCPs whose primary affiliation (`IsPrimary = true`) is a different, smaller practice. Count both groups.
3. **Referral and hand-back signals.** LSC has no referral object, so use contact history and notes.
   - `SELECT AccountId, ActualVisitStartTime, Channel, StatusRemarks FROM Visit WHERE AccountId IN (<treater and referrer ids>) AND Status = 'Completed' AND ActualVisitStartTime <= TODAY ORDER BY ActualVisitStartTime DESC LIMIT 100`
   - `SELECT Id, Content, CreatedDate FROM MedicalInsight WHERE Id IN (SELECT MedicalInsightId FROM MedicalInsightAccount WHERE AccountId IN (<treater and referrer ids>)) ORDER BY CreatedDate DESC LIMIT 20`
   - Read the text for: REMS or certification status, bed or chair availability, step-up dosing and inpatient observation, caregiver proximity rules, apheresis or manufacturing slots, and hand-back to the community hematologist. Report only what the text states.
4. **Open work.** `SELECT Subject, Status, ActivityDate, Priority FROM Task WHERE AccountId = '<center account id>' AND IsClosed = false ORDER BY ActivityDate`.
5. **Score readiness.** Rate each criterion Green, Amber or Red and show the evidence:
   - Facility on record with beds; at least 2 treaters named; at least 3 referrers linked;
   - contact within 30 days with a treater; no unresolved logistics issue in insights; no overdue open Task.
   - "Not evidenced in LSC" is a valid result; never mark REMS certification Green unless a note or insight says so.
6. **Write the center readiness summary.**
   - Line 1: verdict, for example "Amber: certified, 2 referrers active, observation capacity unclear".
   - Scorecard table: Criterion | Rating | Evidence | Owner or next step.
   - Table: Referrer | Practice | Last contact | Days since | Note on hand-back.
   - Finish with the single biggest blocker and one next action.

## Guidelines
- Cell-therapy certification, REMS enrollment and manufacturing slots are not LSC fields. Treat them as unverified unless text says otherwise.
- Never write new promotional claims; quote only approved key messages. Dosing or monitoring beyond the label goes to Medical through a Medical Inquiry.
- Possible adverse events (cytokine release, neurotoxicity) mentioned in any note: log an Adverse Event inquiry right away.
- Do not pressure referrers or committees about patient routing. Report patient counts only as aggregates.
- If no rows come back, say no <facility, affiliation or insight> data is available to you. Do not invent values.
- Ask before creating a Task or updating any record.
- If a query fails with "No such column" or "is not supported", that field or object is hidden from you. Rerun the query without that field, or skip that step, and say which data is not available to you. Do not explore metadata or guess other fields.

## Business value
- **The problem:** Cell-therapy and bispecific launches stall on center readiness and the community referral loop, and reps learn of a blocker only after a patient waits.
- **Value lever:** Time to therapy. Spotting an Amber criterion early lets the rep work the actual constraint.
- **KPIs to move:** Certified centers with a treater contacted in 30 days (Visit); referrers per active center (ProviderAffiliation); open logistics blockers older than 30 days (Task, MedicalInsight).
- **Value math (illustrative):** If readiness issues are found 2 weeks sooner at 20 centers, 20 x 2 weeks of avoided delay = 40 center-weeks (assumption: delay equals one patient start each).
- **Who else benefits:** KAMs, MSLs, patient-services hub, field reimbursement.

## Example prompts
- "Is Santa Clarita Hospital ready as a CAR-T center?"
- "Which community hematologists refer into this center?"
- "What logistics problems are open at my certified centers?"

## Objects used
`Account`, `HealthcareFacility`, `ProviderAffiliation`, `HealthcareProviderSpecialty`, `Visit`, `MedicalInsight`, `MedicalInsightAccount`, `Task`
