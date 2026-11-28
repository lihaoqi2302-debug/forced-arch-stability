# Certificates and replay packages

| Evidence | Entry point |
| --- | --- |
| Eq. (14), exact binary-rational parameter endpoints | [round 202 parameter interval](Critical_Certificates/round202/parameter_interval.json) |
| Selected full-space local crossing and spectral count | [round 162 result](Critical_Certificates/round162/result128.json) |
| Direct localization for the two coefficient controls | [round 313 summary](Critical_Certificates/round313/summary.json) |
| Local strict convexity with stated verification scope | [round 316 uniform convexity bounds](Critical_Certificates/round316/uniform_convexity.json) |

## Replays

| Package | Run from the extracted directory | Scope |
| --- | --- | --- |
| [Round 304](Portable_Replays/exact_second_derivative_replay.zip) | `python run.py fresh-output` | Exact directional derivatives from frozen flow enclosures. Python 3.12 standard library. |
| [Round 315](Portable_Replays/full_path_replay.zip) | `python run.py fresh-output` | Path spectral certificates with frozen initial flows and coefficient bounds. Python 3.12, NumPy 2.3.5, python-flint 0.9.0. |
| [Round 268](Portable_Replays/background_controls_replay.zip) | `python -I reproduce.py --forbid-root ORIGINAL_RESEARCH_ROOT` | Four fresh 160-bit six-dimensional flows from seeded orbit certificates. Use the pinned requirements in the ZIP. Pass the absolute path to the research tree to block. On a machine without that tree, pass an absolute path outside the extracted package. |

Read each archive's README before running. Start with a fresh extraction and use a fresh output directory where requested.

`SHA256SUMS` lists hashes of the preprint, supplement, figure assets, certificates and replay archives. From the repository root, run `sha256sum -c SHA256SUMS` on Linux or `shasum -a 256 -c SHA256SUMS` on macOS. File integrity checks establish which bytes were distributed. The technical supplement explains the mathematical claims and their scope.
