# P1 — Read the numbers: funnel metrics and business value

<!-- lesson-navigation -->
[Course index](README.md) · [Category library](../../en/README.md) · [Русская версия](../ru/p1-metrics-and-business.md)

[Previous: P0](p0-start-here.md) · [Next: P2](p2-search-campaign-draft.md)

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


Prerequisite: P0. Estimated study/practice time: 90–120 minutes. Artifact: a worked metric sheet with denominators, units, and a revenue bridge.

<a id="lesson-1"></a>

## What you will be able to do

- State the numerator, denominator, unit, cohort, and time basis for a PPC metric.
- Calculate funnel rates and costs from a matched fictional cohort.
- Distinguish registration CPA, CPA-FTD, NGR-based ROAS, and contribution after ads.
- Build a small spreadsheet safely and identify when a metric is undefined or not mature.

<a id="lesson-2"></a>

## Key terms

| Term | Plain meaning |
| --- | --- |
| PPC — Pay per click | Advertising in which media cost is commonly tied to clicks. |
| Impression | One recorded opportunity for an ad to be shown. |
| Click | A recorded interaction that sends a person toward the destination. |
| Registration | A successfully created account under the agreed event definition. |
| FTD — First-time depositor / first-time deposit | A unique person or first funding event that meets approved eligibility rules. State which one the report counts. An eligible unique FTD is a qualified person-count derived from the funding event, not another transaction. |
| CTR — Click-through rate | Clicks divided by impressions. It is a percentage. |
| CPC — Cost per click | Media spend divided by clicks. The unit is currency per click. |
| CPA — Cost per action / cost per acquisition | Media spend divided by a named action or acquisition. The action must be in the label. |
| CPA-FTD — Cost per acquisition of a first-time depositor | Media spend divided by eligible unique FTDs. |
| CVR — Conversion rate | A named downstream action divided by named eligible opportunities, such as click-to-registration CVR. |
| CPI — Cost per install | Media spend divided by attributed installs. An install is not a qualifying player. |
| GGR — Gross gaming revenue | A product-defined gross measure, commonly stakes minus payouts before specified deductions. |
| NGR — Net gaming revenue | A gross measure after an approved deduction bridge. NGR is not automatically profit. |
| ROAS — Return on ad spend | Attributed value divided by media spend. Always name the value basis. |
| LTV — Lifetime value | Realized or predicted value per customer over a stated horizon and cost basis. |
| USD — United States dollar | The currency used in this lesson. |
| N/A — Not applicable / not available | Undefined or unavailable, such as division by zero. It is not zero. |

A P1 learner is at a learning stage. P1 does not expand as a priority label in this course.

<a id="lesson-3"></a>

## Lesson

### 1. Read a formula from left to right

Every metric has a numerator and a denominator. The numerator is the amount above the fraction bar. The denominator is the amount below it and defines the population being priced or converted. `600 registrations ÷ 6,000 clicks` is click-to-registration CVR, not registration-to-FTD CVR. Attach the action and unit to the label: `registration CPA = USD per registration`, while `CPA-FTD = USD per eligible unique FTD`.

Use percentages for rates. Use currency for CPC, CPA, and CPI. Use a ratio or percentage for ROAS. If the denominator is zero, return `N/A — zero denominator`; do not convert an undefined result into a zero.

Reports must use matched periods or matched cohorts. A new cohort has had less time to make a deposit or generate value. Conversion delay can make a recent CPA-FTD look high. Record the event definition, event-versus-person rule, eligibility, attribution window, currency, cohort age, and reporting cutoff before comparing numbers.

### 2. Follow the funnel without changing the event

The shared fictional course case has 100,000 impressions, 2,000 clicks, 400 registrations, and 80 eligible unique FTDs. The click-to-registration CVR is `400 ÷ 2,000 = 20%`. The click-to-FTD CVR is `80 ÷ 2,000 = 4%`. The registration-to-FTD CVR is `80 ÷ 400 = 20%`.

These are different questions. Registration CPA prices account creation. CPA-FTD prices qualified acquisition. CPI is useful for app acquisition, but a cheap install can produce few eligible FTDs. A higher CTR can bring more clicks without improving player quality.

