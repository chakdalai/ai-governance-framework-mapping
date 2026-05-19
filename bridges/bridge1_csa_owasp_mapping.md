# Bridge #1: CSA AICM Threat Categories ↔ OWASP LLM Top 10 (2025)

> **Purpose:** Maps CSA AICM's 9 threat categories to OWASP LLM Top 10 (2025) risk categories.
> **Status:** R2R-derived mapping. Not first-party from CSA or OWASP.
> **Created:** May 19, 2026
> **Related:** FAF-062 through FAF-066, DEC-007, AR-016

---

## Why This Bridge Matters

CSA AICM (243 controls) and OWASP LLM Top 10 (10 risks) live in two disconnected clusters:
- **Cluster 1** (Regulation → Standards → Controls): EU AI Act ↔ CSA AICM ↔ NIST family ↔ FS AI RMF
- **Cluster 2** (Threats): OWASP ↔ MITRE ATLAS

This mapping connects them. Once built, a compliance officer can trace from any EU AI Act article through CSA controls to specific OWASP risks and MITRE ATLAS techniques.

---

## Mapping Summary

| Match Type | Count | Description |
|-----------|-------|-------------|
| Direct | 3 | 1:1 concept match |
| Partial | 4 | Overlapping but not identical scope |
| CSA-only | 2 | No OWASP equivalent (enterprise concerns) |
| OWASP-only | 4 | No CSA equivalent (2025 additions + app-layer) |

---

## Full Mapping Table

| # | CSA AICM Threat | OWASP LLM Risk | Match Type | Justification |
|---|----------------|----------------|------------|---------------|
| 1 | Data poisoning | LLM04: Data and Model Poisoning | **Direct** | Both address corruption of training/fine-tuning data to manipulate model behavior. OWASP expands to include model poisoning. |
| 2 | Sensitive data disclosure | LLM02: Sensitive Information Disclosure | **Direct** | Both address unauthorized exposure of sensitive data through LLM interactions, training data leakage, and inference attacks. |
| 3 | Insecure supply chain | LLM03: Supply Chain | **Direct** | Both address risks from third-party components, pre-trained models, data sources, and dependencies in the AI supply chain. |
| 4 | Model manipulation | LLM01: Prompt Injection | **Partial** | Prompt injection is one vector of model manipulation. CSA's category is broader — includes adversarial inputs, jailbreaking, and manipulation beyond prompt-based attacks. CSA subsumes OWASP on this dimension. |
| 5 | Insecure apps/plugins | LLM06: Excessive Agency | **Partial** | OWASP retired "Insecure Plugin Design" (2023) and folded plugin risks into Excessive Agency. CSA retains the original framing. Overlapping but different emphasis: CSA = insecure design, OWASP = excessive permissions. |
| 6 | Denial of Service (DoS) | LLM10: Unbounded Consumption | **Partial** | OWASP renamed "Model Denial of Service" (2023) to "Unbounded Consumption" (2025), expanding scope to include cost overruns and resource exhaustion beyond classic DoS. |
| 7 | Model theft | LLM03 + LLM10 (split) | **Partial** | OWASP retired "Model Theft" from 2023 list. Partially absorbed into Supply Chain (stolen model components) and Unbounded Consumption (model extraction via API abuse). |
| 8 | Model/Service Failure/Malfunctioning | — | **CSA-only** | OWASP doesn't have a generic reliability/availability category. Closest is LLM10 (DoS-like failure) but CSA's category covers broader operational failure modes (bugs, degraded performance, silent failures). Enterprise-control framing with no app-security equivalent. |
| 9 | Loss of governance/compliance | — | **CSA-only** | OWASP is an application-layer security catalog; governance is out-of-scope by design. This is CSA's lane — regulatory non-compliance, policy violations, audit failures. Maps upward to EU AI Act and NIST rather than to threat catalogs. |
| — | — | LLM05: Improper Output Handling | **OWASP-only** | Renamed from "Insecure Output Handling" (2023). CSA likely subsumes under "Insecure apps/plugins" but doesn't carve it out separately. Covers XSS, SSRF, and other injection attacks via LLM output. |
| — | — | LLM07: System Prompt Leakage | **OWASP-only** | New in 2025. CSA may subsume under "Sensitive data disclosure" but system prompts are a distinct attack surface. No explicit CSA threat category. |
| — | — | LLM08: Vector and Embedding Weaknesses | **OWASP-only** | New in 2025. RAG-specific risks: poisoned embeddings, adversarial retrieval manipulation. No CSA equivalent — CSA's framework predates RAG-specific threat modeling. |
| — | — | LLM09: Misinformation | **OWASP-only** | Covers hallucination, confabulation, and overreliance on LLM output. CSA has no comparable category — this is an LLM-inherent risk, not an infrastructure control gap. |

