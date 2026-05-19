# Bridge #3: EU AI Act (All 113 Articles) ↔ NIST AI RMF Subcategories

> **Purpose:** Complete mapping of all 113 EU AI Act articles to NIST AI RMF subcategories where alignment exists.
> **Status:** R2R-derived analysis, informed by Glacis crosswalk guide (Dec 2025), NIST AIRC crosswalk references, CSA AICM mapping data, and Claude Code structural analysis.
> **Created:** May 19, 2026

---

## ⚠️ Important Disclaimer

**This mapping is R2R-derived analysis, not a first-party crosswalk published by NIST or the EU.**

- Informed by: Glacis.io crosswalk guide (Braidwood, Dec 2025), NIST AIRC published crosswalks, CSA AICM EU AI Act mapping data
- Neither NIST nor the European Commission has published an official article-to-subcategory mapping
- **Validate for your organization's specific AI systems and regulatory context**

---

## Article Classification Summary

| Category | Articles | Count | NIST Mapping? |
|----------|---------|-------|---------------|
| General provisions | 1-4 | 4 | Partial (Art 4 AI literacy) |
| Prohibited practices | 5 | 1 | No NIST equivalent |
| High-risk classification | 6-8 | 3 | No NIST equivalent |
| **High-risk requirements** | **9-15** | **7** | **Yes — core mapping** |
| **Actor obligations** | **16-27** | **12** | **Yes — GOVERN-heavy** |
| Notified bodies | 28-39 | 12 | No NIST equivalent |
| Conformity/CE marking | 40-49 | 10 | No NIST equivalent |
| **Transparency (certain AI)** | **50** | **1** | **Yes** |
| **GPAI model obligations** | **51-56** | **6** | **Yes — partial** |
| Sandboxes/SME measures | 57-63 | 7 | No NIST equivalent |
| EU institutional structure | 64-70 | 7 | No NIST equivalent |
| **Post-market/incidents** | **71-73** | **3** | **Yes — MANAGE-heavy** |
| Market surveillance | 74-84 | 11 | No NIST equivalent |
| Rights of persons | 85-87 | 3 | Partial (Art 86) |
| GPAI enforcement | 88-94 | 7 | No NIST equivalent |
| Penalties/delegations | 95-101 | 7 | No NIST equivalent |
| Amendments to other laws | 102-110 | 9 | Not applicable |
| Transitional/final | 111-113 | 3 | Not applicable |

**Articles with NIST mapping: ~30 of 113 (27%)**
**Articles with no NIST equivalent: ~83 (73%)**

This split is a key finding: NIST covers risk management and technical requirements. The EU AI Act's bulk is institutional machinery with no voluntary-framework equivalent.

---

## PART 1: Articles with NIST Mapping

### Article 4 — AI literacy
| NIST Subcategory | Alignment | Confidence |
|-----------------|-----------|------------|
| GV-2.2 Training for AI Risk Management | Art 4 — ensure sufficient AI literacy of staff | High |
| GV-2.1 Establishing Roles and Responsibilities | Art 4 — taking into account knowledge, experience | Medium |

### Article 9 — Risk management system
| NIST Subcategory | Alignment | Confidence |
|-----------------|-----------|------------|
| GV-1.3 Establishing Risk Management Processes | Art 9(1) — continuous iterative process throughout lifecycle | High |
| GV-1.5 Establishing Monitoring and Review Processes | Art 9(1) — regular systematic review and updating | High |
| MP-5.1 Identifying Risk Likelihood and Impacts | Art 9(2)(a-c) — identification, estimation, evaluation of risks | High |
| MP-4.1 Understanding Risk of AI System Components | Art 9(2)(a) — known and foreseeable risks | High |
| MP-4.2 Establishing Risk Controls | Art 9(2)(d) — adoption of risk management measures | High |
| MG-1.1 Deciding to Deploy | Art 9(4) — residual risk judged acceptable | Medium |
| MG-1.3 Responding to High-Priority Risks | Art 9(2)(d) — targeted risk management measures | High |
| MS-2.6 Measuring Safety | Art 9(6) — elimination or reduction of risks | High |
| MS-2.7 Measuring Security and Resiliency | Art 9(6)(b) — mitigation and control measures | High |
| MG-4.1 Post-Deployment Risk Management | Art 9(3) — risks under foreseeable misuse | Medium |

