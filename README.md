# Product Discovery Skill

A Claude Code skill that fans out 8 parallel research agents across Pendo, Jira, Granola, Zendesk (Databricks), Gong (Databricks), and web search to produce meeting-ready discovery documents.

## Prerequisites

**This skill builds on top of the [PM-OS](https://github.com/jayhjenkins/ProductOSv0.2) base repo.** Clone PM-OS first, then drop these files into the same workspace. The discovery skill uses PM-OS conventions (sub-agent orchestration, disk-based state transfer, Opus model requirement) and expects the PM-OS folder structure to exist.

## What's Included

| Path | Purpose |
|------|---------|
| `.claude/skills/workflows/product-discovery/SKILL.md` | 8 agent definitions + configuration block |
| `.claude/skills/workflows/product-discovery/SETUP.md` | Step-by-step onboarding guide |
| `.claude/commands/discover.md` | Orchestrator command (`/project:discover`) |
| `.mcp.json.example` | MCP server config template (no credentials) |
| `datasets/product/templates/discovery/*.md` | 9 output templates agents write against |

## Quick Start

1. Clone PM-OS and set up your workspace
2. Copy these files into your PM-OS workspace (preserving paths)
3. Copy `.mcp.json.example` to `.mcp.json` and fill in your credentials
4. Edit the Configuration block in `SKILL.md` with your org's Pendo, Jira, and Databricks values
5. Run: `/project:discover --topic "Your Feature Area" --days 90`

See `SETUP.md` for detailed configuration instructions.

## Pipeline Overview

```
Phase 0: Scope Resolution (orchestrator resolves Pendo entity IDs)
    |
Phase 1: 8 Parallel Research Agents
    |-- Agent 1: Pendo Analytics (usage, adoption, frustration)
    |-- Agent 2: Pendo Feedback (Listen topics, insights, quotes)
    |-- Agent 3: Customer Voice (Granola meeting transcripts)
    |-- Agent 4: Support & Tickets (Jira bugs, feature requests)
    |-- Agent 5: Market & Competitors (web search, local intel)
    |-- Agent 6: Product Knowledge (help articles, internal docs)
    |-- Agent 7: Zendesk Tickets (Databricks SQL -- volume, CSAT, orgs)
    |-- Agent 8: Gong Calls (Databricks SQL -- transcripts, key points)
    |
Phase 2: Synthesis Agent
    |-- discovery-brief.md (2-3 page executive summary)
    |-- meeting-prep-card.md (1-page client call reference)
    |-- opportunity-map.md (gap analysis + ranked opportunities)
```

## Skip Flags

Missing a data source? Skip agents that need it:

```
--skip-pendo      Skip Agents 1 & 2
--skip-granola    Skip Agent 3
--skip-jira       Skip Agent 4
--skip-market     Skip Agent 5
--skip-zendesk    Skip Agent 7
--skip-gong       Skip Agent 8
```

## Output

Each run creates a folder at `datasets/product/discovery/{YYYY}/{slug}/` containing up to 12 artifacts.

## Configuration

All org-specific values (Pendo subscription ID, Jira project key, Databricks schemas, industry search terms) are in a YAML config block at the top of `SKILL.md`. Edit once, then every run uses your values.
