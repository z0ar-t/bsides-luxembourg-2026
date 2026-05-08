# Linux Security Monitoring with Kunai

This document provides an overview of Kunai, an open-source security monitoring tool for Linux, based on a presentation by Jerome Quentin from CIRCL (Computer Incident Response Center Luxembourg).

## Background: Sysmon for Linux
To understand Kunai, it is helpful to reference **Sysmon (System Monitor)**. 
*   Originally developed by Mark Russinovich for Windows (Microsoft Sysinternals), Sysmon logs detailed system-level events (process creation, network connections, file changes) to the Windows Event Log.
*   A Linux port exists ([SysmonForLinux](https://github.com/Sysmon/SysmonForLinux)), providing similar deep visibility for Linux environments, which is essential for incident response and threat hunting.

## What is Kunai?
**Kunai** is a free, open-source security monitoring and threat hunting tool specifically designed for Linux environments.
*   **Lightweight Agent:** Designed to have minimal impact on system performance.
*   **Architecture Support:** Supports both `x86_64` and `aarch64` architectures.
*   **Zero Dependencies:** Kunai is engineered to operate without external dependencies, making deployment simpler and more robust across various Linux distributions.
*   **JSON Output:** All events are structured as JSON, making them easy to ingest into SIEMs (Security Information and Event Management) or log analysis platforms.

### Core Events Tracked
Kunai provides deep visibility by hooking into kernel-level events. Key events monitored include:
*   `execve` / `execve_script`: Process execution.
*   `clone` / `exit`: Process creation and termination.
*   `connect`: Network connections.
*   `dns_query`: DNS resolution requests.
*   `file_create` / `file_unlink` / `file_scan`: File system modifications.

## Threat Hunting and Detection Capabilities

Kunai goes beyond simple logging; it acts as a **Rule Engine**.
*   **Rule Composition:** Supports advanced filtering, penetration testing integration, and complex decision mechanisms.
*   **YARA Integration:** Kunai natively integrates with YARA, allowing analysts to scan files in real-time against known malware signatures or custom rules.
*   **MISP Integration (`misp-to-kunai`):** Allows direct ingestion of Indicators of Compromise (IoCs) from MISP (Malware Information Sharing Platform) into Kunai for real-time detection.
*   **Correlation:** Kunai's data can be correlated with network-level monitoring tools like **Suricata** and **Zeek** (formerly Bro) to provide a holistic view of an attack (host + network).

## Terminology Recap
*   **Security Event:** A single observable occurrence on a system (e.g., a file being written).
*   **Security Monitoring Tool:** Software used to collect, aggregate, and analyze security events.
*   **Security Visibility:** The extent to which an organization can see and understand the activity occurring within its network and endpoints.

---
### Resources and Links

**Kunai Ecosystem:**
*   [Why Kunai Rocks](https://why.kunai.rocks/)
*   [Kunai Sandbox](https://sandbox.kunai.rocks/)
*   [Kunai Main Repository](https://github.com/kunai-project/kunai)
*   [Py-Kunai (Python Bindings)](https://github.com/kunai-project/py-kunai)
*   [Kunai Indicator Manager](https://github.com/kunai-project/kunai-indicator-manager)

**Related Tools & Platforms:**
*   [YARA Official](https://github.com/virustotal/yara) / [VirusTotal YARA Documentation](https://virustotal.github.io/yara/)
*   [YARAify (Abuse.ch File Scanner)](https://yaraify.abuse.ch/scan/)
*   CIRCL Projects: AIL Project, Vulnerability-Lookup, Flowintel
*   Network Tools: Corelight, Zeek, Suricata, Wireshark
