---
title: Refocus grcli on building, publishing and auditing Gemara aggregates, and fold in the MCP server
number: 0004
authors:
  - "@jpower432"
status: provisional
created: 2026-12-07
last-updated: 2026-12-22
tracking-issue: https://github.com/gemaraproj/enhancements/issues/4
affected-repositories:
  - gemaraproj/grcli
  - gemaraproj/gemara-mcp
  - gemaraproj/grc-store-clientkit
  - gemaraproj/gemara
  - gemaraproj/go-gemara
  - gemaraproj/gemara-publish-action
  - gemaraproj/gemara-ai
  - gemaraproj/gemara-mcp-eval-infra
replaces: []
replaced-by: []
related-adrs:
  - "0023"
  - "0024"
---

# 0004: Refocus grcli on building, publishing and auditing Gemara aggregates, and fold in the MCP server

## Summary

This proposal narrows grcli to one workflow that works against any OCI registry. Give it
a Gemara artifact, usually a policy, and it resolves everything the artifact depends on
and produces an **aggregate**: a signed bundle of the root, its dependencies, the lockfile
that pinned them, and an analysis of what the root requires. Eight commands:

- `validate` checks an artifact against its Gemara release.
- `build` resolves and checks a root's references, writes or honors a lockfile, and
  produces an aggregate.
- `publish` pushes and signs an aggregate.
- `unpack` fetches an aggregate or bundle, checks every signature, and lays it out.
- `replay` works an aggregate out again from its own contents and compares the result.
- `audit` runs check sets, shipped by the project or written by the consumer.
- `compare` lists what changed between two aggregates' analyses.
- `mcp serve` replaces gemara-mcp.

Hub-specific code leaves grcli and the project. gemara-publish-action becomes a thin
wrapper around grcli. The work ships in five phases, with one cutover in phase 3.

## Motivation

**The scope is more than the project should carry.** grcli is both a tool for Gemara
artifacts and a client for a hub: login, token exchange, a credential store, hub
discovery, staged publishing and signer lookup. The hub's protocol is maintained outside
the project, so the project maintains a client for a contract it doesn't control. Neither
resolving a policy nor checking a signature needs any of it, now that the bundle format in
gemaraproj/gemara#648 works with any OCI registry. Dropping it lets the project spend its
time on what only it can provide.

**The same work is done in several places.** grcli and gemara-publish-action both publish.
grcli, gemara-mcp and the action each validate in their own way, so one artifact can get
different verdicts. grcli and gemara-mcp have separate release pipelines.

**No published record says what a policy requires.** A policy imports guidance and
catalogs, narrows them by applicability, excludes and constrains requirements, and says
how each is assessed. Today every consumer has to work out the result for themselves.
gemaraproj/grcli#9 asks for the resolution and lockfile part of this.

**Nothing says when a dependency goes bad.** Controls, requirements and guidelines carry a
lifecycle `state` and `replaced-by`, but a policy that pinned a catalog last year can't
see that the next release retired a control it relies on.

The design follows one split: formats belong in the spec, execution in grcli, and hub
interaction in a separate client. It departs from grcli#9 in one way: grcli#9 left derived
artifacts to consumers, and here the analysis is published with the aggregate.

### Goals

- grcli works the same against any OCI registry, with no hub-specific behavior.
- One publishing path, and one validation path for the CLI, the MCP server and the action.
- A root's dependencies are pinned, carried with their own signatures, and analyzed, all
  under one signature.
- A wrong reference fails the build instead of changing the analysis.
- Consumers decide which signers they trust and which checks they run.
- The same root and lockfile give the same analysis, with or without a network.

### Non-Goals

