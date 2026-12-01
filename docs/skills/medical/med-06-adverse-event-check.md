# Skill: Compliance: Adverse Event Reporting Check

**Name:** Compliance: Adverse Event Reporting Check

**Persona:** Compliance Officer / Pharmacovigilance liaison · **Area:** All

**When to use (description, max 255 characters):** Compliance check that visits, insights and inquiries mentioning side effects or adverse events each have an Adverse Event inquiry logged. Use for "AE reconciliation", "unreported adverse events", "side effect mentions".

## Steps

1. **Fix the window.** Default: last 30 days up to today. Say the window in the answer.
2. **List the Adverse Event inquiries already logged.** These are `Inquiry` rows with `Type = 'Adverse Event'` (record type `LSDO_Adverse_Event`).
   - `SELECT Id, Name, Status, SubmittedDateTime, CreatedDate, ReferenceRecordId, AccountId, Account.Name, InquiryChannelType FROM Inquiry WHERE Type = 'Adverse Event' AND CreatedDate >= LAST_N_DAYS:30`
   - `ReferenceRecordId` is the visit the inquiry came from.
3. **Find free text that mentions a possible adverse event.** Long-text fields cannot be filtered in SOQL, so pull the recent rows and read the text yourself. Look for: side effect, adverse, reaction, rash, nausea, hospitalised, allergic, stopped or discontinued, overdose, death, pregnancy, injection site.
   - Visit notes: `SELECT Id, AccountId, Account.Name, Owner.Name, ActualVisitStartTime, StatusRemarks FROM Visit WHERE ActualVisitStartTime >= LAST_N_DAYS:30 AND StatusRemarks != null ORDER BY ActualVisitStartTime DESC LIMIT 200`
   - Detailing notes: `SELECT Id, VisitId, ProviderVisitAccountId, PrvdVisitPlannedStartTime, AdditionalInformation FROM ProviderVisitProdDetailing WHERE PrvdVisitPlannedStartTime >= LAST_N_DAYS:30 AND PrvdVisitPlannedStartTime <= TODAY ORDER BY PrvdVisitPlannedStartTime DESC LIMIT 200`
   - Insights: `SELECT Id, VisitId, Content, AI_Summary__c, CreatedDate FROM MedicalInsight WHERE CreatedDate >= LAST_N_DAYS:30 ORDER BY CreatedDate DESC LIMIT 200`
   - Inquiry questions: `SELECT Id, InquiryId, Question, Inquiry.Type, CreatedDate FROM InquiryQuestion WHERE CreatedDate >= LAST_N_DAYS:30 ORDER BY CreatedDate DESC LIMIT 200`
   - If a query returns the full 200 rows, say the check covered only the newest 200 and ask whether to narrow the window.
4. **Reconcile.** A mention is **covered** if an Adverse Event inquiry exists for the same `VisitId` (matching `ReferenceRecordId`), or for the same account within 2 days, or if the mention is already inside an Adverse Event inquiry (`Inquiry.Type = 'Adverse Event'`). Otherwise it is **unmatched**.
   - Read the sentence before deciding. "No side effects reported" is not a mention. A keyword match is a lead only.
5. **Check timeliness for covered ones.** The AE should be logged and sent within 24 hours of the contact. Compare the visit date or insight `CreatedDate` to the inquiry `CreatedDate`. Late means over 24 hours. Also list Adverse Event inquiries still in `Draft`, because they have not been submitted.
6. **Write the reconciliation report.** Open with one line: "N possible mentions: X covered, Y unmatched, Z late, W drafts not submitted." Then a table: Source | Record | Date | Rep or author | HCP | Excerpt (under 150 characters) | Status (Covered, Unmatched, Late, Draft) | Suggested action. Put unmatched and drafts first. Finish with the action list for Pharmacovigilance and the line managers.

## Guidelines
- Do not judge whether the product caused the event, and do not decide seriousness. Pharmacovigilance does that. The skill only checks that a report exists.
- Excerpts must not contain patient names or other identifiers. Use only what is in the text, trimmed, and mask any that appear.
- Possible adverse events must be logged right away as an Adverse Event inquiry. Offer to help draft one, and ask before creating it.
- Keyword search misses cases and creates false hits. Say so, and do not describe the result as a complete audit.
- If no rows come back, say no adverse event or visit-note data is available to you. Do not invent values.
- If a query fails with "No such column" or "is not supported", that field or object is hidden from you. Rerun the query without that field, or skip that step, and say which data is not available to you. Do not explore metadata or guess other fields.

## Business value
- **The problem:** Adverse events mentioned in a call or note can go unreported if the rep does not log a separate inquiry. A missed report breaks the 24-hour obligation.
- **Value lever:** Compliance risk. Reconciliation finds gaps before an audit or regulator does.
- **KPIs to move:** Percent of AE mentions with a logged AE inquiry (from `Inquiry` Type Adverse Event); median hours from mention to AE inquiry; Draft AE inquiries older than 1 day.
- **Value math (illustrative):** If one unreported event in a year triggers a finding that costs 100 hours (assumption) of remediation, catching even one a year saves that time and the exposure.
- **Who else benefits:** Pharmacovigilance, Medical Information, Medical Directors, field managers.

## Example prompts
- "Check the last 30 days for side effects mentioned in calls that have no AE inquiry."
- "Which adverse event inquiries are still drafts?"
- "Run an AE reconciliation for my region."

## Objects used
`Inquiry`, `InquiryQuestion`, `Visit`, `ProviderVisitProdDetailing`, `MedicalInsight`
