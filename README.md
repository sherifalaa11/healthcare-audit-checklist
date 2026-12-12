# Healthcare Cybersecurity Audit Checklist

BINF 711 course project, Winter 2026.

Our client is a hospital group. We act as independent security consultants and use this checklist to audit how well the hospital protects patient data. During the audit we ask the questions, check the evidence, mark each item, and finish with a prioritized list of what still needs fixing.

**Live checklist:** open `index.html`, or use the GitHub Pages link for this repo.

## What's inside

40 checklist items in 7 domains:

| Domain | Items |
|---|---|
| Governance & Risk Management | GOV-01 to GOV-06 |
| Access Control & Identity Management | IAM-01 to IAM-08 |
| Network & Infrastructure Security | NET-01 to NET-04 |
| Asset & Vulnerability Management | AVM-01 to AVM-07 |
| Data Protection & Encryption | DPE-01 to DPE-05 |
| Incident Response & Business Continuity | IRC-01 to IRC-06 |
| Vendor & Supply Chain Risk | VSC-01 to VSC-04 |

Each item has:
- a short summary (TL;DR)
- the section (domain)
- the standards and controls it is based on
- the audit question we ask
- action items to check or improve compliance
- a risk rating (High, Medium or Low)
- an urgency, meaning how soon it should be fixed
- a justification
- the person or team responsible

## Standards

- **HIPAA Security Rule**, 45 CFR Part 164 Subpart C, plus the Breach Notification Rule (Subpart D)
- **NIST Cybersecurity Framework 2.0**
- **ISO/IEC 27001:2022** (clauses 6.1.2 and 6.1.3, and Annex A controls)

Click any standard on an item to read what it requires and open the official text.

## How to use it

1. Go through the **Checklist** tab and ask the client each question.
2. Tick the action items the client can prove are in place.
3. Mark each item as **Compliant**, **Partial**, **Not compliant** or **N/A**. Compliant items are hidden when "Hide completed" is ticked.
4. Open the **Priority Report** tab to see all open action items, sorted by urgency and then risk. You can print it as a PDF or download it as a CSV file.

Answers are saved in your browser. Press **Reset** to start a new audit.

## Sources

- HIPAA Security Rule: https://www.ecfr.gov/current/title-45/subtitle-A/subchapter-C/part-164/subpart-C
- HIPAA Breach Notification Rule: https://www.ecfr.gov/current/title-45/subtitle-A/subchapter-C/part-164/subpart-D
- HHS Security Rule overview: https://www.hhs.gov/hipaa/for-professionals/security/index.html
- NIST CSF 2.0: https://nvlpubs.nist.gov/nistpubs/CSWP/NIST.CSWP.29.pdf
- ISO/IEC 27001:2022: https://www.iso.org/standard/27001
