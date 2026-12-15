# Conditional quantum compatibility in perturbative gravity

## Preferred journal citation

Published 12 December 2026 · Open access

Germund Johansson, [Vacuum Source Assignment and Conditional Quantum Compatibility in Perturbative Gravity](https://doi.org/10.1142/S2424942426500209), *Reports in Advances of Physical Sciences* **10**, 2650020 (2026).

[Publisher supplement](https://www.worldscientific.com/doi/suppl/10.1142/S2424942426500209) · [S1 (PDF)](https://www.worldscientific.com/doi/suppl/10.1142/S2424942426500209/suppl_file/s2424942426500209_sm01.pdf) · [Calculation code (ZIP)](https://www.worldscientific.com/doi/suppl/10.1142/S2424942426500209/suppl_file/s2424942426500209_sm02.zip)

**Earlier preprint** — [Vacuum source assignment and quantum compatibility in the Standard Model with perturbative gravity](https://doi.org/10.5281/zenodo.22687033) (Zenodo v4.1.0, 10 September 2026). Cite this version for its own text, calculations and files. [Version history](https://doi.org/10.5281/zenodo.21590692)

[Article summary and earlier editions](https://johansson.digital/additional-papers/provenance-typed-source-law)

## What the paper establishes

The calculation follows a massive scalar coupled to gravity through two loops. The local construction assumes a fixed matter reference, a prescribed source rule, independent gravitational inputs, anomaly restoration and matching. Loop and effective field theory (EFT) orders are each fixed and finite. Pure gravitational and genuinely mixed terms remain. At matched physical inputs the result agrees with ordinary EFT. Application to the interacting Standard Model remains conditional. The construction does not derive the physical selector, predict the observed cosmological constant or yield a new observable prediction.

The rule identifies the local curvature-independent matter baseline and its covariant volume terms. It preserves physical phase differences, state dependence and curvature response.

The two-loop example checks overlapping subdivergences and the transport of renormalization-group running. The field-content check in the supplement has a narrower role than an interacting Standard Model calculation.

## Domain and limits

The local compatibility statement assumes a trivializable perturbative gauge/spin sector, no physical boundary, the ordinary anomaly-restoration host, a specified infrared prescription, sufficient auxiliary counterterms, and complete functional transport and matching under admitted analytic, perturbatively invertible changes of presentation. Each loop and EFT output order is fixed separately.

An extension to arbitrary global sectors, physical boundaries or nonperturbative gravity would need additional input.

The comparison in the September preprint retains the full phase-energy increment. An equal numerical offset in a daughter equation alone is not evidence for a distinct calibrated local response: matching the physical parent removes that local discrepancy on a common admitted history. This statement does not establish global equivalence of the compared theories.

## Relation to Source Assignment and earlier Governance records

- [Source Assignment](19_source_assignment.md), [10.1142/S2424942426500155](https://doi.org/10.1142/S2424942426500155), is the separate published conditional local source-split theorem.
- Article 2650020 takes the source rule as input. The first paper’s H04 condition retains its original meaning.
- [Governance Bridge](01_governance_bridge.md) remains the historical architecture and priority record.
- [Governance-UV v1.2.0 / CFI Section 6.2](05_uv_anchor.md) remains superseded as the radiative-stability foundation and response-production anchor.

## Original v1 and provenance

- **Original title:** A provenance-typed source law for exact vacuum zero modes: All-order matter radiative stability and boundary codescent
- **Original version:** v1.0.0, 26 July 2026
- **Original version DOI:** [10.5281/zenodo.21590693](https://doi.org/10.5281/zenodo.21590693)
- **Original OSF project:** [pvhyz](https://osf.io/pvhyz/overview)
- **Original frozen OSF registration:** [t4c92](https://osf.io/t4c92/overview)

The original record preserves its own assumptions, matter-side construction and timestamp. Its conditional finite-order/finite-composition and boundary-codescent statements belong to that version. The July timestamp does not date the later v4.1 calculations or proofs, and the v1 registration is not a registration of v4.1. For the journal result, use article 2650020 and its own S1.

## Reproduce the journal calculations

Open the [publisher supplement](https://www.worldscientific.com/doi/suppl/10.1142/S2424942426500209). Download S1 and the code ZIP. Extract the ZIP, then enter the directory containing `README.txt` and `SHA256SUMS.txt`. From there, using Python 3.12 and a fresh environment on Linux:

```sh
sha256sum -c SHA256SUMS.txt
python3 -m venv .venv
.venv/bin/python -m pip install -r calculations/requirements.txt
.venv/bin/python calculations/run_checks.py --output replay_local
```

For Windows commands, see the included README. Use an unused output directory. Inspect `replay_summary.json` and compare the six program JSON files with `calculations/replay_integrated_2026-10-28/`. The summary also records environment and timing. Replaying supplied scripts checks reproducibility, without independently validating the proofs.

The [September archive](https://doi.org/10.5281/zenodo.22687033) contains its own manuscript, S1 and programs.

The technical companion in the original v1 deposit is a separate historical supporting file, author-controlled and AI-assisted, with no independent-review or external-certification status. It should not be described as the v4.1 supplement.
