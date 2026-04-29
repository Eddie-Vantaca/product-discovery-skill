---
name: product-discovery
description: Fan-out research across Pendo, Granola, Gong, Jira, Zendesk, web/competitors, and internal docs to produce meeting-ready discovery documents. Powers /project:discover.
---

# Product Discovery Research

## Purpose

Fan out parallel research agents across all available data sources for a given product topic, then synthesize into meeting-ready documents. Produces both external client discovery call prep and internal product strategy research.

## When to Use

Activate when:
- User invokes `/project:discover`
- PM needs research before a client discovery call
- PM wants to understand a feature area before planning
- Pre-work for `/project:prep` or `/project:ship-it`

## Output Folder

```
datasets/product/discovery/{YYYY}/{slug}/
```

## Configuration

Before running this skill, set the values below for your organization. These are referenced throughout the agent instructions.

```yaml
# --- EDIT THESE FOR YOUR ORG ---

# Pendo
pendo_subscription_id: "YOUR_PENDO_SUBSCRIPTION_ID"  # e.g. "4818486697721856"

# Jira
jira_site: "your-org.atlassian.net"                   # e.g. "vantaca.atlassian.net"
jira_project_key: "YOUR_PROJECT_KEY"                  # e.g. "VNT"
jira_custom_fields:                                    # custom field names used in JQL
  regression_area: "Regression Area"                   # set to "" if not applicable
  support_category: "App Support Category"             # set to "" if not applicable

# Databricks (Zendesk warehouse) -- Agent 7
zendesk_schema:
  catalog: "is_prod"
  schema: "zendesk_clean"
  ticket_table: "ticket"
  comment_table: "ticket_comment"
  org_table: "organization"
  tag_table: "ticket_tag"
  csat_table: "satisfaction_rating"
  # Custom fields on the ticket table (set to "" to omit from queries)
  custom_product_field: "custom_product_field"
  custom_sme_team: "custom_sme_team"
  custom_confirmed_bug: "custom_confirmed_bug"
  custom_jira_card: "custom_jira_card_"
  custom_escalated_client: "custom_escalated_client"
  custom_sentiment: "custom_sentiment"
  custom_intent: "custom_intent"
  custom_company_id: "custom_management_company_company_id_"
  # Org custom fields
  org_csm: "custom_csm"
  org_tier: "custom_segmentation_tier"
  org_flag: "custom_hoai_customer"

# Databricks (Gong warehouse) -- Agent 8
gong_schema:
  catalog: "is_prod"
  schema: "gongio"
  soft_delete_column: "_fivetran_deleted"              # set to "" if not using Fivetran

# Market & Competitors -- Agent 5
industry_search_terms:
  - "{topic} HOA software"
  - "{topic} property management software"
  - "{topic} community association management"
  - "{topic} HOA technology trends 2026"
  - "best {topic} features property management"
# ^^^ Replace with your industry vertical terms

# Local codebase paths (for Agent 6 product knowledge) -- optional
codebase_paths: []
  # - "C:\\path\\to\\your\\repo"
```

Use `list_all_applications` to resolve the Pendo subscription ID and app IDs at runtime.

---

## Agent 1: Pendo Analytics

### Purpose
Pull quantitative product usage data: adoption, engagement, frustration signals, NPS, and session replay highlights.

### MCP Tools to Use

Execute these queries using the entity IDs and date range from `scope.md`:

1. **Feature/Page Activity** -- `activityQuery`
   - `entityType: "feature"`, group by `featureId`, sort by `-uniqueVisitorCount`, limit 20
   - `entityType: "page"`, group by `pageId`, sort by `-uniqueVisitorCount`, limit 20
   - Use the resolved featureIds/pageIds from scope.md as `itemIds` if available
   - If a `productAreaId` is resolved, use it instead of individual itemIds

2. **Product Area Member Activity** -- `productAreaMemberActivity`
   - Use resolved `productAreaId` from scope.md
   - `entityType: "feature"`, sort by `+numEvents` (ascending to surface zero-usage items)
   - `entityType: "page"`, sort by `+numEvents`

3. **NPS Score** -- `npsScore`
   - Query the date range from scope.md
   - Include response distribution (promoters, passives, detractors)

4. **Frustration Signals** -- `sessionReplayList`
   - Filter by resolved pageIds/featureIds
   - Use `frustrationTypes` with `rageClick`, `deadClick`, `uTurn` (fact: "occurred")
   - Limit to 10 sessions

