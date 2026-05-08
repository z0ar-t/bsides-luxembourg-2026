 Quenten ---* 8 years as incident responders before joinning CIRCL

Sysmon for Linux -> https://github.com/Sysmon/SysmonForLinux
What is Sysmon?
Sysmon (System Monitor) is a Windows system monitoring utility that logs detailed system-level events to the Windows Event Log. Developed by Mark Russinovich of Microsoft Sysinternals, Sysmon provides deep visibility into system activities such as process creation, network connections, file modifications, and registry changes. It is widely used by security analysts and incident response teams to detect and investigate malicious activities on Windows systems.


Terminology
Security Event
Security monitoring tools
Security Visibility

Kuna is a free oss security monitoring and threat hunting tool for linux
* Lightweight agent 
* Correlates with tools like Suricata and Zeek
* OutputsJSON

Events in kunai
* execve
execve_script
clone
exit
connect
dns_query
file_create
file_unlink
file_scan ..


Check on the doc the format of IoC provided by Kunai

misp-to-kunai: MISP IoCs

Kunai as Rule Engine

Denetration, Filtering Rule composition, Decision mechanism

Kunai can be used for threat hunting and detection

Kunai integrates with Yara.

Can correlate with logs

No dependency? What you mean by no dependency

supports for x86_64 and aarch64




 ## Interesting Links
 * github ail project
 * hack.lu
 * hackathon.lu
 * flowintel
 * vulnerability-lookup
 * github.com/kunai-project/kunai
 * github.com/kunai-project/py-kunai
 * github.com/kunai-project/kunai-indicator-manager
 * https://why.kunai.rocks/
 * https://github.com/kunai-project/pykunai
 * https://yaraify.abuse.ch/scan/ | File scanners
 * https://virustotal.github.io/yara/
 * https://github.com/virustotal/yara
 * Corelight
 * Zeek
 * Suricata
 * Wireshark
 * https://sandbox.kunai.rocks/