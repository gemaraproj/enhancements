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

Gemara can say that a risk exists and that a policy mitigates or accepts it. It
can't say what is at risk, how bad the risk is in a given setting, which controls
treat it, or how much risk is left afterwards. This proposal fills in that chain,
using the terms of ISO 31000, ISO/IEC 27005, NIST SP 800-30 and COSO ERM.

In short: a `RiskCatalog` is the **risk register**, the output of a risk assessment.
It takes the threat model (threats and vectors) and the attack surface
(capabilities, the asset classes worth protecting, and the capabilities each class
relies on), and records the assets it assessed, the classifications, the risks
found, their inherent ratings (before any control), and the treatment decided for
each risk: mitigate, accept, share or avoid, with authority, criteria and review. A
`Policy` decides no treatment. It reads the register: its requirement set selects
all the controls for its scope, a justification's `mitigates` ties each control to
the register mitigation it carries, and its `residuals` state the target residual
those controls leave, with the risk owner who accepted it and when. Findings at
enforcement get a severity from what is at stake on the resource where they were
found, and an audit of a policy version records the actual residual against that
version's target, pointing at the same register treatment. An audit judges one target,
so the actual residual is per target, and a view across the policy is a tool's
roll-up. References run one way:
register, then Policy, then evaluation logs, then audit. Control results in an audit
never change a register's ratings. An audit can judge the assessment itself, and one
that finds it wrong, such as a missed threat, an unassessed asset or misapplied
criteria, prompts a reassessment: ratings change only through a new assessment, in a
new register version. The risk owner can revisit a treatment at any time, including
after an audit.

The proposal is one change in three stages:

