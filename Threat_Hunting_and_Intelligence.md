# Threat Hunting and Intelligence

This document outlines notes on advanced threat hunting methodologies and intelligence gathering from BSides Luxembourg.

## 1. Advanced Threat Hunting Concepts

Threat hunting is the proactive practice of searching through networks to detect and isolate advanced threats that evade existing security solutions.

### Threat Intel-Derived Approach
*   **Applying Knowledge Everywhere:** A threat intel-derived approach means taking specific Indicators of Compromise (IoCs), attacker TTPs (Tactics, Techniques, and Procedures), or behavioral patterns learned from an incident (or a threat intel feed) and hunting for those exact patterns retroactively across the entire organization's telemetry (EDR logs, firewall logs, SIEM data). It's moving from "waiting for an alert" to actively querying data based on known bad behaviors.
*   **How to get worst secrets from the bad guys:** This refers to infiltrating adversary infrastructure, analyzing malware C2 communication, or monitoring dark web forums to gather actionable intelligence before an attack occurs. Companies like Hold Security specialize in this type of deep intelligence gathering.

### Vulnerabilities Without Exploits
*   **Concept:** In vulnerability management, organizations often prioritize patching based on CVSS scores. However, a high CVSS score doesn't necessarily mean an exploit is actively being used in the wild.
*   **Hunting Perspective:** A "vulnerability without an exploit" refers to a theoretical flaw. Advanced threat hunters track when PoCs (Proof of Concepts) are released or when chatter about exploiting a specific CVE begins. They hunt for the *precursors* of exploitation—such as scanning activity targeting a newly announced vulnerability (like Telerik vulnerabilities) before a fully functional exploit is widely distributed.
*   **TelerikFilders:** The notes mention Telerik, a suite of UI components for web applications (.NET). Telerik products have historically suffered from severe deserialization vulnerabilities (e.g., CVE-2019-18935) that are frequently targeted by APTs and ransomware groups. Hunting for "TelerikFilders" (likely a typo for Telerik Folders or Telerik Handlers like `Telerik.Web.UI.WebResource.axd`) involves looking for anomalous requests to these specific endpoints.

---

## References & Links

### Original Notes References
*   Entities mentioned: *Hold Security*
*   GitHub mention: *OpenTide HQ github*
*   Technologies mentioned: *Telerik*

### Supplementary References
*   [CISA Alert on Telerik Vulnerabilities](https://www.cisa.gov/news-events/cybersecurity-advisories/aa23-074a)
*   [SANS: The Sliding Scale of Cyber Security (Threat Hunting context)](https://www.sans.org/white-papers/36240/)
