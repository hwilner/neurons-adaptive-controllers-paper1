# Neurons as Adaptive Controllers

This independent research repository contains controller-style time-series utilities and synthetic tests. It is an early methods prototype, not a completed empirical neuroscience study.

## Introduction

Do neurons, or neural systems, behave like adaptive controllers? This repository approaches that question from the methods side: it retains a small set of transparent, controller-style time-series utilities — a linear history-based predictor, an autoregressive wrapper, a PID-style reference, and a mean baseline — together with event-time binning and Gaussian smoothing helpers and a common comparison interface. Everything operates on caller-supplied one-dimensional series in memory; nothing here loads data or produces research outputs. The full motivation and background are in [docs/INTRODUCTION.md](docs/INTRODUCTION.md).

The repository's current answer to its research question is deliberately narrow: the software exists and passes its synthetic checks, but the empirical question — whether neural systems are adaptive controllers — is **untested**, not answered positively or negatively. No neural recording, benchmark, figure, or observed neural outcome is part of this project.

## Extended introduction

[docs/EXTENDED_INTRODUCTION.md](docs/EXTENDED_INTRODUCTION.md) walks through both halves of the question for readers new to neuroscience or to control theory: what a feedback control loop is (setpoint, error, controller, plant), what would have to be measured to claim a neuron implements one, and why prediction alone cannot establish a feedback mechanism.

![Concept figure: the feedback loop behind controller-style modeling](docs/figures/01-concept-schematic.png)

**Figure 1.** A feedback control loop: a controller compares a measured quantity against a setpoint, and the difference — the error — drives the next action. The dotted branch is the part this repository actually implements (using recent values of a series to predict the next value); no claim is made that any recorded neuron implements the full loop. Editable Mermaid source and reading guide: [docs/concept_figure.md](docs/concept_figure.md).

## Materials and methods

All retained code is pure NumPy, deterministic (closed-form least squares, chronological splits, a fixed gain grid — no randomness anywhere in the code path), and validated through a single finite-series funnel. Key design decisions, with reasons, are documented in [docs/METHODS.md](docs/METHODS.md):

1. **Closed-form least squares instead of gradient descent** — deterministic and bit-reproducible; `learning_rate` is inert configuration retained for interface compatibility.
2. **Chronological 70/30 split, never a shuffled split** — shuffling a time series leaks future information into training.
3. **A fit the data cannot identify must raise, not report a score** — the minimum series length is derived from the parameter count (`history_length + 1` weights on an identified training split with held-out values remaining), so a rank-deficient solve is rejected instead of returning a score fixed by a minimum-norm convention.
4. **A trivial mean baseline is included in every comparison** — a complex model that cannot beat the training mean has negative justification.
5. **Undefined scores report `nan` rather than a fabricated value** (e.g., a constant target makes the coefficient of determination undefined).
6. **Honest reporting** — scores from this code are software outputs, not scientific evidence.

The repository is planned and tracked as atomic GitHub issues with task-keys, size estimates, and dependency notes (no separate gantt file):

| Issue | Task | Size | Depends on | State |
|---|---|---|---|---|
| #1–#4 | Archive completed utilities, validation coverage, documentation clarifications, and edge-case proposals | XS–S | — | Closed |
| #5 | Earlier gated held-out evaluation plan | Gated | — | Closed (superseded by #17) |
| #6–#7 | Archive synthetic-prototype status and the public release boundary | XS | — | Closed |
| #8–#9 | Document the finite-series contract and per-model comparison failure handling | XS | — | Closed |
| #10–#14 | Synthetic edge-case tests: empty events, event-duration validation, prediction before fitting, non-finite PID setpoint, constant-target score contract | S | — | Closed |
| #15 | Review integration of the validation contract | S | #8, #9, #11, #12, #13 (all closed — now reviewable) | Open |
| #16 | Verify integration of the new synthetic edge-case tests | S | #10, #11, #12, #13, #14 (all closed — now reviewable) | Open |
| #17 | Prepare a Scientific-Owner-gated empirical evaluation plan (umbrella; planning prose only) | M | No task prerequisite; gated on maintainer approval | Open |
| #18 | Draft the data-boundary statement for evaluation planning | XS | No task prerequisite | Open |
| #19 | Draft the Scientific Owner approval statement for evaluation planning | XS | No task prerequisite | Open |
| #20 | Define the evaluation planning template | S | #19, #18 | Open |
| #21 | Continuous-time state-space reformulation with sliding-mode observers | Phase 2 | No task prerequisite (proposal) | Open |
| #22–#24 | Measure per-bin rates over true bin intervals, reject unidentifiable history fits, enforce tests and boundary check in CI | S–M | — | Closed |

