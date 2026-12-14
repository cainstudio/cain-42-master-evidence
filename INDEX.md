# CAIN-42 MASTER EVIDENCE INDEX (2026-12-14)

**AGI: NOT ESTABLISHED · RSI: EXPERIMENTAL · LEVEL E: NOT ESTABLISHED**

This is the canonical local index for the current verified frontier. It is **publication-ready but
not externally deployed** in this execution; see the deployment manifest for exact blockers.

## 1. Current verified frontier

| study | commit | verdict | key result | external replications |
|---|---|---|---|---|
| RSI-BOUND-6-LADDER-EDGE | local | `LADDER_EDGE_SUPPORTED` H1–H6 | pooled declared **1.000**, large tails **1.000**, labels 35.17 full / 27.75 edge / 25.25 scaled; 13,492,224 charged ops | 0 |
| RSI-BOUND-7-HYBRID | local | `HYBRID_LADDER_SUPPORTED` H1–H5, **H6 ❌** | hybrid pooled **1.000**, large tails **1.000** at **33** labels; H6 cost delta +2.0 > +1.5; 13,419,648 ops | 0 |
| RSI-BOUND-5-DETECT-SYNTH | `97df3a202` | `DETECTION_TO_SOLVE_SUPPORTED` scoped | bands 1.000, tails 0.778, pooled 0.833 before ladder closure | 0 |
| RSI-BOUND-4-TIERED-COVER | `242a9976b` | `TIERED_COVER_SUPPORTED` | held-out bands 1.000; declared detection 2.58 labels | 0 |
| RSI-BOUND-3-NO-ERROR-BOUND | `43d9002aa` | `NO_ERROR_CERTIFICATION_BOUND_ESTABLISHED` | exact κ=4; no 1–3 cover | deterministic |
| RSI-GRAM-2-FEATURE-COMPOSITION | `49044e725` | `FEATURE_COMPOSITION_SUPPORTED` | 5 held-out compositions 1.000; random battery 0.404; in-library 0.940 | 0 |
| RSI-SCHEMA-2-VALIDATION | `8988a0e4c` | `VALIDATION_PLACEMENT_SUPPORTED` | fixed validation 18.58 % false; aligned 0; random-2 13.66 % | 0 |
| RSI-EXT-1-FALSIFICATION-CONTROL | `b961d7bfe` | `PILOT_FALSIFICATION_SEEDING_NOT_SUPPORTED` | blind minimality 1.000 vs pilot 0.858 | 0 |
| RSI-CRITIC-1-ADEQUACY | `60d5318ea` | `ADEQUACY_CRITIC_SUPPORTED` | 34/34 repair; 0/3,584 false | 0 |
| RSI-AUDIT-2/3 | `b3877b776`, `10512e3ee` | `AUDIT2_SOLVE_SUPPORTED`, `AUDIT3_MULTI_AXIS_SUPPORTED` | length/magnitude bands solved; unions refused | 0 |

**Standing status:** AGI NOT ESTABLISHED · RSI EXPERIMENTAL · LEVEL E NOT ESTABLISHED.
**External replications:** 0 across the program. Internal replay and cryptographic sealing are not
external replication.

## 2. Honest limitations carried forward

- All families are constructed; one host; one team.
- BOUND-6's ladder closure is a declared coverage fix, not a general discovery mechanism.
- BOUND-7's H6 cost prediction missed (+2.0 labels, not ≤1.5); it is reported, not rescued.
- The f=0 coincident boundary remains unsolvable by observation.
- Public visibility, stars, downloads and internal seals do not establish scientific truth.

## 3. Canonical evidence locations (local)

- BOUND-6: `CAIN42_RSI_BOUND6_LADDER_EDGE_2026-12-14/`
- BOUND-7: `CAIN42_RSI_BOUND7_HYBRID_2026-12-14/`
- BOUND-5 + addendum: `CAIN42_RSI_BOUND5_DETECT_SYNTH_2026-12-14/`
- GRAM-2: `CAIN42_RSI_GRAM2_FEATURE_COMPOSITION_2026-12-14/`
- SCHEMA-2: `CAIN42_RSI_SCHEMA2_VALIDATION_2026-12-14/`
- EXT-1: `CAIN42_RSI_EXT1_FALSIFICATION_CONTROL_2026-12-14/`
- CRITIC-1: `CAIN42_RSI_CRITIC1_ADEQUACY_2026-12-13/`
- AUDIT-2/3: `CAIN42_RSI_AUDIT2_*`, `CAIN42_RSI_AUDIT3_*`

Each package contains its preregistration, results, verifier, VERIFY_LOG, Merkle manifest and
signature. Every claim above must be traced to those files before publication.

## 4. Publication status

**Not externally deployed.** The authenticated surfaces exist (`gh` account `cainstudio`;
Hugging Face user `vicentenoriega`), but a complete secret/PII scan, full artifact inventory and
scientific consistency audit across the ~1,000 local directories were **not** completed in this
execution. Publishing a partial or unaudited package would violate the mission's own standard.
See `CAIN42_PUBLICATION_DEPLOYMENT_MANIFEST_2026-12-14.json` for intended repositories,
surfaces, and blockers.

## 5. Reproduction invitation (once deployed)

Each sealed study can be replayed from its frozen seeds with its `verify_*_offline.py`; no
credentials or network are required beyond the standard library. Independent results should be
submitted with environment, commit hash, verifier log and any mismatch. Invitations and
repository activity are not replications.
