# Bridge #5: CRI FS AI RMF ↔ CSA AICM

> **Purpose:** Connects CRI FS AI RMF control objectives to CSA AICM controls through NIST triangulation.
> **Status:** R2R-derived transitive mapping. No new edges authored — chains existing first-party connections.
> **Created:** May 19, 2026
> **Depends on:** FAF-033 (72-node spine), CSA AICM → NIST 600-1 mapping (410 first-party edges)

---

## ⚠️ Important Disclaimer

**This is a transitive mapping — no authority has published a direct CRI FS AI RMF ↔ CSA AICM crosswalk.**

- CRI FS AI RMF is a financial services framework from the Cyber Risk Institute.
- CSA AICM is a cloud/AI security control matrix from the Cloud Security Alliance.
- The connection works because both map to NIST (FS AI RMF structurally, CSA via first-party mapping).
- **Validate the end-to-end chain for your organization's specific context.**

---

## Chain Logic

```
CRI FS AI RMF Control Objective
    → (FS AI RMF hierarchy) →
NIST AI RMF Subcategory (72-node spine)
    → (Structural, same IDs) →
NIST 600-1 Actions (49 of 72 subcategories covered)
    → (CSA bundle, 410 first-party edges) →
CSA AICM Controls
```

### Example Trace

```
FS AI RMF GV-1.1.1 "AI Legal, Regulatory, and Policy Integration"
    → (FS AI RMF hierarchy) →
GV-1.1 subcategory
    → (Spine, structural) →
NIST 600-1 actions for GV-1.1 (~4 actions)
    → (CSA first-party mapping, 410 edges) →
CSA AICM controls: GRC-01, GRC-02, GRC-03... (multiple GRC controls map to NIST 600-1 GV-1.1 actions)
```

---

## Coverage

| Metric | Value |
|--------|-------|
| FS AI RMF COs | 230 total |
| FS AI RMF subcategories | 72 (all) |
| NIST 600-1 covers | 49 of 72 subcategories |
| CSA → NIST 600-1 edges | 410 (first-party) |
| Hops from FS AI RMF CO to CSA control | 3 (CO → subcategory → 600-1 action → CSA control) |

### The 23-subcategory gap

NIST 600-1 covers 49 of 72 subcategories (FAF-050). The 23 uncovered subcategories are process/governance plumbing (FAF-052) — training, accountability, stakeholder engagement, deploy decisions. FS AI RMF COs under those 23 subcategories have NO path to CSA through this chain.

**Affected FS AI RMF COs:** ~74 of 230 (estimated — ~3.2 COs per subcategory × 23 uncovered subcategories). These require either:
1. Direct FS AI RMF → CSA mapping (manual domain work, not attempted)
2. Acceptance that these COs address organizational processes not covered by CSA's technical control focus

---

## Why This Chain Works (and its limitations)

**Strengths:**
- Middle hop (spine) is structural — zero interpretation needed
- CSA → NIST 600-1 mapping is first-party (CSA authored it)
- FS AI RMF → subcategory relationship is first-party (CRI built it on NIST)

**Limitations:**
- 3 hops = lower confidence than direct mapping
- 23 subcategories have no 600-1 coverage = ~74 FS AI RMF COs unreachable
- CSA's 410 NIST 600-1 edges are at action level, not subcategory level — the join requires action-to-subcategory resolution

**Key difference from Bridge #4:** Bridge #4 (EU AI Act → FS AI RMF) has a 2-hop chain where the second hop is structural. Bridge #5 has a 3-hop chain where the third hop (CSA → NIST 600-1) is first-party but action-level granularity requires careful join logic.

---

## Provenance (per hop)

| Hop | From → To | Authority |
|-----|----------|-----------|
| 1 | FS AI RMF CO → Subcategory | Structural (CRI first-party — built on NIST skeleton) |
| 2 | Subcategory → NIST 600-1 Action | Structural (211 parent edges, validated FAF-049) |
| 3 | NIST 600-1 Action → CSA AICM Control | First-party (CSA bundle, 410 edges) |

**End-to-end confidence:** High for the 49 covered subcategories (all hops are structural or first-party). No path for the 23 uncovered subcategories.

---

## Revision Log

| Date | Change | Author |
|------|--------|--------|
| May 19, 2026 | Initial creation — triangulation chain documented | R2R Project |
