# CAIN-42 Master Evidence Index

Public, minimal, independently inspectable index of the currently verified CAIN-42 research
frontier (2026-12-14).

**Status: AGI: NOT ESTABLISHED · RSI: EXPERIMENTAL · LEVEL E: NOT ESTABLISHED**

- **Newest (2026-12-16): SEQREC-1** — seven self-training updates scored 43% higher than one at
  equal steps, and 28% higher than one given 1.4 times the steps (10 of 10 seeds, sealed OEIS
  sequences). Seven against three was only +6.8%, **not supported**. Timing of the single update
  was not tested. It is repeated self-training, not an improver improving itself. Internal study.
  Package: <https://github.com/cainstudio/cain42-seqrec-1-self-training>
- **Also new (2026-12-16): MERT-3** — feedback did not help with 80 practice tasks and did with
  4,000 (all 5 planned tests supported), but spending the same work directly on the test beat it
  by 12 to 41 points. Artificial worlds, internal study. Package: <https://github.com/cainstudio/cain42-mert-3-feedback-study>
- **Also new (2026-12-16): V12** — letting each version teach the next beat improving once by 1.06
  tasks per 100, but nothing measurable was gained after generation 3 (**not supported**). The
  starting engine, given the same compute directly, solved more. Internal study. Package:
  <https://github.com/cainstudio/cain42-superorganism-v12-compounding-study>
- **Also new (2026-12-16): ONJOB-1** — learning on the job solved 9 to 14 more tasks per 100 in
  three domains, but the recursive loop gave **no benefit** (-1.3 points). Internal study.
  Package: <https://github.com/cainstudio/cain42-onjob-1-learning-study>
- Newer studies are listed on the [project profile](https://github.com/cainstudio). Entries below
  date from 14 December 2026 or earlier, including any marked "Newest".
- Latest frontier: RSI-BOUND-6 (`LADDER_EDGE_SUPPORTED`, pooled declared 1.000, large tails
  1.000) and RSI-BOUND-7 (`HYBRID_LADDER_SUPPORTED`, H6 cost miss reported).
- **New (2026-12-14): RSI-RESID-3** — the static-best-arm ceiling held (H1 FAIL: solve tied 0.8529,
  efficiency lost 0/16 paired seeds) while a structural residual audit passed bounded (H2: 36/40 traps,
  16/20 zero-mean parity traps the magnitude certificate accepted, 10.2% clean false rejection).
  Follow-up pilots RESID-4/5 are partial (registration refused). Package:
  <https://github.com/cainstudio/cain42-rsi-resid3-2026-12-13> · Discussion:
  <https://github.com/cainstudio/CAIN-42-Superorganism/discussions/5>
- **Newest (2026-12-14): RSI-RESID-6** — depth-3 composition breaks the static solve ceiling:
  solve `0.8529 → 0.9412` (`+3` tasks, `p=3.05e-05`) at `5.27×` ops. **Efficiency FAIL** (`−0.4031`);
  capability-only. Package: <https://github.com/cainstudio/cain42-rsi-resid6-2026-12-14> ·
  Discussion: <https://github.com/cainstudio/CAIN-42-Superorganism/discussions/6>
- **Newest (2026-12-14): RSI-RESID-7** — budgeted depth-3 keeps the `+3` solves and cuts cost
  from `5.27×` to `1.057×`: solve `0.8529 → 0.9412` (`p=3.05e-05`), efficiency `+0.0817`, and a
  compute-matched generic beam gains `0`. Package:
  <https://github.com/cainstudio/cain42-rsi-resid7-2026-12-14> · Discussion:
  <https://github.com/cainstudio/CAIN-42-Superorganism/discussions/7>
- **Newest (2026-12-14): RSI-LINEAGE-1 + CAIN-RSI-Bench v1** — a protected 5-tier benchmark and
  the lineage test. Discovery raises protected `0.348 → 0.913`, but at `2.66×` ops and with no
  successor improvement (`G1`/`G2` never beat `G0`). **Outcome B: first-order mechanism gain
  only.** Package: <https://github.com/cainstudio/cain42-rsi-bench-lineage1-2026-12-14> ·
  Discussion: <https://github.com/cainstudio/CAIN-42-Superorganism/discussions/8>
- **Newest (2026-12-14): RSI-LINEAGE-1 Stage 2b** — Stage 2a amended (lost evaluator
  reconstructed and pinned), 2 lineages × G0–G2 within 100M ops/generation. The dev-selected
  mechanism scores `1.000` on dev but `0.125` on protected vs the `0.625` baseline; G1/G2 do not
  beat the baseline. **Verdict: `NOT_SUPPORTED`** (dev/protected shift). Package:
  <https://github.com/cainstudio/cain42-rsi-lineage1-stage2b-2026-12-14> · Discussion:
  <https://github.com/cainstudio/CAIN-42-Superorganism/discussions/9>
- External offline review: **1 signed**. Amanda's [signed paid review](https://github.com/cainstudio/cain-42-external-review-ledger) of 8 December 2026 reports 165 offline checks passed across 100 public repositories.
- External reproductions: **1 signed and published**, by [Darla Brown](https://zenodo.org/records/25246277) on 15 December 2026, of the frozen
  KSR-81R engine ([record](https://github.com/cainstudio/cain-43-independent-reproduction/tree/main/external_reproductions/2026-12-15-darla-brown)); the run output is not public yet. The studies in this index are
  internal unless a row says otherwise. Internal replay and cryptographic sealing are not external
  replication.
- The index lists each study's result, limitations, and canonical local evidence package.
- Reproduction: each sealed study ships a `verify_*_offline.py`; run it from the package with
  the frozen seeds. No credentials are required.
- Full repository deployment is staged; this repository carries only the verified index and
  manifest. Scientific claims must be traced to the sealed packages before reuse.

See `INDEX.md` and `DEPLOYMENT_MANIFEST.json`.

## What is CAIN-42?

See [WHAT_IS_CAIN42.md](WHAT_IS_CAIN42.md) for the definition, demonstrated capabilities, limits and standing status.