5. **Guide Performance** -- `guideMetrics`
   - Query each resolved guideId from scope.md
   - Report completion rate, dismissal rate, unique viewers

6. **Product Engagement Score** -- `productEngagementScore`
   - Query for the app overall
   - Report PES, adoption, stickiness, growth components

7. **Entity Discovery** -- `searchEntities`
   - Search for related pages, features, guides by semantic similarity to the topic
   - Use to find entities not captured in scope.md

### Output Template
Write to `{output}/pendo-analytics.md` using template `datasets/product/templates/discovery/pendo-analytics.md`

### Quality Criteria
- [ ] All metrics are real numbers from Pendo, not placeholders
- [ ] Feature adoption table has at least 5 rows with visitor counts
- [ ] Frustration signals section references specific session replay URLs
- [ ] NPS section includes actual score and response count (or notes "no NPS data")
- [ ] Zero-usage features explicitly called out if found

---

## Agent 2: Pendo Feedback

### Purpose
Pull customer feedback from Pendo Listen: AI-clustered topics, extracted insights with quotes, raw feedback items, and alert flags.

### MCP Tools to Use

Execute these queries using search terms and product area IDs from `scope.md`:

1. **Feedback Topic Clusters** -- `generate_feedback_topics`
   - Use `similaritySearchTerms` with the topic and variant search terms from scope.md
   - If product area IDs are resolved, pass them as `productAreaIds`
   - No date filter initially to get maximum coverage; add date filter if results are overwhelming

2. **Extracted Insights** -- `get_feedback_insights`
   - Same filters as topic generation
   - Filter by each `feedbackType` separately to get distribution:
     - Product Enhancement Request
     - Product Issues
     - Pain Point
     - Positive Product Feedback
   - Filter by `alerts` to surface high-priority items:
     - Churn Risk
     - High Frustration
     - Blocker to Sale

3. **Raw Feedback Items** -- `get_feedback_items`
   - Same filters as above
   - Returns up to 30 items with account/visitor info, titles, descriptions
   - Filter by `accountTypes` to segment: Customer, Prospect, Churned

4. **Entity Context** -- `searchEntities`
   - Look up any Feature or Guide names referenced in feedback for context

### Output Template
Write to `{output}/pendo-feedback.md` using template `datasets/product/templates/discovery/pendo-feedback.md`

### Quality Criteria
- [ ] Topic clusters include counts (not just names)
- [ ] Insights include supporting customer quotes (verbatim)
- [ ] Alert flags (Churn Risk, High Frustration, Blocker to Sale) prominently highlighted
- [ ] Account type breakdown present (Customer vs Prospect vs Churned)
- [ ] Raw feedback items include account names where available

---

## Agent 3: Customer Voice (Granola)

### Purpose
Find meeting intelligence related to the topic: customer quotes, pain points, feature requests, decisions, and open questions.

### MCP Tools to Use

1. **Semantic Meeting Search** -- `query_granola_meetings`
   - Search using the topic string and variant search terms
   - Request meetings from the lookback period

2. **Meeting Details** -- `get_meetings`
   - Get full details for top 10 most relevant meetings from the search

3. **Full Transcripts** -- `get_meeting_transcript`
   - Pull transcripts for the top 5 most relevant meetings
   - Extract: direct customer quotes, pain points expressed, feature requests made, decisions reached, open questions raised

4. **Broader Search** -- `list_meetings`
   - If initial search returns few results, broaden with `list_meetings` for the time range and scan titles

### Extraction Rules
- **Customer quotes**: Must be verbatim with speaker attribution and meeting date
- **Pain points**: Concrete problems, not abstract complaints
- **Feature requests**: Specific asks, not vague desires
- **Decisions**: Clear resolutions with who decided
- **Open questions**: Unresolved items that need follow-up

### Output Template
Write to `{output}/customer-voice.md` using template `datasets/product/templates/discovery/customer-voice.md`

### Quality Criteria
- [ ] At least 3 meetings referenced (or explicitly note "fewer than 3 found")
- [ ] Quotes are verbatim with speaker and date attribution
- [ ] Pain points ranked by frequency (how many meetings mentioned each)
- [ ] Meeting citation links preserved from Granola

---

## Agent 4: Support & Tickets (Jira)

### Purpose
Analyze Jira ticket patterns: bugs, feature requests, customer-reported issues, and their volume trends.

### MCP Tools to Use

Use the Jira site from the Configuration block (`jira_site`).