- Defining formats or rules. The spec owns the lock, analysis, aggregate, comparison and
  check set formats. [enhancements#9](https://github.com/gemaraproj/enhancements/issues/9)
  owns the reference rules.
- Compliance assessment. `audit` checks an aggregate, not a system or an organization.
- An advisory feed, which needs its own format and proposal.
- Judging whether a change tightens or loosens a policy. That is left to gemara-ai or a
  reviewer.
- Git sources, version ranges, combining results across policies, and new MCP
  capabilities.
- Any change to grc.store or its protocol.

## Proposal

### Where each piece lives

| Piece | Lives in |
|---|---|
| Schemas, formats, and the rules for working out an analysis | gemaraproj/gemara |
| Packing and unpacking bundles, walking references | gemaraproj/go-gemara |
| Everything the eight commands do | gemaraproj/grcli |
| CI publishing, by calling grcli | gemaraproj/gemara-publish-action |
| Skills and prompts, which call grcli | gemaraproj/gemara-ai |
| Hub clients | Outside the project |

gemara-mcp is archived once `grcli mcp serve` replaces it.

### The aggregate

An aggregate holds:

- **The root and every document it depends on.**
- **Each dependency's OCI manifest and Sigstore signature bundle**, so a consumer can
  check its publisher with or without a network. Local documents have neither.
- **The lockfile.**
- **The analysis.** Roots with no analysis rules yet, such as a catalog on its own, get an
  aggregate without one (open question 5).

The aggregate's signature covers all of it. A #648 bundle can't hold this: it allows only
`artifact` and `import` documents, and its `references/` directory and OCI referrers are
outside the signature. The spec needs a new bundle format version, and phase 3 waits on it.

### build and the lockfile

`build <root>` follows `metadata.mapping-references` from the root through everything it
leads to:

| Reference | What `build` does |
|---|---|
| `oci` url | Fetches the exact version named and checks its signature against the trust policy. |
| No `url` | Looks up the `id`, which is the target's `metadata.id`, in the user's configured repositories (open question 3). Then as above. |
| `file://` url | Treats the document as part of the root, with no signature of its own. The path must stay inside the repository, or the root's directory if there is none. In a fetched dependency, it can only name a document in that dependency's bundle. |
| Any other `url` | Records it as external and doesn't fetch it. An external import is allowed, is printed, and is listed in the analysis as not analyzed. |

Any other reference that an import depends on must resolve, or `build` fails and names it.

The lockfile works like Cargo's. `build` writes it when there is none, and otherwise uses
the locked digests and resolves only new references. `build --locked`, for CI, fails if
the lockfile would change. It compares each dependency's digest and signer identity, so
re-signing unchanged bytes passes. The root and local documents are source and aren't
compared.

If one artifact is referenced at two versions, `build` fails and shows both paths. With
`--allow-conflicts`, each referrer gets the version it named and the conflict is recorded.
An artifact's identity is the OCI repository it resolved to, or its path if it is local.

**The reference check.** A document can resolve while an id pointing into it is wrong. A
mistyped exclusion, for example, leaves the excluded control in play. So before the
analysis, `build` runs the enhancements#9 rules over the locked documents:

- It fails if a broken or uncheckable reference is one the analysis depends on, or if a
  broken one is in the root. It writes nothing.
- It reports other broken references in dependencies and continues.
- It reports references it can't check as unchecked, never as passed. References into
  external sources are always in this group and don't fail the build.

The check runs for every root, so an EvaluationLog that cites a requirement its catalog
doesn't have also fails, as long as the log declares which catalog it means.

`build` writes an unsigned aggregate to a local file. `--offline` builds from a cache of
documents, manifests, signatures, schemas and the Sigstore trust root. The cache is keyed
by digest, because tags can move on an arbitrary registry.

### publish

`publish <aggregate> <ref>` pushes and signs an aggregate that `build` wrote, keyless in
CI or with a key. Publishing it to a second reference copies the aggregate and its
signature, which covers promotion.

### unpack

`unpack <ref>` checks the aggregate's signature, every digest, and every dependency's own
signature before it writes anything. No flag skips this, and it takes only registry
references. Plain bundles get the checks their format defines.

The output keeps the manifest and signatures, so `replay`, `audit` and `compare` can check
an unpacked directory as they would the registry copy. That is how an aggregate reaches a
machine with no network. A dependency that is itself an aggregate is treated as a
document, and its analysis isn't reused.

### Trust

The user's trust policy names the identities expected for each registry or repository. It
comes from user configuration, an environment variable or a flag, never from the project
or the aggregate, following grcli#9. Every command that fetches or reads a signed
aggregate checks it and each dependency against that policy. The signer recorded in the
lockfile only makes a change of signer visible in review.

A trust policy is required from phase 2, with no fallback to a signer a hub recorded.
grcli embeds a Sigstore trust root so the first run works offline, refreshes it through
TUF when it can, and keeps `GRCLI_TRUSTED_ROOT` for private instances.

### The analysis

The analysis has five sections:

- **Applicability:** the policy's scope and the groups it selects from each catalog.
- **Imports:** every import at its locked digest, with exclusions and constraints.
- **Guidance:** the guidance each control in play maps to.
- **Controls:** the controls and assessment requirements in effect.
- **Assessment routes:** the plans and methods that cover each requirement, and how often.

Each entry records its origin and mappings. A gaps summary lists guidance no control maps
to and requirements with no assessment route. When enhancement 0003 lands, the analysis
also shows the policy's risk chain.

Consumers will rely on this signed content, so the spec has to define the rules for
working it out, not only its shape. Otherwise two tools could sign different answers.

### replay

`replay <aggregate or ref>` asks whether the same inputs give the same result. It checks
signatures where there are any, checks the lockfile against the documents, reruns the
reference check and the analysis, and names any section that differs. The lockfile check
catches a missing entry, a swapped document or version, and a reference wrongly marked
external or local. A document that declares no version is reported as unchecked.

It never resolves anything, and it uses the rules for the analysis version the aggregate
names. One thing stays the builder's word: which repository a bare `id` was looked up in.

### audit

`audit <aggregate or ref>` asks whether an aggregate meets the checks the consumer cares
about. A **check set** is a named, versioned list of checks over an aggregate's documents,
lockfile, signatures and analysis. The project ships some, and consumers write their own.
`--checks` names the sets to run and replaces the default, `upstream`. An aggregate can't
choose the sets it is audited with, and the output names each set and version that ran.

The shipped `upstream` set covers what can change after publishing:

- **Lifecycle.** It finds the newest version of each dependency and reports entries the
  analysis depends on that are now `Deprecated` or `Retired`, with `replaced-by` as
  written. It ignores and reports a newer version whose signature fails the trust policy,
  so a pushed tag can't hide or fake a retirement.
- **Signatures.** It rechecks each dependency against the current trust policy, which
  works offline. When online, it also reports a locked tag that has moved.

A check that can't run is reported as unchecked, never as passed. That includes the
lifecycle check on an aggregate with no analysis.

### compare

`compare <a> <b>` lists every change between two aggregates' analyses: requirements,
applicability, guidance mappings, assessment routes, dependency digests and gaps. It
checks the signatures of anything it fetches, and doesn't judge what a change means.

### The MCP server

`grcli mcp serve` keeps gemara-mcp's tools and `gemara://` URIs. Prompts and `--mode` don't
come over, since prompts are moving to gemara-ai (gemaraproj/gemara-mcp#149). The migrate
tool is therefore available to every client. It writes nothing.

The validate tool and `grcli validate` share one in-process implementation, starting from
gemara-mcp's. The artifact's own metadata decides the type and version. The tool's
arguments apply only when the artifact doesn't declare them, and `version` no longer
defaults to `latest`.

## Design Details

### Command structure

| Command | Writes | Exit codes |
|---|---|---|
| `validate <file> [--spec <dir>] [--offline]` | Nothing | 0 valid, nonzero otherwise |
| `build <root> [-o <file>] [--locked] [--allow-conflicts] [--offline]` | Lockfile, aggregate | 0 built, nonzero otherwise |
| `publish <aggregate> <ref>` | The registry | 0 published, nonzero otherwise |
| `unpack <ref> [-o <dir>]` | A directory it owns | 0 verified and written, nonzero otherwise |
| `replay <aggregate or ref>` | Nothing | 0 match, 1 differs or a check fails, 2 can't compare, 3+ error |
| `audit <aggregate or ref>... [--checks <set>]...` | Nothing | 0 clean, 1 findings, 2 something unchecked and no findings, 3+ error |
| `compare <a> <b>` | Standard output | 0 no change, 1 changes, 2+ error |
| `mcp serve [--offline]` | Nothing | |

`replay` exits 2 when there is no analysis or grcli doesn't support its version. `audit`
always lists what it couldn't check. Commands that write check everything first and
install their output atomically where the platform allows.

How today's commands map:

| Today | After |
|---|---|
| `validate` | In process, phase 1. |
| `unpack` | Requires a trust policy from phase 2, without `--no-verify` or unverified `--source`. `build` replaces `--with-imports` and `--with-references` at the cutover. |
| `verify` | Requires a trust policy from phase 2. Removed at the cutover: `unpack` always verifies, and `audit` rechecks. |
| `publish` | Publishes aggregates to any registry, phase 3. |
| `cat` | Removed at the cutover. Use `unpack`, then read the file. |
| `login`, `logout`, `versions` | Removed at the cutover. Credentials come from ORAS and Docker configuration. |

### What grcli needs from the formats

- **Lock.** The root, format version and allowed conflicts. For each entry: the reference
  it came from, its identity, OCI location, digest, `gemara-version`, observed signer,
  licence if recorded, and whether it is a dependency or an analysis input. Signature
  digests are information only. Local entries record a path, external ones a `url`.
- **Analysis.** The root and lockfile digests, the five sections, the gaps, allowed
  conflicts and the format version. Every entry has a stable identity from its catalog and
  entry ids. It has no timestamps, host names or file paths, and is canonical JSON
  (RFC 8785), so equal analyses have equal digests.
- **Aggregate.** Places for the lockfile, the analysis, and each dependency's manifest and
  signature, all covered by the signature.
- **Comparison.** Changes keyed by those stable identities, with both values. A requirement
  that moved between catalog versions is one change, not a removal and an addition.

### gemara-publish-action

The action installs a pinned, verified grcli and runs `build`, then `publish`. It uses
`--locked` when a lockfile is committed, and an input can require one. A new input takes
the trust policy, needed only when the root depends on something in a registry. Promotion
becomes a second `publish`. This closes gemaraproj/gemara-publish-action#40.

### Moving the hub client out

grcli's hub code moves to `grc-store-clientkit` or is dropped, and the client kit leaves the
project to sit with the `grc-store-protocol` it implements. grcli stops importing both,
using the spec's media types, an SPDX library and sigstore-go instead.

The client kit's module path changes, so privateer-sdk and the Privateer plugins update
their imports. A final release under the old path can point to the new one. People who
publish to grc.store can use its own client, or `grcli publish` to its registry followed by
whatever step it asks for.

This differs from ADR 0024 (gemaraproj/enhancements#11), which makes the client kit the
shared library for hub interaction. It also answers what ADR 0023 left open: the hub wire
format is not one of the spec's contracts.

### Phases

Each phase keeps what grcli does today, except hub publishing, which ends at the cutover.

| Phase | Ships | Waits on | Done when these tests pass |
|---|---|---|---|
| 1 | In-process `validate`; `mcp serve`; a final gemara-mcp release, archived one grcli release later | The release pipeline (gemaraproj/grcli#18) | One verdict, MCP parity |
| 2 | `unpack` on the #648 format, with a required trust policy. `verify` stays, with the same rule, which also covers `--with-references` | gemaraproj/gemara#648; open question 1 | Bundle conformance, trust for `unpack` and `verify` |
| 3 | `build` and the lockfile, with no analysis yet; `publish`; the action as a wrapper; then the cutover | The lock format; the aggregate format; open question 3 | Lockfile, references, trust, any registry |
| 4 | The reference check, then the analysis, `replay`, and `audit` with `upstream` | enhancements#9; the analysis format and rules; open questions 4 and 6 | Reference check, analysis, replay, audit |
| 5 | `compare` | The comparison format | Comparison |
| Later | A check set for advisories | Its own proposal | |

The reference check can ship in phase 3 if its rules are ready. The analysis doesn't ship
without it. Phases 1 and 2 don't wait for the new formats.

### Open questions

1. **Trust policy format.** A file in the user's configuration, identity and issuer pairs
   per registry pattern, or Sigstore's own format. Gates phase 2.
2. **A `migrate` command.** The MCP server has a migrate tool and the CLI has no
   equivalent.
3. **Where references point.** Where `build` looks up a bare `id`, and how today's
   `https://grc.store/<ns>/<id>` references keep resolving. A user-level rewrite from a URL
   prefix to an OCI repository would cover the second without hub code. Gates the cutover.
4. **Finding the newest upstream version.** Listing tags works on most registries, but
   some limit it. The spec may need a convention. Gates phase 4.
5. **Roots other than a policy.** What the analysis reports for a catalog or guidance
   document on its own.
6. **The check set format.** How a consumer writes a check, and where shipped sets live.
   CUE over the analysis would reuse grcli's engine, but upstream checks need data gathered
   first. Consumers' sets shouldn't run arbitrary code. Gates phase 4.

### Schema Compatibility

The Gemara artifact schemas don't change. The spec gains the formats above, each through
its own change. #648 v1 consumers will reject aggregates, as that format's versioning
rules intend.

Breaking changes:

- **Phase 2.** `unpack` and `verify` need a trust policy, and `unpack` loses `--no-verify`
  and unverified local layouts.
- **Phase 3, the action.** Workflows with registry dependencies must supply a trust policy.
  Documents at `https://` urls are recorded as external, no longer fetched into the bundle.
  Bundles signed with the action's default cosign (v2.4.0) must be signed again before
  others can build on them. The action gets a new major version.
- **Phase 3, the cutover.** The commands above are removed, `publish` changes, and the
  client kit's module path changes. These land in one release, timed with
  the registry signing migration.

`gemara-mcp serve` configurations change one command name. Those that use prompts or
`--mode` move to gemara-ai's skills.

### Test Plan

- **One verdict.** Every fixture in gemara's `test/test-data` gets the same result from
  `grcli validate` and the MCP tool, with and without the tool's arguments.
- **MCP parity.** gemara-mcp-eval-infra's cases give the same results on both servers.
- **Any registry.** The full workflow runs in CI against a plain OCI registry with no hub.
  The action and a local grcli give the same result from the same lockfile.
- **Bundle conformance.** `unpack` matches the expected outcome for each #648 and aggregate
  fixture.
- **Trust.** `unpack` and `verify` fail with no trust policy. `unpack` fails on an aggregate
  signer the policy doesn't name, and `build` and `unpack` fail on such a dependency signer,
  even when the lockfile records it.
  Changing one byte of the lockfile, analysis or a carried signature fails `unpack`.
- **Lockfile.** A second build changes nothing. `--locked` fails on a changed reference,
  moved tag or new signer, and passes on a re-signed dependency or an edited local
  document. Version conflicts fail, or are recorded with `--allow-conflicts`.
- **References.** Each row of the table in "build and the lockfile" behaves as described.
  `file://` paths that leave the repository fail, including through symlinks. A policy with
  only local documents builds with no trust policy.
- **Reference check.** A wrong id in an exclusion, applicability group, constraint or
  assessment plan fails and names the field. So does a `requirement-id` found in two
  imported catalogs. A broken reference the analysis doesn't use is reported only.
- **Analysis.** Each section is right for fixture policies with known contents. Online and
  offline builds from one lockfile give the same digest.
- **Replay.** An untouched aggregate matches with no network. A changed analysis, a dropped
  or swapped lockfile entry, or a false external mark exits 1. No analysis, or an
  unsupported version, exits 2. An edited unpacked directory fails.
- **Audit.** A retired upstream control is reported. The same retirement from an untrusted
  signer is ignored and reported. An unreachable upstream exits 2. Shipped and consumer
  sets run together, and nothing in an aggregate changes which sets run.
- **Comparison.** Policies that differ in one way produce exactly that change. Online and
  offline builds produce none.
- **Safe writes.** Interrupting any writing command leaves the previous state intact.

## Alternatives Considered

- **Keep hub support in grcli behind a flag or plugin, or keep the client kit and rename
  it.** Either way the project still maintains a client for a protocol it doesn't own.
- **Share a validation library and keep gemara-mcp.** This fixes the verdicts but keeps two
  release pipelines.
- **Leave publishing to the action.** It would have to reimplement the resolver and the
  analysis, or call grcli anyway.
- **Keep the analysis as a local report.** Every consumer repeats the work, and nothing
  signed says what the publisher meant.
- **Carry the lockfile and analysis as OCI referrers or in `references/`.** The bundle's
  signature covers neither.
- **Trust dependencies through the aggregate's signer.** The builder would then decide
  which publishers count.
- **Use the aggregate as the lock.** A moved tag would be found only after publishing.
- **Separate `resolve` and `verify` commands.** `build` can write the lockfile, and `verify`
  next to `validate` is easy to confuse or forget.
- **A fixed list of checks in `audit`.** Consumers have their own rules and would each need
  another tool.
- **Put `replay` inside `audit`.** The spec decides replay's answer and the consumer decides
  audit's. Combined, a failure wouldn't say which was wrong.
- **Fall back to the hub's signer until the cutover.** This only delays the same break.
- **Trust on first use.** A committed file would choose who is trusted, which grcli#9 rules
  out.
- **Git sources.** The schema has no reference form for them, and there is no signature to
  check.
- **A full package manager.** An earlier draft had seventeen commands. `update` has nothing
  to do with exact versions, and `tree` and `why` served no stated need.
- **A text diff in place of `compare`.** One changed applicability group can drop dozens of
  requirements that never appear in the diff.

## Drawbacks

- People who publish through the hub flow, and importers of the client kit, have to change
  their tooling.
- Users must write a trust policy that names every upstream publisher. That is more setup,
  and a break before the cutover.
- Phases 3 to 5 depend on spec formats and rules that don't exist yet.
- The action's users come to depend on grcli's release pipeline too.

## Implementation History

- 2026-12-07: Opened from gemaraproj/grcli#9 and gemaraproj/enhancements#2, starting from
  the design doc [Expanding grcli into the Gemara Workbench
  CLI](https://docs.google.com/document/d/16k9cXLoVM0kn4g_L8bMGFk7qwoflqXIQ7oXJ5eK8m2E/edit?usp=sharing).
- 2026-12-10: Cut from seventeen commands to six.
- 2026-12-21: Rebuilt around the aggregate, with seven commands and five phases.
- 2026-12-22: Added the reference check, `replay` and check sets. Condensed, and the
  motivation refocused on project scope.
