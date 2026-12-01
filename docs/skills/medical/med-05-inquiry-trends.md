# Skill: Medical Information: Inquiry Trends

**Name:** Medical Information: Inquiry Trends

**Persona:** Medical Information Specialist · **Area:** All

**When to use (description, max 255 characters):** Medical Information trend report: inquiry questions by product, topic and month, emerging topics and FAQ or standard-response candidates. Use for "inquiry trends", "top medical questions", "FAQ candidates", "emerging topics".

## Steps

1. **Fix scope and compare windows.** Default: last 6 months by month, versus the 6 months before. Ask for a product if the user names one.
2. **Volume by product and month.** Question text is on `InquiryQuestion`; the inquiry gives the type and channel.
   - `SELECT CALENDAR_YEAR(CreatedDate) yr, CALENDAR_MONTH(CreatedDate) mo, ProductReferenceRecord.Name product, COUNT(Id) n FROM InquiryQuestion WHERE CreatedDate >= LAST_N_MONTHS:6 GROUP BY CALENDAR_YEAR(CreatedDate), CALENDAR_MONTH(CreatedDate), ProductReferenceRecord.Name ORDER BY CALENDAR_YEAR(CreatedDate), CALENDAR_MONTH(CreatedDate)`
   - If the product name comes back blank, the product reference is missing. Report those as "No product".
3. **Mix by type and channel.**
   - `SELECT Type, InquiryChannelType, COUNT(Id) n FROM Inquiry WHERE CreatedDate >= LAST_N_MONTHS:6 GROUP BY Type, InquiryChannelType`
   - Compare Medical Inquiry, Off-Label Question, Product Quality Complaint and Adverse Event shares. A rising share of off-label questions is a signal for Medical to review.
4. **Read the questions and assign topics.** Pull the text.
   - `SELECT Id, InquiryId, Question, ProductReferenceRecord.Name, ResponseStatus, CreatedDate FROM InquiryQuestion WHERE CreatedDate >= LAST_N_MONTHS:6 ORDER BY CreatedDate DESC LIMIT 300`
   - Assign each question to one topic: efficacy, safety or tolerability, dosing and administration, drug interaction, special populations, mechanism, storage or stability, access or availability, other. Judge from the text.
   - If a topic is also a heavy source of unanswered questions (`ResponseStatus = 'NotResponded'`), call that out.
5. **Find emerging topics and FAQ candidates.**
   - **Emerging** = a topic whose count in the last 3 months is at least double the prior 3 months and has at least 5 questions.
   - **FAQ or standard-response candidate** = a topic or near-identical question asked 5 or more times in the period by 3 or more different inquiries.
   - **Possible side-effect questions**: count them but treat them as safety reports, not trends. See Guidelines.
6. **Write the trend report.** Open with the headline: total questions, change versus prior period, top product, top topic. Then:
   - a table: Topic | Questions | Prior period | Change | Top product | Unanswered;
   - an **Emerging topics** list (up to 5) with one example question each;
   - a **FAQ candidates** list that names the topic and a suggested working title for a standard response letter. Medical writes the content, so do not draft it.
   - one **So what for Medical** sentence per top finding.

## Guidelines
- Counts are of inquiry questions, not unique HCPs. State this.
- Any question that describes a possible side effect needs an Adverse Event inquiry right away. Tell the user, and do not use it as a trend finding.
- Do not name patients. Quote questions only as short, non-identifying paraphrases.
- Do not draft clinical answers; standard response letters are approved by Medical and Legal.
- If no rows come back, say no inquiry data is available to you. Do not invent values.
- If a query fails with "No such column" or "is not supported", that field or object is hidden from you. Rerun the query without that field, or skip that step, and say which data is not available to you. Do not explore metadata or guess other fields.

## Business value
- **The problem:** Inquiry data is rarely analysed, so recurring questions are answered one at a time and evidence gaps go unseen.
- **Value lever:** Productivity and medical strategy. FAQ candidates cut repeated research, and emerging topics direct evidence generation.
- **KPIs to move:** Share of inquiries answered by an existing standard response (measure from topics with a letter); response time; emerging topics reaching Medical within 30 days.
- **Value math (illustrative):** If 15% of questions (assumption) are repeats and a standard response saves 45 minutes (assumption) each, then for 400 questions a year that is about 45 hours back.
- **Who else benefits:** MSLs, Medical Director, Clinical Development, Brand team through Medical.

## Example prompts
- "What are the top medical questions this half-year?"
- "Which inquiry topics are growing?"
- "Suggest FAQ candidates from inquiries."

## Objects used
`InquiryQuestion`, `Inquiry`
