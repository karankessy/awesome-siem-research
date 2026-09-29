# SOC Student Projects Guide

Back to the [paper index](../README.md).

Which projects to build, what hardware or cloud you need, and how to get cloud credits without paying.
Derived from the SOC Engineering Resource Map (project roadmap, lab build spec) and the Nepal entry-level SOC job research.

Ethics: only test systems you own or have written permission to test. Never put unauthorized testing on a CV.

---

## 1. Read this first: what is required vs. what is impactful

| Tier | What it is | Status |
|---|---|---|
| **Bare minimum** | One small, finished, documented SOC lab (Section 2) | **Everyone must do this** |
| **Advanced** | Detection-as-code, benchmarks, telemetry quality, research projects (Section 4) | Not required, but **far more impactful** |

The bare minimum gets you to the interview. The advanced projects are what make you stand out.
Most of the roadmap is advanced. That is intentional: few students build these, so each one is
real differentiation. Do the minimum first, then pick **one** advanced project and finish it properly.

> Three finished, well-documented projects beat ten half-built ones.
> Recruiters spend about 90 seconds on a GitHub. They look for written reasoning, not repo count.

---

## 2. MUST DO: bare-minimum project (easy, doable by everyone)

### Project: Mini SOC Lab, one brute-force incident, end to end

**Build**
- 1 Wazuh server (manager + indexer + dashboard, all-in-one)
- 1 Ubuntu agent (auth.log / auditd)
- Optional but recommended: 1 Windows 10/11 agent with Sysmon

**Checklist**
1. Install Wazuh all-in-one, confirm the dashboard loads.
2. Enrol the Ubuntu agent (and the Windows agent if you have one).
3. Generate a controlled SSH brute force against **your own** VM (e.g. `hydra` from a third VM or the host).
4. Watch the alert fire. Screenshot it.
5. Write **one custom rule** yourself (XML), with a threshold you can justify.
6. Investigate: timeline, source IP, targeted user, was there a successful login, verdict, recommended action.
7. Write a 1-2 page incident report in Markdown.
8. Write down **where your rule fails** (low-and-slow, password spraying, success with no prior failures).

**Deliverables (what goes on GitHub)**
- README with architecture diagram, setup steps, screenshots
- The custom rule file
- The incident report
- A "failure modes" section

**Architecture**

```text
Ubuntu agent (auth.log/auditd) ──┐
                                 ├─► Wazuh manager ─► Indexer ─► Dashboard ─► alert ─► your report
Windows agent (Sysmon) ──────────┘
        ▲
   attacker VM (hydra, your own lab only)
```

**CV line:** "Built a Wazuh SIEM lab with Linux and Windows agents; authored a custom detection rule for SSH brute force; documented the full alert-to-escalation investigation."

### Fallback if a student cannot run VMs
Do the **phishing investigation** instead: analyse 3 real phishing emails (headers, SPF/DKIM/DMARC,
defanged URLs, VirusTotal/AbuseIPDB free tiers) and write a triage report. No infrastructure needed.
A lab is still preferred.

### Easy list (pick after the mandatory one)
- Linux authentication dashboard or SSH brute-force detector script
- Sysmon process-tree explorer
- DNS or HTTP PCAP investigation with Zeek/Wireshark
- File-integrity monitoring lab
- IOC enrichment script
- Sigma rule collection with a small local test harness

Suggested time: 2 weeks for the mandatory project, then about 1 week per easy project.

---

## 3. Lab requirements

### 3.1 Bare-minimum lab (local VMs)

| Component | vCPU | RAM | Disk |
|---|---|---|---|
| Wazuh all-in-one (server) | 2 | 4 GB (8 GB is much smoother) | 50 GB |
| Ubuntu agent | 1 | 1-2 GB | 20 GB |
| Windows 10/11 agent (optional) | 2 | 4 GB | 50 GB |
| Attacker VM / host tools | 1 | 1-2 GB | 15 GB |

**Host for the full lab:** 4 physical cores, **16 GB RAM**, 120 GB free SSD, VirtualBox or VMware.
**Absolute floor** (Wazuh + one Ubuntu agent only): 8 GB RAM host, 2 VMs, about 70 GB disk. Tight but works.

Software (all free): VirtualBox/VMware, Ubuntu Server LTS ISO, Windows evaluation ISO, Wazuh, Sysmon with the SwiftOnSecurity or sysmon-modular config.
Network: host-only or internal network between VMs. Keep the lab off shared/public networks.

> Verify current Wazuh sizing on the official Wazuh quickstart page before building; requirements change by release.

### 3.2 Lab architecture by stage (from the resource map)

