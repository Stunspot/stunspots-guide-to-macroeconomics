# Manifest — Stunspot’s Guide to Macroeconomics

Updated: 2026-12-24  
Version: 1.2 (2026-12-24, OKF v0.3; v1.1 reconciliation: 2026-12-22; initial v1.0 release: 2026-06-27)  
Repository: <https://github.com/Stunspot/stunspots-guide-to-macroeconomics>

This manifest records the complete public repository structure, source-to-output mappings, operational artifact inventory, and knowledge-pack organization for *Stunspot’s Guide to Macroeconomics*. All **59 tracked repository files** are explicitly accounted for in this manifest.

## Citation and Archive

**DOI:** https://doi.org/10.5281/zenodo.21039281  
**Zenodo Record:** https://zenodo.org/records/21039281

## Directory Policy

- `docs/` is navigation, GitHub Pages metadata, brand assets, and usage guidance.
- `knowledge-packs/by-report/` contains the 13 individual canonical source reports.
- `knowledge-packs/compiled-packs/` contains the 4 deterministically compiled upload packs.
- `knowledge-packs/omnibus/` contains the whole-corpus bundle.
- `docs/reports/` is intentionally not used.

## Counts

- Total tracked repository files: **59**
- Root metadata, governance, and housekeeping files: **16**
- GitHub templates and CI workflow files (`.github/`): **7**
- Docs navigation, layout, style, and brand asset files (`docs/`): **14**
- Build and verification script (`scripts/build_and_verify.py`): **1**
- Knowledge-pack index file (`knowledge-packs/README.md`): **1**
- OKF v0.3 bundle reserved files (`knowledge-packs/by-report/index.md`, `log.md`): **2**
- Source reports (`knowledge-packs/by-report/`): **13**
- Operational Canon Artifact IDs (`A-ONT` through `M-STR`): **13**
- Compiled packs (`knowledge-packs/compiled-packs/`): **4**
- Omnibus files (`knowledge-packs/omnibus/`): **1**
- Unclassified files: **0**

## Public Repository Files

### Root Metadata, Governance, and Housekeeping Files (16)

- `.editorconfig` — cross-editor indentation, charset, and LF newline rules.
- `.gitattributes` — Git text normalization (`eol=lf`) and binary rules.
- `.gitignore` — local editorial and editor cruft exclusions.
- `CHANGELOG.md` — versioned release change history.
- `CITATION.cff` — structured academic and dataset citation metadata.
- `CONTRIBUTING.md` — contribution scope and pull-request guidelines.
- `LICENSE.md` — Creative Commons Attribution 4.0 International (CC BY 4.0) license and no-warranty notice.
- `MANIFEST.md` — human-readable complete file manifest and source-to-output map.
- `README.md` — public repository orientation and canon sequence.
- `SECURITY.md` — sensitive corpus-hygiene and security reporting policy.
- `STATUS.md` — release maturity, canon inventory, and usage boundaries.
- `SUPPORT.md` — repository issue-routing and reader support pointers.
- `manifest.json` — machine-readable repository and corpus manifest.
- `AGENTS.md` — cross-harness agent operating contract for consuming and maintaining the canon.
- `context7.json` — Upstash Context7 deduplicated documentation indexing config.
- `.zenodo.json` — Zenodo archival release metadata schema (`cc-by-4.0`).

### GitHub Templates and CI Workflows (7)

- `.github/ISSUE_TEMPLATE/broken-link-or-file-issue.yml` — issue template for broken links or file anomalies.
- `.github/ISSUE_TEMPLATE/config.yml` — GitHub issue chooser configuration.
- `.github/ISSUE_TEMPLATE/source-quality-or-citation-note.yml` — issue template for citation or domain-accuracy notes.
- `.github/ISSUE_TEMPLATE/typo-or-clarity-fix.yml` — issue template for prose or formatting fixes.
- `.github/pull_request_template.md` — pull-request checklist template.
- `.github/workflows/line-ending-policy.yml` — automated CI gate enforcing repository LF line-ending hygiene.
- `.github/workflows/verify-canon.yml` — automated CI gate running `scripts/build_and_verify.py --check` (zero-dependency and PyYAML modes).

### Docs Navigation, Layouts, Styles, and Brand Assets (14)

