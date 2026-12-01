# Skill: Market Access: Formulary Status Lookup

**Name:** Market Access: Formulary Status Lookup

**Persona:** Payer Account Manager, Key Account Manager · **Area:** All

**When to use (description, max 255 characters):** Payer Account Manager or KAM: look up formulary tier, status, prior authorization, step therapy and effective dates for a product at a payer. Use for "is our brand on formulary at X", "what tier is it", "coverage status".

## Steps

1. **Resolve the payer and product.** Find the payer `Account` and the product (`Product2` or `LifeSciMarketableProduct`, Type Brand) the user means.
   - `SELECT Id, Name, Type FROM Account WHERE Name LIKE '<%payer name%>' LIMIT 10`
   - `SELECT Id, Name, ProductId, Type FROM LifeSciMarketableProduct WHERE Name LIKE '<%product name%>' AND IsCompetitorProduct = false LIMIT 10`
2. **Find the formularies.** A `Formulary` (UI label *Formulary*) belongs to a payer through `ReferenceRecordId`.
   - `SELECT Id, Name, FormularyType, Status, EffectiveStartDate, EffectiveEndDate, ReferenceRecord.Name FROM Formulary WHERE ReferenceRecordId = '<payer account id>' ORDER BY EffectiveStartDate DESC`
3. **Get the product's formulary items.** `FormularyItem` holds the coverage terms for one product on one formulary.
   - `SELECT Id, Name, FormularyId, Formulary.Name, ItemId, TierType, Status, PriorAuthorizationRequiredType, StepTherapyLimitType, HasQuantityLimit, QuantityLimitDescription, CopayAmount, TotalCoveredLifeCount, EffectiveStartDate, EffectiveEndDate FROM FormularyItem WHERE FormularyId IN (<formulary ids from step 2>) AND ItemId = '<product id>'`
   - For "all payers" questions, drop the Formulary filter and group: `SELECT Formulary.Name, TierType, Status, COUNT(Id) FROM FormularyItem WHERE ItemId = '<product id>' GROUP BY Formulary.Name, TierType, Status`
4. **Check currency.** An item is current only if `Status` is active and today falls between `EffectiveStartDate` and `EffectiveEndDate` (an empty end date means open-ended). Mark anything else "expired" or "future".
5. **Write the status answer.** Start with a one-line verdict ("Brand X is Tier 2, PA required, effective 1 Jan at Plan Y"). Then a table: Payer | Formulary | Tier | Status | PA | Step therapy | Quantity limit | Covered lives | Effective from-to. Sort by covered lives, highest first. Add the data date: the latest `LastModifiedDate` of the rows shown.

## Guidelines
- If no rows come back, say no formulary data is available to you for this payer or product. Do not invent values. `Formulary` and `FormularyItem` may be empty in this org; never infer a tier from memory or from other payers.
- Do not turn "preferred" or "covered" into a promotional claim. Field-safe wording comes from the Field Access Messaging skill.
- Copay and rebate questions are pricing questions: route to Market Access.
- Report `TotalCoveredLifeCount` as given; do not extrapolate.
- If a query fails with "No such column" or "is not supported", that field or object is hidden from you. Rerun the query without that field, or skip that step, and say which data is not available to you. Do not explore metadata or guess other fields.

## Business value
- **The problem:** Reps and account managers quote coverage from memory or stale decks, which creates compliance risk and missed pull-through.
- **Value lever:** Access and compliance risk: one source of truth for tier and restrictions at the moment of the conversation.
- **KPIs to move:** Share of covered lives with preferred or unrestricted status (`TotalCoveredLifeCount` by `TierType`); formulary items with `EffectiveEndDate` in the past; time to answer a coverage question (assumption: minutes vs. hours).
- **Value math (illustrative):** 20 coverage lookups per week × 15 min saved (assumption) = 5 hours per week.
- **Who else benefits:** Field reps, field reimbursement managers, brand team.

## Example prompts
- "Is our brand on formulary at Humana and what tier?"
- "Which plans require prior auth for the product?"
- "Show formulary status changes effective this quarter."

## Objects used
`Account`, `LifeSciMarketableProduct`, `Formulary`, `FormularyItem`
