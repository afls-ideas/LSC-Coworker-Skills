# Skill: Manager: Rep Coaching Brief

**Name:** Manager: Rep Coaching Brief

**Persona:** First-line / district sales manager · **Area:** All

**When to use (description, max 255 characters):** Sales manager coaching one rep: call mix, key-message reactions, off-label flags, overdue targets, and three coaching points. Use for "coach [rep]", "prep my coaching session", "how is [rep] detailing", "rep performance review".

## Steps

1. **Identify the rep and period.** Resolve the rep's user id from the name: `SELECT Id, Name FROM User WHERE LastName = '<rep last name>' AND IsActive = true`. Default period is the last 30 days (`LAST_N_DAYS:30`). Confirm the rep is on my team (see the territory lookup in the team activity snapshot skill).
2. **Call mix.**
   - `SELECT Channel, Call_type__c, COUNT(Id) calls FROM Visit WHERE OwnerId = '<rep user id>' AND Status = 'Completed' AND ActualVisitStartTime = LAST_N_DAYS:30 GROUP BY Channel, Call_type__c`
   - Product focus: `SELECT Product.Name, COUNT(Id) detailings FROM ProviderVisitProdDetailing WHERE Visit.OwnerId = '<rep user id>' AND ProviderVisitStatus = 'Completed' AND PrvdVisitPlannedStartTime = LAST_N_DAYS:30 GROUP BY Product.Name`
   - Compare to the team average for the same period when asked.
3. **Message reactions.** Reactions come from `ProviderVisitDtlProductMsg` (UI label *Provider Visit Detailing Product Message*).
   - `SELECT ReactionType, COUNT(Id) n FROM ProviderVisitDtlProductMsg WHERE Visit.OwnerId = '<rep user id>' AND Visit.ActualVisitStartTime = LAST_N_DAYS:30 GROUP BY ReactionType`
   - By message: `SELECT MessageText, ReactionType, COUNT(Id) n FROM ProviderVisitDtlProductMsg WHERE Visit.OwnerId = '<rep user id>' AND Visit.ActualVisitStartTime = LAST_N_DAYS:30 GROUP BY MessageText, ReactionType`
   - Note where the rep's Negative share exceeds the team's, and which messages are rarely used.
4. **Off-label flags.** `SELECT Id, Product.Name, ProviderVisitAccount.Name, PrvdVisitPlannedStartTime, AdditionalInformation FROM ProviderVisitProdDetailing WHERE Visit.OwnerId = '<rep user id>' AND IsOffLabel = true AND PrvdVisitPlannedStartTime = LAST_N_DAYS:30`
   - Report the count and dates neutrally. Do not characterise intent.
5. **Overdue targets.** Targets come from the rep's territory alignment, not OwnerId.
   - `SELECT Account.Name, LastProviderVisitDate, YearToDatePrvdVisitCount, NextProviderVisitDate FROM ProviderAcctTerritoryInfo WHERE IsTargetedAccount = true AND IsActive = true AND Territory2Id IN (<rep territory ids>) AND (LastProviderVisitDate < LAST_N_DAYS:60 OR LastProviderVisitDate = null) ORDER BY LastProviderVisitDate ASC NULLS FIRST LIMIT 20`
   - Rep territory ids: `SELECT Territory2Id FROM UserTerritory2Association WHERE UserId = '<rep user id>' AND IsActive = true`
6. **Write the coaching brief.** One-line verdict first. Then: (a) a small table Metric | Rep | Team average; (b) reaction mix and the two messages to rehearse; (c) off-label count; (d) top 5 overdue targets; (e) **three coaching points**, each as Observation | Why it matters | Suggested practice. Keep to one page.

## Guidelines
- Never write new promotional claims. When suggesting message practice, quote only approved text from `ProductGuidance.ContentText`.
- Off-label flags: remind the manager that off-label questions go to Medical through a Medical Inquiry. Do not coach the rep to answer them.
- If the rep may have heard an adverse event, tell the manager it must be logged right away as an Adverse Event inquiry.
- If fewer than 5 completed calls exist in the period, say the sample is too small for reaction conclusions.
- Use aggregates and HCP names only as needed; no patient-identifiable data.
- This is a coaching aid, not a performance rating. Ask before creating any task or record.
- If a query fails with "No such column" or "is not supported", that field or object is hidden from you. Rerun the query without that field, or skip that step, and say which data is not available to you. Do not explore metadata or guess other fields.

## Business value
Reference only; this section is not pasted into Coworker.

- **The problem:** Coaching depends on the manager's memory and a few ride-alongs, so feedback is generic and late.
- **Value lever:** Rep productivity and message quality; evidence-based coaching shortens time to improvement.
- **KPIs to move:** Positive-reaction share of key messages (`ReactionType`); target reach (`LastProviderVisitDate` within 60 days); off-label flag rate per 100 detailings.
- **Value math (illustrative):** If a manager spends 30 min less preparing each of 8 coaching sessions a month (assumption) → 4 hours/month saved per manager, redirected to field time.
- **Who else benefits:** Training coordinator, commercial excellence lead, compliance.

## Example prompts
- "Prepare a coaching brief for Sam Lee."
- "How is my rep detailing and how are doctors reacting?"
- "Which targets has Maria not seen in 60 days?"
- "Any off-label flags for my rep this month?"

## Objects used
`Visit`, `ProviderVisitProdDetailing`, `ProviderVisitDtlProductMsg`, `ProviderAcctTerritoryInfo`, `UserTerritory2Association`, `ProductGuidance`, `User`
