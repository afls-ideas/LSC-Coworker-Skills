# LSC Coworker Skills

These are AI Skills that teach **Agentforce Coworker** the **Life Sciences Cloud (LSC)** data model. Once they're installed, Coworker knows things like:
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

## The skills

| File | Skill name | When Coworker uses it |
|---|---|---|
| [docs/skills/lsc-data-model.md](docs/skills/lsc-data-model.md) | Life Sciences Cloud Data Model | HCPs, health systems, IDNs, affiliations, NPIs, specialties, speakers, territories and targets |
| [docs/skills/lsc-visits-detailing.md](docs/skills/lsc-visits-detailing.md) | Life Sciences Cloud Visits and Detailing | Calls and visits, products detailed, key-message reactions, samples, last and next visit |
| [docs/skills/lsc-medical-compliance.md](docs/skills/lsc-medical-compliance.md) | Life Sciences Cloud Medical and Compliance | Medical inquiries, adverse events, off-label requests, medical insights, what a rep may say |
| [docs/skills/lsc-events.md](docs/skills/lsc-events.md) | Life Sciences Cloud Events | Speaker programs, HCP events, invitees, RSVPs, attendance, budgets |

Each file has a **Name**, a **When to use** description (the text Coworker matches against to decide when to load the skill), **Steps** and **Guidelines**.

## What they change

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

**For each file in `docs/skills/`:**

1. Open **Coworker** (`/lightning/coworker`, or **Ask** in the header). In the sidebar, go to **Skills**, then **+ New**.
2. In the builder chat, paste:
   ```
   Create a new skill for me. Target agent: Coworker. Use this definition as written (keep the object and field API names exactly):

   <contents of the skill file>
   ```
3. Review the draft and click **Confirm**. Confirm in the same session, because the draft isn't kept.
4. Open the skill and click **Publish**.

**Updating a skill later:**
- Open it from the **Skills** library. Use the library card, not a Recents chat that happens to have the same name.
- Edit the Steps, then click **Save as a new version**. Plain *Save* is disabled while a version is published.
- Click **Publish**. A toast confirms *"Version N/… was activated"*.

**Notes:**
- **The description is limited to 255 characters.** Every file here fits.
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
