# /project:discover

## Product Discovery Research Tool — Sub-Agent Orchestration

You are the **orchestrator** for a 3-phase product discovery pipeline. Your job is to fan out parallel research agents across all available data sources, then synthesize the results into meeting-ready documents. Artifacts on disk are the state transfer mechanism.

**Do NOT run research inline.** Dispatch sub-agents for each data source. Read their outputs from disk to verify completeness before synthesis.

**Model requirement**: All sub-agents MUST be dispatched using `model: "opus"`. Do not use Haiku for any sub-agent in this pipeline.

## Arguments

- `--topic "Invoice Hub"` — The feature area, product area, or topic to research (REQUIRED)
- `--days 90` — Lookback period in days (default: 90)
- `--skip-market` — Skip the Market & Competitors agent (Phase 1, Agent 5)
- `--skip-pendo` — Skip both Pendo agents (Agents 1 and 2)
- `--skip-granola` — Skip the Customer Voice agent (Agent 3)
- `--skip-jira` — Skip the Support & Tickets agent (Agent 4)
- `--skip-zendesk` — Skip the Zendesk Tickets agent (Agent 7)
- `--skip-gong` — Skip the Gong Calls agent (Agent 8)

---

## Phase 0: Intake & Scope (Orchestrator — Direct)

**Run this directly in the orchestrator.** This resolves entity IDs and establishes the research scope.

### Step 0a: Create Output Folder

```
datasets/product/discovery/{YYYY}/{slug}/
```

Derive the slug from `--topic` (lowercase, hyphens, no special chars). Create the folder if it doesn't exist. **Announce the folder path.**

### Step 0b: Resolve Pendo Entities

Use Pendo MCP tools to find matching entities for the topic. You need the subscription ID and app ID first:

1. Call `list_all_applications` to get the Vantaca subscription ID and app IDs
2. Call `searchEntities` with `itemType: ["Page", "Feature", "Guide", "productArea"]` and the topic as the search query
3. Record all matching entity IDs (pageIds, featureIds, guideIds, productAreaIds)

### Step 0c: Write scope.md

Write `{output}/scope.md` with:

```markdown
# Discovery Scope

## Topic
{topic string}

## Date Range
{start date} to {end date} ({N} days lookback)

## Pendo Subscription
- Subscription ID: {subId}
- App ID(s): {appIds}

## Resolved Entity IDs

### Product Areas
- {productAreaId}: {name}

### Pages
- {pageId}: {name}

### Features
- {featureId}: {name}

### Guides
- {guideId}: {name}

## Search Terms
- Primary: "{topic}"
- Variants: ["{variant1}", "{variant2}", ...]

## Skipped Agents
- {list any --skip flags}
```

**Gate 0**: Verify scope.md exists and has at least one resolved entity OR search term. If Pendo returns zero matches, warn the PM but continue with keyword-based research only.

---

## Phase 1: Parallel Research (Up to 8 Sub-Agents, All Simultaneous)

**Dispatch ALL non-skipped agents simultaneously using parallel agent dispatch.** Each agent reads `scope.md` for entity IDs and search terms.

Read the full skill definition before dispatching: `.claude/skills/workflows/product-discovery/SKILL.md`

### Dispatch: Pendo Analytics Agent (Agent 1) — unless `--skip-pendo`

> You are the Pendo Analytics research agent. Your job is to pull quantitative product usage data for the discovery topic.
>
> **Skill to follow**: Read the "Agent 1: Pendo Analytics" section of `.claude/skills/workflows/product-discovery/SKILL.md`
>
> **Read from disk**: `{output}/scope.md` (for entity IDs, subId, appId, date range)
>
> **Template**: `datasets/product/templates/discovery/pendo-analytics.md`
>
> **Write to disk**: `{output}/pendo-analytics.md`
>
> **PM interaction**: NO — run autonomously. Use real data from Pendo MCP tools, not placeholders.
>
> **When done**: Report key metrics found (visitor counts, event volumes, NPS score if available, frustration signal counts).

### Dispatch: Pendo Feedback Agent (Agent 2) — unless `--skip-pendo`

