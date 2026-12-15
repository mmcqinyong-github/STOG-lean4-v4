# STOG-lean4-v4: AnchoredRegret

Lean 4 formalization accompanying the manuscript *Timing Changes the Winner:
A Feedback-Causal Evaluation of Adaptive Forecast Mixtures* (v4).

## Files

| File | Content |
|---|---|
| `anchored_regret/AnchoredRegret.lean` | One-step potential inequality and static-expert regret bound for exponential weights with arbitrary positive priors, for losses in `[0,1]` |
| `anchored_regret/AnchoredRegret_Audit.lean` | `#print axioms` for the five declarations |
| `anchored_regret/anchored_regret_compile.log` | Compilation log |
| `anchored_regret/anchored_regret_axioms.log` | Axiom audit output |

The five declarations depend only on `propext`, `Classical.choice`, and
`Quot.sound`; there is no `sorryAx`. The bound covers bounded transformed
losses against a static expert comparator. It does not assert raw-MSE regret,
Fixed Share tracking regret, dynamic regret, or an oracle gap.

## Toolchain

Lean 4 `leanprover/lean4:v4.35.0-rc3` with Mathlib at commit `c20717e`.

## Check

Place `AnchoredRegret.lean` and `AnchoredRegret_Audit.lean` in a Lean 4 project
with Mathlib at the pinned commit and run:

```bash
lake env lean AnchoredRegret_Audit.lean
```

## Companion repository

Experiment code, result tables, figures, and the manuscript source are in
`https://github.com/mmcqinyong-github/STOG-v4`.
