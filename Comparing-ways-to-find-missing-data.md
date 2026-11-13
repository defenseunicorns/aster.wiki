Before exchanging messages, two nodes need to discover what each is missing.

The removed comparison tested Aster’s existing method against Negentropy, a library for comparing sets of identifiers. It varied both the amount of stored data and how much the two sides differed.

The test measured preparation time, comparison time, bytes exchanged, and the number of back-and-forth messages. It also checked that both sides found the correct missing identifiers.

The important distinction: finding missing identifiers does not deliver the data. Authentication, fetching, saving progress, and recovering after interruption remain separate responsibilities.

The comparison was a research tool. Its source alone does not establish a performance winner or readiness for hostile network traffic.

[Historical comparison harness](https://github.com/defenseunicorns/aster/blob/50ae4ad1dcbacd7a73ebca3e074c4350f2ad8a4b/crates/aster-lab/tests/reconciliation_bakeoff.rs)