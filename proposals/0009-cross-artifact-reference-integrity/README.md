---
title: Cross-artifact reference integrity
number: 0009
authors:
  - "@YAshhh29"
  - "@nameetsinha7-hue"
status: provisional  # provisional | implementable | implemented | deferred | rejected | withdrawn | replaced
created: 2026-12-10
last-updated: 2027-01-02
tracking-issue: https://github.com/gemaraproj/enhancements/issues/9
affected-repositories:
  - gemaraproj/gemara
  - gemaraproj/grcli
replaces: []
replaced-by: []
related-adrs: []
---

# 0009: Cross-artifact reference integrity

## Summary

Gemara artifacts point at each other. An EvaluationLog names the controls and assessment
requirements it evaluated, a Policy imports catalogs, and a MappingDocument maps entries between
two artifacts. CUE validates one artifact at a time, so it never sees the other end of these
references. A log can cite a requirement that doesn't exist and still validate. This proposal
defines a versioned contract in the spec for these references: which fields are references, what
each must resolve to, and what a checker reports. grcli resolves the artifacts and runs the
checks, following the split in [#4](https://github.com/gemaraproj/enhancements/issues/4).

## Motivation

### How a reference resolves

A reference takes two hops.

1. **Inside the artifact.** A field such as `control: {reference-id, entry-id}` names one of the
   artifact's own `metadata.mapping-references` by its `id`. The schema comments say so, for
   example on `#EntryMapping` and `#EvidenceMapping`, and on a MappingDocument's
   `source-reference` and `target-reference` ("must match a mapping-reference id").
2. **Out of the artifact.** That mapping reference names another artifact, by `url`, or, when
   there is no url, by the target's `metadata.id`, at the given `version`. The `entry-id` then names
   an entry inside it.

A few references point back into the same artifact instead. A guideline's `extends`, for example,
can name a guideline "in this document or elsewhere".

CUE could check the first hop, since both ends are in one file, but today it only does so for
evidence sources in audit and evaluation logs. It can't check the second hop at all, because the
target is in another file.

### What gets through

The spec's own test data shows both gaps. On main (`c8ddedc`):

```yaml
# test/test-data/good-evaluation-log-unstarted.yaml, trimmed (expect: ok)
metadata:
  id: EVAL-UNSTARTED
  type: EvaluationLog       # declares no mapping-references
evaluations:
- name: access control
  control:
    reference-id: OSPS-B    # first hop: names nothing in this file
    entry-id: OSPS-AC-01
  assessment-logs:
  - requirement:
      entry-id: OSPS-AC-01.01
  - requirement:
      entry-id: OSPS-AC-01.02   # second hop: not in OSPS-B
```

- **Second hop.** The log above cites `OSPS-AC-01.02`, `.03` and `.04`. `good-osps.yml`, the
  `OSPS-B` catalog in the same directory, has only `OSPS-AC-01.01` under that control.
- **First hop.** Five fixtures that the manifest expects to pass use a `reference-id` their own
  metadata never declares: `good-evaluation-log-unstarted.yaml`, `pvtr-baseline-scan.yaml`,
  `good-policy-stakeholders.yaml`, `nested-good-ccc.yaml` and `good-ccc.json`.
  `pvtr-baseline-scan.yaml` cites `OSPS-B` in all 39 of its evaluations but only declares
  `github-api`, so nothing in the log says which version of the baseline it was run against.

The fixtures aren't the problem. They show what the schema accepts, which means a real producer can
make the same mistakes and nothing will notice.

Published logs do. On 2026-12-11, hub.grc.store listed 23 EvaluationLogs, all written by
Privateer plugins for 15 projects. Each one cites the OSPS Baseline 106 times as
`reference-id: osps-baseline` (or `osps-baseline-2026-08`) and declares no `mapping-references`
at all, so nothing in the log says which catalog, or which version of it, was evaluated.
grcli's validation accepts every one of them. The first hop is out of scope here (see
Non-Goals), but the rules in this proposal can't say anything about these logs until it holds.

