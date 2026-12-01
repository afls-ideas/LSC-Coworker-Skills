# Skill: Rep: New HCP in Territory

**Name:** Rep: New HCP in Territory

**Persona:** Pharma sales rep · **Area:** All

**When to use (description, max 255 characters):** Pharma sales rep with a newly aligned HCP: "new HCP in my territory", "tell me about Dr. X before my first visit", "onboard this prescriber". Profile, specialty, affiliations, speaker status, consent, first-call plan.

## Steps

1. **List new alignments (if no name is given).** "New" means added to the user's territory in the last 60 days.
   - `SELECT AccountId, Account.Name, Account.BillingCity, CreatedDate, AssignmentApprovalStatus FROM ProviderAcctTerritoryInfo WHERE Territory2Id IN (<my territory ids>) AND IsActive = true AND CreatedDate >= LAST_N_DAYS:60 AND Account.IsPersonAccount = true ORDER BY CreatedDate DESC`
   - Get territory ids with `SELECT Territory2Id FROM UserTerritory2Association WHERE UserId = '<my user id>' AND IsActive = true`.
2. **Profile.**
   - `SELECT ProfessionalTitle, ProviderType, Classification, IsSpeaker, Status, Specialties, IsPrimaryProvider FROM HealthcareProvider WHERE AccountId = '<HCP account id>'`
   - `SELECT Specialty.Name, SpecialtyRole, IsPrimarySpecialty FROM HealthcareProviderSpecialty WHERE AccountId = '<HCP account id>' AND IsActive = true ORDER BY Rank`
3. **Where they practice.**
   - `SELECT RelatedAccountName, Role, IsPrimary, AffiliationStrengthType FROM ProviderAffiliation WHERE AccountId = '<HCP account id>' AND IsActive = true ORDER BY IsPrimary DESC`
4. **Consent for channels.**
   - `SELECT EngagementChannelType.ChannelTypeCode, PrivacyConsentStatus, EffectiveFromDate, EffectiveToDate FROM CommSubscriptionConsent WHERE ConsentGiverId = '<HCP account id>'`
5. **History with the company.** The HCP may already be known to other teams.
   - `SELECT Id, ActualVisitStartTime, RecordType.Name, Status FROM Visit WHERE AccountId = '<HCP account id>' ORDER BY ActualVisitStartTime DESC LIMIT 5`
   - `SELECT Name, Type, Status FROM Inquiry WHERE AccountId = '<HCP account id>' ORDER BY SubmittedDateTime DESC LIMIT 5`
6. **Write the onboarding card.** Sections: Who (name, title, specialty, city); Practice (affiliations, primary first); Standing (speaker yes/no, `Classification` if set); Consent (channel | status | date); History (prior visits and inquiries, or "none"); **First-call plan** with an objective (introduction, ask about practice and patient profile), the best channel (only a consented one, otherwise in person), and 3 questions to ask. Offer to add the HCP to the call plan.

## Guidelines
- If `AssignmentApprovalStatus` is Pending, say the alignment is not yet approved, and the rep should not treat the HCP as a target.
- A missing consent row means consent is not on file. Plan an in-person call, and do not email or send remote invitations.
- If `HasSalesDataRestriction` or a privacy flag is set on `HealthcareProvider`, mention the restriction and ask the user to check with compliance.
- Do not recommend promotional messages here. First calls are for discovery; refer to the pre-call brief for approved messages.
- If no rows come back, say no <profile/affiliation/consent> data is available to you. Do not invent values.
- If a query fails with "No such column" or "is not supported", that field or object is hidden from you. Rerun the query without that field, or skip that step, and say which data is not available to you. Do not explore metadata or guess other fields.

## Business value
- **The problem:** Newly aligned HCPs are called on cold, with no profile, no consent check and no plan, which wastes the first (and often only) good impression.
- **Value lever:** Time to first productive call and compliance. A one-page card standardizes preparation.
- **KPIs to move:** Days from alignment to first completed visit (`ProviderAcctTerritoryInfo.CreatedDate` to first `Visit`); consent captured at first call; new targets seen within 30 days.
- **Value math (illustrative):** If time to first call falls by 10 days (assumption) across 20 new targets per rep per year (assumption), that is 200 target-days of earlier engagement.
- **Who else benefits:** Sales operations (alignment quality), compliance, first-line managers.

## Example prompts
- "Which new HCPs were added to my territory?"
- "Prepare me for my first call with Dr. Alvarez."
- "Onboard this new target."

## Objects used
`ProviderAcctTerritoryInfo`, `UserTerritory2Association`, `Account`, `HealthcareProvider`, `HealthcareProviderSpecialty`, `ProviderAffiliation`, `CommSubscriptionConsent`, `EngagementChannelType`, `Visit`, `Inquiry`
