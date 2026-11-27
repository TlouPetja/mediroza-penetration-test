# mediroza-penetration-test
# Mediroza General Hospital – Penetration Testing Lab

> **Training project:** WK4 Mediroza v1  
> **Assessment type:** Black-box web application penetration test  
> **Status:** Evidence collection / report finalisation

## Project overview
This repository documents an authorised training-lab security assessment of the Mediroza General Hospital web application. The work covered reconnaissance, web traffic inspection with Burp Suite, resource and access-control analysis, PDF document review, metadata inspection, and sensitive-data exposure analysis.

## Scope and ethics
- Test only the designated WK4 Mediroza v1 training target.
- Do not test real hospital systems or systems without written permission.
- Do not publish real patient information, credentials, session tokens, private keys, or unredacted sensitive records.
- Redact personal and confidential data from screenshots before committing them.
- Keep original evidence securely and publish only sanitised copies.

## Tools
- **Burp Suite** – intercepting and inspecting HTTP requests/responses and application behaviour.
- **Kali Linux** – assessment environment.
- **pdfinfo** – PDF document properties.
- **ExifTool** – document metadata inspection.

## Repository structure
```text
.
├── evidence/
│   ├── 01-reconnaissance/
│   ├── 02-burp-suite/
│   ├── 03-patient-report-access/
│   ├── 04-pdf-protection/
│   ├── 05-metadata/
│   └── 06-sensitive-data-exposure/
├── report/
│   └── Mediroza_General_Hospital_Penetration_Test_Report.pdf
└── notes/
```

Each evidence folder contains a placeholder file describing what to add. Replace placeholders with labelled, redacted screenshots and outputs.

## Findings tracked in the report
1. Access to confidential patient reports – provisional High.
2. Weak protection of PDF documents – provisional High.
3. Metadata exposure – provisional Medium.
4. Sensitive data exposure – provisional Critical; validate severity against actual evidence.

Severity ratings are provisional until each finding is supported by reproducible evidence and a documented impact assessment.

## Evidence naming convention
Use descriptive names, for example:
- `BURP-01-request-response-redacted.png`
- `PATIENT-01-access-proof-redacted.png`
- `PDF-01-protection-info.png`
- `PDF-01-authorised-recovery-proof.png`
- `META-01-pdfinfo.txt`
- `META-01-exiftool.txt`
- `DATA-01-exposure-proof-redacted.png`

## Evidence register
| ID | Evidence | Folder | Status |
|---|---|---|---|
| E01 | Reconnaissance screenshots / notes | `evidence/01-reconnaissance/` | To add |
| E02 | Burp Suite request/response captures | `evidence/02-burp-suite/` | To add |
| E03 | Three patient-report access proofs | `evidence/03-patient-report-access/` | To add |
| E04 | PDF protection and recovery evidence | `evidence/04-pdf-protection/` | To add |
| E05 | `pdfinfo` and ExifTool output | `evidence/05-metadata/` | To add |
| E06 | Redacted sensitive-data exposure proof | `evidence/06-sensitive-data-exposure/` | To add |

## Report
The current report PDF is stored in `report/`. Update it after inserting the actual evidence and confirming all findings, filenames, impacts and severity ratings.

## Suggested GitHub repository settings
- Suggested name: `mediroza-penetration-test`
- Suggested description: `WK4 Mediroza v1 authorised web application penetration testing lab and evidence portfolio`
- Recommended visibility: **Private while evidence is being reviewed**. If you later make it public, publish only sanitised screenshots and a report with all sensitive details removed.
