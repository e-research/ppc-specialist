# Measurement and analytics terminology

[Language selection](../../README.md) · [English index](../README.md) · [Русская версия](../../ru/glossary/03-measurement-and-analytics.md) · [Abbreviations](../glossary/00-abbreviations.md)

<details>
<summary>Chapter contents</summary>

- [Events and web tracking](#section-1)
- [Campaign identifiers and journeys](#section-2)
- [Attribution and mobile privacy](#section-3)
- [Data work, testing, and reporting](#section-4)

</details>

<details>
<summary>Abbreviations used in this chapter</summary>

| Abbreviation | English expansion |
| --- | --- |
| A/B | A/B test |
| AAK | AdAttributionKit |
| API | Application programming interface |
| ATT | App Tracking Transparency |
| BI | Business intelligence |
| CMP | Consent management platform |
| FTD | First-time depositor / first-time deposit |
| GA4 | Google Analytics 4 |
| GCLID | Google click identifier |
| GTM | Google Tag Manager |
| ID | Identifier |
| IDFA | Identifier for advertisers |
| MMP | Mobile measurement partner |
| MSCLKID | Microsoft click identifier |
| PII | Personally identifiable information |
| ROAS | Return on ad spend |
| S2S | Server to server |
| SDK | Software development kit |
| SKAN | SKAdNetwork |
| URL | Uniform resource locator |
| UTM | Urchin Tracking Module |

</details>

A campaign report is only useful when the team agrees on the event, counting rule, attribution scope, and time window. Learn those definitions before comparing totals across systems.

<a id="section-1"></a>

## Events and web tracking

| Term | Plain meaning | Practical use or trap |
| --- | --- | --- |
| Event | A recorded action or state change. | A deposit-button click differs from a settled deposit. |
| Event parameter | A field describing an event. | Currency, event ID, and transaction status need documented meanings. |
| GA4 — Google Analytics 4 | Google’s event-based analytics product for websites and apps. | Behavioral reporting and ad-platform reporting answer different questions. |
| Key event — GA4 | An event marked as particularly important to the business. | The current GA4 term for important behavioral events. |
| Conversion | A defined outcome used to measure advertising performance. | Google Ads conversions can be created from Analytics events/key events. |
| Primary conversion action — Google Ads | An action normally used for bidding and the Conversions column when its standard goal is selected. | Inspect the actual campaign goals. |
| Secondary conversion action — Google Ads | An action normally used for observation and All conversions. | A secondary action inside a custom goal can still be used for bidding. |
| Conversion goal | A grouping of actions and configuration governing optimization/reporting. | An account default may differ from a campaign-specific goal. |
| Micro-conversion | An intermediate action such as opening a form. | Useful for diagnosis; often too shallow to represent business success. |
| Macro-conversion | A substantive outcome such as an eligible first deposit. | It may arrive later and at lower volume. |
| GTM — Google Tag Manager | A tool for managing supported tracking tags. | A published tag is not proof that its business logic is correct. |
| Tag / pixel | Code or a request that records or transmits an event. | Check when it fires and what data it sends. |
| Data layer | A structured interface providing website data to tracking code. | Use an agreed schema, not fragile guesses from page text. |
| SDK — software development kit | Code libraries integrated into an app. | Mobile events often depend on SDK version and implementation. |
| API | A defined interface for systems to exchange data or commands. | Access scope, rate limits, and sensitive fields matter. |
| S2S — server to server | Data sent directly between backend systems. | Server-side tracking does not remove consent or policy obligations. |
| Event ID / transaction ID | An identifier for an event or transaction. | Used to match records and prevent duplicate processing. |
| Deduplication | Counting the same underlying action once under an agreed key. | Frontend and backend notifications can describe the same deposit. |
| Source of truth | The agreed system of record for a particular question. | Backend ledger for settled payments; platform for billed media spend; agreed BI model for cohorts. |

Google distinguishes events, key events, and advertising conversions. Google also documents the primary/secondary exception for custom goals. These distinctions are essential when checking what a campaign actually optimizes. [2] [4]

<a id="section-2"></a>

## Campaign identifiers and journeys

| Term | Plain meaning | Practical use or trap |
| --- | --- | --- |
| UTM parameters | URL fields labeling marketing traffic. | They describe the link’s source; they do not prove a settled acquisition. |
| `utm_source` | The referring source/platform. | Use a consistent value such as `google`. |
| `utm_medium` | The marketing medium. | A team might standardize paid search as `cpc`. |
| `utm_campaign` / `utm_id` | Human-readable campaign label / campaign ID. | Stable IDs survive name changes more reliably. |
| `utm_content` / `utm_term` | Creative discriminator / paid keyword field. | Never insert emails, names, or player IDs. |
| Auto-tagging | Platform-generated click metadata added for measurement. | Preserve approved parameters through redirects and consent handling. |
| GCLID | Google click identifier used in supported measurement integrations. | Keep real identifiers in approved systems, not a public repository. |
| MSCLKID | Microsoft click identifier used in supported measurement integrations. | Validate the actual account setup; do not fabricate an identifier. |
| Redirect | A step sending the browser to another destination. | Can lose parameters, break consent behavior, or change jurisdictional content. |
| Deep link | A link opening a specific screen or route inside an installed app. | Test destination, logged-in state, and eligibility checks. |
| Deferred deep link | A mechanism restoring intended destination context after installation. | Support depends on the platform, implementation, and privacy constraints. |
| Session | A grouping of user activity under analytics rules. | A click is not the same unit as a session or unique user. |
| User identity | The method used to relate activity to a person/account/device. | Cross-device joins require approved privacy and identity rules. |

UTM values are case sensitive. Use a documented naming convention to avoid splitting one source into several rows. [3]

<a id="section-3"></a>

## Attribution and mobile privacy

| Term | Plain meaning | Practical use or trap |
| --- | --- | --- |
| Attribution | Assigning credit for an outcome to marketing interactions under a rule/model. | Credit is not proof that the ad caused the outcome. |
| Attribution window | How long after an eligible interaction an outcome can receive credit. | Different windows produce different totals. |
| Click-through attribution | Credit following a click/tap. | Compare with the same interaction and window. |
| View-through attribution | Credit after an impression without a qualifying click. | Do not mix it silently with click-only results. |
| Last-click attribution | Assigning credit to the last eligible click under the chosen rules. | It can favor channels near the end of a journey. |
| Data-driven attribution | Model-based allocation of credit using observed data. | Still different from a controlled causal experiment. |
| MMP — mobile measurement partner | A vendor helping measure mobile acquisition and post-install activity. | AppsFlyer and Adjust are examples of MMP tools. |
| Install | A platform-specific acquisition measure, often inferred from a first app launch or attributed download. | App Store downloads, platform installs, and MMP first opens need not agree. |
| First open | The first observed app launch under the tool’s rules. | Not necessarily a new person or first-ever brand relationship. |
| Reinstall / redownload | Installation of an app previously installed or downloaded. | Do not assume every install is a new customer. |
| Post-install event | A measured action after installation. | Registration, verification, and eligible FTD have different value and timing. |
| Postback | A system message reporting attribution or an event. | Delivery can be delayed, retried, rejected, or duplicated. |
| ATT — App Tracking Transparency | Apple’s permission framework for tracking across other companies’ apps/sites and IDFA access. | It is not a general permission to send any data to any vendor. |
| IDFA | Apple’s advertising identifier, subject to permission requirements. | Another identifier or hashed email is not a consent bypass. |
| SKAN — SKAdNetwork | Apple’s privacy-preserving app attribution system using limited postbacks. | Aggregated reports do not contain ordinary user-level attribution IDs. |
| AdAttributionKit / AAK | Apple attribution technology building on SKAN functionality, including supported install and re-engagement measurement. | Check OS, network, SDK, and MMP support for the actual campaign. |
| Conversion value — SKAN/AAK | An encoded signal of early user activity/value. | Different from the money-valued conversion field in an ad-platform ROAS calculation. |
| Privacy threshold / crowd anonymity | Rules limiting detail when disclosure could identify users. | A null value may mean withheld detail, not zero revenue. |
| Modeled data | An estimate filling or interpreting measurement gaps. | Label observed versus modeled values in reporting. |
| Consent management platform / CMP | Tooling for collecting and enforcing applicable consent choices. | A banner display is not proof that every vendor respects the choice. |
| PII — personally identifiable information | Information capable of identifying a person under the applicable definition. | Do not put names, emails, phone numbers, or identity documents into ordinary Analytics payloads or UTMs. |
| Fingerprinting | Deriving an identity from device/browser characteristics. | Apple prohibits using it to identify users; do not propose it as an ATT workaround. |

Apple requires ATT permission for covered tracking and prohibits substituting other identifiers to bypass it. Privacy-preserving AAK attribution itself does not require ATT, but other tracking in the same app still may. AppsFlyer documents delayed, aggregated SKAN postbacks and privacy-limited fields. [6] [7] [8]

Google’s Analytics policies prohibit sending data it can recognize as PII. Audit event parameters, URLs, page titles, and user-entered fields; do not rely on a cleanup setting alone. [5]

<a id="section-4"></a>

## Data work, testing, and reporting

| Term | Plain meaning | Practical use or trap |
| --- | --- | --- |
| BI — business intelligence | Systems and analysis turning operational data into business reporting. | Ask for a metric definition and its owner, not just a chart. |
| Dimension | A grouping field such as campaign, device, market, or acquisition week. | Filter compatible scopes before comparison. |
| Metric | A numerical measure such as spend or eligible FTDs. | State unit, time basis, and counting rule. |
| Grain | What one row represents. | Campaign-day data cannot be joined to player rows without a valid aggregation plan. |
| Join key | A field used to match records between tables. | Check uniqueness to avoid multiplying spend or revenue. |
| Pivot table | A spreadsheet tool for grouping and aggregating data. | Sum numerators and denominators before calculating rates. |
| `SUMIFS` | A conditional sum over rows meeting specified criteria. | Use compatible ranges and dates. |
| `XLOOKUP` | A lookup returning a value for a matching key. | Duplicate keys and missing matches need explicit handling. |
| `COUNTIFS` | A count of rows meeting criteria. | Counting event rows is not counting unique players. |
| Power Query | Excel tooling for importing and transforming data. | Keep transformations reproducible and check row counts. |
| Dashboard | A recurring view of selected metrics and dimensions. | Show refresh time, definitions, and provisional periods. |
| Anomaly | A result outside expected behavior that needs investigation. | An anomaly is not automatically fraud or a statistically valid effect. |
| A/B test | A controlled comparison of variants under a defined allocation. | Predefine the unit, metric, duration, and guardrails. |
| Holdout | A group not receiving the tested intervention. | Helps estimate incremental impact when properly designed. |
| Incrementality | Outcomes caused by the marketing intervention beyond what would otherwise occur. | Platform-attributed conversions are not an incrementality estimate. |
| Confidence interval | A range expressing estimation uncertainty under a statistical method. | It is not a guarantee about an individual outcome. |
| Statistical power | A test’s ability to detect a specified effect under its design. | Tiny samples may miss useful effects or produce unstable winners. |
| Guardrail metric | A constraint protecting quality, safety, or economics during a test. | Complaints, verification quality, exclusions, and budget are relevant examples. |
| Rollback | Returning to a documented prior setup after an unsafe or unsuccessful change. | Record IDs and settings before changing them. |

Use the [metrics reference](../03-metrics-and-formulas.md) to practise the numerical terms.

## References

[2]: https://support.google.com/analytics/answer/13965727?hl=en "Google Analytics conversions versus key events"
[3]: https://support.google.com/analytics/answer/10917952?hl=en "Google Analytics campaign URL parameters"
[4]: https://support.google.com/google-ads/answer/11461796?hl=en "Google Ads primary and secondary conversion actions"
[5]: https://support.google.com/analytics/answer/6366371?hl=en "Google Analytics guidance on avoiding PII"
[6]: https://developer.apple.com/support/user-privacy-and-data-use/ "Apple user privacy and data use"
[7]: https://developer.apple.com/app-store/ad-attribution/ "Apple measuring ad performance with AdAttributionKit"
[8]: https://support.appsflyer.com/hc/en-us/articles/360011420698-SKAdNetwork-SKAN-solution-guide "AppsFlyer SKAdNetwork solution guide"
