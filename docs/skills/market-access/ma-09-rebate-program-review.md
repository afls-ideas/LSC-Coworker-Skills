# Skill: Market Access: Rebate Program Review

**Name:** Market Access: Rebate Program Review

**Persona:** Payer Account Manager, Market Access Analyst · **Area:** All

**When to use (description, max 255 characters):** Payer Account Manager or analyst: internal view of rebate programs, enrolled members, status and payout periods. Use for "rebate program status", "payout period summary", "who is enrolled". Descriptive only; no pricing advice.

## Steps

1. **List the programs.** `RebateProgram` (UI label *Rebate Program*) holds the program definition.
   - `SELECT Id, Name, ProgramReferenceNumber, Status, Frequency, ExecutionType, StartDate, EndDate, GracePeriodDayCount, PayoutCalculationDayCount FROM RebateProgram ORDER BY StartDate DESC`
2. **Members by program.** Enrolled accounts and their cumulative payout.
   - `SELECT RebateProgram.Name, Account.Name, MemberStatus, LastActivationDate, LastDeactivationDate, CumulativePayoutAmount, IsPayoutCalcSkipped FROM RebateProgramMember WHERE RebateProgramId = '<program id>' ORDER BY CumulativePayoutAmount DESC`
   - Count by status: `SELECT RebateProgram.Name, MemberStatus, COUNT(Id) FROM RebateProgramMember GROUP BY RebateProgram.Name, MemberStatus`
3. **Payout periods.**
   - `SELECT RebateProgram.Name, Name, StartDate, EndDate, PayoutCalculationDate, Status, MemberPayoutCount, TotalApprovedAmount, TotalRejectedAmount, LastCalculationDate FROM RebateProgramPayoutPeriod WHERE RebateProgramId = '<program id>' ORDER BY StartDate DESC`
4. **Spot exceptions.** Flag members with `IsPayoutCalcSkipped = true`, periods whose `PayoutCalculationDate` has passed but `Status` is not complete, and programs with `EndDate` in the next 90 days.
5. **Write the review.** One-line verdict ("N active programs, M members, last period approved X, rejected Y"). Then: **Programs** (table: Program | Status | Frequency | Start | End), **Members** (table: Program | Active | Inactive | Cumulative payout), **Payout periods** (table: Period | Calculation date | Status | Members paid | Approved | Rejected), **Exceptions** (bullets). Order by start date, newest first.

## Guidelines
- Rebate objects are administrator-only. If no rows come back, say no rebate data is available to you. Do not invent values.
- This is an internal descriptive view. Do not recommend rebate rates, offers, thresholds or contract terms, and never share amounts with the field or outside the company. Pricing and contracting questions go to Market Access and Legal.
- Report amounts exactly as stored, with the currency; do not compute net price or best-price effects.
- Ask before creating or updating any record.
- If a query fails with "No such column" or "is not supported", that field or object is hidden from you. Rerun the query without that field, or skip that step, and say which data is not available to you. Do not explore metadata or guess other fields.

## Business value
- **The problem:** Rebate status and payouts are checked in finance extracts, so account managers go into payer talks without current program facts.
- **Value lever:** Compliance risk and productivity: one internal view of enrollment and payouts reduces reconciliation surprises.
- **KPIs to move:** Payout periods calculated on time (`PayoutCalculationDate` vs `LastCalculationDate`); rejected share of paid amount (`TotalRejectedAmount` over total); members with skipped calculations.
- **Value math (illustrative):** 2 analysts × 3 hours per month of manual status gathering saved (assumption) = 72 hours per year.
- **Who else benefits:** Finance, contracting, Legal, government pricing.

## Example prompts
- "Show rebate programs and their members."
- "How did the last payout period go?"
- "Any rebate members with skipped payout calculations?"

## Objects used
`RebateProgram`, `RebateProgramMember`, `RebateProgramPayoutPeriod`, `Account`
