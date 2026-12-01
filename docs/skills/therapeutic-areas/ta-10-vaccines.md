# Skill: Vaccines: Account Summary

**Name:** Vaccines: Account Summary

**Persona:** Vaccines account manager or rep · **Area:** Infectious disease / vaccines

**When to use (description, max 255 characters):** Vaccines rep or account manager: summarise a pharmacy, clinic or health system for the season. Seasonal readiness, order history and status, standing-order and storage themes, contact and call plan by calendar window.

## Steps

1. **Find the immunization account.** Vaccine accounts are pharmacies, clinics and health systems, not individual prescribers.
   - `SELECT Id, Name, RecordType.DeveloperName, BillingCity, BillingState FROM Account WHERE Name LIKE '<account name pattern>' AND IsPersonAccount = false LIMIT 10`. Put percent wildcards around the words the user typed.
   - For a pharmacy list: `SELECT Id, Name, BillingCity, BillingState FROM Account WHERE RecordType.DeveloperName = 'LSDO_Pharmacy' AND IsActive = true ORDER BY Name LIMIT 50`. If this returns nothing, say no pharmacy accounts are available to you; fall back to clinic or health-system accounts.
2. **Order history.** Order is the vaccine demand signal.
   - `SELECT Id, EffectiveDate, Status, Type, AccountId FROM Order WHERE AccountId = '<account id>' ORDER BY EffectiveDate DESC LIMIT 50`
   - Report orders per month for the last 12 months and the status mix (Draft, Activated, Shipped, Delivered). Compare the same months last year if present. Orders may not be visible to field reps; if no rows come back, say no order data is available to you, and do not estimate volume.
3. **Contact and call history.**
   - `SELECT Id, ActualVisitStartTime, PlannedVisitStartTime, Status, Channel, Call_type__c FROM Visit WHERE AccountId = '<account id>' ORDER BY PlannedVisitStartTime DESC LIMIT 30`
   - Completed visits up to today are history; Planned visits are upcoming. Show the last completed contact and the next planned one.
   - `SELECT ContactId, Contact.Name, Contact.Title, Roles FROM AccountContactRelation WHERE AccountId = '<account id>' AND IsActive = true` for the pharmacy manager, clinic nurse manager or purchasing contact. If empty, say no contact-role data is available to you.
4. **Readiness themes from notes.** `SELECT Id, Content, CreatedDate FROM MedicalInsight WHERE Id IN (SELECT MedicalInsightId FROM MedicalInsightAccount WHERE AccountId = '<account id>') ORDER BY CreatedDate DESC LIMIT 15`. Group: cold-chain or storage capacity, pre-book timing, standing orders or protocols, staffing for clinics, patient hesitancy questions, supply or allocation worries. Standing orders are not a field; report them only from text.
5. **Apply the calendar.** Use today's date to give the window. Typical respiratory-season planning: pre-book in winter and spring, ship in late summer, administer from September, catch-up through winter. Say clearly that the dates are a generic planning pattern, and ask the user for the product's own season.
6. **Write the readiness summary.**
   - Line 1: verdict for the window, for example "Pre-book window: no order yet, last contact 74 days ago, storage capacity unconfirmed".
   - Table: Readiness item | Status | Evidence. Rows: key contact known, last contact, order history, storage and capacity, standing order or protocol, next planned call.
   - Close with a 3-step call plan (what to confirm, by when) for the next 30 days.

## Guidelines
- Allocation, pricing, rebates and contract terms go to Market Access or the contracting team. Do not quote prices.
- Clinical questions (eligibility, co-administration, schedule) go to Medical through a Medical Inquiry; do not answer them yourself.
- Possible adverse events after vaccination mentioned by anyone: log an Adverse Event inquiry right away.
- Quote only approved key messages. Never write new promotional claims or imply protection not in the label. Patient data is aggregate only.
- If no rows come back, say no <order, pharmacy or contact> data is available to you. Do not invent values.
- Ask before creating a Task or updating any record.
- If a query fails with "No such column" or "is not supported", that field or object is hidden from you. Rerun the query without that field, or skip that step, and say which data is not available to you. Do not explore metadata or guess other fields.

## Business value
- **The problem:** Vaccine revenue is decided in a short pre-book and ship window, and accounts are missed because order history, contacts and notes live apart.
- **Value lever:** Revenue timing. Reaching an account before the pre-book deadline matters more than the sixth call after it.
- **KPIs to move:** Accounts with an order before the pre-book deadline (Order); accounts with a contact in the last 60 days (Visit); readiness blockers older than 30 days (MedicalInsight, Task).
- **Value math (illustrative):** If 50 pharmacies move from no pre-book to a pre-book of an assumed average order value, uplift is 50 x that value; supply the value (assumption).
- **Who else benefits:** Sales operations, supply planning, Market Access.

## Example prompts
- "Is this pharmacy ready for flu season?"
- "Show order history for this health system by month."
- "Which of my immunization accounts haven't pre-booked yet?"

## Objects used
`Account`, `Order`, `Visit`, `AccountContactRelation`, `MedicalInsight`, `MedicalInsightAccount`
