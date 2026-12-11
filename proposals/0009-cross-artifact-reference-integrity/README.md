---
title: Cross-artifact reference integrity
number: 0009
authors:
  - "@YAshhh29"
  - "@nameetsinha7-hue"
status: provisional  # provisional | implementable | implemented | deferred | rejected | withdrawn | replaced
created: 2026-12-10
last-updated: 2026-12-12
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
checks, as part of an `audit` command over a resolved bundle, following the split in
[#4](https://github.com/gemaraproj/enhancements/issues/4).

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
`grcli validate` accepts every one of them. The first hop is out of scope here (see
Non-Goals), but the rules in this proposal can't say anything about these logs until it holds.

This isn't limited to evaluation logs. Across the schema, 36 fields hold a reference, typed as
`#EntryMapping`, `#ArtifactMapping`, `#MultiEntryMapping`, `#TypedMapping`, `#EvidenceMapping`,
`#CatalogImport` or `#GuidanceImport`. They appear in catalogs, policies, mapping documents and
every kind of log. `grcli unpack --with-imports` and `--with-references` can already pull the
artifacts that mapping references point at, when their `url` names a grc.store hub. Nothing checks
that an `entry-id` exists in what was pulled.

### Who this affects

- **Producers**, such as scanners writing evaluation logs, can't check that the controls and
  requirements they cite exist in the catalog they meant.
- **Consumers**, such as dashboards and auditors, have to trust that they do. A typo in an
  `entry-id` quietly drops a result from anything that joins logs to catalogs.
- **Tool authors** each write their own walker.
  [gemara#550](https://github.com/gemaraproj/gemara/pull/550) showed one is doable, but separate
  walkers can reach different verdicts on the same artifact.
  [#4](https://github.com/gemaraproj/enhancements/issues/4) describes the same problem for
  `validate` in grcli and gemara-mcp.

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
| Control | `evaluations[].control` | a `controls[].id` in the catalog its mapping reference names | `ref.artifact-exists`: the mapping reference resolves to no artifact<br>`ref.entry-exists`: the catalog has no entry with that id<br>`ref.entry-kind`: the entry isn't a Control |
| Assessment requirement | `evaluations[].assessment-logs[].requirement` | an `assessment-requirements[].id` under the control the evaluation cites | `ref.entry-exists`: the catalog has no entry with that id<br>`ref.entry-kind`: the entry isn't an AssessmentRequirement<br>`ref.parent-contains`: the requirement belongs to a different control |

Three refinements came out of the follow-up discussion and review:

- A requirement's `reference-id`, when given, must match its control's. CUE already enforces this
  (`evaluationlog.cue`, tested by `bad-evaluation-log-mismatched-reference-id.yaml`), so it isn't a
  cross-artifact rule.
- Some failures overlap, so a checker should stop at the first one for each reference: existence,
  then kind, then containment. `OSPS-AC-01.99` under `OSPS-AC-01` is reported as
  `ref.entry-exists`, and a control id cited as a requirement is reported as `ref.entry-kind`.
- A requirement doesn't repeat `ref.artifact-exists`, because it depends on its control. When the
  control's target artifact is missing or can't be checked, the control's requirements are
  reported as unchecked, not as `ref.entry-exists` failures.

The other reference fields get rows of their own in the design.

### Goals

- Name every field that is a cross-artifact reference, the kind of entry it must resolve to, and
  the scope it resolves in: the referenced artifact or a parent entry within it. Say which
  self-references are supported.
- Define the failures a checker reports, with stable rule ids such as `ref.entry-exists` and an
  order between rules that overlap.
- Say what a checker reports when it can't check a reference: a missing dependency, an ambiguous
  target, an unsupported version, a target that isn't a Gemara artifact, or a `reference-id` that
  names no declared mapping reference (the first hop, see Non-Goals). These are reported as
  unchecked, never as passed.
- Say how a reference picks the version of its target (`mapping-references[].version`), and,
  separately, how a checker picks which rules apply (the citing artifact's `gemara-version`).
- Ship passing and failing cases for every rule in gemaraproj/gemara, building on
  [gemara#547](https://github.com/gemaraproj/gemara/issues/547), so any tool can test against them.
- Let grcli resolve references and run the rules without defining any of them.

### Non-Goals

- In-artifact checks, including the first hop. Requiring every `reference-id` to name a declared
  mapping reference belongs to gemara#584 workstream 2. It would turn the five fixtures above, and
  every published Privateer log, from passing to failing, so it needs its own sequencing.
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
- **How grcli runs the checks.** They belong in a `grcli audit` command that works on a resolved
  bundle of artifacts, not on one file at a time.
  [#4](https://github.com/gemaraproj/enhancements/issues/4) treats grcli's resolve format as a
  spec contract, so the design should say whether the checks read that bundle as it is or need
  more from it, and how `audit` reports a reference it couldn't check.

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
