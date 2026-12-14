# Metrics and formulas

[Language selection](../README.md) · [English index](README.md) · [Русская версия](../ru/03-metrics-and-formulas.md) · [Abbreviations](glossary/00-abbreviations.md)

<details>
<summary>Chapter contents</summary>

- [Define the measurement contract](#section-1)
- [Acquisition metrics](#section-2)
- [Revenue and unit economics](#section-3)
- [Worked arithmetic example](#section-4)
- [Budget pacing](#section-5)
- [Spreadsheet layout and formulas](#section-6)
- [Comparison traps](#section-7)

</details>

<details>
<summary>Abbreviations used in this chapter</summary>

| Abbreviation | English expansion |
| --- | --- |
| ARPU | Average revenue per user |
| BI | Business intelligence |
| CAC | Customer acquisition cost |
| CAD | Canadian dollar |
| CPA | Cost per action / cost per acquisition |
| CPA-FTD | Cost per acquisition of a first-time depositor |
| CPC | Cost per click |
| CPFTD | Cost per first-time depositor |
| CPI | Cost per install |
| CPM | Cost per thousand impressions |
| CPT | Cost per tap |
| CTR | Click-through rate |
| CVR | Conversion rate |
| FTD | First-time depositor / first-time deposit |
| FX | Foreign exchange |
| GA4 | Google Analytics 4 |
| GGR | Gross gaming revenue |
| GGY | Gross gambling yield |
| ID | Identifier |
| LTV | Lifetime value |
| MMP | Mobile measurement partner |
| N/A | Not applicable / not available |
| NGR | Net gaming revenue |
| ROAS | Return on ad spend |
| ROI | Return on investment |
| SKAN | SKAdNetwork |
| USD | United States dollar |

</details>

Name the action and the value basis every time you report CPA or ROAS. “CPA improved” is incomplete if the action changed from eligible first deposit to registration.

<a id="section-1"></a>

## Define the measurement contract

Record the metric name, owner, business event, unique-count rule, eligibility rules, attribution model/window, time basis, currency, cohort horizon, refresh delay, and reversal policy. Include whether the metric is observed, modeled, or predicted.

For example, `BI CPA-FTD, USD, acquisition-week cohort, unique eligible new depositors, 30-day maturation` is more informative than `CPA`.

Google’s primary and secondary conversion settings affect bidding and reporting, including a custom-goal exception. Check the campaign’s selected goals rather than inferring its objective from a dashboard title. [4]

<a id="section-2"></a>

## Acquisition metrics

| Metric | Formula | Interpretation |
| --- | --- | --- |
| CTR — click-through rate | Clicks ÷ impressions | Report as a percentage. Higher CTR need not mean higher player quality. |
| CPC — cost per click | Media spend ÷ clicks | Use billed spend on the same scope. |
| CPM — cost per thousand impressions | Media spend ÷ impressions × 1,000 | A comparison measure, not evidence the campaign is billed on impressions. |
| CVR — conversion rate | Named conversions ÷ named eligible interactions | Click-to-FTD, session-to-registration, and install-to-FTD are different rates. |
| CPA — cost per action/acquisition | Media spend ÷ named conversions | Specify whether the denominator is event count or unique people. |
| CPA-FTD / CPFTD | Media spend ÷ eligible unique FTDs | Use the BI eligibility definition and aligned acquisition scope. |
| CPI — cost per install | Media spend ÷ attributed installs | An install is not a qualifying player. |
| CPT — cost per tap | Media spend ÷ taps | Common Apple Ads terminology. |
| Registration-to-FTD rate | Eligible FTDs from the cohort ÷ registered users in that cohort | Use linked cohorts, not unrelated totals from one calendar day. |
| Verification completion rate | Users completing the defined verification ÷ users entering the defined verification step | Identify whether completion is measured immediately or after a delay. |
| Retention rate | Eligible original cohort members meeting the activity rule ÷ eligible original cohort size | State exact-day versus rolling-window retention. |

Apple’s average CPA reporting distinguishes attribution scopes such as tap-through and total installs. Its CPA should not be compared directly with backend CPA-FTD. [19]

<a id="section-3"></a>

## Revenue and unit economics

| Metric | Formula or required definition | Interpretation |
| --- | --- | --- |
| ROAS — return on ad spend | Attributed value ÷ media spend | 1.5× is 150%; whether this is attractive depends on the value basis and costs. |
| Simplified GGR | Stakes − payouts under a specified product definition | Adjustments and product accounting can change the actual reported measure. |
| NGR | Gross measure adjusted by the Finance-approved deduction bridge | Never invent a universal NGR formula. |
| ARPU | Agreed revenue ÷ users in the defined population | State period and population. |
| Contribution LTV | Expected cumulative contribution per acquired customer over a stated horizon, before acquisition cost if used to compare with CAC | Document variable costs, retention, discounting if used, and model version. |
| LTV:CAC | Comparable contribution LTV ÷ full CAC | Using media CPA instead requires relabeling the ratio. |
| Contribution return on media spend | Contribution before media spend ÷ media spend | Different from revenue ROAS. |
| Net contribution return relative to media spend | Contribution after media spend ÷ media spend | Label this narrowly; it is not the company’s full accounting ROI. |
| Payback | First period when cumulative contribution before acquisition cost covers acquisition cost | Needs a matured cohort or a labeled forecast. |
| Break-even media CPA | Expected contribution before media cost per eligible acquisition over the chosen horizon | A simplified planning ceiling; full CAC and risk may require a lower target. |

Deposits and wagers are not interchangeable with revenue. Gross yield definitions can also differ by regulator; the British regulator explicitly distinguishes its GGY from GGR. [10]

<a id="section-4"></a>

## Worked arithmetic example

The following numbers are invented solely to teach arithmetic. They are not actual employer data, market benchmarks, budget recommendations, or an analysis of real campaign performance. Assume an aligned, matured acquisition cohort in USD, with no additional attribution or reversal differences.

| Input | Value |
| --- | ---: |
| Media spend | 12,000 |
| Impressions | 240,000 |
| Clicks | 6,000 |
| Unique registrations | 600 |
| Eligible unique FTDs | 120 |
| Attributed NGR under the example’s approved definition | 18,000 |
| Contribution before acquisition cost over the same horizon | 15,000 |

| Calculation | Result |
| --- | ---: |
| CTR: 6,000 ÷ 240,000 | 2.5% |
| CPC: 12,000 ÷ 6,000 | USD 2.00 |
| CPM: 12,000 ÷ 240,000 × 1,000 | USD 50.00 |
| Click-to-registration CVR: 600 ÷ 6,000 | 10% |
| Click-to-FTD CVR: 120 ÷ 6,000 | 2% |
| Registration CPA: 12,000 ÷ 600 | USD 20.00 |
| CPA-FTD: 12,000 ÷ 120 | USD 100.00 |
| Registration-to-FTD: 120 ÷ 600 | 20% |
| NGR-based ROAS: 18,000 ÷ 12,000 | 1.5×, or 150% |
| Contribution after media: 15,000 − 12,000 | USD 3,000 |
| Net contribution return relative to media: 3,000 ÷ 12,000 | 25% |

A 150% revenue ROAS is not 150% profit. Even the 25% measure here excludes any costs not already included in the stated contribution definition.

<a id="section-5"></a>

## Budget pacing

Assume an educational monthly budget of USD 30,000 across 30 days. After 10 completed days, spend is USD 12,000.

```text
Budget consumed = 12,000 / 30,000 = 40%
Time elapsed = 10 / 30 = 33.33%
Linear end-of-month forecast = 12,000 / 10 * 30 = 36,000
Remaining approved budget = 30,000 - 12,000 = 18,000
Remaining daily average allowance = 18,000 / 20 = 900
```

The forecast flags a potential overrun. Check scheduled demand, event calendars, conversion delay, and platform spending rules before proposing a controlled adjustment. It is not an instruction to set every campaign to USD 900 per day.

<a id="section-6"></a>

## Spreadsheet layout and formulas

Use one clearly defined row grain, such as campaign × date × market × device, and retain source IDs. For these formula examples, assume one currency, one market, and one row per campaign-day.

| Column | Field |
| --- | --- |
| A | Report date |
| B | Stable campaign ID |
| C | Currency |
| D | Spend |
| E | Impressions |
| F | Clicks |
| G | Unique registrations under the row definition |
| H | Eligible FTDs under the row definition |
| I | Attributed revenue under the chosen definition |
| J | Contribution before media under the chosen definition |

```excel
CTR for row 2: =IF(E2=0,"N/A",F2/E2)
CPC for row 2: =IF(F2=0,"N/A",D2/F2)
CPA-FTD for row 2: =IF(H2=0,"N/A",D2/H2)
ROAS for row 2: =IF(D2=0,"N/A",I2/D2)
Weighted total CPA: =IF(SUM(H2:H100)=0,"N/A",SUM(D2:D100)/SUM(H2:H100))
Campaign spend: =SUMIFS(D2:D100,B2:B100,M2)
Campaign label lookup: =XLOOKUP(B2,CampaignMap!A:A,CampaignMap!B:B,"UNMAPPED")
```

Here `M2` contains the campaign ID to select. Some spreadsheet locales use semicolons rather than commas as argument separators. Format CTR/CVR as percentages, costs as currency, and ROAS as a ratio or percentage with a clear label.

Do not convert divide-by-zero or missing joins to zero. `N/A` means undefined or missing; zero implies an observed value. Check unmatched IDs, duplicate map keys, numeric types, date parsing, time zones, and missing values before reporting.

A pivot table can sum spend, clicks, and conversions. Calculate CPC and CPA from those totals outside the pivot or through correct calculated measures. Never average row-level CPAs to get overall CPA.

<a id="section-7"></a>

## Comparison traps

| Trap | Better approach |
| --- | --- |
| Averaging campaign CPA values | Total spend divided by total comparable conversions. |
| Comparing a three-day cohort with a 30-day cohort | Compare cohorts at equal age and state maturation rules. |
| Adding native Google and imported GA4 versions of the same FTD | Choose an approved canonical outcome and verify deduplication. |
| Summing lifetime unique users from daily rows | Recalculate distinct users at the requested reporting grain. |
| Mixing USD and CAD | Convert using an approved FX source and date convention. |
| Calling a lift from 10% to 12% a two-percent increase | It is two percentage points, or 20% relative lift. |
| Using deposit value for revenue ROAS | Label deposit-based measures explicitly; obtain approved revenue/contribution values. |
| Summing SKAN and MMP installs | Use a reconciled view with documented overlap handling. |
| Treating recent missing revenue as zero lifetime value | Label incomplete cohorts and respect reporting delay. |
| Scaling only because brand CPA is low | Examine saturation, cannibalization, incrementality, and non-brand economics. |

Practise with [the exercises](practice/01-exercises.md).

## References

[4]: https://support.google.com/google-ads/answer/11461796?hl=en "Google Ads primary and secondary conversion actions"
[10]: https://www.gamblingcommission.gov.uk/guidance/regulatory-returns-guidance/rr-guidance-how-to-calculate-your-gross-gambling-yield-ggy "Gambling Commission regulatory returns and GGY definition"
[19]: https://ads.apple.com/app-store/help-glossary "Apple Ads glossary"
