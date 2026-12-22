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

In GRC, applicability is a justified decision an organization makes about itself: which requirements
bind what it governs, and why. Gemara records part of that decision today, in tool configuration as
often as in a Policy, and none of the why. Its schema also blurs applicability with scope, and points
from one artifact to another's entries in several inconsistent ways.

This proposal treats applicability as that justified decision, made in a Policy in three parts:
which frameworks the Policy adopts, which entries from each it includes, and which requirements
within a control apply. Applicability belongs only to entries that can become requirements: assessment
requirements, and guidelines once a Policy binds them. A control or guidance catalog declares
**applicability groups**, pre-built answers for common situations such as a maturity level or a data
classification, and each entry lists the groups it belongs to. A Policy's **requirement set**, its
`requirements` field, is the one place that selects, and it says why. Logs record the decision and
never make one.

Three parts of a Policy each get one job. **Scope** lists the governed assets and the applicability
groups each one carries; it supplies facts about them and never selects requirements. The
**requirement set** decides what binds them and why, and how much each requirement matters. It has
two lists: `guidance`, the obligations the Policy adopts, and `controls`, the controls it selects.
It is what a Policy that extends this one inherits. It is not the Layer 2 assessment requirements a
control catalog holds. **`extends`** builds on one other Policy's requirement set, which the Policy
may add to but not reduce. Today `imports` and tool configuration each do part of the requirement
set's job; this proposal gives that job to `requirements` alone.

