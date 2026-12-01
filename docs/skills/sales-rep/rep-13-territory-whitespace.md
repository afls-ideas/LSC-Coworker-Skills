# Skill: Rep: Territory Whitespace

**Name:** Rep: Territory Whitespace

**Persona:** Pharma sales rep · **Area:** All

**When to use (description, max 255 characters):** Pharma sales rep hunting untapped potential: "territory whitespace", "which targets never heard about product X", "HCPs I have only detailed once". Targets not detailed, or detailed once, on products available in my territory.

## Steps

1. **Products available in my territory.** Availability comes from territory product setup.
   - `SELECT ProductId, Product.Name, AlignmentType, Status FROM ProductTerritoryAvailability WHERE TerritoryId IN (<my territory ids>) AND Status = 'Active' AND Purpose = 'Visit'`
   - Get territory ids with `SELECT Territory2Id FROM UserTerritory2Association WHERE UserId = '<my user id>' AND IsActive = true`.
   - Exclude rows with `AlignmentType = 'Territory Exclusion'`. If no rows come back, say no product availability data is available to you and stop.
2. **My targeted HCPs.** "My targets" means territory alignment, never `OwnerId`.
   - `SELECT AccountId, Account.Name, Account.BillingCity, Advocacy_Score__c, LastProviderVisitDate FROM ProviderAcctTerritoryInfo WHERE Territory2Id IN (<my territory ids>) AND IsTargetedAccount = true AND IsActive = true AND Account.IsPersonAccount = true`
3. **How often each HCP was detailed on each product.** Count completed detailings up to today.
   - `SELECT ProviderVisitAccountId, ProductId, COUNT(Id) n, MAX(PrvdVisitPlannedStartTime) lastDetailed FROM ProviderVisitProdDetailing WHERE ProviderVisitAccountId IN (<target account ids>) AND ProviderVisitStatus = 'Completed' AND PrvdVisitPlannedStartTime <= TODAY GROUP BY ProviderVisitAccountId, ProductId`
4. **Build the grid.** For every target x available product:
   - Never detailed: no row. This is whitespace.
   - Detailed once: n = 1. This is thin coverage.
   - Detailed 2 or more times: covered. Exclude.
5. **Check eligibility signals (optional, if the user asks for a specific product).** Match the HCP's primary specialty to the product's focus, and drop mismatches.
   - `SELECT AccountId, Specialty.Name FROM HealthcareProviderSpecialty WHERE AccountId IN (<whitespace account ids>) AND IsPrimarySpecialty = true`
   - If the product's target specialty is unknown, say so and do not guess. Show the list unfiltered.
6. **Rank.** Order by advocacy, then by days since the last visit. Cap at the top 15 per product.
7. **Write the whitespace report.** One-line headline ("42 target-product gaps: 28 never detailed, 14 detailed once"), then a table per product: HCP | City | Specialty | Times detailed | Last detailed | Why now. End with a suggested next step: add the top five to this week's call plan.

## Guidelines
- Whitespace shows opportunity in detailing coverage, not prescribing potential. Do not claim an HCP would prescribe.
- Only detail products the HCP is eligible for. Check availability and any restriction (`ProductTerritoryAvailability.AlignmentType`).
- Do not add messages here. Use the pre-call brief for approved key messages. Off-label topics go to Medical through a Medical Inquiry.
- Planned (future) detailings do not count as coverage. Mention them as "already planned" if any are found.
- If no rows come back, say no <detailing/availability> data is available to you. Do not invent values.
- If a query fails with "No such column" or "is not supported", that field or object is hidden from you. Rerun the query without that field, or skip that step, and say which data is not available to you. Do not explore metadata or guess other fields.

## Business value
- **The problem:** Reps keep calling on the products they know, leaving eligible HCPs unaware of other available products.
- **Value lever:** Revenue and portfolio reach. Closing coverage gaps expands the products each target hears about.
- **KPIs to move:** Product reach (targets detailed per available product); share of target-product pairs with 2 or more detailings; new-product first-detail rate within 60 days of availability.
- **Value math (illustrative):** If a rep closes 20 target-product gaps a quarter (assumption) and 10% convert to regular prescribers (assumption) at 1,500 USD a quarter each (assumption), that is about 3,000 USD per quarter per rep.
- **Who else benefits:** Brand managers (launch reach), sales operations, first-line managers.

## Example prompts
- "Show me the whitespace in my territory."
- "Which targets have never been detailed on <product>?"
- "Who have I only seen once about this brand?"

## Objects used
`ProductTerritoryAvailability`, `ProviderVisitProdDetailing`, `ProviderAcctTerritoryInfo`, `UserTerritory2Association`, `HealthcareProviderSpecialty`
