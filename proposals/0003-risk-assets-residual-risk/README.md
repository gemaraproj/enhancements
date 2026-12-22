---
title: Assets, risk assessment and residual risk across the layers
number: 0003
authors:
  - "@jpower432"
status: provisional
created: 2026-12-05
last-updated: 2026-12-22
tracking-issue: https://github.com/gemaraproj/enhancements/issues/3
affected-repositories:
  - gemaraproj/gemara
  - gemaraproj/go-gemara
  - gemaraproj/gemara-python
  - gemaraproj/website
replaces: []
replaced-by: []
related-adrs: []
---

# 0003: Assets, risk assessment and residual risk across the layers

## Summary

Gemara can say that a risk exists and that a Policy treats it. It can't say what is at risk, how the
rating was reached, which controls carry a treatment, who accepted what is left, or what risk remains.
This proposal fills those gaps in three artifacts:

- The **`RiskCatalog`** becomes the risk register: the assets assessed, each risk's inherent rating, and
  the treatment decided for it.
- A **`Policy`** version selects every control for its scope and states the target residual risk they leave,
  accepted by the risk owner.
- An **`AuditLog`** of that Policy version records the actual residual risk for one target.

```
RiskCatalog (risk register)
  assets assessed, inherent ratings, treatments: mitigate, accept, share, avoid
        │  cited at a version
        ▼
Policy vN
  scope assets and the levels that bind them
  requirements: every control; each one that carries a mitigation names it
  residuals: target residual per treatment, who accepted it and when
        │  selection recorded in the logs
        ▼
EvaluationLog, EnforcementLog (Layers 5 and 6)
  results per resource
        │  evidence
        ▼
AuditLog of Policy vN, one per target
  actual residual for each target residual
```

