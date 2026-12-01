# Skill: Patient Services: Case Escalation Queue

**Name:** Patient Services: Case Escalation Queue

**Persona:** Hub case manager / patient-services team lead · **Area:** All

**When to use (description, max 255 characters):** Patient-services lead: the case escalation queue. Use for "open patient cases", "which cases are breaching", cases by priority and age, SLA milestone breaches and what to escalate today.

## Steps

1. **Define the queue.** Patient-service cases are `Case` records with record type *PSP Patient* (`LSDO_PH_PSP_Patient`). If the user also wants medical inquiries, add *Medical Inquiry* (`LSDO_Medical_Inquiry`) and keep them in a separate section. "Open" means `IsClosed = false`.
   - `SELECT Id, CaseNumber, Subject, Priority, Status, Reason, Origin, IsEscalated, CreatedDate, Account.Name, Owner.Name FROM Case WHERE IsClosed = false AND RecordType.DeveloperName = 'LSDO_PH_PSP_Patient' ORDER BY CreatedDate ASC LIMIT 100`
   - Age in days = today minus `CreatedDate`.
2. **Milestones.** `IsViolated` means the target was missed; open milestones with `TargetDate` before today and no `CompletionDate` are breaching now:
   - `SELECT CaseId, MilestoneType.Name, StartDate, TargetDate, CompletionDate, IsCompleted, IsViolated, TimeRemainingInHrs FROM CaseMilestone WHERE CaseId IN (<case ids from step 1>) AND IsCompleted = false ORDER BY TargetDate ASC`
3. **Rank.** Escalation order: (1) already violated or past target, (2) `Priority` Critical or High and older than 3 days (assumption), (3) `IsEscalated` = true, (4) oldest. Say the rule you used.
4. **Check the case text for safety.** If any `Subject` or `Description` mentions a side effect, reaction or product defect, move it to the top as a possible Adverse Event or Product Quality Complaint and recommend an immediate Inquiry of that type.
5. **Write the queue.** Verdict line ("14 open cases, 4 breaching, 2 need escalation today"). Table: Case # | Patient or account | Subject | Priority | Age (days) | Milestone | Time to target | Owner | Recommended action. Breaching first, maximum 15 rows, then offer the rest. Add counts by priority at the bottom.

## Guidelines
- "Breach" is a recorded milestone fact (`IsViolated` or past `TargetDate`), not a judgment of fault.
- Do not reassign or close cases without asking.
- Off-label questions go to Medical through a Medical Inquiry. Pricing or contract questions go to Market Access.
- Patient names in case subjects stay in this skill; give counts only to sales audiences.
- Ask before creating or updating any record.
- If no rows come back, say no case data is available to you. Do not invent values. In this org the case record type has about 10 rows.
- If a query fails with "No such column" or "is not supported", that field or object is hidden from you. Rerun the query without that field, or skip that step, and say which data is not available to you. Do not explore metadata or guess other fields.

## Business value
- **The problem:** Aging patient cases and missed milestones are found by complaint, not by monitoring.
- **Value lever:** Patient experience and compliance risk: earlier escalation.
- **KPIs to move:** Milestone violation rate (`IsViolated`); median age of open cases; time to first response.
- **Value math (illustrative):** If a lead spends 45 minutes (assumption) a day building the queue by hand → about 3.75 hours a week recovered.
- **Who else benefits:** Program managers, safety and quality teams.

## Example prompts
- "What patient cases need escalating today?"
- "Show open PSP cases by priority and age."
- "Which cases have breached a milestone?"

## Objects used
`Case`, `CaseMilestone`, `Inquiry`
