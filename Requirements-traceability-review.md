Clean Room — Privileged

Use this guide when a maintainer requests a requirements review. It preserves the useful questions behind the retired implementation-requirements checker as an occasional human or agent review, without maintaining a dedicated validation suite or requiring a review on every PR.

The capability roadmap guides planning. The implementation ledger and retained receipts explain what has actually been demonstrated. The 348 atomic rows are a traceability index, not a backlog, estimate, completion percentage, or requirement that one PR finish a capability.

## Sources and baseline

These links identify the PR #162 snapshot used to prepare this guide. For a new review, record the exact target commit and use that revision's files.

| Source | Purpose |
| --- | --- |
| [Requirements baseline](https://github.com/defenseunicorns/aster/blob/fe01993135f04236ca789bfdef2b953356b3c751/data-mesh-requirements.md) | Original product intent and stable provenance |
| [Capability roadmap](https://github.com/defenseunicorns/aster/blob/fe01993135f04236ca789bfdef2b953356b3c751/docs/validation/capability-roadmap.md) | Coherent outcomes, sequencing, dependencies, and claim boundaries |
| [Requirements matrix](https://github.com/defenseunicorns/aster/blob/fe01993135f04236ca789bfdef2b953356b3c751/docs/validation/requirements-matrix.csv) | Stable requirement IDs and source mapping |
| [Implementation trace](https://github.com/defenseunicorns/aster/blob/fe01993135f04236ca789bfdef2b953356b3c751/docs/validation/requirements-implementation.csv) | Per-requirement status, evidence, owner, and remaining gap |
| [Implementation ledger](https://github.com/defenseunicorns/aster/blob/fe01993135f04236ca789bfdef2b953356b3c751/docs/validation/requirements-status.md) | Evidence interpretation, historical source freezes, and retained receipts |
| [Security profile disposition](https://github.com/defenseunicorns/aster/blob/fe01993135f04236ca789bfdef2b953356b3c751/docs/validation/security-profile-requirements-disposition.md) | Reviewed applicability overlay |

The recorded requirements SHA-256 is `e88bcc6c717a5175a460205fdc084aaa2e1f020a142a84087f9881677da02987`. The recorded matrix SHA-256 is `57518c2aaeb7341f0d2ef7169a30a1666e337def2bb6a34f9225fad6e438e5b2`.

Those digests identify historical inputs; they are not values to silently replace when content changes. A deliberate baseline revision needs its own rationale and provenance. Review later applicability decisions alongside the baseline rather than rewriting history.

## Review a chosen change

1. **Set the boundary.** Record the target commit, capability or maintenance concern, affected requirement IDs, and environment. Select rows because the implementation or evidence changed, rather than scanning all rows as a work queue.
2. **Check input identity and row integrity.** When relevant to the requested review, compare the baseline digests, verify matrix IDs occur exactly once in the trace, and identify missing or extra IDs. Check that IDs still point to the intended statements.
3. **Follow each material claim.** Open the named source, test, receipt, or historical commit. Confirm that it supports the specific class, profile, platform, topology, failure behavior, and durability claim. A file's existence alone does not establish the claim.
4. **Distinguish implementation from observation.** `implemented-uncredited` records mechanisms and bounded automated evidence. `observed-bounded` additionally needs the stated retained execution receipt. Neither implies general support or release authorization. A successful current CI run does not reproduce a historical physical receipt.
5. **Check the surrounding account.** Compare changed rows with the ledger, roadmap, and public implementation boundary. Report unsupported status upgrades, invented or stale evidence pointers, missing remaining gaps, and contradictory claims. Edit exact IDs only when their boundaries change.
6. **Preserve dependencies and history.** Keep source revisions, receipt identities, nonclaims, and external decision owners explicit. Future, provisional, stakeholder, and external-gate rows do not automatically block unrelated increments.

An optional one-time digest check in the selected checkout is:

```sh
shasum -a 256 data-mesh-requirements.md docs/validation/requirements-matrix.csv
```

## Record the result

Put a short result in the relevant PR, issue, or review record: target commit; selected IDs; evidence inspected; supported and unsupported claims; remaining decisions. Record unreviewed scope explicitly. A review of selected rows is not a complete trace audit.

An agent can be asked:

> Use the Aster Wiki requirements traceability review guide to review commit `<sha>` for `<capability or IDs>`. Read the applicable repository contribution instructions. Compare the relevant baseline, matrix, trace, ledger, roadmap, code, and retained evidence. Report contradictions and exact affected IDs. Do not change files unless separately requested.

## Cleanup disposition

[PR #162](https://github.com/defenseunicorns/aster/pull/162) removes the automated checker. This guide retains its traceability purpose without preserving its generated mappings, prose checks, or implementation as a new test framework. [Issue #159](https://github.com/defenseunicorns/aster/issues/159) supplies the curation approach: keep durable knowledge, discard routine scaffolding, and retain source links. Repository evidence stays at its existing versioned locations; this page does not award requirement credit.
