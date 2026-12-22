---
title: Define applicability and consistent cross-artifact selection
number: 0008
authors:
  - "@jpower432"
status: provisional  # provisional | implementable | implemented | deferred | rejected | withdrawn | replaced
created: 2026-12-10
last-updated: 2026-12-22
tracking-issue: https://github.com/gemaraproj/enhancements/issues/8
affected-repositories:
  - gemaraproj/gemara
  - gemaraproj/go-gemara
  - gemaraproj/gemara-react
  - gemaraproj/gemara-python
  - gemaraproj/website
replaces: []
replaced-by: []
related-adrs: []
---

# 0008: Define applicability and consistent cross-artifact selection

## Summary

Applicability is a justified decision an organization makes about itself: which requirements bind what
it governs, and why. Gemara records part of that decision today and none of the why. It also blurs
applicability with scope, and points from one artifact to another's entries in several different ways.

This proposal gives three parts of a Policy one job each:

- **Scope** says which resources are governed, which assets they hold, and the applicability groups they
  carry. It supplies facts and never selects.
- **Requirements** is the one place that selects, and it says why. `guidance` adopts obligations and
  `controls` selects controls.
- **`extends`** builds on one parent Policy's requirements, which a child may add to but not reduce.

It also gives every cross-artifact pointer one shape, removes applicability from vectors and mapping
targets, and defines how logs record the selection. Applicability groups stay in
`metadata.applicability-groups`.