Two other proposals hold parts of the change.
[Proposal 0008](https://github.com/gemaraproj/enhancements/issues/8) defines the Policy's `requirements`,
justifications, applicability and `extends`.
[Proposal 0013](https://github.com/gemaraproj/enhancements/issues/13) defines the `AuditLog`.

## Motivation

[gemara#636](https://github.com/gemaraproj/gemara/issues/636) walks through the gaps:

- A `#Risk` has a free-text `impact` and no link to the assets it affects.
- It has one `severity`, without the impact, likelihood or setting behind it.
- A mitigated risk doesn't say which controls treat it. An accepted risk doesn't say who accepted it or
  within what limits.
- A risk can't be shared with an insurer or a provider, or avoided.
- There is no residual risk: no target in the Policy, no actual value at audit.
- Nothing shows a threat that no control covers.

### Goals

- Make the `RiskCatalog` the risk register, with asset classes, inherent ratings and treatments.
- Give governed resources an asset class without an inventory.
- Let a Policy state the residual its controls leave, and who accepted it.
- Let an audit record the actual residual against the same treatment.
- Let tools derive the threats, candidate controls and weaknesses that follow from a Policy's scope.

### Non-Goals

- **An asset inventory or system topology.** Gemara labels resources with asset classes. The list of
  resources stays in the platforms that hold them.
- **Computing risk.** Gemara records ratings and results; a method does the math.
- **Treatment plans** with actions, owners and dates.
- **Exceptions (`Waived`).** A planned acceptance is not an exception.
- **Settling disagreeing logs, rating findings, and grouping evidence gaps.** These were UC10, UC11 and UC13
  here. Defining a finding's severity belongs to gemara#626. The rest waits on
  [gemara#626](https://github.com/gemaraproj/gemara/pull/626) and
  [gemara#485](https://github.com/gemaraproj/gemara/issues/485), and moves to a later proposal.

## Proposal

### Three levels of one risk

| Level | Recorded in | Counts |
|:---|:---|:---|
| **Inherent** | `RiskCatalog`, on the risk | No control, including ones already running |
| **Target residual** | `Policy` vN, accepted by the risk owner | Every control vN selects, as planned |
| **Actual residual** | `AuditLog` of `Policy` vN, per target | vN's controls as they performed |

Rating inherent risk departs on purpose from methods that count existing controls. The Policy selects every
control, so counting some in the register too would count them twice.

### Rules that hold throughout

1. **References run one way:** register, Policy, logs, audit. No register names a Policy.
2. **Control results never change a rating.** They feed the next Policy version. Ratings change only
   through a new assessment, which an audit can prompt by finding the assessment itself wrong. The risk
   owner can revisit a treatment at any time, in a new register version.
3. **Catalogs describe classes, not instances.** A resource gets its class from the scope asset that
   selects it.
4. **Context is shared; ratings are scoped.** An organization's register can hold only context. Each scoped
   register extends it and rates its own risks.
5. **Unknown stays unknown.** A value that can't be worked out is reported missing, never guessed.
6. **The schema checks what one file can show.** Anything that needs two files is a documented
   [tool rule](#what-tools-work-out).

The register is optional. A Policy with no `RiskCatalog` still works.

### Use cases

| ID | As a… | I want to… | See |
|:---|:---|:---|:---|
| UC1 | risk owner | define classification levels once, so every risk starts from the same baseline impact | [Asset classes](#classifications-and-asset-classes) |
| UC2 | platform team | share asset classes and classifications, and let each project rate its own risks | [The register](#the-register) |
| UC3 | policy author | say which resources hold which kind of asset, without listing them | [Scope](#scope) |
| UC4 | policy author | see which threats and controls my scope brings into play | [Tools](#what-tools-work-out) |
| UC5 | risk assessor | rate the inherent risk for the scope I assessed | [Risks](#risks-and-ratings) |
| UC6 | policy author | state the residual my controls leave, accepted by the risk owner | [Residuals](#residuals) |
| UC7 | risk owner | accept a risk within limits, with an authority and a review date | [Treatments](#treatments) |
| UC8 | finance lead | record that a risk is shared with an insurer, or avoided | [Treatments](#treatments) |
| UC9 | product owner | rate or treat the same risks differently for a regulated deployment | [The register](#the-register) |
| UC12 | policy author | see untreated threats and unchecked controls | [Weaknesses](#weaknesses) |
| UC14 | auditor | record that the actual residual is above its target | [Actual residual](#actual-residual) |

### Terms

| Term | Meaning |
|:---|:---|
| Impact | The consequence if the scenario happens |
| Likelihood | The chance that it happens |
| Risk rating | The level of risk: impact and likelihood combined |
| Severity | How much of a risk a finding reopens. Used on findings, not risks |
| Asset class | A kind of information or business process that many resources hold, such as customer records |
| Criticality | How much each kind of harm to an asset class costs |
| Weakness | A gap a threat can get through |

The [Gemara model](https://gemara.openssf.org/model/) and its layers don't change. The lexicon gains
`inherent-risk`, `target-residual-risk` and `actual-residual-risk`, and `residual-risk` and `risk-catalog`
are reworded.

## Design Details

The snippets show every type and field this proposal adds or changes. Validation code and SDK tags are in
the [prototype](https://github.com/jpower432/sci/tree/prototype/0003-0008-0013), which still calls the risk rating
`severity` and has fields this revision removes.

The YAML excerpts come from one example, an online store. The full files are in [`examples/`](examples/):

- [`store-risks.yaml`](examples/store-risks.yaml): the risk register
- [`store-website-policy.yaml`](examples/store-website-policy.yaml) and
  [`store-invoicing-policy.yaml`](examples/store-invoicing-policy.yaml): two Policies that cite it
- [`eval-bucket-cdn-images.yaml`](examples/eval-bucket-cdn-images.yaml) and
  [`eval-vpn-access-review.yaml`](examples/eval-vpn-access-review.yaml): evaluation logs
- [`store-audit-findings.yaml`](examples/store-audit-findings.yaml): audit excerpts

### The register

```cue
// RiskCatalog is the risk register for a scope: the output of a risk assessment.
#RiskCatalog: {
	// ...existing fields...

	// extends names the one parent register whose context this one inherits
	extends?: #ArtifactMapping

	// scope lists the assets this assessment covers; required when risks are rated
	scope?: #Scope

	// classifications is the organization's data classification scheme
	classifications?: [#Classification, ...#Classification]

	// asset-classes lists classes of primary asset, not inventory items
	"asset-classes"?: [#AssetClass, ...#AssetClass]

	// risk-criteria record how impact and likelihood combine into a rating
	"risk-criteria"?: #RiskCriteria

	// treatments records the treatment decided for each risk
	treatments?: #Treatments
}

// RiskCategory loses max-severity: a residual is limited by the risk owner's acceptance.
#RiskCategory: {
	#Group

	// appetite (existing) is the organization's attitude to risk of this category
	appetite: #RiskAppetite
}
```

- A child register inherits its parent's classifications, asset classes, risk categories and risk criteria.
  It never inherits risks or treatments, and may not redeclare a parent's id.
- A register holds one treatment decision per risk. A scope that rates or treats a risk differently uses
  its own register, extending the same parent.
- Every reference that can reach a parent is an `#EntryMapping` naming its register. CUE checks references
  to the register's own id; references to the parent are tool rules.

### Classifications and asset classes

A classification sets the baseline impact of each kind of harm. An asset class names its classification, can
raise that baseline, and lists the capabilities it relies on, which are the routes threats reach it by.

```cue
// Classification is one level of a data classification scheme.
#Classification: {
	id:                string
	title:             string
	description:       string
	"baseline-impact": #BaselineImpact
}

// BaselineImpact rates the impact of each kind of harm before any context is known.
#BaselineImpact: {
	confidentiality?: #Impact
	integrity?:       #Impact
	availability?:    #Impact
}

// Impact is a consequence, not a level of risk: #RiskRating combines it with likelihood.
#Impact: "Low" | "Medium" | "High" | "Critical"

// AssetClass is a class of primary asset: information or a business process.
#AssetClass: {
	id:          string
	title:       string
	description: string

	// classification names a level in this register or its parent
	classification?: #EntryMapping

	// baseline-impact raises the classification's baseline, per kind of harm; never lowers it
	"baseline-impact"?: #BaselineImpact

	// owner names the roles that own this asset class
	owner?: #RACI

	// dimensions categorize this class; they never select requirements
	dimensions?: #Dimensions

	// capabilities are the Layer 2 capabilities this class relies on
	capabilities?: [#MultiEntryMapping, ...#MultiEntryMapping]
}

// Dimensions are main's, moved from the Policy's scope.
#Dimensions: {
	technologies?: [string, ...string]
	geopolitical?: [string, ...string]
	// sensitivity lists classification ids
	sensitivity?: [string, ...string]
	users?: [string, ...string]
	groups?: [string, ...string]
}
```

```yaml
classifications:
  - id: restricted
    title: Restricted
    description: Business records such as invoices and bank details.
    baseline-impact:
      confidentiality: High

asset-classes:
  - id: invoice-records
    title: Invoice records
    description: Issued invoices, including the bank details customers pay to.
    classification:
      reference-id: store-risks
      entry-id: restricted
    baseline-impact:
      confidentiality: High
      integrity: Critical # a changed bank account moves money
    capabilities:
      - reference-id: store-capabilities
        entries:
          - entry-id: CAP-VPN
          - entry-id: CAP-EMAIL
```

- CUE checks the baseline rule against the register's own classifications; against a parent's, it is a tool
  rule.
- A classification names no applicability group. The policy author puts the level on the scope asset, and a
  reviewer checks it (open question 9).

### Scope

A Policy and a register share `#Scope`. It lists assets: resources selected as instances of an asset class.
In a Policy, each asset also carries the applicability groups that hold for it (proposal 0008).

```cue
#Scope: {
	// assets are the governed or assessed assets
	assets?: [#ScopeAsset, ...#ScopeAsset]

	// out carves resources out of the in-scope assets
	out?: [#ScopeExclusion, ...#ScopeExclusion]
}

#ScopeAsset: {
	id: string

	// asset-class names the class the selected resources are instances of
	"asset-class": #EntryMapping

	// resources selects the real resources
	resources: #ResourceSelector

	// applicability lists the applicability groups this asset carries
	applicability?: [string, ...string]
}

#ScopeExclusion: {
	resources: #ResourceSelector
	reason:    string
}

// ResourceSelector matches resources by fields they already carry. At least one is set.
#ResourceSelector: {
	// uris and ids are patterns; * matches any run of characters, including /
	uris?: [string, ...string]
	ids?: [string, ...string]

	// environments are exact names
	environments?: [string, ...string]
}

#Resource: {
	// ...existing fields...

	// asset-classes labels a resource whose class the evaluator already knows; used only when no
	// scope asset matches
	"asset-classes"?: [#EntryMapping, ...#EntryMapping]
}
```

```yaml
scope:
  assets:
    - id: customer-buckets
      asset-class:
        reference-id: store-risks
        entry-id: customer-records
      resources:
        uris: ["s3://store-prod-customers*"]
      applicability: [tlp-red]
  out:
    - resources:
        uris: ["s3://store-cdn-*"]
      reason: Public files are published on purpose; this policy does not govern them.
```

A bucket created tomorrow is covered without anyone adding it. Matching is a tool rule:

- A resource matches a selector when it matches every field set. A field matches when any of its patterns
  does.
- A resource can match several assets, and then has several classes.
- An exclusion wins over a match. With no match, the resource's own label applies. With neither, it has no
  asset class.

### Risks and ratings

A risk is a scenario: a threat reaching an asset class and doing one kind of harm.

```cue
#Risk: {
	// ...existing fields...

	// group (existing) becomes a reference to a risk category in this register or its parent
	group: #EntryMapping

	// asset-classes name the classes this scenario harms
	"asset-classes"?: [#EntryMapping, ...#EntryMapping]

	// harm is the one security property harmed; a scenario that harms two is two risks
	harm?: #Harm

	// consequence describes the consequence in prose; it replaces the free-text impact
	consequence?: string

	// threats (existing) narrows the scenario; when omitted, it covers every threat that reaches its
	// asset classes' capabilities

	// risk-rating combines impact and likelihood: the inherent level of risk, before any control. It
	// replaces severity
	impact?:           #Impact
	likelihood?:       #Likelihood
	RR="risk-rating"?: #RiskRating

	// method names how the ratings were combined
	method?: string

	// evidence links what the rating was made from
	evidence?: [#ArtifactMapping, ...#ArtifactMapping]

	// rationale explains the ratings: how much is at stake, who the harm reaches, and why an impact is
	// below the baseline
	rationale?: string

	// a rating is all or nothing
	if impact != _|_ || likelihood != _|_ || RR != _|_ {
		impact!:        #Impact
		likelihood!:    #Likelihood
		"risk-rating"!: #RiskRating
		rationale!:     string
	}
}

#Harm: "Confidentiality" | "Integrity" | "Availability"

#Likelihood: "Unlikely" | "Possible" | "Likely" | "Probable"

#RiskRating: "Low" | "Medium" | "High" | "Critical"
```

```yaml
risks:
  - id: RSK-PII-EXTRACT
    title: Customer personal data extracted
    description: Customer records leave the store's control, copied out by an intruder or sent to the wrong person.
    group:
      reference-id: store-risks
      entry-id: data-protection
    harm: Confidentiality
    asset-classes:
      - reference-id: store-risks
        entry-id: customer-records
    impact: High
    likelihood: Likely
    risk-rating: Critical
    rationale: >-
      Inherent risk, before any control. About 400,000 customer records. Stolen VPN
      credentials are common, nothing stops records leaving by email, and an
      intruder copying records would go unnoticed for weeks. Once copied, the
      records cannot be recalled, and GDPR Articles 33 and 34 would require
      notifying the authority and the customers.
```

- Impact starts from the baseline and is adjusted for how much is at stake and who the harm reaches.
- Detection is part of likelihood, not a third rating (open question 18).
- A risk not yet analysed is listed without a rating.
- A risk that lists no threats gains one when its asset class gains a capability. A tool reports it, so the
  risk can be rated again.
- `#Severity` is left for findings. Its comments on `main` describe consequences, and that wording moves to
  `#Impact`.

### Risk criteria

The criteria make ratings comparable. Gemara records them; a method applies them.

```cue
#RiskCriteria: {
	version: string

	// matrix maps impact and likelihood onto #RiskRating
	matrix?: [#MatrixCell, ...#MatrixCell]
}

#MatrixCell: {
	impact:        #Impact
	likelihood:    #Likelihood
	"risk-rating": #RiskRating
}
```

### Treatments

The treatment is decided with the assessment, so it lives in the register. A mitigation lists no controls:
its controls are the Policy selections whose justification `mitigates` names it (proposal 0008).

```cue
#Treatments: {
	mitigated?: [#MitigatedRisk, ...#MitigatedRisk]
	accepted?: [#AcceptedRisk, ...#AcceptedRisk]
	shared?: [#SharedRisk, ...#SharedRisk]
	avoided?: [#AvoidedRisk, ...#AvoidedRisk]
}

#MitigatedRisk: {
	id:           string
	risk:         string // a risk in this register
	description?: string
}

#AcceptedRisk: {
	id: string

	// target-id names the mitigation whose remainder this acceptance covers
	"target-id"?: string

	risk:          string
	justification: string

	// authority lists the stakeholder roles that accepted the risk
	authority: [string, ...string]

	// criteria bound what is accepted
	criteria?: [#AcceptanceCriterion, ...#AcceptanceCriterion]

	review?: #RiskReview
}

// SharedRisk leaves the risk owner accountable and has no residual of its own.
#SharedRisk: {
	id:            string
	risk:          string
	party:         string // a stakeholder party id
	agreement?:    #ArtifactMapping
	justification: string
}

// AvoidedRisk records that the activity ended or the asset was removed.
#AvoidedRisk: {
	id:            string
	risk:          string
	justification: string
}

// AcceptanceCriterion holds while the parameter is within min and max, both inclusive, or is one of
// values. At least one bound is set.
#AcceptanceCriterion: {
	id:        string
	parameter: string
	min?:      number
	max?:      number
	values?: [string, ...string]
	description?: string
}

#RiskReview: {
	frequency?:     string
	"next-review"?: #Datetime
}
```

```yaml
treatments:
  mitigated:
    - id: MIT-PII-WEB
      risk: RSK-PII-EXTRACT
      description: Close the VPN and patching routes into the customer buckets.
  accepted:
    - id: ACC-LOW-CVSS
      target-id: MIT-PII-WEB
      risk: RSK-PII-EXTRACT
      justification: >-
        Vulnerabilities below CVSS 7.0 may ship and be patched in the next
        monthly release, so a release is not held for them.
      authority: [privacy-owner]
      criteria:
        - id: below-high
          description: The vulnerability's CVSS base score is below 7.0.
          parameter: cvss-base-score
          max: 6.9
      review:
        frequency: monthly
        next-review: "2027-01-05T00:00:00Z"
  shared:
    - id: SHR-FALSE-INVOICE
      risk: RSK-FALSE-INVOICE
      party: insurer
      agreement:
        reference-id: insurance-policy
        remarks: Social engineering fraud cover up to EUR 250,000.
      justification: >-
        Losses above what the callback stops are insured. The fraud owner stays
        accountable for the risk.
```

An avoided risk needs only a reason:

```yaml
avoided:
  - id: AVD-GIFT-CARD-FRAUD
    risk: RSK-GIFT-CARD-FRAUD
    justification: The gift card service was closed and its records deleted, so no gift card can be issued or redeemed.
```

- Treatment ids are unique across the four lists, because a Policy names a treatment by id alone.
- An acceptance with no criteria never covers a control failure. It accepts what is left while the
  mitigation's controls work.
- A Policy that leaves out a control because of an acceptance names it in the exclusion's `accepts`
  (proposal 0008).
- `#ComparisonOperator` is removed.

### Residuals

A Policy states one target residual for each mitigation or acceptance it cites. The policy author proposes
it; the risk owner's acceptance makes it the target.

```cue
#Policy: {
	// ...existing fields, without risks...

	// residuals states the risk this Policy's controls leave for each treatment it cites
	residuals?: [#PolicyResidual, ...#PolicyResidual]
}

#PolicyResidual: {
	// treatment names a mitigation or an acceptance in the register
	treatment: #EntryMapping

	"risk-rating": #RiskRating
	rationale:     string

	// accepted-by is a role in this Policy whose holder is the risk's accountable owner
	"accepted-by": string
	accepted:      #Datetime

	// evidence links what the residual was judged from
	evidence?: [#ArtifactMapping, ...#ArtifactMapping]
}

#AssessmentPlan: {
	// ...existing fields...

	// criteria are the register's acceptance criteria this plan measures
	criteria?: [#EntryMapping, ...#EntryMapping]
}

#Parameter: {
	// ...existing fields...

	// value is a threshold a criterion compares against, or a score the plan recorded
	value?: number | string
}
```

```yaml
requirements:
  controls:
    - reference-id: store-controls
      entries:
        - entry-id: CTL-VPN-MFA
          justification:
            text: MFA on every VPN login stops stolen passwords opening the network.
            mitigates:
              reference-id: store-risks
              entry-id: MIT-PII-WEB

residuals:
  - treatment:
      reference-id: store-risks
      entry-id: MIT-PII-WEB
    risk-rating: Low
    rationale: >-
      With MFA on every VPN login, stolen passwords alone no longer open the
      network. Misdirected email has no control here; the owner judges it rare
      enough to leave at this level.
    accepted-by: privacy-owner
    accepted: "2026-12-01T00:00:00Z"

adherence:
  assessment-plans:
    - id: AP-PATCH
      reference-id: store-controls
      entry-id: CTL-PATCH.01
      frequency: every release
      criteria: # the register's bound this plan measures
        - reference-id: store-risks
          entry-id: below-high
```

- The Policy selects every control its residuals count, including ones that were already running.
- An inherited control counts only when the child Policy ties it to the treatment with its own `mitigates`.
- The risk owner's acceptance is what makes a residual acceptable. No other limit judges it.

### Actual residual

Proposal 0013 defines the type, on an audit finding about a risk. It names the same treatment as the Policy's
residual, next to the target:

```yaml
findings:
  - id: AUD-PII-RESIDUAL
    status: Not Compliant
    description: >-
      The policy's target assumed that every VPN login uses MFA. Both service
      accounts can reach the customer buckets. Misdirected email, part of the same
      scenario, has no control at all.
    risk:
      reference-id: store-risks
      entry-id: RSK-PII-EXTRACT
    residual:
      treatment:
        reference-id: store-risks
        entry-id: ACC-LOW-CVSS
      target-residual: Medium
      actual: High
      rationale: >-
        Possible likelihood with High impact for the period. Above the
        Medium the policy targeted.
```

An audit judges one target, so the actual residual is per target. A view across the Policy is a tool's
roll-up.

### Weaknesses

Under a Policy, each threat in play is in one of five states. The first three never appear in an evaluation,
and a tool finds them by walking the artifacts. No schema change is needed.

| State | What shows it |
|:---|:---|
| **Unassessed** | The threat reaches a capability in play, but no risk includes it |
| **Uncontrolled** | No control tied to the risk's mitigation maps to the threat, and no acceptance or share covers it |
| **Unverified** | A control is selected, but no plan covers it, or no log was produced this period |
| **Failed** | The control's evaluation failed |
| **Controlled** | The control's evaluation passed |

### What tools work out

These rules need more than one file. The website documents them, and go-gemara gets the reference helpers.

What is in play for a Policy (UC4):

1. The asset classes of its scope assets, then the capabilities those classes rely on.
2. The threats that reach those capabilities, then the register's risks on those classes.
3. **Candidate controls:** the ones that map to those threats, at the level the Policy selects.

Candidates are a check, not a selection. A tool reports the difference from `requirements`.

| Subject | Rule |
|:---|:---|
| Threats | A risk's threats are those reaching its asset classes' capabilities, or the ones it narrows to |
| Baseline impact | A risk's is the highest criticality of its asset classes for its kind of harm |
| High-water mark | The highest criticality per kind of harm among the asset classes in a Policy's scope |
| Resource class | As under [Scope](#scope) |
| Parent register | A reference names an entry the parent declares; a child redeclares no parent id and lowers no parent baseline |
| Aliases | References in different files match on the artifact's `metadata.id` and `version`, not the alias |
| Treatments | A residual names a mitigation or an acceptance; `mitigates` names a mitigation; `accepts` names an acceptance |
| Avoided risks | No in-scope asset carries an asset class that an avoided risk harms |
| Acceptance | The holder of `accepted-by` is the risk's accountable owner (open question 28) |
| What a failed check puts at stake | The highest inherent risk rating among the risks that the failed control's mitigations treat on the resource's asset classes, or among all the risks they treat when the resource has none. Unrated risks are reported, and a resource out of scope has nothing at stake |
| Audit scope | An audit's target falls within its Policy's scope |
| Audit coverage | Each governed target has an actual residual for each target residual whose risk names one of its asset classes; otherwise the pair is reported unassessed |

Governed targets are the resources a Policy's scope selects, learned from an inventory or from the targets
of its logs.

A tool should also warn about:

- a narrowed threat that reaches none of the risk's asset classes;
- threats a risk gained since the register version a Policy cites;
- an acceptance whose residual is lower than that of the mitigation it refines.

The at-stake rule sorts failures without a new field. In the store example, a failed public-access check on a
customer bucket puts `RSK-OBJECT-READ` at stake, which is High. The same failure on a product image bucket has
nothing at stake, because the website Policy scopes it out. When a Policy governs both, they sort apart only if
the two classes have separate risks (open question 8). A finding's
severity starts from this rating, and an auditor or reviewer can lower it for a partial failure or compensating
controls ([gemara#626](https://github.com/gemaraproj/gemara/pull/626)).

### Landing in phases

The three proposals land as two schema releases, each with its own migration note and fixtures.

| | Phase 1: register and Policy | Phase 2: audit |
|:---|:---|:---|
| Proposals | 0003 and 0008 | 0013, with this proposal's actual residual (UC14) |
| Adds | The register, scope assets, `requirements`, `extends`, `residuals` | `policy`, verifications, findings, the opinion and the actual residual |
| Removes | The Policy's `risks`, `imports` and scope dimensions | The `AuditLog`'s `criteria` and `results` |
| Changes elsewhere | `applicability` leaves `#Vector` and `#MappingTarget`; pointers use `entry-id`; the `EvaluationLog` records its selection; `#Resource` gains `asset-classes` | The `AuditLog`'s findings use the shared core from gemara#626 |
| Waits on | Both proposals `implementable` | Phase 1, 0013 `implementable`, gemara#626 and [gemara#506](https://github.com/gemaraproj/gemara/pull/506) |

- **The register and the Policy ship together** so that a treatment never has two homes, or a Policy no link
  to its risks. They can still be built and reviewed in parts, register first.
- **Until phase 2,** a target residual has no actual residual to compare against.
- **v2** removes the one field phase 1 deprecates in a stable schema: `reference-id` on the entries of
  `#MultiEntryMapping`.

### Schema Compatibility

`RiskCatalog` and `Policy` are experimental, so these breaking changes can ship in a minor release. The one
stable-schema change here, `#Resource.asset-classes`, is optional. Proposal 0008 lists its own.

Migrating a `RiskCatalog`:

| Change | What a producer does |
|:---|:---|
| `impact` becomes a rating | Move the prose to `consequence` |
| A rating is all or nothing, and inherent | Re-rate each risk without counting controls, or list it unrated |
| `severity` becomes `risk-rating` | Rename the field; the values stay the same |
| `max-severity` leaves the risk category | Drop it. The Policy's `residuals` record what the risk owner accepted |
| `group` becomes an `#EntryMapping` | Add the register's own id as `reference-id` |
| `extends` names one parent | Keep one; the child inherits context only |
| Treatments move in from the Policy | Move each `risks.mitigated` and `risks.accepted` entry to `treatments`, keeping its ids |
| An acceptance requires `justification` and `authority` | Add both |

Migrating a `Policy`:

| Change | What a producer does |
|:---|:---|
| `risks` is removed | Add `mitigates` to the control selections that carry each mitigation, and `accepts` to an exclusion that relies on an acceptance |
| `residuals` is new | Add one for each treatment cited, with `accepted-by` and `accepted` |
| Scope is assets | List assets with selectors; move dimensions to the register's asset classes |

### Test Plan

The files in [`examples/`](examples/) become fixtures, along with a register that extends another, one with
an unrated risk, one with an avoided risk, and a log whose target carries a fallback label.

Negative fixtures, one per rule:

- **References:** an undefined asset class, classification or risk category; an undeclared register, role or
  party; a treatment of a risk the register doesn't list.
- **Uniqueness:** duplicate classification, asset class, scope asset or treatment ids; two residuals for one
  treatment.
- **Scope:** an empty selector; an exclusion with no reason; a selected level that no asset carries.
- **Ratings:** a partial rating; a value that isn't a listed level; a baseline lower than the classification's.
- **Treatments and residuals:** an acceptance with no justification or authority; a criterion with no bound; a
  residual with no `accepted-by` or `accepted`.
- **Extends:** a register with two parents.

Each [tool rule](#what-tools-work-out) gets its own case in the website docs and the go-gemara helpers.
go-gemara and gemara-python round-trip the new fixtures.

### Open Questions

Numbers are stable, because proposals 0008 and 0013 cite them.

**Across the proposal**

1. **`max-severity` on a category.** Decided: removed. It competed with the risk owner's acceptance, which is what
   limits a residual.
2. **A Policy pinned to an older register.** When a later version changes a treatment the Policy carries, what
   should a tool report, and does the residual still stand?
3. **An authorization decision.** Nothing records who decided that a system may operate given its actual
   residual. Recommended: a later artifact, once proposal 0013 lands.
4. **Review triggers.** `frequency` is free text and a risk has no review date, so a tool can't tell when a
   review is due. Recommended: type `frequency`, give `#Risk` a review, and document the triggers.
5. **A register version citing an audit.** May a new register version cite the audit that prompted it? Versions
   are pinned, so it forms no cycle, but it runs against the one-way flow.
6. **A middle tier.** Should a business-unit register sit between the organization's and a scoped one, which
   means a chain of `extends`?

**Assets and classification**

7. **Selector fields.** Platform tags or owners would make selectors more precise, but need new fields on
   `#Resource`. Should they be added?
8. **How far a risk reaches within the scope.** A risk rated once for two asset classes can't rate them
   differently without a second risk or register. Should `#Risk` or an acceptance have its own narrowing
   scope? And when a parent and child register both cover an asset, which treatment applies?
9. **Linking classification to a catalog's levels.** The policy author asserts the level and a reviewer checks
   it. Recommended for now. If automation needs more, use an organization's `MappingDocument` from
   classification to applicability groups.
   - What is the high-water mark checked against? Recommended: report it only.
   - How would an asset class that raises one kind of harm affect a link keyed on classification?
10. **Requiring `scope` when risks are rated.** The prototype does, which affects every existing register with
    risks. Should it?
11. **When the level check runs.** A level still counts as carried when exclusions remove all of an asset's
    resources, and a Policy with no scope assets selects any level unchecked. Should either be reported?
12. **The published shape of `extends`.** The prototype keeps `#Catalog`'s list with a one-parent check, because
    the JSON Schema generator can't express the limit. Should the schema use the single mapping shown here?
13. **What feeds likelihood.** How exposed a capability is lives only in `rationale`. Recommended: record an
    exposure level per capability in the register.
14. **Requiring `harm` with a rating.** Without it, a tool can't find the baseline impact. Recommended: require
    it.
15. **Approving the categorization.** Should the register record who approved its classifications, and when?
16. **Register scope and Policy scope.** Should a tool report a governed asset that no cited register assessed?
    Recommended: yes.
17. **A child's own criteria and dimensions.** Recommended: a child declares no `risk-criteria`. `sensitivity`
    holds bare ids, so should it use `#EntryMapping`s to reach a parent's classifications?

**Assessment, treatment and residual risk**

18. **Organization-defined scales.** Should an organization define its own impact and likelihood levels, and
    would that bring back a separate detection rating?
19. **A mitigation no Policy carries.** Should a tool report it?
20. **A risk in more than one category.** Should a risk be able to name more than one?
21. **A copied value.** An audit finding copies the target residual from the Policy. Recommended: keep the
    copy, with tool rules that it matches and that a target is at or below the inherent rating.
22. **Where a measured value is recorded.** An assessment log has no field for the value a criterion is checked
    against, and `#Parameter.value` means two things. Recommended: drop `value`. Should criterion ids be unique
    across the register, as in the prototype?
23. **One target residual per risk.** Several treatments and Policies can each state one. Recommended: a tool takes
    the highest. May one register combine treatment kinds for one risk, as the prototype allows? Is a
    residual aggregated across Policies recorded anywhere?
24. **A rating a tool can recompute.** Recommended: `method` names an identified criteria set, `#Risk` records who
    assessed it and when, and a tool reports a rating the matrix doesn't give.
25. **Provider and common controls.** How does a Policy count a control run outside its `extends` chain?
    Recommended: the Policy selects it with `mitigates`, and its plan cites the provider's log or audit.
26. **`rank` on a risk.** It is on `main` and no rule reads it. Recommended: drop it.
27. **Implementation status.** Should a control selection say whether it is implemented or planned, or is that the
    audit's to say?
28. **Checking who accepted.** Roles and parties are local to each file, so a tool can't reliably match
    `accepted-by` to the risk owner. In the prototype's stress test, all three Policies citing a shared
    register fail this rule. Should the two share stakeholders, or should `accepted-by` point at the
    register's role? Should the register also say which roles may accept which risk rating?

**Findings**

29. **An outside plan of action.** An audit finding can't point to the remediation item that answers it.
    Recommended: an optional reference on the finding, in proposal 0013.

## Alternatives Considered

- **Separate proposals for each part.** A residual with nothing to compare it to is hard to judge alone.
- **An asset inventory in the register.** Layer 3 can't know instances, and inventories already exist.
- **A separate asset class catalog.** Not until a second user needs the same classes.
- **Listing every threat by hand.** It misses the ones nobody thought of.
- **Applicability groups on classifications.** That is a second place that selects. Only `requirements` does.
- **Labels on resources as the only way.** Every evaluator would need the register, and new resources would have
  no class until tagged.
- **Treatment or rating in the Policy.** Both are outputs of the assessment. A rating there also makes the Policy an
  input to its own risk picture.
- **Residual in the register.** With several Policies picking different controls, one value is wrong for all but one.
- **Controls listed on the mitigation.** Two links can disagree; one can't.
- **Ratings that count existing controls.** The rating would depend on a Policy, and a control could count twice.
- **Keeping the name `severity` for the level of risk.** Many readers take it to mean the consequence, which is
  impact, and findings use it for how much of a risk they reopen.
- **Structured fields for scale and reach.** No rule read them. The `rationale` holds those facts.
- **Detectability as its own rating.** It bears on likelihood or impact (open question 18).
- **A criterion that names its plan.** The register would then name a Policy.
- **A `Weakness` artifact.** It would duplicate facts that follow from existing artifacts, and drift.

## Drawbacks

- It adds a lot of optional surface to the `RiskCatalog` and `Policy`.
- It breaks every `RiskCatalog` with risks and every `Policy` with `risks`.
- Inherent ratings ask assessors to set aside controls already running, and every control that lowers a risk
  has to be selected in a Policy to count.
- One decision per risk per register means more registers.
- Qualified references make register files longer.
- Tool rules are documented, not enforced, so tools may still disagree.
- Structured ratings can look more precise than they are. The required `rationale` helps.

## Implementation History

- 2026-12-05: Proposal opened
- 2026-12-10: Kinds of asset became asset classes, matched to resources by selectors
- 2026-12-19: Added risk criteria, and reorganized around use cases
- 2026-12-21: Revised from a prototype built with 0008 and 0013. The `RiskCatalog` became the risk register
- 2026-12-22: Treatments moved to the register, ratings became inherent, and Policies state accepted
  residuals. Added the two-phase landing plan
- 2026-12-22: Followed 0008: applicability groups stay in `metadata`, and requirement weights are left to
  a later proposal
- 2026-12-22: Condensed around the snippets, with full examples in `examples/`. Moved UC10, UC11 and UC13 to a
  later proposal
- 2026-12-22: Added a tool rule for what a failed check puts at stake
- 2026-12-22: Renamed a risk's `severity` to `risk-rating`, and left severity for findings. Removed `scale`,
  `reach`, `likelihood` on residuals, the numeric scales and score mappings, and the tolerance rule
- 2026-12-22: Removed `max-severity` from the risk category
- 2026-12-22: A finding's severity starts from the risk rating, as designed for gemara#626
