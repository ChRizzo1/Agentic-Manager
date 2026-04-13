# ADR-001: Agentic Engineering Metrics & Weekly Summary Framework

**Status:** Proposed  
**Date:** 2026-04-13  
**Deciders:** Engineering Leadership, Platform/Infra team  

---

## Context

People managers need a consistent, automated way to track Engineering team health — capacity, velocity, and cycle time — and translate those signals into narrative summaries that clearly connect team activity to company outcomes. Today this is manual: managers pull data from GitHub/GitLab and Jira/Linear separately, synthesize it themselves, and write updates with inconsistent framing.

The goal is an agentic framework that:
- Ingests raw engineering signals from GitHub/GitLab and Jira/Linear
- Computes standardized metrics (capacity, velocity, cycle time, throughput)
- Uses an LLM to generate weekly narrative summaries tied to business outcomes
- Delivers reports via email on a schedule, with minimal ongoing ops burden

**Constraints:**
- Low ops burden — prefer managed/serverless infrastructure, minimal self-hosted components
- Data sources: GitHub/GitLab + Jira/Linear
- Delivery: Email report (scheduled weekly)

---

## Decision

Adopt a **serverless orchestrated agent pipeline** using managed integrations, a lightweight data store, and a scheduled LLM summarization layer. The system pulls from GitHub/GitLab and Jira/Linear APIs, computes metrics, and uses Claude (Anthropic API) to generate narrative summaries delivered via a managed email service.

---

## Options Considered

### Option A: Serverless Orchestrated Agent Pipeline (Recommended)

A scheduled job (e.g., GitHub Actions or AWS EventBridge) triggers a lightweight orchestrator that:
1. Fetches PRs, commits, and cycle time data from GitHub/GitLab API
2. Fetches sprint velocity, throughput, and ticket data from Jira/Linear API
3. Computes derived metrics (P50/P95 cycle time, velocity trend, capacity utilization)
4. Sends structured metrics payload to Claude API with a business-outcome prompt template
5. Delivers the generated summary via SendGrid or AWS SES

| Dimension | Assessment |
|-----------|------------|
| Complexity | Low–Medium |
| Cost | Low (pay-per-use: API calls + email sends) |
| Scalability | High (serverless scales automatically) |
| Team familiarity | Medium (standard REST APIs + serverless) |
| Ops burden | Low (no servers to maintain) |
| Time to MVP | 2–4 weeks |

**Pros:**
- No persistent servers to manage; fully event-driven
- Each component is swappable independently (e.g., swap email provider)
- LLM layer handles the hard part: synthesizing metrics into outcome-oriented narrative
- GitHub Actions is free for many orgs and already familiar to engineering teams

**Cons:**
- Cold start latency on infrequent schedules (mitigated by weekly cadence)
- GitHub Actions has a 6-hour job limit (not a concern for weekly batch)
- Prompt quality determines narrative quality — requires iteration on prompt templates

---

### Option B: Self-Hosted Data Pipeline + Dashboard

Build a traditional ETL pipeline (e.g., Airflow or dbt) writing to a data warehouse (Snowflake, BigQuery), with a BI layer (Metabase, Looker) for dashboards and a separate report-generation step.

| Dimension | Assessment |
|-----------|------------|
| Complexity | High |
| Cost | Medium–High (warehouse + BI tool licensing) |
| Scalability | High |
| Team familiarity | Medium |
| Ops burden | High (Airflow, warehouse, BI tool all need maintenance) |
| Time to MVP | 8–16 weeks |

**Pros:**
- Full historical data retention and ad-hoc querying capability
- Richer visualizations and drill-down for managers

**Cons:**
- Violates the low-ops-burden constraint significantly
- Overkill for weekly email delivery use case
- Weeks of setup before first useful output

---

### Option C: No-Code Integration Platform (Zapier / Make / n8n)

Use a no-code automation platform to wire GitHub/Jira to an LLM and email delivery.

| Dimension | Assessment |
|-----------|------------|
| Complexity | Low |
| Cost | Low–Medium (platform subscription) |
| Scalability | Medium |
| Team familiarity | Low (non-engineering tools) |
| Ops burden | Very Low |
| Time to MVP | 1–2 weeks |

**Pros:**
- Fastest to ship, zero code required
- Built-in connectors for GitHub, Jira, and email