---

## Structural Observations

### 1. Taxonomies are NOT isomorphic
Do NOT model as parallel hierarchies under a shared parent. Model as two distinct node types with explicit edges:
- Node types: `CSAThreatCategory` and `OWASPLLMRisk`
- Edge type: `MAPS_TO` with properties: `match_type`, `justification`, `confidence`

### 2. Directionality
All edges are bidirectional. A compliance officer needs both:
- "What OWASP risks does this CSA threat cover?" (CSA → OWASP)
- "What CSA threat category addresses this OWASP risk?" (OWASP → CSA)

### 3. CSA threat flags are binary, OWASP mitigations are prose
- CSA: Every AICM control has 9 threat columns marked Yes/No. These are structured edges.
- OWASP: Risk files contain prose-based prevention strategies. Extracting structured control references requires NLP/manual work.

### 4. Version sensitivity
- CSA AICM v1.0.3 threat categories are stable since initial release.
- OWASP LLM Top 10 changed significantly between 2023 and 2025 (3 new, 2 renamed, 1 removed).
- This mapping is for OWASP 2025. If ingesting 2023-era mappings from other sources, a version lookup is needed.

### 5. OWASP → ATLAS chain completes the bridge
Each OWASP risk file contains MITRE ATLAS technique IDs in the "Related Frameworks" section. So:
```
CSA Threat → OWASP Risk → ATLAS Technique
```
This three-hop chain connects CSA controls to specific adversarial techniques without any additional mapping work.

---

## Edge Summary (for graph loading)

| From | To | Edge Type | Match Type |
|------|----|-----------|------------|
| CSA:Data poisoning | OWASP:LLM04 | MAPS_TO | direct |
| CSA:Sensitive data disclosure | OWASP:LLM02 | MAPS_TO | direct |
| CSA:Insecure supply chain | OWASP:LLM03 | MAPS_TO | direct |
| CSA:Model manipulation | OWASP:LLM01 | MAPS_TO | partial (CSA subsumes) |
| CSA:Insecure apps/plugins | OWASP:LLM06 | MAPS_TO | partial |
| CSA:Insecure apps/plugins | OWASP:LLM05 | MAPS_TO | partial (CSA subsumes) |
| CSA:Denial of Service | OWASP:LLM10 | MAPS_TO | partial |
| CSA:Model theft | OWASP:LLM03 | MAPS_TO | partial (OWASP absorbed) |
| CSA:Model theft | OWASP:LLM10 | MAPS_TO | partial (OWASP absorbed) |
| CSA:Sensitive data disclosure | OWASP:LLM07 | MAPS_TO | partial (CSA subsumes) |

**Total edges: 10** (from the ~25 possible pairwise relationships, 10 are meaningful)

**Unmapped CSA threats:** Model/Service Failure, Loss of governance/compliance
**Unmapped OWASP risks:** LLM08 (Vector/Embedding), LLM09 (Misinformation)

---

## Revision Log

| Date | Change | Author |
|------|--------|--------|
| May 19, 2026 | Initial creation — Bridge #1 mapping | R2R Project |
