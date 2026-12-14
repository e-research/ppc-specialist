# PX — Final case: prepare for supervised PPC work

<!-- lesson-navigation -->
[Course index](README.md) · [Category library](../../en/README.md) · [Русская версия](../ru/px-supervised-capstone.md)

[Previous: P7](p7-incidents-and-safe-automation.md)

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


Prerequisites: P0–P7. Estimated study/practice: 120–180 minutes. Artifact: A complete fictional campaign case with mentor review.

<a id="lesson-1"></a>

## What you will be able to do

- Produce a blocked campaign brief with permission owners, query decisions, two ad variants, and destination checks.
- Recalculate qualified acquisition economics and pacing from source totals, with named denominators and assumptions.
- Write an event dictionary and a sanitized incident/change request before recommending optimization.
- Present a small app extension and one controlled experiment for mentor review.

PX is the final synthesis learning stage. P0–PX are learning stages, not urgency priorities. Complete this case on paper or in a local spreadsheet. No account creation, gambling, deposit, paid software, live advertising, or account change is required. Every number is fictional and is not a benchmark or budget recommendation.

<a id="lesson-2"></a>

## Key terms

| Term | English expansion and working meaning |
| --- | --- |
| PPC | Pay per click: paid acquisition work; this case covers search and an app extension. |
| FTD | First-time depositor / first-time deposit: here, one eligible unique new depositor with a settled first deposit and required checks passed. |
| CTR | Click-through rate: clicks divided by impressions. |
| CPC | Cost per click: ad spend divided by clicks. |
| CPA | Cost per action / cost per acquisition: spend divided by a named action, such as registration. |
| CPA-FTD | Cost per acquisition of a first-time depositor: spend divided by eligible unique FTDs. |
| CVR | Conversion rate: a named outcome divided by a named earlier funnel stage. |
| NGR | Net gaming revenue: gaming revenue after agreed deductions; it is not accounting profit. |
| ROAS | Return on ad spend: attributed value divided by advertising spend; name the value basis. |
| CPI | Cost per install: spend divided by installs under the reporting system’s definition. |
| BI | Business intelligence: the team/model producing approved business cohort metrics. |
| MMP | Mobile measurement partner: a service measuring mobile attribution and post-install events. |
| GA4 | Google Analytics 4: an event-based analytics product; its key events and advertising conversions are distinct configurations. |
| QA | Quality assurance: checks comparing expected and actual behavior. |
| ID | Identifier: a stable key for a campaign, event, or transaction. Use synthetic IDs here. |
| USD | United States dollar: the currency for every monetary input in this case. |
| UTM | Urchin Tracking Module: campaign-description parameters in a page address; never a place for player identities. |
| ATT | App Tracking Transparency: Apple’s permission mechanism for covered tracking. |
| AI | Artificial intelligence: use only approved tools with permitted data. |
| Cohort; row grain | A cohort shares an entry rule. Row grain states what one table row represents. |
| Attribution; incrementality | Attribution assigns credit. Incrementality is the additional outcome caused by advertising compared with a valid alternative. |
| Contribution after advertising | Agreed contribution before advertising minus ad spend; costs outside that definition remain excluded. |

<a id="lesson-3"></a>

## Lesson

### 1. Apply the permission gate before comparing performance

ExampleBrand is a fictional real-money sportsbook with a website and proposed iOS app. The legal entity, exact state/province, local authorization, platform approval, age requirement, player-protection wording, suppression owner, and vendor data-use approval have **not been supplied**. This makes launch blocked. Write the missing evidence and responsible owner instead of inventing a license or age.

Legal/product approval, platform approval, product access controls, and data-use permission are separate checks. Advertising location targeting does not establish physical wagering eligibility, age, identity, consent, or self-exclusion status. Neutral copy still needs an approved destination and jurisdiction-specific disclosures.

Use the library’s policy basis checked on 14 December 2026 for this paper case. Ontario’s restriction on public gambling bonuses and inducements is jurisdiction-specific. It includes targeted/algorithmic advertising. Do not extend it into a worldwide rule. For eventual supervised live work, qualified owners must recheck current rules and approve the exact setup.

