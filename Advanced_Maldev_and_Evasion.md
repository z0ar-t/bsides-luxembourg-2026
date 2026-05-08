# Advanced Malware Development (MalDev) and Evasion

This document expands on raw notes concerning advanced malware development techniques, focusing heavily on evasion, obfuscation, and the integration of AI into the malicious development lifecycle.

## AI Integration in MalDev
The integration of Large Language Models (LLMs) into the malware development loop represents a significant shift in threat generation.
*   **AI-Driven Polymorphism:** Historically, polymorphism relied on shifting encryption keys or basic code permutation (e.g., NOP sleds, inserting dead code/junk instructions). AI allows for true *semantic* polymorphism—rewriting the malware's logic entirely while maintaining its core function, making signature-based detection nearly impossible.
*   **Steganographic Exfiltration:** AI models can be trained to dynamically hide exfiltrated data within seemingly benign network traffic or media files in highly sophisticated ways, avoiding traditional Data Loss Prevention (DLP) systems.

## Evasion and Cloaking Techniques

### IAT (Import Address Table) Hiding
The Import Address Table is a prime target for Static Analysis (STS) tools and AV/EDR solutions. If a binary explicitly imports suspicious APIs (like `VirtualAlloc`, `CreateRemoteThread`), it will be flagged.
*   **Evasion:** Malware developers actively hide the IAT by dynamically resolving API addresses at runtime using techniques like reading the PEB (Process Environment Block) to find `kernel32.dll` and parsing its export table.

### Signature Diversity and Behavioral Blending
To bypass behavioral analysis, malware must blend in with legitimate system activity.
*   **Alternative APIs:** Instead of using common APIs that are heavily monitored (like `EnumDesktopA`), malware might use less scrutinized alternatives (like `EnumChildWindows`, `LineDDA`, `EnumTimeFormats`, or `GrayString`) to execute callbacks or enumerate system state.
*   **Goal:** The objective is to make the API call graph look as benign and standard as possible.

### Sandbox Evasion and Environment Keying
Malware actively attempts to detect if it is running within an analysis sandbox or a Virtual Machine (VM).
*   **Sandbox Scoring:** Malware calculates a "score" based on artifacts (e.g., specific MAC addresses, lack of user activity, specific loaded drivers). If the score indicates a VM, it will terminate or execute benign code.
*   **Blending a VM:** (Open Question from notes) Defenders counter this by trying to "blend" their VMs—simulating realistic user activity (mouse movements, document creation) and modifying hardware registries to mimic bare-metal hosts.
*   **Environmental Keying:** The malware payload is encrypted and the decryption key is derived from specific environmental variables of the target (e.g., `Hostname` + `Active Directory Domain`). The payload will *only* detonate on the specific intended victim's machine, preventing analysis in an external sandbox.

## Cryptographic Cloaking

The choice of cryptographic algorithm heavily impacts detection rates. High Shannon Entropy (a measure of data randomness) is a major indicator of packed or encrypted malicious payloads.

### Leveraging Obscure Algorithms
Security tools are heavily tuned to detect standard encryption implementations (like standard AES or RSA). Using obscure or non-standard algorithms can often bypass AV rulesets.
*   **TEA / XTEA:** Tiny Encryption Algorithm and its variants are small, simple to implement, and less commonly flagged than AES.
*   **Madryga / A5/1:** Older or specialized stream/block ciphers. A5/1 (used in GSM) is sometimes abused because its implementation doesn't trigger standard crypto-detection signatures.
*   **Z85 + MMB:** Encoding schemes combined with obscure block ciphers.
*   **Custom Feistel Networks:** Building custom symmetric ciphers based on the Feistel structure (invented by Horst Feistel, e.g., the Lucifer cipher). Custom S-Box generation ensures the compiled bytecode matches no known crypto libraries.

### Advanced Concepts
*   **DFT (Discrete Fourier Transform) as Payload:** A theoretical approach to hiding payloads within mathematical transformations or frequency domains.
*   **Time Distortion:** Manipulating the system clock or using timing attacks (checking how long `Sleep()` actually takes) to detect if the malware is running in a hypervisor that speeds up or slows down time for analysis.
