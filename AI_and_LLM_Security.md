# AI and LLM Security

@cocomelonc
This document captures notes from BSides Luxembourg regarding the integration of Artificial Intelligence in development, the security of LLMs, and how AI is weaponized by attackers.

## 1. AI in the Software Development Life Cycle (SDLC)

*   **AI Tools in Development:** Developers increasingly rely on AI coding assistants (like Copilot, Cursor). While they speed up development, they introduce "AI tool frustrations" and potential vulnerabilities if the generated code is implicitly trusted without review.
*   **Shadow AI:** Similar to "Shadow IT," this refers to employees using unsanctioned or unmonitored AI tools (e.g., pasting sensitive corporate data into public ChatGPT) which poses a massive data leakage risk.

## 2. Attacking and Defending AI Agents

The landscape is shifting from simple chatbots to **Agentic Browsers** (like Ditto) and autonomous agents that can take actions on behalf of the user.

### LLM Vulnerabilities & Attack Vectors
*   **OWASP LLM Top 10:** The standard framework for understanding LLM vulnerabilities (e.g., Prompt Injection, Insecure Output Handling, Training Data Poisoning).
*   **LLM Service Fingerprinting:** Attackers attempt to identify the specific LLM model (GPT-4, Claude, Llama) powering a service by analyzing its response latency, vocabulary choices, and default behaviors (Deterministic vs. Non-deterministic prompts). Knowing the model helps tailor specific exploits.

### Prompt Injection and Manipulation
*   **Prompt Injection:** Tricking the LLM into ignoring its original system instructions and executing the attacker's commands instead.
*   **Hamburger Attacks:** A specific type of prompt injection structure. In a "hamburger attack," the malicious payload (the "meat") is sandwiched between layers of benign or context-relevant text (the "buns"). This technique is designed to bypass security filters that might only scan the beginning or end of a prompt, confusing the model's attention mechanism so it processes the hidden malicious instruction.

### Systemic LLM Issues
*   **Prompt Caching:** To save compute costs, API providers often cache the results of common prompts.
    *   *Vulnerability:* If an attacker can poison the cache with a malicious response for a frequently asked question, subsequent legitimate users asking the same question will receive the poisoned, cached response.
*   **Deterministic Behavior:** LLMs often have default, predictable behaviors or guardrails. Attackers exploit these predictable patterns to find bypasses.

---

## 3. Weaponization of AI in Malware

Adversaries are also adopting AI to create more resilient malware.

*   **Polymorphic Malware using LLM:** Instead of traditional cryptographic polymorphism, malware can carry a lightweight LLM (or query an API) to rewrite its own source code on the victim's machine before compiling and executing, ensuring the signature is entirely unique every time.
*   **Steganographic Exfiltration with AI:** Steganography hides data within other files (like images). AI can be used to dynamically generate seemingly normal images or text that actually encode stolen data, making data exfiltration practically invisible to Data Loss Prevention (DLP) systems.

---

## References & Links

### Original Notes References
*   Podcast mention: *AI Security - Modern Cyber with Jeremy Snyder*
*   Tool mention: *Ditto (Agentic browsers)*

### Supplementary References
*   [OWASP Top 10 for LLM Applications](https://owasp.org/www-project-top-10-for-large-language-model-applications/)
*   [Understanding Prompt Injection (NCSC)](https://www.ncsc.gov.uk/blog-post/chatgpt-and-large-language-models-what-s-the-risk)
*   [Research on Prompt Caching Vulnerabilities](https://arxiv.org/) (Search for "LLM Cache Poisoning")
