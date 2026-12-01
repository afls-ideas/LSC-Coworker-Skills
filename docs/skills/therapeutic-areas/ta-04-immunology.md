# Skill: Immunology: Account Summary

**Name:** Immunology: Account Summary

**Persona:** Immunology rep or KAM · **Area:** Immunology (rheumatology, dermatology, GI)

**When to use (description, max 255 characters):** Immunology rep or KAM: summarise a rheum, derm or GI practice. Biologic experience, hub and patient-services use, payer and step-therapy friction, specialty pharmacy, and how HCPs reacted to each key message. Aggregate patient data only.

## Steps

1. **Find the practice and split by specialty.** One immunology account can mix rheumatology, dermatology and GI, and each has its own conversation.
   - `SELECT Id, Name, RecordType.DeveloperName, BillingCity, BillingState FROM Account WHERE Name LIKE '<account name pattern>' AND IsPersonAccount = false LIMIT 10`. Put percent wildcards around the words the user typed.
   - `SELECT AccountId, AccountName, IsPrimary FROM ProviderAffiliation WHERE RelatedAccountId = '<account id>' AND IsActive = true AND IsAccountPersonAccount = true`
   - `SELECT AccountId, Specialty.Name FROM HealthcareProviderSpecialty WHERE AccountId IN (<HCP ids>) AND IsActive = true AND Specialty.Name IN ('Immunology','Dermatology','Gastroenterology')`
   - The org has no Rheumatology specialty value; Immunology is the closest. Say so if the user asks about rheumatologists.
2. **Message reactions, by message.** This is the core of the summary.
   - `SELECT MessageText, ReactionType, CapturedReaction, VisitId FROM ProviderVisitDtlProductMsg WHERE VisitId IN (SELECT Id FROM Visit WHERE AccountId IN (<HCP ids>) AND Status = 'Completed')`
   - For each message count Positive, Neutral and Negative. Quote at most one `CapturedReaction` per message. Flag any message with 2 or more Negative.
3. **Biologic experience and switching signals from insights.**
   - `SELECT Id, Content, CreatedDate FROM MedicalInsight WHERE Id IN (SELECT MedicalInsightId FROM MedicalInsightAccount WHERE AccountId IN (<HCP ids>)) ORDER BY CreatedDate DESC LIMIT 20`
   - Group by: prior biologic or conventional therapy, dose escalation or loss of response, injection training, step therapy or prior authorization, biosimilar pressure, specialty-pharmacy delays.
4. **Hub and payer view (aggregate, only if visible to you).** Patient-services referrals show hub use and payer mix without naming patients.
   - `SELECT LSDO_Enrollment_Status__c, LSDO_BenefitsVerified__c, LSDO_Financial_Assistance_Needed__c, COUNT(Id) c FROM CareProgramEnrollee WHERE LSDO_Referring_Physician__c IN (<HCP ids>) GROUP BY LSDO_Enrollment_Status__c, LSDO_BenefitsVerified__c, LSDO_Financial_Assistance_Needed__c`
   - `SELECT LSDO_Insurance_Provider__c, COUNT(Id) c FROM CareProgramEnrollee WHERE LSDO_Referring_Physician__c IN (<HCP ids>) GROUP BY LSDO_Insurance_Provider__c`
   - Report counts and shares only; mask any count below 5 as "fewer than 5". Read "Benefits Verification" or "Financial Assistance" volume as the step-therapy and affordability friction proxy.
5. **Formulary status.** `SELECT Id, Name, FormularyType, Status FROM Formulary WHERE Status = 'Active'` is usually empty. If it is, say no formulary data is available to you and do not guess biosimilar-first or step edits; send the question to Market Access.
6. **Write the account summary.**
   - Line 1: verdict, for example "Experienced biologic practice, step therapy is the barrier, one message underperforming".
   - Table: Message | Positive | Neutral | Negative | Voice of the HCP.
   - Blocks: **Biologic experience**, **Access friction (aggregate)**, **Hub use**, **Recommended focus** (one conversation per specialty).

## Guidelines
- Never show patient names, ids, birth dates or member ids. Only grouped counts.
- JAK-class products carry boxed warnings; any safety discussion must stay within approved messages, and questions go to Medical. Possible adverse events: log an Adverse Event inquiry right away.
- Pricing, rebates and contract status belong to Market Access. Off-label questions go to Medical through a Medical Inquiry.
- Only quote approved key messages (ProductGuidance). Never write new promotional claims.
- If no rows come back, say no <reaction, insight or patient-services> data is available to you. Do not invent values.
- Ask before creating a Task or updating any record.
- If a query fails with "No such column" or "is not supported", that field or object is hidden from you. Rerun the query without that field, or skip that step, and say which data is not available to you. Do not explore metadata or guess other fields.

## Business value
- **The problem:** Immunology reps fight step therapy and switching, yet message reactions, hub friction and insights sit in different places.
- **Value lever:** Access and revenue. Seeing which message lands, and where benefits verification stalls, focuses the call on the barrier.
- **KPIs to move:** Negative reaction share per key message (ProviderVisitDtlProductMsg); referrals stuck in Benefits Verification (CareProgramEnrollee aggregate); time from referral to Ongoing Support.
- **Value math (illustrative):** 12 reps x 8 practices x 15 minutes saved per prep x 4 per month = 96 rep-hours a month (assumptions).
- **Who else benefits:** Market Access, patient-services hub, brand team (message feedback).

## Example prompts
- "Summarize this rheumatology practice for me."
- "Which key messages are getting negative reactions at Del Sol Clinic?"
- "Where are referrals stuck in benefits verification for my practices?"

## Objects used
`Account`, `ProviderAffiliation`, `HealthcareProviderSpecialty`, `ProviderVisitDtlProductMsg`, `MedicalInsight`, `MedicalInsightAccount`, `CareProgramEnrollee`, `Formulary`
