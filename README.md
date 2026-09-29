# Awesome SIEM Research

A reading list and engineering map for the research literature behind SIEM and SOC systems: telemetry collection, log parsing and normalization, streaming, security data storage, detection engineering, correlation, alert reduction, provenance-based investigation, analyst workflow, response automation, and the security of the monitoring pipeline itself.

This list is for people who build or evaluate these systems. It is not a vendor comparison, and it does not rank products.

## Framing

A SIEM/SOC is two coupled distributed systems: a high-throughput, replayable telemetry data platform, and a low-latency decision-support platform for analysts. The hard problem is not collecting logs. It is preserving enough trustworthy context to make cross-source detection and investigation possible, while keeping ingest, storage, search, and analyst workload economically bounded.

The SIEM-specific literature is not self-sufficient. The foundations sit in streaming systems, storage engines, information retrieval, graph analytics, intrusion detection, digital forensics, and human-computer interaction. Current SIEM-specific work is most active in three areas: alert-fatigue reduction, log parsing and normalization, and provenance/graph-based investigation.

## Contents

- [Papers by topic](#papers-by-topic)
  - [Surveys and landscape](#surveys-and-landscape)
  - [Log parsing, normalization, and semantics](#log-parsing-normalization-and-semantics)
  - [Detection and intrusion detection](#detection-and-intrusion-detection)
  - [Correlation, alert screening, and alert fatigue](#correlation-alert-screening-and-alert-fatigue)
  - [Provenance, graphs, and attack reconstruction](#provenance-graphs-and-attack-reconstruction)
  - [Evaluation methodology and benchmarks](#evaluation-methodology-and-benchmarks)
  - [Platform, pipeline, and query architecture](#platform-pipeline-and-query-architecture)
  - [LLM and agentic SOC automation](#llm-and-agentic-soc-automation)
  - [Security of the monitoring pipeline](#security-of-the-monitoring-pipeline)
- [Longer notes](#longer-notes)
- [How to read a systems paper in this field](#how-to-read-a-systems-paper-in-this-field)
- [Contributing](#contributing)

## Papers by topic

Papers appear under every topic they materially cover, so a few are listed more than once. Links point to alphaXiv; verify the primary venue and version before citing.

### Surveys and landscape

Read these first, then mine their bibliographies for the older seminal work each subfield rests on.

- [AI-Driven Security Alert Screening and Alert Fatigue Mitigation in Security Operations Centers: A Survey](https://www.alphaxiv.org/abs/2605.08316) — the operational bottleneck: filtering, prioritization, correlation, and alert fatigue.
- [Deep Learning-based Intrusion Detection Systems: A Survey](https://www.alphaxiv.org/abs/2504.07839) — the detection-method landscape and its recurring evaluation problems.
- [Large Language Models for Security Operations Centers: A Comprehensive Survey](https://www.alphaxiv.org/abs/2509.10858) — places current LLM SOC proposals in operational context.
- [A Survey of Heterogeneous Graph Neural Networks for Cybersecurity Anomaly Detection](https://www.alphaxiv.org/abs/2510.26307) — graph-learning options for entity and behavior analytics.
- [A Survey on Agentic Security: Applications, Threats and Defenses](https://www.alphaxiv.org/abs/2510.06445) — autonomous-SOC security treated as an attack-surface problem.

### Log parsing, normalization, and semantics

- [System Log Parsing with Large Language Models: A Review](https://www.alphaxiv.org/abs/2504.04877) — why parsing and template/schema drift are core engineering problems, not preprocessing.
- [Structuring Security: A Survey of Cybersecurity Ontologies, Semantic Log Processing, and LLMs Application](https://www.alphaxiv.org/abs/2510.16610) — semantic normalization and interoperability across sources.
- [CSTS: A Canonical Security Telemetry Substrate for AI-Native Cyber Detection](https://www.alphaxiv.org/abs/2603.23459) — a canonical-telemetry proposal; read it as a set of schema assumptions to test.
- [LLM4Log: A Systematic Review of Large Language Model-based Log Analysis](https://www.alphaxiv.org/abs/2604.16359) — LLM-based log analysis, including safety implications.
- [LLM-based event log analysis techniques: A survey](https://www.alphaxiv.org/abs/2502.00677) — comparison of event-log-analysis approaches.

### Detection and intrusion detection

- [Deep Learning-based Intrusion Detection Systems: A Survey](https://www.alphaxiv.org/abs/2504.07839)
- [RuleGenie: SIEM Detection Rule Set Optimization](https://www.alphaxiv.org/abs/2505.06701) — rule redundancy and alert-volume optimization.
- [Context-Aware Web Attack Detection in Open-Source SIEM Systems via MITRE ATT&CK-Enriched Behavioral Profiling](https://www.alphaxiv.org/abs/2605.13337) — a concrete SIEM-oriented behavioral-detection design.
- [NLLog: Lightweight, Explainable SOC Anomaly Detection via Log-to-Language Rewriting](https://www.alphaxiv.org/abs/2606.04957) — explainability versus representation trade-off in log anomaly detection.

### Correlation, alert screening, and alert fatigue

- [AI-Driven Security Alert Screening and Alert Fatigue Mitigation in Security Operations Centers: A Survey](https://www.alphaxiv.org/abs/2605.08316)
- [RuleGenie: SIEM Detection Rule Set Optimization](https://www.alphaxiv.org/abs/2505.06701)

### Provenance, graphs, and attack reconstruction

- [How Benchmarks and Evaluation Protocols Shape Conclusions in Provenance-Based Intrusion Detection](https://www.alphaxiv.org/abs/2608.01454) — how much of reported provenance-IDS performance is an artifact of benchmark design.
- [On fair and realistic performance evaluations for graph-based lateral movement detectors](https://www.alphaxiv.org/abs/2607.29390) — graph-based attack detection under more realistic evaluation conditions.
- [A Survey of Heterogeneous Graph Neural Networks for Cybersecurity Anomaly Detection](https://www.alphaxiv.org/abs/2510.26307)

### Evaluation methodology and benchmarks

Read this group before trusting any reported detection number, including your own.

- [How Benchmarks and Evaluation Protocols Shape Conclusions in Provenance-Based Intrusion Detection](https://www.alphaxiv.org/abs/2608.01454)
- [On fair and realistic performance evaluations for graph-based lateral movement detectors](https://www.alphaxiv.org/abs/2607.29390)
- [From Production SIEM to Reusable Cybersecurity Artifacts](https://www.alphaxiv.org/abs/2606.21389) — the gap between production data and research reproducibility.

### Platform, pipeline, and query architecture

- [SECUREVENT: Hybrid AI/ML Security Monitoring for Distributed Event-Based Systems](https://www.alphaxiv.org/abs/2606.01741) — connects distributed event systems to security monitoring pipelines.
- [SynRAG: A Large Language Model Framework for Executable Query Generation in Heterogeneous SIEM System](https://www.alphaxiv.org/abs/2512.24571) — heterogeneous SOC query layers and query translation.
- [From Production SIEM to Reusable Cybersecurity Artifacts](https://www.alphaxiv.org/abs/2606.21389)

### LLM and agentic SOC automation

- [Toward Autonomous SOC Operations: End-to-End LLM Framework for Threat Detection, Query Generation, and Resolution in Security Operations](https://www.alphaxiv.org/abs/2604.27321) — what an end-to-end SOC automation proposal has to prove.
- [AgentSOC: A Multi-Layer Agentic AI Framework for Security Operations Automation](https://www.alphaxiv.org/abs/2604.20134) — agent decomposition, orchestration, and response boundaries.
- [LanG — A Governance-Aware Agentic AI Platform for Unified Security Operations](https://www.alphaxiv.org/abs/2604.05440) — policy, auditability, and governance in automated operations.
- [Large Language Models for Security Operations Centers: A Comprehensive Survey](https://www.alphaxiv.org/abs/2509.10858)

### Security of the monitoring pipeline

- [A Survey on Agentic Security: Applications, Threats and Defenses](https://www.alphaxiv.org/abs/2510.06445)
- [LLM4Log: A Systematic Review of Large Language Model-based Log Analysis](https://www.alphaxiv.org/abs/2604.16359) — relevant here because logged content is attacker-controlled input to any model that reads it.

## Longer notes

- [Architecture map (layers A–Q)](docs/architecture-map.md) — for each layer of a SIEM: the research problem, starting papers, core algorithms, what evaluation to demand, trade-offs, and how it maps to production components.
- [Reference architecture](docs/reference-architecture.md) — a stage-by-stage design with the bottleneck, weakness, and open question at each stage.
- [Design conclusions](docs/design-conclusions.md) — five positions the literature supports: normalization as evidence preservation, the stream as system of record, polyglot storage, detection as evidence fusion, reversible alert reduction.
- [Datasets and evaluation](docs/datasets-and-evaluation.md) — dataset categories classified by telemetry fidelity, what each is missing, and what a credible evaluation must add.
- [Reading path](docs/reading-path.md) — an ordered sequence through the papers above, with what each one is for.
- [Student projects guide](docs/student-projects-guide.md) — the must-do bare-minimum SOC lab, advanced project ideas, Jev-based project ideas, lab resource requirements, and how to use free cloud credits.

## How to read a systems paper in this field

A screening rubric. If a paper cannot answer these, it is a design proposal, not evidence.

1. **What telemetry is assumed?** Missing audit events cannot be recovered by a better detector. Check whether the instrumentation is realistic for the environments the claims target.
2. **What is the unit of evaluation?** Event-level scores on imbalanced telemetry are close to uninformative. Ask for incident-level precision/recall, false positives per analyst-day, and detection latency by attack stage.
3. **How was the split made?** Random splits over time-ordered security data leak future structure. Temporal splits and realistic base rates are the minimum.
4. **What is the operating point?** A single F1 hides the curve. At analyst capacity *k*, what is precision?
5. **What does it cost?** Compute per event, state size, storage growth, and index rebuild time decide whether the method survives contact with retention requirements.
6. **What happens under failure and adversarial pressure?** Late events, dropped logs, forged timestamps, log injection, drift, poisoning.

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md). Short version: papers only, one line on why it is worth reading, no vendor material, and place it under the topic that matches its contribution rather than its keywords.

## Scope and status

The current list is a seed set focused on recent work. It is deliberately incomplete in two directions that are being filled in: the pre-2020 foundations (streaming systems, storage engines, IR, classical IDS and correlation), and non-English-venue work. Corrections to link targets, versions, and categorizations are welcome.

## License

[CC0 1.0](LICENSE) — the list itself is public domain. The linked papers remain under their own licenses.
