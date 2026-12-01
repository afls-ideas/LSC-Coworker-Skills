# Skill: MSL: Territory KOL Engagement Plan

**Name:** MSL: Territory KOL Engagement Plan

**Persona:** Medical Science Liaison · **Area:** All

**When to use (description, max 255 characters):** MSL planning view of my territory KOLs by tier: last MSL interaction, engagement gaps and who to see next. Use for "my KOL plan", "which KOLs haven't I seen", "MSL engagement gaps", "plan my MSL quarter".

## Steps

1. **Build the KOL list from territory alignment.** "My KOLs" means accounts aligned to my territory through `ProviderAcctTerritoryInfo`, never `OwnerId`.
   - `SELECT Territory2Id, Territory2.Name FROM UserTerritory2Association WHERE UserId = '<my user id>'`
   - `SELECT AccountId, Account.Name, Account.KOL_Tier__c, Account.LSDO_Influence_Rating__c, IsTargetedAccount, Territory2.Name FROM ProviderAcctTerritoryInfo WHERE Territory2Id IN (<territory ids from step 1>) AND IsActive = true AND Account.IsPersonAccount = true`
   - Keep accounts where `KOL_Tier__c` is Global, National or Regional. Also keep any whose `HealthcareProvider.Classification` is Key Opinion Leader:
     `SELECT AccountId, Specialties, Classification, IsSpeaker FROM HealthcareProvider WHERE AccountId IN (<account ids from above>) AND Classification = 'Key Opinion Leader'`
   - Tier order is Global, then National, then Regional, then untiered.
2. **Last MSL interaction.** Use MSL visits only, record type `LSDO_PH_MSL_Visit`. Sales calls do not count.
   - `SELECT AccountId, MAX(ActualVisitStartTime) lastMsl, COUNT(Id) msl_visits FROM Visit WHERE AccountId IN (<KOL account ids>) AND RecordType.DeveloperName = 'LSDO_PH_MSL_Visit' AND Status = 'Completed' AND ActualVisitStartTime <= TODAY GROUP BY AccountId`
   - A KOL with no row has never had a completed MSL visit.
3. **Planned MSL visits.**
   - `SELECT AccountId, PlannedVisitStartTime FROM Visit WHERE AccountId IN (<KOL account ids>) AND RecordType.DeveloperName = 'LSDO_PH_MSL_Visit' AND Status = 'Planned' AND PlannedVisitStartTime >= TODAY`
4. **Open scientific hooks.** Open questions are reasons to meet.
   - `SELECT AccountId, COUNT(Id) open_inquiries FROM Inquiry WHERE AccountId IN (<KOL account ids>) AND Status != 'Responded' GROUP BY AccountId`
   - `SELECT AccountId, COUNT(Id) insights FROM MedicalInsightAccount WHERE AccountId IN (<KOL account ids>) GROUP BY AccountId`
5. **Flag engagement gaps.** The default cadence is: Global every 60 days, National every 90 days, Regional every 180 days (assumption: use the cadence the user gives, if any).
   - **Gap** = days since last MSL visit is over the cadence, or no visit, and nothing is planned.
   - **Covered** = a visit is planned in the next 30 days.
6. **Write the plan.** Start with one line: "N KOLs in <territory>: X covered, Y gaps, Z never met." Then a table: KOL | Tier | Specialty | Last MSL visit | Days since | Planned | Open inquiries | Status (Gap, Covered or On track). Sort gaps first, then by tier. Close with a short list of the top 5 KOLs to see next. For each, give a scientific reason from an open inquiry or insight, not a commercial one.

## Guidelines
- Prioritise by scientific need and medical strategy. Do not rank by sales volume or `IsTargetedAccount`. Targeting is shown for information only, because of the medical-commercial firewall.
- If no `ProviderAcctTerritoryInfo` rows come back, say no territory-aligned KOL data is available to you. Do not invent values.
- "Last visit" counts completed visits up to today only.
- Ask before creating planned visits or tasks from this plan.
- If a visit note mentions a possible side effect, tell the user to log an Adverse Event inquiry right away.
- If a query fails with "No such column" or "is not supported", that field or object is hidden from you. Rerun the query without that field, or skip that step, and say which data is not available to you. Do not explore metadata or guess other fields.

## Business value
- **The problem:** KOL coverage is often decided from memory, so high-tier experts go months without a scientific exchange.
- **Value lever:** Productivity and medical-strategy execution. A tier-driven plan targets MSL time at the highest-value scientific relationships.
- **KPIs to move:** Percent of Global and National KOLs met within cadence (from `Visit`, MSL record type); KOLs never met; open inquiries per KOL older than 14 days.
- **Value math (illustrative):** If an MSL has 40 KOLs and 25% (assumption) are out of cadence, the plan surfaces about 10 KOLs to schedule each quarter that would otherwise be missed.
- **Who else benefits:** Medical Director, Medical Affairs operations, Key Account Managers.

## Example prompts
- "Which of my KOLs haven't I seen in 90 days?"
- "Build my MSL engagement plan for next quarter."
- "Show my Global and National KOLs with no planned visit."

## Objects used
`UserTerritory2Association`, `ProviderAcctTerritoryInfo`, `Account`, `HealthcareProvider`, `Visit`, `Inquiry`, `MedicalInsightAccount`
