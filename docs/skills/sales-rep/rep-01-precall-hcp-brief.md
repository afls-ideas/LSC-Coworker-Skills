# Skill: Rep: Pre-Call HCP Brief

**Name:** Rep: Pre-Call HCP Brief

**Persona:** Pharma sales rep · **Area:** All

**When to use (description, max 255 characters):** Pharma sales rep prepping for a call: "pre-call brief for Dr. X", "prep me for my next visit", "what happened last time with this HCP". One-page brief with affiliations, last 3 visits, reactions, open items, samples, one objective.

## Steps

1. **Find the HCP.** Search Person Accounts by last name (never Contact). If several match, ask which one, showing city and specialty.
   - `SELECT Id, Name, BillingCity, BillingState, PersonTitle FROM Account WHERE IsPersonAccount = true AND LastName = '<last name>' LIMIT 5`
   - `SELECT Specialties, ProfessionalTitle, IsSpeaker, Classification, Status FROM HealthcareProvider WHERE AccountId = '<HCP account id>'`
2. **Affiliations (where they practice).**
   - `SELECT RelatedAccountName, Role, IsPrimary, AffiliationStrengthType FROM ProviderAffiliation WHERE AccountId = '<HCP account id>' AND IsActive = true ORDER BY IsPrimary DESC`
3. **Last 3 completed visits and what was detailed.** "Recent" means up to today.
   - `SELECT Id, ActualVisitStartTime, Channel, Status FROM Visit WHERE AccountId = '<HCP account id>' AND Status = 'Completed' AND ActualVisitStartTime <= TODAY ORDER BY ActualVisitStartTime DESC LIMIT 3`
   - `SELECT Id, VisitId, Product.Name, PrvdVisitPlannedStartTime, IsOffLabel, NextPrvdVisitObjectives, AdditionalInformation FROM ProviderVisitProdDetailing WHERE VisitId IN (<visit ids from the first query>) ORDER BY PrvdVisitPlannedStartTime DESC`
   - `SELECT ProviderVisitProductDtlId, MessageText, ReactionType, CapturedReaction FROM ProviderVisitDtlProductMsg WHERE ProviderVisitProductDtlId IN (<detailing ids from the previous query>)`
4. **Open items.**
   - `SELECT Subject, ActivityDate, Status, Priority FROM Task WHERE WhatId = '<HCP account id>' AND IsClosed = false ORDER BY ActivityDate`
   - `SELECT Name, Type, Status, SubmittedDateTime FROM Inquiry WHERE AccountId = '<HCP account id>' AND Status != 'Responded' ORDER BY SubmittedDateTime DESC`
5. **Sample position.** Pull only what applies to this HCP.
   - `SELECT Product.Name, Rule, PrvdSampleLmtTemplateName FROM ProviderSampleLimit WHERE AccountId = '<HCP account id>'`
   - `SELECT ProductName, QuantityDisbursed, DisbursementDate, Status FROM ProductDisbursement WHERE DisbursementToAccountId = '<HCP account id>' ORDER BY DisbursementDate DESC LIMIT 5`
6. **Pick one objective.** Use `NextPrvdVisitObjectives` from the latest detailing if set. Otherwise pick from the reactions: follow up on a Negative message with the approved key message that answers it, and build on a Positive one. Name the objective in one sentence.
7. **Write the brief.** Keep it to one screen, in this order:
   - One-line header: name, specialty, practice, last seen (date and days ago).
   - Affiliations: up to 3 bullets.
   - Last 3 visits: table of Date | Product | Message | Reaction ("their words").
   - Open items: tasks and inquiries, overdue first.
   - Samples: limit rule and last drops.
   - **Recommended objective:** one sentence, plus the approved message to use.

## Guidelines
- Only quote approved key messages as they appear in `MessageText`. Never write new promotional claims.
- If any detailing has `IsOffLabel = true`, say so neutrally and route off-label questions to Medical through a Medical Inquiry.
- If an open Inquiry has `Type = 'Adverse Event'`, list it first. If the HCP reported an adverse event, log it right away as an Adverse Event inquiry.
- If a query returns no rows, say no <visits, samples, etc.> data is available to you. Do not invent values.
- Show the brief only. Ask before creating any task or record.
- If a query fails with "No such column" or "is not supported", that field or object is hidden from you. Rerun the query without that field, or skip that step, and say which data is not available to you. Do not explore metadata or guess other fields.

## Business value
- **The problem:** Reps piece together call history from several screens before each call, so briefs are skipped or take 10+ minutes and calls repeat messages that already failed.
- **Value lever:** Productivity and call quality. A consistent, data-backed brief raises message relevance and cuts prep time.
- **KPIs to move:** Prep time per call (rep survey, baseline vs. pilot); calls with a stated objective (share of Visit with `NextPrvdVisitObjectives` set on `ProviderVisitProdDetailing`); positive-reaction share (`ProviderVisitDtlProductMsg.ReactionType`).
- **Value math (illustrative):** 8 reps x 6 minutes saved per brief (assumption) x 25 calls/week (assumption) = about 20 rep-hours/week back to customer time.
- **Who else benefits:** First-line managers (ride-along prep), medical (faster routing of inquiries).

## Example prompts
- "Give me a pre-call brief for Dr. Patel."
- "I'm seeing Dr. Lee at 2pm. What should I know?"
- "What happened on my last visit with Dr. Garcia and what should I push next?"

## Objects used
`Account`, `HealthcareProvider`, `ProviderAffiliation`, `Visit`, `ProviderVisitProdDetailing`, `ProviderVisitDtlProductMsg`, `Inquiry`, `Task`, `ProviderSampleLimit`, `ProductDisbursement`
