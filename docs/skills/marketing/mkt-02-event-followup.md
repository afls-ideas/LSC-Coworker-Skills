# Skill: Events: Post-Event Follow-Up

**Name:** Events: Post-Event Follow-Up

**Persona:** Brand / Events Manager · **Area:** All

**When to use (description, max 255 characters):** Brand or events manager after a speaker program or managed event: who attended, who no-showed, who has had a visit since, and what insights were captured. Say "post-event follow-up", "who do we follow up after the event".

## Steps

1. **Find the event.** Match the event name or date to one `MngEvent` that has already started.
   - `SELECT Id, Name, Status, StartDateTime, EndDateTime, EstimatedParticipantCount FROM MngEvent WHERE Name LIKE '<event name pattern>' AND StartDateTime <= TODAY ORDER BY StartDateTime DESC LIMIT 5`
   - If several match, list them and ask which one.
2. **Attendance.** Pull participants and split by outcome.
   - `SELECT Id, ParticipantId, Participant.Name, ParticipantResponse, AttendanceStatus, AttendanceMode, InvitedById, Comments FROM MngEventParticipant WHERE MngEventId = '<event id>'`
   - Attended = `AttendanceStatus` Attended or CheckInComplete. No-show = NoShow. Declined or not responded = `ParticipantResponse` Declined or NoResponse.
   - Only HCP attendees matter for follow-up. Ignore speakers (those whose `ParticipantId` is an `Expert`) and internal staff.
3. **Visits since the event.** For attendee accounts, check for a completed call after the event date.
   - `SELECT AccountId, Account.Name, Status, ActualVisitStartTime, Channel FROM Visit WHERE AccountId IN (<attendee account ids from step 2>) AND Status = 'Completed' AND ActualVisitStartTime >= 2026-01-01T00:00:00Z ORDER BY ActualVisitStartTime`
   - Replace the example date with the event's `StartDateTime`.
   - Also look for calls linked to the event itself: `SELECT Id, AccountId, Status, ActualVisitStartTime FROM Visit WHERE ManagedEventId = '<event id>'`.
   - An attendee with no completed Visit since the event is "not yet followed up".
4. **Insights captured.** Medical and field insights tied to those visits.
   - `SELECT Id, Name, Content, TopicNames, AI_Summary__c, VisitId, CreatedDate FROM MedicalInsight WHERE VisitId IN (<visit ids from step 3>) ORDER BY CreatedDate DESC LIMIT 20`
   - Summarize themes by `TopicNames`. Quote `Content` briefly; do not rewrite it.
5. **Write the follow-up list.** Start with one line: "<n> attended, <n> no-show, <n> followed up since, <n> still open". Then a table of attendees who still need follow-up: HCP | Attendance | Last visit since event (date or "none") | Suggested next step. Suggested steps: thank-you and approved material for attendees; a re-invitation to the next program for no-shows. End with an "Insights captured" section of up to 5 bullets, or "No insights logged yet."

## Guidelines
- Define "follow-up" strictly: a completed `Visit` after `StartDateTime`. Do not count planned visits.
- If no event, participant or visit rows come back, say no data is available to you. Do not invent values. Event data may not be visible to field reps.
- Follow-up content must be approved material only. Never draft new promotional claims. If an attendee raised an off-label question, route it to Medical through a Medical Inquiry.
- If an attendee reported a possible adverse event, log it right away as an Adverse Event inquiry and stop the follow-up work on that item.
- Ask before creating or updating any record, including Tasks for the reps.
- If a query fails with "No such column" or "is not supported", that field or object is hidden from you. Rerun the query without that field, or skip that step, and say which data is not available to you. Do not explore metadata or guess other fields.

## Business value
- **The problem:** After a program, attendees are rarely followed up quickly and consistently. Who attended and who was seen next lives in different screens, so the investment in the event is not converted into engagement.
- **Value lever:** Revenue and productivity: faster, targeted follow-up lifts the return on event spend and shows which events actually drive calls.
- **KPIs to move:** Share of attendees visited within 14 days (`Visit.ActualVisitStartTime` vs `MngEvent.StartDateTime`); attendance rate (`MngEventParticipant.AttendanceStatus`); insights per event (`MedicalInsight`).
- **Value math (illustrative):** If 12 events a quarter each have 20 attendees (assumption) and follow-up within 14 days rises from 40% to 60% (assumption), that is 48 extra timely follow-ups a quarter.
- **Who else benefits:** Field reps, medical science liaisons, brand team.

## Example prompts
- "Who attended the cardiology dinner last week and who still needs a follow-up?"
- "Post-event follow-up for the Paris speaker program."
- "Which attendees have I not visited since the event?"

## Objects used
`MngEvent`, `MngEventParticipant`, `Visit`, `MedicalInsight`, `Expert`
