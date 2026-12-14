# P2 — Build a search campaign on paper

<!-- lesson-navigation -->
[Course index](README.md) · [Category library](../../en/README.md) · [Русская версия](../ru/p2-search-campaign-draft.md)

[Previous: P1](p1-metrics-and-business.md) · [Next: P3](p3-measurement-and-tracking.md)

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


Prerequisites: P0–P1. Estimated study/practice time: 90–120 minutes. Artifact: an intent table, two ad drafts, and a filled campaign brief with a launch QA checklist.

<a id="lesson-1"></a>

## What you will be able to do

- Separate an account, campaign, ad group, ad, keyword, and actual search term.
- Group fictional queries by intent and choose keep, exclude, or investigate decisions.
- Draft neutral responsive search ad inputs with a clear call to action (CTA) and message match.
- Complete a paper campaign brief and identify launch blockers without making live changes.

<a id="lesson-2"></a>

## Key terms

| Term | Plain meaning |
| --- | --- |
| PPC — Pay per click | Advertising commonly bought on a click-based charging model. |
| Account | The platform container for access, billing, and campaigns. |
| Campaign | A group of activity with shared controls such as objective, budget, and location. |
| Ad group | A themed subdivision containing related keywords and ads. |
| Ad | The message shown to a user. A responsive search ad can combine approved headlines and descriptions into several layouts. |
| Keyword | The advertiser’s targeting input. It is not necessarily the words the user typed. |
| Search term/query | The user’s actual entry in the search box. |
| Match type | A platform rule that controls which searches may match a keyword. |
| Broad match | Google matching that may reach related searches beyond literal wording. |
| Phrase match | Google matching based on the keyword’s meaning with more reach than exact. It is not simply an unchanged phrase inside a longer query. |
| Exact match | Google matching to the same meaning or intent. It does not mean character-for-character identity. |
| Negative keyword | An exclusion used to prevent unwanted search matching. Positive and negative matching rules are separate. |
| LP — Landing page | The page designed to receive campaign traffic. |
| CTA — Call to action | The action requested from the user, such as “Explore features”. |
| Message match | Consistency between the query, ad promise, and destination. |
| QA — Quality assurance | A check that settings, content, destination, and evidence are correct before approval. |
| RG — Responsible gambling | Player-protection information and controls for responsible gambling. |
| URL — Uniform resource locator | The address of a destination, such as a landing page. |
| USD — United States dollar | The currency used for the fictional course figures. |
| FTD — First-time depositor / first-time deposit | A new depositor or a first deposit, depending on the agreed business definition. |
| CPA — Cost per action / cost per acquisition | Ad spend divided by the named action count; registration CPA uses completed registrations. |
| CTR — Click-through rate | Clicks divided by impressions, usually expressed as a percentage. |
| CPA-FTD — Cost per acquisition of a first-time depositor | Ad spend divided by eligible unique FTDs under the agreed definition. |
| NGR — Net gaming revenue | Net gaming revenue after agreed deductions. It is not automatically accounting profit. |

P2 is a learning stage. It is not the “Priority 2” meaning sometimes used in another role map.

<a id="lesson-3"></a>

## Lesson

### 1. Build the hierarchy before writing copy

A platform account contains campaigns. A campaign holds controls such as location, objective, and budget. An ad group groups related intent. An ad contains approved text assets. A keyword is a targeting input, while a search term is the user’s actual query.

Keep intent and destination coherent inside an ad group. Separate brand and non-brand campaigns when reporting, budgets, permissions, or economics need independent control. A naming pattern can help humans read a draft, but a name does not prove permission:

```text
ca-on_examplebrand_sports_google_ftd_brand_en
```

The `ftd` label here is only a draft objective label. It does not prove that the FTD event is ready for bidding.

### 2. Read intent, then choose a decision

Classify queries by the task behind them. Brand navigation, product research, account support, employment, and safety/help are different tasks. A high-intent query still does not prove legal eligibility or safe targeting.

