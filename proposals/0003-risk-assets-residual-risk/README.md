---
title: Assets, risk assessment and residual risk across the layers
number: 0003
authors:
  - "@jpower432"
status: provisional
created: 2026-12-05
last-updated: 2027-01-01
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
This proposal adds one artifact and changes three to fill those gaps:

- A new **`AssetCatalog`** lists what is worth protecting, and how it is classified.
- The **`RiskCatalog`** becomes the risk register: what harm to each asset costs, each risk's inherent rating, and
  the treatment decided for it.
- A **`Policy`** version selects every control for its scope and states the target residual risk they leave,
  accepted by the risk owner.
- An **`AuditLog`** of that Policy version records the actual residual risk for one target.

```
AssetCatalog
  assets and their classification
        │  cited by the register, and by a Policy's scope with or without one
        ▼
RiskCatalog (risk register)
  impact per asset, inherent ratings, treatments: mitigate, accept, share, avoid
        │  cited at a version
        ▼
Policy vN
  scope: which resources hold which assets, and the levels that bind them
  selection: every control, from a baseline level plus additions and exclusions
  risks: for each treatment, the controls that carry it, the target residual, who accepted it and when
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
[Proposal 0008](https://github.com/gemaraproj/enhancements/issues/8) defines the Policy's `selection`,
applicability and `extends`.
[Proposal 0013](https://github.com/gemaraproj/enhancements/issues/13) defines the `AuditLog`.

## Motivation

[gemara#636](https://github.com/gemaraproj/gemara/issues/636) walks through the gaps:

- A `#Risk` has a free-text `impact` and no link to the assets it affects.
- It has one `severity`, without the impact, likelihood or setting behind it.
- A mitigated risk doesn't say which controls treat it. An accepted risk doesn't say who accepted it or
  within what limits.
- Nothing records that a risk was shared with an insurer or a provider, or avoided. A Policy has only the two treatments
  it can act on.
- There is no residual risk: no target in the Policy, no actual value at audit.
- Nothing shows a threat that no control covers.
- Rating a risk is circular. Impact depends on what is at stake, and only a Policy's scope says that. But choosing that
  Policy's controls and applicability level already takes a judgment about impact, which belongs in the `RiskCatalog`.

### Goals

- Give assets their own catalog, which a register and a Policy can both cite.
- Make the `RiskCatalog` the risk register, with impacts, inherent ratings and treatments.
- Say which governed resources hold which assets, without an inventory.
- Let a Policy state which controls treat a risk, the residual they leave, and who accepted it.
- Let an audit record the actual residual against the same treatment.
- Let tools find the risks, threats, candidate controls and weaknesses that follow from a Policy's scope.

### Non-Goals

- **An asset inventory or system topology.** An asset here is a kind of information or process. The list of
  resources stays in the platforms that hold them.
- **Computing risk.** Gemara records ratings and results; a method does the math.
- **Treatment plans** with actions, owners and dates.
- **Exceptions (`Waived`).** A planned acceptance is not an exception. A finding within its limits is `Accepted`.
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

1. **References run one way:** asset catalog, register, Policy, logs, audit. An asset catalog names no register, and
   no register names a Policy.
2. **Control results never change a rating.** They feed the next Policy version. Ratings change only
   through a new assessment, which an audit can prompt by finding the assessment itself wrong. The risk
   owner can revisit a treatment at any time, in a new register version.
3. **Catalogs describe kinds, not instances.** A resource gets its assets from the scope entry that
   selects it or, when no matching entry names any, from its own `holds`.
4. **Context is shared; ratings are local.** Registers can cite one asset catalog and rate the same asset
   differently. An organization's register can hold only context, and each narrower register extends it and rates its
   own risks.