1. **Bug Search** -- `searchJiraIssuesUsingJql`
   - JQL: `project = {jira_project_key} AND issuetype = Bug AND text ~ "{topic}" AND created >= -{days}d ORDER BY created DESC`
   - If `regression_area` is configured, also try: `project = {jira_project_key} AND issuetype = Bug AND "{regression_area}" ~ "{topic}" AND created >= -{days}d`
   - Get up to 50 results

2. **Feature Request Search** -- `searchJiraIssuesUsingJql`
   - JQL: `project = {jira_project_key} AND issuetype in (Task, Story) AND text ~ "{topic}" AND created >= -{days}d ORDER BY created DESC`
   - Get up to 30 results

3. **Customer-Reported Issues** -- `searchJiraIssuesUsingJql`
   - If `support_category` is configured: JQL: `project = {jira_project_key} AND "{support_category}" is not EMPTY AND text ~ "{topic}" AND created >= -{days}d`
   - Otherwise skip this query
   - Get up to 30 results

4. **Top Impactful Tickets** -- `getJiraIssue`
   - Pull full details on the top 10 most impactful tickets (highest priority, most comments, most Zendesk links)

5. **Broad Search** -- `search` (Rovo)
   - Search across Jira + Confluence for broader context on the topic

### Output Template
Write to `{output}/support-intelligence.md` using template `datasets/product/templates/discovery/support-intelligence.md`

### Quality Criteria
- [ ] All ticket IDs are real VNT- numbers
- [ ] Bug patterns grouped by component or regression area
- [ ] Feature requests themed (not just listed)
- [ ] Ticket volume includes actual counts
- [ ] Top impactful tickets include customer context where available

---

## Agent 5: Market & Competitors

### Purpose
Gather competitive intelligence and market context for the feature area.

### Tools to Use

1. **Web Search** -- `WebSearch`
   - Use the `industry_search_terms` from the Configuration block, substituting `{topic}` with the actual topic

2. **Web Content** -- `WebFetch`
   - Fetch top 3-5 most relevant results from web search
   - Extract competitor feature descriptions, pricing, positioning

3. **Local Competitive Intel** -- Read files
   - Read from `Competitors/` folder for existing competitive analysis
   - Read from `datasets/research/sources/competitive-analysis/` if it exists
   - Read from `datasets/research/sources/market-positioning/` if it exists

### Output Template
Write to `{output}/market-landscape.md` using template `datasets/product/templates/discovery/market-landscape.md`

### Quality Criteria
- [ ] At least 3 competitors analyzed (or note limited competitive data)
- [ ] Feature comparison is specific to the topic area, not generic
- [ ] Sources cited for all claims
- [ ] Differentiation opportunities are actionable, not platitudes

---

## Agent 6: Product Knowledge

### Purpose
Document the current state of the feature area from help articles, internal docs, and product strategy materials.

### Tools to Use

1. **Help Article Search** -- Grep/Read
   - Search Zendesk help article sync (if available locally) for the topic
   - Use the `product-docs` skill pattern: search for feature documentation, setup guides, known limitations

2. **Internal Strategy Docs** -- Read
   - Read from `datasets/research/sources/product-strategy/` if relevant files exist
   - Read from `datasets/product/projects/` for existing project research on the topic
   - Read from `.vantaca/` for completed specs related to the topic

3. **Jira/Confluence Knowledge** -- `search` (Rovo)
   - Search Confluence for internal documentation on the topic
   - Look for architecture docs, design docs, runbooks

### Output Template
Write to `{output}/product-knowledge.md` (no dedicated template -- use a structured format):

```markdown
# Product Knowledge: {topic}

## Current Feature State
{What exists today, how it works, key workflows}

## Documented Capabilities
{From help articles -- what users can do}

## Known Gaps & Limitations
{What the feature doesn't do, known issues, workarounds}

## Related Help Articles
| Article | URL | Relevance |
|---------|-----|-----------|
| {title} | {url} | {brief note} |

## Internal Documentation
| Document | Location | Summary |
|----------|----------|---------|
| {title} | {path/url} | {brief note} |

## Strategic Context
{Any strategic notes from product strategy docs}
```

### Quality Criteria
- [ ] Current feature state accurately described
- [ ] At least 2 help articles referenced (or note "none found")
- [ ] Known limitations are specific, not generic
- [ ] Sources cited for all claims

---

## Agent 7: Zendesk Tickets (Databricks)

