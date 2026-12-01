# Skill: Events: Budget Tracker

**Name:** Events: Budget Tracker

**Persona:** Brand / Events Manager · **Area:** All

**When to use (description, max 255 characters):** Brand or events manager tracking event spend: budget pots, allocations to events, estimated vs actual expenses, remaining headroom. Say "event budget", "how much budget is left", "estimated vs actual event spend".

## Steps

1. **Budget pots.** Start from the budget records.
   - `SELECT Id, Name, Type, Status, PeriodName, PeriodStartDate, PeriodEndDate, Amount, UtilizedAmount, EstimatedUtilizationAmount, ParentBudget.Name FROM Budget WHERE Status IN ('Planned','Active') ORDER BY PeriodStartDate`
   - Headroom = `Amount` minus `UtilizedAmount` minus `EstimatedUtilizationAmount`. Do not double-count: state that estimates are not yet spent.
2. **Allocations to events.** Each `MngEventBudget` ties a budget to one event.
   - `SELECT Id, MngEvent.Name, MngEvent.Status, MngEvent.StartDateTime, Budget.Name, AllocatedAmount, TotalEstimatedExpenseAmount, TotalActualExpenseAmount, DF26_Approval_State__c, DF26_Requested_Amount__c, DF26_Previous_Amount__c, DF26_Reason__c FROM MngEventBudget WHERE BudgetId = '<budget id>' ORDER BY MngEvent.StartDateTime`
   - Variance = `TotalEstimatedExpenseAmount` minus `AllocatedAmount` (over when positive). For completed events use `TotalActualExpenseAmount` minus `TotalEstimatedExpenseAmount`.
3. **Expense detail for one event.** Estimates and actuals line by line.
   - `SELECT ExpenseType.Name, Amount, Quantity, UnitPrice, Status FROM EstimatedExpense WHERE ExpenseSourceId = '<event id>' ORDER BY Amount DESC`
   - `SELECT RelatedExpenseType.Name, Amount, TransactionDate, Description, ExpenseSystemIntegrationStatus FROM Expense WHERE ExpenseOriginId = '<event id>' ORDER BY TransactionDate`
   - Flag expenses with no matching estimate (`EstimatedExpenseId` null) and any with an integration error status.
4. **Pending budget changes.** `SELECT MngEvent.Name, DF26_Approval_State__c, DF26_Requested_Amount__c, DF26_Previous_Amount__c, DF26_Decision_Comment__c FROM MngEventBudget WHERE DF26_Approval_State__c IN ('Submitted for Approval','Rejected')`. List them as items waiting on a decision.
5. **Write the budget tracker.** Start with a one-line verdict, for example "Program budget 80% committed, 2 events over allocation". Then a table: Budget | Amount | Utilized | Estimated | Headroom. Then a table of events: Event | Date | Allocated | Estimated | Actual | Variance | Approval state. Order by largest overspend risk first. Close with up to 3 actions (re-allocate, submit change, review unplanned spend).

## Guidelines
- Currency is shown as stored (USD). Do not convert.
- "Committed" means actual plus estimated; "spent" means actual only. Say which one you use.
- If `Budget`, `MngEventBudget` or `Expense` returns no rows, say no budget data is available to you. Do not invent values. Event and budget data may not be visible to field reps.
- Do not approve, reject or change any allocation. Ask before creating or updating any record.
- Healthcare-professional payments and fair-market-value questions go to Compliance; pricing and contracting questions go to Market Access.
- If a query fails with "No such column" or "is not supported", that field or object is hidden from you. Rerun the query without that field, or skip that step, and say which data is not available to you. Do not explore metadata or guess other fields.

## Business value
- **The problem:** Event spend is spread over budgets, allocations, estimates and actuals, so overruns are found after the money is gone.
- **Value lever:** Compliance risk and productivity: early visibility of variance and pending approvals keeps spend in policy and speeds reallocation.
- **KPIs to move:** Estimate-to-allocation variance (`MngEventBudget`); actual-to-estimate variance after events; budget utilization (`Budget.UtilizedAmount` / `Amount`); pending approvals aged (`DF26_Approval_State__c`).
- **Value math (illustrative):** If an events manager spends 3 hours a month (assumption) reconciling budgets by hand and this takes 20 minutes, about 2.7 hours a month are saved. If one overrun a quarter is caught early (assumption), the avoided overspend equals its variance.
- **Who else benefits:** Finance, Compliance, brand leadership.

## Example prompts
- "How much of the program budget is left?"
- "Estimated vs actual spend for the events this quarter."
- "Which events are over their allocated budget?"

## Objects used
`Budget`, `MngEventBudget`, `EstimatedExpense`, `Expense`, `MngEvent`
