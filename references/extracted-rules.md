# Extracted Rules — NDA Review Checklist

## Generated from 2 training documents (20 annotation pairs)
**Documents:** 6a3b26a7 (Unilateral M&A NDA), 39634809 (Mutual SaaS NDA)  
**Reviewer Source:** 법무팀(자문) — all annotations  
**Rule Categories:** Definition, Scope, Period, Exceptions, Liability, Enforcement, Miscellaneous

---

## Rule 1: Confidential Information Definition Must Not Be Overly Broad

**Pattern:** Both documents define "confidential information" using language so broad that it could capture all information shared, or conversely too narrow (marking-only).

**Rule:**  
When reviewing the confidential information definition clause:
1. If defined broadly ("all forms including oral, written, electronic"), REDUCE to: information marked as "Confidential" or, if disclosed orally, information that a reasonable person would understand to be confidential at the time of disclosure.
2. If defined narrowly ("only written Confidential-labeled information"), ADD: oral disclosures are covered if confirmed in writing within 30 days of disclosure.
3. ALWAYS include a non-exhaustive list of examples: financial data, technical specifications, API specs, source code, business plans, pricing, customer lists, employee information.

**Priority:** HIGH  
**Applicable to:** Both unilateral and mutual NDAs

---

## Rule 2: Independently Developed Information Must Be Carved Out

**Pattern:** MISSING from BOTH documents. Neither NDA contains an "independently developed" exception to the confidential information definition.

**Rule:**  
ALWAYS ensure the exceptions clause includes "independently developed" information:
> "Information that the recipient can demonstrate was independently developed by the recipient without reference to or use of the discloser's confidential information."

If the drafter's side is the RECIPIENT, this is critical — their R&D teams may develop similar solutions in parallel.

**Priority:** HIGH  
**Applicable to:** ALL NDAs

---

## Rule 3: Confidentiality Period Should Align With Market Standards

**Pattern:** Both documents exceed market norms (Doc 1: 7 years; Doc 2: 5 years). Market standard for general confidential information is 2–5 years (3 years typical for M&A due diligence).

**Rule:**  
For the confidentiality survival period after agreement termination:
1. **General confidential information:** Cap at 3 years.
2. **Trade secrets / proprietary technology:** No time limit (survives indefinitely while the information remains a trade secret under applicable law).
3. If the counterparty insists on longer periods (5+ years), negotiate a tiered approach: shorter for general information, longer for highly sensitive categories.

**Priority:** HIGH  
**Applicable to:** ALL NDAs

---

## Rule 4: Permitted Recipients — Avoid Requiring Prior Written Consent for Professionals

**Pattern:** Doc 1 requires "prior written consent" before sharing with employees and advisors (accounting, legal, technical). This creates practical friction.

**Rule:**  
When reviewing permitted recipients clauses:
1. ALLOW sharing with employees, affiliates, and professional advisors WHO ARE BOUND by equivalent confidentiality obligations.
2. STRIKE "prior written consent" for accountants, lawyers, and technical advisors — these professionals are routinely engaged.
3. Keep "prior written consent" for any third party outside the recipient's organization (e.g., potential co-investors).
4. Retain the "responsible for breach by affiliates/advisors" back-to-back liability clause.

**Priority:** MEDIUM  
**Applicable to:** ALL NDAs

---

## Rule 5: Liability Must Have a Cap

**Pattern:** COMPLETELY ABSENT from BOTH documents. Both expose the recipient to unlimited direct, indirect, and consequential damages.

**Rule:**  
ALWAYS include a liability cap:
1. Cap liability to **direct damages only** — exclude indirect, consequential, punitive, and lost-profit damages.
2. Cap amount at the **greater of**: (a) a fixed amount (e.g., KRW 1,000,000,000 / USD 100,000), or (b) the total value of the contemplated transaction or fees paid in the preceding 12 months.
3. **Carve-out:** Do NOT cap liability for (a) willful misconduct, (b) breach of confidentiality, (c) IP infringement, or (d) indemnification obligations for third-party claims.

**Priority:** HIGH  
**Applicable to:** ALL NDAs

---

## Rule 6: Non-Solicitation Period Must Be Reasonable

**Pattern:** Doc 1 imposes a 24-month non-solicitation of employees — excessive and potentially unenforceable under Korean labor and competition law.

