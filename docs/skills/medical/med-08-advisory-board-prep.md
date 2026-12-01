# Skill: Medical: Advisory Board Prep

**Name:** Medical: Advisory Board Prep

**Persona:** Medical Affairs Lead / MSL · **Area:** All

**When to use (description, max 255 characters):** Medical Affairs advisory board planning: expert candidates by status, their past event participation, topics and expenses to date, and the budget so far. Use for "advisory board prep", "who can sit on the ad board", "expert shortlist".

## Steps

1. **Define the board.** Ask for the product or topic, the therapeutic area and the target size. Find existing advisory board events, which are the managed events of type *Advisory Board*:
   - `SELECT Id, Name, Status, StartDateTime, EndDateTime, Mode, EstimatedParticipantCount, EstimatedBudget, TotalEstimatedExpenseAmount, TotalActualExpenseAmount, ComplianceAgreementStatus, MngEventType.Name FROM MngEvent WHERE MngEventType.Name = 'Advisory Board' ORDER BY StartDateTime DESC LIMIT 20`
   - If no rows come back, say no advisory board events are available to you. You can still build the candidate list, but do not invent a board.
2. **Build the candidate list from approved experts.** Only people with Expert `Status = 'Approved'` and `IsActive = true` can be engaged. Nominated experts are pending, and Rejected ones are excluded.
   - `SELECT Id, Name, AccountId, Account.Name, Status, EvaluationStatus, Type, IsActive, PrimaryOrganization.Name FROM Expert WHERE IsActive = true ORDER BY Status`
   - Add the scientific profile (specialty, tier) for the accounts:
     `SELECT AccountId, Specialties, Classification, IsSpeaker FROM HealthcareProvider WHERE AccountId IN (<expert account ids from above>)`
     `SELECT Id, Name, KOL_Tier__c FROM Account WHERE Id IN (<expert account ids from above>)`
3. **Past participation.** The participant link is the expert or the account.
   - `SELECT Participant.Name, MngEvent.Name, MngEvent.MngEventType.Name, MngEvent.StartDateTime, ParticipantResponse, AttendanceStatus, AttendanceConsent FROM MngEventParticipant WHERE MngEvent.StartDateTime >= LAST_N_YEARS:2 ORDER BY MngEvent.StartDateTime DESC LIMIT 200`
   - Match each candidate by name or by `ParticipantId`. Count events attended in the last 24 months, the last advisory board, and no-shows or declines.
4. **Expenses to date.** Show what has been spent on each candidate, to judge fair-market-value and spread.
   - `SELECT ParticipantId, Participant.Name, SUM(Amount) spend, COUNT(Id) lines FROM ExpenseParticipant WHERE Expense.TransactionDate >= LAST_N_DAYS:365 GROUP BY ParticipantId, Participant.Name`
   - For planned budget on a specific board: `SELECT Description, Amount, Quantity, UnitPrice, Status, ExpenseType.Name FROM EstimatedExpense WHERE ExpenseSourceId = '<event id>'`
5. **Check topics and conflicts.** Compare the board topic with the experts' insights and inquiries to confirm real expertise.
   - `SELECT AccountId, COUNT(Id) insights FROM MedicalInsightAccount WHERE AccountId IN (<expert account ids>) GROUP BY AccountId`
   - Flag anyone who is a current-year heavy participant, has an unresolved Compliance agreement, or has no MSL contact. Do not exclude them yourself. Flag them for Medical Affairs.
6. **Write the shortlist.** Start with one line: "N approved experts match <topic>; X recommended, Y to review." Then a table: Expert | Tier | Specialty | Org | Expert status | Events last 24 months | Last event | Spend last 12 months | Flags | Recommendation (Recommend, Review, Avoid). End with the board budget so far (estimated versus actual from step 1) and the list of next steps.

## Guidelines
- Select experts on scientific merit and unmet advisory need, never on prescribing or sales value. The medical-commercial firewall applies. Sales may not nominate or select board members.
- Money amounts are for transparency and fair-market-value review only. Do not suggest payment amounts.
- Spend data may be sparse. If no expense rows come back, say no expense data is available to you. Do not invent values.
- Ask before creating or updating any event, participant or invitation.
- Do not discuss off-label or pre-approval content in the invitation text. Medical and Legal review the agenda.
- If a query fails with "No such column" or "is not supported", that field or object is hidden from you. Rerun the query without that field, or skip that step, and say which data is not available to you. Do not explore metadata or guess other fields.

## Business value
- **The problem:** Selecting advisory board members from spreadsheets risks reusing the same few experts and missing a cap or conflict.
- **Value lever:** Compliance risk and productivity. A documented shortlist with spend and history is defensible in review and faster to build.
- **KPIs to move:** Percent of board members with a documented selection rationale; share of new versus repeat experts; planned versus actual advisory board spend (from `MngEvent`).
- **Value math (illustrative):** If shortlist building takes 6 hours (assumption) per board and drops to 1 hour, then 8 boards a year save about 40 hours.
- **Who else benefits:** Medical Director, Compliance, Event operations, Finance.

## Example prompts
- "Who can we invite to the cardiology advisory board?"
- "Show experts with no event in the last two years."
- "What have we spent so far on the advisory board?"

## Objects used
`Expert`, `MngEvent`, `MngEventParticipant`, `EstimatedExpense`, `ExpenseParticipant`, `Expense`, `HealthcareProvider`, `Account`, `MedicalInsightAccount`
