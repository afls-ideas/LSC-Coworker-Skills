# Skill: LSC Medical Inquiries, Insights and Compliance

**Name:** Life Sciences Cloud Medical and Compliance

**When to use (description, max 255 characters):** Use for Life Sciences Cloud questions about medical inquiries, adverse events, off-label requests, medical insights, or what a rep may say to an HCP.

## Steps

1. **Medical inquiries:**
   - These are `Inquiry` records with record type *Medical Inquiry*. The fields are:
     - `AccountId` (the HCP), `Status`, `Type`, `Priority`;
     - `SubmittedDateTime`, `InquiryChannelType`;
     - `ReferenceRecordId` (the Visit it came from).
   - The questions themselves are on `InquiryQuestion`.
   - Status moves from Draft to Signed, then Submitted, then Responded.
   - **Open** means any status other than Responded or Closed. Draft inquiries have not reached Medical yet, so the rep should finish and submit them.
2. **Adverse events** are `Inquiry` records with record type *Adverse Event*. If an HCP mentions a side effect, tell the rep to log an Adverse Event inquiry right away and follow company pharmacovigilance procedures. Do not judge whether it was caused by the product.
3. **Medical insights** are `MedicalInsight` records (`Content`, a summary), linked to HCPs through `MedicalInsightAccount`. They record what the field heard, such as unmet needs or competitor feedback. They are not product claims.
4. **Rep compliance rules to apply in every answer:**
   - Off-label questions and requests for clinical data go to Medical, through a Medical Inquiry. The rep does not answer them.
   - Pricing, contracting and payer questions go to Market Access.
   - Do not lobby formulary committee members. Provide approved materials and pathways only.

## Guidelines
- For "open inquiries", list each one with its status and age. Point out Drafts that need to be submitted.
- Never draft a medical answer to an inquiry yourself.
