# P6 — Report clearly and design a useful experiment

<!-- lesson-navigation -->
[Course index](README.md) · [Category library](../../en/README.md) · [Русская версия](../ru/p6-reporting-and-experiments.md)

[Previous: P5](p5-app-acquisition.md) · [Next: P7](p7-incidents-and-safe-automation.md)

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


Prerequisites: P0–P5. Estimated study and practice time: 90–120 minutes. Artifact: a weighted campaign report and a test plan with guardrails.

<a id="lesson-1"></a>

## What you will be able to do

- Choose a row grain and join data without multiplying spend or value.
- Calculate weighted campaign totals and label provisional cohort results.
- Write a stakeholder report that separates facts, hypotheses, actions, and decisions.
- Draft a safe experiment with one hypothesis, a primary metric, guardrails, and a predeclared decision rule.

<a id="lesson-2"></a>

## Key terms

| Term | Plain meaning |
| --- | --- |
| Dimension | A grouping field such as campaign, device, market, or acquisition week. |
| Metric | A number measured at a stated scope, unit, period, and counting rule. |
| Grain | What one row represents, such as one campaign per day. |
| Stable ID | An identifier that remains consistent when a campaign or label changes. ID means **Identifier**. |
| FTD | **First-time depositor / first-time deposit**. Here it means an eligible unique first-time depositor under the agreed business definition. |
| CPA | **Cost per action / cost per acquisition**. Always name the action; here CPA-FTD is the named version. |
| CPA-FTD | **Cost per acquisition of a first-time depositor**: ad spend divided by eligible unique FTDs. |
| CTR | **Click-through rate**: clicks divided by impressions, reported as a percentage. |
| NGR | **Net gaming revenue** under an agreed deduction definition. It is not automatically profit. |
| ROAS | **Return on ad spend**: attributed value divided by ad spend. |
| CVR | **Conversion rate**. Name the stage, such as click-to-registration CVR. |
| A/B test | **A/B test**: a planned comparison of a control and a treatment. |
| BI | **Business intelligence**: systems and analysis used for business reporting. |
| PII | **Personally identifiable information**. Player names, emails, and identity records are not needed here. |
| QA | **Quality assurance**: checks that data and implementation behave as intended. |
| N/A | **Not applicable / not available**. It means undefined or missing, not zero. |
| USD | **United States dollar**, the currency used in the shared fictional case. |

A dimension groups rows. A metric is calculated from rows. Grain determines whether a number can be summed safely. If a campaign-day spend row is joined to ten player rows, the spend repeats ten times. A stable campaign ID lets you join a label table without relying on a name that may change.

<a id="lesson-3"></a>

## Lesson

### 1. Build a measurement contract before a report

Write down the report period, currency, time basis, attribution window, cohort definition, eligibility rule, unique-count rule, source of truth, refresh time, and maturation status. A report that says only “CPA improved” hides the action and denominator. “CPA-FTD, USD, acquisition-week cohort, unique eligible FTDs, 30-day maturity” is usable because it names the action, currency, cohort, counting rule, and horizon.

A cohort is a group sharing an entry condition, such as the week of acquisition. A young cohort has had less time to register, deposit, verify, or create value. Mark its figures **provisional** rather than comparing them with a mature cohort. A delayed FTD may appear after the click date, so conversion date and acquisition date must be distinguished.

### 2. Keep dimensions, grain, and joins compatible

Suppose the spend table has one row per `campaign_id × day`. A player table may have one row per player. Aggregate player outcomes to the same campaign-day grain before joining, or keep the two fact tables separate and calculate measures from each source. Check that the join key is unique on the lookup side.

Sum numerators and denominators before calculating rates. Do not average row-level CPA values to create a total CPA. Keep missing and undefined values as `N/A`; zero means an observed zero. A pivot table can sum spend and FTDs, but CPA-FTD must be recomputed as total spend divided by total eligible unique FTDs.

### 3. Report observations separately from explanations

A compact stakeholder note uses four blocks:

1. **Facts:** period, maturity, definitions, and observed metrics.
2. **Hypothesis:** a possible explanation clearly marked as unproven.
3. **Action:** a limited next step, owner, approval, and rollback or stop trigger.
4. **Decision needed:** the exact question and decision owner.

Attribution assigns credit under a rule. Incrementality asks what happened because of advertising beyond what would have happened anyway. A platform-attributed increase is not an incrementality estimate. An uncontrolled before/after chart is exploratory unless a valid comparison and analysis plan support a causal claim.

### 4. Design one useful experiment

Start with one question and one changed variable. For example: “For eligible new visitors in the approved market, does headline B increase eligible FTD economics compared with headline A?” Assign people or sessions to control and treatment where the platform and approvals allow it. Prevent overlap when the same person could see both variants.

Use neutral, non-promotional example copy such as control headline “See the available product options” and treatment headline “Review the available product options.” These are fictional labels for the exercise, not approved advertising copy.

