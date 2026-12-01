# Skill: KAM: Stakeholder Map and Coverage

**Name:** KAM: Stakeholder Map and Coverage

**Persona:** Key Account Manager · **Area:** All

**When to use (description, max 255 characters):** Key Account Manager: map who matters at an IDN or health system. Use for "stakeholder map", "who are the decision makers at this account", "who haven't we met", "coverage gaps", "who owns the relationship".

## Steps

1. **Plan stakeholders.** The UI label is *Account Plan Stakeholder*.
   - `SELECT Id, StakeholderName, StakeholderRefnRecordId, RoleType, InfluenceLevel, Strength, Comment, AccountPlanObjective.Name FROM AccountPlanStakeholder WHERE AccountPlan.AccountId = '<account id>'`
   - `RoleType` is HCP, P&T or KOL. `InfluenceLevel` is Decision maker or Contributor. `Strength` is the stance: Advocate or Neutral.
2. **Institutional contacts not yet on the plan.**
   - `SELECT Contact.Name, Contact.Title, Roles, IsPrimaryMember, IsActive FROM AccountContactRelation WHERE AccountId = '<account id>' AND IsActive = true LIMIT 50`
   - `Roles` holds values such as Decision Maker, Executive Sponsor, Influencer. A contact with such a role that is missing from step 1 is a **mapping gap**.
3. **Last contact per stakeholder.** For stakeholders that are person accounts, use the account id in `StakeholderRefnRecordId`.
   - `SELECT AccountId, MAX(ActualVisitStartTime) lastVisit FROM Visit WHERE AccountId IN (<stakeholder account ids>) AND Status = 'Completed' AND ActualVisitStartTime <= TODAY GROUP BY AccountId`
   - Stakeholders absent from the result have **no recorded visit**. Over 90 days since last contact is a **coverage gap**.
4. **Who owns each, and what is open.**
   - `SELECT AccountId, Subject, Status, ActivityDate, Owner.Name FROM Task WHERE AccountId IN (<stakeholder account ids>) AND IsClosed = false ORDER BY ActivityDate LIMIT 50`
   - Use the owner of the latest completed `Visit` (`OwnerId`) or the open task as the relationship owner. If none, say "no owner recorded".
5. **Write the stakeholder map.** One-line verdict (for example "3 of 5 decision makers uncovered in 90 days"). Then a table sorted Decision maker first: Stakeholder | Role | Influence | Stance | Last contact | Owner | Next action. Close with a short "Coverage gaps" list (no contact in 90 days, decision makers with no owner, contacts with a decision role who are not mapped).

## Guidelines
- Stance in this org is only Advocate or Neutral. Do not infer opposition or invent attitude scores.
- Do not suggest lobbying P&T committee members. Next actions are scientific exchange via Medical or approved account meetings.
- If no AccountPlanStakeholder rows come back, say no stakeholder data is available to you (field reps often cannot see these). Fall back to `AccountContactRelation` and `ProviderAffiliation` and label the map "derived, not from the plan". If both are empty, say so. Do not invent values.
- Ask before creating or updating any record.
- If a query fails with "No such column" or "is not supported", that field or object is hidden from you. Rerun the query without that field, or skip that step, and say which data is not available to you. Do not explore metadata or guess other fields.

## Business value
- **The problem:** Institutional decisions involve many people; KAMs over-invest in a few friendly contacts and miss the decision makers.
- **Value lever:** Access and revenue: broader decision-maker coverage reduces single-threading risk on formulary and protocol decisions.
- **KPIs to move:** Mapped decision makers with a visit in 90 days; stakeholders with no owner; mapped vs. contacted ratio.
- **Value math (illustrative):** If coverage of mapped decision makers rises from 40% to 60% (assumption) across 25 accounts with 5 each, that is 25 more engaged decision makers.
- **Who else benefits:** MSLs, Market Access, regional leadership.

## Example prompts
- "Show me the stakeholder map for Cedars-Sinai."
- "Which decision makers at this IDN have we not seen in 90 days?"
- "Who owns the relationship with the pharmacy director?"

## Objects used
`AccountPlanStakeholder`, `AccountPlan`, `AccountContactRelation`, `Visit`, `Task`
