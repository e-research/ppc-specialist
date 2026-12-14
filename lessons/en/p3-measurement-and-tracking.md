# P3 — Check what is being measured before optimizing

<!-- lesson-navigation -->
[Course index](README.md) · [Category library](../../en/README.md) · [Русская версия](../ru/p3-measurement-and-tracking.md)

[Previous: P2](p2-search-campaign-draft.md) · [Next: P4](p4-bidding-and-budget-control.md)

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


Prerequisites: P0–P2 · Study/practice time: 90–120 minutes · Artifact: an event dictionary, journey QA record, and reconciliation ticket

<a id="lesson-1"></a>

## What you will be able to do

- Distinguish an event, a user, a trigger, and an eligible unique FTD.
- Document identifiers, timestamps, currency, consent, reversals, and deduplication rules in an event dictionary.
- QA a synthetic journey across the platform, MMP, and backend without exposing personal data.
- Reconcile reports and explain when measurement uncertainty blocks bidding changes.

<a id="lesson-2"></a>

## Key terms

| Term or abbreviation | English expansion / plain meaning |
| --- | --- |
| P0–PX | Learning stages in this course, not urgency labels. |
| Event / user / trigger | A recorded action / the person or account being counted / the reliable condition that creates the record. |
| FTD | First-time depositor / first-time deposit. An eligible unique FTD is one qualified person-count derived from a settled first deposit, not another transaction. |
| Reversal | A cancellation, refund, chargeback, or invalidation affecting qualification. |
| ID | Identifier. Event IDs identify records; transaction IDs identify payments; customer keys support an approved identity rule. |
| Deduplication | Counting one underlying action once under an agreed key. |
| Timestamp / UTC | Recorded event time / Coordinated Universal Time, the explicit time zone used in this lesson. |
| Cohort / attribution window | Users grouped by a common basis / the period after an eligible interaction in which an outcome may receive credit. |
| GA4 | Google Analytics 4, Google’s event-based analytics product. A key event is an event marked important for business reporting. |
| Conversion / conversion goal | A defined advertising outcome / the grouping and settings governing optimization and reporting. |
| Primary conversion action | In Google Ads, normally used for bidding and the Conversions column when its standard goal is selected. |
| Secondary conversion action | Normally used for observation and All conversions. An action inside a custom goal can still be used for bidding. |
| URL | Uniform resource locator: a resource address, such as a webpage address. |
| UTM | Urchin Tracking Module: URL fields describing source, medium, campaign, and related marketing context. |
| CPC | Cost per click. The literal UTM value `cpc` labels paid-click traffic here; it is not a calculated cost. |
| GCLID / MSCLKID | Google click identifier / Microsoft click identifier: supported platform click metadata. Never store real values in this repository. |
| MMP | Mobile measurement partner: a service measuring mobile acquisition and post-install events. |
| BI / backend | Business intelligence: business reporting systems and analysis / server-side operational systems, including account and payment records. |
| S2S | Server to server: direct data transmission between backend systems. It does not remove consent or policy duties. |
| ATT | App Tracking Transparency: Apple’s permission framework for covered tracking. |
| PII | Personally identifiable information: data that can identify a person under the applicable definition. Keep it out of ordinary analytics payloads and UTMs. |
| QA | Quality assurance: a documented comparison of expected and actual behavior. |
| USD | United States dollar: the currency used in the fictional examples. |
| Attribution | Assigning credit under a rule or model; it is not proof that an ad caused the outcome. |

<a id="lesson-3"></a>

## Lesson

### 1. Define the business event before naming the tag

An event is a record. A user is the counting unit. A trigger is the evidence that creates the record. A deposit-button click is not a settled deposit. One person may create several deposit events but only one eligible first-depositor outcome under the agreed identity rule.