### Article 10 — Data and data governance
| NIST Subcategory | Alignment | Confidence |
|-----------------|-----------|------------|
| MP-2.1 Defining AI System Task and Methodology | Art 10(2) — training, validation, testing data sets | High |
| MP-2.3 Applying Scientific Methodologies | Art 10(2)(f) — examination for possible biases | High |
| MS-2.11 Measuring Nondiscrimination | Art 10(2)(f) — examination for possible biases | High |
| MS-2.10 Measuring Privacy | Art 10(5) — data governance practices related to privacy | High |
| GV-1.4 Establishing Transparency and Documentation | Art 10(2)(a) — design choices, data collection | Medium |

### Article 11 — Technical documentation
| NIST Subcategory | Alignment | Confidence |
|-----------------|-----------|------------|
| GV-1.4 Establishing Transparency and Documentation | Art 11(1) — drawn up, kept up to date | High |
| MP-2.3 Applying Scientific Methodologies | Annex IV — design specifications, methodology | Medium |
| MP-1.1 Defining the Operating Context | Annex IV(1) — general description | Medium |

### Article 12 — Record-keeping
| NIST Subcategory | Alignment | Confidence |
|-----------------|-----------|------------|
| GV-1.4 Establishing Transparency and Documentation | Art 12(1) — automatic recording of events | High |
| MS-2.4 Monitoring Deployed AI Systems | Art 12(2) — logging for post-market monitoring | High |
| MG-4.1 Post-Deployment Risk Management | Art 12(3) — logs appropriate to purpose | Medium |

### Article 13 — Transparency and provision of information to deployers
| NIST Subcategory | Alignment | Confidence |
|-----------------|-----------|------------|
| GV-1.4 Establishing Transparency and Documentation | Art 13(1) — sufficiently transparent for deployers | High |
| MS-2.8 Measuring Accountability and Transparency | Art 13(1) — appropriate level of transparency | High |
| MS-2.9 Measuring Interpretability and Explainability | Art 13(2) — instructions concise, correct, clear | High |
| MP-3.4 Defining Operator Proficiency | Art 13(3)(b)(iii) — accuracy levels and metrics | Medium |

### Article 14 — Human oversight
| NIST Subcategory | Alignment | Confidence |
|-----------------|-----------|------------|
| GV-3.2 Defining Human-AI Configurations | Art 14(1) — effectively overseen by natural persons | High |
| MP-3.5 Establishing Human Oversight Processes | Art 14(2) — built into the system by provider | High |
| MP-2.2 Defining AI System Utility and Oversight Needs | Art 14(3)(a) — understand capacities and limitations | High |
| GV-2.1 Establishing Roles and Responsibilities | Art 14(4) — persons with necessary competence | Medium |

### Article 15 — Accuracy, robustness and cybersecurity
| NIST Subcategory | Alignment | Confidence |
|-----------------|-----------|------------|
| MS-2.5 Measuring Validity and Reliability | Art 15(1) — appropriate level of accuracy | High |
| MS-2.6 Measuring Safety | Art 15(3) — resilient to errors, faults | High |
| MS-2.7 Measuring Security and Resiliency | Art 15(4) — resilient to unauthorized third parties | High |
| MS-1.1 Selecting and Prioritizing Measurements | Art 15(2) — accuracy levels declared | High |
| MS-2.12 Measuring Resource Efficiency | Art 15(5) — cybersecurity performance | Medium |

### Article 16 — Obligations of providers
| NIST Subcategory | Alignment | Confidence |
|-----------------|-----------|------------|
| GV-1.1 Legal and Regulatory Compliance | Art 16(a) — ensure compliance with Section 2 | High |
| GV-4.3 Establishing AI Incident Response | Art 16(j) — report serious incidents | High |
| GV-6.1 Establishing Third-Party Risk Management | Art 16(f) — demonstrate conformity | Medium |

### Article 17 — Quality management system
| NIST Subcategory | Alignment | Confidence |
|-----------------|-----------|------------|
| GV-1.1 Legal and Regulatory Compliance | Art 17(1)(a) — compliance with regulatory requirements | High |
| GV-1.2 Defining Trustworthy AI Policies | Art 17(1)(b) — techniques, procedures for design | High |
| GV-1.3 Establishing Risk Management Processes | Art 17(1)(c) — risk management per Article 9 | High |
| GV-1.5 Establishing Monitoring and Review | Art 17(1)(h) — post-market monitoring per Article 72 | High |
| GV-2.1 Establishing Roles and Responsibilities | Art 17(1)(l) — accountability framework | High |
| MG-4.2 Continuously Improving AI Systems | Art 17(1)(j) — corrective and preventive actions | High |

