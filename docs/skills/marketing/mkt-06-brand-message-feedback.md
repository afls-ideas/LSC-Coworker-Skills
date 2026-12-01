# Skill: Brand: Field Message Feedback

**Name:** Brand: Field Message Feedback

**Persona:** Brand Manager · **Area:** All

**When to use (description, max 255 characters):** Brand manager reviewing how HCPs react to one brand's approved key messages in the field: reaction mix, verbatims, which messages to keep or rework. Say "message feedback", "how are our key messages landing".

## Steps

1. **Identify the brand and its approved messages.** Ask for the brand if not given.
   - `SELECT Id, Name, ContentText, Type, GroupName, Priority, IsActive, EffectiveStartDate, EffectiveEndDate FROM ProductGuidance WHERE Type = 'Message' AND ProductReferenceRecord.Name LIKE '<brand pattern>' ORDER BY GroupName, Priority`
   - Only these are approved messages. Flag ones inactive or past `EffectiveEndDate`.
2. **Reaction mix by message.** The UI label is *Provider Visit Detailing Product Message*.
   - `SELECT MessageRecordId, MessageText, ReactionType, COUNT(Id) n FROM ProviderVisitDtlProductMsg WHERE MessageRecordId IN (<product guidance ids from step 1>) AND CreatedDate = LAST_N_DAYS:180 GROUP BY MessageRecordId, MessageText, ReactionType`
   - Per message compute positive, neutral and negative counts and the positive share. State the base (n) beside every share.
3. **Verbatims.** Pull the HCP's words for negative and positive reactions.
   - `SELECT MessageText, ReactionType, CapturedReaction, VisitId, ProviderVisitProductDtl.PrvdVisitPlannedStartTime FROM ProviderVisitDtlProductMsg WHERE MessageRecordId IN (<product guidance ids from step 1>) AND CapturedReaction != null ORDER BY CreatedDate DESC LIMIT 50`
   - Group verbatims into themes (efficacy, safety, access, dosing, other). Quote short phrases only and do not name HCPs.
4. **Off-label or safety signals.** Check if the detailing was flagged off-label.
   - `SELECT Id, Product.Name, IsOffLabel, AdditionalInformation FROM ProviderVisitProdDetailing WHERE Product.Name LIKE '<brand pattern>' AND IsOffLabel = true AND PrvdVisitPlannedStartTime = LAST_N_DAYS:180`
   - Report the count neutrally. These topics belong with Medical through a Medical Inquiry.
5. **Write the message feedback report.** Start with a one-line verdict, for example "Efficacy message lands (70% positive, n=20); dosing message draws questions". Then a table: Message | Group | Times shown | Positive | Neutral | Negative | Top theme. Then "What HCPs say" with 3 to 5 themed bullets and short quotes. End with "What to change": for each weak message, recommend a review by Medical, Legal and Regulatory (MLR) of the existing approved wording and field coaching, never new claim language.

## Guidelines
- Messages without any reaction rows are "not yet shown or not captured". Do not treat them as neutral.
- Low counts: if a message has fewer than 5 reactions, say the sample is too small to judge.
- Only quote approved key messages (`ProductGuidance`). Never write new promotional claims or reword claims; send change ideas to the MLR process.
- Possible adverse events found in verbatims must be logged right away as an Adverse Event inquiry. Pricing or contracting comments go to Market Access.
- If no rows come back, say no message-reaction data is available to you. Do not invent values. Ask before creating or updating any record.
- If a query fails with "No such column" or "is not supported", that field or object is hidden from you. Rerun the query without that field, or skip that step, and say which data is not available to you. Do not explore metadata or guess other fields.

## Business value
- **The problem:** Reps capture reactions after each call, but brand teams rarely see them consolidated by message, so message decisions rely on anecdote.
- **Value lever:** Revenue: refining which approved messages are emphasised, and coaching on weak ones, improves call quality and HCP receptivity.
- **KPIs to move:** Positive reaction share per message (`ProviderVisitDtlProductMsg.ReactionType`); share of detailing with reactions captured; off-label flag rate (`ProviderVisitProdDetailing.IsOffLabel`).
- **Value math (illustrative):** If 1,400 reactions a half-year (assumption based on this org's volume) take an analyst a day to summarise, the skill returns that day each cycle for each brand.
- **Who else benefits:** Field reps and managers, medical, commercial excellence.

## Example prompts
- "How are our key messages landing for our lead brand?"
- "What are HCPs saying about the efficacy message?"
- "Which approved messages get negative reactions?"

## Objects used
`ProviderVisitDtlProductMsg`, `ProductGuidance`, `ProviderVisitProdDetailing`
