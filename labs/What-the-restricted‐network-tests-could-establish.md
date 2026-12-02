The lab placed two nodes behind simulated routers. It exercised a direct path and a separate case where direct traffic was blocked and an explicitly configured relay was available.

The checks required actual message delivery and a follow-up exchange showing nothing remained to transfer. Packet recordings and router counters helped verify which path carried the traffic.

These tests ran inside one computer. They could provide useful evidence about that controlled setup, but they could not establish behavior across real-world routers, mobile networks, or physical devices.

They also did not prove that Aster first tried a direct connection and then switched to a relay. Observing relay use and proving that sequence are different questions.

[Historical topology and acceptance checks](https://github.com/defenseunicorns/aster/blob/50ae4ad1dcbacd7a73ebca3e074c4350f2ad8a4b/lab/README.md#five-unit-nat-topology)