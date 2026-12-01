# Skill: Patient Services: Rep-to-Hub Handoff Rules

**Name:** Patient Services: Rep-to-Hub Handoff Rules

**Persona:** Sales rep (guidance for any role) · **Area:** All

**When to use (description, max 255 characters):** Rep or manager: a patient access problem heard in the field. Use for "a patient can't get the drug", "how do I refer to the hub or FRM", what the rep may share and the compliance firewall. No patient data.

## Steps

1. **Stop and classify.** Ask the user, in plain words, which one applies:
   - (a) a patient access problem (coverage denied, delay, cost);
   - (b) a possible side effect or product complaint;
   - (c) a clinical or off-label question;
   - (d) a pricing or contract question.
2. **Route by type.**
   - (a) Refer the office to the hub or the field reimbursement manager (FRM). The rep may give the office the program name and contact; the office, not the rep, starts the enrollment.
   - (b) Report right away. Offer to draft an Adverse Event inquiry (for a product quality issue use Product Quality Complaint). Do not wait for details to be complete.
   - (c) Draft a Medical Inquiry for Medical; do not answer it.
   - (d) Route to Market Access; do not discuss pricing or contract terms.
3. **Find the right program to name.** Reps can see programs; they cannot see enrollees:
   - `SELECT Id, Name, Status, Category, Description FROM CareProgram WHERE Category = 'PatientServices' AND Status IN ('New','In Progress')`
   - If it returns no rows, say no program information is available to you; ask the user to check with their manager. Do not name a program from memory.
4. **Check what is already in flight on the account (no patient data).**
   - `SELECT Id, Subject, Status, ActivityDate, Priority FROM Task WHERE WhatId = '<practice account id>' AND IsClosed = false ORDER BY ActivityDate ASC`
   - `SELECT Id, Name, Type, Status, SubmittedDateTime FROM Inquiry WHERE AccountId = '<practice account id>' ORDER BY SubmittedDateTime DESC`
5. **Write the handoff note.** Format: Verdict line ("Refer to the hub/FRM; no patient details to be recorded by the rep"). Then: What I can share (program name, hub contact, approved materials); What I must not do (collect patient names, diagnoses, insurance IDs; complete forms; promise coverage; discuss pricing); Referral wording (a 2-sentence script for the office); Follow-up (an optional Task: "Check with office on referral status", dated). Show the Task or Inquiry draft and ask before creating it.

## Guidelines
- Patient-identifiable information stays out of rep tools. If a rep volunteers a name, date of birth or ID, tell them not to record it and to pass the office to the hub instead.
- The rep keeps promotion and access support separate: no joint calls with the FRM without compliance approval.
- Never write new promotional claims; quote only approved key messages from `ProductGuidance` if the user asks for materials.
- Ask before creating any record (Task, Inquiry).
- If a query returns no rows, say no <X> data is available to you. Do not invent values.
- If a query fails with "No such column" or "is not supported", that field or object is hidden from you. Rerun the query without that field, or skip that step, and say which data is not available to you. Do not explore metadata or guess other fields.

## Business value
- **The problem:** Reps who hear about access problems improvise, which risks privacy and promotional breaches and loses time for the patient.
- **Value lever:** Compliance risk and time to therapy: a consistent, quick referral path.
- **KPIs to move:** Time from rep awareness to hub referral; share of AE reports raised within 24 hours; zero privacy incidents.
- **Value math (illustrative):** If 8 reps each handle 2 access issues a month (assumption) and a correct referral saves 1 day each (assumption) → 16 patient-days a month.
- **Who else benefits:** Compliance, safety, FRMs and hub teams.

## Example prompts
- "A patient at Dr. Lee's office can't get approval, what do I do?"
- "Can I share the hub phone number with the office?"
- "How do I refer an access problem to the FRM?"

## Objects used
`CareProgram`, `Task`, `Inquiry`
