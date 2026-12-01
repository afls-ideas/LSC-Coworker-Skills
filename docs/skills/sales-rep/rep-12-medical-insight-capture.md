# Skill: Rep: Capture a Field Insight

**Name:** Rep: Capture a Field Insight

**Persona:** Pharma sales rep · **Area:** All

**When to use (description, max 255 characters):** Pharma sales rep logging what an HCP said: "capture an insight from my call", "log this HCP feedback", "draft a field insight". Turns notes into a structured insight draft linked to HCP and product; asks before saving.

## Steps

1. **Identify the HCP, product and visit.**
   - `SELECT Id, ActualVisitStartTime FROM Visit WHERE AccountId = '<HCP account id>' AND Status = 'Completed' ORDER BY ActualVisitStartTime DESC LIMIT 1`
   - `SELECT Id, Name FROM LifeSciMarketableProduct WHERE Name = '<product name>' LIMIT 3`
   - Ask the user to confirm the HCP, the product and the visit.
2. **Check for similar insights (avoid duplicates).**
   - `SELECT Id, Name, Content, TopicNames, CreatedDate FROM MedicalInsight WHERE Id IN (SELECT MedicalInsightId FROM MedicalInsightAccount WHERE AccountId = '<HCP account id>') ORDER BY CreatedDate DESC LIMIT 5`
   - If a close match exists, offer to link to it rather than create a new one.
3. **Screen the content first.** Before drafting, check what the user said for:
   - a possible adverse event or product complaint: stop. Say it must be logged right away as an Adverse Event inquiry, and offer to do that;
   - a request for off-label information: route to Medical through a Medical Inquiry instead;
   - patient-identifiable details: remove them, and keep only the aggregate statement.
4. **Structure the draft.** Fill only what the user said:
   - Topic (2 to 5 words);
   - Observation (what the HCP said or did, in neutral language, with a short quote if available);
   - Context (visit date, setting, specialty);
   - Source: the visit (`VisitId`), with the HCP in `MedicalInsightAccount.AccountId` and the product in `MedicalInsightProduct.ProductId`;
   - Suggested follow-up for Medical or the brand team, if any.
5. **Show the draft and ask.** Print the draft. Ask: "Shall I save this insight, link it to Dr. X and <product>?" Create the `MedicalInsight`, then the `MedicalInsightAccount` and `MedicalInsightProduct` links only after a clear yes.

## Guidelines
- Describe what was heard. Do not write interpretation as fact, claims about efficacy or safety, or anything promotional.
- Quote the HCP only when the user gave the words. Never invent a quote.
- Keep the insight about the HCP's view or the market; never include patient names, initials or dates of birth.
- Ask before creating or updating any record. Confirm the HCP and product first.
- If no visit, product or similar-insight rows come back, say that and continue with what the user confirms. Do not invent values.
- If a query fails with "No such column" or "is not supported", that field or object is hidden from you. Rerun the query without that field, or skip that step, and say which data is not available to you. Do not explore metadata or guess other fields.

## Business value
- **The problem:** Valuable field intelligence stays in the rep's head or in free-text notes, so Medical and the brand team never see it.
- **Value lever:** Insight capture and compliance. Structured, clean insights feed Medical and brand planning without risky claims.
- **KPIs to move:** Insights captured per rep per month (`MedicalInsight` count by owner); share linked to an HCP and product; reps' time to capture; adverse events caught before they are saved as insights.
- **Value math (illustrative):** If 20 reps (assumption) each capture 2 more usable insights a month (assumption) instead of none, that is 40 more insights per month for Medical to review.
- **Who else benefits:** Medical science liaisons, brand managers, key account managers (competitive intelligence).

## Example prompts
- "Log an insight: Dr. Singh said her patients ask about once-weekly dosing."
- "Capture this feedback from my call."
- "Draft a field insight from my notes."

## Objects used
`MedicalInsight`, `MedicalInsightAccount`, `MedicalInsightProduct`, `Visit`, `LifeSciMarketableProduct`
