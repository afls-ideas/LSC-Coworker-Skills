# Skill: Oncology: Account Summary

**Name:** Oncology: Account Summary

**Persona:** Oncology sales rep or KAM · **Area:** Oncology (solid tumor)

**When to use (description, max 255 characters):** Oncology rep or KAM: summarise a cancer center or oncology practice before a call. Who shapes pathway and tumor-board decisions, biomarker testing and line-of-therapy themes, buy-and-bill vs oral channel, call cadence. Not for heme or cell therapy.

## Steps

1. **Find the account and its oncologists.** The organisation is a business Account; oncologists are Person Accounts linked by `ProviderAffiliation`.
   - `SELECT Id, Name, RecordType.DeveloperName, BillingCity, BillingState FROM Account WHERE Name LIKE '<account name pattern>' AND IsPersonAccount = false LIMIT 10`. Put percent wildcards around the words the user typed.
   - `SELECT AccountId, AccountName, Role, IsPrimary, AffiliationStrengthType, InfluenceType FROM ProviderAffiliation WHERE RelatedAccountId = '<org account id>' AND IsActive = true AND IsAccountPersonAccount = true`
   - `SELECT AccountId, Specialty.Name, IsPrimarySpecialty FROM HealthcareProviderSpecialty WHERE AccountId IN (<HCP ids from step 1>) AND IsActive = true AND Specialty.Name = 'Oncology'`
   - Keep only HCPs with an Oncology specialty. Everyone else at the account (surgeons, pathology, pharmacy) is context, not a prescriber.
2. **Map who shapes the pathway.** Pathway and tumor-board decisions are made by a few people, not the whole department.
   - Rank oncologists by `AffiliationStrengthType` (High first), then `IsPrimary = true`, then `InfluenceType` (Bidirectional or Unidirectional means they influence peers).
   - Find peer links: `SELECT AccountId, AccountName, RelatedAccountId, RelatedAccountName, Role, InfluenceType FROM ProviderAffiliation WHERE AccountId IN (<oncologist ids>) AND RelatedAccountId IN (<oncologist ids>) AND IsActive = true`. Say "likely pathway influencer" only when an oncologist has High strength plus at least one peer link. Never state committee membership as fact. LSC does not store it.
3. **Read the clinical themes from insights.** Biomarker testing, line of therapy, pathway or compendium status, toxicity management and referral leakage are all captured as free text.
   - `SELECT Id, Content, TopicNames, CreatedDate FROM MedicalInsight WHERE Id IN (SELECT MedicalInsightId FROM MedicalInsightAccount WHERE AccountId IN (<oncologist ids>)) ORDER BY CreatedDate DESC LIMIT 20`
   - Content is a long text field and cannot be filtered in SOQL, so read it and group it yourself under: biomarker or testing turnaround, line of therapy, pathway status, safety or toxicity, access or reimbursement.
4. **Engagement and cadence.** Oncology targets are seen about every 2 to 4 weeks.
   - `SELECT AccountId, ActualVisitStartTime, Channel, Call_type__c FROM Visit WHERE AccountId IN (<oncologist ids>) AND Status = 'Completed' AND ActualVisitStartTime <= TODAY ORDER BY ActualVisitStartTime DESC LIMIT 100`
   - `SELECT AccountId, IsTargetedAccount, YearToDatePrvdVisitCount, NextProviderVisitDate, NextProviderVisitObjective FROM ProviderAcctTerritoryInfo WHERE AccountId IN (<oncologist ids>) AND IsActive = true`
   - Flag an oncologist as "overdue" when the last completed visit is more than 28 days ago.
5. **Message reactions.** `SELECT ProviderVisitProductDtlId, MessageText, ReactionType, CapturedReaction FROM ProviderVisitDtlProductMsg WHERE VisitId IN (SELECT Id FROM Visit WHERE AccountId IN (<oncologist ids>) AND Status = 'Completed')`. Count Positive, Neutral and Negative per message. Quote the HCP's words only from `CapturedReaction`.
6. **Write the account summary.** One page.
   - Line 1: verdict, for example "Pathway-led center, 3 prescribers, 1 overdue, testing delay is the open issue".
   - Table: Oncologist | Strength | Influence | Last visit | Days since | Next objective.
   - Then four short blocks: **Pathway and influence**, **Biomarker and line-of-therapy themes**, **Message reactions**, **Suggested next step** (one action tied to the insight).
   - Close with "What LSC cannot tell you here": ASP, claims and pathway listing are not in LSC; ask the rep or Market Access.

## Guidelines
- Oncology is buy-and-bill (medical benefit) for infusions and specialty pharmacy for oral agents. LSC holds no channel field, so state the channel only when an insight or the rep says so.
- Off-label or unapproved-use questions go to Medical through a Medical Inquiry. Pricing, ASP and contracting go to Market Access.
- Any possible adverse event mentioned in an insight or note: tell the user to log an Adverse Event inquiry right away.
- Do not lobby tumor-board or P&T members. Only quote approved key messages. Never write new promotional claims.
- If no rows come back for a step, say no <affiliation, insight or visit> data is available to you. Do not invent values.
- Ask before creating a Task or updating any record.
- If a query fails with "No such column" or "is not supported", that field or object is hidden from you. Rerun the query without that field, or skip that step, and say which data is not available to you. Do not explore metadata or guess other fields.

## Business value
- **The problem:** Oncology reps carry 40 to 80 prescribers, each call is a scientific discussion, and account context is spread across notes, insights and org charts.
- **Value lever:** Productivity and access. A rep who knows the pathway influencer and the testing bottleneck spends the next call on the real barrier.
- **KPIs to move:** Calls to pathway influencers per month (Visit joined to ProviderAffiliation); share of targets seen within 28 days (ProviderAcctTerritoryInfo); insights actioned within 14 days (MedicalInsight vs Task).
- **Value math (illustrative):** 10 reps x 15 accounts x 10 minutes saved per call prep x 20 calls a month = about 500 rep-hours a month (all numbers are assumptions).
- **Who else benefits:** KAMs, MSLs (insights), Market Access.

## Example prompts
- "Give me an oncology account summary for Santa Clarita Hospital."
- "Who drives pathway decisions at this cancer center?"
- "Which oncologists at this account am I overdue to see?"
- "What biomarker testing issues came up at this practice?"

## Objects used
`Account`, `ProviderAffiliation`, `HealthcareProviderSpecialty`, `MedicalInsight`, `MedicalInsightAccount`, `Visit`, `ProviderAcctTerritoryInfo`, `ProviderVisitDtlProductMsg`
