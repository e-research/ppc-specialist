# App acquisition and tracking

[Language selection](../../README.md) · [English index](../README.md) · [Русская версия](../../ru/playbooks/02-app-acquisition-and-tracking.md) · [Abbreviations](../glossary/00-abbreviations.md)

<details>
<summary>Chapter contents</summary>

- [Follow the complete journey](#section-1)
- [Compare campaign types](#section-2)
- [Apple query discovery](#section-3)
- [Proposed event dictionary](#section-4)
- [Tracking implementation checks](#section-5)
- [iOS privacy and reporting](#section-6)
- [Reconcile platform, MMP, and backend](#section-7)
- [Questions before optimizing for value](#section-8)

</details>

<details>
<summary>Abbreviations used in this chapter</summary>

| Abbreviation | English expansion |
| --- | --- |
| AAK | AdAttributionKit |
| ATT | App Tracking Transparency |
| BI | Business intelligence |
| CPI | Cost per install |
| FTD | First-time depositor / first-time deposit |
| FX | Foreign exchange |
| GA4 | Google Analytics 4 |
| ID | Identifier |
| IDFA | Identifier for advertisers |
| MMP | Mobile measurement partner |
| QA | Quality assurance |
| SDK | Software development kit |
| SKAN | SKAdNetwork |
| UAC | Universal App Campaigns |

</details>

Measure the path beyond installation. A low CPI can still produce expensive eligible first depositors, weak retention, or negative contribution.

<a id="section-1"></a>

## Follow the complete journey

```text
Eligible ad opportunity
→ impression
→ click or tap
→ approved app-store page
→ download/install under the platform definition
→ first app open
→ successful registration
→ required verification and location checks
→ settled first deposit meeting the agreed eligibility rules
→ safe, eligible ongoing activity under a defined retention measure
```

The actual sequence can differ by product. Document the real implementation and the team owning each step. Never make a required safeguard optional to shorten the diagram.

<a id="section-2"></a>

## Compare campaign types

| Platform/setup | What the trainee controls | What needs special attention |
| --- | --- | --- |
| Google App campaigns | Objective, supported event/value inputs, budget/bid settings, assets, language/location controls | Automated distribution; signal quality; campaign-type eligibility; creative combinations |
| Apple Ads Search Results | Supported campaign/bid setup, keywords, negatives, Search Match, approved page/creative options | Tap versus install metrics; query discovery; current placement and country restrictions |
| Web-to-app journey | Approved web destination, supported deep link and fallback route, measurement handoff | Browser/app identity limits, redirects, consent, installed versus not-installed behavior |

Google’s current App campaign categories include installs, engagement, and pre-registration. “UAC” is older wording. Current Apple documentation uses Apple Ads and distinguishes Search Results from other App Store placements. [15] [16]

<a id="section-3"></a>

## Apple query discovery

Learn the difference between a manually targeted keyword and Search Match. Apple Search Match uses signals such as App Store metadata to find relevant queries. Apple documents broad and exact keyword types; its negative rules must be learned separately. [17] [18]

Apple’s campaign-structure guidance describes Brand, Category, Competitor, and Discovery themes. It uses broad/Search Match for discovery and exact negatives to reduce overlap with core campaigns. This is a starting framework, not a requirement to run every theme or a permission to target competitor brands. [29]

Real-money gambling has placement restrictions. A generally available App Store placement is not necessarily allowed for this product. See [the compliance checks](03-compliance-and-player-protection.md). [24]

<a id="section-4"></a>

## Proposed event dictionary

The following names are illustrative internal names, not guaranteed GA4, AppsFlyer, Adjust, or ad-network standard events. Map them to each tool’s supported schema with Engineering and BI. Do not send a backend field externally just because it exists internally.

| Proposed internal event | Reliable trigger | Counting and validation |
| --- | --- | --- |
| `registration_completed` | Backend confirms account creation succeeded | Define unique customer/account rule and exclude test activity. |
| `verification_completed` | Required verification status becomes valid | Define scope; status changes may need a separate audit record. |
| `first_deposit_qualified` | Backend confirms a settled first deposit meeting approved conditions | One qualifying outcome per agreed customer identity; support reversals. |
| `deposit_settled` | A deposit transaction settles | Unique transaction ID; not every transaction is an FTD. |
| `retained_eligible_activity` | An eligible member of the original cohort meets the agreed activity rule | Define event, day/window, exclusions, and reporting horizon. |

Record each event’s owner, schema version, trigger, source, unique key, required parameters, destinations, consent conditions, currency, timestamp/time zone, and retry/reversal behavior.

Do not represent a gambling deposit as an ordinary retail purchase without checking the receiving tool’s event and policy requirements. A revenue value must use the agreed business definition and approved destination.

<a id="section-5"></a>

## Tracking implementation checks

1. **Define the truth.** Confirm which backend record proves the business outcome and which BI model produces eligible unique counts.
2. **Inspect the client.** Check supported SDK versions, event names, parameters, consent states, and release versions with Engineering.
3. **Inspect the server.** Confirm settlement logic, event IDs, retries, failure handling, deduplication, and reversal handling.
4. **Inspect vendor mappings.** Match internal events to MMP and network identifiers. Check event/value sharing is approved and only necessary fields leave the backend.
5. **Inspect bidding use.** Check campaign goals and action settings. Avoid sending both a shallow and deep event as equal-value acquisitions without an approved design.
6. **Test permitted scenarios.** Use QA fixtures or staging transactions, not real wagers. Test success, failure, duplicates, delayed processing, consent denial, and reinstall behavior.
7. **Document the result.** Record expected versus actual output and obtain the responsible owner’s sign-off.

<a id="section-6"></a>

## iOS privacy and reporting

ATT permission is required for covered cross-company tracking and IDFA access. Hashed email, another device identifier, or server-side collection does not bypass this rule. Apple prohibits fingerprinting to identify devices or users. [6]

SKAN and AdAttributionKit provide privacy-preserving attribution with limited signals. Apple’s AAK builds on SKAN functionality and supports relevant install/re-engagement cases. Support varies by operating system, ad network, MMP, SDK, and implementation. Check the actual path used by the campaign instead of assuming every iOS conversion uses the same framework. [7] [8]

| Reporting issue | Explanation | Reporting response |
| --- | --- | --- |
| Delayed postback | Privacy-preserving attribution reports do not necessarily arrive immediately | Label recent data provisional; use agreed maturity windows. |
| Null conversion value | Detail may be withheld by privacy thresholds | Do not replace it with observed zero user value. |
| Limited campaign detail | Privacy frameworks restrict available granularity | Aggregate to a valid level rather than inventing precise targeting conclusions. |
| MMP versus platform discrepancy | Attribution windows, event definitions, models, or timing can differ | Reconcile definitions and dates before diagnosing loss. |
| Overlap between attribution views | A privacy-preserving view and another measurement view may describe the same acquisition | Use the approved reconciled view, not a raw sum. |
| Predicted revenue | A model estimates later value from early activity | Label prediction, horizon, model version, and validation cohort. |

AAK attribution itself does not require an ATT prompt, but other tracking in the app can still require permission. Do not use this distinction to justify unapproved data linking. [7]

<a id="section-7"></a>

## Reconcile platform, MMP, and backend

| System | Useful question | Why totals can differ |
| --- | --- | --- |
| Ad platform | What media delivered, what was billed, and what outcomes it credited? | Platform attribution and reporting rules |
| MMP | Which acquisition source was credited and what post-install events were observed? | Attribution windows, reinstall rules, privacy limitations, partner integrations |
| Backend / payment ledger | Which accounts and transactions actually succeeded? | Settlement, verification, duplicates, refunds, chargebacks |
| BI | Which business-qualified acquisitions and cohort values follow the agreed metric contract? | Eligibility, identity rules, model versions, maturation |
| Finance | What recognized revenue and costs support the commercial decision? | Accounting rules, deductions, settlement, FX, reporting cutoff |

When counts disagree, align app/platform, product, market, date range, time zone, click/installation/conversion date, attribution window, unique-count rule, reinstall treatment, reversals, consent, privacy reporting, and data freshness. Then trace a permitted sample using internal tools.

Do not force all tools to show the same total by changing definitions until they match. Build a reconciliation bridge explaining valid differences and real implementation defects.

<a id="section-8"></a>

## Questions before optimizing for value

Ask BI whether early value predicts later contribution and how that relationship changes across cohorts. Ask Finance which costs are included. Ask Compliance which data may be shared with each network. Ask the platform owner whether the selected goal is technically supported and receiving stable signals.

Avoid a fixed install-to-FTD multiplier, assumed lifetime value, or universal “good CPI.” These must come from the permitted product’s own measured data and approved economics.

## References

[6]: https://developer.apple.com/support/user-privacy-and-data-use/ "Apple user privacy and data use"
[7]: https://developer.apple.com/app-store/ad-attribution/ "Apple measuring ad performance with AdAttributionKit"
[8]: https://support.appsflyer.com/hc/en-us/articles/360011420698-SKAdNetwork-SKAN-solution-guide "AppsFlyer SKAdNetwork solution guide"
[15]: https://support.google.com/google-ads/answer/6247380?hl=en "Google Ads App campaigns"
[16]: https://ads.apple.com/app-store "Apple Ads on the App Store"
[17]: https://ads.apple.com/app-store/help/keywords/0059-understand-keyword-match-types "Apple Ads keyword match types"
[18]: https://ads.apple.com/app-store/help/campaigns/0006-understand-search-match "Apple Ads Search Match"
[24]: https://ads.apple.com/policies "Apple Advertising Policies"
[29]: https://ads.apple.com/app-store/best-practices/campaign-structure "Apple Ads campaign structure best practices"