The proposal also gives every cross-artifact pointer one shape, moves applicability groups off the
metadata shared by every artifact type, removes applicability from vectors and mapping targets, and
makes scope a list of governed assets. It defines what a justification states: the guideline a
control implements, the register mitigation it carries, or, on an exclusion, the register acceptance
it relies on. [gemara#641](https://github.com/gemaraproj/gemara/issues/641) covers a rationale on
exclusions; this proposal widens it to selections with `implements` and `mitigates`, which
enhancements#3 depends on. It describes meeting obligations
through a harmonized set that implements them, and leaves computing their coverage to a follow-up.
Obligations, the assets in scope, and the organization's risk register (the output of its risk
assessment, with the treatment decided for each risk,
[enhancements#3](https://github.com/gemaraproj/enhancements/issues/3)) are inputs to the decision;
tools may suggest, but only `requirements` selects. The requirement set also weights requirements, so
a tool can rank an audit's findings by weight and degree
([enhancements#13](https://github.com/gemaraproj/enhancements/issues/13)).

Enhancements#3 tracks proposal 0003 (assets, risk assessment and residual risk), and
enhancements#13 tracks proposal 0013 (the AuditLog).

## Motivation

Applicability is being decided across several open issues and pull requests on guidance selection,
mapping targets and reference docs, including
[gemara#653](https://github.com/gemaraproj/gemara/issues/653),
[gemara#706](https://github.com/gemaraproj/gemara/issues/706), and
[proposal 0005](https://github.com/gemaraproj/enhancements/pull/6). Those threads depend on each other,
and none of them can settle it alone.

### Pointers between artifacts have no single shape

`reference-id` is meant to name an entry in the artifact's own `metadata.mapping-references`. Some
pointers follow that, and some do not:

| Pointer | Today |
|:---|:---|
| `#EntryMapping` (evidence, Policy risks, guideline `extends`) | `reference-id` + `entry-id`. Consistent. |
| MappingDocument source and target | `reference-id` + `entry-id`. Consistent. |
| `#MultiEntryMapping` (catalog `imports`, AuditLog `criteria-reference`) | `reference-id`, then `entries: [{reference-id}]`: an entry id sits in a field named `reference-id`. |
| Policy `imports.catalogs` and `imports.guidance` | `reference-id`, with entry ids as bare strings in `exclusions` and in constraint `target-id`. |
| Assessment plan | `requirement-id` alone: no `reference-id`, so it cannot say which imported catalog the requirement comes from. |

Catalog `imports` and Policy `imports` share a name and do different things: one pulls entries into a
catalog, the other adopts a catalog's requirements. A careful reader who follows these shapes can
arrive at a structure that is valid but means something else. Put plainly (scope is what is governed,
applicability categorizes requirements, groups are like control families), the model is clear. The
schema should say the same thing without needing the explanation.

### The schema defines applicability six ways

Each place that carries `applicability` describes it differently:

| Where | What its comment says |
|:---|:---|
| `metadata.applicability-groups` | "classify within this artifact to specify scope" |
| Assessment requirement | "situations where this text functions as a requirement" |
| Guideline | "contexts in which this guideline applies" |
| Vector | "contexts in which this vector can manifest" |
| Mapping target | "contexts in which this target mapping holds" |
| `#AssessmentLog` | "elevated from the Layer 2 Assessment Requirement to aid in execution and reporting" |

The Policy `#Scope` and `#Dimensions` comments then define scope as "applicability", while the
metadata comment defines applicability as "scope". This is history: early Layer 3 put in-scope and
out-of-scope filters on each imported catalog, so scope did the selecting. Scope later moved to the
Policy as a description of what it governs, and the comments did not change. `scope.groups` has no
comment at all, and its name invites selecting catalog entries through it.

### Applicability is a justified decision

Across GRC frameworks, applicability has the same three traits:

- **The organization makes it,** about its own environment, not the catalog author.
- **It is made requirement by requirement.** An ISO 27001 Statement of Applicability lists every
  Annex A control as included or excluded. PCI DSS asks for an explanation of each requirement marked
  not applicable. NIST SP 800-53B tailoring applies scoping considerations control by control.
- **It is justified.** The reasons are obligations (law, contract, or a framework adopted
  voluntarily), risk (ISO 27001 derives the Statement of Applicability from risk treatment), or
  facts about what is governed (what it has, and how it is classified).

What a catalog offers is a starting point for that decision: a named set of requirements for a
category of system, which the organization adopts and then tailors. Established frameworks use
different words for each half:

| | Offered by the catalog | The decision | Reusable decision |
|:---|:---|:---|:---|
| CIS Benchmarks | profile ("Level 1 – Server") | (none) | (none) |
| OSCAL | profile | profile, then the SSP for one system | profile |
| NIST SP 800-53B | baseline | tailoring, giving a tailored baseline | overlay |
| ISO 27001 | (none) | Statement of Applicability | (none) |

Gemara keeps the term it has for the offered half: a catalog declares applicability groups. They are
not baselines: a group is a level on an ordered scale, and each entry lists every level it belongs
to. TLP levels classify data and maturity levels are targets. CIS server and workstation profiles are
not levels; they say what kind of system is governed. For the decision, Gemara uses a Policy's
**requirement set**, which plays the part of an OSCAL profile. Converting a Policy into an OSCAL
profile is already requested in [go-gemara#178](https://github.com/gemaraproj/go-gemara/issues/178).

OSCAL does not define applicability. A catalog carries none, a profile selects and modifies controls,
and a system security plan records what is implemented, so applicability is whatever the profile and
plan say. OSCAL also does not link controls to threats or risks; risk appears only in assessment
findings. It can record what was selected, but not the risk behind it. Gemara can do more. Controls
link to the guidelines they implement and the threats they mitigate, and a risk register records the
treatment decided for each risk, so the reason for a decision can be traced to an obligation or a
risk. What Gemara is missing is a place to state the reason, tracked in
[gemara#641](https://github.com/gemaraproj/gemara/issues/641) for exclusions.

### The schema invites tagging

`applicability` is the only multi-valued list on a catalog entry, it is required on assessment
requirements, and its comments read like a general tag. So it collects every tagging need. Of the
published catalogs we found, three use it as groups a Policy selects from and the rest use it as tags:

| Catalog | Type | Values | Read as |
|:---|:---|:---|:---|
| FINOS CCC | ControlCatalog | `tlp-clear` … `tlp-red` | applicability groups by data sensitivity |
| OSPS Baseline | ControlCatalog | `maturity-1` … `maturity-3` | applicability groups by project reach |
| NIST SP 800-53 Rev 5 ([ComplianceAsCode export](https://github.com/ComplianceAsCode/content/blob/master/utils/nist_sync/gemara/guidance.py)) | GuidanceCatalog | `low`, `moderate`, `high` | applicability groups from the 800-53B baselines, used to include whole guidelines (see Open Questions) |
| An OS benchmark | ControlCatalog | `fedora-linux` on all 289 requirements | a tag for the asset type |
| A branch protection catalog | ControlCatalog | `github-repos`, `gitlab-repos` | a tag for the asset type |
| An AI agent threat catalog | ControlCatalog | `at-write`, `request-path`, … | a tag for the pipeline stage |
| A cloud native security guidance catalog | GuidanceCatalog | `CNSWP-v1.0`, `SSCP-v1.0` (declared, never set) | a tag for the source paper |

Gemara's own guidance how-to teaches the tagging use: its example declares `containerized_workloads`,
`ci_cd`, and `github_repositories` as applicability groups.

Tagging needs keep coming up: hiding threats for one platform while authoring a risk for another,
limiting which entries a document may cite, and telling a test implementer whether a requirement needs
a behavioral test, a policy check, or a human. That last one is now being added to a published catalog:
[finos/common-cloud-controls#1324](https://github.com/finos/common-cloud-controls/pull/1324) lists
`behavioural` and `policy` as applicability levels next to the TLP levels, so that the catalog owners
can define what a complete test pack is. These are real needs. They are tagging and filtering,
not a decision about what applies. Platforms such as Enterprise and Mobile describe the kind of asset,
and a domain such as reporting is what a catalog group already covers.

Catalog `imports` is also easy to read as a filter on what a document may cite. It isn't. A threat
catalog does not reach vectors through `imports`: each threat cites vectors in its own `vectors` field,
and a risk cites threats in `threats`. Catalog `imports` pulls entries into the catalog itself, and no
`imports` field limits what a document may cite.

### Selection happens outside the schema

The schema has one selection point, `#CatalogImport.applicability`, which is on `main` but not in a
release. No tool reads it. Every tool that selects takes the selection from its own configuration:

- **Privateer** reads `policy.applicability` from its plugin config, per service, and passes it to
  go-gemara's `ControlEvaluation.Evaluate`. An assessment whose applicability matches none of those
  values is recorded `Not Applicable`. The config struct carries a TODO to replace it with a Gemara
  Policy.
- **complypack** takes a `scope` list of applicability groups on its `get_assessment_requirements`
  tool. When it resolves a Policy, it applies the import's `exclusions` but never reads an
  applicability selection from it.
- **complyctl** writes `applicability: ["default"]` on every assessment log
  ([complyctl#1014](https://github.com/complytime/complyctl/issues/1014)).

Because the decision lives in tool configuration, two tools can evaluate the same Policy against
different requirements, and neither log says why.

### A Policy meets evidence from two directions

Evaluation results reach a Policy in two ways, and both are common.

**Top-down.** An organization adopts a Policy and enforces it. The Policy exists before any evaluation,
so tools resolve the requirements in play first and evaluate only those. OpenSSF requiring OSPS
Baseline maturity level 1 on every project it governs is an example.

**Bottom-up.** A supplier evaluates its component against a whole catalog once and publishes the
results as candidate evidence. Each organization that uses the component applies its own Policy to
that evidence. No single Policy drove the evaluation, and each consumer reaches its own decision from
the same results. Due diligence on third-party components under the EU Cyber Resilience Act
(Article 13(5)) works this way: the manufacturer integrating a component decides what applies, not the
supplier.

The bottom-up direction puts two demands on the schema:

- Shared results must say which applicability groups each requirement belongs to, so a consumer can
  apply its Policy without fetching the catalog or running the evaluation again.
- A requirement the supplier did not evaluate stays a gap for every consumer whose Policy selects it.
  Applying a Policy must not hide it.

### Assurance is a different vertical

Catalog `groups` are horizontal: they divide a catalog into domains, such as Access Control and
Governance in the OSPS Baseline. Applicability groups are vertical: they cut across every domain.
Frameworks with tiers often have a second vertical that is easy to mistake for applicability:
assurance, or how rigorously compliance is shown and who verifies it.

FedRAMP keeps the two apart. Its Low, Moderate, and High impact levels come from FIPS 199 and select a
control baseline. Its [Certification Classes](https://www.fedramp.gov/2026/agencies/use/classes/) A to
D describe the "depth, frequency, and quality" of the certification data a provider commits to share,
and FedRAMP says they are not one-for-one replacements for impact levels. The EU Cyber Resilience Act
works the same way. The essential requirements in Annex I apply to every product with digital
elements; an important product's class changes the conformity assessment procedure, meaning who
verifies the product, not which requirements apply. In practice the class can still change the
concrete requirements a manufacturer follows, through the harmonised standards written for each
product category, but that comes from the standard the manufacturer adopts, not from the class.

Assurance does not change which requirements are in play, so it is not part of applicability. In
Gemara it belongs to a Policy's `adherence`: an assessment plan's `frequency`, its
`evaluation-methods` (type, mode, and executor), and its `evidence-requirements`. The two verticals
meet at the assessment plan: the requirement set says which requirements a plan can cover, and
assurance says how hard each one is checked.

### Goals

- Treat applicability as a justified decision made in a Policy, name the levels it is made at, and
  say what a justification must state.
- Limit applicability to entries that can become requirements.
- Define scope, applicability, applicability groups, catalog groups, and a Policy's requirement set
  in terms that match the schema.
- Give every pointer from one artifact to another's entries the same shape.
- Make a Policy's requirement set the one place that selects requirements, by applicability group
  and by entry id, and require every selection to be explicit.
- Let one Policy extend another, add-only, so a baseline is a floor.
- Let the requirement set say how much each requirement matters, as a weight. Ranking findings by
  weight and degree is a tool view.
- Limit applicability groups to the catalogs a Policy selects from, control and guidance catalogs, and
  move their declaration off the shared `#Metadata`.
- Remove applicability from vectors and mapping targets, and make scope the governed assets, each
  carrying the applicability groups that hold for it.
- Define how logs record the selection, and which result a filtered requirement gets.
- Support both directions: a Policy that drives an evaluation (top-down) and a Policy applied to
  results someone else published (bottom-up).
- Say where tagging uses go instead.

### Non-Goals

- **Labels.** A descriptive, multi-valued tag that any catalog could carry, for display and filtering
  in tools. It covers the tagging uses above, the authoring tool described in #653, and the filtering
  and citation checks in #754. A separate proposal should define it, including the shared vocabulary
  that consistency checks between documents would need: a threat tagged `mobile` and a risk tagged
  `Mobile` must match for a check to work. Assessment plans could address requirements by label once
  labels exist, as CCC needs for assigning evaluation methods; that is addressing, not a decision
  about what applies. A general label and selector pattern could also let a tool suggest what a
  Policy should select, for example by following mappings from the principles an organization
  follows down to guidance and controls. The suggestion is input; the Policy records what was
  decided. Whether a Policy could ever select by label directly is left to that proposal.
- **The justification field.** This proposal says what a justification must state. The field that
  records it, starting with exclusions, is
  [gemara#641](https://github.com/gemaraproj/gemara/issues/641).
- **Assurance as a selectable vertical.** A Policy can already require an independent executor, a
  tighter frequency, and more evidence, but it cannot vary assurance by class within one Policy, and
  Gemara has no shared vocabulary for assurance levels. That design belongs with assessment plans
  ([proposal 0005](https://github.com/gemaraproj/enhancements/pull/6)) or a follow-up. Some
  frameworks set both requirements and assurance by level, such as FedRAMP, CMMC, DO-178C, and ISO
  26262. With one Policy per level, that Policy selects the level in its requirement set and sets
  the level's assurance on its assessment plans once, for the whole Policy.
- **Capability-based relevance.** Capabilities are an input to the risk assessment, not a way to
  select controls (see [Inputs to the decision](#inputs-to-the-decision)). Designing the chain from
  the capabilities of what is governed, through the threats that exploit them and the risks they
  pose, to the controls that map to those threats, so a tool can show exposure and suggest
  candidates, belongs with assets and risk
  ([enhancements#3](https://github.com/gemaraproj/enhancements/issues/3)), where capabilities and
  asset classes are the attack surface the risk assessment reads.
- **How an asset's class is decided.** Rules such as "runs containers, so CRA Class II" are
  classification logic, and so is the evaluation an organization runs to decide whether a framework
  binds it, whether a questionnaire, a workshop, or a tool. A justification can link to that work as
  evidence. Making the reasoning itself recordable belongs with assets and impact
  ([gemara#636](https://github.com/gemaraproj/gemara/issues/636)).
- **Linking evaluation targets to the items they belong to.** A repository's log can say which Policy
  and selection it ran under. A Policy records that the repository belongs to a project when a scope
  asset for the project selects the repository in its `resources`
  ([enhancements#3](https://github.com/gemaraproj/enhancements/issues/3)). A link that holds across
  Policies, an inventory, is unowned: enhancements#3 makes an asset inventory a non-goal.
- **Inventory state and inherited controls.** Whether an item has onboarded to a process, which
  platforms it runs on, and how its data is classified are facts about the item, kept in an inventory.
  An evaluator reads them at run time and should record the state it observed, since state can change
  during a period. When a process or platform meets a requirement for the items that participate in
  it, the requirement still binds; the evidence comes from the process. Modeling inventory state and
  who meets a requirement belongs with assets
  ([enhancements#3](https://github.com/gemaraproj/enhancements/issues/3)), where whether a Policy can
  count a provider's or common control is still open.
- **Requirements that name the kind of target they are about.** Some catalogs mix requirements about
  the governed item with requirements about its parts: the OSPS Baseline has governance and
  documentation requirements about the project, and branch protection requirements about each
  repository. Evaluating every repository against both repeats the project-level ones once per
  repository, with no single authoritative result. Saying which kind of target a requirement is about
  belongs with assets ([enhancements#3](https://github.com/gemaraproj/enhancements/issues/3)).
- **Checking that references resolve.** This proposal defines the shape of a pointer.
  [Proposal 0009](https://github.com/gemaraproj/enhancements/pull/10) checks that each one resolves.
- **Selecting by applicability in catalog `imports`.** A catalog that pulls in another catalog's
  entries names them by id. The request for it
  ([gemara#754](https://github.com/gemaraproj/gemara/issues/754)) is about limiting what an author
  can cite, which is a view in a tool and a consistency check; that belongs to labels and
  [proposal 0009](https://github.com/gemaraproj/enhancements/pull/10). Deciding what applies happens
  in a Policy's requirement set, not in a catalog. Selecting by group in `imports` would also need a
  rule for which groups the imported entries carry in the importing catalog
  ([gemara#436](https://github.com/gemaraproj/gemara/issues/436)).
- **Named, reusable selections** shared across Policies, like NIST overlays. A Policy can build on
  one other Policy (see [Extending a Policy](#extending-a-policy)), but it cannot tailor down what it
  inherits. That suits a "GDPR controller" Policy every product must follow as written. A product
  that needs to remove something a role requires adopts the catalogs itself instead of extending the
  role Policy. An exception (`Waived`) is out of scope (open question 16). With one parent, a
  product that must also follow its business unit's Policy can't extend both (open question 17).
  Selections that can be shared and then tailored down are a
  follow-up.
- **Decisions not yet made.** A framework or entry the organization has not evaluated looks the same
  as one it decided does not apply: both are absent from the requirement set. Tracking which
  decisions are pending is workflow, kept in the tools that produce the Policy, not in the published
  Policy. Open question 13 asks whether to reopen this for a Policy read as an SoA.
- **Coverage of obligations.** Computing which obligations a harmonized set covers by following its
  mappings, and reporting the gaps, belongs to a follow-up proposal. It depends on mappings that
  set their relationship and strength, and on a Policy being able to name the obligations it answers
  to.
- **Suggesting entries from labels and asset dimensions.** Matching looser facts, such as labels
  against asset dimensions, is out of scope. A reviewer checks a scope asset's levels against its
  classification; how to link the two is
  [enhancements#3](https://github.com/gemaraproj/enhancements/issues/3), open question 9. Each
  asset's class in the register carries its dimensions (`technologies`, `geopolitical`,
  `sensitivity`, `users`). If label keys share the dimensions' vocabulary, a tool can match them to
  suggest entries, flag a requirement set that adopts nothing for something in scope, or weight
  controls. That is the tool suggestions input, which never selects. The labels proposal should
  define the vocabulary together with assets.
- **The asset model.** Asset classes, their dimensions and classification, and how a scope asset's
  `resources` selector matches real resources belong with assets
  ([enhancements#3](https://github.com/gemaraproj/enhancements/issues/3)). Scope never selects
  requirements.
- **Computing membership from the order of levels.** Applicability groups are the levels of an
  ordered scale, but each entry still lists every level it belongs to. See
  [Membership](#membership).

## Proposal

### Definitions

> **Scope** defines who or what is governed: the target group, system, or environment.
>
> **Applicability** determines which specific rules apply to the governed group, based on the
> traits or conditions of the items in it.

A Policy's scope is the governed assets. Each scope asset selects real resources with a `resources`
selector, names the asset class in the risk register they are instances of, and lists in
`applicability` the applicability groups that hold for it. `scope.out` excludes resources, each with
the `reason`. Scope supplies facts and never selects: the requirement set selects, and every level it
selects is one an in-scope asset carries. A level any in-scope asset carries binds every asset the
Policy governs. An asset's `applicability` says why the level is selected, not where it applies, so
assets at different levels go in different Policies (see [Membership](#membership)).

The Policy's owner chooses what applies. The traits are those of a kind of governed asset, not of one
instance: a project at maturity level 2, a storage service that holds TLP-red data. The owner decides
what applies to each kind ahead of time, and records it as the asset's `applicability` and the
requirement set. Whether one particular repository has made a release is a fact the evaluator finds
at run time, and it is recorded as a result, not as applicability.

The governed item is not always what gets evaluated. An open source project at maturity level 2 is
in a Policy's scope, and it has repositories in its inventory. Each repository is evaluated, and its
evaluation log is evidence about the project. The trait belongs to the project: a repository has no
maturity level of its own, so it is evaluated under the selection its project's Policy made. Whether
the project meets the Policy is concluded from that evidence. An audit judges one target against the
Policy, so a view across the repositories is a roll-up the schema leaves to tools
([enhancements#3](https://github.com/gemaraproj/enhancements/issues/3), UC14).

The model carries applicability through four things:

- **Applicability groups.** A control or guidance catalog declares named groups for the levels of an
  ordered scale its requirements depend on, such as a data classification, a maturity level, or an
  impact level. Each entry lists the groups it belongs to. Groups are the catalog author's pre-built
  answers; they help make the decision but are not the decision.
- **The requirement set.** A Policy's `requirements`: its selection from each catalog it adopts,
  under `guidance` for guidance catalogs and `controls` for control catalogs. Each selection takes
  groups and entries, less the entries it excludes. The requirement set is the applicability decision
  for the assets the Policy governs. In the Gemara model a Policy is a set of rules: the requirement
  set selects the guidelines and requirements that become the Policy's rules, and the Policy's
  constraints add to them. The requirement set of the Policy it extends comes in as it is, and
  nothing else of that Policy does. The Policy may add to it, never remove from it.
- **Justifications.** Why each part of the decision was made. See [Justification](#justification).
- **Results.** A log records the selection that was applied and what was found on each target.

### Parts of the decision

A Policy makes the applicability decision in three parts. A manufacturer that places products with
digital elements on the EU market shows all three, along with the decisions around them that are not
applicability:

| Decision | Example | Kind | Where the Policy records it |
|:---|:---|:---|:---|
| Does a framework bind what we govern? | We place products on the EU market, so the CRA applies | Adoption | The guidance catalogs `requirements.guidance` selects, each with the `binding` that says why |
| How is the product classified? | Default, important class I or II, or critical | Classification | On the asset class in the risk register that a scope asset names; the rules that produce it are [gemara#636](https://github.com/gemaraproj/gemara/issues/636) |
| Is each entry included? | A guideline or control included or excluded | Statement of Applicability | The requirement set's entries and exclusions |
| Which requirements meet a control's objective here? | The stricter requirements for TLP-red data | Applicability groups | The groups the requirement set selects |
| How is compliance shown, and by whom? | Self-assessment, or a third-party conformity assessment for an important product | Assurance | Assessment plans in `adherence` |

Today a Policy records only part of each outcome. It can adopt a catalog and exclude entries, and it
can select groups from a control catalog, but on `main` it cannot select groups from guidance or
include entries by id; the requirement set below adds both. It never records the trigger. It can
adopt the CRA catalog, and its scope can list `geopolitical: [EU]`, but nothing says the first is
because of the second. A guidance selection's `binding` records it (see
[Justification](#justification)).

### Inputs to the decision

One place decides what applies: the requirement set. Everything else is an input to that decision.
Each input comes from somewhere different and supplies one kind of reason, which the Policy records
in its own place. Tools can combine inputs and suggest, but only `requirements` selects.

| Input | Comes from | Produces | Recorded as |
|:---|:---|:---|:---|
| Obligations | Laws and regulations whose conditions are met, contracts, the organization's own mandate, frameworks adopted voluntarily, target levels | Which guidance to adopt, which obligations a harmonized set must implement, and which level to select on a target scale such as maturity | A guidance selection with its `binding`; a control justification's `implements` |
| Classification | Facts about the governed asset: data classification, impact level, product class, project stage | Which level to select on a fact scale such as TLP or FIPS 199, or which target an obligation assigns, such as a level for each project stage | The scope asset's `applicability`, as a fact; the classification is on its asset class in the register |
| Presence | Scope and inventory: what the governed asset has, and conditions such as large-scale processing of health data | Catalogs or entries for what is present; exclusions for what is absent | Scope assets; an exclusion (open question 18) |
| Risk assessment | The risk register ([enhancements#3](https://github.com/gemaraproj/enhancements/issues/3)): inherent risks, rated from the threat model and the attack surface before any control, and the treatment decided for each | The controls that carry each mitigation; exclusions for planned acceptances | A control justification's `mitigates`, naming a register mitigation; an exclusion justification's `accepts`, naming a register acceptance |
| Catalog author's reasons | A level's description, a guidance catalog's `exemptions` | Reasons a Policy can cite instead of writing its own | An exclusion's `text` (open question 18) |
| Tool suggestions | Labels, mappings, and matching labels against scope | Candidates only | Nothing: a suggestion is not a decision |

Controls are selected from two directions, and the table holds both. Obligation-driven selection
starts from what an organization is required or has committed to do: obligations and classification
pick the catalogs and levels, which are the catalog authors' starting point. Threat-driven selection
starts from a risk assessment: the capabilities of what is governed show which threats and risks it
is exposed to. Exposure is not a duty to mitigate. The organization decides in its risk register, by
likelihood, impact, and appetite, which risks to mitigate and which to accept, and the requirement
set selects the controls that carry each mitigation and records the exclusions that follow. A
control's `guidelines` and `threats` mappings reflect the two directions.

Put together, applicability comes from three places, each recorded in its own field:

| Source | How it applies | Justification |
|:---|:---|:---|
| Categorization | A level an in-scope asset carries in its `applicability`, as a fact | None |
| Obligations | A guidance selection, and a control justification's `implements` | The `binding`; `implements` names the guideline |
| Risk assessment | `mitigates` tailors up; `accepts` tailors down | The register's mitigation or acceptance |

Using more than one is normal. NIST SP 800-53B selects a baseline from the system's categorization
and then tailors it for risk. The register doesn't say which level a classification calls for: the
Policy author puts the level on the scope asset, and a reviewer checks it against the class's
classification. How to link the two is
[enhancements#3](https://github.com/gemaraproj/enhancements/issues/3), open question 9.

Capabilities feed two inputs. Those that are present are part of the risk assessment. Those that are
absent are presence: an app with no local storage is not exposed to threats against local storage,
so controls for them can be excluded; how such an exclusion is justified is open question 18.
Whether a threat is relevant to a kind of asset is part of the risk assessment, never an
applicability group.

Each new case is placed by asking which input it is, not by adding a way to select:

- A CI platform, such as GitHub Actions or Tekton, is presence. Requirements written against the
  objective stay the same and the check differs on the assessment plan; platform-specific requirements
  go in a catalog for that platform, adopted when the platform is in scope.
- Whether an item has onboarded to a process is inventory state. When the process meets a
  requirement for the items in it, the requirement still binds and the evidence comes from the
  process. A stricter regime until onboarding is a separate Policy for those items, or an accepted
  risk with an end date.
- A foundation that requires every graduated project to reach maturity level 3 is a target level
  required by an obligation, applied through classification (the project's stage), in one Policy for
  graduated projects.

### What can carry applicability

The decision is made at the level of catalogs and entries, but the `applicability` field records
which situations a requirement binds in. The hard line: applicability is for requirements a Policy
imports to bind as rules, and nothing else. The field belongs only to entries that can become
requirements:

| Entry | Becomes a requirement | Applicability |
|:---|:---|:---|
| Assessment requirement | Always | Yes, required |
| Guideline | When a Policy binds it | Yes, optional |
| Guideline statement | As part of a bound guideline | Not today; see Open Questions |
| Policy constraint | Always, but written by the Policy for its own scope | No: it applies by definition |
| Control | No: it is an objective and the requirements that meet it | No: it follows from its requirements, and including it is the Policy's decision |
| Principle | No: guidance follows it | No |
| Threat, vector, capability, risk | No: they describe what can go wrong | No: relevance is part of the risk assessment |
| Mapping target | No: it is a relationship | No |

Applicability reached vectors and mapping targets because it was being used as a label, to say
which contexts an entry is about. That was a mistake: nothing binds a vector or a mapping target as
a rule. This is why the proposal removes applicability from both, and why it does not add it to
threats or risks.

### Justification

Every part of the decision has a reason, and the Policy records each kind in its own place. Each
input in [Inputs to the decision](#inputs-to-the-decision) supplies one:

- **Obligation.** A law or regulation whose conditions are met, a contract, the organization's own
  mandate such as a charter, or a framework adopted voluntarily. The Policy adopts the obligation
  itself as a guidance selection in `requirements.guidance`. Its `binding` says why the obligation
  applies here: a `mode` (`Legal`, `Contractual`, `Organizational`, or `Voluntary`), an optional
  `source` naming the clause that imposes it, and `text` with the condition, such as placing
  products on the EU market. A target level, such as an OSPS maturity level or a SLSA build level,
  is an obligation too: one the organization takes on voluntarily or that a customer or foundation
  requires. A contract can pass an obligation down: a customer requires its suppliers to meet it,
  and each supplier adopts it in its own Policy with a `Contractual` binding whose source is the
  contract, not the law behind it. The supplier does not need to extend the customer's Policy. A
  guidance selection has no weight and no justification: guidance implements nothing; it is what
  controls implement.
- **Risk.** The organization's own risk assessment. Its output is the risk register, a RiskCatalog
  ([enhancements#3](https://github.com/gemaraproj/enhancements/issues/3)): the risks, their inherent
  ratings, and the treatment decided for each. It tailors around the levels the requirement set
  selects, as NIST SP 800-53B tailoring does around a baseline. Tailoring up adds entries by id, or
  constraints, for a risk the level does not cover; the justification's `mitigates` names the
  register's mitigation. A mitigation lists no controls: the control selections whose justification
  names it are its controls, so they are read from the requirement set. Because the rating counts no
  control, the Policy names every control that carries a mitigation this way, including one a level
  already selects (open question 10). Tailoring down excludes an entry the level includes; the
  exclusion's `accepts` names the register acceptance it relies on, which carries its own required
  `justification`. That is a planned acceptance, not an exception (`Waived`); exceptions are out of
  scope. `mitigates` names mitigations only. A risk does not put controls in play by itself: the
  requirement set records each addition and exclusion. The Policy states the target residual its
  controls leave for each treatment it cites, in `residuals`, with who accepted it (`accepted-by`)
  and when (`accepted`). An audit of that Policy version records the actual residual for its one
  target, with evaluation and enforcement logs (Layers 5 and 6) as evidence. The risk owner can
  change a treatment at any time, in a new register version. Enhancements#3 defines all of these.
- **Facts about what is governed.** What the governed assets have and how they are classified. A
  level that is a fact, such as `tlp-red` because the data is classified red, or FIPS 199 moderate
  because the system was categorized moderate, applies because an in-scope asset carries it in its
  `applicability`. It needs no justification. The classification is on the asset's class in the
  risk register, where its baseline impact is recorded. The Policy names the class and writes
  nothing back, so the register never depends on the Policy that reads it. A reviewer checks the
  level against the classification (see [Membership](#membership)). The rules that decide an asset's
  classification belong with assets
  ([gemara#636](https://github.com/gemaraproj/gemara/issues/636)). A requirement whose subject is not
  present is excluded, such as a wireless control where there are no wireless networks (open
  question 18). These are decisions about a kind of governed asset, made ahead of
  time; finding that something is missing on one target during a run is a `Not Applicable` result.

A control justification names what the selection implements or mitigates:

```cue
#ControlJustification: {
	// implements names the guideline the selection implements, in a guidance catalog this Policy
	// selects in requirements.guidance
	implements?: #EntryMapping

	// mitigates names a mitigated treatment in a RiskCatalog this Policy references, whose
	// controls this selection is; an exclusion never sets it
	mitigates?: #EntryMapping

	// accepts names, on an exclusion only, the accepted treatment in a RiskCatalog this Policy
	// references that the exclusion relies on: a planned acceptance, not an exception
	accepts?: #EntryMapping

	// text states the reason
	text: string
}
```

A control selection's justification, on an item or an entry, names at least one of `implements`
and `mitigates`, and may name both when a control meets an obligation and carries a mitigation.
`implements` must name a guidance catalog that `requirements.guidance` selects; whether the
guideline is in that catalog's resolved selection is a tool rule. An exclusion's justification
may name the register acceptance it relies on in `accepts`, and never sets `mitigates`; a selection
never sets `accepts`. Whether `mitigates` names a mitigation and `accepts` an acceptance needs the
register, so it is a tool rule. Each `reference-id` names a declared mapping reference. The
prototype leaves a control selection's justification optional (open question 19). A guidance
selection always states its `binding`, and an exclusion always states why.

A justification can link to the evaluation behind it as evidence. How the organization reached the
conclusion is up to it. The Policy records the conclusion and the reason.

[gemara#641](https://github.com/gemaraproj/gemara/issues/641) asks for a rationale on exclusions;
`#ControlJustification` widens it to selections with `implements` and `mitigates`, which
enhancements#3 depends on. Whether an exclusion may give `text` alone, for a reason the catalog
already states in a group's description or a guidance catalog's `exemptions`, is open question 18. A
selection whose only reason is the catalog's own, and the rationale for a weight, have no field
(open question 19).

### Meeting obligations through a harmonized set

A Policy can meet an obligation by adopting the framework's own catalog, so its guidelines or
requirements become the Policy's rules. Many organizations instead keep a harmonized set: their own
guidance, or controls for a technology or domain, mapped once to every framework they answer to.
Teams implement the set, and mappings show which obligations it covers. The OSPS Baseline works this
way: it publishes fourteen MappingDocuments from its controls, to frameworks such as the CRA, NIST
SSDF, and NIST CSF, and to tools and programs such as OpenSSF Scorecard.

Both routes record the obligation the same way: a guidance selection in `requirements.guidance`, with
its `binding`. On the harmonized-set route, the set's controls are selected in
`requirements.controls`, and each control selection's justification `implements` a guideline of a
selected guidance catalog. A tool can then follow `implements`, and the mappings, from what the
Policy selected to the obligations it answers to and report gaps. That only works when the mappings
say how completely one entry covers another. The schema can already say so, through a relationship
such as `implements` or `subsumes` and a `strength`, but a mapping that an entry "relates to"
another, as all of the Baseline's draft mappings do today, does not show coverage.

The rules of a harmonized set are decided in the Policy like any other. Following its mappings to
the obligations is a check on the decision, not a way to make it.

### Applicability groups

An applicability group is a level on an ordered scale, and moving up the scale changes which
requirements bind or how strict they are. Three kinds of scale are common:

- **Data sensitivity**, such as CCC's TLP levels. It is a fact about what is governed, set when its
  data is classified.
- **Impact level**, such as FIPS 199 low, moderate, and high, which picks a NIST SP 800-53B baseline.
  It is also a fact about what is governed, set by categorizing the system.
- **Maturity**, such as the OSPS Baseline's levels. It is a target the owner chooses and can raise
  over time.

A level packages the catalog author's risk judgment about a kind of item. A classification such as
TLP-red or FIPS 199 moderate stands in for how much harm the item could cause before any control is
applied. The requirements at that level are the author's default treatment for it.
Selecting a level adopts that judgment as a starting point. The organization's own risk assessment,
recorded in its risk register with the treatment decided for each risk, then tailors around it (see
[Justification](#justification)). A level's description should state what it assumes, such as the
data or the adversary it was written for, so that an organization can see where its own risk
differs. That is guidance for catalog authors, not a schema rule. The register rates inherent risk,
before any control. What remains after the controls are applied is the target residual a Policy
version states and the actual residual an audit of that version records, both defined in
[enhancements#3](https://github.com/gemaraproj/enhancements/issues/3).

Not every ordered scale is applicability. The CRA ranks products as default, important class I,
important class II, and critical, but the Annex I essential requirements are the same in every class.
The class changes how conformity is shown: self-assessment, a harmonised standard, a third-party
assessment, or a European certification scheme. That is assurance, an ordered scale of how rigorously
compliance is shown and by whom. The class is also derived: Annex III and IV assign it by product
category, which is classification ([gemara#636](https://github.com/gemaraproj/gemara/issues/636)).

A value that is not a level is not applicability either. Whether something is present, such as mobile
devices, wireless networks, or cardholder data, is the presence input, and a role, such as a GDPR
controller, is an obligation input (see [Inputs to the decision](#inputs-to-the-decision)). A
threshold counts as a level only if a higher value means stricter requirements for the same
property. Large-scale processing of health data under the GDPR adds duties, a DPO and a DPIA,
rather than a stricter way to meet one objective, so it is presence. A role, such as a GDPR controller
or processor, brings different duties, not different ways of meeting one objective.

On a control, applicability groups are specific. A control has one objective, and its assessment
requirements are the ways to show that the objective is met. An applicability group names a level,
and each assessment requirement lists the levels it applies at. Selecting a group picks
how strictly the objective is met for the items in scope, not only which entries are in play. A
different technology also changes how an objective is met, but it is not a level; it is presence. At
`tlp-red`, a CCC control is met through stricter requirements than at `tlp-clear`. At `maturity-3`, an
OSPS Baseline control adds requirements to the ones it has at `maturity-1`. On a guideline, which has
no requirements of its own, selecting a group includes or leaves out the whole entry (see Open
Questions). The whitepaper defines an objective the same way: "a unified statement of intent, which
may encompass multiple situationally applicable statements or requirements".

The test for a value is whether it is a level that changes which requirements bind or how a
control's objective is met:

| If the value | Example | It is |
|:---|:---|:---|
| Is a level that picks which requirements meet the objective | `tlp-red`, `maturity-2`, FIPS 199 moderate | An applicability group |
| Says whether something is present in what is governed | `mobile`, wireless networks, cardholder data | The presence input: adoption, or an exclusion justified by facts about what is governed |
| Decides whether a whole framework binds the organization | GDPR applies, the CRA does not | Adoption: which catalogs the Policy adopts, or which obligations its justifications name |
| Decides whether a control is included | AC-2 included, PE-3 excluded | A Statement of Applicability: the requirement set's entries and exclusions |
| Describes the entry | `fedora-linux`, `at-write`, `CNSWP-v1.0` | A label |
| Changes how rigorously, how often, or by whom it is checked | a behavioral test, an independent assessor, CRA important class II | Assurance, on the assessment plan |
| Is a fact about one target, found during a run | no sshd on this host | A `Not Applicable` result |

Two other terms sit beside them:

- **Catalog groups** organize a catalog, like control families. Each entry belongs to exactly one.
- **`#Group`** is a shape (id, title, description). Catalog groups and applicability groups both use
  it; what a group means comes from the field that holds it.

An applicability group is not:

- **A tag.** An applicability group is a level on a scale that what a Policy governs sits on, such as
  how sensitive its data is or the maturity it targets. A label describes the entry, such as a threat
  that is about mobile devices, or how a requirement can be tested
  (`behavioural` or `policy` in CCC; choosing to test that way is assurance, on the plan), the asset
  type it was written for (`fedora-linux`), its pipeline
  stage (`at-write`), or its source (`CNSWP-v1.0`). Labels are a separate proposal. The shape is the
  same; the difference is purpose. A catalog author declares an applicability group so that a Policy
  can select it, and an entry's membership is a commitment.
- **A catalog group.** An entry belongs to one catalog group and to any number of applicability groups.
- **Scope, assurance, or threat relevance.** See the test table above and
  [Inputs to the decision](#inputs-to-the-decision).

Applicability groups are curated, not computed. Tools never combine groups to build a new one. A
catalog whose requirements vary along two real scales is an open question.

### Where it lives

| Artifact | Role |
|:---|:---|
| ControlCatalog | Declares applicability groups. Each assessment requirement lists the groups it belongs to. |
| GuidanceCatalog | Declares applicability groups. Each guideline may list the groups it belongs to. |
| Policy | Its scope lists the governed assets and the applicability groups each carries. Its requirement set records the owner's decision about what applies, with justifications. Its assessment plans address requirements the requirement set put in play. |
| EvaluationLog | Records the selection once, when one was applied. Each assessment keeps its requirement's own groups. |
| Everything else | No applicability groups. Pointers into other artifacts name entries by id. |

### Addressing

Every pointer from one artifact to another's entries follows one rule:

- `reference-id` always names an entry in the artifact's own `metadata.mapping-references`, and
  nothing else.
- One entry in the referenced artifact is named by `entry-id`. Several are named by `entries`.
- Anything that qualifies the pointer, such as applicability, exclusions, constraints, or remarks, sits
  beside it.

A `reference-id` is local to its file. When a tool joins pointers from different files, such as a
Policy scope asset's `asset-class` and a resource's `asset-classes` label in an evaluation log, it
matches them by the referenced artifact's `metadata.id` and `version`, not by the alias string
([proposal 0009](https://github.com/gemaraproj/enhancements/pull/10)), and reports a version
mismatch.

The resources a Policy governs are found the same way, by a tool: the resources its scope selectors
match and no `scope.out` exclusion matches, learned from an inventory or from the targets of
evaluation and enforcement logs. An audit's coverage pairs each such target with the target
residuals whose risk names an asset class the target is an instance of
([enhancements#3](https://github.com/gemaraproj/enhancements/issues/3), UC14).

| Pointer | Change |
|:---|:---|
| `#MultiEntryMapping` (catalog `imports`, AuditLog `criteria-reference`) | Each item in `entries` names its entry with `entry-id`, not `reference-id`. |
| Policy `imports.catalogs` and `imports.guidance` | Move to `requirements.controls` and `requirements.guidance` (below). Entry ids go in `entries` and `exclusions`. |
| Policy `imports.policies` | Replaced by `extends`, which names one Policy (see [Extending a Policy](#extending-a-policy)). A Policy has no `imports`. |
| Constraint | `target-id` becomes `entry-id`. |
| Assessment plan | `requirement-id` becomes `reference-id` + `entry-id`, so a plan says which catalog its requirement comes from. How many entries one plan covers is [proposal 0005](https://github.com/gemaraproj/enhancements/pull/6). |
| `#EntryMapping`, MappingDocument | Already follow the rule. |

### Selection

A Policy's requirement set selects from each guidance catalog it adopts, under
`requirements.guidance`, and each control catalog, under `requirements.controls`, by applicability
group, by entry id, or both, and can exclude entries:

```yaml
requirements:
  guidance:
    - reference-id: NIST-800-53
      entries:
        - entry-id: AC-2
        - entry-id: AC-3
      binding:
        mode: Contractual
        text: The customer contract requires NIST SP 800-53 account management.
  controls:
    - reference-id: OSPS-B
      applicability: [maturity-2]
      exclusions:
        - entry-id: OSPS-AC-04.01
          justification: # text alone: open question 18
            text: The project publishes no releases, so release signing has no subject.
```

The field is `requirements`: the Policy's requirement set, and what a Policy that extends it
inherits. These are not the Layer 2 assessment requirements a control catalog holds and an
assessment plan names. It holds the selection, not the result: resolving it gives the guidelines and
requirements that become the Policy's rules. The schema does not name the field `rules`, because in
ComplianceAsCode, XCCDF, and OSCAL component definitions a rule is a technical check.

`imports` then belongs only to catalogs, where it pulls in another catalog's entries as they are. A
Policy builds on another Policy with `extends` instead (see
[Extending a Policy](#extending-a-policy)). Selecting what applies happens only in `requirements`.

Each item must select something: `applicability`, `entries`, or both. There is no default that takes
the whole catalog: a Policy selects the level that holds, one per scale, or names entries. A guideline
that lists no groups still has to be named by id.

The fields combine as an intersection:

1. **Entries.** Entry ids name the candidates. A control id stands for all of its requirements. With no
   entry ids, every entry in the catalog is a candidate.
2. **Applicability.** If a level is selected, keep only candidates that belong to it. A catalog with
   more than one scale is an open question.
3. **Exclusions.** Remove excluded entries last.

Every level an item selects must be one an in-scope asset carries in its `applicability`. CUE checks
this when the scope names assets. Whether a Policy with no scope assets may select a level is an
open: [enhancements#3](https://github.com/gemaraproj/enhancements/issues/3), open question 11.

A requirement set can hold more than one item for the same catalog. Within an item the fields
intersect as above; across items the results unite; then the exclusions of every item for that
catalog are removed. This is how a Policy tailors up: one item selects the level, and another names
entries outside it, or names entries again to tie them to a mitigation. One item can't, because
its entries and its level intersect. Whether "one level per scale" holds across all items for a
catalog, and not only within one, is open question 8.

A guideline that lists no applicability groups can be selected only by id.

A requirement set applies to every item the Policy governs. A Policy whose owner wants different
requirements for different kinds of item splits into one Policy per kind. A manufacturer whose
mobile devices are sold in the EU and elsewhere writes one Policy for the EU-market devices, whose
requirement set adopts the CRA guidance, and one for the rest, which does not. Being sold in the EU
is a trait of the kind of product. It decides which catalogs the requirement set adopts, not which
applicability groups it selects.

Stacked groups need nothing extra: an entry lists every level it belongs to, so a maturity-2 Policy
selects `maturity-2` alone.

Two examples from the OSPS Baseline show how this works:

- **A floor.** OpenSSF requires every project in its purview to reach maturity level 1 or higher. Its
  Policy's scope lists those projects as assets carrying `maturity-1`, and its requirement set
  selects `maturity-1`. "Or higher" needs
  nothing more, as long as each level 1 entry also lists the higher levels, as OSPS-AC-01.01 does: a
  project working at level 2 or 3 then meets every level 1 requirement.
- **A self-declared level.** A project writes its own Policy, whose scope is the project as one
  asset carrying `maturity-2`, and whose requirement set selects `maturity-2`. The Policy is the
  project's declaration of the level it holds itself to; the evaluations of its repositories show
  whether it meets it. A tool can check from the catalog alone whether the project's selection
  contains every requirement in OpenSSF's floor. The project does not need to extend OpenSSF's
  Policy.

A project's achieved level is a conclusion from evidence, not an input to either Policy. Finding out
which projects reach level 2 is a full catalog evaluation filtered by `maturity-2` afterwards.

The requirement set is the only place that selects by applicability. Assessment plans address
requirements the requirement set put in play and cannot bring back what it left out. Catalog
`imports`, mapping references, entry mappings, and MappingDocument targets name entries by id.

A tool can still filter what it shows a user, for example by label. That filter is a view, not an
applicability decision, and the schema does not record it.

Catalog groups are not a selection axis. A family says how the catalog is organized, and the author
can add to it or reorganize it without meaning to change what any Policy requires. Excluding a whole
family, such as physical controls for an organization that runs only in the cloud, is one exclusion
per control with a shared justification. A tool can expand a family into ids.

### Extending a Policy

A Policy can build on one other Policy, named in `extends`. A chain is allowed: a product Policy
extends a business-unit Policy, which extends the organization's baseline. More than one parent is
not.

```yaml
extends:
  reference-id: org-baseline-policy
```

The child inherits the parent's resolved requirement set only, and may only add to it: new
requirements, and higher weights than the parent gives. It never excludes an inherited requirement
or gives it a lower weight. A baseline is then a floor. The parent's residuals, assessment plans,
and weights are not inherited, and treatments are in the risk register, not the Policy: the child's
own cover every requirement it governs, inherited ones included. A child that wants an inherited
requirement planned states the plan itself; a tool may copy the parent's.

A child that cannot keep an inherited requirement stops extending and adopts the catalogs itself
(see [Non-Goals](#non-goals)). It cannot exclude the requirement against a register acceptance,
because extension is add-only, and an exception (`Waived`) is out of scope (open question 16).

This changes what [website#16](https://github.com/gemaraproj/website/issues/16) decided for policy
inheritance. website#16 said inherited rules come in whole and cannot be altered. Here they still
cannot be removed, but a child can raise an inherited requirement's weight and add to it, a Policy
has one parent instead of several, and only the requirement set is inherited.

A child whose controls carry a register mitigation with an inherited requirement selects that
requirement again in its own requirement set, with a justification whose `mitigates` names the
treatment. That is an addition. The requirement is still one
requirement, and an audit verifies it once.

A risk register's `extends` works differently. A child register inherits only its parent's
context: classifications, asset classes, risk criteria and risk categories. It never inherits
risks or treatments, and a reference into the parent is an `#EntryMapping`
([enhancements#3](https://github.com/gemaraproj/enhancements/issues/3)).

Catalogs come into a Policy only through its requirement set. That the parent is a Policy, and that
the child excludes nothing it inherits, lowers no inherited weight, and has an acyclic chain, needs
the parent, so tools check it. Whether the inherited requirement set includes the parent's guidance
selections, so that a child's control may implement an inherited guideline, is open question 21.

### Weights and scoring

The requirement set says how much each requirement matters in the Policy's scope. A requirements
item can set a default `weight`, and an entry can override it:

```yaml
requirements:
  controls:
    - reference-id: CCC
      applicability: [tlp-red]
      weight: High
      entries:
        - entry-id: CCC.Core.CN01
        - entry-id: CCC.Core.CN13.AR03
          weight: Critical
```

A requirement's weight is its entry's weight, else its item's. Here the red requirements of
`CCC.Core.CN01` are High and `CCC.Core.CN13.AR03` is Critical. Because entries and the level
intersect, the item selects only these. A requirement reached by two items with different weights is
open question 11. The values are `Low`, `Medium`, `High`, and `Critical`. Only control items and
entries carry a weight; a guidance selection has none.

There is no scoring matrix, no degree definitions, and no band. An audit finding states its degree
(`Minor`, `Moderate`, `Major`, `Total`) and copies the weight from the Policy
([enhancements#13](https://github.com/gemaraproj/enhancements/issues/13)). Ranking findings by weight
and degree is a tool view. Weights need no risk register: a Policy that measures the OSPS Baseline
can weight its requirements with no register at all.

### Membership

Applicability groups are the levels of a scale, but membership is listed, not computed from the
order: an entry is in play when it belongs to any selected group, and an entry lists every group it
belongs to. A Policy selects the level that holds for what it governs, one level per scale. Items
at different levels, such as systems at different impact levels or projects with different maturity
targets, are governed by different Policies, one per level, with scope dividing the items. This is
how FedRAMP and CMMC already work: one authorization or certification per system at one level.

A level applies because an in-scope asset carries it in its `applicability`, so every level a
requirements item selects must be one some scope asset carries. The asset lists its own
`applicability`, so the facts are listed, not derived. A level any in-scope asset carries binds
every asset the Policy governs: an asset's `applicability` says why the level is selected, not
where it applies. A Policy that governs an asset carrying `tlp-red` and one carrying nothing holds
both to the red requirements; to hold them to different levels, the owner writes two Policies.

An asset's classification is on its asset class in the risk register. The register doesn't say
which level a classification calls for. The Policy author puts the level on the scope asset, and a
reviewer checks it against the class's classification, such as `tlp-red` for personal data. How to
link the two is open
([enhancements#3](https://github.com/gemaraproj/enhancements/issues/3), open question 9). From the
same register a tool computes the scope's high-water mark, the highest criticality per kind of harm
among its asset classes; what it is checked against is still open (enhancements#3, open question 9).

Higher is stricter, but not always a superset. The OSPS Baseline stacks: OSPS-AC-01.01 lists
`maturity-1`, `maturity-2`, and `maturity-3`. CCC replaces: certificate rotation within 180 days
(`CCC.Core.CN13.AR02`) is `tlp-amber` only, and within 90 days (`CCC.Core.CN13.AR03`) is `tlp-red`
only, so a red asset is held to the stricter version, not both. Computing membership from the order
would get CCC wrong.

CIS benchmarks pair Level 1 and Level 2 with server and workstation profiles. The levels are a
scale; server and workstation say what kind of system is governed, which is the presence input: a
catalog per platform, or an exclusion. A catalog that
lists only the lowest tier relies on an ordering Gemara does not compute. ComplianceAsCode's RHEL9
control catalog lists `accounts_tmout` under only `rhel9-moderate` ("only required from moderate
baseline up"). A Policy that selects `rhel9-moderate` would get the 22 rules first required at
moderate, not the 405 a moderate system needs. That catalog would need to list every group each rule
belongs to.

### Logs reflect the decision

Applicability groups and the requirement set belong to the definition layers (1 to 3). The
measurement layers (5 to 7) record the selection and never make one. An evaluator applies a
selection to a target; it does not choose its own.

**The selection is recorded once per log.** An EvaluationLog has one target, and that target is
evaluated under its Policy's selection, which is the same for every item the Policy governs, so the
selection is the same for every assessment in the log. When a selection was applied, the log names
the Policy and the groups it selected from each catalog. A log with no selection, such as a full
catalog evaluation, leaves this out: every requirement was in play.

A run can also be given applicability groups by its own configuration, as Privateer is through its
plugin config. That is a selection someone made outside a Policy, so the log records it the same way,
marked as not coming from a Policy, and what it leaves out is absent from the log. It is not
`Not Applicable`: nothing was found false on the target. Marking the source keeps the hard line
visible: a reader can tell a Policy's justified decision from a run setting, which has no
justification behind it.

**Each assessment keeps its own groups.** An assessment log's `applicability` lists every group the
requirement belongs to, as it does today, not only the group that was selected. A consumer can then
apply its own Policy to the results without fetching the catalog.

**Results.** Each outcome answers one question: does anyone claim the requirement does not apply?

| Outcome | Meaning |
|:---|:---|
| Absent from the log | The selection left it out, before the run or when results were filtered afterwards: not listed, not at the selected level, or excluded. The log says whether the selection came from a Policy or from the run's configuration. |
| `Not Applicable` | The evaluator found during the run that a precondition of the requirement is false: a condition in its text (a repository with no releases, a host without the service a rule configures). The `message` must name the precondition. |
| `Not Run` | The requirement applies and no evaluation was attempted: no check exists, the run stopped, a manual step is pending, or someone skipped it on purpose. The `message` should give the reason. |
| `Unknown` | An evaluation began and reached no verdict. |

A selection is a Policy's decision about a kind of thing. `Not Applicable` is a finding made during one
run.

**What makes a requirement not apply.** A requirement does not apply on a target when a condition it
depends on is false there. The requirement presupposes something the target does not have: a rule
about sshd's configuration presupposes sshd, and a rule about release branches presupposes releases.
The evaluator checks the condition, finds it false, and names it in the `message`.

The condition has to be a precondition of the requirement, not what the requirement asks for. The
same finding can give different results:

- "telnet must not be installed" asks for absence, so a host without telnet is `Passed`.
- "If sshd is installed, root login must be disabled" presupposes sshd, so a host without it is
  `Not Applicable`.

A precondition of the check is different from one of the requirement. When a method needs data the
requirement does not ask for, such as a Security Insights file that OSPS does not require, a target
without that data still has to meet the requirement. The result is `Needs Review` when another method
or a person can answer it, and `Unknown` when nothing can. Privateer's GitHub plugin already reports a
missing Security Insights file as `Needs Review`.

`Not Applicable` is a finding, and it is not a failure. It needs a positive answer about the
condition:

- When the evaluator cannot tell whether the condition holds, for example because it cannot read
  the package list, the result is `Unknown`.
- Missing evidence for what the requirement asks is `Failed` or `Unknown`, never `Not Applicable`.

The term means something else in a Statement of Applicability. There, "not applicable" records an
exclusion with a justification, which this proposal records in the requirement set. Readers from GRC
will bring that meaning with them, so the `#Result` documentation should say that `Not Applicable`
is the evaluator's finding during a run
([gemara#779](https://github.com/gemaraproj/gemara/issues/779)).

A requirement that was in play but has no entry in the log counts as `Not Run`. Absence means
"filtered" only for requirements the recorded selection left out, which is why the selection must be
recorded whenever one was applied.

The rules are the same in both directions. Top-down, a tool resolves the selection first and evaluates
only what is in play. Bottom-up, a consumer applies its Policy to results that cover the whole catalog
and drops what its selection leaves out, even entries that failed. Entries that were `Not Run` and are
in play for the consumer stay, as the consumer's gap. A requirement the supplier never evaluated does
not disappear because a consumer filtered the results.

A deliberate skip that outlasts one run is not a result. When the risk owner planned for it, the
risk register records an acceptance and the Policy an exclusion whose `accepts` names it: a planned
acceptance. An exception (`Waived`) is out of scope (open question 16).

### Adding applicability groups elsewhere later

Another catalog type can declare applicability groups if a proposal shows that a Policy selects its
entries. It declares them the same way, and a requirement set can select from it. No new concept is
needed.

## Design Details

This section records the decisions so far. It will be completed before the proposal moves to
`implementable`.

### Schema changes

Catalogs:

- Add a top-level `applicability-groups` list (`#Group` entries) to `#ControlCatalog` and
  `#GuidanceCatalog`, next to `groups`. Deprecate `metadata.applicability-groups`.
- Keep the per-entry `applicability` field as it is: required on assessment requirements, optional on
  guidelines.
- Remove `applicability` from `#Vector` and `#MappingTarget`, along with the VectorCatalog validation.
- In `#MultiEntryMapping`, name each entry with `entry-id`.

Policy:

- Replace `imports.catalogs` and `imports.guidance` with `requirements`, the Policy's requirement
  set: `guidance` selects from guidance catalogs and `controls` from control catalogs. Each item must
  set `applicability`, `entries`, or both. Guidance selections gain `applicability`. Several items
  may name the same
  catalog. A control selection's `implements` names a guidance catalog `requirements.guidance`
  selects. Constraints on a guidance selection carry over unchanged from `imports.guidance`, apart
  from the `entry-id` rename below.
- Replace `imports.policies` with `extends?: #ArtifactMapping`, naming one Policy declared in
  `metadata.mapping-references`. `imports` is removed from the Policy.
- Add `weight?` to control items and entries, with `#Weight: "Low" | "Medium" | "High" | "Critical"`.
  Add no scoring matrix.
- Rename the constraint's `target-id` to `entry-id`.
- In `#AssessmentPlan`, replace `requirement-id` with `reference-id` and `entry-id`.
- Replace `#Scope`'s dimensions with assets: `scope.assets` lists `#ScopeAsset`, and `scope.out`
  lists `#ScopeExclusion`. `#Dimensions` moves, as on `main`, to the asset classes of the risk
  register ([enhancements#3](https://github.com/gemaraproj/enhancements/issues/3)). Scope asset ids
  are unique, each selector sets at least one field, each asset's class names a declared mapping
  reference, and every level a requirements item selects is one some scope asset carries.
- Add `#ControlJustification`, with `implements`, `mitigates` and `accepts`.
  [gemara#641](https://github.com/gemaraproj/gemara/issues/641) covers exclusions; this proposal
  widens it to selections with `implements` and `mitigates`, which
  [enhancements#3](https://github.com/gemaraproj/enhancements/issues/3) depends on: a control
  justification's `mitigates` is the only link from a control to the register mitigation it
  carries. `accepts` is set only on an exclusion and `mitigates` only on a selection, which CUE
  checks; which kind of treatment each names is a tool rule.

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
	weight?:         #Weight
	justification?:  #ControlJustification
}

#ControlEntry: {
	"entry-id":     string
	weight?:        #Weight
	justification?: #ControlJustification
}

#ControlExclusion: {
	"entry-id":     string
	justification!: #ControlJustification
}
```

`#ControlJustification` is shown under [Justification](#justification). `#Scope`, `#ScopeAsset`,
`#ScopeExclusion` and `#ResourceSelector` are specified in
[enhancements#3](https://github.com/gemaraproj/enhancements/issues/3), which owns the asset
model.

Logs:

- Add an optional field to EvaluationLog that records the selection: the Policy, as a mapping
  reference, and the groups selected from each catalog. When the selection came from the run's
  configuration, the Policy reference is absent and the field says so. Tools must set it whenever they
  applied a selection; CUE cannot check that.
- Define every `#Result` value in its doc comment, using the meanings in
  [Logs reflect the decision](#logs-reflect-the-decision).
- Add no applicability field to EnforcementLog or AuditLog. An EnforcementLog reaches the decision
  through the Policy method and plan it references. An AuditLog reaches it through the one Policy
  its opinion is formed against, which
  [enhancements#13](https://github.com/gemaraproj/enhancements/issues/13) adds. No consumer needs the
  field in those logs today. Enhancements#13's draft has an `applicability` on
  each verified requirement, which conflicts with this; its open question 5 asks which way to go.

Comments:

- Rewrite the comments on `#Scope`, `#Dimensions`, every remaining applicability field, and every
  pointer to match the definitions and the addressing rule
  ([gemara#707](https://github.com/gemaraproj/gemara/issues/707)). Each comment says where its values
  come from, and none defines scope, applicability, or groups in terms of the others.

### Schema Compatibility

`collections.cue`, `metadata.cue`, and `mapping_inline.cue` are stable, so two changes need a path
through v1:

1. **Applicability groups.** Add the top-level field alongside the metadata field. For the rest of v1,
   a ControlCatalog that lists controls must declare groups in exactly one of the two locations, and a
   GuidanceCatalog may use either but not both. Other artifact types that set
   `metadata.applicability-groups` still validate; the field is deprecated and has no meaning there.
   Remove the metadata field in v2. ControlCatalog today requires `metadata."applicability-groups"`
   whenever controls are listed; letting the new location satisfy that loosens a requirement, which
   does not break existing documents.
2. **`#MultiEntryMapping`.** For the rest of v1, each item in `entries` names its entry with exactly
   one of `entry-id` or `reference-id`; `reference-id` there is deprecated. Remove it in v2. The change
   is on the type, so it covers catalog `imports` and AuditLog `criteria-reference` alike.

`Policy`, `AuditLog`, `VectorCatalog`, `MappingDocument`, and `GuidanceCatalog` are experimental, so
the changes to them can ship in a minor release. The Policy changes should land before Policy is
promoted to stable ([gemara#529](https://github.com/gemaraproj/gemara/issues/529)).
`imports.catalogs` becomes `requirements.controls`, and `imports.guidance` becomes
`requirements.guidance`, where each selection states its `binding`; constraints on either carry
over unchanged apart from the `entry-id` rename. Scope dimensions move to the
risk register's asset classes, and scope lists assets. A Policy that imports one Policy moves it to
`extends`. A Policy that imports several has to chain them or pick one (open question 17), and a
Policy that imported a catalog with no applicability has to name what it selects (see Open
Questions).

`#ControlJustification` is new, so its `implements`, `mitigates` and `accepts` break nothing. The
new EvaluationLog field is optional, so adding it is a minor change. The result definitions
document `Not Applicable` without changing its shape, and they match how go-gemara and Privateer use
it today.

This proposal is the Policy part of the correction that
[enhancements#3](https://github.com/gemaraproj/enhancements/issues/3) plans for the `RiskCatalog`,
the `Policy` and the `AuditLog`. It lands in phase 1 of that plan (enhancements#3, Landing in
phases), in one release with the risk register and enhancements#3's Policy parts, so that each
treatment has one home; the audit follows. The pointer shapes, the catalogs' applicability groups
location and the EvaluationLog's selection field land with it, as consequences of how a Policy
selects. The parts that name nothing in the register can be built and reviewed alongside the
register work.

### Tooling

- **go-gemara:** read applicability groups from the new location, and expose one function that applies
  a Policy's selection, before a run or to results afterwards, which the other tools can share.
  `ControlEvaluation.Evaluate` keeps its applicability parameter, but a requirement it skips is left
  out of the log, and the groups it was given are recorded as the run's selection, marked as not from
  a Policy. Today it records them `Not Applicable`, so this changes. Its OSCAL conversion maps
  `Not Applicable` to `not-satisfied`, which reads as a failure, so that mapping changes too.
- **Privateer:** when given a Gemara Policy, leave out of the log what its selection leaves out and
  record the selection. Applicability from plugin config stays a run setting: what it skips is left
  out too, and the log records the config's groups as a selection not from a Policy.
- **complyctl and complypack:** resolve requirements through the Policy's requirement set and record
  the selection ([complyctl#1014](https://github.com/complytime/complyctl/issues/1014)).
- **Published catalogs:** move applicability groups out of metadata, and rename `reference-id` to
  `entry-id` in catalog `imports` entries. Catalogs that use applicability as a tag keep validating;
  they move those values to labels once labels exist.
- **Website:** replace the guidance how-to example, which teaches tags as applicability, and write the
  concepts page from the definitions above
  ([website#89](https://github.com/gemaraproj/website/issues/89)).

### Open Questions

Questions that depend on another are listed under it. Decided points are collected under Settled at
the end.

1. **Assessment plans.** Proposal 0005 defines a plan selector (`requirement-ids`, `control-ids`,
   `applicability`, `exclusions`). Its main example, `applicability: [behavioural]`, is assurance,
   not applicability, and a plan never needs to narrow by group, because a requirement set already
   covers one kind of item. This proposal expects plans to address requirements with the shape
   above, without `applicability`. Does 0005 agree?
2. **Guidelines with no groups.** This proposal makes them selectable only by id. #644's doc comment
   says they "remain in play". Change the comment before #644 merges, or keep them in play once
   their catalog is adopted?
3. **Who ran a derived log.** A consumer who applies its Policy to a supplier's results is the
   author of the derived log, but did not run anything. Under
   [gemara#506](https://github.com/gemaraproj/gemara/pull/506), an assessment without an `executor`
   is credited to the log's author, which would credit the consumer. Should a derived log set every
   `executor`, or point back to the log it came from? Recording that link needs a field the schema
   does not have, so it may belong to a provenance proposal instead.
4. **Who states a requirement's precondition.** Whether a condition is a precondition or what the
   requirement asks for decides between `Not Applicable` and `Passed` or `Failed`. Should the
   catalog author state it in the requirement text, or in a field of its own? If only the evaluator
   decides, a tool can turn a failure into `Not Applicable` and nothing in the log shows it.
5. **The level applicability works at on guidelines.** On a control, `applicability` sits on
   assessment requirements and picks how the objective is met. On a guideline it sits on the whole
   entry, so selecting a group includes or leaves out the guideline, the level of a Statement of
   Applicability. The NIST SP 800-53 export uses it that way: a low, moderate, or high baseline is a
   ready-made control-level selection. A guideline's objective "may encompass multiple situationally
   applicable statements", but statements cannot carry `applicability`. Should they, so the field
   works at the same level on both catalogs? Or should the documentation say it works one level up
   on guidelines?
6. **How classification feeds the decision.** Partly settled: enhancements#3 records a
   classification on the asset class, and the scope asset carries the level as a fact (see
   [Membership](#membership)). How the classification links to a catalog's levels is enhancements#3,
   open question 9. What remains here is a class that changes assurance or, through harmonised
   standards, some of the requirements, such as a CRA product class, rather than a level. Until such
   a class is recordable ([gemara#636](https://github.com/gemaraproj/gemara/issues/636)), is a
   justification that names the class enough?
7. **What logs record of the decision.** Logs record the Policy and the groups it selected, not the
   entries it included or excluded. Absence from a log means "filtered" only against the full
   selection, so a reader has to resolve the Policy, at a known version, and the chain of Policies
   it extends. Is that enough, or should the log carry the resolved selection? An audit needs the
   resolved set: [enhancements#13](https://github.com/gemaraproj/enhancements/issues/13) verifies
   every requirement the Policy governs, and checks that each run used the Policy's selection rather
   than one from its configuration.
8. **More than one scale in a catalog.** Membership is any-match, which is right for levels of one
   scale. A catalog with two scales, such as impact and maturity, would need a Policy to pick one
   level from each and keep entries that match both. Should a catalog declare its scales and the
   order of their levels, so the schema can check that a Policy selects one level per scale?
   - **One level per scale across items.** Selection unites items for one catalog. Two items could
     select `tlp-amber` and `tlp-red`, and the union would bind both halves of CCC's replacing
     pairs, the same failure as open question 12 with no tailoring up. Should one level per scale
     hold across every item for a catalog, not only within one? Because a level binds every asset
     the Policy governs, assets that map to `tlp-amber` and `tlp-red` go in different Policies (see
     [Membership](#membership)); what remains is whether a schema or tool rule enforces that.
9. **Migrating a whole-catalog import.** A v1 Policy that imported a catalog with no applicability
   selected all of it. There is no default that takes the whole catalog, and a tool can't choose the
   entries for the author, so migration can't be mechanical. Should the proposal say so, or allow an
   explicit whole-catalog form?
10. **One requirement, two reasons.** A requirements element has one justification, which can name
    one guideline it implements and one treatment it mitigates. A requirement that a level selects
    and that also carries a mitigation has to be selected again in a second item to name it. The
    same happens when a child ties an inherited requirement to its own register treatment, and when
    one control serves two mitigations (an entry's `mitigates` adding to its item's covers the case
    where both fit one item). Because the register rates inherent risk, a Policy names every control
    that carries a mitigation, so this is the common case, not a rare one (enhancements#3). Should
    an element carry a list of justifications, or should a requirement set be able to annotate
    requirements it has already selected? An ISO 27001 Statement of Applicability often gives
    several reasons for one inclusion: legal, contractual, a risk assessment result, a business
    need.
11. **Which weight wins.** A requirement reached by two items with different weights needs one
    weight. Taking the highest is the obvious rule, but then weights only go up: an entry override
    can lower a weight only inside its own item, and adding entries to an item narrows it, so
    lowering one requirement under a level means listing every requirement at that level. The root
    is structural: `entries` is a selector, and a weight override is an annotation, so overriding
    one requirement's weight shrinks the item to the listed entries. Should the highest win, and
    should there be a per-requirement override that can lower a weight, perhaps in a place of its
    own apart from selection? The prototype takes the highest.
12. **Tailoring up across a replacing pair.** Under CCC's replacing levels, an amber Policy that
    adds a red-only requirement by id still keeps the amber-only half of the pair, and binds both.
    Should adding one half of a replacing pair drop the other, or should a tool report it?
13. **Decisions not yet made, in a Policy read as an SoA.** An ISO 27001 Statement of Applicability
    records a decision for every control. Under Non-Goals, a requirement not yet decided is absent
    from the requirement set, the same as one decided not to apply. Should a Policy be able to
    record pending decisions, or should the proposal say that a published Policy holds only
    decisions made? Recording them would reopen the Non-Goal "Decisions not yet made".
14. **Supporting another party's obligation.** A supplier that is not a GDPR controller selects
    controls because its users are. A binding mode reads as the owner's own duty. Does a
    `Contractual` binding cover it, or does it need a mode of its own? The flow-down paragraph under
    Obligation may already answer it: a processor's duties reach it through the processing
    agreement, which is a contract, plus duties that are its own.
    - **A role that triggers an obligation.** A role such as GDPR controller or processor brings an
      obligation, and the only place to say so is `binding.text`. Is that enough?
15. **Role-dependent mapping strength.** Mapping targets lose `applicability`. One published mapping
    gave a regulation clause one strength for manufacturers and another for open source stewards. A
    role is an obligation input, which has no home on a mapping. Is one MappingDocument per role, or
    prose, enough?
16. **Exceptions to an inherited requirement.** Partly settled: a register acceptance is planned,
    not an exception. An exclusion names it with `accepts`, and a finding it covers stays open. An
    exception is `Waived` and out of scope. A child cannot exclude what its parent selected, so a
    child that cannot keep an inherited requirement stops extending. What remains: should a child
    have a recorded way to deviate from one inherited requirement short of that, and would it use
    `Waived` or a new structure?
17. **Role Policies under one parent.** A product that must follow its business unit's Policy and a
    GDPR controller role Policy can extend only one. Chaining them (business unit, then role, then
    product) forces a hierarchy the two don't have. Should role Policies combine some other way, or
    is one Policy per role and product enough?
18. **An exclusion with a reason alone.** An exclusion for something absent, or for a reason the
    catalog already gives in a group's description or a guidance catalog's `exemptions`, names no
    guideline and no treatment. Should an exclusion's justification be allowed to give `text` alone,
    or must it name what it implements or the acceptance it relies on (`accepts`)? The prototype
    allows `text` alone on exclusions.
    - **Guidance exclusions.** A guideline implements and mitigates nothing, so the prototype gives
      a guidance exclusion `text` only, with no `implements` or `mitigates`. Should it?
19. **Reasons with no field.** A control selected only because the catalog's own description of a
    level says it is for this kind of asset names nothing to implement or mitigate, so its
    justification has nowhere to go but a comment. A weight's rationale has no field either. Should
    either have one? The prototype leaves a selection's justification optional, so either can be
    left out.
20. **A binding's source as a whole document.** `binding.source` cites one entry. A contract or a
    charter that imposes an obligation often has no entries to cite. Should `source` also accept a
    whole artifact? [gemara#638](https://github.com/gemaraproj/gemara/issues/638)'s `#Citation` (a
    mapping reference plus optional locators, such as "Art. 13") answers both cases. Recommended:
    type `source` as `#Citation` once #638 lands, and keep `#EntryMapping` until then.
21. **Inherited guidance.** A child inherits its parent's requirement set. Does that include the
    parent's guidance selections, so that a child's control may `implements` a guideline the parent
    adopted, or must the child select the guidance again?

Settled:

- **Where the adoption trigger lives.** Whether the trigger for adopting a catalog, such as the CRA
  for products on the EU market, is stated as text or cited from scope. Replaced by a guidance
  selection's `binding`, whose `text` states the trigger and whose `source` may cite the clause that
  imposes it (see [Justification](#justification)).
- **Naming the obligations a Policy answers to.** Whether a harmonized set names its obligations in
  a justification or in a field of their own. Replaced by guidance selections: the Policy selects
  the obligations in `requirements.guidance`, and each control selection's `implements` names the
  guideline it meets (see [Meeting obligations through a harmonized
  set](#meeting-obligations-through-a-harmonized-set)).
- **Which treatment a justification names.** `mitigates` names a mitigation, on an item or an entry,
  and never appears on an exclusion. On an item it covers every entry the item selects; on an entry
  it adds to the item's, so that control counts toward both treatments. An exclusion names the
  register acceptance it relies on in `accepts`, which a selection never sets. CUE checks where each
  field appears; which kind of treatment each names needs the register, so it is a tool rule.
  Enhancements#3 records the same among its settled points.
- **The scoring matrix.** There is no matrix: a Policy sets weights, a finding states a
  degree, and ranking is a tool view. This proposal adds only the `weight` fields; a finding's
  `degree` is [enhancements#13](https://github.com/gemaraproj/enhancements/issues/13)'s.

### Test Plan

To be written before `implementable`.

## Alternatives Considered

To be written before `implementable`. Candidates so far:

- **Keep applicability as a general tag.** Every catalog keeps using it for anything. Rejected: it
  cannot mean a selection point and a tag at once, and selection by tag goes wrong as soon as a
  catalog mixes axes.
- **Let a Policy select by label.** Deferred to the labels proposal. It would give labels
  applicability meaning, and selecting a level and a label together needs a rule for combining them.
  Selecting levels and naming entries avoids both for now.
- **Derive selections by following mappings.** Selecting a principle would select every guideline and
  control that maps to it. Rejected as a schema rule: a mapping says two entries are related, not that
  one is required whenever the other is, and a changed mapping would silently change what a Policy
  requires. A tool can follow mappings to suggest a selection.
- **Rename applicability groups to profiles, CIS style.** Rejected: it would rename a stable field,
  and it would take the word OSCAL uses for a selection.
- **Compute membership from the order of levels.** Rejected: higher is stricter but not always a
  superset. CCC replaces a requirement at a higher TLP level rather than adding to it, so each entry
  lists its own levels.
- **Make applicability optional on assessment requirements.** Rejected: it would break every consumer
  that expects a value, and it would hide tagging uses rather than move them.
- **Default to the whole catalog when a requirement set selects nothing.** Rejected: the decision
  would be implicit.
- **Name selections as their own artifact**, as OSCAL profiles do.

## Drawbacks

To be written before `implementable`. Known so far:

- Until labels exist, catalogs that use applicability as a tag have nowhere to move those values.
- "Applicability" means groups and a Policy's selection of them everywhere except the `Not
  Applicable` result, which also covers a false precondition in a requirement's text. An assessment
  log can carry `applicability: [maturity-2]` beside `Not Applicable` for a reason unrelated to the
  groups. The schema documentation explains the difference
  ([gemaraproj/gemara#786](https://github.com/gemaraproj/gemara/pull/786)); renaming the result
  would be a v2 change.

## Implementation History

- 2026-12-10: Proposal opened
- 2026-12-12: Scope widened to cross-artifact addressing
- 2026-12-15: Addressed gemara#754 (applicability filtering in catalog `imports`)
- 2026-12-18: Defined what makes a requirement `Not Applicable` (gemara#779)
- 2026-12-21: Reframed applicability as a justified decision made in three parts, and limited it to
  entries that can become requirements; levels as the author's risk judgment, tailored by the
  organization's risk; reasons for a selection organized as inputs to one decision; added harmonized
  sets, contract flow-down, and CCC testing types as labels (gemara#754, gemara#797,
  finos/common-cloud-controls#1324); defined applicability groups as levels on an ordered scale,
  with CRA classes as an ordered scale of assurance
- 2026-12-21: Revised from a prototype that builds this proposal with enhancements#3 and #13 (gemara
  branch `prototype/0003-0008-0013`, `docs/prototypes/0003-0008-0013/`). `extends` names one parent
  Policy and replaces `imports.policies`; extension is add-only and inherits only the parent's
  requirement set. Profile items and entries carry a
  weight, and `adherence.scoring` turns weight and degree into a band. Several profile items may name
  one catalog: intersection within an item, union across items, exclusions last. A mitigation lists no
  controls; a Risk justification on a profile entry ties a control to it. The Facts basis can cite a
  classification in the risk register. Open questions from the prototype were added.
- 2026-12-22: Revised from the same prototype's next round. `profile` is now `requirements`, the
  Policy's requirement set, with `guidance` and `controls`. A guidance selection is an obligation
  with a `binding`. Justification bases are gone: a control justification names what it
  `implements` or `mitigates`, and `mitigates` names a register treatment. Scope lists assets that
  carry applicability groups, and a level applies because an in-scope asset carries it. Scoring is
  weight only; the matrix, degree definitions and bands are removed. Settled open questions 6, 10,
  15 and 23, and added 24 to 29.
- 2026-12-22: Aligned with enhancements#3. The register's risk criteria map each classification to
  the exact applicability groups a Policy must select, and a tool checks that each scope asset
  carries them; membership is still listed, never computed from order. The register rates inherent
  risk, a Policy selects every control that carries a mitigation and states the target residual,
  and an audit records the actual residual. A child register inherits context only. Narrowed open
  question 7, reworded 20, and added pointers to enhancements#3 in 12, 13 and 21.
- 2026-12-22: Revised after a final review with enhancements#3. An exclusion names the register
  acceptance it relies on in `accepts`, and `mitigates` names mitigations only: a planned
  acceptance, not an exception (`Waived`), and exceptions are out of scope. A level any in-scope
  asset carries binds every asset the Policy governs; an asset's `applicability` says why the level
  is selected. gemara#641 is described as covering exclusions, which this proposal widens. Settled
  open question 12, partly settled 20, and narrowed 21; the scope shapes are cited from
  enhancements#3. Addressing says how a tool matches aliases across files and finds the resources
  a Policy governs.
- 2026-12-22: Dropped the check of a scope asset's levels against the register's classification
  mapping, which enhancements#3 no longer has. Applicability comes from categorization, obligations
  and risk assessment, and using more than one is normal. A reviewer checks a scope asset's level
  against its classification; how to link the two is enhancements#3, open question 13. Narrowed
  open question 7.
- 2026-12-22: Made review-ready. Pointed Schema Compatibility to the phase this proposal lands in
  (enhancements#3, Landing in phases). Collected settled open questions under Settled, merged the two
  on the scoring matrix, and listed three questions under the one they depend on; renumbered from 29
  to 21 and updated references. No design changed.