5. **Unknown stays unknown.** A value that can't be worked out is reported missing, never guessed.
6. **The schema checks what one file can show.** Anything that needs two files is a documented
   [tool rule](#what-tools-work-out).

The register is optional. A Policy with no `RiskCatalog` still works: its scope entries select resources and
carry levels, and can name assets from an asset catalog. Its `selection` never names a register, with or without one.

### Breaking the loop between scope and impact

Today a Policy needs the risk's impact, and the impact needs the Policy's scope. Assets break the loop. What harm to an
asset costs doesn't depend on where the asset is stored, so the register can rate it without a Policy or a list of
resources:

| Step | Recorded in | Needs |
|:---|:---|:---|
| 1. What is worth protecting, and how it is classified | `AssetCatalog` | Nothing |
| 2. What harm to each asset costs, then each risk's inherent rating and treatment | `RiskCatalog` | 1 |
| 3. Which resources hold which assets, their level, the controls, and the target residual | `Policy` | 1, 2 |

The assets a register rates are what it covers. Ratings are inherent, so choosing different controls never changes one.

The same data can seem to need two ratings. One of these is usually true:

| What differs | What it means | Where it goes |
|:---|:---|:---|
| The harm | They are different assets. Test data made up for the purpose is not customer records | Two entries in the asset catalog |
| How it is reached | One asset, two threats | Two risks in one register |
| Who judges it | One asset, two owners' views | Two registers citing one asset catalog |

Real customer records in a test system are still customer records. The register doesn't rate them lower for being there.

The level is still a judgment. The policy author picks it with the assets' classification and impact in view, and a
reviewer checks it (open question 9). Without a register, the level rests on the classification or on the author alone.

### Use cases

| ID | As a… | I want to… | See |
|:---|:---|:---|:---|
| UC1 | risk owner | say once what harm to each asset costs, so every risk to it starts from the same impact | [The register](#the-register) |
| UC2 | platform team | share assets and classifications, and let each project rate its own risks | [Assets](#assets) |
| UC3 | policy author | say which resources hold which assets, without listing them | [Scope](#scope) |
| UC4 | policy author | see which threats and controls my scope brings into play | [Tools](#what-tools-work-out) |
| UC5 | risk assessor | rate the inherent risk to the assets I assessed | [Risks](#risks-and-ratings) |
| UC6 | policy author | state the residual my controls leave, accepted by the risk owner | [Risks in a Policy](#risks-in-a-policy) |
| UC7 | risk owner | accept a risk within limits, saying who accepted it and when it is reviewed | [Treatments](#treatments) |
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
| Severity | How bad a finding is. Used on findings, not risks |
| Asset | A kind of information or business process worth protecting, such as customer records. Not a system or a resource |
| Weakness | A gap a threat can get through |

The [Gemara model](https://gemara.openssf.org/model/) and its layers don't change. The lexicon gains
`asset-catalog`, `inherent-risk`, `target-residual-risk` and `actual-residual-risk`, and `residual-risk` and
`risk-catalog` are reworded.

## Design Details

The snippets show every type and field this proposal adds or changes. Validation code and SDK tags are in
the [prototype](https://github.com/jpower432/sci/tree/prototype/0003-0008-0013), which still calls the risk rating
`severity`, keeps assets in the register, and has fields this revision removes.

The YAML excerpts come from one example, an online store. The full files are in [`examples/`](examples/):

- [`store-assets.yaml`](examples/store-assets.yaml): the asset catalog
- [`store-risks.yaml`](examples/store-risks.yaml): the risk register
- [`store-website-policy.yaml`](examples/store-website-policy.yaml) and
  [`store-invoicing-policy.yaml`](examples/store-invoicing-policy.yaml): two Policies that cite both
- [`eval-bucket-cdn-images.yaml`](examples/eval-bucket-cdn-images.yaml) and
  [`eval-vpn-access-review.yaml`](examples/eval-vpn-access-review.yaml): evaluation logs
- [`store-audit-findings.yaml`](examples/store-audit-findings.yaml): audit excerpts

### Assets

An asset is a kind of information or business process. The catalog says what it is, how it is classified and which
capabilities it relies on. Risks and scopes refer to it.

The `AssetCatalog` sits in Layer 3, as the counterpart to the `CapabilityCatalog` in Layer 2. A capability is what a
system can do, and a threat acts on it. An asset is what the organization wants to protect, and a risk harms it.

An asset is a kind of thing, not a system. If moving to a new server would change the entry, it is a resource, not an
asset: customer records are an asset, and `prod-db-01` is a resource. The catalog doesn't say where an asset is, how
it flows or which other assets it depends on. A Policy's [scope](#scope) says which resources hold it.

```
Risk ──names──▶ Threat ──through vectors──▶ Capability ◀──relies on── Asset
  └────────────────────────────harms──────────────────────────────────▲
```

The capability is where the two paths meet: a risk's threats should reach a capability that its asset relies on.

```cue
// AssetCatalog lists its own fields instead of embedding #Catalog. That leaves out extends and imports, so an asset is
// always named by the catalog that declares it, and groups, because classifications do that job
#AssetCatalog: {
	title: string

	metadata: #Metadata & {type: "AssetCatalog"} // a new #ArtifactType value

	// stakeholders declares the roles that own assets
	stakeholders?: #Stakeholders

	// classifications is the organization's data classification scheme
	classifications?: [#Group, ...#Group]

	// assets lists the kinds of information and business process worth protecting
	assets: [#Asset, ...#Asset]
}

#Asset: {
	id:          string
	title:       string
	description: string

	// classification names a level of the classification scheme
	classification?: #EntryMapping

	// owner names the roles that own this asset
	owner?: #RACI

	// capabilities are the Layer 2 capabilities this asset relies on: where threats reach it
	capabilities?: [#MultiEntryMapping, ...#MultiEntryMapping]
}
```

```yaml
assets:
  - id: invoice-records
    title: Invoice records
    description: Issued invoices, including the bank details customers pay to.
    classification:
      reference-id: store-assets
      entry-id: restricted
    capabilities:
      - reference-id: store-capabilities
        entries:
          - reference-id: CAP-VPN
          - reference-id: CAP-EMAIL
```

- The catalog stands alone for the reasons capabilities do
  ([ADR-0019](https://github.com/gemaraproj/enhancements/blob/main/decisions/0019-promote-capabilities.md)): several
  artifacts refer to assets, and assets have their own versions and owners.
- An asset has no impact. What harm to it costs depends on who is assessing, so the
  [register](#the-register) says it.
- A team with assets of its own writes its own catalog, and cites that and the shared one.
- A classification is a label. It sets no impact and names no applicability group. The policy author puts the
  level on the scope entry, and a reviewer checks it (open question 9).
- An asset names no threats. Which ones reach it follows from its capabilities, and the risks name the ones
  assessed.

### The register

```cue
// RiskCatalog is the risk register: the output of a risk assessment.
#RiskCatalog: {
	// ...existing fields...

	// extends names the one parent register whose context this one inherits
	extends?: [#ArtifactMapping]

	// asset-impacts rates what harm to each asset costs
	"asset-impacts"?: [#AssetImpact, ...#AssetImpact]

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

// AssetImpact rates each kind of loss for one asset
#AssetImpact: {
	asset: #EntryMapping
	impact: {
		confidentiality?: #Impact
		integrity?:       #Impact
		availability?:    #Impact
	}
}

// Impact is a consequence, not a level of risk: #RiskRating combines it with likelihood.
#Impact: "Low" | "Medium" | "High" | "Critical"
```

```yaml
asset-impacts:
  - asset:
      reference-id: store-assets
      entry-id: invoice-records
    impact:
      confidentiality: High
      integrity: Critical # a changed bank account moves money
```

- An asset has at most one entry in a register. Every asset that a rated risk names needs one, here or in the parent.
  CUE checks this when the register has no parent.
- A child register inherits its parent's asset impacts, risk categories and risk criteria. It never inherits risks or
  treatments, and may not redeclare a parent's id. Its own entry for an asset replaces the parent's.
- `extends` stays a list, as in every catalog, but holds exactly one parent. Other catalogs contribute groups and
  entries. A register also defines how risk is rated, and two parents could rate the same risk differently.
- `groups` is no longer required when risks are listed, because a risk's category can be the parent's. The schema
  checks only the categories a register names under its own id.
- A register holds one set of treatments per risk, such as a mitigation and the acceptance that refines it. An
  owner who rates or treats a risk differently uses another register, which can extend the same parent.
- Every reference that can reach a parent is an `#EntryMapping` naming its register. CUE checks references
  to the register's own id; references to the parent are tool rules.

### Scope

Only a Policy has a `scope`. Each entry selects resources and can say which assets they hold. It can also carry an
applicability level, as a fact about its resources. The level the Policy selects from these binds every resource it
governs, not only that entry's (proposal 0008).

```cue
#Scope: {
	in?: [#ScopeEntry, ...#ScopeEntry]

	// out carves resources out of what in selects
	out?: [#ScopeExclusion, ...#ScopeExclusion]
}

#ScopeEntry: {
	id: string

	// resources selects the real resources
	resources: #ResourceSelector

	// holds names the catalog's assets that these resources hold, or the processes they run. Left out
	// when there is no asset catalog, or when the resources hold no asset themselves
	holds?: [#EntryMapping, ...#EntryMapping]

	// applicability lists the levels these resources call for; a level the Policy selects binds every
	// resource it governs
	applicability?: [string, ...string]
}

#ScopeExclusion: {
	resources: #ResourceSelector
	justification: string & =~"\\S"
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

	// holds names the assets the evaluator already knows are here; used only when the scope entries that
	// match name none
	holds?: [#EntryMapping, ...#EntryMapping]
}
```

```yaml
scope:
  in:
    - id: customer-buckets
      resources:
        uris: ["s3://store-prod-customers*"]
      holds:
        - reference-id: store-assets
          entry-id: customer-records
      applicability: [tlp-red]
  out:
    - resources:
        uris: ["s3://store-cdn-*"]
      justification: Public files are published on purpose; this policy does not govern them.
```

A bucket created tomorrow is covered without anyone adding it. Matching is a tool rule:

- A resource matches a selector when it matches every field set. A field matches when any of its patterns
  does.
- A resource can match several entries, and then holds the assets of all of them.
- An exclusion wins over a match. When a scope lists `in` entries, a resource that none of them matches is out
  of scope.
- When no matching entry has `holds`, the resource's own `holds` applies. With neither, the resource is in scope
  and names no assets.

Shared infrastructure is in scope this way. A VPN gateway holds no customer records, but a control that protects
them is checked on it, so the website Policy selects it without `holds`:

```yaml
scope:
  in:
    - id: vpn-gateway
      resources:
        ids: ["vpn-gateway-*"]
        environments: [production]
```

Its failures count against every risk the failed control treats (see [What tools work out](#what-tools-work-out)).
An audit of a customer bucket can cite the gateway's evaluation log as evidence, because the Policy governs both.

### Risks and ratings

A risk is a scenario: a threat reaching an asset and causing one kind of loss.

```cue
#Risk: {
	// ...existing fields...

	// group (existing) becomes a reference to a risk category in this register or its parent
	group: #EntryMapping

	// assets name what this scenario harms. Required, as capabilities are on a threat
	assets: [#MultiEntryMapping, ...#MultiEntryMapping]

	// loss-of names the property of its assets that this scenario costs; one that costs two is two risks
	"loss-of"?: #Loss

	// consequence describes the consequence in prose; it replaces the free-text impact
	consequence?: string

	// threats (existing) names the threats that make up the scenario

	// owner (existing) is required once the register is no longer a draft

	// risk-rating combines impact and likelihood: the inherent level of risk, before any control. It
	// replaces severity. All three are required once the register is no longer a draft
	impact?:           #Impact
	likelihood?:       #Likelihood
	RR="risk-rating"?: #RiskRating

	// method names how the ratings were combined
	"rating-method"?: string

	// evidence links what the rating was made from
	evidence?: [#ArtifactMapping, ...#ArtifactMapping]

	// rationale explains the ratings: how much is at stake, who the harm reaches, and why an impact is
	// below its assets'
	rationale?: string

	// a rating is all or nothing
	if impact != _|_ || likelihood != _|_ || RR != _|_ {
		impact!:        #Impact
		likelihood!:    #Likelihood
		"risk-rating"!: #RiskRating
		rationale!:     string
	}
}

// Loss is what a scenario costs an asset
#Loss: "Confidentiality" | "Integrity" | "Availability"

// Likelihood runs from lowest to highest
#Likelihood: "Unlikely" | "Possible" | "Likely" | "Almost Certain"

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
    loss-of: Confidentiality
    assets:
      - reference-id: store-assets
        entries:
          - reference-id: customer-records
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

- Every risk has a rating and an owner, unless the register is a draft (`metadata.draft: true`). A risk with no rating
  can't be compared, prioritized or meaningfully accepted. `main` already requires a `severity` on every risk. A risk
  with no owner has nobody to accept it or its residuals.
- Every `reference-id` in a register or an asset catalog names one of the file's own `mapping-references`, which
  hold the source's title, version and optional `url`, or the file itself. Without that, nobody can tell which
  file or version an entry comes from. Other catalogs get the rule from gemara#584.
- Impact starts from the asset's entry in `asset-impacts` and is adjusted for how much is at stake and who the harm
  reaches.
- Detection is part of likelihood, not a third rating (open question 18).
- A risk not yet analysed is listed without a rating.
- A tool reports a rated risk that names no threats, and a threat that reaches an asset but that no risk to it
  names.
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

The treatment is decided with the assessment, so it lives in the register. All four standard options are there:

| Treatment | ISO/IEC 27005 calls it | What happens to the risk | In a Policy's `risks`? |
|:---|:---|:---|:---|
| `mitigated` | Modification | Controls lower it | Yes, with the controls and the residual they leave |
| `accepted` | Retention | The owner keeps it, within any limits | Yes, with the residual the owner accepted |
| `shared` | Sharing | Another party, such as an insurer, carries part of it. This includes transferring and delegating | No. What the owner keeps is mitigated or accepted, and the Policy cites that |
| `avoided` | Avoidance | The activity stops, or the asset goes | No. Nothing is left to govern |

On `main`, treatments are in the Policy, and only `mitigated` and `accepted` are there. That was on purpose: they are
the two a Policy can act on. It can require controls, or allow a risk to stand. An avoided risk doesn't usually reach
a Policy, because the activity that caused it has ended. What `main` lacks is a place to record the other two. The
register holds the full set, and a Policy still cites only the two it always had.

A mitigation lists no controls: each Policy lists its own under [`risks`](#risks-in-a-policy).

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
	justification: string & =~"\\S"

	// accepted-by lists the stakeholder roles that accepted the risk
	"accepted-by": [string, ...string]

	// accepted-at is when they accepted it, or last reviewed it and accepted it again
	"accepted-at": #Datetime

	// limits bound what is accepted
	limits?: [#AcceptanceLimit, ...#AcceptanceLimit]

	review?: #RiskReview
}

// SharedRisk leaves the risk owner accountable and has no residual of its own.
#SharedRisk: {
	id:            string
	risk:          string
	party:         string // a stakeholder party id
	agreement?:    #ArtifactMapping
	justification: string & =~"\\S"
}

// AvoidedRisk records that the activity ended or the asset is gone.
#AvoidedRisk: {
	id:            string
	risk:          string
	justification: string & =~"\\S"
}

// AcceptanceLimit holds while the parameter is within min and max, both inclusive, or is one of
// values. At least one bound is set.
#AcceptanceLimit: {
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
      accepted-by: [privacy-owner]
      accepted-at: "2026-11-30T00:00:00Z"
      limits:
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

An avoided risk needs only a `justification`:

```yaml
avoided:
  - id: AVD-GIFT-CARD-FRAUD
    risk: RSK-GIFT-CARD-FRAUD
    justification: The gift card service was closed and its records deleted, so no gift card can be issued or redeemed.
```

- Avoidance is settled in the risk assessment. No Policy cites an avoided risk.
- When an asset is gone, Policies stop naming it first. The next register version drops its impact, its risks and
  their treatments together, and then the asset catalog drops it.
- Treatment ids are unique across the four lists, because a Policy names a treatment by id alone.
- A failed control is always recorded as failed. An acceptance never changes a result; it decides the response:

  | Measured value | Response | Counts toward the residual of |
  |:---|:---|:---|
  | Within the acceptance's limits | A gate can let it through, or the fix can wait. An audit finding is `Accepted` | The acceptance |
  | Outside them, or not known | The Policy's enforcement applies: block or fix | The mitigation |

- Reviewing an acceptance and keeping it means accepting it again. The next register version moves `accepted-at` to the
  day of the review, along with `next-review`, and the earlier version keeps the original date.
- An acceptance applies to the resources a citing Policy governs that hold an asset its risk harms.
- An acceptance with no limits never covers a control failure. It accepts what is left while the
  mitigation's controls work.
- A Policy that excludes a control because of an acceptance says so in the exclusion's `justification`
  (proposal 0008), and states a residual for the acceptance.
- `#ComparisonOperator` is removed.

### Risks in a Policy

A Policy's `selection` says which controls it requires, and its `risks` say which risks those controls address. Each
entry cites one mitigation or acceptance in the register, lists the controls that carry a mitigation, and states the
target residual. The policy author proposes the residual; the risk owner's acceptance makes it the target. So while
the Policy is a draft (`metadata.draft: true`), an entry may leave out `accepted-by` and `accepted-at`. Any other
Policy needs both.

Every link from a risk to a control is here, whether the control is in the baseline or added above it. The risks to
address follow from the scope: its assets rely on capabilities, threats reach those capabilities, and risks name those
threats. That path only finds candidates, because assets often share a capability. Customer records and invoices both
rely on the VPN, but a false invoice is no risk to a Policy that holds only customer records. The assets a risk names
settle it.

```cue
#Policy: {
	// ...existing fields...

	// risks links each treatment this Policy cites to its controls, and states the risk they leave
	risks?: [#PolicyRisk, ...#PolicyRisk]
}

#PolicyRisk: {
	// treatment names a mitigation or an acceptance in the register
	treatment: #EntryMapping

	// controls maps the treatment to the controls that carry it, as this Policy requires them; used only
	// for a mitigation
	controls?: [#MultiEntryMapping, ...#MultiEntryMapping]

	// residual is the target: what is left while those controls work
	residual: #TargetResidual
}

#TargetResidual: {
	"risk-rating": #RiskRating
	rationale:     string

	// accepted-by lists the roles that accepted this residual; their holders are the risk's accountable owners.
	// accepted-at is when. Both are required once the Policy is no longer a draft
	"accepted-by"?: [string, ...string]
	"accepted-at"?: #Datetime

	// evidence links what the residual was judged from
	evidence?: [#ArtifactMapping, ...#ArtifactMapping]
}

#AssessmentPlan: {
	// ...existing fields...

	// limits are the register's acceptance limits this plan measures
	limits?: [#EntryMapping, ...#EntryMapping]
}

#Parameter: {
	// ...existing fields...

	// value is a threshold a limit compares against, or a score the plan recorded
	value?: number | string
}
```

```yaml
selection:
  controls:
    - reference-id: store-controls
      applicability: [tlp-red]

risks:
  - treatment:
      reference-id: store-risks
      entry-id: MIT-PII-WEB
    controls: # the selected controls that carry this mitigation
      - reference-id: store-controls
        entries:
          - reference-id: CTL-VPN-MFA
            remarks: MFA on every VPN login stops stolen passwords opening the network.
          - reference-id: CTL-PATCH
            remarks: Patching closes the known vulnerabilities an intruder would use.
    residual:
      risk-rating: Low
      rationale: >-
        With MFA on every VPN login, stolen passwords alone no longer open the
        network. Misdirected email has no control here; the owner judges it rare
        enough to leave at this level.
      accepted-by: [privacy-owner]
      accepted-at: "2026-12-01T00:00:00Z"

adherence:
  assessment-plans:
    - id: AP-PATCH
      reference-id: store-controls
      entry-id: CTL-PATCH.01
      frequency: every release
      limits: # the register's bound this plan measures
        - reference-id: store-risks
          entry-id: below-high
```

- The Policy selects every control its `risks` list, including ones that were already running.
- `controls` is an inline mapping from risk to control, the one such link that had no home. It never selects one.
- A listed control means the control as this Policy requires it: its requirements at the selected level, with the
  Policy's constraints on it. An assessment plan names a requirement on the same terms. Neither can name something the
  Policy doesn't select.
- One control can carry several mitigations, and is listed under each.
- It uses the same type as the other inline mappings, so it gains the detail proposed in
  [gemara#801](https://github.com/gemaraproj/gemara/issues/801) when they do.
- A Policy's `risks` cover only risks to assets its scope holds. A Policy for shared infrastructure requires its
  controls and leaves the residual to the Policies that govern the data, which can see every control on it.
- An inherited control counts only when the child Policy lists it under its own `risks`.
- The risk owner's acceptance is what makes a residual acceptable. No other limit judges it.

Accepting a residual is not the same as accepting a risk:

| | Accepted risk | Accepted residual |
|:---|:---|:---|
| Question | What do we do about this risk? | Is what's left acceptable? |
| Where | `treatments.accepted` in the register | `residual.accepted-by` in the Policy |
| Alternative to | Mitigating, sharing or avoiding | Nothing: every treatment a Policy cites has one |
| Changes when | The decision about the risk changes | A Policy version changes its controls |

A Policy that cites an accepted risk records both. The register says the owner will live with the risk, and the Policy
says at what level under its own controls.

Constraints, exclusions and exceptions change what is left:

| What happens | Effect |
|:---|:---|
| A constraint tightens a listed control | It comes with the control, so the residual can be lower, and `rationale` says so |
| The Policy excludes a control | The control can't be listed, so it can't lower the residual |
| An exception is known in advance | The register accepts that part of the risk, within limits, and it has its own residual |
| An exception is granted later | The target doesn't change. The finding is `Waived`, and the actual residual still counts the gap |

An exception is permission, not mitigation, so it never lowers a residual. How to record one is left to a later
proposal. A constraint is part of the Policy, so changing one makes a new version, and the risk owner accepts its
residuals again.

### Actual residual

Proposal 0013 defines the type, on an audit finding about a risk. The finding decides the risk once and lists one
actual residual for each of its treatments that the Policy set a target for, next to that target:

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
    residuals:
      - treatment:
          reference-id: store-risks
          entry-id: MIT-PII-WEB
        target-residual: Low
        actual: High
        rationale: >-
          Possible likelihood with High impact for the period. Above the Low
          the policy targeted.
      - treatment:
          reference-id: store-risks
          entry-id: ACC-LOW-CVSS
        target-residual: Medium
        actual: Medium
        rationale: >-
          Every release stayed below CVSS 7.0, as accepted. The MFA gap counts
          under the mitigation, not here.
```

A failed control counts under each mitigation that lists it in the Policy's `risks`. When an acceptance refines that
mitigation and the measured value is within its limits, the failure counts under the acceptance instead (see
[Treatments](#treatments)).

An audit judges one target, so the actual residual is per target. A view across the Policy is a tool's
roll-up.

### Weaknesses

Under a Policy, each threat in play is in one of six states. The first four never appear in an evaluation,
and a tool finds them by walking the artifacts. No schema change is needed.

| State | What shows it |
|:---|:---|
| **Unassessed** | The threat reaches a capability that an asset in scope relies on, but no risk to that asset names it |
| **Uncontrolled** | No control listed for the risk's mitigation maps to the threat, and it isn't accepted or shared |
| **Accepted or shared** | No control maps to the threat, and its risk has an acceptance with no limits, or a share |
| **Unverified** | A control is selected, but no plan covers it, or no log was produced this period |
| **Failed** | The control's evaluation failed |
| **Controlled** | The control's evaluation passed |

An acceptance with limits covers only what they measure, so it never hides a threat that has no control. In the
store example, misdirected email is Uncontrolled, although `ACC-LOW-CVSS` accepts part of the same risk. An owner who
accepts a threat like that gives it its own risk and accepts that.

### What tools work out

These rules need more than one file. The website documents them, and go-gemara gets the reference helpers.

What is in play for a Policy (UC4):

1. The assets its scope holds, then the capabilities those assets rely on.
2. The threats that reach those capabilities, then the register's risks to those assets that name them.
   Avoided risks, and threats that only they name, are left out.
3. **Candidate controls:** the ones that map to those threats, at the level the Policy selects.

Candidates are a check. A tool reports how they differ from the Policy's `selection`.

| Subject | Rule |
|:---|:---|
| Starting impact | A risk's is the highest impact its register gives its assets for its kind of loss. A missing one is reported |
| High-water mark | The highest impact per kind of loss that the cited register gives the assets a Policy's scope holds |
| What a resource holds | As under [Scope](#scope) |
| Parent register | A reference names an entry the parent declares; a child redeclares no parent id |
| Aliases | References in different files match on the artifact's `metadata.id` and `version`, not the alias |
| Asset versions | A Policy and its register cite the same version of an asset catalog. A difference is reported, and what is at stake for an asset that then matches nothing is unknown, never nothing |
| Treatments | An entry in a Policy's `risks` names a mitigation or an acceptance, and only a mitigation's lists `controls` |
| Risk in a Policy | It harms an asset that the Policy's scope holds |
| Controls listed for a risk | Each one has a requirement that the Policy selects or inherits. The schema already rejects a catalog the Policy doesn't select from, unless it extends another, and a control it excludes |
| Assessment plans | Each one names a requirement that the Policy selects or inherits. The schema already rejects a catalog the Policy doesn't select from, unless it extends another |
| Acceptance | The holders of `accepted-by` are the risk's accountable owners (open question 28) |
| What a failed check puts at stake | The highest inherent risk rating among the risks treated by the mitigations that list the failed control, on the assets the resource holds, or among all the risks those mitigations treat when the resource is in scope and names no assets. Unrated risks are reported, and a resource out of scope has nothing at stake |
| Audit scope | An audit's target falls within its Policy's scope |
| Audit coverage | Each governed target has an actual residual for each target residual whose risk names an asset it holds; otherwise the pair is reported unassessed |

Governed targets are the resources a Policy's scope selects, learned from an inventory or from the targets
of its logs.

A tool should also warn about:

- a rated risk with no treatment, naming its rating and owner. The register can say that a decision is still open;
- a mitigation in a Policy's `risks` that lists no controls;
- an added control that no entry in the Policy's `risks` lists, and that maps to no guideline the Policy adopts, so
  nothing says why it was added. This skips a Policy whose scope names no assets, because it can't list `risks`;
- a risk's threat that reaches no capability its assets rely on;
- threats that reach an asset only since the register version a Policy cites;
- an acceptance whose residual is lower than that of the mitigation it refines;
- an asset the Policy's scope holds that no register it cites rates;
- a Policy with an empty scope and assessment plans, which have nothing to assess;
- a risk matrix that gives one impact and likelihood two different ratings;
- a scope entry with no `holds` in a Policy that cites an asset catalog. That is right for shared infrastructure, and a
  gap for a data store.

The at-stake rule sorts failures without a new field. In the store example, a failed public-access check on a
customer bucket puts `RSK-OBJECT-READ` at stake, which is High. The same failure on a product image bucket has
nothing at stake, because the website Policy scopes it out. When a Policy governs both, they sort apart only if
the two assets have separate risks (open question 8). A finding states a baseline severity, which can be adjusted
once a risk is attached to it ([gemara#626](https://github.com/gemaraproj/gemara/pull/626)).

### Landing in phases

The three proposals land as two schema releases, each with its own migration note and fixtures.

| | Phase 1: register and Policy | Phase 2: audit |
|:---|:---|:---|
| Proposals | 0003 and 0008 | 0013, with this proposal's actual residual (UC14) |
| Adds | The asset catalog, the register, scope entries, `selection`, `extends`, a Policy's `risks` | `policy`, verifications, findings, the opinion and the actual residual |
| Removes | The Policy's `risks`, `imports` and scope dimensions | The `AuditLog`'s `criteria` and `results` |
| Changes elsewhere | `applicability` leaves `#Vector` and `#MappingTarget`; the `EvaluationLog` records its selection; `#Resource` gains `holds` | The `AuditLog`'s findings use the shared core from gemara#626 |
| Waits on | Both proposals `implementable` | Phase 1, 0013 `implementable`, gemara#626 and [gemara#506](https://github.com/gemaraproj/gemara/pull/506) |

- **The register and the Policy ship together** so that a treatment never has two homes, or a Policy no link
  to its risks. They can still be built and reviewed in parts, register first.
- **Until phase 2,** a target residual has no actual residual to compare against.
- **v2** renames `reference-id` to `entry-id` on the entries of `#MultiEntryMapping` (proposal 0008).

### Schema Compatibility

`RiskCatalog` and `Policy` are experimental, and so is the new `AssetCatalog`, so these breaking changes can ship in
a minor release. Two stable schemas change, and both changes only add: `#Resource.holds` is optional, and
`#ArtifactType` gains `AssetCatalog`. Proposal 0008 changes no stable shape.

Migrating a `RiskCatalog`:

| Change | What a producer does |
|:---|:---|
| `assets` is required on a risk | Name what each risk harms, and list those assets in an `AssetCatalog` |
| `impact` becomes a rating | Move the prose to `consequence` |
| `severity` is replaced by a full inherent rating | Drop it, because it may already count controls. Rate the risk again without them. Until every risk is rated, the register stays a draft |
| Every risk needs an `owner` | Name one, with its roles in `stakeholders`. Until every risk has one, the register stays a draft |
| Every `reference-id` in a register is declared | Add each source the register names to `metadata.mapping-references` |
| `max-severity` leaves the risk category | Drop it. The Policy's `risks` record what the risk owner accepted |
| `group` becomes an `#EntryMapping` | Add the register's own id as `reference-id` |
| `extends` names one parent | Keep one; the child inherits context only |
| Treatments move in from the Policy | Move each `risks.mitigated` and `risks.accepted` entry to `treatments`, keeping its ids. `risk` becomes the risk's id alone |
| An acceptance requires `justification`, `accepted-by` and `accepted-at` | Add all three |
| An acceptance has no `scope` | The limit usually marks a different asset. Give that asset its own risk, and accept that one |

Migrating a `Policy`:

| Change | What a producer does |
|:---|:---|
| `risks` becomes a list | Move the treatments to the register, then add one entry for each treatment cited, with its `residual`: the rating, `rationale`, `accepted-by` and `accepted-at`. List the controls that carry each mitigation |
| Scope selects resources | Replace the dimensions under `in` and `out` with entries that select resources. `sensitivity` becomes an asset's `classification`; the others have no new field (open question 7) |

### Test Plan

The files in [`examples/`](examples/) become fixtures, along with a register that extends another, a draft
with an unrated risk, one with an avoided risk, a Policy with no register that names an asset and carries a level, and
a log whose target carries a fallback label.

Negative fixtures, one per rule:

- **References:** an undefined classification or risk category; a `reference-id` missing from
  `mapping-references`, in a register and in an asset catalog; an undeclared role or party; a risk that names no
  asset; a rated risk whose asset has no impact; a treatment of a risk the register doesn't list.
- **Uniqueness:** duplicate classification, asset, scope entry or treatment ids; two impacts for one asset; two
  residuals for one treatment.
- **Scope:** an empty selector; an exclusion with no `justification` or a blank one; a baseline level that no entry
  carries.
- **Ratings:** a partial rating; a risk with no rating or no owner in a register that isn't a draft; a value that
  isn't a listed level.
- **Treatments and a Policy's `risks`:** an acceptance with no justification or a blank one, `accepted-by` or
  `accepted-at`; a limit with no bound; an entry with no `residual`, or a residual with no `accepted-by` or
  `accepted-at` in a Policy that isn't a draft; a listed control that the Policy excludes; a listed control or an
  assessment plan from a catalog the Policy doesn't select from.
- **Extends:** a register with two parents; an asset catalog with `extends` or `imports`.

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
6. **A middle tier.** Should a business-unit register sit between the organization's and a narrower one, which
   means a chain of `extends`?

**Assets and classification**

7. **Selector fields.** Platform tags, owners or regions would make selectors more precise, but need new fields on
   `#Resource`. Should they be added? `main`'s `technologies`, `geopolitical`, `users` and `groups` have no new
   home until then, unless plain strings stay (open question 31).
8. **How far a risk reaches.** Mostly decided: a difference in harm means two assets, and a difference in how they are
   reached means two risks ([Breaking the loop](#breaking-the-loop-between-scope-and-impact)). Still open: when a
   parent and child register both cover an asset, which treatment applies?
9. **Linking classification to a catalog's levels.** The policy author asserts the level and a reviewer checks
   it. Recommended for now. If automation needs more, use an organization's `MappingDocument` from
   classification to applicability groups.
   - What is the high-water mark checked against? Recommended: report it only.
10. **Requiring `scope` when risks are rated.** Decided: a register has no `scope`. The assets it rates say what it
    covers.
11. **When the level check runs.** A level still counts as carried when exclusions remove all of an entry's
    resources. Should that be reported? A Policy with an empty scope selects any level, because it is a parent that
    governs nothing itself (proposal 0008).
12. **The published shape of `extends`.** Decided: `#Catalog`'s list, limited to one parent. CUE checks the limit; the
    published JSON Schema can't express it.
13. **What feeds likelihood.** How exposed a capability is lives only in `rationale`. Recommended: record an
    exposure level per capability in the register.
14. **Requiring `loss-of` with a rating.** Without it, a tool can't find the starting impact. Recommended:
    require it.
15. **Approving the categorization.** Should the asset catalog record who approved its classifications, and when?
16. **Register scope and Policy scope.** Decided: compared by asset. A tool warns when a Policy's scope holds an asset
    that no cited register rates.
17. **A child's own criteria.** Recommended: a child declares no `risk-criteria`.

**Assessment, treatment and residual risk**

18. **Organization-defined scales.** Should an organization define its own impact and likelihood levels, and
    would that bring back a separate detection rating?
19. **A mitigation no Policy carries.** Should a tool report it?
20. **A risk in more than one category.** Should a risk be able to name more than one?
21. **A copied value.** An audit finding copies the target residual from the Policy. Recommended: keep the
    copy, with tool rules that it matches and that a target is at or below the inherent rating.
22. **Where a measured value is recorded.** An assessment log has no field for the value a limit is checked
    against, and `#Parameter.value` means two things. Recommended: drop `value`. Should limit ids be unique
    across the register, as in the prototype?
23. **One target residual per risk.** Several treatments and Policies can each state one. Recommended: a tool takes
    the highest. May one register combine treatment kinds for one risk, as the prototype allows? Is a
    residual aggregated across Policies recorded anywhere?
24. **A rating a tool can recompute.** Recommended: `rating-method` names an identified criteria set, `#Risk` records
    who assessed it and when, and a tool reports a rating the matrix doesn't give.
25. **Provider and common controls.** How does a Policy count a control run outside its `extends` chain?
    Recommended: the Policy selects it and lists it under the risk, and its plan cites the provider's log or audit.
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

**Enforcement**

30. **Citing the acceptance.** An `EnforcementLog` action can cite exceptions, but not the acceptance that
    let a failure through. Should it have a field for that? Until then, the action's `message` can name it.

**The asset catalog**

31. **Plain strings in scope.** On `main`, a scope can say `sensitivity: [confidential]` with no other file. Here,
    naming data takes an asset catalog. Should a scope entry also allow plain strings for a small project? They would
    describe the resources, but no rule could join on them.
32. **Its layer.** Decided: Layer 3, as the counterpart to Layer 2's capabilities.
33. **Building on another asset catalog.** `extends` and `imports` would let one asset be named through two catalogs,
    and references to it would not match. Recommended: leave both out until a user needs them. Adding them later
    breaks nothing.

## Alternatives Considered

- **Separate proposals for each part.** A residual with nothing to compare it to is hard to judge alone.
- **A scope on the register.** No rating reads it, the Policy would list the same resources again, and the assessor
  would need the resources before a Policy exists.
- **An asset inventory in the catalog.** Layer 3 can't know instances, and inventories already exist.
- **Assets in the register.** It needs one file and one version pin fewer. But a Policy with no risk assessment would
  need a risk register to name its data, and registers that rate one asset differently would have to share a parent.
- **An asset with no link to capabilities.** Nothing would show how a threat reaches it, only the risk's word.
- **A baseline impact on each classification, raised per asset.** Impact would be set in two places.
- **Applicability groups on classifications.** That is a second place that selects. Only the Policy's `selection` does.
- **Labels on resources as the only way.** Every evaluator would need the asset catalog, and what a new resource
  holds would be unknown until it was tagged.
- **Treatment or rating in the Policy.** Both are outputs of the assessment. A rating there also makes the Policy an
  input to its own risk picture.
- **Residual in the register.** With several Policies picking different controls, one value is wrong for all but one.
- **Controls listed on the mitigation in the register.** Several Policies can carry one mitigation with different
  controls, and the register names no Policy.
- **The link on each control selection.** A control in the baseline has no entry of its own to hold it, and adding
  one would select the control again.
- **Ratings that count existing controls.** The rating would depend on a Policy, and a control could count twice.
- **Keeping the name `severity` for the level of risk.** Many readers take it to mean the consequence, which is
  impact, and findings use it for how bad they are.
- **Structured fields for scale and reach.** No rule read them. The `rationale` holds those facts.
- **Detectability as its own rating.** It bears on likelihood or impact (open question 18).
- **A limit that names its plan.** The register would then name a Policy.
- **A `Weakness` artifact.** It would duplicate facts that follow from existing artifacts, and drift.

## Drawbacks

- It adds a lot of optional surface to the `RiskCatalog` and `Policy`.
- It adds an artifact type. The register and the Policy each pin a version of the asset catalog, and the two can drift.
- It breaks every `RiskCatalog` with risks and every `Policy` with `risks`.
- Inherent ratings ask assessors to set aside controls already running, and every control that lowers a risk
  has to be selected in a Policy to count.
- One set of treatments per risk per register means more registers.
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
- 2026-12-22: A finding states a severity, which can be adjusted for an attached risk, as in gemara#626
- 2026-12-22: Slimmed asset classes to `assets`: a classification, owner, impact and capabilities. Removed baseline
  impacts and dimensions, and `scope` lists the resources that hold each asset
- 2026-12-28: Made `holds` optional on a scope entry, for Policies with no register and for shared infrastructure.
  An audit finding lists an actual residual per treatment
- 2026-12-28: The link from a mitigation to its controls moved from the control selection to an inline mapping on the
  Policy's residual, following 0008
- 2026-12-28: An acceptance's criteria decide the response to a failed control and which residual it counts toward,
  never the control's result
- 2026-12-28: An acceptance with criteria no longer hides a threat with no control. Added the Accepted or shared state
- 2026-12-28: A register's `extends` is a list of exactly one parent, and a child can use its parent's risk categories
- 2026-12-28: Risk avoidance stays in the register, and Policies no longer check for it
- 2026-12-28: Corrected the treatment, scope and asset wording, and the image bucket log, which cited a plan of a
  Policy that excludes it
- 2026-12-28: A Policy states residuals only for assets its scope holds
- 2026-12-28: Corrected the migration steps for `severity` and for a treatment's `risk`
- 2026-12-28: Said where an acceptance applies, and how to migrate one that had a `scope`
- 2026-12-28: Matched 0008: a selected level binds every resource the Policy governs
- 2026-12-28: Moved assets and classifications to an `AssetCatalog`, following ADR-0019. Impact stays in the register,
  and every risk names an asset
- 2026-12-28: The Policy's `residuals` became `risks`, the one place that links risks to controls, whether a
  control is in the baseline or added
- 2026-12-28: Grouped the target under `residual`. A Policy's `risks` and assessment plans name only what it
  selects, with its constraints
- 2026-12-29: A tool no longer reports an unexplained addition in a Policy whose scope names no assets
- 2026-12-29: A draft Policy may leave out who accepted a residual and when
- 2026-12-29: Dropped `scope` from the register, and explained how assets break the loop between impact and a Policy's
  scope
- 2026-12-29: Renamed fields whose names clashed with each other or with ISO terms: `limits` and `accepted-by` on an
  acceptance, `accepted-at` on a residual, `loss-of` and `rating-method` on a risk, `justification` on a scope
  exclusion, and the likelihood level `Almost Certain`. A Policy's `requirements` became `selection`, following
  enhancements#8
- 2026-12-29: Listed the four treatment options, and why a Policy cites only two of them
- 2026-12-29: An acceptance in the register requires `accepted-at`, as a residual in a Policy does
- 2026-12-29: A residual's `accepted-by` is a list, like the register's, since a risk can have several accountable
  owners
- 2027-01-01: Every risk needs a rating and an owner unless the register is a draft
- 2027-01-01: A tool warns about a risk matrix that rates one impact and likelihood twice
- 2027-01-01: A finding within an acceptance's limits has the disposition `Accepted`, added in gemara#626
- 2027-01-01: A register and an asset catalog declare every source they reference
- 2027-01-01: A review that keeps an acceptance moves its `accepted-at`
- 2027-01-01: A tool warns about a rated risk with no treatment
- 2027-01-01: A `justification` can't be blank
