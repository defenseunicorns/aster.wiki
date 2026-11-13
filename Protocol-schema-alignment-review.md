Clean Room — Privileged

Use this guide when a maintainer requests a protocol alignment review. It captures the useful compatibility questions from the retired checker as a focused review of the specification, schema, and executable wire behavior. It does not recreate source-text matching or documentation wording tests.

Aster's protocol is an implementation-independent contract. The review asks whether another implementation following the published contract would exchange the same bytes and handle the same states. Merely finding a symbol or sentence in a source file does not answer that question.

## Reference snapshot

These links describe the PR #162 snapshot, not an automatically current compatibility registry. Review new changes against their exact commit.

| Contract or implementation | Source |
| --- | --- |
| Protocol specification | [Protocol](https://github.com/defenseunicorns/aster/blob/fe01993135f04236ca789bfdef2b953356b3c751/docs/protocol.md) and [CDDL](https://github.com/defenseunicorns/aster/blob/fe01993135f04236ca789bfdef2b953356b3c751/docs/wire.cddl) |
| Profile selection and compatibility | [Transfer profiles](https://github.com/defenseunicorns/aster/blob/fe01993135f04236ca789bfdef2b953356b3c751/crates/aster-core/src/transfer_profile.rs) |
| Profile 5 machine-readable layout | [Wire schema](https://github.com/defenseunicorns/aster/blob/fe01993135f04236ca789bfdef2b953356b3c751/conformance/profile5-wire-schema.json) |
| Encoder, decoder, and transcript behavior | [Stream transfer](https://github.com/defenseunicorns/aster/blob/fe01993135f04236ca789bfdef2b953356b3c751/crates/aster-node/src/stream_transfer.rs) |
| Native Blob records and runtime | [Blob stream](https://github.com/defenseunicorns/aster/blob/fe01993135f04236ca789bfdef2b953356b3c751/crates/aster-core/src/blob_stream.rs) and [runtime](https://github.com/defenseunicorns/aster/blob/fe01993135f04236ca789bfdef2b953356b3c751/crates/aster-node/src/runtime/blob_stream.rs) |
| Independent byte construction | [Python oracle](https://github.com/defenseunicorns/aster/blob/fe01993135f04236ca789bfdef2b953356b3c751/conformance/blob_stream_oracle.py) |
| Published examples | [Record vectors](https://github.com/defenseunicorns/aster/blob/fe01993135f04236ca789bfdef2b953356b3c751/conformance/vectors/profile5-stream-records-v1.tsv) and [transcript vectors](https://github.com/defenseunicorns/aster/blob/fe01993135f04236ca789bfdef2b953356b3c751/conformance/vectors/profile5-transcripts-v1.tsv) |

At this snapshot, semantic v9 selects Profile 5 BlobStreamV1; semantic v7/v8 retain Profile 4 BlobRangesStreamV1 compatibility. Profile 5 uses big-endian fields and magic `41534d01`. Its record assignments are OPEN `0xd6`, SOURCE `0xdd`, ACCEPT `0xd7`, DATA `0xd8`, CHECKPOINT `0xd9`, FINISH `0xda`, RESULT `0xdb`, and ACK `0xdc`. Numerical tag order does not define legal exchange order; inspect the schema's flow and the executable state transitions.

## Review a chosen protocol change

1. **Identify the contract.** Record the semantic version, transfer profile, affected record types, and compatible peers. Distinguish the semantic version from security-profile selection.
2. **Compare actual layouts.** Follow the specification and schema through encoding and decoding. Compare magic, tags, field order, integer widths, byte order, length prefixes, optional-field discriminants, and exact size calculations. A schema-only OPEN tag change must be recognized as a disagreement even if existing binary vectors still pass.
3. **Compare acceptance and state transitions.** Inspect malformed lengths, zero and boundary values, unknown or critical extensions, ordering, transfer/session binding, sequence checks, replay rejection, checkpoint rollback, and terminal handling. Confirm parser limits and resource limits remain compatible.
4. **Check negotiation and older peers.** Verify the selected version/profile and intentional failure or withholding behavior. A change to Profile 5 must not silently redefine the retained Profile 4 contract or introduce an unintended fallback.
5. **Use the independent examples.** Compare generated vectors and representative encoded bytes with the published schema. Run relevant product conformance and regression tests when useful. Passing vectors establish their covered cases; they do not prove that every schema field and prose statement agrees.
6. **Describe intentional changes together.** Record changes to protocol, schema, vectors, implementation, compatibility behavior, and affected evidence in the same review. Historical receipts keep their original version and source boundaries.

## Existing product checks

At the reference snapshot, `mise run protocol-version-contract` runs the independent Python oracle, a Rust test comparing transcript expectations with model and production states, and the retained seed-decoding test. Rust also tests Profile 5 records against the independent wire corpus. These exercise product bytes and protocol behavior and remain useful in the codebase.

An occasional schema review complements those checks. It does not require restoring the former checker or adding tests that freeze help text, source spelling, or documentation sentences. Follow the target checkout's contribution instructions for parser changes, including the applicable fuzz smoke command.

An agent can be asked:

> Use the Aster Wiki protocol schema alignment review guide at commit `<sha>` for `<version/profile/change>`. Read the applicable contribution instructions. Compare the published layout, encoder, decoder, limits, negotiation, and representative vectors. Report concrete byte or state disagreements and their compatibility effects. Do not change files unless separately requested.

Record the target commit, records and transitions examined, checks executed, disagreements, and the unreviewed boundary. This is a review result, not independent-implementation certification.

## Cleanup disposition

[PR #162](https://github.com/defenseunicorns/aster/pull/162) retires the combined source/documentation checker. The lasting value is the compatibility reasoning above. The [Wiki curation approach in #159](https://github.com/defenseunicorns/aster/issues/159) keeps that reasoning accessible without maintaining the former suite.