### 3. Connect advertising value to business value

A deposit funds a player wallet. It is not automatically operator revenue. A simplified GGR view starts with stakes minus payouts under a specified product definition. NGR uses a finance-approved deduction bridge. A safe training bridge is:

```text
Gross revenue under the agreed product definition
- approved deduction category
- another approved deduction category
+/- approved adjustments
= NGR under definition version X
```

The shared case uses NGR under an illustrative agreed definition, not accounting revenue. It also supplies contribution before advertising under an illustrative agreed cost definition. NGR-based ROAS is `NGR ÷ ad spend`. Contribution after ads is `contribution before ads − ad spend`. Neither number is automatically full company profit. LTV also needs a horizon and a cost basis. Do not compare a revenue LTV with a contribution-based acquisition cost without relabeling the comparison.

### 4. Aggregate with weights and protect the spreadsheet

Campaign A and B have equal spend but different FTD volumes. Calculate total CPA-FTD from total spend divided by total eligible unique FTDs. Do not average campaign CPAs. A simple average gives each campaign equal weight even when their conversion counts differ.

A copyable layout is one row per campaign and matched period:

| Campaign | Spend (USD) | Impressions | Clicks | Registrations | Eligible unique FTDs | NGR (USD) | Contribution before ads (USD) |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| A | 4,000 | 60,000 | 1,200 | 240 | 60 | 9,000 | 7,200 |
| B | 4,000 | 40,000 | 800 | 160 | 20 | 3,000 | 2,400 |

```excel
CTR: =IF(C2=0,"N/A",D2/C2)
CPC: =IF(D2=0,"N/A",B2/D2)
CPA-FTD: =IF(F2=0,"N/A",B2/F2)
NGR-based ROAS: =IF(B2=0,"N/A",G2/B2)
Total CPA-FTD: =IF(SUM(F2:F3)=0,"N/A",SUM(B2:B3)/SUM(F2:F3))
```

Format CTR and CVR as percentages and costs as currency. Keep `N/A` for a zero denominator. Do not sum unique people from daily rows without recalculating distinct users at the requested grain.

<a id="lesson-4"></a>

## Worked example

Use the shared aligned, sufficiently mature fictional cohort. All money is USD.

| Measure | Campaign A | Campaign B | Total |
| --- | ---: | ---: | ---: |
| Impressions | 60,000 | 40,000 | 100,000 |
| Clicks | 1,200 | 800 | 2,000 |
| Registrations | 240 | 160 | 400 |
| Eligible unique FTDs | 60 | 20 | 80 |
| Ad spend | 4,000 | 4,000 | 8,000 |
| NGR under the illustrative agreed definition | 9,000 | 3,000 | 12,000 |
| Contribution before advertising under the illustrative agreed cost definition | 7,200 | 2,400 | 9,600 |

Start with total CTR: `2,000 ÷ 100,000 = 0.02 = 2%`. Total CPC is `USD 8,000 ÷ 2,000 = USD 4`. Registration CPA is `USD 8,000 ÷ 400 = USD 20`.

Total CPA-FTD is `USD 8,000 ÷ 80 = USD 100`. The funnel rates are `400 ÷ 2,000 = 20%` click-to-registration, `80 ÷ 2,000 = 4%` click-to-FTD, and `80 ÷ 400 = 20%` registration-to-FTD.

NGR-based ROAS is `USD 12,000 ÷ USD 8,000 = 1.5×`, or 150%. Contribution after ads is `USD 9,600 − USD 8,000 = USD 1,600`. Net contribution return relative to advertising is `USD 1,600 ÷ USD 8,000 = 20%`.

Campaign A CPA-FTD is `USD 4,000 ÷ 60 = USD 66.666…`. Campaign B is `USD 4,000 ÷ 20 = USD 200`. The unrounded simple mean is `(4,000/60 + 4,000/20) ÷ 2 = USD 133.333…`, which rounds only at the final result to USD 133.33. It is not total performance. The weighted total is USD 100 because it uses all spend and all comparable FTDs.

<a id="lesson-5"></a>

## Practice

Use paper or a local spreadsheet. Use only the shared fictional case. Give each answer with a formula, numerator, denominator, unit, and a one-sentence interpretation.