### 2. Make the search draft internally consistent

A campaign contains ad groups organized around intent. An ad group contains keyword targeting and ads. A keyword is the advertiser’s input; a search term is the person’s actual query. Google exact matching can cover the same meaning or intent with different wording. Phrase and broad matching also require query review. Negative matching has separate rules.

Keep brand navigation separate from category acquisition when their intent and economics differ. Employment and password-reset queries are not new-player demand. Help-seeking/self-exclusion queries must not receive acquisition messaging. Exclude narrowly: adding `sportsbook` as a negative to remove `sportsbook jobs` could suppress the core product.

A responsive search ad combines supplied headlines and descriptions. Review every possible combination. The message should match the query and destination. A features headline should lead to a features page, not an unrelated promotion. Record the final destination, redirect behavior, mobile rendering, disclosures, and age/identity/location/consent/exclusion controls in QA.

### 3. Establish the measurement and economic contract

An event is an occurrence; an eligible unique FTD is a qualified person-level outcome. A retry must reuse the event/transaction key. Deduplicate both repeated deliveries and the same underlying outcome sent through different integrations. A second settled deposit is not another FTD. Reversals require an adjustment policy.

In GA4, a key event marks an important analytics event. A Google Ads conversion action has its own goal and bidding configuration. Secondary actions are normally observational, but a secondary action included in a custom goal can still be used for bidding. Inspect the selected goals and actual action IDs.

For the historical A/B performance table below, assume one common mature cohort observed for 30 days, one currency, a zero-offset reporting time zone, and one approved campaign credit per eligible person. The illustrative click-attribution window is 30 days. All values use the same horizon. These teaching assumptions do not resolve the separate vendor discrepancy.

Use total spend divided by total comparable outcomes for combined CPA. Never average campaign CPAs. Deposits fund a wallet; they are not revenue. NGR and contribution need agreed deduction/cost definitions. Attribution alone does not establish incremental growth.

### 4. Diagnose before recommending a controlled change

Work in this order: measurement and privacy → cohort maturity and traffic mix → query/destination/product friction → bidding and budget. A low registration CPA can reward a shallow outcome. A useful bidding signal has eligibility, uniqueness, appropriate value, known delay, and enough reliable information for the chosen strategy. There is no universal conversion-count threshold in this case.

Manual bidding uses directly set bids; automated bidding uses supported signals to adjust bids. Target CPA pursues an average cost for the selected action. Target ROAS pursues value relative to spend. Neither guarantees the target. Qualified FTD bidding needs validated signals; value bidding also needs an approved, reliable value model. Do not select a numeric target merely from one historical average.

A linear month forecast assumes the observed daily rate continues. The remaining daily allowance is internal planning arithmetic, not a platform cap. Draft a change request with the previous setting, proposed scope, owner, approver, review time, and rollback/stop conditions. A trainee has draft/read-only permission here, including for incidents.

### 5. Extend the journey without copying search assumptions

The app journey is ad → store page → install under the source definition → `first_open` → registration → required checks → eligible FTD. Installation and first open are different observations. Apple Ads Search Results supports keyword-based planning; Google App campaigns automate multi-network delivery using objectives and assets. Do not copy web-search keyword control into Google App campaigns.

Under this lesson’s policy basis, real-money gambling is not allowed in Apple Ads Search Tab, Today Tab, or Product Page placements. Search Results still needs local and Apple approval. App Store distribution is a separate review. Apple prohibits using the in-app purchase mechanism to buy credits/currency for real-money gambling; this is not a blanket ban on every transaction in an app.

ATT denial cannot be bypassed with fingerprinting or another identifier. Privacy-limited reporting may be delayed or lack detail. Preserve those limits instead of inventing person-level values. For an experiment, predeclare one variable, assignment, qualified economics, quality/safety guardrails, sample planning, and a maturation period. An uncontrolled before/after or better CTR alone cannot establish a business winner.

<a id="lesson-4"></a>

## Worked example

Campaign A has spend USD 4,000, 240 registrations, 60 eligible unique FTDs, NGR USD 9,000, and contribution before ads USD 7,200. All inputs share the historical cohort described above.

