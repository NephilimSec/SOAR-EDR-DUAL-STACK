# 🛡️ Dual-Stack SOAR + EDR: Automated Threat Detection & Response

<div align="center">

![Security](https://img.shields.io/badge/Focus-SOAR%20%2B%20EDR-red?style=for-the-badge&logo=shield&logoColor=white)
![Stack1](https://img.shields.io/badge/Stack%201-Wazuh%20%2B%20Shuffle%20%2B%20TheHive-blue?style=for-the-badge)
![Stack2](https://img.shields.io/badge/Stack%202-LimaCharlie%20%2B%20Tines%20%2B%20Slack-purple?style=for-the-badge)

[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg?style=flat-square)](https://opensource.org/licenses/MIT)
[![Platform](https://img.shields.io/badge/Endpoint-Windows%2011-0078D6?style=flat-square&logo=windows)](https://microsoft.com/windows/windows-11)
[![MITRE ATT&CK](https://img.shields.io/badge/MITRE-T1003%20Credential%20Dumping-red?style=flat-square)](https://attack.mitre.org/techniques/T1003/)
[![PRs Welcome](https://img.shields.io/badge/PRs-Welcome-brightgreen.svg?style=flat-square)](http://makeapullrequests.com)

### _The same attack. Two completely different stacks. One project that shows both._

</div>

---

## 📖 Table of Contents

- [Why Two Stacks?](#-why-two-stacks)
- [Stack Comparison — The Core of This Project](#-stack-comparison--the-core-of-this-project)
- [Architecture Side by Side](#-architecture-side-by-side)
- [Tech Stack](#-tech-stack)
- [Stack 1 — Wazuh + Shuffle + TheHive](#-stack-1--wazuh--shuffle--thehive)
  - [Prerequisites](#-prerequisites)
  - [How the Pipeline Works](#-how-the-pipeline-works)
  - [Configurations & Setup](#️-configurations--setup)
  - [Custom Detection Rules](#-custom-detection-rules)
  - [Workflow](#-workflow)
  - [Screenshots](#-screenshots)
  - [Demo Clips](#-demo-clips)
- [Stack 2 — LimaCharlie + Tines + Slack](#-stack-2--limacharlie--tines--slack)
  - [Prerequisites](#-prerequisites-1)
  - [How the Pipeline Works](#-how-the-pipeline-works-1)
  - [Configurations & Setup](#️-configurations--setup-1)
  - [Custom Detection & Response Rules](#-custom-detection--response-rules)
  - [Workflow](#-workflow-1)
  - [Screenshots](#-screenshots-1)
  - [Demo Clips](#-demo-clips-1)
- [Demonstration](#-demonstration)
- [Results & Metrics](#-results--metrics)
- [Which Stack Would I Choose — and When?](#-which-stack-would-i-choose--and-when)
- [Lessons Learned](#-lessons-learned)
- [Future Improvements](#-future-improvements)
- [Project Structure](#-project-structure)
- [Contributing](#-contributing)
- [License](#-license)

---

## Objective:

Most SOAR/EDR projects pick a tool and document it. This project deliberately does something different.

**I built the same detection and response pipeline twice — using two entirely different tool philosophies — and compared the results.**

The attack scenario is identical in both cases: Mimikatz is executed on a Windows 11 endpoint, simulating credential dumping (MITRE ATT&CK T1003). Both stacks must detect it, alert on it, and respond to it automatically, thus revealing where each approach genuinely excels or falls short.



---

## Stack Comparison.

> This section is front and centre intentionally. Everything else in this README is evidence that supports these conclusions.


| | Stack 1 | Stack 2 |
|---|---|---|
| **Philosophy** | Open-source, self-hosted, analyst-depth | SaaS-first, low-code, speed of deployment |
| **Detection** | Log-based (Sysmon → Wazuh rules) | Endpoint telemetry (LimaCharlie EDR) |
| **Orchestration** | Shuffle (visual, self-hosted) | Tines (no-code, cloud) |
| **Response** | Email + TheHive case creation | Slack alert + endpoint network isolation |
| **Deployment** | Complex (infrastructure ownership) | Simple (managed SaaS) |
| Rule language | XML with regex and field matchers | YAML D&R rules with event path operators |
| MITRE ATT&CK mapping | Built into rule definitions | Supported via detection metadata |
| Tuning flexibility | High — full rule engine access |High — composable operators |
| Detection latency | ~5–15 seconds (log pipeline) | ~2–5 seconds (in-memory telemetry) |
___

## 🏗️ Architecture 

### Stack 1:

```

```

### Stack 2:

```

```

---

## 🛠️ Tech Stack

### Stack 1 (Open Source)

| Tool | Role | Type |
|---|---|---|
| [Wazuh](https://wazuh.com/) | SIEM / XDR / Log Management | Self-hosted |
| [Sysmon](https://learn.microsoft.com/en-us/sysinternals/downloads/sysmon) | Windows endpoint telemetry | Agent |
| [Shuffle](https://shuffler.io/) | SOAR workflow automation | Self-hosted |
| [TheHive](https://thehive-project.org/) | Incident response & case management | Self-hosted |

### Stack 2 (SaaS / Cloud Native)

| Tool | Role | Type |
|---|---|---|
| [LimaCharlie](https://limacharlie.io/) | Cloud-native EDR + D&R engine | SaaS |
| [Tines](https://www.tines.com/) | No-code security automation | SaaS |
| [Slack](https://slack.com/) | SOC notification channel | SaaS |

---

## 🔵 Stack 1 — Wazuh + Shuffle + TheHive

Stack 1 is the **analyst's stack**. Every component is self-hosted, every log stays in your environment, and every alert arrives with full context — processed through Wazuh's rule engine, orchestrated by Shuffle, and landed in TheHive as a structured incident case ready for triage.

The trade-off is deliberate: this stack demands real infrastructure, real maintenance, and real configuration work. In exchange, you get depth — log archiving, correlation rules, case management, SLA tracking, and complete data sovereignty. This is the stack for teams who need to own their pipeline end to end and have the capacity to support it.

---

### 📋 Prerequisites

> **What you need before starting Stack 1:**
>
> | Requirement | Detail |
> |---|---|
> | **Ubuntu 22.04 LTS** | Min. 4 GB RAM · 2 vCPUs · 50 GB disk · Static IP recommended |
> | **Windows 11 VM** | Attack simulation endpoint — must be able to reach the Ubuntu server |
> | **Open ports** | `1514` (agent comms) · `9200` (Wazuh indexer) · `9000` (TheHive) · `3001` (Shuffle) |
> | **Internet access on the server** | Required during install to pull packages and Docker images |
> | **sudo rights** | On both the Ubuntu server and the Windows VM |

---

### 🔄 How the Pipeline Works

**1 → Log Collection**
Sysmon is deployed on Windows 11 with a curated config (SwiftOnSecurity baseline). The Wazuh agent forwards Sysmon's Windows Event Channel logs to the Wazuh Manager in real time.

**2 → Indexing**
Wazuh indexes all events into a dedicated archive index, enabling historical querying and correlation across time.

**3 → Attack**
Mimikatz is executed on the endpoint, triggering a process creation event captured by Sysmon (Event ID 1).

**4 → Detection**
A custom Wazuh XML rule matches on Mimikatz's original file name and command-line arguments. The rule is tagged with MITRE T1003 and fires at severity level 15.

**5 → Orchestration**
The alert POSTs to a Shuffle webhook. The workflow parses the JSON payload, extracts key fields, then branches into two parallel actions.

**6 → Output**
Simultaneously: an email is sent to the SOC analyst, and a pre-populated incident case is created in TheHive with severity, tags, and full alert context.

---

### ⚙️ Configurations & Setup

#### 1. Sysmon — Endpoint Telemetry

Deploy Sysmon on the Windows 11 endpoint with the SwiftOnSecurity config to capture process creation (Event ID 1), network connections, and file creation events.

```powershell
# Download the SwiftOnSecurity Sysmon config
Invoke-WebRequest `
  -Uri "https://raw.githubusercontent.com/SwiftOnSecurity/sysmon-config/master/sysmonconfig-export.xml" `
  -OutFile "sysmonconfig.xml"

# Deploy Sysmon with the config
.\Sysmon64.exe -accepteula -i sysmonconfig.xml
```

**Verification:**
```powershell
# Confirm the service is running
Get-Service -Name Sysmon64
# Expected: Status = Running

# Confirm events are being generated
Get-WinEvent -LogName "Microsoft-Windows-Sysmon/Operational" -MaxEvents 5 |
  Select-Object TimeCreated, Id, Message
# Expected: recent events including ID 1 (process creation)
```

---

#### 2. Wazuh Agent — Windows Endpoint

Install the Wazuh agent on Windows and point it at the Wazuh Manager. Then configure it to read the Sysmon event channel.

```powershell
# Download the Wazuh agent installer (replace 4.7.x with the current version)
Invoke-WebRequest `
  -Uri "https://packages.wazuh.com/4.x/windows/wazuh-agent-4.7.x-1.msi" `
  -OutFile "wazuh-agent.msi"

# Install and register the agent with the Manager
msiexec.exe /i wazuh-agent.msi /q `
  WAZUH_MANAGER="<MANAGER_IP>" `
  WAZUH_AGENT_NAME="windows11-lab"

# Start the agent service
NET START WazuhSvc
```

**Add Sysmon log channel** to `ossec.conf` (`C:\Program Files (x86)\ossec-agent\ossec.conf`):

```xml
<localfile>
  <location>Microsoft-Windows-Sysmon/Operational</location>
  <log_format>eventchannel</log_format>
</localfile>
```

**Verification:**
```powershell
# Check agent service status
sc query WazuhSvc
# Expected: STATE = 4  RUNNING

# Restart agent to apply the config change
Restart-Service -Name WazuhSvc
```

Then open the **Wazuh Dashboard → Agents → All agents** and confirm your Windows host shows as `Active`.

---

#### 3. Wazuh Manager — Ubuntu Server

Install Wazuh as a single-node stack (Manager + Indexer + Dashboard) on Ubuntu.

```bash
# Download and run the automated install script
curl -sO https://packages.wazuh.com/4.7/wazuh-install.sh
sudo bash wazuh-install.sh -a
```

**Enable full log archiving** — edit `/var/ossec/etc/ossec.conf`:

```xml
<global>
  <logall>yes</logall>
  <logall_json>yes</logall_json>
</global>
```

```bash
# Apply the change
sudo systemctl restart wazuh-manager
```

**Verification:**
```bash
# Confirm all three Wazuh services are running
sudo systemctl status wazuh-manager
sudo systemctl status wazuh-indexer
sudo systemctl status wazuh-dashboard

# List connected agents and confirm your Windows host is Active
sudo /var/ossec/bin/agent_control -l

# Tail the alert log to confirm events are flowing from the endpoint
sudo tail -f /var/ossec/logs/alerts/alerts.log
```

The Wazuh Dashboard is accessible at `https://<MANAGER_IP>:443`.

---

#### 4. Shuffle SOAR — Self-Hosted

Deploy Shuffle via Docker Compose on the Ubuntu server.

```bash
# Clone the Shuffle repository
git clone https://github.com/Shuffle/Shuffle.git
cd Shuffle

# Launch all Shuffle services
docker-compose up -d
```

**Verification:**
```bash
# Confirm all containers are running
docker ps | grep -E "shuffle|orborus"
# Expected: shuffle-backend, shuffle-frontend, shuffle-database, orborus — all Up

# Open the Shuffle UI in a browser
# http://<SHUFFLE_IP>:3001
# Create your admin account on first login
```

Once in the UI: **Workflows → New Workflow → Add Trigger → Webhook**. Copy the generated webhook URL — you will paste it into Wazuh's integration block in step 6.

---

#### 5. TheHive — Case Management

Deploy TheHive via Docker on the Ubuntu server.

```bash
docker run -d \
  --name thehive \
  -p 9000:9000 \
  strangebee/thehive:5.x
```

**Verification:**
```bash
# Confirm the container is running
docker ps | grep thehive
# Expected: thehive container — Up

# Open TheHive in a browser
# http://<THEHIVE_IP>:9000
# Default credentials: admin / secret — change these immediately on first login
```

**Generate an API key for Shuffle:**
1. Log in to TheHive
2. Navigate to **Profile (top-right) → API Key → Create**
3. Copy the key — you will paste it into the Shuffle TheHive app node when building the workflow

---

#### 6. Wazuh → Shuffle Integration

Configure Wazuh to forward any alert at severity level 5 or above to the Shuffle webhook as a JSON POST.

**Add to `/var/ossec/etc/ossec.conf`:**

```xml
<integration>
  <name>shuffle</name>
  <hook_url>http://<SHUFFLE_IP>:3001/api/v1/hooks/<WEBHOOK_ID></hook_url>
  <level>5</level>
  <alert_format>json</alert_format>
</integration>
```

```bash
# Restart the manager to activate the integration
sudo systemctl restart wazuh-manager
```

**Verification:**
```bash
# Watch the integration log for outbound POSTs to Shuffle
sudo tail -f /var/ossec/logs/integrations.log
# After an alert fires you should see confirmation lines for each successful POST

# To manually test rule logic against a sample log line:
sudo /var/ossec/bin/wazuh-logtest
```

---

### 🔎 Custom Detection Rules

Two rules cover Mimikatz comprehensively: one matches its **original file name** to catch renamed binaries, the other matches **known command-line arguments** to catch common invocation patterns.

**File location:** `/var/ossec/etc/rules/local_rules.xml`

```xml
<group name="sysmon,mimikatz,credential_dumping,">

  <!-- Rule 1: Match on original file name — catches renamed binaries -->
  <rule id="100001" level="15">
    <if_group>sysmon_event1</if_group>
    <field name="win.eventdata.originalFileName" type="pcre2">
      (?i)mimikatz\.exe
    </field>
    <description>
      Mimikatz execution detected — original filename match on: $(win.system.computer)
    </description>
    <mitre>
      <id>T1003</id>
      <id>T1003.001</id>
    </mitre>
    <group>attack,credential_access,high_severity,</group>
  </rule>

  <!-- Rule 2: Match on known Mimikatz command-line arguments -->
  <rule id="100002" level="15">
    <if_group>sysmon_event1</if_group>
    <field name="win.eventdata.commandLine" type="pcre2">
      (?i)(sekurlsa|lsadump|kerberos|privilege::debug)
    </field>
    <description>
      Mimikatz CLI arguments detected: $(win.eventdata.commandLine)
    </description>
    <mitre>
      <id>T1003</id>
      <id>T1558</id>
    </mitre>
    <group>attack,credential_access,high_severity,</group>
  </rule>

</group>
```

**Test and apply:**
```bash
# Test your rule logic interactively against a sample Sysmon log line
sudo /var/ossec/bin/wazuh-logtest

# Validate XML syntax before restarting (no output = clean)
sudo /var/ossec/bin/ossec-analysisd -t

# Restart the manager to load the new rules
sudo systemctl restart wazuh-manager
```

---

### Screenshots:

**Wazuh Alert Dashboard — Rule 100001 firing**
```
![Wazuh Alert](./docs/screenshots/wazuh-alert.png)
```

**Sysmon Logs in Wazuh — Event ID 1 process creation**
```
![Wazuh Sysmon Logs](./docs/screenshots/wazuh-sysmon-logs.png)
```

**Shuffle Workflow — node graph with execution log**
```
![Shuffle Workflow](./docs/screenshots/shuffle-workflow.png)
```

**TheHive Case — auto-created and pre-populated by Shuffle**
```
![TheHive Case](./docs/screenshots/thehive-case.png)
```

---

### Preview

<video src="stack1.mp4" controls width="100%"></video>




## 🟣 Stack 2 (LimaCharlie + Tines + Slack):

Stack 2 is the **operator's stack**. There are no servers to manage, no Docker containers to maintain, and no infra backups to think about. LimaCharlie's sensor streams kernel-level telemetry directly to its cloud engine, where a D&R rule evaluates it in-memory — and responds automatically, within the same rule, before a human has touched anything.

The trade-off is equally deliberate: data leaves your environment, you're dependent on vendor uptime, and case management is absent out of the box. In exchange, you get speed — faster detection, automatic endpoint containment, and a fully operational pipeline you can stand up in under two hours with nothing but accounts and a browser.

---

### Prerequisites:

> **What you need before starting Stack 2:**
>
> | Requirement | Detail |
> |---|---|
> | **LimaCharlie account** | Free tier available at [limacharlie.io](https://limacharlie.io) — create an Organisation on signup |
> | **Tines account** | Free tier available at [tines.com](https://tines.com) |
> | **Slack workspace** | Admin or app-install permissions required |
> | **Windows 11 VM** | Attack simulation endpoint |
> | **Browser** | Everything is SaaS |

---

### 🔄 How the Pipeline Works

**1 → Sensor Telemetry**
LimaCharlie's sensor streams kernel-level endpoint telemetry to the cloud — process creation, network connections, memory operations — continuously.

**2 → Attack**
Same Mimikatz execution on the same Windows 11 endpoint.

**3 → Detection**
A LimaCharlie D&R rule evaluates incoming telemetry in-memory. It matches on process file path and command-line arguments and fires within 2–5 seconds.

**4 → Automated Response**
Simultaneously with detection, LimaCharlie executes a response action: the endpoint's network access is cut off automatically, containing any lateral movement before a human reviews the alert.

**5 → Orchestration**
The detection event is forwarded to a Tines story via webhook. Tines extracts and formats the event fields.

**6 → Output**
A rich Slack message is posted to `#soc-alerts` with endpoint name, detection details, process path, command line, timestamp, and isolation confirmation.

---

### ⚙️ Configurations & Setup

#### 1. LimaCharlie Account & Organisation

```
1. Sign up at https://limacharlie.io
2. Create a new Organisation (e.g. "soc-homelab")
3. Navigate to: Fleet Management → Installation Keys → Add Key
4. Name the key (e.g. "windows11-lab") and copy the generated installation key
```

**Verification:**
```
In the LC console after setup:
✅ Organisation name visible in the top navigation
✅ Installation key listed under Fleet Management → Installation Keys
✅ Sensor count: 0 (increases after step 2)
```

---

#### 2. LimaCharlie Sensor — Endpoint Deployment

Download the sensor installer from the LC console and install it on the Windows 11 VM using your installation key.

```powershell
# Download installer via LC Console:
# Fleet Management → Sensors → Add Sensor → Windows → copy the download link

# Run the installer with your installation key
.\lc_sensor_windows_x64.exe -i <YOUR_INSTALLATION_KEY>
```

**Verification:**
```
LC Console → Fleet Management → Sensors
→ Your Windows 11 host should appear within ~30 seconds of install
→ Status: Online (green indicator)
→ Click the sensor → Timeline → confirm recent process creation events are streaming in
```

---

#### 3. Tines — Story & Webhook Setup

```
1. Sign up at https://tines.com
2. Create a new Story — name it "Mimikatz Detection → Slack"
3. Add action: Webhook → name it "Receive LC Detection"
4. Copy the generated webhook URL:
   https://<your-tenant>.tines.com/webhook/<story-id>/<token>
```

This is the URL that LimaCharlie will POST detection events to. You will reference it in the D&R rule in step 5.

**Verification:**
```bash
# Test that the webhook URL is live with a manual POST
curl -X POST https://<your-tenant>.tines.com/webhook/<story-id>/<token> \
  -H "Content-Type: application/json" \
  -d '{"test": "ping", "source": "manual-verification"}'

# Check Tines: Story → Activity log
# Expected: the incoming test event appears with the payload fields
```

---

#### 4. Slack — Incoming Webhook Setup

```
1. Go to https://api.slack.com/apps → Create New App → From scratch
2. App name: "SOC Alerts"  |  Workspace: your workspace
3. Navigate to: Features → Incoming Webhooks → toggle Activate Incoming Webhooks ON
4. Click "Add New Webhook to Workspace" → select channel: #soc-alerts
5. Copy the generated webhook URL:
   https://hooks.slack.com/services/T.../B.../...
```

Paste this URL into the Tines HTTP Request action when building the workflow.

**Verification:**
```bash
# Send a test message directly to the Slack webhook
curl -X POST https://hooks.slack.com/services/YOUR/WEBHOOK/URL \
  -H "Content-Type: application/json" \
  -d '{"text": "🔔 SOC alert channel test — webhook confirmed live."}'

```

---

#### 5. LimaCharlie → Tines Integration

The D&R rule's `report` response action POSTs the detection event directly to the Tines webhook URL. No additional middleware is needed. The complete D&R rule (with the Tines URL embedded in the report action) is defined in the next section.

**After adding the rule, verify end-to-end connectivity:**

```
LC Console → Detection & Response → Rules → [your rule] → Test

Paste this sample event payload:
{
  "routing": { "event_type": "NEW_PROCESS" },
  "event": {
    "FILE_PATH": "C:\\Users\\lab\\Desktop\\mimikatz.exe",
    "COMMAND_LINE": "mimikatz.exe privilege::debug sekurlsa::logonpasswords"
  }
}

```

---

### 🔎 Custom Detection & Response Rules

A single LimaCharlie D&R rule handles both detection and response. Detection and containment are one atomic operation — the endpoint is isolated in the same rule execution that fires the Tines alert.

**Created in: LC Console → Detection & Response → Add Rule**

```yaml

detect:
  op: and
  rules:
    - op: is
      event: NEW_PROCESS
    - op: or
      rules:
        - op: contains
          path: event/FILE_PATH
          value: mimikatz
        - op: contains
          path: event/COMMAND_LINE
          value: sekurlsa
        - op: contains
          path: event/COMMAND_LINE
          value: privilege::debug
        - op: contains
          path: event/COMMAND_LINE
          value: lsadump

respond:
  # Immediate network isolation — no human required
  - action: isolate network
    for: 3600

  # Forward detection event to Tines webhook
  - action: report
    name: mimikatz_detected

  # Tag the sensor for SOC visibility
  - action: tag
    tag: COMPROMISED
    ttl: 86400
```

> **Key architectural difference:** In Stack 2, detection and response are a single atomic unit — one rule triggers isolation, the Tines alert, and the sensor tag simultaneously. In Stack 1, they are fully decoupled — Wazuh detects, and a separate Shuffle workflow responds. Both patterns have real operational merits depending on the context.

---
### 📸 Screenshots


**LimaCharlie Detection Event — D&R rule fired**
```
![LC Detection](./docs/screenshots/lc-detection.png)
```

**LC Sensor Timeline — Mimikatz process creation visible**
```
![LC Sensor Timeline](./docs/screenshots/lc-sensor-timeline.png)
```

**Tines Story — webhook → format → Slack HTTP request**
```
![Tines Story](./docs/screenshots/tines-story.png)
```

**Slack Alert in #alerts with isolation status confirmed**
```
![Slack Alert](./docs/screenshots/slack-alert.png)
```

---

### 🎬 Demo Clips

<video src="stack2.mp4" controls width="100%"></video>

---

## Which Stack Would I Choose and When?

This is the most important question this project is designed to answer.

**Choose Stack 1 (Wazuh + Shuffle + TheHive) when:**
- Full data sovereignty is required — logs must not leave your environment
- The team is large enough to maintain self-hosted infrastructure
- Deep log correlation across multiple sources is needed
- Formal case management, SLA tracking, and audit trails are a compliance requirement
- Budget is constrained (open source, infra costs only)

**Choose Stack 2 (LimaCharlie + Tines + Slack) when:**
- Speed of deployment matters more than infrastructure ownership
- The team is lean and can't maintain servers
- Automated endpoint containment is a hard requirement
- You need rapid workflow iteration without writing integration code
- Multi-tenant or MSSP use cases are in scope

**The real answer for production:** Both. Use a SIEM/XDR layer for log depth and compliance, and an EDR layer for speed and automated response. The pipelines are complementary, not competing — which is exactly what this project demonstrates.

---

## Lessons Learned

**Detection must be rename proof:**
Matching on `process.name = mimikatz.exe` is trivially bypassed. Matching on `originalFileName` (Sysmon) or command-line arguments catches the renamed binary. Both stacks were tuned for this.

**Response speed vs. response depth is a real tradeoff.**
LimaCharlie isolated the endpoint before Wazuh finished ingesting the log, but Wazuh produced a richer, more contextual alert with a full case trail. Speed and depth pull in opposite directions, this project makes that concrete rather than theoretical.

**Self-hosted SOAR has a hidden cost.**
Shuffle is powerful, but maintaining uptime, configuring authentication, and debugging failed webhooks is real work that Tines simply doesn't require.

**No-code doesn't mean low-effort.**
Tines is faster to get running, but building robust stories with proper error handling and field extraction still requires careful design. The complexity shifts from infrastructure to logic.

**Parallel architecture reveals gaps.**
Running both stacks simultaneously made it obvious that Stack 1 has no automated containment and Stack 2 has no case management.

---

## Future Improvements

- [ ] **Bidirectional integration:** Use Shuffle to trigger LimaCharlie isolation, giving Stack 1 a containment capability and closing its biggest gap.
- [ ] **Unified dashboard:** Single pane of glass showing detections from both stacks simultaneously using Grafana or custom.
- [ ] **MISP threat intel enrichment:** Enrich both pipelines with IoC lookups before alerting
- [ ] **Velociraptor integration** — Trigger forensic artefact collection automatically on isolation
- [ ] **Active Directory correlation** — Correlate endpoint detections with AD authentication logs

---

## 📁 Project Structure

```
soar-edr-dual-stack/
├── 📂 docs/
│   ├── 📂 diagrams/
│   │   ├── architecture-stack1.png
│   │   └── architecture-stack2.png
│   ├── 📂 screenshots/
│   │   ├── wazuh-alert.png
│   │   ├── wazuh-sysmon-logs.png
│   │   ├── shuffle-workflow.png
│   │   ├── thehive-case.png
│   │   ├── lc-detection.png
│   │   ├── lc-sensor-timeline.png
│   │   ├── tines-story.png
│   │   └── slack-alert.png
│   └── 📂 videos/
│       ├── stack1.mp4
│       └── stack2.mp4
├── 📂 rules/
│   ├── stack1_wazuh_mimikatz_rules.xml
│   └── stack2_limacharlie_dr_rule.yaml
├── 📂 workflows/
│   ├── stack1_shuffle_mimikatz_workflow.json
│   └── stack2_tines_limacharlie_slack.json
├── 📂 configs/
│   ├── sysmon_config.xml
│   ├── ossec.conf
│   └── wazuh_shuffle_integration.conf
├── 📄 README.md
└── 📄 LICENSE
```

---

## License

MIT License — see [LICENSE](./LICENSE) for details.
Last updated: June 16 2026
