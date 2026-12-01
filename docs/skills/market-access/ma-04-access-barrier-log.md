# Skill: Market Access: Access Barrier Digest

**Name:** Market Access: Access Barrier Digest

**Persona:** Payer Account Manager, Market Access Analyst · **Area:** All

**When to use (description, max 255 characters):** Market Access analyst or payer manager: digest of access barriers by payer (prior auth, denials, step edits) from field insights, cases and benefit-verification outcomes. Use for "access barrier report", "why are claims denied at X".

## Steps

1. **Benefit-verification outcomes by payer (counts only).** `CareBenefitVerifyRequest` is the benefit-verification request; group, never list.
   - `SELECT Payer.Name, Status, COUNT(Id) FROM CareBenefitVerifyRequest WHERE RequestDate >= LAST_N_DAYS:90 GROUP BY Payer.Name, Status ORDER BY COUNT(Id) DESC`
   - Treat `Rejected`-type outcomes as barriers. `StatusReason` cannot be grouped, so do not break outcomes down by reason.
2. **Field insights on access.** Medical insights the field logged that mention coverage barriers.
   - `SELECT Id, CreatedDate, Content, AI_Summary__c, TopicNames FROM MedicalInsight WHERE CreatedDate >= LAST_N_DAYS:90 ORDER BY CreatedDate DESC LIMIT 200`
   - Content cannot be filtered in SOQL, so read the rows and keep only those mentioning prior authorization, step therapy, denial, formulary or not covered.
   - Link to the payer or account: `SELECT MedicalInsightId, Account.Name FROM MedicalInsightAccount WHERE MedicalInsightId IN (<ids from above>)`
3. **Service cases that mention access.**
   - `SELECT Account.Name, Subject, Status, Priority, CreatedDate FROM Case WHERE CreatedDate >= LAST_N_DAYS:90 AND (Subject LIKE '%prior auth%' OR Subject LIKE '%denial%' OR Subject LIKE '%coverage%' OR Subject LIKE '%step therapy%') ORDER BY CreatedDate DESC LIMIT 30`
   - Count by month: `SELECT CALENDAR_MONTH(CreatedDate), COUNT(Id) FROM Case WHERE CreatedDate >= LAST_N_DAYS:180 AND Subject LIKE '%prior auth%' GROUP BY CALENDAR_MONTH(CreatedDate)`
4. **Classify and rank.** Tag every item as Prior authorization, Step therapy, Quantity limit, Not covered or Tier or copay, Verification delay, or Other. Rank by count, and note which payer each tag clusters at.
5. **Write the barrier digest.** One-line verdict ("Prior authorization drives most barriers, concentrated at 2 payers"). Then a table: Payer | Barrier type | BV outcomes | Insights | Cases | Trend (up, flat, down vs the prior 90 days). Then "Top 3 barriers to raise with the payer" with a paraphrased, de-identified quote each, and "Suggested owners" (Market Access, FRM, Medical).

## Guidelines
- Aggregates only. Never include patient names, member numbers, case contacts or free-text that identifies a person. Remove names from any quote.
- If no rows come back, say no <benefit verification / insight / case> data is available to you. Do not invent values. Benefit-verification rows may be hidden from field roles.
- Insights that mention side effects must be logged right away as an Adverse Event inquiry; tell the user, and ask before creating it.
- Off-label questions go to Medical, through a Medical Inquiry. Do not lobby payers or committee members.
- Treat keyword matching as approximate and say so.
- If a query fails with "No such column" or "is not supported", that field or object is hidden from you. Rerun the query without that field, or skip that step, and say which data is not available to you. Do not explore metadata or guess other fields.

## Business value
- **The problem:** Barrier evidence is scattered across field notes, cases and verification results, so payer conversations rely on anecdotes.
- **Value lever:** Access: a quantified, payer-specific barrier list supports formulary and policy asks and speeds fixes.
- **KPIs to move:** BV approval rate by payer (`CareBenefitVerifyRequest.Status`); PA-related cases per month (`Case.Subject`); barrier insights logged per quarter (`MedicalInsight`).
- **Value math (illustrative):** Assume 40 hours per quarter of manual barrier compilation across 3 analysts (assumption); a digest cuts it to 10 hours = 30 hours per quarter saved.
- **Who else benefits:** Field reimbursement managers, hub teams, Medical, brand team.

## Example prompts
- "What access barriers are we seeing by payer this quarter?"
- "Which payers deny the most benefit verifications?"
- "Summarize prior-authorization problems from field insights."

## Objects used
`CareBenefitVerifyRequest`, `MedicalInsight`, `MedicalInsightAccount`, `Case`
