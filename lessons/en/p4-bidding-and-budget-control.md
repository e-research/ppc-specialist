# P4 — Choose a bidding signal and control the budget

<!-- lesson-navigation -->
[Course index](README.md) · [Category library](../../en/README.md) · [Русская версия](../ru/p4-bidding-and-budget-control.md)

[Previous: P3](p3-measurement-and-tracking.md) · [Next: P5](p5-app-acquisition.md)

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


Prerequisites: P0–P3. Estimated study and practice time: 90–120 minutes. Artifact: a bid recommendation, pacing calculation, and controlled change request.

<a id="lesson-1"></a>

## What you will be able to do

- Choose between manual control, conversion-oriented automation, and value-oriented automation for a stated business objective.
- Compare registration and eligible unique FTD signals by quality, volume, value, and delay.
- Calculate an internal monthly pacing forecast and explain its assumptions.
- Write a controlled change request with an owner, approval, rollback, review checkpoint, and stop conditions.

<a id="lesson-2"></a>

## Key terms

| Term | Plain-language meaning |
| --- | --- |
| **PPC** — Pay per click | Advertising in which media cost is commonly tied to clicks. |
| **Bid** | The amount or rule used to compete for an eligible auction opportunity. |
| **Manual bidding** | A person sets or adjusts bids under an approved control process. It does not repair bad tracking. |
| **Automated bidding** | A platform uses an algorithm to adjust bids toward a selected outcome or value. The algorithm can only use the signal it receives. |
| **CPA** — Cost per action / cost per acquisition | Media spend divided by a named action or acquisition count. Always name the action. |
| **tCPA** — Target cost per action / acquisition | A target average cost for the named action or acquisition. It is not a guaranteed ceiling for every conversion. |
| **ROAS** — Return on ad spend | Attributed value divided by media spend. The value definition and currency must be stated. |
| **tROAS** — Target return on ad spend | A target ratio of named attributed value to media spend. It depends on trustworthy value data. |
| **FTD** — First-time depositor / first-time deposit | In this lesson, an eligible unique first-time depositor under the agreed business definition. |
| **CVR** — Conversion rate | Named conversions divided by named eligible interactions. The stage must be included, such as click-to-FTD CVR. |
| **CTR** — Click-through rate | Clicks divided by impressions, reported as a percentage. |
| **MMP** — Mobile measurement partner | A service that measures mobile attribution and related app events. |
| **NGR** — Net gaming revenue | Net gaming revenue after the agreed deductions. It is not automatically accounting profit. |
| **USD** — United States dollar | The currency used in the fictional course case. |
| **ID** — Identifier | A stable label for a campaign, event, or change record. Never use a real player identifier in this exercise. |
| **QA** — Quality assurance | Checks that settings, destinations, events, and controls behave as intended. |

<a id="lesson-3"></a>

## Lesson

### 1. Match the strategy to the decision

Start with the business decision, not the strategy label. Manual bidding can be useful when a supervised draft needs transparent, limited changes. It does not remove attribution, eligibility, or destination problems. Automated conversion bidding can help when the selected action is reliable, commercially meaningful, and recorded with an acceptable delay. Value bidding can help when value, currency, timing, and reversals are trustworthy.

A **tCPA** strategy should name its action. A target for registrations is not the same as a target for eligible unique FTDs. A **tROAS** strategy should name its value basis. Deposits are not revenue, and a deposit total should not be presented as NGR or profit.

No universal conversion count, learning period, bid increase, or target is valid for every account. The account owner must approve the target from the contribution definition, risk tolerance, cohort maturity, and observed evidence.

### 2. Judge a signal before bidding on it

A useful bidding signal has five properties: it is eligible under the agreed definition, unique where required, recorded correctly, commercially meaningful, and available soon enough for the decision. More frequent registrations may give an algorithm more observations, but they can be a poor proxy if many registrants never pass verification or deposit.

