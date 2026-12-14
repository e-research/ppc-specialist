# Reporting and experiment templates

[Language selection](../../README.md) · [English index](../README.md) · [Русская версия](../../ru/templates/02-reporting-and-experiments.md) · [Abbreviations](../glossary/00-abbreviations.md)

<details>
<summary>Chapter contents</summary>

- [Template A — weekly performance note](#section-1)
- [Template B — dashboard specification](#section-2)
- [Template C — experiment brief](#section-3)
- [Template D — BI or Engineering request](#section-4)
- [Template E — tracking or traffic-quality incident](#section-5)

</details>

<details>
<summary>Abbreviations used in this chapter</summary>

| Abbreviation | English expansion |
| --- | --- |
| BI | Business intelligence |
| CPA | Cost per action / cost per acquisition |
| CPA-FTD | Cost per acquisition of a first-time depositor |
| CTR | Click-through rate |
| FTD | First-time depositor / first-time deposit |
| FX | Foreign exchange |
| ID | Identifier |
| IP | Internet protocol |
| QA | Quality assurance |
| ROAS | Return on ad spend |
| TBD | To be determined |

</details>

Write what changed, what the evidence supports, and who should do what next. Keep platform observations separate from business-qualified outcomes and causal claims.

These are proposed formats. Obtain the employer’s approved metric definitions, access rules, and reporting requirements before operational use.

<a id="section-1"></a>

## Template A — weekly performance note

```markdown
# Weekly acquisition note: <period>

Market / product / platform:
Owner:
Currency / time zone:
Data refreshed at:
Attribution basis:
Cohort age / maturity:
Metric-definition version:

## Observed performance

| Metric | Current | Comparable prior period/cohort | Difference | Definition / caveat |
| --- | ---: | ---: | ---: | --- |
| Media spend | | | | |
| Eligible unique FTDs | | | | |
| CPA-FTD | | | | |
| Approved revenue or contribution value | | | | |
| ROAS with named value basis | | | | |
| Retention under named rule | | | | |
| Projected spend versus approved budget | | | | |

## Explanation

Supported observation:
Evidence by market/device/intent/cohort:
Relevant changes or releases:
Alternative explanation still being checked:
Measurement or maturation limitation affecting the decision:

## Action

Proposed action and scope:
Expected benefit:
Commercial and player-protection guardrails:
Owner:
Approval needed:
Review date:
Rollback/stop trigger:

## Decision needed

Exact decision requested:
Decision owner and deadline:
```

Compare equivalent date lengths and weekdays where relevant. For retention or value, use cohorts at comparable ages. State both absolute and relative differences clearly. Do not report a causal “impact” when you only have an attribution comparison.

<a id="section-2"></a>

## Template B — dashboard specification

| Field | Fill in |
| --- | --- |
| Business question | TBD |
| Decision owner and frequency | TBD |
| Spend source and billing scope | TBD |
| Acquisition source and eligibility rules | TBD |
| Revenue/contribution definition | TBD |
| Row grain | TBD |
| Dimensions | Product, jurisdiction, channel, campaign ID, device, intent, cohort as approved |
| Time basis | Interaction date, conversion date, acquisition cohort, or another explicit choice |
| Attribution model/window | TBD |
| Currency and FX convention | TBD |
| Unique-count rules | TBD |
| Known data delay / maturity | TBD |
| Refresh time and failure alert owner | TBD |
| Access permissions | TBD |
| Reconciliation check | Source totals, duplicate keys, unmapped IDs, missing fields |

Include data freshness and definitions visibly. Do not join spend at campaign-day grain to multiple player rows and then sum the repeated spend.

<a id="section-3"></a>

## Template C — experiment brief

```markdown
# Experiment: <name>

Owner:
Approval status: Draft

Question:
Hypothesis and mechanism:
One main variable changed:
Control:
Treatment:
Eligible population and exclusions:
Jurisdiction / product / platform:
Randomization unit and allocation:
Contamination/overlap controls:
Primary metric and source:
Business-quality secondary metric:
Player-protection / compliance guardrails:
Measurement QA completed:
Baseline rate and source:
Minimum worthwhile effect:
Sample-size/power method and reviewer:
Planned duration and conversion-maturation period:
Decision rule before launch:
Stop conditions for harm, policy, technical failure, or overspend:
Owner authorized to stop:
Analysis plan and uncertainty method:
Outcome / confidence interval:
Implementation or rollback decision:
```

If valid randomization or sample planning is not available, call the work an exploratory comparison. Do not promise causal incrementality from a before/after chart. Repeated early peeking and stopping on a favorable day can invalidate an ordinary fixed-horizon test.

A CTR improvement is a diagnostic outcome unless CTR is the actual approved objective. Check qualified acquisition, contribution, and safety before implementing a “winner.”

<a id="section-4"></a>

## Template D — BI or Engineering request

```markdown
# Data request: <decision it supports>

Requester / owner:
Decision and deadline:
Product / market / platforms:
Date range and time zone:
Required row grain:
Population and eligibility rules:
Required fields, IDs, and definitions:
Attribution model / window:
Revenue or contribution horizon:
Currency and FX convention:
Deduplication / distinct-count rule:
Required exclusions and reversals:
Source systems and reconciliation totals:
Observed versus modeled fields:
Access and permitted storage:
Delivery location, internal only:
Acceptance checks:
```

Ask for the minimum necessary data. Aggregated tables often answer a campaign question without exposing player identities.

<a id="section-5"></a>

## Template E — tracking or traffic-quality incident

```markdown
# Incident: <short factual title>

Detected at / time zone:
Reporter:
Affected product, market, platform, and app/web version:
Business impact known so far:
Safety/privacy/compliance concern:
Current containment and authorization:

Expected behavior:
Observed behavior:
First affected time:
Relevant release/change history:
Affected campaign/event IDs, internal only:
Aggregate evidence:
Sanitized reproduction steps:
Platform invalid-traffic/billing checks if relevant:
What is confirmed:
What is only a hypothesis:
Data needed from Engineering/BI/Security:
Owner / severity under internal process:
Next update time:
Fix and QA owner:
Recovery validation:
```

Keep raw IP logs, real click identifiers, payment data, identity records, and player-level details in approved restricted systems. Link to those systems internally rather than copying the data into Markdown files intended for GitHub.
