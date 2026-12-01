# Skill: KAM: SWOT and Political Analysis Refresh

**Name:** KAM: SWOT and Political Analysis Refresh

**Persona:** Key Account Manager · **Area:** All

**When to use (description, max 255 characters):** Key Account Manager: draft updates to an account plan's SWOT and PESTLE text from recent insights and deals. Use for "refresh my SWOT", "update the political analysis", "draft plan text from recent activity".

## Steps

1. **Read the current text.**
   - `SELECT Id, Name, AccountId, RelationshipStrengths, RelationshipWeaknesses, RelationshipOpportunities, RelationshipThreats, AccountCompetitiveStrengths, AccountCmptvWeaknesses, PoliticalAnalysisInfo, EconomicalAnalysisInfo, SocialAnalysisInfo, TechnologicalAnalysisInfo, LegalAnalysisInfo, EnvironmentalAnalysisInfo, LastModifiedDate FROM AccountPlan WHERE AccountId = '<account id>' AND Status = 'Active' LIMIT 1`
   - Note which fields are blank or not updated in 90 days. Strengths, Weaknesses, Opportunities, Threats map to the four `Relationship*` fields.
2. **Gather evidence from the last 90 days.**
   - Insights linked to this account (Medical Insight Account): `SELECT Id, Name, Content, AI_Summary__c, TopicNames, UpvoteCount, CreatedDate FROM MedicalInsight WHERE Id IN (SELECT MedicalInsightId FROM MedicalInsightAccount WHERE AccountId = '<account id>') AND CreatedDate >= LAST_N_DAYS:90 ORDER BY UpvoteCount DESC LIMIT 20`
   - Deals: `SELECT Name, StageName, Amount, CloseDate, NextStep, IsClosed, IsWon FROM Opportunity WHERE AccountId = '<account id>' AND (IsClosed = false OR CloseDate >= LAST_N_DAYS:90) ORDER BY CloseDate LIMIT 25`
3. **Draft, tied to evidence.** For each section propose 2 to 4 bullets. Each bullet cites its source in brackets, for example "[Insight, 12 Oct]" or "[Opportunity: renewal slipped twice]". A bullet without a source is not allowed. Political, Economic, Legal and the other PESTLE fields take only what the evidence supports; leave a field "no new evidence" rather than guess.
4. **Show a draft and ask.** Present current text next to proposed text, field by field, then ask: "Do you want me to update the Account Plan with these fields?" Update only after an explicit yes, and only the fields approved.
5. **Write the output.** One-line summary of what changed. Then a table: Field | Current (first 150 characters) | Proposed | Evidence. Then the approval question.

## Guidelines
- Never write promotional claims or product efficacy statements into the plan. Use facts about the account, its stakeholders and its environment.
- Insight content may mention clinicians; keep patient-identifiable detail out of the draft entirely.
- Off-label topics seen in insights are noted neutrally and routed to Medical via a Medical Inquiry. Pricing and contracting themes are routed to Market Access.
- A field rep sees only a subset of MedicalInsight and AccountPlan. If no rows come back, say no insight or plan data is available to you. Do not invent values.
- Ask before creating or updating any record. Never overwrite text; propose an append or a replacement and let the user choose.
- If a query fails with "No such column" or "is not supported", that field or object is hidden from you. Rerun the query without that field, or skip that step, and say which data is not available to you. Do not explore metadata or guess other fields.

## Business value
- **The problem:** SWOT and PESTLE fields are filled in once and never revisited, so plans do not reflect what the team has learned.
- **Value lever:** Productivity and plan quality: drafting from evidence saves editing time and keeps the plan decision-grade.
- **KPIs to move:** Plans whose SWOT was modified in 90 days (`AccountPlan.LastModifiedDate`); blank SWOT fields.
- **Value math (illustrative):** 30 min saved per refresh (assumption) x 4 refreshes a year x 10 KAMs x 8 accounts = 160 hours a year.
- **Who else benefits:** MSLs, Market Access, sales leadership.

## Example prompts
- "Refresh the SWOT for my Providence plan from recent activity."
- "Draft an update to the political analysis for this health system."
- "What new threats should I add to the plan?"

## Objects used
`AccountPlan`, `MedicalInsight`, `MedicalInsightAccount`, `Opportunity`