### Article 18 — Documentation keeping
| NIST Subcategory | Alignment | Confidence |
|-----------------|-----------|------------|
| GV-1.4 Establishing Transparency and Documentation | Art 18 — keep documentation for 10 years | High |

### Article 19 — Automatically generated logs
| NIST Subcategory | Alignment | Confidence |
|-----------------|-----------|------------|
| GV-1.4 Establishing Transparency and Documentation | Art 19 — keep logs generated by AI system | High |
| MS-2.4 Monitoring Deployed AI Systems | Art 19 — automatic log generation | Medium |

### Article 20 — Corrective actions
| NIST Subcategory | Alignment | Confidence |
|-----------------|-----------|------------|
| MG-4.2 Continuously Improving AI Systems | Art 20(1) — take necessary corrective actions | High |
| GV-4.3 Establishing AI Incident Response | Art 20(2) — inform competent authorities | High |
| MG-2.3 Responding to Emergent Risks | Art 20 — corrective action upon non-conformity | Medium |

### Article 21 — Cooperation with authorities
| NIST Subcategory | Alignment | Confidence |
|-----------------|-----------|------------|
| GV-1.1 Legal and Regulatory Compliance | Art 21 — cooperate with competent authorities | Medium |

### Articles 22-24 — Authorised reps, importers, distributors
| NIST Subcategory | Alignment | Confidence |
|-----------------|-----------|------------|
| GV-6.1 Establishing Third-Party Risk Management | Arts 22-24 — value chain actor oversight | Medium |
| GV-6.2 Contingency Plans for Critical Third Parties | Arts 22-24 — ensure compliance across chain | Medium |

### Article 25 — Responsibilities along AI value chain
| NIST Subcategory | Alignment | Confidence |
|-----------------|-----------|------------|
| GV-6.1 Establishing Third-Party Risk Management | Art 25 — responsibilities at each point | High |
| MP-4.1 Understanding Risk of AI System Components | Art 25 — third-party component risks | Medium |

### Article 26 — Obligations of deployers
| NIST Subcategory | Alignment | Confidence |
|-----------------|-----------|------------|
| GV-1.1 Legal and Regulatory Compliance | Art 26(1) — use in accordance with instructions | High |
| GV-3.2 Defining Human-AI Configurations | Art 26(2) — assign human oversight | High |
| MS-2.4 Monitoring Deployed AI Systems | Art 26(5) — monitor operation | High |
| MP-5.2 Collecting Feedback on AI System Impacts | Art 26(5) — inform provider of incidents | Medium |

### Article 27 — Fundamental rights impact assessment
| NIST Subcategory | Alignment | Confidence |
|-----------------|-----------|------------|
| GV-4.2 Documenting the AI System's Impact | Art 27 — impact assessment before deploying | High |
| MP-5.1 Identifying Risk Likelihood and Impacts | Art 27(1) — impact on fundamental rights | High |
| GV-3.1 Bolstering Broad Perspectives | Art 27 — fundamental rights considerations | Medium |

### Article 50 — Transparency obligations (certain AI systems)
| NIST Subcategory | Alignment | Confidence |
|-----------------|-----------|------------|
| MS-2.8 Measuring Accountability and Transparency | Art 50(1) — inform persons of AI interaction | High |
| GV-1.4 Establishing Transparency and Documentation | Art 50(2) — mark AI-generated content | High |
| MS-2.9 Measuring Interpretability and Explainability | Art 50(4) — inform of AI-generated content | Medium |

### Article 51 — Classification of GPAI with systemic risk
| NIST Subcategory | Alignment | Confidence |
|-----------------|-----------|------------|
| MP-1.1 Defining the Operating Context | Art 51 — classification based on capabilities | Medium |
| GV-4.1 Establishing a Risk-Aware Culture | Art 51 — systemic risk identification | Medium |

