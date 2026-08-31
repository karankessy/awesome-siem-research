# Datasets and evaluation

Classify datasets by telemetry fidelity, not by whether they contain attacks.

Back to the [paper index](../README.md).

| Dataset category | Useful for | Usually missing | What a credible evaluation should add |
|---|---|---|---|
| Packet/flow intrusion datasets | Network IDS and flow anomaly detection | Endpoint causality, identity context, cloud control plane, realistic enterprise base rate | Temporal split, encrypted-traffic conditions, attacker adaptation |
| Host audit/provenance datasets | Process lineage, attack reconstruction, lateral movement | Broad SaaS/cloud context and normal organizational behavior | Multi-host attack paths, graph size, causal ground truth |
| Authentication/identity datasets | UEBA, credential abuse, impossible travel, brute force | Endpoint execution and data access context | Role/seasonality changes, delayed logs, identity aliases |
| Enterprise log datasets | Parsing, search, alert workload | Public ground truth and sensitive production details | Parser error rates, schema drift, analyst annotations |
| Synthetic attack ranges | Controlled repeatability | Real base rates, operational noise, incomplete instrumentation | Explicit telemetry coverage and injected failure/loss scenarios |
| Production telemetry | Operational realism | Public availability and complete labels | Privacy-preserving release methods and incident-level labels |

The most serious evaluation weakness is that many datasets make malicious and benign activity too separable, use random splits that leak temporal structure, or evaluate on individual events instead of whole incidents. [How Benchmarks and Evaluation Protocols Shape Conclusions in Provenance-Based Intrusion Detection](https://www.alphaxiv.org/abs/2608.01454) and [On fair and realistic performance evaluations for graph-based lateral movement detectors](https://www.alphaxiv.org/abs/2607.29390) are especially useful starting points for building a more defensible methodology.
