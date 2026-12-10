# Security Control Mapping: NIST CSF 2.0, ISO/IEC 27001:2022 & NIST SP 800-53 Rev 5

A unified control crosswalk and operational mapping connecting strategic cybersecurity outcomes, international ISMS governance, and technical engineering baselines across **GRC**, **IAM**, and **SOC** functions.

---

## 🎯 Purpose & Architecture

This repository bridges governance requirements and technical execution by aligning three foundational standards:

* **NIST CSF 2.0 (Strategic Outcomes):** Defines high-level cybersecurity posture and risk outcomes across six core functions (*Govern, Identify, Protect, Detect, Respond, Recover*).
* **ISO/IEC 27001:2022 (Governance & ISMS):** Establishes the auditable management system requirements and Annex A controls required for certification.
* **NIST SP 800-53 Rev 5 (Technical Baselines):** Provides granular, prescriptive security and privacy controls for system hardening, identity enforcement, and security operations.

---

## 📂 Repository Structure

* **`01-framework-foundations/`** – Architectural comparisons and scope boundaries between management systems (ISO 27001) and technical control catalogs (NIST 800-53).
* **`02-operational-ownership/`** – Control ownership matrices defining day-to-day execution and evidence generation across **GRC**, **IAM**, and **SOC** teams.
* **`03-control-crosswalk/`** – Searchable `master-crosswalk.csv` aligning control IDs, implementation requirements, and operational workflows.
* **`04-implementation-deep-dives/`** – Control-specific technical mappings (e.g., MFA enforcement, SIEM logging, incident containment) translated into audit-ready artifacts.

---

## ⚙️ Using the Crosswalk

1. **Filter by Domain or Owner:** Open `03-control-crosswalk/master-crosswalk.csv` and filter by functional team (`GRC`, `IAM`, or `SOC`) or security domain to isolate relevant control baselines.
2. **Harmonize Audit Evidence:** Use the mapped control IDs to satisfy overlapping ISO 27001 surveillance audits and NIST-aligned risk assessments with a single set of operational artifacts.
3. **Contribute Updates:** Submit a Pull Request to propose new control mappings, update control enhancements, or refine operational workflows.

---

## 📚 Authoritative References

* [NIST CSF 2.0 Core & Quick-Start Guides](https://nist.gov)
* [NIST Cybersecurity and Privacy Reference Tool (CPRT)](https://nist.gov)
* [NIST SP 800-53 Rev 5 Control Catalog](https://nist.gov)
