# Skill: Rep: Key Message Resonance

**Name:** Rep: Key Message Resonance

**Persona:** Pharma sales rep · **Area:** All

**When to use (description, max 255 characters):** Pharma sales rep asking which approved key messages work: "which messages land with my HCPs", "message reactions by product", "what resonates with cardiologists". Reaction mix by message, product and specialty, last 90 days.

## Steps

1. **Define the scope.** Default: my detailings in the last 90 days, up to today, for one product if the user names it (otherwise all). "My" means visits the user owns: `OwnerId = '<my user id>'` on the detailing.
2. **Reaction mix by message.**
   - `SELECT MessageText, ReactionType, COUNT(Id) n FROM ProviderVisitDtlProductMsg WHERE ProviderVisitProductDtl.OwnerId = '<my user id>' AND ProviderVisitProductDtl.PrvdVisitPlannedStartTime >= LAST_N_DAYS:90 AND ProviderVisitProductDtl.PrvdVisitPlannedStartTime <= TODAY GROUP BY MessageText, ReactionType`
   - For each message, compute Positive %, Neutral % and Negative % of its reactions. Ignore messages with fewer than 5 reactions, and list them as "too few to judge".
3. **Add the product.**
   - `SELECT Product.Name, COUNT(Id) n FROM ProviderVisitProdDetailing WHERE OwnerId = '<my user id>' AND PrvdVisitPlannedStartTime >= LAST_N_DAYS:90 AND PrvdVisitPlannedStartTime <= TODAY GROUP BY Product.Name`
   - Map each message to its product through its detailing (`ProviderVisitProductDtlId`).
4. **Split by specialty (only if asked or if the sample allows).**
   - `SELECT AccountId, Specialty.Name, IsPrimarySpecialty FROM HealthcareProviderSpecialty WHERE AccountId IN (<HCP account ids from the detailings>) AND IsPrimarySpecialty = true`
   - Specialty comes from the primary specialty only.
5. **Check which messages are still approved.**
   - `SELECT Id, ContentText, ProductReferenceRecord.Name, Type, IsActive, EffectiveEndDate FROM ProductGuidance WHERE Type = 'Message' AND IsActive = true`
   - Flag any message used but no longer active or past `EffectiveEndDate`.
6. **Pull the HCP's own words.** For the top and bottom message, quote up to 3 `CapturedReaction` values.
   - `SELECT MessageText, ReactionType, CapturedReaction FROM ProviderVisitDtlProductMsg WHERE ReactionType = 'Negative' AND CapturedReaction != null AND ProviderVisitProductDtl.OwnerId = '<my user id>' LIMIT 10`
7. **Write the readout.** Start with one line: the message that lands best and the one that struggles most. Then a table: Product | Message | Times used | Positive % | Neutral % | Negative % | Typical objection (quoted). End with two coaching suggestions: lean on the winner, and rehearse the answer to the top objection using only approved content.

## Guidelines
- Reaction mix needs counts. Always show n so a 100% on 2 uses is not oversold.
- Only quote approved messages. Do not write, reword or suggest new promotional claims. Suggest talking to the brand team or Medical for gaps.
- If an objection touches off-label use or safety, route it to Medical through a Medical Inquiry.
- If no rows come back, say no message-reaction data is available to you. Do not invent values.
- Report aggregates; do not list individual HCPs unless the user asks.
- If a query fails with "No such column" or "is not supported", that field or object is hidden from you. Rerun the query without that field, or skip that step, and say which data is not available to you. Do not explore metadata or guess other fields.

## Business value
- **The problem:** Reps do not know which approved messages actually move HCPs, so call time goes to messages that draw Neutral or Negative reactions.
- **Value lever:** Revenue and message effectiveness. Feedback from field reactions shortens the loop between brand messaging and the call.
- **KPIs to move:** Positive-reaction share per message (`ReactionType`); share of detailings using the top three messages; Negative reactions that have an approved response noted.
- **Value math (illustrative):** If Positive reactions rise from 45% to 50% (assumption) over 1,000 message deliveries per month (assumption), that is about 50 more positive conversations a month.
- **Who else benefits:** Brand managers (message testing), sales training, Medical (recurring questions).

## Example prompts
- "Which key messages are landing best for me?"
- "How are HCPs reacting to the efficacy message?"
- "What messages work with endocrinologists?"

## Objects used
`ProviderVisitDtlProductMsg`, `ProviderVisitProdDetailing`, `ProductGuidance`, `HealthcareProviderSpecialty`
