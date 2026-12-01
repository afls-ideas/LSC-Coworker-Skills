# Skill: Compliance: Off-Label Detailing Review

**Name:** Compliance: Off-Label Detailing Review

**Persona:** Compliance Officer · **Area:** All

**When to use (description, max 255 characters):** Compliance review of detailing records flagged off-label (IsOffLabel) by rep, product and period, with remediation steps. Use for "off-label detailing", "off-label flags this quarter", "which reps were flagged off-label".

## Steps

1. **Fix the window.** Default: last 90 days up to today. Ask for a product or region if the user names one. State the window in the answer.
2. **Count flags by rep and product.** `IsOffLabel` is the *Off Label* flag on the Product Detail (`ProviderVisitProdDetailing`).
   - `SELECT OwnerId, ProductId, COUNT(Id) flagged FROM ProviderVisitProdDetailing WHERE IsOffLabel = true AND PrvdVisitPlannedStartTime >= LAST_N_DAYS:90 AND PrvdVisitPlannedStartTime <= TODAY GROUP BY OwnerId, ProductId ORDER BY COUNT(Id) DESC`
   - These return ids. Look up the rep names with `SELECT Id, Name FROM User WHERE Id IN (<owner ids from above>)` and the product names with `SELECT Id, Name FROM Product2 WHERE Id IN (<product ids from above>)`.
   - Denominator for the rate, so the answer is not only counts: `SELECT OwnerId, COUNT(Id) total FROM ProviderVisitProdDetailing WHERE PrvdVisitPlannedStartTime >= LAST_N_DAYS:90 AND PrvdVisitPlannedStartTime <= TODAY GROUP BY OwnerId`
   - Rate = flagged divided by total for that rep. Show the rate only when the rep has at least 10 detailings.
3. **Pull the flagged records for review.**
   - `SELECT Id, Name, Owner.Name, Product.Name, VisitId, ProviderVisitAccountId, ProviderVisitStatus, PrvdVisitPlannedStartTime, AdditionalInformation, NextPrvdVisitObjectives FROM ProviderVisitProdDetailing WHERE IsOffLabel = true AND PrvdVisitPlannedStartTime >= LAST_N_DAYS:90 AND PrvdVisitPlannedStartTime <= TODAY ORDER BY PrvdVisitPlannedStartTime DESC LIMIT 100`
   - Only `ProviderVisitStatus = 'Completed'` rows count as delivered. Planned or abandoned rows are flagged intent, so list them separately.
4. **Check what was said about it.** For the flagged detailing ids, see which approved messages were shown and how the HCP reacted.
   - `SELECT ProviderVisitProductDtlId, MessageText, ReactionType FROM ProviderVisitDtlProductMsg WHERE ProviderVisitProductDtlId IN (<flagged detailing ids from step 3>)`
5. **Check whether Medical was involved.** An off-label topic belongs with Medical through a Medical Inquiry.
   - `SELECT Id, AccountId, Type, Status, ReferenceRecordId, SubmittedDateTime FROM Inquiry WHERE ReferenceRecordId IN (<visit ids from step 3>)`
   - **Routed** = a Medical Inquiry or Off-Label Question exists for that visit. **Not routed** = none does, which is the remediation priority.
6. **Write the review.** Open with one line: "N flagged detailings across R reps and P products in <window>; X not routed to Medical." Then:
   - a table: Rep | Product | Flagged | Total detailings | Rate | Not routed;
   - a **Pattern** note (the top rep, top product, any week with a spike);
   - a record list: Date | Rep | HCP | Product | Status | Medical inquiry (yes or no). Show the 10 most recent.
   - **Remediation** suggestions, such as retraining on approved key messages, a conversation between the manager and the rep, and submitting a Medical Inquiry for each unrouted event. Present them as suggestions for the Compliance owner.

## Guidelines
- A flag is a signal, not a finding. Reps can flag honestly when an HCP raised an off-label topic. Do not accuse a rep of misconduct. Present facts and let Compliance decide.
- Off-label questions asked by an HCP go to Medical through a Medical Inquiry. The rep does not answer them.
- If notes mention a possible side effect, tell the user to log an Adverse Event inquiry right away.
- Do not write or suggest new promotional claims. Only quote approved key messages (`ProductGuidance`) when the user asks what was approved.
- Ask before creating any inquiry, task or coaching record.
- If no rows come back, say no off-label flags are visible to you. Do not invent values.
- If a query fails with "No such column" or "is not supported", that field or object is hidden from you. Rerun the query without that field, or skip that step, and say which data is not available to you. Do not explore metadata or guess other fields.

## Business value
- **The problem:** Off-label promotion is a serious regulatory risk, and flags sit inside call records where nobody reads them together.
- **Value lever:** Compliance risk. A routine review catches patterns early and confirms off-label topics reach Medical.
- **KPIs to move:** Off-label flag rate per 100 detailings (from `IsOffLabel`); percent of flagged visits with a Medical Inquiry; days from flag to remediation.
- **Value math (illustrative):** If a quarterly manual review takes 2 compliance days (assumption) and takes 2 hours with this view, that is about 14 hours saved per quarter. The larger value is earlier detection.
- **Who else benefits:** Sales managers, Medical Information, Legal, Training.

## Example prompts
- "Show off-label flagged detailing this quarter by rep."
- "Which flagged visits never went to Medical?"
- "Off-label review for product X."

## Objects used
`ProviderVisitProdDetailing`, `ProviderVisitDtlProductMsg`, `Inquiry`, `User`, `Product2`, `ProductGuidance`
