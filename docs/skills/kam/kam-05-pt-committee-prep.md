# Skill: KAM: P&T Committee Prep

**Name:** KAM: P&T Committee Prep

**Persona:** Key Account Manager · **Area:** All

**When to use (description, max 255 characters):** Key Account Manager: prepare for a P&T or pathways committee review. Use for "P&T prep", "who sits on the formulary committee", "committee members and stance", "what evidence does the committee need", "committee date".

## Steps

1. **Committee members from the plan.**
   - `SELECT StakeholderName, StakeholderRefnRecordId, RoleType, InfluenceLevel, Strength, Comment FROM AccountPlanStakeholder WHERE AccountPlan.AccountId = '<account id>' AND RoleType IN ('P&T','KOL')`
   - `Strength` (stance) is Advocate or Neutral.
2. **Members known from the institution, not yet on the plan.**
   - `SELECT Contact.Name, Contact.Title, Roles FROM AccountContactRelation WHERE AccountId = '<account id>' AND IsActive = true AND Roles INCLUDES ('Decision Maker','Executive Sponsor','Influencer') LIMIT 30`
   - Flag as "unconfirmed membership". Do not assume anyone sits on P&T from a title alone.
3. **Evidence questions already raised.** Open or recent inquiries from the account's affiliated HCPs help show what the institution is asking.
   - `SELECT Name, Type, Status, Priority, Comment, SubmittedDateTime FROM Inquiry WHERE AccountId = '<account id>' AND SubmittedDateTime >= LAST_N_DAYS:180 ORDER BY SubmittedDateTime DESC LIMIT 20`
   - Group by `Type`: Medical Inquiry, Off-Label Question, Product Quality Complaint, Adverse Event.
4. **Committee date and prep tasks.**
   - `SELECT Subject, Status, ActivityDate, Owner.Name, Description FROM Task WHERE AccountId = '<account id>' AND (Subject LIKE '%P&T%' OR Subject LIKE '%formulary%' OR Subject LIKE '%committee%') ORDER BY ActivityDate DESC LIMIT 15`
   - The review date is not a dedicated field. Use a task due date only if one exists and label it "from task". If none, say the date is not recorded and ask the user.
5. **Write the prep sheet.** One-line verdict (date, members known, biggest gap). Then: (a) table: Member | Role | Stance | Evidence they need | Route; (b) "Evidence requests" with each routed to an owner: clinical data and off-label to Medical (Medical Inquiry); pricing, contracts, rebates and formulary submissions to Market Access; (c) open prep tasks with owner and due date; (d) 3 actions for the account team.

## Guidelines
- Do not lobby committee members. The KAM supports the formulary submission process; scientific exchange with committee members goes through Medical (MSL).
- Quote only approved key messages. Never write new claims. Pricing and rebate positions are Market Access only.
- Evidence "needed" comes from the inquiries and notes found. Do not invent committee criteria.
- If any inquiry is an Adverse Event type that is not yet recorded, log it right away as an Adverse Event inquiry (ask the user first to confirm details).
- If no AccountPlanStakeholder or Inquiry rows come back, say no committee data is available to you. Do not invent values.
- If a query fails with "No such column" or "is not supported", that field or object is hidden from you. Rerun the query without that field, or skip that step, and say which data is not available to you. Do not explore metadata or guess other fields.

## Business value
- **The problem:** Formulary reviews are won or lost on preparation: members, evidence and routing are scattered across teams.
- **Value lever:** Access: an organized, compliant submission raises the chance of favorable positioning and avoids last-minute evidence requests.
- **KPIs to move:** Committee members mapped before each review; evidence requests answered before the review date; formulary position at key accounts.
- **Value math (illustrative):** If prep drops from 6 hours to 3 (assumption) for 15 committee cycles a year across 10 KAMs, that returns 450 hours.
- **Who else benefits:** MSLs, Market Access, HEOR, Compliance.

## Example prompts
- "Prep me for the P&T meeting at Baylor Scott & White."
- "Who is on the pathways committee here and what do they need?"
- "What evidence questions has this account raised?"

## Objects used
`AccountPlanStakeholder`, `AccountPlan`, `AccountContactRelation`, `Inquiry`, `Task`
