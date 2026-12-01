# Skill: Medical: MSL and Rep Coordination Rules

**Name:** Medical: MSL and Rep Coordination Rules

**Persona:** MSL / Sales Rep / Compliance · **Area:** All

**When to use (description, max 255 characters):** Rules for what an MSL versus a rep may discuss, joint-call limits, and how a rep routes a clinical or off-label question to Medical through an inquiry. Use for "can I tell the MSL", "firewall", "refer to medical".

## Steps

1. **Classify the question.** Decide which side owns it before answering.
   - **Rep (commercial)** owns: approved key messages, label-consistent product information, samples, access and support-program information, scheduling.
   - **MSL (medical)** owns: scientific exchange, unpublished or off-label data requested by an HCP, clinical trial data, investigator-initiated study interest, advisory boards.
   - **Medical Information** owns: written answers to unsolicited clinical questions (through a Medical Inquiry).
   - **Pharmacovigilance** owns: adverse events. **Market Access** owns: pricing, contracting and payer questions.
2. **Route the rep's clinical or off-label question to Medical.** The rep does not answer it. Offer to help the rep log a Medical Inquiry. Show what exists first, so there are no duplicates.
   - `SELECT Id, Name, Type, Status, SubmittedDateTime, InquiryChannelType FROM Inquiry WHERE AccountId = '<HCP account id>' AND Status != 'Responded' ORDER BY SubmittedDateTime DESC NULLS LAST LIMIT 10`
   - `SELECT InquiryId, Question, ResponseStatus FROM InquiryQuestion WHERE InquiryId IN (<inquiry ids from above>)`
   - If the HCP already has an open inquiry on the same topic, tell the rep to wait for Medical's answer.
   - If none exists, collect: the HCP, the product, the question in the HCP's own words (the question must be unsolicited), and the channel. Then ask for confirmation before creating a Medical Inquiry. Use type *Off-Label Question* when the topic is outside the label. The Medical Inquiry is submitted by the rep but answered only by Medical.
3. **Check joint-call rules when the user plans a joint visit.** Show the HCP's recent visits split by record type, so both sides see their own history only.
   - `SELECT Id, Status, ActualVisitStartTime, PlannedVisitStartTime, RecordType.DeveloperName, Owner.Name FROM Visit WHERE AccountId = '<HCP account id>' AND ActualVisitStartTime >= LAST_N_DAYS:180 ORDER BY ActualVisitStartTime DESC LIMIT 20`
   - Visits of record type `LSDO_PH_MSL_Visit` are medical. Visits of record type `LSDO_PH_Visit` are commercial.
   - Joint calls are not allowed by default: an MSL does not accompany a rep on a sales call, and a rep does not attend an MSL scientific exchange. Exceptions (such as an HCP-requested product training) need Compliance approval in advance.
4. **What may be shared across the line.**
   - Rep to MSL: an HCP's unsolicited scientific question or interest, passed on through an inquiry or a documented referral. Do not pass on sales targets, prescribing volume or call plans.
   - MSL to rep: only what the company has approved for sharing, such as general public information or approved insights summaries. No HCP-level scientific discussions, no unpublished data.
   - Insights are visible by role. Do not move one into a sales conversation.
5. **Adverse events.** If either side hears a possible side effect, the Adverse Event inquiry must be logged right away, whoever heard it. Do not wait for the other side.
6. **Write the guidance.** Give a short answer in this order: **Who owns this** (one line), **What to do now** (numbered, at most 4 steps), **What not to do** (one or two lines), **Record to create** (if any, ask first). If a prior inquiry exists, show it in a one-row table: Inquiry | Type | Status | Submitted.

## Guidelines
- These are the coordination rules most companies apply. If the company's own SOP differs, the SOP wins. Say so when the user asks about an exception.
- The medical-commercial firewall means reps do not direct MSL activity, and MSLs do not receive sales goals.
- Never draft a clinical answer, and never write new promotional claims. Quote only approved key messages (`ProductGuidance`).
- Ask before creating or updating any inquiry, task or visit.
- If no rows come back, say no inquiry or visit data is available to you. Do not invent values.
- If a query fails with "No such column" or "is not supported", that field or object is hidden from you. Rerun the query without that field, or skip that step, and say which data is not available to you. Do not explore metadata or guess other fields.

## Business value
- **The problem:** Reps are asked clinical questions in the field. A wrong answer is off-label promotion, and a missed referral loses the HCP's trust.
- **Value lever:** Compliance risk and HCP experience. A clear route to Medical gives the HCP a fast, compliant answer.
- **KPIs to move:** Percent of rep-heard clinical questions logged as inquiries (from `Inquiry` with `ReferenceRecordId` a field visit); median time to Medical response; joint calls with no approval.
- **Value math (illustrative):** If each rep handles 2 clinical questions a month (assumption) and 20 reps log them all, that is about 480 questions a year that reach Medical, not left to field answers.
- **Who else benefits:** Compliance, Medical Information, Sales managers, HCPs.

## Example prompts
- "The doctor asked about use in a younger age group. What do I do?"
- "Can I bring the MSL on my call with Dr. Kim?"
- "How do I refer this question to Medical?"

## Objects used
`Inquiry`, `InquiryQuestion`, `Visit`, `ProductGuidance`
