# Zendesk Ticket Intelligence: {TOPIC}

> Research date: {date} | Lookback: {days} days | Source: Databricks (is_prod.zendesk_clean)

---

## Ticket Volume Summary

| Metric | Value |
|--------|-------|
| Total matching tickets | {count} |
| Unique organizations affected | {count} |
| Open / Pending | {count} |
| Solved / Closed | {count} |
| Escalated clients | {count} |
| Confirmed bugs | {count} |
| Linked to Jira | {count} |

---

## Volume Trend (Weekly)

| Week | Ticket Count | vs Prior Week |
|------|-------------|---------------|
| {week} | {count} | {up/down/flat} |

**Trend assessment**: {1-2 sentences -- is this growing, declining, or stable?}

---

## Top Affected Organizations

| # | Organization | Tier | CSM | Ticket Count | Escalated? | Date Range |
|---|-------------|------|-----|-------------|------------|------------|
| 1 | {org_name} | {tier} | {csm} | {count} | {yes/no} | {first} - {last} |

---

## Ticket Breakdown by Status & Priority

| Status | High | Normal | Low | Unset | Total |
|--------|------|--------|-----|-------|-------|
| New | {n} | {n} | {n} | {n} | {n} |
| Open | {n} | {n} | {n} | {n} | {n} |
| Pending | {n} | {n} | {n} | {n} | {n} |
| Solved | {n} | {n} | {n} | {n} | {n} |

---

## Product Area & SME Routing

| Product Field / SME Team | Ticket Count | % of Total |
|--------------------------|-------------|------------|
| {area} | {count} | {%} |

---

## Customer Satisfaction (CSAT)

| Score | Count | % |
|-------|-------|---|
| Good | {count} | {%} |
| Bad | {count} | {%} |
| Not rated | {count} | {%} |

**CSAT assessment**: {1-2 sentences}

---

## Sentiment Analysis

| Sentiment | Count | % |
|-----------|-------|---|
| Positive | {count} | {%} |
| Negative | {count} | {%} |
| Neutral | {count} | {%} |

---

## Top Impactful Tickets

### Ticket #{id}: {subject}
- **Organization**: {org_name} ({tier})
- **Status**: {status} | **Priority**: {priority}
- **Created**: {date}
- **Escalated**: {yes/no}
- **Confirmed Bug**: {yes/no}
- **Jira Link**: {jira_card or "none"}
- **Customer said**: "{verbatim quote from first public comment}"
- **Key details**: {2-3 sentences summarizing the issue}

{Repeat for top 15 tickets}

---

## Common Themes

| # | Theme | Ticket Count | Representative Tickets | Organizations |
|---|-------|-------------|----------------------|---------------|
| 1 | {theme} | {count} | #{id}, #{id} | {org list} |

---

## Jira Cross-Reference

Tickets with linked Jira cards (potential duplicates or already-escalated issues):

| Zendesk # | Subject | Jira Card | Jira Bug Status |
|-----------|---------|-----------|-----------------|
| {id} | {subject} | {jira_card} | {status} |

---

## Summary for Synthesis

**Total volume signal**: {High/Medium/Low} -- {count} tickets across {org_count} organizations in {days} days
**Top affected client**: {org_name} with {count} tickets ({tier} tier)
**Dominant issue pattern**: {The theme with the most tickets}
**Escalation risk**: {Any escalated clients or high-priority open tickets that need attention}
**CSAT impact**: {What CSAT tells us about customer perception of this area}
