# Product Discovery Skill -- Setup Guide

Get the `/project:discover` pipeline running in your Claude Code workspace.

## Prerequisites

- Claude Code CLI with Opus model access
- A workspace cloned from this repo

## Step 1: Configure MCP Servers

Copy `.mcp.json.example` to `.mcp.json` and fill in your credentials.

### Required MCP Servers

| Server | Agent(s) | How to Configure | Skip Flag |
|--------|----------|------------------|-----------|
| **Pendo** | 1, 2 (analytics + feedback) | Enterprise Claude.ai connector -- add in your Claude.ai org settings | `--skip-pendo` |
| **Jira** | 4 (support tickets) | Local stdio MCP via `mcp-jira-stdio` npm package. Set `JIRA_BASE_URL`, `JIRA_EMAIL`, `JIRA_API_TOKEN` in `.mcp.json` | `--skip-jira` |
| **Granola** | 3 (customer voice) | HTTP MCP at `https://mcp.granola.ai/mcp`. Requires a Granola account with MCP access enabled | `--skip-granola` |
| **Databricks** | 7, 8 (Zendesk + Gong) | Enterprise Claude.ai connector -- add in your Claude.ai org settings. Requires Zendesk and Gong data replicated into Databricks | `--skip-zendesk`, `--skip-gong` |
| **WebSearch** | 5 (market research) | Built-in Claude tool. Works out of the box | `--skip-market` |

### Installing the Jira MCP

```bash
npm install -g mcp-jira-stdio
```

Then update `.mcp.json` with the path to the installed module and your Jira API token. Generate a token at https://id.atlassian.com/manage-profile/security/api-tokens.

## Step 2: Edit the Configuration Block

Open `.claude/skills/workflows/product-discovery/SKILL.md` and edit the YAML configuration block near the top. At minimum, set:

1. **`pendo_subscription_id`** -- Your Pendo subscription ID. Find it by running `list_all_applications` in the Pendo MCP.
2. **`jira_site`** and **`jira_project_key`** -- Your Atlassian site URL and project key (e.g. `VNT`).
3. **`jira_custom_fields`** -- Map your custom Jira field names, or set to `""` to skip those JQL queries.
4. **`zendesk_schema`** / **`gong_schema`** -- Your Databricks catalog/schema/table names matching your Fivetran (or other ETL) pipeline.
5. **`industry_search_terms`** -- Replace the HOA/property management terms with your industry vertical.

## Step 3: Populate Local Data (Optional)

These folders enhance Agent 5 (competitors) and Agent 6 (product knowledge):

- `Competitors/` -- Drop competitive analysis files here
- `datasets/research/sources/competitive-analysis/` -- Additional competitive intel
- `datasets/research/sources/product-strategy/` -- Internal strategy docs
- `datasets/product/projects/` -- Per-initiative deep research

The `ask-vantaca` context-assembly skill (Agent 6) relies on local help articles in `Context/Zendesk/`. Your colleagues already have these.

## Step 4: Run It

```
/project:discover --topic "Your Feature Area" --days 90
```

### Skip flags for missing data sources

If you don't have all MCP servers configured, skip the agents that need them:

```
/project:discover --topic "Payments" --skip-pendo --skip-granola --skip-zendesk --skip-gong
```

This runs only Jira (Agent 4), Market Research (Agent 5), and Product Knowledge (Agent 6).

## File Inventory

| File | Purpose |
|------|---------|
| `.claude/skills/workflows/product-discovery/SKILL.md` | Agent definitions + config block |
| `.claude/commands/discover.md` | Orchestrator command |
| `datasets/product/templates/discovery/*.md` | 9 output templates |
| `.claude/skills/quality-gates/citation-compliance/SKILL.md` | Source integrity gate |
| `.claude/skills/quality-gates/content-style/SKILL.md` | Readability gate |
| `.claude/skills/context-assembly/granola-search/SKILL.md` | Meeting search helper |
| `.claude/skills/context-assembly/ask-vantaca/SKILL.md` | Product knowledge helper |
| `.claude/skills/context-assembly/reference-code/SKILL.md` | Codebase reference helper |
| `.mcp.json.example` | MCP server template |
| `SETUP.md` (this file) | Onboarding guide |

## Output

Each run produces a folder at `datasets/product/discovery/{YYYY}/{slug}/` containing up to 12 artifacts: scope, 8 research reports, discovery brief, meeting prep card, and opportunity map.
