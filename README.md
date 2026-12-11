# Unified Cybersecurity Control Mapping & Gap Assessment Framework

A practical security engineering and governance repository aligning **NIST CSF 2.0**, **ISO/IEC 27001:2022**, **NIST SP 800-53 Rev 5**, and **CIS Controls v8** across **GRC**, **IAM**, and **SOC** operations—complete with a hands-on consulting gap assessment lab.

---

## 🎯 Project Overview

Modern security teams rarely operate under a single framework. This repository bridges strategic governance, audit readiness, and technical execution by mapping four core standards into one unified crosswalk and demonstrating how to apply it during a real-world security posture assessment.

* **NIST CSF 2.0 (Strategy):** Defines high-level cybersecurity outcomes across six core functions (*Govern, Identify, Protect, Detect, Respond, Recover*).
* **ISO/IEC 27001:2022 (Governance):** Establishes auditable Information Security Management System (ISMS) requirements and Annex A controls.
* **NIST SP 800-53 Rev 5 (Technical Spec):** Provides granular system hardening, identity, and operational security baselines.
* **CIS Controls v8 (Action Priority):** Orders technical safeguards into prioritized Implementation Groups (*IG1–IG3*) for phased remediation.

---

## 📂 Repository Structure

```text
├── README.md                          # Project overview, architecture & usage guide
├── control-mapping.csv                # Unified 5-column crosswalk (CSF, ISO, 800-53, CIS, Owner)
├── docs/
│   ├── ownership-matrix.md            # RACI matrix & audit artifacts across GRC, IAM, and SOC
│   └── gap-assessment-methodology.md  # 4-step workflow & 0–3 maturity scoring guide
└── labs/
    ├── payswift-consulting-lab.md     # Hands-on gap assessment scenario & deliverables
    └── submissions/                   # Pull Request submissions & gap reports
```

---

## ⚙️ How to Use This Repository

### 1. Explore the Unified Crosswalk (`control-mapping.csv`)
Open `control-mapping.csv` directly in GitHub to filter controls by **NIST CSF Function** or **Operational Ownership** (`GRC`, `IAM`, `SOC`). Use this crosswalk to map single technical implementations and audit artifacts across multiple compliance requirements simultaneously.

### 2. Review Operational Ownership (`docs/ownership-matrix.md`)
Reference the RACI matrix to understand how policy governance (**GRC**), identity & access enforcement (**IAM**), and continuous monitoring & incident response (**SOC**) collaborate on shared controls.

### 3. Execute a Gap Assessment (`docs/gap-assessment-methodology.md`)
Follow the 4-step assessment model (**Scope → Inspect → Score → Remediate**) to evaluate an organization's current state against target baselines using a **0–3 maturity scale** and build a risk-ranked **30 / 60 / 90-day remediation roadmap**.

### 4. Complete the Consulting Lab (`labs/payswift-consulting-lab.md`)
Test the methodology end-to-end using the **PaySwift Technologies** case study:
1. Fork this repository and create a new branch (`git checkout -b feature/yourname-gap-assessment`).
2. Complete the missing rows in `control-mapping.csv`.
3. Analyze PaySwift’s data sensitivity, documented policies, and operational gaps to produce a **Gap Assessment Report** inside `labs/submissions/`.
4. Open a Pull Request for review.

---

## 📚 Authoritative Standards Referenced

* [NIST Cybersecurity Framework (CSF) 2.0](https://nist.gov)
* [NIST SP 800-53 Rev 5 Control Catalog](https://nist.gov)
* [CIS Critical Security Controls v8](https://cisecurity.org)
* [ISO/IEC 27001:2022 Information Security Management](https://iso.org)