| Stage | Add | Extra RAM (approx.) |
|---|---|---|
| 1 | Linux VM + Wazuh | baseline above |
| 2 | Windows VM + Sysmon + Wazuh agent | +4 GB |
| 3 | Isolated Windows Server / AD, DNS, one more endpoint | +4-6 GB |
| 4 | Zeek + Suricata sensor, controlled traffic generator | +2-4 GB |
| 5 | MISP, Velociraptor, DFIR-IRIS | +8 GB |
| 6 | OpenSearch/Elastic comparison node, dataset replay | +8 GB |
| 7 | CI + detection-as-code repo | GitHub Actions (free) |

Stages 1-2 are the minimum. Stages 3-7 need roughly **32 GB RAM** locally, which is when cloud helps.
RAM figures are planning estimates, not vendor numbers.

### 3.3 No capable laptop: use a cloud VM
Run the Wazuh server in the cloud and keep agents small. Minimum: **2 vCPU, 4 GB RAM (8 GB preferred), 50 GB disk**, Ubuntu LTS.
Open only the ports you need, restrict them to your own IP, never expose the dashboard to the whole internet.

---

## 4. Advanced projects (more needful and more impactful)

These separate an L1 ticket-closer from a SOC engineer or detection engineer. They are harder, so they are optional, but each is strong CV and interview material. Pick **one**, finish it, write it up.

### 4.1 Intermediate (good next step)
1. Windows + Sysmon + Wazuh detection stack
2. Zeek + Suricata comparison pipeline
3. AD authentication investigation lab
4. Wazuh custom decoder + rule project
5. Sigma-to-native-query conversion pipeline
6. MISP-to-SIEM IOC enrichment
7. Velociraptor endpoint triage pack
8. PCAP → Zeek → SIEM ingestion pipeline
9. Incident case workflow with DFIR-IRIS
10. Detection coverage map against ATT&CK (Atomic Red Team)

### 4.2 Advanced (highest impact)
1. **Detection-as-code repository with CI testing** (best value: rules + fixtures + GitHub Actions)
2. Detection regression test framework
3. SIEM ingestion benchmark
4. Event normalization engine
5. Telemetry quality monitor
6. Detection latency measurement platform
7. False-positive analysis system
8. Threat-hunting notebook platform
9. Automated case-enrichment workflow
10. Cross-tool ATT&CK coverage analyzer

### 4.3 Research-oriented
1. IOC vs behaviour detections on changing infrastructure
2. Detection degradation when telemetry fields are removed
3. Detection robustness under benign command-line variation
4. Zeek vs Suricata metadata for selected attack classes
5. Wazuh vs OpenSearch rule semantics
6. Event ordering and correlation failures
7. How schema normalization changes detection portability
8. Detection dependency graph
9. Empirical false-positive taxonomy
10. Reproducible ATT&CK detection-validation benchmark

Advanced resource needs: **32 GB RAM**, 200+ GB SSD, 8+ vCPU locally, or a cloud VM around 4 vCPU / 16 GB for working sessions (shut it down when idle).

---

## 5. Project ideas using Jev