Use eligible FTD economics as the primary metric when that is the business objective. Secondary metrics can include registration CVR, verification completion, contribution, and delivery quality. A **minimum worthwhile effect** is the smallest improvement that justifies the cost and risk of the test. **Power** is the planned ability of the test to detect that specified effect; the reviewer and sample-size method must be named. **Uncertainty review** is the predeclared method for considering estimation error, such as an agreed confidence interval or interval-based decision rule.

If contribution per eligible FTD is primary, name both costs and horizon. A course example is 30-day contribution after advertising: agreed contribution before ads minus allocated ad spend, divided by eligible unique FTDs. The shared case excludes costs outside its agreed contribution definition, so it is not accounting profit. Check total contribution and FTD volume alongside the per-person metric. A high per-player value must not hide low volume or weak total contribution. Guardrails protect the business and players: policy compliance, consent coverage, verification quality, complaints, reversals, and approved spend. Stop for a safety or privacy issue, technical failure, material verification-quality harm, or approved-budget breach. No live experiment is authorized by this lesson.

<a id="lesson-4"></a>

## Worked example

The shared fictional case uses one aligned, mature cohort in USD. FTD means eligible unique FTDs. NGR and contribution use the illustrative agreed definitions below; they are not accounting profit.

| Measure | Campaign A | Campaign B | Total |
| --- | ---: | ---: | ---: |
| Impressions | 60,000 | 40,000 | 100,000 |
| Clicks | 1,200 | 800 | 2,000 |
| Registrations | 240 | 160 | 400 |
| Eligible unique FTDs | 60 | 20 | 80 |
| Ad spend | 4,000 | 4,000 | 8,000 |
| NGR under the illustrative agreed definition | 9,000 | 3,000 | 12,000 |
| Contribution before advertising under the illustrative agreed cost definition | 7,200 | 2,400 | 9,600 |

Campaign A CPA-FTD is `4,000 ÷ 60 = USD 66.666…`, and Campaign B is `4,000 ÷ 20 = USD 200`. The unrounded simple campaign mean is `(4,000/60 + 4,000/20) ÷ 2 = USD 133.333…`; round only the final result to **USD 133.33**. This descriptive mean gives both campaigns equal weight.

The weighted total is `8,000 ÷ 80 = USD 100`. It belongs in the total row because it uses all comparable spend and all comparable eligible unique FTDs. Total CTR is `2,000 ÷ 100,000 = 2%`; click-to-registration CVR is `400 ÷ 2,000 = 20%`; click-to-FTD CVR is `80 ÷ 2,000 = 4%`. NGR-based ROAS is `12,000 ÷ 8,000 = 1.5×` (150%). Contribution after advertising is `9,600 − 8,000 = USD 1,600`, or `1,600 ÷ 8,000 = 20%` relative to ad spend.

A compact report could say:

> **Facts:** The mature A/B cohort spent USD 8,000 and produced 80 eligible unique FTDs. Weighted CPA-FTD was USD 100; NGR-based ROAS was 1.5× under the agreed definition.
>
> **Hypothesis:** Campaign A may have stronger qualified acquisition, but the table does not establish incrementality or explain why.
>
> **Action:** The BI owner checks stable IDs, duplicate joins, reversals, and cohort maturity. The account owner reviews the report after QA; no bidding or budget change is made.
>
> **Decision:** Should an approved experiment compare the two messages using eligible FTD economics over a 30-day mature horizon, with total contribution and FTD volume as checks and verification quality as a guardrail?

<a id="lesson-5"></a>

## Practice

Use only paper or a local spreadsheet. Use the shared case above. Return a report table and a test brief in plain Markdown.

1. **Aggregation:** Using the supplied shared-case inputs, recalculate Campaign A, Campaign B, and Total CPA-FTD. Show the unrounded simple mean expression and final rounded value, plus the weighted total. Explain which value belongs in a total row and why.
2. **Data design:** Using the supplied scenario—a campaign-day spend table joined to ten player rows, with USD 4,000 repeated for each player—name the error, propose a safe grain or join, and give two QA checks.
3. **Provisional reporting:** Using the supplied inputs that the current acquisition-week cohort is three days old and the comparison cohort is 30 days old, write a seven-line stakeholder report: fact, limitation, labeled hypothesis, next action and owner, approval/decision request, next review point, and stop/rollback trigger. Do not invent a count; use `N/A` for any unavailable metric.
4. **Experiment brief:** Using the supplied scenario of two neutral landing-page headlines—control “See the available product options” and treatment “Review the available product options”—draft a test with one hypothesis, control, treatment, eligible population, allocation, primary metric, two secondary metrics, two guardrails, a 30-day maturation horizon, a minimum worthwhile effect, a power/sample-size method and reviewer, an uncertainty review, a decision rule, and a stop condition. State why a one-day before/after comparison cannot prove incrementality.

<a id="lesson-6"></a>

## Answers and reasoning

<details>
<summary>Show complete solutions</summary>

### 1. Aggregation

