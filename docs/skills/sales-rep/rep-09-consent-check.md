# Skill: Rep: Channel Consent Check

**Name:** Rep: Channel Consent Check

**Persona:** Pharma sales rep · **Area:** All

**When to use (description, max 255 characters):** Pharma sales rep before sending email or a remote detail: "can I email Dr. X", "does she consent to WhatsApp", "channel consent check". Shows which channels the HCP opted in to, since when, and whether it is current.

## Steps

1. **Find the HCP.** Use the Person Account. Confirm identity (name and city) if there is more than one match.
2. **Pull all consent records.**
   - `SELECT Id, EngagementChannelType.Name, EngagementChannelType.ChannelTypeCode, PrivacyConsentStatus, EffectiveFromDate, EffectiveToDate, ConsentCapturedDateTime, ConsentCapturedSource, ContactPointValue FROM CommSubscriptionConsent WHERE ConsentGiverId = '<HCP account id>' ORDER BY ConsentCapturedDateTime DESC`
3. **Decide per channel.** A channel is cleared only when all of these are true:
   - `PrivacyConsentStatus = 'OptIn'`;
   - `EffectiveFromDate` is on or before today;
   - `EffectiveToDate` is empty or after today.
   - Statuses `OptOut`, `OptOutPending`, `OptInPending`, `Seen` and `NotSeen` are not cleared. If the same channel has both OptIn and OptOut rows, the most recent captured one wins; flag the conflict.
4. **Match the channel the rep wants.** Channel values come from `EngagementChannelType` (for example Email, SMS, WhatsApp).
   - `SELECT Name, ChannelTypeCode, ContactPointType, IsActive FROM EngagementChannelType WHERE IsActive = true`
   - Visit `Channel` values (In-Person, Remote, Phone, Email, WhatsApp, WeChat, SMS) map to these channel types. An in-person visit does not need channel consent; remote channels do.
5. **Check the person-level opt-outs.**
   - `SELECT PersonHasOptedOutOfEmail, PersonDoNotCall, HasPrivacyHold FROM Account WHERE Id = '<HCP account id>'`
6. **Write the verdict.** First line: "Cleared for <channel>" or "Not cleared for <channel>", with the reason. Then a table: Channel | Status | Captured on | Valid from | Valid to | Source | Cleared? Finish with the safe alternative (for example in-person visit) when a channel is not cleared.

## Guidelines
- Never send, or advise sending, email or remote content without a cleared consent. If unsure, treat it as not cleared.
- Opt-out always wins over opt-in when dates conflict.
- Do not change consent. Consent is captured by the HCP or through the approved consent process only. If the HCP says they consent verbally, advise the rep to capture it in the approved way.
- If `HasPrivacyHold` is true on the account, say so and stop. Tell the user to contact compliance.
- If no consent rows come back, say no consent data is available to you, so no channel is cleared. Do not invent values.
- If a query fails with "No such column" or "is not supported", that field or object is hidden from you. Rerun the query without that field, or skip that step, and say which data is not available to you. Do not explore metadata or guess other fields.

## Business value
- **The problem:** Reps are unsure which channels an HCP agreed to. A single non-consented email creates privacy exposure, so reps either skip remote channels or take a risk.
- **Value lever:** Compliance risk and channel mix. A fast, reliable check lets reps use cleared channels with confidence.
- **KPIs to move:** Non-consented remote contacts (zero target, check `Visit.Channel` against `CommSubscriptionConsent`); share of targets with a valid email consent; time to check consent.
- **Value math (illustrative):** 8 reps x 3 minutes saved per consent lookup (assumption) x 15 lookups/week (assumption) = 6 rep-hours/week, and the avoided cost of a privacy incident (not estimated here).
- **Who else benefits:** Privacy and compliance, marketing (cleared audience), medical affairs.

## Example prompts
- "Can I email Dr. Rossi?"
- "Does Dr. Park consent to WhatsApp?"
- "Which channels is this HCP opted in to?"

## Objects used
`CommSubscriptionConsent`, `EngagementChannelType`, `Account`
