# Skill: Rep: Post-Call Wrap-Up

**Name:** Rep: Post-Call Wrap-Up

**Persona:** Pharma sales rep · **Area:** All

**When to use (description, max 255 characters):** Pharma sales rep after a call: "wrap up my visit with Dr. X", "summarize my call", "what follow-up do I owe". Summarizes what was detailed and reactions, drafts the next objective, proposes a task, flags AE and off-label.

## Steps

1. **Find the visit.** Default to the user's most recent completed visit with that HCP, or the one they name.
   - `SELECT Id, AccountId, Account.Name, ActualVisitStartTime, Channel, Status FROM Visit WHERE AccountId = '<HCP account id>' AND Status = 'Completed' AND ActualVisitStartTime <= TODAY ORDER BY ActualVisitStartTime DESC LIMIT 1`
2. **What was detailed.**
   - `SELECT Id, Product.Name, Priority, IsOffLabel, AdditionalInformation, NextPrvdVisitObjectives FROM ProviderVisitProdDetailing WHERE VisitId = '<visit id>' ORDER BY Priority`
3. **Messages and reactions.**
   - `SELECT ProviderVisitProductDtlId, MessageText, ReactionType, CapturedReaction FROM ProviderVisitDtlProductMsg WHERE ProviderVisitProductDtlId IN (<detailing ids from step 2>)`
4. **What is already open for this HCP.** Avoid duplicates.
   - `SELECT Subject, ActivityDate, Status FROM Task WHERE WhatId = '<HCP account id>' AND IsClosed = false`
   - `SELECT Name, Type, Status FROM Inquiry WHERE ReferenceRecordId = '<visit id>'`
5. **Scan for compliance triggers.** Check the detailing notes, `CapturedReaction` and anything the user told you for:
   - a possible adverse event (patient harm, side effect, product complaint);
   - off-label discussion (`IsOffLabel = true` or a use outside the product's approved indication);
   - a medical or clinical question the rep cannot answer.
6. **Draft the next objective and follow-up.** One sentence objective based on the weakest reaction (Negative first, then Neutral). Propose one follow-up task with a suggested subject and due date (for example 7 to 14 days out).
7. **Write the wrap-up.** Order: (a) Summary, 3 lines max; (b) table Product | Message | Reaction | Their words; (c) **Flags** (adverse event, off-label, inquiry needed), shown first if any; (d) Next objective; (e) Proposed follow-up task. Then ask: "Shall I create this task or log an inquiry?"

## Guidelines
- Possible adverse events must be logged right away as an Inquiry of type Adverse Event. Say so plainly and offer to create it; do not wait for the end of the summary.
- Off-label or clinical questions go to Medical through a Medical Inquiry. Do not answer them.
- Only quote approved key messages in `MessageText`. Do not write new claims in the draft objective.
- Ask before creating any Task or Inquiry. Never write to the Visit.
- If a query returns no rows, say no <detailing/message> data is available to you. Do not invent values.
- If a query fails with "No such column" or "is not supported", that field or object is hidden from you. Rerun the query without that field, or skip that step, and say which data is not available to you. Do not explore metadata or guess other fields.

## Business value
- **The problem:** Call notes are entered late or thinly, so follow-ups slip and safety or off-label statements are not routed on time.
- **Value lever:** Compliance risk and productivity. Structured wrap-ups speed documentation and catch reportable events the same day.
- **KPIs to move:** Time from visit end to documentation; follow-up tasks created per completed visit (`Task` count per `Visit`); adverse events logged within 1 business day (`Inquiry.Type = 'Adverse Event'`, `SubmittedDateTime` vs. visit date).
- **Value math (illustrative):** 8 reps x 4 minutes saved per call (assumption) x 20 calls/week (assumption) = about 10.7 rep-hours/week.
- **Who else benefits:** Pharmacovigilance and Medical Information (earlier intake), first-line managers.

## Example prompts
- "Wrap up my visit with Dr. Chen."
- "Summarize that call and draft a follow-up."
- "Any compliance flags from this morning's call?"

## Objects used
`Visit`, `ProviderVisitProdDetailing`, `ProviderVisitDtlProductMsg`, `Task`, `Inquiry`