| Stage | Use cases | Layers | Depends on |
|---|---|---|---|
| Assets and classification | [UC1–UC4](#uc1-classify-once) | 3 | Nothing open |
| Assessment, treatment and residual risk | [UC5–UC9](#uc5-rate-the-inherent-risk-for-my-scope) | 3 | Assets and classification; proposal 0008 (requirements, and the `#ControlJustification` whose `mitigates` is the only link from a control to the treatment it carries) |
| Findings, weaknesses and risk-adjusted severity | [UC10–UC14](#uc10-settle-disagreeing-logs) | 5 to 7 | Assets and classification, and assessment and treatment; gemaraproj/gemara#626, issue #485; proposal 0013 (AuditLog) |

The three stages move through the proposal process together. The schema lands in
two phases: the register and the `Policy` together, then the audit
([Landing in phases](#landing-in-phases)). The first two stages land as phase 1, and
the third stage's actual residual (UC14) as phase 2. UC10, UC11 and UC13 are in no
phase.

## Overview

This proposal corrects the risk part of the Gemara model, in three artifacts: the
`RiskCatalog`, the `Policy` and the `AuditLog`. Nothing recorded what is at risk, so a
risk attached to no asset; a risk had one `severity`, with the impact and likelihood
behind it unrecorded; a policy's treatments didn't say which controls carry them or
who accepted what is left; and nothing recorded residual risk. The rest of the model
keeps its shape. Where the change reaches another artifact, it is a small consequence
of the change to these three, listed in [Landing in phases](#landing-in-phases):

- where control and guidance catalogs declare applicability groups;
- `applicability` removed from `#Vector` and `#MappingTarget`;
- the pointer shapes, such as `entry-id` in `#MultiEntryMapping`;
- the `EvaluationLog`'s record of the selection it applied;
- the shared finding core, which carries `degree` instead of `severity`.

In the corrected model, the risk register rates each risk's inherent risk, before any
control, and records the treatment decided for it. A `Policy` version selects every
control for its scope, and its scope assets carry the applicability levels that bind
it. The same version states the target residual its controls leave, accepted by the
risk owner. An audit of that version records the actual residual for one target
against each target residual, with the evaluation and enforcement logs (Layers 5 and
6) as evidence. References run one way, from register to audit, and an audit's control
results never change a register rating.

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
  results and findings per resource
        │  evidence
        ▼
AuditLog of Policy vN, one per target
  verifications, findings (degree, weight), actual residual per target residual
```

The [Data flow](#data-flow) shows the whole chain, including the inputs to the risk
assessment.

Reader's guide:

| To see | Read |
|---|---|
| What was wrong | [Motivation](#motivation) |
| The rules that hold throughout | [Principles](#principles) |
| Inherent, target and actual residual | [Terms](#terms) |
| Asset classes and classification | [UC1 to UC4](#uc1-classify-once) and [the store's risk register](#example-the-stores-risk-register) |
| Ratings, treatments and target residuals | [UC5 to UC9](#uc5-rate-the-inherent-risk-for-my-scope) and [the store's register and policies](#example-the-stores-register-and-policies) |
| Findings and the actual residual | [UC10 to UC14](#uc10-settle-disagreeing-logs) and [the evaluation, enforcement and audit example](#example-evaluation-enforcement-and-audit) |
| Rules that span files | [What tools work out](#what-tools-work-out) |
| The schema | [Design Details](#design-details) |
| How the change is released | [Landing in phases](#landing-in-phases) |
| What is undecided | [Open questions](#open-questions) |

Two other proposals hold their parts of the change. Proposal 0008
([enhancements#8](https://github.com/gemaraproj/enhancements/issues/8)) defines the
`Policy`'s requirement set, the justifications that tie a control to a guideline or a
register treatment (`implements`, `mitigates`, `accepts`), applicability levels, `extends` and the
pointer shapes. Proposal 0013
([enhancements#13](https://github.com/gemaraproj/enhancements/issues/13)) defines the
`AuditLog`: verifications, findings, observations, the opinion and the actual residual's
type.

## Motivation

A risk is a threat that reaches something of value. Without the thing of value there
is no risk, and impact is what happens when the threat gets there. Today's schemas
break that chain (gemaraproj/gemara#636 walks through it):

- Nothing records what is at risk. A `#Risk` has a free-text `impact` and no link to
  the assets it affects.
- A `#Risk` has one `severity`. The impact and likelihood behind it, and the setting
  it was rated for, aren't recorded.
- A mitigated risk doesn't say which controls treat it. An accepted risk doesn't say
  who accepted it or within what limits, and nobody accepts what a policy leaves.
- There is no way to share a risk with an insurer or a provider.
- There is no residual risk: no target in the `Policy`, no actual value at audit.
- Nothing shows a threat that no control covers, or a control nobody checks.
- A failed check on a bucket of product images and on a bucket of customer records
  look the same in an `EvaluationLog`.
- When two evaluation logs disagree about the same requirement, nothing says which
  one counts.

Assessment and treatment are separate steps (ISO 31000, ISO/IEC 27005), and both are
decided with the risk owner. The rating is an output of the assessment: ten customer
records and ten million are both personal data, but not the same impact, so a risk is
rated for the scope that was assessed, before any control. The treatment is decided
with it: mitigate, accept, share or avoid. Both go in the register. The `Policy`
decides no treatment. It selects every control that carries a mitigation, those
already running as well as new ones, and states the residual they leave. The risk
owner accepts that residual, and it stays in the `Policy`. A register holds one
treatment decision per risk, so a scope that treats a risk differently uses its own
scoped register. gemaraproj/gemara#636 gives the case: object storage, a data
warehouse and a vector database share the threat "access is granted to unauthorized
users" (`CCC.Core.TH01`), and each treats it with different controls. Here each has
its own register, extending a shared one, and its own residual.

Everything here is optional. A `Policy` that measures open source best practices
with no `RiskCatalog` keeps working, and gets some of the benefits through
capabilities alone.

### Goals

- Use the standard vocabulary: impact and likelihood combine into a level of risk;
  inherent risk, target residual and actual residual; mitigate, accept, share and
  avoid; risk tolerance.
- Make the `RiskCatalog` the risk register: classification levels, asset classes,
  the assets assessed, each risk with the asset classes it harms, how, and its
  inherent rating for the register's scope, and the treatment decided for each risk.
- Let a `Policy` select all the controls that carry a register mitigation through
  its requirement set (proposal 0008), and state the target residual they leave and
  who accepted it.
- Let the audit's actual residual point at the same register treatment as the
  Policy's target residual.
- Give each governed asset an asset class, selecting its resources by fields they
  already carry, without an inventory.
- Let tools work out the threats, controls and weaknesses that follow from a
  policy's scope.
- Rank failed enforcement findings by what is at stake (a risk-adjusted severity),
  and settle disagreeing evaluation logs into one finding.
- Let an audit of a Policy version record the actual residual next to that
  version's target (proposal 0013).
- Keep the changes to existing fields few, and give each a migration path (see
  [Schema Compatibility](#schema-compatibility)).

### Non-Goals

- An asset inventory or CMDB. The list of real buckets and databases changes daily
  and already lives in cloud accounts and CMDBs. Gemara's part is to label the
  shapes of inventory items with asset classes, through scope selectors.
- System topology. Gemara doesn't model cloud, on-premises or container structure, or
  a hierarchy of systems. A target is a resource a tool sees, and scope selectors label
  resources with asset classes.
- Computing risk. Gemara records ratings, scales and results; a method does the math.
  That includes quantitative analysis in money, such as FAIR.
- A `Weakness` artifact or catalog. Weaknesses follow from existing artifacts, and a
  CWE is referenced, not copied.
- Treatment plans with actions, owners and dates. Remediation tracking stays in the
  tools that do it.
- New conflict-resolution strategies, or an exception model. A planned acceptance is
  not an exception: the register records it, and a policy that excludes a control for
  it names it in the exclusion's `accepts` ([UC7](#uc7-accept-within-limits)). An exception (`Waived`,
  gemaraproj/gemara#626) is out of scope. Proposal 0008, open question 16, asks what
  remains for an inherited requirement.
- Dashboards or other triage interfaces.

## Proposal

### Principles

These come up throughout the proposal. They are stated once here.

1. **Shapes, not instances.** Layer 3 knows there will be buckets of customer
   records before anyone creates one. Catalogs describe asset classes; real
   resources show up at Layer 5 and get their class from the scope asset whose
   `resources` selector matches them. OSCAL
   makes the same split between component definitions and inventory items.
2. **Shared context, scoped rating.** Threats are shared; risks are specific
   (gemaraproj/gemara#636). An organization's `RiskCatalog` holds the context:
   classifications, asset classes, risk categories and risk criteria, and may rate
   nothing. Each scoped `RiskCatalog` `extends` it, its one parent, inherits that
   context and nothing else, and lists and rates its own risks for its scope and
   decides their treatment. What is left after treatment is stated by each policy
   whose controls carry it.
3. **Gemara records judgments; people and methods make them.** Ratings, residuals
   and scores are recorded with a rationale and, where there is one, the method or
   criteria behind them. The schema never computes them. Whether a residual is within
   tolerance follows from its severity and the category's `max-severity`, so a tool
   derives it and nobody records it.
4. **Unknown stays unknown.** A rating or severity that can't be worked out is shown
   as missing, never guessed or defaulted to zero.
5. **References point one way.** Register, then policy, then evaluation logs, then
   audit. No `RiskCatalog` points at a policy, so no artifact depends on one that
   depends on it. An acceptance criterion holds only a bound; the policy's assessment
   plan that measures it names it, so no register names a policy. The flow is one-way
   in meaning too: a register rates inherent risk, so it counts no policy's controls,
   and control results in an audit never change its ratings. An audit that finds the
   assessment itself was wrong, such as a missed threat, an unassessed asset or
   misapplied criteria, prompts a reassessment in a new register version. Treatment
   decisions are the risk owner's and can change in any register version, including
   after an audit. Whether that version may cite the audit is open (open question 5).
6. **Tool rules are documented, not enforced.** Anything that needs more than one
   artifact (threat derivation, rule matching, severity, weaknesses) is described as
   behavior for tools, so two tools reading the same files get the same answer. The
   schema checks only what one file can show.

### Use cases

| ID | As a… | I want to… |
|---|---|---|
| [UC1](#uc1-classify-once) | risk owner | define classification levels once, so every risk on an asset at that level starts from the same baseline impact |
| [UC2](#uc2-share-a-scenario) | platform team | share threats, asset classes and classifications with every project, and let each project's register list and rate its own risks |
| [UC3](#uc3-give-resources-an-asset-class) | policy author | say which resources hold which kind of asset ("every repository under github.com/ossf"), and which applicability groups they carry, without listing them |
| [UC4](#uc4-see-whats-in-play) | policy author | see which threats and controls my scope brings into play, and what my requirement set misses, before anything is evaluated |
| [UC5](#uc5-rate-the-inherent-risk-for-my-scope) | risk assessor | rate the inherent risk for the scope I assessed, before any control: how much data, who it reaches, how likely |
| [UC6](#uc6-mitigate-a-risk-and-set-a-target) | policy author | select all the controls that carry the register's mitigation and state the residual they leave, accepted by the risk owner, within my category's tolerance |
| [UC7](#uc7-accept-within-limits) | risk owner | accept vulnerabilities below CVSS 7.0 until the next release, with an authority and a review date |
| [UC8](#uc8-share-with-another-party) | finance lead | record that losses above what our controls stop are shared with our insurer, or that a risk is avoided by ending the activity |
| [UC9](#uc9-rate-for-a-different-deployment) | product owner | rate or treat the same risks differently for a regulated deployment |
| [UC10](#uc10-settle-disagreeing-logs) | security lead | settle a config scan and an access review that disagree about MFA, and keep both on record |
| [UC11](#uc11-sort-findings-by-whats-at-stake) | engineer | see the few findings out of two hundred that put customer data at risk first |
| [UC12](#uc12-see-weaknesses-before-anything-fails) | policy author | see untreated threats and unchecked controls, which no evaluation will ever report |
| [UC13](#uc13-group-evidence-gaps) | engineer | group "Needs Review" results by what would fix them |
| [UC14](#uc14-record-the-actual-residual-of-a-policy-version) | auditor | record that the actual residual of a Policy version is above its target, and which weaknesses explain it |

### Data flow

The whole chain, from what is shared to what an auditor signs off on. Each stage
covers one stretch.

```
Threat model (shared threats, vectors)          ─┐
Attack surface (shared capabilities; asset       ├─► risk assessment ─► risk register (RiskCatalog)
  classes, classifications)                      ─┘                     assets in scope, inherent
                                                                        ratings, treatments, criteria
Catalogs (controls, guidance) ─┐                                              │
Obligations (laws, contracts) ─┴─► Policy ◄───────────────────────────────────┘
                                   scope assets · requirements (all the controls that
                                   carry mitigations) · residuals (target, accepted by
                                   the risk owner) · assessment plans
                                                       │
                                     evaluation logs ─► validated finding, risk-adjusted severity
                                                       │
                                     audit of Policy vN (0013): findings, actual residual vs vN's target
                                                       │
                                     next Policy version (controls, residuals)
                                     next register version: treatment, if the owner revisits it
                                       (whether it may cite the audit is open question 5)

register ratings change only through a new assessment; never from an audit's control results
```

1. **Assets and classification, UC1 to UC4.** Asset classes rely on capabilities, so a
   risk on an asset class reaches the threats on those capabilities. The register
   records the classes, their classifications, the assets it assessed and the risks
   on them. A policy's scope lists the assets it governs, each selecting its
   resources and carrying its applicability groups.
2. **Assessment and treatment, UC5 to UC9.** The register rates the inherent risk for
   its scope, before any control, and records the treatment decided for each risk. A
   policy selects all the controls that carry a mitigation in its requirement set and
   states the target residual they leave, with the risk owner who accepted it.
3. **Over time, UC10 to UC14.** Evaluation logs for one requirement settle into one
   finding. Its severity comes from the risks its control's mitigations treat on
   that resource's asset class. An audit of policy vN records the actual residual
   against vN's target, both pointing at the same register treatment.

Release order follows the arrows. A register version is published first; a policy
cites it at that version; logs and the audit cite the policy. Audit results feed the
next policy version. A register's ratings are inherent, so control results have
nothing to change in them. An audit that finds the assessment wrong prompts a new
assessment, and only that changes them. The risk owner may revisit a treatment after
an audit, in a new register version.
Nothing points backwards within one release; whether a later register version may
cite the audit behind a treatment change is open (open question 5). The register is
optional: a policy with no risks behind it, such as one
measuring the OSPS Baseline, is still valid.

### Terms

The proposal uses risk terms the way the common standards do, so a risk practitioner
can read a Gemara policy without a glossary of its own.

| Term | Meaning | Source |
|---|---|---|
| Impact | The consequence if the scenario happens, on its own scale | ISO Guide 73, NIST SP 800-30 |
| Likelihood | The chance the scenario happens | ISO Guide 73, NIST SP 800-30 |
| Level of risk (`severity`) | Impact and likelihood combined, as `#Severity` is already documented | ISO Guide 73, NIST SP 800-30 |
| Risk register | The record of risks found by an assessment, with their ratings and the treatment decided for each: the `RiskCatalog` | ISO Guide 73, NIST IR 8286 |
| Inherent risk | The level of risk the register records for its scope, before any control | COSO ERM |
| Target residual risk | The level of risk a policy version plans to leave with all the controls it selects, accepted by the risk owner | COSO ERM, ISO/IEC 27001:2022 6.1.3(f) |
| Actual residual risk | The level of risk an audit of that policy version finds remains on the audit's one target, with the controls as they actually performed | COSO ERM, NIST SP 800-37 R-2 |
| Risk appetite | A category's attitude to risk: how much it is willing to pursue or keep. The optional `appetite`, one of `Minimal`, `Low`, `Moderate` or `High`; it judges nothing | ISO Guide 73, COSO ERM |
| Risk tolerance | The limit a residual is checked against: the category's `max-severity`, on the `#Severity` scale. Within tolerance is derived, not stated | COSO ERM, NIST IR 8286 |
| Mitigate, accept, share, avoid | The treatments the register records; ISO 31000 and ISO/IEC 27005 call them modify, retain, share and avoid | NIST SP 800-39 |
| Asset class | A kind of primary asset many instances share, such as customer records; its supporting assets are the capabilities it relies on | ISO/IEC 27005, NIST SP 800-60 |
| Criticality | How much harm to an asset class costs, per kind of harm; FIPS 199 calls it potential impact | FIPS 199, ISO/IEC 27005 |
| Risk-adjusted severity | How bad a failed enforcement finding is in context: the flaw's own severity, capped by the risk on what it exposes | NIST SP 800-30, CVSS environmental metrics |
| Weakness | A gap a threat can get through, in a control, a process or a system | ISO/IEC 27000, NIST SP 800-30 |

No finding carries a severity, audit or enforcement; the level of risk lives on
`#Risk`. A finding states how far a control fell short (its degree), and an audit
finding copies the requirement's weight from the policy (proposals 0008 and 0013).
Ranking findings by weight and degree is a tool view. Where a risk-adjusted severity
is recorded is open (open question 29).

Register ratings are of inherent risk: no control is counted, including ones already
running, such as a VPN with passwords or staff who check unusual orders. The policy
selects all the controls for its scope, those already running and new ones, and its
target residual counts them. So each control is counted once, in the policy, and a
register's rating never depends on a policy.

This departs on purpose from ISO/IEC 27005 and NIST SP 800-30, where risk analysis
counts existing controls (SP 800-30 Task 2-4 rates likelihood with the controls
planned or implemented). The proposal follows COSO's inherent and residual split
instead. The policy selects every control, so counting existing controls in the
register as well would count them twice and hide which policy version is responsible
for the reduction. Two things follow:

- A failed control returns a risk to at most its inherent rating, which is the bound
  [UC11](#uc11-sort-findings-by-whats-at-stake) uses.
- Control results in an audit never change a register's ratings; they feed the next
  policy. An audit that finds the assessment itself was wrong, such as a missed
  threat, an unassessed asset or misapplied criteria, prompts a reassessment in a new
  register version. Whether that version cites the audit is open question 5.
  Treatment decisions are separate: the risk owner can revisit one at any time,
  including after an audit, as a new register version.

A register holds one treatment decision per risk. A scope that treats a risk
differently uses its own scoped register, which extends the shared one and inherits
only its context. That is the cost of keeping treatment in the register, and this
proposal accepts it.

#### Inherent, target and actual residual

UC5 to UC9 all live in the register: the rating and the treatment are outputs of the
risk assessment, so each risk carries its own rating for the register's scope and the
treatment decided for it. The `Policy`'s part is the controls and the residual: its
control selections carry a mitigation, and its `residuals` state what they leave and
who accepted it. One register can be cited by many policies, and each states the
residual its own controls leave.

Three levels of one risk, each in its own place. A policy version is a plan: it
records which controls are planned. Evaluation and enforcement logs (Layers 5 and 6)
show whether they are live, and an audit (Layer 7) draws the conclusion from them. So a
target residual is a claim, and the actual residual checks it.

| Level | Where | Counts |
|---|---|---|
| Inherent | `RiskCatalog` risk rating | No control |
| Target residual | `Policy` vN residual, accepted by the risk owner | Every control vN selects, as planned |
| Actual residual | `AuditLog` of `Policy` vN (proposal 0013) | vN's controls as they actually performed |

#### Relation to the Gemara model

The [Gemara model](https://gemara.openssf.org/model/) is closed to modification. This
proposal refines it and does not change its layers. Target residual is the Layer 3
reading and actual residual the Layer 7 reading of the model's Residual Risk, which an
Audit already assesses, along with "the quality of past Risk Assessments". The
proposal does narrow three terms the model's lexicon defines:

- **Residual Risk**, the risk left after mitigation and enforcement, is split into
  the target residual a policy version plans for and the actual residual an audit of
  that version finds.
- **Risk Catalog**, which the model uses "to determine when and how Policies are
  created", becomes the risk register: it also records each risk's inherent rating
  and the treatment decided for it.
- **Risk Acceptance**, a documented decision to accept a risk, is recorded in the
  register as an accepted treatment. The model says Policies "inevitably introduce
  some level of Risk Acceptance"; here a policy states the residual its controls
  leave, and the risk owner accepts it.

The lexicon gains `inherent-risk`, `target-residual-risk` and `actual-residual-risk`,
and `residual-risk` and `risk-catalog` are reworded (see the website follow-ups under
[What tools work out](#what-tools-work-out)).

### The example store

The use cases share one example: an online store, the one discussed in
gemaraproj/gemara#636. It has a customer website, invoicing, shipping and a
warehouse. One threat, stolen VPN credentials, leads to several risks: personal data
extracted, false invoices, financial data extracted and fraudulent orders. Each
applies to only some parts of the business.

The store follows GDPR, so personal data has a high baseline impact. Its Layer 1 and
Layer 2 catalogs are unchanged by this proposal:

| Capability | Threat | Vector |
|---|---|---|
| `CAP-VPN`: remote access to production | `TH-NETWORK-ACCESS`: unauthorized network access | `VEC-CRED-THEFT` |
| `CAP-OBJECT-STORAGE`: buckets with a public endpoint | `TH-BUCKET-EXPOSED`: unauthorized read | `VEC-MISCONFIG` |
| `CAP-OBJECT-STORAGE` | `TH-BUCKET-WIPED`: deleted or encrypted for ransom | `VEC-CRED-THEFT` |
| `CAP-EMAIL`: outbound email | `TH-MISDIRECTED`: sent to the wrong recipient | `VEC-MISDIRECT` |

| Control | Requirement | Maps to |
|---|---|---|
| `CTL-VPN-MFA` | every VPN login uses MFA | `TH-NETWORK-ACCESS` |
| `CTL-BLOCK-PUBLIC-BUCKET` | block public access is on | `TH-BUCKET-EXPOSED` |
| `CTL-PATCH` | known vulnerabilities are patched | `TH-NETWORK-ACCESS` |
| `CTL-BANK-CHANGE-CALLBACK` | a bank detail change is confirmed by phone | `TH-NETWORK-ACCESS` |

Like FINOS Common Cloud Controls, the control catalog sorts requirements into
applicability groups `tlp-clear`, `tlp-amber` and `tlp-red`. A policy's scope asset
carries the one its data needs ([UC1](#uc1-classify-once)).
No control maps to `TH-MISDIRECTED` or `TH-BUCKET-WIPED`; [UC12](#uc12-see-weaknesses-before-anything-fails) comes back to that.

The Layer 3 artifacts and the two Layer 5 evaluation logs in the examples validate
against the prototype schema (see [Schema Compatibility](#schema-compatibility)).
The Layer 6 and 7 artifacts are sketches until gemaraproj/gemara#626 and proposal
0013 land.

### UC1: Classify once

```
classification level ──► baseline impact (per kind of harm) ──► asset class criticality ──► risk's baseline impact

scope asset (asset class, applicability: [tlp-red]) ──► the level tlp-red applies; the requirement set selects it

scope's asset classes ──► high-water mark: per kind of harm, the highest criticality (a tool computes it)
```

Confidentiality impact usually comes from data classification: personal data is
worse to lose than product images. Integrity and availability impact usually comes
from the business function: an invoice isn't very secret, but a changed bank account
on it moves money.

So a classification level carries a **baseline impact** for each kind of harm, and an
asset class can raise it where its business function says so. The result is the
asset class's **criticality**. It isn't a second rating next to classification, so
the two can't drift apart. A class never sits below its level: if it would, the
level is wrong, and a tool reports it. That floor is not the FIPS 199 high-water
mark. FIPS 199 §3 and FIPS 200 §2 categorize a system by the highest impact, per
security objective, across all the information types it holds. Here the high-water
mark is the highest criticality, per kind of harm, across the asset classes in a
policy's scope, and a tool computes it from the scope's assets. It plays the role of
FIPS 199's system categorization without modelling a system: Gemara has no system
structure, only resources that scope selectors label. What it is checked against is
open (open question 9). Levels are defined by the organization, so a
scheme can follow FIPS 199, FINOS Common Cloud Controls or an internal standard. TLP
is only about who may see something, so it can supply only a confidentiality
baseline.

A policy that selects `tlp-red` requirements is judging the impact of its data, and
impact lives in the register. gemaraproj/gemara#636 calls this a circular dependency.
It goes away once the register is an input. The classification and its baseline
impact are outputs of the risk assessment. The policy's scope asset names the asset
class, which carries the classification, and lists `tlp-red` in its
`applicability`. A level applies because an in-scope asset carries it, so it needs
no justification (proposal 0008). The policy writes nothing back to the register,
and the register names no policy. The level is selected only in the requirement set,
as 0008 requires, so a classification does not name applicability groups.

The register doesn't say which level a classification calls for. The policy author
puts the level on the scope asset, and a reviewer checks it against the class's
classification. How to link the two is open (open question 9).

### UC2: Share a scenario

```
asset class ──relies on──► capabilities ◄──reach── threats
     ▲                                                │
     └─────── risk scenario: harms these asset classes, this way ◄── derived, or narrowed with `threats`
```

A threat stays what it is today: a vector reaching a capability. A **risk scenario**
adds what it harms: this threat, reaching this asset class, doing this kind of harm
(confidentiality, integrity or availability). Fraud is a loss of integrity: a false
invoice is a record that says the wrong thing. A risk names one kind of harm.
Ransomware that copies data and then encrypts it is two scenarios, extraction and
loss of availability, each rated on its own consequence.

An **asset class** is a primary asset in ISO/IEC 27005 terms: information or a
business process, such as customer records or the order process. Its supporting
assets are the Layer 2 capabilities it is reached through. Customer records in a
bucket and in a database stay one asset class. An asset class has a classification
and can name an owner role.

A risk doesn't have to list its threats. Its asset classes rely on capabilities, and
threats reach capabilities, so the asset classes already give every threat that
could harm them. This is the step gemaraproj/gemara#636 describes for finding the
vectors that target a capability. A risk that lists `threats` narrows the set:
"customer data extracted" and "customer data destroyed" sit on the same asset but
are different scenarios.

Derivation means a risk can widen without anyone editing it. Give an asset class a
new capability and every risk on that class that lists no threats gains the threats
reaching it. That is the point, since a new route shouldn't go unassessed, but the
risk was rated, and treated, before the change. A tool reports the threats a risk has
gained since the register version a policy references, so the register can rate it
again and review its treatment.

Because a scenario names an asset class, not a bucket, the pieces it is built from
can be shared. As gemaraproj/gemara#636 puts it, threats are shared and risks are
specific. An organization register holds the shared context:
classifications, asset classes, risk categories and risk criteria. It may rate
nothing. Each scoped register `extends` it, its one parent, uses its asset classes
and the shared threats, and lists and rates its own risks for its own scope
([UC5](#uc5-rate-the-inherent-risk-for-my-scope)).

A child register inherits context only: the parent's classifications, asset classes,
risk categories and risk criteria. It never inherits the parent's risks or
treatments, so a policy citing the child sees only the child's risks. Any reference
into the parent is an `#EntryMapping` that names the parent, such as a risk on the
parent's asset class, and a child may not redeclare a parent's id. A pipeline
resolving an id in a chain of registers then knows which register defines it.

### UC3: Give resources an asset class

```
scope asset: resources (uri, id, environment patterns) ──► resource in an EvaluationLog ──► asset class
             scope.out exclusion matches              ──► out of scope
             no asset matches                         ──► resource's own label (fallback)
             neither                                  ──► no asset class
```

Scope is a list of assets. Each asset names an asset class in the register, selects
the real resources that are its instances with a `resources` selector, and lists in
`applicability` the applicability groups it carries. An asset's `applicability` says
why a level is selected, not where it applies: a level any in-scope asset carries
binds every asset the policy governs, so assets at different levels go in different
policies (proposal 0008, Membership). Units, asset classes, capabilities and the old
resource rules leave `#Scope`. `scope.out` lists exclusions, each a `resources`
selector and the `reason`; an exclusion names no asset. Facts about an asset, such as
its dimensions and classification, belong to its asset class in the register.

The same scope serves the register. There it lists the assets the assessment covered,
and each asset's `asset-class` names one of the register's own classes, with the
register's own id as `reference-id`.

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
        uris: ["s3://store-prod-customers-sandbox*"]
      reason: Sandbox buckets hold synthetic records and are not governed by this policy.
```

"Every customer bucket in production" is one line, and a bucket created tomorrow is
covered without anyone adding it. The platform stays the list.

How matching works:

- A resource matches a selector when it matches every field the selector sets. A
  field matches when any of its patterns does. In `uris` and `ids`, `*` matches any
  run of characters, including `/`; nothing else is special. `environments` are
  exact.
- A resource can match several assets and then has several asset classes.
- If an exclusion in `scope.out` matches it, the resource is out of scope. The
  sandbox buckets above are out even though they match the asset's selector.
- If no asset matches, the resource's own `asset-classes` label is used. The
  policy's scope wins when both exist, because the policy decides its scope.
- If there is neither, the resource has no asset class. Its findings are rated by
  everything the failed control protects. That's right for a shared route such as a
  VPN gateway, and errs high, never low, for anything else.

### UC4: See what's in play

Starting from the asset classes in scope, a tool works out the rest. This follows the
analysis order in gemaraproj/gemara#636: assets, then the capabilities that reach
them, then the threats on those capabilities.

```
asset classes in scope ──► capabilities in play ──► threats in play ──► risks in play
                                                                              │
                                    candidate controls ◄──────────────────────┘ (controls mapping to those threats)
                                            │
                                            └──► compared with the policy's requirement set
```

1. **Asset classes in scope** are the classes of the policy's scope assets.
2. **Capabilities in play** are the ones those asset classes rely on. The
   capabilities exposing an asset come from its asset class.
3. **Threats in play** are the threats that reach those capabilities.
4. **Risks in play** are the register's risks whose asset classes are in scope, each
   with its threats (derived or narrowed).
5. **Baseline impact** of each risk is the highest criticality of its asset classes
   for its kind of harm.
6. **Candidate controls** map to a threat of a risk in play, within the level the
   requirement set selects. **Candidate guidance** is what those controls map to.

The register rates the risks and decides their treatment, and the policy's controls
carry the mitigations ([UC6](#uc6-mitigate-a-risk-and-set-a-target)). Likelihood is
the one input the catalogs can't give, because it depends on how exposed the
capability is in the assessed scope (open question 13).

Candidates are a **check, not the selection**. The policy's requirement set still
selects catalogs and entries, and stays the record of what was chosen, like a
statement of applicability (proposal 0008). A tool reports the difference: a
candidate the requirement set doesn't select, or a threat in play that no selected
control maps to (an uncontrolled weakness, see
[UC12](#uc12-see-weaknesses-before-anything-fails)). Selecting more than the candidates is
allowed. This keeps a `RiskCatalog` optional.

The same steps focus a setting on what matters. A product that serves public traffic
relies on internet-facing capabilities, so the threats on those, and the ingress and
egress controls that map to them, are what its requirement set should cover. The same
product with no public capability never brings those threats into play.

A policy with **no `RiskCatalog`**, such as one measuring OpenSSF best practices,
has no asset classes to start from, so it has no scope assets and none of these
steps apply. It still selects and weights requirements. Whether it may then select
a level that no asset carries is open question 11.

### Example: the store's risk register

The store keeps one register for the whole business: five classification levels, four
asset classes, two risk categories, five risks rated before any control, and the
treatment decided for each. Its
`scope` lists the assets that were assessed. A larger organization would
keep the context in an organization register and the risks in one scoped register per
scope that extends it.

<details>
<summary>store-risks RiskCatalog (YAML)</summary>

```yaml
metadata:
  id: store-risks
  type: RiskCatalog
  gemara-version: "1.1.0"
  version: "1.0.0"
  description: Risk register for an online store, with inherent ratings and treatments
  author:
    id: store-security
    name: Store Security Team
    type: Group
  mapping-references:
    - id: store-threats
      title: Store Threat Catalog
      version: "1.0.0"
    - id: store-capabilities
      title: Store Capability Catalog
      version: "1.0.0"
    - id: insurance-policy
      title: Cyber insurance policy
      version: "2026"

title: Online Store Risk Register

scope:
  assets:
    - id: customer-buckets
      asset-class:
        reference-id: store-risks
        entry-id: customer-records
      resources:
        uris: ["s3://store-prod-customers*"]
    - id: cdn-buckets
      asset-class:
        reference-id: store-risks
        entry-id: public-files
      resources:
        uris: ["s3://store-cdn-*"]
    - id: invoicing-share
      asset-class:
        reference-id: store-risks
        entry-id: invoice-records
      resources:
        ids: ["invoicing-share-*"]
    - id: orders-db
      asset-class:
        reference-id: store-risks
        entry-id: order-records
      resources:
        ids: ["orders-db-*"]
        environments: [production]

classifications:
  - id: public
    title: Public
    description: Meant for anyone to read.
    baseline-impact:
      confidentiality: Low
  - id: internal
    title: Internal
    description: For staff. Disclosure is embarrassing but not damaging.
    baseline-impact:
      confidentiality: Medium
  - id: restricted
    title: Restricted
    description: Business records such as invoices and bank details.
    baseline-impact:
      confidentiality: High
  - id: personal
    title: Personal data
    description: Personal data about customers, covered by GDPR.
    baseline-impact:
      confidentiality: High
  - id: sensitive-personal
    title: Sensitive personal data
    description: Special categories of personal data under GDPR Article 9.
    baseline-impact:
      confidentiality: Critical

asset-classes:
  - id: customer-records
    title: Customer records
    description: Exports and documents about customers.
    classification:
      reference-id: store-risks
      entry-id: personal
    owner:
      responsible: [privacy-owner]
      accountable: [privacy-owner]
    capabilities:
      - reference-id: store-capabilities
        entries:
          - entry-id: CAP-OBJECT-STORAGE
          - entry-id: CAP-VPN
          - entry-id: CAP-EMAIL
  - id: public-files
    title: Public files
    description: Product images and downloads served to anyone.
    classification:
      reference-id: store-risks
      entry-id: public
    capabilities:
      - reference-id: store-capabilities
        entries:
          - entry-id: CAP-OBJECT-STORAGE
  - id: invoice-records
    title: Invoice records
    description: Issued invoices, including the bank details customers pay to.
    classification:
      reference-id: store-risks
      entry-id: restricted
    owner:
      responsible: [fraud-owner]
      accountable: [fraud-owner]
    baseline-impact:
      confidentiality: High
      integrity: Critical
    capabilities:
      - reference-id: store-capabilities
        entries:
          - entry-id: CAP-VPN
          - entry-id: CAP-EMAIL
  - id: order-records
    title: Order records
    description: Orders that warehouse staff pick and ship.
    classification:
      reference-id: store-risks
      entry-id: internal
    baseline-impact:
      confidentiality: Medium
      integrity: High
    capabilities:
      - reference-id: store-capabilities
        entries:
          - entry-id: CAP-VPN

groups:
  - id: data-protection
    title: Data protection
    description: Disclosure of data the store holds.
    appetite: Minimal
    max-severity: Medium
  - id: fraud
    title: Fraud
    description: Changes to records that move money or goods to the wrong place.
    appetite: Low
    max-severity: Medium

stakeholders:
  parties:
    - id: dpo
      name: Data Protection Officer
      type: Human
    - id: finance
      name: Finance
      type: Group
    - id: insurer
      name: Cyber insurer
      type: Group
  roles:
    - id: privacy-owner
      title: Privacy risk owner
    - id: fraud-owner
      title: Fraud risk owner
  assignments:
    - role-id: privacy-owner
      party-ids: [dpo]
    - role-id: fraud-owner
      party-ids: [finance]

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
    scale: About 400,000 customer records
    reach:
      audience: Public
      containment: Uncontained
    likelihood: Likely
    severity: Critical
    method: Store 4x4 risk matrix
    rationale: >-
      Inherent risk, before any control. Stolen VPN credentials are common, nothing
      stops records leaving by email, and an intruder copying records would go
      unnoticed for weeks. Once copied, the records cannot be recalled, and GDPR
      Articles 33 and 34 would require notifying the authority and the customers.
    owner:
      responsible: [privacy-owner]
      accountable: [privacy-owner]
    threats:
      - reference-id: store-threats
        entries:
          - entry-id: TH-NETWORK-ACCESS
          - entry-id: TH-MISDIRECTED
  - id: RSK-OBJECT-READ
    title: Object storage read by an unauthorized party
    description: A bucket that allows public reads exposes whatever it holds.
    group:
      reference-id: store-risks
      entry-id: data-protection
    harm: Confidentiality
    asset-classes:
      - reference-id: store-risks
        entry-id: customer-records
      - reference-id: store-risks
        entry-id: public-files
    impact: High
    reach:
      audience: Public
      containment: Uncontained
    likelihood: Possible
    severity: High
    rationale: >-
      Rated for customer records, the worse of the two classes. A public customer
      bucket is found by scanners within hours.
    owner:
      responsible: [privacy-owner]
      accountable: [privacy-owner]
    threats:
      - reference-id: store-threats
        entries:
          - entry-id: TH-BUCKET-EXPOSED
  - id: RSK-FALSE-INVOICE
    title: False invoice created
    description: An attacker issues real-looking invoices that send payment to their own bank account.
    group:
      reference-id: store-risks
      entry-id: fraud
    harm: Integrity
    asset-classes:
      - reference-id: store-risks
        entry-id: invoice-records
    impact: Critical
    reach:
      audience: Public
      containment: Recoverable
    likelihood: Possible
    severity: Critical
    rationale: >-
      Customers pay a false invoice before anyone notices. Some money can be
      recovered through the bank, most cannot.
    owner:
      responsible: [fraud-owner]
      accountable: [fraud-owner]
    threats:
      - reference-id: store-threats
        entries:
          - entry-id: TH-NETWORK-ACCESS
  - id: RSK-FIN-EXTRACT
    title: Financial data extracted
    description: Someone with unauthorized access copies invoices and bank details.
    group:
      reference-id: store-risks
      entry-id: data-protection
    harm: Confidentiality
    asset-classes:
      - reference-id: store-risks
        entry-id: invoice-records
    impact: High
    likelihood: Possible
    severity: High
    rationale: The same VPN route reaches the invoicing file share.
    owner:
      responsible: [fraud-owner]
      accountable: [fraud-owner]
    threats:
      - reference-id: store-threats
        entries:
          - entry-id: TH-NETWORK-ACCESS
  - id: RSK-FRAUD-ORDER
    title: Fraudulent orders placed
    description: An attacker creates or changes orders so goods ship to them.
    group:
      reference-id: store-risks
      entry-id: fraud
    harm: Integrity
    asset-classes:
      - reference-id: store-risks
        entry-id: order-records
    impact: High
    likelihood: Possible
    severity: High
    rationale: >-
      Inherent risk: with no check, a changed order ships before anyone looks at
      it. The warehouse staff's check of unusual orders is a control, so it counts
      only where a policy selects it.
    owner:
      responsible: [fraud-owner]
      accountable: [fraud-owner]

treatments:
  mitigated:
    - id: MIT-PII-WEB
      risk: RSK-PII-EXTRACT
      description: Close the VPN and patching routes into the customer buckets.
    - id: MIT-OBJECT-CUSTOMERS
      risk: RSK-OBJECT-READ
      description: Keep customer buckets closed to public reads.
    - id: MIT-FRAUD-ORDER
      risk: RSK-FRAUD-ORDER
    - id: MIT-FALSE-INVOICE
      risk: RSK-FALSE-INVOICE
      description: Confirm every bank detail change before an invoice uses it.
    - id: MIT-FIN-EXTRACT
      risk: RSK-FIN-EXTRACT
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

</details>

What it shows:

- **Derived threats (UC2).** `RSK-FRAUD-ORDER` lists no threats. Order records rely
  only on the VPN, so its one threat is `TH-NETWORK-ACCESS`. The other risks narrow:
  customer records rely on storage, VPN and email, which four threats reach, and
  `RSK-PII-EXTRACT` is about two of them. `TH-BUCKET-WIPED` reaches customer records
  too, and no risk includes it ([UC12](#uc12-see-weaknesses-before-anything-fails) reports it
  as unassessed).
- **Criticality (UC1).** `restricted` sets no integrity baseline, but a changed bank
  account moves money, so the asset class raises integrity to Critical. That is the
  baseline impact of `RSK-FALSE-INVOICE`. Its confidentiality stays High, the same as
  its level.
- **Classification (UC1).** `personal` has a High confidentiality baseline. The
  website policy's customer bucket asset carries `tlp-red`, and its requirement set
  selects that level ([The website policy](#the-website-policy)). The register
  selects nothing and names no level; a reviewer checks the level against the
  classification.
- **High-water mark (UC1).** The website policy's scope holds customer records and
  order records, so its high-water mark is High for confidentiality and High for
  integrity. Availability is unrated, so a tool reports it unknown.
- **One scenario, two classes (UC2).** `RSK-OBJECT-READ` names customer records and
  public files, because the scenario is the same for both. It is rated once, for
  customer records, the worse of the two. The website policy scopes public files out.
- **Scope assets (UC3).** The register's scope lists the four assets it assessed,
  each of one of its own asset classes, named with its own id. A risk's asset classes
  and category, and an asset class's classification, are named the same way.
- **Inherent ratings (UC5).** Every rating counts no control. `RSK-FRAUD-ORDER`
  is Possible, not Unlikely: the warehouse staff's check of unusual orders lowers it
  only in a policy that selects that check.
- **Treatments (UC6 to UC8).** Each rated risk has a treatment decision. The register
  names no policy: the policies whose controls carry a mitigation name it.
- **Business units.** Each unit's policy lists the assets it governs, and its
  controls carry the register's mitigations for the risks on them.

A risk's `severity` is its inherent level of risk for the register's scope, before
any control. The register records the treatment decided; the policies whose controls
carry it select all those controls and state the residual they leave.

### UC5: Rate the inherent risk for my scope

```
RiskCatalog (the register)
risk ──► baseline impact (UC1)    ──► impact      (starts from baseline; lower needs a reason)
                                      + scale     (ten records or ten million)
                                      + reach     (who it reaches, can it be undone)
                                      + likelihood (exposure, vector)
                                      ──► severity: inherent risk  [method, evidence, rationale]
risk criteria (scales, matrix) ─────────────────► checks the combination
```

Impact starts from the classification's baseline. Two things only the assessed
scope knows adjust it:

- **Scale:** how much is at stake.
- **Reach:** who the harm reaches (internal, a known recipient, the public) and
  whether it can be contained or undone. An email of personal data sent to the wrong
  colleague can be recalled and may not need reporting. The same data in a public
  bucket can't. This proposal says "reach", not "exposure", because NIST IR 8286 and
  FAIR use exposure for the level of risk itself.

Whether `scale` and `reach` stay as fields or move into `rationale` is open (open
question 26).

**Likelihood** depends on how reachable the capability is and how common the vector
is. The register records the **inherent risk** for its scope: no control is counted,
including ones already running, and the rationale says what it assumed. Every
control that lowers the risk is selected in a policy and counts there, so a register
rating never depends on a policy's controls.

A rating is all or nothing. A risk that is identified but not yet analysed is listed
with no `impact`, `likelihood` or `severity`. Once any of the three is set, all three
and a `rationale` are required.

**Detection** is part of likelihood, not a separate rating. A control that catches
harm early lowers the chance it runs its course, or limits its impact. Like any
other control, a detective control counts in the target residual of the policy that
selects it, not in the register's rating. Neither ISO 31000 nor NIST SP 800-30 rates
detectability separately; detection bears on likelihood or impact. This departs from
gemaraproj/gemara#636, which asks for FMEA-style detectability as a third rating;
open question 18 leaves room for it.

Impact and level of risk sit on separate scales (`#Impact` and `#Severity`), as ISO
Guide 73 and NIST SP 800-30 keep consequence apart from risk. An organization's
**risk criteria**, recorded in the `RiskCatalog`, give the levels numeric values, the
matrix that combines them, and mappings from outside scores such as CVSS. A risk's
`method` could then point at them, and a tool could check the rating, once open
question 24 is settled.

### UC6: Mitigate a risk and set a target

```
register risk (inherent) ──► register mitigation ◄── mitigates ── Policy control selection
                                    ▲                             (own, or inherited and tied again)
Policy residual ── treatment ───────┘  target residual ──► within category tolerance? (a tool derives it)
       └── accepted-by (a role held by the risk's accountable owner), accepted (date)
```

The register decides to mitigate a risk. A mitigation lists no controls. The
controls that carry it are the policy control selections whose justification
`mitigates` names it (proposal 0008). That justification is the only link from a
control to the treatment it carries, so the two can't disagree. A tool reads the
controls of a mitigation from the policies that name it.

The policy selects **all** the controls for its scope, not only new ones. A control
that was running before the risk was rated is selected like any other, because the
register's rating counts none. A policy that `extends` another inherits its parent's
requirement set (proposal 0008), so it holds those controls. An inherited control
counts toward the child's target residual only when the child ties it to the
treatment with its own `mitigates` (proposal 0008, Extending a Policy). That covers
controls within one chain of policies. A
provider's or common control, run outside the policy's `extends` chain, is a
different case, and whether a policy can count one is open (open question 25).

The policy states the **target residual** its controls leave, in `residuals`: one
entry per register treatment it cites, naming the treatment. The register's
treatments carry no residual. Tolerance is ordinal: the risk category's
`max-severity` on the `#Severity` scale. A residual is within tolerance when its
severity is at most that, so a tool derives it and nobody records it.

The risk owner accepts the residual. ISO/IEC 27001:2022 6.1.3(f) has risk owners
approve the treatment plan and accept the residual risk. Each residual records who
accepted it, `accepted-by`, a role in the policy's stakeholders, and when,
`accepted`. Both are required. A tool checks that the role's holder is the risk's
accountable owner in the register. Stakeholder ids are local to each file, so how a
tool knows the two are the same person is open (open question 28); the example
matches them by party id. The policy author proposes the residual; the owner's
acceptance is what makes it the target. The register still names no policy, so
references keep running one way.

A risk may have several treatments, as the prototype allows: a mitigation, an
acceptance of what it leaves, and a share of the losses. Residual risk is what
remains after all of them (ISO Guide 73). How a tool picks one target for a risk
from several treatments or policies is open (open question 23): the residual on the
last treatment in the chain, or the highest residual. An acceptance that names a
mitigation in `target-id` refines that mitigation's residual, and the policy's
residual for it shouldn't be lower than the mitigation's. Whether one register
should allow several treatment kinds for one risk is open
(open question 23, combined treatments).

Residual risk is recorded twice, with evidence in between:

| When | Where | What |
|---|---|---|
| Plan | `Policy`, Layer 3 | Target residual for a register treatment |
| Evidence | Layers 3 to 6 | Weaknesses: untreated threats, unchecked or failed controls ([UC12](#uc12-see-weaknesses-before-anything-fails)) |
| Check | `AuditLog`, Layer 7 | Actual residual on an audit finding for the audited policy version and the audit's one target, naming the same register treatment (proposal 0013, [UC14](#uc14-record-the-actual-residual-of-a-policy-version)) |

### UC7: Accept within limits

```
register acceptance ──► authority (a role) ──► criteria: parameter + min / max / values ──► review date
     │                                              e.g. cvss-base-score, max 6.9
     ├──► justification (required)                         ▲
     └──► target-id (the mitigation whose remainder it covers)   Policy plan AP-PATCH names the criterion
```

The register records an acceptance with:

- a **justification**, which is required;
- the **authority** that accepted it, which is required: a stakeholder role, ideally
  the risk owner's or one above it, not an inline person;
- `target-id`, naming the mitigation whose remainder it covers, when it covers one;
- **criteria** that bound it, so "below CVSS 7.0" is checkable;
- a **review** date.

A criterion is `{id, parameter, min?, max?, values?, description?}`. It states at
least one bound: `min` and `max` are inclusive numeric bounds, as in a score range,
and `values` is an allowed set for a parameter that isn't a number. "Below CVSS 7.0"
is `max: 6.9`. The register holds only the bound. It names no policy, so the policy's
assessment plan that measures the criterion names it in `criteria`, and the link runs
from policy to register.

An acceptance carries no residual. The policy whose controls the acceptance refines
states the residual for it.

A policy that leaves out a control because of an acceptance excludes it and names
the acceptance in the exclusion's `accepts` (proposal 0008); `mitigates` names
mitigations only. That is tailoring down (NIST SP 800-53B): a planned acceptance, not
an exception (`Waived`).

A finding inside an acceptance's limits stays open and cites the acceptance; one
outside gets no cover ([UC11](#uc11-sort-findings-by-whats-at-stake) has the rule).

**An acceptance with no criteria never covers a control failure.** It accepts what
is left once the mitigation's controls work. A risk accepted with a control still
required is accepted with the control in place, not the risk of the control failing.
To accept some failures, as with low-scored vulnerabilities, the acceptance states
criteria and the control's plan names them.

### UC8: Share with another party

```
register risk ──► shared: party (a stakeholder), agreement (e.g. insurance policy), justification
```

The register's `shared` list records risks shared with an insurer, a provider or
another party. ISO 31000 calls this sharing; transfer by insurance or contract is one
form of it. Sharing moves part of the consequence, not the accountability: the risk
owner stays accountable, and a share has no residual of its own, so no policy states
one for it.

#### Avoid

```
register risk ──► avoided: justification (the activity ended, or the asset removed)
```

The register's `avoided` list records a risk avoided by ending the activity or
removing the asset that gives rise to it: `{id, risk, justification}`. It has no
residual. A tool checks that no in-scope asset still carries an asset class the
avoided risk harms. If the store closed a gift card service, the risk of gift card
fraud would be avoided:

```yaml
avoided:
  - id: AVD-GIFT-CARD-FRAUD
    risk: RSK-GIFT-CARD-FRAUD
    justification: The gift card service was closed and its records deleted, so no gift card can be issued or redeemed.
```

The register's scope then lists no gift card asset.

### UC9: Rate for a different deployment

```
organization register (context) ──► register A (scope: commercial): ratings, treatments ──► policy A: controls, residuals
                               └──► register B (scope: federal):    ratings, treatments ──► policy B: controls, residuals
```

An organization's sense of what its assets are worth is its classification scheme
and the impact values in its risk criteria. A deployment context that changes what
is at stake, such as a product often deployed in financial services or federal
settings, is assessed on its own: a second scoped register that extends the same
organization register, with scope assets selected by `environment`, rates the risks
for that setting and decides their treatment. A deployment that rates or treats a
risk differently uses its own register. A second policy cites it, and its
requirement set picks the controls it needs. The same control then matters more in
one than the other because the risks it mitigates rate differently. A policy can also
say how much each requirement matters with weights in its requirement set, which a
tool uses with a finding's degree to rank audit findings (proposals 0008 and 0013).

### Example: the store's register and policies

#### The register's treatments

The store register in [the register example](#example-the-stores-risk-register) rates the
risks and records the treatment decided for each:

```yaml
treatments:
  mitigated:
    - id: MIT-PII-WEB
      risk: RSK-PII-EXTRACT
      description: Close the VPN and patching routes into the customer buckets.
    - id: MIT-OBJECT-CUSTOMERS
      risk: RSK-OBJECT-READ
      description: Keep customer buckets closed to public reads.
    - id: MIT-FRAUD-ORDER
      risk: RSK-FRAUD-ORDER
    - id: MIT-FALSE-INVOICE
      risk: RSK-FALSE-INVOICE
      description: Confirm every bank detail change before an invoice uses it.
    - id: MIT-FIN-EXTRACT
      risk: RSK-FIN-EXTRACT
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

- **Mitigations (UC6).** No mitigation lists controls or a residual. The policies
  below carry them.
- **Acceptance (UC7).** `ACC-LOW-CVSS` covers what `MIT-PII-WEB` leaves, below CVSS
  7.0, with the privacy owner, who owns the risk, as the authority. Its criterion is
  a bound only. "Below 7.0" is `max: 6.9`, because the bound is inclusive.
- **Share (UC8).** `SHR-FALSE-INVOICE` has no residual. The insurer pays part of the
  loss if it happens.
- **One register, several policies.** The website and invoicing policies share this
  register. Neither treats a risk differently, so neither needs its own.

#### The website policy

Covers customer records and order records. Public files are out of scope:
publishing them is the point, so the policy does not govern them. The policy cites
the store register, which rates the risks and decides their treatment; the policy's
controls carry the mitigations, and it states the residual they leave.

<details>
<summary>store-website-policy Policy (YAML)</summary>

```yaml
metadata:
  id: store-website-policy
  type: Policy
  gemara-version: "1.1.0"
  version: "1.0.0"
  description: Policy for the customer website and its storage
  author:
    id: web-team
    name: Website Team
    type: Group
  mapping-references:
    - id: store-risks
      title: Online Store Risk Register
      version: "1.0.0"
    - id: store-controls
      title: Store Control Catalog
      version: "1.0.0"

title: Customer Website Policy

stakeholders:
  parties:
    - id: web-lead
      name: Website Lead
      type: Human
    - id: dpo
      name: Data Protection Officer
      type: Human
    - id: finance
      name: Finance
      type: Group
  roles:
    - id: system-owner
      title: System owner
    - id: privacy-owner
      title: Privacy risk owner
    - id: fraud-owner
      title: Fraud risk owner
  assignments:
    - role-id: system-owner
      party-ids: [web-lead]
    - role-id: privacy-owner
      party-ids: [dpo]
    - role-id: fraud-owner
      party-ids: [finance]

contacts:
  responsible: [system-owner]
  accountable: [privacy-owner]

scope:
  assets:
    - id: customer-buckets
      asset-class:
        reference-id: store-risks
        entry-id: customer-records
      resources:
        uris: ["s3://store-prod-customers*"]
      # customer records are classified personal, which the store handles at the red level
      applicability: [tlp-red]
    - id: orders-db
      asset-class:
        reference-id: store-risks
        entry-id: order-records
      resources:
        ids: ["orders-db-*"]
        environments: [production]
  out:
    - resources:
        uris: ["s3://store-cdn-*"]
      reason: Public files are published on purpose; this policy does not govern them.

requirements:
  controls:
    # the level an in-scope asset carries; it needs no justification
    - reference-id: store-controls
      applicability: [tlp-red]
    # the controls each mitigation relies on; one item per mitigation, because a
    # justification names one treatment (proposal 0008, open question 10)
    - reference-id: store-controls
      entries:
        - entry-id: CTL-VPN-MFA
          justification:
            text: MFA on every VPN login stops stolen passwords opening the network.
            mitigates:
              reference-id: store-risks
              entry-id: MIT-PII-WEB
        - entry-id: CTL-PATCH
          justification:
            text: Patching closes the known vulnerabilities an intruder would use.
            mitigates:
              reference-id: store-risks
              entry-id: MIT-PII-WEB
        - entry-id: CTL-BLOCK-PUBLIC-BUCKET
          justification:
            text: Blocking public access keeps customer buckets from being read.
            mitigates:
              reference-id: store-risks
              entry-id: MIT-OBJECT-CUSTOMERS
    - reference-id: store-controls
      entries:
        - entry-id: CTL-VPN-MFA
          justification:
            text: The fraudulent-order route depends on VPN access.
            mitigates:
              reference-id: store-risks
              entry-id: MIT-FRAUD-ORDER

residuals:
  - treatment:
      reference-id: store-risks
      entry-id: MIT-PII-WEB
    severity: Low
    likelihood: Unlikely
    rationale: >-
      With MFA on every VPN login, stolen passwords alone no longer open the
      network. Misdirected email has no control here; the owner judges it rare
      enough to leave at this level.
    accepted-by: privacy-owner
    accepted: "2026-12-01T00:00:00Z"
  - treatment:
      reference-id: store-risks
      entry-id: ACC-LOW-CVSS
    severity: Medium
    rationale: A month with a medium vulnerability behind MFA.
    accepted-by: privacy-owner
    accepted: "2026-12-01T00:00:00Z"
  - treatment:
      reference-id: store-risks
      entry-id: MIT-OBJECT-CUSTOMERS
    severity: Low
    rationale: Public access is blocked at the account level.
    accepted-by: privacy-owner
    accepted: "2026-12-01T00:00:00Z"
  - treatment:
      reference-id: store-risks
      entry-id: MIT-FRAUD-ORDER
    severity: Low
    rationale: MFA closes the route the scenario depends on.
    accepted-by: fraud-owner
    accepted: "2026-12-02T00:00:00Z"

adherence:
  evaluation-methods:
    - id: config-scan
      type: Intent
      mode: Automated
      description: Reads the VPN and storage configuration.
    - id: access-review
      type: Behavioral
      mode: Manual
      description: Samples real VPN logins from the last 30 days.
    - id: dependency-scan
      type: Behavioral
      mode: Automated
  assessment-plans:
    - id: AP-VPN-MFA
      reference-id: store-controls
      entry-id: CTL-VPN-MFA.01
      frequency: monthly
      # UC10: only the required method decides
      evaluation-methods:
        - id: config-scan
          type: Intent
          mode: Automated
        - id: access-review
          type: Behavioral
          mode: Manual
          required: true
    - id: AP-BLOCK-PUBLIC
      reference-id: store-controls
      entry-id: CTL-BLOCK-PUBLIC-BUCKET.01
      frequency: daily
      evaluation-methods:
        - id: config-scan
          type: Intent
          mode: Automated
    - id: AP-PATCH
      reference-id: store-controls
      entry-id: CTL-PATCH.01
      frequency: every release
      # this plan measures the register's acceptance bound below-high
      criteria:
        - reference-id: store-risks
          entry-id: below-high
      evaluation-methods:
        - id: dependency-scan
          type: Behavioral
          mode: Automated
      parameters:
        - id: cvss-base-score
          label: CVSS base score
          description: Highest CVSS v3.1 base score among open vulnerabilities.
  enforcement-methods:
    - id: release-gate
      type: Gate
      mode: Automated
    - id: vpn-login-gate
      type: Gate
      mode: Automated
  non-compliance: Releases with findings outside an accepted risk are held.
```

</details>

What it shows:

- **Scope assets (UC3).** Buckets and databases are selected by name pattern, so
  a customer bucket created next month is covered the day it exists. The public
  file buckets are excluded, with the reason.
- **Level from an asset (UC1).** The customer bucket asset carries
  `tlp-red`, so the first item selects that level with no justification. Its class
  is classified `personal` in the register. One level per scale, as proposal 0008
  requires: an earlier draft selected `tlp-amber` and `tlp-red` together. A level
  binds every asset the policy governs, so the red requirements bind the orders
  database too, though its class is `internal`. That is stricter than the orders
  database needs, which is allowed. To hold the orders database to
  less, the store would govern it in a policy of its own.
- **Controls carry mitigations (UC6).** No mitigation lists controls. The second and
  third items name each control with a justification whose `mitigates` names the
  register mitigation it carries. `CTL-VPN-MFA` serves two mitigations, so it is named
  twice, once per item, because a justification names one treatment. That is a
  workaround, not the intended shape: proposal 0008, open question 10, asks whether
  one requirement can carry two reasons.
- **Rating in the register (UC5).** `RSK-PII-EXTRACT` is Critical in the register:
  400,000 records, rated before any control. The policy's residual for
  `MIT-PII-WEB` brings it to Low with MFA and patching, both selected here.
- **Scoped out (UC5).** `RSK-OBJECT-READ` names public files too, but this policy
  doesn't govern them. Nothing is accepted, because reading a public file harms
  nothing.
- **Detection (UC5).** `RSK-FRAUD-ORDER` is Possible in the register, with no
  control counted. The warehouse staff's check of unusual orders would lower it only
  in a policy that selects it; this policy doesn't govern the warehouse, and its
  residual relies on MFA alone.
- **Residuals (UC6, UC7).** One residual per register treatment the policy cites.
  The policy's target for `RSK-PII-EXTRACT` is Medium under either rule in open
  question 23: the acceptance is the last treatment in the chain, and Medium is the
  higher of its two residuals. Both are within
  the data protection category's `max-severity` of Medium, which a tool derives.
- **Accepted by the owner (UC6).** Each residual names the role that accepted it and
  the date. `privacy-owner` is held by `dpo`, the party the register assigns to the
  accountable owner of `RSK-PII-EXTRACT` and `RSK-OBJECT-READ`; `fraud-owner` is held
  by `finance`, which owns `RSK-FRAUD-ORDER`. The example relies on both files
  declaring the same party ids (open question 28).
- **A plan names a criterion (UC7).** `AP-PATCH` measures `cvss-base-score` and names
  the register's `below-high` in `criteria`. The register names no policy.
- **Two evaluators (UC10).** The VPN plan names a config scan and a required
  access review. Only the required method decides, so the access review settles the
  result. The strategy that says so has no home yet
  ([UC10](#uc10-settle-disagreeing-logs)).

#### The invoicing policy

Covers invoice records. Shorter, and shows the controls of a shared risk and an
unchecked control.

<details>
<summary>store-invoicing-policy Policy (YAML)</summary>

```yaml
metadata:
  id: store-invoicing-policy
  type: Policy
  gemara-version: "1.1.0"
  version: "1.0.0"
  description: Policy for the invoicing division
  author:
    id: finance
    name: Finance
    type: Group
  mapping-references:
    - id: store-risks
      title: Online Store Risk Register
      version: "1.0.0"
    - id: store-controls
      title: Store Control Catalog
      version: "1.0.0"

title: Invoicing Policy

stakeholders:
  parties:
    - id: finance
      name: Finance
      type: Group
  roles:
    - id: fraud-owner
      title: Fraud risk owner
  assignments:
    - role-id: fraud-owner
      party-ids: [finance]

contacts:
  responsible: [fraud-owner]
  accountable: [fraud-owner]

scope:
  assets:
    - id: invoicing-share
      asset-class:
        reference-id: store-risks
        entry-id: invoice-records
      resources:
        ids: ["invoicing-share-*"]
      # invoice records are classified restricted, which the store handles at the amber level
      applicability: [tlp-amber]

requirements:
  controls:
    - reference-id: store-controls
      applicability: [tlp-amber]
    - reference-id: store-controls
      entries:
        - entry-id: CTL-VPN-MFA
          justification:
            text: MFA closes the VPN route a false invoice starts from.
            mitigates:
              reference-id: store-risks
              entry-id: MIT-FALSE-INVOICE
        - entry-id: CTL-BANK-CHANGE-CALLBACK
          justification:
            text: A call back to a known number catches a changed bank detail.
            mitigates:
              reference-id: store-risks
              entry-id: MIT-FALSE-INVOICE
    - reference-id: store-controls
      entries:
        - entry-id: CTL-VPN-MFA
          justification:
            text: MFA closes the route to the invoicing file share.
            mitigates:
              reference-id: store-risks
              entry-id: MIT-FIN-EXTRACT

residuals:
  - treatment:
      reference-id: store-risks
      entry-id: MIT-FALSE-INVOICE
    severity: Medium
    rationale: Bank detail changes need a call back to a known number.
    accepted-by: fraud-owner
    accepted: "2026-12-02T00:00:00Z"
  - treatment:
      reference-id: store-risks
      entry-id: MIT-FIN-EXTRACT
    severity: Low
    rationale: MFA closes the route.
    accepted-by: fraud-owner
    accepted: "2026-12-02T00:00:00Z"

adherence:
  assessment-plans:
    - id: AP-VPN-MFA
      reference-id: store-controls
      entry-id: CTL-VPN-MFA.01
      frequency: monthly
      evaluation-methods:
        - id: access-review
          type: Behavioral
          mode: Manual
          required: true
  non-compliance: Invoicing access is suspended for accounts without MFA.
```

</details>

- **Share (UC8).** The register shares `RSK-FALSE-INVOICE` with the insurer, and the
  policy states no residual for the share. The target for `RSK-FALSE-INVOICE` is the
  mitigation's Medium, accepted by the fraud owner.
- **Unverified control (UC12).** `CTL-BANK-CHANGE-CALLBACK` is selected for
  `MIT-FALSE-INVOICE` with no assessment plan. A tool can say so from this file
  alone.
- **Other units.** Warehouse management has no personal data or invoices. Its own
  policy would list the order records asset, carry `MIT-FRAUD-ORDER`, and select the
  warehouse staff's order check, which the store's control catalog would need to
  list for that check to count.

#### Two more cases

- A bucket of cat photos is an asset class classified `public` or `internal`. A
  failed public-access check on it sorts low with no special rule, as long as its
  class has a risk of its own or the policy scopes it out (open question 8).
- Customer data emailed to the wrong colleague and the same data in a public bucket
  share a classification and baseline. They differ in reach: rated as a risk of its
  own, the email has `audience: Internal` and `containment: Contained`, and a lower
  severity. Whether it must be reported to the authority turns on exactly those
  facts. Whether `reach` stays a field is open question 26.

### UC10: Settle disagreeing logs

```
EvaluationLog (config scan)   ──┐
EvaluationLog (access review) ──┼──► plan's conflict-resolution rule ──► validated finding
EvaluationLog (…)             ──┘        (no home yet)                    deciding log + every source + strategy
```

An evaluation log is one evaluator's opinion about one target. A config scan reads
what a system is set to do; a sampled review checks what actually happened. Both can
be right about what they saw and still disagree.

Conflict-resolution strategies on the assessment plan, once proposed and not adopted,
would let the `Policy` say in advance which result wins, with a method rank: the
highest-ranked method, agreement among required methods, the most recent, or a
person. Missing evidence resolves to "Needs Review", never to a pass. The strategy
needs a home (open question 29).
gemaraproj/gemara#485 has each log name its method, which the rank-based strategies
need.

This proposal adds the result: one **validated finding** per requirement and target. It
cites the log that decided it, lists every log considered, including the overruled
ones, and names the strategy. Keeping the overruled logs matters, because a rule that
turns conflicts into "Needs Review" can hide a real failure.

### UC11: Sort findings by what's at stake

```
validated finding ──► resource ──► asset classes (UC3 scope assets)
        │                                │
        └──► failed control ──► register mitigations its selections name ──► register risks on those asset classes
                                                                        │
                                       highest inherent severity = risk bound
                                       acceptance covers it?  ──► policy residual for the acceptance replaces the bound
                                       base severity (e.g. CVSS) ──► the lower of the two
                                                                        │
                                                                        ▼
                                                            risk-adjusted severity
```

A failed finding gets a **risk-adjusted severity**: how bad the flaw is in general,
capped by how much risk it reopens where it was found. The same failed public-access
check is High on a bucket of customer records and isn't a finding at all on a bucket
the policy scopes out. A partly enforced VPN control is Critical because of
everything the VPN reaches.

A finding can carry a **base severity**, the flaw's severity with no context, such as
a CVSS score mapped through a score mapping in the risk criteria
([Risk criteria](#risk-criteria-riskcatalogcue)). Most control failures have none.

For a finding on a resource, against a control, under a policy:

1. Give the resource its asset classes ([UC3](#uc3-give-resources-an-asset-class)).
   If a `scope.out` exclusion matches it, it isn't a finding under this policy.
2. Find the risks the control's mitigations treat: the register mitigations named in
   `mitigates` by the justifications on the control's selections, and the register
   risks those mitigations treat. Keep the risks with a threat the control maps to; a
   control with no threat mappings keeps them all.
3. If the resource has asset classes, keep the risks that name one of them. If it
   has none, keep them all: a VPN gateway is rated by everything it reaches.
4. The **risk bound** is the highest inherent severity left. The register's rating
   counts no control, so a failed control returns a risk to at most that rating,
   never above it. Unrated risks among them are open question 29 (unrated risks in the bound).
5. If an **acceptance covers** the finding, the finding stays open, cites it, and the
   policy's residual for the acceptance replaces the bound. An acceptance covers it
   only when:
   - it accepts one of those risks;
   - the plan the finding came from names at least one of its criteria, and all its
     criteria hold (no criteria means no cover, see
     [UC7](#uc7-accept-within-limits));
   - the method that decided the finding isn't `required: true`. A required check
     must pass; its failure is never accepted.

   Whether an acceptance also narrows to some of the register's assets is open
   (open question 8).
6. The **risk-adjusted severity** is the bound, or the lower of the bound and the
   base severity when there is one. A minor flaw on a critical asset is still minor.
7. If no rated risk is left after step 3, or the run had no policy at all, there is
   no risk-adjusted severity. The finding shows its base severity, if any (principle
   4).

The finding records the result, the base severity, and the register risk and
acceptance it came from, so anyone can retrace it. A finding that touches several
risks counts once, at its highest severity.

Taking the lower of the two is a default. Some vulnerability programs raise a
low-scored flaw on a critical asset instead; open question 29 (combining base severity
and risk) asks whether that should be part of an organization's risk criteria. CVSS environmental metrics do the
same job for vulnerabilities alone.

### UC12: See weaknesses before anything fails

```
Policy + catalogs ──► threat in play with no risk          ──► Unassessed
                 ──► risk threat no listed control maps to ──► Uncontrolled
                 ──► listed control with no plan or no log ──► Unverified
validated findings ──► failed                              ──► Failed
                   ──► passed                              ──► Controlled
```

A weakness is a gap a threat can get through. ISO/IEC 27000 calls it a vulnerability
"of an asset or control"; NIST SP 800-30 includes weaknesses in procedures and
controls, not just software; FedRAMP tracks failed findings as weaknesses.

Under a policy, each threat in play is in one of five states:

| State | What shows it | Is there a finding? |
|---|---|---|
| **Unassessed** | The threat reaches a capability in play, but no risk includes it | No; nobody has asked what it would harm |
| **Uncontrolled** | No control the requirement set ties to the risk's mitigation maps to it, and no acceptance or share covers it | No, and there never can be |
| **Unverified** | A control is listed, but no plan covers it, or no log was produced this period | No; the missing log is the signal |
| **Failed** | A validated finding failed | Yes; the finding is the weakness |
| **Controlled** | A validated finding passed | Yes, a pass |

The first three never show up in an evaluation, which is why they matter. They come
from walking the artifacts: a risk's threats, the controls the requirement set ties
to its mitigation, and those controls' existing `threats` mappings. Unassessed
threats are found from the capabilities of the asset classes in scope. None of this
needs a schema change beyond `mitigates` on control justifications
([UC6](#uc6-mitigate-a-risk-and-set-a-target), proposal 0008).

A failed finding can name a CWE where one applies, such as a flaw a dependency
scanner reports. Most control failures don't have one: an MFA gap is a weakness with
no CWE.

### UC13: Group evidence gaps

"Needs Review" results aren't findings. Most are evidence gaps, such as a missing
permission or a collector that didn't run, and fixing one permission often clears
many of them. They are grouped by cause and sent to whoever can fix the cause, not
counted as failures. Today the cause is only in free text; open question 29 (evidence
gap causes) asks for reason codes.

### UC14: Record the actual residual of a Policy version

```
Policy vN target residual (names a treatment) ───────┐
weaknesses for the period ────────────────────────────┼──► auditor ──► AuditFinding.residual: the same treatment,
validated findings ───────────────────────────────────┘                target-residual, actual, rationale
```

The target residual ([UC6](#uc6-mitigate-a-risk-and-set-a-target)) assumes the
selected controls work. Weaknesses show where that assumption is untested or wrong.
At the end of a period an auditor of policy vN reads them and records the actual
residual, what actually remains, against vN's target, on a finding about the risk
(proposal 0013). It names the register treatment vN's residual names. The target is
a claim about planned controls; the actual residual checks whether they were live.
Proposal 0013 defines the `AuditLog` and its findings; this proposal says what the
residual on them means. The difference is what the audit reports. Gemara doesn't
compute residual from control results (principle 3).

An `AuditLog` judges one target (`#Log.target`) against one policy version, so the
actual residual is per target. A view of the whole policy is a roll-up a tool makes
over its per-target audits; the schema adds nothing for it. Two tool rules go with
it. An audit's target falls within the policy's scope. And for each target the
policy governs, and each target residual the version states whose risk names an asset
class the target is an instance of, there is an actual residual on a finding, or a
tool reports the pair unassessed, never at target. Governed targets are the resources
the policy's scope selectors match and no `scope.out` exclusion matches. A tool learns
them from outside Gemara, from an inventory or from the targets of evaluation and
enforcement logs; Gemara's part is the scope selectors that label those resources
with asset classes.

No finding carries a severity: proposal 0013 removes it from the shared finding core
in gemaraproj/gemara#626. An audit finding about a control states how far the control
fell short (its degree) and copies the requirement's weight from the audited policy
(proposals 0008 and 0013); there is no band. Ranking findings by weight and degree is
a tool view. An enforcement finding uses `degree` too. Where UC11's risk-adjusted
severity is recorded is open (open question 29).

The actual residual of vN feeds the next version of the policy, vN+1: its controls,
its plans and the residual the owner accepts. Control results in an audit never
change the register's ratings. Those are inherent and count no control, so control
results have nothing to change there. An audit can also judge the assessment itself:
one that finds a missed threat, an unassessed asset or misapplied criteria prompts a
reassessment, and the ratings change only through that new assessment. Treatment
decisions are separate. The risk owner can revisit a treatment at any time, including
after an audit, in a new register version. Whether that version may cite the audit is
open (open question 5).

### Example: evaluation, enforcement and audit

#### Layer 4 and 5: resources and evaluation

Three activities are where the store's treatments take effect: releasing the
website, logging in to the VPN, and issuing invoices. Layer 4 is unchanged. The
resources are now concrete (`bucket-prod-customers`, `bucket-cdn-images`,
`vpn-gateway-prod`, `storefront`); they didn't exist when the catalog was written,
and it doesn't need to know them.

The day's results:

| Log | Target (asset class) | Requirement | Result |
|---|---|---|---|
| Storage scan | `bucket-prod-customers` (customer records) | `CTL-BLOCK-PUBLIC-BUCKET.01` | Passed |
| Storage scan | `bucket-cdn-images` (public files) | `CTL-BLOCK-PUBLIC-BUCKET.01` | Failed |
| VPN config scan | `vpn-gateway-prod` (none) | `CTL-VPN-MFA.01` | Passed |
| VPN access review | `vpn-gateway-prod` (none) | `CTL-VPN-MFA.01` | Failed |
| Dependency scan | `storefront` | `CTL-PATCH.01` | Failed: one vulnerability, CVSS 6.5 |
| Invoicing access review | `vpn-gateway-prod`, invoicing profile | `CTL-VPN-MFA.01` | Needs Review: no read access to the login records |

Nothing in the logs is new. Both ran under the website policy's plans, so under
proposal 0008 they would also record the selection applied; its shape is 0008's, so
the sketches leave it out. The images bucket carries its `uri`, which the website
policy's `scope.out` exclusion matches. The gateway matches no scope asset and has
no label, so it has no asset class; it is a route to everything else.

<details>
<summary>Images bucket storage scan (YAML)</summary>

```yaml
metadata:
  id: eval-bucket-cdn-images-2026-12-05
  type: EvaluationLog
  gemara-version: "1.1.0"
  date: "2026-12-05T06:00:00Z"
  description: Daily storage configuration scan
  author:
    id: config-scanner
    name: Storage config scanner
    type: Software
  mapping-references:
    - id: store-controls
      title: Store Control Catalog
      version: "1.0.0"
    - id: store-risks
      title: Online Store Risk Register
      version: "1.0.0"
    - id: store-website-policy
      title: Customer Website Policy
      version: "1.0.0"

target:
  id: bucket-cdn-images
  name: bucket-cdn-images
  type: Software
  environment: production
  uri: s3://store-cdn-images

result: Failed
evaluations:
  - name: Block public bucket access
    result: Failed
    message: The bucket allows public reads.
    control:
      reference-id: store-controls
      entry-id: CTL-BLOCK-PUBLIC-BUCKET
    assessment-logs:
      - requirement:
          reference-id: store-controls
          entry-id: CTL-BLOCK-PUBLIC-BUCKET.01
        plan:
          reference-id: store-website-policy
          entry-id: AP-BLOCK-PUBLIC
        description: Read the bucket's public access settings.
        result: Failed
        message: Block public access is off.
        applicability: [tlp-amber, tlp-red]
        steps: [read-public-access-block]
        start: "2026-12-05T06:00:00Z"
```

</details>

<details>
<summary>VPN access review (YAML)</summary>

```yaml
metadata:
  id: eval-vpn-access-review-2026-12
  type: EvaluationLog
  gemara-version: "1.1.0"
  date: "2026-12-04T15:00:00Z"
  description: Monthly sample of VPN logins
  author:
    id: secops
    name: Security Operations
    type: Group
  mapping-references:
    - id: store-controls
      title: Store Control Catalog
      version: "1.0.0"
    - id: store-website-policy
      title: Customer Website Policy
      version: "1.0.0"
    - id: vpn-logs
      title: VPN gateway login records
      version: "2026-11"

target:
  id: vpn-gateway-prod
  name: Production VPN gateway
  type: Software
  environment: production

result: Failed
evaluations:
  - name: MFA on VPN access
    result: Failed
    message: Three of 200 sampled logins used a password only.
    control:
      reference-id: store-controls
      entry-id: CTL-VPN-MFA
    assessment-logs:
      - requirement:
          reference-id: store-controls
          entry-id: CTL-VPN-MFA.01
        plan:
          reference-id: store-website-policy
          entry-id: AP-VPN-MFA
        description: Sample 200 logins from the last 30 days and check each for an MFA event.
        result: Failed
        message: Two legacy service accounts log in without MFA through an old gateway profile.
        applicability: [tlp-amber, tlp-red]
        steps: [draw-sample, match-mfa-events]
        start: "2026-12-04T13:00:00Z"
        confidence-level: High
        evidence:
          - id: login-sample
            type: Login sample
            collected-at: "2026-12-04T13:05:00Z"
            source:
              reference-id: vpn-logs
              coordinate: sample-2026-12.csv
```

</details>

An evaluator that already knows a resource's class can write it on the target, used
only when no scope asset matches:

```yaml
target:
  id: orders-db-replica
  name: orders-db-replica
  type: Software
  asset-classes:
    - reference-id: store-risks
      entry-id: order-records
```

#### Validated findings and severity

**UC10.** For `CTL-VPN-MFA.01` the finding records the strategy `unanimous` in
`resolution`, and only the access review is required, so its `Failed` decides. The
finding cites the access review and lists the config scan as overruled. The
disagreement is itself useful: the gateway is configured for MFA, yet some accounts
skip it, which points at the old profile.

**UC11.** The findings, sorted:

| Finding | Severity | Why |
|---|---|---|
| MFA partly enforced on `vpn-gateway-prod` | Critical | `CTL-VPN-MFA` is selected for `MIT-PII-WEB` and `MIT-FRAUD-ORDER`, which treat `RSK-PII-EXTRACT` and `RSK-FRAUD-ORDER`. The gateway has no asset class, so both count; the higher is `RSK-PII-EXTRACT` at Critical. No base severity: an MFA gap has no CVSS. |
| Vulnerability on `storefront` | Medium, accepted | `CTL-PATCH` carries `MIT-PII-WEB`, which treats `RSK-PII-EXTRACT` (Critical). `AP-PATCH` names `ACC-LOW-CVSS`'s criterion, and 6.5 is at most 6.9, so the acceptance covers the finding; the policy's residual for it, Medium, replaces the bound. Base severity Medium; the lower is Medium. CWE-1395. |
| Public access on `bucket-cdn-images` | Not a finding | Its uri matches the website policy's `scope.out` exclusion. |

Had `bucket-prod-customers` failed the same check, the customer bucket asset would
select `RSK-OBJECT-READ` and the finding would be High, with no acceptance to
cover it. Same control, same result, different answer, because of what the bucket
holds.

**UC13.** The invoicing review isn't a finding. It's an evidence gap with one cause
(a missing permission) and goes to whoever can grant it.

#### Weaknesses

**UC12.** The store has five weaknesses, and only one is a failed finding:

| Weakness | State | How it shows up |
|---|---|---|
| `TH-BUCKET-WIPED` on customer records | Unassessed | It reaches object storage, which customer records rely on, and no risk names it. Nobody has rated losing the customer buckets. |
| `TH-MISDIRECTED` on customer records | Uncontrolled | `RSK-PII-EXTRACT` includes it, and no control selected for `MIT-PII-WEB` maps to it. No evaluation will ever report it. |
| `CTL-BANK-CHANGE-CALLBACK` | Unverified | Selected for `MIT-FALSE-INVOICE`, with no assessment plan. |
| `CTL-VPN-MFA` under the invoicing policy | Unverified | The plan exists, but this period's review couldn't read the records. |
| `CTL-VPN-MFA` on `vpn-gateway-prod` | Failed | The validated finding. A configuration gap, no CWE. |

The storefront vulnerability is failed too, but it's inside an acceptance: a known,
accepted weakness rather than a gap in the plan. The website policy's target for
`RSK-PII-EXTRACT` assumes MFA and patching cover the scenario, but the scenario also
includes misdirected email, which nothing treats.

#### Layer 6: enforcement

The release gate and the VPN login gate act on the findings. The sketch uses the
`EnforcementLog` shape from gemaraproj/gemara#626 plus the fields added here.

<details>
<summary>Enforcement actions (YAML)</summary>

```yaml
actions:
  - id: ACT-RELEASE-2026-12-05
    effect: None
    method:
      reference-id: store-website-policy
      entry-id: release-gate
    start: "2026-12-05T09:00:00Z"
    steps: [check-findings, allow-release]
    justification:
      findings:
        - id: FIND-STOREFRONT-CVE
          description: One open vulnerability with CVSS 6.5 in a storefront dependency.
          base-severity: Medium
          # risk-adjusted severity Medium (UC11); where it is recorded is open question 29
          disposition: Open
          control:
            reference-id: store-controls
            entry-id: CTL-PATCH
          log:
            reference-id: eval-storefront-deps
          assessment:
            reference-id: store-risks
            entry-id: RSK-PII-EXTRACT
          acceptance:
            reference-id: store-risks
            entry-id: ACC-LOW-CVSS
          parameters:
            cvss-base-score: "6.5"
          weaknesses:
            - reference-id: cwe
              entries:
                - entry-id: CWE-1395
  - id: ACT-VPN-MFA-2026-12-05
    effect: Blocked
    method:
      reference-id: store-website-policy
      entry-id: vpn-login-gate
    start: "2026-12-05T10:00:00Z"
    steps: [disable-legacy-profile]
    justification:
      findings:
        - id: FIND-VPN-MFA
          description: Two legacy service accounts log in without MFA.
          # risk-adjusted severity Critical (UC11); where it is recorded is open question 29
          disposition: Open
          control:
            reference-id: store-controls
            entry-id: CTL-VPN-MFA
          log:
            reference-id: eval-vpn-access-review-2026-12
          sources:
            - reference-id: eval-vpn-access-review-2026-12
            - reference-id: eval-vpn-config-scan-2026-12
          resolution: unanimous
          assessment:
            reference-id: store-risks
            entry-id: RSK-PII-EXTRACT
```

</details>

The release goes ahead and the vulnerability finding stays `Open`: it is covered by a
planned acceptance, not an exception (`Waived`). The old gateway
profile is disabled, which blocks password-only logins; that finding stays open too,
until the service accounts move to MFA. A block prevents harm without fixing
anything, as gemaraproj/gemara#626 describes.

The release gate's action has no effect, an open finding and no exception. As #626
documents `#Effect` today, that reads as a shadow gate. It isn't one, because the
finding cites a planned acceptance. `#Effect`'s documentation needs that fourth case.

#### Layer 7: audit

**UC14.** At the end of the quarter, the auditor audits the targets the website
policy governs against version 1.0.0 and records actual residuals against its target
residuals, on findings (proposal 0013). An `AuditLog` is formed against one policy and
one target, so the excerpts below come from two audits, of a customer bucket and of
the orders database, and the invoicing gap goes in the invoicing policy's audits.
Under the coverage rule the customer bucket's log owes actuals for MIT-PII-WEB,
ACC-LOW-CVSS and MIT-OBJECT-CUSTOMERS, and the orders database's for MIT-FRAUD-ORDER.
The logs record them all; the excerpts show only the findings this example needs. A
control on a route with no asset class, such as the VPN gateway, is judged in the
audit of each target it reaches, so `AUD-VPN-MFA` appears in both; whether such a
control can be planned once is open
question 25.

<details>
<summary>Audit findings (YAML)</summary>

```yaml
# the audit of one customer bucket, which the customer-buckets scope asset selects
target:
  id: bucket-prod-customers
  name: bucket-prod-customers
  type: Software
  uri: s3://store-prod-customers
  environment: production
findings:
  - id: AUD-VPN-MFA
    status: Not Compliant
    description: >-
      Two legacy service accounts logged in with a password alone for at least 30
      days, through an old gateway profile.
    control:
      reference-id: store-controls
      entry-id: CTL-VPN-MFA
    # the website policy sets no weights, so the finding has a degree only
    degree: Moderate
    recommendations:
      - text: Move the service accounts to workload identity and remove the old profile.
        required: true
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
      likelihood: Possible
      rationale: >-
        Possible likelihood with High impact for the period. Above the data
        protection category's tolerance of Medium.
---
# the audit of the orders database, which the orders-db scope asset selects; its own
# finding on CTL-VPN-MFA matches the one above and is left out
target:
  id: orders-db-primary
  name: orders-db-primary
  type: Software
  environment: production
findings:
  - id: AUD-FRAUD-RESIDUAL
    # which status a risk finding takes is open in proposal 0013
    status: Compliant
    description: The same gap reaches order records. Warehouse checks caught nothing unusual.
    risk:
      reference-id: store-risks
      entry-id: RSK-FRAUD-ORDER
    residual:
      treatment:
        reference-id: store-risks
        entry-id: MIT-FRAUD-ORDER
      target-residual: Low
      actual: Medium
      rationale: >-
        MFA is partly enforced, so the route is open for two accounts. Warehouse
        checks are no control this policy selects, so they don't lower it.
```

</details>

The customer data target is Medium, not Low: the acceptance refines the mitigation,
and Medium is the target under either rule [UC6](#uc6-mitigate-a-risk-and-set-a-target) weighs for one target per risk
(open question 23). The
residual's `treatment` names the register's acceptance, as the policy's residual
does. The actual is High:
for at least 30 days two service accounts could reach customer buckets with a
password, and misdirected email has no control. The CVSS acceptance held, and the
vulnerability was patched before the review date, which goes in the summary. What
`status` means on a finding about a risk is open in proposal 0013.
`AUD-FRAUD-RESIDUAL` is `Compliant` with its actual above its target, so the status
is not a pass on the residual. Its actual counts only controls the policy selects:
the warehouse staff's check isn't one, so it lowers nothing. Neither finding changes
a register rating. Both feed the next version of the website policy, and the privacy
owner may revisit the treatment of `RSK-PII-EXTRACT` in the next register version.

### What tools work out

Following principle 6, these are documented on the website next to the layer
descriptions, with a reference implementation in the SDKs.

| Rule | Use cases | Inputs |
|---|---|---|
| A risk's threats: every threat reaching its asset classes' capabilities, or the ones it narrows to | UC1–UC4 | `RiskCatalog`, `CapabilityCatalog`, `ThreatCatalog` |
| A risk's baseline impact: the highest criticality of its asset classes for its kind of harm | UC1–UC4 | `RiskCatalog` |
| An asset class never lowers the baseline of a parent register's classification (against its own register's classification, CUE checks it) | UC1–UC4 | `RiskCatalog`, its parent |
| A resource's asset classes: the scope assets whose `resources` selector it matches, unless a `scope.out` exclusion matches it, then the resource's own label | UC1–UC4 | `Policy` or `RiskCatalog`, `EvaluationLog` |
| Candidate controls and guidance, and a requirement set that misses them | UC1–UC4 | `Policy`, all catalogs |
| The scope's high-water mark: per kind of harm, the highest criticality among the asset classes in a policy's scope | UC1–UC4 | `Policy`, `RiskCatalog` |
| A reference into a parent register names an entry the parent declares, and a child redeclares no parent id | UC1–UC4 | `RiskCatalog`, its parent |
| The controls of a mitigation: the policy control selections whose justification `mitigates` names it | UC5–UC9 | `Policy`, `RiskCatalog` |
| A treatment a policy cites exists and is the right kind: a residual names a mitigation or an acceptance, a justification's `mitigates` a mitigation, and an exclusion's `accepts` an acceptance | UC5–UC9 | `Policy`, `RiskCatalog` |
| No in-scope asset carries an asset class that an avoided risk harms | UC5–UC9 | `RiskCatalog` |
| A residual is within tolerance: its severity is at most its risk category's `max-severity` | UC5–UC9 | `Policy`, `RiskCatalog` |
| A residual's `accepted-by` role is held by the register risk's accountable owner; how a tool matches the holder across files is open (open question 28) | UC5–UC9 | `Policy`, `RiskCatalog` |
| Aliases in different files are matched by the referenced artifact's `metadata.id` and `version`, not by the alias string | UC5–UC9 | `Policy`, `RiskCatalog` |
| An audit's target falls within its policy's scope | UC10–UC14 | `AuditLog`, `Policy` |
| Coverage: for each target the audited policy version governs, and each target residual it states whose risk names an asset class the target is an instance of, an actual residual on a finding, or the pair reported unassessed. Governed targets are the resources the policy's scope selectors match and no `scope.out` exclusion matches, learned from an inventory or from the targets of evaluation and enforcement logs | UC10–UC14 | `AuditLog`s, `Policy`, inventory or logs |
| A policy-level view of the actual residual: a roll-up over the per-target audits of one policy version | UC10–UC14 | `AuditLog`s, `Policy` |
| Settling disagreeing logs into a validated finding | UC10–UC14 | `Policy`, `EvaluationLog`s |
| Risk-adjusted severity, including when an acceptance covers a finding | UC10–UC14 | `Policy`, finding |
| Unassessed, uncontrolled, unverified and failed weaknesses | UC10–UC14 | `Policy`, catalogs, findings |

Advisory checks a tool should report:

- a threat a risk narrows to that reaches none of its asset classes;
- threats a risk has gained, through its asset classes' capabilities, since the
  register version a policy references;
- an acceptance whose policy residual is lower than the residual of the mitigation it
  refines;
- a finding that cites an acceptance none of whose criteria the finding's plan names,
  or that was decided by a required method.

Two further rules are open (see [Open questions](#open-questions)): that each
mitigation is carried by some policy's control, and that a plan's criteria exist in
the register with a `parameter` matching one of the plan's parameters.

go-gemara and gemara-python regenerate their types and need no new behavior to read
the fields. Helpers for the rules above are natural follow-ups in go-gemara, and
grcli's analysis report (enhancement 0004) can show uncontrolled threats as gaps. The
website's Layer 3 page gains asset classes, the register and the terms table; the
Layer 7 page gains the target-versus-actual comparison; `lexicon.yaml` gains and
rewords the terms in [Relation to the Gemara model](#relation-to-the-gemara-model);
the example becomes a tutorial.

## Design Details

### Classification levels and asset classes (`riskcatalog.cue`)

```cue
// A RiskCatalog is the risk register for a scope: the output of a risk assessment.
// It takes the threat model (threats, vectors) and the attack surface (capabilities,
// the asset classes worth protecting, and the capabilities each class relies on),
// and records the risks found, their inherent ratings (before any control), and the
// treatment decided for each. The Policies whose controls carry a treatment select
// all those controls and state the residual they leave. An organization-level
// catalog may hold only the context, which scoped catalogs extend and rate
// against.
#RiskCatalog: {
	// ...existing fields...

	// scope lists the assets this assessment covers, each an instance of one of this
	// catalog's asset classes or its parent's; required when risks are rated
	scope?: #Scope

	// classifications is the organization's data classification scheme
	classifications?: [#Classification, ...#Classification] @go(Classifications)

	// asset-classes lists classes of primary asset, not inventory items
	AC="asset-classes"?: [#AssetClass, ...#AssetClass] @go(AssetClasses)

	// classification ids must be unique
	if classifications != _|_ {
		_uniqueClassificationIds: {for i, c in classifications {(c.id): i}}
	}

	// asset class ids must be unique
	if AC != _|_ {
		_uniqueAssetClassIds: {for i, a in AC {(a.id): i}}
	}

	// extends names the one RiskCatalog this register builds on: a single mapping,
	// the same shape as a Policy's extends. The child inherits the parent's context
	// (classifications, asset classes, risk categories and risk criteria), never its
	// risks or treatments, and may not redeclare a parent's id, a tool rule
	extends?: #ArtifactMapping @go(Extends)

	// The catalog's own entries, keyed as a reference names them.
	_ownClassificationKeys: {if classifications != _|_ for c in classifications {"\(metadata.id)/\(c.id)": true}}
	_ownAssetClassKeys: {if AC != _|_ for a in AC {"\(metadata.id)/\(a.id)": true}}

	// a reference that can reach a parent names its register. One that names this
	// catalog must name a declared entry; any other must name the catalog this one
	// extends, and whether the entry exists there is a tool rule. Shown for an asset
	// class's classification; a risk's asset-classes and group, and a scope asset's
	// asset-class, follow the same pattern
	if AC != _|_ {
		for i, a in AC if a.classification != _|_ {
			let _ref = a.classification."reference-id"
			if _ref == metadata.id {
				_assetClassificationDeclared: "\(i)": true & _ownClassificationKeys["\(_ref)/\(a.classification."entry-id")"]
			}
			if _ref != metadata.id {
				_assetClassificationParent: "\(i)": extends."reference-id" & _ref
			}
		}
	}

	// in a catalog that extends nothing, an asset class's sensitivity values must be
	// declared classification ids
	if extends == _|_ {
		if AC != _|_ {
			let _sensitivityClassificationIds = [if classifications != _|_ for c in classifications {c.id}]
			for i, a in AC if a.dimensions != _|_ if a.dimensions.sensitivity != _|_ for j, level in a.dimensions.sensitivity {
				_assetSensitivityValidation: "\(i)_\(j)": _sensitivityClassificationIds & list.Contains(level)
			}
		}
	}

	// when an asset class names an owner, stakeholders is required and the owner
	// roles must be declared in stakeholders.roles, as for risk owners
	if AC != _|_ {
		for i, a in AC if a.owner != _|_ {
			stakeholders: #Stakeholders
		}
		if stakeholders != _|_ {
			let _validRoleIds = [for r in stakeholders.roles {r.id}]
			for i, a in AC if a.owner != _|_ {
				for j, roleId in a.owner.responsible {
					_assetOwnerValidationResp: "\(i)_\(j)": _validRoleIds & list.Contains(roleId)
				}
				for j, roleId in a.owner.accountable {
					_assetOwnerValidationAcct: "\(i)_\(j)": _validRoleIds & list.Contains(roleId)
				}
			}
		}
	}
}

// Classification is one level of a data classification scheme, with the
// baseline impact of harm to anything classified at that level.
#Classification: {
	id:                string
	title:             string
	description:       string
	"baseline-impact": #BaselineImpact @go(BaselineImpact)
}

// BaselineImpact rates the impact of each kind of harm before any context is known.
#BaselineImpact: {
	confidentiality?: #Impact
	integrity?:       #Impact
	availability?:    #Impact
}

// Impact is the consequence of a risk scenario if it happens, on its own scale.
// It is not a level of risk: #Severity combines impact with likelihood.
#Impact: "Low" | "Medium" | "High" | "Critical" @go(-)

// Harm is the security property a risk scenario harms.
#Harm: "Confidentiality" | "Integrity" | "Availability" @go(-)

// AssetClass is a class of primary asset (information or a business process): a
// shape that many instances share. Instances appear later as evaluated resources
// that a scope asset selects as instances of the class.
#AssetClass: {
	id:          string
	title:       string
	description: string

	// classification names a classification level, in this register or its parent
	classification?: #EntryMapping

	// baseline-impact raises the classification's baseline for this class, per
	// kind of harm, and is never lower than it; together with the classification it
	// is the class's criticality
	"baseline-impact"?: #BaselineImpact @go(BaselineImpact)

	// owner names the roles that own this asset class
	owner?: #RACI

	// dimensions categorize this class of asset: its technologies, regions, data
	// classifications and users
	dimensions?: #Dimensions

	// capabilities are the Layer 2 capabilities this class relies on: its
	// supporting assets, and the routes threats reach it by
	capabilities?: [#MultiEntryMapping, ...#MultiEntryMapping]
}

#Risk: {
	// ...existing fields...

	// asset-classes name the asset classes this scenario harms, in this register or
	// its parent
	"asset-classes"?: [#EntryMapping, ...#EntryMapping] @go(AssetClasses)

	// group (existing, required) becomes a reference: it names a risk category in
	// this register or its parent
	group: #EntryMapping

	// harm is the one security property this scenario harms; a scenario that harms
	// two is two risks
	harm?: #Harm

	// consequence describes the business or operational consequence, in prose;
	// it replaces the free-text impact, which becomes a rating (see Risk rating)
	consequence?: string

	// threats (existing, optional) narrows the scenario to some of the threats
	// that reach its asset classes' capabilities; when omitted, the scenario
	// covers all of them
}

// Dimensions categorize an asset class; they never select requirements. The fields
// are main's, moved from the Policy's scope.
#Dimensions: {
	technologies?: [string, ...string]
	geopolitical?: [string, ...string]
	// sensitivity lists data classification levels, as ids from the register's
	// classification scheme
	sensitivity?: [string, ...string]
	users?: [string, ...string]
	groups?: [string, ...string]
}
```

- `#Risk.severity` becomes optional and means the inherent level of risk for the
  register's scope, before any control
  ([UC5](#uc5-rate-the-inherent-risk-for-my-scope)). Its value comments describe
  consequences today ("severe consequence if realized"), which is where impact and
  level of risk got mixed. That wording moves to `#Impact`, and the `#Severity`
  comments are reworded as levels of risk.
- The free-text `impact` on `#Risk` is renamed `consequence`, so `impact` can be the
  `#Impact` rating. Structured ratings use `baseline-impact` here and the risk's own
  rating fields under [Risk rating](#risk-rating-riskcatalogcue).
  [Schema Compatibility](#schema-compatibility) gives the migration.
- `scope` lists the assets the assessment covered, so a reader knows what the
  ratings are for. It is the policy's `#Scope`. Here each asset's `asset-class` names
  one of the register's own classes, with the register's own id as `reference-id`,
  or one of its parent's.
- `dimensions` holds `main`'s `#Dimensions`, moved from the policy's scope to the
  asset class. `sensitivity` values are classification ids and include the class's
  own `classification`. CUE checks that they are declared; that they include the
  class's own is a tool rule. Policy scope assets carry no dimensions.
- `#Risk.threats` is unchanged; only its documented meaning gains the narrowing rule.
  Whether a listed threat reaches the risk's asset classes is a tool check, since the
  threat and capability catalogs are separate files.
- Asset class owners use the same `#RACI` and role check as risk owners.
- That an asset class's `baseline-impact` is no lower than its classification's is a
  schema rule when the classification is the register's own: CUE ranks the
  `#Impact` levels and compares them per kind of harm. Against a parent register's
  classification it needs the parent, so it is a tool rule.
- A catalog can cover a whole organization or one scope. A project catalog can
  `extends` one organization-wide catalog, its only parent, and use its context: its
  levels, asset classes, risk categories and risk criteria. It inherits no risks or
  treatments. `extends` is a reference, not a merge.
- An asset class's `classification`, and a risk's `asset-classes` and `group`, are
  `#EntryMapping`s, as a scope asset's `asset-class` already is, so every reference
  that can reach a parent names its register. A reference to the register's own id
  is checked in the file; one to the parent is a tool rule, as is the rule that a
  child redeclares no parent id. `group` is an existing field;
  [Schema Compatibility](#schema-compatibility) gives the migration.

### Assets in policy scope (`policy.cue`)

```cue
// Scope says what is governed: the assets. It supplies facts about the governed
// assets and never selects requirements. A Policy and a RiskCatalog share it.
#Scope: {
	// assets are the governed assets: resources selected as instances of an asset
	// class, with the applicability groups they carry
	assets?: [#ScopeAsset, ...#ScopeAsset]

	// out carves resources out of the in-scope assets, each with the reason; an
	// exclusion names no asset
	out?: [#ScopeExclusion, ...#ScopeExclusion]

	if assets != _|_ {
		// scope asset ids are unique
		_scopeAssetIdsUnique: {for i, a in assets {(a.id): "assets[\(i)]"}}

		// a scope asset's selector must set at least one field
		for i, a in assets {
			_resourceSelectorValidation: "assets[\(i)]": len([if a.resources.uris != _|_ {1}, if a.resources.ids != _|_ {1}, if a.resources.environments != _|_ {1}]) & >0
		}
	}

	// a scope exclusion's selector must set at least one field
	if out != _|_ {
		for i, x in out {
			_resourceSelectorValidation: "out[\(i)]": len([if x.resources.uris != _|_ {1}, if x.resources.ids != _|_ {1}, if x.resources.environments != _|_ {1}]) & >0
		}
	}
}

// ScopeAsset is one governed asset: the real resources a selector picks, as
// instances of one asset class, with the applicability groups they carry.
#ScopeAsset: {
	id: string

	// asset-class names the asset class the selected resources are instances of;
	// the capabilities exposing the asset come from that class
	"asset-class": #EntryMapping @go(AssetClass)

	// resources selects the real resources
	resources: #ResourceSelector

	// applicability lists the applicability groups this asset carries; a level
	// applies because an in-scope asset carries it
	applicability?: [string, ...string] @go(Applicability)
}

// ScopeExclusion carves resources out of the in-scope assets and says why.
#ScopeExclusion: {
	resources: #ResourceSelector
	reason:    string
}
```

- Units, asset classes, capabilities and resource rules leave `#Scope`, and
  `#ResourceRule` goes. `#Dimensions` moves to the register's asset classes.
- In a policy, every scope asset's `asset-class` names a `RiskCatalog` declared in
  the policy's mapping references; whether the class exists there is a tool rule.
- A level applies because an in-scope asset carries it in `applicability`, so it
  needs no justification. When the scope names assets, every level the requirement
  set selects must be one some asset carries (proposal 0008).
- The scope's high-water mark is a tool rule: per kind of harm, the highest
  criticality among its assets' classes.
- A governed kind that a requirement doesn't fit stays in scope and is excluded in
  the requirement set, with a justification (proposal 0008).

### Resource selectors (`policy.cue`)

```cue
// ResourceSelector matches resources by fields they already carry. Each list is a
// set of patterns, and a field matches when any pattern in its list matches.
#ResourceSelector: {
	// uris are patterns on the resource uri, such as https://github.com/ossf/*
	uris?: [string, ...string]

	// ids are patterns on the resource id
	ids?: [string, ...string]

	// environments are exact environment names
	environments?: [string, ...string]
}
```

Matching is a tool rule, because the resources live in evaluation logs. The pattern
language is just `*`, so two tools match the same resources the same way. Because
the selectors sit on `#Scope`, a register's `scope` says which resources were
assessed.

### A label as fallback (`entities.cue`)

```cue
#Resource: {
	// ...existing fields...

	// asset-classes names the asset classes this resource is an instance of
	"asset-classes"?: [#EntryMapping, ...#EntryMapping] @go(AssetClasses)
}
```

For evaluators that already know a resource's asset class, for example from a
platform tag. `reference-id` names the `RiskCatalog` among the log's mapping
references and `entry-id` names the asset class. Whether `#Log` enforces that the
catalog is declared follows the rule being settled for other references in
gemaraproj/gemara#626.

### Risk criteria (`riskcatalog.cue`)

ISO/IEC 27001 asks for defined risk criteria so repeated assessments give comparable
results. These make a risk's `method` something a tool can check. Gemara
records the criteria; applying them is the method's job.

```cue
#RiskCatalog: {
	// ...existing fields...

	// risk-criteria make the organization's risk criteria checkable
	"risk-criteria"?: #RiskCriteria @go(RiskCriteria)
}

// RiskCriteria hold the numeric values of the organization's scales, the matrix
// that combines impact and likelihood into a level of risk, and the mappings that
// carry external scores onto #Severity. Recorded, not applied.
#RiskCriteria: {
	version: string

	// scales give each shared level a numeric value, so a method can compute
	// with the ratings Gemara records. The level names stay the shared ones.
	scales?: {
		impact:     [#ImpactValue, ...#ImpactValue]
		likelihood: [#LikelihoodValue, ...#LikelihoodValue]
	}

	// matrix maps impact × likelihood onto #Severity, so `method` can point
	// at it and a tool can check a rating against it
	matrix?: [#MatrixCell, ...#MatrixCell]

	// score-mappings carry a named external scale, such as CVSS, onto
	// #Severity, recorded once instead of per tool
	"score-mappings"?: [#ScoreMapping, ...#ScoreMapping] @go(ScoreMappings)
}

#ImpactValue: {
	level: #Impact
	value: number
}

#LikelihoodValue: {
	level: #Likelihood
	value: number
}

#MatrixCell: {
	impact:     #Impact
	likelihood: #Likelihood
	severity:   #Severity
}

#ScoreMapping: {
	id:          string
	description: string
	ranges: [#ScoreRange, ...#ScoreRange]
}

#ScoreRange: {
	min?:    number
	max?:    number
	severity: #Severity
}
```

- The **impact scale** is where asset value gets a number. An organization that
  rates customer records Critical at value 4 has made asset value numeric without
  weighting anything. A quantitative method, such as the consequence × probability
  evaluation in gemaraproj/gemara#636, reads the ratings and values and records its
  result.
- **Score mappings** settle who owns the translation from a tool's score to
  `#Severity`. When every scanner maps its own way, the same flaw gets a different
  base severity in each. A mapping recorded once, versioned with the catalog, is what
  `base-severity` ([UC11](#uc11-sort-findings-by-whats-at-stake)) should cite.
- The **high-water mark** is the highest criticality per kind of harm across the
  asset classes in the policy's scope, in the role of the system categorization of
  FIPS 199 §3 and FIPS 200 §2. A tool computes it; what it is checked against is open
  (open question 9). The criteria sit in the register that declares the
  classifications, and a child register inherits them with the rest of the context
  ([UC1](#uc1-classify-once) and [UC2](#uc2-share-a-scenario)).

### Risk rating (`riskcatalog.cue`)

Each risk carries its own rating for the register's scope. There is no separate list
of assessments, in the register or in the policy.

```cue
#Risk: {
	// ...existing fields and the ones above...

	// impact rates the consequence if the scenario happens, on the shared impact scale
	impact?: #Impact

	// likelihood rates how likely the scenario is to happen
	likelihood?: #Likelihood

	// reach describes who the harm reaches and whether it can be undone
	reach?: #Reach

	// scale says how much is at stake, such as a record count
	scale?: string

	// severity is the inherent level of risk for this catalog's scope, before any
	// control; it is a rating of the risk, not a residual
	severity?: #Severity

	// method names how the ratings were combined, such as the matrix in risk-criteria
	method?: string

	// evidence links the artifacts the rating was made from, such as a scan,
	// a threat model, or the result of an external method
	evidence?: [#ArtifactMapping, ...#ArtifactMapping]

	// rationale explains why the ratings were chosen; where impact is below the
	// baseline of the asset class, it says why
	rationale?: string

	// a rating is all or nothing: when any of impact, likelihood or severity is
	// set, all three and the rationale are required
	if impact != _|_ || likelihood != _|_ || severity != _|_ {
		impact!:     #Impact
		likelihood!: #Likelihood
		severity!:   #Severity
		rationale!:  string
	}
}

#Likelihood: "Unlikely" | "Possible" | "Likely" | "Probable" @go(-)

// Reach describes who a harm reaches and whether it can be undone.
#Reach: {
	audience?:    "Internal" | "Known Recipient" | "Public"
	containment?: "Contained" | "Recoverable" | "Uncontained"
}
```

- `#Impact` has the same four labels as `#Severity` so a matrix can map one to the
  other, but a value of one isn't a value of the other. `method` names the matrix or
  model that combined them.
- Where `impact` is below the asset class's baseline, `rationale` should say why.
  That is how a register records ten records, not ten million.
- A rating from a tool or an outside method cites it in `evidence`. A numeric score
  is only readable next to the scale that defines it.
- A risk can be listed unrated (identified, not yet analysed), and the register can
  record a treatment for a risk it hasn't rated.
- Today a risk rated differently for part of its asset classes is two risks, or a
  second register with its own scope (open question 8).

### Treatment and acceptance (`riskcatalog.cue`)

```cue
#RiskCatalog: {
	// ...existing fields...

	// treatments records the treatment decided for each risk: mitigated, accepted, shared or avoided
	treatments?: #Treatments @go(Treatments,optional=nillable)

	// treatment ids must be unique across mitigated, accepted, shared and avoided, since a Policy names a treatment by id alone
	if treatments != _|_ {
		_uniqueTreatmentIds: {
			if treatments.mitigated != _|_ for i, m in treatments.mitigated {(m.id): "mitigated[\(i)]"}
			if treatments.accepted != _|_ for i, a in treatments.accepted {(a.id): "accepted[\(i)]"}
			if treatments.shared != _|_ for i, t in treatments.shared {(t.id): "shared[\(i)]"}
			if treatments.avoided != _|_ for i, v in treatments.avoided {(v.id): "avoided[\(i)]"}
		}
	}

	// every treatment names a risk in this catalog's risks (_treatmentRiskDeclared, one
	// check per list), since a child register inherits no risks; in an acceptance,
	// target-id names a mitigated treatment of this register (_acceptedTargetDeclared)

	// every acceptance criterion states a bound: at least one of min, max or values
	if treatments != _|_ if treatments.accepted != _|_ {
		for i, a in treatments.accepted if a.criteria != _|_ for j, c in a.criteria {
			_criterionHasBound: "accepted[\(i)].criteria[\(j)]": len([for f, _ in c if f == "min" || f == "max" || f == "values" {1}]) & >0
		}
	}

	// an acceptance needs stakeholders, and its authority names declared roles
	// (_acceptedAuthorityDeclared); a shared risk needs stakeholders, and its party
	// must be a declared stakeholder party (_sharedPartyDeclared)
}

// Treatments records the treatment decided for each risk in this register. A register
// holds one treatment decision per risk, so scopes that treat a risk differently use
// separate, scoped registers. The residual a treatment leaves is stated by the Policy
// whose controls carry it, never here.
#Treatments: {
	// mitigated lists risks treated with controls; the controls are the Policy control
	// selections whose justification mitigates names this treatment
	mitigated?: [#MitigatedRisk, ...#MitigatedRisk]

	// accepted lists risks accepted, with the authority, limits and review that bound
	// the acceptance
	accepted?: [#AcceptedRisk, ...#AcceptedRisk]

	// shared lists risks shared with another party, such as an insurer or a provider
	shared?: [#SharedRisk, ...#SharedRisk]

	// avoided lists risks avoided by ending the activity or removing the asset that
	// gives rise to them
	avoided?: [#AvoidedRisk, ...#AvoidedRisk]
}

#MitigatedRisk: {
	id:           string
	risk:         string // a risk in this register's risks; a child inherits none
	description?: string
}

#AcceptedRisk: {
	id: string

	// target-id names the mitigated treatment whose remainder this acceptance covers
	"target-id"?: string

	risk:          string
	justification: string

	// authority lists the stakeholder role ids that accepted the risk
	authority: [string, ...string]

	// criteria bound what is accepted; a Policy's assessment plan names the criteria it
	// measures, since a register never references a Policy
	criteria?: [#AcceptanceCriterion, ...#AcceptanceCriterion]

	review?: #RiskReview
}

// SharedRisk records a risk shared with another party. The risk owner stays
// accountable, and a share has no residual of its own.
#SharedRisk: {
	id:            string
	risk:          string
	party:         string // a stakeholder party id
	agreement?:    #ArtifactMapping
	justification: string
}

// AvoidedRisk records the decision to avoid a risk: to end the activity or remove the
// asset that gives rise to it.
#AvoidedRisk: {
	id:            string
	risk:          string
	justification: string
}

// AcceptanceCriterion bounds an acceptance: it holds while the named parameter is
// within min and max, or is one of values.
#AcceptanceCriterion: {
	id:        string
	parameter: string

	// min and max are inclusive, as in #ScoreRange
	min?: number
	max?: number

	// values is the set of accepted values, for a parameter that is not a number
	values?: [string, ...string]

	description?: string
}

#RiskReview: {
	frequency?:     string
	"next-review"?: #Datetime @go(NextReview)
}

#RiskCategory: {
	#Group

	// appetite is the organization's attitude to risk of this category; max-severity is
	// the tolerance that bounds it
	appetite?: #RiskAppetite @go(Appetite)

	// max-severity is the risk tolerance on the ordinal #Severity scale; a residual is
	// within tolerance when its severity is at most this, a tool rule
	"max-severity"?: #Severity @go(MaxSeverity)
}

#RiskAppetite: "Minimal" | "Low" | "Moderate" | "High" @go(-)
```

- The treatment types move from the `Policy`'s `risks` to the register. A
  treatment's `risk` is a local risk id. A mitigation and an acceptance carry no
  residual. The prototype also drops an acceptance's `scope` (open question 8).
- Treatment ids are unique across the four lists, because a policy names a treatment
  by id alone.
- A register that `extends` another inherits no risks or treatments, so a treatment
  names a risk of its own register and an acceptance's `target-id` a mitigation of
  its own. Both are checked in the one file.
- `#ComparisonOperator` is removed. A criterion states at least one of `min`, `max`
  and `values`.
- Authority is a required list of role ids, as `contacts` and risk owners already
  are. An earlier draft used an inline `#Actor`; a role
  outlives the person in it. An acceptance with no authority says nothing about who
  accepted the risk (ISO/IEC 27001:2022 6.1.3(f)).
- `appetite` keeps `main`'s values and is optional. It states attitude only;
  `max-severity` is the tolerance a residual is judged against.

### Residual and plan criteria (`policy.cue`)

```cue
#Policy: {
	// ...existing fields...

	// residuals states the residual risk this Policy's controls leave for each register
	// treatment it cites, and who accepted it; an audit of this Policy version records
	// the actual residual against it, naming the same treatment
	residuals?: [#PolicyResidual, ...#PolicyResidual]

	// every residual's treatment names a RiskCatalog declared in metadata.mapping-references;
	// whether the treatment exists in that register and is a mitigation or acceptance is a tool rule
	if residuals != _|_ {
		for i, r in residuals {
			_residualReferenceDeclared: "\(i)": true & _declaredReferenceIDs[r.treatment."reference-id"]
		}
	}

	// a Policy states one residual per register treatment
	if residuals != _|_ {
		_uniqueResidualTreatment: {for i, r in residuals {"\(r.treatment."reference-id")/\(r.treatment."entry-id")": "residuals[\(i)]"}}
	}

	// a residual's accepted-by is a role declared in stakeholders.roles; that a party
	// holding it is one the register assigns to the risk's accountable owner is a
	// tool rule
	if residuals != _|_ {
		stakeholders: #Stakeholders
		let _residualRoleIds = [for r in stakeholders.roles {r.id}]
		for i, r in residuals {
			_residualAcceptorDeclared: "\(i)": _residualRoleIds & list.Contains(r."accepted-by")
		}
	}

	// the acceptance criteria an assessment plan measures name a RiskCatalog declared in
	// metadata.mapping-references; whether the criterion exists there is a tool rule
	if adherence."assessment-plans" != _|_ {
		for i, p in adherence."assessment-plans" if p.criteria != _|_ for j, c in p.criteria {
			_planCriteriaReferenceDeclared: "\(i)_\(j)": true & _declaredReferenceIDs[c."reference-id"]
		}
	}
}

// PolicyResidual is the residual risk this Policy's controls leave for one register
// treatment: the target, accepted by the risk owner. Whether it is within tolerance
// is derived, not stated.
#PolicyResidual: {
	// treatment names a mitigated or accepted treatment in a RiskCatalog this Policy references
	treatment: #EntryMapping

	severity:    #Severity
	likelihood?: #Likelihood
	rationale:   string

	// accepted-by is the stakeholder role that accepted this residual; its holder must
	// be the register risk's accountable owner, a tool rule
	"accepted-by": string @go(AcceptedBy)

	// accepted is when the residual was accepted
	accepted: #Datetime

	// evidence links the artifacts the residual was judged from
	evidence?: [#ArtifactMapping, ...#ArtifactMapping]
}

#AssessmentPlan: {
	// ...existing fields...

	// criteria are the register acceptance criteria this plan measures
	criteria?: [#EntryMapping, ...#EntryMapping]
}

// A criterion holds against the values a plan's parameters carry. #Parameter
// gains an optional value, so a threshold has something to compare against.
#Parameter: {
	// ...existing fields...

	// value is the parameter's value: a threshold a criterion compares
	// against, or a score the plan recorded
	value?: number | string
}
```

- The `Policy` loses `risks`. A residual records no `within-tolerance`: it is within
  tolerance when its severity is at most its risk category's `max-severity`, a tool
  rule.
- A mitigation lists no controls. The policy control selections whose justification
  `mitigates` names it are its controls (proposal 0008), so the link is recorded once.
- Each residual names a register treatment. No register points back, and a plan
  names the criteria it measures.
- Each residual records who accepted it and when. `accepted-by` must be a declared
  role, which CUE checks; that the role's holder is the risk's accountable owner in
  the register needs both files, so it is a tool rule. A residual for a risk with no
  accountable owner fails that rule.
- A policy's controls include those it inherits through `extends`, because a child
  policy inherits its parent's requirement set (proposal 0008). An inherited control
  counts toward the child's residual only when the child ties it to the treatment
  with its own `mitigates`. Provider and common controls outside the chain are open
  question 25.
- A criterion holds against the parameter values recorded on a finding. That the
  criterion exists and that its `parameter` matches one of the plan's parameters are
  tool rules.

### Fixed priority on a plan (`policy.cue`)

Removed. The previous draft added `#AssessmentPlan.priority`, a hand-set priority
for enforcement findings. Ranking findings is a tool view: an audit finding carries
its degree and the requirement's weight, and an enforcement finding its
risk-adjusted severity (UC11).

### Validated findings (`enforcementlog.cue`, after gemaraproj/gemara#626)

These sit on the `#AssessmentFinding` from gemaraproj/gemara#626. `resolution` uses a
`#ConflictResolution` that was proposed and not adopted; it stays in the sketch until
UC10 has another basis (open question 29).

```cue
#AssessmentFinding: {
	// ...fields from #626: #Finding, id, control, log...
	// #Finding carries degree and no severity, as proposal 0013 changes it; where
	// the risk-adjusted severity is recorded is open (open question 29)

	// base-severity is the finding's severity with no context, such as a scanner's
	// CVSS base score mapped onto #Severity
	"base-severity"?: #Severity @go(BaseSeverity)

	// sources lists every log considered for this finding, including logs whose
	// results were overruled; log names the one that decided it
	sources?: [#ArtifactMapping, ...#ArtifactMapping]

	// resolution names the plan's strategy that settled disagreeing logs
	resolution?: #ConflictResolution

	// assessment names the rated risk in the RiskCatalog whose rating set this
	// finding's risk-adjusted severity
	assessment?: #EntryMapping

	// acceptance names the register's accepted risk that covers this finding
	acceptance?: #EntryMapping

	// parameters records values the acceptance criteria were checked against,
	// as numbers or strings, so a numeric threshold such as a CVSS score can be
	// compared against a criterion's value
	parameters?: {[string]: number | string}

	// weaknesses names known weakness types, such as CWE entries, that this
	// finding is an instance of
	weaknesses?: [#MultiEntryMapping, ...#MultiEntryMapping]

	// a finding that cites an acceptance names the rated risk it came from and
	// stays Open, so a planned acceptance can't be read as a waiver
	if acceptance != _|_ {
		assessment:   #EntryMapping
		disposition?: "Open"
	}
}
```

- **Use `degree`, not `severity`.** gemaraproj/gemara#626 currently requires
  `severity` on every enforcement finding. Proposal 0013 removes it from the shared
  core and adds `degree`, and an enforcement finding uses that. The level of risk
  lives on `#Risk`. Where the risk-adjusted severity goes is open question 29.
- `base-severity` is optional because most control failures have no score. Keeping
  it next to the risk-adjusted severity shows how much came from the flaw and how
  much from what is at stake. Whether it stays is part of open question 29.
- A finding that cites an acceptance stays `Open`: a planned acceptance, not an
  exception (`Waived`), which stays #626's.
- `weaknesses` is optional because most failures have no CWE. A failed finding is a
  weakness either way.
- Where settling happens is still open (open question 29, where validated findings
  live). Recording it on the finding
  leaves the same trail wherever it happens.

### Actual residual (`auditlog.cue`, in proposal 0013)

Proposal 0013 replaces `#AuditResult` with `#AuditFinding` and defines
`residual?: #ActualResidual` there. The residual's `treatment` names the register
treatment, a mitigation or an acceptance, that the audited policy's residual names;
that residual was the target. A share has no residual
of its own, so it is never the `treatment`. An earlier draft put the field on
`#AuditResult`.

### Landing in phases

The correction is limited to three artifacts, the `RiskCatalog`, the `Policy` and the
`AuditLog`, and it lands in two phases: the risk register and the Policy together, then
the audit. The rest of the model keeps its shape. Where a phase touches another
artifact, the change there is a small consequence of the change to the phase's own
artifacts:

- where control and guidance catalogs declare applicability groups;
- `applicability` removed from `#Vector` and `#MappingTarget`;
- the pointer shapes, such as `entry-id` in `#MultiEntryMapping`;
- the `EvaluationLog`'s record of the selection it applied;
- the shared finding core, which carries `degree` instead of `severity`.

The three proposals, this one, 0008
([enhancements#8](https://github.com/gemaraproj/enhancements/issues/8)) and 0013
([enhancements#13](https://github.com/gemaraproj/enhancements/issues/13)), plan the
whole change so that the corrected model goes into the schema in a few planned
releases, not as many small breaking edits. Each phase is one coherent schema release,
with its own migration note and its own fixtures. This is a plan for reviewers to weigh
in on: it sets the order of the work, not a commitment to its dates or to the exact
contents of each release.

The register and the Policy ship together because they have to change at the same
moment for each treatment to have one home. Treatments move into the `RiskCatalog` in
the same release that removes the Policy's `risks` and brings in 0008's `mitigates`,
`accepts` and `residuals`. No release has a treatment in two places, or a Policy with
no link to its risks.

| Phase | What lands | Proposal | Breaking changes | Migration | What a tool can do after |
|---|---|---|---|---|---|
| 1. Risk register and Policy | Register: asset classes, classifications and dimensions; the register's `scope` as assets; inherent ratings, all or nothing, with `consequence` for the narrative and `group` as a reference; risk criteria; treatments (mitigated, accepted, shared, avoided) with authority, criteria and review; `extends` as context only, one parent. Policy: `requirements` in place of `imports`, with guidance selections that state a `binding` and control selections whose justifications name `implements`, `mitigates` or `accepts`; `scope` as assets with resource selectors; `extends`; `residuals` with `accepted-by` and `accepted`; plans that name the criteria they measure; `risks` removed. As consequences of the Policy change: where catalogs declare applicability groups, `applicability` removed from `#Vector` and `#MappingTarget`, the cross-artifact pointer shapes (`entry-id` in `#MultiEntryMapping`, a constraint's `target-id` renamed `entry-id`, and a plan's `requirement-id` replaced by `reference-id` and `entry-id`), the EvaluationLog's record of the selection it applied, and the fallback asset class on a resource | 0003 and 0008 | Register: `impact` becomes a rating and its prose moves to `consequence`; a set rating needs `impact`, `likelihood`, `severity` and `rationale`; `group` becomes an `#EntryMapping`; `extends` names one parent; an accepted risk requires `justification` and `authority`. Policy: `imports` becomes `requirements`; `risks` is removed; scope dimensions give way to assets; an imported Policy moves to `extends`; a constraint's `target-id` becomes `entry-id`, and a plan's `requirement-id` becomes `reference-id` and `entry-id`. Elsewhere: `#Vector` and `#MappingTarget` lose `applicability` | Move each risk's prose to `consequence`; re-rate each risk as inherent, or drop `severity` and list it unrated; add the register's own id to `group`. Move each Policy `risks.mitigated` and `risks.accepted` entry into its register's `treatments`, keeping its id and an acceptance's `target-id`; give each accepted risk a `justification` and an `authority`. In the Policy, add `mitigates` to the control selections that carry each mitigation, name an acceptance in the `accepts` of any exclusion that relies on it, and write a `residuals` entry for each treatment the Policy carries, with who accepted it and when. The rest as in 0008's Schema Compatibility | Work out a risk's threats and baseline impact; check that an asset class never lowers its classification's baseline; report a child that redeclares a parent id, or an avoided risk whose asset class is in scope; list the controls behind each mitigation; check that a cited treatment exists and is the right kind; check a residual against tolerance and its accepter against the risk owner; find candidate controls, gaps and the scope's high-water mark; give each resource its asset class; read a log against the Policy's selection |
| 2. Audit | `AuditLog` `policy`, verifications, findings with degree and weight, observations, the opinion, and `#ActualResidual` with `target-residual` for each target residual; `criteria` and `results` removed. As a consequence of the audit change: the shared finding core from gemaraproj/gemara#626 carries `degree` instead of `severity`, so enforcement findings use it too | 0013, with this proposal's actual residual (UC14) | `criteria`, `results`, `#AuditResult` and `#ResultType` are removed; `opinion`, `policy`, `objectives` and `verifications` are required | As in 0013's Schema Compatibility: the first `Policy` in `criteria` becomes `policy`, each governed requirement gets a verification, Gap and Finding results become findings with a degree, and Observation and Strength results become observations | Compare the actual residual with the target for each target; report a governed target or a target residual with no audit as unassessed; check that an audit's target is in the Policy's scope; roll per-target audits up to a Policy version; rank findings by weight and degree |

Phase 1 also touches stable schemas: metadata, collections, inline mappings, control
catalogs, entities and the `EvaluationLog`. There it adds optional fields, adds a rule
that exactly one of a new field and an old one is set, loosens a requirement, or
deprecates a field, which v2 removes. Everything else either phase changes is
experimental.

Order and dependencies:

- **Phase 1 depends on nothing open** outside this proposal and 0008. It can ship
  once both are `implementable`, before 0013 is. 0008 widens gemaraproj/gemara#641,
  so phase 1 covers it. Open work that adds guidance applicability to the Policy
  overlaps phase 1; how it relates is 0008's open question 2.
- **Phase 2 depends on phase 1**, since an audit names one Policy version and its
  actual residuals name that version's target residuals. It also needs 0013 to be
  `implementable`, and gemaraproj/gemara#626 and gemaraproj/gemara#506 to merge
  (0013's Schema Compatibility).

Building and reviewing in parts:

- Phase 1 is one release, but it can still be built and reviewed in parts: the register
  changes first, since the Policy's references name register treatments and asset
  classes, and the parts of 0008 that name nothing in the register, such as guidance
  selections, `extends` and the pointer shapes, alongside them. Work on the register can
  start once this proposal is `implementable`. The parts merge to a branch and release
  together.
- 0013's verifications, findings and observations can be built while phase 1 is, once
  #626 and #506 merge. The releases still go in order.

Between releases:

- Until phase 2, an `AuditLog` keeps `criteria` and `results`, and a target residual
  has no actual residual to compare against. Phase 1 changes the `AuditLog` only
  through `#MultiEntryMapping`, which its results' `criteria-reference` uses.

Each phase ships with its fixtures. Phase 1 takes the register, policy and evaluation
log fixtures in the [Test Plan](#test-plan) and their negative cases, with 0008's;
phase 2 the fixtures in 0013's Test Plan. The tool rules for a phase are documented
with it.

Not in any phase:

- The validated findings on the `EnforcementLog` (UC10, UC11 and UC13, with
  `base-severity`, `sources` and `resolution`) wait on gemaraproj/gemara#626 and on
  open question 29, which recommends moving them to a later proposal. UC12 needs no
  schema change; its rules run once phase 1 lands.
- Removing the fields phase 1 deprecates in the stable schemas, such as
  `metadata.applicability-groups`, waits for v2.

### Schema Compatibility

[Landing in phases](#landing-in-phases) groups the changes below into two releases.

Most changes are new optional fields or new definitions used by one. Three change
existing `#Risk` fields, and moving treatment to the register changes the `Policy`:

- **`impact` becomes a rating.** The free-text `impact` narrative is renamed
  `consequence`, and `impact` becomes the `#Impact` rating. A producer moves its
  prose to `consequence`.
- **A rating is all or nothing.** `severity` becomes optional, so an identified risk
  not yet analysed can be listed unrated. When any of `impact`, `likelihood` or
  `severity` is set, all three and `rationale` are required. `likelihood` and
  `rationale` are new and `severity` is required today, so every existing risk fails
  until its producer either records the rest of the rating or drops `severity` and
  lists the risk unrated. Every existing `RiskCatalog` with risks therefore needs
  re-rating. `severity` now means the inherent level of risk for the register's
  scope, before any control. A producer whose ratings counted controls already in
  place re-rates without them, and the policy selects those controls.
- **Treatment moves to the register.** The `Policy` loses `risks`. Its `mitigated`
  and `accepted` entries, and a new `shared` and `avoided`, become the register's
  `treatments`, where each treatment's `risk` is the id of a risk in that register.
  A treatment keeps its id, and an acceptance its `target-id`. `main` records no
  residual and no link from a control to a risk, so a producer adds both: a
  `residuals` entry in the `Policy` for each treatment it carries, with who accepted
  it and when (`accepted-by` and `accepted`, both required), and `mitigates` on the
  control selections that carry each mitigation (proposal 0008). An exclusion that
  relies on an accepted risk names it in its justification's `accepts` (proposal
  0008): a planned acceptance, not an exception (`Waived`).
- **An acceptance states why and who.** `justification`, optional on `main`, and
  `authority`, which is new, are required on an accepted risk. An acceptance may carry
  criteria, each a bound (`min`, `max` or `values`), and the plan that measures one
  names it in its `criteria`.
- **References that can reach a parent are qualified.** An asset class's
  `classification`, and a risk's `asset-classes` and `group`, become `#EntryMapping`s
  that name their register, as a scope asset's `asset-class` already does. A
  producer adds its own register's id as `reference-id`. `group` is an existing
  field, so this breaks every register that sets it.
- **Scope is assets.** In the `Policy` and the `RiskCatalog`, `scope` lists assets
  and exclusions. `#Dimensions` moves, as on `main`, to the register's asset classes.
- **One parent, context only.** A `RiskCatalog`'s `extends` names one parent, with
  the same single-mapping shape as a `Policy`'s `extends`. The child inherits the
  parent's classifications, asset classes, risk categories and risk criteria, never
  its risks or treatments, and may not redeclare a parent's id. The prototype keeps a
  one-element list enforced by a check, because the JSON Schema generator cannot
  express a list limit; which shape is published is open
  (open question 12).
- **An acceptance's `scope` (under discussion).** The prototype drops `scope` from an
  accepted risk, since the register is scoped. Whether it stays is open
  (open question 8).

A reference that names the register's own id is checked in that file, whether or not
it `extends` another. A reference into the parent, and the rule that a child
redeclares no parent id, need the parent, so they are tool rules. The `Policy`
additions sit on fields proposal 0008 also reshapes; this proposal uses 0008's shapes
(`requirements`, `extends`, `entry-id` addressing).

`RiskCatalog` and `Policy` are experimental, so under the December 2026
compatibility policy these changes can ship in a minor release. This proposal's one
stable-schema change, `#Resource.asset-classes`, is an optional field; 0008's are listed
in [Landing in phases](#landing-in-phases). The [validated findings](#validated-findings-enforcementlogcue-after-gemaraprojgemara626)
changes add optional fields to definitions from gemaraproj/gemara#626 and follow its
compatibility path. Proposal 0013 changes #626's shared finding core: `severity` is
removed and `degree` added, and enforcement findings use `degree`.

The examples were checked against the schema of a prototype that builds this proposal
together with 0008 and 0013 (gemara branch `prototype/0003-0008-0013`,
`docs/prototypes/0003-0008-0013/`). The prototype implements this revision: inherent
ratings, who accepted a residual (`accepted-by`, `accepted`), qualified references in
the register, and the rule that an asset class never lowers its classification's
baseline. The register and policy examples are fixtures there and validate.

### Test Plan

The example artifacts become fixtures in `test/test-data`:

| Fixture | From |
|---|---|
| `good-risk-catalog-assets.yaml` | the store register ([example](#example-the-stores-risk-register)) |
| `good-risk-catalog-extends.yaml` | a project register that extends it |
| `good-risk-catalog-unrated.yaml` | a register that lists a risk with no rating |
| `good-risk-catalog-treatments.yaml` | the store register's treatments ([example](#the-registers-treatments)) |
| `good-risk-catalog-avoided.yaml` | a register that avoids a risk ([Avoid](#avoid)) |
| `good-policy-scope-assets.yaml` | the website policy's scope ([UC3](#uc3-give-resources-an-asset-class)) |
| `good-policy-residuals.yaml` | the website policy ([example](#the-website-policy)) |
| `good-policy-shared-risk.yaml` | the invoicing policy, which carries a mitigation of a shared risk ([example](#the-invoicing-policy)) |
| `good-evaluation-log-resource-uri.yaml` | the images bucket log ([example](#layer-4-and-5-resources-and-evaluation)) |
| `good-evaluation-log-resource-assets.yaml` | a log whose target carries a fallback label ([example](#layer-4-and-5-resources-and-evaluation)) |

Negative fixtures, each already checked against the draft schema, one per rule:

- **Assets and classification:** a risk naming an undefined asset class; an asset class naming an
  undefined classification; an asset owner naming an undeclared role; a scope asset
  whose class names an undeclared reference, or, in a register, a class not its own;
  a scope asset or exclusion with an empty selector; duplicate scope asset ids; an
  exclusion with no reason; a level selected that no scope asset carries; a resource
  asset reference without an `entry-id`; duplicate classification and asset class
  ids.
- **Assessment and treatment:** an acceptance authority naming an undeclared role; an acceptance with
  no justification; a criterion with no bound; a plan criterion naming an undeclared
  register; a share naming an undeclared party; a treatment naming a risk the
  register doesn't list; duplicate treatment ids across the four lists; a register
  with two parents; a residual naming an undeclared register, and two residuals for
  one treatment; a risk with a likelihood or impact off its scale, or a `#Severity`
  value for `reach`; a risk that sets `severity` without `impact`, `likelihood` and
  `rationale`.
- **Findings**, once gemaraproj/gemara#626 lands: an accepted finding whose
  disposition isn't `Open`, and an accepted finding with no `assessment`.

Added in this revision, each with a bad fixture in the prototype: an acceptance with
no authority; a residual with no `accepted-by` or no `accepted`, or whose
`accepted-by` names an undeclared role; a reference with the register's own id that
names an undeclared classification, asset class or risk category; an asset class
whose `baseline-impact` is lower than its own register's classification's.

Tool rules get their own cases in the website docs and the go-gemara helpers:

- **Resource selectors:** a new resource matched with no label; a resource matching
  an asset and an exclusion; a labeled staging resource no asset matches; a pattern
  matched across `/`; a resource with no asset class.
- **Chain:** the capabilities a scope asset's class brings into play; a policy with
  no `RiskCatalog`.
- **Treatment:** a residual above its category's `max-severity`; an avoided risk
  whose asset class is still in scope; a residual naming a share; a residual
  accepted by a role no party of the risk's accountable owner holds.
- **Categorization:** the high-water mark of the website policy's scope.
- **Extends:** a child register that redeclares a parent's risk id; a child
  reference to a parent asset class the parent doesn't declare.
- **Weaknesses:** the example's unassessed `TH-BUCKET-WIPED`, uncontrolled
  `TH-MISDIRECTED`, unverified `CTL-BANK-CHANGE-CALLBACK` and failed `CTL-VPN-MFA`;
  the derived threats of `RSK-FRAUD-ORDER`; a narrowed threat reaching none of the
  risk's asset classes.
- **Severity:** the example's findings, including one whose base severity is below
  its risk bound and one with a base severity and no rated risk.
- **Acceptance coverage:** criteria the finding's plan names, which hold (covered);
  no criteria on a failed control (not covered); criteria that hold for a finding
  decided by a required method (not covered).
- **Audit:** a governed target with no audit, and a target residual with no actual
  on a target's audit (both unassessed); an audit whose target falls outside the
  policy's scope; two files that name one artifact under different aliases, and at
  different versions.

The existing fixture manifest keeps every current fixture at its current outcome.
go-gemara and gemara-python round-trip the new fixtures.

## Alternatives Considered

### Across the proposal

**Separate proposals.** Each piece could be reviewed alone, but an asset class with
nothing to derive severity from, or a residual with nothing to compare it to, is
hard to judge alone. One proposal shows the whole chain. It can still be built in
stages, starting with Layer 3.

### Assets and classification

- **An asset inventory in the `RiskCatalog`.** An earlier draft did this. Layer 3
  can't know instances yet, and inventories already exist elsewhere.
- **Risks list every threat by hand.** Today's schema. It misses threats nobody
  thought of (that's how `TH-BUCKET-WIPED` goes unassessed) and repeats what the
  capability catalog already says.
- **Criticality as its own field.** Two answers to "how bad is harm to this", which
  would drift. One baseline, adjusted per class, gives one answer.
- **An asset class below its classification.** Allowing it would make the level
  mean nothing for that class. Lower the level, or split the class.
- **Several kinds of harm on one risk.** One rating would then cover two
  consequences, and the baseline would have to pick the worst. Two scenarios rate
  each on its own.
- **Classification as free strings.** `#Dimensions.sensitivity` already does this.
  A string carries no impact, so nothing can derive severity from it.
- **Applicability groups on classification levels.** An earlier draft let a level
  name the control groups its data calls for, so a tool could check a policy's
  selection against it. Proposal 0008 makes the requirement set the only place that
  selects, and a level that names groups is a second selection. The policy's scope
  asset carries the level in its `applicability` instead.
- **Applicability chosen in the policy with no reason.** Today's behavior: the
  policy picks `tlp-red` and the reason is recorded nowhere.
- **`asset-rules` as a top-level policy field.** An earlier draft did this. On
  `#Scope`, the same assets also describe a register's scope.
- **Resource rules beside scope dimensions.** The previous draft kept the scope's
  dimensions and added rules naming an asset class. Scope is now the assets alone,
  and facts about them live on their class in the register.
- **The policy's controls must equal the candidates.** That would need a
  `RiskCatalog`, which best-practice policies don't have, and would stop a policy
  from being stricter than its risks.
- **Labels on resources as the only way.** Every evaluator would need to know the
  risk catalog and tag every resource, and new resources would have no class until
  tagged. Selectors caught a new bucket and every OpenSSF repository with no labels.
- **Scope dimensions that select resources.** They are free strings people already
  use to describe scope; a second meaning would change how existing policies read.
- **Capabilities as the only scope.** That finds threats but not what they harm, so
  it can't rate a risk. An earlier draft offered a `capabilities` dimension for
  policies with no `RiskCatalog`; scope is now assets only, and the capabilities
  exposing an asset come from its class.

### Assessment, treatment and residual risk

- **Residual in the `RiskCatalog`** (suggested in gemaraproj/gemara#636). Fine for
  one register and one policy. With several policies picking different controls, one
  residual is wrong for all but one, so each policy states the residual its controls
  leave.
- **Treatment in the `Policy`.** The previous draft kept treatment in the policy's
  `risks`, and a commenter on gemaraproj/gemara#636 suggested the policy record the
  decision, since several policies can share one risk. This proposal records the
  choice of treatment (mitigate, accept, share or avoid) with the assessment, as a
  risk register or treatment plan usually does. The policy selects the controls that
  carry out a mitigation (`mitigates`), states the residual it expects and records who
  accepted what's left. Several policies can cite the same register risk, each with
  its own controls and target; only policies that want different kinds of treatment
  for one risk need separate registers.
- **Rating in the `Policy`.** An earlier draft rated each risk in the policy, in an
  `assessments` list. A rating is an output of the assessment, and ISO 31000 and
  ISO/IEC 27005 keep it apart from treatment. It also made the policy an input to
  its own risk picture: choosing `tlp-red` judged impact, and impact lived in the
  catalog (the cycle in gemaraproj/gemara#636). With the rating in the register, the
  policy only cites it.
- **Controls listed on the mitigation.** An earlier draft did this as well as
  selecting them in the requirement set. Two links can disagree; one can't.
- **Keeping the `Policy`'s `risks` beside the register's treatments.** It would spare
  every existing `Policy` with risks a break, but then two places would decide
  treatment. This proposal takes the break (see [Schema Compatibility](#schema-compatibility)).
- **Ratings that count existing controls.** The previous draft rated risk with the
  controls already in place counted, and recorded none of them. Those controls are a
  policy's, so the register's rating depended on a policy in meaning, the target
  could count a control the rating already counted, and a failed control could leave
  a risk above its rating. Naming the counted controls on each risk would fix the
  arithmetic but keep the dependency. Inherent ratings remove it.
- **Redefining `#Risk.severity` as baseline impact.** An earlier version did this.
  It changes what existing files mean and mixes impact with level of risk.
- **Detectability as a rating.** FMEA scores it separately; neither ISO 31000 nor
  NIST SP 800-30 rates it separately, and detection bears on likelihood or impact. A
  second four-level scale beside likelihood would read backwards. Open question 18
  leaves room for it.
- **Transferred and delegated risk.** An earlier version had both. ISO 31000 calls
  the treatment sharing, and no common standard defines delegated risk.
- **Accepting a risk that does no harm.** An earlier version accepted public reads
  of the public files bucket. With no consequence there's nothing to carry, and an
  acceptance would leave an open finding every day. Scoping it out says the policy
  doesn't govern it.
- **A criterion with an operator and a value.** The previous draft had `operator`
  and `value`. Bounds read the same way as a score range and need no operator list.
- **A criterion that names its plan.** The previous draft did. It made the register
  name a policy, so references no longer ran one way.

### Findings, weaknesses and severity

- **Severity from the risk alone, or the flaw alone.** The risk alone rates a minor
  misconfiguration on a critical asset as critical. The flaw alone rates a critical
  vulnerability on a public-files bucket the same as one on customer records. The
  lower of the two gets both right; open question 29 leaves room for an organization's
  own matrix.
- **Fixed weights per control.** Common in triage tools, but the weights stand in for
  business impact without knowing what's at stake, so the same failure on two very
  different resources gets the same weight. Audit findings take their weight from
  the policy's requirement set (proposal 0008), next to their degree, and a tool
  ranks them.
- **Taking evaluation logs at face value.** Reading the latest or first log makes the
  result depend on which one a consumer happened to read.
- **A `Weakness` artifact or catalog.** Most weaknesses are facts that follow from
  existing artifacts. Authoring them would duplicate those facts and drift. A known
  type is referenced through a CWE mapping.

## Drawbacks

- It adds a lot of optional surface to the `RiskCatalog` and `Policy`. Most users
  won't need most of it, and the schemas get harder to read.
- Structured ratings can look more precise than they are. A required `rationale`
  keeps the reasoning next to each rating.
- Settling disagreeing logs can hide a real failure behind "Needs Review". Keeping
  every source log on the finding reduces this but doesn't remove it.
- The tool rules are documented, not enforced, so tools may still disagree.
- It doesn't adopt the detectability rating gemaraproj/gemara#636 asks for, and it
  narrows that issue's request for an asset list.
- Three `#Risk` changes break existing register files: the `impact` rename, the
  all-or-nothing rating and `group` as a reference. Every existing `RiskCatalog`
  with risks needs re-rating, and its producers need the migration in
  [Schema Compatibility](#schema-compatibility).
  This is the first proposal to rely on the experimental minor-release path for a
  break this wide.
- A register rates and treats a risk once for its scope, so there are more
  registers: a service that rates or treats a risk differently needs its own
  register extending the shared one, or a split asset class (open
  question 8).
- Moving treatment out of the `Policy` breaks every `Policy` with `risks`.
- Inherent ratings ask the assessor to set aside controls that are already running,
  which departs from how ISO/IEC 27005 and NIST SP 800-30 analyse risk (see
  [Terms](#terms)). Registers that counted them are re-rated, and every control that
  lowers a risk has to be selected in a policy to count, including ones nobody would
  call new.
- A residual names who accepted it, and a tool checks that against the risk's
  accountable owner, so in practice every risk a policy carries needs an `owner`.
- Qualified references make register files longer: a risk's asset classes and
  category, and an asset class's classification, each name their register.
- The findings use cases (UC10 to UC14) depend on gemaraproj/gemara#626 (unmerged) and issue #485, and its settling
  rule (UC10) has no basis since the conflict-resolution strategies it was built on
  were proposed and not adopted (open question 29). As drafted, #626 requires
  `severity` on every enforcement finding; under proposal 0013 the core drops it and
  enforcement findings use `degree`.

## Open questions

Questions that depend on another are listed under it. Points that are decided are
collected in a short Settled list at the end of each group.

### Across the proposal

1. **A numeric tolerance.** Tolerance is ordinal, `max-severity` on the `#Severity`
   scale, and a quantitative score reaches it through `risk-criteria`
   `score-mappings`. Should a category also carry a numeric `max-score`?
2. **A policy pinned to an older register.** A policy references a register at a
   version. When a later version changes a treatment the policy carries, such as
   turning a mitigation into an acceptance, what should a tool report, and does the
   policy's residual still stand?
3. **An authorization decision.** A policy's residual now records the risk owner who
   accepted it and when (ISO/IEC 27001:2022 6.1.3(f)). NIST SP 800-37 goes further: an
   authorizing official decides, after the assessment, whether the system may operate
   given its actual residual risk, with conditions and an expiry (task R-4), and keeps
   that authorization current (task M-6). Nothing here records that. Options: a later
   artifact that cites the register, the policy and the audits of its governed
   targets, or a roll-up of them, at their versions and records the decision,
   conditions, role, date and expiry; a section of the `AuditLog` owned by an
   authorizing role; or leave it to the tools that run authorization. Recommended: a
   later artifact, proposed once the `AuditLog` (proposal 0013) lands.
4. **Review triggers.** Only an acceptance has a review, its `frequency` is free text
   ("monthly", "every release", "P1Y"), and a risk has no review date. A tool can't
   tell when a register or a policy is due for review, or work out the period UC12's
   "no log this period" needs. Options: type `frequency` as an ISO 8601 duration or a
   short list of events, give `#Risk` a review, and document the triggers as tool
   rules (for a register: a review date passed, threats gained, risk criteria changed;
   for a policy: a newer register version, actual residual above tolerance, a
   criterion breached); or add review dates to risks only. Recommended: the first
   (ISO/IEC 27001:2022 8.2; NIST SP 800-37 M-1 to M-4; NIST SP 800-137 §3).
5. **A register version citing an audit.** After an audit, the risk owner may change a
   treatment, such as accepting what a failing mitigation leaves, in a new register
   version. Should that version cite the audit that prompted it, for example in the
   treatment's justification or evidence? That edge points upstream, from a register
   to an audit that cites an older version of the same register. It forms no cycle,
   because versions are pinned, but it is the one reference that runs against the
   flow. Options: allow it as evidence on a treatment; or keep the link in prose. No
   recommendation yet. The prototype's stress test hit this with a rating, not a
   treatment: a register was reassessed on new exposure evidence and cited the audit
   that surfaced it, which CUE accepts. Under the settled point below on what an audit
   feeds back, that is a reassessment the audit prompted; whether it may cite the
   audit is this question.
6. **Tier 2.** NIST SP 800-39 §2.2 manages risk at three tiers: organization, mission
   and business process, and system. Registers here have two, an organization register
   and scoped registers that extend it, and a register has one parent. Should a
   mission or business process register sit between them, which means a chain of
   `extends`, or is that tier out of scope? Options: allow a chain, with each child
   inheriting its parent's context; or keep two tiers and leave tier 2 to the
   organization register. No recommendation yet.

Settled:

- **What `extends` means.** A child register inherits its parent's context only:
  classifications, asset classes, risk categories and risk criteria. It never inherits
  risks or treatments, so it treats only its own risks, and a parent's treatment never
  applies in the child. A reference into the parent is an `#EntryMapping`, and a child
  may not redeclare a parent's id (UC2). Only a tool can catch a redeclared id: each
  file validates alone, and the pair breaks the rule.
- **What an audit feeds back.** Register ratings are of inherent risk, before any
  control. A policy version selects all the controls and states the target residual,
  and an audit of that version records the actual residual. The actual residual feeds
  the next policy version and never a register rating. An audit that finds the
  assessment itself wrong, such as a missed threat, an unassessed asset or misapplied
  criteria, prompts a reassessment, and ratings change only through that. The risk
  owner can revisit a treatment at any time, including after an audit, in a new
  register version; whether that version may cite the audit is open question 5. An
  audit finding's `risk` names the risk the actual residual is about and informs no
  rating; whether the residual repeats it as `assessed-risk` is proposal 0013's open
  question 11.

### Assets and classification

7. **Selector fields.** `uri`, `id` and `environment` are what every resource has
   today. Platform tags or owners would make selectors more precise but need new
   fields on `#Resource`.
8. **How far a risk reaches within the scope.** A risk has no scope of its own. "Not
   the warehouse" can only be said through asset classes. When two units hold the same
   kind of data and only one is exposed, the register needs a split asset class, which
   UC2 argues against, or one register per unit. The same holds across services that
   share a risk: where one holds low-value data, its lower impact ends up in that
   policy's residual rationale, not in a rating. UC11's motivating case, a failed
   check on product images against one on customer records, depends on this: it holds
   only when the two classes have separate risks or the low-value class is scoped out.
   `RSK-OBJECT-READ` names both classes and is rated once, so a policy that governs
   both would rate a failed check on either the same. Should the proposal say that
   asset classes alone carry a risk's reach, or give `#Risk` a narrowing scope? The
   prototype's stress test shows a sharper case: a parent register and its child both
   scope the same asset, one under a mitigation and one under an acceptance of a
   separate risk. Each register is consistent on its own, and nothing says which
   applies to the asset.
   - **An acceptance's own scope.** On `main`, an accepted risk has `scope`. The
     prototype dropped it when treatments moved to the register, since the register is
     scoped. Does an acceptance still need its own scope inside the register's, to
     accept a risk for some assets and not others?
9. **Linking the register's categorization to a catalog's rigor levels.**
   Applicability groups come in two kinds. Rigor levels, such as baselines, TLP-style
   handling levels and maturity levels, follow from risk data. Kind groups, such as a
   technology or product class, follow from facts about the asset. Today the policy
   author asserts the rigor level on a scope asset, and a reviewer checks it against
   the register's classification. Options: (a) an organization-authored
   `MappingDocument` from a classification or impact level to a catalog's groups; (b)
   a mapping in the register; (c) leave it to review. Recommended: (c) for now, with
   (a) as the direction if automation needs it.
   - **A case that reopens ordering.** Proposal 0008 rejects computing membership from
     an order of levels. If a link is added, is there a case where an "at least"
     comparison, such as `tlp-red` meeting a call for `tlp-amber`, is needed and
     listing every group that applies doesn't suffice? Options: listed groups only; or
     an ordered list of groups in the control catalog that a comparison could use.
     Recommended: listed groups only, until a case needs order.
   - **What the high-water mark is checked against.** A tool computes the scope's
     high-water mark, but nothing uses it. FIPS 200 §4 and NIST SP 800-53B select one
     baseline for a system from its categorization. Options: a link from the mark to a
     catalog's rigor levels, as above, and a tool checks the policy's selection
     against the mark of its scope; or the high-water mark is reported only.
     Recommended: report only, until a user needs a scope-wide check.
   - **How a raised impact reaches selection.** If a link is added, one keyed on
     classification never asks more of an asset class that raises one objective above
     its level. Invoice records are `restricted`, but their class raises integrity to
     Critical. Options: link from criticality per kind of harm as well as
     classification; key the link on asset class; or accept that a raised objective is
     answered by the risks and their mitigations, not by the level. Recommended: no
     recommendation yet.
10. **Whether `scope` is required when risks are rated.** A rating means little
    without saying what was rated. Requiring `scope` whenever `risks` are rated makes
    that explicit, but every existing register with risks would need one. The
    prototype requires it.
11. **When the level check runs.** The check that a selected level is one some scope
    asset carries has two gaps:
    - **How an exclusion relates to in-scope assets.** An exclusion in `scope.out`
      names no asset, and which assets it overlaps is left to a tool against the real
      resources. So a level still counts as carried even when exclusions remove all of
      an asset's resources. Should an exclusion name the assets it narrows, or should
      a tool report an asset left with nothing?
    - **A policy with no scope assets.** The check that a selected level is one some
      asset carries applies only when the scope names assets. A policy with no assets,
      such as one with no `RiskCatalog`, selects any level unchecked. It also has no
      governed targets, so the audit-in-scope and coverage tool rules can't run for
      it. Should a policy that selects a level be required to list assets?
12. **The published shape of a register's `extends`.** A register extends one parent,
    with the same single-mapping shape as a `Policy`'s `extends`. The prototype keeps
    the one-element list that `#Catalog` declares and enforces one parent with a
    check, because the JSON Schema generator cannot express a list limit. Should the
    published schema use the single mapping, which means `RiskCatalog` stops taking
    `extends` from `#Catalog` or `#Catalog`'s `extends` changes, or keep the list with
    the check until the generator supports it?
13. **What the attack surface gives likelihood.** The attack surface is recorded only
    as "an asset class relies on a capability". How exposed a capability is in the
    assessed scope, and how capable and motivated the threat sources are, live only in
    a risk's `rationale`, so a method has nothing structured to compute likelihood
    from. Options: the register records an exposure level per capability in its scope,
    as the output of attack-surface analysis; `#Risk` gains structured likelihood
    factors that name threat and vector ids; or likelihood stays a judgment, with
    `evidence` required when it is set. Recommended: an exposure level per capability,
    the attack-surface input the data flow already draws (NIST SP 800-30 Tasks 2-1,
    2-3 and 2-4).
14. **Whether `harm` is required with a rating.** `harm` is optional, so a rated risk
    can name no kind of harm, and a tool can't work out its baseline impact. Options:
    require `harm` whenever a rating is set; or keep it optional and treat the
    baseline as unknown (principle 4). Recommended: require it with a rating.
15. **Approving the categorization.** The classification of each asset class, and the
    high-water mark a tool computes for a scope, are approved by nobody and carry no
    date. NIST SP 800-37 C-3 has the categorization reviewed and approved. Should the
    register record who approved its classifications and when, as a policy's residual
    now does? Options: an approver role and date on the register's classifications; or
    leave approval to the register's version history. No recommendation yet.
16. **Register scope and policy scope.** A register lists the assets it assessed and a
    policy the assets it governs, and nothing says the two agree. A policy can govern
    an asset no register assessed. Should a tool report a policy scope asset that no
    cited register's scope covers (NIST SP 800-37 P-11, the authorization boundary)?
    Options: a tool rule that reports it; or leave it to the policy author.
    Recommended: the tool rule.
17. **A child register's own criteria and dimensions.** A child inherits its parent's
    risk criteria. A class's `sensitivity` is a list of bare ids that would have to
    reach the parent's classifications. Options: a child may not declare
    `risk-criteria`, and `sensitivity` is checked by a tool; or `sensitivity` becomes
    `#EntryMapping`s. Recommended: a child declares no `risk-criteria`.

Settled:

- **Where classification schemes live.** In the `RiskCatalog`. An organization that
  wants one scheme everywhere keeps it in an organization-wide catalog, and project
  catalogs `extends` it. A separate artifact or the `Lexicon` was considered.
- **The fallback label.** It stays. Evaluators that already know a resource's asset
  class, for example from a platform tag, can record it, and the policy's scope still
  wins when both exist.
- **An asset class catalog.** gemaraproj/gemara#636 asks for one. Asset classes stay
  in the `RiskCatalog` until a second user needs the same classes; then generic
  classes such as customer personal data can move to a shared catalog, with
  classification and criticality staying in each organization's `RiskCatalog`.
- **One level per scale across assets.** A level any in-scope asset carries binds
  every asset the policy governs, so a policy whose assets sit at different levels,
  such as `tlp-amber` and `tlp-red`, splits into one policy per level (proposal 0008,
  Membership). Whether a check enforces this is proposal 0008, open question 8.
- **The baseline rule.** An asset class's `baseline-impact` raises its
  classification's and never lowers it. CUE enforces this for the register's own
  classifications; against a parent's, it is a tool rule.

### Assessment, treatment and residual risk

18. **Organization-defined scales.** `#Impact` and `#Likelihood` are fixed four-level
    enums, while classification levels are the organization's own. Risk criteria give
    the shared levels numeric values. Should the levels themselves be defined by the
    organization, and would that bring back a separate detection rating for those who
    want one? Today an organization that rates consequence × probability ×
    detectability still sets impact and likelihood, and puts detectability in
    `rationale`.
19. **A mitigation no policy carries.** A mitigation lists no controls, so one that no
    policy's justification names has no controls behind it. The check spans files, so
    CUE can't make it. Should the tool rules include it?
20. **A risk in more than one category.** A risk that is both a security and a
    compliance risk has one `group` and is judged against one `max-severity`. Should a
    risk name more than one category, and if so, which tolerance judges it?
21. **Residual checks and copies.** Within tolerance is a tool rule ([What tools work
    out](#what-tools-work-out)). A target residual should also be at or below the
    register's inherent rating. An audit finding copies two values from the policy,
    its residual's `target-residual` and its `weight`, and the copies can drift.
    Options: keep the copies, since an audit is a snapshot, and add tool rules that
    the target is at or below the inherent rating and that each copy equals the
    policy's value; or drop the copies and derive them. Recommended: keep the copies,
    with the tool rules.
22. **Where a measured criterion value is recorded.** A plan names the criterion it
    measures, and its parameter carries a value. The finding that a criterion was
    checked against records the value in `parameters` ([Validated
    findings](#validated-findings-enforcementlogcue-after-gemaraprojgemara626)), but
    an assessment log has no structured field for it. And a criterion that no plan
    names is never measured. Should a tool report it? `#Parameter.value` also means
    two things, a threshold a criterion compares against and a score the plan
    recorded. Options: drop `value`, since the criterion holds the threshold and the
    finding the measurement; or split it into two fields. Recommended: drop it.
    - **Criterion ids across the register.** A plan names a criterion by the
      register's id and the criterion's id. The prototype makes criterion ids unique
      across the whole register, not within one acceptance, so the pair is
      unambiguous. Should it?
23. **One target residual per risk.** A residual is stated per policy and per
    treatment. UC6 leaves open whether the target for a risk is the residual on the
    last treatment in its chain, the prototype folds an acceptance's residual into its
    mitigation's, and several policies can carry one mitigation, each with its own
    residual. So within tolerance per risk, and the audit's comparison, have no single
    input. Options: a tool rule that a risk's target is the highest residual over all
    its treatments across the policies citing that register version, the worst case,
    in line with principle 4; `#PolicyResidual` names the risk and lists the
    treatments it counts; or keep the chain rule and make the prototype follow it.
    Recommended: the highest-residual tool rule (ISO Guide 73 3.8.1.6; NIST SP 800-37
    R-2).
    - **Combined treatments in one register.** A risk may carry more than one
      treatment kind in one register: mitigated and shared, or mitigated with the
      remainder accepted. ISO/IEC 27005 combines options this way, and the prototype
      allows it. Should "one treatment decision per risk per register" mean one set of
      decisions, as here, or one option? The answer feeds the question above.
    - **Aggregating residual risk.** A policy states residuals one treatment at a
      time, and an audit records one actual residual per treatment for its one target.
      Across one policy's governed targets, the aggregate is a tool roll-up of the
      per-target actuals, and the schema records nothing for it. What remains: an
      aggregate across policies or products, such as one weakness across many
      products, and whether Gemara records it. The question above, one target per risk
      across policies, is the first step.
24. **A rating a tool can recompute.** `method` is free text, `risk-criteria` has no
    id, and a rating has no date or assessor. The store register rates against a
    "Store 4x4 risk matrix" it doesn't declare. A tool can't tell a rating computed
    from the matrix from one set by hand, or know when it was made. Options: `method`
    becomes an `#EntryMapping` to an identified criteria set, `#Risk` gains `assessed:
    {date, by}` with a role, and a tool reports a severity the matrix doesn't give;
    don't store `severity` when a matrix is cited, and derive it; or document only.
    Recommended: the first (ISO/IEC 27001:2022 6.1.2(b); NIST SP 800-30 Task 2-6).
25. **Provider and common controls.** A policy holds its own controls and those it
    inherits through `extends`, which is settled: a child policy inherits its parent's
    requirement set, and an inherited control counts once the child ties it to a
    treatment with its own `mitigates`. A control run outside that chain is not. A
    platform team's MFA serving ten systems can carry their mitigations only if the
    platform's policy cites all ten registers, which inverts ownership, or each system
    selects and plans the control again. A share records a financial transfer, not
    "the provider's controls carry this". Options: document the consumer pattern as a
    tool rule, where the consumer's policy selects the provider's control with
    `mitigates` and its plan or evidence cites the provider's evaluation log or audit;
    add `provided-by` on a control selection, naming the provider's policy; or defer.
    Recommended: the tool rule, tested on the example (NIST SP 800-37 P-5 and S-3;
    NIST SP 800-53 Rev. 5, control implementation approaches; NIST SP 800-161r1). The
    prototype implements inherited controls and nothing for provider or common ones,
    so this is still undecided.
26. **Rating fields no computation reads.** `scale` and `reach` are recorded beside
    `impact` but feed no rule, and `impact` is rated on its own. `#Risk.rank` on
    `main` is in the same position. Options: drop them and keep the facts in
    `rationale`; or keep them as structured context for methods to read. Recommended:
    drop them.
27. **Implementation status.** A requirement set with justifications reads like a
    statement of applicability, but it doesn't say whether each selected control is
    implemented or planned, which ISO/IEC 27001:2022 6.1.3(d) asks for. Should a
    control selection carry an implementation status, or is that the audit's to say?
    Options: an optional status, implemented or planned, on a control selection; or
    leave status to evaluation and audit. No recommendation yet.
28. **Checking who accepted.** Two gaps stop a tool from checking that the right
    person accepted a risk or a residual:
    - **Who holds a role, across files.** A residual's `accepted-by` is a role in the
      policy, and the tool rule checks that its holder is the register risk's
      accountable owner. Roles and parties are local to each file, so the rule has no
      shared identity to compare. The example works only because both files declare
      parties with the same ids. Options: a shared stakeholder artifact that policy
      and register both cite; `accepted-by` as an `#EntryMapping` to the register's
      owner role; or matching party ids, documented as a tool rule. Matching ids alone
      also lets a role shared by an owner and a non-owner pass. Recommended: no
      recommendation yet. In the prototype's stress test, all three policies citing a
      shared register fail the rule: in one, the accepter's role is held by someone
      other than the risk owner, and in the other two the risk has no owner at all.
      CUE accepts every file.
    - **Organization-wide acceptance rules.** Acceptance criteria are written per
      acceptance. An organization's rule for who may accept what, such as "a system
      owner may accept Medium, only the CISO High", has no place, so a tool can't
      check that an `authority` or a residual's `accepted-by` was entitled to accept
      it. Should the risk criteria carry such rules (ISO/IEC 27005:2022 6.4.2; ISO/IEC
      27001:2022 6.1.2(a))? Options: acceptance rules in the risk criteria, mapping a
      severity to the roles that may accept it, checked by a tool; or leave them to
      the organization's process. No recommendation yet.

Settled:

- **Appetite and tolerance in the comments.** `appetite` states the category's
  attitude only, and `max-severity` is the tolerance a residual is judged against.
- **An exclusion justified by an acceptance.** An excluded control's justification
  names the register acceptance it relies on in `accepts`, and `mitigates` names
  mitigations only (proposal 0008). That is tailoring down (NIST SP 800-53B): a
  planned acceptance, not an exception (`Waived`). Exceptions are out of scope.

### Findings, weaknesses and severity

29. **Which of UC10 to UC14 this proposal keeps.** UC12 needs no schema change and
    UC14 uses the `AuditLog` from proposal 0013. The others have no foundation yet:
    UC10's strategies and method rank were to come from gemaraproj/gemara#482, which
    was closed; UC11's result has no field to go in, and UC13's reason codes don't
    exist (both below); and all three sit on gemaraproj/gemara#626 (unmerged) and
    issue #485. Options: keep UC12 and UC14 here and move UC10, UC11 and UC13, with
    `base-severity`, `sources` and `resolution`, to a later proposal once #626 lands;
    keep them all and add a field for the risk-adjusted severity; or keep them as tool
    views only. Recommended: keep UC12 and UC14, move the rest. The questions below
    are about UC10, UC11 and UC13, and move with them if they move.
    - **Where validated findings live.** In the `EnforcementLog`, as sketched, or in a
      separate artifact that enforcement and audit both read. gemaraproj/gemara#170
      described aggregation as its own step.
    - **The name of `assessment`.** `#AssessmentFinding.assessment` now names a
      register risk, though there is no assessment entry any more. Should it be
      renamed `risk`?
    - **Per-control reliance.** Every failed control on a treatment is bounded by the
      same inherent severity. A treatment that says how much it relies on each control
      would rank a failed primary control above a secondary one. The requirement set's
      weights (proposal 0008) may serve, if enforcement reads them too.
    - **Evidence gap causes.** Grouping "Needs Review" by cause needs a cause. A short
      list of reason codes on `#AssessmentLog` would make it reliable.
    - **Combining base severity and risk.** The rule takes the lower of the two.
      Should an organization be able to set its own combination, such as a matrix that
      raises a low-scored flaw on a critical asset, as part of its risk criteria?
    - **Where the risk-adjusted severity is recorded.** Proposal 0013 removes
      `severity` from the shared finding core, and an enforcement finding uses
      `degree`. UC11 still works out a risk-adjusted severity, and `base-severity` is
      a severity on the finding too. Should UC11's result be recorded on the
      enforcement finding under another name, left to tools that sort findings, or
      expressed through `degree`? And does `base-severity` stay?
    - **Unrated risks in the bound.** A risk can be listed unrated. If a failed
      control treats one rated risk (Medium) and one unrated risk, the bound is
      Medium, but the unrated risk might be worse. Under principle 4 the bound is
      partial. Should the finding say so, and how?
30. **An outside plan of action.** Treatment plans and POA&Ms are a non-goal, and
    remediation stays in the tools that track it. But an audit finding's
    recommendation has no due date and no reference out, so an outside plan can't be
    joined to the finding it answers. Options: an optional reference from an audit
    finding to an outside plan item (proposal 0013); or leave it. Recommended: add the
    reference (ISO/IEC 27001:2022 6.1.3(e); NIST SP 800-37 A-6).

Settled:

- **Plan priority and weight.** There is no plan priority. A requirement's weight says
  how much it matters, and ranking findings is a tool view.

## Implementation History

- 2026-12-05: Proposal opened as "Model assets and policy-based residual risk
  acceptance", with an asset inventory in the `RiskCatalog` and typed treatments
  replacing the `Policy` risk lists.
- 2026-12-05: Rewritten as one proposal covering the whole chain. Assets became kinds
  of asset, contextual assessment moved to the `Policy`, the treatment changes became
  additive, and prioritization and multi-source deconfliction came into scope.
  Based on the discussion in gemaraproj/gemara#636 and on
  gemaraproj/gemara#641.
- 2026-12-10: Aligned with ISO 31000, ISO/IEC 27005, NIST SP 800-30 and COSO ERM
  after review. `#Risk.severity` keeps its meaning and impact gets its own scale;
  ratings counted existing controls instead of being inherent; target and actual
  residual replace planned and assessed; tolerance replaces appetite on residuals;
  shared replaces transferred and delegated; reach replaces exposure; detectability
  was dropped. Kinds of asset became primary assets with owners and supporting
  capabilities. Weaknesses were added, with an optional CWE on findings. Public
  files moved out of scope instead of being accepted.
- 2026-12-10: A policy's `asset-rules` became the main way a resource gets its kind
  of asset, matching on fields resources already carry, with a label on the resource
  as a fallback. No asset inventory.
- 2026-12-10: Followed the analysis order in gemaraproj/gemara#636 from assets to
  capabilities to threats. Added a section on how a policy conveys the chain, an
  unassessed weakness state found through capabilities, an optional `capabilities`
  scope dimension, and applicability groups on classification levels, which closes
  the circular dependency raised in that issue.
- 2026-12-10: Kinds of asset became asset classes, and the YAML fields became
  `asset-classes` and `asset-class`. A risk's threats now follow from its asset
  classes' capabilities, narrowed by `threats` where listed. An asset class's
  criticality is its classification's baseline impact, replaced per class, and sets
  a risk's baseline impact. Tools work out candidate controls and guidance from the
  asset classes and risks in scope and check the policy against them. Prioritizing
  findings became risk-adjusted finding severity at Layer 6, with an optional base
  severity on a finding.
- 2026-12-19: An acceptance covers a failed control only when its criteria name the
  finding's plan, and never covers a failure decided by a required method.
  Findings from a run with no policy have no risk-adjusted severity. Recorded what
  this proposal needs from gemaraproj/gemara#626: an optional `severity` documented
  as a level of risk, and an `#Effect` case for a planned acceptance. Added an open
  question on mapping tool scores onto `#Severity`.
- 2026-12-19: Added risk criteria to the `RiskCatalog` — numeric scale values, an
  impact-by-likelihood matrix, and external score mappings — resolving open
  questions 5 and 12. Acceptance criteria and parameters gained typed values, so
  thresholds compare numerically. Assessments and residuals gained evidence
  references. Documented capability-driven control selection and per-context
  policies as how attack-surface focus and deployment-context weighting are
  expressed. Narrowed the quantitative non-goal from ratings to computation.
- 2026-12-19: Validated the snippets against gemara `main` (879a71c) with the schema
  and command test suites and a fixture set covering every rule added here. The
  checks caught four rule comments the OpenAPI projector requires and a finding
  `parameters` map that rejected the numeric scores acceptance criteria compare
  against; it now takes numbers or strings. The regenerated OpenAPI document gains
  624 lines and removes none.
- 2026-12-19: Split into an overview and three parts, assets and classification,
  assessment and residual risk, and findings and severity, each with its own
  example, design details, alternatives and open questions. No content changed;
  open questions were renumbered within each part.
- 2026-12-19: Rewritten around use cases and data flows. Points repeated across the
  parts were collected into Principles and What tools work out in the overview, each
  part was reorganized by use case, and long examples were folded into collapsible
  blocks. No schema, example artifact, open question or decision changed.
- 2026-12-21: Part 1 review. An asset class can only raise its classification's
  baseline impact, never lower it. A risk names one kind of harm. Tools report the
  threats a risk gains through derivation. Closed the open questions on where
  classification schemes live (the `RiskCatalog`, shared by `extends`), the fallback
  label (kept) and an asset class catalog (deferred until a second user).
- 2026-12-21: Reframed from a prototype that builds this proposal with 0008 and 0013
  (gemara branch `prototype/0003-0008-0013`, `docs/prototypes/0003-0008-0013/`). The
  `RiskCatalog` is the risk register, the output of a risk assessment whose inputs are
  the threat model and the attack surface. Each risk carries its own inherent rating
  for the register's scope; the policy's `assessments` list is gone. An organization
  register holds context and scoped registers extend it. The policy keeps treatment
  and target residual, and a mitigation lists no controls: a Risk justification on a
  profile entry is the only link from a control to a risk. Classification levels no
  longer name applicability groups; the policy's profile cites the level instead
  (0008). `asset-rules` became `scope.resources`. The `#Risk` narrative is renamed
  `consequence`, and a rating is all or nothing. Audit findings carry degree, weight
  and band instead of a severity (0013). References run one way, register to audit.
  Open questions from the prototype were added to each part.
- 2026-12-22: Revised from the same prototype's next round. The register records the
  treatment decided for each risk, mitigated, accepted, shared or avoided, with
  authority, criteria and review, and the `Policy` has no `risks`. The policy's
  controls carry a mitigation through `mitigates` in their justification, and its
  `residuals` state the residual for each treatment it cites. Ratings count the
  controls already in place (reversed below). Scope is a list of assets, in the
  register and the policy. An acceptance criterion is a bound, and the plan that
  measures it names it. Audit findings carry degree and weight; there is no band or
  plan priority. Added open questions.
- 2026-12-22: Revised after an adversarial review against ISO/IEC 27001, ISO/IEC
  27005 and the NIST RMF. The register rates inherent risk, before any control; the
  policy selects all the controls for its scope and states the target residual; the
  audit of a policy version records the actual residual against that version's
  target. Audit results never feed back into register ratings; the risk owner can
  still revisit a treatment. A policy's residual records who accepted it and when,
  and an acceptance's authority is required. The register's risk criteria map
  classification levels to the applicability groups of a control catalog a policy
  must select, which a tool checks a policy's selection against. A child register
  inherits context only, and references that can reach a parent name their register.
  The review's other findings were added as open questions.
- 2026-12-22: Revised after a final review against the Gemara model. An exclusion
  names the register acceptance it relies on in `accepts`, and `mitigates` names
  mitigations only: a planned acceptance, not an exception (`Waived`). A level any
  in-scope asset carries binds every asset the policy governs. An inherited control
  counts toward a child policy's target residual only when the child ties it to the
  treatment with its own `mitigates`. An audit's control results never change
  ratings, but an audit that finds the assessment wrong prompts a reassessment. Added
  the relation to the Gemara model, and stated that inherent ratings depart from
  ISO/IEC 27005 and NIST SP 800-30 on purpose. The actual residual is per target, and
  a policy-level view is a tool roll-up; added tool rules for audit coverage, an
  audit's target within the policy's scope, and matching aliases across files by
  `metadata.id` and `version`. Gemara models no system topology: the high-water mark is
  the maximum across the asset classes in a policy's scope. Coverage pairs a governed
  target only with the target residuals whose risk names its asset class. A register
  for one scope is a scoped register. Settled part 1 open question 8 and part 2 open
  question 14, and partly settled part 2 open question 2.
- 2026-12-22: Merged the overview and its three parts into one file that follows the
  proposal template's section order. The use case tables, intros and open questions
  were combined, and the open questions renumbered into one list. No schema, example,
  decision or open question changed.
- 2026-12-22: Dropped the register's mapping from classification to applicability
  groups (`applicability-mappings`) as too complex. A policy author puts the level on a
  scope asset, and a reviewer checks it against the classification. Open question 13
  now asks how to link the register's categorization to a catalog's rigor levels.
  Classifications, baseline impact, raise-never-lower and the high-water mark stay.
- 2026-12-22: Made review-ready. Added an Overview, framed as a correction to the
  `RiskCatalog`, `Policy` and `AuditLog`, and a plan for landing the change with 0008 and
  0013 in two phases: the register and the `Policy` together, then the audit. Trimmed
  the open questions from 56 to 30: questions that depend on another are listed under
  it, near-duplicates are merged, and settled points are collected per group. No
  schema, example or decision changed. The migration in Schema Compatibility now starts
  from `main`, which has no residual, no `within-tolerance` and no link from a control
  to a risk, and requires `justification` and `authority` on an accepted risk.
