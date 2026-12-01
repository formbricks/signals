# CX landscape: Actionable, TheyDo, JourneyTrack, and what they imply for Signals

Research date: 2026-12-01. Status: findings for planning, not a decision.

## Question

What do Actionable, TheyDo and JourneyTrack do with operational/behavioural data alongside experience
data, and what should that change in the Signals design?

## Short answer

- **Actionable** is a predictive scoring product. It copies a client's raw tabular data into its own
  industry-specific customer model and gives every customer a score (churn, satisfaction, serious-complaint
  risk, repurchase) with one "cause" attached, then hands segments to CRM and service teams. It is the only
  one of the three that works on customer-level operational data.
- **TheyDo** and **JourneyTrack** are journey management products. Their unit is the journey step, not the
  customer or the event. Operational data reaches them as pre-aggregated metric series (a date, some counts,
  a few dimensions) pinned to a step; feedback reaches them as text that AI turns into "insights" pinned to
  a step. Neither documents customer identity, event-level data, or statistics.
- None of the three is documented as running inside the customer's warehouse or writing enriched data back
  to it. All three sit beside it and pull from it.
- For Signals this suggests three small additions (durations between events as first-class measures,
  threshold finding in `drivers`, an entity-level feature table for the customer's own models), one optional
  concept (a named journey as an ordered list of event types), and a clear list of things to leave out
  (journey canvas, opportunity workflow, a built-in prediction engine, CRM activation connectors).

## How to read this document

- "Fact" means the cited page says it. Most cited pages are the vendors' own marketing or help pages, so a
  fact here is "the vendor states this", not "this was independently verified".
- "Marketing only" means the claim appears on a marketing page with no documentation of method behind it.
- "Not found" means I looked and found nothing; it does not mean the capability does not exist.
- Pages were read through a fetch tool that summarises. Quoted phrases should be re-checked against the
  page before being used externally.

---

## 1. Actionable (actionable.live)

### 1.1 Value proposition and buyer

- Headline: "The Predictive Customer Experience AI your data has been waiting for." Sub-line: "Understand why
  your KPIs move. Predict each customer's next behaviour. Act before it's too late."
  ([homepage](https://actionable.live/))
- Buyer is not named on the site. The customer list is large B2C enterprises: Carrefour, SNCF/Ouigo,
  Sephora, Fnac Darty, Boulanger, Engie, Edenred, Audiens, AESIO, Banco de Chile.
  ([homepage](https://actionable.live/))
- The funding press release frames the gap this way: surveys see "the 3 to 5% of customers who answer",
  predictive marketing tools "only read transactions and CRM data", and Actionable works "on 100% of the
  base and on the entire purchase journey, operational data included".
  ([press release, Sept 2026, republished](https://agilebrandguide.com/actionable-raises-10m-to-predict-customer-by-customer-who-will-leave-complain-or-buy-again-and-why/))
- Company: French SAS registered in Nancy, founded April 2024, $10M round announced 9 Sept 2026 led by
  Hi inov, 16 enterprise clients claimed.
  ([privacy policy](https://actionable.live/privacy-policy/),
  [press release](https://agilebrandguide.com/actionable-raises-10m-to-predict-customer-by-customer-who-will-leave-complain-or-buy-again-and-why/))
- Pricing: not found. No pricing page; the site says features vary by subscription tier.
  ([homepage](https://actionable.live/))

### 1.2 Data ingested and mechanism

- Sources named: "POS, CRM, surveys, web, app, logs"; "Native connectors to any enterprise data source"
  (marketing only, no connector list published). ([homepage](https://actionable.live/))
- The actual mechanism is described in a job posting, which is the most concrete source available:
  connectors and pipelines for "dropped files, SFTP, APIs, databases, Airbyte" load **into BigQuery and the
  common data model**, on Google Cloud (Cloud Storage, Cloud Run). The role covers replayable loads without
  duplicates, per-client quality checks with quarantine and a per-batch report, freshness tracking per
  client, masking personal data in free text before storage, and deletion on request.
  ([Data Engineer posting](https://actionable.live/careers/data-engineer/))
- Onboarding is a services-assisted process: a Technical Solution Engineer scopes sources with the client,
  maps raw data to the model and configures the account (reference date, scope, drivers).
  ([Technical Solution Engineer posting](https://actionable.live/careers/technical-solution-engineer/))
- Store or query in place: **stored by Actionable** (inference from the job posting above, which describes
  loading client data into BigQuery; the site adds that each client environment is isolated in dedicated
  infrastructure, [French homepage](https://actionable.live/fr/)). No query-in-place or warehouse-native
  mode found.
- The press release claims onboarding takes "a few days" instead of months; the homepage says "minutes, not
  months". The two claims do not agree, and the job postings describe per-client integration work.
  ([press release](https://agilebrandguide.com/actionable-raises-10m-to-predict-customer-by-customer-who-will-leave-complain-or-buy-again-and-why/),
  [French homepage](https://actionable.live/fr/))

### 1.3 Data model and identity

- A "Common Customer Data Model specific to its industry, covering transactions, operations, CRM and web
  analytics", for retail, financial services, insurance, transport, energy, telecoms and automotive. It
  "carries the operational reality of each business: waiting times, loyalty cards, pricing and
  order-preparation software in retail, load factors and delays in transport, delivery times in
  e-commerce."
  ([press release](https://agilebrandguide.com/actionable-raises-10m-to-predict-customer-by-customer-who-will-leave-complain-or-buy-again-and-why/))
- "282+ pre-built drivers" and drivers generated automatically from raw fields.
  ([homepage](https://actionable.live/))
- The model is **customer-centric**: the output grain is one score per customer ("every customer gets a
  score"). Ouigo is described as scored "passenger by passenger" and, on the French site, on "100% of
  journeys", so the grain may be customer-per-trip there.
  ([press release](https://agilebrandguide.com/actionable-raises-10m-to-predict-customer-by-customer-who-will-leave-complain-or-buy-again-and-why/),
  [French homepage](https://actionable.live/fr/))
- How feedback links to operations: not documented. Inference: survey answers are joined to the same
  customer's operational history and used as the label for a model that then scores non-respondents. This is
  the standard "predictive NPS" design and is consistent with their "3 to 5% answer / 100% of the base"
  framing, but Actionable does not describe the method anywhere I could read.
- Identity resolution: not found.
- Schema documentation: not found. There are no public product docs.

### 1.4 Analysis offered

- **Prediction.** Targets: churn, satisfaction, serious-complaint risk, repeat purchase. Grain: per
  customer. Each prediction comes with "a primary cause". ([homepage](https://actionable.live/),
  [press release](https://agilebrandguide.com/actionable-raises-10m-to-predict-customer-by-customer-who-will-leave-complain-or-buy-again-and-why/))
- **Validation.** Only headline numbers: "80%+ accuracy, 90% coverage on the full base"; Audiens "81%
  accuracy" on 86% of customers; Engie "50% of upcoming serious complaints detected by targeting 2% of the
  base, 172x better than random". No definition of accuracy, no holdout description, no methodology.
  Marketing only. ([homepage](https://actionable.live/), [French homepage](https://actionable.live/fr/))
- **Root cause.** "Causal root cause analysis on every KPI, with inflection point detection." The company
  describes itself as "combining predictive models with causal AI". No method documented; marketing only.
  ([homepage](https://actionable.live/),
  [press release](https://agilebrandguide.com/actionable-raises-10m-to-predict-customer-by-customer-who-will-leave-complain-or-buy-again-and-why/))
- **Thresholds.** The showcase findings are all a duration crossing a threshold: Carrefour, past 6 min 12 s
  waiting at click-and-collect NPS drops; Audiens, beyond 11 days processing, satisfaction falls 27 points
  and churn risk rises 8 points.
  ([press release](https://agilebrandguide.com/actionable-raises-10m-to-predict-customer-by-customer-who-will-leave-complain-or-buy-again-and-why/),
  [French homepage](https://actionable.live/fr/))
- **Alerts.** "Real-time alerts on operational signals" before they turn into complaints. Marketing only.
  ([homepage](https://actionable.live/))
- **Activation.** "Experience-driven segments pushed to CRM, call center, and in-store teams." Examples:
  Carrefour uses individual predictions to decide who receives which CRM campaign; Ouigo sends a goodwill
  gesture to travellers predicted dissatisfied before they complain; Engie customer service steps in on
  predicted serious complaints. The delivery mechanism (API, file, CRM connector) is not found.
  ([homepage](https://actionable.live/),
  [press release](https://agilebrandguide.com/actionable-raises-10m-to-predict-customer-by-customer-who-will-leave-complain-or-buy-again-and-why/))
- Journey analytics (funnels, paths), opportunity sizing: not found, beyond "incremental ROI" case figures.

### 1.5 AI and agent story

- "Actionable Intelligence": an agent that "works as a data analyst on that model" and answers natural
  language questions over the tabular data; "No hallucination. No black box."
  ([press release](https://agilebrandguide.com/actionable-raises-10m-to-predict-customer-by-customer-who-will-leave-complain-or-buy-again-and-why/),
  [French homepage](https://actionable.live/fr/))
- Positioning line worth noting: "Putting an LLM on top of a data warehouse is not enough: without business
  context, an AI reads raw tables very badly." They present the unified, documented customer model as "the
  infrastructure the AI agents ... need".
  ([press release](https://agilebrandguide.com/actionable-raises-10m-to-predict-customer-by-customer-who-will-leave-complain-or-buy-again-and-why/))
- MCP: Actionable's own site does not mention it. One trade press article (secondary) says a client "can
  connect its own agents to the platform, via MCP".
  ([Journal du Net, 9 Sept 2026](https://www.journaldunet.com/adtech/1554517-actionable-plateforme-de-relation-client-predictive-leve-9-5-millions-d-euros/))
  No MCP documentation found.
- Public API docs: not found.

### 1.6 Relation to the warehouse

- **Alongside, as a copy.** Data lands in Actionable's BigQuery on GCP
  ([Data Engineer posting](https://actionable.live/careers/data-engineer/)). The site lists "data
  warehouses" only as a category of third-party integration ([homepage](https://actionable.live/)).
- Snowflake, Databricks: not mentioned anywhere I could read.
- Writing scores back into the client's warehouse: not found.

### 1.7 Does the co-founder's summary hold?

Yes. "Extrapolate from the segment that gave feedback to the customers who did not, then act in advance" is
what the press release and the Ouigo case describe. Two additions: the prediction is not only about
satisfaction (complaint risk and repurchase are sold equally), and the commercial proof points are less the
scores than the duration thresholds found in operational data.

---

## 2. TheyDo (theydo.com)

### 2.1 Value proposition and buyer

- Headline: "Experience context shouldn't live in 50 different systems." TheyDo now calls itself an
  "Experience Context Platform": "the enterprise system that structures and shares customer experience
  context across teams, tools, and AI." ([homepage](https://www.theydo.com/),
  [platform page](https://www.theydo.com/platform/experience-context-platform))
- Buyer: CX management, product experience, service design, UX; with executives and IT/data governance as
  secondary audiences. ([homepage](https://www.theydo.com/),
  [platform page](https://www.theydo.com/platform/experience-context-platform))
- Relation to Qualtrics/Medallia in their words: "A VoC platform captures what customers say"; TheyDo is the
  layer above that structures it by journey. "The source systems stay where they are."
  ([platform page](https://www.theydo.com/platform/experience-context-platform))
- Pricing: Trial, Management, Strategic; no prices published; sold as an annual minimum for about five
  journeys, priced per journey. Data warehouse connection, VoC channel integration and SSO are Strategic
  tier. ([pricing](https://www.theydo.com/pricing))

### 2.2 Data ingested and mechanism

TheyDo's help centre is detailed, so this section is well documented.

- **Quantitative data arrives as metric series, not events.** A metric is defined by a SQL query the
  customer writes against their warehouse. The query must return fixed columns per metric type: NPS needs
  `date, detractors, promoters, respondents`; CSAT `date, positives, negatives, respondents`; CES
  `date, respondents, value`; RATIO `date, numerator, denominator`; OTHER `date, value`. Extra columns become
  filter dimensions, up to five per metric.
  ([Snowflake integration](https://www.theydo.com/help-center/integrations/snowflake/snowflake-integration),
  [Databricks integration](https://www.theydo.com/help-center/integrations/databricks/databricks-integration),
  [What is a metric](https://www.theydo.com/help-center/building-blocks/metrics/what-is-a-metric))
- Metric sources: manual entry, CSV import (limit 100,000 rows), Qualtrics, Medallia, Snowflake, Databricks,
  BigQuery, Power BI (DAX query), Amazon S3 (JSON files in a bucket TheyDo configures), SFTP delivery.
  ([What is a metric](https://www.theydo.com/help-center/building-blocks/metrics/what-is-a-metric),
  [How data is managed](https://www.theydo.com/help-center/data-taxonomy/intro-to-data-and-taxonomy-in-theydo/how-different-data-are-managed-in-theydo),
  [S3 integration](https://www.theydo.com/help-center/integrations/amazon-s3/amazon-s3-integration))
- **Qualitative data arrives as text rows.** Interviews, survey responses, support logs and feedback files
  go into the "Data Hub". From Databricks (beta, Strategic plan) a SQL query returns rows with at least one
  text column; other columns map to tag groups; refresh is daily with a lookback period. Medallia syncs to
  the Data Hub daily.
  ([Pull surveys and feedback from Databricks](https://www.theydo.com/help-center/integrations/databricks/pull-surveys-and-feedback-from-databricks),
  [Medallia data in journeys](https://www.theydo.com/help-center/integrations/medallia/how-to-use-medallia-data-in-journeys))
- **Store or query:** pulled and stored. "TheyDo stores partial Snowflake data for up to 60 days to display
  metrics." Data points from a connected source are read-only in TheyDo so the source stays the source of
  truth. The hosting cloud named on that page was reported inconsistently by my fetches (AWS in one, Azure
  EU in another); check before quoting.
  ([Snowflake integration](https://www.theydo.com/help-center/integrations/snowflake/snowflake-integration),
  [How data is managed](https://www.theydo.com/help-center/data-taxonomy/intro-to-data-and-taxonomy-in-theydo/how-different-data-are-managed-in-theydo))
- Warehouse auth is concrete and worth copying as a pattern: Snowflake key-pair auth with rotation, IP
  allowlist, optional PrivateLink; Databricks service principal over OAuth; BigQuery service account with
  two read roles.
  ([Snowflake integration](https://www.theydo.com/help-center/integrations/snowflake/snowflake-integration),
  [Databricks integration](https://www.theydo.com/help-center/integrations/databricks/databricks-integration))
- Outbound: solutions push to Jira and Azure DevOps as epics/stories/work items, with status syncing back.
  ([What are integrations](https://www.theydo.com/help-center/integrations/getting-started-with-integrations/what-are-integrations-in-theydo))
- Push API, webhooks, streams, browser capture: not found. A public REST/GraphQL API: not found.

### 2.3 Data model and identity

- **Journey/step-centric.** The "Journey Graph" has these nodes: goals, journeys (phases and steps),
  insights, opportunities, solutions, metrics, quotes, personas, data sources, decisions, taxonomy. The
  spine is Goal -> Journey -> Insight -> Opportunity -> Solution -> Metric.
  ([Journey Graph explained](https://www.theydo.com/help-center/get-started/intro-to-theydo/the-journey-graph-explained))
- Their key modelling sentence: "A journey step is a position in the customer experience, effectively a
  coordinate." Data is normally organised by calendar time; the step organises it by where in the experience
  it happened. Qualitative insights and quantitative metrics attach to the same step so they can be reasoned
  about together.
  ([Journey Graph explained](https://www.theydo.com/help-center/get-started/intro-to-theydo/the-journey-graph-explained))
- Hierarchy: journeys nest inside journeys; frameworks give "zoom levels" from a company-wide lifecycle down
  to a single task. A journey has phases, steps (columns) and typed lanes (rows).
  ([Intro to journeys and frameworks](https://www.theydo.com/help-center/manage-experience-context/grounding-all-data-using-the-customer-journey/intro-to-journeys-and-frameworks))
- **How feedback links to a step:** AI mining reads the text, extracts insights and places them on steps; a
  person must accept them before they reach the library (review-gated). Quotes are kept as the evidence
  behind an insight. Metric cards are placed on a step by a person.
  ([How data is managed](https://www.theydo.com/help-center/data-taxonomy/intro-to-data-and-taxonomy-in-theydo/how-different-data-are-managed-in-theydo))
  So the link between "what people said" and "what happened" is **co-location on a step, made by a human or
  an LLM**. It is not a join on a customer or an event.
- **Identity: there is none, by design.** PII (names, emails, phone numbers, IDs and more) is stripped at
  ingestion and replaced with labels like "Person 1"; "original names and PII cannot be recovered from
  within TheyDo". Segments exist only as personas and tag dimensions.
  ([PII stripping](https://www.theydo.com/help-center/ai-in-theydo/prepare-data-for-ai/what-is-pii-stripping-in-journey-ai))
- **Ownership is a first-class field:** each journey has an owner ("the person responsible for the journey
  in your organization"), a group (team or department), a status and a type; metric sources also have an
  owner. Permissions on a journey are split into governance, structure and content.
  ([How to manage a journey](https://www.theydo.com/help-center/manage-experience-context/journeys/how-to-manage-a-journey),
  [What is a metric](https://www.theydo.com/help-center/building-blocks/metrics/what-is-a-metric))

### 2.4 Analysis offered

- Prediction: not found.
- Statistical testing, funnels, paths, cohorts over customers: not found. Not possible on the data they
  hold, since it is aggregates and anonymised text (inference).
- **Metric targets and trends** on a step, with a direction (higher/lower is better). Markers for linked
  solutions appear on the metric chart's time axis, which gives a visual before/after for shipped changes.
  ([What is a metric](https://www.theydo.com/help-center/building-blocks/metrics/what-is-a-metric))
- **AI Insight Score** = impact x reliability. Impact aggregates absolute sentiment of linked evidence;
  reliability rises with the number of unique data points and is highest when evidence spans several source
  types ("one interview and one survey will score higher than ... ten interviews alone"). No scale, formula
  or validation published.
  ([AI Insight Score](https://www.theydo.com/help-center/building-blocks/insights/what-is-the-ai-insight-score))
- **Opportunity prioritisation** on customer value, business value and effort, shown in a two-axis matrix;
  custom criteria possible. No formula; appears to be scored by people (the page does not say).
  ([Opportunity prioritization](https://www.theydo.com/help-center/building-blocks/opportunities/what-is-opportunity-prioritization))
  AI "Opportunity Reveal" drafts opportunities from the insights on one step; metric data is not an input.
  ([Reveal opportunities](https://www.theydo.com/help-center/ai-in-theydo/ai-actions/reveal-opportunities-with-ai))
- **Impact tracking**: link the KPIs the business already reports to the step where a change landed; set a
  goal ("cutting cost-to-serve by 20%"). No attribution method described.
  ([Track CX business impact](https://www.theydo.com/platform/track-cx-business-impact))
- Alerts: the Agent's "journey signal monitoring flags the steps that change" and writes a weekly leadership
  briefing. Alert rules or thresholds: not found.
  ([TheyDo Agent](https://www.theydo.com/platform/theydo-agent))
- Activation of customer segments to other tools: none (there are no customers in the data).

### 2.5 AI and agent story

- **TheyDo Agent** works on the Journey Graph: tags new research, writes insights, drafts journeys from
  transcripts, re-checks opportunities, matches finished epics to the steps they were meant to improve,
  cites the step/insight/research behind each answer. Modes: read-only, edit, auto-approve; changes can
  wait for approval and be undone from the activity log; it acts within the user's permissions.
  ([TheyDo Agent](https://www.theydo.com/platform/theydo-agent))
- **The Agent is an MCP client.** It connects out to 16 connectors in beta, including Amplitude, Mixpanel,
  PostHog, Fullstory and LogRocket for behavioural evidence, plus Jira, Linear, Confluence, Notion, Slack,
  Miro, Dovetail, Condens. Custom MCP connectors can be added.
  ([Agent MCP connectors](https://www.theydo.com/help-center/ai-in-theydo/theydo-agent/which-mcp-connectors-does-the-theydo-agent-connect-to))
- **TheyDo MCP server**: read-only access to "journeys, insights, opportunities, and solutions", in private
  beta, enabled per account by a CSM; the homepage still shows it as "Soon" with a waitlist. Tool list: not
  published.
  ([TheyDo MCP (read-only)](https://www.theydo.com/help-center/ai-in-theydo/theydo-agent/theydo-mcp-read-only),
  [MCP waitlist](https://www.theydo.com/lp/theydo-mcp-waitlist))
- Claim: TheyDo "does not share customer data with OpenAI, Anthropic, or any third-party AI provider".
  ([TheyDo Agent](https://www.theydo.com/platform/theydo-agent))

### 2.6 Relation to the warehouse

- **Alongside; a reader of aggregates.** It pulls SQL-defined metric series and text rows from Snowflake,
  Databricks and BigQuery. (Sources in 2.2.)
- **Export:** CSV exports capped at 50,000 rows; on Strategic plans "a full snapshot of your data on a daily
  schedule" delivered to the customer's storage, set up with a CSM. No direct warehouse write, no open table
  format. ([How to export data](https://www.theydo.com/help-center/data-taxonomy/import-export/how-to-export-data))

### 2.7 Does the co-founder's summary hold?

Yes. TheyDo is about organising people and decisions around journeys: owners, groups, goals, opportunities,
solutions pushed to delivery tools. It is not an analytics engine over operational data. Operational data
is context on a step.

---

## 3. JourneyTrack (journeytrack.io)

JourneyTrack publishes much less than TheyDo. Its knowledge base has about fifteen onboarding guides and no
integration schemas ([knowledge base](https://journeytrack.stonly.com/kb/en)). Most of what follows is from
marketing pages.

### 3.1 Value proposition and buyer

- Headline: "Decision intelligence for customer journeys"; "the governed intelligence layer for customer
  journeys". It helps teams decide "which customer journey moments to fix, in what order, with what expected
  outcomes" and check whether fixes work before scaling.
  ([homepage](https://www.journeytrack.io/),
  [press release, 8 June 2026](https://newsroom.xpr.media/?p=158340))
- Buyer: enterprise CX, UX, product and leadership; the CFO and COO are named as the audience for impact.
  Industries: financial services, healthcare, technology, home improvement, consulting.
  ([homepage](https://www.journeytrack.io/))
- It states it "does not replace systems of record, analytics tools, VoC platforms, or orchestration
  engines". ([press release](https://newsroom.xpr.media/?p=158340))
- Pricing is public: Free Basic (30 days, then $99/month), Journey Mapping US$3K/month, Journey Management
  US$5K/month, Decision Intelligence custom. Data warehouse and analytics integrations, agents and MCP are in
  the top tier only. ([pricing](https://www.journeytrack.io/pricing))

### 3.2 Data ingested and mechanism

- VoC: Qualtrics, Medallia, Forsta, Google Forms, Pendo Surveys (NPS, CSAT, CES, custom metrics; surveys can
  be launched from JourneyTrack via Qualtrics).
- Analytics: Google Analytics 4, Amplitude, Mixpanel, Adobe Customer Journey Analytics; Adobe Analytics and
  Pendo "coming soon".
- Warehouses: Snowflake and BigQuery; Databricks "coming soon" on the integrations page, although the June
  2026 press release lists it.
- Work management: Jira, Azure DevOps, Asana, Monday.com, Planview AgilePlace, ProdPad.
- Many others (Tableau, Power BI, Figma, Miro) are embedded links, not data.
  ([integrations](https://www.journeytrack.io/features/integrations),
  [press release](https://newsroom.xpr.media/?p=158340))
- Mechanism, schema, refresh rate, stored vs queried: not found. The metrics page says only "regular,
  automatic updates". ([metrics](https://www.journeytrack.io/features/metrics-and-data-visualization))

### 3.3 Data model and identity

- **Journey/step-centric**, same family as TheyDo. Journeys sit in a "Journey Atlas" with an "L0-L3
  hierarchy"; journeys have stages; metrics exist at journey level ("success metrics"), step level, and as
  an automatic "health score for every journey".
  ([governance](https://www.journeytrack.io/features/governance),
  [Journey Atlas](https://www.journeytrack.io/features/journey-atlas),
  [metrics](https://www.journeytrack.io/features/metrics-and-data-visualization))
- Feedback is linked to journeys through the "Data & Insights Hub" with "AI grouping/labeling".
  How the link to a step is made: not found.
  ([Data & Insights Hub](https://www.journeytrack.io/features/data-and-insights-hub))
- Owners are assigned per journey; standards cover templates, labels, insight types, personas; role-based
  access. ([governance](https://www.journeytrack.io/features/governance))
- Identity, customer-level data: not found.

### 3.4 Analysis offered

- **Journey Impact**: plots completed actions (from the action plan, synced with Jira) against selected
  metrics over time. Method of attribution: not found; it reads as an annotated time series.
  ([Journey Impact](https://www.journeytrack.io/features/journey-impact))
- **Opportunity scoring** "based on the Jobs-to-be-Done framework". Inputs and formula: not found.
  ([opportunity scoring](https://www.journeytrack.io/features/opportunity-scoring))
- Health score per journey: calculation not found.
  ([metrics](https://www.journeytrack.io/features/metrics-and-data-visualization))
- Prediction: not found. "Expected outcomes" appears in the positioning but no forecasting method is
  described. ([press release](https://newsroom.xpr.media/?p=158340))
- Alerts, thresholds: not found. Activation of customer segments: not found. "Downstream activation" in
  their material means handing work to Jira, Asana or Azure DevOps.
  ([homepage](https://www.journeytrack.io/), [action plans](https://www.journeytrack.io/features/action-plans))

### 3.5 AI and agent story

- Generative features: Journey AI, Persona AI, Insights AI, Recommendations AI, Storytelling AI, Label AI,
  Workshop AI, Import AI. ([AI features](https://www.journeytrack.io/features/ai))
- Agents: "Journi" answers questions across workspaces with citations and role-aware access; "Scout" flags
  gaps and inconsistencies in journey work and surfaces priorities for leaders.
  ([AI features](https://www.journeytrack.io/features/ai),
  [governance](https://www.journeytrack.io/features/governance))
- **JourneyTrack MCP**, announced 9 Oct 2026: exposes journeys and Atlas, personas, insights and evidence,
  recommendations, actions and ownership, journey and business metrics, workspaces, and the Journi and Scout
  agents and their tools, to "approved enterprise AI tools". Tool list, read/write scope, auth and client
  list: not found. Top pricing tier only.
  ([MCP announcement](https://www.journeytrack.io/blog/meet-journeytrack-mcp-bringing-journey-intelligence-into-the-ai-tools-your-teams-already-use),
  [pricing](https://www.journeytrack.io/pricing))
- Their own framing of AI readiness is a useful checklist: structure, evidence connected across systems,
  ownership and governance, traceable insights, protected sensitive data, access across the AI ecosystem,
  recommendations tied to measured outcomes. They add that this "doesn't necessarily require consolidating
  all enterprise data into a single repository".
  ([blog](https://www.journeytrack.io/blog/how-to-make-customer-journey-data-ai-ready-7-requirements-every-enterprise-should-know))

### 3.6 Relation to the warehouse

- **Alongside; inbound only.** "Connect to Snowflake to bring company data into journeys"; "Ingest BigQuery
  data into JourneyTrack". ([integrations](https://www.journeytrack.io/features/integrations))
- Export to a warehouse or lake: not found.

---

## 4. Side by side

| | Actionable | TheyDo | JourneyTrack | Signals (brief) |
|---|---|---|---|---|
| Unit of analysis | Customer | Journey step | Journey step | Object and event |
| Operational data grain | Raw tabular rows | Aggregated metric series per date, max 5 dimensions | Metrics; grain not documented | Events |
| Feedback linked to operations by | Same customer (inferred) | Co-location on a step, by a person or LLM | Co-location on a journey | Shared object or actor (planned) |
| Identity | Customer-level; resolution not documented | None; PII stripped | Not found | To be designed |
| Prediction | Yes, per customer, cause attached | No | No | No |
| Statistics shown | Accuracy figures without method | None | None | Significance in `compare` |
| Ingestion | Batch: files, SFTP, APIs, DBs, Airbyte; services-assisted | Pull by SQL from warehouse, VoC connectors, CSV, S3, SFTP | Connectors; mechanism not documented | Push, webhooks, sync, streams, autocapture; agent-operated |
| Activation | Segments to CRM, call centre, stores | Solutions to Jira / Azure DevOps | Actions to Jira / Asana / ADO | `cohort` to survey |
| MCP | Reported by press only | Server (read-only, private beta) and client (16 connectors) | Server announced Oct 2026 | Core interface |
| Warehouse | Own copy in BigQuery | Reads aggregates; stores 60 days | Reads | Optional export to customer's Iceberg |

Sources for each cell are in sections 1 to 3. The Signals column restates the brief.

---

## 5. Synthesis

### 5.1 What they have that the Signals brief lacks

1. **A predicted experience score for customers who gave no feedback, with a reason** (Actionable). Fact:
   this is their core product (section 1.4). The brief has `coverage` (who is missing) and `drivers` (what is
   associated) but nothing that produces a per-customer estimate.
2. **Durations and thresholds as the headline finding** (Actionable). Fact: every published result is "past
   X minutes/days, satisfaction drops" (section 1.4). The brief's `drivers` is an association ranking; it
   does not say it finds a break point on a numeric measure, or that the time between two events is a
   measure at all.
3. **Journey and stage as a first-class, named, owned thing** (TheyDo, JourneyTrack). Fact: the step is
   their "coordinate" and carries owner, group, status (sections 2.3, 3.3). The brief has `funnel` and
   `paths` computed on the fly, with no stored definition of "the delivery journey".
4. **Ownership and the loop to delivery work** (TheyDo, JourneyTrack). Fact: owners per journey and metric,
   solutions pushed to Jira, shipped changes marked on the metric timeline (sections 2.3, 2.4, 3.4).
5. **Activation beyond surveying** (Actionable). Fact: segments go to CRM, call centre and stores
   (section 1.4). The brief's `cohort` ends at "sample to survey".
6. **Vertical starting points** (Actionable). Fact: industry common models and 282 pre-built drivers
   (section 1.3). The brief has declarative mappings but no templates.
7. **Evidence trail and gated AI writes** (TheyDo). Fact: every agent answer cites its step/insight/quote;
   mined insights need human acceptance; agent has read-only, edit and auto-approve modes with undo
   (sections 2.3, 2.5).
8. **PII handling at ingestion** (TheyDo strips it; Actionable masks free text before storage). Fact
   (sections 2.3, 1.2). The brief does not mention it.

### 5.2 What the Signals brief has that they do not

1. **Event-level, object-centric data.** Fact: TheyDo takes aggregates and anonymised text; JourneyTrack
   documents no grain; Actionable is customer-centric. Inference: none of them can answer "what happened to
   this order" or run a funnel over raw events.
2. **Real-time and self-serve ingestion**: push API, webhooks, streams, browser autocapture. Fact: not found
   at any of the three. Actionable's onboarding is batch and staffed (section 1.2).
3. **Agent-operated setup and verification of ingestion.** Fact: not found at any of the three. Their
   agents analyse and write content; none sets up a data source.
4. **Stated statistics**: `compare` with significance, `drivers` named as association. Fact: none of the
   three publishes a test, an interval or a method. Actionable says "causal" without one.
5. **`coverage` as a named question.** Inference: Actionable implies it ("surveys see 3 to 5%") but sells the
   prediction, not the measurement of the gap. TheyDo and JourneyTrack cannot compute it without identity.
6. **Read-only SQL and an open export to the customer's own lake (Iceberg).** Fact: TheyDo exports CSV or a
   daily snapshot arranged by a CSM (section 2.6); the other two document nothing. None writes to the
   customer's Snowflake or Databricks.
7. **A join between feedback and operations on a real key.** Fact: TheyDo's link is placement on a step by a
   person or an LLM (section 2.3). Inference: this is the weakest part of the journey tools and the strongest
   argument for Signals plus Hub.

### 5.3 Implications for Signals

Each item is my inference unless marked as fact. Facts they rest on are cited in the sections named.

**Add to the data model**

- **Durations between events on the same object as a first-class measure** (for example `order.placed` to
  `order.delivered`, or `ticket.opened` to `ticket.resolved`). Rests on fact: section 1.4, all of
  Actionable's showcased findings are duration thresholds. If the catalog can declare such measures,
  `drivers`, `compare` and `watch` can use them without SQL. This is the highest-value change in this list.
- **An optional stored journey definition**: a name plus an ordered list of event types (stages), nothing
  more. Rests on fact: sections 2.3 and 3.3, the step is how CX buyers and both journey tools address data.
  It lets `funnel`, `coverage` and `compare` report "per stage of the delivery journey" in the buyer's
  vocabulary, and gives a clean mapping target if a customer wants Signals metrics on TheyDo or JourneyTrack
  steps. Keep it as configuration; do not store phases, lanes, personas or a canvas.
- **Change markers**: treat "we shipped a change" as an ordinary signal type so `compare` and `timeline` can
  do before/after. Rests on fact: sections 2.4 and 3.4, both journey tools sell before/after on shipped
  work but only as a chart. Signals can add the significance test they lack. No new entity needed.
- **Provenance on every analysis result** (which signals, which feedback records, which query). Rests on
  fact: section 2.5 and 3.5, both journey vendors make citation the trust argument for their agents.
- **A PII policy at ingestion** (field-level classification or masking in the declarative mappings). Rests on
  fact: sections 1.2 and 2.3.

**Add to the tool list, or extend a tool**

- **Extend `drivers` with threshold finding** for numeric measures: report the break point and the effect
  on each side, with an interval. Rests on fact: section 1.4. Keep the word "association".
- **A feature-table output** (working name `features`): one row per customer or object with operational
  measures plus the feedback score where one exists and null where it does not. Rests on fact: section 1,
  this table is exactly what a predictive-CX model needs, and Actionable builds it by hand per client.
  Written to the lake export, it lets the customer's own Databricks or Snowflake ML train the model. This is
  how Signals answers "can you predict like Actionable" without becoming a modelling vendor, and it fits the
  positioning of supplying enriched data into the customer's lakehouse.
- **Let `cohort` hand off to more than a survey**: a generic output (webhook, file, lake table) so a
  customer's CRM or reverse-ETL tool can pick the cohort up. Rests on fact: section 1.4.
- **Mapping templates per industry** for the declarative mappings (retail order and delivery, transport
  trip, support ticket). Rests on fact: section 1.3. Cheap, and it shortens the agent's setup work.
- **`watch` should name an owner or a destination** per monitor. Rests on fact: sections 2.3 and 3.3,
  ownership is what makes an alert actionable in these buyers' organisations.

**Keep out, explicitly**

- **A built-in prediction or scoring engine, and any "causal" claim.** Actionable's whole company is this,
  with vertical models and staffed onboarding (fact, sections 1.2, 1.3); its accuracy and causality claims
  are undocumented (fact, section 1.4). Supplying the feature table is the defensible position. Revisit only
  if customers without a data team ask for scores.
- **Journey canvas, maps, personas, phases and lanes.** That is TheyDo's and JourneyTrack's product (fact,
  sections 2.3, 3.3).
- **Opportunities, solutions, prioritisation matrices, Jira or Azure DevOps push.** Same reason (fact,
  sections 2.2, 2.4, 3.4).
- **CRM, call-centre or marketing connectors.** A generic cohort output is enough.
- **AI mining of feedback text into insights.** That belongs to Hub or to the journey tools, not to an event
  store.

**Positioning notes**

- The three vendors confirm the co-founder's reading (sections 1.7, 2.7). They also show that TheyDo and
  JourneyTrack are possible **destinations** for Signals data rather than competitors: both ingest
  SQL-defined metric series from Snowflake, Databricks or BigQuery (fact, sections 2.2, 3.2). If Signals
  exports to the customer's lake, a step-level metric for either tool is one query away. A documented recipe
  for TheyDo's fixed column shapes (`date, detractors, promoters, respondents` and so on) would be cheap.
- "Supplier of enriched data into the lakehouse" is a real difference from all three (fact: none documents
  writing to the customer's warehouse; sections 1.6, 2.6, 3.6).
- Actionable's line that "putting an LLM on top of a data warehouse is not enough" without business context
  (fact, section 1.5) is the same argument Signals makes for a catalog. Their answer is a hand-built vertical
  model; the Signals answer is an agent-maintained catalog. Worth saying so directly.

---

## 6. Open questions and access limits

- **Actionable publishes no product documentation.** Model type, definition of "accuracy", how the "cause"
  is derived, identity resolution, activation mechanism and MCP are all unverified. A demo or a customer
  reference is the only way to learn more.
- Three pages returned HTTP 403 and were not read: the Ouigo case study
  (`lareclame.fr/ouigo-actionable-satisfaction-325884`), an interview with Actionable's co-CEO on
  sovereignty (`lareclame.fr/actionable-nicolas-rieul-french-martech-343921`), and the FrenchWeb funding
  article. The press release was read from a republication, not from Actionable.
- TheyDo's marketing integrations page did not render its list; the help centre was used instead. Sync
  frequency for warehouse metrics and the plan needed for Databricks metrics are not stated. The hosting
  cloud on the Snowflake page needs a direct check.
- TheyDo's MCP tool list and JourneyTrack's MCP tool list, scope and auth are not public.
- JourneyTrack's integration mechanics, data grain, health-score and opportunity-score formulas are not
  public. Its FAQ page rendered without content.
- Pages were read through a summarising fetch tool; short quotes are as the tool returned them.
- No analyst reports were read. Both journey vendors cite a Leader position in the Forrester Wave for
  Customer Journey Management Platforms, Q4 2025 ([TheyDo](https://www.theydo.com/forrester-wave),
  [JourneyTrack](https://www.journeytrack.io/forrester-wave-2025)); I did not open the report.