1. Calculate total CTR, CPC, registration CPA, CPA-FTD, click-to-registration CVR, click-to-FTD CVR, and registration-to-FTD CVR.
2. Calculate Campaign A and B CPA-FTD, their simple mean using unrounded inputs, and the weighted total. Explain which number belongs in a total report.
3. Calculate NGR-based ROAS, contribution after ads, and net contribution return relative to ad spend. State why the result is not automatically profit.
4. Write one spreadsheet row formula for CPA-FTD when eligible FTDs are zero. State what the report should display.
5. Write a five-line revenue bridge that names the approved definition of NGR. Then state two missing facts you would request before calling it accounting revenue or profit.

<a id="lesson-6"></a>

## Answers and reasoning

<details>
<summary>Show complete solutions</summary>

1. Total CTR is `2,000 ÷ 100,000 = 2%`. CPC is `USD 8,000 ÷ 2,000 = USD 4`. Registration CPA is `USD 8,000 ÷ 400 = USD 20`. CPA-FTD is `USD 8,000 ÷ 80 = USD 100`. Click-to-registration CVR is `400 ÷ 2,000 = 20%`. Click-to-FTD CVR is `80 ÷ 2,000 = 4%`. Registration-to-FTD CVR is `80 ÷ 400 = 20%`. Each denominator names the prior stage or costed outcome.

2. A is `USD 4,000 ÷ 60 = USD 66.666…`, which displays as USD 66.67 after final rounding. B is `USD 4,000 ÷ 20 = USD 200`. The simple mean uses unrounded inputs: `(4,000/60 + 4,000/20) ÷ 2 = USD 133.333…`, so the final displayed result is USD 133.33. The weighted total is `(USD 4,000 + USD 4,000) ÷ (60 + 20) = USD 100`. The total report should use USD 100 because it weights by comparable conversion volume.

3. NGR-based ROAS is `USD 12,000 ÷ USD 8,000 = 1.5× = 150%`. Contribution after ads is `USD 9,600 − USD 8,000 = USD 1,600`. Net contribution return is `USD 1,600 ÷ USD 8,000 = 20%`. The value basis is illustrative NGR and the contribution definition excludes any costs not listed. ROAS does not subtract every company cost, so it is not automatically profit.

4. Use `=IF(F2=0,"N/A",B2/F2)`, where `B2` is spend and `F2` is eligible unique FTDs. With positive spend and zero eligible FTDs, display `N/A — zero eligible conversions`, plus spend and the zero count. A zero CPA would falsely imply free acquisition.

5. One acceptable five-line bridge is:

```text
Gross revenue under the agreed product definition
- Finance-approved deduction category
- another Finance-approved deduction category
+/- approved adjustments
= NGR under definition version X
```

Request the exact deduction categories and whether taxes, bonus cost, payment costs, supplier fees, jackpot contributions, and chargebacks are included. Also request the contribution cost definition and cohort horizon. Do not subtract a cost twice. The bridge is an illustrative definition, not accounting revenue or profit by itself.

</details>

<a id="lesson-7"></a>

## Ready to move on

Pass this stage when you can reproduce all shared-case calculations within rounding, label every numerator, denominator, and unit, explain why USD 133.33 is not the weighted total, and correctly return `N/A` for a zero denominator. Your metric sheet must distinguish deposits from revenue, NGR from profit, and registration CPA from CPA-FTD. It must state the cohort and observation maturity and include the completed five-line bridge. Any missing legal or product approval, privacy exposure, or request to make a live account change is a blocker to stop and escalate, not a metric tradeoff. Passing P1 prepares you for supervised measurement work; it does not authorize live changes.

<a id="lesson-8"></a>

## Optional reference reading

- [Metrics and formulas](../../en/03-metrics-and-formulas.md)
- [iGaming and business terminology](../../en/glossary/02-igaming-and-business.md)
- [Trainee practice exercises](../../en/practice/01-exercises.md)
- [Answer key and assessment guide](../../en/practice/02-answer-key.md)

---

[Previous: P0](p0-start-here.md) · [Next: P2](p2-search-campaign-draft.md)
