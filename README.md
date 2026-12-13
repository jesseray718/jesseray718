# Jesse Ray McMillen

<!-- OPENROOT-STATUS-2026-11-23 -->
## OpenRoot now: verified knowledge pods, correction-aware reuse in progress

The goal: turn local data into inspectable knowledge pods, retrieve evidence before generating, and preserve sealed answers for validated replay without another model request. This local intelligence serves the larger appropriate-technology commons described below.

As of November 23, 2026, the operator reports passing 249-cell and 18-cell pod runs and all six G22 retrieval-only assertions, including corrective facts in the model packet with zero model requests. A separate, earlier instrumented integration receipt records generation, exact zero-generation replay, and refusal after an operator block.

Next: one metered G22 answer-content test, verification of its new pathway/replay/block behavior, and AeroCement exhaustive-selection and quality acceptance on its own lane. These results do not yet establish production end-to-end integration, measured-energy success, or cross-device guarantees.

[Read the status and remaining build list](https://github.com/jesseray718/openroot/blob/main/docs/STATUS-2026-11-23.md) · [Questions to resolve through the system](https://github.com/jesseray718/openroot/blob/main/docs/SYSTEM-QUESTIONS-2026-11-23.md)

Evidence scope: the latest local results are operator-reported; publishing this profile does not independently rerun them or deploy local code. Payload never in Git; existing seals remain unchanged. Legacy `b3` means BLAKE2b-256, not BLAKE3.
<!-- /OPENROOT-STATUS-2026-11-23 -->

### Agape synergetic engineering · appropriate technology · a distributed commons

I am building OpenRoot: an open-source commons connecting practical technology, local computing, shared evidence, and contribution accounting. The ambition is a worldwide web of locally useful clusters: people building, measuring, repairing, and sharing systems that serve their communities.

[Explore OpenRoot](https://github.com/jesseray718/openroot) · [Project overview](https://jesseray718.github.io/openroot/) · [Verify a session chain](https://screenshot-to-scene-9489.lovable.app) · [Contribute](https://github.com/jesseray718/openroot/blob/main/CONTRIBUTING.md)

## One connected purpose

- Physical capability: AeroCement material research, solar-thermal absorbers, thermal-cascade systems, repairable hardware, and appropriate technology.
- Local intelligence: searchable knowledge, reusable workflows, and computing designed for ordinary phones and used computers.
- Distributed cooperation: mesh-connected nodes and local clusters that can exchange useful work without making continuous internet access a prerequisite for every task.
- Evidence and shared credit: telemetry, source-linked records, cryptographic contribution receipts, and correction histories.
- ACRE: a proposed contribution and exchange layer whose rules and backing must be explicit—not a substitute for measured outcomes.

Agape and permaculture guide the work: integrate compatible functions, accept feedback, reduce waste, preserve shared credit, and serve people with the fewest resources first.

## Preserve work so others need not repeat it

The zero-cost-recompute ambition is to avoid paying the full cost of rediscovery: preserve results with their inputs, dependencies, evidence, and applicability conditions; retrieve and verify before recomputing. This is not a claim of literally free energy, storage, or computation.

The intended loop is: local need → open design → build or computation → measurement → review → attributed reuse → correction.

## Physical systems and honest evidence

AeroCement is a material family, not one universal mix. The thermal research includes carbon-infused open-cell absorber concepts and a coupled hot/cold storage architecture. Material properties, airflow, energy balances, durability, and useful output require measurements for each configuration. Blackbody language describes an absorber design aim, not certified performance.

Cryptographic records can make attribution and recorded history inspectable. They do not establish that a sensor is accurate or a physical claim is true. Blockchain anchoring or shared settlement may support the network, but useful designs and evidence should remain accessible without buying a token.

## Start with an inspectable component

From an OpenRoot checkout containing the published example:

```bash
python3 examples/pathway-cache-behavior/demo.py
python3 examples/pathway-cache-behavior/demo.py --self-test
```

[Read the example and limitations](https://github.com/jesseray718/openroot/tree/main/examples/pathway-cache-behavior). It documents four cases and seven tests using disposable fixtures. It distinguishes ledger integrity from external evidence freshness; it does not demonstrate the complete distributed system.

## Current status and useful contributions

OpenRoot is an active experimental build. End-to-end correction-aware reuse, disconnected cross-device operation, physical-system performance, independent cluster adoption, and ACRE economics are not established by this profile.

Help reproduce a test, document a material specimen, calibrate a measurement, improve an instruction, trace attribution, or replicate a bounded experiment. The next proof should connect one useful result, its evidence, independent reuse, and a correction that reaches the next node.

[OpenRoot issues](https://github.com/jesseray718/openroot/issues) · [AeroCement](https://github.com/jesseray718/aerocement) · [Design-packet template](https://github.com/jesseray718/openroot-design-packet-template)

## Licensing and continuity

OpenRoot's documented model is GPL-3.0-only for software and CC BY-SA 4.0 for non-code material, subject to the actual repository licenses, file headers, and third-party terms. Preserve attribution. This profile changes no license.

Earlier profile text remains in Git history; historical claims are not promoted to current verified results.

*Engineering as an act of unconditional integration.*


---
## Currently building: OpenRoot — a verifiable-knowledge commons

An offline-first system where work is sealed into a blake2b-256 hash chain, verified across
two nodes (desktop + phone) by three independent implementations, with sealed knowledge
packets that let a phone answer questions with zero internet and zero AI cost.
Every claim is measured (energy in joules, retrieval scores, test vectors from the live chain)
and the whole methodology is public: intake protocol, verifiers, benchmark receipts, failures included.

"Hash match proves integrity, not correctness" — so nothing here asks you to trust it. Verify it.
- 2026-12-13: Offline users manual v1 + QR bootstrap v2 — chain head 195ab97ff74c7aaa, rows=45, verified by 3 independent implementations
