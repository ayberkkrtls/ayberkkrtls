<div align="center">

# Hi there 👋

### SIEM Engineer · Detection Engineering · Blue Team

<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=500&size=18&pause=1200&color=36BCF7&center=true&vCenter=true&width=620&lines=Turning+raw+logs+into+high-fidelity+detections;Sigma+%E2%86%92+SPL+%7C+KQL+%7C+AQL+%7C+Lucene;MITRE+ATT%26CK-driven+detection+engineering;Detections+as+code%3A+versioned%2C+tested%2C+deployed" alt="Typing SVG" />

</div>

---

## 🛡️ What I do

- **Build and tune SIEM platforms**: log onboarding, parsing and normalisation, use-case design, noise reduction
- **Write detections** mapped to **MITRE ATT&CK**, and measure coverage instead of guessing it
- **Treat detections as code**: Sigma rules, peer review, unit tests and CI/CD that delivers queries to several SIEMs
- **Support the SOC** with threat-hunting queries, triage playbooks and investigation context

## 🧰 Toolbox

**SIEM & analytics**

![Splunk](https://img.shields.io/badge/Splunk-000000?style=for-the-badge&logo=splunk&logoColor=white)
![Microsoft Sentinel](https://img.shields.io/badge/Microsoft%20Sentinel-0078D4?style=for-the-badge&logo=microsoftazure&logoColor=white)
![IBM QRadar](https://img.shields.io/badge/IBM%20QRadar-052FAD?style=for-the-badge&logo=ibm&logoColor=white)
![Elastic](https://img.shields.io/badge/Elastic-005571?style=for-the-badge&logo=elasticsearch&logoColor=white)
![Wazuh](https://img.shields.io/badge/Wazuh-3D7FD9?style=for-the-badge&logo=wazuh&logoColor=white)

**Detection languages & frameworks**

![Sigma](https://img.shields.io/badge/Sigma-8A2BE2?style=for-the-badge)
![SPL](https://img.shields.io/badge/SPL-000000?style=for-the-badge&logo=splunk&logoColor=white)
![KQL](https://img.shields.io/badge/KQL-0078D4?style=for-the-badge&logo=microsoft&logoColor=white)
![AQL](https://img.shields.io/badge/AQL-052FAD?style=for-the-badge&logo=ibm&logoColor=white)
![MITRE ATT&CK](https://img.shields.io/badge/MITRE%20ATT%26CK-C8102E?style=for-the-badge)

**Telemetry**

![Windows Event Logs](https://img.shields.io/badge/Windows%20Event%20Logs-0078D6?style=for-the-badge&logo=windows&logoColor=white)
![Sysmon](https://img.shields.io/badge/Sysmon-0078D6?style=for-the-badge&logo=windows&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=for-the-badge&logo=linux&logoColor=black)
![AWS CloudTrail](https://img.shields.io/badge/AWS%20CloudTrail-FF9900?style=for-the-badge&logo=amazonwebservices&logoColor=white)

**Engineering**

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-2088FF?style=for-the-badge&logo=githubactions&logoColor=white)

## 🚀 Featured projects

| Project | What it is |
|---|---|
| 🛡️ **[detection-as-code](https://github.com/ayberkkrtls/detection-as-code)** | Multi-SIEM detection engineering pipeline. Sigma rules mapped to MITRE ATT&CK and unit-tested against attack and benign events, then compiled automatically to **Splunk SPL, Sentinel KQL, QRadar AQL and Elastic**. Includes an ATT&CK coverage report, a Navigator layer and CI. |
| 🧪 **[home-soc-lab](https://github.com/ayberkkrtls/home-soc-lab)** | Laptop-sized SOC on Docker: Elastic SIEM, a simulated 13-step ransomware intrusion hidden in benign look-alike activity, and detection-as-code hunting it. Scored against ground truth in CI: **13/13 steps detected, 0 false positives**. |
| 🪟 **[windows-log-analysis](https://github.com/ayberkkrtls/windows-log-analysis)** | Study repository on Windows Event Logs for SOC analysis and threat hunting: Event IDs, attacker footprints, detection logic and ATT&CK mapping. |
| 📊 **[qradar-tracker](https://github.com/ayberkkrtls/qradar-tracker)** | Full-stack app (Next.js, PostgreSQL, Prisma) that lets QRadar consultants manage many customer deployments from one panel. |

## 🎯 Detection engineering principles

```yaml
detection:
  versioned: true          # every rule lives in Git and goes through review
  tested: true             # true positives AND true negatives, before production
  vendor_neutral: true     # write once in Sigma, deploy to any SIEM
  mapped: mitre_attack     # coverage is measured, not assumed
  tuned: continuously      # false positives are bugs
condition: all of them
```

## 📫 Get in touch

Open an issue or start a discussion on any of my repositories. I'm always happy to talk about SIEM, detection engineering and blue-team tooling.

<div align="center">

<sub>⭐ If one of my detections saved you time, a star is the best thank-you.</sub>

</div>