It lands with [enhancements#3](https://github.com/gemaraproj/enhancements/issues/3) (assets, risk
register and residual risk). [enhancements#13](https://github.com/gemaraproj/enhancements/issues/13)
(AuditLog) follows.

## Motivation

Several open threads depend on what applicability means, and none can settle it alone:
[gemara#653](https://github.com/gemaraproj/gemara/issues/653),
[gemara#706](https://github.com/gemaraproj/gemara/issues/706), and
[proposal 0005](https://github.com/gemaraproj/enhancements/pull/6).

### Pointers between artifacts have no single shape

`reference-id` should name an entry in the artifact's own `metadata.mapping-references`. Not every
pointer follows that:

| Pointer | Today |
|:---|:---|
| `#EntryMapping`, MappingDocument source and target | `reference-id` + `entry-id`. Consistent. |
| `#MultiEntryMapping` (catalog `imports`, AuditLog `criteria-reference`) | `reference-id`, then `entries: [{reference-id}]`: an entry id in a field named `reference-id`. |
| Policy `imports.catalogs` and `imports.guidance` | `reference-id`, with entry ids as bare strings in `exclusions` and in constraint `target-id`. |
| Assessment plan | `requirement-id` alone, so it cannot say which catalog the requirement comes from. |

Catalog `imports` and Policy `imports` also share a name and do different things: one pulls entries into
a catalog, the other adopts a catalog's requirements.

### The schema defines applicability six ways

| Where | What its comment says |
|:---|:---|
| `metadata.applicability-groups` | "classify within this artifact to specify scope" |
| Assessment requirement | "situations where this text functions as a requirement" |
| Guideline | "contexts in which this guideline applies" |
| Vector | "contexts in which this vector can manifest" |
| Mapping target | "contexts in which this target mapping holds" |
| `#AssessmentLog` | "elevated from the Layer 2 Assessment Requirement to aid in execution and reporting" |

The Policy `#Scope` comment then defines scope as "applicability", while the metadata comment defines
applicability as "scope".

### The schema invites tagging

`applicability` is the only multi-valued list on a catalog entry, so it collects every tagging need. Some
catalogs use it for levels a Policy can select, such as `maturity-1` or `tlp-red`. Others use it to
describe the entry: its asset type (`fedora-linux`), pipeline stage (`at-write`), or test method
(`behavioural`). Those are real needs, but they are not decisions about what applies.

### A Policy has nowhere to say why

A Policy can adopt a catalog and exclude entries, but it cannot record the reason for either. Controls
already link to guidelines and threats, and the risk register will record a treatment for each risk, so
a decision could be traced to an obligation or a risk if the Policy could state the link.
[gemara#641](https://github.com/gemaraproj/gemara/issues/641) asks for this on exclusions.

### Goals

- Make a Policy's `requirements` the one place that selects, always explicitly and with a stated reason.
- Limit applicability to entries that can become requirements.
- Define scope, applicability, applicability groups and catalog groups so they don't overlap.
- Give every cross-artifact pointer the same shape.
- Let one Policy extend another, add-only.
- Define how logs record the selection, both when a Policy drives the evaluation and when a consumer
  applies its Policy to results someone else published.

### Non-Goals

- **Moving applicability groups.** They stay in `metadata`.
- **Labels.** Tags for display and filtering belong to a separate proposal, including the filtering in
  gemara#653 and [gemara#754](https://github.com/gemaraproj/gemara/issues/754).
- **The asset model.** Assets, classification, inventory and `resources` selectors belong to
  enhancements#3 and [gemara#636](https://github.com/gemaraproj/gemara/issues/636).
- **Assurance levels.** How rigorously a requirement is checked, and by whom, belongs to assessment plans
  (proposal 0005).
- **Selecting by applicability in catalog `imports`.** Catalogs import entries by id.
- **Coverage of obligations.** Computing it from mappings is a follow-up.
- **Checking that references resolve.** See
  [proposal 0009](https://github.com/gemaraproj/enhancements/pull/10).
- **Shared selections that can be tailored down.** `extends` is add-only.
- **Pending decisions.** An entry nobody has decided on looks the same as one left out (open question 13).

## Proposal

### Definitions

- **Scope:** who or what is governed.
- **Applicability:** which rules apply to what is governed, based on its traits or conditions.
- **Applicability group:** a level on an ordered scale, declared by a control or guidance catalog so that
  a Policy can select it. Moving along the scale changes which requirements bind or how strict they are.
- **Catalog group:** a section of a catalog, like a control family. Each entry belongs to exactly one.
- **Requirement set:** a Policy's `requirements`. It holds the selection; resolving it gives the
  guidelines and assessment requirements that become the Policy's rules.

Traits describe a kind of resource, not an instance. "A project at maturity level 2" is a trait, decided
ahead of time. "This repository has no releases" is a fact found during a run, and is recorded as a
result.

### What counts as an applicability group

| If the value | Example | It is |
|:---|:---|:---|
| Is a level that picks which requirements meet the objective | `tlp-red`, `maturity-2` | An applicability group |
| Says whether something is present in what is governed | wireless networks | A reason to adopt a catalog or exclude an entry |
| Decides whether a whole framework binds the organization | a regulation for one market | A guidance selection |
| Describes the entry | `fedora-linux`, `at-write` | A label |
| Changes how, how often, or by whom it is checked | an independent assessor | Assurance, on the assessment plan |
| Is a fact about one target, found during a run | no sshd on this host | A `Not Applicable` result |

A level is the catalog author's starting point for a kind of resource. The organization's risk assessment
tailors around it.

### What can carry applicability

Only entries that can become requirements:

| Entry | Applicability |
|:---|:---|
| Assessment requirement | Required |
| Guideline | Optional; it binds when a Policy selects it |
| Control | No: it follows from its requirements |
| Policy constraint | No: it applies by definition |
| Principle, threat, vector, capability, risk, mapping target | No: none of them binds as a rule |

### Membership

Each entry lists every level it belongs to. Tools never compute membership from the order of levels,
because higher is stricter but not always a superset: a `maturity-1` requirement may also hold at
`maturity-2`, while a `tlp-red` requirement may replace its `tlp-amber` counterpart.

A Policy selects one level per scale, and every level it selects must be one a scope entry carries.
That level then binds every resource the Policy governs: an entry's `applicability` says why the level is
selected, not where it applies. Resources at different levels go in different Policies.

The Policy author puts the level on the scope entry, and a reviewer checks it against the classification of
the assets the entry holds, in the risk register. How to link the two is enhancements#3, open question 9.

### Addressing

Every pointer to another artifact's entries follows one rule:

- `reference-id` names an entry in the artifact's own `metadata.mapping-references`, and nothing else.
- `entry-id` names one entry in the referenced artifact; `entries` names several.
- Qualifiers such as applicability, exclusions and constraints sit beside the pointer.

A `reference-id` is local to its file. Tools joining pointers across files match on the referenced
artifact's `metadata.id` and `version`.

### Selection

```yaml
requirements:
  guidance:
    - reference-id: ACCOUNT-GUIDANCE
      entries:
        - entry-id: ACCT-01
      binding:
        mode: Contractual
        text: The customer contract requires account management.
  controls:
    - reference-id: OSPS-B
      applicability: [maturity-2]
      exclusions:
        - entry-id: OSPS-AC-04.01
          justification: # text alone: open question 18
            text: The project has no CI/CD pipelines, so there are no task permissions to set.
```

Each item must set `applicability`, `entries`, or both; nothing selects a whole catalog by default.
Within an item:

1. **Entries** name the candidates. A control id stands for all its requirements. With no entries, every
   entry is a candidate.
2. **Applicability** keeps the candidates that belong to the selected level. A guideline that lists no
   groups can be selected only by id.
3. **Exclusions** are removed last.

Several items may name the same catalog. Their results unite, then every item's exclusions are removed.
This is how a Policy tailors up: one item selects the level, and another names entries outside it.

Nothing else selects. Assessment plans can only address requirements already in play, and a tool's filter
is a view, not a decision. Catalog groups are not a selection axis either, because an author can
reorganize them without meaning to change what a Policy requires.

### Justification

Each reason is recorded in its own place:

| Reason | Recorded as |
|:---|:---|
| **Obligation:** law, contract, the organization's own mandate, or a framework adopted voluntarily | A guidance selection with its `binding`; a control justification's `implements` |
| **Risk:** the treatment decided in the risk register | A control justification's `mitigates`; an exclusion's `accepts` |
| **Categorization:** a level that is a fact about the governed resources | The scope entry's `applicability`; no justification needed |

```cue
#ControlJustification: {
	// implements names a guideline in a guidance catalog that requirements.guidance selects
	implements?: #EntryMapping

	// mitigates names a register mitigation this selection carries; never set on an exclusion
	mitigates?: #EntryMapping

	// accepts names the register acceptance an exclusion relies on; set only on an exclusion
	accepts?: #EntryMapping

	// text states the reason
	text: string
}
```

- A control selection's justification names `implements`, `mitigates`, or both. The prototype leaves the
  justification itself optional (open question 19).
- `mitigates` is the only link from a control to the mitigation it carries, so the Policy names every such
  control, including ones a level already selects (open question 10).
- `accepts` records a planned acceptance. Exceptions (`Waived`) are out of scope (open question 16).
- CUE checks where each field appears. Whether it names the right kind of treatment needs the register, so
  tools check that.

An organization that maintains its own harmonized controls records obligations the same way: it selects
the guidance with a `binding`, and its controls `implement` that guidance.

### Extending a Policy

```yaml
extends:
  reference-id: org-baseline-policy
```

A Policy may extend one other Policy, and chains are allowed. The child inherits the parent's resolved
requirement set and nothing else: not its residuals or assessment plans. It may add requirements but not
exclude an inherited one, so a baseline is a floor. A child that cannot keep an inherited requirement stops
extending and adopts the catalogs itself.

To tie an inherited requirement to its own mitigation, the child selects the requirement again with
`mitigates`. It is still one requirement. Tools check the rules that need the parent, including that the
chain is acyclic.

This changes [website#16](https://github.com/gemaraproj/website/issues/16): a Policy has one parent instead
of several, and only the requirement set is inherited.

### Logs reflect the decision

Logs record a selection and never make one.

- **The selection is recorded once per log:** the Policy and the groups it selected from each catalog. A
  log of a full catalog evaluation leaves it out. If the groups came from the run's configuration, the log
  records them the same way, marked as not coming from a Policy.
- **Each assessment keeps all of its requirement's groups,** so a consumer can apply its own Policy without
  fetching the catalog.

| Outcome | Meaning |
|:---|:---|
| Absent from the log | The recorded selection left it out, before the run or when results were filtered. |
| `Not Applicable` | The evaluator found a precondition of the requirement false. The `message` must name it. |
| `Not Run` | The requirement applies and no evaluation was attempted. The `message` should say why. |
| `Unknown` | An evaluation began and reached no verdict. |

A requirement that was in play but is missing from the log counts as `Not Run`. Filtering someone else's
results must not hide it.

`Not Applicable` turns on what the requirement presupposes, not what it asks for:

- "telnet must not be installed" asks for absence, so a host without telnet is `Passed`.
- "If sshd is installed, root login must be disabled" presupposes sshd, so a host without it is
  `Not Applicable`.
- If the evaluator cannot tell whether the precondition holds, the result is `Unknown`.
- If only the check's own input is missing, the requirement still applies: `Needs Review` when another
  method or a person can answer it, otherwise `Unknown`.

## Design Details

This section will be completed before the proposal moves to `implementable`.

### Schema changes

Catalogs:

- Keep `metadata.applicability-groups` and the per-entry `applicability` field where they are. Document
  that the groups have meaning only in control and guidance catalogs.
- Remove `applicability` from `#Vector` and `#MappingTarget`, along with the VectorCatalog validation.
- In `#MultiEntryMapping`, name each entry with `entry-id`.

Policy:

- Replace `imports.catalogs` and `imports.guidance` with `requirements`, and `imports.policies` with
  `extends?: #ArtifactMapping`. A Policy no longer has `imports`.
- Rename the constraint's `target-id` to `entry-id`.
- In `#AssessmentPlan`, replace `requirement-id` with `reference-id` and `entry-id`.
- Replace the dimensions under `#Scope`'s `in` and `out` with entries that select resources. Enhancements#3
  specifies their shapes.

```cue
#Requirements: {
	guidance?: [#GuidanceSelection, ...#GuidanceSelection]
	controls?: [#ControlSelection, ...#ControlSelection]
}

#GuidanceSelection: {
	"reference-id":  string
	applicability?:  [string, ...string]
	entries?:        [#GuidanceEntry, ...#GuidanceEntry]
	exclusions?:     [#GuidanceExclusion, ...#GuidanceExclusion]
	constraints?:    [#Constraint, ...#Constraint]
	binding!:        #Binding
}

#GuidanceEntry: {"entry-id": string}

// open question 18
#GuidanceExclusion: {
	"entry-id": string
	text:       string
}

#Binding: {
	mode:    #BindingMode
	source?: #EntryMapping // open question 20
	text:    string
}

#BindingMode: "Legal" | "Contractual" | "Organizational" | "Voluntary"

#ControlSelection: {
	"reference-id":  string
	applicability?:  [string, ...string]
	entries?:        [#ControlEntry, ...#ControlEntry]
	exclusions?:     [#ControlExclusion, ...#ControlExclusion]
	constraints?:    [#Constraint, ...#Constraint]
	justification?:  #ControlJustification
}

#ControlEntry: {
	"entry-id":     string
	justification?: #ControlJustification
}

#ControlExclusion: {
	"entry-id":     string
	justification!: #ControlJustification
}
```

Logs:

- Add an optional field to EvaluationLog that records the selection and whether it came from a Policy.
- Define every `#Result` value in its doc comment
  ([gemara#779](https://github.com/gemaraproj/gemara/issues/779)).
- Add no applicability field to EnforcementLog or AuditLog.

Comments: rewrite those on scope, applicability and pointers to match the definitions above
([gemara#707](https://github.com/gemaraproj/gemara/issues/707)).

### Schema Compatibility

- **Stable:** `#MultiEntryMapping` is the only stable shape that changes. For the rest of v1, each item in
  `entries` uses exactly one of `entry-id` or the deprecated `reference-id`, which v2 removes.
- **Experimental:** the Policy, VectorCatalog and MappingDocument changes can ship in a minor release. The
  Policy changes should land before Policy is promoted to stable
  ([gemara#529](https://github.com/gemaraproj/gemara/issues/529)).
- **Additive:** the new EvaluationLog field is optional.

Most of the Policy migration is a move: `imports.catalogs` to `requirements.controls`, `imports.guidance` to
`requirements.guidance` with a `binding`, and a single imported Policy to `extends`. Two cases need the
author: a Policy that imports several Policies (open question 17), and one that imports a whole catalog
(open question 9).

This ships in phase 1 of enhancements#3's landing plan, in one release with the risk register.

### Tooling

- **go-gemara:** add one shared function that applies a Policy's selection, before a run or to results.
  Leave filtered requirements out of the log instead of recording them `Not Applicable`, and stop mapping
  `Not Applicable` to `not-satisfied` in the OSCAL conversion.
- **Privateer, complyctl and complypack:** resolve requirements through the Policy when given one, and
  record the selection ([complyctl#1014](https://github.com/complytime/complyctl/issues/1014)).
- **Published catalogs:** rename `reference-id` to `entry-id` in `imports` entries. Catalogs that use
  applicability as a tag keep validating until labels exist.
- **Website:** replace the guidance how-to example, which teaches tags as applicability, and write the
  concepts page ([website#89](https://github.com/gemaraproj/website/issues/89)).

### Open Questions

1. **Assessment plans.** Proposal 0005's plan selector includes `applicability`. This proposal expects plans
   to address requirements by id only. Does 0005 agree?
2. **Guidelines with no groups.** Here they are selectable only by id. gemara#644's doc comment says they
   "remain in play". Which one holds?
3. **Who ran a derived log.** A consumer that filters a supplier's results authors the new log but ran
   nothing, and [gemara#506](https://github.com/gemaraproj/gemara/pull/506) credits an assessment without an
   `executor` to the log's author. Should a derived log set every `executor`, or point to its source log?
4. **Who states a precondition.** If only the evaluator decides, a tool can turn a failure into
   `Not Applicable`. Should the catalog author state it in the requirement text, or in its own field?
5. **Applicability on guidelines.** On a control it picks how the objective is met; on a guideline it
   includes or drops the whole entry. Should guideline statements carry it instead, or should the
   documentation explain the difference?
6. **Classes that change assurance.** Some product classes change how compliance is shown rather than which
   level applies. Until gemara#636 makes a class recordable, is naming it in a justification enough?
7. **What logs record.** A log names the Policy and groups, not the included or excluded entries, so a reader
   must resolve the Policy and its parents. Is that enough, or should the log carry the resolved selection?
8. **More than one scale.** Should a catalog declare its scales and their order, so a check can enforce one
   level per scale, including across several items for the same catalog?
9. **Migrating a whole-catalog import.** A tool can't choose entries for the author. Should the proposal
   accept that, or allow an explicit whole-catalog form?
10. **One requirement, several reasons.** A justification holds one `implements` and one `mitigates`, so a
    second reason means selecting the requirement again. Should an element carry a list of justifications,
    or should a Policy be able to annotate requirements it has already selected?
11. **Inherited guidance.** May a child's control `implement` a guideline its parent adopted, or must the
    child select the guidance again?
12. **Tailoring up across a replacing pair.** Adding a `tlp-red` requirement by id to a `tlp-amber` Policy
    binds both halves of the pair. Should it drop the amber one, or should a tool report it?
13. **Pending decisions.** Should a Policy be able to record decisions not yet made, or hold only decisions
    made?
14. **Supporting another party's obligation.** Does a `Contractual` binding cover a supplier that selects
    controls because its customers are regulated, and is `binding.text` enough to name the role that
    triggers an obligation?
15. **Role-dependent mapping strength.** With no `applicability` on mapping targets, is one MappingDocument
    per role, or prose, enough?
16. **Exceptions to an inherited requirement.** Should a child have a recorded way to deviate from one
    inherited requirement without giving up `extends`, and would it use `Waived` or a new structure?
17. **Several parents.** A product that must follow both a business-unit Policy and a role Policy can extend
    only one. Should they combine some other way?
18. **An exclusion with a reason alone.** May an exclusion give only `text`, for example when the subject is
    absent? The prototype allows it, and gives guidance exclusions `text` only.
19. **Reasons with no field.** A control selected only because its level says so has nothing to implement or
    mitigate. Should its reason have a field?
20. **A binding's source as a whole document.** A contract often has no entries to cite. Recommended: type
    `source` as `#Citation` once [gemara#638](https://github.com/gemaraproj/gemara/issues/638) lands.
21. **Obligations that don't bind.** `binding` records why adopted guidance binds. If an organization finds
    that a regulation or framework doesn't apply, where should it record that, with the reason and evidence
    ([gemara#797](https://github.com/gemaraproj/gemara/issues/797))?

### Test Plan

To be written before `implementable`.

## Alternatives Considered

- **Keep applicability as a general tag.** One field cannot be both a selection point and a tag.
- **Move applicability groups out of `metadata`.** It would change a stable field and every published
  catalog, and correcting the comments is enough to fix the meaning.
- **Select by label.** Left to the labels proposal.
- **Derive selections from mappings.** A mapping says two entries are related, not that one requires the
  other. Tools can use mappings to suggest a selection.
- **Compute membership from the order of levels.** Higher levels can replace requirements, not only add them.
- **Default to the whole catalog.** The decision would be implicit.
- **Make selections their own artifact.** Not yet evaluated.

## Drawbacks

- Until labels exist, catalogs that use applicability as a tag have nowhere to move those values.
- `Not Applicable` is a run-time finding, not the Policy's applicability decision, and the shared word will
  confuse some readers. Renaming the result would be a v2 change.

## Implementation History

- 2026-12-10: Proposal opened
- 2026-12-21: Reframed applicability as a justified decision, and revised from a prototype built with
  enhancements#3 and enhancements#13
- 2026-12-22: Replaced `profile` with `requirements`, and aligned with enhancements#3
- 2026-12-22: Condensed, kept applicability groups in `metadata`, and left requirement
  weights to a later proposal
- 2026-12-22: Matched the scope wording to enhancements#3, where a scope entry selects resources and names the
  assets they hold
