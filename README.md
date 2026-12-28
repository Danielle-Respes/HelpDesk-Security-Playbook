<h1 align="center">Help Desk Security Playbook</h1>

<p align="center"><strong>IT support since 2022 · CompTIA Security+ · Cybersecurity student</strong></p>

<p align="center">
  <a href="#wi-fi-troubleshooting">FortiGate &amp; Wi-Fi</a> ·
  <a href="#ai-it-intelligence-hub">AI IT Intelligence Hub</a> ·
  <a href="#security-and-recovery">Security &amp; recovery</a> ·
  <a href="#kql-field-notes">KQL field notes</a>
</p>

My favorite part of help desk work is figuring out what happened **before I got there**. I’m learning to connect what people tell me with what I can see in device records, network events and security alerts.

These are skills I use at work. The diagrams and examples are general illustrations. I’ve left out internal procedures, live records and identifying details.

## Wi-Fi troubleshooting

**“It keeps disconnecting.”** By the time I get there, the laptop is online again. So my first question is usually, *“About what time did it drop?”*

![Illustrative FortiGate workflow. Match the device by MAC and IP, review Wi-Fi events and follow up with the user.](assets/fortigate-wifi-case.svg)

I’ve used **FortiGate** in a read-only role to match devices by MAC and IP address, follow their wireless connections over time and compare reconnect attempts with user reports. I shared the timing and observations with the network team, then checked back with users during normal activity.

**What clicked for me** — A signal reading tells me how the connection looks right now. A timeline helps me show what someone experienced earlier. I can document a connection problem even when the cause is still open.

<details>
<summary><strong>How I’d explain a Wi-Fi finding to a teammate</strong></summary>

Here’s a fictional example of the kind of note I’d write.

> The laptop was back online when I arrived. Its wireless log showed repeated attempts to reconnect around the time the user reported a drop. A second device stayed online. I’d like to compare the two connection histories before deciding whether the issue follows the laptop or the location.

The distinction I’m learning to make is between **what the log shows**, **what I suspect** and **what I’d check next**.

</details>

## AI IT Intelligence Hub

I use the **AI IT Intelligence Hub** alongside **SherpaDesk** and **Microsoft Intune**. SherpaDesk helps me keep track of the support case. Intune helps me check the device. The Hub uses AI to surface related issues, suggest past fixes and summarize security evidence.

**Two of my contributions informed internal reports.** I also reviewed how the Hub described my findings. One question I keep coming back to is whether the AI preserved the uncertainty in my original notes.

![Illustrative workflow showing where the AI IT Intelligence Hub helps find related cases and share findings, with evidence review and recovery in between.](assets/ai-it-intelligence-hub-workflow.svg)

<details>
<summary><strong>What I look for when reviewing an AI summary</strong></summary>

| Question | Why I ask |
| --- | --- |
| Can I trace the claim to a source? | A suggested explanation still needs supporting evidence. |
| Are we counting the same thing? | Several alerts can describe a single device. |
| Did a possibility become a fact in the summary? | I want the next person to know which questions remain open. |

I use the platform and contribute observations. I’m learning how to evaluate its output.

</details>

## Security and recovery

| Work I do | Tools I use | What I’m learning to explain |
| --- | --- | --- |
| Review security alerts | Adlumin MDR · Microsoft Defender XDR | What triggered the alert and what still needs investigation |
| Investigate browser activity | Defender Advanced Hunting · KQL | Why a common filename can make unrelated events look connected |
| Support endpoint recovery | Microsoft Intune · SherpaDesk | Whether the user can sign in, open the apps they need and get back to work |
| Reconcile inventory and repair history | Snipe-IT · Intune | How accurate records help identify the right device and spot repeat repairs |

<details>
<summary><strong>What a browser investigation taught me</strong></summary>

I used Defender Advanced Hunting to compare browser file activity, network connections and process events. I learned to check more than the filename when deciding whether records belong together.

For example, two browser extensions can both contain a file called `content.js`. Comparing the extension identifiers helps me decide whether the files belong to the same extension. Even a matching identifier leaves a separate question about whether the file ran.

**How I used AI** — I used AI to help develop and run KQL queries, interpret results and draw conclusions. I’m practicing writing my own assessment first, then using feedback to check my reasoning.

</details>

<details>
<summary><strong>How asset management fits into troubleshooting</strong></summary>

I work on an ongoing inventory project covering **2,000+ devices**. I check physical labels against inventory records and track repairs. When equipment comes back more than once, I want to know whether the same component failed again or the device came in for something different.

My next goal is to compare repair patterns with device age and cost. I haven’t measured savings yet.

</details>

## KQL field notes

I’m learning to start with a question before writing a query. Here’s my quick reference for Microsoft Defender Advanced Hunting.

| Question | Table |
| --- | --- |
| Which file path did the event reference? | `DeviceFileEvents` |
| Which process made a connection? | `DeviceNetworkEvents` |
| What launched the process? | `DeviceProcessEvents` |
| What signing information is available? | `DeviceFileCertificateInfo` |
| What security events did the device report? | `DeviceEvents` |

---

[Back to Danielle’s GitHub profile](https://github.com/Danielle-Respes)
