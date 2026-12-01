# Skill: KAM: Contract Status

**Name:** KAM: Contract Status

**Persona:** Key Account Manager · **Area:** All

**When to use (description, max 255 characters):** Key Account Manager: check contract status at an account. Use for "active contracts for this account", "when does the contract end", "renewal window", "contract line items". Status only, no pricing advice.

## Steps

1. **Contracts for the account.**
   - `SELECT Id, ContractNumber, Status, StartDate, EndDate, ContractTerm, OwnerExpirationNotice, ActivatedDate, Description FROM Contract WHERE AccountId = '<account id>' ORDER BY EndDate`
   - **Active** means `Status` is Activated or Signed and `EndDate` is on or after today. **Expired** means `EndDate` before today.
2. **Renewal window.** Days to end = `EndDate` minus today. `OwnerExpirationNotice` is the notice period in days (for example 60); the **renewal window opens** when days to end is at or below that value. If it is blank, use 90 and say so.
3. **Line items.** `ContractLineItem` is the service-contract line item; it links to a `ServiceContract`, not directly to `Contract`.
   - `SELECT LineItemNumber, Product2.Name, Status, StartDate, EndDate, Quantity FROM ContractLineItem WHERE ServiceContract.AccountId = '<account id>' ORDER BY EndDate`
   - Field reps often see no line items. Do not return `UnitPrice`, `Discount` or `TotalPrice`.
4. **Write the contract status.** One-line verdict (counts of active, expiring within the window, expired). Then a table: Contract | Status | Start | End | Days to end | Renewal window (Open or Not yet) | Line items (count). If any contract is in the window, add "Hand to Market Access for renewal discussion."

## Guidelines
- Status only. Do not summarize pricing, discounts, rebates or special terms, and do not advise on negotiation. Contracting and pricing questions go to Market Access (and Legal).
- Do not paste `SpecialTerms` or `Description` text unless the user asks; if so, quote it verbatim and do not interpret.
- If no Contract rows come back, say no contract data is available to you (it is sparse and often hidden from field reps). Do not invent values.
- If no ContractLineItem rows come back, say no line-item data is available to you.
- Read only. Ask before creating or updating any record.
- If a query fails with "No such column" or "is not supported", that field or object is hidden from you. Rerun the query without that field, or skip that step, and say which data is not available to you. Do not explore metadata or guess other fields.

## Business value
- **The problem:** Contract end dates are discovered late, leaving no time to prepare renewals.
- **Value lever:** Revenue protection and compliance: early renewal visibility with a clean handoff to Market Access.
- **KPIs to move:** Contracts renewed before expiry; contracts entering the window with an owner assigned; days between window open and Market Access engagement.
- **Value math (illustrative):** Preventing 1 lapse a year (assumption) of an average contract worth 500,000 (assumption) protects 500,000.
- **Who else benefits:** Market Access, Legal, finance.

## Example prompts
- "What contracts are active at this health system?"
- "When does the contract end and is the renewal window open?"
- "List the contract line items for this account."

## Objects used
`Contract`, `ContractLineItem`