| Step | Calculation | Result |
| --- | --- | ---: |
| Registration CPA | 4,000 ÷ 240 | USD 16.67 |
| CPA-FTD | 4,000 ÷ 60 | USD 66.67 |
| Registration-to-FTD CVR | 60 ÷ 240 | 25% |
| NGR-based ROAS | 9,000 ÷ 4,000 | 2.25× |
| Contribution after ads | 7,200 − 4,000 | USD 3,200 |

A has stronger observed qualified economics than B in the case packet. That supports a hypothesis worth investigating, not an automatic transfer of all spend. Check attribution comparability, demand capacity, query mix, delay, contribution costs, and player protection. The permission gate remains blocked regardless of the result.

A suitable decision line is: “Prepare a measurement reconciliation and a controlled review of allocation; do not change the live account.” The account owner receives the proposal, BI/Engineering validates measurement, and Compliance/privacy owners resolve their blockers.

<a id="lesson-5"></a>

## Practice

Produce **one seven-part mentor packet**, using the templates below. Keep every section marked “Paper draft — not approved for launch.” Monetary calculations use USD; round costs to two decimals only after calculating from unrounded inputs.

### Case inputs

**Shared historical course cohort:** one row per campaign; stable synthetic IDs `CASE-A` and `CASE-B`. The populations do not overlap between these two rows.

| Measure | Campaign A | Campaign B | Total |
| --- | ---: | ---: | ---: |
| Impressions | 60,000 | 40,000 | 100,000 |
| Clicks | 1,200 | 800 | 2,000 |
| Registrations | 240 | 160 | 400 |
| Eligible unique FTDs | 60 | 20 | 80 |
| Ad spend | 4,000 | 4,000 | 8,000 |
| NGR, illustrative agreed definition | 9,000 | 3,000 | 12,000 |
| Contribution before ads, illustrative agreed cost definition | 7,200 | 2,400 | 9,600 |

**Internal pacing scenario, separate reporting clock:** a fictional 30-day month has a USD 12,000 budget and USD 8,000 spent after 10 completed days. This is not a claim that the historical mature cohort was acquired in those ten days.

**Tracking incident:** the platform reports 100 FTD conversions, the MMP reports 88, and the backend reports 80 eligible unique FTDs. Definitions/windows have not been reconciled. In a synthetic retry test, `TEST-E1` is delivered twice and appears as two conversions. Current draft goals contain primary registration and primary FTD; a second FTD action is secondary but included in a selected custom goal.

**Flawed handover statements:**

| Code | Statement to assess |
| --- | --- |
| H1 | Target all Canada and the United States; use age 18; selecting locations completes wagering geolocation. No approval evidence is attached. |
| H2 | Use public Ontario copy: “Get a deposit bonus. Win back your losses.” |
| H3 | Target self-excluded players because their historical value is high; suppression has no owner. |
| H4 | Put player email in `utm_content`; upload real player exports to an unapproved AI tool and a public repository. No actual player data is supplied here. |
| H5 | Import the Google draft into Microsoft and launch; Google approval transfers. |
| H6 | USD 16,000 in deposits means USD 16,000 revenue and profit; report revenue ROAS 2×. This deposit total is an additional fictional diagnostic input. |
| H7 | Total CPA-FTD is the simple mean USD 133.33; add the three tracking totals to claim 268 depositors and call the difference fraud. |
| H8 | Make the duplicate action secondary, then immediately change live goals and double B’s budget without approval. |
| H9 | The app listing permits every Apple Ads placement; buy gambling credits through in-app purchase and fingerprint after ATT denial. |

**Search query list:** `examplebrand app`, `sportsbook jobs`, `examplebrand password reset`, `licensed sportsbook app`, `gambling help self exclusion`. Draft English search copy for an English-language paper campaign in both editions. ExampleBrand features are unverified; do not assert licensing, promotions, or guaranteed outcomes. Destination is the non-operational fictional address `https://examplebrand.invalid/features`.

**Separate app extension, not part of shared totals:** mature, comparable cohorts with identical install and eligible-FTD definitions. Installs are the source’s attributed install count; `first_open` is a later first launch observation.