**Rule:**  
If a non-solicitation clause is included:
1. Cap at **12 months** (not 24 months).
2. LIMIT the scope to employees **made known to the soliciting party through this agreement** (not all employees of the discloser).
3. Exclude from prohibition: general job postings, unsolicited applications, and hiring through public recruitment channels.
4. Consider whether the clause is even necessary — bare NDAs often don't need it.

**Priority:** HIGH  
**Applicable to:** NDAs with non-solicitation clauses

---

## Rule 7: Destruction Confirmation Certificate Required

**Pattern:** Doc 1 has no destruction certificate requirement. Doc 2 has a written confirmation but no deadline or format.

**Rule:**  
ALWAYS include a destruction confirmation mechanism:
1. Within **30 days** of termination or request, the receiving party must provide a **written destruction certificate** signed by an executive officer.
2. The certificate must confirm: (a) all confidential information returned or destroyed, (b) all copies (including electronic backups) deleted or returned, (c) any archival copies retained only for compliance purposes.
3. Retain one archival copy only as required by law/regulation (subject to ongoing confidentiality obligations).

**Priority:** MEDIUM  
**Applicable to:** ALL NDAs

---

## Rule 8: Governing Law and Jurisdiction Must Be Neutral

**Pattern:** BOTH documents have governing law favoring the opposing party (Delaware in Doc 1, California in Doc 2). This creates significant cost and strategic disadvantage for Korean parties.

**Rule:**  
When reviewing governing law and jurisdiction:
1. **First choice:** Apply **Korean law** with **Seoul Central District Court** (or appropriate Korean court) as exclusive jurisdiction.
2. **If counterparty insists on foreign law:** Push for **Singapore International Arbitration Centre (SIAC)** arbitration as a neutral forum.
3. **Avoid:** Any other US state law or jurisdiction that creates significant cost asymmetry (e.g., Delaware Chancery Court, California Superior Court).
4. If international arbitration is required, specify: SIAC (Singapore), ICC (Paris), or HKIAC (Hong Kong) — avoid local court litigation in foreign jurisdictions.

**Priority:** HIGH  
**Applicable to:** ALL NDAs

---

## Rule 9: Notice Mechanism Must Be Clear and Practicable

**Pattern:** Doc 1 has NO notice clause. Doc 2 allows email but requires "receipt confirmation reply" — impractical and creates ambiguity about when notice is effective.

**Rule:**  
ALWAYS include a clear notice provision:
1. Permitted methods: **written mail** (with tracking) AND **email**.
2. **Deemed receipt for email:** Noted on the date sent, unless a bounce-back or automatic reply is received. If bounced, send by written mail.
3. **Deemed receipt for mail:** 5 business days after mailing.
4. Specify the authorized contact persons/addresses for both parties.
5. Notice is NOT conditional on the recipient's affirmative reply (reject "receipt confirmation required" language).

**Priority:** MEDIUM  
**Applicable to:** ALL NDAs

---

## Rule 10: Purpose Must Be Narrowly Defined

**Pattern:** Doc 2 uses "any business discussion" — overly broad. Allows downstream use of confidential information beyond the stated purpose.

**Rule:**  
ALWAYS ensure the purpose clause:
1. **Specifically names** the transaction or business discussion (e.g., "evaluation of API integration cooperation between Parties A and B").
2. Does NOT include broad phrases like "any business discussion" or "future collaboration."
3. If the purpose is evaluation of a potential transaction, include: "including but not limited to due diligence, valuation analysis, and integration planning."
4. Prohibit using confidential information for competitive purposes or to evaluate competing opportunities.

**Priority:** MEDIUM  
**Applicable to:** ALL NDAs

---

## Rule 11: Residuals Clause Must Be Explicit

**Pattern:** Doc 2 has a residual clause that says "nothing is specified," creating ambiguity. Doc 1 has no mention of residuals.

**Rule:**  
ALWAYS include an explicit residuals clause:
1. **Recommended position (for recipient):** "This Agreement does not restrict the use of general knowledge, skills, and experience retained in the unaided memory of the recipient's employees."
2. **OR (pro-discloser position):** "Residuals are NOT permitted. All confidential information, including information absorbed by employees, must be treated as confidential."
3. Clarify that "residuals" excludes specific project data, trade secrets, and source code.

