# Skill: Events: Program Readiness Check

**Name:** Events: Program Readiness Check

**Persona:** Brand / Events Manager · **Area:** All

**When to use (description, max 255 characters):** Brand or events manager checking if a speaker program or managed event is ready to run: approval status, budget vs estimate, RSVPs, products, compliance gates. Say "is this event ready", "event readiness check".

## Steps

1. **Find the event.** Match the user's event name (as a pattern such as Madrid%) or date to one `MngEvent` (UI label *Managed Event*).
   - `SELECT Id, Name, Status, Mode, StartDateTime, EndDateTime, EstimatedParticipantCount, EstimatedBudget, TotalEstimatedExpenseAmount, TotalActualExpenseAmount, TotalBudgetAmount, ComplianceAgreementStatus, EventStructure FROM MngEvent WHERE Name LIKE '<event name pattern>' AND StartDateTime >= LAST_N_DAYS:30 ORDER BY StartDateTime LIMIT 5`
   - If several match, list them and ask which one. Do not guess.
2. **Approval and compliance gates.** From the same event, read the status fields.
   - `SELECT Id, Name, Status, ComplianceAgreementStatus, ComplianceStatements, DF26_Compliance_State__c, DF26_Gates_Required__c, DF26_Gates_Complete__c, DF26_Documents_Requested__c, DF26_Latest_Change__c FROM MngEvent WHERE Id = '<event id>'`
   - Ready needs: `Status` = Approved (not Draft or PendingApproval); `ComplianceAgreementStatus` is NotRequired, AgreementOptional or Agreed (AgreementRequired means still open); `DF26_Compliance_State__c` is Clear or Not Required; `DF26_Gates_Complete__c` equals `DF26_Gates_Required__c`.
3. **Budget vs estimate.** Compare the event rollups, then the funding lines.
   - `SELECT Id, Name, AllocatedAmount, TotalEstimatedExpenseAmount, TotalActualExpenseAmount, DF26_Approval_State__c FROM MngEventBudget WHERE MngEventId = '<event id>'`
   - `SELECT ExpenseTypeId, ExpenseType.Name, Amount, Quantity, Status FROM EstimatedExpense WHERE ExpenseSourceId = '<event id>' ORDER BY Amount DESC`
   - Flag: estimate above the allocated amount; any funding line whose `DF26_Approval_State__c` is not Approved; no allocation at all.
4. **Participants and RSVPs.** Count by response and attendance.
   - `SELECT ParticipantResponse, COUNT(Id) n FROM MngEventParticipant WHERE MngEventId = '<event id>' GROUP BY ParticipantResponse`
   - `SELECT Id, Name, ParticipantResponse, IsInvitationSent, InvitationConsent, AttendanceConsent, DiscrepancyReason FROM MngEventParticipant WHERE MngEventId = '<event id>' AND (IsInvitationSent = false OR DiscrepancyReason != null OR InvitationConsent = 'Pending') LIMIT 50`
   - Compare Accepted to `EstimatedParticipantCount`. Any `DiscrepancyReason` (for example AccountUtilizationLimitReachedBlock) is a compliance item to resolve before the event.
5. **Products.** `SELECT Id, ProductReferenceRecord.Name FROM MngEventProduct WHERE MngEventId = '<event id>'`. Flag if none are attached, or if a `DiscrepancyReason` of ManagedEventContainsRestrictedProducts appeared in step 4.
6. **Write the readiness check.** Start with a one-line verdict: Ready, Ready with actions, or Not ready, plus the event name and date. Then a table: Area | Status (Green, Amber, Red) | Evidence | Action and owner. Areas, in order: Approval, Compliance, Budget, Participants, Products. End with "Top 3 actions before the event". Keep it under 25 lines.

## Guidelines
- Use only the fields above. Never assume an event is compliant because a field is blank; say "not recorded".
- "Budget vs estimate" means `TotalEstimatedExpenseAmount` against the allocated `MngEventBudget.AllocatedAmount`. After the event, compare `TotalActualExpenseAmount` too.
- If no `MngEvent` rows come back, say no event data is available to you. Do not invent values. Event data may not be visible to field reps.
- Do not approve, submit or edit the event or its budget. Ask before creating or updating any record.
- Do not recommend which HCPs to invite; invitation and utilization limits are compliance decisions. Show the facts only.
- If a query fails with "No such column" or "is not supported", that field or object is hidden from you. Rerun the query without that field, or skip that step, and say which data is not available to you. Do not explore metadata or guess other fields.

## Business value
- **The problem:** Events are cancelled or delayed late because an approval, budget line or compliance item was missed. Checking each tab by hand takes time and gaps surface close to the date.
- **Value lever:** Compliance risk and productivity: one consolidated view catches blocking items early and avoids wasted spend on events that cannot proceed.
- **KPIs to move:** Share of events approved at least 14 days before start (`MngEvent.Status`, `StartDateTime`); events with an open compliance item at event day; estimate vs allocation variance (`MngEventBudget`).
- **Value math (illustrative):** If an events manager runs 10 readiness checks a week and saves 15 minutes each (assumption), that is about 2.5 hours a week. If 1 event in 20 is rescued from late cancellation (assumption) the saved sunk cost is the event's `TotalEstimatedExpenseAmount`.
- **Who else benefits:** Compliance reviewers, field reps hosting the event, finance.

## Example prompts
- "Is the Madrid cardiology dinner ready to run?"
- "Readiness check for my event next week."
- "What is blocking approval on the speaker program on the 14th?"

## Objects used
`MngEvent`, `MngEventParticipant`, `MngEventBudget`, `EstimatedExpense`, `MngEventProduct`
