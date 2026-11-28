# Tpot-Honeypot-project
Deploying a T-Pot honeypot on AWS EC2 to monitor, capture and analyse real-world cyber threat activity.

## 1. Project Overview

This project involved deploying a T-Pot honeypot on an AWS EC2 instance to observe and analyse suspicious internet activity.

A honeypot is a deliberately exposed system designed to attract potential attackers and record their activities. We used T-Pot to monitor traffic directed at different simulated network services and investigate the types of threats targeting them.

The honeypot was monitored for over 24 hours. During this period, we collected data that helped us understand where the traffic came from, which services received the most attention and what suspicious activities were detected.

## 2. Project Objectives

The main objectives were to:

- Deploy and configure a T-Pot honeypot on AWS EC2.
- Monitor incoming internet traffic.
- Identify the honeypot services that received the most activity.
- Examine the countries and network providers associated with incoming traffic.
- Identify commonly targeted network ports and services.
- Analyse suspicious activities, attack patterns and vulnerability-related alerts.

## 3. Tools and Technologies

| Tool | Purpose |
|---|---|
| T-Pot 24.04.1 | To capture and monitor suspicious network activity. |
| AWS EC2 | To host the honeypot in the cloud. |
| Ubuntu | Operating system used on the server. |
| PowerShell and SSH | To connect to and manage the server remotely. |
| Kibana | To visualise and analyse collected data. |
| Suricata | To detect and report suspicious network activity. |
| Cisco Talos Intelligence | To investigate information about a selected source IP address. |

## 4. Deployment Process

T-Pot was deployed on an AWS EC2 instance running Ubuntu in the eu-north-1 (Stockholm) region.

The deployment involved:

1. Creating and configuring an EC2 instance.
2. Connecting to the instance using SSH.
3. Cloning the official T-Pot repository from GitHub.
4. Running the installation script and selecting the Hive deployment option.
5. Configuring network access through the EC2 security group.
6. Accessing the T-Pot web interface to monitor incoming traffic.

After installation, the honeypot was left running and exposed to internet traffic for over 24 hours.

## 5. Key Findings

The monitoring period revealed several interesting patterns.

### Incoming Traffic

The honeypot recorded thousands of events from different source IP addresses and network providers.

### Honeypot Activity

SentryPeer, Honeytrap, RDPHoneypot and Dionaea were among the honeypots that recorded the highest levels of activity.

### Geographic and Network Information

Traffic was associated with several countries, including Germany, Ethiopia, the United States, Chile and the United Kingdom.

Some of the network providers associated with the traffic included IONOS SE, Ethio Telecom, Telefónica and OVH SAS.

### Targeted Network Services

Some of the destination ports that appeared prominently in the collected data included:

- **Port 5060:** Commonly associated with SIP/VoIP services.
- **Port 3389:** Used by Remote Desktop Protocol (RDP).
- **Port 445:** Commonly associated with Server Message Block (SMB).

These observations suggest that services associated with these ports were being probed or targeted.

### Suspicious Activities and Attack Indicators

The collected data included signs of service scanning, possible attempts to guess login details and alerts relating to suspicious network activity.

Vulnerability-related alerts were also recorded. However, these alerts do not necessarily mean that an attacker successfully exploited a vulnerability.

## 6. Limitations

There were some limitations to what we could establish from the collected data:

- Source IP addresses and network providers do not necessarily reveal the actual identities of attackers.
- The countries displayed do not confirm the physical locations of the people responsible.
- Security alerts indicate possible threats but do not always prove that an attack was successful.
- The findings represent activity observed during our monitoring period.
- A longer monitoring period would provide more data for identifying trends.

## 7. Project Presentation

The presentation provides a visual explanation of the project, including the deployment process, dashboard observations and key findings.

- [View Presentation (PDF)](presentation.pdf)
- [Download Presentation (PowerPoint)](presentation.pptx)

## 8. References

- [T-Pot Official GitHub Repository](https://github.com/telekom-security/tpotce)
- [T-Pot Documentation](https://github.com/telekom-security/tpotce/tree/master/doc)
- [Cisco Talos Intelligence](https://talosintelligence.com/)

---

**Project Focus:** Honeypot Deployment | Network Security Monitoring | Cyber Threat Analysis
