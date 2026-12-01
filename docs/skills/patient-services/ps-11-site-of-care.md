# Skill: Patient Services: Site of Care Options

**Name:** Patient Services: Site of Care Options

**Persona:** Hub case manager / field reimbursement manager · **Area:** All

**When to use (description, max 255 characters):** Hub case manager or FRM: site of care options. Use for "where can this patient be treated", program sites and facilities near the prescriber, practitioner affiliations and accepted payer networks.

## Steps

1. **Check access first.** `CareProgramSite` is visible only to admins and patient-services users. Facility and network objects are visible more widely. If a query is empty, say no <X> data is available to you. Do not invent values.
2. **Find the prescriber's facilities.** The prescriber is a Contact-based practitioner:
   - `SELECT Id, Name, HealthcareFacilityId, HealthcareFacility.Name, IsPrimaryFacility, IsActive, EffectiveFrom, EffectiveTo, Account.Name FROM HealthcarePractitionerFacility WHERE PractitionerId = '<prescriber contact id>' AND IsActive = true`
   - If you only know the HCP's Person Account, use its Contact id (`PersonContactId` on the Account).
3. **Facility details:**
   - `SELECT Id, Name, AccountId, Account.Name, Account.BillingCity, Account.BillingState, LocationType, LicensedBedCount, ParentHealthcareFacility.Name FROM HealthcareFacility WHERE Id IN (<facility ids from step 2>)`
   - Other options in the same area: replace the filter with `Account.BillingState = '<state>'` and `Account.BillingCity = '<city>'`. Never infer distance; list by city and state only.
4. **Program sites:** sites activated for the patient's program:
   - `SELECT Id, Name, Status, HealthCareFacilityId, HealthCareFacility.Name, Actual_Activation_Date__c, Enrollment_Target__c FROM CareProgramSite WHERE CareProgramId = '<program id>' AND Status NOT IN ('Inactive','Trial Completed')`
5. **Networks accepted.** Payer network panels at the facility; match to the patient's plan network when `PayerNetworkId` is known on the member plan:
   - `SELECT Id, Name, HealthcareFacilityId, PayerNetwork.Name, PanelStatus, IsActive, EffectiveFrom, EffectiveTo FROM HealthcareFacilityNetwork WHERE HealthcareFacilityId IN (<facility ids>) AND IsActive = true`
   - The panel status (Panel Open or Panel Full) tells whether new patients are taken.
6. **Write the options list.** Verdict line ("3 options near the prescriber, 2 in the patient's network"). Table: Facility | City, state | Program site? | Primary for prescriber? | Network | Panel status. Order: primary facility first, then program sites, then others. Note that the payer decides covered sites of care; the patient or office should confirm.

## Guidelines
- Do not recommend a site on clinical grounds. Cost, coverage and reimbursement by site are for the payer and Market Access to confirm.
- Facility and practitioner data is not patient-identifiable, but linking it to a named patient is; keep that in patient-services use only.
- Ask before creating or updating any record.
- If no rows come back, say no <X> data is available to you. Do not invent values. Data is thin: about 24 facilities, 12 practitioner-facility links, 4 facility networks, 24 program sites.
- If a query fails with "No such column" or "is not supported", that field or object is hidden from you. Rerun the query without that field, or skip that step, and say which data is not available to you. Do not explore metadata or guess other fields.

## Business value
- **The problem:** When a payer restricts site of care, staff search several screens to find an alternative.
- **Value lever:** Time to therapy and access: faster re-routing.
- **KPIs to move:** Days to reassign a patient to an alternative site; share of referrals placed at a network-accepted site.
- **Value math (illustrative):** If 12 re-routes a month (assumption) each save 30 minutes (assumption) → 6 hours a month.
- **Who else benefits:** Market access (site-of-care shift insight), prescriber offices.

## Example prompts
- "Where else can Dr. Chen's patient be treated?"
- "Which program sites are near this prescriber and accept the patient's network?"

## Objects used
`HealthcarePractitionerFacility`, `HealthcareFacility`, `HealthcareFacilityNetwork`, `CareProgramSite`