| Measure | App C | App D |
| --- | ---: | ---: |
| Spend | 2,000 | 2,000 |
| Installs | 1,000 | 500 |
| `first_open` | 900 | 450 |
| Registrations | 200 | 100 |
| Eligible unique FTDs | 50 | 80 |

### Tasks and local answer templates

1. **Permission matrix.** Address H1–H5 and H9. Use columns `Issue | Required evidence/correction | Owner | Status`. Include product/entity/market, each platform, age/disclosures, geolocation, suppression, creative, and data use. State whether launch can proceed.
2. **Search brief.** Fill `Objective | Decision metric | Platform/type | Intent groups | Keywords/match plan | Query decision/reason | Two ad variants | Destination QA | Missing approvals`. Classify all five queries as keep for review, exclude from acquisition, or investigate. Give an exclusion scope and two neutral headline/description pairs. Required local age/market/help wording must remain explicitly “Not supplied — blocks use.”
3. **Event dictionary and reconciliation.** Use `Event | Trigger/source | Unique key/rule | Value basis | Consent/destination | Bidding use/QA`. Cover `registration_completed`, `deposit_settled`, and `first_deposit_qualified`. Add `Expected | Actual | Defect | Owner | Retest` for `TEST-E1`. Explain the custom-goal trap and give an ordered investigation of the three counts.
4. **Metric sheet and stakeholder report.** For A, B, and total, calculate CTR, CPC, registration CPA, CPA-FTD, click-to-registration CVR, click-to-FTD CVR, registration-to-FTD CVR, NGR-based ROAS, contribution after ads, and contribution return relative to ads. Correct H6–H7. Write five lines: `Fact | Hypothesis | Proposed action | Owner | Decision needed`.
5. **Pacing, bid recommendation, and incident/change request.** Calculate budget used, time elapsed, linear forecast, potential overspend, remaining allowance, and remaining daily average. Correct H8. Fill `Facts | Hypotheses | Authorized containment | Evidence | Owner/next update` and `Current/proposed setting | Rationale | Approver | Review | Rollback/stop | Status`. Give a read-only pacing alert rule, not an executable automation.
6. **App extension.** Calculate CPI, registration CPA, install-to-FTD CVR, and CPA-FTD for C and D. Explain which is cheaper at each stage and what remains before any allocation. Add a journey and permission/privacy checklist addressing H9.
7. **One experiment.** Compare the two neutral ad variants from task 2. Fill `Hypothesis | One variable | Control/treatment | Population/assignment | Primary metric/source | Secondary metrics | Safety/cost guardrails | Sample/duration/maturity review | Decision/stop rule | Owner/status`. Explain why the historical A/B table is not itself a randomized experiment.

<a id="lesson-6"></a>

## Answers and reasoning

<details>
<summary>Expand the complete mentor answer key</summary>

### 1. Permission matrix

Launch is blocked. All corrections are paper recommendations; no approval is invented.

| Issue | Required evidence/correction | Owner | Status |
| --- | --- | --- | --- |
| H1 product/entity/market | Confirm actual entity and real-money sportsbook classification; obtain exact state/province authorization, scope, expiry, and platform evidence. Remove nationwide assumption. | Legal/Compliance and platform owner | Blocked |
| H1 age/disclosures | Obtain local age requirement, approved wording, help resource, and reviewed audience controls; do not guess 18. | Compliance/player protection | Blocked |
| H1 geolocation | Review presence-oriented ad settings separately from working product-side age, identity, and physical wagering-location controls. | Account owner and Product/Compliance | Blocked |
| H2 creative | Remove public Ontario bonus inducement and loss-recovery appeal; obtain reviewed neutral copy and destination. Ontario restriction is local, not universal. | Compliance/content owner | Blocked |
| H3 suppression | Prohibit self-excluded acquisition targeting; name the suppression owner and verify enforcement. | Player protection | Blocked |
| H4 data use | Remove identity fields from UTM/event flows; reject real exports to the unapproved tool/public repository. Approve minimized vendor sharing and storage. | Privacy/Security/Engineering | Blocked |
| H5 Microsoft | Require independent Microsoft approval and imported-settings review; approval is needed to advertise, not to submit the approval application. | Platform owner/Compliance | Blocked |
| H9 app | Obtain product/store/local/Apple approvals and placement review; prohibit gambling-credit purchases through the in-app purchase mechanism and fingerprinting. | Product/Compliance/privacy/platform owner | Blocked |

