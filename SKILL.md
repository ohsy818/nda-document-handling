---
name: nda-document-handling
description: >
  NDA (Non-Disclosure Agreement) 문서 검토 및 분석 스킬. NDA 초안 검토, 문제 조항 식별,
  시장 기준 대비 수정 제안, 양자/的单자 NDA 전략 판단을 도와준다. 사용자가 "NDA 검토해줘",
  "비밀유지계약서 확인해", "NDA 초안 피드백", "밀락 계약서 분석" 등 NDA 관련 작업을 요청할 때
  반드시 사용한다. NDA 문서를 다룰 때 이 스킬을 생략하지 마라 — 특히 조항별 위험도 평가,
  시장 기준(3년 비밀유지 기간, 직접損害만 한도, 한국 법률 적용 등) 비교, 누락 조항 확인은
  이 스킬의 핵심 역량이다.
---

# NDA Document Handling

NDA(Non-Disclosure Agreement) 문서의 검토, 분석, 수정 제안 워크플로우.
2건의 실제 NDA 문서(单方 M&A NDA + 相互 SaaS NDA)의 법무팀 주석 20개를 학습한
15개의 규칙을 기반으로 객관적인 검토를 수행한다.

<!-- SLOW_UPDATE_START -->
## Extracted Rules — Quick Checklist

15 rules extracted from reference documents. Reference `<skill-root>/references/extracted-rules.md` for full details.

| # | Check | Market Standard |
|---|-------|-----------------|
| 1 | Confidential info definition | Not too broad/narrow; examples listed |
| 2 | Independently developed exception | **ALWAYS PRESENT** |
| 3 | Confidentiality period | 3 years general; indefinite for trade secrets |
| 4 | Permitted recipients | Advisors on equivalent NDA; no prior consent |
| 5 | Liability cap | Direct damages only; fixed or deal value |
| 6 | Non-solicitation | 12 months max; known employees only |
| 7 | Destruction certificate | Executive-signed within 30 days |
| 8 | Governing law | Korean law or SIAC/ICC arbitration |
| 9 | Notice mechanism | Email+mail; deemed receipt; no reply required |
| 10 | Purpose limitation | Specific purpose, not "any business" |
| 11 | Residuals clause | Explicitly permitted or prohibited |
| 12 | Mutual NDA balance | Symmetric; consider unilateral if imbalanced |
| 13 | No-binding clause | **ALWAYS PRESENT** |
| 14 | Change of control | Successor bound; termination right |
| 15 | Korean context | Oral disclosure fallback; bilingual option |
<!-- SLOW_UPDATE_END -->

## Workflow

### Step 1 — Classify the NDA

1. **Type**: Unilateral (单方) or Mutual (相互)?
2. **Purpose**: M&A due diligence, technical cooperation, general business?
3. **Jurisdiction context**: Korean party involved? US/EU counterparty?

### Step 2 — Run the 15-Point Checklist

Read `/Users/soon/ws/process-gpt-skill-creator-agent/workspace/436e506d-a7a3-4600-90b9-136900c979da/references/extracted-rules.md` for full rule details. For each rule:

1. Check if the clause exists in the document
2. Compare against the market standard
3. Assign severity: **HIGH** / **MEDIUM** / **LOW**

### Step 3 — Identify Missing Critical Clauses

The following 3 items are **universally missing** across both training documents and are critical risks:

- **Independently Developed Exception** (Rule 2) — Always add
- **Liability Cap** (Rule 5) — Always add
- **No-Binding Clause** (Rule 13) — Always add

### Step 4 — Generate Review Report

Produce a structured review report with this format:

```
# NDA Review Report

## Document Classification
- Type: [Unilateral / Mutual]
- Purpose: [specific purpose stated]
- Parties: [Party A ↔ Party B]

## Summary
[Overall assessment: X HIGH, Y MEDIUM, Z LOW severity items]

## Findings by Rule

### Rule 1: [Rule Name]
- **Status**: [Present / Partially Present / Missing]
- **Severity**: HIGH / MEDIUM / LOW
- **Current Text**: [quote or summarize relevant clause]
- **Issue**: [what's wrong]
- **Recommendation**: [specific revision]

[... repeat for all 15 rules ...]

## Top 3 Priority Actions
1. [Highest risk item]
2. [Second highest]
3. [Third highest]

## Counterparty Strategy Notes
- [Mutual vs unilateral recommendation if applicable]
- [Governing law negotiation tips]
- [Korean-context considerations if applicable]
```

### Step 5 — Provide Negotiation Guidance

For each HIGH severity item, suggest:
- **Position**: Your recommended stance
- **Fallback**: Acceptable compromise
- **Language**: Suggested clause text (in the appropriate language)

## Context-Specific Advice

### Korean-Party NDAs
When Korean parties are involved, apply Rule 15 (Korean context):
- Oral disclosures are common — require 30-day written confirmation fallback
- Korean law + Seoul Central District Court is the preferred baseline
- Consider bilingual execution with Korean controlling in Korean courts
- Reject "receipt confirmation reply" as a notice condition

### US-Counterparty NDAs
When US counterparties (especially CA, DE, NY) draft the NDA:
- Governing law will likely favor their state — push for SIAC arbitration as neutral
- Liability caps and independently developed exceptions are US-negotiated standards
- California/ Delaware law clauses are common — always flag for renegotiation

### Technical/SaaS NDAs
When the NDA involves APIs, source code, or technical integration:
- Residuals clause (Rule 11) is critical — engineers retain general knowledge
- Confidential info definition must cover technical specs, API docs, data schemas
- Consider trade secret carve-outs for proprietary technology

## Reference Files

- **Rules**: `/Users/soon/ws/process-gpt-skill-creator-agent/workspace/436e506d-a7a3-4600-90b9-136900c979da/references/extracted-rules.md` — full 15-rule checklist
- **Knowledge Base**: `/Users/soon/ws/process-gpt-skill-creator-agent/workspace/436e506d-a7a3-4600-90b9-136900c979da/references/knowledge.md` — cross-document analysis from training documents
