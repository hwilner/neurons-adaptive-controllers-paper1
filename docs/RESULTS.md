# Results Register

This register is the paper-style home for the repository's results: completed
tables, pre-registered shell tables for authorized future work, and the figure
inventory. It is deliberately **qualitative**: the public release boundary
(see [RELEASE_BOUNDARY.md](RELEASE_BOUNDARY.md)) excludes datasets, derived
outputs, figures of empirical results, and numerical empirical claims from the
tracked tree, so every empirical table here is a structural placeholder until
a Scientific-Owner-approved evaluation plan (issue #17) and an appropriate
data boundary exist. This register complements — and does not duplicate — the
root `results.md`, an automatically maintained software-verification log that
records only test-suite outcomes, and [CURRENT_RESULTS_AND_DISCUSSION.md](CURRENT_RESULTS_AND_DISCUSSION.md),
which carries the narrative interpretation.

## Completed tables

**Table 1. Component status.** What the repository currently contains, and
what each component establishes.

| Component | Kind | Status | What it establishes |
|---|---|---|---|
| `OptimalController` (history-based predictor) | Model utility | Implemented; synthetically covered | Closed-form least-squares next-value prediction on a caller-supplied series; unidentifiable fits are rejected rather than scored |
| `AutoregressiveModel` (AR wrapper) | Model utility | Implemented; synthetically covered | The same fit exposed under its standard statistical label, without duplicated code |
| `PIDController` (proportional–integral–derivative reference) | Model utility | Implemented; synthetically covered | Deterministic coarse-grid gain selection with a held-out score; non-finite setpoints rejected |
| `StaticBaseline` (training-mean predictor) | Null model | Implemented; synthetically covered | The trivial yardstick every complex model must beat |
| `preprocess_spike_train` (binning + Gaussian smoothing) | Preprocessing utility | Implemented; synthetically covered | Bins tile the stated duration; each rate is measured over the interval its own bin covers; empty inputs return a zero rate |
| `compare_models` (comparison helper) | Comparison interface | Implemented; synthetically covered | Per-model results with failure isolation; common input validation happens before any model runs |
| Synthetic test suite | Verification | 18 tests, all passing | Interface contracts behave as specified on in-memory synthetic inputs |
| Public-boundary scanner + CI | Governance | Passing; enforced on every push and pull request | The documented data-free boundary is machine-checked, not only advised |
| Empirical evaluation on neural recordings | Research | Not implemented | Nothing — the research question is untested, not answered |

**Table 2. Software-correction record.** Defects found by reading the code
against its own documented contracts, confirmed by execution before the fix,
and covered by dedicated regression tests. Software-level only; no empirical
content.

| Defect | Consequence before the fix | Resolution | Regression coverage |
|---|---|---|---|
| Preprocessing spread a fixed bin count over the duration instead of laying out bins of the requested width, and truncated the bin count on exact multiples | Rates divided by the wrong interval; bin starts misreported; a bin silently dropped | Bins derived from requested width so they tile the duration; each rate measured over its own bin's interval; true bin starts returned | Per-bin width test, exact-multiple test, final-partial-bin test |
| The history model accepted series too short to identify the least-squares solve | A rank-deficient fit returned a perfect-looking held-out score settled by a minimum-norm convention rather than by the data | Minimum series length derived from the parameter count; unidentifiable fits raise `ValueError` | Unidentifiable-fit rejection test; shortest-identifying-series boundary test; training-split identification invariant test |

**Table 3. Validation record.** Verification runs of the cheap checks
(documented commands: `python -m unittest discover -s tests -v` and
`python tools/check_public_boundary.py`, the same two commands CI enforces on
every push to `main` and every pull request targeting it).

| Date | Branch | Environment | Test suite | Boundary scan | Notes |
|---|---|---|---|---|---|
| 2026-11-02 | `main` | Python 3.11, CPU | 18 passed, 0 failed | — | Recorded in root `results.md` (verification log) |
| 2026-12-01 | `main` | Python 3.12, CPU, NumPy | 18 passed, 0 failed (about a tenth of a second) | Passed | Clean-room reconstruction; all executed files bit-identical to the committed blobs |
| 2026-12-01 | `chore/daily-2026-10-19-neurons-adaptive-controllers` | — | Identical code and test blobs to `main` (verified by Git blob identity), so the same suite result applies | — | Branch differs from `main` only in lacking the root verification log |

## Pre-registered shell tables

Empty by design. No row may be filled until issue #17 (Scientific-Owner-gated
empirical evaluation plan) is approved, its drafting cards #18 (data-boundary
statement), #19 (approval statement), and #20 (planning template) are
complete, and an appropriate data boundary exists. Filling a shell requires a
new row here, a completed authorizing issue, and material that stays outside
the public tree unless the boundary is formally amended.

**Table 4. Held-out prediction comparison for a specified neural signal
(shell — authorized by issue #17, planning cards #18–#20).**

| Model | Parameters | Held-out score | Uncertainty | Beats `StaticBaseline`? |
|---|---|---|---|---|
| _Pending gated plan_ | | | | |

**Table 5. Control-interpretation variable checklist (shell — authorized by
issue #17).**

| Required variable | Measured or manipulated? | Non-control explanations considered? |
|---|---|---|
| Goal / setpoint | _Pending gated plan_ | |
| Measured quantity | _Pending gated plan_ | |
| Error signal | _Pending gated plan_ | |
| Output / action | _Pending gated plan_ | |
| Feedback route | _Pending gated plan_ | |

## Figures

**Figure 1.** Concept schematic of the feedback loop behind controller-style
modeling (committed illustration, `docs/figures/01-concept-schematic.png`;
editable Mermaid source and reading guide in `docs/concept_figure.md`). This
is a planning illustration, not a result figure.

No result figures exist, and none are planned inside the public tree: the
release boundary excludes figures of empirical results, and
`docs/figures/` is an owner-approved exemption for generated illustrations
only. Any future empirical figure belongs outside the public tree until the
gated plan (#17) and an approved data boundary say otherwise.

## Provenance and null-result policy

- Every quantitative value ever reported from this repository is a software
  output measured on an in-memory synthetic input, not a scientific result;
  scores must say so wherever they are shown (METHODS.md hygiene rule 6).
- Non-supportive outcomes are results and must be reportable: a parametric
  model that fails to beat `StaticBaseline` on held-out data is evidence
  against its assumptions, and such an outcome would be recorded here, not
  suppressed (METHODS.md, parametric-vs-non-parametric rule 4).
- A fit the data cannot identify is rejected rather than scored
  (METHODS.md design decision 3); shell tables may therefore remain partially
  empty by design and must never be filled with convention-set values.
- This register records what is **not** established as carefully as what is:
  no biological goal, setpoint, error signal, feedback pathway, action
  pathway, causal relationship, predictive usefulness on neural data,
  generalization, robustness, or advantage over alternatives has been shown.