> You are the Pendo Feedback research agent. Your job is to pull customer feedback data from Pendo Listen for the discovery topic.
>
> **Skill to follow**: Read the "Agent 2: Pendo Feedback" section of `.claude/skills/workflows/product-discovery/SKILL.md`
>
> **Read from disk**: `{output}/scope.md` (for search terms, product area IDs, date range)
>
> **Template**: `datasets/product/templates/discovery/pendo-feedback.md`
>
> **Write to disk**: `{output}/pendo-feedback.md`
>
> **PM interaction**: NO — run autonomously. Use real data from Pendo MCP tools, not placeholders.
>
> **When done**: Report feedback topic count, insight count, alert flags found (churn risk, high frustration, blocker to sale).

### Dispatch: Customer Voice Agent (Agent 3) — unless `--skip-granola`

> You are the Customer Voice research agent. Your job is to find meeting intelligence related to the discovery topic.
>
> **Skill to follow**: Read the "Agent 3: Customer Voice" section of `.claude/skills/workflows/product-discovery/SKILL.md`
>
> **Read from disk**: `{output}/scope.md` (for search terms, date range)
>
> **Template**: `datasets/product/templates/discovery/customer-voice.md`
>
> **Write to disk**: `{output}/customer-voice.md`
>
> **PM interaction**: NO — run autonomously.
>
> **When done**: Report number of relevant meetings found, number of unique customers mentioned, and top 3 pain points.

### Dispatch: Support & Tickets Agent (Agent 4) — unless `--skip-jira`

> You are the Support & Tickets research agent. Your job is to analyze Jira ticket data related to the discovery topic.
>
> **Skill to follow**: Read the "Agent 4: Support & Tickets" section of `.claude/skills/workflows/product-discovery/SKILL.md`
>
> **Read from disk**: `{output}/scope.md` (for search terms, date range)
>
> **Template**: `datasets/product/templates/discovery/support-intelligence.md`
>
> **Write to disk**: `{output}/support-intelligence.md`
>
> **PM interaction**: NO — run autonomously.
>
> **When done**: Report total bug count, feature request count, top 3 impactful tickets by ID.

### Dispatch: Market & Competitors Agent (Agent 5) — unless `--skip-market`

> You are the Market & Competitors research agent. Your job is to gather competitive and market intelligence for the discovery topic.
>
> **Skill to follow**: Read the "Agent 5: Market & Competitors" section of `.claude/skills/workflows/product-discovery/SKILL.md`
>
> **Read from disk**: `{output}/scope.md` (for search terms)
>
> **Template**: `datasets/product/templates/discovery/market-landscape.md`
>
> **Write to disk**: `{output}/market-landscape.md`
>
> **PM interaction**: NO — run autonomously.
>
> **When done**: Report number of competitors analyzed and top 3 differentiation opportunities.

### Dispatch: Product Knowledge Agent (Agent 6)

> You are the Product Knowledge research agent. Your job is to document the current state of the feature area from help articles and internal docs.
>
> **Skill to follow**: Read the "Agent 6: Product Knowledge" section of `.claude/skills/workflows/product-discovery/SKILL.md`
>
> **Read from disk**: `{output}/scope.md` (for search terms)
>
> **Write to disk**: `{output}/product-knowledge.md`
>
> **PM interaction**: NO — run autonomously.
>
> **When done**: Report number of help articles found, key capabilities documented, and known limitations identified.

### Dispatch: Zendesk Tickets Agent (Agent 7) — unless `--skip-zendesk`

> You are the Zendesk Tickets research agent. Your job is to surface Zendesk support tickets related to the discovery topic using Databricks SQL queries against the `is_prod.zendesk_clean` schema.
>
> **Skill to follow**: Read the "Agent 7: Zendesk Tickets" section of `.claude/skills/workflows/product-discovery/SKILL.md`
>
> **Read from disk**: `{output}/scope.md` (for search terms, date range)
>
> **Template**: `datasets/product/templates/discovery/zendesk-tickets.md`
>
> **Write to disk**: `{output}/zendesk-tickets.md`
>
> **PM interaction**: NO — run autonomously. Use real data from Databricks SQL queries, not placeholders.
>
> **When done**: Report total ticket count, unique organizations affected, top affected client, and CSAT summary.

### Dispatch: Gong Calls Agent (Agent 8) — unless `--skip-gong`

