# Notes de séminaire — Cybersécurité
**Synthèse réorganisée des 6 talks**

## Sommaire
*   [Talk 1 — How to make things a bit more secure](#talk-1--how-to-make-things-a-bit-more-secure)
*   [Talk 2 — DPRK / Lazarus : Threat Hunting](#talk-2--dprk--lazarus--threat-hunting)
*   [Talk 3 — Open Source SIEM (Lucy)](#talk-3--open-source-siem)
*   [Talk 4 — CTI Driven Detection (Hephaistos / DCG420)](#talk-4--cti-driven-detection-internal--external-threats)
*   [Talk 5 — Automating Incident Response (Open Source DFIR)](#talk-5--automating-incident-response-open-source)
*   [Talk 6 — Talk to the shell (AI agents & LLM)](#talk-6--talk-to-the-shell)

---

## Talk 1 — How to make things a bit more secure
Support de présentation interactif (board Miro). 3 exo a faire
**Lien du board :** Miro board — How to make things a bit more secure

---

## Talk 2 — DPRK / Lazarus : Threat Hunting

### Contexte & techniques observées
*   **Référence culturelle :** The Interview (film, 2014) — utilisé comme leurre dans certains scénarios.
*   **ClickFix / ClickFox :** technique d'ingénierie sociale (faire copier-coller une commande à la victime).
*   **Usage d'Astrill VPN** par les opérateurs DPRK (signal récurrent).
*   **Comptes LinkedIn / GitHub empruntés ou échangés** (« borrowed / swapped ») pour crédibiliser des profils d'attaque.

### Ressources & sources OSINT
*   **Lazarus.day** — site dédié au tracking du groupe Lazarus
*   **abuse.ch** — feeds & plateformes communautaires (URLhaus, ThreatFox, MalwareBazaar…)
*   **VirusTotal** — analyse de fichiers/URLs et pivot
*   **Validin** — pivot DNS / infrastructure passive
*   **ThreatFox (abuse.ch)** — IOCs & malware profiles

### Scanners Internet
*   Shodan
*   Censys
*   FOFA

### Sandboxes
*   Tria.ge (Recorded Future)

### Mots-clés de recherche
`DPRK` · `Lazarus` · `North Korea` · `Kimsuky`

### Infrastructure / ASN d'intérêt
*   **AS54290** — Hurricane Electric (signalé comme nœud récurrent).
*   **AS149440** — à corréler avec ThreatFox malware profiles.

---

## Talk 3 — Open Source SIEM

### Lucy
Présentation d'un SIEM open source nommé « Lucy » durant le talk.
*Note : il existe deux outils nommés Lucy. Vérifier lequel a été présenté :*
*   **Apache Lucy** — moteur de recherche (probable confusion)
*   **Lucy Security (ThriveDX)** — plateforme de security awareness / phishing simulation (≠ SIEM stricto sensu)

*Si tu cherchais un vrai SIEM open source, voir aussi :*
*   **Wazuh** — SIEM open source le plus complet
*   **Graylog**
*   **Security Onion**

---

## Talk 4 — CTI Driven Detection (Internal & External Threats)

### Concepts clés
*   **ACD** — Active Cyber Defense.
*   **F3EAD** — Find, Fix, Finish, Exploit, Analyze, Disseminate (cycle issu du renseignement militaire, appliqué à la CTI).
*   **ADS (Alerting & Detection Strategy)** — framework Palantir publié en 2017, « ADS = c'est juste un document » mais c'est ce document qui structure toute la détection.

### Philosophie de la détection
*   **Jared & detection surface :** où peut-on attraper l'adversaire ?
*   **Le malware devient secondaire** — le plus important est l'IDENTITÉ : c'est le « choke point ».
*   **La cybersécurité n'est pas un problème d'outils** mais un jeu mental : ce sont les humains qui réfléchissent.
*   **Bascule** depuis une détection passive/réactive vers une CCI (Counter Cyber Intelligence) proactive.
*   **Pas besoin de rapports externes ni d'incidents internes** pour produire de la détection : on peut générer la connaissance.

### Les 7 lois de la deception
*   Observer les paramètres.
*   Analyser les échecs (failures).
*   Cartographier sur MITRE ATT&CK : « What ? »
*   Les 7 lois donnent le HOW & le WHY.
*   Le HOW TO FORGE = c'est ça le Use Case.
*   Utiliser la CCI pour HUNT (chasse proactive).
*   Bloodhound + CCI = F4keHound (deception sur Active Directory / Entra ID).

### Stack outils du talk — Hephaistos / DCG420
Le présentateur (Ondrej Nekovar / DCG420 — DEF CON Group 420 République tchèque) a présenté une suite cohérente :
*   **HEPHAISTOS** — Maieutic Engine (architecte socratique pour la détection).
*   **Format de règles :** OpenTIDE (pour la portabilité multi-plateformes).
*   **External hunt :** decoy abusé → IP du C2 bloquée → config C2 extraite (TLS, JARM, URL) → on map l'adversaire à toute son infrastructure.

#### Les composants de la suite :
*   **Orion** — « The hunter ».
*   **Kedalion** — « The guide ».
*   **Hephaistos** — « The forge ».
*   **DAC platform** — gestion des règles (Detection-as-Code).
*   **ACH** — pour le critical thinking (Analysis of Competing Hypotheses).
*   **Maieutic Engine** — moteur d'architecture socratique.

### Liens & ressources
*   **Site DCG420 :** dcg420.org
*   **GitHub DCG420 :** github.com/dcg420
*   **Detection template :** dcg420/detection-tmpl
*   **OpenTIDE (Commission européenne) :** github.com/OpenTideHQ
*   **Blog OpenTIDE :** blog.opentide.org
*   **ADS (Palantir, article original) :** Alerting and Detection Strategy Framework
*   **MITRE Engage :** engage.mitre.org
*   **MITRE ATT&CK :** attack.mitre.org
*   **BloodHound :** github.com/SpecterOps/BloodHound

*À vérifier : « hefaistos.org » mentionné dans tes notes ne renvoie pas à un site identifiable. Le projet est référencé sur dcg420.org. Recherche sur leur GitHub si un repo « Hephaistos » est public.*

---

## Talk 5 — Automating Incident Response (Open Source)

### Contexte
*   Investigation de sécurité : alerte EDR / SIEM / SOC.
*   Troubleshooting opérationnel.
*   Problème : les workflows forensiques sont trop lents → automatiser.

### Velociraptor — Agent collector
*   Collecte des artefacts forensiques sous forme d'image triage (60-80 Mo) puis sauvegarde.
*   Certains fichiers disparaissent au reboot mais peuvent être inclus via le cache.
*   Couplé avec Sysinternals Autoruns.
*   Winpmem pour l'acquisition mémoire.
*   Adaptive collection : règles d'inclusion / exclusion sur les fichiers.
*   Output = un fichier zip (open source).
    *   Velociraptor (Rapid7)
    *   GitHub Velociraptor
    *   Sysinternals Autoruns
    *   WinPmem

### Triage.zip — Offline collector
*   Cloud storage : prêt à l'emploi pour du triage en mode offline.
*   Checkpoint : préparer un offline collector ready-to-go (triage.zip).
    *   https://triage.zip

### OpenRelik — Forensic workflow orchestration
*   Plateforme open source d'orchestration de workflows DFIR.
*   Workflows pilotés par IA possibles.
*   Déployé en conteneurs Docker.
    *   Site : openrelik.org
    *   GitHub : github.com/openrelik
    *   Pipeline tout-en-un (Velociraptor + OpenRelik + Timesketch) : Digital-Defense-Institute/openrelik-pipeline

### Hayabusa — Quick analysis Windows Event Logs
*   Outil rapide pour les Windows Event Logs.
*   Support des Sigma rules ET des Hayabusa rules natives.
*   Activement maintenu.
    *   github.com/Yamato-Security/hayabusa

### Plaso / log2timeline
*   Moteur de timeline : extrait tout (registre, fichiers, etc.).
*   Sortie ouverte ensuite dans Timesketch.
    *   plaso.readthedocs.io
    *   GitHub : log2timeline/plaso

### Timesketch — Forensic timeline analysis
*   Upload d'une timeline générée par Plaso ou Hayabusa.
*   Analyse collaborative de timeline forensique.
    *   timesketch.org
    *   GitHub : google/timesketch

### KAPE — Kroll Artifact Parser and Extractor
*   KapeTriage et !SANS Triage : targets prêtes à l'emploi.
*   KapeFiles : repo GitHub des targets et modules.
    *   KAPE : kroll.com/kape
    *   KapeFiles : github.com/EricZimmerman/KapeFiles

### Quick way (déploiement express)
*   `velociraptor.exe` (binaire unique).
*   `openrelik install.sh`
*   `timesketch.sh`
*   Installer OpenRelik.
*   Toutes les ressources sont sur GitHub.

---

## Talk 6 — Talk to the shell
**Sujet :** usage d'AI agents + un LLM directement depuis le shell pour automatiser/assister les opérations.

Notes très partielles sur ce talk. Quelques pistes d'outils dans la même catégorie :
*   **Claude Code** — agent CLI de Anthropic
*   **OpenInterpreter**
*   **Aider**
*   **ShellGPT**
