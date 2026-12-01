# Skill: Respiratory: Account Summary

**Name:** Respiratory: Account Summary

**Persona:** Respiratory rep (inhaler or biologic) · **Area:** Respiratory (asthma, COPD)

**When to use (description, max 255 characters):** Respiratory rep: summarise a pulmonology, allergy or primary-care practice for asthma and COPD. Splits inhaler PCP lane from severe-asthma biologic lane, technique and spirometry gaps, step edits, and what to prioritise this season.

## Steps

1. **Find the practice and put each HCP in a lane.** Respiratory is two businesses in one account.
   - `SELECT Id, Name, RecordType.DeveloperName, BillingCity, BillingState FROM Account WHERE Name LIKE '<account name pattern>' AND IsPersonAccount = false LIMIT 10`. Put percent wildcards around the words the user typed.
   - `SELECT AccountId, AccountName, IsPrimary FROM ProviderAffiliation WHERE RelatedAccountId = '<account id>' AND IsActive = true AND IsAccountPersonAccount = true`
   - `SELECT AccountId, Specialty.Name, SpecialtyRole FROM HealthcareProviderSpecialty WHERE AccountId IN (<HCP ids>) AND IsActive = true`
   - **Inhaler lane:** Internal Medicine, Family Medicine and primary-care-role HCPs (volume, formulary and copay driven). **Biologic lane:** Pulmonology and Immunology (allergy) HCPs (patient identification and step therapy). Count each lane.
2. **Pathway signals from insights.**
   - `SELECT Id, Content, CreatedDate FROM MedicalInsight WHERE Id IN (SELECT MedicalInsightId FROM MedicalInsightAccount WHERE AccountId IN (<HCP ids>)) ORDER BY CreatedDate DESC LIMIT 20`
   - Sort the text into: inhaler device and technique, adherence, spirometry or eosinophil testing access, severe-asthma or COPD escalation, biologic prior authorization, rescue-inhaler overuse. Spirometry access is not a field; report it only if text says so.
3. **Payer and step edits.** `SELECT Id, Name, FormularyType, Status FROM Formulary WHERE Status = 'Active'`. In this org it is usually empty; then say no formulary data is available to you and send step-edit and coverage questions to Market Access. Do not name tiers or edits from memory.
4. **Engagement.** `SELECT AccountId, ActualVisitStartTime, Channel FROM Visit WHERE AccountId IN (<HCP ids>) AND Status = 'Completed' AND ActualVisitStartTime <= TODAY ORDER BY ActualVisitStartTime DESC LIMIT 100`, and `SELECT AccountId, IsTargetedAccount, NextProviderVisitDate, NextProviderVisitObjective FROM ProviderAcctTerritoryInfo WHERE AccountId IN (<HCP ids>) AND IsActive = true`. Cycle is 4 to 8 weeks; flag over 56 days.
5. **Apply the season.** Use today's date: December to February is COPD exacerbation season, March to May is spring asthma, September to October is the fall asthma peak, June to August is lower-risk time for training and biologic patient finding. State the season and what it implies for this account's mix of lanes.
6. **Write the account summary.**
   - Line 1: verdict with the season, for example "Winter COPD season: 6 PCPs in the inhaler lane overdue, 2 pulmonologists ready for a biologic discussion".
   - Two-lane table: Lane | HCPs | Overdue | Main barrier from insights | Suggested call focus.
   - Then **Technique and testing gaps**, **Access (or "no formulary data")**, **Calls for the next 2 weeks**.

## Guidelines
- Device technique and training come from approved training material only. Never invent technique claims.
- Biologic eligibility or off-label use questions go to Medical through a Medical Inquiry. Pricing, step edits and contracting go to Market Access.
- Possible adverse events (for example paradoxical bronchospasm, hypersensitivity): log an Adverse Event inquiry right away.
- Quote only approved key messages. Never write new promotional claims. Patient data is aggregate only.
- If no rows come back, say no <insight, formulary or visit> data is available to you. Do not invent values.
- Ask before creating a Task or updating any record.
- If a query fails with "No such column" or "is not supported", that field or object is hidden from you. Rerun the query without that field, or skip that step, and say which data is not available to you. Do not explore metadata or guess other fields.

## Business value
- **The problem:** Reps run an inhaler volume business and a biologic specialist business at the same practice, and tend to treat both the same way.
- **Value lever:** Productivity and timing. Lane-specific calls and seasonal prioritisation put effort where exacerbations and starts occur.
- **KPIs to move:** Overdue targets per lane (Visit, ProviderAcctTerritoryInfo); biologic-lane HCPs with a completed call this quarter; insight themes on technique actioned.
- **Value math (illustrative):** 8 reps x 10 minutes saved per practice x 20 practices a week = about 27 rep-hours a week (assumptions).
- **Who else benefits:** Market Access, MSLs, training team.

## Example prompts
- "Give me a respiratory summary for this pulmonology group."
- "Which of my asthma and COPD targets are overdue this winter?"
- "Who at this practice is a biologic candidate conversation?"

## Objects used
`Account`, `ProviderAffiliation`, `HealthcareProviderSpecialty`, `MedicalInsight`, `MedicalInsightAccount`, `Formulary`, `Visit`, `ProviderAcctTerritoryInfo`
