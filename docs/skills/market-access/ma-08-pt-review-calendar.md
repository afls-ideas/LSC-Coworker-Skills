# Skill: Market Access: P&T Review Calendar

**Name:** Market Access: P&T Review Calendar

**Persona:** Payer Account Manager, Market Access Analyst · **Area:** All

**When to use (description, max 255 characters):** Payer Account Manager or analyst: upcoming P&T committee and formulary reviews from account plans, tasks and events, with prep owners and gaps. Use for "P&T calendar", "upcoming formulary reviews", "who owns prep".

## Steps

1. **Upcoming review events.** Look ahead 120 days for meetings that mention committee or formulary reviews.
   - `SELECT Id, Subject, StartDateTime, Account.Name, Owner.Name, Location FROM Event WHERE StartDateTime >= TODAY AND StartDateTime <= NEXT_N_DAYS:120 AND (Subject LIKE '%P&T%' OR Subject LIKE '%formulary%' OR Subject LIKE '%committee%') ORDER BY StartDateTime`
2. **Prep tasks.** Open tasks with the same keywords, with owners and due dates.
   - `SELECT Id, Subject, ActivityDate, Status, Priority, Owner.Name, Account.Name FROM Task WHERE IsClosed = false AND ActivityDate <= NEXT_N_DAYS:120 AND (Subject LIKE '%P&T%' OR Subject LIKE '%formulary%' OR Subject LIKE '%dossier%') ORDER BY ActivityDate`
   - Overdue: add `AND ActivityDate < TODAY` and flag in red.
3. **Account plans in play.** Active plans for the accounts found above, with their objectives.
   - `SELECT Id, Name, Account.Name, Status, EndDate, AccountChallenges FROM AccountPlan WHERE Status = 'Active' AND AccountId IN (<account ids from steps 1 and 2>)`
   - `SELECT AccountPlan.Account.Name, Name, DueDate, Status, ObjectiveOwner.Name FROM AccountPlanObjective WHERE AccountPlanId IN (<plan ids>) AND DueDate >= TODAY ORDER BY DueDate`
4. **Match prep to reviews.** For each review date, list tasks due on or before it. A review with no open prep task is a gap; a task due after the review date is late.
5. **Write the calendar.** One-line verdict ("N reviews in the next 120 days; M have no prep owner"). Then a table in date order: Review date | Payer or account | Days away | Prep tasks (owner, due, status) | Plan objective | Flag (no prep, overdue, on track). End with "Prep checklist per review": evidence request to HEOR, scientific question to Medical (through a Medical Inquiry), field communication draft, compliance review of materials.

## Guidelines
- Dates come from CRM only. Do not state a P&T meeting date you cannot see. P&T dates are rarely stored in CRM, so if nothing returns say no review dates are available to you, and ask the user to supply them.
- Do not lobby committee members or suggest contacting them to influence a decision. Scientific exchange with committee members runs only through Medical.
- Do not advise on pricing or rebate offers; route those to Market Access.
- Ask before creating prep tasks or events.
- If a query fails with "No such column" or "is not supported", that field or object is hidden from you. Rerun the query without that field, or skip that step, and say which data is not available to you. Do not explore metadata or guess other fields.

## Business value
- **The problem:** P&T and formulary review dates sit in calendars and emails, so evidence and field materials miss the deadline.
- **Value lever:** Access: on-time, compliant prep protects formulary decisions.
- **KPIs to move:** Reviews with all prep tasks complete 7 days before the date (`Task.Status`); overdue prep tasks (`Task.ActivityDate < TODAY`); reviews with an owner assigned.
- **Value math (illustrative):** If better visibility prevents 1 missed submission in 20 reviews per year (assumption), that protects 1 formulary decision per year.
- **Who else benefits:** HEOR, Medical, brand team, compliance.

## Example prompts
- "What P&T reviews are coming up this quarter?"
- "Who owns prep for the next formulary review?"
- "Any overdue prep tasks for committee reviews?"

## Objects used
`Event`, `Task`, `AccountPlan`, `AccountPlanObjective`, `Account`
