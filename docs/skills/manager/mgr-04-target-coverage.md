# Skill: Manager: Target Coverage by Territory

**Name:** Manager: Target Coverage by Territory

**Persona:** First-line / district sales manager · **Area:** All

**When to use (description, max 255 characters):** Sales manager checking target coverage by territory: targeted accounts reached vs not reached, reach and call frequency. Use for "target coverage", "who haven't we seen", "reach and frequency", "untouched targets".

## Steps

1. **My territories and reps.**
   - `SELECT Territory2Id FROM UserTerritory2Association WHERE UserId = '<my user id>' AND IsActive = true`
   - `SELECT Id, Name FROM Territory2 WHERE ParentTerritory2Id IN (<my territory ids>) OR Id IN (<my territory ids>)`
   - `SELECT Territory2Id, UserId, User.Name FROM UserTerritory2Association WHERE Territory2Id IN (<territory ids>) AND IsActive = true`
2. **Targets per territory.** Targets are alignment records, never OwnerId.
   - `SELECT Territory2.Name, COUNT(Id) targets FROM ProviderAcctTerritoryInfo WHERE IsTargetedAccount = true AND IsActive = true AND Territory2Id IN (<territory ids>) GROUP BY Territory2.Name`
3. **Reached vs not reached.** Define the period (default: year to date or the last 90 days; ask if unclear). Reached means a completed call in the period.
   - `SELECT Territory2.Name, Account.Name, LastProviderVisitDate, YearToDatePrvdVisitCount, NextProviderVisitDate FROM ProviderAcctTerritoryInfo WHERE IsTargetedAccount = true AND IsActive = true AND Territory2Id IN (<territory ids>) ORDER BY Territory2.Name, LastProviderVisitDate ASC NULLS FIRST LIMIT 200`
   - Cross-check with actual calls, because the rollup can lag: `SELECT AccountId, COUNT(Id) calls FROM Visit WHERE Status = 'Completed' AND ActualVisitStartTime = LAST_N_DAYS:90 AND AccountId IN (<target account ids>) GROUP BY AccountId`
   - Reach % = targets with at least one completed call / total targets. Frequency = completed calls / reached targets.
4. **Unreached list.** List targets with no completed call in the period, with their last call date and whether a visit is planned (`NextProviderVisitDate`). Count and list must match: the number in the headline equals the rows shown.
5. **Write the coverage report.** One-line verdict ("Reach 72%, frequency 2.1 per reached target; 14 targets untouched"). Then a table per territory: Territory | Rep | Targets | Reached | Reach % | Avg frequency | Unreached | Planned next. Below it, list the top 10 unreached targets with last call date, and 2 or 3 recommended actions (for example reallocate calls from over-called accounts).

## Guidelines
- "My targets" means territory alignment (`ProviderAcctTerritoryInfo.IsTargetedAccount = true`), never OwnerId.
- Flag over-called accounts (frequency far above the team average) as well as unreached ones.
- If no alignment rows come back, say no target alignment data is available to you. Do not invent targets.
- Report counts and account names only; no patient-identifiable information.
- Ask before creating tasks or planned visits for unreached targets.
- If a query fails with "No such column" or "is not supported", that field or object is hidden from you. Rerun the query without that field, or skip that step, and say which data is not available to you. Do not explore metadata or guess other fields.

## Business value
Reference only; this section is not pasted into Coworker.

- **The problem:** Coverage gaps hide in territory rollups; high-value targets go unseen while others are over-called.
- **Value lever:** Revenue and productivity through better reach and frequency on the right accounts.
- **KPIs to move:** Reach % of targets; average frequency per reached target; targets with no call in 90 days (`LastProviderVisitDate`).
- **Value math (illustrative):** If 20 unreached targets per team receive one call each (assumption) and 10% convert to new prescribers (assumption), that is 2 new prescribers per cycle per team.
- **Who else benefits:** Territory planner, commercial excellence lead, reps.

## Example prompts
- "What's my target coverage by territory?"
- "Which targets haven't been seen in 90 days?"
- "Show reach and frequency for my team."

## Objects used
`ProviderAcctTerritoryInfo`, `Territory2`, `UserTerritory2Association`, `Visit`, `Account`, `User`
