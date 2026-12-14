# P5 — Understand app acquisition and privacy-limited reporting

<!-- lesson-navigation -->
[Course index](README.md) · [Category library](../../en/README.md) · [Русская версия](../ru/p5-app-acquisition.md)

[Previous: P4](p4-bidding-and-budget-control.md) · [Next: P6](p6-reporting-and-experiments.md)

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


Prerequisites: P0–P4. Estimated study/practice time: 90–120 minutes. Artifact: an app journey map, a platform comparison, and a measurement checklist.

<a id="lesson-1"></a>

## What you will be able to do

- Map an app acquisition journey from an ad opportunity to an eligible first-time depositor (FTD).
- Explain how Apple Ads and Google App campaigns differ from manual web-search campaigns.
- Distinguish install, `first_open`, registration, and `first_deposit_qualified` events.
- Calculate CPI and CPA-FTD, then identify privacy, measurement, product, and permission blockers.

<a id="lesson-2"></a>

## Key terms

| Term | Plain meaning |
| --- | --- |
| PPC — Pay per click | Advertising commonly bought on a click-based charging model. App acquisition can also buy taps or optimize automated delivery beyond literal clicks. |
| BI — Business intelligence | Systems and analysis used to build agreed cohorts and business reports. |
| Apple Ads | Apple’s current advertising product name. ASA — Apple Search Ads is a legacy name still heard in conversation. Search Results is the App Store search-results placement. |
| Search Match | Apple Ads feature that uses App Store listing signals and other signals to find relevant searches. It is not a manual keyword match type. |
| CPT — Cost per tap | Apple’s cost measure based on taps. Average CPT is spend divided by taps. |
| Google App campaigns | Google’s automated app-promotion campaigns across supported inventory and networks. UAC — Universal App Campaigns is the legacy name. ACi — App campaigns for installs is one current category. |
| CPI — Cost per install | Ad spend divided by installs under the selected platform or measurement definition. The definition must be named. |
| SDK — Software development kit | Code libraries integrated into an app to send events or support measurement. |
| MMP — Mobile measurement partner | A service that helps measure mobile acquisition and post-install events, such as AppsFlyer or Adjust. |
| ATT — App Tracking Transparency | Apple’s permission framework for covered cross-company tracking and IDFA access. |
| IDFA — Identifier for advertisers | Apple’s advertising identifier, subject to permission requirements. |
| SKAN — SKAdNetwork | Apple’s privacy-preserving attribution system with limited postbacks and aggregated reporting. |
| AAK — AdAttributionKit | Apple attribution technology building on SKAN functionality for supported install and re-engagement measurement. |
| IAP — In-app purchase | The App Store purchase mechanism; this lesson discusses its use for gambling credits or currency. |
| FTD — First-time depositor / first-time deposit | A new depositor or the first deposit, depending on the agreed business definition. This lesson uses eligible unique FTD for a settled first deposit meeting approved conditions. |
| CPA-FTD — Cost per acquisition of a first-time depositor | Ad spend divided by eligible unique FTDs. It is different from CPI. |
| PII — Personally identifiable information | Information that can identify a person under the applicable definition. Keep it out of ordinary analytics payloads and URL parameters. |
| RG — Responsible gambling | Player-protection measures and information that support safer participation. |
| QA — Quality assurance | Checks that the journey, events, permissions, and reports work as intended before supervised changes. |
| URL — Uniform resource locator | The address of a resource, such as a page; URL parameters must not contain personal data. |
| ID — Identifier | A key used to distinguish a record, event, or click; use synthetic IDs in exercises. |
| NGR — Net gaming revenue | Gaming revenue after agreed deductions; it is not accounting profit. |
| UTM — Urchin Tracking Module | Campaign-description parameters in a page address; never include personal data. |
| USD — United States dollar | The currency unit used for the fictional calculations in this lesson. |

P5 is a learning stage. It is not an expansion of “Priority.” Technical names such as `first_open`, `registration_completed`, `first_deposit_qualified`, iOS, Android, AppsFlyer, Adjust, and App Store stay unchanged.

<a id="lesson-3"></a>

## Lesson

### 1. Follow the complete app journey

Start with the product path, not with the install number:

```text
eligible ad opportunity
→ impression
→ click or tap
→ approved App Store or Google Play page
→ download/install under the chosen definition
→ first app open (`first_open`)
→ registration
→ verification and location checks
→ settled eligible first deposit
→ retained eligible activity under a defined window
```

An App Store download, a platform install, and an MMP first open may count different things. A reinstall is not automatically a new customer. Registration is an account event. A qualifying FTD is a later business outcome with eligibility, uniqueness, settlement, and reversal rules.

A low CPI can still produce expensive FTDs. A campaign can buy many installs from people who do not register, fail required checks, or never make a qualifying deposit. Name the event and denominator whenever you report a rate or cost.

### 2. Compare Apple Ads with Google App campaigns

Apple Ads Search Results supports controls such as keywords, negative keywords, Search Match, approved page options, and tap-based bids. Copy placement labels exactly as the interface shows them. For this lesson, the allowed real-money gambling placement is Search Results; Search Tab, Today Tab, and Product Page are not allowed under the policy checked for this course. Local permission and Apple approval remain separate requirements.

Apple’s Search Match helps discover queries from App Store metadata and related signals. Do not transfer Google phrase-match rules to Apple. `CPT` is a tap cost, not a cost per eligible depositor.

Google App campaigns distribute assets automatically across supported networks. The trainee supplies the campaign objective, approved event or value inputs, assets, and supported controls. The platform chooses delivery combinations. Do not apply web-search assumptions about manually controlling each keyword or search term. Asset quality, event quality, market settings, and campaign-type eligibility matter.

“UAC” is the older Google name. Use Google App campaigns in current work. ACi, ACe (App campaigns for engagement), and ACPre (App campaigns for pre-registration) describe different objectives; availability and policy eligibility depend on the setup.

### 3. Build a measurement contract before reading a dashboard

A mobile SDK can send app events. An MMP can connect acquisition and post-install events under its attribution rules. A backend can prove that an account or settled transaction exists. BI — Business intelligence can create the agreed cohort. These systems answer different questions.

A useful event dictionary names the trigger, owner, source, unique key, parameters, consent condition, time zone, retry behavior, and reversal handling:

| Event | Evidence and counting rule |
| --- | --- |
| `first_open` | First observed app launch under the selected tool’s definition; document reinstall treatment. |
| `registration_completed` | Backend confirms account creation; count one unique approved account and exclude test activity. |
| `verification_completed` | Required verification status becomes valid; record the status source and timestamp. |
| `first_deposit_qualified` | Backend confirms one settled first deposit meeting approved conditions for one eligible unique customer; handle reversals. |
| `retained_eligible_activity` | An eligible member of the original cohort meets the defined activity rule during the stated window. |

Attribution assigns credit under a rule. It does not prove that the ad caused the outcome. Platform, MMP, and backend counts may differ because of windows, timestamps, reinstall rules, privacy aggregation, consent, delays, duplicates, or definitions. Never add overlapping attribution views to claim a larger user total.

### 4. Work within privacy limits

ATT permission is required for covered cross-company tracking and IDFA access. A hashed email, another device identifier, or server-side collection does not bypass ATT. Fingerprinting is prohibited by Apple as a way to identify devices or users.

SKAN and AAK can provide privacy-preserving attribution with limited signals. Postbacks may be delayed. A null conversion value can mean that detail was withheld by a privacy threshold; it is not an observed zero. Limited campaign detail calls for valid aggregation, not invented precision. Label recent data as provisional and state the maturity window.

AAK attribution itself does not require an ATT prompt. Other covered tracking in the app can still require ATT permission. A SKAN or AAK conversion value is an encoded signal about conversion or value, not necessarily currency or NGR.

ATT is not a general permission to send any data to any vendor. Use an approved consent design. Keep names, emails, phone numbers, identity documents, player-level loss data, real click IDs, and credentials out of public files, ordinary analytics fields, and `utm_*` parameters.

### 5. Check permission and player protection

Before a live app campaign, confirm each layer for the exact product, app, advertiser, market, and placement:

- product classification and local authorization;
- platform certification and permitted country or region;
- app-store distribution, age, location, and product-side eligibility controls;
- approved app metadata, creative, disclosures, RG message, and help resource;
- exclusion controls for self-excluded people and minors;
- consent design and approved event sharing.