An FTD signal may be better aligned with the business but arrive later and in smaller volume. That delay creates a tradeoff. Record the event definition, attribution window, cohort basis, reporting lag, reversals, and source of truth before changing strategy. If platform FTDs, an MMP, and a backend disagree, diagnose the definitions first. Do not make the bid change the first response.

Use a two-level view: a primary business outcome for the decision and diagnostic signals for finding friction. For example, eligible unique FTDs may be primary, while registrations, click-to-registration CVR, verification completion, and spend are diagnostics. A rising CTR or cheap registration is not enough to call a campaign successful.

### 3. Control a monthly envelope, not just a daily number

A daily budget is an operating control. A monthly budget is the financial envelope in this exercise. For an internal linear forecast:

```text
Daily run rate = spend so far / completed days
Linear month forecast = daily run rate × total days
Remaining allowance = monthly budget − spend so far
Remaining daily average = remaining allowance / remaining days
```

This forecast assumes the observed rate is constant, the month has the stated number of days, and no seasonality, auction change, platform rule, conversion delay, or approved adjustment changes delivery. It is an internal planning calculation. It is not a platform spending guarantee and is not an instruction to set a live budget.

A forecast above the envelope triggers investigation and an approval request. It does not justify an automatic bid cut or increase. Record the review time, budget owner, and next check.

### 4. Diagnose in an ordered sequence

When performance changes, check measurement first: event definitions, duplicates, eligibility, source scope, timestamps, lag, currency, and reversals. Then inspect mix and lag: brand versus non-brand, query intent, device, geography, cohort age, and whether recent FTDs have had time to appear. Next inspect queries and destination behavior: irrelevant searches, broken forms, consent behavior, verification, payment friction, and required controls. Only then assess bidding.

Preserve age, location, identity, consent, and player-protection controls. Ad location targeting is not proof of product or wagering geolocation. Missing market or platform approval, unresolved personal-data exposure, or an unsafe destination is a blocker, not a metric tradeoff.

### 5. Make one controlled change

A controlled request states the current setting, proposed setting, evidence, expected effect, scope, owner, approver, review date, rollback trigger, and stop conditions. Change one interpretable element when practical. A supervisor approves any live change; this lesson produces a paper request only.

Example stop conditions include a missing approval, a privacy or consent defect, a material tracking mismatch, spend above the approved envelope, or deterioration in the named primary outcome after the agreed maturation period. A rollback must identify the prior setting and the person authorized to restore it. If the prior setting is not supplied, record rollback as unresolved rather than inventing an executable setting.

<a id="lesson-4"></a>

## Worked example

The shared fictional cohort is aligned in definition, currency, and observation maturity:

| Measure | Campaign A | Campaign B | Total |
| --- | ---: | ---: | ---: |
| Spend | USD 4,000 | USD 4,000 | USD 8,000 |
| Registrations | 240 | 160 | 400 |
| Eligible unique FTDs | 60 | 20 | 80 |
| NGR under the illustrative agreed definition | USD 9,000 | USD 3,000 | USD 12,000 |

Registration CPA is USD 4,000 ÷ 240 = **USD 16.67** for A and USD 4,000 ÷ 160 = **USD 25.00** for B. CPA-FTD is USD 4,000 ÷ 60 = **USD 66.67** for A and USD 4,000 ÷ 20 = **USD 200.00** for B. B has fewer and more expensive qualified acquisitions even though its registration count is substantial.

The total CPA-FTD is USD 8,000 ÷ 80 = **USD 100.00**. The simple mean of the two campaign CPAs uses unrounded inputs: `(4,000/60 + 4,000/20) / 2 = 133.333…`, which rounds only at the final step to **USD 133.33**. That mean is not total performance because the campaigns have different FTD volumes. Total NGR-based ROAS is USD 12,000 ÷ USD 8,000 = **1.5×**, or 150%. This is an illustrative NGR measure, not accounting profit.

A suitable paper recommendation is: keep eligible unique FTD as the proposed primary signal only after measurement QA confirms its definition, uniqueness, delay, and reversals. Use registrations as a diagnostic, not as a substitute. Investigate Campaign B’s query mix, destination, verification, payment friction, and cohort lag before changing its bids. No target CPA or target ROAS is invented from this small example.

