One Aster node may communicate with several peers at once. Those connections must agree about stored messages, permissions, and available space.

The retired host code put one owner in charge of that shared state. Connections worked through it instead of each opening an independent copy.

It also checked permission and available resources before allowing a connection to proceed. If setup failed halfway through, the code released anything already reserved.

The lasting lesson is simple: opening more connections must not multiply the node’s storage allowance, bypass its limits, or leave different connections following different permissions.

These ideas are worth retaining even though PR #153 removes that particular implementation.

[Historical shared-node implementation and tests](https://github.com/defenseunicorns/aster/blob/50ae4ad1dcbacd7a73ebca3e074c4350f2ad8a4b/crates/aster-host/src/shared_node.rs)