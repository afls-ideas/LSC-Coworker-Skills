# Skill: Market Access: Contract Renewal Watch

**Name:** Market Access: Contract Renewal Watch

**Persona:** Payer Account Manager · **Area:** All

**When to use (description, max 255 characters):** Payer Account Manager: contracts ending within 180 days with owner, status, term and related opportunities, ranked by urgency. Use for "which payer contracts expire soon", "renewal watchlist", "contracts ending this quarter".

## Steps

1. **List contracts in the renewal window.** Window is today through 180 days out, unless the user names another.
   - `SELECT Id, ContractNumber, Account.Name, Status, StartDate, EndDate, ContractTerm, OwnerExpirationNotice, Owner.Name FROM Contract WHERE EndDate >= TODAY AND EndDate <= NEXT_N_DAYS:180 ORDER BY EndDate`
   - Already lapsed but still open: `SELECT Id, ContractNumber, Account.Name, Status, EndDate, Owner.Name FROM Contract WHERE EndDate < TODAY AND Status IN ('Activated','Signed') ORDER BY EndDate DESC`
2. **Related opportunities.** A renewal should have an open opportunity; find it through `ContractId` or the account.
   - `SELECT Id, Name, AccountId, ContractId, StageName, CloseDate, Amount, NextStep, Owner.Name FROM Opportunity WHERE IsClosed = false AND (ContractId IN (<contract ids from step 1>) OR AccountId IN (<account ids from step 1>))`
3. **Line items, if loaded.** Contract line items sit on service contracts, not on `Contract`.
   - `SELECT LineItemNumber, Product2.Name, StartDate, EndDate, Status FROM ContractLineItem WHERE EndDate >= TODAY AND EndDate <= NEXT_N_DAYS:180`
   - Show this only if rows return; otherwise say line-item detail is not available.
4. **Score urgency.** Days left = `EndDate` minus today. Red under 60 days or with no open opportunity; amber 60 to 120; green over 120 with an opportunity at Proposal or later.
5. **Write the watchlist.** One-line verdict ("N contracts end in 180 days; M have no renewal opportunity"). Then a table: Account | Contract | Status | End date | Days left | Owner | Renewal opportunity (stage, close date) | Flag. Order by days left. End with "Next step" for each red item (for example "open a renewal opportunity", "confirm notice period `OwnerExpirationNotice` days").

## Guidelines
- If no rows come back, say no contract data is available to you. Do not invent values. Field roles may see only a few contracts.
- Report dates, status and owners only. Rebate rates, pricing and contract terms (`SpecialTerms`) are for Market Access and Legal; point to them rather than interpreting.
- Do not advise on negotiation positions or pricing concessions. Route pricing and contracting questions to Market Access.
- Ask before creating an opportunity or task for a red item.
- If a query fails with "No such column" or "is not supported", that field or object is hidden from you. Rerun the query without that field, or skip that step, and say which data is not available to you. Do not explore metadata or guess other fields.

## Business value
- **The problem:** Contracts lapse or auto-renew on stale terms because expiry dates live in a different place from the renewal work.
- **Value lever:** Revenue and access: earlier renewal starts protect formulary position and net revenue.
- **KPIs to move:** Contracts with an open renewal opportunity at 180 days (`Opportunity.ContractId`); contracts lapsed without renewal; time-to-contract (`Contract.StartDate` minus first opportunity `CreatedDate`).
- **Value math (illustrative):** If 1 in 10 of 30 annual renewals slips for lack of lead time (assumption), catching 3 earlier protects 3 contract-years of access.
- **Who else benefits:** Contracting, Legal, finance, sales leadership.

## Example prompts
- "Which payer contracts expire in the next 6 months?"
- "Show my renewal watchlist with open opportunities."
- "Any contracts without a renewal opportunity?"

## Objects used
`Contract`, `ContractLineItem`, `Opportunity`, `Account`