Apple requires real-money gaming apps to have required permissions, be geo-restricted to permitted locations, and be free on the App Store. Apple prohibits using the in-app purchase mechanism to buy credits or currency for real-money gaming. This statement concerns that mechanism and gambling credits or currency, not every transaction in every app.

Ad targeting is not wagering geolocation. Selecting a state or province in an ad interface does not prove a person’s age, identity, physical eligibility to wager, consent, or exclusion status. The product and compliance owners must provide those controls. Ontario’s public bonus or inducement restriction is a jurisdiction-specific example, not a universal rule: do not put a public Ontario deposit bonus in an ad without the required review.

<a id="lesson-4"></a>

## Worked example

The fictional app **ExampleBrand** has two acquisition sources. All figures are USD and use the same mature cohort definition. The source names are for teaching only.

| Source | Spend | Installs | Eligible unique FTDs |
| --- | ---: | ---: | ---: |
| North App campaign | 1,440 | 240 | 24 |
| South Apple Ads campaign | 1,200 | 300 | 18 |
| Total | 2,640 | 540 | 42 |

For North, CPI is `1,440 / 240 = $6.00`. Its install-to-FTD rate is `24 / 240 = 10%`. Its CPA-FTD is `1,440 / 24 = $60.00`.

For South, CPI is `1,200 / 300 = $4.00`. Its install-to-FTD rate is `18 / 300 = 6%`. Its CPA-FTD is `1,200 / 18 = $66.67`, rounded to cents.

South has the lower CPI, but North acquires an eligible FTD at the lower cost. The combined CPI is `2,640 / 540 = $4.89`, rounded. The combined CPA-FTD is `2,640 / 42 = $62.86`, rounded. Do not average the two CPIs or two CPA-FTDs when reporting the total. Sum the relevant spend and denominators first.

Before any optimization, the analyst must confirm that “install” means the selected install event, that the 42 FTDs are unique and settled, that the cohort window is mature, and that the two source reports do not overlap. If Apple’s privacy report is delayed or aggregated, mark the recent rows provisional rather than filling missing values with zero.

<a id="lesson-5"></a>

## Practice

Use the worked-example definitions. Do not open an account, download an app, make a deposit, or change a campaign. Submit one paper or local-spreadsheet artifact with a journey map, a comparison table, and a measurement checklist.

1. Draw the ExampleBrand path from ad impression to retained eligible activity. Label where `first_open`, `registration_completed`, and `first_deposit_qualified` occur. Add one owner and one evidence source for each event.
2. Complete this comparison in three sentences per platform: Apple Ads Search Results; Google App campaigns. State one control, one automation or reporting limitation, and one reason web-search keyword assumptions do not transfer directly.
3. Calculate CPI, install-to-FTD rate, and CPA-FTD for a fictional **East** source with spend `$900`, `150` installs, and `9` eligible unique FTDs. Round currency to cents and rates to whole percentages.
4. A report shows platform `100` FTD conversions, MMP `88`, and backend `80` eligible unique FTDs for a conceptually related cohort. Write four investigation checks before changing bidding. State why the counts must not be added.
5. Review these proposed actions: (a) use a hashed email to avoid asking for ATT; (b) treat a null SKAN conversion value as zero; (c) launch in an app-store placement because the app is present in the store; (d) send a public Ontario deposit bonus; (e) wait for product and compliance approval, then use approved Search Results creative. Mark each “proceed,” “block,” or “investigate,” with one reason.
6. Fill this measurement checklist for the fictional `first_deposit_qualified` event. Use the supplied facts: the backend settled-payment record is the source of truth; BI owns the cohort count; `customer_id` is the unique key; transmission requires approved consent coverage and data-sharing approval; a reversed or refunded first deposit is removed; and the player-protection owner maintains self-exclusion and suppression lists. Output one row with these six fields: source of truth, owner, unique key, consent condition, reversal rule, and sharing approval. State separately whether self-exclusion/suppression is checked before acquisition use.

<a id="lesson-6"></a>

## Answers and reasoning

<details>
<summary>Show complete answers and reasoning</summary>

