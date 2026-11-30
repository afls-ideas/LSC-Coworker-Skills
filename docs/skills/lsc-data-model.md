# Skill: LSC Data Model (core)

**Name:** Life Sciences Cloud Data Model

**When to use (description, max 255 characters):** Use for any Life Sciences Cloud question about HCPs, doctors, health systems, IDNs, affiliations, NPIs, specialties, speakers, territories or targets. Explains which LSC objects hold people and organizations.

## Steps

1. **People (HCPs) are Person Accounts, not Contacts.**
   - Find a doctor, nurse or pharmacist on **Account** with `IsPersonAccount = true`. The usual record type is *Healthcare Provider* (`LSDO_Healthcare_Provider`).
   - Do not search Contact for an HCP. Every Person Account has a hidden Contact behind it, and the business data is on the Account.
   - Patients in support programs are also Person Accounts, with record type *PSP Patient*.
2. **Organizations are business Accounts**, with these record types:
   - *Healthcare Organization*: hospitals, clinics and practices.
   - *IDN*: health systems.
   - *GPO*.
   - *Pharmacy*.
3. **Provider details live on HealthcareProvider**, linked by `AccountId`:
   - `NationalProviderIdentifier` (NPI), `Specialties`, `IsSpeaker`, `ProviderType`, `Status`.
   - All NPI records are on `HealthcareProviderNpi`.
   - Specialties are on `HealthcareProviderSpecialty`, which links to `CareSpecialty`.
4. **Affiliations between an HCP and a hospital use ProviderAffiliation, not AccountContactRelation.**
   - `AccountId` is the HCP and `RelatedAccountId` is the organization.
   - Other fields: `Role`, `IsPrimary`, `IsActive`, `AffiliationType`, `InfluenceType`.
   - To list "doctors at X", query ProviderAffiliation where `RelatedAccount.Name = X` and `IsActive = true`, then also check the reverse direction.
   - AccountContactRelation is used only for named business stakeholders, such as committee members.
5. **Territories and targeting:**
   - The rep's territory comes from `UserTerritory2Association` (User → `Territory2`).
   - Account alignment comes from `ProviderAcctTerritoryInfo`, which holds one row per account per territory. Its fields are:
     - `IsTargetedAccount` (on the target list);
     - `LastProviderVisitDate` and `NextProviderVisitDate`;
     - `YearToDatePrvdVisitCount`;
     - `NextProviderVisitObjective`.
   - Use these fields to answer target-list and coverage questions.
   - "My targets" and "my HCPs" mean accounts aligned to the rep's territory with `IsTargetedAccount = true`. They do **not** mean accounts the rep owns, so never filter on OwnerId. Alignment rows are usually owned by an admin or integration user.
   - **HCPs only.** Target lists contain HCPs and organizations. When the question says HCPs, doctors or prescribers, add `Account.IsPersonAccount = true`.
   - Example: targeted HCPs not visited in 60 days:
     `SELECT Account.Name, LastProviderVisitDate, YearToDatePrvdVisitCount FROM ProviderAcctTerritoryInfo WHERE Territory2Id IN (SELECT Territory2Id FROM UserTerritory2Association WHERE UserId = '<current user>') AND IsTargetedAccount = true AND IsActive = true AND Account.IsPersonAccount = true AND (LastProviderVisitDate < LAST_N_DAYS:60 OR LastProviderVisitDate = null)`
   - `LastProviderVisitDate` is derived from `LastProviderVisitId` and can be blank. For any row where it is blank, check the account's most recent completed `Visit` (`Status = 'Completed'`, `ActualVisitStartTime`) before calling the HCP "never visited".
   - Give one count and one list, and make sure the two agree. Do not list an HCP as both overdue and current.
6. **Products:**
   - Promoted products are `LifeSciMarketableProduct`, arranged as Therapeutic Area → Brand → Indication.
   - Which products a territory can promote is in `ProductTerritoryAvailability`.
   - `Product2` is for pricing and catalog only.

## Guidelines
- Always say which object you used, for example "from ProviderAffiliation".
- If a search on Contact returns nothing for a doctor, search Person Accounts before you say the doctor was not found.
- Use "HCP" for healthcare professionals and "HCO" for healthcare organizations.
