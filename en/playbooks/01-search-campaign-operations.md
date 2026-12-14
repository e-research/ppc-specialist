# Search campaign operations

[Language selection](../../README.md) · [English index](../README.md) · [Русская версия](../../ru/playbooks/01-search-campaign-operations.md) · [Abbreviations](../glossary/00-abbreviations.md)

<details>
<summary>Chapter contents</summary>

- [1. Establish the brief](#section-1)
- [2. Research keyword intent](#section-2)
- [3. Design the structure](#section-3)
- [4. Choose targeting and negatives](#section-4)
- [5. Draft ads and check the destination](#section-5)
- [6. Select bidding and budget controls](#section-6)
- [7. Launch only after QA](#section-7)
- [Daily and weekly routine](#section-8)
- [Diagnose before optimizing](#section-9)
- [Suspected invalid traffic](#section-10)
- [Microsoft import check](#section-11)

</details>

<details>
<summary>Abbreviations used in this chapter</summary>

| Abbreviation | English expansion |
| --- | --- |
| AI | Artificial intelligence |
| CPA | Cost per action / cost per acquisition |
| CPA-FTD | Cost per acquisition of a first-time depositor |
| CTR | Click-through rate |
| CVR | Conversion rate |
| FTD | First-time depositor / first-time deposit |
| IP | Internet protocol |
| KYC | Know your customer |
| QA | Quality assurance |
| US | United States |

</details>

Build a draft that connects a permitted product, a clear user intent, an approved message, and a measurable business outcome. Launch comes only after the responsible people approve the actual settings and destinations.

<a id="section-1"></a>

## 1. Establish the brief

Copy [the campaign brief](../templates/01-campaign-brief-and-launch-qa.md). Confirm the legal entity, product, brand, exact jurisdiction, platform approval, budget owner, destination, audience eligibility, and player-protection controls.

Choose the conversion and its authoritative definition. For example, a registration objective is not interchangeable with eligible first-depositor acquisition. Agree which signals are sufficiently reliable and available for bidding.

Use the [compliance playbook](03-compliance-and-player-protection.md) before research becomes a live campaign. Do not assume a US/Canada marketing remit means all products are eligible everywhere.

<a id="section-2"></a>

## 2. Research keyword intent

Start with the product, user task, location restrictions, and language. Group candidate queries by intent rather than writing a long undifferentiated word list.

| Intent group | Educational example | Review question |
| --- | --- | --- |
| Brand navigation | `examplebrand app` | Is this acquisition, existing-user navigation, or support? |
| Product/category | `licensed sportsbook app` | Does the permitted product and destination satisfy the query? |
| Comparison/research | `sportsbook app features` | Is the user ready for the chosen conversion? |
| Account support | `examplebrand password reset` | Should support traffic be excluded or handled separately? |
| Employment | `sportsbook jobs` | Is it irrelevant to player acquisition? |
| Safety/help | `gambling help self exclusion` | Prevent acquisition messaging; involve player-protection owners. |

These are query-classification exercises, not recommended keyword lists. Review local rules and platform policy before any use.

Use keyword tools for ideas and approximate demand. Treat their volumes, CPCs, and competition scores as estimates. Actual auction results and qualified acquisitions need campaign evidence.

<a id="section-3"></a>

## 3. Design the structure

Keep separate budgets or campaigns when different jurisdictions, products, approvals, economics, or objectives need control. Separate brand from non-brand in reporting so an efficient brand segment does not hide expensive prospecting.

Within a campaign, group keywords with related intent and matching creative/destination themes. Google currently recommends themed structures rather than treating single-keyword ad groups as a universal default. [12]

A proposed naming convention, not a platform requirement:

```text
<country>-<state_or_province>_<brand>_<product>_<platform>_<objective>_<intent>_<language>
example: ca-on_examplebrand_sports_google_ftd_brand_en
```

The example name does not establish Ontario advertising permission. Keep stable platform IDs alongside names. Avoid names containing player information, unpublished offers, or other confidential data in public examples.

<a id="section-4"></a>

## 4. Choose targeting and negatives

Select match types based on query control, signal quality, and approved reach. Modern Google exact and phrase matching are meaning-based; do not expect literal-only matching. Negative keyword behavior is separate. [11]

Review shared lists and exclusions for accidental conflicts. Add variants deliberately rather than assuming one negative removes every spelling or meaning variation. Log why a term is irrelevant and which scope receives the exclusion.

For a regulated location, check the platform’s presence-versus-interest options with the campaign owner. Google’s location signals are best-effort and not a legal eligibility system. Product-side geolocation remains separate. [27]

Audience targeting, observation, remarketing, and customer-list use must be checked for the product and platform. Availability of an audience tool is not permission to use player data. Never construct high-value audiences from vulnerability, loss-chasing, or exclusion signals.

<a id="section-5"></a>

## 5. Draft ads and check the destination

Write to the user’s task. Use substantiated product information rather than guaranteed wins, financial rescue, loss recovery, or pressure to gamble. Any claim about licensing must accurately describe the relevant entity and jurisdiction.

Check final ad combinations, not only each headline separately. Review dynamic insertion, automated assets, translations, and destination variations. A generator or AI assistant cannot approve gambling claims.

The landing-page check should cover product consistency, mobile rendering, load and error behavior, approved disclosures, responsible-gambling information, current terms, consent behavior, and the full path through registration and verification.

Do not remove age, location, KYC, consent, or player-protection controls to improve CVR. Investigate unnecessary technical friction while preserving required safeguards.

<a id="section-6"></a>

## 6. Select bidding and budget controls

Confirm the selected conversion actions, not just the strategy label. In Google Ads, primary actions are normally biddable only when their standard goal is used; a secondary action in a custom goal can also be used for bidding. [4]

| Strategy family | Useful question before using it | Failure mode |
| --- | --- | --- |
| Click/traffic-oriented automation | Is traffic itself the intended supervised objective? | Cheap clicks can produce no eligible players. |
| Conversion-oriented Smart Bidding | Is the action reliable, commercially meaningful, and recorded with acceptable delay? | Optimizing registrations when the business needs qualified depositors. |
| Value-oriented Smart Bidding | Are value, currency, timing, and reversals trustworthy? | Optimizing deposit amounts or duplicate values as if they were net revenue. |
| Manual control where supported | Why is manual control appropriate for this setup? | Assuming manual bids remove attribution or quality problems. |

Google defines Smart Bidding around auction-time conversion or value optimization. No strategy compensates for invalid business signals. [14]

Record the approved spend envelope, pacing plan, review times, and person authorized to increase budget. Do not teach a universal rule such as “always increase 20%” or a fixed learning-period duration for every account.

<a id="section-7"></a>

## 7. Launch only after QA

Use the [launch checklist](../templates/01-campaign-brief-and-launch-qa.md). A trainee should draft the campaign and capture evidence for review. A supervisor decides whether and when it goes live.

After an approved launch, inspect actual delivery, queries, geography, destination behavior, tracking, and spend. Verify that test or duplicate events are not entering production goals.

<a id="section-8"></a>

## Daily and weekly routine

| Frequency | Check | Expected output |
| --- | --- | --- |
| Daily | Account status, disapprovals, pacing, technical failures, conversion availability | A short exception list with owner and urgency |
| Daily | Out-of-scope geography, unexpected queries, broken destinations, tracking gaps | Controlled mitigation or escalation under account permissions |
| Several times weekly, adjusted to volume | Search terms, negatives, device/network splits, funnel quality | A small justified change list, not indiscriminate daily edits |
| Weekly | Matured CPA-FTD, contribution/value, cohort retention, brand/non-brand mix | A commercial performance explanation |
| Weekly | Experiment status, change history, forecast, cross-team blockers | A documented next action with expected benefit and risk |
| Before material changes | Market permissions, goals, budget, landing-page/offer changes | Fresh approval where required |

Match the comparison period to conversion delay and volume. A daily operational check does not require a daily strategic change.

<a id="section-9"></a>

## Diagnose before optimizing

| Symptom | Check first | Avoid |
| --- | --- | --- |
| Spend suddenly stops | Billing, approval, budget, dates, negatives, targeting, site/app health | Raising bids without finding the blocker |
| Clicks stable, registrations fall | Page release, consent, form/backend health, event firing | Blaming auction competition immediately |
| Registrations stable, FTDs fall | Verification, payment failures, fraud exclusions, delay, source mix | Removing KYC or eligibility checks |
| Platform conversions rise, backend FTDs do not | Duplicate actions, goal change, event definition, attribution scope | Reporting platform conversions as new players |
| CTR rises, contribution falls | Query mix, misleading promise, shallow goal optimization, cohort quality | Calling the ad a winner on CTR alone |
| Apparent location leakage | Presence/interest settings, signal limitations, logs, operational geolocation | Treating ad targeting as proof of wagering location |
| Spend spike and weak conversion | Change history, event demand, competitors, site health, traffic quality | Declaring fraud from one symptom |

<a id="section-10"></a>

## Suspected invalid traffic

Separate ad-interaction invalidity from backend abuse, payment fraud, and ordinary low-quality demand. Google’s invalid-click column reports traffic already filtered; those counts do not represent an extra uncredited loss by default. [9]

Capture the affected date range, campaign IDs, query/device/network segments, change history, conversion trend, and relevant platform diagnostics. Engineering or security can provide permitted, sanitized server evidence through approved channels. Do not store raw IPs, click IDs, or player records in a public training repository.

Shared IP addresses, short sessions, and a traffic spike are clues, not proof. Compare with platform filtering and billing before estimating losses. Escalate to the account owner and platform support rather than deploying blanket blocks that may exclude real users. [9]

<a id="section-11"></a>

## Microsoft import check

Microsoft supports importing existing Google Ads campaigns. Treat the imported campaign as an unapproved draft until reviewed. [20]

Recheck market approval, budget and currency, location options, language, bids, goals, tracking, schedules/time zones, negatives, destinations, assets, and audience settings. Validate current import documentation and the actual post-import state; do not assume every feature maps identically.

## References

[4]: https://support.google.com/google-ads/answer/11461796?hl=en "Google Ads primary and secondary conversion actions"
[9]: https://support.google.com/google-ads/answer/11182074?hl=en "Google Ads invalid traffic"
[11]: https://support.google.com/google-ads/answer/7478529?hl=en "Google Ads keyword matching options"
[12]: https://support.google.com/google-ads/answer/14752782?hl=en "Google Ads account structure guidance"
[14]: https://support.google.com/google-ads/answer/7065882?hl=en "Google Ads Smart Bidding"
[20]: https://help.ads.microsoft.com/apex/index/3/en/51033 "Microsoft Advertising Search campaign setup"
[27]: https://support.google.com/google-ads/answer/1722038?hl=en "Google Ads advanced location options"
