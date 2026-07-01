# ☁️ Hybrid-Cloud SOC Automation: Distributed SIEM-to-SOAR Incident Response Pipeline
The objective of this project was to design, deploy, and configure a distributed, multi-tier Security Operations Center (SOC) incident response pipeline. This project bridges a local endpoint testing sandbox with cloud-hosted security infrastructure to demonstrate how organizations can minimize alert fatigue and optimize their Mean Time to Respond (MTTR).<br />

By integrating an on-premises telemetry sensor with Wazuh (SIEM), Shuffle (SOAR SaaS), and TheHive 5 (Incident Management), the pipeline completely automates the threat triage lifecycle. The architecture captures endpoint exploits, ships telemetry across the public WAN to cloud-native virtual instances, parses and enriches Indicators of Compromise (IoCs) via threat intelligence APIs, and auto-generates structured incident response cases in under 10 seconds.<br />

## 🪛 Tools & Technologies
 - <code> Google Cloud Platform (GCP) </code>
 - <code> Oracle VirtualBox </code>
 - <code> Wazuh (SIEM) </code>
 - <code> Shuffle (SOAR) (SaaS) </code>
 - <code> TheHive 5 (IM) </code>
 - <code> Sysmon & Powershell </code>
 - <code> Mimikatz </code>
 - <code> VirusTotal v3 API </code> </br>
![The Workflow](</images/Flow.png>)
(Note: Windows 11 was used in this project.)

## 🏗️ Architecture and Workflow
It consists of two servers in the cloud - <b>wauzh-manager</b> and <b>the-hive</b> which are hosted in GCP in this project. The entire architecture resembles the image shown below:
![Architecture](</images/Architecture.png>)

## ⚙️ Initial Setup
1. Two Google Compute Engine (GCE) VM instances configured within the GCP account: <b>wazuh-manager</b> (hosting the central SIEM server) and <b>the-hive</b> (hosting TheHive 5, supported by active backend clusters of Elasticsearch and Apache Cassandra).<br />
Here's GREP command to quickly check all active services:
![All services running](</images/All running.png>)

Here's a first look at Wazuh-Manager dashboard after initial setup:
![First Look of Wazuh](</images/first_look_wazuh.png>)

Here's a first look at The-Hive dashboard after initial setup:
![First Look of The-Hive](</images/first_look_thehive.png>)

2. On the local host system (Windows 11 physical machine), ensure Oracle VirtualBox is running with a configured Windows 11 Guest OS sandbox containing Microsoft Sysmon deployed alongside an active Wazuh Agent pointed to the public IP address of the wazuh-manager GCP instance over WAN port 1514.<br />
3. Log into the Shuffle SaaS account (shuffler.io) and verify that the integration webhook URI is generated and ready to receive JSON payloads. <br />

## ℹ️ Description
Alert fatigue is one of the most critical challenges facing modern enterprise SOC teams. When high-severity security events trigger, security analysts traditionally spend valuable triage time extracting indicators, pivoting to open-source threat intelligence (OSINT) repositories for reputation checking, and manually documenting investigation details inside a separate case manager. This process increases Mean Time to Detect (MTTD) and limits response effectiveness.<br />

This implementation builds a structural SOAR Playbook Automation loop to handle the end-to-end telemetry lifecycle. When malicious behavior occurs on an asset, the telemetry data escapes the local VirtualBox network boundary via encrypted tunneling to the cloud SIEM. Wazuh parses the logs and passes a custom integration payload via webhooks to Shuffle SaaS. Shuffle compiles regular expressions to isolate high-fidelity file hashes, triggers a lookup to the VirusTotal v3 API, and maps the results directly into an authenticated REST API call targeting TheHive 5 to stand up an enriched security case for triage. <br />

## 👩🏼‍💻 Configuring the Automation Components
### Part 1: Configuring the Cloud SIEM Integration Hook
1. SSH into the wazuh-manager instance on GCP and open the global manager configuration file: <code> sudo nano /var/ossec/etc/ossec.conf </code>
2. Scroll to the bottom and add a dedicated "integration" block pointing to the Shuffle webhook URI, filtering specifically for high-fidelity endpoint detection rules.<br />
3. Restart the SIEM service to finalize the outbound hook: <code>sudo systemctl restart wazuh-manager</code> </br>

