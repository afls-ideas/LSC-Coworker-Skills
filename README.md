# LSC Coworker Skills

These are AI Skills for **Agentforce Coworker** on **Life Sciences Cloud (LSC)**, in two layers:

1. **Four ontology skills** (`docs/skills/lsc-*.md`) teach Coworker the LSC data model.
2. **100 business-process skills** (`docs/skills/<persona>/`) turn that data into the deliverables each commercial persona needs, such as a KAM account summary, a pre-call brief, a benefit-verification status report, a formulary pull-through plan or an oncology account summary. See [Business-process skills](#business-process-skills-100).

With the ontology skills installed, Coworker knows things like:
- HCPs are Person Accounts, not Contacts.
- Affiliations are stored on `ProviderAffiliation`.
- "My targets" comes from territory alignment, not record ownership.
- Key-message reactions are on `ProviderVisitDtlProductMsg`.

With that knowledge it answers everyday field questions directly from CRM, without first exploring metadata to work it out.

> ## ⚠️ Skills cannot be deployed as metadata yet
>
> As of Winter '27 (release 264), there is **no Metadata API type for Coworker AI Skills**. You can't add them to `package.xml`, retrieve them with `sf project retrieve start`, or deploy them with `sf project deploy start`, and they can't be included in a package.
>
> These files are therefore the **source of truth**, and you install them by **copying and pasting** (steps below). Metadata API support is planned. Until it ships, every org needs its own copy, and any change has to be pasted into each org again.

## Ontology skills (4)

| File | Skill name | When Coworker uses it |
|---|---|---|
| [docs/skills/lsc-data-model.md](docs/skills/lsc-data-model.md) | Life Sciences Cloud Data Model | HCPs, health systems, IDNs, affiliations, NPIs, specialties, speakers, territories and targets |
| [docs/skills/lsc-visits-detailing.md](docs/skills/lsc-visits-detailing.md) | Life Sciences Cloud Visits and Detailing | Calls and visits, products detailed, key-message reactions, samples, last and next visit |
| [docs/skills/lsc-medical-compliance.md](docs/skills/lsc-medical-compliance.md) | Life Sciences Cloud Medical and Compliance | Medical inquiries, adverse events, off-label requests, medical insights, what a rep may say |
| [docs/skills/lsc-events.md](docs/skills/lsc-events.md) | Life Sciences Cloud Events | Speaker programs, HCP events, invitees, RSVPs, attendance, budgets |

Each file has a **Name**, a **When to use** description (the text Coworker matches against to decide when to load the skill), **Steps** and **Guidelines**.

## Business-process skills (100)

Each skill produces one deliverable for one persona. It gives Coworker the exact queries to run, defines the terms that are easy to get wrong, sets the output layout, and builds in the compliance rules for that role.

**How they were built and checked:**
- Every object and field was checked against the live schema of an LSC demo org (203 objects described).
- **All 518 SOQL queries in the 100 files compile** and were run against the org.
- Every name is at most 60 characters and every description at most 255. Descriptions are written so that 100 skills can sit side by side without overlapping.
- Business processes come from the persona playbooks in [life-sciences-agency-agents](https://github.com/afls-ideas/life-sciences-agency-agents) and the LSC product skills in [lsc-for-claude](https://github.com/SalesforceLabs/lsc-for-claude).

### What each file contains

| Section | Pasted into Coworker? | Purpose |
|---|---|---|
| Name, When to use | Yes | The name and the 255-character description Coworker matches against |
| Steps | Yes | Exact SOQL and the output layout (verdict line, tables, ordering, length) |
| Guidelines | Yes | Definitions, compliance routing, empty-data handling, ask-before-write |
| Business value | **No** | The problem, value lever, KPIs to move (measurable in LSC), illustrative value math, who else benefits |
| Example prompts, Objects used | No | For testing and for admins |

The value math in each file is **illustrative**. Every input is labelled *assumption*, so you can replace it with your own numbers. None of it is an industry benchmark.

### Where the value comes from

| Persona | Main value levers | Examples of KPIs the skills point to |
|---|---|---|
| Field sales rep | Call quality, reach and frequency, rep time back to customers | Calls per target versus goal, message reaction mix, prep time per call |
| Key account manager | Account-plan coverage, decision-maker reach, pipeline | Objectives on track, mapped stakeholders engaged, open opportunity value |
| Patient services and FRM | Time to therapy, abandonment, case backlog | Days from enrollment to first fill, benefit verifications pending, escalations aged |
| Market access | Pull-through of formulary wins, access-barrier response, contract risk | Accounts reached after a win, barriers logged and routed, renewals inside 90 days |
| Medical and compliance | Insight-to-strategy speed, inquiry SLA, adverse-event and off-label risk | Inquiries open past SLA, insight themes per product, AE mentions routed in 24 hours |
| First-line manager | Coaching time, team execution | Team call-plan adherence, coaching notes per rep |
| Sales operations | Data quality, alignment accuracy, incentive inputs | Targets without an alignment, HCPs missing NPI or specialty |
| Marketing and events | Event ROI, message effectiveness, consented reach | Attendance versus RSVP, cost per attendee, consented HCPs per channel |
| MedTech | Case coverage, inventory, capital pipeline | Cases covered, expiring units, capital deals by stage |
| Therapeutic areas | Account summaries shaped by how each TA is sold | TA-specific: cadence gaps, referral maps, seasonal readiness |

### Field sales rep (13)

| Skill | When Coworker uses it |
|---|---|
| [Rep: Pre-Call HCP Brief](docs/skills/sales-rep/rep-01-precall-hcp-brief.md) | Pharma sales rep prepping for a call: "pre-call brief for Dr. X", "prep me for my next visit", "what happened last time with this HCP". One-page brief with affiliations, last 3 visits, reactions, open items, samples, one objective. |
| [Rep: Weekly Call Plan](docs/skills/sales-rep/rep-02-weekly-call-plan.md) | Pharma sales rep planning the week: "who should I see this week", "build my call plan", "my overdue targets". Ranks my targeted HCPs by overdue visits vs. goal and advocacy, with next objective, grouped by city. |
| [Rep: Post-Call Wrap-Up](docs/skills/sales-rep/rep-03-post-call-wrapup.md) | Pharma sales rep after a call: "wrap up my visit with Dr. X", "summarize my call", "what follow-up do I owe". Summarizes what was detailed and reactions, drafts the next objective, proposes a task, flags AE and off-label. |
| [Rep: Key Message Resonance](docs/skills/sales-rep/rep-04-message-resonance.md) | Pharma sales rep asking which approved key messages work: "which messages land with my HCPs", "message reactions by product", "what resonates with cardiologists". Reaction mix by message, product and specialty, last 90 days. |
| [Rep: Sample Allowance Check](docs/skills/sales-rep/rep-05-sample-management.md) | Pharma sales rep checking samples: "can I drop samples with Dr. X", "sample limit for this HCP", "who is near their sample cap". Shows limit rules, recent drops by HCP and product, and compliance reminders. |
| [Rep: My Activity Goal Attainment](docs/skills/sales-rep/rep-06-goal-attainment.md) | Pharma sales rep checking goals: "am I on track for my calls", "my goal attainment", "how many calls do I still need". Compares calls and details with activity goals this period, shows the gap and what to do in the remaining days. |
| [Rep: Lapsed HCP Win-Back](docs/skills/sales-rep/rep-07-lapsed-prescriber-winback.md) | Pharma sales rep looking for HCPs gone quiet: "which targets have I lost touch with", "lapsed HCPs", "win-back list". Targets with a gap in visits or a negative last reaction, with reason and re-engagement angle. |
| [Rep: New HCP in Territory](docs/skills/sales-rep/rep-08-new-hcp-onboarding.md) | Pharma sales rep with a newly aligned HCP: "new HCP in my territory", "tell me about Dr. X before my first visit", "onboard this prescriber". Profile, specialty, affiliations, speaker status, consent, first-call plan. |
| [Rep: Channel Consent Check](docs/skills/sales-rep/rep-09-consent-check.md) | Pharma sales rep before sending email or a remote detail: "can I email Dr. X", "does she consent to WhatsApp", "channel consent check". Shows which channels the HCP opted in to, since when, and whether it is current. |
| [Rep: Practice and Office Map](docs/skills/sales-rep/rep-10-office-staff-map.md) | Pharma sales rep visiting a practice or clinic: "who works at this practice", "map the office", "who should I see first at Riverside Clinic". Lists HCPs by affiliation, primary or secondary, with the order to see them. |
| [Rep: Speaker Program Invite List](docs/skills/sales-rep/rep-11-speaker-program-invites.md) | Pharma sales rep inviting HCPs to a speaker or education program: "who should I invite to the dinner program", "RSVP status for my event", "past no-shows". Suggests targets, RSVPs, no-show history, limits. |
| [Rep: Capture a Field Insight](docs/skills/sales-rep/rep-12-medical-insight-capture.md) | Pharma sales rep logging what an HCP said: "capture an insight from my call", "log this HCP feedback", "draft a field insight". Turns notes into a structured insight draft linked to HCP and product; asks before saving. |
| [Rep: Territory Whitespace](docs/skills/sales-rep/rep-13-territory-whitespace.md) | Pharma sales rep hunting untapped potential: "territory whitespace", "which targets never heard about product X", "HCPs I have only detailed once". Targets not detailed, or detailed once, on products available in my territory. |

### Key account manager (13)

| Skill | When Coworker uses it |
|---|---|
| [KAM: Key Account Summary](docs/skills/kam/kam-01-account-summary.md) | Key Account Manager: one-page summary of an IDN, health system or academic center. Use for "summarize my key account", "account snapshot for X Health", "where do we stand with this IDN": plan, objectives, stakeholders, activity, pipeline. |
| [KAM: Account Plan Health Check](docs/skills/kam/kam-02-account-plan-health.md) | Key Account Manager: audit an account plan for completeness. Use for "is my account plan current", "plan health check", "which objectives have no measures or are overdue", "plan percent complete", "SWOT gaps". |
| [KAM: Stakeholder Map and Coverage](docs/skills/kam/kam-03-stakeholder-map.md) | Key Account Manager: map who matters at an IDN or health system. Use for "stakeholder map", "who are the decision makers at this account", "who haven't we met", "coverage gaps", "who owns the relationship". |
| [KAM: SWOT and Political Analysis Refresh](docs/skills/kam/kam-04-swot-refresh.md) | Key Account Manager: draft updates to an account plan's SWOT and PESTLE text from recent insights and deals. Use for "refresh my SWOT", "update the political analysis", "draft plan text from recent activity". |
| [KAM: P&T Committee Prep](docs/skills/kam/kam-05-pt-committee-prep.md) | Key Account Manager: prepare for a P&T or pathways committee review. Use for "P&T prep", "who sits on the formulary committee", "committee members and stance", "what evidence does the committee need", "committee date". |
| [KAM: IDN Network View](docs/skills/kam/kam-06-idn-network-view.md) | Key Account Manager: see an IDN as a network. Use for "IDN network view", "child hospitals of this health system", "HCPs per site", "where do we have activity and where is it blank". |
| [KAM: Account Opportunity Pipeline](docs/skills/kam/kam-07-opportunity-pipeline.md) | Key Account Manager: review the opportunity pipeline at a key account. Use for "pipeline for this account", "opportunities by stage", "slipped deals", "what closes this quarter", "next steps on my deals". |
| [KAM: Account Team Huddle](docs/skills/kam/kam-08-cross-functional-team.md) | Key Account Manager: prepare the cross-functional account team huddle. Use for "who from field, MSL and market access touched this account", "team huddle", "who is on the account team", "what's next by function". |
| [KAM: Quarterly Business Review Pack](docs/skills/kam/kam-09-qbr-pack.md) | Key Account Manager: build the quarterly business review (QBR) outline for an account. Use for "QBR pack", "quarterly review for this account", "objectives vs measures", "wins, risks and asks for next quarter". |
| [KAM: Contract Status](docs/skills/kam/kam-10-contract-status.md) | Key Account Manager: check contract status at an account. Use for "active contracts for this account", "when does the contract end", "renewal window", "contract line items". Status only, no pricing advice. |
| [KAM: Competitive Intelligence Digest](docs/skills/kam/kam-11-competitive-intel.md) | Key Account Manager: digest of competitor activity at an account. Use for "competitor mentions at this account", "who are we up against", "competitive intel digest", "competitors on my deals". |
| [KAM: Action Plan Progress](docs/skills/kam/kam-12-action-plan-progress.md) | Key Account Manager: track account action plan progress. Use for "action plan progress", "overdue account tasks", "who owns what on this account", "KAM action plan templates", "plan completion". |
| [KAM: Key Account List Review](docs/skills/kam/kam-13-account-list-review.md) | Key Account Manager: review my key account lists. Use for "my key accounts", "review my account list", "which key accounts have no plan", "tiering and last activity across my accounts". |

### Patient services and field reimbursement (12)

| Skill | When Coworker uses it |
|---|---|
| [Patient Services: Enrollee Summary](docs/skills/patient-services/ps-01-enrollee-summary.md) | Hub case manager or FRM: one patient's program view. Use for "summarize enrollee X", "where is this patient in the program", program, status, products, benefit verification, assistance and current work order step. |
| [Patient Services: Benefit Verification Status](docs/skills/patient-services/ps-02-benefit-verification.md) | Hub case manager or FRM: benefit verification (BV) status. Use for "open BV requests", "what is missing for BV", coverage benefit items, deductibles, limits and PA requirements for a patient's plan. |
| [Patient Services: Time to Therapy Tracker](docs/skills/patient-services/ps-03-time-to-therapy.md) | Hub or program manager: time to therapy. Use for "who is stuck", "enrollees by stage", "days in stage", "patients waiting too long" and the escalation list across enrolled, BV, PA and shipped. |
| [Patient Services: Coverage by Payer Plan](docs/skills/patient-services/ps-04-coverage-by-plan.md) | Hub case manager or FRM: a patient's payer plan. Use for "what plan is this patient on", payer, plan type, member plan status, primary or secondary coverage and the coverage benefits on file. |
| [Patient Services: Financial Assistance Eligibility](docs/skills/patient-services/ps-05-financial-assistance.md) | Hub case manager or FRM: financial assistance. Use for "does this patient need copay or bridge help", program assistance records, eligibility rules and what documents to collect. No guarantees. |
| [Patient Services: Hub Referral Intake Checklist](docs/skills/patient-services/ps-06-hub-referral-intake.md) | Hub case manager: validate a new patient referral. Use for "check this referral", "is the enrollment complete", missing prescriber, site, enrollment card, consent or required fields before moving a patient forward. |
| [FRM: Office Access Profile](docs/skills/patient-services/ps-07-office-access-profile.md) | Field reimbursement manager: prepare for an office visit. Use for "office access profile", active enrollees at a practice, open cases, BV outcomes, recurring denial themes and the reimbursement education to deliver. |
| [Patient Services: Case Escalation Queue](docs/skills/patient-services/ps-08-case-escalations.md) | Patient-services lead: the case escalation queue. Use for "open patient cases", "which cases are breaching", cases by priority and age, SLA milestone breaches and what to escalate today. |
| [Patient Services: Program Performance](docs/skills/patient-services/ps-09-program-performance.md) | Program manager: patient program performance. Use for "how is the program doing", enrollment vs target, active and unenrolled counts, opt-out reasons, by product and site. |
| [Patient Services: Adherence Risk Review](docs/skills/patient-services/ps-10-adherence-risk.md) | Nurse educator or case manager: adherence risk. Use for "who may drop off therapy", enrollees who opted out or unenrolled, stalled work orders, an outreach plan and routing any possible adverse event. |
| [Patient Services: Site of Care Options](docs/skills/patient-services/ps-11-site-of-care.md) | Hub case manager or FRM: site of care options. Use for "where can this patient be treated", program sites and facilities near the prescriber, practitioner affiliations and accepted payer networks. |
| [Patient Services: Rep-to-Hub Handoff Rules](docs/skills/patient-services/ps-12-rep-handoff.md) | Rep or manager: a patient access problem heard in the field. Use for "a patient can't get the drug", "how do I refer to the hub or FRM", what the rep may share and the compliance firewall. No patient data. |

### Market access and payer (10)

| Skill | When Coworker uses it |
|---|---|
| [Market Access: Payer Account Summary](docs/skills/market-access/ma-01-payer-account-summary.md) | Payer Account Manager: one-page summary of a payer, PBM or health plan: plans, member counts, contracts, open opportunities, stakeholders, recent activity. Use for "summarize payer X", "prep my Aetna account review", "payer account snapshot". |
| [Market Access: Formulary Status Lookup](docs/skills/market-access/ma-02-formulary-status.md) | Payer Account Manager or KAM: look up formulary tier, status, prior authorization, step therapy and effective dates for a product at a payer. Use for "is our brand on formulary at X", "what tier is it", "coverage status". |
| [Market Access: Formulary Pull-Through](docs/skills/market-access/ma-03-pull-through-plan.md) | Payer Account Manager or brand lead: after a formulary win, build a pull-through plan: which affiliated HCPs and targets to tell, approved messages, and call tracking. Use for "formulary win pull-through", "who do we tell". |
| [Market Access: Access Barrier Digest](docs/skills/market-access/ma-04-access-barrier-log.md) | Market Access analyst or payer manager: digest of access barriers by payer (prior auth, denials, step edits) from field insights, cases and benefit-verification outcomes. Use for "access barrier report", "why are claims denied at X". |
| [Market Access: Contract Renewal Watch](docs/skills/market-access/ma-05-contract-renewal.md) | Payer Account Manager: contracts ending within 180 days with owner, status, term and related opportunities, ranked by urgency. Use for "which payer contracts expire soon", "renewal watchlist", "contracts ending this quarter". |
| [Market Access: Account Payer Mix](docs/skills/market-access/ma-06-payer-mix-by-account.md) | Payer Account Manager or KAM: payer and plan-type mix for a health system or IDN, as aggregate member-plan counts only, never patient detail. Use for "payer mix at this hospital", "which payers cover their patients". |
| [Market Access: IDN Value Story Inputs](docs/skills/market-access/ma-07-idn-value-story.md) | KAM or payer manager: gather inputs for an approved IDN or payer value story: plan priorities, objectives, stakeholders and evidence requests to route to HEOR. Use for "value story inputs", "IDN priorities", "what evidence do they want". |
| [Market Access: P&T Review Calendar](docs/skills/market-access/ma-08-pt-review-calendar.md) | Payer Account Manager or analyst: upcoming P&T committee and formulary reviews from account plans, tasks and events, with prep owners and gaps. Use for "P&T calendar", "upcoming formulary reviews", "who owns prep". |
| [Market Access: Rebate Program Review](docs/skills/market-access/ma-09-rebate-program-review.md) | Payer Account Manager or analyst: internal view of rebate programs, enrolled members, status and payout periods. Use for "rebate program status", "payout period summary", "who is enrolled". Descriptive only; no pricing advice. |
| [Market Access: Field Access Messaging Guardrails](docs/skills/market-access/ma-10-field-access-messaging.md) | Rep or KAM: what you may say to an HCP about coverage and access for a product, with approved messages and what to route to Market Access. Use for "can I tell the doctor it's covered", "what can I say about formulary". |

### Medical affairs and compliance (10)

| Skill | When Coworker uses it |
|---|---|
| [MSL: KOL Profile](docs/skills/medical/med-01-kol-profile.md) | MSL scientific profile of a KOL or expert: tier, specialties, affiliations, speaker or expert status, past MSL visits, insights and medical inquiries. Use for "KOL profile", "prep my MSL call with Dr. X", "what do we know about this expert". |
| [MSL: Territory KOL Engagement Plan](docs/skills/medical/med-02-msl-territory-plan.md) | MSL planning view of my territory KOLs by tier: last MSL interaction, engagement gaps and who to see next. Use for "my KOL plan", "which KOLs haven't I seen", "MSL engagement gaps", "plan my MSL quarter". |
| [Medical: Insight Theme Analysis](docs/skills/medical/med-03-insight-themes.md) | Medical Affairs analysis of field medical insights: top themes by product, topic and specialty over a period, with quotes. Use for "insight themes", "what are KOLs telling us", "medical insights summary for Q3". |
| [Medical Information: Inquiry Queue](docs/skills/medical/med-04-inquiry-queue.md) | Medical Information work queue: open medical inquiries by status, age and channel, overdue against the 2-day SLA, drafts stuck, adverse events to route. Use for "inquiry queue", "overdue inquiries", "what's open in MedInfo". |
| [Medical Information: Inquiry Trends](docs/skills/medical/med-05-inquiry-trends.md) | Medical Information trend report: inquiry questions by product, topic and month, emerging topics and FAQ or standard-response candidates. Use for "inquiry trends", "top medical questions", "FAQ candidates", "emerging topics". |
| [Compliance: Adverse Event Reporting Check](docs/skills/medical/med-06-adverse-event-check.md) | Compliance check that visits, insights and inquiries mentioning side effects or adverse events each have an Adverse Event inquiry logged. Use for "AE reconciliation", "unreported adverse events", "side effect mentions". |
| [Compliance: Off-Label Detailing Review](docs/skills/medical/med-07-off-label-review.md) | Compliance review of detailing records flagged off-label (IsOffLabel) by rep, product and period, with remediation steps. Use for "off-label detailing", "off-label flags this quarter", "which reps were flagged off-label". |
| [Medical: Advisory Board Prep](docs/skills/medical/med-08-advisory-board-prep.md) | Medical Affairs advisory board planning: expert candidates by status, their past event participation, topics and expenses to date, and the budget so far. Use for "advisory board prep", "who can sit on the ad board", "expert shortlist". |
| [Compliance: HCP Transfer-of-Value Check](docs/skills/medical/med-09-hcp-spend-check.md) | Compliance check of one HCP's event participation and expenses year to date, flagging HCPs near a spend or frequency threshold for transparency reporting. Use for "HCP spend check", "transfer of value", "Sunshine Act". |
| [Medical: MSL and Rep Coordination Rules](docs/skills/medical/med-10-msl-rep-firewall.md) | Rules for what an MSL versus a rep may discuss, joint-call limits, and how a rep routes a clinical or off-label question to Medical through an inquiry. Use for "can I tell the MSL", "firewall", "refer to medical". |

### First-line sales manager (10)

| Skill | When Coworker uses it |
|---|---|
| [Manager: Team Activity Snapshot](docs/skills/manager/mgr-01-team-activity-dashboard.md) | Sales manager's team activity snapshot: calls completed by rep this month or quarter vs activity goal, call details, target coverage. Use for "how is my team doing", "calls by rep", "who is behind on calls", "goal attainment". |
| [Manager: Rep Coaching Brief](docs/skills/manager/mgr-02-coaching-brief.md) | Sales manager coaching one rep: call mix, key-message reactions, off-label flags, overdue targets, and three coaching points. Use for "coach [rep]", "prep my coaching session", "how is [rep] detailing", "rep performance review". |
| [Manager: Field Ride-Along Prep](docs/skills/manager/mgr-03-ride-along-prep.md) | Sales manager preparing a ride-along: the rep's planned visits for the day, a short brief per HCP, and what to observe. Use for "prep my ride-along with [rep]", "field day plan", "who are we seeing tomorrow". |
| [Manager: Target Coverage by Territory](docs/skills/manager/mgr-04-target-coverage.md) | Sales manager checking target coverage by territory: targeted accounts reached vs not reached, reach and call frequency. Use for "target coverage", "who haven't we seen", "reach and frequency", "untouched targets". |
| [Manager: Message Performance by Team](docs/skills/manager/mgr-05-message-performance.md) | Sales manager reviewing key-message performance across the team: Positive/Neutral/Negative reaction mix by approved message and which messages to retrain. Use for "which messages land", "message reactions by team". |
| [Manager: Sample Compliance Review](docs/skills/manager/mgr-06-sample-compliance.md) | Sales manager reviewing sample compliance: disbursements by rep vs provider sample limits, violations, warnings, unusual patterns. Use for "sample compliance", "over-limit samples", "sample disbursements by rep". |
| [Manager: Team Pipeline Review](docs/skills/manager/mgr-07-pipeline-review.md) | Sales manager reviewing team opportunity pipeline: open opportunities by rep and stage, amounts, forecast category, slipped or overdue close dates. Use for "team pipeline", "deals slipping", "pipeline by rep". |
| [Manager: Speaker Program ROI](docs/skills/manager/mgr-08-event-roi.md) | Sales manager reviewing speaker program and event ROI in the region: attendance, no-shows, cost per attendee, and follow-up visits after the event. Use for "speaker program ROI", "event attendance", "cost per attendee". |
| [Manager: Territory Health Scorecard](docs/skills/manager/mgr-09-territory-health.md) | Sales manager's territory health scorecard: target coverage, call frequency, goal attainment, open inquiries and field insights per territory. Use for "territory health", "territory scorecard", "how is each territory doing". |
| [Manager: Weekly 1:1 Agenda](docs/skills/manager/mgr-10-one-on-one.md) | Sales manager preparing a weekly 1:1 with a rep: last week's calls, wins, gaps vs goal, open tasks, next-week focus. Use for "prep my 1:1 with [rep]", "weekly one-on-one agenda", "rep weekly review". |

### Sales operations (8)

| Skill | When Coworker uses it |
|---|---|
| [Sales Ops: Territory Alignment Audit](docs/skills/sales-ops/ops-01.md) | Sales ops analyst auditing territory alignment: accounts in multiple or no territories, targeted accounts with no rep, orphaned HCPs, vacant territories. Use for "alignment audit", "orphan accounts", "territory gaps". |
| [Sales Ops: Target List Quality Check](docs/skills/sales-ops/ops-02.md) | Sales ops analyst checking target list quality: targets missing NPI or specialty, inactive HCPs, duplicates. Use for "target list clean-up", "bad targets", "target list quality" before call plans or goals are set. |
| [Sales Ops: Call Plan Adherence](docs/skills/sales-ops/ops-03.md) | Sales ops analyst measuring call plan adherence: planned vs completed visits by territory and week, cancellations and abandoned calls. Use for "call plan adherence", "planned vs actual calls", "call completion rate". |
| [Sales Ops: Activity Goal Setup Review](docs/skills/sales-ops/ops-04.md) | Sales ops analyst reviewing activity goal setup: goals and measures configured per account, territory and product; missing goals, zero goals, weights. Use for "goal setup review", "missing goals", "goal measures check". |
| [Sales Ops: Product-Territory Availability](docs/skills/sales-ops/ops-05.md) | Sales ops analyst checking which products each territory may detail or sample, and gaps vs the launch plan. Use for "product availability by territory", "can territory X detail product Y", "launch readiness gaps". |
| [Sales Ops: HCP Master Data Quality](docs/skills/sales-ops/ops-06.md) | Data steward checking HCP master data: HCPs missing NPI, specialty, primary affiliation or address. Use for "HCP data quality", "missing NPI", "HCPs with no primary affiliation", "master data clean-up". |
| [Sales Ops: Incentive Comp Activity Inputs](docs/skills/sales-ops/ops-07.md) | IC analyst compiling activity inputs by rep for a period: completed calls, product details, goal attainment. Informational only, no payout. Use for "IC activity inputs", "calls by rep this quarter". |
| [Sales Ops: Account Score and Segment Review](docs/skills/sales-ops/ops-08.md) | Sales ops reviewing territory account scores: score distribution, top-scoring accounts not targeted, targets with low scores. Use for "account scores", "segmentation review", "high score not targeted". |

### Marketing and events (8)

| Skill | When Coworker uses it |
|---|---|
| [Events: Program Readiness Check](docs/skills/marketing/mkt-01-event-readiness.md) | Brand or events manager checking if a speaker program or managed event is ready to run: approval status, budget vs estimate, RSVPs, products, compliance gates. Say "is this event ready", "event readiness check". |
| [Events: Post-Event Follow-Up](docs/skills/marketing/mkt-02-event-followup.md) | Brand or events manager after a speaker program or managed event: who attended, who no-showed, who has had a visit since, and what insights were captured. Say "post-event follow-up", "who do we follow up after the event". |
| [Marketing: Content Usage Analysis](docs/skills/marketing/mkt-03-content-usage.md) | Brand manager analysing which approved presentations and pages reps show HCPs, by product: usage, time on page, click-stream reactions. Say "content usage", "which slides get used", "which pages do HCPs spend time on". |
| [Marketing: Approved Email Review](docs/skills/marketing/mkt-04-email-performance.md) | Brand manager reviewing approved HCP email: active templates by product, sends, opens, bounces and consent coverage. Say "approved email performance", "email template review", "how are our HCP emails doing". |
| [Marketing: Campaign Audience Builder](docs/skills/marketing/mkt-05-campaign-audience.md) | HCP engagement strategist building a campaign audience: HCPs by specialty, targeted in a territory, email consent, and recent engagement. Say "build an audience", "who can we email", "target list for a campaign". |
| [Brand: Field Message Feedback](docs/skills/marketing/mkt-06-brand-message-feedback.md) | Brand manager reviewing how HCPs react to one brand's approved key messages in the field: reaction mix, verbatims, which messages to keep or rework. Say "message feedback", "how are our key messages landing". |
| [Events: Budget Tracker](docs/skills/marketing/mkt-07-event-budget.md) | Brand or events manager tracking event spend: budget pots, allocations to events, estimated vs actual expenses, remaining headroom. Say "event budget", "how much budget is left", "estimated vs actual event spend". |
| [Events: Speaker Bureau Utilization](docs/skills/marketing/mkt-08-speaker-bureau.md) | Brand or events manager reviewing the speaker bureau: experts by nomination or approval status, programs each has delivered, and who is over- or under-used. Say "speaker bureau", "speaker utilization", "which speakers are available". |

### MedTech (6)

| Skill | When Coworker uses it |
|---|---|
| [MedTech: Case Coverage Brief](docs/skills/medtech/mt-01.md) | MedTech rep or clinical specialist preparing for upcoming clinical cases: facility, surgeon, products, prep checklist. Use for "my cases this week", "case coverage brief", "prep for tomorrow's case". |
| [MedTech: Inventory and Lot Check](docs/skills/medtech/mt-02.md) | MedTech rep checking device inventory: product items on hand, serialized products with expiry, and recent stock movements at a location. Use for "do I have stock", "lot check", "serial numbers expiring". |
| [MedTech: Surgeon Preference Profile](docs/skills/medtech/mt-03.md) | MedTech rep building a surgeon profile before a case: case history, products used, notes and preferences. Use for "surgeon preferences", "what does Dr. X use", "history with this surgeon". |
| [MedTech: Value Analysis Committee Prep](docs/skills/medtech/mt-04.md) | MedTech account manager preparing for a hospital Value Analysis Committee (VAC): members, roles, criteria, evidence each needs (cost per case, outcomes). Use for "VAC prep", "value analysis committee", "who is on the VAC". |
| [MedTech: Order Status](docs/skills/medtech/mt-05.md) | MedTech rep checking orders for an account: status, items, quantities, estimated delivery. Use for "where is my order", "order status for this hospital", "open orders", "delivery date". |
| [MedTech: Capital Equipment Pipeline](docs/skills/medtech/mt-06.md) | MedTech capital sales rep or manager reviewing the capital equipment pipeline: opportunities by stage, budget cycle, close dates, competitors. Use for "capital pipeline", "my capital deals", "what closes this quarter". |

### Therapeutic-area account summaries (10)

| Skill | When Coworker uses it |
|---|---|
| [Oncology: Account Summary](docs/skills/therapeutic-areas/ta-01-oncology.md) | Oncology rep or KAM: summarise a cancer center or oncology practice before a call. Who shapes pathway and tumor-board decisions, biomarker testing and line-of-therapy themes, buy-and-bill vs oral channel, call cadence. Not for heme or cell therapy. |
| [Hematology and Cell Therapy: Center Readiness Summary](docs/skills/therapeutic-areas/ta-02-hematology-cell-therapy.md) | Heme or cell-therapy rep or KAM: is a treatment center ready? Certified-center readiness scorecard, community referrers sending patients, step-up dosing and observation logistics, hand-back to the referring hematologist. Not solid tumor. |
| [Rare Disease: Diagnostic Journey Summary](docs/skills/therapeutic-areas/ta-03-rare-disease.md) | Rare disease rep or KAM: map the diagnostic journey around an account. Specialists vs referring HCPs, centers of excellence, disease-awareness-only contact, and aggregate patient-services referrals by status. No patient names or details. |
| [Immunology: Account Summary](docs/skills/therapeutic-areas/ta-04-immunology.md) | Immunology rep or KAM: summarise a rheum, derm or GI practice. Biologic experience, hub and patient-services use, payer and step-therapy friction, specialty pharmacy, and how HCPs reacted to each key message. Aggregate patient data only. |
| [Cardiology: Account Summary](docs/skills/therapeutic-areas/ta-05-cardiology.md) | Cardiology rep: cover a practice or heart failure program. Which cardiologists and PCPs I am under-calling against a 4 to 8 week cycle, GDMT gaps and barriers from field insights, the PCP-to-cardiology referral network, cath lab context. |
| [Neurology: Account Summary](docs/skills/therapeutic-areas/ta-06-neurology.md) | Neurology rep or KAM: summarise an MS, migraine or Alzheimer's center. Infusion and facility capability, MRI or biomarker access from notes, sub-specialist referral links, care partners, trial or program sites, continuity and discontinuation themes. |
| [Respiratory: Account Summary](docs/skills/therapeutic-areas/ta-07-respiratory.md) | Respiratory rep: summarise a pulmonology, allergy or primary-care practice for asthma and COPD. Splits inhaler PCP lane from severe-asthma biologic lane, technique and spirometry gaps, step edits, and what to prioritise this season. |
| [Diabetes and Endocrine: Account Summary](docs/skills/therapeutic-areas/ta-08-diabetes-endocrine.md) | Diabetes or endocrine rep: triage a large primary-care and endo universe. Volume practices ranked by reach and recency, sample use per practice, formulary tier, CGM and device themes, PCP versus endocrinologist split. Account or territory view. |
| [Psychiatry: Account Summary](docs/skills/therapeutic-areas/ta-09-psychiatry.md) | Psychiatry rep or KAM: summarise a community mental health center, LAI clinic or psychiatry practice. Care team and coordinators, adherence program use in aggregate, restrictive-formulary and logistics themes, psychiatrist versus PCP split. |
| [Vaccines: Account Summary](docs/skills/therapeutic-areas/ta-10-vaccines.md) | Vaccines rep or account manager: summarise a pharmacy, clinic or health system for the season. Seasonal readiness, order history and status, standing-order and storage themes, contact and call plan by calendar window. |

### Compliance built into every skill

- Off-label questions go to Medical through a Medical Inquiry. Pricing and contracting go to Market Access.
- A possible adverse event is logged right away as an Adverse Event inquiry.
- Patient-identifiable data appears only in patient-services skills. Rep, KAM and TA skills show aggregates only, with small counts masked.
- Key messages are quoted only from approved `ProductGuidance`. Skills never write new promotional claims.
- Every skill is read-only by default and asks before creating or updating a record.

### Data you need for each persona

The skills run as the signed-in user, so they return only what that user can see. If a query comes back empty, every skill tells Coworker to say so and not invent values. Before a demo or rollout, check that these objects have data and that the persona's profile can read them:

| Area | Objects | Note |
|---|---|---|
| Formulary | `Formulary`, `FormularyItem` | Often empty in demo orgs. Formulary skills report "no formulary data available" until it's loaded |
| Account planning | `AccountPlan`, `AccountPlanObjective`, `AccountPlanStakeholder` | Field reps often see few or no plans. KAM profiles need read access |
| Patient services | `CareProgramEnrollee`, `CareBenefitVerifyRequest`, `CoverageBenefit`, `MemberPlan`, `PurchaserPlan`, `CarePgmEnrolleeWorkOrder` | Usually restricted to patient-services users, which is intended |
| Contracts and rebates | `Contract`, `RebateProgram`, `RebateProgramPayoutPeriod` | Usually Market Access only |
| Orders and inventory | `Order`, `OrderItem`, `ProductItem`, `SerializedProduct` | Needed for vaccines and MedTech skills |
| Events | `MngEvent`, `MngEventParticipant`, `Expert`, `Expense` | Check rep read access for event and spend skills |

**Field-level access matters as much as object access.** In the demo org, the field-rep profile can't see `Account.ParentId`, `Opportunity.AccountId`, `Opportunity.Amount`, `OpportunityLineItem.TotalPrice` or several custom fields (`Advocacy_Score__c`, `KOL_Tier__c`, `Tier__c`). When a query names a hidden field, Salesforce returns an error, not an empty result, and Coworker starts exploring metadata to work around it. All 518 queries compile as an admin. Run as a field rep, 115 fail: most are patient-services and market-access objects a rep isn't meant to see, and the rest are hidden fields in KAM, MedTech, medical, marketing and a few rep skills. Every skill tells Coworker to drop a hidden field and say what isn't available. For a clean result, give each persona read access to the fields its skills use. Check by running each skill's queries as a user of that persona before you roll out.

### Install by persona

Install only the folders for the people who will use them, for example `sales-rep/` plus `lsc-*.md` for a field team, or `kam/` plus `market-access/` for an account team. Two reasons:
- Coworker chooses a skill by its description. The fewer skills a user has, the more reliably it picks the right one.
- Each skill assumes the persona's data access. A rep doesn't need the patient-services skills, and those would return nothing for them anyway.

Paste only **Name**, **When to use**, **Steps** and **Guidelines**. Leave out Business value, Example prompts and Objects used. The install steps below are the same for every skill.

## What the ontology skills change

We asked five typical rep questions in a Life Sciences Cloud demo org, first without the skills and then with them:

| Question | Without skills | With skills |
|---|---|---|
| Which of my targeted HCPs haven't been visited in the last 60 days? | 17 steps, 0 results (filtered on record owner) | 1 query, correct list |
| What did I detail to Dr. X and how did they react to the messages? | 15 steps, no reactions found | 3 steps, every message with its reaction and the HCP's words |
| Which doctors are affiliated with hospital Y? | 8 steps; tried Contact and AccountContactRelation first | 2 steps |
| What is Dr. X's NPI and are they a speaker? | 13 steps, 2 errors | 2 steps |
| Does Dr. X have any open medical inquiries? | 5 steps, plain list | 2 steps, plus which drafts still need to be submitted to Medical |

In total, 58 steps came down to 10.

## Install (copy and paste)

**Before you start:**
- An org with Life Sciences Cloud and Agentforce Coworker.
- The user needs the **AI Skill User** permission set (`EinsteinGPTSkillUser`) to create skills.

**For each skill file you want:**

1. Open **Coworker** (`/lightning/coworker`, or **Ask** in the header). In the sidebar, go to **Skills**, then **+ New**.
2. In the builder chat, paste:
   ```
   Create a new skill for me. Target agent: Coworker. Use this definition as written (keep the object and field API names exactly):

   <Name, When to use, Steps and Guidelines from the skill file>
   ```
3. Review the draft and click **Confirm**. Confirm in the same session, because the draft isn't kept.
4. Open the skill and click **Publish**.

**Updating a skill later:**
- Open it from the **Skills** library. Use the library card, not a Recents chat that happens to have the same name.
- Edit the Steps, then click **Save as a new version**. Plain *Save* is disabled while a version is published.
- Click **Publish**. A toast confirms *"Version N/… was activated"*.

**Notes:**
- **The description is limited to 255 characters.** Every file here fits.
- Optional: edit the queries for your org first, for example custom field names or record type developer names (`LSDO_*` in these files come from the demo org).
- The editor drops bold and italics but keeps the text and the backtick API names, which is what matters.
- Skills are **private** to whoever creates them until they're shared with users or groups. A skill runs as the user, with that user's data access.
- To check a skill is working, ask a matching question. The chat should show *"Loaded skill Life Sciences Cloud …"*.

## Tips for writing LSC skills

- **Give exact SOQL with real field names** for questions that need a non-obvious object. A description of the object alone wasn't enough for Coworker to find key-message reactions; once the skill included the two exact queries, it did.
- **Say what words mean.** Examples: "my targets" means territory alignment with `IsTargetedAccount = true`, never `OwnerId`; "recent" means up to today; "open" means not Responded or Closed.
- **Fix data and skills separately.** If the rows exist but Coworker queries the wrong object, field or filter, fix the skill. If the right query returns blanks, fix the data. For example, `ProviderAcctTerritoryInfo.LastProviderVisitDate` is derived from `LastProviderVisitId`, so it stays blank unless that ID is set.
- Mention UI labels as well as API names (for example *Product Detail* = `ProviderVisitProdDetailing`), because Coworker's tool steps show the labels.

## Related

- [Commercial_Engagement_Agents_Powerpack](https://github.com/afls-ideas/Commercial_Engagement_Agents_Powerpack): Agentforce agents for life sciences commercial teams, tested in Coworker.