**Cons:**
- Limited ability to compute custom metrics (cycle time buckets, capacity %)
- Hard to version-control and audit automation logic
- Vendor lock-in to platform pricing and rate limits
- Insufficient for complex multi-step agentic reasoning

---

## Trade-off Analysis

Option C gets you to MVP fastest but sacrifices the metric computation and agentic reasoning quality that makes summaries actually useful. Option B is the most powerful but over-engineers a weekly reporting problem and would take months to stand up.

**Option A is the right balance:** it's serverless (low ops), code-driven (auditable, version-controlled), and keeps the LLM layer as the core differentiator. The weekly cadence means cold-start costs are irrelevant, and GitHub Actions or EventBridge is infrastructure most engineering orgs already trust.

---

## Architecture Detail (Option A)

```
┌─────────────────────────────────────────────────────────────┐
│                    Weekly Trigger (Cron)                     │
│              GitHub Actions / AWS EventBridge               │
└───────────────────────┬─────────────────────────────────────┘
                        │
                        ▼
┌─────────────────────────────────────────────────────────────┐
│                   Orchestrator (Lambda / GH Action)          │
│                                                             │
│  1. Fetch GitHub/GitLab API  →  PR merge times, commits     │
│  2. Fetch Jira/Linear API    →  Sprint velocity, throughput  │
│  3. Compute metrics          →  Cycle time, capacity util    │
│  4. Load outcome context     →  OKRs / goals from config    │
└───────────────────────┬─────────────────────────────────────┘
                        │  Structured metrics payload
                        ▼
┌─────────────────────────────────────────────────────────────┐
│                   LLM Summarization Layer                    │
│                   Claude API (claude-sonnet)                 │
│                                                             │
│  Prompt includes:                                           │
│  - Raw metrics + week-over-week deltas                      │
│  - Team OKRs / company outcomes (from config)               │
│  - Tone and structure template for manager audience         │
└───────────────────────┬─────────────────────────────────────┘
                        │  HTML/Markdown summary
                        ▼
┌─────────────────────────────────────────────────────────────┐
│                   Email Delivery                             │
│                SendGrid / AWS SES                           │
│         Sent to: manager distribution list                  │
└─────────────────────────────────────────────────────────────┘
```

**Key metrics computed per team:**

| Metric | Source | Definition |
|--------|--------|------------|
| Velocity | Jira/Linear | Story points completed per sprint |
| Cycle time | GitHub | Median time from PR open → merge |
| Throughput | GitHub + Jira | PRs merged + tickets closed per week |
| Capacity utilization | HRIS / manual config | Active engineers / total headcount |
| Outcome linkage | Config | % of work tagged to company OKRs |

**Prompt template strategy:**
The LLM prompt should include a static section defining company outcomes (e.g., OKRs loaded from a YAML config file), so summaries always connect metrics to business goals rather than reporting raw numbers in isolation.

---

## Consequences

**What becomes easier:**
- Managers get consistent, outcome-framed weekly updates with no manual effort
- Metric definitions are codified and auditable in version control
- The LLM layer can be tuned (via prompt) without changing infrastructure
- New data sources (PagerDuty, DORA metrics) can be added incrementally

**What becomes harder:**
- Maintaining API tokens and OAuth credentials for GitHub + Jira (use a secrets manager)
- Ensuring OKR/outcome context in the config file stays current each quarter
- Debugging narrative quality requires prompt iteration, not just code debugging

**What we'll need to revisit:**
- If usage grows to dozens of teams, consider batching API calls and caching raw data in S3/GCS to avoid rate limits
- If managers want historical trending (>4 weeks), add a lightweight store (DynamoDB or Postgres on RDS)
- Evaluate DORA metrics (deployment frequency, change failure rate) as a future signal

---

## Action Items

1. [ ] Stand up GitHub Actions workflow with weekly cron trigger
2. [ ] Implement GitHub/GitLab API client — fetch PRs, compute P50 cycle time
3. [ ] Implement Jira/Linear API client — fetch sprint velocity and throughput
4. [ ] Define metric computation layer (normalize across sources)
5. [ ] Draft and iterate on LLM prompt template with sample data
6. [ ] Wire to Claude API (claude-sonnet-4-6) with structured metrics payload
7. [ ] Set up SendGrid or SES for HTML email delivery
8. [ ] Create YAML config schema for team OKRs / outcome mappings
9. [ ] Store API credentials in GitHub Secrets or AWS Secrets Manager
10. [ ] Pilot with one manager/team for 2 weeks before full rollout