For pacing, assume an invented 30-day month, an internal monthly budget of USD 12,000, and USD 8,000 spent after 10 completed days:

```text
Linear forecast = USD 8,000 / 10 × 30 = USD 24,000
Potential overrun = USD 24,000 − USD 12,000 = USD 12,000
Remaining allowance = USD 12,000 − USD 8,000 = USD 4,000
Remaining days = 30 − 10 = 20
Average allowance for each remaining day = USD 4,000 / 20 = USD 200
```

The request should ask the budget owner to review delivery and approve a controlled pacing action. It should not directly change a live setting.

**Filled controlled change request — draft only**

- **Scope:** fictional portfolio pacing review covering Campaign A and Campaign B; no real account or player data. The evidence is portfolio-level, so this is not a B-only request.
- **Current setting:** prior bid and pacing settings are not supplied; rollback setting is therefore unresolved. The current internal forecast is above the monthly envelope.
- **Evidence:** USD 8,000 spent across the portfolio after 10 of 30 days; linear forecast USD 24,000 against USD 12,000.
- **Proposed action:** pause live editing; review measurement, mix, query, destination, and approved pacing options with the owner. If an approved change is selected, apply only the documented pacing change.
- **Owner:** trainee prepares evidence; campaign owner decides.
- **Approval:** budget owner and required compliance/platform approvers.
- **Review checkpoint:** the next approved pacing checkpoint, 24 hours after the evidence and conversion lag review, with spend forecast compared against the USD 12,000 envelope.
- **Rollback:** unresolved until the owner supplies the prior approved bid and pacing settings; do not invent a rollback. After those settings are recorded, the authorized owner restores them if the guardrail is breached.
- **Measurable guardrail and stop conditions:** stop and escalate if the 30-day forecast remains above USD 12,000 at the checkpoint, or if tracking differs by more than 10% between the approved sources. Also stop for missing permission, a privacy/consent defect, or any unapproved live change.

<a id="lesson-5"></a>

## Practice

Use paper or a local spreadsheet. Use only the fictional data below. Submit one table and one change request, not live account edits. **Dataset X/Y is separate from the shared A/B dataset. The USD 100 total weighted CPA-FTD gate in Ready to move on refers to shared Campaigns A and B, not X/Y.**

1. **Select the signal using separate dataset X/Y.** Campaign X spent USD 3,000, produced 300 registrations, and produced 15 eligible unique FTDs. Campaign Y spent USD 3,000, produced 150 registrations, and produced 30 eligible unique FTDs. Calculate registration CPA and CPA-FTD for each. State which signal should be primary for a business seeking qualified FTDs and why. If you calculate the X/Y total CPA-FTD, use USD 6,000 ÷ 45.
2. **Calculate pacing.** In a 30-day month with a USD 12,000 internal budget, USD 8,000 is spent after 10 completed days. Write the linear forecast, potential overrun, remaining allowance, and remaining daily average.
3. **Diagnose before bidding.** A platform reports 100 FTD conversions, an MMP reports 88, and the backend reports 80 eligible unique FTDs for the conceptual same cohort. List at least five checks before changing a bid strategy.
4. **Write the request.** Using the worked pacing case, write a six-to-nine-line controlled change request containing portfolio scope, evidence, owner, approver, a review checkpoint explicitly timed relative to the evidence/lag review, rollback status, one measurable guardrail, and two stop conditions.
5. **Explain the constraint.** In two or three sentences, explain why a tROAS recommendation cannot be made from the shared NGR values alone.

<a id="lesson-6"></a>

## Answers and reasoning

<details>
<summary>Complete solutions and reasoning</summary>

### 1. Signal selection for separate dataset X/Y

Campaign X registration CPA = USD 3,000 ÷ 300 = **USD 10.00**. Its CPA-FTD = USD 3,000 ÷ 15 = **USD 200.00**.

