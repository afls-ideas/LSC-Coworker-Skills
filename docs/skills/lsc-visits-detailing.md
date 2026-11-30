# Skill: LSC Visits and Detailing

**Name:** Life Sciences Cloud Visits and Detailing

**When to use (description, max 255 characters):** Use for Life Sciences Cloud questions about HCP calls or visits: what was detailed, key-message reactions, samples, call notes, and last or next visit.

## Steps

1. **The visit hierarchy in LSC:**
   - `Visit` is the call. Its fields are:
     - `AccountId`, `Status` (Planned or Completed);
     - `PlannedVisitStartTime` and `ActualVisitStartTime`;
     - its record type: *LSDO PH Visit* (pharma rep), *LSDO PH MSL Visit* (medical science liaison), or *LSDO MT Visit* / *MedTech Clinical Case* (device case coverage).
   - `ProviderVisit` holds one row per attendee on a Visit (`VisitId`, `AccountId`, `Status`, `Channel`, `NextProviderVisitObjective`).
   - `ProviderVisitProdDetailing` records which product was detailed at that visit. It has:
     - `ProviderVisitAccountId` (the HCP), `ProductId` (the brand), `Priority`, `PrvdVisitPlannedStartTime`;
     - `IsOffLabel` (an off-label flag);
     - `NextPrvdVisitObjectives` and `AdditionalInformation` (notes).
   - `ProviderVisitDtlProductMsg` holds each approved key message shown in that detailing (`ProviderVisitProductDtlId`). It records:
     - `MessageText`;
     - `ReactionType` (for example Positive, Neutral or Negative);
     - `CapturedReaction` (the HCP's words).
2. **"What did I discuss with Dr. X" and "how did they react"** take two queries. Use these exact field names:
   - Detailing (the UI label is *Product Detail*):
     `SELECT Id, Product.Name, PrvdVisitPlannedStartTime, ProviderVisitStatus, Priority, IsOffLabel, AdditionalInformation, NextPrvdVisitObjectives FROM ProviderVisitProdDetailing WHERE ProviderVisitAccountId = '<HCP account id>' AND PrvdVisitPlannedStartTime <= TODAY ORDER BY PrvdVisitPlannedStartTime DESC LIMIT 10`
   - Key messages and reactions (the UI label is *Provider Visit Detailing Product Message*):
     `SELECT ProviderVisitProductDtlId, MessageText, ReactionType, CapturedReaction FROM ProviderVisitDtlProductMsg WHERE ProviderVisitProductDtlId IN (<detailing ids from the first query>)`
   - **"Recent" means up to today.** Filter `PrvdVisitPlannedStartTime <= TODAY`. Later rows are planned visits that have no reactions yet. Mention them only as "upcoming".
   - Group the answer by visit date, then by product, then by message → reaction ("their words").
3. **"When did I last see Dr. X"** means: the most recent completed `Visit` for the account (`ActualVisitStartTime`). `ProviderAcctTerritoryInfo.LastProviderVisitDate` is a rollup that can lag, so use it only as a fallback.
   - Always look up the key-message reactions (`ProviderVisitDtlProductMsg`). Do not stop at the detailing rows.
4. **Samples:**
   - Requested samples are on `ProviderVisitRqstSample`.
   - Delivered samples are on `ProductDisbursement`.
   - Annual limits are on `ProviderSampleLimit`.
5. **Next steps:**
   - Use `NextPrvdVisitObjectives` on the most recent detailing.
   - Also check open `Task` records on the account.

## Guidelines
- Summarize reactions by message, for example: "Efficacy message: Positive ('impressed by the response rate')".
- If any detailing has `IsOffLabel = true`, mention it neutrally. Advise that off-label topics belong with Medical, through a Medical Inquiry.
- Only quote approved key messages. Never write new promotional claims.