1. One acceptable map is: impression → click/tap → approved store page → install definition → `first_open` (app SDK/MMP, owned by mobile engineering or measurement) → `registration_completed` (backend account record, owned by product/backend) → verification and location controls (backend/compliance evidence) → `first_deposit_qualified` (settled backend ledger, owned by payments/BI) → `retained_eligible_activity` (cohort BI rule, owned by BI/product). The map must keep safeguards in the path.

2. Apple Ads Search Results allows approved keyword and negative-keyword controls, Search Match, and tap-based reporting. Search Match and privacy-limited install reporting mean query discovery and mature attribution need review. Google App campaigns combine approved assets and event/value inputs with automated multi-network delivery, so the trainee does not manually control every search term. A web-search exact or phrase assumption is not a control model for Google App campaigns, and Apple has its own Search Match and match rules.

3. East CPI is `$900 / 150 = $6.00`. Its install-to-FTD rate is `9 / 150 = 6%`. Its CPA-FTD is `$900 / 9 = $100.00`. Installs are the denominator for CPI and the install-to-FTD rate. Eligible unique FTDs are the denominator for CPA-FTD, not deposit-button clicks or all installs.

4. Check eligibility and uniqueness; duplicates, reversals, or test records; timestamp, cohort basis, time zone, and attribution window; and reporting cutoff, postback lag, consent coverage, and privacy aggregation. Also confirm that each system uses the same product and market scope. The three figures may be overlapping views with different definitions, not three populations. Adding them would falsely claim 268 depositors.

5. (a) **Block:** a hashed email is not an ATT bypass. (b) **Block:** null can mean withheld detail, not zero value. (c) **Block:** app availability does not establish placement permission. (d) **Block:** Ontario’s public inducement restriction is a jurisdiction-specific blocker requiring compliance review. (e) **Investigate/proceed only after approval:** the sequence is the safe operational direction, but the exact product, market, app, advertiser, creative, and placement still need evidence of approval. A trainee does not make the live change.

6. A complete checklist row is: source of truth — settled-payment record in the backend; owner — BI for the cohort count, with the backend/payment owner responsible for the source record; unique key — `customer_id`; consent condition — send only where approved consent coverage permits the destination; reversal rule — remove or reverse the event when the first deposit is refunded or reversed; sharing approval — approved data-sharing design for the named vendor and event. Self-exclusion and suppression must be checked before acquisition use. If that control is absent or uncertain, block and escalate rather than optimize.

</details>

<a id="lesson-7"></a>

## Ready to move on

Pass P5 when your artifact meets all conditions below:

- The journey includes store, install definition, `first_open`, registration, verification/location, eligible unique FTD, and retention.
- The platform comparison correctly describes Apple Ads Search Results and Google App campaigns, including current names and the Apple placement restriction taught here.
- The East calculation is correct: `$6.00` CPI, `6%` install-to-FTD, and `$100.00` CPA-FTD.
- The reconciliation answer checks definitions, windows, timing, lag, consent, duplicates, and overlap, and refuses to add 100 + 88 + 80.
- The ATT, fingerprinting, null-value, app-permission, Ontario inducement, and self-exclusion risks are identified as blockers or escalation points.
- The checklist fills all six required fields and explicitly checks self-exclusion and suppression before acquisition use.

This pass prepares you for supervised reporting and QA. It does not authorize a live account, app download, ad launch, budget change, or tracking change.

<a id="lesson-8"></a>

## Optional reference reading

- [App acquisition and tracking](../../en/playbooks/02-app-acquisition-and-tracking.md)
- [Compliance and player protection](../../en/playbooks/03-compliance-and-player-protection.md)
- [Search and platform terminology](../../en/glossary/01-search-and-platforms.md)
- [Measurement and analytics terminology](../../en/glossary/03-measurement-and-analytics.md)
- [Google Ads primary and secondary conversion actions](https://support.google.com/google-ads/answer/11461796?hl=en)
- [Apple Advertising Policies](https://ads.apple.com/policies)
- [Apple App Review Guidelines](https://developer.apple.com/app-store/review/guidelines/)
- [Apple user privacy and data use](https://developer.apple.com/support/user-privacy-and-data-use/)

---

[Previous: P4](p4-bidding-and-budget-control.md) · [Next: P6](p6-reporting-and-experiments.md)