For `first_deposit_qualified`, this course requires backend confirmation of a settled first deposit, passed eligibility checks, a unique customer identity, and no reversal. The backend or approved BI model is the source of truth for that qualified count. A platform conversion copy needs an approved mapping and a known delay.

### 2. Record the measurement contract

For each event, specify trigger, source, unique key, required parameters, destination, consent condition, time zone, and reversal rule. Also record an owner, schema version, currency and value definition, and retry behavior. Document cohort basis, attribution model/window, reporting cutoff, and whether counts are observed, modeled, or predicted.

Click date and conversion date answer different questions. A click-week cohort can include later conversions. Compare equally mature cohorts and use an explicit time zone.

A UTM value labels a link; it does not prove acquisition. UTM values are case sensitive. **This course convention** uses lowercase `utm_source`, `utm_medium`, and `utm_campaign` values: `google`, `cpc`, and `winter`. A supplied stable campaign ID is `camp-test-01`. Lowercase is a reporting convention here, not a universal technical requirement. Do not lowercase an entire URL or change platform-generated click IDs.

Redirects can drop parameters. Test that approved UTM fields and supported auto-tagging survive the route and that consent choices are enforced. Keep real GCLID and MSCLKID values in approved systems only.

### 3. Understand platform, GA4, MMP, and backend roles

GA4 records events and can mark a key event. Google Ads can use a mapped advertising conversion. Primary actions normally support bidding when their standard goal is selected. Secondary actions normally support observation, but a secondary action in a custom goal can still support bidding. Inspect actual campaign goals and action settings.

An MMP reports credited app acquisition and post-install events. The backend proves successful accounts and settled transactions. The platform reports delivery, billed spend, and credited outcomes. These views can overlap; they are not automatically additive populations.

Label consent denial, delayed postbacks, limited detail, and null values. Do not use fingerprinting, hashed email, or another identifier to bypass ATT. S2S tracking also does not bypass consent. Do not send PII to analytics or put raw click IDs in public files.

### 4. Investigate before changing bidding

Use this sequence: define the canonical business outcome; align product, market, and report scope; check identity, duplicates, and reversals; align dates, time zones, windows, maturity, and cutoff; inspect consent, redirects, and coverage; validate vendor mappings; document a reconciliation bridge; obtain owner sign-off.

Check reinstall treatment where app reports are involved. A bridge explains valid differences and implementation defects; it does not force agreement by changing definitions. Unresolved eligibility, uniqueness, value, delay, privacy, or approval blocks a bidding-change proposal. Attribution is not causal incrementality.

<a id="lesson-4"></a>

## Worked example

The shared fictional case has these counts:

| Measure | Campaign A | Campaign B | Total |
| --- | ---: | ---: | ---: |
| Registrations | 240 | 160 | 400 |
| Eligible unique FTDs | 60 | 20 | 80 |

The totals are `240 + 160 = 400` and `60 + 20 = 80`. They use the approved business definition and a mature observation window.

Here is a populated fictional dictionary for a **separate synthetic QA fixture**, not extra customers added to Campaigns A and B. Internal schema `v1` uses `market=training`. Base parameters are `event_id`, `customer_key`, `event_time`, `timezone`, `market`, `schema_version`, and `consent_state`. All customer keys and IDs below are synthetic.

| Required field | `registration_completed` | `deposit_settled` | `first_deposit_qualified` |
| --- | --- | --- | --- |
| Trigger | Backend account creation succeeds | Payment ledger confirms settlement | Backend confirms unique eligible identity and first settled, unreversed deposit |
| Source | Backend account service | Backend payment ledger | Backend eligibility service and approved BI model |
| Unique key | `customer_key=USER-041` | `transaction_id=TX-041` | `customer_key=USER-041`, once per qualified first-depositor outcome |
| Required parameters | Base parameters | Base parameters plus `transaction_id`, `amount`, `currency`, `status` | Base parameters plus `transaction_id`, `qualification_status` |
| Destination | Internal QA/BI; approved GA4 mapping | Internal payment QA/BI only | Internal QA/BI; approved platform/MMP mapping |
| Consent condition | Internal QA permission; external only with required consent and sharing approval; otherwise suppress | Internal payment QA permission; no external transmission in this fixture | Internal QA permission; external only with required consent and sharing approval; otherwise suppress |
| Time zone | `UTC` | `UTC` | `UTC` |
| Reversal rule | Preserve successful-registration history; apply approved deletion/invalidation rules if needed | Retain transaction audit record, mark reversed, exclude from active settled count | Remove reversed/disqualified identity from eligible FTD count; request supported external correction through owner |

