---
title: Define applicability and consistent cross-artifact selection
number: 0008
authors:
  - "@jpower432"
status: provisional  # provisional | implementable | implemented | deferred | rejected | withdrawn | replaced
created: 2026-12-10
last-updated: 2027-01-01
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

- **Scope** says which resources are governed, the applicability groups they carry and, when the Policy cites an
  asset catalog, which assets they hold. It supplies facts and never selects.
- **Requirements** is the one place that selects. `guidance` adopts obligations. `controls` starts from a
  baseline chosen by applicability, then raises or excludes whole controls. Only an exclusion needs a justification.
- **`extends`** builds on one parent Policy's requirements, which a child may add to but not reduce.

It also sets one rule for cross-artifact pointers, removes applicability from vectors and mapping
targets, and defines how logs record the selection. Applicability groups stay in
`metadata.applicability-groups`.

It lands with [enhancements#3](https://github.com/gemaraproj/enhancements/issues/3) (asset catalog, risk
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
| Retention obligation | `applies-to` lists requirement ids alone, with the same problem. |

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

A Policy can adopt a catalog and exclude entries, but it cannot record the reason for either.
[gemara#641](https://github.com/gemaraproj/gemara/issues/641) asks for this on exclusions. A Policy also has
no way to go above its level for one control, which is what a risk assessment or an obligation often calls
for. It has to select the stricter level and exclude the rest.

### Goals

- Make a Policy's `selection` the one place that selects: a baseline by applicability, then
  additions and exclusions. Every selection can be traced to a reason.
- Limit applicability to entries that can become requirements.
- Define scope, applicability, applicability groups and catalog groups so they don't overlap.
- Set one rule for every cross-artifact pointer.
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
- **Baseline:** the requirements that a Policy's selected levels bring in. Additions make it stricter, and
  exclusions make it looser.
- **Selection:** the controls and guidelines a Policy chooses, in its `selection`. An `EvaluationLog`'s `selection`
  records which of it a run applied.
- **Requirement set:** what the selection resolves to: the guidelines and assessment requirements that become the
  Policy's rules.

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

A level is the catalog author's starting point for a kind of resource. The organization tailors it to its own
risks and obligations.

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

A Policy's baseline selects one level per scale, and each must be one a scope entry carries. A parent Policy with an
empty scope is the exception (see [Extending a Policy](#extending-a-policy)).
That level then binds every resource the Policy governs: an entry's `applicability` says why the level is
selected, not where it applies. The author selects the level its most sensitive resource needs, the way FIPS 199
categorizes a system by its high-water mark. If that is too strict for some resources, they go in their own Policy,
and the two can share a parent.

The Policy author puts the level on the scope entry. When the entry names assets, a reviewer checks the level
against their classification in the asset catalog; how to link the two is enhancements#3, open question 9. A
Policy with no asset catalog still carries levels this way.

### Addressing

Every pointer to another artifact's entries follows one rule:

- `reference-id` names an entry in the artifact's own `metadata.mapping-references` or, for an entry in the same
  file, the artifact's own `metadata.id`. It names nothing else. A risk register uses its own id this way, because
  its risks can point at risk categories it declares or at ones its parent does.
- `entry-id` names one entry in the referenced artifact; `entries` names several. Items in inline mappings
  (`#MultiEntryMapping`) keep `reference-id` for the entry id in v1. Renaming that field would break readers
  of the stable schemas, so it waits for v2.
- Qualifiers such as applicability, exclusions and constraints sit beside the pointer.

A `reference-id` is local to its file. Tools joining pointers across files match on the referenced
artifact's `metadata.id` and `version`.

### Selection

```yaml
selection:
  guidance:
    - reference-id: ACCOUNT-GUIDANCE
      entries:
        - entry-id: ACCT-01
      binding:
        mode: Contractual
        text: The customer contract requires account management.
  controls:
    - reference-id: OSPS-B
      applicability: [maturity-2] # the baseline
      additions: # stricter than the baseline
        - entry-id: OSPS-AC-04
          applicability: [maturity-3]
      exclusions: # looser than the baseline
        - entry-id: OSPS-BR-02
          justification: The project publishes no releases of this component.
```

For controls, applicability sets the baseline, and additions and exclusions tailor it:

1. **Applicability** selects every requirement at the level.
2. **Additions** name a control and the level to meet it at, because a risk or an obligation calls for more than the
   baseline. They add that control's requirements at that level. A tool reports an addition whose control has none.
3. **Exclusions** name a control, and remove all its requirements. They are applied last.

A Policy names objectives and levels, and applicability picks the requirements. A control's objective is what an
organization commits to, and its requirements are how meeting it is confirmed. So a Policy never adds or excludes a
single requirement: that would override what the catalog says a level takes, and the control would look complete when
it isn't. A requirement that doesn't fit is `Not Applicable` when evaluated, and one that can't be met fails, for the
risk owner to accept or the team to fix.

An exclusion always has a `justification`, because nothing else records why a control was left out. A selected control
has none, whether it comes from the baseline or an addition: the reason is the risk it addresses or the obligation it
meets, and both are links recorded elsewhere ([Reasons and relationships](#reasons-and-relationships)). An addition's
level doesn't have to be one a scope entry carries, because it goes above the baseline on purpose.
Each item sets `applicability`, `additions`, or both; nothing selects a whole catalog by default. An item with only
additions is how a child Policy adds to its parent's baseline.

Guidance works differently, because a guideline doesn't have to carry a level. An item names guidelines in `entries`,
selects them by `applicability`, or does both, which keeps the named ones at that level. Exclusions work the same way.

Several items may name the same catalog. Their results unite, then every item's exclusions are removed.

Selecting by level skips anything whose `state` is `Retired`: a requirement, or a whole control or guideline. Its author
withdrew it, so a Policy doesn't have to exclude it, and a log doesn't report it as `Not Run`. `Draft` and `Deprecated`
entries are still selected. A Policy pins its catalog version, so an entry drops out only when the Policy moves to the
version that retired it.

Nothing else selects. Assessment plans and the Policy's `risks` name only what the Policy selects or inherits: a plan
names a requirement, because it says how one is checked, and `risks` names a control. A tool's filter is a view, not a
decision. Catalog groups are not a selection axis either,
because an author can reorganize them without meaning to change what a Policy requires.

### Constraints

A Policy can already constrain an imported control or guideline, and this proposal keeps that. A selection
says which entries bind; a constraint says how a selected entry must be met here. It names a control or a guideline,
never a single requirement, and on a control it covers every requirement in play. Wherever the Policy names that
control, in its `risks` or through an assessment plan, the constraint comes with it:

```yaml
constraints:
  - id: mfa-phishing-resistant
    entry-id: ACME-IAM-01 # require MFA for administrative access
    text: Only phishing-resistant authenticators may be used.
```

A constraint can make a stronger claim true than the catalog's own text supports. As written, the control
only supports a guideline that asks for phishing-resistant authentication. As constrained, it implements the
guideline for what this Policy governs, and the constraint's `text` can say so. A mapping between the two entries
doesn't change, because it describes them as written.

### Reasons and relationships

A justification gives the reason for an exclusion, in words, and can't be blank. It doesn't link to anything. A tool
warns when a control or guideline is excluded twice, because the two reasons may differ. Why a control was selected
is a relationship, to a risk or a guideline, and relationships are recorded as mappings:

| What | Recorded as |
|:---|:---|
| Why the baseline is at this level | The scope entry's `applicability` |
| Why a control was excluded | The `justification` on the exclusion |
| Why adopted guidance binds: law, contract, the organization's own mandate, or by choice | The guidance selection's `binding` |
| Which guideline a control supports | The control's `guidelines`, or a `MappingDocument` |
| Which controls treat a risk | An inline mapping in the Policy's `risks` (enhancements#3) |

`selection` never names a risk register, so a Policy without one is still complete. In that case the reason for
an addition is the guideline it supports. A tool reports an addition with neither a risk nor an adopted guideline behind
it, because nothing says why it was added. It skips a Policy whose scope names no assets, such as one for shared
infrastructure. That Policy can't list `risks`, so a Policy that extends it and governs the data says which risks the
control treats.

Exceptions (`Waived`) are out of scope (open question 16).

An organization that maintains its own harmonized controls records obligations the same way: it selects
the guidance with a `binding`, and its control catalog maps the controls to that guidance.

### Extending a Policy

```yaml
extends:
  reference-id: org-baseline-policy
```

A Policy may extend one other Policy, and chains are allowed. The child inherits the parent's `selection` wholesale:
the controls and guidance it resolves to, each guidance's `binding`, and every constraint. It doesn't inherit the
parent's `scope`, `risks` or assessment plans. It may add requirements and constraints but not exclude or loosen an
inherited one, so the parent is a floor. A child that cannot keep an inherited requirement stops extending and adopts
the catalogs itself.

A parent often doesn't know which resources its children govern. It then leaves its scope empty:

```yaml
scope: {} # governs nothing itself
selection:
  controls:
    - reference-id: store-controls
      applicability: [tlp-red] # the floor for every Policy that extends this one
```

Its level is the organization's decision, because it has no resources to call for one. Each child brings its own scope,
and is what gets evaluated and audited. A tool warns when a Policy with an empty scope has assessment plans, because
they have nothing to assess and the author may have forgotten the scope.

A Policy that adopts only guidance is useful as a parent. An organization adopts a law or framework once, with
its `binding`, and each child selects the controls that implement it. Those controls are what gets audited
(enhancements#13).

A child can select a stricter level than its parent. The rule of one level per scale covers what a Policy selects
itself, not what it inherits. When the stricter requirement is a replacement, such as rotating keys within 90 days
instead of 180, both bind: meeting the stricter one also meets the other. A child can't replace an inherited
requirement, because a tool can't tell whether the replacement is stricter, and a looser one would lower the floor.
A tool can report such pairs.

To count an inherited control toward a risk it addresses, the child lists the control in its own `risks`. It doesn't
select it again. Tools check the rules that need the parent, including that the chain is acyclic.

An inherited constraint still applies to its control or guideline. When the child constrains the same one, both must be
met. A child doesn't reuse a parent's constraint id, because an audit log names a constraint by its id alone; a tool
checks that.

To tighten an inherited control, the child lists a constraint on it and nothing else:

```yaml
selection:
  controls:
    - reference-id: org-controls
      constraints:
        - id: fraud-training-quarterly
          entry-id: ORG-FRAUD-TRAINING
          text: Finance staff repeat this training every quarter.
```

Adding the control again would keep it in the child after the parent drops it. A tool reports a constraint on an entry
that the child neither selects nor inherits. Inherited guidance works the same way, and keeps the parent's
`binding`. Guidance that a Policy selects itself always needs one.

This changes [website#16](https://github.com/gemaraproj/website/issues/16): a Policy has one parent instead
of several, and only its `selection` is inherited.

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

Policy:

- Replace `imports.catalogs` and `imports.guidance` with `selection`, and `imports.policies` with
  `extends?: #ArtifactMapping`. A Policy no longer has `imports`.
- Rename the constraint's `target-id` to `entry-id`.
- In `#AssessmentPlan`, replace `requirement-id` with `reference-id` and `entry-id`.
- In `#RetentionObligation`, make each `applies-to` item an `#EntryMapping`, so it says which catalog the requirement
  comes from.
- Replace the dimensions under `#Scope`'s `in` and `out` with entries that select resources. Enhancements#3
  specifies their shapes.

```cue
#Selection: {
	guidance?: [#GuidanceSelection, ...#GuidanceSelection]
	controls?: [#ControlSelection, ...#ControlSelection]
}

#GuidanceSelection: {
	"reference-id":  string
	applicability?:  [string, ...string]
	entries?:        [#GuidanceEntry, ...#GuidanceEntry]
	exclusions?:     [#GuidanceExclusion, ...#GuidanceExclusion]
	constraints?:    [#Constraint, ...#Constraint]
	binding?:        #Binding // required when the item selects something
}

#GuidanceEntry: {"entry-id": string}

#GuidanceExclusion: {
	"entry-id":    string
	justification: string & =~"\\S"
}

#Binding: {
	mode:    #BindingMode
	source?: #EntryMapping // open question 20
	text:    string
}

#BindingMode: "Legal" | "Contractual" | "Organizational" | "Voluntary"

#ControlSelection: {
	"reference-id": string

	// applicability selects the baseline
	applicability?: [string, ...string]

	// additions raises controls above the baseline
	additions?: [#ControlAddition, ...#ControlAddition]

	exclusions?:  [#ControlExclusion, ...#ControlExclusion]
	constraints?: [#Constraint, ...#Constraint]
}

#ControlAddition: {
	// entry-id names a control
	"entry-id": string

	// applicability is the level to meet the control at
	applicability: [string, ...string]
}

#ControlExclusion: {
	// entry-id names a control
	"entry-id":    string
	justification: string & =~"\\S"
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

- **Stable:** no stable shape changes. `#MultiEntryMapping` keeps `reference-id` on its entries until v2.
- **Experimental:** the Policy, VectorCatalog and MappingDocument changes can ship in a minor release. The
  Policy changes should land before Policy is promoted to stable
  ([gemara#529](https://github.com/gemaraproj/gemara/issues/529)).
- **Additive:** the new EvaluationLog field is optional.

Migrating a Policy moves `imports.catalogs` to `selection.controls`, `imports.guidance` to
`selection.guidance`, and a single imported Policy to `extends`. Most Policies also need decisions from the author:

- which guidelines to adopt, or at what level, because a guidance import takes the whole document today, and the
  `binding` for each;
- a level for each catalog imported whole (open question 9), and a scope entry that carries each selected level;
- a `justification` for each exclusion;
- what to do with an exclusion that names one requirement: exclude its whole control, or drop the exclusion and let
  the evaluator report `Not Applicable` or the risk owner accept the failure;
- which parent to keep, when a Policy imports several (open question 17).

Two other artifacts lose `applicability`. In a VectorCatalog, remove it from each vector. In a MappingDocument, move the
condition into the target's `rationale`, or split the document (open question 15).

This ships in phase 1 of enhancements#3's landing plan, in one release with the risk register.

### Tooling

- **go-gemara:** add one shared function that applies a Policy's selection, before a run or to results.
  Leave filtered requirements out of the log instead of recording them `Not Applicable`, and stop mapping
  `Not Applicable` to `not-satisfied` in the OSCAL conversion.
- **Privateer, complyctl and complypack:** resolve requirements through the Policy when given one, and
  record the selection ([complyctl#1014](https://github.com/complytime/complyctl/issues/1014)).
- **Published catalogs:** no change to control and guidance catalogs. Those that use applicability as a tag keep
  validating until labels exist.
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
   level applies. Until gemara#636 makes a class recordable, is naming it in `binding.text` enough?
7. **What logs record.** A log names the Policy and groups, not the included or excluded entries, so a reader
   must resolve the Policy and its parents. Is that enough, or should the log carry the resolved selection?
8. **More than one scale.** Should a catalog declare its scales and their order, so a check can enforce one
   level per scale, including across several items for the same catalog?
9. **Migrating a whole-catalog import.** A tool can't choose entries for the author. Should the proposal
   accept that, or allow an explicit whole-catalog form?
10. **One requirement, several reasons.** Decided: the links from risks and guidelines to controls are mappings, so
    one control can treat several risks without being selected twice.
11. **Inherited guidance.** Decided: no longer arises, because a control selection doesn't name guidance.
12. **Adding across a replacing pair.** Decided: both bind, whether the stricter requirement is an addition or comes
    from a child's own level. Meeting the stricter one also meets the other.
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
18. **An exclusion with a reason alone.** Decided: yes. A reason in words is all an exclusion gives.
19. **Reasons with no field.** Decided: a selected control, in the baseline or added, carries no reason. The Policy's
    `risks` and the guideline mappings hold it.
20. **A binding's source as a whole document.** A contract often has no entries to cite. Recommended: type
    `source` as `#Citation` once [gemara#638](https://github.com/gemaraproj/gemara/issues/638) lands.
21. **Obligations that don't bind.** `binding` records why adopted guidance binds. If an organization finds
    that a regulation or framework doesn't apply, where should it record that, with the reason and evidence
    ([gemara#797](https://github.com/gemaraproj/gemara/issues/797))?
22. **Claims that depend on a constraint.** When a constraint makes a stronger claim true, only its `text` says so,
    and a tool can't read that. Should the claim have a field, tied to the constraint it relies on?
23. **What a constraint may do.** Should a constraint only narrow an entry, leaving any loosening to
    exclusions and exceptions? A child already inherits its parent's constraints and can't loosen them.
24. **Naming a retired entry.** Selecting by level skips one, but a Policy can still name one, as in an addition.
    Recommended: a tool reports it, as one of the reference checks in
    [proposal 0009](https://github.com/gemaraproj/enhancements/pull/10). Should that be a failure or a warning?

### Test Plan

To be completed before `implementable`. Negative fixtures for selection, one per rule:

- a selection that selects nothing: a control item with neither `applicability` nor `additions`, or a guidance item with
  neither `applicability` nor `entries`. Constraints alone are enough only in a Policy that extends another;
- guidance selected with no `binding`;
- an exclusion with a blank `justification`;
- a control that is both added and excluded, even by different items;
- a constraint on a control the Policy excludes;
- a control added twice, because one addition lists every level to meet it at;
- two constraints with the same id, because an audit log names a constraint by id alone (enhancements#13).

## Alternatives Considered

- **Keep applicability as a general tag.** One field cannot be both a selection point and a tag.
- **Move applicability groups out of `metadata`.** It would change a stable field and every published
  catalog, and correcting the comments is enough to fix the meaning.
- **Select by label.** Left to the labels proposal.
- **Derive selections from mappings.** A mapping says two entries are related, not that one requires the
  other. Tools can use mappings to suggest a selection.
- **Compute membership from the order of levels.** Higher levels can replace requirements, not only add them.
- **Default to the whole catalog.** The decision would be implicit.
- **Rename `entries[].reference-id` in v1.** Four stable schemas would stop guaranteeing a field their readers rely
  on. [gemara#801](https://github.com/gemaraproj/gemara/issues/801) keeps the name in v1 for the same reason.
- **Select controls by id, with the reason on the selection.** Giving a reason for a control already in the baseline
  would select it again, along with its requirements at every other level.
- **Add, exclude or constrain a single requirement.** `main` allows it for exclusions. The Policy would claim an
  objective while skipping part of what confirms it, and an id shared by a control and a requirement would be ambiguous.
- **Add a whole control with no level.** It would bring in requirements from every level.
- **A justification on each addition.** Baseline controls treat risks too and had nowhere to say so, and the text
  repeated what the Policy's `risks` already record.
- **Links on the justification** (`implements`, `mitigates`, `accepts`). They are relationships, which mappings already
  record, and they would tie `selection` to a risk register.
- **Make selections their own artifact.** Not yet evaluated.
- **Name the field `requirements`.** It never names a requirement: it names controls and guidelines, and applicability
  picks the requirements.

## Drawbacks

- A Policy can't meet one control at a lower level than its baseline. It excludes the control, or the risk owner
  accepts the failure.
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
- 2026-12-28: Allowed an artifact's own id as a `reference-id`, and made assets optional on a scope entry
- 2026-12-28: Controls are selected by a baseline, `additions` and `exclusions`. A justification is a reason in words,
  and its links moved to mappings. The `entry-id` rename on inline mappings moved to v2
- 2026-12-28: Explained why a Policy's level binds everything it governs, and let a stricter child Policy keep both
  versions of a requirement
- 2026-12-28: Listed what a Policy, VectorCatalog and MappingDocument need when migrating, and made retention
  `applies-to` say which catalog it means
- 2026-12-28: Assets come from an asset catalog, following enhancements#3
- 2026-12-28: Additions name a control and a level, and exclusions and constraints name whole controls or guidelines,
  never a single requirement
- 2026-12-28: Dropped the justification on additions. The Policy's `risks` and the guideline mappings say why a
  control is there, following enhancements#3
- 2026-12-28: A Policy's `risks` and assessment plans name only what it selects or inherits, with its constraints
- 2026-12-29: A tool no longer reports an unexplained addition in a Policy whose scope names no assets
- 2026-12-29: Started the test plan with the rules for selections and constraints
- 2026-12-29: Selecting by level skips `Retired` entries
- 2026-12-29: Renamed the Policy's `requirements` to `selection`, the name an EvaluationLog already uses for what a run
  applied
- 2027-01-01: A child Policy inherits its parent's `selection` wholesale, constraints included, and can constrain what
  it inherits without selecting it again
- 2027-01-01: A parent Policy with an empty scope can select a level, and a child doesn't inherit its parent's `scope`
- 2027-01-01: A `justification` can't be blank, and a tool warns about an entry excluded twice
