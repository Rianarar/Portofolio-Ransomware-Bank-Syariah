# Alleged Breach of 1.5 TB Bank Syariah Indonesia (BSI) Data via LockBit 3.0 Ransomware: Digital Forensic Analysis, Cyber Law, and GRC Assessment (GRC Package v1.2)

An independent case-study analysis by the authors (**Group 7: Nurfajrian Abdurrohman [2023071045] & Rais Fadillah Hasani [2023071043]**) developed within an academic learning context (**INF517 Cybersecurity Law & Policy**, Informatics Study Program, Universitas Pembangunan Jaya).

## Disclaimer & Scope of Analysis

This repository and its accompanying manuscripts constitute an independent case-study analysis by the authors based on Open-Source Intelligence (OSINT) and Governance, Risk, and Compliance (GRC) frameworks using official statements, primary regulations, annual reports, and sanitized public reports within the authors' analytical scope—**without downloading, storing, or processing raw leaked personal data datasets (Zero-PII)**.

This work is not an official compliance audit, a law-enforcement investigation, or an official statement of Universitas Pembangunan Jaya, PT Bank Syariah Indonesia Tbk (BSI), or any mentioned regulator or institution. Findings regarding potential control gaps and recommendations are analytical and do not establish fault, legal liability, or regulatory non-compliance of any specific party without further internal verification. Standards and regulatory enforcement stages finalized after the May 2023 incident—including full enforcement of Indonesia's Personal Data Protection Law (UU No. 27/2022 post-October 2024 transition) and **NIST CSF 2.0** (published February 2024)—are applied strictly as **retrospective evaluation benchmarks**.

## Folder Structure

- `01_Evidence_Register`: Secondary OSINT evidence register, chain of custody (`chain_of_custody.csv`), Zero-PII synthetic log check.
- `02_Incident_Reconstruction`: Chronological public timeline (`timeline.csv`) and modeled ecosystem asset categories.
- `03_Stakeholder_Impact`: Observed impacts vs. conditional downstream risks, normative RACI matrix (`raci_matrix.csv`).
- `04_Legal_Regulatory`: In-force vs. transitional/retrospective legal norm inventory (`legal_norms.csv`).
- `05_Compliance_Controls`: Retrospective ISO/IEC 27001:2022 & NIST CSF 2.0 mapping (`compliance_mapping.csv`).
- `06_Risk_Register`: Risk-prioritized qualitative risk register (`risk_register.csv`, `Score = L x I`).
- `07_CAPA`: Feasibility- and proportionality-based CAPA roadmap (`capa_roadmap.csv`).
- `08_Executive_Advisory`: One-page risk-prioritized executive brief & crisis communication policy template.
- `09_Meta`: Zero-PII handling notice, methodology, primary source verification table.
- `10_Paper_and_Presentation`: Placeholders/notes for final `.docx` and `.pdf` deliverables.

## Integrity Verification

All CSV files are **UTF-8 (with BOM)** for direct use in Excel or Google Sheets. Verify package integrity via:

```bash
sha256sum -c SHA256SUMS.txt
```