**Priority:** MEDIUM  
**Applicable to:** Technical/IT/SaaS NDAs

---

## Rule 12: Mutual NDA — Assess Information Flow Imbalance

**Pattern:** Doc 2 uses "Mutual" but SaaS integration typically involves the vendor disclosing far more than the client.

**Rule:**  
When reviewing a Mutual NDA:
1. **Map information flow:** Which party will share more confidential information?
2. **If imbalance is expected:** Consider converting to a **unilateral NDA** where the information-rich party is the "Discloser" and the recipient's obligations are the focus.
3. **If mutual is required:** Ensure both sides' obligations are **symmetrically balanced** (same period, same exceptions, same liability cap).
4. Add a clause: "Nothing in this Agreement requires either Party to disclose any specific information."

**Priority:** MEDIUM  
**Applicable to:** Mutual NDAs only

---

## Rule 13: No-Binding / No-Obligation Clause Required

**Pattern:** Doc 1 does NOT state that the NDA does not obligate either party to enter into a transaction. This creates risk of specific performance claims.

**Rule:**  
ALWAYS include a no-binding clause:
> "This Agreement does not create any obligation for either Party to enter into any transaction, and either Party may terminate discussions at any time without liability."

Additionally consider:
- No exclusive/negotiation rights created by the NDA.
- No commitment to proceed with the transaction.
- No duty to continue discussions (unless a separate term sheet is signed).

**Priority:** HIGH  
**Applicable to:** ALL NDAs for potential transactions

---

## Rule 14: Change of Control Provision Required

**Pattern:** Doc 2 has a no-assignment clause but no Change of Control provision. If the counterparty is acquired, the NDA's successor obligations may be unclear.

**Rule:**  
When reviewing assignment provisions:
1. Standard no-assignment is acceptable: "Neither Party may assign this Agreement without the other's prior written consent."
2. **BUT** add: "Notwithstanding the foregoing, this Agreement may be assigned without consent in connection with a merger, acquisition, or sale of all or substantially all assets, PROVIDED that the successor entity agrees in writing to be bound by this Agreement."
3. Consider: "Upon a Change of Control of either Party, the non-affected Party has the right to terminate this Agreement upon 30 days' written notice."

**Priority:** LOW  
**Applicable to:** ALL NDAs (especially M&A contexts)

---

## Rule 15: Korean Business Context — Oral Disclosures Are Common

**Pattern:** Doc 2's "writing-only" definition clashes with Korean business practice where many confidential disclosures happen orally.

**Rule:**  
For NDAs involving Korean counterparties or Korean market transactions:
1. NEVER accept a "written marking only" definition without an oral disclosure fallback.
2. Always require: "Oral disclosures are covered if (a) identified as confidential at the time of disclosure, and (b) confirmed in writing within 30 days."
3. Consider bilingual (Korean/English) execution — the Korean version should be controlling in Korean courts.

**Priority:** HIGH (for Korean-context NDAs)  
**Applicable to:** NDAs involving Korean parties

---

## Quick Review Checklist (Summary)

| # | Check | Expected |
|---|-------|----------|
| 1 | Confidential info definition | Not too broad, not too narrow; examples listed |
| 2 | Independently developed exception | PRESENT in all NDAs |
| 3 | Confidentiality period | 3 years general; indefinite for trade secrets |
| 4 | Permitted recipients | Advisors on condition of equivalent NDA; no prior consent required |
| 5 | Liability cap | Direct damages only; fixed amount or deal value |
| 6 | Non-solicitation | 12 months max; limited to known employees |
| 7 | Destruction certificate | Executive-signed within 30 days |
| 8 | Governing law | Korean law or neutral arbitration (SIAC) |
| 9 | Notice mechanism | Email + mail; deemed receipt rules; no reply required |
| 10 | Purpose limitation | Specific, not "any business discussion" |
| 11 | Residuals clause | Explicitly permitted or prohibited |
| 12 | Mutual NDA assessment | Verify symmetry; consider unilateral if imbalanced |
| 13 | No-binding clause | PRESENT — no transaction obligation |
| 14 | Change of control | Successor bound; termination right on CoC |
| 15 | Korean context | Oral disclosure fallback; bilingual execution |
