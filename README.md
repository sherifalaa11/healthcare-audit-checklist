# Healthcare Cybersecurity Audit Checklist (BINF 711 Project)

An interactive audit checklist for a **multi-site hospital group**. It has **44 items in 7 functional domains**, and every item cites the **HIPAA Security Rule**, **NIST CSF 2.0** and **ISO/IEC 27001:2022**.

It is one file (`index.html`), with no installation and no server.

---

## 1. Put it online (GitHub Pages, about 5 minutes)

1. Go to github.com → **New repository** → name it `healthcare-audit-checklist` → make it **Public** → Create.
2. Click **Add file → Upload files** → drag in `index.html` and this `README.md` → **Commit changes**.
3. Go to **Settings → Pages** → under *Source*, choose **Deploy from a branch** → Branch: `main`, folder `/ (root)` → **Save**.
4. Wait 1–2 minutes. Your link is `https://<your-username>.github.io/healthcare-audit-checklist/`

> ⚠️ The project gets **zero** if it is not accessible online at grading. Open the link on a phone the day before, to check that it works.

---

## 2. What is in the checklist

| Domain | Items | Main topics |
|---|---|---|
| 🏛️ Governance & Risk Management | GOV-01 … 06 | Risk analysis, risk plan, security officer, policies, training, evaluation |
| 🔑 Access Control & Identity Management | IAM-01 … 08 | Unique IDs, MFA, least privilege, leavers, break-glass, auto-logoff, admins, physical access |
| 🌐 Network & Infrastructure Security | NET-01 … 06 | Segmentation, firewalls, Wi-Fi, remote access, SIEM, EHR snooping |
| 🖥️ Asset & Vulnerability Management | AVM-01 … 08 | Inventory, criticality, patching, scanning, legacy devices, EDR, baselines, disposal |
| 🔒 Data Protection & Encryption | DPE-01 … 05 | Encryption at rest and in transit, integrity, DLP, backups |
| 🚨 Incident Response & Business Continuity | IRC-01 … 06 | IR plan, breach notification, exercises, DR, downtime, containment |
| 🤝 Vendor & Supply Chain Risk | VSC-01 … 05 | BAAs, vendor risk, monitoring, vendor incidents, cloud |

Each item has the fields from the project template: **TL;DR, Section, Standard & Control, Audit Question, Associated Action Items, Risk/Severity, Urgency, Justification**, plus a **Responsible owner**.

### Bonus features (interactive, 2.5%)
- Items **disappear when marked Compliant** (the "Hide completed" toggle).
- **Hover** over a standard chip to see a quick explanation; **click** it for a pop-up with a link to the **exact paragraph** of the official text.
- Live progress bar, search and filters.
- **Priority Report** tab: unresolved action items ordered by urgency, then severity, with **Print / Save as PDF** and **CSV** export.
- Answers save automatically in the browser. Use **↺ Reset** before the grading session.

---

## 3. Suggested split for 4 students (11 items each)

| Student | Items | Count |
|---|---|---|
| Student 1 | GOV-01…06, VSC-01…05 | 11 |
| Student 2 | IAM-01…08, AVM-08, NET-03, NET-06 | 11 |
| Student 3 | AVM-01…07, NET-01, NET-02, NET-04, NET-05 | 11 |
| Student 4 | DPE-01…05, IRC-01…06 | 11 |

Each student asks the questions for their own items during the session and must be able to explain them.

---

## 4. How to run the 15–20 minute session

1. **Intro (1 min):** "We are independent consultants auditing your hospital group against HIPAA, NIST CSF 2.0 and ISO 27001. We'll go domain by domain."
2. **For each item:** read the *audit question* → listen → ask for **evidence** (use the action items) → tick what they prove → agree on Compliant, Partial or Not compliant.
3. **If they ask "where does that come from?":** click the standard chip → **Open official text**.
4. **Finish (2 min):** open the **Priority Report** tab → walk through the Immediate items first → "This is your roadmap for your next strategy meeting."

---

## 5. Key ideas to understand (the TA will probe these)

- **ePHI** = electronic Protected Health Information: any patient health data in electronic form.
- **Covered entity** = the hospital. **Business associate** = a vendor that handles ePHI for the hospital (cloud, billing, EHR vendor). They must sign a **BAA**.
- **HIPAA Security Rule structure:**
  §164.308 = **Administrative** safeguards (risk analysis, training, incident response, contingency)
  §164.310 = **Physical** safeguards (facility, workstation, devices and media)
  §164.312 = **Technical** safeguards (access control, audit, integrity, authentication, transmission)
  §164.316 = Policies and documentation (keep for **6 years**)
- **Required vs Addressable:** "Addressable" is **not optional**. You must implement it if reasonable; if not, you must document why and use an equivalent alternative (§164.306(d)(3)).
- **Breach notification:** patients within **60 days** of discovery (§164.404). 500+ people → also notify HHS and the media at the same time.
- **Encryption safe harbor:** if lost data was properly encrypted, it is not "unsecured PHI", so no breach notification is needed. That is why DPE-01 is rated High.
- **NIST CSF 2.0** has 6 functions: **Govern, Identify, Protect, Detect, Respond, Recover**. IDs look like `PR.AA-03` (Function.Category-Number). GOVERN is new in version 2.0.
- **ISO 27001:2022 Annex A** has 93 controls in 4 themes: **5 = Organizational, 6 = People, 7 = Physical, 8 = Technological**.
- **Why healthcare is high-risk:** medical records sell for a high price, hospitals can't tolerate downtime (so they're more likely to pay ransoms), and they run many old medical devices.
- **Current status:** HHS proposed an update to the HIPAA Security Rule (Jan 2025), but it is **not final**, and the target is now July 2027. We audit against the rule in force.

### Prioritization logic
Report order = **Urgency** (Immediate → 1–2 weeks → 1–3 months → 3–6 months), then **Severity** (High → Low). The 3 Immediate items (MFA, exposed remote access, backups) are the most common ransomware entry and impact points.

---

## 6. Sources
- HIPAA Security Rule, 45 CFR Part 164 Subpart C: https://www.ecfr.gov/current/title-45/subtitle-A/subchapter-C/part-164/subpart-C
- HIPAA Breach Notification Rule, Subpart D: https://www.ecfr.gov/current/title-45/subtitle-A/subchapter-C/part-164/subpart-D
- HHS Security Rule overview: https://www.hhs.gov/hipaa/for-professionals/security/index.html
- NIST Cybersecurity Framework 2.0 (CSWP 29): https://nvlpubs.nist.gov/nistpubs/CSWP/NIST.CSWP.29.pdf
- ISO/IEC 27001:2022: https://www.iso.org/standard/27001
