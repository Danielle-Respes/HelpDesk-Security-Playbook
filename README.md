<h1 align="center">Help Desk Security Playbook</h1>

<p align="center">
  <em>IT support, endpoint recovery and security investigations with the AI IT Intelligence Hub.</em>

</p>

<p align="center">
  <img src="https://img.shields.io/badge/Defender_XDR-0078D4?style=flat-square&logo=microsoft&logoColor=white" alt="Defender XDR" />
  <img src="https://img.shields.io/badge/Adlumin_SOAR%2FMDR-2B2B2B?style=flat-square" alt="Adlumin SOAR/MDR" />
  <img src="https://img.shields.io/badge/FortiGate-EE3124?style=flat-square" alt="FortiGate" />
  <img src="https://img.shields.io/badge/AI_IT_Intelligence_Hub-6741D9?style=flat-square" alt="AI IT Intelligence Hub" />
  <img src="https://img.shields.io/badge/SherpaDesk-146C94?style=flat-square" alt="SherpaDesk" />
  <img src="https://img.shields.io/badge/Microsoft_Intune-0078D4?style=flat-square&logo=microsoft&logoColor=white" alt="Microsoft Intune" />
  <img src="https://img.shields.io/badge/Snipe--IT-00A4EF?style=flat-square" alt="Snipe-IT" />
  <img src="https://img.shields.io/badge/KQL-5C2D91?style=flat-square" alt="KQL" />
</p>

**IT support since November 2022 · Updated December 28, 2026**

I apply what I learn in cyber range exercises to authorized investigations at work. This playbook documents how I check alerts against endpoint evidence, support recovery and share findings with IT leadership.

## Visual Workflow Overview

![Six-step support workflow from ticket triage through the AI IT Intelligence Hub, evidence review, escalation, recovery and sharing findings](assets/ai-it-intelligence-hub-workflow.svg)

<details>
<summary>Original endpoint discovery and recovery workflow</summary>

<p align="center">
    <img width="2688" height="1512" alt="Help desk security triage and endpoint recovery workflow" src="https://github.com/user-attachments/assets/6cc34eb0-d211-4ae1-84ea-6541982444d6" />
</p>

</details>

## AI IT Intelligence Hub

I use the Hub alongside **SherpaDesk** for ticket management and **Microsoft Intune** for endpoint management. The Hub uses AI to connect individual support requests with recurring issues across schools, past fixes and security activity.

| Hub feature | What it helps the IT team do |
| :--- | :--- |
| **Team Command Center** | Group related tickets, spot recurring problems and connect technicians working on similar cases. |
| **Instant Ticket Solver** | Suggest troubleshooting steps using past SherpaDesk cases and approved documentation. Technicians can check the sources before applying a fix. |
| **KnowledgeVault** | Find approved procedures and verified fixes that give the AI district-specific context. |
| **Security Intelligence** | Summarize alert patterns, connect security events with recovery work and flag questions that need more evidence. |

**My role** — I contribute findings from Microsoft Defender Advanced Hunting and review how the Hub uses them. Two contributions informed published internal reports. For example, the Hub treated browser sync activity as a lead and left the extension’s installation method open.

**Separate AI assistance with KQL** — I used AI to help develop and run KQL queries, interpret results and draw conclusions in the December investigations. My next goal is to explain my own interpretation of the evidence before asking AI to review it.

> **Privacy Note:** All workflows, examples, and KQL templates in this repository are sanitized for learning and portfolio sharing—no internal district data, hostnames, or user details are included.

---

## Professional progression

| Area | What I practice at work |
| :--- | :--- |
| Endpoint support | Recover Windows devices and verify that classroom software and peripherals work again. |
| Asset management | Reconcile physical labels and inventory records as part of an ongoing project covering 2,000+ devices. |
| Security triage | Review Adlumin and Microsoft Defender alerts and escalate findings to IT leadership. |
| Proactive threat hunting | Use Defender Advanced Hunting and KQL to check which devices share evidence of the same browser extension. |
| AI IT Intelligence Hub | Submit technical observations and corrections, then compare published summaries with the original evidence. |
| AI assurance practice | Compare AI-generated summaries with source evidence and flag differences that need follow-up. |

## Core Playbooks at a Glance

| Workflow | Trigger | Key Tools | Outcome |
| :--- | :--- | :--- | :--- |
| **AI IT Intelligence Hub contributions** | A finding or correction that could help other technicians | AI IT Intelligence Hub · Defender XDR · KQL | Shared observations and reviewed how the Hub used them in internal reports |
| **Alert & Phishing Triage** | Malware alert, phishing report, or spoofing | Defender XDR · Adlumin · Exchange Message Trace · VirusTotal | Documented KQL evidence, timeline, and escalation recommendation |
| **Identity & Lockout Review** | Impossible Travel or suspicious sign-in | Entra ID · Google Admin · MFA Status | Separate VPN/travel noise from unauthorized access; reset/lock recommendations |
| **Isolated Endpoint Discovery** | Isolated PC with missing/wrong physical label | Defender / Adlumin / Intune · FortiGate (read-only) · Snipe-IT | MAC/IP traced to physical room, recovered, renamed, and relabeled |
| **Proactive Asset Reconciliation** | Classroom-by-classroom student device audit | Snipe-IT · Google Admin · Physical Labels | Damaged devices return to the right student; faster alert attribution |