### Article 53 — Obligations for GPAI providers
| NIST Subcategory | Alignment | Confidence |
|-----------------|-----------|------------|
| GV-1.4 Establishing Transparency and Documentation | Art 53(1)(a) — technical documentation | High |
| MP-2.1 Defining AI System Task and Methodology | Art 53(1)(b) — info for downstream providers | High |
| GV-1.1 Legal and Regulatory Compliance | Art 53(1)(c) — comply with copyright law | Medium |
| GV-5.1 Creating Stakeholder Engagement | Art 53(1)(d) — publish training data summary | Medium |

### Article 55 — Obligations for GPAI with systemic risk
| NIST Subcategory | Alignment | Confidence |
|-----------------|-----------|------------|
| MS-2.7 Measuring Security and Resiliency | Art 55(1)(a) — model evaluation, adversarial testing | High |
| GV-4.3 Establishing AI Incident Response | Art 55(1)(b) — assess/mitigate systemic risks, report | High |
| MS-2.6 Measuring Safety | Art 55(1)(a) — state-of-the-art evaluations | High |
| GV-1.3 Establishing Risk Management Processes | Art 55(1)(b) — track, document, report | Medium |

### Article 71 — EU database for high-risk AI systems
| NIST Subcategory | Alignment | Confidence |
|-----------------|-----------|------------|
| GV-1.6 Building the AI Inventory | Art 71 — registration in EU database | High |

### Article 72 — Post-market monitoring
| NIST Subcategory | Alignment | Confidence |
|-----------------|-----------|------------|
| MS-2.4 Monitoring Deployed AI Systems | Art 72(1) — post-market monitoring system | High |
| MG-4.1 Post-Deployment Risk Management | Art 72(2) — collect, document, analyse data | High |
| MS-3.1 Tracking Known and Emergent Risks | Art 72(2) — evaluation of continuous compliance | High |
| GV-1.5 Establishing Monitoring and Review | Art 72(3) — post-market monitoring plan | High |

### Article 73 — Reporting of serious incidents
| NIST Subcategory | Alignment | Confidence |
|-----------------|-----------|------------|
| GV-4.3 Establishing AI Incident Response | Art 73(1) — report to market surveillance authorities | High |
| MG-4.3 Responding to Incidents | Art 73(1) — report within 15 days | High |
| MG-2.3 Responding to Emergent Risks | Art 73(4) — take corrective actions | High |

### Article 86 — Right to explanation
| NIST Subcategory | Alignment | Confidence |
|-----------------|-----------|------------|
| MS-2.9 Measuring Interpretability and Explainability | Art 86 — clear and meaningful explanations | High |
| MS-2.8 Measuring Accountability and Transparency | Art 86 — role of AI in decision-making | Medium |

---

## PART 2: Articles with No NIST Equivalent

| Article Range | Theme | Why No NIST Mapping |
|--------------|-------|-------------------|
| 1-3 | Definitions, scope | Definitional, not operational |
| 5 | Prohibited practices | NIST doesn't prohibit — voluntary guidance |
| 6-8 | Classification rules | EU-specific risk tiers with legal consequences |
| 28-39 | Notified bodies | EU certification infrastructure |
| 40-49 | Conformity, CE marking | EU market access procedures |
| 52, 54, 56 | GPAI procedural | Administrative procedures |
| 57-63 | Sandboxes, SME measures | EU innovation policy |
| 64-70 | AI Office, Board, authorities | EU governance infrastructure |
| 74-84 | Market surveillance | EU enforcement |
| 85, 87 | Complaint rights, whistleblowing | EU rights framework |
| 88-94 | GPAI enforcement | EU enforcement for GPAI |
| 95-101 | Penalties, fines, delegations | EU enforcement and penalty framework |
| 102-110 | Amendments to other EU laws | Legislative housekeeping |
| 111-113 | Transitional, final | Administrative |

---

## Coverage Summary

| Metric | Value |
|--------|-------|
| EU AI Act articles total | 113 |
| Articles with NIST mapping | 30 (27%) |
| Articles no NIST equivalent | 83 (73%) |
| NIST subcategories referenced | 42 of 72 (58%) |
| Total edges | ~95 |
| High confidence | ~65 (68%) |
| Medium confidence | ~30 (32%) |

---

## Revision Log

| Date | Change | Author |
|------|--------|--------|
| May 19, 2026 | Complete coverage — all 113 articles | R2R Project |
