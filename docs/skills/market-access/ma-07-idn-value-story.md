# Skill: Market Access: IDN Value Story Inputs

**Name:** Market Access: IDN Value Story Inputs

**Persona:** Key Account Manager, Payer Account Manager · **Area:** All

**When to use (description, max 255 characters):** KAM or payer manager: gather inputs for an approved IDN or payer value story: plan priorities, objectives, stakeholders and evidence requests to route to HEOR. Use for "value story inputs", "IDN priorities", "what evidence do they want".

## Steps

1. **Find the account plan.**
   - `SELECT Id, Name, Account.Name, Status, StartDate, EndDate, AccountVision, AccountStrategicPriorities, AccountChallenges, AccountPrfmIndicators, AccountCompetitors, ActionPlanCompletedPct FROM AccountPlan WHERE Account.Name LIKE '<%account name%>' ORDER BY StartDate DESC LIMIT 5`
2. **Objectives and stakeholders.**
   - `SELECT Name, Description, Status, DueDate, ObjectiveOwner.Name, ActionPlanCompletedPct FROM AccountPlanObjective WHERE AccountPlanId = '<account plan id>' ORDER BY DueDate`
   - `SELECT StakeholderName, RoleType, InfluenceLevel, Strength, Comment FROM AccountPlanStakeholder WHERE AccountPlanId = '<account plan id>'`
3. **Evidence already requested.** Questions logged against the account, to avoid duplicate asks.
   - `SELECT Name, Type, Status, Priority, SubmittedDateTime, Comment FROM Inquiry WHERE AccountId = '<account id>' ORDER BY SubmittedDateTime DESC LIMIT 15`
4. **Approved messages to anchor on.** Only approved content may be used.
   - `SELECT Name, ContentText, GroupName FROM ProductGuidance WHERE ProductReferenceRecordId = '<product id>' AND Type = 'Message' AND IsActive = true ORDER BY Priority`
5. **Map priorities to evidence gaps.** For each strategic priority or challenge, label the evidence type that would answer it (clinical outcome, budget impact, real-world, quality measure) and whether an approved message already addresses it. Items without one are "evidence gaps".
6. **Write the value-story brief.** Start with a one-line verdict ("Three priorities, two evidence gaps"). Then: **What the account cares about** (priorities and challenges, bullets), **Objectives and status** (table: Objective | Owner | Due | Status | % complete), **Who decides** (table: Stakeholder | Role | Influence | Stance), **Approved messages that fit**, **Evidence requests for HEOR** (table: Gap | Evidence type | Why it matters). End with "Next steps" and an offer to draft the HEOR request.

## Guidelines
- If no rows come back, say no account plan, objective or stakeholder data is available to you. Do not invent values; `AccountPlan` has few rows and plan objectives and stakeholders are largely admin-only.
- This skill gathers inputs; it does not write the story, new claims or economic models. Evidence and economic questions go to HEOR; clinical questions go to Medical through a Medical Inquiry.
- Never write new promotional claims; quote `ProductGuidance` only. Do not lobby committee members.
- Ask before creating an inquiry, task or any other record.
- If a query fails with "No such column" or "is not supported", that field or object is hidden from you. Rerun the query without that field, or skip that step, and say which data is not available to you. Do not explore metadata or guess other fields.

## Business value
- **The problem:** Value stories are built from scattered notes, and evidence requests reach HEOR late or twice.
- **Value lever:** Access and productivity: a structured input pack shortens preparation and focuses HEOR on real gaps.
- **KPIs to move:** Days from request to value-story delivery; share of evidence requests with a documented account priority (`Inquiry` linked to `AccountPlan` account); duplicate requests avoided.
- **Value math (illustrative):** 12 IDN stories per year × 3 hours of gathering saved (assumption) = 36 hours per year.
- **Who else benefits:** HEOR, Medical, brand team, sales leadership.

## Example prompts
- "Pull together the inputs for a value story for this IDN."
- "What are their strategic priorities and what evidence do they need?"
- "What have we already asked HEOR or Medical for on this account?"

## Objects used
`AccountPlan`, `AccountPlanObjective`, `AccountPlanStakeholder`, `Inquiry`, `ProductGuidance`
