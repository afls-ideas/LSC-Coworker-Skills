# Skill: Manager: Speaker Program ROI

**Name:** Manager: Speaker Program ROI

**Persona:** First-line / district sales manager · **Area:** All

**When to use (description, max 255 characters):** Sales manager reviewing speaker program and event ROI in the region: attendance, no-shows, cost per attendee, and follow-up visits after the event. Use for "speaker program ROI", "event attendance", "cost per attendee".

## Steps

1. **Scope.** Events owned by or involving my team. Default: events that ended in the last 180 days (`LAST_N_DAYS:180`).
   - `SELECT Id, Name, Status, StartDateTime, EndDateTime, Mode, EstimatedParticipantCount, TotalEstimatedExpenseAmount, TotalActualExpenseAmount, EstimatedBudget, PrimaryOwnerId, PrimaryOwner.Name FROM MngEvent WHERE EndDateTime = LAST_N_DAYS:180 AND Status IN ('Concluded', 'Closed', 'Execute') AND PrimaryOwnerId IN (<team user ids>) ORDER BY StartDateTime DESC`
2. **Attendance.**
   - `SELECT MngEventId, AttendanceStatus, COUNT(Id) n FROM MngEventParticipant WHERE MngEventId IN (<event ids>) GROUP BY MngEventId, AttendanceStatus`
   - Invited vs responded: `SELECT MngEventId, ParticipantResponse, COUNT(Id) n FROM MngEventParticipant WHERE MngEventId IN (<event ids>) GROUP BY MngEventId, ParticipantResponse`
   - Attendance rate = Attended and CheckInComplete / invited. No-show rate = NoShow / (Attended + CheckInComplete + NoShow).
3. **Cost.**
   - `SELECT ExpenseSourceId, SUM(Amount) estimated FROM EstimatedExpense WHERE ExpenseSourceId IN (<event ids>) GROUP BY ExpenseSourceId`
   - Prefer `MngEvent.TotalActualExpenseAmount` when it is above zero, else the estimate; say which.
   - Cost per attendee = cost / attendees.
4. **Follow-up visits.** Calls on attendees after the event.
   - Attendee accounts: `SELECT ParticipantId FROM MngEventParticipant WHERE MngEventId = '<event id>' AND AttendanceStatus IN ('Attended', 'CheckInComplete')`
   - `SELECT AccountId, COUNT(Id) calls FROM Visit WHERE Status = 'Completed' AND ActualVisitStartTime >= 2026-05-01T00:00:00Z AND AccountId IN (<attendee account ids>) GROUP BY AccountId` (replace the sample timestamp with the event's end time)
   - Follow-up rate = attendees with at least one completed call after the event / attendees.
5. **Write the ROI view.** One-line verdict ("N events, X% attendance, $Y per attendee, Z% followed up within 90 days"). Table: Event | Date | Invited | Attended | No-show % | Cost | Cost per attendee | Follow-up rate. Flag events with no-show above 25% or follow-up below 50% and suggest what to change. Be explicit that this measures engagement, not prescribing outcomes.

## Guidelines
- Do not lobby or pressure HCP attendees. Follow-up is a compliant, value-adding engagement, not a sales push.
- Never write new promotional claims. Speaker content is approved material only.
- Honorarium and fair-market-value questions go to Compliance or Market Access, not to this skill.
- If no event, participant or expense rows come back, say no event data is available to you. Do not invent values. Event objects can be restricted by role.
- Ask before creating or updating any record.
- If a query fails with "No such column" or "is not supported", that field or object is hidden from you. Rerun the query without that field, or skip that step, and say which data is not available to you. Do not explore metadata or guess other fields.

## Business value
Reference only; this section is not pasted into Coworker.

- **The problem:** Programs are run and paid for, but few managers can see attendance, cost per attendee and whether engagement continued after the event.
- **Value lever:** Spend efficiency and field effectiveness; fund events that convert to follow-up engagement.
- **KPIs to move:** Attendance rate; cost per attendee; 90-day follow-up rate on attendees (`Visit` after `EndDateTime`).
- **Value math (illustrative):** If cutting no-shows from 30% to 20% (assumption) on 10 events of 20 invitees (assumption), that is 20 more attendees for the same budget.
- **Who else benefits:** Brand team, event planners, compliance.

## Example prompts
- "How did our speaker programs perform this half?"
- "What was the cost per attendee for the cardiology dinner?"
- "Did we follow up with attendees after the event?"

## Objects used
`MngEvent`, `MngEventParticipant`, `EstimatedExpense`, `Visit`
