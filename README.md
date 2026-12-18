<h1 align="center">Help Desk Security Playbook</h1>

<p align="center">
  <em>Sanitized alert triage workflows, endpoint discovery steps, and escalation boundaries bridging IT support and SecOps.</em>

</p>

<p align="center">
  <img src="https://img.shields.io/badge/Defender_XDR-0078D4?style=flat-square&logo=microsoft&logoColor=white" alt="Defender XDR" />
  <img src="https://img.shields.io/badge/Adlumin_SOAR%2FMDR-2B2B2B?style=flat-square" alt="Adlumin SOAR/MDR" />
  <img src="https://img.shields.io/badge/FortiGate-EE3124?style=flat-square" alt="FortiGate" />
  <img src="https://img.shields.io/badge/Microsoft_Intune-0078D4?style=flat-square&logo=microsoft&logoColor=white" alt="Microsoft Intune" />
  <img src="https://img.shields.io/badge/Snipe--IT-00A4EF?style=flat-square" alt="Snipe-IT" />
  <img src="https://img.shields.io/badge/KQL-5C2D91?style=flat-square" alt="KQL" />
</p>

> **Privacy Note:** All workflows, examples, and KQL templates in this repository are sanitized for learning and portfolio sharing—no internal district data, hostnames, or user details are included.

---

## Visual Workflow Overview

<p align="center">
    <img width="2688" height="1512" alt="Gemini_Generated_Image_ldh9asldh9asldh9" src="https://github.com/user-attachments/assets/6cc34eb0-d211-4ae1-84ea-6541982444d6" />
</p>

---

## Core Playbooks at a Glance

| Workflow | Trigger | Key Tools | Outcome |
| :--- | :--- | :--- | :--- |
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

---

---

<p align="center">
  <a href="https://github.com/Danielle-Respes">← Back to Danielle Respes's Main GitHub Profile</a>
</p>
