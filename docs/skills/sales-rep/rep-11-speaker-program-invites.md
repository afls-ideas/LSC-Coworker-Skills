# Skill: Rep: Speaker Program Invite List

**Name:** Rep: Speaker Program Invite List

**Persona:** Pharma sales rep · **Area:** All

**When to use (description, max 255 characters):** Pharma sales rep inviting HCPs to a speaker or education program: "who should I invite to the dinner program", "RSVP status for my event", "past no-shows". Suggests targets, RSVPs, no-show history, limits.

## Steps

1. **Find the event.**
   - `SELECT Id, Name, StartDateTime, Mode, Status, EstimatedParticipantCount, DefaultInvitationQuota, ComplianceAgreementStatus, EstimatedBudget, TotalEstimatedExpenseAmount, TotalBudgetAmount FROM MngEvent WHERE StartDateTime >= TODAY AND Status IN ('Approved','Execute') ORDER BY StartDateTime`
   - If the user names a program, match on `Name`. If no events return, say no event data is available to you and stop.
2. **Current invitations and RSVPs.**
   - `SELECT ParticipantId, Participant.Name, IsInvitationSent, InvitationSentStatus, ParticipantResponse, AttendanceStatus, InvitationQuota, CurrentInvitationCount, DiscrepancyReason FROM MngEventParticipant WHERE MngEventId = '<event id>'`
   - Summarize: invited, accepted, declined, tentative, no response, against `EstimatedParticipantCount`.
3. **Candidate invitees: my targets not yet invited.** Targets come from territory alignment.
   - `SELECT AccountId, Account.Name, Account.BillingCity, Advocacy_Score__c, LastProviderVisitDate FROM ProviderAcctTerritoryInfo WHERE Territory2Id IN (<my territory ids>) AND IsTargetedAccount = true AND IsActive = true AND Account.IsPersonAccount = true`
   - Remove anyone already on the participant list. Get territory ids with `SELECT Territory2Id FROM UserTerritory2Association WHERE UserId = '<my user id>' AND IsActive = true`.
4. **Past attendance and no-shows.**
   - `SELECT ParticipantId, AttendanceStatus, ParticipantResponse, MngEvent.StartDateTime FROM MngEventParticipant WHERE ParticipantId IN (<candidate account ids>) AND MngEvent.StartDateTime < TODAY`
   - Count Attended and NoShow per candidate. Rank down anyone with 2 or more no-shows in 12 months.
5. **Check limits and blocks.**
   - Event invitation quota: `InvitationQuota` vs. `CurrentInvitationCount`.
   - Participant `DiscrepancyReason` values such as AccountUtilizationLimitReachedBlock or SubjectRecentlyHeardByAccount mean a limit is hit. Show them.
   - Budget: compare `TotalEstimatedExpenseAmount` with `TotalBudgetAmount`. Report headroom in currency.
6. **Write the invite list.** One-line status ("32 of 40 seats invited, 14 accepted, 6 days to event"), then a table: Candidate | City | Advocacy | Past attended | Past no-shows | Blocked? | Suggested action. Show the top candidates up to the remaining quota. Add a second table for outstanding RSVPs: invited, no response, with the invitation date.

## Guidelines
- Invitations must follow the event's compliance rules. Choose invitees on legitimate educational need and specialty fit, never on prescribing volume or as a reward.
- Do not invite anyone with a blocking `DiscrepancyReason`. Tell the user to contact event management or compliance.
- This skill suggests only. Ask before creating a participant or sending any invitation.
- Spend questions, such as meal value per head or honoraria, belong with compliance and event management. Show headroom only.
- If no rows come back, say no <event/participant> data is available to you. Do not invent values.
- If a query fails with "No such column" or "is not supported", that field or object is hidden from you. Rerun the query without that field, or skip that step, and say which data is not available to you. Do not explore metadata or guess other fields.

## Business value
- **The problem:** Reps build invite lists from memory, which fills seats with the same HCPs, repeats no-shows and creates compliance misses.
- **Value lever:** Event ROI and compliance. Invitations go to engaged targets who will attend, within limits.
- **KPIs to move:** Fill rate (accepted over seats); no-show rate (`AttendanceStatus = 'NoShow'`); share of attendees who are targets; discrepancies per event.
- **Value math (illustrative):** If the no-show rate falls from 25% to 18% (assumption) for a 40-seat program (assumption), about 3 more seats are used per program.
- **Who else benefits:** Brand and event managers, compliance, medical affairs (program content).

## Example prompts
- "Who should I invite to the cardiology dinner next week?"
- "What is the RSVP status for my speaker program?"
- "Which of my targets have no-showed before?"

## Objects used
`MngEvent`, `MngEventParticipant`, `ProviderAcctTerritoryInfo`, `UserTerritory2Association`, `Account`