The QA lead owns the fixture; Engineering owns retry handling; the measurement owner approves mappings. Internal permission is not a blanket legal permission for live data. External destinations receive only the minimum approved mapped fields, not the whole internal payload. A deposit `amount` in `USD` is a ledger amount, not revenue or advertising conversion value.

| Step | Expected evidence | Actual evidence | QA result |
| --- | --- | --- | --- |
| Click | `utm_source=google`, `utm_medium=cpc`, synthetic `gclid=TEST-G-041` survives redirect | Same fields reach the approved test destination | Pass |
| Registration | `registration_completed`, `USER-041`, `EV-041-R` | One event after account success | Pass |
| Verification | `verification_completed`, status `valid` | Event after required checks pass | Pass |
| Deposit | `deposit_settled`, `TX-041`, currency `USD` | Two deliveries of the same transaction after retry | Investigate duplicate |
| Qualified FTD | `first_deposit_qualified`, one `USER-041` outcome | Platform has one conversion; backend retains one transaction after deduplication | Pass after deduplication |

Two deliveries represent one transaction: unique settled count `1`, eligible FTD count `1`. Record the retry, key `TX-041`, Engineering owner, and retest evidence.

A discrepancy report shows platform `100`, MMP `88`, and backend `80`. These are views of the same conceptual FTD cohort whose definitions/windows may differ. Their arithmetic sum is `268`, but that is not a depositor count. The backend count is the candidate business count only if its eligibility contract is approved. The reasons for the gaps are not supplied; investigate rather than invent them.

<a id="lesson-5"></a>

## Practice

Use paper or a local spreadsheet only. Return a three-event dictionary, a QA record, a reconciliation ticket, and a corrected URL with a short test plan. No account, deposit, or live change is required.

For tasks 1–2, reuse the fixture contract above with `USER-077`, first transaction `TX-077`, and event IDs `EV-077-R`, `EV-077-D`, and `EV-077-F`. All required eligibility checks pass, identity is unique, and internal QA permission and required external consent/sharing approval are granted. The click's lowercase UTM fields from the worked example arrive unchanged after the redirect, without a click ID. The first deposit amount is `25`, currency `USD`; settlement status is `settled`, qualification status is `eligible`. The retry retains the same transaction and event IDs. A full reversal later changes both statuses to `reversed`. All times are in `UTC`; `market=training`, `schema_version=v1`, and `consent_state=granted`.

1. Fill all eight dictionary fields for all three events: trigger, source, unique key, required parameters, destination, consent condition, time zone, and reversal rule. State what happens to external transmission if consent becomes denied or unknown.
2. QA this journey: click at `2026-12-01 10:00 UTC`; registration at `10:03`; valid verification at `10:08`; settlement and qualification at `10:12`; retry at `10:13`; full reversal at `2026-12-03 09:00 UTC`. Use columns: expected evidence, actual evidence, count before/after reversal, finding, owner, next check. Historical registration and verification are not invalidated by this payment reversal.
3. Reconcile platform `100`, MMP `88`, and backend `80`. The report is intended to cover the same conceptual FTD cohort, but definitions, windows, time zones, and cutoff have not been verified. Write a ticket with facts, at least six ordered checks, unresolved questions, owner, next checkpoint, and today’s bidding decision. Use the measurement owner and a proposed checkpoint of `2026-12-04 12:00 UTC`.
4. Check `https://example.test/join?utm_source=Google&utm_medium=CPC&utm_campaign=Winter&email=person@example.test`. Apply the course convention taught above. Identify naming and privacy problems, supply a safe synthetic replacement, and list redirect/consent tests. Missing `utm_id` is not itself a universal technical error; use the supplied ID for this course draft.

