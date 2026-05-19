# AI Governance - Framework Mapping

Cross-framework mapping analysis for 7 AI compliance frameworks used in financial services.

This repository documents the connections — direct, structural, and derived — between the major AI governance frameworks. The goal is to help Governance, Risk & Compliance professionals understand how these frameworks relate to each other and where gaps exist.

---

## What This Is

An analysis of how 7 AI governance frameworks connect across the compliance chain:

**Regulation → Standards → Controls → Threats**

| ID | Framework | Layer | Scope |
|----|----------|-------|-------|
| R-01 | EU AI Act (Regulation 2024/1689) | Regulation | 113 articles — EU law for AI systems |
| S-01 | NIST AI RMF (AI 100-1) | Standard | 72 subcategories — US AI risk management framework |
| S-02 | NIST AI 600-1 (GenAI Profile) | Standard | 212 actions — GenAI-specific extension of AI RMF |
| S-03 | CRI FS AI RMF | Standard/Controls | 230 control objectives — Financial services AI risk management |
| C-01 | CSA AICM v1.0.3 | Controls | 243 controls — Cloud/AI security control matrix |
| T-01 | OWASP LLM Top 10 (2025) | Threats | 10 risk categories — LLM application security risks |
| T-03 | MITRE ATLAS (v5.6.0) | Threats | 170 techniques, 35 mitigations — Adversarial ML threat landscape |

Additionally, **NIST SP 800-218A** (Secure Software Development Practices for GenAI) serves as a bridge document, cross-referencing both NIST AI RMF subcategories and OWASP LLM risks.

---

## What This Is NOT

