# Skill: Marketing: Content Usage Analysis

**Name:** Marketing: Content Usage Analysis

**Persona:** Brand Manager · **Area:** All

**When to use (description, max 255 characters):** Brand manager analysing which approved presentations and pages reps show HCPs, by product: usage, time on page, click-stream reactions. Say "content usage", "which slides get used", "which pages do HCPs spend time on".

## Steps

1. **Catalogue of active content.** List presentations that reps can use.
   - `SELECT Id, Name, Version, Type, Status, ActivationDate, DeactivationDate, IsCustom FROM Presentation WHERE Status = 'Active' ORDER BY Name`
   - `SELECT Id, Name, PageNumber, Status, IsMandatory, IsAdditionalContent FROM PresentationPage WHERE Status = 'Active' ORDER BY Name, PageNumber`
   - Use these as the denominator: what is available, as against what is actually shown.
2. **What was actually shown.** Click-stream rows are the usage evidence (UI label *Presentation Click Stream Entry*).
   - `SELECT PresentationId, PresentationName, PresentationPageId, ContentName, Product.Name, ActualUsageDuration, ContentReaction, MetricEntryType, ProviderVisitType, UsageStartDateTime FROM PresentationClickStrmEntry WHERE UsageStartDateTime = LAST_N_DAYS:90 ORDER BY UsageStartDateTime DESC LIMIT 200`
   - `SELECT PresentationName, COUNT(Id) views, SUM(ActualUsageDuration) total_time FROM PresentationClickStrmEntry WHERE UsageStartDateTime = LAST_N_DAYS:90 GROUP BY PresentationName ORDER BY COUNT(Id) DESC`
   - `ActualUsageDuration` is the time on the page as recorded; state its unit only if the data makes it clear, otherwise call it "recorded time".
3. **Link usage to messages and reactions.** Where rows carry `ProviderVisitDtlProductMsgId` or `ProductGuidanceId`, join to the approved key message.
   - `SELECT Id, Name, ContentText, Type, ProductReferenceRecord.Name, IsActive FROM ProductGuidance WHERE IsActive = true AND Id IN (<product guidance ids from step 2>)`
   - `SELECT MessageText, ReactionType, COUNT(Id) n FROM ProviderVisitDtlProductMsg WHERE IsGeneratedFromPresentation = true AND CreatedDate = LAST_N_DAYS:90 GROUP BY MessageText, ReactionType`
4. **Find the gaps.** Compare step 1 with step 2.
   - Active pages with no click-stream rows in the period are "unused".
   - Mandatory pages (`IsMandatory`) that are skipped are a risk to flag.
   - Content past `DeactivationDate` that still shows usage is an expired-content flag.
5. **Write the content usage review.** Start with a one-line verdict, for example "3 of 13 presentations account for most views; 5 active pages were never shown". Then a table: Presentation | Product | Views | Recorded time | Positive reaction share | Status flag. Order by views, top 10. Follow with two short lists: "Underused but approved" and "Skipped mandatory or expired content". Close with up to 3 content recommendations for the brand team (retire, refresh, promote).

## Guidelines
- Click-stream volume in this org is small. Always state the number of rows the findings rest on and do not draw trends from a handful of rows.
- If no `PresentationClickStrmEntry` rows come back, say no content usage data is available to you. Do not invent values.
- Report only approved content and approved key messages (`ProductGuidance`). Never write new promotional claims or suggest new wording for claims.
- Reactions are `ReactionType` Positive, Neutral or Negative on `ProviderVisitDtlProductMsg`. Use the HCP's own words (`CapturedReaction`) only in aggregate; do not name individual HCPs.
- "Recent" means up to today. If asked "by product", group by `Product.Name`.
- If a query fails with "No such column" or "is not supported", that field or object is hidden from you. Rerun the query without that field, or skip that step, and say which data is not available to you. Do not explore metadata or guess other fields.

## Business value
- **The problem:** Brand teams spend heavily building detail aids but cannot easily see what reps actually show or which pages hold HCP attention.
- **Value lever:** Revenue and productivity: shifting effort to content that resonates and retiring content nobody uses improves message quality and cuts content-production waste.
- **KPIs to move:** Share of active pages used in the last 90 days (`PresentationPage` vs `PresentationClickStrmEntry`); positive-reaction share on key messages (`ProviderVisitDtlProductMsg.ReactionType`); expired content still in use (`Presentation.DeactivationDate`).
- **Value math (illustrative):** If 20% of active pages (assumption) are never shown and each costs a fixed review-and-approval effort (assumption: cost per page), retiring them saves that effort each cycle.
- **Who else benefits:** Medical-legal-regulatory reviewers, field reps, commercial excellence.

## Example prompts
- "Which presentations are reps actually using this quarter?"
- "Which pages do HCPs spend the most time on for our lead brand?"
- "Are there approved slides nobody shows?"

## Objects used
`Presentation`, `PresentationPage`, `PresentationClickStrmEntry`, `ProductGuidance`, `ProviderVisitDtlProductMsg`
