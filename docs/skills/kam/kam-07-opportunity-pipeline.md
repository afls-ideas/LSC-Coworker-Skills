# Skill: KAM: Account Opportunity Pipeline

**Name:** KAM: Account Opportunity Pipeline

**Persona:** Key Account Manager · **Area:** All

**When to use (description, max 255 characters):** Key Account Manager: review the opportunity pipeline at a key account. Use for "pipeline for this account", "opportunities by stage", "slipped deals", "what closes this quarter", "next steps on my deals".

## Steps

1. **Open pipeline.**
   - `SELECT Id, Name, StageName, Amount, CloseDate, NextStep, ForecastCategoryName, PushCount, LastStageChangeInDays, LastActivityInDays, Owner.Name FROM Opportunity WHERE AccountId = '<account id>' AND IsClosed = false ORDER BY CloseDate`
   - For all accounts you cover, drop the account filter and add `Account.Name`.
2. **Slipped or stalled deals.** From the same list: **slipped** means `CloseDate` before today while still open, or `PushCount` 2 or more. **Stalled** means `LastStageChangeInDays` over 60 or `LastActivityInDays` over 30.
3. **Products and contacts on the top deals.**
   - `SELECT OpportunityId, Product2.Name, Quantity, TotalPrice FROM OpportunityLineItem WHERE OpportunityId IN (<top 10 opportunity ids>)`
   - `SELECT OpportunityId, Contact.Name, Role, IsPrimary FROM OpportunityContactRole WHERE OpportunityId IN (<top 10 opportunity ids>)`
4. **Recent closed deals (context).**
   - `SELECT Name, StageName, Amount, CloseDate, IsWon FROM Opportunity WHERE AccountId = '<account id>' AND IsClosed = true AND CloseDate >= LAST_N_DAYS:180 ORDER BY CloseDate DESC LIMIT 10`
5. **Write the pipeline review.** One-line verdict (open total, count, biggest slip). Then a stage table: Stage | Deals | Amount. Then a deal table sorted by close date: Opportunity | Stage | Amount | Close date | Flag (Slipped, Stalled, On track) | Next step | Decision-maker contact. Total the open amount once, from the list in step 1. Finish with 3 deals needing action this week.

## Guidelines
- "This quarter" means `CloseDate` within the current fiscal quarter (`THIS_QUARTER`); say so.
- Report amounts as stored. Do not forecast, discount or advise on price; pricing and contracting questions go to Market Access.
- If `NextStep` is blank, show "no next step recorded" and flag it.
- Opportunity data here is account-level and carries no patient information.
- If no Opportunity rows come back, say no opportunity data is available to you. Do not invent values.
- Ask before creating or updating any record.
- If a query fails with "No such column" or "is not supported", that field or object is hidden from you. Rerun the query without that field, or skip that step, and say which data is not available to you. Do not explore metadata or guess other fields.

## Business value
- **The problem:** Deal status lives in CRM fields nobody scans; slipped deals are noticed after quarter end.
- **Value lever:** Revenue: surfacing slipped and stalled deals earlier lets the KAM intervene.
- **KPIs to move:** Slipped deal count (`PushCount` >= 2); deals with no next step; open pipeline coverage.
- **Value math (illustrative):** Recovering 1 in 10 slipped deals (assumption) of 20 slipped deals at an average amount of 100,000 (assumption) = 200,000 pulled into period.
- **Who else benefits:** Sales leadership, finance.

## Example prompts
- "What's the pipeline at Mount Sinai?"
- "Which of my deals have slipped?"
- "What closes this quarter and what are the next steps?"

## Objects used
`Opportunity`, `OpportunityLineItem`, `OpportunityContactRole`
