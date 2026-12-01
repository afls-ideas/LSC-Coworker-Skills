# Skill: Manager: Message Performance by Team

**Name:** Manager: Message Performance by Team

**Persona:** First-line / district sales manager · **Area:** All

**When to use (description, max 255 characters):** Sales manager reviewing key-message performance across the team: Positive/Neutral/Negative reaction mix by approved message and which messages to retrain. Use for "which messages land", "message reactions by team".

## Steps

1. **Scope.** Team = reps in my territories (see the territory lookup in the team activity snapshot skill). Default period is the last 90 days (`LAST_N_DAYS:90`). Optional product filter.
2. **Reaction mix by message.**
   - `SELECT MessageRecordId, MessageText, ReactionType, COUNT(Id) n FROM ProviderVisitDtlProductMsg WHERE Visit.OwnerId IN (<team user ids>) AND Visit.ActualVisitStartTime = LAST_N_DAYS:90 GROUP BY MessageRecordId, MessageText, ReactionType`
   - Per message compute total uses, Positive %, Negative %. Ignore messages with fewer than 5 uses when ranking (label them "low volume").
3. **Approved message library.** Which approved messages exist and which went unused.
   - `SELECT Id, Name, ContentText, GroupName, Priority, IsActive, EffectiveStartDate, EffectiveEndDate FROM ProductGuidance WHERE Type = 'Message' AND IsActive = true`
   - Unused = active approved messages with no usage rows in the period.
4. **By rep (to target retraining).** `SELECT Visit.OwnerId, Visit.Owner.Name, ReactionType, COUNT(Id) n FROM ProviderVisitDtlProductMsg WHERE Visit.OwnerId IN (<team user ids>) AND Visit.ActualVisitStartTime = LAST_N_DAYS:90 GROUP BY Visit.OwnerId, Visit.Owner.Name, ReactionType`
   - Identify reps whose Negative share on a message is well above the team's.
5. **Write the report.** One-line verdict ("3 of 9 messages drive 70% of Positive reactions; 2 messages need retraining"). Table: Message | Uses | Positive % | Neutral % | Negative % | Verdict (Keep / Retrain / Low volume / Unused). Then "Retrain" section: message, reps who most need it, and one sentence of what to practise. Include the typical "captured reaction" wording from `CapturedReaction` as short quotes.

## Guidelines
- Quote only approved text from `ProductGuidance.ContentText`. Never write new promotional claims or suggest rewording a message.
- A weak message is a training or content signal for Commercial Excellence or Marketing. Do not recommend changing claims yourself.
- Reactions are the HCP's own words; keep them factual, not interpretive.
- If no reaction rows come back, say no message reaction data is available to you. Do not invent values.
- Off-label topics and possible adverse events found in `CapturedReaction` are routed to Medical (Medical Inquiry) or logged right away as an Adverse Event inquiry.
- If a query fails with "No such column" or "is not supported", that field or object is hidden from you. Rerun the query without that field, or skip that step, and say which data is not available to you. Do not explore metadata or guess other fields.

## Business value
Reference only; this section is not pasted into Coworker.

- **The problem:** Managers don't see which approved messages resonate across the team, so retraining is guesswork.
- **Value lever:** Message quality and conversion in the field force effectiveness index.
- **KPIs to move:** Positive reaction share by message; approved-message adoption (share of active messages used); Negative share on priority messages.
- **Value math (illustrative):** If retraining lifts Positive share on a key message from 40% to 50% (assumption) across 500 uses a quarter, that is about 50 more positive HCP responses per quarter.
- **Who else benefits:** Brand team, training coordinator, commercial excellence lead.

## Example prompts
- "Which key messages are landing with my team?"
- "What messages should we retrain on?"
- "Show reaction mix by message for the last quarter."

## Objects used
`ProviderVisitDtlProductMsg`, `ProductGuidance`, `Visit`, `User`