The second hop looks different. On 2026-12-12 a
[small script](https://github.com/YAshhh29/gemara-refcheck) checked it across the 73 artifacts it
could fetch from grc.store. All 1,455 entry citations it could follow name an entry that exists.
Another 301 couldn't be checked. They are all guideline mappings from FINOS CCC control catalogs
into published standards such as NIST SP 800-53, NIST CSF and the CSA CCM, 150 through a `url` that
isn't on grc.store and 151 with no `url` at all. So wrong ids aren't the problem in published
artifacts today. The problem is what can't be checked, because nothing tells the reader which
references those are.

Declaring the catalog doesn't settle it either. Privateer now writes it into its logs
([privateer-sdk#489](https://github.com/privateerproj/privateer-sdk/pull/489)), and by 2026-12-23
11 of the 24 logs on hub.grc.store had it. All 11 name version `v2026.08.28` with no `url`, but the
only version of the OSPS Baseline on grc.store is `v2026.08.26`. Two of them also use
`osps-baseline-2026-08` as the id, and no artifact there has that id. So the first hop now holds for
these logs, and the second still can't be checked.

This isn't limited to evaluation logs. Across the schema, 36 fields hold a reference, typed as
`#EntryMapping`, `#ArtifactMapping`, `#MultiEntryMapping`, `#TypedMapping`, `#EvidenceMapping`,
`#CatalogImport` or `#GuidanceImport`. They appear in catalogs, policies, mapping documents and
every kind of log. grcli can already pull the artifacts that mapping references point at, when
their `url` names a grc.store hub. Nothing checks that an `entry-id` exists in what was pulled.

### Who this affects

- **Producers**, such as scanners writing evaluation logs, can't check that the controls and
  requirements they cite exist in the catalog they meant.
- **Consumers**, such as dashboards and auditors, have to trust that they do. A typo in an
  `entry-id` quietly drops a result from anything that joins logs to catalogs.
- **Tool authors** each write their own walker.
  [gemara#550](https://github.com/gemaraproj/gemara/pull/550) showed one is doable, but separate
  walkers can reach different verdicts on the same artifact.
  [#4](https://github.com/gemaraproj/enhancements/issues/4) describes the same problem for
  validation in grcli and gemara-mcp.

### Where this fits

[gemara#584](https://github.com/gemaraproj/gemara/issues/584) tracks reference integrity as a whole,
in five workstreams. This proposal covers the cross-artifact part: the contract (workstream 1),
cross-artifact checking (workstream 4) and the shared test cases (workstream 5). In-artifact checks,
including the first hop, stay in workstream 2, and changes to the shape of references stay in
workstream 3. The rules here assume the first hop holds.

### A first set of rules

The EvaluationLog to ControlCatalog references are the first case. This table is adapted from
@nameetsinha7-hue's write-up on gemara#584:

| Reference | Field | Must resolve to | Failures, in the order they're checked |
|:--|:--|:--|:--|
| Control | `evaluations[].control` | a control in the catalog its mapping reference names, either defined there or imported by it | `ref.artifact-exists`: the place the mapping reference names has no such artifact or version<br>`ref.entry-exists`: the catalog has no entry with that id<br>`ref.entry-kind`: the entry isn't a Control |
| Assessment requirement | `evaluations[].assessment-logs[].requirement` | an `assessment-requirements[].id` under the control the evaluation cites | `ref.entry-exists`: the catalog has no entry with that id<br>`ref.entry-kind`: the entry isn't an AssessmentRequirement<br>`ref.parent-contains`: the requirement belongs to a different control |

These refinements came out of the follow-up discussion and review:

- A requirement's `reference-id`, when given, must match its control's. CUE already enforces this
  (`evaluationlog.cue`, tested by `bad-evaluation-log-mismatched-reference-id.yaml`), so it isn't a
  cross-artifact rule.
- Some failures overlap, so a checker should stop at the first one for each reference: existence,
  then kind, then containment. `OSPS-AC-01.99` under `OSPS-AC-01` is reported as
  `ref.entry-exists`, and a control id cited as a requirement is reported as `ref.entry-kind`.
- A requirement doesn't repeat `ref.artifact-exists`, because it depends on its control. When the
  control's target artifact is missing or can't be checked, the control's requirements are
  reported as unchecked, not as `ref.entry-exists` failures.
- A missing artifact is a failure only when the checker got a definite answer: it reached the place
  the reference names, and the artifact or version isn't there. When the checker can't tell, the
  reference is unchecked. That covers a source it can't reach or isn't allowed to read, a `url` that
  doesn't lead to a Gemara artifact, and a reference with no `url` whose id it can't find.
- An entry a catalog imports counts as an entry of that catalog. FINOS CCC's
  [VM catalog](https://github.com/finos/common-cloud-controls/blob/main/catalogs/compute/virtual-machines/controls.yaml)
  imports `CCC.Core.CN02` and doesn't define it, so a log that cites `CCC.Core.CN02` through the VM
  catalog resolves. The checker follows the import to the Core catalog, which defines the control
  and its requirements. A control that is in Core but that the VM catalog doesn't import still fails
  `ref.entry-exists`. If the import itself is broken, the import is the failure, and the log's
  citation is unchecked. Policies need this too, since a policy that imports the VM catalog can only
  exclude `CCC.Core.CN02` through it. Citing Core directly also resolves, and is what Privateer does
  since [privateer-sdk#566](https://github.com/privateerproj/privateer-sdk/pull/566).
- An id has to name one entry in the scope it resolves in. A reference that matches two is
  unchecked, because the checker can't tell which one was meant. The schema already requires control
  ids to be unique within a catalog, and [gemara#671](https://github.com/gemaraproj/gemara/pull/671)
  proposes the same for requirement ids. Neither counts inherited entries, so a catalog that defines
  a control with the same id as one it imports validates today. Tools then have to pick one:
  Privateer keeps the catalog's own control and logs a warning. CUE can compare the ids listed under
  `imports`. Requirement ids under an imported control, and anything that comes in through
  `extends`, aren't in the file, so those need a cross-artifact rule.

### Policy references

Proposals [0008](https://github.com/gemaraproj/enhancements/pull/12) and
[0003](https://github.com/gemaraproj/enhancements/pull/15) change what a Policy references.
@jpower432 listed the fields on [#10](https://github.com/gemaraproj/enhancements/pull/10#issuecomment-8285928588).
Both proposals are still open, so these rows follow them and may move:

| Field | Must resolve to |
|:--|:--|
| `selection.controls[]`: `additions`, `exclusions`, `constraints` | a control, never a single assessment requirement |
| `selection.guidance[]`: `entries`, `exclusions`, `constraints` | a guideline |
| `applicability` on a selection or an addition | an applicability group in the selected catalog |
| `extends` | a Policy |
| `assessment-plans[]`, and `applies-to` on a retention obligation | an assessment requirement |
| `assessment-plans[].limits` | an acceptance limit in the risk register |
| `risks[].treatment` | a mitigation or an acceptance in the risk register |
| `risks[].controls` | a control |
| `scope.in[].holds` | an asset in an `AssetCatalog` |

Failures are checked in the same order as for logs: the artifact, then the entry, then its kind. An
addition, exclusion or constraint that names an assessment requirement fails `ref.entry-kind`, since
0008 only lets them name whole controls. `extends` names a whole Policy, not an entry, so the only
failure it can have is `ref.artifact-exists`, when that Policy isn't there.

These rules check that an entry exists and is the right kind, and nothing more. 0008 also says a
Policy's `risks` and assessment plans name only what the Policy selects or inherits. That stays a
Policy rule, because it depends on resolving the selection, not on whether the entry exists.

The other reference fields get rows of their own in the design.

### Warnings

Some references resolve but may not be what the author meant. A checker reports these as warnings:
the reference passes, and the checker says why it is worth a look.

The first is `ref.entry-retired`: a reference that names an entry whose `state` is `Retired`. 0008
skips retired entries when a Policy selects by level, so a Policy names one only directly, for
example in an addition (0008's open question 24). The entry still exists and is the right kind, so
it isn't a failure.

### Goals

- Name every field that is a cross-artifact reference, the kind of entry it must resolve to, and
  the scope it resolves in: the referenced artifact or a parent entry within it. Say which
  self-references are supported.
- Say how inherited entries resolve: which entries a catalog gets through `imports` and `extends`,
  and what a checker reports when the inherited entry can't be found.
- Say which ids must be unique, and in what scope, counting inherited entries, so that a reference
  names exactly one entry.
- Define the failures and warnings a checker reports, with stable rule ids such as
  `ref.entry-exists` and an order between rules that overlap.
- Say what a checker reports when it can't check a reference: a target it can't reach or identify,
  an id that matches more than one entry, an unsupported version, a target that isn't a Gemara
  artifact, or a `reference-id` that names no declared mapping reference (the first hop, see
  Non-Goals). These are reported as unchecked, never as passed. A target that is known not to exist
  is a failure.
- Say how a reference picks the version of its target (`mapping-references[].version`), and,
  separately, how a checker picks which rules apply (the citing artifact's `gemara-version`).
- Ship passing and failing cases for every rule in gemaraproj/gemara, building on
  [gemara#547](https://github.com/gemaraproj/gemara/issues/547), so any tool can test against them.
- Let grcli resolve references and run the rules without defining any of them.

### Non-Goals

- In-artifact checks, including the first hop. Requiring every `reference-id` to name a declared
  mapping reference belongs to gemara#584 workstream 2. It would turn the five fixtures above, and
  every published log that doesn't declare its catalog, from passing to failing, so it needs its own
  sequencing.
- Changing the shape of existing references, such as `AssessmentPlan.requirement-id`
  ([#5](https://github.com/gemaraproj/enhancements/issues/5)) or bare-string ids like a Policy's
  `exclusions`. Those get rows in the contract as they are.
- Fetching, caching and locking artifacts. That is grcli's resolve, lock and sync work in
  [#4](https://github.com/gemaraproj/enhancements/issues/4).
- Checking inside targets that aren't Gemara artifacts. `good-osps.yml` has 498 guideline mapping
  entries into CRA, SSDF, CSF, SLSA and others, and `#MappingReference` can't say whether a target
  is a Gemara artifact. Their entries stay unchecked, and a checker says so.
- Checking that values copied from a target still agree with it. All 54 assessment logs in
  `pvtr-baseline-scan.yaml` copy an applicability group's title (`Maturity Level 1`) where
  `good-osps.yml` uses its id (`Maturity1`). What applicability means is being settled in
  [#8](https://github.com/gemaraproj/enhancements/issues/8), and the check needs references
  resolved first.

## Proposal

<!-- Outline only. The full proposal and design come before `implementable`. -->

The design needs to answer:

- **Which fields count as references.** The reference types alone can't tell: inside a
  `#MultiEntryMapping`, `entries[].reference-id` holds an entry id, not a mapping reference id
  (gemara#584 workstream 3).
- **Versions.** Whether the rules hold across schema versions, for example a 1.4 catalog
  referenced from a 1.6 log, and what that needs from the `gemara-version` values in the fixtures
  ([gemara#698](https://github.com/gemaraproj/gemara/issues/698)).
- **Where the contract lives,** and how it is tied to schema releases.
- **What the checks need from grcli.** They work on a resolved set of artifacts, not on one file at
  a time. [#4](https://github.com/gemaraproj/enhancements/issues/4) decides when grcli runs them and
  what it does with the result. The design should say what the checks read from the resolved set,
  and what they return for a failure and for an unchecked reference.
- **Inheritance.** How far a checker follows imports of imports, and whether `extends` brings in
  every entry of the catalog it names. The schema only says that a catalog "builds upon" it.
- **Which references get `ref.entry-retired`.** 0008 raises it for Policies. For logs, 0008 says
  a retired requirement isn't reported as `Not Run`, but all 23 EvaluationLogs fetched from
  hub.grc.store on 2026-12-29 report the retired `OSPS-BR-01.02` that way. The same warning on logs
  would fire on every one of them until their producers catch up.

## Design Details

<!-- To be written before `implementable`. -->

### Schema Compatibility

<!-- To be written before `implementable`. -->

### Test Plan

<!-- To be written before `implementable`. -->

## Alternatives Considered

<!-- To be written before `implementable`. -->

## Drawbacks

<!-- To be written before `implementable`. -->

## Implementation History

- 2026-12-09: Tracking issue opened ([#9](https://github.com/gemaraproj/enhancements/issues/9))
- 2026-12-10: Proposal opened as `provisional`
- 2027-01-02: Added the Policy references from 0008 and 0003, and warnings, starting with
  `ref.entry-retired`
