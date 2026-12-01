# Skill: Manager: Sample Compliance Review

**Name:** Manager: Sample Compliance Review

**Persona:** First-line / district sales manager · **Area:** All

**When to use (description, max 255 characters):** Sales manager reviewing sample compliance: disbursements by rep vs provider sample limits, violations, warnings, unusual patterns. Use for "sample compliance", "over-limit samples", "sample disbursements by rep".

## Steps

1. **Scope.** Team reps from territory alignment (see the territory lookup in the team activity snapshot skill). Default period is the last 90 days (`LAST_N_DAYS:90`).
2. **Disbursements by rep and product.**
   - `SELECT OwnerId, Owner.Name, ProductName, COUNT(Id) disbursements, SUM(QuantityDisbursed) units FROM ProductDisbursement WHERE OwnerId IN (<team user ids>) AND DisbursementDate = LAST_N_DAYS:90 GROUP BY OwnerId, Owner.Name, ProductName`
3. **Violations and warnings.**
   - `SELECT Id, OwnerId, Owner.Name, DisbursementToAccount.Name, ProductName, QuantityDisbursed, DisbursementDate, Status, ViolationType, ViolationMessage, WarningType, WarningMessage, IsResolutionRequired FROM ProductDisbursement WHERE OwnerId IN (<team user ids>) AND DisbursementDate = LAST_N_DAYS:90 AND (ViolationType != null OR WarningType != null OR IsResolutionRequired = true) ORDER BY DisbursementDate DESC LIMIT 50`
4. **Versus limits.** Limits are per HCP and product on `ProviderSampleLimit` (the rule text is in `Rule`).
   - `SELECT Account.Name, Product.Name, PrvdSampleLmtTemplateName, Rule FROM ProviderSampleLimit WHERE AccountId IN (<disbursed account ids>)`
   - Disbursed per HCP and product: `SELECT DisbursementToAccountId, ProductName, SUM(QuantityDisbursed) units FROM ProductDisbursement WHERE OwnerId IN (<team user ids>) AND DisbursementDate = THIS_YEAR GROUP BY DisbursementToAccountId, ProductName`
   - Compare units to the limit stated in `Rule`. If the rule text cannot be parsed to a number, show it and say the limit needs manual review.
5. **Unusual patterns.** Flag: one rep far above the team average; repeated disbursements to the same HCP in a short window; disbursements with `IsDisbursed = false` or unsigned (`IsSignatureCaptured = false`); disbursements not linked to a visit (`VisitId = null`).
6. **Write the review.** One-line verdict ("N disbursements, M violations, K reps to follow up"). Table: Rep | Disbursements | Units | Violations | Warnings | Unsigned | Flag. Then a list of the flagged items with date, HCP, product, and the system message. End with suggested follow-ups for the manager.

## Guidelines
- Facts only: describe a pattern as "unusual versus team average", never as misconduct. Escalation decisions belong to the manager and Compliance.
- Limit rules are compliance controls; do not suggest ways to work around them.
- Aggregates and HCP names only; no patient-identifiable data.
- If no disbursement or limit rows come back, say no sample data is available to you. Do not invent values. Samples can be restricted by role.
- Ask before creating any task or record.
- If a query fails with "No such column" or "is not supported", that field or object is hidden from you. Rerun the query without that field, or skip that step, and say which data is not available to you. Do not explore metadata or guess other fields.

## Business value
Reference only; this section is not pasted into Coworker.

- **The problem:** Sample compliance is checked after the fact in audits, and exceptions surface late.
- **Value lever:** Compliance risk reduction through earlier detection of limit breaches and missing signatures.
- **KPIs to move:** Violations per 100 disbursements (`ViolationType`); unsigned disbursements (`IsSignatureCaptured`); unresolved items (`IsResolutionRequired`).
- **Value math (illustrative):** If monthly review catches 5 exceptions per team before an audit (assumption) and each costs 2 hours to remediate later (assumption), that avoids about 10 hours of rework per team per month.
- **Who else benefits:** Compliance, sales operations, field reps.

## Example prompts
- "Review sample compliance for my team."
- "Any reps over their sample limits?"
- "Show disbursement violations this quarter."

## Objects used
`ProductDisbursement`, `ProviderSampleLimit`, `Account`, `User`
