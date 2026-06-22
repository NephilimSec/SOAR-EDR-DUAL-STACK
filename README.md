# Dual-Stack SOAR EDR: Automated Threat Detection & Response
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
* [Stack 1: Detection & Response](#stack-1-detection--response)
* [Stack 2: Detection & Response](#stack-2-detection--response)
* [Results & Metrics](#results--metrics)
* [MITRE ATT&CK Mapping](#mitre-attck-mapping)
* [Lessons Learned](#lessons-learned)
* [Future Improvements](#future-improvements)
* [Let's Connect](#lets-connect)

---

## Project Overview

I built this lab to answer a question most cybersecurity portfolios avoid: **which SOAR/EDR stack is actually better and for what?**

The same attack (Mimikatz credential dumping, MITRE T1003) was run against the same Windows 11 endpoint and detected by two completely different pipelines simultaneously, one fully self-hosted and open-source, one SaaS. The results were compared directly across detection speed, response capability, and operational overhead.

> Full setup documentation, configuration commands, detection rules, and workflow diagrams are in [deployment-guide.md](./deployment-guide.md).

---

## Key Findings

- Both stacks successfully detected Mimikatz execution — including renamed binaries via `originalFileName` matching.

- Stack 2 delivered analyst-guided containment within 10 seconds through a human approval workflow in Tines.

- Stack 1 (Wazuh + TheHive) **auto-created a structured incident case** with severity, MITRE tags, and full alert context pre-populated.

- Detection latency: **2 – 5 seconds** (Stack 2) vs **10 – 15 seconds** (Stack 1) for the same execution event.

- Running both stacks in parallel exposed a clear architectural gap: **Stack 1 has no automated containment, Stack 2 has no case management.**

- End-to-end pipeline: **10 seconds** (Stack 2: isolated + alerted) vs **35 seconds** (Stack 1: case open + analyst emailed)

---

## Lab Architecture

### Stack 1 ( Wazuh + Shuffle + TheHive )

<img src="https://github.com/NephilimSec/DUAL-STACK-SOAR-EDR-HOME-LAB/blob/main/docs/diagrams/architecture_stack1.jpg">

### Stack 2 ( LimaCharlie + Tines + Slack )

<img src="https://github.com/NephilimSec/DUAL-STACK-SOAR-EDR-HOME-LAB/blob/main/docs/diagrams/architecture-stack2.jpg">

---

## Skills Demonstrated

- Custom SIEM Rule Engineering (Wazuh XML).

- Cloud EDR Detection Engineering (LimaCharlie D&R).

- SOAR Workflow Automation (Shuffle, Tines).

- Incident Response & Case Management (TheHive).

- Automated Threat Containment (endpoint network isolation).

- MITRE ATT&CK Threat Mapping & Detection Coverage Analysis.

---

## Tools & Technologies

### Stack 1 ( Open-Source / Self-Hosted )

| Tool | Role |
|---|---|
| [Wazuh](https://wazuh.com/) | SIEM / XDR for log ingestion, indexing, custom rule engine |
| [Sysmon](https://learn.microsoft.com/en-us/sysinternals/downloads/sysmon) | Windows endpoint telemetry (process, network, file events) |
| [Shuffle](https://shuffler.io/) | SOAR for visual webhook-triggered workflow automation |
| [TheHive](https://thehive-project.org/) | Incident response & case management |

### Stack 2 ( SaaS /  Cloud-Native )

| Tool | Role |
|---|---|
| [LimaCharlie](https://limacharlie.io/) | Cloud EDR — kernel telemetry + inline D&R rule engine |
| [Tines](https://www.tines.com/) | No-code security automation |
| [Slack](https://slack.com/) | SOC notification channel |

---

## Stack Comparison

> This is the core of the project. Both stacks ran against the same attack. Here is what the comparison revealed.

| | Stack 1 ( Wazuh + Shuffle + TheHive ) | Stack 2 ( LimaCharlie + Tines + Slack )|
|---|---|---|
| **Type** | Open-source · Self-hosted | SaaS · Cloud-native |
| **Detection Method** | Sysmon logs → Wazuh XML rule engine | Kernel-level EDR telemetry |
| **Detection Latency** | 10 – 15 seconds | 2 – 5 seconds |
| **Automated Response** |  No containment | Network isolation in 5 seconds |
| **Case Management** | TheHive case auto-created | Not built-in |
| **Analyst Alert** | Email via Shuffle | Slack via Tines |
| **Rule Format** | XML + `pcre2` regex | YAML with path operators |
| **Setup Time** | 4 – 8 hours | 1 – 2 hours |
| **Data Sovereignty** | All logs stay local | Data leaves your environment |
| **Best For** | Enterprise SOC, regulated industries | Lean team, speed-first, MSSPs |

---

## Attack Scenario

Mimikatz was executed on the Windows 11 endpoint to simulate OS credential dumping. The same command fired against both stacks simultaneously.

<img src="https://github.com/NephilimSec/DUAL-STACK-SOAR-EDR-HOME-LAB/blob/main/docs/screenshots/README_Screenshots/mimikatz_execution.png">

> Both pipelines were live and monitoring the same endpoint. From this single execution, two completely different response chains fired independently.

---

## Stack 1: Detection & Response 

#### 1. Wazuh Alert's Custom Rule 100001 Firing.

Custom rule matched Mimikatz via its `originalFileName` field — catching the binary regardless of what it was renamed to. Alert fired at severity level 15 with MITRE T1003 tags attached.

<img src="https://github.com/NephilimSec/DUAL-STACK-SOAR-EDR-HOME-LAB/blob/main/docs/screenshots/README_Screenshots/wazuh-alert.png">

---

#### 2. Sysmon Logs in Wazuh Dashboard.

Sysmon Event ID 1 (process creation) captured and indexed in full — including the process tree, `originalFileName`, command-line, and agent IP.

<img src="https://github.com/NephilimSec/DUAL-STACK-SOAR-EDR-HOME-LAB/blob/main/docs/screenshots/README_Screenshots/wazuh-sysmon-logs.png">

---

#### 3. SHA256 Extracted And Isolated from Alert Payload.

Wazuh POSTed the alert to a Shuffle webhook. The workflow parsed the JSON payload and extracted the SHA256 hash of the Mimikatz binary from the Sysmon process creation event fields using `Regex capture Field`.

<img src="https://github.com/NephilimSec/DUAL-STACK-SOAR-EDR-HOME-LAB/blob/main/docs/screenshots/README_Screenshots/shuffle-sha256-extraction.png">

---

#### 4. VirusTotal Enrichment And Hash Reputation Lookup.

The extracted SHA256 was submitted to VirusTotal via Shuffle's built-in VT app. The lookup returned the detection ratio and vendor verdicts, automatically enriching the alert before case creation.

<img src="https://github.com/NephilimSec/DUAL-STACK-SOAR-EDR-HOME-LAB/blob/main/docs/screenshots/README_Screenshots/shuffle-virustotal-enrichment.png">

---

#### 5. Shuffle Workflow Triggered and Apps Activated.

Wazuh POSTed the enriched alert to the Shuffle webhook. The workflow branched simultaneously, activating the email app and TheHive app as parallel output nodes.

<img src="https://github.com/NephilimSec/DUAL-STACK-SOAR-EDR-HOME-LAB/blob/main/docs/screenshots/README_Screenshots/shuffle-workflow_thehive.png">

<img src="https://github.com/NephilimSec/DUAL-STACK-SOAR-EDR-HOME-LAB/blob/main/docs/screenshots/README_Screenshots/shuffle-workflow_email.png">

---

#### 6. TheHive Case Auto-Created and Pre-Populated.

Incident case created automatically by Shuffle with severity and MITRE tags written, full alert context passed through.
in the description and ready for analyst triage with no manual input.

<img src="https://github.com/NephilimSec/DUAL-STACK-SOAR-EDR-HOME-LAB/blob/main/docs/screenshots/README_Screenshots/thehive-case_1.png">
<img src="https://github.com/NephilimSec/DUAL-STACK-SOAR-EDR-HOME-LAB/blob/main/docs/screenshots/README_Screenshots/thehive-case_2.png">

---

#### 7.Email Alert Delivered to SOC Analyst.

Email delivered to the analyst inbox populated with hostname, alert severity, MITRE tags, VirusTotal verdict, and full Mimikatz process details.

<img src="https://github.com/NephilimSec/DUAL-STACK-SOAR-EDR-HOME-LAB/blob/main/docs/screenshots/README_Screenshots/shuffle-email-app.png"> 

---

## Stack 2: Detection & Response 

#### 1. LimaCharlie's D&R Rule Fires In-Memory.

LimaCharlie's D&R rule evaluated the incoming `NEW_PROCESS` telemetry event and matched on file path and command-line arguments within 3 seconds of Mimikatz execution.

<img src="https://github.com/NephilimSec/DUAL-STACK-SOAR-EDR-HOME-LAB/blob/main/docs/screenshots/README_Screenshots/lc-detection_1.png">
<img src="https://github.com/NephilimSec/DUAL-STACK-SOAR-EDR-HOME-LAB/blob/main/docs/screenshots/README_Screenshots/lc-detection-2.png">
<img src="https://github.com/NephilimSec/DUAL-STACK-SOAR-EDR-HOME-LAB/blob/main/docs/screenshots/README_Screenshots/lc-detection-3.png">
<img src="https://github.com/NephilimSec/DUAL-STACK-SOAR-EDR-HOME-LAB/blob/main/docs/screenshots/README_Screenshots/lc-detection-4.png">
<img src="https://github.com/NephilimSec/DUAL-STACK-SOAR-EDR-HOME-LAB/blob/main/docs/screenshots/README_Screenshots/lc-detection-5.png">

---

#### 2. Tines Simultaneously Sends Slack Alert and Email.

Tines received the detection event via webhook and simultaneously posted to #soc-alerts and delivered an email, both containing the endpoint name, detection name, process path, command line, timestamp, and a direct link to the LimaCharlie detection.

<img src="https://github.com/NephilimSec/DUAL-STACK-SOAR-EDR-HOME-LAB/blob/main/docs/screenshots/README_Screenshots/tines-workflow_email.png">

---

#### 3. Slack Alert successfully delivered in #soc-alerts.

Formatted alert posted to the SOC channel with full detection details and a direct link to the LimaCharlie detection event for immediate analyst review.

<img src="https://github.com/NephilimSec/DUAL-STACK-SOAR-EDR-HOME-LAB/blob/main/docs/screenshots/README_Screenshots/slack-alert.png">

---

#### 4. Email Alert Also Successfully Delivered With Same Details.

Email delivered simultaneously with the Slack alert, containing the same enriched detection details for analyst awareness across both channels.

<img src="https://github.com/NephilimSec/DUAL-STACK-SOAR-EDR-HOME-LAB/blob/main/docs/screenshots/README_Screenshots/tines-email-alert.png">

---

#### 5. Tines User Prompt for Analyst Isolation Decision.

To prevent false positive containment, Tines generated a human-in-the-loop prompt sent to the SOC analyst — displaying the full detection details and asking whether to isolate the endpoint.

<img src="https://github.com/NephilimSec/DUAL-STACK-SOAR-EDR-HOME-LAB/blob/main/docs/screenshots/README_Screenshots/tines-user-prompt.png">

---

#### 6. Isolation Confirmed On User Prompt (Scenario 1).

On clicking Yes, LimaCharlie executed network isolation on the endpoint. Tines posted a confirmation to #soc-alerts notifying the team the machine was successfully isolated.

<img src="https://github.com/NephilimSec/DUAL-STACK-SOAR-EDR-HOME-LAB/blob/main/docs/screenshots/README_Screenshots/slack-isolated-confirmation.png">

---

#### 7. Isolation Declined On User Prompt (Scenario 2).

If No is clicked, no containment action is taken. Tines posted a flag to #soc-alerts notifying the team the machine was not isolated and requires manual investigation.

<img src="https://github.com/NephilimSec/DUAL-STACK-SOAR-EDR-HOME-LAB/blob/main/docs/screenshots/README_Screenshots/slack-not-isolated.png">

---

## Results & Metrics

| Metric | Stack 1 ( Wazuh )| Stack 2 ( LimaCharlie )|
|---|---|---|
| Mean Time to Detect | 0 – 15 seconds | 2 – 5 seconds |
| Mean Time to Alert | 30 seconds | 10 seconds |
| Automated Containment | ❌ | 5 seconds |
| Case Auto-Created | TheHive | ❌ |
| Renamed Binary Caught |  `originalFileName` | path + CLI match |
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

- **Rename-proofing is non-negotiable:** matching on `process.name` is trivially bypassed; `originalFileName` and CLI argument matching are required in both stacks.

- **Speed and depth are different values, not competing ones:** Stack 2 isolated the endpoint before Stack 1 finished ingesting the log; Stack 1 produced a richer case trail. Production environments need both.

- **Self-hosted SOAR has a hidden maintenance cost:** Shuffle is powerful, but debugging webhook failures and managing uptime is real work that Tines eliminates entirely; the complexity shifts from infrastructure to logic.

- **Building in parallel exposes gaps that solo builds hide:** Stack 1's missing containment and Stack 2's missing case management are only obvious when both pipelines are live simultaneously against the same attack.

---

## Future Improvements

- [ ] **Bidirectional integration:** Use Shuffle to trigger LimaCharlie isolation, giving Stack 1 a containment capability and closing its biggest gap.

- [ ] **Unified dashboard:** A Single pane of glass showing detections from both stacks simultaneously (Grafana or custom).

- [ ] **MISP threat intel enrichment:** Enrich both pipelines with IoC lookups before alerting.

- [ ] **Velociraptor integration:** Trigger forensic artefact collection automatically on isolation.

- [ ] **Active Directory correlation:** Correlate endpoint detections with AD authentication logs.

---

## Let's Connect!

* [![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=flat&logo=linkedin&logoColor=white)](https://linkedin.com/in/yourusername)
* [![X](https://img.shields.io/badge/X-000000?style=flat&logo=x&logoColor=white)](https://x.com/Gotham_Jokerr)
* [![Gmail](https://img.shields.io/badge/Gmail-EA4335?style=flat&logo=gmail&logoColor=white)](mailto:nephilimsec200@gmail.com)

**Last updated:** June 2026
**License:** [![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
