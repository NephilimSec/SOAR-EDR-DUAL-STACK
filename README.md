# 🛡️ Dual-Stack SOAR EDR: Automated Threat Detection & Response
**The same attack. Two completely different stacks. One project that shows both.**

---

<div align="center">

[![Wazuh](https://img.shields.io/badge/Wazuh-005F73?style=flat&logo=wazuh&logoColor=white)](https://wazuh.com/)&nbsp;&nbsp;&nbsp;[![Sysmon](https://img.shields.io/badge/Sysmon-00A4EF?style=flat&logo=microsoft&logoColor=white)](https://learn.microsoft.com/en-us/sysinternals/downloads/sysmon)&nbsp;&nbsp;&nbsp;[![Shuffle](https://img.shields.io/badge/Shuffle_SOAR-FF6B35?style=flat&logoColor=white)](https://shuffler.io/)&nbsp;&nbsp;&nbsp;[![TheHive](https://img.shields.io/badge/TheHive-FFCA3A?style=flat&logoColor=black)](https://thehive-project.org/)&nbsp;&nbsp;&nbsp;[![LimaCharlie](https://img.shields.io/badge/LimaCharlie-6A0DAD?style=flat&logoColor=white)](https://limacharlie.io/)&nbsp;&nbsp;&nbsp;[![Tines](https://img.shields.io/badge/Tines-00B4D8?style=flat&logoColor=white)](https://tines.com/)&nbsp;&nbsp;&nbsp;[![Slack](https://img.shields.io/badge/Slack-4A154B?style=flat&logo=slack&logoColor=white)](https://slack.com/)&nbsp;&nbsp;&nbsp;[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

</div>

---

## Table of Contents

* [Project Overview](#project-overview)
* [Key Findings](#key-findings)
* [Lab Architecture](#lab-architecture)
* [Skills Demonstrated](#skills-demonstrated)
* [Tools & Technologies](#tools--technologies)
* [Stack Comparison](#stack-comparison)
* [Attack Scenario](#attack-scenario)
* [Stack 1 — Detection & Response](#stack-1--detection--response)
* [Stack 2 — Detection & Response](#stack-2--detection--response)
* [Results & Metrics](#results--metrics)
* [MITRE ATT&CK Mapping](#mitre-attck-mapping)
* [Lessons Learned](#lessons-learned)
* [Future Improvements](#future-improvements)
* [Let's Connect](#lets-connect)

---

## Project Overview

I built this lab to answer a question most cybersecurity portfolios avoid: **which SOAR/EDR stack is actually better — and for what?**

The same attack (Mimikatz credential dumping, MITRE T1003) was run against the same Windows 11 endpoint and detected by two completely different pipelines simultaneously — one fully self-hosted and open-source, one SaaS. The results were compared directly across detection speed, response capability, and operational overhead.

> Full setup documentation, configuration commands, detection rules, and workflow diagrams are in [SETUP.md](./SETUP.md).

---

## Key Findings

- Both stacks successfully detected Mimikatz execution — including renamed binaries via `originalFileName` matching
- Stack 2 (LimaCharlie) **automatically isolated the endpoint within ~5 seconds** of detection — no human intervention required
- Stack 1 (Wazuh + TheHive) **auto-created a structured incident case** with severity, MITRE tags, and full alert context pre-populated
- Detection latency: **~2–5 seconds** (Stack 2) vs **~10–15 seconds** (Stack 1) for the same execution event
- Running both stacks in parallel exposed a clear architectural gap: **Stack 1 has no automated containment, Stack 2 has no case management**
- End-to-end pipeline: **~10 seconds** (Stack 2: isolated + alerted) vs **~35 seconds** (Stack 1: case open + analyst emailed)

---

## Lab Architecture

### Stack 1 — Wazuh + Shuffle + TheHive

<img src="./docs/images/architecture-stack1.png">

### Stack 2 — LimaCharlie + Tines + Slack

<img src="./docs/images/architecture-stack2.png">

---

## Skills Demonstrated

- Custom SIEM Rule Engineering (Wazuh XML — rename-proof detection logic)
- Cloud EDR Detection & Response Rule Writing (LimaCharlie D&R YAML)
- SOAR Workflow Automation — Self-Hosted (Shuffle) and Cloud (Tines)
- Incident Case Management (TheHive)
- Automated Threat Containment (endpoint network isolation)
- Endpoint Telemetry Collection & Log Pipeline (Sysmon → Wazuh)
- Docker Containerization & Self-Hosted Infrastructure
- SaaS Security Tool Integration (LimaCharlie, Tines, Slack webhooks)
- Comparative Security Architecture Design
- MITRE ATT&CK Threat Mapping & Detection Coverage Analysis

---

## Tools & Technologies

### Stack 1 — Open-Source · Self-Hosted

| Tool | Role |
|---|---|
| [Wazuh](https://wazuh.com/) | SIEM / XDR — log ingestion, indexing, custom rule engine |
| [Sysmon](https://learn.microsoft.com/en-us/sysinternals/downloads/sysmon) | Windows endpoint telemetry (process, network, file events) |
| [Shuffle](https://shuffler.io/) | SOAR — visual webhook-triggered workflow automation |
| [TheHive](https://thehive-project.org/) | Incident response & case management |

### Stack 2 — SaaS · Cloud-Native

| Tool | Role |
|---|---|
| [LimaCharlie](https://limacharlie.io/) | Cloud EDR — kernel telemetry + inline D&R rule engine |
| [Tines](https://www.tines.com/) | No-code security automation |
| [Slack](https://slack.com/) | SOC notification channel |

---

## Stack Comparison

> This is the core of the project. Both stacks ran against the same attack. Here is what the comparison revealed.

| | Stack 1 — Wazuh + Shuffle + TheHive | Stack 2 — LimaCharlie + Tines + Slack |
|---|---|---|
| **Type** | Open-source · Self-hosted (Ubuntu + Docker) | SaaS · Cloud-native (accounts + browser) |
| **Detection Method** | Sysmon logs → Wazuh XML rule engine | Kernel-level EDR telemetry |
| **Detection Latency** | ~10–15 seconds | ~2–5 seconds |
| **Automated Response** | ❌ No containment | ✅ Network isolation in ~5 seconds |
| **Case Management** | ✅ TheHive case auto-created | ❌ Not built-in |
| **Analyst Alert** | Email via Shuffle | Slack via Tines |
| **Rule Format** | XML + `pcre2` regex | YAML with path operators |
| **Setup Time** | ~4–8 hours | ~1–2 hours |
| **Data Sovereignty** | ✅ All logs stay local | ⚠️ Data leaves your environment |
| **Best For** | Enterprise SOC, regulated industries | Lean team, speed-first, MSSPs |

---

## Attack Scenario

Mimikatz was executed on the Windows 11 endpoint to simulate OS credential dumping. The same command fired against both stacks simultaneously.

<img src="./docs/screenshots/mimikatz-execution.png">

> Both pipelines were live and monitoring the same endpoint. From this single execution, two completely different response chains fired independently.

---

## Stack 1 — Detection & Response

#### 1. Wazuh Alert — Custom Rule 100001 Firing

Custom rule matched Mimikatz via its `originalFileName` field — catching the binary regardless of what it was renamed to. Alert fired at severity level 15 with MITRE T1003 tags attached.

<img src="./docs/screenshots/wazuh-alert.png">

---

#### 2. Sysmon Logs in Wazuh Dashboard

Sysmon Event ID 1 (process creation) captured and indexed in full — including the process tree, `originalFileName`, command-line arguments, and SHA256 hash.

<img src="./docs/screenshots/wazuh-sysmon-logs.png">

---

#### 3. Shuffle Workflow — Alert Routed to Two Outputs

Wazuh POSTed the alert to a Shuffle webhook. The workflow parsed the JSON payload and branched simultaneously — email to the SOC analyst and case creation in TheHive.

<img src="./docs/screenshots/shuffle-workflow.png">

---

#### 4. TheHive Case — Auto-Created and Pre-Populated

Incident case created automatically by Shuffle with severity High, MITRE T1003 tags, and the full Wazuh alert JSON in the description — ready for analyst triage with no manual input.

<img src="./docs/screenshots/thehive-case.png">

---

## Stack 2 — Detection & Response

#### 1. LimaCharlie — D&R Rule Fires In-Memory

LimaCharlie's D&R rule evaluated the incoming `NEW_PROCESS` telemetry event and matched on file path and command-line arguments within ~3 seconds of Mimikatz execution.

<img src="./docs/screenshots/lc-detection.png">

---

#### 2. Endpoint Isolated — Automatically

Network isolation executed by LimaCharlie's response action in the same rule that fired the detection — no human required. Sensor tagged `COMPROMISED` and cut from the network.

<img src="./docs/screenshots/lc-isolation.png">

---

#### 3. Tines Story — Webhook Received, Slack Request Fired

LimaCharlie forwarded the detection event to a Tines webhook. The story extracted the relevant fields and fired an HTTP POST to the Slack incoming webhook.

<img src="./docs/screenshots/tines-story.png">

---

#### 4. Slack Alert in #soc-alerts

Formatted alert delivered to the SOC channel with endpoint name, detection name, process path, command line, timestamp, and isolation status — all populated from the live event.

<img src="./docs/screenshots/slack-alert.png">

---

## Results & Metrics

| Metric | Stack 1 — Wazuh | Stack 2 — LimaCharlie |
|---|---|---|
| Mean Time to Detect | 10–15 seconds | 2–5 seconds |
| Mean Time to Alert | 30 seconds | 10 seconds |
| Automated Containment | ❌ |  5 seconds |
| Case Auto-Created | TheHive | ❌ |
| Renamed Binary Caught |  `originalFileName` |  path + CLI match |
| End-to-End Pipeline | 35 seconds | 10 seconds |

> Neither stack alone is complete. Stack 1 provides depth — case management, log archiving, correlation. Stack 2 provides speed — faster detection, automatic containment. A production SOC benefits from both.

---

## MITRE ATT&CK Mapping

| Technique | ID |
|---|---|
| OS Credential Dumping | T1003 |
| LSASS Memory Credential Dumping | T1003.001 |
| Command and Scripting Interpreter | T1059 | 

---

## Lessons Learned

- **Rename-proofing is non-negotiable** — matching on `process.name` is trivially bypassed; `originalFileName` and CLI argument matching are required in both stacks
- **Speed and depth are different values, not competing ones** — Stack 2 isolated the endpoint before Stack 1 finished ingesting the log; Stack 1 produced a richer case trail. Production environments need both
- **Self-hosted SOAR has a hidden maintenance cost** — Shuffle is powerful, but debugging webhook failures and managing uptime is real work that Tines eliminates entirely; the complexity shifts from infrastructure to logic
- **Building in parallel exposes gaps that solo builds hide** — Stack 1's missing containment and Stack 2's missing case management are only obvious when both pipelines are live simultaneously against the same attack

---

## Future Improvements

- [ ] Bidirectional integration — Shuffle triggers LimaCharlie isolation, giving Stack 1 automated containment
- [ ] Unified detection dashboard — Grafana showing alerts from both stacks simultaneously
- [ ] MISP IoC enrichment — threat intel lookups before alerting in both pipelines
- [ ] Velociraptor forensic artefact collection triggered automatically on isolation
- [ ] Active Directory correlation — endpoint detections linked to AD authentication events

---

## Let's Connect!

* [![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=flat&logo=linkedin&logoColor=white)](https://linkedin.com/in/yourusername)
* [![X](https://img.shields.io/badge/X-000000?style=flat&logo=x&logoColor=white)](https://x.com/Gotham_Jokerr)
* [![Gmail](https://img.shields.io/badge/Gmail-EA4335?style=flat&logo=gmail&logoColor=white)](mailto:nephilimsec200@gmail.com)

**Last updated:** June 2026
**License:** [![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
