# Skill: Marketing: Approved Email Review

**Name:** Marketing: Approved Email Review

**Persona:** Brand Manager · **Area:** All

**When to use (description, max 255 characters):** Brand manager reviewing approved HCP email: active templates by product, sends, opens, bounces and consent coverage. Say "approved email performance", "email template review", "how are our HCP emails doing".

## Steps

1. **Active approved templates.** List what is currently usable.
   - `SELECT Id, Name, Product.Name, Description, IsActive, EffectiveStartDate, EffectiveEndDate, ShouldIgnoreEmailConsent, CanSendPresentationLinks, EmailInvitationContextType FROM LifeSciEmailTemplate WHERE IsActive = true ORDER BY Product.Name, Name`
   - Flag templates past `EffectiveEndDate` that are still active, and any template with `ShouldIgnoreEmailConsent = true` (a consent exception to confirm with Compliance).
2. **Sends and engagement.** Summarize sends per template.
   - `SELECT Id, Name, EmailTemplateId, EmailTemplate.Name, Status, SentDateTime, FirstOpenedDate, IsBounced, BouncedReason, IsConsentIgnored, ToAccountId FROM LifeScienceEmail WHERE CreatedDate = LAST_N_DAYS:180 ORDER BY SentDateTime DESC LIMIT 200`
   - `SELECT EmailTemplate.Name, Status, COUNT(Id) n FROM LifeScienceEmail WHERE CreatedDate = LAST_N_DAYS:180 GROUP BY EmailTemplate.Name, Status`
   - Compute per template: sent (Status = Success), opened (`FirstOpenedDate` not null), open rate, bounced count and reasons, failed or cancelled count.
3. **Consent coverage.** Emails may be sent only to HCPs with an opt-in.
   - `SELECT PrivacyConsentStatus, COUNT(Id) n FROM CommSubscriptionConsent GROUP BY PrivacyConsentStatus`
   - `SELECT Id, ConsentGiverId, PrivacyConsentStatus, EffectiveFromDate, EffectiveToDate, BusinessBrand.Name, ContactPointValue FROM CommSubscriptionConsent WHERE PrivacyConsentStatus = 'OptIn' AND (EffectiveToDate = null OR EffectiveToDate >= TODAY)`
   - Coverage = HCPs with a current OptIn divided by HCPs considered. Treat OptOut, OptOutPending, NotSeen and expired consents as not emailable.
4. **Compliance checks.** Count sent emails where `IsConsentIgnored = true` or `CommSubscriptionConsentId` is null. List them for Compliance review without naming individuals unless asked.
5. **Write the email review.** Start with a one-line verdict, for example "16 active templates; 1 email sent in the period; consent coverage 22 of 28 records". Then a table: Template | Product | Sent | Open rate | Bounced | Consent-ignored sends | Flag. Add a "Consent coverage" line (OptIn, OptOut, Pending counts). End with up to 3 actions for the brand team.

## Guidelines
- Data is thin in this org: report the real row counts (sends and consent) and do not extrapolate rates from one or two emails.
- If `LifeScienceEmail` or `CommSubscriptionConsent` returns no rows, say no email or consent data is available to you. Do not invent values.
- Never draft or alter email copy or claims. Only point to approved templates and approved key messages (`ProductGuidance`).
- Do not send, schedule or cancel any email. Ask before creating or updating any record.
- Consent is per channel and per brand; do not infer email consent from a phone or visit relationship.
- If a query fails with "No such column" or "is not supported", that field or object is hidden from you. Rerun the query without that field, or skip that step, and say which data is not available to you. Do not explore metadata or guess other fields.

## Business value
- **The problem:** Approved email is a controlled channel, but brand teams lack a single view of which templates are live, how they perform and whether the audience has consent.
- **Value lever:** Compliance risk and revenue: sending only approved templates to opted-in HCPs avoids violations while concentrating effort on templates that get opened.
- **KPIs to move:** Open rate by template (`LifeScienceEmail.FirstOpenedDate`); bounce rate (`IsBounced`); consent coverage (`CommSubscriptionConsent.PrivacyConsentStatus`); sends without consent (`IsConsentIgnored`).
- **Value math (illustrative):** If a quarterly manual email audit takes 2 days (assumption) and this review takes 30 minutes, about 1.5 days per quarter are saved per brand team.
- **Who else benefits:** Compliance, field reps, medical affairs.

## Example prompts
- "How are our approved HCP emails performing?"
- "Which email templates are active for our lead product?"
- "How many HCPs have opted in to email?"

## Objects used
`LifeSciEmailTemplate`, `LifeScienceEmail`, `CommSubscriptionConsent`, `ProductGuidance`