- `docs/_config.yml` — GitHub Pages site configuration.
- `docs/_layouts/default.html` — GitHub Pages HTML layout template with Schema.org `Dataset` JSON-LD.
- `docs/llms.txt` — `llmstxt.org` machine-readable canon index.
- `docs/robots.txt` — crawler directives and `sitemap.xml` pointer.
- `docs/assets/brand/coldwire-bg.jpg` — GitHub Pages background texture asset.
- `docs/assets/brand/pages-hero.png` — GitHub Pages landing-page hero banner.
- `docs/assets/brand/readme-hero.jpg` — JPEG variant of repository hero banner.
- `docs/assets/brand/readme-hero.png` — repository README hero banner.
- `docs/assets/brand/social-preview.png` — GitHub social-preview OpenGraph banner.
- `docs/assets/css/style.css` — GitHub Pages stylesheet.
- `docs/canon-map.md` — report sequence, Canon Artifact map, and conceptual arc.
- `docs/how-to-use-this-canon.md` — practical human and AI/RAG usage guide.
- `docs/index.md` — documentation landing page.
- `docs/knowledge-packs.md` — upload-format and knowledge-pack guide.

### Knowledge Corpus Index (1)

- `knowledge-packs/README.md` — directory index of source reports, compiled packs, and omnibus.

## Source Reports (13)

- `A` (`A-ONT`) — `knowledge-packs/by-report/a-monetary-ontology-and-economic-reality-models.md`
- `B` (`B-LIQ`) — `knowledge-packs/by-report/b-liquidity-physics-and-global-capital-flow-dynamics.md`
- `C` (`C-REG`) — `knowledge-packs/by-report/c-macro-causal-architecture-and-economic-regime-theory.md`
- `D` (`D-CBI`) — `knowledge-packs/by-report/d-central-banking-systems-and-monetary-intervention-architecture.md`
- `E` (`E-FIS`) — `knowledge-packs/by-report/e-fiscal-states-sovereign-debt-and-political-capital-allocation.md`
- `F` (`F-CRD`) — `knowledge-packs/by-report/f-banking-systems-credit-allocation-and-financial-intermediation.md`
- `G` (`G-APR`) — `knowledge-packs/by-report/g-asset-pricing-regimes-and-cross-market-liquidity-transmission.md`
- `H` (`H-GEO`) — `knowledge-packs/by-report/h-global-trade-systems-currency-hierarchies-and-geoeconomic-power.md`
- `I` (`I-INV`) — `knowledge-packs/by-report/i-innovation-finance-venture-liquidity-and-speculative-capital-formation.md`
- `J` (`J-NAR`) — `knowledge-packs/by-report/j-information-liquidity-narrative-markets-and-attention-allocation-systems.md`
- `K` (`K-CRI`) — `knowledge-packs/by-report/k-financial-instability-crisis-cascades-and-systemic-collapse-mechanics.md`
- `L` (`L-DIA`) — `knowledge-packs/by-report/l-macro-diagnostics-regime-detection-and-economic-intelligence-systems.md`
- `M` (`M-STR`) — `knowledge-packs/by-report/m-institutional-macro-strategy-adaptive-positioning-and-strategic-coordination.md`

## Compiled Packs (4)

- Volume 1 (`A`–`C`) — `knowledge-packs/compiled-packs/knowledge-macroeconomics-vol-1-a-c-foundations-of-monetary-reality-liquidity-and-economic-causality.md`
- Volume 2 (`D`–`F`) — `knowledge-packs/compiled-packs/knowledge-macroeconomics-vol-2-d-f-monetary-governance-institutional-control-and-policy-transmission.md`
- Volume 3 (`G`–`I`) — `knowledge-packs/compiled-packs/knowledge-macroeconomics-vol-3-g-i-market-structure-asset-regimes-and-capital-coordination.md`
- Volume 4 (`J`–`M`) — `knowledge-packs/compiled-packs/knowledge-macroeconomics-vol-4-j-m-information-systems-strategic-signaling-and-narrative-liquidity.md`

## Omnibus (1)

- Complete Omnibus (`A`–`M`) — `knowledge-packs/omnibus/knowledge-macroeconomics-omnibus.md`

## Source Authority Notes

- Source reports in `knowledge-packs/by-report/` are the canonical individual units.
- Compiled packs and the omnibus are deterministically compiled with verbatim inclusion of all 13 source report bodies.
- Report M unifies all 13 operational Canon Artifact IDs (`A-ONT` through `M-STR`) through a Unified Canon Artifact Registry and Lens-Trigger Routing Matrix.
- `MANIFEST.md` and `manifest.json` account for 100% of tracked repository files; no local absolute source paths are included in the public repository.

## OKF v0.3 Bundle Metadata & Build Tooling (`v1.2`)

- `knowledge-packs/by-report/index.md` — OKF v0.3 bundle root metadata (`okf_version: "0.3"`, `license: CC-BY-4.0`) and catalog (`5 KB`)
- `knowledge-packs/by-report/log.md` — OKF chronological update log (`1 KB`, no frontmatter)
- `scripts/build_and_verify.py` — deterministic pack compiler and parity/OKF verifier (`--build` / `--check`)
