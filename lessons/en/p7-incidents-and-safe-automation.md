# P7 — Investigate incidents and propose safe automation

<!-- lesson-navigation -->
[Course index](README.md) · [Category library](../../en/README.md) · [Русская версия](../ru/p7-incidents-and-safe-automation.md)

[Previous: P6](p6-reporting-and-experiments.md) · [Next: PX](px-supervised-capstone.md)

<details>
<summary>Lesson contents</summary>

- [What you will be able to do](#lesson-1)
- [Key terms](#lesson-2)
- [Lesson](#lesson-3)
- [Worked example](#lesson-4)
- [Practice](#lesson-5)
- [Answers and reasoning](#lesson-6)
- [Ready to move on](#lesson-7)
- [Optional reference reading](#lesson-8)

</details>


Prerequisites: P0–P6. Estimated study/practice time: 60–90 minutes. Artifact: a sanitized incident ticket and a read-only automation specification.

<a id="lesson-1"></a>

## What you will be able to do

- Separate observed facts from hypotheses when traffic quality or tracking looks wrong.
- Choose safe containment and escalation owners without calling a symptom proof of fraud.
- Specify an advisory automation with minimized synthetic input, review, logs, rollback, and stop conditions.
- Check pacing arithmetic and explain why the automation must not change budgets, bids, or exclusions automatically.

<a id="lesson-2"></a>

## Key terms

| Term | Plain-language meaning |
| --- | --- |
| **PPC — Pay per click** | Advertising where media cost is associated with clicks. |
| **FTD — First-time depositor / first-time deposit** | A new depositor or first deposit, subject to the agreed eligibility and uniqueness rules. |
| **CVR — Conversion rate** | A conversion divided by a named denominator, such as clicks or registrations. |
| **CPA-FTD — Cost per acquisition of a first-time depositor** | Ad spend divided by eligible unique FTDs. |
| **MMP — Mobile measurement partner** | A service that reports mobile attribution under its own definitions and windows. |
| **BI — Business intelligence** | Business analysis and reporting systems used to reconcile approved definitions and cohorts. |
| **AI — Artificial intelligence** | Software that generates, classifies, or summarizes content. It does not approve claims or permissions. |
| **PII — Personally identifiable information** | Data that can identify a person under the applicable definition. |
| **ROAS — Return on ad spend** | Attributed value divided by ad spend, with the value definition named. |
| **QA — Quality assurance** | Checks that a setup, event, or change behaves as intended. |
| **ID — Identifier** | A label for a campaign, event, or record. Use synthetic IDs in this lesson. |
| **IP — Internet protocol** | The networking protocol; an IP address may be shared by many devices. |
| **UTC — Coordinated Universal Time** | A common time reference for recording event times and reporting windows. |
| **USD — United States dollar** | The currency used in the fictional examples. |

P7 is a learning stage. It does not expand as “Priority.”

<a id="lesson-3"></a>

## Lesson

### 1. Treat suspicious traffic as an investigation

Suspicious traffic is a pattern that needs checking. It is not proof of fraud. A spike, short sessions, repeated shared IP addresses, low CVR, or weak verification can have several explanations. Network address translation can put many legitimate devices behind one public IP. Low CVR can also come from a broken form, payment friction, verification delay, a changed query mix, or a product release.

Separate at least four possibilities: invalid ad interactions, backend abuse, payment fraud, and ordinary low-quality demand. Platform invalid-traffic counts may already be filtered. Do not add them to billed loss without checking billing and platform diagnostics.

A useful ticket records the time zone and affected window, campaign and event IDs, aggregate counts, query/device/network segments, change history, and conversion trend. It states what is confirmed and what is only a hypothesis. It does not contain raw IP addresses, real click IDs, emails, payment records, identity documents, or player-level histories.

### 2. Diagnose in a fixed order

First check the event definition, eligibility, uniqueness, attribution window, time zone, reporting cutoff, consent coverage, and data delay. Then compare the platform, MMP, and backend scopes. A platform total of 100, an MMP total of 88, and a backend total of 80 may be overlapping views. They are not three populations to add into 268 depositors.

Next check mix and product friction. Compare queries, devices, networks, release history, verification outcomes, payment failures, reversals, and mature cohorts. Ask the account owner to check billed media and platform filtering. Ask BI or Engineering to reconcile the canonical event. The business-qualified cohort remains the approved backend or BI definition, not whichever number is largest.

If a legal, privacy, player-protection, or prohibited-delivery risk is already active, use only authorized immediate containment. The responsible account or compliance owner may pause the affected delivery or data flow. A trainee documents the action and escalates. Do not independently delete logs or alter legal or financial records.

### 3. Design automation as an advisory control

Automation can read an approved aggregate report, compare it with a stated rule, and create an alert. It may not silently change a budget, bid, keyword exclusion, audience, or destination. AI may help draft a ticket from synthetic rows in an approved tool. It must not receive player exports, credentials, confidential financial results, or restricted creative in a public or unapproved tool.

A safe specification names the input owner, row grain, time zone, freshness check, calculation, threshold, output, reviewer, audit log, rollback, and stop conditions. Use a dry run first. Limit access to the minimum required. Store the alert and its decision history in an approved internal location. A reviewer decides whether any change request is valid.

### 4. Use pacing as a warning, not an automatic change

For an invented 30-day month, the internal monthly budget is USD 12,000. After 10 completed days, spend is USD 8,000. A linear forecast is:

```text
USD 8,000 ÷ 10 days × 30 days = USD 24,000
Potential overspend = USD 24,000 − USD 12,000 = USD 12,000
Remaining allowance = USD 12,000 − USD 8,000 = USD 4,000
Average allowance for the remaining 20 days = USD 4,000 ÷ 20 = USD 200/day
```

These are planning figures under a constant-rate assumption. They are not a platform spending guarantee and are not an instruction to set a live budget. Before a human proposes a change, check demand, delivery status, approved market scope, conversion delay, qualified-acquisition quality, and the approved authority.

<a id="lesson-4"></a>

## Worked example

At 09:00 UTC, a sanitized dashboard shows platform FTD conversions of 100, MMP FTD conversions of 88, and backend eligible unique FTDs of 80 for the same named cohort. The report also shows a jump in clicks after a landing-page release. The analyst proposes: “Fraud is confirmed; block the highest-volume IPs and reduce the budget automatically.”

The first statement is a hypothesis, not a fact. The totals may differ because of eligibility, duplicates, reversals, attribution windows, time zones, consent coverage, or reporting lag. Shared IPs are clues, not proof. The release creates an alternative product-friction hypothesis.

The safe ticket says: “Confirmed: the three systems report different totals and clicks rose after the release. Unknown: whether the difference is fraud, tracking loss, qualification, or timing. Owner: Account owner coordinates; BI/Engineering checks definitions and event deduplication; Product checks the release; Compliance/Privacy joins if a control or data issue appears. Next check: after definition, release, and platform-billing comparisons.” Evidence contains only aggregates and synthetic IDs such as `evt_demo_001`.

The safe recommendation is to hold automatic changes, preserve the sanitized evidence, investigate the event and release, and escalate any confirmed prohibited delivery or privacy exposure through the approved procedure. The bad recommendation blocks IPs, changes bids, and labels fraud from one symptom.

<a id="lesson-5"></a>

## Practice

Use only paper or a local spreadsheet. All data below are fictional. Your two outputs are (1) a five-line incident ticket and (2) a completed read-only automation specification.

1. Write a five-line incident summary for the worked example. Include one confirmed fact, two hypotheses, one owner, and the next check. Do not include raw identifiers.
2. Classify each item as **fact**, **hypothesis**, or **missing check**: (a) backend has 80 eligible unique FTDs; (b) shared IP proves fraud; (c) the landing page changed before the click spike; (d) attribution windows match; (e) payment reversals were checked.
3. Complete this read-only pacing specification using these supplied inputs: invented month length 30 days; internal monthly budget USD 12,000; spend USD 8,000; 10 completed days; 20 remaining days; time zone UTC. Fill in trigger, inputs, formula, output, reviewer, audit log, rollback, and stop conditions. It must say “advisory only” and “no automatic budget, bid, or exclusion changes.”
4. Calculate the platform-to-backend difference as a count and as a percentage of backend FTDs. Explain why the percentage is descriptive rather than a fraud rate. Use `(100 − 80) ÷ 80 × 100`.

<a id="lesson-6"></a>

## Answers and reasoning

<details>
<summary>Show complete solutions</summary>

1. Acceptable five-line summary:

```text
Confirmed: platform reports 100 FTD conversions and backend reports 80 eligible unique FTDs for the named cohort.
Confirmed: clicks increased after the landing-page release.
Hypothesis: the release caused product friction.
Hypothesis: definitions, duplicates, reversals, or timing explain some difference.
Owner: account owner with BI/Engineering and Product; next check: compare event definitions, release logs, windows, time zone, consent coverage, lag, and billing.
```

A different wording is acceptable if it keeps facts separate, names ownership, and avoids personal data.

2. (a) Fact: it is a reported backend count. (b) Hypothesis: a shared IP does not prove fraud. (c) Fact: it is a time-ordered observation if the release log supports it; causation remains a hypothesis. (d) Missing check: the statement supplies no evidence that windows match. (e) Missing check: the statement supplies no result showing reversals were checked.

3. One acceptable specification is:

```text
Name: Pacing alert — training draft
Mode: dry run; advisory only
Inputs: approved aggregate spend by campaign-day; budget owner’s USD 12,000 monthly limit; completed-day count; 20 remaining days; UTC; freshness timestamp
Trigger: forecast exceeds the internal monthly budget or remaining allowance is below the documented plan
Formula: spend / completed days × 30; remaining allowance = 12,000 − spend; remaining daily allowance = remaining allowance / remaining days
Output: alert with observed spend, forecast, assumptions, source freshness, and links to approved internal evidence
Reviewer: account owner; Compliance/Privacy or Product joins when the alert concerns a control or data flow
Audit log: run time, rule version, input totals, alert, reviewer, decision, and rollback note
Rollback: disable the advisory rule or revert to the prior reviewed rule version; preserve logs; notify the owner; make no account changes
Stop conditions: stale or incomplete data, definition mismatch, privacy exposure, prohibited delivery, unexplained event break, or unapproved scope
Permission: advisory only; no automatic budget, bid, or exclusion changes
```

Using the supplied figures, forecast is `8,000 ÷ 10 × 30 = USD 24,000`. The alert can show a potential overspend of `24,000 − 12,000 = USD 12,000`, remaining allowance of `12,000 − 8,000 = USD 4,000`, and a planning average of `4,000 ÷ 20 = USD 200/day`.

4. The count difference is `100 − 80 = 20`. The descriptive percentage is `20 ÷ 80 × 100 = 25%`. This is a comparison of two reports with potentially different scopes. It is not a fraud rate because fraud has not been established and the denominator is not a confirmed fraud population.

</details>

<a id="lesson-7"></a>

## Ready to move on

Pass this stage when your sanitized ticket and read-only specification meet all of these conditions:

- You separate facts, hypotheses, and missing checks, and identify the escalation owner.
- You explain why low CVR, a shared IP, a traffic spike, or a platform credit is not proof of fraud.
- You check event definition, eligibility, uniqueness, window, time zone, lag, consent, billing, and product changes before recommending optimization.
- You identify every legal, privacy, player-protection, or data-exposure blocker and stop the proposal when one is unresolved.
- Your pacing arithmetic is correct: USD 24,000 forecast, USD 12,000 potential overspend, USD 4,000 remaining, and USD 200/day planning allowance.
- Your specification includes synthetic/minimized input, dry run, human reviewer, audit log, rollback action, stale-data and safety stops, and the explicit prohibition on automatic budget, bid, or exclusion changes.

Passing P7 prepares you for supervised work. It does not authorize live changes, deployment, scheduling, or independent incident closure.

<a id="lesson-8"></a>

## Optional reference reading

- [Search campaign operations](../../en/playbooks/01-search-campaign-operations.md)
- [Compliance and player protection](../../en/playbooks/03-compliance-and-player-protection.md)
- [Reporting and experiment templates](../../en/templates/02-reporting-and-experiments.md)
- [Role and skill map](../../en/01-role-and-skill-map.md)

---

[Previous: P6](p6-reporting-and-experiments.md) · [Next: PX](px-supervised-capstone.md)