Use three paper decisions:

- **Keep:** relevant to the approved product and acquisition task, subject to approval.
- **Exclude:** clearly irrelevant, such as employment or account support in an acquisition group.
- **Investigate:** ambiguous, potentially sensitive, or dependent on market, platform, or destination evidence.

A negative keyword is not a universal eraser. Record its scope and reason. Campaign scope applies across that campaign; ad-group scope applies only inside one ad group. A negative conflict occurs when an exclusion blocks a desired query, so check shared lists, campaign negatives, and ad-group negatives before approval.

### 3. Match types control reach, not safety

Broad, phrase, and exact are conceptual controls over eligible matching. Modern Google exact and phrase matching are meaning-based. Exact does not promise literal identity, and phrase does not mean an unchanged phrase must appear. Close variants may still match. Negative matching has separate semantics.

For a paper draft, begin with the smallest coherent intent groups. Do not invent a detailed bid strategy at P2. The goal is to make the query, message, destination, and conversion objective understandable to the reviewer.

### 4. Write the ad and inspect the destination together

A responsive search ad uses several approved headlines and descriptions that a platform may combine. Review combinations, not only isolated assets. Use a substantiated product description and a CTA that states the next step. Avoid guaranteed wins, loss recovery, financial rescue, pressure, or unapproved inducements.

For each draft, check the final URL and the full path. The LP must describe the same product, language, and jurisdiction as the ad. It must retain approved age, identity, location, consent, verification, and player-protection controls. Ad targeting is not wagering geolocation.

### 5. Treat permissions and QA as blockers

Before a live launch, the responsible team must confirm the exact legal entity, product, jurisdiction, platform approval, audience eligibility, destination, disclosures, player-protection suppression, and data use. Missing or expired approval is a blocker, not a metric trade-off.

Microsoft import needs an independent approval and settings review. An imported Google campaign does not carry Microsoft approval. P3 will review measurement, and a supervisor must approve any future live work.

<a id="lesson-4"></a>

## Worked example

ExampleBrand has a fictional approved-product brief for a paper exercise. The intended conversion is `registration_completed`; eligible unique FTD is a later business outcome, not an assumed bidding signal. The destination is a fictional LP placeholder: `https://example.test/app-info`.

| Keyword or query | Intent | Decision | Reason and draft action |
| --- | --- | --- | --- |
| `ExampleBrand app` | Brand navigation | Keep in Brand | Relevant navigation. Check whether existing users need a separate support route. |
| `licensed sportsbook app` | Product/category | Investigate | Keep only after product, market, and platform permissions plus message match are documented. |
| `sportsbook app features` | Comparison/research | Investigate | The query may be early-stage. Test whether the LP answers the feature question. |
| `ExampleBrand password reset` | Account support | Exclude from acquisition | Send support intent to a separate approved support path. |
| `sportsbook jobs` | Employment | Exclude | It is a recruiting task, not player acquisition. |
| `gambling help self exclusion` | Safety/help | Exclude acquisition messaging and escalate | Exclude the query from acquisition messaging. Separately investigate the approved help route with the player-protection owner. |

The keyword `licensed sportsbook app` could be entered as phrase or exact in a conceptual Google draft. Neither choice guarantees literal matching or legal eligibility. The term `sportsbook jobs` could be a negative at ad-group scope if no other ad group needs it. For `gambling help self exclusion`, make two decisions: exclude it from acquisition messaging, then investigate the approved help route with the player-protection owner. Do not use an aggressive negative that hides a support resource.

Two neutral responsive-search-ad variants for the approved paper draft:

**Variant A — product information**

- Headline 1: `Explore ExampleBrand`
- Headline 2: `Review App Features`
- Headline 3: `Eligibility And Terms Apply`
- Description 1: `Review the approved product information and current terms before continuing.`
- Description 2: `Use the information page for jurisdiction, age, and responsible-play details.`
- CTA: `Explore features`

**Variant B — brand navigation**

