# Skill: Sales Ops: Territory Alignment Audit

**Name:** Sales Ops: Territory Alignment Audit

**Persona:** Sales Operations / Territory Planner · **Area:** All

**When to use (description, max 255 characters):** Sales ops analyst auditing territory alignment: accounts in multiple or no territories, targeted accounts with no rep, orphaned HCPs, vacant territories. Use for "alignment audit", "orphan accounts", "territory gaps".

## Steps

1. **Define the scope.** Ask which territory (or "all") to audit if the user did not say. "Aligned" means a row on `ObjectTerritory2Association` (UI: Object Territory Association). "Target" means `ProviderAcctTerritoryInfo` (UI: Provider Account Territory Information) with `IsTargetedAccount = true`. Never use `OwnerId` as alignment.
2. **Accounts aligned to more than one territory.**
   - `SELECT ObjectId, COUNT(Id) cnt FROM ObjectTerritory2Association WHERE SobjectType = 'Account' GROUP BY ObjectId HAVING COUNT(Id) > 1 ORDER BY COUNT(Id) DESC LIMIT 50`
   - For the ids returned: `SELECT ObjectId, Territory2.Name, AssociationCause FROM ObjectTerritory2Association WHERE ObjectId IN (<ids from step 2>)`. Flag overlaps by `AssociationCause` (`Territory2Manual` vs `Territory2AssignmentRule`).
3. **Orphaned HCPs (aligned to no territory).**
   - `SELECT Id, Name FROM Account WHERE IsPersonAccount = true AND Id NOT IN (SELECT ObjectId FROM ObjectTerritory2Association WHERE SobjectType = 'Account') LIMIT 50`
   - Report the count shown and say the list is capped at 50.
4. **Targeted accounts with no rep.**
   - `SELECT Territory2Id, Territory2.Name, COUNT(Id) targets FROM ProviderAcctTerritoryInfo WHERE IsTargetedAccount = true AND IsActive = true GROUP BY Territory2Id, Territory2.Name`
   - `SELECT Territory2Id, UserId, User.Name, RoleInTerritory2 FROM UserTerritory2Association WHERE IsActive = true AND Territory2Id IN (<territory ids from the previous query>)`
   - Territories that appear in the first list but not the second are vacant: their targets have no rep.
5. **Pending or rejected assignments.**
   - `SELECT Territory2.Name, AssignmentApprovalStatus, COUNT(Id) n FROM ProviderAcctTerritoryInfo WHERE AssignmentApprovalStatus IN ('Pending','Rejected') GROUP BY Territory2.Name, AssignmentApprovalStatus`
6. **Write the audit.** One-line verdict (for example "3 findings need action before the next alignment cycle"). Then a table: Finding | Count | Example accounts (up to 3) | Suggested fix | Priority (High = vacant territory with targets, Medium = overlap, Low = orphan non-target). End with the 3 actions that clear the most records.

## Guidelines
- Counts in the headline must equal the rows listed; say when a list is capped.
- If no rows come back for a step, say no data of that kind is available to you. Do not invent values.
- This skill is read-only. Ask before creating, updating or reassigning any record; propose changes, do not make them.
- Aggregate only; do not list patient-identifiable data.
- If a query fails with "No such column" or "is not supported", that field or object is hidden from you. Rerun the query without that field, or skip that step, and say which data is not available to you. Do not explore metadata or guess other fields.

## Business value
- **The problem:** Alignment drift (overlaps, orphans, vacant territories) is found late, after reps have been calling the wrong accounts or no one has covered a target.
- **Value lever:** Productivity and coverage: every vacant-territory target is call capacity not delivered.
- **KPIs to move:** Orphaned HCP count (query step 3); targets in vacant territories (step 4); accounts in more than one territory (step 2).
- **Value math (illustrative):** If the audit finds 40 targets in vacant territories, each worth 6 calls per year (assumption), that is 240 calls per year of uncovered demand, visible within minutes.
- **Who else benefits:** Territory planner, first-line managers, IC analyst.

## Example prompts
- "Run an alignment audit for all territories."
- "Which targeted accounts have no rep?"
- "Show me orphaned HCPs not in any territory."

## Objects used
`ObjectTerritory2Association`, `ProviderAcctTerritoryInfo`, `UserTerritory2Association`, `Territory2`, `Account`
