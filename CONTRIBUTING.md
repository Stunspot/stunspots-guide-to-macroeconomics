# Contributing

Thanks for your interest in improving *Stunspot’s Guide to Macroeconomics*. This repository is a curated canon. Suggestions, typo fixes, broken-link reports, source-quality notes, and clarity improvements are welcome. Contributions are provided under the same license unless otherwise agreed in writing.

## OKF v0.3 & Deterministic Rebuilds

- `knowledge-packs/by-report/` is the OKF v0.3 knowledge bundle root (`index.md`, `log.md`, and canonical reports).
- After editing any canonical report, run `python scripts/build_and_verify.py --build` and `python scripts/build_and_verify.py --check` to regenerate `by-report/index.md`, compiled packs, and the omnibus without drift.