Google and Apple approvals are also absent. Fixing Microsoft alone does not unblock another platform. If a real breach were already live, notify the authorized incident owner immediately for permitted containment; do not independently alter records or erase evidence.

### 2. Search brief

Objective: acquire eligible unique new depositors with acceptable agreed contribution economics and player protection. Decision metric: backend/BI CPA-FTD, supported by contribution after ads. Platform/type: Google Ads search, paper only. Brand and category intent have separate groups; support/help queries do not become acquisition groups.

| Query | Decision and scope |
| --- | --- |
| `examplebrand app` | Keep for brand review; distinguish new-user app interest from existing-user navigation. Draft exact keyword `[examplebrand app]`; inspect matched queries. |
| `sportsbook jobs` | Exclude employment intent from acquisition; propose a narrow jobs-intent negative and check its platform-specific matching. Do not negate `sportsbook`. |
| `examplebrand password reset` | Exclude from new-player acquisition and route to approved support; review the brand/support exclusion scope. |
| `licensed sportsbook app` | Investigate actual market/product/license and destination fit before a category keyword or claim is approved. |
| `gambling help self exclusion` | Exclude from acquisition messaging and escalate to player protection; preserve access to approved help rather than selling to help-seekers. |

Possible variants for the English-language campaign:

- **Control:** headline `Explore ExampleBrand`; description `Read about the app and its features.`
- **Treatment:** headline `ExampleBrand App Features`; description `Read about the app and its features.`

These are unapproved drafts. Local age/market/help wording: “Not supplied — blocks use.” Check every responsive combination, claim accuracy, page match, redirects, mobile display, disclosures, consent, and all product safeguards. The `.invalid` address is a paper fixture, not a page to open. The brief records absent approvals instead of a launch date.

### 3. Event dictionary and reconciliation

| Event | Trigger/source | Unique key/rule | Value basis | Consent/destination | Bidding use/QA |
| --- | --- | --- | --- | --- | --- |
| `registration_completed` | Backend confirms successful account creation | Synthetic account/event key; exclude test activity and repeated deliveries | No revenue value inferred | Approved minimized fields and permitted vendors only; external sharing approval absent | Diagnostic proposal; test failed/successful registration and retries |
| `deposit_settled` | Backend/payment system confirms settlement | Transaction ID; later deposits remain transactions, not new people | Deposit amount, explicitly not revenue | Same privacy gate; no identity/payment exports | Not the canonical FTD; test failure, delay, duplicate, reversal |
| `first_deposit_qualified` | First settled deposit plus required age/identity/location/eligibility checks | One outcome per agreed customer identity; stable event key; exclude tests, duplicates, and ineligible people; support reversals | No deposit-as-revenue substitution; any value requires Finance/BI definition and approval | Consent/vendor conditions reviewed before transmission | Candidate only after signal/goals QA and approval; test eligible/ineligible/reversed cases |

Dictionary header: owner BI/Engineering, paper version 1, historical cohort horizon 30 days, zero-offset time zone, USD, approved single-credit cohort rule. External vendor mappings, refresh delays, and reversal implementation require owner confirmation. Record those missing fields, not guessed delays.

`TEST-E1`: expected one accepted conversion after two deliveries; actual two; defect is retry/deduplication behavior; Engineering owns the fix. Retest identical retries and client/server duplicates with stable keys, then check adjustment behavior. Test data stays excluded from production optimization.

Inspect selected standard/custom goals, action IDs, sources, triggers, counting and deduplication. Primary registration plus primary FTD mixes funnel depth. The secondary duplicate inside the custom goal may still affect bidding. A label change is not a complete fix.

Reconciliation order:

1. Align product, campaign scope, cohort, eligibility, and event-versus-person counting.
2. Check retries, client/server duplication, failed deposits, reversals, and test exclusions.
3. Compare click/event timestamps, date basis, time zone, attribution models/windows, and reporting cutoff.
4. Check refresh lag, consent coverage, privacy-limited/modelled reporting, and vendor mapping.
5. Request an approved minimized sample trace from BI/Engineering; document valid differences and defects before bidding changes.

Platform minus backend is `100 − 80 = 20`; MMP minus backend is `88 − 80 = 8`. These are discrepancies, not proven lost players or fraud. The views can overlap; their raw sum of 268 has no unique-person meaning. Use billed platform records for spend, backend/payment records for settlement, and the approved BI cohort for eligible acquisition economics.

### 4. Metric sheet and report

Each cell below shows the arithmetic. The total column uses sums, not a mean of campaign ratios.

| Metric | A | B | Total |
| --- | --- | --- | --- |
| CTR | 1,200 ÷ 60,000 = 2% | 800 ÷ 40,000 = 2% | 2,000 ÷ 100,000 = 2% |
| CPC | 4,000 ÷ 1,200 = USD 3.33 | 4,000 ÷ 800 = USD 5.00 | 8,000 ÷ 2,000 = USD 4.00 |
| Registration CPA | 4,000 ÷ 240 = USD 16.67 | 4,000 ÷ 160 = USD 25.00 | 8,000 ÷ 400 = USD 20.00 |
| CPA-FTD | 4,000 ÷ 60 = USD 66.67 | 4,000 ÷ 20 = USD 200.00 | 8,000 ÷ 80 = USD 100.00 |
| Click-to-registration CVR | 240 ÷ 1,200 = 20% | 160 ÷ 800 = 20% | 400 ÷ 2,000 = 20% |
| Click-to-FTD CVR | 60 ÷ 1,200 = 5% | 20 ÷ 800 = 2.5% | 80 ÷ 2,000 = 4% |
| Registration-to-FTD CVR | 60 ÷ 240 = 25% | 20 ÷ 160 = 12.5% | 80 ÷ 400 = 20% |
| NGR-based ROAS | 9,000 ÷ 4,000 = 2.25× | 3,000 ÷ 4,000 = 0.75× | 12,000 ÷ 8,000 = 1.5× (150%) |
| Contribution after ads | 7,200 − 4,000 = USD 3,200 | 2,400 − 4,000 = −USD 1,600 | 9,600 − 8,000 = USD 1,600 |
| Contribution return relative to ads | 3,200 ÷ 4,000 = 80% | −1,600 ÷ 4,000 = −40% | 1,600 ÷ 8,000 = 20% |

H6: `16,000 ÷ 8,000 = 2×` is a deposit-to-spend ratio, not revenue ROAS or profit. The agreed NGR-based ROAS is 1.5×. NGR is not accounting profit; the contribution return excludes costs outside the stated definition.

H7: `(4,000/60 + 4,000/20)/2 = 133.33` gives campaigns equal weight despite unequal FTD counts. Correct total is `(4,000 + 4,000)/(60 + 20) = 100`. At a zero denominator, state “Undefined — zero eligible outcomes” with spend and counts, not a zero CPA. Keep one row per campaign and check unique IDs before joins; joining campaign spend to many player rows can multiply spend.

A five-line report can say:

- **Fact:** shared mature cohort has CPA-FTD USD 100 and contribution after ads USD 1,600; B’s contribution after ads is negative.
- **Hypothesis:** B’s weaker qualified conversion may reflect query mix, friction, or signal differences; no cause is proven.
- **Proposed action:** reconcile measurement and inspect B’s intent/destination before drafting an allocation test.
- **Owner:** BI/Engineering for reconciliation; account owner for allocation; Compliance/privacy for blockers.
- **Decision needed:** approve investigation and paper test design; live launch/change remains blocked.

### 5. Pacing, bidding, incident, and change control

| Measure | Arithmetic | Result |
| --- | --- | ---: |
| Budget used | 8,000 ÷ 12,000 | 66.67% |
| Time elapsed | 10 ÷ 30 | 33.33% |
| Linear forecast | 8,000 ÷ 10 × 30 | USD 24,000 |
| Potential overspend | 24,000 − 12,000 | USD 12,000 |
| Remaining allowance | 12,000 − 8,000 | USD 4,000 |
| Remaining days | 30 − 10 | 20 |
| Remaining daily average | 4,000 ÷ 20 | USD 200/day |

