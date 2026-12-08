---
title: Assessment plans that cover many requirements
number: 0005
authors:
  - "@eddie-knight"
status: provisional  # provisional | implementable | implemented | deferred | rejected | withdrawn | replaced
created: 2026-12-08
last-updated: 2026-12-08
tracking-issue: https://github.com/gemaraproj/enhancements/issues/5
affected-repositories:
  - gemaraproj/gemara
  - gemaraproj/go-gemara
  - gemaraproj/gemara-react
replaces: []
replaced-by: []
related-adrs: []
---

# 0005: Assessment plans that cover many requirements

## Summary

A Policy assessment plan names exactly one assessment requirement through `requirement-id`. This
proposal adds a `requirements` selector to `#AssessmentPlan`. The selector picks requirements from
one imported catalog by requirement ID, by control, or as the whole catalog, and can narrow the
result by applicability group. One plan can then set the frequency and evaluation methods for many
requirements at once. `requirement-id` stays valid for v1 compatibility.

## Motivation

`#AssessmentPlan` in `policy.cue` ties each plan to a single requirement:

```cue
#AssessmentPlan: {
	id:               string
	"requirement-id": string @go(RequirementId)
	frequency:        string
	"evaluation-methods": [...]
	...
}
```

This causes two problems.

**Plans don't scale.** A policy that assesses a catalog the same way everywhere has to repeat one
plan per requirement, identical except for `requirement-id`. The FINOS Common Cloud Controls
project hit this in
[finos/common-cloud-controls#1321](https://github.com/finos/common-cloud-controls/issues/1321).
CCC wants to publish a reference policy for issuing certifications to infrastructure and test packs.
In that policy it wants to say *"the Behavioral evaluation method applies to the whole Kubernetes
catalog, where applicability is `behavioural`"*. Today that means one plan for every requirement in
the catalog, and someone has to update the list each time the catalog changes.

**`requirement-id` is ambiguous.** It is a bare string with no link to `imports.catalogs`. A policy
that imports two catalogs can't say which one an ID belongs to, and a tool can't check that the ID
exists without guessing. Everywhere else, the schema cites an entry in another artifact with a
`reference-id`, as in `#EntryMapping` and `#CatalogImport`.

### Goals

- Let one assessment plan cover a list of requirement IDs, a list of controls, or a whole imported
  catalog.
- Let a plan narrow its selection by applicability group, and leave out specific controls or
  requirements.
- Tie every selection to a catalog in `imports.catalogs` through `reference-id`.
- Keep every existing policy valid.

### Non-Goals

- **Wildcards or patterns over IDs.** Requirement IDs are opaque strings. Glob matching would make
  every consumer agree on an ID grammar that Gemara doesn't define. Lists and applicability cover the
  CCC case without one.
- **Precedence between plans.** When several plans match a requirement, all of them apply (see
  [Overlapping plans](#overlapping-plans)). This proposal adds no specificity or override rules.
- **Selecting across catalogs in one plan.** A selector names one catalog. A policy that wants the
  same plan for two catalogs writes two plans.
- **Removing `requirement-id`.** It is deprecated here and can be removed in a future v2.

## Proposal

An assessment plan sets either `requirement-id` (as today) or the new `requirements` selector. It
must set exactly one of them.

The selector names one imported catalog and says which of its assessment requirements the plan
covers:

| Field             | Meaning                                                                       |
|:------------------|:------------------------------------------------------------------------------|
| `reference-id`    | Required. Must match the `reference-id` of an entry in `imports.catalogs`.    |
| `requirement-ids` | Select these assessment requirements.                                         |
| `control-ids`     | Select every assessment requirement under these controls.                     |
| `applicability`   | Keep only requirements that have at least one of these applicability IDs.     |
| `exclusions`      | Leave out these control or assessment requirement IDs.                        |

A tool resolves the selection in this order:

1. Start from the requirements of the catalog import, after that import's own `exclusions` and
   `applicability` have been applied. A plan can't bring back something the policy left out.
2. If neither `requirement-ids` nor `control-ids` is set, take every requirement in that set.
   Otherwise take the union of the listed requirements and the requirements under the listed
   controls.
3. If `applicability` is set, keep only requirements whose applicability includes at least one
   listed ID. This works the same way as `#CatalogImport.applicability`.
4. Remove anything named in `exclusions`. A control ID removes every requirement under that control.

The plan's `frequency`, `evaluation-methods`, `evidence-requirements`, and `parameters` apply to
every requirement in the result.

The CCC case becomes a single plan:

```yaml
imports:
  catalogs:
    - reference-id: CCC.K8s

adherence:
  assessment-plans:
    - id: k8s-behavioural
      requirements:
        reference-id: CCC.K8s
        applicability: [behavioural]
      frequency: daily
      evaluation-methods:
        - id: behavioral-check
          type: Behavioral
          mode: Automated
          required: true
          description: Probe the cluster to confirm the behaviour
```

The other shapes:

```yaml
    # a list of requirements
    - id: encryption-reqs
      requirements:
        reference-id: CCC.K8s
        requirement-ids: [CCC.K8s.C01.TR01, CCC.K8s.C01.TR02]
      ...

    # every requirement under some controls, minus one
    - id: network-controls
      requirements:
        reference-id: CCC.K8s
        control-ids: [CCC.K8s.C03, CCC.K8s.C04]
        exclusions: [CCC.K8s.C04.TR03]
      ...
```

### Overlapping plans

A requirement can match more than one plan, for example a catalog-wide plan and a plan for one
control. All matching plans apply, and their evaluation methods add up. To keep the broad plan off
part of the catalog, list that part in the broad plan's `exclusions`.

We chose this over "most specific wins" because tools don't need precedence rules, and a reader can
see every obligation for a requirement by collecting the plans that match it. We chose it over
treating overlap as an error because the schema can't detect overlap without loading the catalog.

## Design Details

### Schema changes (`gemaraproj/gemara`, `policy.cue`)

```cue
#AssessmentPlan: {
	id: string
	// requirement-id names a single assessment requirement. Deprecated: use requirements instead; kept for v1 compatibility.
	"requirement-id"?: string @go(RequirementId)
	// requirements selects the assessment requirements this plan covers from one imported catalog
	requirements?: #RequirementSelector @go(Requirements,optional=nillable)
	frequency:     string
	"evaluation-methods": [#AcceptedMethod & {type: #EvaluationMethodType}, ...#AcceptedMethod & {type: #EvaluationMethodType}] @go(EvaluationMethods)
	"evidence-requirements"?: string @go(EvidenceRequirements)
	parameters?: [#Parameter, ...#Parameter]
}

// RequirementSelector picks assessment requirements from one imported catalog.
#RequirementSelector: {
	// reference-id must match the reference-id of an entry in the policy's imports.catalogs
	"reference-id": string @go(ReferenceId)
	// control-ids selects every assessment requirement under these controls
	"control-ids"?: [string, ...string] @go(ControlIds)
	// requirement-ids selects these assessment requirements
	"requirement-ids"?: [string, ...string] @go(RequirementIds)
	// applicability keeps only requirements with at least one of these applicability IDs
	applicability?: [string, ...string]
	// exclusions lists control and assessment requirement IDs to leave out of the selection
	exclusions?: [string, ...string]
}
```

The cross-field rules live on `#Policy`, because only `#Policy` can see `imports`:

```cue
	// each assessment plan must set exactly one of requirement-id or requirements, and requirements.reference-id must match the reference-id of an entry in imports.catalogs
	if adherence."assessment-plans" != _|_ {
		let _catalogRefs = [if imports.catalogs != _|_ for c in imports.catalogs {c."reference-id"}]
		for i, p in adherence."assessment-plans" {
			if p."requirement-id" == _|_ if p.requirements == _|_ {
				_planNoSelection: "\(i)": error("assessment plan \(p.id) must set requirement-id or requirements")
			}
			if p."requirement-id" != _|_ if p.requirements != _|_ {
				_planBothSelections: "\(i)": error("assessment plan \(p.id) sets both requirement-id and requirements")
			}
			if p.requirements != _|_ {
				_planCatalogValidation: "\(i)": _catalogRefs & list.Contains(p.requirements."reference-id")
			}
		}
	}
```

The exactly-one rule can't sit on `#AssessmentPlan`. Checked against the bare definition, both
fields are absent, so the `error()` would fire on `cue vet` of the package itself. Placing it inside
the loop over concrete plans follows the pattern the retention rules use.

The schema can't check that `requirement-ids`, `control-ids`, `applicability`, and `exclusions`
name entries that actually exist in the catalog, because it doesn't load the catalog.
`#CatalogImport.exclusions` and `applicability` have the same limit today. Tools that resolve the
catalog should report unknown IDs.

### Evaluation and enforcement logs

No change. `#AssessmentLog` already records `requirement` and `plan` as separate `#EntryMapping`s.
A plan that covers many requirements produces one assessment log per requirement, each citing the
same plan. `#EnforcementLog.plan` works the same way.

### SDK and tooling

- **go-gemara:** regenerate types after the spec release. `AssessmentPlan.RequirementId` stays, and
  `AssessmentPlan.Requirements` (`*RequirementSelector`) is added. Add a helper that resolves a plan
  against a loaded `ControlCatalog` and returns the selected requirement IDs, so every consumer
  applies the resolution order above in the same way. Code that reads `RequirementId` today has to
  handle plans where it is empty.
- **gemara-react:** regenerate types. A future Policy renderer shows the selector, not a single ID.
- **Docs:** regenerated schema pages pick up the new definition. Add `#RequirementSelector` to
  `docs/schema-nav.yml`.

### Schema Compatibility

This change is backward compatible for producers: every existing policy still validates. It is not
backward compatible for consumers, because `requirement-id` goes from required to optional. A reader
that assumes the field is present will find it missing on plans that use `requirements`.

`make breaking-check`, run against the draft above, reports exactly these three findings:

```
ERR[response-property-became-optional] AssessmentPlan: the response property `requirement-id` became optional
ERR[response-property-became-optional] Adherence: the response property `assessment-plans/items/requirement-id` became optional
ERR[response-property-became-optional] Policy: the response property `adherence/assessment-plans/items/requirement-id` became optional
```

This proposal takes the allowlist path and adds three schema-scoped entries to `.oasdiff-allow`:

```
response-property-became-optional AssessmentPlan
response-property-became-optional Adherence
response-property-became-optional Policy
```

Two things justify this over waiting for v2. `policy.cue` is `@gemara(status="experimental")`, and
consumers only break on policies that opt into the new field. Migration is optional: authors can
switch a plan from `requirement-id` to `requirements` whenever they like, and the change also makes
them name the catalog.

### Test Plan

In `gemaraproj/gemara`, wired into `test/schema_test.go`:

- `good-policy-assessment-plan-selectors.yaml`: one plan each for `requirement-ids`, `control-ids`,
  a whole catalog with `applicability` and `exclusions`, and a legacy `requirement-id` plan.
- `bad-policy-assessment-plan-no-selection.yaml`: a plan with neither field.
- `bad-policy-assessment-plan-both-selections.yaml`: a plan with both fields.
- `bad-policy-assessment-plan-unknown-catalog.yaml`: `requirements.reference-id` not in
  `imports.catalogs`.
- `bad-policy-assessment-plan-empty-list.yaml`: `control-ids: []`.
- All existing `good-policy*` fixtures still pass.
- `make breaking-check` passes with the three allowlist entries and nothing else.

All of the cases above were checked against the draft schema in a local copy of the spec with
`cue vet -d '#Policy'`: each good case passes and each bad case fails on its intended rule.

In `gemaraproj/go-gemara`: table tests for the resolution helper covering each selector shape,
the interaction with import-level exclusions and applicability, and union of `requirement-ids` with
`control-ids`.

## Alternatives Considered

- **Make `requirement-id` a list.** Turning it into `[string, ...string]` changes the type of an
  existing field, which breaks both producers and consumers. It also doesn't cover "whole catalog"
  or "by control", and it leaves the ID unqualified.
- **Wildcards in `requirement-id`** (for example `CCC.K8s.*`). Suggested in the CCC thread. Rejected
  under Non-Goals: Gemara doesn't define an ID grammar, so pattern meaning would vary by catalog.
- **Applicability groups in the catalog alone.** CCC could tag requirements in the catalog and skip
  the policy. That works for grouping, but it loses the structured `type` and `mode` fields on
  evaluation methods, which are the reason to use a policy here.
- **A v2-only change.** Removing `requirement-id` in a v2 module gives the cleanest schema. It makes
  CCC wait for a major release, though, and v2 can still remove the deprecated field later.
- **Most-specific-wins precedence.** Easier for authors to override, but every tool would have to
  implement and agree on a precedence order. Exclusions cover the same need with no new rules.

## Drawbacks

- Two ways to name a requirement exist until v2.
- Working out which plans apply to a requirement now takes the catalog. A tool can no longer answer
  it from the policy alone.
- Readers that assume `requirement-id` is always present have to change before they read policies
  that use the selector.

## Implementation History

- 2026-12-08: Proposal opened