- **Not peer-reviewed.** This analysis has not been reviewed by compliance professionals, framework authors, or academic researchers.
- **Not a compliance tool.** Do not use these mappings as the sole basis for compliance decisions. Always validate against your organization's specific context, regulatory obligations, and risk environment.
- **Not first-party.** The derived mappings (Bridges #1-5) are my analysis, not official crosswalks published by any framework owner.
- **Not comprehensive.** Known gaps are documented transparently — 3 OWASP risks have no ATLAS path, 73% of EU AI Act articles have no NIST equivalent, and the OWASP references in SP 800-218A use 2023 IDs (not the current 2025 version).

If you find errors, disagree with a mapping, or want to contribute improvements, please open an issue or submit a pull request.

---

## Framework Connection Map

![AI Governance - Framework Mapping](diagrams/ai_governance_framework_mapping.svg)

### Connection Types

| Line Style | Meaning | Example |
|-----------|---------|---------|
| **Solid green** | Direct mapping — first-party, authored by framework owner | CSA AICM → EU AI Act (477 edges, CSA-published) |
| **Solid blue** | Structural alignment — shared subcategory IDs, validated | NIST AI RMF ↔ FS AI RMF (72 shared IDs) |
| **Dashed purple** | Derived mapping — my analysis, sources cited | CSA threats ↔ OWASP risks (Bridge #1, ~10 edges) |
| **Dotted green** | First-party (NIST) but uses OWASP 2023 IDs | SP 800-218A (15 joint tasks referencing both AI RMF and OWASP) |

---

## The 5 Bridges

Where no first-party cross-framework mapping existed, I analyzed both taxonomies and documented the alignment. Each bridge document includes a disclaimer, methodology, and full mapping table.

| # | Bridge | Type | Edges | Document |
|---|--------|------|-------|----------|
| 1 | [CSA AICM ↔ OWASP LLM Top 10](bridges/bridge1_csa_owasp_mapping.md) | Derived — taxonomy comparison | ~10 | 9 CSA threats vs 10 OWASP risks: 3 direct, 4 partial, 2 CSA-only, 4 OWASP-only |
| 2 | [CSA AICM ↔ MITRE ATLAS](bridges/bridge2_csa_atlas_mapping.md) | Derived — chain through OWASP | ~18 | 7 of 9 CSA threats reach ATLAS techniques via OWASP |
| 3 | [EU AI Act ↔ NIST AI RMF](bridges/bridge3_euaiact_nist_rmf_mapping.md) | Derived — informed by Glacis crosswalk + CSA data | ~95 | All 113 articles mapped: 30 have NIST alignment, 83 are EU-specific |
| 4 | [EU AI Act ↔ FS AI RMF](bridges/bridge4_euaiact_fs_ai_rmf.md) | Transitive — 2 hops via spine | 0 new | Free once Bridge #3 exists — same subcategory IDs |
| 5 | [FS AI RMF ↔ CSA AICM](bridges/bridge5_fs_ai_rmf_csa.md) | Transitive — 3 hops via NIST | 0 new | Chain: FS AI RMF → spine → 600-1 → CSA |

---

## Key Discoveries

### The 72-Node Spine

NIST AI RMF, NIST 600-1, and CRI FS AI RMF all share the same 72 subcategory IDs (e.g., GV-1.1, MP-2.3, MS-2.7). This was validated by extracting all subcategory references from each framework:

- **NIST AI RMF:** 72 subcategories (complete)
- **CRI FS AI RMF:** 72 subcategories (complete, with 230 control objectives underneath)
- **NIST 600-1:** 49 of 72 subcategories (GenAI-specific only; 23 are process/governance subcategories where base RMF guidance is sufficient)

Zero ID conflicts. Zero typos. Zero renumberings. One spine, three frameworks.

### SP 800-218A as Bridge Document

NIST SP 800-218A (Secure Software Development Practices for GenAI, July 2024) contains 49 SSDF tasks. Of these, 15 tasks co-reference both NIST AI RMF subcategories and OWASP LLM risks — making it the only NIST-published document that structurally connects both frameworks. However, it references OWASP v1.1 (2023), not v2.0 (2025), so a version translation is needed for 3 renamed and 3 new risks.

### The 27/73 Split

Only 30 of the EU AI Act's 113 articles (27%) have NIST AI RMF alignment. The remaining 83 articles (73%) are EU-specific institutional machinery — conformity assessment, CE marking, notified bodies, penalties, institutional structure — with no voluntary-framework equivalent. This means organizations relying solely on NIST AI RMF are missing nearly three-quarters of their EU AI Act obligations.

### CSA Threat Taxonomy ≠ OWASP Risk Taxonomy

CSA AICM's 9 threat categories and OWASP's 10 LLM risks are not isomorphic. Only 3 are direct 1:1 matches. 4 are partial overlaps. 2 CSA threats have no OWASP equivalent (enterprise concerns). 4 OWASP risks have no CSA equivalent (2025 additions and application-layer risks). They must be modeled as distinct taxonomies with explicit cross-mapping edges.

---

## Important Disclaimers

### On Derived Mappings (Bridges #1-5)
These mappings are my analysis based on comparing framework taxonomies side by side. They are:
- **Not peer-reviewed** by compliance professionals, domain experts, or framework authors
- **Not endorsed** by CSA, NIST, OWASP, MITRE, CRI, or any other framework organization
- **Not a substitute** for professional compliance assessment

I have made every effort to be accurate, but errors are possible. If you find one, please open an issue.

### On First-Party Mappings
The following connections are first-party (published by framework owners):
- CSA AICM → EU AI Act mapping (CSA-published, in AICM v1.0.3 bundle)
- CSA AICM → NIST 600-1 mapping (CSA-published, in AICM v1.0.3 bundle)
- OWASP → MITRE ATLAS references (OWASP-published, in each risk file's Related Frameworks section)
- NIST AI RMF ↔ NIST 600-1 ↔ CRI FS AI RMF structural alignment (shared subcategory IDs)
- NIST SP 800-218A cross-references (NIST-published)

I did not author these mappings. I documented and analyzed them.

### On Accuracy
- CSA's EU AI Act mapping is 70% article-level, 24% paragraph-level, 5% subparagraph-level (mixed granularity)
- CSA labels some controls as "No Gap" when mapped only to Recitals (non-binding preamble), which is operationally weaker than mapping to Articles (binding law)
- SP 800-218A uses OWASP 2023 IDs — 3 risks were renamed, 3 are new in 2025, and 1 was removed
- 3 OWASP risks (LLM05, LLM06, LLM08) have no MITRE ATLAS references — this is a structural gap (defensive design risks vs attacker-perspective taxonomy), not a mapping miss

---

## Acknowledgments and Gratitude

This work would not be possible without the frameworks, publications, and community efforts of the following organizations and individuals. I am standing on the shoulders of giants.

### Framework Authors
- **NIST (National Institute of Standards and Technology)** — For the AI Risk Management Framework (AI 100-1), the GenAI Profile (AI 600-1), SP 800-218A, and the AIRC crosswalk program. Public domain, freely available, foundational to AI governance worldwide.
- **European Union** — For Regulation 2024/1689 (EU AI Act), the most comprehensive AI regulation enacted to date. Public law, freely available.
- **Cloud Security Alliance (CSA)** — For the AI Controls Matrix (AICM v1.0.3) and the cross-framework mappings to EU AI Act, NIST 600-1, ISO 42001, and BSI AIC4 included in the bundle. Particularly valuable: the gap assessments with addendum commentary.
- **OWASP Foundation** — For the Top 10 for Large Language Model Applications (2025), including the MITRE ATLAS technique references in each risk file. Licensed CC BY-SA 4.0.
- **MITRE Corporation** — For ATLAS (Adversarial Threat Landscape for AI Systems) v5.6.0 and the SAFE-AI framework report. The ATLAS YAML data with pre-built mitigation→technique edges is a model of how structured threat data should be published.
- **Cyber Risk Institute (CRI)** — For the FS AI RMF, developed with 108 financial institutions, US Treasury, and FSSCC. The structural alignment with NIST AI RMF (shared 72 subcategory IDs) is a deliberate and brilliant design choice that makes cross-framework analysis possible.

### Crosswalk and Analysis Resources
- **Joe Braidwood / Glacis.io** — For the "NIST AI RMF vs EU AI Act: Complete Framework Crosswalk" (December 2025). The most detailed public crosswalk between these two frameworks, and a direct input to Bridge #3.
- **emmanuelgjr / OWASP LLM Top 10 Mappings** — For the community-maintained cross-framework mapping repository. While the NIST mapping targets CSF (not AI RMF) and uses 2023 IDs, the MITRE ATLAS mapping file informed early analysis.
- **NIST AIRC Crosswalk Program** — For maintaining the public crosswalk repository at airc.nist.gov. The SP 800-218A discovery came from following references in this program.

### Tools
- **Claude (Anthropic)** — Used extensively for analysis, document comparison, and mapping derivation. Claude Code was used for framework file parsing and structural analysis.
- **Neo4j** — POCv1 graph database used to validate existing cross-framework edge structures.

---

## Repository Structure

```
ai-governance-framework-mapping/
├── README.md                           # This file
├── LICENSE                             # MIT License
├── diagrams/
│   ├── ai_governance_framework_mapping.svg      # Main connection map
│   └── r2r_framework_connection_map_before.svg  # Before analysis (gaps visible)
├── bridges/
│   ├── bridge1_csa_owasp_mapping.md    # CSA threats ↔ OWASP risks
│   ├── bridge2_csa_atlas_mapping.md    # CSA ↔ ATLAS via OWASP chain
│   ├── bridge3_euaiact_nist_rmf_mapping.md  # EU AI Act ↔ NIST AI RMF (all 113 articles)
│   ├── bridge4_euaiact_fs_ai_rmf.md    # EU AI Act ↔ FS AI RMF (transitive)
│   └── bridge5_fs_ai_rmf_csa.md        # FS AI RMF ↔ CSA (transitive)
└── findings/
    └── key_findings.md                 # Summary of structural discoveries
```

---

## How to Use This

1. **Start with the diagram** — understand which frameworks connect and how
2. **Read the bridge that matters to your context** — each has a mapping table, disclaimers, and methodology
3. **Validate for your organization** — these mappings are starting points, not conclusions
4. **Contribute** — found an error? Disagree with a mapping? Open an issue or PR
5. **Feedback** — no feedback is the only bad feedback

---

## License

MIT License. See [LICENSE](LICENSE) for details.

The frameworks themselves are published under their own licenses:
- EU AI Act: Public law — no restrictions
- NIST AI RMF, 600-1, SP 800-218A: US government — public domain
- OWASP LLM Top 10: CC BY-SA 4.0
- CSA AICM: Requires CSA license for commercial use
- MITRE ATLAS: Verify terms before commercial use
- CRI FS AI RMF: Verify terms before commercial use

---

## Contact

Questions, feedback, or collaboration: [Open an issue](../../issues) or connect on [LinkedIn](https://www.linkedin.com/in/chakdalai/).
