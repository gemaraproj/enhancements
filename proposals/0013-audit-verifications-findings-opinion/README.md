---
title: Verifications, findings and opinion in the AuditLog
number: 0013
authors:
  - "@jpower432"
status: provisional
created: 2026-12-21
last-updated: 2027-01-01
tracking-issue: https://github.com/gemaraproj/enhancements/issues/13
affected-repositories:
  - gemaraproj/gemara
  - gemaraproj/go-gemara
  - gemaraproj/website
replaces: []
replaced-by: []
related-adrs: []
---

# 0013: Verifications, findings and opinion in the AuditLog

## Summary

An `AuditLog` today is a list of criteria and a list of narrative results. It can't say that the audit
checked something, so "checked and passed" looks the same as "never checked". This proposal reshapes it
around the three steps an audit takes, against one `Policy`:

1. **Verify** each requirement the Policy governs, including how the evidence was produced.
2. **Find:** decide compliance once per control objective or risk.
3. **Conclude** with one opinion on the target.

No new artifact is added. The proposal builds on
[proposal 0003](https://github.com/gemaraproj/enhancements/issues/3) (the risk register and target residuals)
and [proposal 0008](https://github.com/gemaraproj/enhancements/issues/8) (the Policy's `selection`).

## Motivation

An auditor needs to answer four questions: was every governed requirement evaluated, was it evaluated the way
the plan said, was the method itself sound, and what does that mean for the target? Today's `AuditLog` can't
record the answers:

- `criteria` is a list of artifacts, so nothing says what "complete" means.
- `results` holds only what the audit chose to write up. A requirement that passed leaves no trace.
- Nothing records whether evidence was obtained the way the Policy prescribed, or how a method was validated
  ([gemara#496](https://github.com/gemaraproj/gemara/issues/496)).
- The only conclusion is a prose `summary`.

### Goals

- Record one verification per requirement the audited Policy governs.
- Record whether the evidence was produced as prescribed, including whether the method was validated.
- Record one finding per control objective or risk, with a severity for a failed control and the actual
  residual for a risk.
- Keep observations and strengths apart from findings.
- Record one opinion, against one Policy and the audit's stated objectives.

### Non-Goals

- **Computing a finding or an opinion.** Gemara records the auditor's decision and checks that it is
  consistent with what was verified.
- **Saying how a method should be validated,** or what corpus is enough. That is the auditor's judgment.
- **Rating risks.** The risk rating lives on the register's `#Risk`. A finding's severity can be
  adjusted for it.
- **Weights on requirements.** Left to a later proposal. Ranking findings is a tool view.
- **Audits against more than one Policy.** Those are several audits.

## Proposal

| Part | Answers | Example |
|:---|:---|:---|
| Verification | Did the evidence satisfy this requirement, and can it be trusted? | The scans passed, but ran every 100 days where the plan said 30 |
| Finding | What does that mean for the control or the risk? | The late scans are accepted, and why |
| Observation | What is worth noting that decides nothing? | The test corpus was held out from the scanner's authors |
| Opinion | What is the conclusion on the target? | Passed with Conditions |

A finding decides from the verifications and doesn't restate them. Any verification a reader would question
needs a finding on its control.

User stories:

- **Auditor:** I record that I checked all 140 requirements, and call out the three that didn't pass cleanly.
- **Auditor:** I declare a scanner's validation once and cite it from every requirement it covers.
- **Consumer:** I read `opinion` and know the result. When I need more, each finding names its control or risk.
- **Method reviewer:** I list a validation's cases and see that none exercises the input I care about.

## Design Details

The snippets show every type and field this proposal adds or changes. Validation code and SDK tags are in the
[prototype](https://github.com/jpower432/sci/tree/prototype/0003-0008-0013).

The YAML excerpts come from [`examples/security-policy-audit.yaml`](examples/security-policy-audit.yaml), a
complete audit, except where noted.

### The audit

```cue
#AuditLog: {
	#Log
	metadata: type: "AuditLog"

	owner?:        #RACI
	stakeholders?: #Stakeholders

	// opinion is the conclusion in one word; summary is that conclusion in prose
	opinion: #Opinion
	summary: string

	// policy is the one versioned Policy the evidence was compared against; it defines the scope
	policy: #ArtifactMapping

	// objectives are what this audit set out to establish, and what it covered
	objectives: [string, ...string]

	// verifications has one entry per requirement the policy governs
	verifications: [#VerificationLog, ...#VerificationLog]

	// method-validations are declared once and cited from fidelity checks
	"method-validations"?: [#MethodValidation, ...#MethodValidation]

	// findings are decisions about control objectives and risks
	findings?: [...#AuditFinding]

	// observations decide nothing
	observations?: [#Observation, ...#Observation]

	// coverage records how each guideline the policy adopted was judged
	coverage?: [#GuidelineCoverage, ...#GuidelineCoverage]
}

#Opinion: "Passed" | "Passed with Conditions" | "Failed" | "Undetermined"
```

| Opinion | Meaning | Closest audit term |
|:---|:---|:---|
| `Passed` | No finding is Not Compliant or Undetermined | Unqualified |
| `Passed with Conditions` | The objectives were met, except for the findings listed | Qualified |
| `Failed` | The objectives were not met | Adverse |
| `Undetermined` | There wasn't enough evidence to decide | Disclaimer |

A finding that is Not Compliant or Undetermined rules out `Passed`. Choosing among the other three is the auditor's
judgment.

The auditor says in `objectives` what the audit covered. That can be a day, a quarter, one release, or every release in
the last three months, so no field defines it (open question 9).

`criteria`, `results`, `#AuditResult` and `#ResultType` are removed.

### Verifications

```cue
#VerificationLog: {
	// effective-requirement is what the policy required, resolved at audit time
	"effective-requirement": #EffectiveRequirement

	// outcome is whether the evidence satisfied the requirement
	outcome: #Determination

	// at least one of rationale, assessments and evidence says what the outcome rests on

	// rationale says what in the evidence established the outcome
	rationale?: string

	assessments?: [#EvidenceMapping, ...#EvidenceMapping]
	evidence?: [#Evidence, ...#Evidence]

	// fidelity records whether the evidence was obtained as prescribed, one entry per check
	fidelity?: [#FidelityCheck, ...#FidelityCheck]
}

#EffectiveRequirement: {
	control:     #EntryMapping
	requirement: #EntryMapping
	text:        string
	applicability?: [string, ...string] // open question 3
	constraints?: [#EffectiveConstraint, ...#EffectiveConstraint]

	// plan names the assessment plan bound to this requirement
	plan?: #EntryMapping
}

#EffectiveConstraint: {
	id:   string
	text: string
}

#Determination: "Satisfied" | "Not Satisfied" | "Not Applicable" | "Undetermined"
```

- Requirements inherited through `extends` are verified too. One that is both inherited and selected again is
  verified once.
- Every verification has at least one of `assessments`, `evidence` and `rationale`. Without one, a requirement that was
  checked looks the same as one that wasn't.
- `Not Applicable` means a precondition of the requirement was found false on the target (proposal 0008). A
  requirement the Policy excludes isn't governed, so it has no verification.

### Fidelity checks

```cue
#FidelityCheck: {
	// aspect is what this check examined
	aspect: #FidelityAspect

	// method names the accepted method this check concerns
	method?: #EntryMapping

	// validation is the id of the method validation relied on; only on a Validation check. A
	// Validation check without one records that none was found
	validation?: string

	// determination is the auditor's judgment of this check
	determination: #Determination

	// rationale says why; required unless the determination is Satisfied
	rationale?: string
}

// Values may be added in a minor release.
#FidelityAspect: "Method" | "Executor" | "Cadence" | "Parameters" | "Validation"
```

```yaml
verifications:
  - effective-requirement:
      control:
        reference-id: security-controls
        entry-id: CTL-LICENSES
      requirement:
        reference-id: security-controls
        entry-id: CTL-LICENSES.01
      text: Every dependency has an approved license.
      plan:
        reference-id: security-policy
        entry-id: plan-license-review
    outcome: Satisfied
    fidelity:
      # no validation is cited, so a consumer can find the gap
      - aspect: Validation
        method:
          reference-id: security-policy
          entry-id: EM-LICENSE-SCAN
        determination: Not Satisfied
        rationale: No validation of EM-LICENSE-SCAN was provided.
```

Each aspect reads a field that [gemara#506](https://github.com/gemaraproj/gemara/pull/506) gives
`#AssessmentLog`:

| `aspect` | Reads | Establishes |
|:---|:---|:---|
| Method | `method` | The plan, or the Policy's fallback, accepts the method |
| Executor | `executor` | The executor is the one the plan names |
| Parameters | `parameter-values` | The values are ones the plan accepts |
| Cadence | `start`, `end` | The run fell inside the requirement's cadence |
| Validation | `method` | The method had a validation the auditor found sufficient |

Method ids are unique only within a plan, so a method is identified by its plan and id together. A check takes
its plan from its verification.

### Method validation

The validation record holds facts. The fidelity check that cites it holds the auditor's judgment of whether
they were enough, so the validation has no result of its own.

```cue
#MethodValidation: {
	// id is what fidelity checks cite
	id: string

	// methods are the uses this validation covers
	methods: [#MethodUse, ...#MethodUse]

	"validated-by": #Actor
	"validated-at": #Datetime

	// corpus names the reference or test corpus and its version
	corpus: #ArtifactMapping

	// cases are every case the method ran on, including the ones it got right
	cases: [#ValidationCase, ...#ValidationCase]

	// held-out-from-authoring is false when the method's authors could see the corpus
	"held-out-from-authoring"?: bool
}

// MethodUse names a method under a plan, or among the policy's own evaluation-methods when plan is absent.
#MethodUse: {
	plan?:  #EntryMapping
	method: #EntryMapping
}

#ValidationCase: {
	// id identifies the case within the corpus
	id: string

	// exercises says what the case tests: the input kind, path or condition
	exercises: string

	// expected is the known right answer; actual is what the method returned
	expected: #Result & !="Not Run" & !="Unknown"
	actual:   #Result & !="Not Run"
}
```

```yaml
method-validations:
  - id: val-secrets-scan-2026q1
    methods:
      - plan:
          reference-id: security-policy
          entry-id: plan-secrets
        method:
          reference-id: security-policy
          entry-id: EM-SECRETS-SCAN
    validated-by:
      id: method-review-team
      name: Method Review Team
      type: Human
    validated-at: "2026-01-15T00:00:00Z"
    corpus:
      reference-id: secrets-corpus
    held-out-from-authoring: true
    cases:
      - id: case-01
        exercises: AWS key committed in a YAML config
        expected: Failed
        actual: Failed
```

- Every case is listed, because a count can hide that all the cases use the same kind of input. Counts are
  derived.
- A case expected to be `Needs Review` that the method returned as `Passed` is a false pass.
- A corpus needs only an id, title and version, so it doesn't have to be a Gemara artifact.
- Each audit carries its own copy, so it stands alone as a record of what it relied on.

### Findings

```cue
// Finding is the shared core from gemara#626.
#Finding: {
	// ...description, control, disposition and recommendations...

	// severity is how bad the finding is: a baseline, which can be adjusted for an attached risk
	severity?: #Severity

	// risk names the risk this finding bears on, or its subject when it names no control
	risk?: #EntryMapping

	// rationale explains the severity, such as why it was adjusted
	rationale?: string
}

#AuditFinding: {
	#Finding

	id:     string
	status: #ComplianceStatus

	// response names the enforcement action behind the current disposition
	response?: #EntryMapping

	// residuals records the actual residual risk, one entry per treatment of the finding's risk
	residuals?: [#ActualResidual, ...#ActualResidual]
}

#ComplianceStatus: "Compliant" | "Not Compliant" | "Not Applicable" | "Undetermined"
```

```yaml
findings:
  - id: AUD-LICENSES
    status: Undetermined
    description: >-
      The license scans passed, but nothing shows that the scanner catches an
      unapproved license.
    control:
      reference-id: security-controls
      entry-id: CTL-LICENSES
    severity: Low
```

This audit cites no risk register, so its finding states a baseline. The store audit in proposal 0003 attaches a
risk and adjusts for it:

```yaml
control:
  reference-id: store-controls
  entry-id: CTL-VPN-MFA
risk:
  reference-id: store-risks
  entry-id: RSK-PII-EXTRACT
severity: High
rationale: >-
  Adjusted for the risk, which is rated Critical, because the failure is
  partial: two service accounts skip MFA, not every login.
```

- Not Compliant means the evidence shows the control wasn't met. When the evidence can't be relied on, as with the
  license scanner, the finding is Undetermined.
- A Not Compliant finding on a control always has a severity, with or without a risk register.
- When a risk is attached, the severity can be adjusted for it, for example because the failure is partial or a
  compensating control is in place. The `rationale` says why.
- `disposition` is `Accepted` when the failure is within the limits of an acceptance in the register, and `Waived` when
  an exception was granted later. Neither changes the `status` or the `severity`.
- The change to `#Finding` belongs in [gemara#626](https://github.com/gemaraproj/gemara/pull/626), because
  enforcement findings use it too.

### Actual residual

A finding about a risk records what remains on the audit's one target, next to the target residual the Policy
set (proposal 0003). A Policy can set a target for several treatments of one risk, such as a mitigation and the
acceptance that refines it, so the finding lists one entry for each.

```cue
#ActualResidual: {
	// treatment names the register mitigation or acceptance the policy's risks name
	treatment: #EntryMapping

	// assessed-risk names the register risk this residual is about
	"assessed-risk"?: #EntryMapping // open question 7

	// target-residual is copied from the policy, which always states one
	"target-residual": #RiskRating

	actual:    #RiskRating
	rationale: string
}
```

This excerpt is from proposal 0003's store example:

```yaml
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

- A finding about a risk is `Compliant` when every actual residual is at or below its target, and `Not Compliant` when
  one is above, even if every control worked. The control has its own finding, which can still be `Compliant`.
- CUE doesn't compare the two, because the status is the auditor's decision. A tool reports a `Compliant` finding with
  an actual above its target.
- The actual residual feeds the next Policy version. It never changes a register rating.
- A view across the Policy's targets is a tool's roll-up.

### Observations and guideline coverage

```cue
// Observation decides no control objective or risk.
#Observation: {
	id:          string
	description: string
	type:        #ObservationType

	// control names the control objective it is about, if any
	control?: #EntryMapping

	// evidence supports the observation; a finding's evidence is on its verification
	evidence?: [#Evidence, ...#Evidence]
}

#ObservationType: "Note" | "Strength"

// GuidelineCoverage judges a guideline through the controls that support it, since a guideline can't be
// tested.
#GuidelineCoverage: {
	guideline: #EntryMapping
	statement: string
	controls?: [#EntryMapping, ...#EntryMapping]
	findings?: [string, ...string]
	rationale?: string
}
```

Guidance isn't directly implementable. If it were, it would be a control. Controls implement guidance, and controls are
what an audit tests. So every audit has at least one verification, and a Policy that adopts only guidance can't be
audited by itself. It can still be a parent: a child Policy inherits the guidance and selects the controls, and the
audit is of the child.

```yaml
observations:
  - id: OBS-SECRETS
    type: Strength
    description: The secrets corpus was held out from the scanner's authors.
    control:
      reference-id: security-controls
      entry-id: CTL-SECRETS
```

### Validation rules

CUE checks these on `#AuditLog`. Rules that compare controls, risks or methods resolve catalog aliases first.

1. Every `reference-id` names a declared mapping reference or the audit's own id.
2. A verification needs a finding on its control when its `outcome` is Not Satisfied or Undetermined, or when
   one of its fidelity checks is.
3. A verification with a `plan` has at least one fidelity check. A check that isn't Satisfied states a `rationale`.
4. A finding names a control, a risk or both. Its control is one the audit verified.
5. A Not Compliant finding that names a control states a `severity`.
6. Finding ids are unique. Each control objective is decided once, and so is each risk that is a finding's only
   subject.
7. A guideline's controls are verified controls, and its findings are on those controls. A guideline with no
   controls states a `rationale`.
8. A Validation check names a `method`, and only a Validation check cites a `validation`. The cited validation
   exists, has a unique id, and covers the check's plan and method.
9. Across the audit, each treatment has at most one actual residual. A finding with `residuals` names a `risk`.
10. An audit with a Not Compliant or Undetermined finding doesn't have the opinion `Passed`.
11. A verification has at least one of `assessments`, `evidence` and `rationale`.

Tools check what needs other documents:

- the verifications cover every requirement the Policy governs, inherited ones included;
- a fidelity check's method is one the plan accepts;
- a residual's `treatment` is one the Policy's `risks` name, and it treats the finding's risk;
- a residual's `target-residual` is the one the Policy states, and a `Compliant` finding has no actual above it;
- the audit's target is in the Policy's scope, and every governed target has an actual residual for each target
  residual that applies to it (proposal 0003, What tools work out).

### Schema Compatibility

`AuditLog` is experimental, so this breaking change can ship in a minor release. `opinion`, `policy`,
`objectives` and `verifications` are required. Producers move as follows:

| Today | Becomes |
|:---|:---|
| The first `Policy` in `criteria` | `policy` |
| Each requirement the Policy governs | A `verifications` entry |
| `results` of type Gap or Finding | `findings`, with a `severity` when Not Compliant |
| `results` of type Observation or Strength | `observations` of type Note or Strength, with their `evidence` |
| A Gap's or Finding's `evidence` | `evidence` on the control's verification |
| A result's `title` | The start of its `description` |

This ships in phase 2 of proposal 0003's landing plan, after the release that changes the register and the
Policy. It waits on gemara#626 and gemara#506, and can be built during phase 1 once they merge.

go-gemara regenerates its types from the CUE tags. The website's AuditLog page and Layer 7 guide are rewritten.

### Test Plan

Positive fixtures:

- the [example audit](examples/security-policy-audit.yaml)
- an audit with every verification Satisfied and no findings
- an audit with a divergence decided by a finding
- an audit with actual residuals for two treatments of one risk
- an audit with guideline coverage

Negative fixtures, at least one per [validation rule](#validation-rules). Rule 9 needs two: one treatment
recorded by two findings, and `residuals` on a finding with no risk. Rule 8 needs several: a validation that
doesn't exist, one for another method, one for the same method id under another plan, a Validation check with no
method, another aspect citing a validation, and two validations sharing an id. So do the enums: a check with no
`aspect`, and a case whose `expected` is `Not Run` or `Unknown`.

A Go projection test confirms that the generated types decode every positive fixture.

### Open Questions

1. **Severity and a residual on one finding.** A finding that names a control and a risk could carry both. Should
   residuals be kept to findings about a risk alone? Rule 9 already stops two findings recording different
   residuals for one treatment.
2. **Status for a risk.** Decided: `Compliant` means no actual residual is above its target. A tool checks it, not CUE.
3. **`applicability` on a verified requirement.** Proposal 0008 adds no applicability field to the `AuditLog`.
   Should this one go, or should 0008 allow it?
4. **Constraints on guidelines.** A constraint the Policy puts on a guideline can be recorded only in the
   coverage `statement`. Should coverage carry constraints?
5. **Compensating controls.** The `rationale` names the ones a severity was adjusted for. Should a finding reference
   them instead, so a tool can check that they pass?
6. **Observation ids and controls.** Should observations share an id namespace with findings, and must an
   observation's `control` name a declared reference? The prototype checks both.
7. **`assessed-risk`.** Is it needed, or is the finding's `risk` enough?
8. **Requiring validation.** An audit checks whether a method was validated, but a Policy's assessment plan can't say
   that it must be. Should a plan's method be able to require it?
9. **A `period`.** Should an audit state the time it covers, with a start and an end? Some audits cover a
   quarter. Others cover one release, a chosen set of versions, or every version released in the last three
   months. Dates alone can't describe those, so for now `objectives` says what was covered. The cost is that no
   tool can tell which evidence belongs in the audit, or whether two audits leave a gap.

## Alternatives Considered

- **A separate `MethodValidation` artifact.** Consumers would have to fetch and pin it, and an audit would no
  longer stand alone.
- **What the Policy said and what was found, as two strings on a fidelity check.** The check already points at the
  plan, so the first string repeats the Policy and can disagree with it. One `rationale` says what was found.
- **The validation inline on each fidelity check.** It would repeat for every requirement the method covers.
- **Validation details in evidence payloads.** Consumers couldn't find or compare them.
- **Counts instead of a case list.** A count can't show that every case exercises the same thing.
- **Keeping `results` beside the new fields.** Two places would record a conclusion, with no rule tying them
  together.
- **More than one Policy per audit.** "Every requirement the Policy governs" becomes ambiguous.
- **A `degree` for how far a control fell short.** It doesn't say whether the shortfall matters. The
  severity covers it, and can be adjusted for a risk.

## Drawbacks

- It breaks every existing `AuditLog` producer.
- Listing every requirement and every validation case makes audits long.
- A validation copied into many audits can drift from its source. The corpus version and date make that
  visible, but nothing prevents it.

## Implementation History

- 2026-12-21: Proposal opened, and revised from a prototype built with 0003 and 0008
- 2026-12-22: Findings carry a degree only, observations are kept apart from findings, and the actual residual
  names the register's treatment
- 2026-12-22: Left requirement weights and risk-adjusted severity to later proposals
- 2026-12-22: Condensed around the snippets, with a complete example in `examples/`
- 2026-12-22: Followed 0003: residuals use a risk rating, and an actual residual has no `likelihood`
- 2026-12-22: Replaced `degree` with a required severity, which can be adjusted for an attached risk
- 2026-12-28: A finding lists one actual residual per treatment, so two treatments of one risk can both be audited
- 2026-12-28: Defined each opinion, and ruled out `Passed` when a finding is Not Compliant or Undetermined
- 2026-12-28: A finding whose evidence can't be relied on is Undetermined, not Not Compliant
- 2026-12-28: Observations keep their evidence, and the migration says where a result's title and evidence go
- 2026-12-29: Replaced `required` and `evidenced` on a fidelity check with one `rationale`, required unless the check is
  Satisfied, and renamed the observation type `Observation` to `Note`
- 2026-12-29: Renamed a method validation's `date` to `validated-at`, to match `validated-by`
- 2027-01-01: Defined `Compliant` for a risk by comparing each actual residual with its target, and required
  `target-residual`
- 2027-01-01: A verification has at least one of `assessments`, `evidence` and `rationale`
- 2027-01-01: Added the disposition `Accepted`, for a failure within the limits of an acceptance
- 2027-01-01: Left what an audit covered to its `objectives`, because it isn't always a span of time, and made a
  `period` an open question
- 2027-01-01: Explained why a Policy that adopts only guidance can't be audited by itself
