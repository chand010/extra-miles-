# Defensive Security, SOC & Threat Intelligence

## Threat behavior and vulnerability intelligence

- **MITRE ATT&CK** — https://attack.mitre.org/  
  Knowledge base of adversary tactics and techniques based on real-world observations. Use it to map detections, investigations and coverage gaps.
- **CISA Known Exploited Vulnerabilities Catalog** — https://www.cisa.gov/known-exploited-vulnerabilities-catalog  
  Track vulnerabilities known to be exploited in the wild and prioritize remediation.
- **NIST Cybersecurity Framework** — https://www.nist.gov/cyberframework  
  Risk-based guidance for governing, identifying, protecting, detecting, responding and recovering.
- **NIST National Vulnerability Database** — https://nvd.nist.gov/  
  Vulnerability data, CVSS information and references.
- **CVE Program** — https://www.cve.org/  
  Public identifiers and records for disclosed cybersecurity vulnerabilities.

## Detection and incident response

- **Sigma** — https://sigmahq.io/  
  Generic and shareable detection rules for security monitoring.
- **Wazuh Documentation** — https://documentation.wazuh.com/  
  Open-source security monitoring, endpoint detection, log analysis and compliance capabilities.
- **The DFIR Report** — https://thedfirreport.com/  
  Detailed public incident investigations with timelines, attacker behavior and detection opportunities.
- **CISA Cybersecurity Advisories** — https://www.cisa.gov/news-events/cybersecurity-advisories  
  Defensive advisories and technical information about threats and vulnerabilities.

## Curated learning notes

- [Well-Kept Secrets — Visual Cryptography Explainer](./well-kept-secrets-cryptography-explainer.md)  
  Introductory visual learning for cryptography concepts and their role in secure systems.

## Practical SOC exercises

1. Ingest Windows and Linux logs into a lab SIEM.
2. Build detections for suspicious logons, privilege changes and persistence.
3. Map each detection to MITRE ATT&CK techniques.
4. Investigate a supplied PCAP and endpoint timeline.
5. Write an incident report: scope, evidence, timeline, containment, eradication, recovery and lessons learned.
6. Test detections against benign activity to reduce false positives.
