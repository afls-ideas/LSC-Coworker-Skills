# Skill: Market Access: Payer Account Summary

**Name:** Market Access: Payer Account Summary

**Persona:** Payer Account Manager · **Area:** All

**When to use (description, max 255 characters):** Payer Account Manager: one-page summary of a payer, PBM or health plan: plans, member counts, contracts, open opportunities, stakeholders, recent activity. Use for "summarize payer X", "prep my Aetna account review", "payer account snapshot".

## Steps

1. **Find the payer account.** Search Account by name (use the CRM search for the name, then confirm the match with the user if more than one). Keep the `Id` and `Name`.
   - `SELECT Id, Name, Type, RecordType.Name, ParentId, Parent.Name, BillingState, Owner.Name FROM Account WHERE Name LIKE '<%payer name%>' LIMIT 10`
2. **Plans offered.** A payer's plans are `PurchaserPlan` records (UI label *Purchaser Plan*) linked by `PayerId`.
   - `SELECT Id, Name, PlanType, LineOfBusiness, SponsorType, PlanStatus, EffectiveFrom, EffectiveTo FROM PurchaserPlan WHERE PayerId = '<payer account id>' ORDER BY PlanStatus, Name`
3. **Member plans (aggregate only).** Count active member plans per plan. Never list a member, subscriber or member number.
   - `SELECT Plan.Name, COUNT(Id) FROM MemberPlan WHERE PayerId = '<payer account id>' AND Status = 'Active' GROUP BY Plan.Name`
   - Suppress any group with fewer than 10 members (show "<10").
4. **Contracts.** `Contract` is the payer agreement; ending soon is the most important signal.
   - `SELECT Id, ContractNumber, Status, StartDate, EndDate, ContractTerm, Owner.Name, SpecialTerms FROM Contract WHERE AccountId = '<payer account id>' ORDER BY EndDate DESC`
5. **Open opportunities and stakeholders.**
   - `SELECT Id, Name, StageName, Amount, CloseDate, NextStep, Owner.Name FROM Opportunity WHERE AccountId = '<payer account id>' AND IsClosed = false ORDER BY CloseDate`
   - `SELECT Contact.Name, Contact.Title, Roles, IsActive FROM AccountContactRelation WHERE AccountId = '<payer account id>' AND IsActive = true`
6. **Recent activity.** Last 90 days of tasks and meetings on the account.
   - `SELECT Subject, Type, Status, ActivityDate, Owner.Name FROM Task WHERE AccountId = '<payer account id>' AND ActivityDate >= LAST_N_DAYS:90 ORDER BY ActivityDate DESC LIMIT 15`
   - `SELECT Subject, StartDateTime, Owner.Name FROM Event WHERE AccountId = '<payer account id>' AND StartDateTime >= LAST_N_DAYS:90 ORDER BY StartDateTime DESC LIMIT 10`
7. **Write the account summary.** Start with a one-line verdict (relationship health, contract risk, next decision date). Then four sections: **Plans** (table: Plan | Type | Line of business | Status | Active members), **Contracts** (table: Number | Status | End date | Days left | Owner), **Pipeline and stakeholders** (opportunities, then people with role), **Recent activity** (bullets, newest first). End with "Gaps" listing what is empty and "Suggested next 3 actions". Keep it under one page.

## Guidelines
- "Days left" means `EndDate` minus today. Flag any contract under 180 days as "renewal window".
- If no rows come back, say no <plans / contracts / stakeholder> data is available to you. Do not invent values. `PurchaserPlan` and `MemberPlan` are visible to administrators only, so a rep will often see none.
- Aggregates only for members. Never show patient names, member numbers or subscriber details.
- Pricing, rebate and contract-term questions belong to Market Access and Legal. Quote status and dates; do not advise on terms.
- Ask before creating or updating any record, such as a task or a next step.
- If a query fails with "No such column" or "is not supported", that field or object is hidden from you. Rerun the query without that field, or skip that step, and say which data is not available to you. Do not explore metadata or guess other fields.

## Business value
- **The problem:** Payer account managers rebuild account context from five screens before every plan review, so prep is slow and renewal risk is easy to miss.
- **Value lever:** Productivity and access: one consistent snapshot per payer shortens prep and surfaces renewal windows earlier.
- **KPIs to move:** Prep time per payer meeting (assumption: self-reported); share of contracts with a renewal action opened 180+ days out (`Contract.EndDate` vs `Task.CreatedDate`); share of payer accounts with a mapped stakeholder (`AccountContactRelation` count).
- **Value math (illustrative):** 6 payer managers × 4 reviews per month × 45 min saved (assumption) = 18 hours per month back to payer engagement.
- **Who else benefits:** Key account managers, HEOR, contracting and sales leadership.

## Example prompts
- "Give me a summary of our Blue Cross account before Thursday's review."
- "Which plans does this payer have and what contracts are active?"
- "What happened with Aetna in the last 90 days?"

## Objects used
`Account`, `PurchaserPlan`, `MemberPlan`, `Contract`, `Opportunity`, `AccountContactRelation`, `Task`, `Event`
