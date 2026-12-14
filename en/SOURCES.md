# Sources and maintenance

[Language selection](../README.md) · [English index](README.md) · [Русская версия](../ru/SOURCES.md) · [Abbreviations](glossary/00-abbreviations.md)

<details>
<summary>Chapter contents</summary>

- [Role and measurement sources](#section-1)
- [Campaign platform sources](#section-2)
- [Policy and regulator sources](#section-3)
- [How to update this pack](#section-4)
- [Keep private material outside the repository](#section-5)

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
| CPT | Cost per tap |
| GGR | Gross gaming revenue |
| GGY | Gross gambling yield |
| IAP | In-app purchase |
| ID | Identifier |
| IDFA | Identifier for advertisers |
| KPI | Key performance indicator |
| MMP | Mobile measurement partner |
| PII | Personally identifiable information |
| SDK | Software development kit |
| SKAN | SKAdNetwork |
| URL | Uniform resource locator |
| US | United States |
| UTM | Urchin Tracking Module |

</details>

Use official product documentation for platform behavior, official policy pages for advertising eligibility, regulators for jurisdiction-specific standards. Use the employer’s approved internal definitions for business metrics and live operating decisions.

**Prepared by:** Manus AI. **Sources checked:** 14 December 2026. Training examples and proposed procedures are original educational material, not any employer’s internal documents.

<a id="section-1"></a>

## Role and measurement sources

Citation IDs are stable across the pack. Each chapter defines the IDs it uses in its own References section.

| ID | Source | What it supports |
| --- | --- | --- |
| 2 | [Google Analytics: conversions versus key events](https://support.google.com/analytics/answer/13965727?hl=en) | Current event/key-event/conversion terminology and reporting distinctions |
| 3 | [Google Analytics: campaign URL parameters](https://support.google.com/analytics/answer/10917952?hl=en) | UTM field meanings, case sensitivity, consistent tagging |
| 4 | [Google Ads: primary and secondary conversion actions](https://support.google.com/google-ads/answer/11461796?hl=en) | Bidding/reporting use and the custom-goal exception |
| 5 | [Google Analytics: avoiding PII](https://support.google.com/analytics/answer/6366371?hl=en) | Personal information risks in URLs, titles, parameters, and Analytics collection |
| 6 | [Apple: user privacy and data use](https://developer.apple.com/support/user-privacy-and-data-use/) | ATT, IDFA, cross-company tracking, substitute identifiers, fingerprinting |
| 7 | [Apple: measuring performance with AdAttributionKit](https://developer.apple.com/app-store/ad-attribution/) | Privacy-preserving attribution, postbacks, conditional fields, relation to SKAN |
| 8 | [AppsFlyer: SKAdNetwork solution guide](https://support.appsflyer.com/hc/en-us/articles/360011420698-SKAdNetwork-SKAN-solution-guide) | Aggregated SKAN measurement, delays, conversion values, privacy constraints |
| 9 | [Google Ads: invalid traffic](https://support.google.com/google-ads/answer/11182074?hl=en) | Filtering, invalid-click reporting, billing adjustments, weak fraud indicators |
| 10 | [Gambling Commission: regulatory returns and GGY](https://www.gamblingcommission.gov.uk/guidance/regulatory-returns-guidance/rr-guidance-how-to-calculate-your-gross-gambling-yield-ggy) | Great Britain-specific yield definition and explicit distinction from GGR |

The British regulatory source is used to teach metric-definition discipline. It is not a source of US or Canadian legal requirements. The AppsFlyer source describes that vendor’s solution; actual Adjust or other MMP setup needs its own current documentation.

<a id="section-2"></a>

## Campaign platform sources

| ID | Source | What it supports |
| --- | --- | --- |
| 11 | [Google Ads: keyword matching options](https://support.google.com/google-ads/answer/7478529?hl=en) | Meaning-based broad/phrase/exact matching and separate negative behavior |
| 12 | [Google Ads: account structure guidance](https://support.google.com/google-ads/answer/14752782?hl=en) | Themed groups and modern structure guidance |
| 13 | [Google Ads: Quality Score](https://support.google.com/google-ads/answer/6167118?hl=en) | 1–10 diagnostic; not an auction input or KPI |
| 14 | [Google Ads: Smart Bidding](https://support.google.com/google-ads/answer/7065882?hl=en) | Auction-time conversion/value bidding and strategy concepts |
| 15 | [Google Ads: App campaigns](https://support.google.com/google-ads/answer/6247380?hl=en) | Current naming and app campaign categories |
| 16 | [Apple Ads on the App Store](https://ads.apple.com/app-store) | Current Apple Ads naming and App Store placements |
| 17 | [Apple Ads: keyword match types](https://ads.apple.com/app-store/help/keywords/0059-understand-keyword-match-types) | Broad/exact keywords and platform-specific negative rules |
| 18 | [Apple Ads: Search Match](https://ads.apple.com/app-store/help/campaigns/0006-understand-search-match) | Automatic matching and relevant signals |
| 19 | [Apple Ads glossary](https://ads.apple.com/app-store/help-glossary) | CPT, CPA, tap-through/total scope distinctions |
| 20 | [Microsoft Advertising: Search campaign setup](https://help.ads.microsoft.com/apex/index/3/en/51033) | Search structure and support for importing Google campaigns |
| 29 | [Apple Ads: campaign structure](https://ads.apple.com/app-store/best-practices/campaign-structure) | Brand, Category, Competitor, and Discovery framework |

Microsoft import support is verified here; no claim is made that all Google settings map identically. Always inspect the current import documentation and resulting campaign.

<a id="section-3"></a>

## Policy and regulator sources

| ID | Source | What it supports |
| --- | --- | --- |
| 21 | [Google Ads: Gambling and games](https://support.google.com/adspolicy/answer/15132179?hl=en) | Restricted-category certification, local permissions, minors, social-casino distinctions |
| 22 | [Microsoft Advertising: gambling application](https://about.ads.microsoft.com/en/forms/policies/gambling-and-contests-advertising-program-participation-form) | Preapproval, separate markets, license/affiliate evidence, state limitations |
| 23 | [Apple App Review Guidelines](https://developer.apple.com/app-store/review/guidelines/) | Section 5.3 real-money gaming licensing, georestriction, free distribution, IAP restrictions |
| 24 | [Apple Advertising Policies](https://ads.apple.com/policies) | Gambling advertising approval, adults-only delivery, permitted placements/regions |
| 26 | [AGCO: Internet Gaming advertising standards](https://www.agco.ca/en/book/export/html/245361) | Ontario Standards 2.03–2.05 on audiences, misleading claims, inducements, athlete/celebrity use |
| 27 | [Google Ads: advanced location options](https://support.google.com/google-ads/answer/1722038?hl=en) | Presence versus interest and imperfect location signals |
| 28 | [AGCO: Responsible Gambling standards](https://www.agco.ca/en/book/export/html/245411) | Ontario player-support, limits, self-exclusion, and marketing protections |

Ontario examples illustrate specific rules trainees should recognize. They do not substitute for a current market-by-market approval process. The pack intentionally does not provide an all-state/all-province permission table, universal legal age, or universal helpline.

<a id="section-4"></a>

## How to update this pack

Before operational use, recheck policy sources for the exact campaign. Review platform naming and behavior when an interface or documentation changes. Review training priorities when the role scope or employer expectations change.

| Trigger | What to update | Review owner to assign |
| --- | --- | --- |
| Role or training requirements change | Role map and learning priorities | Training lead |
| Platform changes match/bid/goal behavior | Search glossary, search playbook, exercise answers | Platform owner |
| iOS, SDK, MMP, or network changes | Measurement glossary and app playbook | Mobile/measurement owner |
| Gambling policy or local rule changes | Compliance playbook and launch checklist | Compliance/legal owner |
| BI/Finance changes metric definitions | Metrics, reports, event contracts, and practice explanations | BI/Finance owner |
| Internal procedure replaces a proposed template | Relevant template and links | Operational owner |

Record the source URL, date checked, affected files, reason, and reviewer in the repository’s normal change history. Do not mark a whole pack “current” after checking only one policy page.

<a id="section-5"></a>

## Keep private material outside the repository

The pack contains no employer account access, credentials, actual player records, internal budgets, or real performance exports. Keep it that way if the future repository is public. Link to approved restricted systems from internal copies rather than publishing confidential evidence.

Obtain an appropriate license decision from the repository owner before adding a public reuse license. Third-party documentation is linked rather than copied in full.