- Headline 1: `ExampleBrand App Information`
- Headline 2: `Check Current Product Details`
- Headline 3: `Approved Disclosure Placeholder`
- Description 1: `Find product details, eligibility information, and the approved destination.`
- Description 2: `Continue only after reviewing the local requirements and responsible-play information.`
- CTA: `View information`

These are drafts, not approved claims. Replace disclosure placeholders only with wording approved for the exact market. No bonus, guaranteed result, or financial-rescue language is present.

The shared course case provides 2,000 clicks, 400 registrations, 80 eligible unique FTDs, and USD8,000 spend. If the later approved report uses those aligned figures, registration CPA is `USD8,000 / 400 = USD20`, and CPA-FTD is `USD8,000 / 80 = USD100`. Those figures do not authorize bidding or launch. They only show why the brief must name the conversion action.

<a id="lesson-5"></a>

## Practice

Use only paper or a local spreadsheet. Do not open an account, sign up, deposit, launch ads, or change settings.

1. Complete the six-row query table from the worked example. Add columns for `match-type idea`, `scope`, and `evidence needed`. Use one of Keep, Exclude, or Investigate and give one sentence of reasoning per row.
2. Draft one additional neutral responsive-search-ad variant for `sportsbook app features`. Provide three headlines, two descriptions, one CTA, and the proposed LP. Include a jurisdiction disclosure placeholder. Do not use bonuses, guaranteed outcomes, loss recovery, financial rescue, or urgency.
3. Fill this mini brief in 10–14 lines:

```text
Status:
Business objective:
Primary decision metric and definition:
Conversion action for the paper draft:
Platform and campaign type:
Brand/non-brand structure:
Intent groups:
Included keywords:
Negative keywords and scope:
Destination and message-match check:
Required approvals and disclosures:
Stop conditions:
Launch approver:
```

4. Mark each QA item as Pass, Blocked, or Needs evidence: exact jurisdiction; local authorization; platform approval; age/RG controls; destination and redirects; negative conflicts; no prohibited claims; consent/data handling; event definition; supervisor approval. Give one blocking reason for every Blocked or Needs evidence item.

<a id="lesson-6"></a>

## Answers and reasoning

<details>
<summary>Show complete solutions and reasoning</summary>

### 1. Query table

| Query | Match-type idea | Scope | Decision | Evidence/reasoning |
| --- | --- | --- | --- | --- |
| `ExampleBrand app` | Exact or phrase concept | Brand ad group | Keep | Confirm brand ownership and route to the approved information LP. |
| `licensed sportsbook app` | Phrase or exact concept | Non-brand product group | Investigate | Verify product classification, jurisdiction, platform approval, and LP message match. |
| `sportsbook app features` | Phrase concept | Non-brand research group | Investigate | The user may be researching. Confirm the LP answers features without an unapproved inducement. |
| `ExampleBrand password reset` | Negative phrase concept | Acquisition ad group | Exclude | Support intent should not consume acquisition traffic; check for negative conflict. |
| `sportsbook jobs` | Negative phrase concept | Acquisition campaign | Exclude | Employment intent is irrelevant to player acquisition. |
| `gambling help self exclusion` | No acquisition keyword | Acquisition campaign plus support-owner review | Exclude acquisition messaging and escalate | Exclude it from acquisition messaging. Separately investigate the approved help route with the player-protection owner. |

A match-type idea is not a promise of platform behavior. Positive and negative rules differ, so the reviewer must check the selected platform’s current semantics.

### 2. Ad variant

An acceptable answer can use this draft:

- Headline 1: `Compare ExampleBrand Features`
- Headline 2: `Review Product Information`
- Headline 3: `Local Disclosure Placeholder`
- Description 1: `Read current feature information and terms for the approved destination.`
- Description 2: `Check age, jurisdiction, eligibility, and responsible-play information first.`
- CTA: `Review features`
- LP: `https://example.test/app-info`

