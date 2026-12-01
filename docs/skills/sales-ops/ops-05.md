# Skill: Sales Ops: Product-Territory Availability

**Name:** Sales Ops: Product-Territory Availability

**Persona:** Sales Operations Analyst / Launch Lead · **Area:** All

**When to use (description, max 255 characters):** Sales ops analyst checking which products each territory may detail or sample, and gaps vs the launch plan. Use for "product availability by territory", "can territory X detail product Y", "launch readiness gaps".

## Steps

1. **Pick the product and scope.** Ask for the product (brand) and territory if not given. Availability rules live on `ProductTerritoryAvailability` (UI: Product Territory Availability); the rows resolved per territory live on `ProductTerrDtlAvailability` (UI: Product Territory Detailed Availability). `Purpose` is Visit (detailing) or Quote.
2. **Rules configured.**
   - `SELECT Product.Name, Territory.Name, AlignmentType, Purpose, Status FROM ProductTerritoryAvailability ORDER BY Product.Name LIMIT 100`
   - `AlignmentType` Territory Inclusion adds a territory; Territory Exclusion removes it. Only `Status = 'Active'` rules count; Draft, Queued and Inactive are not yet in force.
3. **Resolved availability by territory.**
   - `SELECT Territory.Name, Product.Name, ProductType, IsActive, Purpose FROM ProductTerrDtlAvailability WHERE IsActive = true ORDER BY Territory.Name LIMIT 200`
   - This is the answer to "what can this territory detail". A territory missing a product here cannot detail it.
4. **Product master check.**
   - `SELECT Name, Type, IsActive, LaunchDate, StartDate, EndDate, IsAvlForSamplingAllocation FROM LifeSciMarketableProduct WHERE Type = 'Brand' AND IsActive = true`
   - Compare each brand's `LaunchDate` with today: launched or launching within 90 days, but with no active availability row, is a launch gap. `IsAvlForSamplingAllocation = true` means the product can be sampled.
5. **Territories with targets but no products.**
   - `SELECT Territory2.Name, COUNT(Id) targets FROM ProviderAcctTerritoryInfo WHERE IsTargetedAccount = true GROUP BY Territory2.Name`
   - Territories here but absent from step 3 have targets and nothing to detail.
6. **Write the readout.** One-line verdict (for example "Brand X is available in 9 of 12 territories; 3 are gaps"). Then a matrix: Product (rows) by Territory (columns) with Available / Not available / Draft rule. Then a gaps list: Territory | Product | Why (no rule, rule Draft, rule Excluded) | Suggested action.

## Guidelines
- Availability here controls detailing and quoting, not sample eligibility by itself; sample limits are separate.
- If no rows come back, say no availability data is available to you. Do not invent values.
- Read-only. Ask before creating or activating any availability rule.
- Never imply a product may be promoted in a territory unless an active rule exists.
- If a query fails with "No such column" or "is not supported", that field or object is hidden from you. Rerun the query without that field, or skip that step, and say which data is not available to you. Do not explore metadata or guess other fields.

## Business value
- **The problem:** At launch, reps in some territories cannot select the new brand in the call, and nobody notices until call data is thin.
- **Value lever:** Time to therapy and revenue: closing the gap before launch week.
- **KPIs to move:** Territories with launch brand active (step 3); territories with targets but no products (step 5); rules stuck in Draft or Queued (step 2).
- **Value math (illustrative):** If 3 of 40 territories (assumption) miss the launch brand for 2 weeks and each makes 60 calls a week (assumption), about 360 calls lose the brand.
- **Who else benefits:** Launch lead, brand team, field managers.

## Example prompts
- "Which territories can detail Brand X?"
- "Are there launch gaps in product availability?"
- "Which territories have targets but no products assigned?"

## Objects used
`ProductTerritoryAvailability`, `ProductTerrDtlAvailability`, `LifeSciMarketableProduct`, `ProviderAcctTerritoryInfo`, `Territory2`
