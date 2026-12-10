# Architecture Decision Records

An Architecture Decision Record (ADR) records a choice the Gemara maintainers made between options:
what they chose, why, and what they turned down. When there is only one viable option, there is
nothing to choose and no ADR is written.

Most changes start as an [enhancement proposal](../README.md). Anyone can write one, and it can be
revised until the change ships. When maintainers choose between options while reviewing a proposal,
they write an ADR here and link it from the proposal's `related-adrs` field.

## Writing an ADR

Copy [NNNN-template.md](NNNN-template.md) to `NNNN-short-name.md`, using the next free number. An ADR
arrives with status `Accepted` or `Rejected`.

## ADRs don't change

Once an ADR merges, it stays as written. The one allowed edit is appending a note to the end of its
Status line when a later ADR replaces or changes it:

```markdown
- **Status:** Accepted; Superseded by [ADR-0042](./0042-new-thing.md)
- **Status:** Accepted; Modified by [ADR-0042](./0042-new-thing.md)
```

To change a decision, write a new ADR and add one of these notes to the old one in the same pull
request. Maintainers review every change to this folder and turn away any other edit, deletion or
rename. This README and the template can be updated.

## Records

ADRs 0001 to 0022 were first published on the Gemara website and moved here unchanged, apart from
page headers and links. ADR-0020 was marked Accepted when it moved; it had shipped in
[gemaraproj/gemara#359](https://github.com/gemaraproj/gemara/pull/359).

| ADR | Title | Status |
|---|---|---|
| [0001](0001-logical-model.md) | Create A Logical Model for GRC Engineering Activities | Accepted; modified by 0009 |
| [0002](0002-model-schemas.md) | Create Schemas for Each Layer in the Logical Model | Accepted; modified by 0009 |
| [0003](0003-go-sdk-layer-2.md) | Create Go SDK to Support "Layer 2" Authors and Consumers | Accepted |
| [0004](0004-go-sdk-layer-4.md) | Extend Go SDK for "Layer 4" Based on the Privateer Project | Accepted; modified by 0009 |
| [0005](0005-cuegen-go.md) | Enforce Automated Alignment from Schemas to SDK | Accepted |
| [0006](0006-unified-package-structure.md) | Unified Go SDK Package Structure | Accepted; modified by 0007, 0009 |
| [0007](0007-isolate-concepts-from-code.md) | Isolate Concepts from Code | Accepted |
| [0008](0008-model-lockin.md) | Finish Development on the Model and Common Terms | Accepted |
| [0009](0009-sensitive-activities.md) | Formalize Sensitive Activities as a Layer | Accepted |
| [0010](0010-dual-ladder-layers.md) | Dual-ladders Within Each Layer | Accepted |
| [0011](0011-definition-measurement.md) | Adjust "Upper" and "Lower" Layer Descriptors into "Definition" and "Measurement" | Accepted |
| [0012](0012-schema-types.md) | Refine Terms for Top-level Schema Types | Accepted |
| [0013](0013-enum-casing-conventions.md) | Enum Casing Conventions | Accepted |
| [0014](0014-mapping-boundaries.md) | Mapping Boundaries | Accepted |
| [0015](0015-nest-imported-fields.md) | Nest Imported Fields Under imports Struct | Accepted |
| [0016](0016-base-log-type.md) | Base Log Type | Accepted |
| [0017](0017-base-catalog-type.md) | Base Catalog Type | Accepted |
| [0018](0018-promote-nested-concepts-to-catalogs.md) | Promote Nested Concepts to First-class Catalogs | Rejected |
| [0019](0019-promote-capabilities.md) | Promote Capabilities to a First-class Catalog | Accepted |
| [0020](0020-groups.md) | Merge Family and Category into Group | Accepted |
| [0021](0021-lexicon.md) | New schema for Lexicon artifacts | Accepted |
| [0022](0022-evidence-on-assessment-log.md) | Add Evidence to AssessmentLog | Accepted |
| [0023](0023-declarative-contracts-in-spec-repo.md) | Declarative Contracts Live in the Spec Repository | Accepted |
| [0024](0024-publishing-consumption-in-client-kit.md) | Publishing and Consumption Live in the Client Kit | Accepted |
