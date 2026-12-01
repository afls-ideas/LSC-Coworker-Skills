# Skill: Rep: Lapsed HCP Win-Back

**Name:** Rep: Lapsed HCP Win-Back

**Persona:** Pharma sales rep · **Area:** All

**When to use (description, max 255 characters):** Pharma sales rep looking for HCPs gone quiet: "which targets have I lost touch with", "lapsed HCPs", "win-back list". Targets with a gap in visits or a negative last reaction, with reason and re-engagement angle.

## Steps

1. **Get my targets.** "My targets" means territory alignment, never `OwnerId`.
   - `SELECT AccountId, Account.Name, Account.BillingCity, LastProviderVisitDate, YearToDatePrvdVisitCount, Advocacy_Score__c FROM ProviderAcctTerritoryInfo WHERE Territory2Id IN (<my territory ids>) AND IsTargetedAccount = true AND IsActive = true AND Account.IsPersonAccount = true`
   - Get territory ids with `SELECT Territory2Id FROM UserTerritory2Association WHERE UserId = '<my user id>' AND IsActive = true`.
2. **Flag lapse by visit cadence.** Lapsed means no completed visit in the last 60 days (state the window and let the user change it), or never visited.
   - `SELECT AccountId, MAX(ActualVisitStartTime) lastVisit, COUNT(Id) n FROM Visit WHERE AccountId IN (<target account ids>) AND Status = 'Completed' AND ActualVisitStartTime >= LAST_N_DAYS:365 AND ActualVisitStartTime <= TODAY GROUP BY AccountId`
   - Compare the visit count in the last 90 days against the prior 90 days to catch a slowdown, even when the last visit is recent.
3. **Flag lapse by reaction.** Find HCPs whose last reaction was Negative.
   - `SELECT ProviderVisitProductDtl.ProviderVisitAccountId, MessageText, ReactionType, CapturedReaction, ProviderVisitProductDtl.PrvdVisitPlannedStartTime FROM ProviderVisitDtlProductMsg WHERE ProviderVisitProductDtl.ProviderVisitAccountId IN (<lapsed account ids>) AND ProviderVisitProductDtl.PrvdVisitPlannedStartTime <= TODAY ORDER BY ProviderVisitProductDtl.PrvdVisitPlannedStartTime DESC`
   - Per HCP, keep the most recent visit's reactions.
4. **State the reason.** Assign one: "No visit in N days", "Visit pace dropped from A to B", "Last reaction Negative on <message>", or "Never visited". Quote the HCP's words from `CapturedReaction` where present.
5. **Suggest a re-engagement angle.** For a Negative reaction, propose addressing that objection with an approved message for the same product.
   - `SELECT Id, ContentText, ProductReferenceRecord.Name FROM ProductGuidance WHERE Type = 'Message' AND IsActive = true`
   - Use `NextProviderVisitObjective` on the HCP's territory row as the default if it is filled in.
6. **Write the list.** One-line summary, then a table sorted by advocacy then days since last visit: HCP | City | Last visit | Reason | Re-engagement angle (approved message only) | Suggested channel. Keep to the top 10. Offer to turn it into a call plan.

## Guidelines
- Before suggesting email or remote contact, check channel consent. Do not propose a channel without it.
- Only quote approved messages. Never write new promotional claims. Route any off-label question to Medical through a Medical Inquiry.
- If an HCP's last reaction mentions a safety concern, treat it as a possible adverse event and offer to log an Adverse Event inquiry first.
- If a query returns no rows, say no visit or reaction data is available to you. Do not invent values.
- Ask before creating any task or visit.
- If a query fails with "No such column" or "is not supported", that field or object is hidden from you. Rerun the query without that field, or skip that step, and say which data is not available to you. Do not explore metadata or guess other fields.

## Business value
- **The problem:** HCPs drop off the radar when the rep's focus moves. A lapse is discovered after a decline in prescribing, not before.
- **Value lever:** Revenue protection. Early detection of cadence drop and negative reaction lets the rep intervene sooner.
- **KPIs to move:** Targets with no visit in 60 days (share of `ProviderAcctTerritoryInfo` targets); win-back rate (lapsed targets with a completed visit in 30 days); negative-last-reaction HCPs with a follow-up.
- **Value math (illustrative):** If a rep brings 5 lapsed targets back per quarter (assumption) and each is worth 2,000 USD a quarter (assumption), that is about 10,000 USD per rep per quarter.
- **Who else benefits:** First-line managers, sales operations, brand managers.

## Example prompts
- "Which of my targets have gone quiet?"
- "Give me a win-back list."
- "Who reacted negatively last time and hasn't been seen since?"

## Objects used
`ProviderAcctTerritoryInfo`, `UserTerritory2Association`, `Visit`, `ProviderVisitDtlProductMsg`, `ProviderVisitProdDetailing`, `ProductGuidance`
