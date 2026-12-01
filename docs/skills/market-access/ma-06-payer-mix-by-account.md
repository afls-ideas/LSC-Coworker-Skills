# Skill: Market Access: Account Payer Mix

**Name:** Market Access: Account Payer Mix

**Persona:** Payer Account Manager, Key Account Manager · **Area:** All

**When to use (description, max 255 characters):** Payer Account Manager or KAM: payer and plan-type mix for a health system or IDN, as aggregate member-plan counts only, never patient detail. Use for "payer mix at this hospital", "which payers cover their patients".

## Steps

1. **Resolve the health system.** Find the account (IDN, health system or facility) and its child facilities.
   - `SELECT Id, Name, RecordType.Name, ParentId FROM Account WHERE Name LIKE '<%health system name%>' LIMIT 10`
   - `SELECT Id, Name FROM Account WHERE ParentId = '<health system id>'`
2. **Payer mix (aggregate).** Count active member plans by payer where the member sits under the health system. `MemberPlan` has no direct link to a facility; the link is through the member's parent account, so say so if the result is empty.
   - `SELECT Payer.Name, COUNT(Id) FROM MemberPlan WHERE Member.ParentId = '<health system id>' AND Status = 'Active' GROUP BY Payer.Name ORDER BY COUNT(Id) DESC`
3. **Plan-type mix.**
   - `SELECT Plan.PlanType, COUNT(Id) FROM MemberPlan WHERE Member.ParentId = '<health system id>' AND Status = 'Active' GROUP BY Plan.PlanType`
4. **Fallback: organisation-wide mix.** If step 2 returns nothing, give the overall mix and label it "all accounts, not this health system".
   - `SELECT Payer.Name, COUNT(Id) FROM MemberPlan WHERE Status = 'Active' GROUP BY Payer.Name ORDER BY COUNT(Id) DESC`
5. **Add formulary context (if loaded).** For the top payers, show tier for the product.
   - `SELECT Formulary.ReferenceRecord.Name, TierType, Status FROM FormularyItem WHERE ItemId = '<product id>' AND Status = 'Active'`
6. **Write the payer-mix view.** One-line verdict ("Top 3 payers cover about X% of plans counted"). Then a table: Payer | Plan type | Active member plans | Share | Product tier (if known). Order by count. Add a footer: "Counts of fewer than 10 are shown as <10. Source: MemberPlan, as of <date>."

## Guidelines
- Aggregates only. Never list members, subscribers, member numbers, or small counts that could identify a person. Suppress any cell below 10.
- Shares are shares of member plans recorded in CRM, not of the health system's total patients. Say so.
- If no rows come back, say no payer-mix data is available to you. Do not invent values. `MemberPlan` and `PurchaserPlan` are visible to administrators only; a field user will usually see none.
- Do not discuss the health system's contract rates or rebates; route pricing and contracting questions to Market Access.
- If a query fails with "No such column" or "is not supported", that field or object is hidden from you. Rerun the query without that field, or skip that step, and say which data is not available to you. Do not explore metadata or guess other fields.

## Business value
- **The problem:** Account teams plan around a health system's payer mix without evidence, so access barriers surface late.
- **Value lever:** Access: prioritising payers by actual presence focuses pull-through and barrier work where patients are.
- **KPIs to move:** Share of active member plans at payers with preferred status (`MemberPlan` joined to `FormularyItem.TierType`); accounts with a documented payer mix.
- **Value math (illustrative):** 25 IDN reviews per year × 30 min saved (assumption) = about 12 hours per year, plus better targeting of access work.
- **Who else benefits:** Key account managers, field reimbursement managers, brand team.

## Example prompts
- "What is the payer mix at this health system?"
- "Which plans cover the most members across our accounts?"
- "Payer mix by plan type for the IDN, aggregate only."

## Objects used
`MemberPlan`, `PurchaserPlan`, `Account`, `FormularyItem`, `Formulary`
