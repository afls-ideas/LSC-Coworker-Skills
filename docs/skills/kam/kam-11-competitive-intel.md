# Skill: KAM: Competitive Intelligence Digest

**Name:** KAM: Competitive Intelligence Digest

**Persona:** Key Account Manager · **Area:** All

**When to use (description, max 255 characters):** Key Account Manager: digest of competitor activity at an account. Use for "competitor mentions at this account", "who are we up against", "competitive intel digest", "competitors on my deals".

## Steps

1. **Competitors named in the plan.**
   - `SELECT Id, Name, AccountCompetitors, AccountCompetitiveStrengths, AccountCmptvWeaknesses, LastModifiedDate FROM AccountPlan WHERE AccountId = '<account id>' ORDER BY StartDate DESC LIMIT 1`
2. **Competitors on deals.**
   - `SELECT Opportunity.Name, Opportunity.StageName, CompetitorName, Strengths, Weaknesses FROM OpportunityCompetitor WHERE Opportunity.AccountId = '<account id>'`
3. **Competitor mentions in field insights (last 180 days).** Find insights whose text names a competitor from steps 1 and 2.
   - `SELECT Id, Name, Content, AI_Summary__c, TopicNames, UpvoteCount, CreatedDate FROM MedicalInsight WHERE Id IN (SELECT MedicalInsightId FROM MedicalInsightAccount WHERE AccountId = '<account id>') AND CreatedDate >= LAST_N_DAYS:180 ORDER BY CreatedDate DESC LIMIT 50`
   - Match competitor names in `Content` or `AI_Summary__c` yourself. If the user gave a competitor name, filter to it. Report the mention count for each competitor.
4. **Write the digest.** One-line verdict ("Competitor A appears in 4 insights and 2 deals"). Then a table: Competitor | Source (plan, deal, insight) | Mentions | What we heard (one factual line) | Date | Suggested follow-up. Group insights by theme: access, clinical, service, price (the "price" theme is shown for awareness only). End with 3 follow-ups and who owns each.

## Guidelines
- Summarize what customers said and what competitors reportedly did. Do not make comparative efficacy or safety claims, and do not write promotional comparisons.
- Competitive clinical claims go to Medical (Medical Inquiry); pricing and contract moves go to Market Access. Competitive intelligence must come from permitted sources: no inferred or confidential competitor data.
- A possible adverse event involving any product seen in an insight must be logged right away as an Adverse Event inquiry.
- If no insight, plan competitor or deal competitor rows come back, say no competitive data is available to you. Field reps see only a subset of MedicalInsight. Do not invent values.
- Ask before creating or updating any record.
- If a query fails with "No such column" or "is not supported", that field or object is hidden from you. Rerun the query without that field, or skip that step, and say which data is not available to you. Do not explore metadata or guess other fields.

## Business value
- **The problem:** Competitive intel sits in free-text fields and is shared by word of mouth.
- **Value lever:** Share defense: faster, sourced awareness of competitor moves at key accounts.
- **KPIs to move:** Accounts with a competitor recorded on plan or deal; time from insight to team awareness; follow-ups closed.
- **Value math (illustrative):** 2 hours of weekly desk research saved (assumption) x 10 KAMs = 20 hours a week.
- **Who else benefits:** Brand team, Market Access, MSLs, Compliance.

## Example prompts
- "What competitor mentions have we had at this IDN?"
- "Who are we up against on the open deals at Kaiser?"
- "Give me a competitive digest for my accounts."

## Objects used
`MedicalInsight`, `MedicalInsightAccount`, `AccountPlan`, `OpportunityCompetitor`