Campaign Y registration CPA = USD 3,000 ÷ 150 = **USD 20.00**. Its CPA-FTD = USD 3,000 ÷ 30 = **USD 100.00**.

The X/Y total CPA-FTD, if requested, is USD 6,000 ÷ 45 = **USD 133.33** after rounding the final result. The simple campaign mean uses unrounded inputs: `(3,000/15 + 3,000/30) / 2 = 150`, so it is **USD 150.00**. These X/Y figures are separate from the shared A/B gate of USD 100.00.

For a business seeking qualified FTDs, eligible unique FTD is the better primary signal if its definition, deduplication, value, and delay pass QA. Registration is cheaper in X but produces less qualified acquisition per dollar. Registration remains a diagnostic signal.

### 2. Pacing

Linear forecast = USD 8,000 ÷ 10 × 30 = **USD 24,000**. Potential overrun = USD 24,000 − USD 12,000 = **USD 12,000**. Remaining allowance = USD 12,000 − USD 8,000 = **USD 4,000**. Remaining days = 20, so average remaining allowance = USD 4,000 ÷ 20 = **USD 200 per day**. These figures use a constant-rate internal forecast and do not guarantee platform delivery.

### 3. Diagnosis

Acceptable checks include: eligibility rules; unique-person and event deduplication; duplicates, retries, reversals; event timestamp versus click date or cohort; attribution window and model; time zone; reporting cutoff and lag; platform, MMP, and backend scope; consent and coverage; and whether the three counts are overlapping views. The counts must not be added to claim 268 depositors. Bidding waits until the canonical outcome and its delay are understood.

### 4. Controlled request

A good answer can read: “Scope: fictional portfolio Campaigns A and B. Evidence: USD 8,000 spent after 10 of 30 days; constant-rate forecast is USD 24,000 versus the USD 12,000 envelope. Owner: trainee prepares the evidence; campaign owner decides. Approvers: budget owner plus required compliance and platform reviewers. Review checkpoint: the next approved checkpoint, 24 hours after the lag review. Rollback: unresolved until the prior approved setting is supplied; do not invent it. Guardrail: stop if the forecast remains above USD 12,000 or sources differ by more than 10%. Stop for missing permission or a privacy/consent defect.” It is acceptable to name a different measurable guardrail if it is supplied and approved.

### 5. Value constraint

The shared NGR is an illustrative agreed value basis, but a tROAS target also needs a trustworthy currency, timing, reversals, attribution scope, and approved business constraint. The example does not supply enough evidence to choose a target, and 1.5× NGR-based ROAS is not automatically profit or a target recommendation.

</details>

<a id="lesson-7"></a>

## Ready to move on

You pass P4 when your artifact meets all of these conditions:

- You correctly calculate both shared A/B campaigns’ registration CPA and CPA-FTD, the shared total weighted CPA-FTD of USD 100.00, and the pacing results of USD 24,000, USD 12,000, USD 4,000, and USD 200.
- You explain why eligible unique FTD can be a better business signal than registration, while naming its volume and delay tradeoff.
- You list at least five valid reconciliation checks and refuse to add the 100, 88, and 80 reports as separate depositors.
- Your change request names portfolio scope, evidence, owner, approver, a review checkpoint explicitly timed relative to the evidence/lag review, rollback status, a measurable guardrail, and stop conditions.
- You identify that missing permission, privacy/consent exposure, an unresolved material tracking mismatch, or an unsafe destination blocks a live change.

Passing prepares you for later supervised work. It does not authorize live bidding, budget edits, or campaign launch.

<a id="lesson-8"></a>

## Optional reference reading

- [Search campaign operations](../../en/playbooks/01-search-campaign-operations.md)
- [Metrics and formulas](../../en/03-metrics-and-formulas.md)
- [Campaign brief and launch QA](../../en/templates/01-campaign-brief-and-launch-qa.md)
- [Reporting and experiment templates](../../en/templates/02-reporting-and-experiments.md)

---

[Previous: P3](p3-measurement-and-tracking.md) · [Next: P5](p5-app-acquisition.md)
