# Campaign brief and launch QA templates

[Language selection](../../README.md) · [English index](../README.md) · [Русская версия](../../ru/templates/01-campaign-brief-and-launch-qa.md) · [Abbreviations](../glossary/00-abbreviations.md)

<details>
<summary>Chapter contents</summary>

- [Template A — campaign brief](#section-1)
- [Template B — pre-launch checklist](#section-2)
- [Template C — event contract](#section-3)
- [Template D — controlled change log](#section-4)

</details>

<details>
<summary>Abbreviations used in this chapter</summary>

| Abbreviation | English expansion |
| --- | --- |
| ATT | App Tracking Transparency |
| ID | Identifier |
| MMP | Mobile measurement partner |
| QA | Quality assurance |
| RG | Responsible gambling |
| TBD | To be determined |
| URL | Uniform resource locator |

</details>

Copy a template into an approved internal workspace and complete every required field. Use `Not applicable — reason` rather than silently omitting a check. These are teaching templates, not any employer’s internal procedures.

Do not publish completed briefs containing account IDs, player information, confidential spend, approval records, or credentials in a public repository.

<a id="section-1"></a>

## Template A — campaign brief

```markdown
# Campaign brief: <name>

Status: Draft — not approved for launch
Owner:
Reviewer:
Version / date:

## Product and permission

Legal entity / license holder:
Brand:
Product and classification:
Country and state/province:
Domain / app identifier:
Local authorization, scope, expiry, internal evidence link:
Platform approval, scope, internal evidence link:
Approved age requirement:
Player-protection / suppression owner:
Required RG wording and local resource:
Privacy/data-use approver:

## Objective and economics

Business objective:
Primary decision metric:
Metric definition and owner:
Target source and approval:
Conversion action(s) used for bidding:
Secondary/diagnostic outcomes:
Value basis and currency:
Attribution model / window:
Cohort horizon / maturity rule:
Approved budget and period:
Pacing schedule and review frequency:
Budget-change approver:

## Delivery design

Platform and campaign type:
Intent groups:
Included keywords / targeting:
Negative keywords / exclusions:
Audience use and privacy basis:
Country/state/province targeting:
Presence/interest setting where applicable:
Age settings and eligibility limitations:
Language:
Placement/network settings:
Schedule and time zone:
Bid strategy and rationale:

## Creative and journey

Approved ad/asset version:
Claim substantiation:
Promotion terms and permission if any:
Destination / store page:
Mobile and desktop variants:
Deep link and fallback if applicable:
Required disclosures and RG information:
Creative / compliance approval:

## Measurement and controls

Event dictionary version:
Source of truth for spend:
Source of truth for eligible acquisitions:
Consent / ATT handling where applicable:
Event IDs and deduplication:
Revenue/value and currency validation:
Test-data exclusion:
Reversal/adjustment handling:
Reporting lag:
QA evidence location:
Stop conditions:
Rollback procedure and owner:
Launch approver:
Launch date/time only after approval:
```

<a id="section-2"></a>

## Template B — pre-launch checklist

```markdown
# Launch QA: <campaign>

Reviewer:
Date / time / time zone:
Status: Blocked until all required checks pass

## Permissions

- [ ] Exact legal entity, product, and jurisdiction confirmed.
- [ ] Current local authorization reviewed by responsible owner.
- [ ] Current platform/account/domain/app approval confirmed.
- [ ] Placement and market eligibility checked in current policy.
- [ ] Required age, RG, promotion, and disclosure rules applied.
- [ ] Player-protection suppression ownership confirmed.
- [ ] Audience and event-data sharing approved.

## Account and delivery

- [ ] Correct account, billing currency, and time zone.
- [ ] Approved spend envelope and pacing controls.
- [ ] Correct locations and presence/interest behavior.
- [ ] Appropriate age/language/schedule/network controls.
- [ ] Keywords and match types reviewed for this platform.
- [ ] Shared and local negatives checked for conflicts.
- [ ] Audience targeting/observation settings reviewed where applicable.
- [ ] Bid strategy and actual selected goals checked.
- [ ] Imported settings reviewed rather than assumed equivalent.

## Creative and destination

- [ ] All assets and possible combinations reviewed.
- [ ] No guaranteed wins, loss recovery, financial rescue, or minor-appealing content.
- [ ] No prohibited public inducement copy for the market.
- [ ] Licensing/product claims substantiated.
- [ ] Final URL and redirects match the approved destination.
- [ ] Required disclosures, RG message, and approved help resources present.
- [ ] Mobile page, form, app-store page, deep link, and fallback tested as applicable.
- [ ] Required age, identity, location, consent, and exclusion controls remain intact.

## Measurement

- [ ] Success event is a real business outcome, not merely a button click.
- [ ] Test and duplicate events excluded from production optimization.
- [ ] Event IDs, currency, value, timestamp, and mappings validated.
- [ ] Consent-denied/ATT-denied behavior checked where applicable.
- [ ] URLs, titles, UTMs, and parameters free of unapproved personal data.
- [ ] Client/server duplicates and retries tested.
- [ ] Platform, MMP, and backend definitions documented.
- [ ] Baseline report, data delay, and monitoring owner recorded.

## Authorization

Blocking issue(s):
Owner(s):
Evidence link(s), internal only:
Final approver:
Approval timestamp:
Authorized launcher:
First post-launch check:
Rollback owner:
```

<a id="section-3"></a>

## Template C — event contract

```markdown
# Event contract: <event_name>

Business meaning:
Owner / approver:
Schema version:
Effective date:
Source system:
Precise trigger:
Unique event/transaction key:
Unique customer rule where relevant:
Required fields and types:
Timestamp / time zone:
Value and currency definition:
Eligibility/exclusion rules:
Allowed destination systems:
Privacy/consent conditions:
Vendor event mapping:
Bidding use by campaign:
Retry and deduplication behavior:
Settlement and reversal behavior:
Expected reporting delay:
QA scenarios:
Internal evidence location:
Change approval and rollback:
```

<a id="section-4"></a>

## Template D — controlled change log

| Date/time and zone | Campaign ID, internal only | Change and previous setting | Reason / evidence | Expected effect | Approver | Review date | Rollback trigger | Result |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| TBD | TBD | TBD | TBD | TBD | TBD | TBD | TBD | Pending |

Change one interpretable element at a time when practical. If several changes are necessary for containment, record them together and explain why. Do not delay a required safety fix to preserve an experiment.