### Purpose
Surface Zendesk support tickets related to the topic: ticket volume, customer impact, CSAT, conversation content, and trending patterns. Complements Agent 4 (Jira) by providing the customer-facing support perspective before tickets get escalated to engineering.

### Databricks Configuration

All queries use the `zendesk_schema` values from the Configuration block. Substitute `{catalog}`, `{schema}`, table names, and custom field names from that config. Queries below show the default Vantaca values as examples.

All queries run via the `VantacaDatabricks` MCP tool (`execute_sql_read_only`).

### SQL Queries to Execute

Use search terms and lookback days from `scope.md`. Replace `{topic}` with the topic and variant terms, `{days}` with lookback period.

1. **Topic Ticket Search** (keyword match on subject + description)
   ```sql
   SELECT t.id, t.subject, t.description, t.status, t.priority, t.created_at,
          t.custom_product_field, t.custom_sme_team, t.custom_confirmed_bug,
          t.custom_jira_card_, t.custom_escalated_client, t.custom_sentiment,
          o.name AS organization_name, o.custom_csm, o.custom_segmentation_tier
   FROM is_prod.zendesk_clean.ticket t
   LEFT JOIN is_prod.zendesk_clean.organization o ON t.organization_id = o.id
   WHERE (LOWER(t.subject) LIKE LOWER('%{topic}%') OR LOWER(t.description) LIKE LOWER('%{topic}%'))
     AND t.created_at >= DATEADD(DAY, -{days}, CURRENT_DATE())
   ORDER BY t.created_at DESC
   LIMIT 100
   ```
   Run with each variant search term from scope.md. Deduplicate by ticket ID.

2. **Volume & Status Breakdown**
   ```sql
   SELECT t.status, t.priority, COUNT(*) as ticket_count,
          COUNT(DISTINCT t.organization_id) as unique_orgs
   FROM is_prod.zendesk_clean.ticket t
   WHERE (LOWER(t.subject) LIKE LOWER('%{topic}%') OR LOWER(t.description) LIKE LOWER('%{topic}%'))
     AND t.created_at >= DATEADD(DAY, -{days}, CURRENT_DATE())
   GROUP BY t.status, t.priority
   ORDER BY ticket_count DESC
   ```

3. **Top Affected Organizations** (which clients are reporting most)
   ```sql
   SELECT o.name, o.custom_segmentation_tier, o.custom_csm,
          COUNT(*) as ticket_count,
          MIN(t.created_at) as first_ticket, MAX(t.created_at) as last_ticket
   FROM is_prod.zendesk_clean.ticket t
   JOIN is_prod.zendesk_clean.organization o ON t.organization_id = o.id
   WHERE (LOWER(t.subject) LIKE LOWER('%{topic}%') OR LOWER(t.description) LIKE LOWER('%{topic}%'))
     AND t.created_at >= DATEADD(DAY, -{days}, CURRENT_DATE())
   GROUP BY o.name, o.custom_segmentation_tier, o.custom_csm
   ORDER BY ticket_count DESC
   LIMIT 20
   ```

4. **CSAT on Related Tickets**
   ```sql
   SELECT sr.score, COUNT(*) as count
   FROM is_prod.zendesk_clean.satisfaction_rating sr
   JOIN is_prod.zendesk_clean.ticket t ON sr.ticket_id = t.id
   WHERE (LOWER(t.subject) LIKE LOWER('%{topic}%') OR LOWER(t.description) LIKE LOWER('%{topic}%'))
     AND t.created_at >= DATEADD(DAY, -{days}, CURRENT_DATE())
   GROUP BY sr.score
   ```

5. **Recent Conversations on Top Tickets** (pull first comment body for top 15 tickets)
   ```sql
   SELECT tc.ticket_id, tc.plain_body, tc.created, tc.public
   FROM is_prod.zendesk_clean.ticket_comment tc
   WHERE tc.ticket_id IN ({top_ticket_ids})
     AND tc.public = true
   ORDER BY tc.ticket_id, tc.created ASC
   ```

6. **Weekly Volume Trend**
   ```sql
   SELECT DATE_TRUNC('week', t.created_at) as week, COUNT(*) as ticket_count
   FROM is_prod.zendesk_clean.ticket t
   WHERE (LOWER(t.subject) LIKE LOWER('%{topic}%') OR LOWER(t.description) LIKE LOWER('%{topic}%'))
     AND t.created_at >= DATEADD(DAY, -{days}, CURRENT_DATE())
   GROUP BY DATE_TRUNC('week', t.created_at)
   ORDER BY week
   ```

