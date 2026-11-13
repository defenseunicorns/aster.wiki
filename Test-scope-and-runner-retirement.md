Clean Room — Privileged

Aster's testing effort should protect its synchronization product: data semantics, authorization, persistence, wire interoperability, bounded hostile-input handling, and supported application interfaces. Dedicated self-tests of CI runner machinery are outside the chosen maintenance scope for the PR #162 cleanup.

The selected approach retires the fuzz-runner dispatch/failure suite and workspace-command splitting suite without requiring replacement suites. Aster consumes Cargo, nextest, GitHub Actions, and other established tools; it is not developing those runners. Custom wrappers remain operational code that maintainers can inspect when diagnosing an actual problem.

## What stays executable

Retain tests that exercise Aster's externally meaningful behavior: publication and recovery, conflict handling, durable delivery, authorization and replay rejection, protocol encoders and decoders, conformance vectors, and resource or parser boundaries. Product fuzz targets remain useful even when a suite testing the script that launches them is removed.

Tests whose only purpose is to freeze exact help wording, source fragments, documentation prose, or a workflow's textual arrangement can be removed rather than migrated to the Wiki. Tests of elaborate fake implementations should not substitute for exercising the production implementation.

## How infrastructure is maintained

Use the existing tools' exit status, job logs, test reports, and focused investigation when a failure occurs. When changing invocation or wrapper logic, a maintainer can run the affected commands and inspect which packages or targets executed and whether failures surfaced. This is practical verification of a change, not a standing requirement to maintain a separate runner test framework.

A green result supports only the work shown to have executed. It does not establish that an omitted target ran, that all platform branches were exercised, or that every possible tool failure would propagate. This is the accepted coverage tradeoff of retiring those suites; Wiki prose does not execute or simulate them.

The repository's contribution instructions still apply to product defects and their regression tests. This decision does not authorize weakening product failure-path coverage, hiding failed checks, or claiming qualification from a skipped workload.

## Documentation and history

[Requirements traceability review](Requirements-traceability-review) and [Protocol schema alignment review](Protocol-schema-alignment-review) retain useful review knowledge as optional maintainer-requested work. They do not establish new CI gates or require agent review on every change.

Use the Wiki for durable historical explanations, decision rationale, and useful experiment summaries with links to their source revisions. Discard obsolete task checklists, duplicate copies, and routine implementation instructions. Keep source-bound schemas, vectors, and retained evidence at their versioned repository locations unless a separate migration preserves their dependencies and provenance.

This disposition follows the maintainer's direction on November 13, 2026, for [PR #162](https://github.com/defenseunicorns/aster/pull/162). [Issue #159](https://github.com/defenseunicorns/aster/issues/159) describes the broader archive curation work; this page does not claim that archive migration is complete.

The retired suites can be inspected at the [pre-cleanup source revision](https://github.com/defenseunicorns/aster/tree/1c5cd0b32cb69ccd8b4feca1021c8c6e477bb8b8/tools). Their history remains available without copying their scaffolding into the Wiki.
