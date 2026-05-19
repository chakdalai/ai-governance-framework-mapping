# Bridge #4: EU AI Act ↔ CRI FS AI RMF

> **Purpose:** Connects EU AI Act articles to CRI FS AI RMF control objectives through transitive chain.
> **Status:** R2R-derived transitive mapping. No new edges authored — chains existing connections.
> **Created:** May 19, 2026
> **Depends on:** Bridge #3 (EU AI Act ↔ NIST RMF), FAF-033 (72-node spine)

---

## ⚠️ Important Disclaimer

**This is a transitive mapping — no authority has published a direct EU AI Act ↔ CRI FS AI RMF crosswalk.**

- The EU AI Act is EU regulation. CRI FS AI RMF is a US financial services framework.
- The connection works because both reference NIST AI RMF subcategories.
- Each hop in the chain has different authority levels (see Provenance section).
- **Validate the end-to-end chain for your organization's specific context.**

---

## Chain Logic

```
EU AI Act Article
    → (Bridge #3, R2R-derived) →
NIST AI RMF Subcategory
    → (72-node spine, structural alignment, FAF-033) →
CRI FS AI RMF Control Objectives
```

### Example Trace

```
EU AI Act Article 9 "Risk management system"
    → (Bridge #3, High confidence) →
GV-1.3 "Establishing Risk Management Processes"
    → (Spine, structural — same ID) →
FS AI RMF GV-1.3 subcategory
    → (FS AI RMF hierarchy) →
    GV-1.3.1 "AI Risk Management Program"
    GV-1.3.2 "AI Risk Identification"
    GV-1.3.3 "AI Risk Assessment and Treatment"
    GV-1.3.4 "AI Risk Monitoring"
```

One EU AI Act article (Article 9) reaches 4 specific FS AI RMF control objectives through 2 hops. Each CO has adoption stage applicability (Initial/Minimal/Evolving/Embedded), example controls, and effective evidence — giving the compliance officer exactly what they need to demonstrate Article 9 compliance in a financial services context.

---

## Coverage

| Metric | Value |
|--------|-------|
| EU AI Act articles in Bridge #3 | 30 (with NIST mapping) |
| NIST subcategories referenced | 42 of 72 |
| FS AI RMF covers all 72 subcategories | Yes (confirmed FAF-031) |
| FS AI RMF COs reachable | Up to 230 (all COs under the 42 mapped subcategories) |
| Hops from EU AI Act to FS AI RMF CO | 2 (Article → subcategory → CO) |

### What this means for users

A financial services compliance officer asking "What FS AI RMF controls do I need to satisfy EU AI Act Article 14 (Human oversight)?" gets:

1. Bridge #3 tells them: Article 14 maps to GV-3.2, MP-3.5, MP-2.2, GV-2.1
2. The spine tells them: Each of those subcategories has FS AI RMF control objectives underneath
3. FS AI RMF tells them: Each CO has adoption stage, example controls, and evidence

That's the full compliance chain in 2 hops.

---

## Why No New Mapping Needed

CRI FS AI RMF was intentionally built on the NIST AI RMF skeleton. Both use the same 72 subcategory IDs (FAF-031, FAF-033). The spine is structural, not inferred. Once Bridge #3 connects EU AI Act to NIST subcategories, the connection to FS AI RMF is automatic through shared IDs.

Building a direct EU AI Act → FS AI RMF mapping would:
- Duplicate work already captured in Bridge #3
- Create maintenance burden (two mappings to keep in sync)
- Add no information that the transitive chain doesn't already provide

---

## Provenance (per hop)

| Hop | From → To | Authority |
|-----|----------|-----------|
| 1 | EU AI Act Article → NIST Subcategory | R2R-derived (Bridge #3) |
| 2 | NIST Subcategory → FS AI RMF CO | Structural alignment (first-party — CRI built FS AI RMF on NIST skeleton) |

**End-to-end confidence:** Limited by the weakest hop — Bridge #3 (R2R-derived). The spine hop is structural and trustworthy.

---

## Revision Log

| Date | Change | Author |
|------|--------|--------|
| May 19, 2026 | Initial creation — transitive chain documented | R2R Project |