### Output Template
Write to `{output}/zendesk-tickets.md` using template `datasets/product/templates/discovery/zendesk-tickets.md`

### Quality Criteria
- [ ] All ticket IDs are real Zendesk numbers
- [ ] Organization names included (not just IDs)
- [ ] Volume trend shows week-over-week direction
- [ ] Customer quotes from ticket comments are verbatim
- [ ] Escalated clients flagged prominently
- [ ] CSAT section present (even if "no CSAT data found")

---

## Agent 8: Gong Calls (Databricks)

### Purpose
Search Gong call recordings for CSM/sales conversations where the topic was discussed. Extracts key points, transcript snippets with speaker attribution, topics, and tracker matches. Complements Agent 3 (Granola) by covering calls that Eddie didn't personally attend.

### Databricks Configuration

All queries use the `gong_schema` values from the Configuration block. Substitute `{catalog}`, `{schema}`, and `{soft_delete_column}` from that config. Queries below show the default Vantaca values as examples.

All queries run via the `VantacaDatabricks` MCP tool (`execute_sql_read_only`).

**Key tables** (prefixed with `{catalog}.{schema}.`):
- `call` -- Call metadata (id, title, started, duration, purpose, brief, direction, scope)
- `transcript` -- Full transcript lines (call_id, speaker_id, sentence, topic, index)
- `call_key_point` -- AI-extracted key points per call (call_id, text)
- `call_topic` -- Topics discussed (call_id, name, duration)
- `call_participant` -- Call attendees (call_id, name, email_address, affiliation, title, speaker_id)
- `call_tracker` -- Keyword tracker matches (call_id, name, phrase, speaker_id, count, type)
- `call_highlight_item` -- Highlighted moments
- `call_outline` -- Call outline/agenda items
- `call_interaction` -- Interaction stats

### SQL Queries to Execute

Use search terms and lookback days from `scope.md`. Replace `{topic}` with the topic and variant terms, `{days}` with lookback period.

1. **Find Calls by Title/Brief** (broad discovery)
   ```sql
   SELECT c.id, c.title, c.started, c.duration, c.purpose, c.brief, c.scope, c.url
   FROM is_prod.gongio.call c
   WHERE (LOWER(c.title) LIKE LOWER('%{topic}%') OR LOWER(c.brief) LIKE LOWER('%{topic}%'))
     AND c.started >= DATEADD(DAY, -{days}, CURRENT_DATE())
     AND c._fivetran_deleted = false
   ORDER BY c.started DESC
   LIMIT 50
   ```

2. **Find Calls by Transcript Content** (deep search)
   ```sql
   SELECT DISTINCT t.call_id
   FROM is_prod.gongio.transcript t
   JOIN is_prod.gongio.call c ON t.call_id = c.id
   WHERE LOWER(t.sentence) LIKE LOWER('%{topic}%')
     AND c.started >= DATEADD(DAY, -{days}, CURRENT_DATE())
     AND c._fivetran_deleted = false
   LIMIT 50
   ```
   Then join back to `call` for metadata.

3. **Key Points from Matching Calls**
   ```sql
   SELECT kp.call_id, kp.text, c.title, c.started
   FROM is_prod.gongio.call_key_point kp
   JOIN is_prod.gongio.call c ON kp.call_id = c.id
   WHERE kp.call_id IN ({matching_call_ids})
   ORDER BY c.started DESC, kp.index ASC
   ```

4. **Transcript Snippets with Speaker Attribution** (pull surrounding context)
   ```sql
   SELECT t.call_id, t.sentence, t.speaker_id, t.topic, t.index,
          p.name AS speaker_name, p.affiliation, p.title AS speaker_title
   FROM is_prod.gongio.transcript t
   JOIN is_prod.gongio.call_participant p ON t.call_id = p.call_id AND t.speaker_id = p.speaker_id
   WHERE t.call_id IN ({matching_call_ids})
     AND LOWER(t.sentence) LIKE LOWER('%{topic}%')
   ORDER BY t.call_id, t.index
   ```
   For each matching sentence, also pull 2 sentences before and after (by index) for context.

5. **Topics Discussed on Matching Calls**
   ```sql
   SELECT ct.call_id, ct.name, ct.duration, c.title, c.started
   FROM is_prod.gongio.call_topic ct
   JOIN is_prod.gongio.call c ON ct.call_id = c.id
   WHERE ct.call_id IN ({matching_call_ids})
   ORDER BY ct.duration DESC
   ```

