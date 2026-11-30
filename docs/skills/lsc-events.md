# Skill: LSC Events and Speaker Programs

**Name:** Life Sciences Cloud Events

**When to use (description, max 255 characters):** Use for Life Sciences Cloud questions about speaker programs, HCP events, invitees, RSVPs, attendance, speakers or event budgets.

## Steps

1. **Events are `MngEvent` records.** The fields are:
   - `Name`, `Status`, `StartDateTime`, `Mode`, `EstimatedBudget`, `EstimatedParticipantCount`;
   - `MngEventTypeId`, for example *Promotional Speaker Program*.
   - Status moves from Draft to Approved, then to Concluded or Cancelled.
2. **People at an event are `MngEventParticipant` records.** The fields are:
   - `ParticipantId` (the HCP's Person Account, or an Expert);
   - `ParticipantResponse` (Accepted, Declined, Tentative or NoResponse);
   - `AttendanceStatus` (Attended or NoShow).
   - The participant's role (attendee, speaker or colleague) comes from `EventMgmtPtcpTypeRoleMapId`.
3. **Speakers are `Expert` records.** Each one is linked to the speaker's Person Account and has a `Status`, such as Approved.
4. **Money:**
   - Planned costs are `EstimatedExpense` rows (`ExpenseSourceId` = the event).
   - Funding is `MngEventBudget` (an allocation from a `Budget`).
   - Promoted products are in `MngEventProduct`.
5. **Common questions:**
   - **"Who hasn't replied?"** means participants with `ParticipantResponse = NoResponse`.
   - **"Repeat no-shows"** means the same HCP with `AttendanceStatus = NoShow` on earlier events.

## Guidelines
- Show the counts first (accepted, declined, tentative, no reply), then the names.
- Speaker fees and meals follow company HCP spend rules. Flag them, but don't approve them.
