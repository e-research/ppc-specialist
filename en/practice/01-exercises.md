# Trainee practice exercises

[Language selection](../../README.md) · [English index](../README.md) · [Русская версия](../../ru/practice/01-exercises.md) · [Abbreviations](../glossary/00-abbreviations.md)

<details>
<summary>Chapter contents</summary>

- [Exercise 1 — explain the terms](#section-1)
- [Exercise 2 — calculate the funnel](#section-2)
- [Exercise 3 — aggregate without averaging rates](#section-3)
- [Exercise 4 — budget pacing](#section-4)
- [Exercise 5 — classify queries](#section-5)
- [Exercise 6 — inspect the conversion setup](#section-6)
- [Exercise 7 — reconcile attribution](#section-7)
- [Exercise 8 — find launch blockers](#section-8)
- [Exercise 9 — compare app economics](#section-9)
- [Exercise 10 — privacy and mobile measurement](#section-10)
- [Exercise 11 — assess a test and a data join](#section-11)
- [Exercise 12 — work sample and interview discussion](#section-12)

</details>

<details>
<summary>Abbreviations used in this chapter</summary>

| Abbreviation | English expansion |
| --- | --- |
| AI | Artificial intelligence |
| ATT | App Tracking Transparency |
| BI | Business intelligence |
| CPA | Cost per action / cost per acquisition |
| CPA-FTD | Cost per acquisition of a first-time depositor |
| CPC | Cost per click |
| CPI | Cost per install |
| CPM | Cost per thousand impressions |
| CRM | Customer relationship management |
| CTR | Click-through rate |
| CVR | Conversion rate |
| FTD | First-time depositor / first-time deposit |
| GA4 | Google Analytics 4 |
| GGR | Gross gaming revenue |
| LTV | Lifetime value |
| MMP | Mobile measurement partner |
| NGR | Net gaming revenue |
| QA | Quality assurance |
| ROAS | Return on ad spend |
| ROI | Return on investment |
| SKAN | SKAdNetwork |
| USD | United States dollar |

</details>

Use the glossary and metric reference on the first pass. Repeat the calculation and explanation questions without notes afterward.

All numerical scenarios are invented arithmetic exercises. They are not real campaign data, benchmarks, recommended budgets, or real employer results. No live advertising, gambling, deposits, or personal data are required.

<a id="section-1"></a>

## Exercise 1 — explain the terms

Write one or two sentences per question, with an example where useful.

1. How does a keyword differ from a search term?
2. Why can a Google exact-match keyword match different wording?
3. What is the difference between an event, a GA4 key event, and an advertising conversion?
4. Why does a secondary Google conversion action still need a goal-configuration check?
5. Why are deposits, stakes, GGR, and NGR different?
6. What is a cohort, and why does cohort age matter?
7. What is the difference between platform certification and a gambling license?
8. Why does Apple CPA not necessarily measure a first-time depositor?

<a id="section-2"></a>

## Exercise 2 — calculate the funnel

Assume an aligned, matured acquisition cohort. All money is USD.

| Input | Value |
| --- | ---: |
| Spend | 12,000 |
| Impressions | 240,000 |
| Clicks | 6,000 |
| Unique registrations | 600 |
| Eligible unique FTDs | 120 |
| Attributed NGR under the agreed definition | 18,000 |
| Contribution before media under the agreed definition | 15,000 |

Calculate CTR, CPC, CPM, click-to-registration CVR, registration CPA, click-to-FTD CVR, CPA-FTD, registration-to-FTD rate, NGR-based ROAS, contribution after media, and net contribution return relative to media spend.

Then explain why the ROAS figure is not the same as profit margin or full company ROI.

<a id="section-3"></a>

## Exercise 3 — aggregate without averaging rates

Assume two comparable campaign cohorts in the same currency and period.

| Campaign | Spend | Clicks | Eligible FTDs |
| --- | ---: | ---: | ---: |
| A | 1,000 | 100 | 5 |
| B | 2,000 | 1,000 | 25 |

Calculate each campaign’s CPC and CPA-FTD. Calculate the combined CPC and CPA-FTD. Explain why a simple average of the campaign CPAs is wrong.

What should a report show when spend is positive but eligible FTDs are zero?

<a id="section-4"></a>

## Exercise 4 — budget pacing

An educational campaign group has a USD 30,000 budget across 30 days. It has spent USD 12,000 after 10 completed days.

Calculate the percentage of budget used, elapsed time percentage, linear end-of-month spend forecast, remaining budget, and average remaining daily allowance.

Write a three-sentence note to the account owner. Include what you would check before proposing a budget change.

<a id="section-5"></a>

## Exercise 5 — classify queries

Assume a fictitious approved sportsbook product. The exact market setup still needs compliance approval. Classify each query as keep for review, exclude from acquisition, or investigate. Give the reason and the scope of any proposed exclusion.

| Query | Your decision and reason |
| --- | --- |
| `examplebrand app` | |
| `sportsbook jobs` | |
| `examplebrand password reset` | |
| `licensed sportsbook app` | |
| `gambling help self exclusion` | |
| A competitor brand query | |

Explain why adding every word from an irrelevant query as a broad negative can cause damage.

<a id="section-6"></a>

## Exercise 6 — inspect the conversion setup

A campaign is meant to acquire eligible FTDs. Its standard goal contains primary registration and primary FTD actions. The same FTD may also be sent through a client tag and a backend integration. A teammate says, “Let’s mark the duplicate action secondary; that guarantees it cannot affect bidding.”

List what you need to inspect before making a change. Explain the risks of mixed-depth goals and duplicate outcomes. Include the custom-goal exception.

<a id="section-7"></a>

## Exercise 7 — reconcile attribution

A report shows 140 platform-attributed acquisitions, 110 MMP-attributed acquisitions, and 100 backend eligible unique FTDs. None of the definitions have been aligned yet.

Can you label the difference fraud or lost tracking? Write five questions that must be answered first. State which system you would consult for billed media cost, settled payment success, and the business-qualified cohort metric.

<a id="section-8"></a>

## Exercise 8 — find launch blockers

For each draft, write “block and escalate” or explain the remaining checks. Name the responsible owner.

1. Public Ontario paid-search copy says “Get a deposit bonus today.”
2. A campaign targets the entire United States because the operator has one state license.
3. A social-casino certification is proposed for a product with real-world-value prizes.
4. A Google campaign is imported into Microsoft and scheduled to launch without Microsoft approval review.
5. A gambling app is listed in the App Store, so the team assumes every Apple Ads placement is allowed.
6. A high-LTV campaign is deliberately aimed at self-excluded players.
7. A draft says “Explore ExampleBrand’s app features” and includes no promotion.

<a id="section-9"></a>

## Exercise 9 — compare app economics

Assume comparable, matured app cohorts with the same eligibility and attribution rules. All money is USD.

| Campaign | Spend | Installs | Eligible FTDs |
| --- | ---: | ---: | ---: |
| App A | 2,000 | 1,000 | 50 |
| App B | 2,000 | 500 | 80 |

Calculate CPI, install-to-FTD rate, and CPA-FTD. Which is cheaper at the qualified acquisition step? What additional information is needed before reallocating budget?

<a id="section-10"></a>

## Exercise 10 — privacy and mobile measurement

Explain the problem in each proposal:

1. “ATT was denied, so we can use a hashed email to identify the same user across companies instead.”
2. “SKAN conversion value is null, so that player produced exactly zero revenue.”
3. “Add MMP installs and SKAN installs to get total paid installs.”
4. “Put the player’s email in `utm_content` so BI can find the journey.”
5. “Server-side events mean consent and vendor-sharing rules no longer apply.”

For each, describe the safe next step without proposing an identity workaround.

<a id="section-11"></a>

## Exercise 11 — assess a test and a data join

**Test:** A landing-page comparison shows registration CVR rising from 10% to 12%. The test has run for one day. There is no predeclared sample-size plan, FTD results have not matured, and one variant attracts more registrations but weaker verification quality.

Calculate the percentage-point change and relative lift. Can you declare a business winner? Write a primary metric, a quality guardrail, and a stopping condition for a better test.

**Join:** A campaign-day spend table contains one row for a campaign. An analyst joins it to ten player rows and sums the joined spend column.

What goes wrong? Propose a safe aggregation or join approach and a reconciliation check.

<a id="section-12"></a>

## Exercise 12 — work sample and interview discussion

Prepare a draft [campaign brief and QA checklist](../templates/01-campaign-brief-and-launch-qa.md) for ExampleBrand using placeholders instead of invented approvals. Add a short [weekly report or experiment brief](../templates/02-reporting-and-experiments.md).

Practise answering these interview questions aloud:

1. “CPA rose yesterday. What do you investigate before changing bids?”
2. “Google reports more conversions than BI. Which number is right?”
3. “Brand search has the lowest CPA. Why not move all spend there?”
4. “How would you work with CRM to understand retention without targeting vulnerable players?”
5. “What would you do if the ad platform approved a campaign but local permission was unclear?”
6. “How would you use AI for ad drafting while protecting player data and compliance?”

Use the [answer key](02-answer-key.md) after completing your own responses.