6. **Tracker Matches** (Gong keyword-based alerts)
   ```sql
   SELECT tr.call_id, tr.name AS tracker_name, tr.phrase, tr.count, tr.type,
          p.name AS speaker_name, p.affiliation
   FROM is_prod.gongio.call_tracker tr
   JOIN is_prod.gongio.call c ON tr.call_id = c.id
   LEFT JOIN is_prod.gongio.call_participant p ON tr.call_id = p.call_id AND tr.speaker_id = p.speaker_id
   WHERE tr.call_id IN ({matching_call_ids})
   ORDER BY tr.count DESC
   ```

7. **Participant Details for Matching Calls**
   ```sql
   SELECT p.call_id, p.name, p.email_address, p.affiliation, p.title
   FROM is_prod.gongio.call_participant p
   WHERE p.call_id IN ({matching_call_ids})
   ORDER BY p.call_id, p.affiliation
   ```

### Output Template
Write to `{output}/gong-calls.md` using template `datasets/product/templates/discovery/gong-calls.md`

### Quality Criteria
- [ ] All call IDs are real Gong call IDs
- [ ] Transcript quotes are verbatim with speaker attribution
- [ ] External (customer) vs internal participants distinguished
- [ ] Key points section uses actual Gong-extracted key points, not paraphrases
- [ ] Call count and date range reported accurately
- [ ] Topic distribution table present even if sparse

---

## Synthesis Agent (Phase 2)

### Purpose
Read all Phase 1 research reports and produce 3 meeting-ready synthesis documents.

### Inputs
Read all available files from the output folder:
- `scope.md` (always)
- `pendo-analytics.md` (if exists)
- `pendo-feedback.md` (if exists)
- `customer-voice.md` (if exists)
- `support-intelligence.md` (if exists)
- `zendesk-tickets.md` (if exists)
- `gong-calls.md` (if exists)
- `market-landscape.md` (if exists)
- `product-knowledge.md` (if exists)

### Document 1: Discovery Brief (`discovery-brief.md`)

A 2-3 page executive summary for internal product strategy. Uses template `datasets/product/templates/discovery/discovery-brief.md`.

**Writing rules**:
- Lead with the strongest finding, not a summary of process
- Every claim must cite which research report it came from
- Quantify where possible (X visitors, Y bugs, Z% NPS)
- End with clear recommended actions, not vague "consider" statements
- Grade-8 readability, no jargon

### Document 2: Meeting Prep Card (`meeting-prep-card.md`)

A 1-page quick reference card for client calls. Uses template `datasets/product/templates/discovery/meeting-prep-card.md`.

**Writing rules**:
- Must fit on ONE printed page
- Talking points are conversation starters, not monologue scripts
- Include specific numbers the PM can cite in conversation
- Pain points include actual customer quotes
- Open questions are things to ASK the client, not internal unknowns

### Document 3: Opportunity Map (`opportunity-map.md`)

A structured gap analysis. No template -- use this format:

```markdown
# Opportunity Map: {topic}

## Summary
{2-3 sentence overview of the opportunity landscape}

## Gap Analysis

### What Customers Want (Demand Signals)
| Need | Evidence | Source | Frequency |
|------|----------|--------|-----------|
| {need} | {specific evidence} | {Pendo/Granola/Jira} | {how often mentioned} |

### What Exists Today (Current State)
| Capability | Status | Gaps |
|------------|--------|------|
| {capability} | {Full/Partial/Missing} | {specific gaps} |

### What Competitors Offer (Market Context)
| Competitor | Relevant Features | Our Position |
|------------|-------------------|--------------|
| {name} | {features} | {ahead/behind/parity} |

## Opportunity Ranking

| # | Opportunity | Impact | Evidence Strength | Effort Estimate |
|---|------------|--------|-------------------|-----------------|
| 1 | {opportunity} | {High/Med/Low} | {Strong/Moderate/Weak} | {S/M/L/XL} |

## Recommended Investigations
{What should be researched further before committing to build}

## Data Gaps
{What we couldn't find or what needs better data}
```

### Quality Criteria
- [ ] Discovery brief cites specific data from each source (not generic)
- [ ] Meeting prep card fits on one page
- [ ] Opportunity map has at least 3 ranked opportunities
- [ ] All three documents are internally consistent
- [ ] No placeholder text in any document
