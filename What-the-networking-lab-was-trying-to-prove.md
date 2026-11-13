Aster needs to move data even when the sender and receiver are never online together.

The lab’s central demonstration used three nodes: A gave a message to B, A stopped, and B later passed it to C. B restarted between those steps and carried the message without being able to read it. C acknowledged receipt, and later checks looked for unwanted repeat delivery.

This tested more than whether two computers could connect. It tested whether Aster could preserve a message through an interrupted journey.

The lab also explored different networking libraries. A successful local demonstration answered only part of the question: discovery, reconnecting, restricted networks, and resource use still needed separate evaluation.

[Historical lab overview](https://github.com/defenseunicorns/aster/blob/50ae4ad1dcbacd7a73ebca3e074c4350f2ad8a4b/lab/README.md)