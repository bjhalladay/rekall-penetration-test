# Rekall Corporation – External & Internal Penetration Test

**Engagement type:** Simulated external + internal network penetration test
**Environment:** Cybersecurity bootcamp lab (virtualized target network)
**Role:** Lead penetration tester / report author
**Status:** Complete — final report delivered as a bootcamp capstone deliverable

---

## Summary

This project is a full-scope penetration test report prepared for a fictional client, **Rekall Corporation**, as part of my cybersecurity bootcamp. The engagement simulated both **external** and **internal** network penetration testing against Rekall's networks and systems, with the goal of identifying system-level vulnerabilities, demonstrating exploitability with no prior knowledge of the environment, and delivering industry-standard remediation guidance.

The final deliverable is a professional penetration test report written to the format a real security consulting firm would hand to a client — confidentiality statement, document history, executive summary, technical findings, and prioritized remediation recommendations.

## Tools & Skills

- **Reconnaissance:** Nmap, enumeration of services and OS fingerprinting
- **Exploitation:** Metasploit Framework, manual exploit validation
- **Post-exploitation:** Credential capture, lateral movement, persistence
- **Reporting:** Executive summary writing, CVSS scoring, risk prioritization
- **Methodology:** Industry-accepted testing methodology (reconnaissance → scanning → exploitation → reporting)

## Process

1. **Scoping & Rules of Engagement** – Defined the target networks, authorized testing windows, and deliverables expected by Rekall.
2. **Reconnaissance** – Gathered information about the target environment with no prior knowledge (black-box).
3. **Scanning & Enumeration** – Used Nmap and related tools to identify live hosts, open ports, services, and potential vulnerabilities.
4. **Exploitation** – Attempted to exploit identified weaknesses to gain initial access.
5. **Post-Exploitation** – Escalated privileges, pivoted through the internal network, and demonstrated impact.
6. **Reporting** – Documented all findings, severity ratings, evidence, and actionable remediation recommendations in a client-ready report.

## Deliverables

- 📄 **[Full Penetration Test Report (PDF)](./report/Rekall_Penetration_Test_Report.pdf)** – Complete client-ready deliverable
- 📊 **[Executive Summary](./docs/executive-summary.md)** – Non-technical overview for leadership
- 🔍 **[Technical Findings](./docs/technical-findings.md)** – Detailed findings with severity ratings
- ✅ **[Remediation Plan](./docs/remediation-plan.md)** – Prioritized fix recommendations

## Key Takeaways

- Practiced writing for two audiences in a single deliverable: executives who need the risk picture, and sysadmins who need step-by-step fix instructions.
- Learned the structure of a professional penetration test report (confidentiality statement, document control, scope, findings, recommendations).
- Reinforced the importance of evidence capture — every finding needs a screenshot, command output, or proof of exploit.

## Resume-Ready Bullet

Conducted a full-scope external and internal penetration test against a simulated corporate environment, identifying and exploiting system-level vulnerabilities and delivering a client-ready report with prioritized remediation guidance using industry-accepted testing methodology.

---

*This project was completed as part of my cybersecurity bootcamp. All testing was performed in an isolated lab environment against authorized targets only.*
