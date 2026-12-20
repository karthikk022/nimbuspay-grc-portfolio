# NimbusPay Technologies: Information Security Risk Assessment

A portfolio project: a full risk assessment for a **fictional** Indian fintech, following the ISO/IEC 27005 and NIST SP 800-30 approach, with controls mapped to ISO/IEC 27001:2022 Annex A.

**Company (fictional):** NimbusPay, Bengaluru, about 120 staff, UPI and merchant payments, hosted on AWS, regulated by RBI, handles card data (PCI DSS) and personal data (DPDP Act).

**Workbook:** `NimbusPay Risk Register` (sheets: Summary, Register, Assets, Method).

## 1. Scope and method
- **Scope:** production platform, corporate IT, third parties and compliance obligations.
- **Assets:** 13 assets rated 1-3 for Confidentiality, Integrity, Availability. Asset value = C + I + A (3-9), giving Low / Medium / High / Critical.
- **Risk scoring:** Likelihood (1-5) x Impact (1-5), on a 5x5 matrix. Impact is defined in rupees, regulatory and operational terms (see the Method sheet).
- **Levels:** Low 1-4, Medium 5-9, High 10-15, Critical 16-25, each with a required response time.
- **Inherent vs residual:** inherent = before planned treatment, residual = after the treatment plan works.
- **Appetite:** residual Medium or below is acceptable. High or Critical residual needs CEO sign-off.
- **Treatment options:** Mitigate, Transfer, Avoid, Accept.

## 2. Findings
| | Inherent | Residual |
|---|---|---|
| Critical | 2 | 0 |
| High | 9 | 0 |
| Medium | 8 | 13 |
| Low | 1 | 7 |

Average score falls from 11.4 to 5.4. All residual risks are within appetite.

**Top risks (inherent):**
1. R01 Phishing leads to account takeover (20, Critical)
2. R08 Cloud keys leaked from code repositories (16, Critical)
3. R02 Exposed KYC storage (15), R05 Application flaw exposes payment data (15), R09 RBI/PCI compliance failure (15), R20 Card numbers stored in logs (15)

## 3. Treatment roadmap
- **First 30 days (Critical):** rotate leaked keys and add secret scanning (R08); MFA for all staff and security keys for admins (R01).
- **By 90 days (High):** block public access and add config monitoring on S3 (R02); stop storing card numbers, tokenise and purge (R20); SAST/DAST in CI/CD (R05); compliance calendar and control mapping (R09).
- **By 6 months (Medium):** just-in-time production access, EDR on all laptops, central SIEM, vendor reviews, DPDP programme.
- **Transfer:** cyber insurance (R19). **Accept:** office Wi-Fi (R18), with low-cost hygiene.

## 4. Assumptions and limits
- Company, assets, scores and controls are invented for practice. Real assessments need interviews, evidence and asset owners to agree the ratings.
- Likelihood is judgement based; the rationale for each score is written in the Register so it can be challenged.
- Rupee bands in the impact scale are illustrative.

## 5. Interview talking points
- **"Walk me through your project":** scope, assets, method, top risks, treatment, residual result (2 minutes).
- **Why 5x5?** Enough granularity to rank risks, simple enough for management. Qualitative because we lack loss data.
- **Inherent vs residual?** Inherent is the exposure with no new controls; residual is what remains after treatment and must fit appetite.
- **Why Accept R18?** Score 4 (Low), no sensitive data on that network, production access separately protected, owner signs off.
- **Why Transfer R19?** Controls cannot remove financial exposure; insurance covers the rest.
- **Why Avoid R20?** Best control for card data is not holding it (PCI scope reduction).
- **How do you keep it current?** Review quarterly, after incidents and after major changes.
- **Be ready to change a score and explain it.** Change a likelihood in the Register and show the summary updating.

## 6. Next projects that build on this
Gap analysis against ISO 27001 Annex A, policy set, mock internal audit, and DPDP/ISO/SOC 2 control mapping.
