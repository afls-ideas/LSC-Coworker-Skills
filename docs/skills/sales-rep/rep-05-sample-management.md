# Skill: Rep: Sample Allowance Check

**Name:** Rep: Sample Allowance Check

**Persona:** Pharma sales rep · **Area:** All

**When to use (description, max 255 characters):** Pharma sales rep checking samples: "can I drop samples with Dr. X", "sample limit for this HCP", "who is near their sample cap". Shows limit rules, recent drops by HCP and product, and compliance reminders.

## Steps

1. **Find the HCP and the product.** Use the Person Account (never Contact). If no product is named, check all products.
2. **Read the limit rules.** The limit is stored as a rule on the sample limit and its template.
   - `SELECT Id, Product.Name, Rule, PrvdSampleLmtTemplateName FROM ProviderSampleLimit WHERE AccountId = '<HCP account id>'`
   - `SELECT DeveloperName, MasterLabel, RuleExpression, RuleCondition, DiscrepancyAlertType, IsLawBased, IsActive FROM ProviderSampleLimitTemplate WHERE IsActive = true`
   - Quote the `Rule` text as written. Do not compute a numeric limit if the rule does not state one. Mark `IsLawBased` limits as legal limits.
3. **Count what was already dropped.**
   - `SELECT Id, ProductName, QuantityDisbursed, DisbursementDate, Status, IsDisbursed, VisitId FROM ProductDisbursement WHERE DisbursementToAccountId = '<HCP account id>' AND IsDisbursed = true AND DisbursementDate = THIS_YEAR ORDER BY DisbursementDate DESC`
   - Total `QuantityDisbursed` by product for the calendar year. If the rule period is different (for example a rolling window), apply that period.
4. **Find HCPs near the limit (only if asked).** Work from my targets in `ProviderAcctTerritoryInfo` and compare disbursed totals with the stated limit. Report only those that are at 80% or more.
   - `SELECT DisbursementToAccountId, ProductName, SUM(QuantityDisbursed) qty FROM ProductDisbursement WHERE IsDisbursed = true AND DisbursementDate = THIS_YEAR GROUP BY DisbursementToAccountId, ProductName`
5. **Check for open warnings.**
   - `SELECT ProductName, WarningType, WarningMessage, ViolationType, ViolationMessage, IsResolutionRequired FROM ProductDisbursement WHERE DisbursementToAccountId = '<HCP account id>' AND IsResolutionRequired = true`
6. **Write the answer.** One-line verdict ("OK to drop up to X" only if the rule states X; otherwise "limit rule found, confirm in the app"). Then a table: Product | Limit rule | Disbursed this period | Remaining (if computable) | Last drop. Finish with three compliance reminders (see Guidelines).

## Guidelines
- Samples are only for HCPs licensed to prescribe. Obtain a signature at the drop and record it in the visit. Samples are never for personal use, and are never sold or traded.
- If the rule is unclear, say so and ask the user to check with the sample accountability contact. Do not guess a number.
- Drop-ship sample requests (`ProviderVisitRqstSample`) have no rows in this org, so do not report requested samples.
- If no rows come back, say no sample data is available to you. Do not invent values.
- Ask before creating any sample or disbursement record.
- If a query fails with "No such column" or "is not supported", that field or object is hidden from you. Rerun the query without that field, or skip that step, and say which data is not available to you. Do not explore metadata or guess other fields.

## Business value
- **The problem:** Reps find sample limits only when the app blocks a drop, or worse, after an audit finding. Over-allocation is a direct compliance risk.
- **Value lever:** Compliance risk and productivity. A clear, rule-based view avoids rejected transactions and unplanned call-backs.
- **KPIs to move:** Sample limit discrepancies per quarter (`ProductDisbursement.ViolationType` not null); disbursement records needing resolution (`IsResolutionRequired`); rep time spent reconciling samples.
- **Value math (illustrative):** If 5% of 400 drops a quarter (assumption) trigger a discrepancy that costs 30 minutes to resolve (assumption), avoiding half of them saves about 5 hours a quarter per 400 drops.
- **Who else benefits:** Sales compliance, field operations, first-line managers.

## Example prompts
- "Can I leave samples with Dr. Nguyen?"
- "How many samples has Dr. Khan received this year?"
- "Which of my HCPs are close to their sample limit?"

## Objects used
`ProviderSampleLimit`, `ProviderSampleLimitTemplate`, `ProductDisbursement`, `ProviderVisitRqstSample`, `ProviderAcctTerritoryInfo`
