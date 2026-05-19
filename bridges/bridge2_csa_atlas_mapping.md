# Bridge #2: CSA AICM Threat Categories ↔ MITRE ATLAS Techniques

> **Purpose:** Maps CSA AICM's 9 threat categories to MITRE ATLAS techniques through OWASP LLM Top 10 as intermediary.
> **Status:** R2R-derived analysis. Two-hop chain: CSA → OWASP (R2R Bridge #1) → ATLAS (OWASP first-party refs).
> **Created:** May 19, 2026
> **Depends on:** Bridge #1 (CSA ↔ OWASP), OWASP Related Frameworks sections
> **Related:** FAF-062, FAF-071-074

---

## ⚠️ Important Disclaimer

**This mapping is a two-hop chain combining R2R-derived analysis (Bridge #1) with OWASP first-party references.**

- The CSA → OWASP leg is R2R-derived (see Bridge #1 disclaimer).
- The OWASP → ATLAS leg is first-party (authored by OWASP in each risk file).
- The end-to-end CSA → ATLAS connection is therefore R2R-derived and inherits Bridge #1's confidence level.
- 3 of 10 OWASP risks (LLM05, LLM06, LLM08) have NO ATLAS references — this is a structural gap, not a parsing miss.
- **Validate for your organization's context before making compliance decisions.**

---

## Chain Logic

```
CSA AICM Threat Category
    → (Bridge #1, R2R-derived) →
OWASP LLM Risk
    → (OWASP first-party, Related Frameworks section) →
MITRE ATLAS Technique
```

Each edge in the final mapping carries the confidence of its weakest link.

---

## Full Mapping Table

| CSA Threat | → OWASP Risk (via Bridge #1) | Match Type | → ATLAS Techniques (OWASP first-party) | ATLAS Count |
|-----------|---------------------------|-----------|---------------------------------------|-------------|
| Model manipulation | LLM01: Prompt Injection | Partial (CSA subsumes) | AML.T0051.000 (Direct PI), AML.T0051.001 (Indirect PI), AML.T0054 (Jailbreak) | 3 |
| Data poisoning | LLM04: Data and Model Poisoning | Direct | AML.T0018 (Backdoor ML Model / Poison Training Data) | 1 |
| Sensitive data disclosure | LLM02: Sensitive Info Disclosure | Direct | AML.T0024.000, AML.T0024.001, AML.T0024.002 (Exfiltration variants) | 3 |
| Sensitive data disclosure | LLM07: System Prompt Leakage | Partial (CSA subsumes) | AML.T0051.000 (Direct Prompt Injection) | 1 |
| Insecure supply chain | LLM03: Supply Chain | Direct | AML.T0010 (ML Supply Chain Compromise) | 1 |
| Insecure apps/plugins | LLM06: Excessive Agency | Partial | **— none —** (OWASP has no ATLAS ref for LLM06) | 0 |
| Insecure apps/plugins | LLM05: Improper Output Handling | Partial (CSA subsumes) | **— none —** (OWASP has no ATLAS ref for LLM05) | 0 |
| Denial of Service (DoS) | LLM10: Unbounded Consumption | Partial | AML.T0024, AML.T0029, AML.T0034, AML.T0025 (cost & extraction) | 4 |
| Model theft | LLM03 + LLM10 (split) | Partial (OWASP absorbed) | AML.T0010 + AML.T0024, AML.T0029, AML.T0034, AML.T0025 | 5 |
| Model/Service Failure | **— no OWASP equivalent —** | CSA-only | **— no path —** | 0 |
| Loss of governance/compliance | **— no OWASP equivalent —** | CSA-only | **— no path —** | 0 |

---

## Coverage Summary

| Metric | Value |
|--------|-------|
| CSA threats with ATLAS path | 7 of 9 (78%) |
| CSA threats with NO path | 2 of 9 (Model/Service Failure, Loss of governance) |
| Unique ATLAS techniques reachable | 10 (from 14 total references, some shared across OWASP risks) |
| OWASP risks with ATLAS refs | 7 of 10 |
| OWASP risks without ATLAS refs | 3 (LLM05, LLM06, LLM08) — all defensive design risks |

---

## Unique ATLAS Techniques Referenced

| ATLAS ID | Technique Name | Referenced by OWASP Risk(s) | Reachable from CSA Threat(s) |
|----------|---------------|---------------------------|----------------------------|
| AML.T0010 | ML Supply Chain Compromise | LLM03 | Insecure supply chain, Model theft |
| AML.T0018 | Backdoor ML Model / Poison Training Data | LLM04 | Data poisoning |
| AML.T0024 | Exfiltration via ML Inference API | LLM02, LLM10 | Sensitive data disclosure, DoS, Model theft |
| AML.T0024.000 | Exfiltration: 2D Binary Extraction | LLM02 | Sensitive data disclosure |
| AML.T0024.001 | Exfiltration: Side Channel Attack | LLM02 | Sensitive data disclosure |
| AML.T0024.002 | Exfiltration: Model Replication | LLM02 | Sensitive data disclosure |
| AML.T0025 | Exfiltration via Cyber Means | LLM10 | DoS, Model theft |
| AML.T0029 | Denial of ML Service | LLM10 | DoS, Model theft |
| AML.T0034 | Cost Harvesting | LLM10 | DoS, Model theft |
| AML.T0048 | Erode ML Model Integrity | LLM09 | (no CSA path — LLM09 is OWASP-only) |
| AML.T0048.002 | Societal Harm Dissemination | LLM09 | (no CSA path — LLM09 is OWASP-only) |
| AML.T0051.000 | LLM Prompt Injection: Direct | LLM01, LLM07 | Model manipulation, Sensitive data disclosure |
| AML.T0051.001 | LLM Prompt Injection: Indirect | LLM01 | Model manipulation |
| AML.T0054 | LLM Jailbreak | LLM01 | Model manipulation |

---

## Structural Gap Analysis

### Why 3 OWASP risks have no ATLAS coverage

LLM05 (Improper Output Handling), LLM06 (Excessive Agency), and LLM08 (Vector/Embedding Weaknesses) are all **defensive design risks** — they describe what happens when an application mishandles LLM output, grants too much autonomy, or fails to secure its RAG pipeline. 

ATLAS is an **attacker-perspective taxonomy** — it describes adversarial techniques (how attackers act), not application design failures (how developers build insecurely). The gap is structural and real:

- ATLAS answers: "How does an attacker compromise an AI system?"
- OWASP LLM05/06/08 answer: "How does a developer build an insecure AI application?"

These are different questions. Don't force a mapping where none exists.

### Options for closing the gap (future work)
1. **CWE references** — OWASP risk files include CWE (Common Weakness Enumeration) links in their Reference sections. These map to specific software weaknesses and could bridge to ATLAS through ATT&CK.
2. **Hand-authored R2R edges** — Domain expert analysis of which ATLAS techniques could exploit LLM05/06/08 weaknesses, even though OWASP didn't make the connection.
3. **Accept the gap** — Document it honestly. Not every framework pair needs 100% coverage.

Recommendation: Option 3 for POCv2. Surface the gap transparently. Pursue options 1-2 for MVP.

---

## Edge Summary (for graph loading)

### CSA → ATLAS edges (via OWASP chain, R2R-derived)

| From (CSA Threat) | To (ATLAS Technique) | Via (OWASP) | Chain Confidence |
|-------------------|---------------------|-------------|-----------------|
| Model manipulation | AML.T0051.000 | LLM01 | R2R-derived + OWASP first-party |
| Model manipulation | AML.T0051.001 | LLM01 | R2R-derived + OWASP first-party |
| Model manipulation | AML.T0054 | LLM01 | R2R-derived + OWASP first-party |
| Data poisoning | AML.T0018 | LLM04 | R2R-derived + OWASP first-party |
| Sensitive data disclosure | AML.T0024.000 | LLM02 | R2R-derived + OWASP first-party |
| Sensitive data disclosure | AML.T0024.001 | LLM02 | R2R-derived + OWASP first-party |
| Sensitive data disclosure | AML.T0024.002 | LLM02 | R2R-derived + OWASP first-party |
| Sensitive data disclosure | AML.T0051.000 | LLM07 | R2R-derived + OWASP first-party |
| Insecure supply chain | AML.T0010 | LLM03 | R2R-derived + OWASP first-party |
| Denial of Service | AML.T0024 | LLM10 | R2R-derived + OWASP first-party |
| Denial of Service | AML.T0029 | LLM10 | R2R-derived + OWASP first-party |
| Denial of Service | AML.T0034 | LLM10 | R2R-derived + OWASP first-party |
| Denial of Service | AML.T0025 | LLM10 | R2R-derived + OWASP first-party |
| Model theft | AML.T0010 | LLM03 | R2R-derived + OWASP first-party |
| Model theft | AML.T0024 | LLM10 | R2R-derived + OWASP first-party |
| Model theft | AML.T0029 | LLM10 | R2R-derived + OWASP first-party |
| Model theft | AML.T0034 | LLM10 | R2R-derived + OWASP first-party |
| Model theft | AML.T0025 | LLM10 | R2R-derived + OWASP first-party |

**Total: 18 CSA→ATLAS edges through OWASP chain**

---

## Revision Log

| Date | Change | Author |
|------|--------|--------|
| May 19, 2026 | Initial creation — Bridge #2 mapping | R2R Project |
