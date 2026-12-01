# Skill: Market Access: Field Access Messaging Guardrails

**Name:** Market Access: Field Access Messaging Guardrails

**Persona:** Pharma Sales Rep, Key Account Manager · **Area:** All

**When to use (description, max 255 characters):** Rep or KAM: what you may say to an HCP about coverage and access for a product, with approved messages and what to route to Market Access. Use for "can I tell the doctor it's covered", "what can I say about formulary".

## Steps

1. **Identify the product and, if named, the payer.** Resolve the brand.
   - `SELECT Id, Name, ProductId FROM LifeSciMarketableProduct WHERE Name LIKE '<%product name%>' AND IsCompetitorProduct = false LIMIT 5`
2. **Get approved messages.** These are the only words a rep may use. Prefer groups that mention access or patient support.
   - `SELECT Name, ContentText, GroupName, Priority, EffectiveEndDate FROM ProductGuidance WHERE ProductReferenceRecordId = '<product id>' AND IsActive = true AND Type = 'Message' AND (EffectiveEndDate = null OR EffectiveEndDate >= TODAY) ORDER BY GroupName, Priority`
3. **Check coverage facts (context for the rep, not for quoting).**
   - `SELECT Formulary.ReferenceRecord.Name, TierType, Status, PriorAuthorizationRequiredType, EffectiveStartDate, EffectiveEndDate FROM FormularyItem WHERE ItemId = '<product id>' AND Status = 'Active'`
4. **Classify the question.** Sort what the user wants to say or was asked:
   - **Allowed:** an approved message from step 2, word for word.
   - **Allowed with care:** "the plan lists the product on its formulary", only if step 3 shows it, with no tier, copay or outcome claim added.
   - **Route to Market Access:** rebates, net price, contract terms, copay assistance rules, payer negotiation, "will they cover it for this patient".
   - **Route to Medical (Medical Inquiry):** off-label use, efficacy beyond label, comparative data, health-economic evidence.
   - **Route to a hub or field reimbursement manager:** a specific patient's coverage or prior authorization.
   - **Safety:** any possible side effect must be logged right away as an Adverse Event inquiry.
5. **Write the guardrail card.** Start with a one-line verdict ("You may say A; route B to Market Access"). Then three lists: **You may say** (approved messages, verbatim, with `Name`), **Do not say** (coverage guarantees, tier or price claims, comparisons, anything for a named patient), **Route to** (table: Question type | Who | How). Offer to create the Medical Inquiry or a Task for Market Access, and ask first.

## Guidelines
- If no rows come back, say no approved messages or formulary data are available to you. Do not invent values. Then advise the user to ask their manager or Market Access for approved wording.
- Never write new promotional claims; only quote approved key messages (`ProductGuidance`). Do not paraphrase coverage into a promise.
- No patient-identifiable information: do not discuss any individual patient's plan. Refer to the hub or FRM.
- Do not lobby committee members; payer and P&T contact is for Market Access.
- Ask before creating any inquiry, task or other record.
- If a query fails with "No such column" or "is not supported", that field or object is hidden from you. Rerun the query without that field, or skip that step, and say which data is not available to you. Do not explore metadata or guess other fields.

## Business value
- **The problem:** Reps are asked about coverage and cost in almost every call, and improvised answers create compliance exposure.
- **Value lever:** Compliance risk and access: consistent, approved answers plus fast routing protect the company and speed patient access.
- **KPIs to move:** Off-label or coverage-claim flags per 100 calls (`ProviderVisitProdDetailing.IsOffLabel`); coverage questions routed within 2 business days (`Inquiry.SubmittedDateTime`); approved-message usage rate (`ProviderVisitDtlProductMsg`).
- **Value math (illustrative):** Avoiding 1 compliance incident per year (assumption, cost set by the company) plus 10 minutes saved on each of 8 reps' 5 coverage questions a week = about 6.7 hours per week.
- **Who else benefits:** First-line managers, compliance, Market Access, Medical.

## Example prompts
- "Can I tell Dr. Lee the product is covered by her plans?"
- "What can I say about formulary and access?"
- "Doctor asked about price and rebates, what do I do?"

## Objects used
`ProductGuidance`, `Formulary`, `FormularyItem`, `LifeSciMarketableProduct`
