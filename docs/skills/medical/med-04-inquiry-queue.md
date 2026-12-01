# Skill: Medical Information: Inquiry Queue

**Name:** Medical Information: Inquiry Queue

**Persona:** Medical Information Specialist · **Area:** All

**When to use (description, max 255 characters):** Medical Information work queue: open medical inquiries by status, age and channel, overdue against the 2-day SLA, drafts stuck, adverse events to route. Use for "inquiry queue", "overdue inquiries", "what's open in MedInfo".

## Steps

1. **Get the open queue.** Open means `Status` is not Responded. The statuses run Draft, Signed, Submitted, Assigned, Responded.
   - `SELECT Id, Name, Type, Status, Priority, InquiryChannelType, SubmittedDateTime, CreatedDate, Account.Name FROM Inquiry WHERE Status != 'Responded' ORDER BY SubmittedDateTime ASC NULLS LAST LIMIT 200`
   - `Inquiry` has no owner field. Use `Account.Name` (the HCP) and `InquiryQuestion.Owner.Name` if the user asks who is working it.
2. **Compute age and SLA.** Age is days from `SubmittedDateTime` to today. A Draft has no submit date, so age it from `CreatedDate`.
   - Standard SLA: 2 business days from submission (assumption: use the company SLA if the user gives one). Urgent clinical questions: 24 hours.
   - **Overdue** = submitted more than 2 business days ago and not Responded.
   - **Stuck draft** = `Status = 'Draft'` and created more than 3 days ago. The inquiry has not reached Medical, so the submitter needs to finish it.
3. **Count by status and channel.** One count must match one list.
   - `SELECT Status, InquiryChannelType, COUNT(Id) n FROM Inquiry WHERE Status != 'Responded' GROUP BY Status, InquiryChannelType`
   - The grand total must equal the number of rows in the list. If it does not, say which query was capped.
4. **Pull the questions for the oldest items.**
   - `SELECT InquiryId, Question, ResponseStatus, ProductReferenceRecord.Name, CreatedDate FROM InquiryQuestion WHERE InquiryId IN (<top 20 overdue inquiry ids from step 1>) AND ResponseStatus = 'NotResponded'`
5. **Route special types first.**
   - `Type = 'Adverse Event'` or record type `LSDO_Adverse_Event`: must go to Pharmacovigilance within 24 hours. List these at the top, regardless of age.
   - `Type = 'Product Quality Complaint'`: route to Quality Assurance.
   - `Type = 'Off-Label Question'`: confirm it was an unsolicited request and that it is documented. Do not answer it from here.
6. **Write the queue report.** Start with a verdict line: "N open: X overdue, Y adverse events, Z stuck drafts. Oldest is D days." Then:
   - a summary table: Status | Count | Overdue;
   - a **Needs action now** table: Inquiry | Type | Priority | Channel | Age (days) | Account | First question | Why (overdue, AE, stuck draft);
   - a short **Next steps** list, at most 5 items. Show the full queue only if asked.

## Guidelines
- Do not draft a medical answer to an inquiry. Responses come from approved standard response letters or Medical review, and custom answers need a medical director.
- The inquiry may involve a patient. Show the HCP or account, and do not add patient details beyond what is already in the question text.
- If a question mentions a possible adverse event and no Adverse Event inquiry exists, say so and tell the user to log one right away.
- Ask before changing any status, owner or priority.
- If no rows come back, say no inquiry data is available to you. Do not invent values.
- If a query fails with "No such column" or "is not supported", that field or object is hidden from you. Rerun the query without that field, or skip that step, and say which data is not available to you. Do not explore metadata or guess other fields.

## Business value
- **The problem:** Medical Information has to answer in about 2 business days. Overdue items and stuck drafts are found by scanning list views, and an adverse event can sit unrouted.
- **Value lever:** Compliance risk and HCP satisfaction. A prioritised queue protects SLAs and the 24-hour adverse event clock.
- **KPIs to move:** Percent of inquiries answered within SLA (from `SubmittedDateTime`, `Status`); adverse events routed within 24 hours; drafts older than 3 days.
- **Value math (illustrative):** If the team of 6 spends 30 minutes a day (assumption) building the queue by hand and a generated view cuts it to 5, that saves about 12.5 hours a week.
- **Who else benefits:** MSLs and reps who referred inquiries, Pharmacovigilance, Medical Director.

## Example prompts
- "What's in the medical inquiry queue and what's overdue?"
- "Show open inquiries older than 2 days."
- "Any draft inquiries stuck for more than 3 days?"

## Objects used
`Inquiry`, `InquiryQuestion`
