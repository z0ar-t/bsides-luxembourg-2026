# Weaponizing PDF Files: Advanced Exploitation

This document is based on a presentation by Filipi Pires regarding the techniques used by Red Teams to weaponize Portable Document Format (PDF) files, and the corresponding methods used by Blue Teams to analyze them.

## The Threat Landscape of Malicious PDFs

PDFs are one of the most common vectors for initial access, primarily used in spear-phishing campaigns.
*   **Target Audiences:** They are highly effective against departments that routinely handle external documents, such as Human Resources (resumes), Finance (invoices), and Legal.
*   **Nature of PDFs:** A PDF is a binary file format, but it is *not* a native executable (like a `.exe`). It requires a parser (like Adobe Acrobat, Foxit, or browser built-in viewers) to render. The vulnerability usually lies in how the parser handles embedded objects, JavaScript, or malformed structures.

## Core Concepts in PDF Exploitation

### Magic Numbers and Structure
*   **Magic Number:** The file signature used by the OS to identify the file type. For a PDF, it is `%PDF-` (Hex: `25 50 44 46 2D`). Analysts check this to verify if a file disguised with another extension is actually a PDF.
*   **Streams:** PDFs contain `stream` objects which hold the actual data (images, text, or embedded code). Attackers often compress and heavily obfuscate malicious payloads (like shellcode or JavaScript) inside these streams.

### Execution Triggers
To execute a payload without user interaction beyond opening the file, attackers utilize specific PDF dictionary actions:
*   `/OpenAction`: Specifies an action that shall be performed when the document is opened.
*   `/AA` (Additional Actions): Defines actions triggered by specific events (e.g., closing the document, clicking a specific page element).
*   By embedding malicious JavaScript (using `/JS` or `/JavaScript`) and linking it to an `/OpenAction`, the code executes immediately upon opening.

## Analysis and Defense

The presentation highlighted the lifecycle of analyzing a "Maldoc" (Malicious Document):

1.  **Artifact Identification:** Identifying suspicious files in transit or at rest.
2.  **Static/Dynamic Analysis:**
    *   *Static:* Examining the file structure without executing it. Tools like Didier Stevens' `pdfid` are used to count suspicious tags (like `/JS`, `/OpenAction`, `/Launch`).
    *   *Dynamic:* Executing the PDF within a secure environment. *Question raised:* Which sandboxes are properly configured to allow and monitor the execution of PDF-based malware, considering it requires a vulnerable version of a PDF reader to trigger?
3.  **Reporting & CTI Building:** Documenting the Indicators of Attack (IoAs) and mapping them to threat intelligence frameworks.
4.  **Strengthening Cyber Resilience:** Using the findings to improve defenses (e.g., filtering PDFs with `/Launch` commands at the email gateway).

---
### Tools and Resources
*   **Analysis Tools:** 
    *   `pdfid` and `pdf-parser` (by Didier Stevens)
*   **Blogs/Frameworks:** 
    *   Didier Stevens Blog (The authoritative source for malicious PDF analysis)
    *   Purple Team Framework
*   **Community:**
    *   BSides Porto (`bsidesporto.org`)
    *   RedTeamVillage
    *   SCYTHE (Adversary Emulation)