## Results

The current result is a working **synthetic methods prototype** — a software-level result, not an empirical one.

**Table 1. Research status.** Completed work and its outcome, as of the current `main`.

| Completed work | Outcome |
|---|---|
| History-based predictor, autoregressive wrapper, PID-style reference, and mean baseline | Implemented as in-memory software utilities for caller-supplied one-dimensional series. |
| Event-time binning and Gaussian smoothing utility | Implemented and covered by deterministic synthetic tests. |
| Synthetic model-interface tests | Passed for defined valid inputs, invalid histories, non-finite values, returned comparison structures, per-bin rate widths, and fits the data cannot identify. |
| Empirical neural-data evaluation | Not implemented; no dataset, benchmark, figure, or observed result is included. |

The paper-style results register — completed status and validation tables, pre-registered shell tables for the gated future evaluation, and the figure inventory — is [docs/RESULTS.md](docs/RESULTS.md). Narrative interpretation and limits are in [docs/CURRENT_RESULTS_AND_DISCUSSION.md](docs/CURRENT_RESULTS_AND_DISCUSSION.md). The root [results.md](results.md) is an automatically maintained software-verification log (test-suite outcome only); it is not a scientific result, and it is kept separate from the register.

**Current conclusion:** the repository has a working synthetic methods prototype. It has not established that neurons or neural systems behave as adaptive controllers, and it has no empirical success or failure result to report.

## Contents

| Path | Contents |
|---|---|
| `src/control_models.py` | Controller-style models, preprocessing, and comparison helpers. |
| `tests/` | Synthetic, file-free unit tests. |
| `tools/check_public_boundary.py` | Tracked-file release-boundary scanner. |
| `.github/workflows/ci.yml` | Continuous integration running the test suite and the boundary scanner. |
| `docs/` | Research status, methods scope, deferred directions, results register, and contribution guidance. |
| `requirements.txt` | Runtime requirement for retained model utilities. |

## Getting started

Install the declared runtime requirement in an isolated environment, then run:

```bash
python -m pip install -r requirements.txt
python -m unittest discover -s tests -v
python tools/check_public_boundary.py
```

The same two checks run in CI on every push to `main` and on every pull request targeting `main`, so a green CI run means the documented gate passed.

## Keywords

Adaptive control, control theory, time-series modeling, autoregression, PID control, synthetic testing, independent research.

## Contributing

Contributions are welcome. Useful work includes test coverage, numerical validation of the data-free utilities, documentation, interface design, and carefully scoped empirical-evaluation proposals. Please read [CONTRIBUTING.md](CONTRIBUTING.md) and the [research status](docs/STATUS_AND_PLAN.md).

## Documentation

- [Introduction for new readers](docs/INTRODUCTION.md)
- [Extended introduction for readers new to neuroscience and control theory](docs/EXTENDED_INTRODUCTION.md)
- [Methods and contributor guide](docs/METHODS.md)
- [Results register](docs/RESULTS.md)
- [Current results and discussion](docs/CURRENT_RESULTS_AND_DISCUSSION.md)
- [Research status and plan](docs/STATUS_AND_PLAN.md)
- [Methods scope](docs/METHODS_SCOPE.md)
- [Deferred and dropped directions](docs/DEFERRED_AND_DROPPED_DIRECTIONS.md)
- [Release boundary](docs/RELEASE_BOUNDARY.md)

## License

See [LICENSE](LICENSE).
