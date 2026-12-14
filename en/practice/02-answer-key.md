# Answer key and assessment guide

[Language selection](../../README.md) · [English index](../README.md) · [Русская версия](../../ru/practice/02-answer-key.md) · [Abbreviations](../glossary/00-abbreviations.md)

<details>
<summary>Chapter contents</summary>

- [Exercise 1 — terminology](#section-1)
- [Exercise 2 — funnel arithmetic](#section-2)
- [Exercise 3 — weighted metrics](#section-3)
- [Exercise 4 — pacing](#section-4)
- [Exercise 5 — query review](#section-5)
- [Exercise 6 — conversion configuration](#section-6)
- [Exercise 7 — attribution reconciliation](#section-7)
- [Exercise 8 — compliance decisions](#section-8)
- [Exercise 9 — app acquisition](#section-9)
- [Exercise 10 — privacy and attribution](#section-10)
- [Exercise 11 — testing and joining](#section-11)
- [Exercise 12 — work sample and interview reasoning](#section-12)
- [Suggested pass rule](#section-13)

</details>

<details>
<summary>Abbreviations used in this chapter</summary>

| Abbreviation | English expansion |
| --- | --- |
| AGCO | Alcohol and Gaming Commission of Ontario |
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
| N/A | Not applicable / not available |
| NGR | Net gaming revenue |
| PII | Personally identifiable information |
| QA | Quality assurance |
| RG | Responsible gambling |
| ROAS | Return on ad spend |
| ROI | Return on investment |
| SKAN | SKAdNetwork |
| US | United States |
| USD | United States dollar |
| UTM | Urchin Tracking Module |

</details>

Correct arithmetic is necessary, but the trainee must also explain the event, population, time basis, and permission behind a campaign decision. The scenarios below are educational examples, not employer hiring criteria.

<a id="section-1"></a>

## Exercise 1 — terminology

1. A keyword is advertiser targeting input; a search term is what the person actually entered. Match rules connect them.
2. Google exact match can include the same meaning or intent, so literal wording can differ. [11]
3. An event records an action. A GA4 key event marks a business-important event. An advertising conversion is configured for campaign measurement and potentially optimization; Google supports creating it from Analytics events/key events. [2]
4. Secondary actions are normally observational, but actions in a custom goal can be used for bidding regardless of the primary/secondary label. Check the actual selected campaign goal. [4]
5. A deposit funds a wallet; a stake commits money to play. GGR commonly reflects stakes less payouts under the product definition. NGR applies the agreed deduction bridge. None is automatically net profit.
6. A cohort shares an entry condition, such as acquisition week. A young cohort has had less time to generate deposits, retention events, or value.
7. A license/authorization comes from the applicable authority. Platform certification permits specified advertising under platform policy. One does not replace the other. [21]
8. Apple CPA can refer to attributed installs under a specified reporting scope. BI CPA-FTD uses eligible unique first depositors, a different outcome. [19]

<a id="section-2"></a>

## Exercise 2 — funnel arithmetic

| Metric | Calculation | Answer |
| --- | --- | ---: |
| CTR | 6,000 ÷ 240,000 | 2.5% |
| CPC | 12,000 ÷ 6,000 | USD 2.00 |
| CPM | 12,000 ÷ 240,000 × 1,000 | USD 50.00 |
| Click-to-registration CVR | 600 ÷ 6,000 | 10% |
| Registration CPA | 12,000 ÷ 600 | USD 20.00 |
| Click-to-FTD CVR | 120 ÷ 6,000 | 2% |
| CPA-FTD | 12,000 ÷ 120 | USD 100.00 |
| Registration-to-FTD | 120 ÷ 600 | 20% |
| NGR-based ROAS | 18,000 ÷ 12,000 | 1.5×, or 150% |
| Contribution after media | 15,000 − 12,000 | USD 3,000 |
| Net contribution return relative to media | 3,000 ÷ 12,000 | 25% |

ROAS divides attributed value by media cost. It does not subtract every business cost. The narrower contribution-return figure uses the stated contribution definition and is not full company ROI or profit margin.

<a id="section-3"></a>

## Exercise 3 — weighted metrics

| Metric | Campaign A | Campaign B | Combined |
| --- | ---: | ---: | ---: |
| CPC | USD 10.00 | USD 2.00 | USD 2.73 |
| CPA-FTD | USD 200.00 | USD 80.00 | USD 100.00 |

Combined CPC is USD 3,000 divided by 1,100 clicks. Combined CPA is USD 3,000 divided by 30 eligible FTDs.

The simple CPA average is USD 140, which assigns equal weight to campaigns with different conversion volumes. Use total spend divided by total comparable conversions.

With positive spend and zero conversions, CPA is undefined for that scope. Show `N/A — zero eligible conversions`, plus spend and the zero count. Do not show a zero CPA.

<a id="section-4"></a>

## Exercise 4 — pacing

Budget used is 40%. Time elapsed is 33.33%. The linear forecast is USD 36,000. The remaining budget is USD 18,000, equivalent to an average USD 900 across the remaining 20 days.

A suitable note:

> Spend is ahead of a straight-line schedule, and the current run rate projects USD 36,000 against the USD 30,000 budget. I will check scheduled demand, changes, conversion delay, and current qualified-acquisition quality before proposing an adjustment. Please confirm the approved pacing plan and who can authorize budget changes.

The remaining daily allowance is a planning figure, not an instruction to change each campaign’s platform budget.

<a id="section-5"></a>

## Exercise 5 — query review

| Query | Good answer |
| --- | --- |
| `examplebrand app` | Keep for brand-intent review; separate acquisition from existing-user navigation. |
| `sportsbook jobs` | Exclude from player-acquisition scope because the intent is employment. |
| `examplebrand password reset` | Route or exclude according to the support/brand strategy; do not count it as prospecting demand. |
| `licensed sportsbook app` | Review product, claims, market, and destination fit before inclusion. |
| `gambling help self exclusion` | Prevent acquisition messaging and involve player-protection owners; do not treat help-seeking as a sales opportunity. |
| Competitor brand | Investigate platform, trademark, local, creative, and commercial conditions; neither automatically permitted nor automatically a useful target. |

Adding `sportsbook` as a broad negative to remove `sportsbook jobs` could suppress the core product. Use a justified exclusion scope and the platform’s actual negative-match behavior.

<a id="section-6"></a>

## Exercise 6 — conversion configuration

Inspect the campaign’s actual standard or custom goals, action IDs, counting method, event triggers, event IDs, data sources, deduplication, and reporting windows. Confirm whether both tags describe the same underlying FTD.

If registration and FTD are both counted as equal conversion outcomes, a conversion-count strategy can favor the more frequent shallow event. A person can also contribute multiple funnel steps, so the conversion count is not automatically a unique-player count.

Choose the business-approved objective and canonical event design with BI/Engineering and the account owner. Keep useful diagnostic events without accidentally making them the objective. A secondary label alone does not guarantee non-use in bidding when a custom goal includes it. [4]

Do not change goals abruptly in a live account as a classroom exercise. Record the current setup, expected effect, approval, and validation plan.

<a id="section-7"></a>

## Exercise 7 — attribution reconciliation

You cannot classify the difference as fraud or lost tracking from the three totals. Start by asking:

1. Do all systems count the same event and unique population?
2. Are the date range, time zone, interaction date, and conversion date aligned?
3. Are click/view windows, reinstall rules, and attribution models the same?
4. Do reversals, failed payments, verification conditions, and test exclusions differ?
5. Are privacy-limited reporting, consent effects, modeled data, or refresh delays involved?

Use the platform/billing records for media cost, the payment/backend system for settled payment success, and the approved BI definition for business-qualified acquisition cohorts. There need not be one universally correct number for every question.

<a id="section-8"></a>

## Exercise 8 — compliance decisions

| Draft | Answer and owner |
| --- | --- |
| Public Ontario deposit bonus ad | Block and escalate to Compliance: public inducement rules include targeted/algorithmic advertising. [26] |
| Entire US based on one state license | Block and escalate: permission is market/product-specific; get exact legal and platform scope. |
| Social casino with value prizes | Block and escalate product classification: Google social casino excludes an opportunity to win value. [21] |
| Google import without Microsoft review | Block and escalate to the platform/account owner and Compliance: Microsoft approval is separate. [22] |
| App Store listing assumed to permit every Apple placement | Block and escalate: distribution approval and ad-placement policy are separate. [23] [24] |
| Deliberate self-excluded targeting | Block and escalate to player-protection/Compliance owners; do not reactivate excluded people. [26] [28] |
| Neutral app-features draft | Not automatically launchable. Check accuracy, market, product, approvals, destination, disclosures, RG wording, and audience controls. |

<a id="section-9"></a>

## Exercise 9 — app acquisition

| Metric | App A | App B |
| --- | ---: | ---: |
| CPI | USD 2.00 | USD 4.00 |
| Install-to-FTD rate | 5% | 16% |
| CPA-FTD | USD 40.00 | USD 25.00 |

App B is cheaper per eligible FTD in this exercise despite its higher CPI. Before shifting budget, inspect contribution/LTV, retention, spend capacity, attribution comparability, uncertainty, saturation, and player-protection quality. The arithmetic does not establish which campaign scales safely or profitably.

<a id="section-10"></a>

## Exercise 10 — privacy and attribution

1. **Hashed email after ATT denial:** Apple does not allow an alternative identifier to bypass covered tracking permission. Refer the design to privacy/Engineering; use approved measurement approaches. [6]
2. **Null equals zero:** Privacy thresholds can withhold conversion values. Report the limitation rather than inventing a user-level zero. [7] [8]
3. **Sum attribution views:** The views can overlap. Use the approved reconciled measurement view and documented deduplication.
4. **Email in UTM:** This exposes personal data in URLs and Analytics. Keep PII out and ask BI for an approved, minimized measurement design. [5]
5. **Server-side exemption:** Data collection location does not erase consent, platform, or data-sharing requirements. Have privacy/Engineering review the actual flow.

<a id="section-11"></a>

## Exercise 11 — testing and joining

The CVR change is **two percentage points**. Relative lift is **20%**.

Do not declare a business winner. One day, immature FTD outcomes, unclear sampling, and weaker verification quality do not support that decision. Plan around a meaningful qualified-acquisition metric or contribution measure. Use a verification-quality/player-protection guardrail and a stop condition for policy failure, technical breakage, or approved-budget breach.

A predeclared sample/duration and suitable statistical review help distinguish real effects from noise. If randomization is invalid, describe the result as exploratory.

The join repeats the campaign-day spend on each matching player row. Summing it multiplies spend. Aggregate the player data to the same campaign-day grain before a one-to-one join, or keep spend in a separate fact table with correctly designed measures. Reconcile spend before and after the transformation and check key uniqueness.

<a id="section-12"></a>

## Exercise 12 — work sample and interview reasoning

A good brief uses explicit placeholders for missing licenses, approvals, targets, and internal definitions. It is marked blocked, not filled with invented approvals. The QA sheet identifies the responsible sign-off owners.

| Interview topic | What a strong answer covers |
| --- | --- |
| CPA rose yesterday | Conversion lag, tracking, mix, releases, competition, budget/change history, and matched periods before bidding changes. |
| Google versus BI | Different questions, event definitions, counting, attribution, dates, and qualification; build a reconciliation rather than picking the larger total. |
| All budget to brand | Existing demand, saturation, cannibalization, incrementality, and limited volume; do not assume low attributed CPA proves incremental growth. |
| CRM and retention | Shared cohort definitions, consent, suppression, eligible activity, quality, and player protection; no vulnerability targeting. |
| Platform approves, local permission unclear | No launch until local authorization is confirmed; platform policy approval is not a gambling license. |
| AI drafting | Approved tools/data, no player exports or secrets, fact checking, compliant claims, final human review, version control. |

<a id="section-13"></a>

## Suggested pass rule

All safety, permission, and privacy blockers must be identified. All arithmetic should be correct after review, with a clear explanation of denominators. A trainee should be able to reproduce one campaign draft, one reconciliation request, and one useful report without inventing business facts.

## References

[2]: https://support.google.com/analytics/answer/13965727?hl=en "Google Analytics conversions versus key events"
[4]: https://support.google.com/google-ads/answer/11461796?hl=en "Google Ads primary and secondary conversion actions"
[5]: https://support.google.com/analytics/answer/6366371?hl=en "Google Analytics guidance on avoiding PII"
[6]: https://developer.apple.com/support/user-privacy-and-data-use/ "Apple user privacy and data use"
[7]: https://developer.apple.com/app-store/ad-attribution/ "Apple measuring ad performance with AdAttributionKit"
[8]: https://support.appsflyer.com/hc/en-us/articles/360011420698-SKAdNetwork-SKAN-solution-guide "AppsFlyer SKAdNetwork solution guide"
[11]: https://support.google.com/google-ads/answer/7478529?hl=en "Google Ads keyword matching options"
[19]: https://ads.apple.com/app-store/help-glossary "Apple Ads glossary"
[21]: https://support.google.com/adspolicy/answer/15132179?hl=en "Google Ads Gambling and games policy"
[22]: https://about.ads.microsoft.com/en/forms/policies/gambling-and-contests-advertising-program-participation-form "Microsoft Advertising gambling and contests application"
[23]: https://developer.apple.com/app-store/review/guidelines/ "Apple App Review Guidelines"
[24]: https://ads.apple.com/policies "Apple Advertising Policies"
[26]: https://www.agco.ca/en/book/export/html/245361 "AGCO Internet Gaming advertising standards"
[28]: https://www.agco.ca/en/book/export/html/245411 "AGCO Responsible Gambling standards"