> You are the Gong Calls research agent. Your job is to find CSM and sales call recordings where the discovery topic was discussed, using Databricks SQL queries against the `is_prod.gongio` schema.
>
> **Skill to follow**: Read the "Agent 8: Gong Calls" section of `.claude/skills/workflows/product-discovery/SKILL.md`
>
> **Read from disk**: `{output}/scope.md` (for search terms, date range)
>
> **Template**: `datasets/product/templates/discovery/gong-calls.md`
>
> **Write to disk**: `{output}/gong-calls.md`
>
> **PM interaction**: NO — run autonomously. Use real data from Databricks SQL queries, not placeholders.
>
> **When done**: Report total calls found, unique external companies, and top 3 customer pain points or quotes.

### Gate 1: Phase 1 Completeness Check

After ALL agents complete:
1. Verify each non-skipped agent produced its output file
2. Spot-check that reports contain real data (not just template placeholders)
3. If any agent failed, note it but continue to synthesis — partial data is better than no synthesis
4. Report to PM: "{N} of {M} research agents completed successfully"

---

## Phase 2: Synthesis (1 Sub-Agent, Sequential)

**Wait for ALL Phase 1 agents to complete before dispatching.**

### Dispatch: Synthesis Agent

> You are the Discovery Synthesis agent. Your job is to read all research reports and produce meeting-ready synthesis documents.
>
> **Skill to follow**: Read the "Synthesis Agent" section of `.claude/skills/workflows/product-discovery/SKILL.md`
>
> **Read from disk** (all available Phase 1 reports):
> - `{output}/scope.md`
> - `{output}/pendo-analytics.md` (if exists)
> - `{output}/pendo-feedback.md` (if exists)
> - `{output}/customer-voice.md` (if exists)
> - `{output}/support-intelligence.md` (if exists)
> - `{output}/zendesk-tickets.md` (if exists)
> - `{output}/gong-calls.md` (if exists)
> - `{output}/market-landscape.md` (if exists)
> - `{output}/product-knowledge.md` (if exists)
>
> **Templates**:
> - `datasets/product/templates/discovery/discovery-brief.md`
> - `datasets/product/templates/discovery/meeting-prep-card.md`
>
> **Write to disk**:
> - `{output}/discovery-brief.md`
> - `{output}/meeting-prep-card.md`
> - `{output}/opportunity-map.md`
>
> **PM interaction**: NO — synthesize autonomously.
>
> **When done**: Report the top 3 findings and the number of opportunities identified.

---

## COMPLETE — Present Results to PM

Present the complete discovery package:

1. **Discovery folder**: `datasets/product/discovery/{YYYY}/{slug}/`
2. **List every artifact** with one-line summaries and data quality notes
3. **Highlight the top 3 findings** across all sources
4. **Call out any data gaps** (agents that returned thin results)
5. **Recommend next steps**:
   - "Use `meeting-prep-card.md` for your next client call"
   - "Use `discovery-brief.md` as input to `/project:prep` or `/project:ship-it`"
   - "Review `opportunity-map.md` for prioritization decisions"

## Output Folder Structure

```
datasets/product/discovery/{YYYY}/{slug}/
├── scope.md                    (Phase 0)
├── pendo-analytics.md          (Phase 1 — Agent 1)
├── pendo-feedback.md           (Phase 1 — Agent 2)
├── customer-voice.md           (Phase 1 — Agent 3)
├── support-intelligence.md     (Phase 1 — Agent 4)
├── market-landscape.md         (Phase 1 — Agent 5)
├── product-knowledge.md        (Phase 1 — Agent 6)
├── zendesk-tickets.md          (Phase 1 — Agent 7)
├── gong-calls.md               (Phase 1 — Agent 8)
├── discovery-brief.md          (Phase 2 — Synthesis)
├── meeting-prep-card.md        (Phase 2 — Synthesis)
└── opportunity-map.md          (Phase 2 — Synthesis)
```

## When to Use

- Before client discovery calls — get the meeting prep card
- Before internal product strategy sessions — get the discovery brief
- Before running `/project:prep` or `/project:ship-it` — get grounded in data first
- When exploring a new product area or feature concept
- When preparing competitive positioning materials

## Integration Points

- **Feeds into `/project:prep`**: Discovery brief can serve as the Context Brief input
- **Feeds into `/project:ship-it`**: Discovery artifacts seed the full pipeline
- **Standalone value**: Meeting prep card is immediately useful without any other pipeline

## This Command is Cheap to Run

Different topics, different lookback periods, re-run as often as needed. The research agents pull live data each time.