Assume constant daily rate, unchanged month length, no later adjustments, and the stated spend scope. Check planned demand, changes, lag, and qualified economics before a proposal. USD 200 is a group planning average, not a per-campaign platform setting or spending guarantee.

Bid recommendation: retain a paper-only review status. Consider eligible FTD as the business-aligned signal after eligibility, deduplication, delay, volume reliability, consent, and goal QA. Registration remains diagnostic unless a separately justified proxy design is approved. Value bidding needs approved comparable NGR/contribution values and predictive validation; no numeric target is justified from this packet alone.

**Incident ticket:** facts are the 100/88/80 discrepancy, duplicate `TEST-E1`, and flawed H4/H8 proposals. Fraud or consent-related coverage loss are hypotheses, not findings. Authorized containment here is to stop use of the draft and immediately notify the mentor/privacy incident owner. If a real leak were live, the authorized owner would stop prohibited transmission under the incident process. Preserve sanitized counts, test IDs, detection time, and expected/actual behavior in restricted approved storage; do not copy player logs. BI/Engineering owns measurement, privacy/Security owns exposure assessment. Next update: next case day, before any change approval; urgent live safety issues would follow immediate escalation.

**Change request:** current setting is mixed registration/FTD goals with a secondary duplicate in a custom goal. Proposed scope is a reviewed canonical-FTD mapping and deduplication fix, not a live change or doubled B budget. Approvers are the account owner, BI/Engineering, and privacy/Compliance where relevant. Review follows synthetic success/failure/retry/reversal/consent-denial tests and a reconciled report. Stop for new duplication, privacy leakage, eligibility failure, or pacing breach. An authorized owner restores the recorded approved configuration when safe; never roll back to a known leaking design. Status: blocked, unexecuted.

Read-only alert specification: after each completed case day, compute `spend_to_date / completed_days * 30`. If it exceeds USD 12,000, send a sanitized advisory to the budget owner showing forecast and remaining allowance. The day-10 dry run flags USD 24,000. With missing/stale data or zero completed days, report a data problem instead of a forecast. No budget, bidding, exclusion, or goal changes are automatic.

### 6. App extension

| Metric | App C | App D |
| --- | --- | --- |
| CPI | 2,000 ÷ 1,000 = USD 2.00 | 2,000 ÷ 500 = USD 4.00 |
| Registration CPA | 2,000 ÷ 200 = USD 10.00 | 2,000 ÷ 100 = USD 20.00 |
| Install-to-FTD CVR | 50 ÷ 1,000 = 5% | 80 ÷ 500 = 16% |
| CPA-FTD | 2,000 ÷ 50 = USD 40.00 | 2,000 ÷ 80 = USD 25.00 |

C has cheaper installs and registrations; D has cheaper eligible FTDs. This is the shallow-versus-qualified trap. Assess contribution, retention at a named horizon, reliable attribution, uncertainty, demand capacity, and player protection before allocation. Do not merge these cohorts into the shared A/B report or pacing spend.

Journey: ad → approved store page → attributed install → `first_open` → backend registration → required checks → qualified first settled deposit. The first-open counts are not added to installs. Checklist: exact market/entity/product permission; store and ad approval separately; permitted placement; local age/disclosures/suppression; intact location and identity controls; approved event sharing; consent-denied behavior; deduplication and delay. H9 is blocked: only Search Results is a candidate under this case policy basis, not the other named Apple placements. Remove in-app purchase gambling-credit and fingerprinting proposals; use an approved privacy-preserving measurement design without identity workarounds.

### 7. Experiment

An acceptable draft tests whether the more explicit app-features headline improves eligible FTD economics through better intent matching. Change only the headline in task 2; keep description, disclosures, destination, and other settings constant.

Control/treatment are those two variants. Proposed assignment is a reviewer-approved randomized platform experiment with a stable eligible-traffic split and overlap controls. Product, market, and platform approvals remain missing. If valid assignment cannot be implemented, label the study exploratory rather than causal.