<a id="lesson-6"></a>

## Answers and reasoning

<details>
<summary>Show complete solutions and reasoning</summary>

### 1. Complete event dictionary

| Required field | `registration_completed` | `deposit_settled` | `first_deposit_qualified` |
| --- | --- | --- | --- |
| Trigger | Successful backend account creation at `10:03` | Ledger confirms first settlement at `10:12` | Backend confirms unique eligible identity and first settled, unreversed deposit at `10:12` |
| Source | Backend account service | Backend payment ledger | Backend eligibility service and approved BI model |
| Unique key | `customer_key=USER-077` | `transaction_id=TX-077` | `customer_key=USER-077`, one eligible first-depositor outcome |
| Required parameters | `event_id=EV-077-R`, `customer_key=USER-077`, `event_time=2026-12-01 10:03`, `timezone=UTC`, `market=training`, `schema_version=v1`, `consent_state=granted` | `event_id=EV-077-D`, `customer_key=USER-077`, `event_time=2026-12-01 10:12`, `timezone=UTC`, `market=training`, `schema_version=v1`, `consent_state=granted`, `transaction_id=TX-077`, `amount=25`, `currency=USD`, `status=settled` | `event_id=EV-077-F`, `customer_key=USER-077`, `event_time=2026-12-01 10:12`, `timezone=UTC`, `market=training`, `schema_version=v1`, `consent_state=granted`, `transaction_id=TX-077`, `qualification_status=eligible` |
| Destination | Internal QA/BI; approved GA4 mapping with minimal mapped fields | Internal payment QA/BI only | Internal QA/BI; approved platform/MMP mapping with minimal mapped fields |
| Consent condition | Approved internal QA; external only with required consent and sharing approval; denied/unknown means suppress and label coverage | Approved internal payment QA; no external transmission | Approved internal QA; external only with required consent and sharing approval; denied/unknown means suppress and label coverage |
| Time zone | `UTC` | `UTC` | `UTC` |
| Reversal rule | Preserve history; apply approved deletion/invalidation rules separately | Retain audit record, mark `reversed`, remove from active settled count | Mark `reversed`, remove from eligible FTD count, request owner-managed supported external correction |

Keep original event times; record the reversal time separately. Retry deduplication uses `TX-077`, not arrival time. No deposit amount is treated as revenue.

### 2. Filled QA record

| Expected evidence | Actual evidence | Count before → after reversal | Finding | Owner | Next check |
| --- | --- | --- | --- | --- | --- |
| Approved UTM fields survive the redirect | Lowercase fields arrive unchanged at `10:00`; no click ID | Observed click `1 → 1`; no FTD implied | Pass for supplied fields | QA lead | Retest denied/unknown consent separately |
| One successful registration and valid verification | Registration `10:03`; verification `10:08` | Registration `1 → 1`; verification `1 → 1` | Payment reversal does not invalidate this history | QA lead | Confirm retained history |
| One settled transaction per transaction key | `TX-077` delivered at `10:12` and retried at `10:13` | Active settled transactions `1 → 0`; historical transaction remains `1`, marked reversed | Two deliveries, one transaction | Engineering | Replay retry; verify no second counted transaction |
| One eligible FTD per customer identity | Eligibility passed at `10:12`; full reversal on December 3 | Eligible FTDs `1 → 0` | Remove reversed qualification | Measurement owner | Verify BI exclusion and supported external correction status |

