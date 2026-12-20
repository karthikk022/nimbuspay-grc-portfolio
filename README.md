# NimbusPay GRC Portfolio

A complete governance, risk and compliance (GRC) programme for a **fictional** Indian fintech, built as a fresher portfolio. One company, four connected projects: assess risk, find control gaps, write policies, then audit them.

**Company (fictional):** NimbusPay, Bengaluru, about 120 staff, UPI and merchant payments on AWS. Subject to RBI requirements, PCI DSS and India's DPDP Act.

## How the projects connect

| # | Project | Question it answers | Main output |
|---|---|---|---|
| 1 | [Risk assessment](01-risk-assessment/) | What could go wrong, and how bad? | 20 risks, 5x5 scoring, treatment plans |
| 2 | [ISO 27001 gap analysis](02-gap-analysis/) | Which of the 93 Annex A controls are missing? | Control status, priorities, 48% implementation score |
| 3 | [Security policy set](03-policies/) | What rules close the biggest gaps? | 4 policies (incident response, access, acceptable use, backup and continuity) |
| 4 | [Internal audit](04-internal-audit/) | Are the policies actually followed? | 24 tests, 9 findings, audit opinion |

Risk IDs (R01-R20) and control numbers (for example 5.24, 8.5) are used in every project, so each can be traced to the others.

## Headline results
- 20 risks: 2 Critical and 9 High before treatment; none above Medium after the planned treatments. Average score 11.4 down to 5.4.
- Gap analysis: 19 controls implemented, 50 partial, 22 missing, 2 not applicable. 17 High priority gaps.
- Audit: 10 of 24 tests passed; 1 Critical and 5 High findings. Overall opinion: partially effective.

## Repository layout
```
01-risk-assessment/   risk register (.xlsx) + README
02-gap-analysis/      Annex A gap analysis (.xlsx)
03-policies/          policy set (.docx or .pdf)
04-internal-audit/    audit workbook (.xlsx)
README.md             this file
```

## Frameworks and standards used
ISO/IEC 27001:2022 (Annex A), ISO/IEC 27005 and NIST SP 800-30 (risk method), PCI DSS, RBI payment security expectations, DPDP Act 2023, CERT-In incident reporting directions.

## Important note
NimbusPay, its assets, scores, evidence and findings are invented for learning. Nothing here describes a real organisation.