### Part 2: Mapping the SOAR Playbook Engine
1. Open the physical machine's browser and log into the Shuffle SaaS workflow designer. Drag a webhook node onto the canvas to capture raw JSON blocks sent by Wazuh.
2. Chain a text manipulation tool node using a customized Regular Expression(RegEx) group designed to strip out and isolate raw file metrics:
<code>[0-9a-fA-F]{64}</code> (Targeting the SHA-256 string index).
3. Authenticate the VirusTotal v3 API action block using the API key and map the output parameter of the Regex capture group directly into the Hash query variable field.
4. Drag TheHive application node onto the canvas and switch the configuration schema from simple layout to Advanced Mode to format the direct JSON POST API body.

### Part 3: Resolving Strict API and Data Formatting Constraints
During integration, cross-platform API calls to TheHive 5 may return <code>BadRequest / Invalid JSON formatting</code> exceptions. To bypass these constraints, look closely at the advanced data schemas inside Shuffle:
1. Dynamic Tag Appending: Fields like MITRE ATT&CK tags must be wrapped inside structured array brackets rather than text variables: <code> ["T1003"] </code>
2. Strict Parameter Casting: Passing dynamic evaluation strings like "$exec.severity" triggers a validation failure <code>(error.expected.jsnumber)</code>. </br>
Delete the string entirely and type a standalone bare integer: 3 (Assigning a hardcoded Medium Severity database rank).
3. Flag Ingestion: Explicitly pass boolean primitives without quotes: false (Ensuring compatibility with TheHive's alert model). </br>
The ticket dynamically inherits its Medium Severity (Rank 3) parameter, attaches the automated MITRE tag T1003, and displays full system log details alongside the computer hostname for immediate analyst response. </br>

(Note: The latest version of Elasticsearch has the security features enabled(set to true) by default found under the <code>xpack.security....</code> and prevents thehive from connecting with it as the web interface is unprotected HTTP. To solve this, edit the configuration file using <code>sudo nano /etc/elasticsearch/elasticsearch.yml</code> and set them to false for this project).

## 💻 Validating with Attack Simulation
1. Open the Windows 11 Guest OS machine inside VirtualBox, open PowerShell as an Administrator, and execute a Mimikatz binary to simulate a credential dumping attack (MITRE ATT&CK T1003). Note: Anti-virus protection must be turned off before this step.
2. The local Sysmon instance records the process execution anomaly, and the Wazuh Agent instantly streams the telemetry up to the cloud dashboard.
3. Switch to the physical host machine browser and check the Shuffle execution history window (Running Man icon). A live workflow run automatically cycles from gray to green, verifying that the webhook caught the packet, parsed the hash, and queried VirusTotal successfully.
![Shuffle Integrations](</images/Shuffle Workflow.png>)
4. Navigate to the cloud-hosted TheHive interface on port 9000. Under the active alert queue, an enriched ticket will pop up automatically.
![Mimikatz Alert](</images/Mimikatz Alert.png>)
5. The workflow has an email integration to send emails to the responsible SOC Analyst to keep the human-in-the-loop who will triage this further and document/report as required. </br>
![Testing Email Integration](</images/Email integration.png>)

## 🗒️ Final Notes
 - <b>Threat Vector:</b> MITRE ATT&CK T1003 (OS Credential Dumping via Mimikatz)
 - <b>Mechanism:</b> Local Sysmon collection -> Encrypted WAN transfer -> Cloud SIEM processing -> Webhook forwarding.
 - <b>Orchestration:</b> Regex file hash parsing, VirusTotal reputation checks, and strict integer/array data type validation.
 - <b>Result:</b> Manual case documentation eliminated; unverified endpoint logs are automatically enriched and converted into actionable alerts within 10 seconds.
 - <b>Future Strategy:</b> Transitioning modular nodes into custom Python scripts for advanced string masking and implementing Agentic SOC modules to auto-draft remediation playbooks.

<b>(NOTE: When not in use, stop the VM instances from running to avoid consumption of resources incurring to added costs. Any CSP like AWS, GCP, Azure, Vultr, DigitalOcean, etc. can be used for this purpose.)</b>
