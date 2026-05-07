# Persistence Mechanisms and OS Concepts

This document details notes on malware persistence mechanisms, executable analysis, and low-level OS/processor concepts discussed at BSides Luxembourg.

@cocomelonc

## 1. Malware Persistence Mechanisms

Persistence ensures that malware survives reboots and user logoffs. Modern malware attempts to hide its persistence mechanisms from standard startup folders or basic registry keys (`Run`/`RunOnce`).

### The `Winlogon` Persistence Method
`Winlogon.exe` is the Windows component responsible for handling the secure attention sequence (CTRL+ALT+DEL), loading the user profile, and locking the workstation.
*   **How it works for persistence:** Winlogon relies on several registry keys to determine which system shell and user initialization programs to run.
    *   Registry Key: `HKLM\SOFTWARE\Microsoft\Windows NT\CurrentVersion\Winlogon`
    *   **Userinit:** The `Userinit` value typically points to `userinit.exe`. Malware can append its own executable path here (e.g., `userinit.exe, C:\malware.exe`). Both will run when the user logs in.
    *   **Shell:** The `Shell` value typically points to `explorer.exe`. Replacing this with a malicious binary (that eventually calls `explorer.exe` to avoid suspicion) ensures the malware starts as the primary user interface shell.

### Creating Windows Services using PowerShell (`sc`)
Creating a malicious service is a common way to achieve high-privilege (SYSTEM) persistence.
*   **Command Line (`sc.exe`):** The Service Control utility can be invoked from PowerShell to install a payload as a background service.
    ```powershell
    sc.exe create "UpdaterService" binPath= "C:\Windows\Temp\malicious_payload.exe" start= auto
    sc.exe start "UpdaterService"
    ```
    *Note the mandatory space after the equals sign (`=`) in `sc` commands.*

---

## 2. Low-Level OS and Processor Concepts

### Analyzing Executables and Assembly
To understand what a binary does without executing it, reverse engineers analyze its structure and assembly instructions.
*   **Object Dumping (`objdump`):** A command-line utility used to display information about object files and executables.
    ```shell
    objdump -x D hack.exe | less
    ```
    This command displays all headers (`-x`) of the executable, revealing its sections, imported DLLs, and symbol table.
*   **What is an `.asm` file?**
    An `.asm` file contains Assembly language code. It is a low-level programming language that is strongly correspondent to the architecture's machine code instructions. It is human-readable (unlike raw binary/hex) and is used to write highly optimized code, shellcode, or to represent decompiled malware.

### Cache Flushing Processor Concept
Modern CPUs use caches (L1, L2, L3) to store frequently accessed data for speed.
*   **Cache Flushing in Security:** In the context of exploitation (like Rowhammer, Meltdown, or Spectre) or malware, "cache flushing" (e.g., using the `clflush` instruction in x86) forces the CPU to write modified cache lines to main memory and invalidate them in the cache. 
*   **Purpose:** Attackers use cache flushing to manipulate the timing of memory accesses. By forcing the CPU to fetch data from the slower main memory instead of the fast cache, they can measure the access time to infer sensitive information (side-channel attacks) or to ensure their injected shellcode is executed fresh from memory without hitting stale instruction caches.

---

## 3. Notable Entities

### NSO Group
*   **Overview:** NSO Group is an Israeli technology firm known for developing cyber intelligence and offensive security tools, most notably the **Pegasus** spyware.
*   **Capabilities:** Pegasus is infamous for its "zero-click" exploit capabilities, meaning it can compromise a target's mobile device (iOS or Android) without any interaction from the user (e.g., via a specifically crafted iMessage or WhatsApp call that is missed).
*   **Relevance:** The notes mention "qualcomm and xinos cpu on samsung are usually for 0 clicks, it's like a backdoor", referencing the deep hardware/baseband vulnerabilities groups like NSO exploit to achieve persistence and silent compromise.

---

## References & Links

### Original Notes References
*   Command usage: `objdump -x D hack.exe | less`

### Supplementary References
*   [MITRE ATT&CK - Boot or Logon Autostart Execution: Winlogon Helper DLL (T1547.004)](https://attack.mitre.org/techniques/T1547/004/)
*   [Microsoft Docs: sc.exe create](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/sc-create)
*   [Understanding Cache Attacks (Spectre/Meltdown context)](https://meltdownattack.com/)
*   [NSO Group and Pegasus Overview (Amnesty International Analysis)](https://www.amnesty.org/en/latest/research/2021/07/forensic-methodology-report-how-to-catch-nso-groups-pegasus/)