Campaign A is `4,000 ÷ 60 = USD 66.666…`, Campaign B is `4,000 ÷ 20 = USD 200`, and the unrounded simple mean is `(4,000/60 + 4,000/20) ÷ 2 = USD 133.333…`, which rounds only at the end to **USD 133.33**. The weighted total is `(4,000 + 4,000) ÷ (60 + 20) = 8,000 ÷ 80 = USD 100`.

The total row must show USD 100 because it represents all 80 eligible unique FTDs. The simple mean is a descriptive average of two campaign-level values, not total performance. The report must name eligible unique FTDs as the denominator.

### 2. Data design

The join multiplies campaign-day spend by the ten matching player rows. If the repeated USD 4,000 is summed, it falsely becomes USD 40,000. Aggregate player outcomes to campaign-day before a one-to-one join, or keep spend and player facts separate and calculate each measure at its own grain. QA should reconcile spend before and after transformation and check that `campaign_id × day` is unique; it should also list unmatched or duplicate IDs rather than silently treating them as zero.

### 3. Provisional reporting

One acceptable seven-line answer is:

> **Fact:** The current acquisition-week cohort has three days of observation; any unavailable metric is `N/A`.
>
> **Limitation:** The 30-day comparison cohort has had more time for delayed FTDs and value, so CPA-FTD is not a like-for-like comparison.
>
> **Hypothesis:** A performance difference may reflect delayed outcomes rather than an actual change in acquisition quality.
>
> **Action and owner:** The BI owner will refresh the same cohort definition after the agreed maturation horizon and check reversals and duplicate IDs.
>
> **Approval/decision:** The account owner must approve keeping the report observational until cohort ages are comparable; no optimization change is requested now.
>
> **Next review:** Revisit the current cohort when it reaches 30 days of observation under the same definition.
>
> **Stop/rollback:** Withhold any live-change recommendation if consent, eligibility, deduplication, or cohort comparability fails. Mark the report withdrawn and notify the owner; no account setting has been changed.

The supplied facts are cohort ages, not a conversion count, so adding a count would be an unsupported input.

### 4. Experiment brief

A suitable draft changes only headline wording: control receives the neutral fictional headline “See the available product options” and treatment receives “Review the available product options.” Eligible new visitors in the approved market are randomly allocated, with one visitor remaining in one variant where implementation permits; existing players, excluded audiences, and traffic without required consent are excluded under approved rules. The primary metric is CPA-FTD from the approved BI source, measured over a **30-day mature horizon** with the same spend-allocation and eligibility rules in both variants. Contribution after ads and eligible FTD volume are business checks, not interchangeable alternative primary metrics. Secondary metrics are registration CVR and verification completion rate. Guardrails are verification quality and complaints or player-protection events; approved spend is an additional guardrail.

A filled planning specimen names the BI experimentation lead as the statistical reviewer and the account owner as the decision approver. For this paper exercise only, propose a 10% relative reduction in CPA-FTD as the minimum worthwhile effect, subject to owner approval; it is not a universal target. The sample-size/power method is a simulation of campaign spend and eligible-FTD outcomes using an approved comparable pilot to estimate baseline volume and variability. Those pilot inputs are absent, so required sample size, test duration, and power remain pending reviewer sign-off and block a live test. The uncertainty method is a reviewer-approved interval for the relative CPA-FTD difference; do not declare a winner when that interval includes no improvement or fails the worthwhile-effect rule. The decision rule is written before launch: adopt only if the primary metric meets the agreed threshold, guardrails stay within limits, total contribution and FTD volume are not materially worse, and the uncertainty review supports the decision. Stop for a privacy or policy breach, broken measurement, material verification-quality harm, or overspend.

A one-day before/after comparison has no assigned counterfactual and may reflect demand mix, release timing, or conversion lag. It is exploratory and does not prove incrementality.

</details>

<a id="lesson-7"></a>

## Ready to move on

Pass P6 when you can do all of the following without an unresolved correction:

- Calculate the shared-case weighted CPA-FTD as USD 100 and explain why the final-rounded USD 133.33 simple mean is not the total.
- State row grain, stable join key, cohort age, currency, denominator, and provisional status in a report.
- Identify duplicated spend and give a reconciliation check.
- Produce a report with facts, a labeled hypothesis, an owner, an approval point, and a stop or rollback trigger.
- Produce an experiment plan with one variable, assigned comparison where feasible, eligible FTD economics as the primary metric, cost and horizon, total-volume checks, guardrails, maturation, minimum worthwhile effect, power/sample-size method, uncertainty review, and a predeclared decision rule.
- Identify privacy, legal, consent, or measurement blockers and stop rather than trading them against a metric.

Passing prepares you for supervised work only. It does not authorize live changes or live experiments.

<a id="lesson-8"></a>

## Optional reference reading

- [Reporting and experiment templates](../../en/templates/02-reporting-and-experiments.md)
- [Metrics and formulas](../../en/03-metrics-and-formulas.md)
- [Measurement and analytics terminology](../../en/glossary/03-measurement-and-analytics.md)
- [Practice exercises](../../en/practice/01-exercises.md)

---

[Previous: P5](p5-app-acquisition.md) · [Next: P7](p7-incidents-and-safe-automation.md)
