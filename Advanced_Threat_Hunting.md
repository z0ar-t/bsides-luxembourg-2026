# Advanced Threat Hunting

This document outlines key concepts and methodologies for advanced threat hunting, expanding on the notes taken during the BSides presentation. The core theme revolves around proactive, intelligence-driven approaches to identifying and mitigating threats before they fully materialize or escalate within a network.

## Core Concepts

### Threat Intel-Derived Approach
Threat hunting should be heavily driven by Cyber Threat Intelligence (CTI). Instead of blindly searching through logs, hunters should leverage:
*   **Tactics, Techniques, and Procedures (TTPs):** Focusing on *how* adversaries operate (mapped to frameworks like MITRE ATT&CK).
*   **Applying Knowledge Everywhere:** Taking intelligence gathered from one incident or source and actively sweeping the environment to ensure similar indicators or behaviors do not exist internally.

### "Vulnerabilities Without Exploits"
A proactive hunting mindset involves looking beyond known CVEs with public exploits.
*   It is crucial to identify architectural weaknesses, misconfigurations, or unpatched vulnerabilities that threat actors could theoretically exploit, even if a public Proof of Concept (PoC) does not yet exist.
*   Threat hunters must anticipate the attacker's next move by understanding the theoretical risk.

## Gathering Intelligence

### Acquiring Secrets from Threat Actors
The presentation highlighted the importance of dark web intelligence and monitoring underground forums (referencing organizations like **Hold Security**, known for their deep-web intelligence gathering and uncovering major data breaches).
*   **Infiltration and Monitoring:** Gaining visibility into what threat actors are discussing, buying, or selling can provide early warning signs of targeted attacks.
*   **Credential Leakage:** Identifying compromised credentials or access brokers selling network access before an incident occurs.

## Specific Threat Vectors Discussed

### Telerik Vulnerabilities
The mention of **Telerik** is significant. Telerik UI components have historically suffered from critical vulnerabilities (e.g., CVE-2019-18935) that are heavily targeted by Initial Access Brokers (IABs) and ransomware groups.
*   **Actionable Hunting:** Threat hunters should proactively search for vulnerable Telerik endpoints exposed to the internet and hunt for web shell deployments or anomalous `w3wp.exe` child processes associated with Telerik exploitation.

## Tools and Resources
*   **OpenTide HQ GitHub:** Open-source repositories and tools are essential for the threat hunter's arsenal, providing community-driven scripts, YARA rules, and sigma rules to enhance detection capabilities.

---
*Note: This document synthesizes brief presentation notes with broader industry context to provide a cohesive reference on advanced threat hunting.*
