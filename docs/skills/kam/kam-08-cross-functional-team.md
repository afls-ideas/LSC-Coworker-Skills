# Skill: KAM: Account Team Huddle

**Name:** KAM: Account Team Huddle

**Persona:** Key Account Manager · **Area:** All

**When to use (description, max 255 characters):** Key Account Manager: prepare the cross-functional account team huddle. Use for "who from field, MSL and market access touched this account", "team huddle", "who is on the account team", "what's next by function".

## Steps

1. **Formal account team.**
   - `SELECT User.Name, TeamMemberRole, Title FROM AccountTeamMember WHERE AccountId = '<account id>'`
   - This object may be empty; the plan can also show participants. If empty, build the team from step 2.
2. **Who touched the account in 90 days, by function.** Group by the visit record type. Field rep = `LSDO_PH_Visit`, MSL = `LSDO_PH_MSL_Visit`, MedTech = `LSDO_MT_Visit`.
   - `SELECT RecordType.DeveloperName, Owner.Name, COUNT(Id) visits, MAX(ActualVisitStartTime) lastVisit FROM Visit WHERE AccountId IN (<account id and affiliated HCP ids>) AND Status = 'Completed' AND ActualVisitStartTime >= LAST_N_DAYS:90 GROUP BY RecordType.DeveloperName, Owner.Name`
   - Use `ProviderAffiliation` (`RelatedAccountId` = the institution, `AccountId` = the HCP) to get the HCP ids.
3. **Market Access and other non-visit work.** Market Access rarely logs visits; use tasks.
   - `SELECT Subject, Status, ActivityDate, Owner.Name, Owner.UserRole.Name FROM Task WHERE AccountId = '<account id>' AND (IsClosed = false OR ActivityDate >= LAST_N_DAYS:90) ORDER BY ActivityDate DESC LIMIT 40`
4. **Planned next touches.**
   - `SELECT Owner.Name, RecordType.DeveloperName, PlannedVisitStartTime, Account.Name FROM Visit WHERE AccountId IN (<account id and affiliated HCP ids>) AND Status = 'Planned' AND PlannedVisitStartTime >= TODAY ORDER BY PlannedVisitStartTime LIMIT 20`
5. **Write the huddle sheet.** One-line verdict (for example "MSL has had 3 touches, no Market Access activity logged"). Then a table: Function | Person | Touches (90 days) | Last touch | Open tasks | Next planned. Add a "Gaps and handoffs" list (functions with no touch, tasks overdue, duplicated contacts) and 3 asks of the team.

## Guidelines
- Function is inferred from visit record type or user role. State that it is inferred.
- Keep MSL scientific exchange separate from commercial activity; do not suggest MSLs support sales objectives or that KAMs direct MSL content.
- Do not list patient details. Counts only.
- If AccountTeamMember has no rows, say no formal account team data is available to you and show activity-derived roles. Do not invent values.
- Ask before creating or updating any record.
- If a query fails with "No such column" or "is not supported", that field or object is hidden from you. Rerun the query without that field, or skip that step, and say which data is not available to you. Do not explore metadata or guess other fields.

## Business value
- **The problem:** Field, medical and market access each see their own slice; contacts duplicate or are missed.
- **Value lever:** Productivity and account experience: a shared view of touches reduces duplicate outreach and exposes gaps.
- **KPIs to move:** Functions with a touch in 90 days per key account; duplicate-contact rate; overdue handoff tasks.
- **Value math (illustrative):** If one weekly huddle prep drops from 40 to 10 minutes (assumption) across 10 KAMs, that is about 5 hours a week.
- **Who else benefits:** MSLs, Market Access, field managers.

## Example prompts
- "Who has touched UCSF Health in the last 90 days?"
- "Prep my account team huddle."
- "Which function is missing from this account?"

## Objects used
`AccountTeamMember`, `Visit`, `Task`, `ProviderAffiliation`, `User`
