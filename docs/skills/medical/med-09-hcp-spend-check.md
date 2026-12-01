# Skill: Compliance: HCP Transfer-of-Value Check

**Name:** Compliance: HCP Transfer-of-Value Check

**Persona:** Compliance Officer · **Area:** All

**When to use (description, max 255 characters):** Compliance check of one HCP's event participation and expenses year to date, flagging HCPs near a spend or frequency threshold for transparency reporting. Use for "HCP spend check", "transfer of value", "Sunshine Act".

## Steps

1. **Identify the HCP and the year.** Ask for the HCP name and the reporting year (default: the current calendar year to date). Match a Person Account.
   - `SELECT Id, Name FROM Account WHERE IsPersonAccount = true AND Name LIKE '<name pattern>' LIMIT 5`
   - If more than one match, ask which one.
2. **Event participation.** The participant may be the Account or a contact or expert linked to it.
   - `SELECT Id, MngEvent.Name, MngEvent.StartDateTime, MngEvent.MngEventType.Name, MngEvent.Status, ParticipantResponse, AttendanceStatus, DiscrepancyReason FROM MngEventParticipant WHERE ParticipantId = '<account id>' AND MngEvent.StartDateTime >= THIS_YEAR ORDER BY MngEvent.StartDateTime`
   - Count only `AttendanceStatus` of Attended or CheckInComplete as participation. `NoShow` and `Declined` do not count. List them separately.
   - `DiscrepancyReason` values such as MonetaryCapLimitReachedWarningCreation, MonetaryCapLimitReachedBlock and AccountUtilizationLimitReachedWarning are system warnings on the participant. Surface any that appear.
3. **Expenses allocated to the HCP.**
   - `SELECT Id, ExpenseId, Expense.ExpenseNumber, Expense.TransactionDate, Expense.Description, Expense.RelatedExpenseType.Name, Expense.RelatedExpenseType.IsIncludedInCap, Amount, MngEventId FROM ExpenseParticipant WHERE ParticipantId = '<account id>' AND Expense.TransactionDate >= THIS_YEAR ORDER BY Expense.TransactionDate`
   - Total = the sum of `Amount` for the year. Capped total = the sum where `IsIncludedInCap = true`.
   - If the participant link is the event participant record and not the account, repeat with the participant ids from step 2 (`ParticipantId IN (<participant ids>)`).
4. **Planned spend not yet incurred.** Include estimates for events the HCP is registered for and that have not happened.
   - `SELECT Id, ExpenseSourceId, ExpenseSource.Name, Description, Amount, Quantity, Status FROM EstimatedExpense WHERE ExpenseSourceId IN (<upcoming event ids from step 2>)`
   - Estimates are for the whole event, not for one HCP. Show the event total and the number of expected participants (`MngEvent.EstimatedParticipantCount`). Do not divide it by HCP unless the user asks, and label any division as an assumption.
   - Show planned separately from actual.
5. **Compare with the threshold.** Ask for the company annual cap and per-event cap. If the user gives none, do not invent one, and say that thresholds were not provided. Then show the totals with no flag. If given: near = 80% or more of the cap, over = above the cap. Frequency is the count of attended events in the year.
6. **Write the check.** Open with a verdict line: "<HCP>: total $X actual, $Y planned, N events attended, YTD <year>. Status: Under cap, Near cap or Over cap (or No threshold provided)." Then a table: Date | Event | Type | Expense type | Counts toward cap | Amount; then a one-line **Flags** list (near or over cap, system warnings, events with no matching expense). End with the actions: hold new invitations if near or over cap, and send to Compliance for review.

## Guidelines
- This is an aggregate transparency check for Compliance, not an adjudication. Reporting thresholds and which payments are reportable are set by company policy and law, so say so.
- Do not recommend whether to pay or invite the HCP. Do not suggest ways to stay under a cap.
- Currency is shown as stored (the org uses USD). State the currency.
- If no rows come back, say no event or expense data is available to you. Do not invent values. Event and expense data may not be visible to field roles.
- Ask before updating any participant, invitation or expense record.
- If a query fails with "No such column" or "is not supported", that field or object is hidden from you. Rerun the query without that field, or skip that step, and say which data is not available to you. Do not explore metadata or guess other fields.

## Business value
- **The problem:** Spend per HCP is spread across events and expense lines, so Compliance finds out about a breached cap after the fact.
- **Value lever:** Compliance risk. A single per-HCP view supports transparency reporting and prevents breaches.
- **KPIs to move:** HCPs over or near cap each quarter (from `ExpenseParticipant` sums); time to prepare a per-HCP reconciliation; events with a cap discrepancy flag.
- **Value math (illustrative):** If preparing a per-HCP reconciliation takes 1 hour (assumption) and 40 are checked at each quarter-end, a 10 minute check saves about 33 hours a quarter.
- **Who else benefits:** Event operations, Finance, Medical Affairs, Legal.

## Example prompts
- "How much have we spent on Dr. Smith this year?"
- "Which events has Dr. Lee attended YTD and what were the expenses?"
- "Is Dr. Garcia near the annual cap?"

## Objects used
`Account`, `MngEventParticipant`, `MngEvent`, `Expense`, `ExpenseParticipant`, `EstimatedExpense`, `ExpenseType`
