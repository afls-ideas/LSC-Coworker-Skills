# Skill: Manager: Field Ride-Along Prep

**Name:** Manager: Field Ride-Along Prep

**Persona:** First-line / district sales manager · **Area:** All

**When to use (description, max 255 characters):** Sales manager preparing a ride-along: the rep's planned visits for the day, a short brief per HCP, and what to observe. Use for "prep my ride-along with [rep]", "field day plan", "who are we seeing tomorrow".

## Steps

1. **Rep and day.** Resolve the rep: `SELECT Id, Name FROM User WHERE LastName = '<rep last name>' AND IsActive = true`. Default day is today (`TODAY`); use tomorrow if the user says so. Ask if no day is given.
2. **Planned visits.**
   - `SELECT Id, Account.Name, PlannedVisitStartTime, PlannedVisitEndTime, Status, VisitPriority, Channel, InstructionDescription FROM Visit WHERE OwnerId = '<rep user id>' AND PlannedVisitStartTime = TODAY ORDER BY PlannedVisitStartTime`
   - For another day, replace TODAY with TOMORROW or YESTERDAY, or a date range.
3. **Brief per HCP.** For each account on the day:
   - Target status and last call: `SELECT Account.Name, IsTargetedAccount, LastProviderVisitDate, YearToDatePrvdVisitCount, NextProviderVisitObjective FROM ProviderAcctTerritoryInfo WHERE AccountId IN (<account ids>) AND IsActive = true`
   - Last detailing: `SELECT ProviderVisitAccountId, Product.Name, PrvdVisitPlannedStartTime, IsOffLabel, NextPrvdVisitObjectives FROM ProviderVisitProdDetailing WHERE ProviderVisitAccountId IN (<account ids>) AND PrvdVisitPlannedStartTime <= TODAY ORDER BY PrvdVisitPlannedStartTime DESC LIMIT 30`
   - Past reactions: `SELECT ProviderVisitProductDtlId, MessageText, ReactionType, CapturedReaction FROM ProviderVisitDtlProductMsg WHERE ProviderVisitProductDtlId IN (<detailing ids from the previous query>)`
   - Keep each brief to 3 lines: relationship (last call, frequency), what was discussed, how they reacted.
4. **What to observe.** Choose 3 to 5 observation points from the data, for example opening that references the last objective, use of approved key messages, handling of a Negative reaction, call close with a next-step objective, documentation quality after the call.
5. **Write the ride-along plan.** Start with a one-line summary ("5 calls, 3 targets, 1 first-time target"). Then a timeline table: Time | HCP | Why this call | Last interaction | Watch for. Finish with a "Debrief questions" list (3 items) and a note on what to document afterward.

## Guidelines
- Past reactions and last-visit facts are history. "Recent" means up to today; later rows are planned visits with no reactions yet.
- Observe against approved key messages only (`ProductGuidance.ContentText`). Never write new promotional claims.
- If a prior detailing has `IsOffLabel = true`, note that off-label topics go to Medical via a Medical Inquiry. Possible adverse events are logged right away as an Adverse Event inquiry.
- If no planned visits come back, say the rep has no planned visits that day. Do not invent a schedule.
- This is observation prep, not a performance rating. Ask before creating any record.
- If a query fails with "No such column" or "is not supported", that field or object is hidden from you. Rerun the query without that field, or skip that step, and say which data is not available to you. Do not explore metadata or guess other fields.

## Business value
Reference only; this section is not pasted into Coworker.

- **The problem:** Ride-alongs are often unstructured; the manager arrives without the context for each HCP and gives general feedback.
- **Value lever:** Productivity and field coaching quality; focused observation turns a field day into targeted skill development.
- **KPIs to move:** Ride-along days completed per manager per quarter (`Visit` with the manager as participant, where captured); post-ride-along improvement in Positive reaction share; target reach.
- **Value math (illustrative):** If prep drops from 40 to 10 min per ride-along (assumption) and a manager does 6 a month → 3 hours/month saved.
- **Who else benefits:** The rep (clearer feedback), training coordinator, commercial excellence.

## Example prompts
- "Prep me for a ride-along with Priya tomorrow."
- "Who is Sam seeing today and what should I watch for?"
- "Give me a brief on each HCP on Dan's schedule."

## Objects used
`Visit`, `Account`, `ProviderAcctTerritoryInfo`, `ProviderVisitProdDetailing`, `ProviderVisitDtlProductMsg`, `ProductGuidance`, `User`