The unique count before reversal is one, because both deposit messages share `TX-077`. After full reversal, no active settled deposit or eligible FTD remains. An earlier platform receipt does not preserve eligibility. Keep sanitized retry/reversal evidence; no live account corrections are performed by the learner.

### 3. Filled reconciliation ticket

**Facts:** Platform reports `100`, MMP `88`, backend `80`. Arithmetic differences are `100 − 80 = 20` and `88 − 80 = 8`; they are unexplained gaps, not proven excess players. `100 + 88 + 80 = 268` is not a depositor total.

**Ordered checks:** (1) Confirm product, market, and event definitions. (2) Confirm unique identity and eligibility rules. (3) Inspect duplicate/retry and reversal handling. (4) Align click/install/conversion dates, cohort maturity, and time zone. (5) Align attribution model and window. (6) Check reporting cutoff, lag, and freshness. (7) Inspect consent, privacy coverage, and redirects. (8) Verify reinstall treatment and vendor mappings using a permitted synthetic sample.

**Unresolved questions:** Which definitions and windows produced the totals? Is the backend eligibility contract approved? Which gaps reflect valid scope differences versus defects? No numerical reconciliation adjustments are supplied, so none should be invented.

**Owner/checkpoint:** Measurement owner coordinates Engineering and platform/MMP owners; review the documented bridge at `2026-12-04 12:00 UTC`. **Decision today:** No bidding change. Resume consideration only after owner sign-off on eligibility, uniqueness, value, delay, privacy, and approved mappings.

### 4. Corrected URL and tests

`Google`, `CPC`, and `Winter` all conflict with this course’s lowercase convention and can split reporting. The email field is a privacy problem even though this example address is fictional. Real emails must not enter URLs or ordinary analytics payloads.

Safe training replacement: `https://example.test/join?utm_source=google&utm_medium=cpc&utm_campaign=winter&utm_id=camp-test-01`.

Check that the approved destination receives all four UTM fields after redirects, without email or real click IDs. Test granted, denied, and unknown consent: external transmission must follow required permission and sharing rules. Confirm no forbidden fields leak into analytics requests. Preserve supported auto-tagging only within the controlled integration; do not invent or normalize real GCLID/MSCLKID values.

</details>

<a id="lesson-7"></a>

## Ready to move on

Pass when all three dictionary events contain all eight fields, including explicit `UTC` and permission-dependent transmission rules. Your QA record must deduplicate `TX-077`, show eligible FTDs changing from one to zero after reversal, and retain historical registration/verification correctly.

Your ticket must include at least six ordered checks, an owner/checkpoint, unresolved questions, and a no-change decision. Explain why `268` is not a depositor count. Correct and explain every numeric error. Remove the email field and normalize all three UTM values under the course convention; include redirect and consent tests.

Missing legal/product/platform permission, unresolved personal-data exposure, consent, eligibility, or owner approval is a blocker. Passing prepares you for later supervised work; it does not authorize live edits, launches, or account access.

<a id="lesson-8"></a>

## Optional reference reading

These links are optional; the exercises above contain all required inputs.

- [Measurement and analytics terminology](../../en/glossary/03-measurement-and-analytics.md)
- [App acquisition and tracking](../../en/playbooks/02-app-acquisition-and-tracking.md)
- [Search campaign operations](../../en/playbooks/01-search-campaign-operations.md)
- [Google Ads: primary/secondary actions and the custom-goal exception](https://support.google.com/google-ads/answer/11461796?hl=en)
- [Google Analytics: campaign URL parameters](https://support.google.com/analytics/answer/10917952?hl=en)
- [Google Analytics: avoiding PII](https://support.google.com/analytics/answer/6366371?hl=en)
- [Apple: user privacy, covered tracking, and prohibited identifier workarounds](https://developer.apple.com/support/user-privacy-and-data-use/)

---

[Previous: P2](p2-search-campaign-draft.md) · [Next: P4](p4-bidding-and-budget-control.md)
