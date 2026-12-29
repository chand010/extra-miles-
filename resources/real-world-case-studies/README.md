# Real-World Case Studies & Engineering Postmortems

Use these reports to learn how incidents unfold in real environments, how teams investigate them, and what engineering controls reduce impact.

## Security incident investigations

- **Cloudflare: Thanksgiving 2023 Security Incident** — https://blog.cloudflare.com/thanksgiving-2023-security-incident/  
  A detailed account of an intrusion investigation, credential exposure, access controls, forensic work and remediation. Study the containment decisions and the controls that limited lateral movement.
- **The DFIR Report** — https://thedfirreport.com/  
  In-depth incident investigations with adversary timelines, tools, techniques, indicators and defensive lessons.
- **CISA Cybersecurity Advisories** — https://www.cisa.gov/news-events/cybersecurity-advisories  
  Government-published technical advisories and mitigations for real threats.
- [ARTEX — AI Agent Attack and Detection Report](./artex-ai-agent-attack-detection-report.md)  
  An authored attack-and-detection scenario spanning web, Linux, Windows, Active Directory, Kubernetes and Azure. It is a scenario/report, not independently verified proof of a real breach.

## Reliability and production failures

- **Google SRE Books** — https://sre.google/books/  
  Production reliability, monitoring, incident management and postmortem culture.
- **The Site Reliability Workbook** — https://sre.google/workbook/table-of-contents/  
  Practical examples and case studies from production engineering.
- **The Pragmatic Engineer: Incident Review and Postmortem Best Practices** — https://blog.pragmaticengineer.com/postmortem-best-practices/  
  A guide to learning from production incidents and public postmortems.
- **Awesome Tech Postmortems** — https://github.com/snakescott/awesome-tech-postmortems  
  A curated collection of public engineering incident reports.

## Case-study analysis template

For every case, document:

1. **Environment:** What systems, services and trust boundaries were involved?
2. **Initial access or trigger:** What started the incident?
3. **Timeline:** What happened, based on the report's evidence?
4. **Impact:** Which assets, users or services were affected?
5. **Detection:** How was the issue discovered?
6. **Response:** How was it contained and recovered?
7. **Root causes and contributing factors:** What failed, technically or organizationally?
8. **Controls:** What preventive, detective and recovery measures would help?
9. **Lessons:** What would you implement in your own lab or project?

Distinguish confirmed facts from hypotheses. Public postmortems may omit sensitive details and should not be treated as complete forensic records.
