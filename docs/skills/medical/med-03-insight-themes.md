# Skill: Medical: Insight Theme Analysis

**Name:** Medical: Insight Theme Analysis

**Persona:** Medical Director / Medical Affairs Lead · **Area:** All

**When to use (description, max 255 characters):** Medical Affairs analysis of field medical insights: top themes by product, topic and specialty over a period, with quotes. Use for "insight themes", "what are KOLs telling us", "medical insights summary for Q3".

## Steps

1. **Fix the scope.** The queries below use 90 days; change the number to match. Ask for the period (default: last 90 days up to today) and, if given, a product and specialty. Compute the period start as today minus the number of days.
2. **Pull the insights in scope.** `Content` is the insight text. `AI_Summary__c` is a generated summary, and `TopicNames` is the topic tags.
   - `SELECT Id, Name, Content, AI_Summary__c, TopicNames, AI_Cluster_Key__c, UpvoteCount, CreatedDate, VisitId FROM MedicalInsight WHERE CreatedDate >= LAST_N_DAYS:90 ORDER BY CreatedDate DESC LIMIT 200`
   - Skip rows where `AI_Redacted__c = true`. Do not quote them.
3. **Attach products and specialties.**
   - `SELECT MedicalInsightId, Product.Name FROM MedicalInsightProduct WHERE MedicalInsightId IN (<insight ids from step 2>)`
   - `SELECT MedicalInsightId, AccountId, Account.Name FROM MedicalInsightAccount WHERE MedicalInsightId IN (<insight ids from step 2>)`
   - `SELECT AccountId, Specialties FROM HealthcareProvider WHERE AccountId IN (<account ids from above>)`
4. **Group into themes.** Group by `AI_Cluster_Key__c` when it is filled, then by `TopicNames`. Otherwise read `Content` and group by meaning. Count insights per theme and the number of distinct HCPs.
   - A theme needs at least 2 insights from 2 different HCPs. Otherwise list it under "single mentions".
   - Count the same insight once per theme, even if it is linked to several HCPs.
5. **Rank.** Take the top 5 themes by distinct-HCP count, with insight count and `UpvoteCount` as tiebreakers. For each theme choose 1 or 2 short, verbatim quotes from `Content`. Quote only the first 200 characters. Do not name the HCP in quotes unless the user asks.
6. **Write the theme report.**
   - Open with one line: "N insights from M HCPs, <period>, <product or all products>."
   - Then a table: Rank | Theme | Insights | HCPs | Products | Top specialties | Example quote.
   - Add a **Shifts** line comparing with the prior period of the same length. Run the same query for that window and say which themes are new or growing.
   - End with **For Medical strategy to consider**: evidence gaps or education needs that follow from the themes, flagged as suggestions.

## Guidelines
- Insights are field-reported perceptions. They are not product claims and not verified clinical evidence. Say so in the report.
- If any insight describes a possible side effect, flag it separately and tell the user to log an Adverse Event inquiry right away. Do not include it in theme counts as a finding about safety.
- The org may show a rep only the insights they own or share. If the count looks small, say the data you can see may be partial.
- If no rows come back, say no medical insight data is available to you. Do not invent values.
- Never turn a theme into a promotional message. Medical decides what to do with it.
- If a query fails with "No such column" or "is not supported", that field or object is hidden from you. Rerun the query without that field, or skip that step, and say which data is not available to you. Do not explore metadata or guess other fields.

## Business value
- **The problem:** Medical insights pile up in the system without being read together, so strategy responds to anecdotes, not patterns.
- **Value lever:** Medical strategy quality and time. Themes with counts turn field intelligence into evidence-generation and education decisions.
- **KPIs to move:** Insights per MSL visit (from `MedicalInsight` and `Visit`); insights that feed a documented strategy action; time to produce a quarterly insight report.
- **Value math (illustrative):** If compiling a quarterly insight report takes 3 days (assumption) and drops to 0.5 day, Medical saves about 2.5 days per report per product.
- **Who else benefits:** MSLs, Brand and Marketing (through Medical), Medical Information, Clinical Development.

## Example prompts
- "What are the top insight themes this quarter?"
- "What are cardiologists telling us about our product in the last 60 days?"
- "Summarise medical insights by topic, with quotes."

## Objects used
`MedicalInsight`, `MedicalInsightProduct`, `MedicalInsightAccount`, `HealthcareProvider`
