# Skill: MSL: KOL Profile

**Name:** MSL: KOL Profile

**Persona:** Medical Science Liaison · **Area:** All

**When to use (description, max 255 characters):** MSL scientific profile of a KOL or expert: tier, specialties, affiliations, speaker or expert status, past MSL visits, insights and medical inquiries. Use for "KOL profile", "prep my MSL call with Dr. X", "what do we know about this expert".

## Steps

1. **Find the KOL and the clinical identity.** HCPs are Person Accounts. Match the name, then read the scientific attributes.
   - `SELECT Id, Name, KOL_Tier__c, LSDO_Influence_Rating__c, Tier__c FROM Account WHERE IsPersonAccount = true AND Name LIKE '<name pattern>' LIMIT 5`
   - `SELECT AccountId, Specialties, ProfessionalTitle, Classification, IsSpeaker, NationalProviderIdentifier, Status FROM HealthcareProvider WHERE AccountId = '<account id>'`
   - Build the pattern as the surname plus a trailing percent sign. If more than one match, ask which one. `KOL_Tier__c` (Global, National, Regional) is the scientific tier. `Classification = 'Key Opinion Leader'` confirms KOL status.
2. **Expert status.** An `Expert` row means the person has been nominated or approved as a company expert or speaker.
   - `SELECT Id, Name, Status, EvaluationStatus, Type, IsActive, PrimaryOrganization.Name FROM Expert WHERE AccountId = '<account id>'`
   - If no rows come back, say the person is not registered as an Expert. Do not infer approval from `IsSpeaker`.
3. **Institutional affiliations.**
   - `SELECT RelatedAccount.Name, Role, IsPrimary, AffiliationStrengthType, IsActive FROM ProviderAffiliation WHERE AccountId = '<account id>' AND IsActive = true ORDER BY IsPrimary DESC LIMIT 10`
4. **MSL interaction history.** Use only MSL visits, record type `LSDO_PH_MSL_Visit`. Do not mix in sales calls.
   - `SELECT Id, Status, ActualVisitStartTime, PlannedVisitStartTime, Channel, Owner.Name FROM Visit WHERE AccountId = '<account id>' AND RecordType.DeveloperName = 'LSDO_PH_MSL_Visit' AND Status = 'Completed' ORDER BY ActualVisitStartTime DESC LIMIT 10`
   - "Last MSL contact" is the first row. "Next planned" is the earliest `Visit` with `Status = 'Planned'` and `PlannedVisitStartTime >= TODAY`.
5. **Insights this KOL has shared.**
   - `SELECT MedicalInsight.Name, MedicalInsight.Content, MedicalInsight.AI_Summary__c, MedicalInsight.TopicNames, MedicalInsight.CreatedDate FROM MedicalInsightAccount WHERE AccountId = '<account id>' ORDER BY MedicalInsight.CreatedDate DESC LIMIT 10`
   - Products for those insights: `SELECT MedicalInsightId, Product.Name FROM MedicalInsightProduct WHERE MedicalInsightId IN (<insight ids from above>)`
6. **Medical inquiries from this KOL.**
   - `SELECT Id, Name, Type, Status, Priority, InquiryChannelType, SubmittedDateTime FROM Inquiry WHERE AccountId = '<account id>' ORDER BY SubmittedDateTime DESC LIMIT 10`
   - `SELECT InquiryId, Question, ResponseStatus, ProductReferenceRecord.Name FROM InquiryQuestion WHERE InquiryId IN (<inquiry ids from above>)`
7. **Write the KOL profile.** Start with a one-line summary: name, KOL tier, primary affiliation, last MSL contact (date and how many days ago). Then:
   - a **Scientific identity** block: specialties, title, Expert status, speaker flag;
   - an **Affiliations** table: Institution | Role | Primary | Strength;
   - an **Engagement history** table of the last five MSL visits: Date | Channel | MSL;
   - the **Insights** (up to 5, dated, one line each) and **Open questions** (inquiry questions not yet `Responded`);
   - a final **Suggested next scientific topics**, drawn only from insight topics and open questions. Keep it under one page.

## Guidelines
- This is a scientific profile for a medical-affairs conversation. Do not rank the KOL by prescribing volume or sales potential. The medical-commercial firewall applies.
- If an insight or inquiry mentions a possible side effect, tell the user to log an Adverse Event inquiry right away. Do not judge causality.
- Off-label topics appear only as unsolicited requests the KOL already made. Do not suggest raising them.
- Ask before creating or updating any record, such as a visit plan or a task.
- If no rows come back for a section, say no <affiliation, visit, insight or inquiry> data is available to you. Do not invent values.
- If a query fails with "No such column" or "is not supported", that field or object is hidden from you. Rerun the query without that field, or skip that step, and say which data is not available to you. Do not explore metadata or guess other fields.

## Business value
- **The problem:** MSLs spend time before each KOL meeting collecting history from several screens. Context is lost between MSLs.
- **Value lever:** Productivity and engagement quality. One consistent scientific profile makes each exchange more relevant.
- **KPIs to move:** KOL engagement quality (share of MSL visits with a documented insight, from `MedicalInsightAccount`); prep time per KOL meeting; share of open inquiry questions answered before the next meeting.
- **Value math (illustrative):** If 10 MSLs save 15 minutes (assumption) on each of 8 KOL meetings a week (assumption) → about 20 MSL-hours a week back to scientific exchange.
- **Who else benefits:** Medical Director, Medical Information, Key Account Managers (through approved, non-promotional context only).

## Example prompts
- "Give me a KOL profile for Dr. Patel before my call on Thursday."
- "What do we know about this expert, and what have they asked us?"
- "Has anyone from Medical met Dr. Chen recently?"

## Objects used
`Account`, `HealthcareProvider`, `Expert`, `ProviderAffiliation`, `Visit`, `MedicalInsight`, `MedicalInsightAccount`, `MedicalInsightProduct`, `Inquiry`, `InquiryQuestion`