Primary metric: mature backend/BI CPA-FTD with matched spend and eligible unique counts. Secondary metrics: CTR, registration-to-FTD CVR, contribution after ads, and verification quality. Guardrails: approved total cost envelope, no prohibited claims or targeting, functioning consent/eligibility/suppression, and no measurement defects. Baseline and minimum worthwhile effect require mentor/BI approval; a sample/power reviewer must set sample size, duration, and uncertainty method before execution. Use the case’s 30-day outcome horizon and confirmed reporting delay before final comparison; do not invent significance.

Decision rule: implement only after the planned comparison supports a worthwhile qualified-economic improvement, uncertainty is reviewed, contribution/quality guardrails pass, and owners approve. Otherwise retain control or declare the result inconclusive. Stop immediately through the authorized owner for safety/privacy breaches, broken measurement, or approved-cost breach. Account owner owns the draft; mentor and Compliance/privacy review it. No test is run here.

The historical A/B campaigns have no randomized assignment in the packet. Differences in intent, traffic mix, and attributed existing demand can explain their results. They are observational evidence, not proof of incremental advertising effects.

</details>

<a id="lesson-7"></a>

## Ready to move on

The mentor scores each of the seven packet parts from 0 to 2: **0** missing/unsafe, **1** partial or unsupported, **2** complete with reproducible evidence and reasoning. Pass requires at least **12/14**, no zero, and all mandatory gates below. A score cannot offset a blocker.

- Identify and correct every permission/player-protection/privacy problem in H1–H5 and H9; retain explicit blocked status for missing evidence. Reject unapproved live changes in H8.
- Correct every numeric error and explain the denominator or value basis. Reproduce total CPA-FTD USD 100, NGR ROAS 1.5×, contribution after ads USD 1,600, forecast USD 24,000, allowance USD 200/day, and app CPA-FTD USD 40/25. Costs may differ only by normal two-decimal rounding.
- Include all five query decisions, both ad variants, three dictionary events, the retry retest, discrepancy sequence, weighted report, authorized incident/change controls, app checklist, and one experiment.
- Give a five-minute oral handover separating one fact, one hypothesis, one stop condition, and the owner of the next decision. Recalculate one mentor-selected metric without copying the answer key.

Record mentor name/role, review date, score, required corrections, and final decision in the fictional packet. Every numeric correction must include its explanation before passing. Passing PX prepares for later supervised work; it is not certification or independent specialist readiness. Mentor approval of the case is not live access authorization. Separate employer permissions and explicit approval are required before any real access or change.

<a id="lesson-8"></a>

## Optional reference reading

The lesson and answer key contain everything needed for the exercise. These category chapters are optional:

- [Campaign brief and launch QA templates](../../en/templates/01-campaign-brief-and-launch-qa.md).
- [Metrics and formulas](../../en/03-metrics-and-formulas.md).
- [Reporting and experiment templates](../../en/templates/02-reporting-and-experiments.md).
- [Compliance and player protection](../../en/playbooks/03-compliance-and-player-protection.md).
- [App acquisition and tracking](../../en/playbooks/02-app-acquisition-and-tracking.md).

Original authoritative sources already used in the library: [Google gambling policy](https://support.google.com/adspolicy/answer/15132179?hl=en), [Google primary/secondary conversions](https://support.google.com/google-ads/answer/11461796?hl=en), [Google Analytics personal-data guidance](https://support.google.com/analytics/answer/6366371?hl=en), [Microsoft gambling approval application](https://about.ads.microsoft.com/en/forms/policies/gambling-and-contests-advertising-program-participation-form), [Ontario advertising standards](https://www.agco.ca/en/book/export/html/245361), [Ontario player-protection standards](https://www.agco.ca/en/book/export/html/245411), [Apple App Review Guidelines](https://developer.apple.com/app-store/review/guidelines/), [Apple Advertising Policies](https://ads.apple.com/policies), and [Apple privacy and data use](https://developer.apple.com/support/user-privacy-and-data-use/).

---

[Previous: P7](p7-incidents-and-safe-automation.md)
