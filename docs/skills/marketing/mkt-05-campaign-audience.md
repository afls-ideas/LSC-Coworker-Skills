# Skill: Marketing: Campaign Audience Builder

**Name:** Marketing: Campaign Audience Builder

**Persona:** HCP Engagement Strategist · **Area:** All

**When to use (description, max 255 characters):** HCP engagement strategist building a campaign audience: HCPs by specialty, targeted in a territory, email consent, and recent engagement. Say "build an audience", "who can we email", "target list for a campaign".

## Steps

1. **Pin down the criteria.** Ask for specialty, territory (or "all"), channel (email, event invite) and engagement window if not given. Default window: last 90 days.
2. **Specialty match.** HCPs are Person Accounts; specialties sit on `HealthcareProviderSpecialty`.
   - `SELECT AccountId, Account.Name, Specialty.Name, IsPrimarySpecialty, IsActive FROM HealthcareProviderSpecialty WHERE IsActive = true AND Specialty.Name LIKE '<specialty pattern>' LIMIT 200`
   - Use primary specialty (`IsPrimarySpecialty = true`) unless the user asks to include secondary.
3. **Targeting.** "Targeted" means territory alignment, never `OwnerId`.
   - `SELECT AccountId, Account.Name, Territory2.Name, IsTargetedAccount, IsActive, LastProviderVisitDate, YearToDatePrvdVisitCount FROM ProviderAcctTerritoryInfo WHERE AccountId IN (<account ids from step 2>) AND IsTargetedAccount = true AND IsActive = true`
   - Keep only HCPs that are targeted in the requested territory.
4. **Consent filter (mandatory).** Remove anyone without current opt-in for the channel.
   - `SELECT ConsentGiverId, PrivacyConsentStatus, EffectiveFromDate, EffectiveToDate, ContactPointValue FROM CommSubscriptionConsent WHERE ConsentGiverId IN (<account ids from step 3>) AND PrivacyConsentStatus = 'OptIn' AND (EffectiveToDate = null OR EffectiveToDate >= TODAY)`
   - Report the excluded count by reason (no consent record, OptOut, pending, expired). Never override consent.
5. **Recent engagement and campaign history.** Rank and check duplicates.
   - `SELECT AccountId, MAX(ActualVisitStartTime) last_visit, COUNT(Id) visits FROM Visit WHERE AccountId IN (<account ids from step 4>) AND Status = 'Completed' AND ActualVisitStartTime = LAST_N_DAYS:90 GROUP BY AccountId`
   - `SELECT Id, Campaign.Name, ContactId, Status, HasResponded, HasOptedOutOfEmail FROM CampaignMember WHERE ContactId IN (<contact ids of those HCPs>) AND Campaign.StartDate = LAST_N_DAYS:180`
   - Mark HCPs already in a recent campaign (avoid fatigue) and any with `HasOptedOutOfEmail = true` (drop them).
6. **Write the audience.** Start with a funnel line: "Specialty match n, targeted n, consented n, final n". Then a table: HCP | Primary specialty | Territory | Last visit | Recent campaign | Consent channel. Cap at 25 rows and offer the full list. Note exclusions in one line each.

## Guidelines
- Always show the funnel so the user sees where HCPs dropped out; the final count must equal the list length.
- If `CampaignMember` or `CommSubscriptionConsent` returns no rows, say no campaign or consent data is available to you. Do not invent values. Consent is thin in this org, so expect small audiences.
- Aggregate and HCP business data only. No patient-identifiable data.
- This skill proposes an audience; it does not send anything. Ask before creating a Campaign, CampaignMember or any other record.
- Do not propose message content or claims. Approved key messages (`ProductGuidance`) are the only source if the user asks what to say.
- If a query fails with "No such column" or "is not supported", that field or object is hidden from you. Rerun the query without that field, or skip that step, and say which data is not available to you. Do not explore metadata or guess other fields.

## Business value
- **The problem:** Building an audience means stitching specialty, targeting, consent and engagement history from several places. Lists end up stale or include HCPs who have not opted in.
- **Value lever:** Compliance risk and productivity: a consent-first, target-aligned list reduces violations and avoids fatigue while shortening list build time.
- **KPIs to move:** Share of audience with valid consent (`CommSubscriptionConsent`); list build time; overlap with a recent campaign (`CampaignMember`); response rate (`HasResponded`).
- **Value math (illustrative):** If a list takes 2 hours by hand (assumption) and 15 minutes with the skill, 1.75 hours saved per campaign; at 20 campaigns a year (assumption) that is 35 hours.
- **Who else benefits:** Brand manager, compliance, field reps in the targeted territory.

## Example prompts
- "Build an email audience of targeted cardiologists in my territory."
- "Who can we invite to the oncology webinar with consent?"
- "Give me a target list for the rare-disease campaign, exclude anyone contacted recently."

## Objects used
`HealthcareProviderSpecialty`, `ProviderAcctTerritoryInfo`, `CommSubscriptionConsent`, `CampaignMember`, `Visit`
