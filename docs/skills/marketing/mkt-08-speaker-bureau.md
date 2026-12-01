# Skill: Events: Speaker Bureau Utilization

**Name:** Events: Speaker Bureau Utilization

**Persona:** Brand / Events Manager · **Area:** All

**When to use (description, max 255 characters):** Brand or events manager reviewing the speaker bureau: experts by nomination or approval status, programs each has delivered, and who is over- or under-used. Say "speaker bureau", "speaker utilization", "which speakers are available".

## Steps

1. **Roster by status.** Experts are the speaker bureau (UI label *Expert*). `Account` holds the person.
   - `SELECT Id, Name, Account.Name, PrimaryOrganization.Name, Status, EvaluationStatus, IsActive, Type FROM Expert ORDER BY Status, Name`
   - Count by `Status`: Nominated (awaiting approval), Approved (usable), Rejected. Only Approved and `IsActive = true` experts are available to schedule.
2. **Programs delivered.** An expert appears as the `ParticipantId` on `MngEventParticipant`.
   - `SELECT ParticipantId, Participant.Name, MngEvent.Name, MngEvent.Status, MngEvent.StartDateTime, MngEvent.MngEventType.Name, AttendanceStatus FROM MngEventParticipant WHERE ParticipantId IN (<expert ids from step 1>) ORDER BY MngEvent.StartDateTime DESC`
   - Count per expert: delivered (event `Status` Concluded or Closed, or `AttendanceStatus` Attended), upcoming (Approved or Execute with a future start), cancelled (event Cancelled).
3. **Topic coverage.** Expert topic records are not available to query here. Describe topics from the event itself: `MngEvent.Name`, `MngEvent.Description` and the event type (`MngEventType.Name`).
   - `SELECT Id, Name, Description, MngEventType.Name, StartDateTime, Status FROM MngEvent WHERE Id IN (<event ids from step 2>)`
   - Group delivered programs by event type and topic keywords. Say that topics are inferred from events, not from an expert profile.
4. **Utilization and concentration.** Compute programs in the last 12 months per approved expert.
   - Under-used: approved, active, 0 programs in 12 months.
   - Over-used: more than the median plus a clear margin. Call out when a few experts deliver most programs; speaker concentration and per-speaker annual limits are a compliance consideration, so refer limits to Compliance.
   - Pending: nominated experts waiting for approval, listed by age (`CreatedDate`).
5. **Write the bureau report.** Start with a one-line verdict, for example "13 experts: n approved, n nominated; top 3 deliver n of n programs". Then a table: Expert | Organization | Status | Programs delivered (12 mo) | Upcoming | Last program | Flag. Order by programs delivered. Add a short "Recommendations" list: who to activate, who to nominate or approve, which topics lack a speaker.

## Guidelines
- Utilization counts only events where the expert is a participant. If events are not visible to you, the counts are incomplete; say so.
- If no `Expert` or `MngEventParticipant` rows come back, say no speaker data is available to you. Do not invent values. Event data may not be visible to field reps.
- Do not recommend a specific HCP to be paid or selected on prescribing value; speaker selection must follow documented, objective criteria. Refer honoraria and fair-market-value to Compliance.
- Expert evaluation details (`EvaluationStatus`) are reported as stored. Ask before creating or updating any record, including approving a nomination.
- Speakers present only approved content. Do not suggest new claims or talking points.
- If a query fails with "No such column" or "is not supported", that field or object is hidden from you. Rerun the query without that field, or skip that step, and say which data is not available to you. Do not explore metadata or guess other fields.

## Business value
- **The problem:** Speaker programs depend on a small group of experts. Without a utilization view, a few speakers are overused, others sit idle, and nominations wait for approval.
- **Value lever:** Productivity and compliance risk: balanced, documented speaker use reduces compliance exposure and makes sure approved experts earn their onboarding cost.
- **KPIs to move:** Approved experts used in the last 12 months (`Expert`, `MngEventParticipant`); share of programs by top 3 speakers; nomination-to-approval time (`Expert.Status`, `CreatedDate`).
- **Value math (illustrative):** If 4 of 13 approved experts are idle (assumption) and each can deliver 3 programs a year (assumption), activating them adds 12 program slots without new nominations.
- **Who else benefits:** Compliance, medical affairs, field reps who host programs.

## Example prompts
- "How is our speaker bureau being used?"
- "Which approved speakers haven't done a program this year?"
- "Any nominated experts waiting for approval?"

## Objects used
`Expert`, `MngEventParticipant`, `MngEvent`