It passes the copy test because it describes information, names no guaranteed result, contains no bonus or loss-recovery appeal, and leaves the jurisdiction wording for approval. The LP still needs a full mobile, redirect, disclosure, consent, and control review.

### 3. Mini brief

```text
Status: Draft — not approved for launch
Business objective: Learn whether approved search intent can produce qualified registrations
Primary decision metric and definition: registration CPA; spend divided by completed approved registrations
Conversion action for the paper draft: registration_completed; FTD is a later diagnostic outcome
Platform and campaign type: Google Ads search; fictional paper draft
Brand/non-brand structure: Separate Brand and Non-brand groups for reporting
Intent groups: Brand navigation; product/category; comparison/research
Included keywords: ExampleBrand app; licensed sportsbook app; sportsbook app features
Negative keywords and scope: password reset at acquisition-group scope; jobs at campaign scope
Destination and message-match check: https://example.test/app-info; placeholder pending review
Required approvals and disclosures: legal, product, platform, RG, privacy, and local wording
Stop conditions: missing approval, wrong geography, prohibited copy, data exposure, or mismatch
Launch approver: Supervisor after QA evidence is complete
```

The business objective and primary metric are distinct. Naming registration as the paper conversion does not turn it into a qualified FTD signal. The phrase “approved” in a draft still needs evidence. The safety/help row has two separate controls: acquisition exclusion and owner review of the approved help route.

### 4. QA decisions

A safe paper answer is:

| Item | Status | Reason |
| --- | --- | --- |
| Exact jurisdiction | Needs evidence | The draft names no real market; the exact state/province must be documented. |
| Local authorization | Blocked | No authorization evidence is supplied. |
| Platform approval | Blocked | No account, domain, or market approval evidence is supplied. |
| Age/RG controls | Needs evidence | Approved age and RG wording are placeholders. |
| Destination and redirects | Needs evidence | The fictional URL has not been tested. |
| Negative conflicts | Needs evidence | Scope and shared lists need review. |
| No prohibited claims | Pass for the shown drafts | The shown copy has no bonus, guarantee, loss recovery, or financial-rescue claim. |
| Consent/data handling | Needs evidence | The event and privacy design are not yet approved. |
| Event definition | Needs evidence | `registration_completed` needs an owner and authoritative definition. |
| Supervisor approval | Blocked | P2 produces a paper draft only. |

Any Blocked item stops live work. A low CPA or strong CTR cannot override a legal, privacy, destination, or approval blocker.

</details>

<a id="lesson-7"></a>

## Ready to move on

Pass this stage when your artifact has all of the following:

- Six queries are classified with a defensible Keep, Exclude, or Investigate decision, a scope, and evidence needed.
- The explanation distinguishes keyword from search term and explains broad, phrase, exact, close variant, and negative matching without claiming literal-only behavior.
- Two neutral ad variants and one practice variant contain a CTA, a destination, message-match reasoning, and jurisdiction disclosure placeholders.
- The mini brief names the objective, conversion action, structure, negatives, destination, approvals, stop conditions, and supervisor.
- Every legal, player-protection, privacy, or destination blocker is identified. Any arithmetic in the exercise is correct and labels registration CPA separately from CPA-FTD.

Passing P2 prepares you for supervised measurement review in P3. It does not authorize account access, live edits, launch, or bidding changes.

<a id="lesson-8"></a>

## Optional reference reading

- [Search and platform terminology](../../en/glossary/01-search-and-platforms.md)
- [Search campaign operations](../../en/playbooks/01-search-campaign-operations.md)
- [Campaign brief and launch QA templates](../../en/templates/01-campaign-brief-and-launch-qa.md)
- [Compliance and player protection](../../en/playbooks/03-compliance-and-player-protection.md)
- [Google Ads keyword matching options](https://support.google.com/google-ads/answer/7478529?hl=en)

---

[Previous: P1](p1-metrics-and-business.md) · [Next: P3](p3-measurement-and-tracking.md)
