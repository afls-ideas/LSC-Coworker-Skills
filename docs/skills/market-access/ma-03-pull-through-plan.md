# Skill: Market Access: Formulary Pull-Through

**Name:** Market Access: Formulary Pull-Through

**Persona:** Payer Account Manager, Brand Manager · **Area:** All

**When to use (description, max 255 characters):** Payer Account Manager or brand lead: after a formulary win, build a pull-through plan: which affiliated HCPs and targets to tell, approved messages, and call tracking. Use for "formulary win pull-through", "who do we tell".

## Steps

1. **Confirm the win.** Find the new or improved coverage and its effective date.
   - `SELECT Id, Name, FormularyId, Formulary.Name, Formulary.ReferenceRecord.Name, TierType, Status, EffectiveStartDate FROM FormularyItem WHERE ItemId = '<product id>' AND Status = 'Active' ORDER BY EffectiveStartDate DESC LIMIT 10`
   - If this returns nothing, ask the user for the payer, product and effective date, and continue on their word. State that it is user-supplied, not from CRM.
2. **Find the affiliated HCPs.** Use `ProviderAffiliation` between the payer-linked organization (health system, IDN or clinic network) and its clinicians.
   - `SELECT AccountId, Account.Name, RelatedAccountId, RelatedAccount.Name, Role, AffiliationStrengthType, IsPrimary FROM ProviderAffiliation WHERE RelatedAccountId = '<organization account id>' AND IsActive = true AND IsAccountPersonAccount = true`
3. **Keep only the user's targets.** "My targets" means territory alignment through `ProviderAcctTerritoryInfo`, not `OwnerId`.
   - `SELECT AccountId, Account.Name, Territory2.Name, LastProviderVisitDate, NextProviderVisitDate, YearToDatePrvdVisitCount FROM ProviderAcctTerritoryInfo WHERE AccountId IN (<HCP ids from step 2>) AND IsTargetedAccount = true AND IsActive = true`
   - Rank by lowest `YearToDatePrvdVisitCount` first, then oldest `LastProviderVisitDate`.
4. **Pull the approved messages.** Only quote what is approved.
   - `SELECT Name, ContentText, Priority, GroupName FROM ProductGuidance WHERE ProductReferenceRecordId = '<product id>' AND Type = 'Message' AND IsActive = true AND (EffectiveEndDate = null OR EffectiveEndDate >= TODAY) ORDER BY Priority`
5. **Track follow-through.** Count completed calls since the effective date, per target. Change `60` to the number of days since go-live.
   - `SELECT AccountId, COUNT(Id) FROM Visit WHERE AccountId IN (<target ids from step 3>) AND Status = 'Completed' AND ActualVisitStartTime = LAST_N_DAYS:60 GROUP BY AccountId`
6. **Write the pull-through plan.** One-line verdict ("N of M targets reached since go-live"). Then a table: HCP | Affiliation | Territory | Last call | Calls since go-live | Next action. Order: unreached targets first. Below it: the approved messages (verbatim, with `Name`), the coverage wording from the Field Access Messaging skill, and a weekly tracking line "reached / target".

## Guidelines
- If no rows come back, say no formulary, affiliation or target data is available to you. Do not invent values.
- Never write new claims about coverage, price or outcomes. Quote `ProductGuidance` only.
- Do not suggest sharing the plan's contract terms or rebates with HCPs; those are Market Access matters.
- Ask before creating tasks or planned calls for the user.
- If a query fails with "No such column" or "is not supported", that field or object is hidden from you. Rerun the query without that field, or skip that step, and say which data is not available to you. Do not explore metadata or guess other fields.

## Business value
- **The problem:** A formulary win has no effect until prescribers know about it; field communication is often late and untracked.
- **Value lever:** Revenue and access: faster awareness among affiliated targets shortens time to benefit from the win.
- **KPIs to move:** Days from effective date to first call per target (`Visit.ActualVisitStartTime`); percent of affiliated targets reached in 30 days; Rx lift in covered plans (outside CRM, from sales data).
- **Value math (illustrative):** 150 affiliated targets; reaching 20 percentage points more within 30 days (assumption) = 30 more prescribers informed in the first month.
- **Who else benefits:** Field reps, first-line managers, brand managers.

## Example prompts
- "We won tier 2 at the plan; who should we tell first?"
- "Build a pull-through plan for the new formulary position."
- "How many affiliated targets have we called since the win?"

## Objects used
`FormularyItem`, `Formulary`, `ProviderAffiliation`, `ProviderAcctTerritoryInfo`, `ProductGuidance`, `Visit`
