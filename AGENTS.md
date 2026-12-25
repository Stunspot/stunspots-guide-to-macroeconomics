# AGENTS.md — Stunspot’s Guide to Macroeconomics

This repository hosts **Stunspot’s Guide to Macroeconomics** (A model-facing macroeconomics canon for monetary systems, liquidity regimes, financial instability, and institutional strategy.; `v1.2`, `CC BY 4.0`) — an **Open Knowledge Format (OKF) v0.3** model-facing canon containing `13` canonical source reports (`11` `Reference`, `2` `Playbook`), `4` compiled volume packs, and `1` complete omnibus.

## Consuming This Canon
- **OKF v0.3 bundle root:** [`knowledge-packs/by-report/`](./knowledge-packs/by-report/) (`index.md`, `log.md`, and canonical source reports).
- **Web / HTTP index:** [`docs/llms.txt`](./docs/llms.txt) (published at `https://stunspot.github.io/stunspots-guide-to-macroeconomics/llms.txt`).
- **One-tier rule:** Load **one** packaging tier per workspace or RAG index (`by-report/`, `compiled-packs/`, or `omnibus/`). Never index source reports and compiled packs together without deduplication.
- **Selective lens activation:** Activate only the 1–3 relevant domain lenses needed for the user's question rather than reciting full taxonomies.
- **Reality wins:** Current primary sources, measured empirical facts, applicable law, and licensed domain experts always outrank static canon prose.

## Editing & Verification Rules
1. **Canonical authority:** Edit canonical prose ONLY in `knowledge-packs/by-report/[a-z]-*.md`. Never hand-edit `knowledge-packs/by-report/index.md`, `knowledge-packs/compiled-packs/*.md`, or `knowledge-packs/omnibus/*.md` — they are deterministically generated.
2. **OKF v0.3 frontmatter:** Keep `okf_version: "0.3"` quoted as a string in `by-report/index.md`, keep `by-report/log.md` free of YAML frontmatter, use `Reference` or `Playbook` for report `type`, and never fabricate `human:` verification entries.
3. **Line endings & custody:** Keep pure UTF-8 LF (`\n`) on all text files; do not alter [`LICENSE.md`](./LICENSE.md) terms without maintainer authorization.
4. **Mandatory rebuild & verification before committing or opening a PR:**
   ```bash
   python3 -B scripts/build_and_verify.py --build
   python3 -B scripts/build_and_verify.py --check
   ```

## Automated CI Gates
- [`.github/workflows/line-ending-policy.yml`](./.github/workflows/line-ending-policy.yml) — enforces pure LF line endings.
- [`.github/workflows/verify-canon.yml`](./.github/workflows/verify-canon.yml) — runs `scripts/build_and_verify.py --check` in both zero-dependency and PyYAML modes.
