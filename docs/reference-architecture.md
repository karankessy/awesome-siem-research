# Reference architecture

A stage-by-stage design. For each stage: the recommended construction, the credible alternative, the scalability bottleneck, the security weakness, and the open research question.

Back to the [paper index](../README.md).

```mermaid
flowchart LR
  S[Telemetry sources] --> C[Collectors and edge buffers]
  C --> V[Validation, parse and raw archive]
  V --> N[Canonical normalization]
  N --> E[Enrichment and entity resolution]
  E --> Q[Durable event stream]

  Q --> H[Hot search and detection index]
  Q --> D[Stateful detection and correlation]
  Q --> P[Provenance and entity graph]
  Q --> A[Cold immutable archive]

  H --> I[Investigation queries]
  D --> G[Alert grouping and risk scoring]
  P --> G
  G --> W[Case management and analyst workspace]
  I --> W
  W --> R[SOAR workflow and response]
  R --> F[Feedback: rule, model and data-quality improvement]
  F --> D
```

## 1. Telemetry sources

**Implementation choice:** collect endpoint, identity, cloud control-plane, SaaS audit, network, DNS, authentication, application, database, container, and Kubernetes telemetry with source-specific adapters.

**Scalability bottleneck:** bursty sources, API rate limits, disconnected endpoints, and unbounded cardinality from application logs.

**Security weakness:** attacker-controlled log content, disabled agents, time manipulation, collector credential theft, and source-side log deletion.

**Research priority:** quantify telemetry completeness. A detector cannot compensate for missing audit events.

## 2. Collection and edge buffering

**Recommended design:** local spool with size bounds, compression, authenticated transport, monotonic sequence/event identifiers, and explicit acknowledgements.

**Alternative:** agentless polling is easier operationally but has rate-limit, delay, and completeness problems. Network taps are independent of endpoints but lose host semantics and encrypted payload visibility.

**Recommended study:** [SECUREVENT: Hybrid AI/ML Security Monitoring for Distributed Event-Based Systems](https://www.alphaxiv.org/abs/2606.01741).

## 3. Parsing and normalization

**Recommended design:** versioned parsers plus a schema registry and an append-only raw archive. Parse failures should become first-class telemetry, not silently dropped data.

**Alternative:** schema-on-write improves standardized detection; schema-on-read preserves flexibility. Production systems commonly need both: normalize stable security primitives early, defer source-specific or experimental fields.

**Research priorities:** adversarial log parsing, schema drift, semantic identity mapping, and robust handling of partial/malformed events.

**Recommended study:** [System Log Parsing with Large Language Models: A Review](https://www.alphaxiv.org/abs/2504.04877), [Structuring Security: A Survey of Cybersecurity Ontologies, Semantic Log Processing, and LLMs Application](https://www.alphaxiv.org/abs/2510.16610), and [CSTS: A Canonical Security Telemetry Substrate for AI-Native Cyber Detection](https://www.alphaxiv.org/abs/2603.23459).

## 4. Enrichment and entity resolution

**Recommended design:** asynchronous enrichment with cache/TTL controls. Model every entity relationship as a time-scoped assertion with source and confidence.

**Scalability bottleneck:** high-cardinality joins and slow external intelligence lookups.

**Security weakness:** poisoned enrichment, false asset ownership, and overconfident entity merges.

## 5. Storage and search

**Recommended design:** hot indexed data for short-horizon response; warm columnar data for broad hunts; cold object storage for long retention; a graph-oriented representation for causal investigation.

**Alternative:** search-first architectures optimize rapid text/IP/hash lookup; warehouse-first architectures optimize large aggregations and cost. A mature SOC supports both paths.

**Open question:** how to preserve interactive cross-source investigations over years of data without retaining every derived index indefinitely.

## 6. Detection and correlation

**Recommended design:** run deterministic rules on streaming windows; use stateful correlation keyed by entities; materialize provenance/attack-path edges; apply ML chiefly to ranking and clustering until calibration is proven.

**Scalability bottleneck:** joins across long time windows and cross-host state. Correlation windows must be bounded or summarized, otherwise state grows with retention.

**Open question:** incident-level evaluation of correlation systems on realistic, noisy enterprise telemetry.

**Recommended study:** [Deep Learning-based Intrusion Detection Systems: A Survey](https://www.alphaxiv.org/abs/2504.07839), [RuleGenie: SIEM Detection Rule Set Optimization](https://www.alphaxiv.org/abs/2505.06701), and [AI-Driven Security Alert Screening and Alert Fatigue Mitigation in Security Operations Centers: A Survey](https://www.alphaxiv.org/abs/2605.08316).

## 7. Investigation and case management

**Recommended design:** make the case—not an alert—the analyst’s primary object. A case should contain timeline, entities, supporting/contradicting evidence, raw-event links, correlation explanation, actions, and disposition.

**Security weakness:** case artifacts and analyst notes are sensitive intelligence; audit access and preserve immutable action history.

**Open question:** interfaces that reduce analyst cognitive load without hiding uncertainty or creating automation bias.

## 8. SOAR and response

**Recommended design:** workflow orchestration with typed inputs, policy gates, approvals, idempotent actions, compensation steps, and post-action verification.

**Alternative:** fully automated response should be restricted to narrowly scoped, reversible, high-confidence actions. Human approval is appropriate for irreversible or high-blast-radius containment.

**Recommended study:** [AgentSOC: A Multi-Layer Agentic AI Framework for Security Operations Automation](https://www.alphaxiv.org/abs/2604.20134) and [LanG -- A Governance-Aware Agentic AI Platform for Unified Security Operations](https://www.alphaxiv.org/abs/2604.05440).