[Jev Studio](https://github.com/karankessy/jevStudioPublic) builds and runs **structured LLM evaluations**: boolean, multiple-choice and score questions over a state you pass in, returning structured answers with confidence. That maps directly onto SOC decision points.

| # | Idea | Difficulty | Jev questions (examples) |
|---|---|---|---|
| 1 | **Alert triage classifier** | Easy | `boolean`: true positive? `choice`: severity low/med/high/critical. `score`: confidence 0-10. Input: Wazuh alert JSON. |
| 2 | **Phishing email verdict** | Easy | `boolean`: credential-harvest link present? `choice`: benign / spam / phishing / BEC. Input: headers + body. |
| 3 | **Incident-report quality grader** | Easy | `score`: timeline complete, evidence cited, recommendation actionable. Grade your own report. |
| 4 | **Escalate-or-close helper** | Medium | `choice`: close / escalate L2 / contain now. Compare with your own decisions. |
| 5 | **Detection-rule reviewer** | Medium | `boolean`: does this rule miss obvious evasion? `score`: expected false-positive risk. |
| 6 | **ATT&CK technique tagger** | Medium | `choice`: technique ID for a log event. Measure accuracy against labelled Atomic Red Team runs. |
| 7 | **LLM triage benchmark** (advanced) | Hard | Run triage over a labelled alert set; report precision/recall, consistency across repeat runs, cost per alert. |
| 8 | **Prompt-injection-in-logs test** (advanced) | Hard | Put injected instructions in log fields or email bodies; measure whether the verdict flips. Ties to the "security of the monitoring pipeline" papers in this repo. |
| 9 | **Enrichment workflow** (advanced) | Hard | Wazuh alert → enrich (VirusTotal/AbuseIPDB/MISP) → Jev verdict → case in DFIR-IRIS. |
| 10 | **SOC templates contribution** | Medium | Add SOC starter templates (triage, phishing, severity) to Jev's `src/lib/templates.ts`. A real PR is real evidence. |

Rules for LLM-in-SOC projects: never send real customer or employer data to a model; use lab or public data.
Always compare against human-labelled ground truth, otherwise the project proves nothing. Report failures honestly.
Jev currently supports only Vercel AI Gateway as provider, so you need a gateway API key; check its pricing and free allowance first.
Related reading: the LLM and agentic SOC automation papers in the main README.

---

## 6. Cloud credits: build the lab at no charge

You can run bigger labs on free credits, but **most providers require a payment card at sign-up** to verify identity.
Students without a bank card need a **USD virtual/dollar card** (international online payments enabled, able to hold a small balance).

### 6.1 What you need
- A USD-capable card with international online payments enabled
- Load a small amount (about **$5-$10**) for verification holds; providers normally release them
- Some providers **reject prepaid or virtual cards** (Azure states a non-prepaid card is required). If one rejects your card, move to the next provider rather than retrying repeatedly
- Real name, working email, phone for SMS verification; one account per person

### 6.2 Free credit options (checked 2026-09-29; terms change, confirm on each provider's page)

| Provider | Offer | Card needed | Fit for SOC lab |
|---|---|---|---|
| **[AWS Free Plan](https://aws.amazon.com/about-aws/whats-new/2025/07/aws-free-tier-credits-month-free-plan/)** | $100 at sign-up + up to $100 more via 5 activities; up to 6 months or until credits run out (accounts created on/after 2025-07-15) | Yes | Wazuh on EC2 |
| **[Google Cloud](https://cloud.google.com/signup-faqs)** | $300 for 90 days; temporary authorization hold, no charge unless you upgrade | Yes | Biggest credit for a short window |
| **[Azure free account](https://learn.microsoft.com/en-us/azure/cost-management-billing/manage/avoid-charges-free-account)** | $200 for the first 30 days | Yes, non-prepaid card + phone | Short window; plan a focused month |
| **[Oracle Cloud Always Free](https://www.infoq.com/news/2026/07/oracle-cloud-free-tier-limits/)** | Ampere A1 allowance reported cut to 2 OCPU / 12 GB for free-tier accounts from 2026-06-15 | Yes (temporary hold) | Small permanent Wazuh server |
| **GitHub Student Developer Pack / Azure for Students** | Student credits and offers | Student verification | Best if eligible |

### 6.3 How to stay at $0

1. **Set a budget alert on day one** (AWS Budgets, GCP billing budget, Azure Cost Management) at $1-$5.
2. Use the **free plan / trial mode**, not pay-as-you-go, and do not upgrade when the trial ends.
3. **Stop or terminate VMs when not studying.** A lab VM left running is the most common surprise bill.
4. Delete unattached public IPs, snapshots and disks.
5. Use the smallest instance that runs Wazuh (2 vCPU / 4-8 GB). No GPUs, managed SIEM services or licensed marketplace images.
6. Restrict security groups to your own IP; a compromised VM can burn credits.
7. Before the trial ends, **export configs and reports to GitHub**, then delete resources.
8. Check the billing dashboard weekly.

> "No charge" holds only if you follow these steps. Credits expire, and exceeding the free allowance or upgrading is billed to your card.

### 6.4 Suggested credit plan
- Weeks 1-4: local VMs (free) for the mandatory project
- Weeks 5-8: one cloud account (GCP or AWS) for the advanced project that needs more RAM
- Keep Oracle Always Free or Azure for Students for a long-running small server if eligible

---

## 7. Suggested timeline

```text
Week 1-2   MUST DO   Mini SOC lab + brute-force incident report
Week 3     Easy      Pick one: phishing workflow, Sysmon explorer, PCAP investigation
Week 4-8   Advanced  Pick ONE: detection-as-code, ATT&CK coverage, Jev triage benchmark, ...
Week 9-10            Write-up, polish GitHub, CV, start applying
```

## 8. Portfolio checklist

- [ ] README states the goal, architecture diagram, and what you learned
- [ ] Screenshots and reproducible setup steps
- [ ] Your own rule/code, not copied configs
- [ ] A section on **how your detection fails**
- [ ] No secrets, keys, API tokens or real personal data committed
- [ ] Incident report as Markdown/PDF
