**Wazuh SIEM Home Lab for SOC Analyst – Windows + Sysmon + Attack Simulation**

**This project demonstrates a complete SOC Analyst workflow using a home lab built with Wazuh, Windows Sysmon, and Kali Linux.
It includes log collection, threat detection, alert analysis, and attack simulation to replicate real-world SOC operations.**


---

🚀 **1. Project Overview**

This project shows how a SOC analyst:

Collects logs from endpoints

Uses Sysmon for deep visibility

Detects suspicious activity

Investigates alerts

Simulates attacker behavior

Validates SIEM detections


The lab includes:

Ubuntu Server → Wazuh Manager / Dashboard

Windows 10 VM → Sysmon + Wazuh Agent

Kali Linux VM → Attack machine


All detection results were captured as screenshots for documentation.


---

🧱 2. Lab Architecture

+-----------------------------+
              |      Wazuh Dashboard        |
              |  Ubuntu 22.x (Manager)      |
              |  IP: 192.168.56.101         |
              +--------------+--------------+
                             |
                             | Host-Only Network
                             |
                +------------+------------+
                |    Windows 10 VM        |
                | Wazuh Agent + Sysmon    |
                | IP: 192.168.56.10       |
                +------------+------------+
                             |
                             | Host-Only (for attacks)
                             |
                +------------+------------+
                |     Kali Linux VM       |
                |   Attack Simulation     |
                +-------------------------+


---

🛠 3. Tools & Technologies Used

Wazuh SIEM

Sysmon (System Monitor)

Windows Event Logging

Kali Linux (offensive testing)

VirtualBox

Host-Only Networking

MITRE ATT&CK mapping



---

⚙️ 4. Lab Setup Summary

Ubuntu (Wazuh Server)

Installed Wazuh 4.x using installation script

Services running:

wazuh-manager

wazuh-indexer

wazuh-dashboard


Dashboard accessible at:

https://192.168.56.101


Windows 10

Installed Sysmon with Modular Config

Installed Wazuh Agent

Configured agent to collect Sysmon logs:


<localfile>
  <location>Microsoft-Windows-Sysmon/Operational</location>
  <log_format>eventchannel</log_format>
</localfile>

Kali Linux

Used for attack simulation:

Authentication failures

Enumeration

SMB probing

Network discovery




---

🔥 5. Project Phases

Phase 1 – Wazuh Server Setup

Installed Wazuh Manager, Indexer, Dashboard

Verified service health

Logged into dashboard

Added Windows agent

Validated connectivity



---

Phase 2 – Windows + Sysmon Log Collection

Collected screenshots for:

Windows Logon Success

Logon Failures

Process Creation (Sysmon Event ID 1)

Network Connections (Event ID 3)

File Creation (Event ID 11)

Registry Events

Abnormal PowerShell Execution

Discovery Commands (whoami, net user, tasklist, etc.)



---

Phase 3 – Detection Validation in Wazuh

Verified Wazuh alerts for:

Authentication failures

MITRE ATT&CK mapping

Suspicious PowerShell

Process hierarchies

Windows CMD launched by abnormal parent

Delayed malware execution

File dropped in sensitive directory

System information enumeration



---

Phase 4 – Kali Linux Attack Simulation

Captured alerts for:

Bruteforce attempts

Failed SMB authentication

Nmap/NBTscan network scanning

Enumeration from Kali

Windows logs reacting to external probes



---

Phase 5 – Final Validation

Reviewed all dashboards

Verified agent active + logs flowing

Ensured all Sysmon detections mapped


Collected screenshots for documentation
