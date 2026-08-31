# Reading path

An ordered sequence through the seed set. Read the surveys first, then trace their bibliographies to the older seminal work in each subfield. Read the newer architecture papers critically, as design proposals rather than established foundations.

Back to the [paper index](../README.md).

| Order | Paper | Why read it |
|---:|---|---|
| 1 | [AI-Driven Security Alert Screening and Alert Fatigue Mitigation in Security Operations Centers: A Survey](https://www.alphaxiv.org/abs/2605.08316) | Start with the operational bottleneck: filtering, prioritization, correlation, and alert fatigue. |
| 2 | [Deep Learning-based Intrusion Detection Systems: A Survey](https://www.alphaxiv.org/abs/2504.07839) | Map the detection-method landscape and its evaluation problems. |
| 3 | [System Log Parsing with Large Language Models: A Review](https://www.alphaxiv.org/abs/2504.04877) | Establish why log parsing and template/schema drift are core engineering problems. |
| 4 | [Structuring Security: A Survey of Cybersecurity Ontologies, Semantic Log Processing, and LLMs Application](https://www.alphaxiv.org/abs/2510.16610) | Study semantic normalization and interoperability. |
| 5 | [How Benchmarks and Evaluation Protocols Shape Conclusions in Provenance-Based Intrusion Detection](https://www.alphaxiv.org/abs/2608.01454) | Build an evaluation mindset before trusting graph/provenance results. |
| 6 | [On fair and realistic performance evaluations for graph-based lateral movement detectors](https://www.alphaxiv.org/abs/2607.29390) | Study graph-based attack detection under more realistic evaluation conditions. |
| 7 | [RuleGenie: SIEM Detection Rule Set Optimization](https://www.alphaxiv.org/abs/2505.06701) | Examine rule redundancy and alert-volume optimization. |
| 8 | [SECUREVENT: Hybrid AI/ML Security Monitoring for Distributed Event-Based Systems](https://www.alphaxiv.org/abs/2606.01741) | Connect distributed event systems to security monitoring pipelines. |
| 9 | [CSTS: A Canonical Security Telemetry Substrate for AI-Native Cyber Detection](https://www.alphaxiv.org/abs/2603.23459) | Examine a canonical-telemetry proposal and assess its schema assumptions. |
| 10 | [From Production SIEM to Reusable Cybersecurity Artifacts](https://www.alphaxiv.org/abs/2606.21389) | Focus on the production-data versus research-reproducibility gap. |
| 11 | [LLM4Log: A Systematic Review of Large Language Model-based Log Analysis](https://www.alphaxiv.org/abs/2604.16359) | Assess the current use of LLMs for log analysis, including safety implications. |
| 12 | [A Survey of Heterogeneous Graph Neural Networks for Cybersecurity Anomaly Detection](https://www.alphaxiv.org/abs/2510.26307) | Study graph-learning options for entity and behavior analytics. |
| 13 | [SynRAG: A Large Language Model Framework for Executable Query Generation in Heterogeneous SIEM System](https://www.alphaxiv.org/abs/2512.24571) | Use as a modern prompt for studying heterogeneous SOC query layers. |
| 14 | [Toward Autonomous SOC Operations: End-to-End LLM Framework for Threat Detection, Query Generation, and Resolution in Security Operations](https://www.alphaxiv.org/abs/2604.27321) | Evaluate what an end-to-end SOC automation proposal must prove. |
| 15 | [AgentSOC: A Multi-Layer Agentic AI Framework for Security Operations Automation](https://www.alphaxiv.org/abs/2604.20134) | Study agent decomposition, orchestration, and response boundaries. |
| 16 | [LanG -- A Governance-Aware Agentic AI Platform for Unified Security Operations](https://www.alphaxiv.org/abs/2604.05440) | Focus on policy, auditability, and governance in automated operations. |
| 17 | [A Survey on Agentic Security: Applications, Threats and Defenses](https://www.alphaxiv.org/abs/2510.06445) | Treat autonomous-SOC security as a first-class attack-surface problem. |
| 18 | [LLM-based event log analysis techniques: A survey](https://www.alphaxiv.org/abs/2502.00677) | Compare event-log-analysis approaches and the role of language models. |
| 19 | [Large Language Models for Security Operations Centers: A Comprehensive Survey](https://www.alphaxiv.org/abs/2509.10858) | Place current LLM SOC proposals in a broader operational context. |
| 20 | [Context-Aware Web Attack Detection in Open-Source SIEM Systems via MITRE ATT&CK-Enriched Behavioral Profiling](https://www.alphaxiv.org/abs/2605.13337) | Inspect a concrete SIEM-oriented behavioral-detection design. |
| 21 | [NLLog: Lightweight, Explainable SOC Anomaly Detection via Log-to-Language Rewriting](https://www.alphaxiv.org/abs/2606.04957) | Explore the explainability/representation trade-off in log anomaly detection. |

## Second pass

Two papers repay a re-read once the detection and correlation material is in place:

- [SECUREVENT: Hybrid AI/ML Security Monitoring for Distributed Event-Based Systems](https://www.alphaxiv.org/abs/2606.01741) — re-read for its distributed-system choices rather than its detection claims.
- [How Benchmarks and Evaluation Protocols Shape Conclusions in Provenance-Based Intrusion Detection](https://www.alphaxiv.org/abs/2608.01454) — re-read while designing an evaluation protocol of your own.

## Gaps in this seed set

The list above is recent work. Growing it into a 30–50 paper syllabus means adding the seminal systems papers in the foundation tracks it currently omits:

- distributed durable logs and stream processing
- large-scale search and inverted indexing
- columnar analytical storage
- approximate query processing
- complex event processing
- log template mining
- provenance capture
- attack graphs
- graph anomaly detection
- SOC analyst-workflow and human-factors studies

Those papers explain why the internal architecture of production SIEM stacks converges on collectors, queues, parsers, normalized schemas, indexes, storage tiers, correlation state, entity graphs, cases, and workflow engines, rather than on a single monolithic "SIEM database".