---

## Step-by-Step Details (Click to Expand)

<details>
<summary><strong>1. Incident Response Endpoint Discovery (34 Isolated, Mislabeled Desktops)</strong></summary>

Used when security alerts isolate endpoints in a building where physical labels and system records do not match:

| Step | Action | Tool |
| :---: | :--- | :--- |
| **1** | Pull the alert's **MAC address** and **IP address** | Defender / Adlumin / Intune |
| **2** | Cross-reference MAC/IP to narrow down the switch port, VLAN, or room | FortiGate (read-only lookup) |
| **3** | Physically locate the isolated machine and verify the current sticker and serial number | On-site Check |
| **4** | Rename the endpoint, update name/location records, and apply a new physical sticker | Microsoft Intune · Snipe-IT |

</details>

<details>
<summary><strong>2. Proactive Student Asset Reconciliation</strong></summary>

| Step | Action | Purpose |
| :---: | :--- | :--- |
| **1** | Verify each Chromebook or laptop matches **Snipe-IT** (asset #, serial #, student name) | Keeps inventory audit-ready |
| **2** | Apply clear, updated physical labels | Ensures damaged devices return to the right student |
| **3** | Sit down with students after isolations from **Impossible Travel** or unapproved game software containing malware | Connects technical security alerts to real-world user awareness |

</details>

<details>
<summary><strong>3. Escalation & Approval Boundaries</strong></summary>

* **IT Leadership / Supervisor Approval Required:** Disabling user accounts, initiating remote wipes/reimaging, or modifying tenant-wide policies.
* **Disabled Account Rule:** A disabled account remains locked until IT leadership or authorized staff formally reactivate it.
* **My Role:** Gather log evidence, document KQL queries and timelines, verify physical hardware, and hand off clean, actionable recommendations.

</details>

<details>
<summary><strong>4. Proactive Threat Hunting · December 2026</strong></summary>

**Question:** Did the devices in an MDR report all show evidence of the same browser extension?

I used Microsoft Defender Advanced Hunting to compare the extension ID with file paths and antivirus detections. Some devices matched a common JavaScript filename but had no matching extension-specific evidence in the period I reviewed. I kept those devices separate from the confirmed detections.

I also investigated browser notification scareware, reviewed digital signatures and checked network activity. I found no evidence linking those pop-ups to the extension alert.

**What I learned** — A filename alone can overstate the scope of an incident. A detection also leaves separate questions about execution, data collection and whether cleanup succeeded. I documented remediation exceptions for follow-up.

</details>

<details>
<summary><strong>5. AI IT Intelligence Hub · Reviewing AI-Generated Reports · December 2026</strong></summary>

I use **Security Intelligence → Contribute** in the AI IT Intelligence Hub to share findings from my workplace investigations. On December 18, 2026, I submitted two analyses covering browser scareware, asset identification and a browser extension alert. I reviewed the Hub’s follow-up notes to see which observations it used, which it could corroborate and which remained open questions.

| Observation | How the reports used it |
| :--- | :--- |
| Physical labels and management records disagreed. | A support ticket corroborated the discrepancy. The reports used it as recovery guidance. |
| Browser profile settings showed sync activity. | The reports treated sync as a lead. The available records did not establish how the extension arrived or whether it returned after recovery. |
| My Defender counts differed from the platform’s totals. | The reports kept the figures separate. My next step is to compare time windows, data sources and how each review counts devices. |

**What I learned** — Checking which claims a report supports, qualifies or leaves out helps me explain uncertainty to IT leadership.

</details>

<details>
<summary><strong>6. IT Asset Management and Lifecycle Analysis · In progress</strong></summary>

I’m standardizing labels and Snipe-IT records for a project covering **2,000+ devices**. I match serial numbers and asset tags, verify laptop assignments and track repeat repairs by device and assigned user.

During endpoint recovery, I found that physical labels and Intune names disagreed. I corrected device names, updated Snipe-IT records and relabeled the lab so technicians could match alerts to the right equipment.

**Next step** — Compare repair history with device age, cost and lease or purchase status to inform replacement planning.

</details>

## KQL investigation guide

| Question | Defender Advanced Hunting table |
| :--- | :--- |
| Which file paths contain the extension ID? | `DeviceFileEvents` |
| Which process contacted a reported domain? | `DeviceNetworkEvents` |
| Did a browser launch an unexpected script or shell? | `DeviceProcessEvents` |
| What signing information is available for a file hash? | `DeviceFileCertificateInfo` |
| Which antivirus detections and remediation outcomes were recorded? | `DeviceEvents` |

---

<p align="center">
  <a href="https://github.com/Danielle-Respes">← Back to Danielle Respes's Main GitHub Profile</a>
</p>
