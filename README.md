# Gemara Enhancements

This repository tracks proposals for significant changes to [Gemara](https://github.com/gemaraproj/gemara).
An enhancement proposal describes a change before anyone builds it, so maintainers and the community
can agree on the problem and the approach first.

## When you need a proposal

Write a proposal when a change:

- adds, removes, or renames an artifact type, or reshapes an existing one
- breaks the schema contract (see [Schema compatibility](https://github.com/gemaraproj/gemara/blob/main/CONTRIBUTING.md#schema-compatibility))
- changes the logical model or how layers relate to each other
- spans more than one repository, such as the schemas, the SDKs, and the website
- needs discussion before anyone can agree on a design

You don't need a proposal for bug fixes, documentation updates, new test cases, or small
backward-compatible additions. Open an issue or a pull request in the affected repository instead.
If you aren't sure, open a tracking issue here and ask.

## Proposals and decisions

Anyone can write a proposal. A proposal argues for a change, and it can be revised until the change
ships.

When maintainers choose between options, they record the choice as an Architecture Decision Record
(ADR) in [`decisions/`](decisions/) and link it from the proposal's `related-adrs` field. If there is
only one viable option, there is no ADR.

ADRs don't change once they merge. To change a decision, write a new ADR that supersedes the old one.
See [decisions/README.md](decisions/README.md) for the rules.

## Process

1. **Open a tracking issue** in this repository using the *Enhancement* issue template. The issue
   number becomes the proposal number.
2. **Copy the template.** Copy [`proposals/NNNN-template`](proposals/NNNN-template) to
   `proposals/<issue-number>-<short-name>/`, for example `proposals/0012-policy-inheritance/`.
   Pad the number to four digits.
3. **Fill in the summary and motivation first.** Open a pull request with `status: provisional` once
   those sections are ready. Maintainers can then agree that the problem is worth solving before you
   write the full design.
4. **Complete the design.** When the proposal is ready to build, set `status: implementable` and ask
   for review. A maintainer approval on the pull request accepts it. If maintainers chose between
   options, they add an ADR to `decisions/` (see [Proposals and decisions](#proposals-and-decisions)).
5. **Build it.** Link the implementation pull requests from the tracking issue. Update the proposal if
   the design changes along the way.
6. **Close it out.** When the change ships, set `status: implemented` and close the tracking issue.

## Status

| Status          | Meaning                                                             |
|:----------------|:--------------------------------------------------------------------|
| `provisional`   | The problem is accepted; the design is still being worked out.     |
| `implementable` | The design is approved and ready to build.                          |
| `implemented`   | The change has shipped.                                             |
| `deferred`      | The proposal is on hold; it may come back later.                    |
| `rejected`      | Maintainers decided not to make the change. The proposal says why.  |
| `withdrawn`     | The author stopped pursuing the proposal.                           |
| `replaced`      | A later proposal supersedes this one. The metadata links to it.     |

Keep rejected and withdrawn proposals in the repository. They record why an idea didn't go ahead.

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md).
