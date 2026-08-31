# Design conclusions

Five positions the literature supports, stated as engineering commitments rather than observations.

Back to the [paper index](../README.md).

## 1. Normalization is an evidence-preservation problem, not a formatting task

A production pipeline should preserve four representations:

1. **Raw bytes / original event** for forensic integrity.
2. **Source-specific parsed record** for source fidelity.
3. **Canonical normalized record** for portable detection and search.
4. **Derived enrichment and model features** for analytics.

The recurring failure mode is overwriting ambiguity. For example, mapping a cloud identity, local account, and email address into one “user” field may make dashboards tidy while making later incident reconstruction wrong. Keep the source identifier, the mapping rule/version, confidence, and time validity.

## 2. The stream is the system of record for processing, not necessarily the final archive

A durable, replayable event stream makes parser changes, new detections, model retraining, and incident backfills possible. It also lets each downstream subsystem scale independently.

A practical semantic choice is:

- **At-least-once transport**
- **Idempotent consumers**
- **Stable event IDs**
- **Deduplication at materialization boundaries**
- **Watermarks and late-event policies for time-windowed correlation**

Trying to force universal exactly-once behavior usually creates disproportionate operational complexity, especially when external enrichment APIs and response actions are involved.

## 3. Storage must be polyglot

A single database engine is rarely optimal for all SOC tasks.

| Workload | Best-fit storage behavior |
|---|---|
| Raw forensic retention | Cheap immutable object storage, partitioned by tenant/source/date |
| Recent analyst hunt | Search index plus time-partitioned columns |
| High-rate aggregation | Columnar analytical store and preaggregated summaries |
| Exact IOC lookup | Key-value/indexed lookup service |
| Process/file/network causality | Graph or graph-shaped adjacency representation |
| Correlation state | Stream-processor state store with checkpointing |
| Cases and approvals | Transactional operational database |

The architectural cost is data duplication and synchronization. The benefit is avoiding a system that is simultaneously expensive to ingest into, slow to search, and too costly to retain.

## 4. Detection should be an evidence-fusion system

The strongest production design is not “rules versus ML.” It is a staged evidence model:

- deterministic high-confidence rules produce immediate alerts;
- statistical/behavioral models contribute calibrated risk;
- threat-intelligence matches add context;
- correlation gathers multi-event evidence;
- entity/provenance graphs establish scope and likely causality;
- aggregation produces an analyst-sized incident;
- the case interface exposes the evidence and uncertainty.

This approach makes it possible to use ML where it is useful—ranking, clustering, prioritization, representation learning—without making opaque classification the sole gatekeeper for detection.

## 5. Alert reduction must be reversible and evaluated at incident level

The central SOC optimization objective is closer to:

$$
\text{maximize incident coverage and time-to-detection improvement}
\quad \text{subject to analyst-capacity and false-suppression constraints.}
$$

A 99% alert reduction is a failure if it removed the only signal of a material attack. Every grouping, suppression, and score must be traceable to the underlying alerts and raw events.
