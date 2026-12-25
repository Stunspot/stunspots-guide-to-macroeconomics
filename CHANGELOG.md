# Changelog

## v1.2 — 2026-12-24

Open Knowledge Format (OKF) v0.3 native bundle adoption, inter-report concept graph cross-linking, and deterministic build/parity verification across all packs and manifests.

- **OKF v0.3 Native Knowledge Bundle (`knowledge-packs/by-report/`):**
  - Established `knowledge-packs/by-report/` as the self-contained OKF v0.3 bundle root (`index.md` with `okf_version: "0.3"`, `license: CC-BY-4.0`, and four-part/volume progressive-disclosure catalog; frontmatter-free `log.md`).
  - Kept `compiled-packs/` and `omnibus/` outside the OKF bundle root so OKF-aware agents never double-ingest derived tiers.
  - Added conformant YAML 1.2 frontmatter (`type: Reference` for 11 foundational/domain canons and `type: Playbook` for 2 diagnostic/execution workflow reports `L, M`, plus `title`, `description`, `tags`, `status: stable`, `generated`, `verified`, 24 internal `/<slug>.md` `sources` lineage edges, Zenodo DOI, exact Primary Anchor Bibliography counts, and `x-cd-*` metadata) across all 13 source reports.
  - Converted 62 standalone inter-report prose mentions into relative Markdown links (`./<slug>.md`), verified 100% prose-identical to v1.1 `HEAD` and `0 errors, 0 warnings, 0 info` under upstream OKF `validate.py --strict`.
- **Deterministic Build & Parity Enforcement (`scripts/build_and_verify.py`):**
  - Added `scripts/build_and_verify.py` (`--build` / `--check`) and deterministically regenerated `by-report/index.md`, all 4 compiled packs (`839 KB`), and the omnibus (`841 KB`) with YAML frontmatter stripped, intra-file links mapped to GFM anchors, cross-volume links mapped to `../by-report/...`, and pure LF (`
`) line endings enforced.
  - Reconciled all counts, verified sizes, and `v1.2` (`2026-12-24`) metadata across manifests, citation metadata, support docs, README, and GitHub Pages docs.
- **AI/Web Discovery & CI Automation Standards:**
  - Added `docs/llms.txt` (`llmstxt.org` index), root `AGENTS.md` (cross-harness agent contract), `context7.json` (deduplicated indexing rules), and `.zenodo.json` (`cc-by-4.0` archival metadata).
  - Added Schema.org `Dataset` JSON-LD, `rel="canonical"`, `rel="alternate"` (`llms.txt`), `jekyll-sitemap`, `docs/robots.txt`, and `.github/workflows/verify-canon.yml` CI verification gate.

## v1.1 — 2026-12-22

Comprehensive v1.1 canon reconciliation, domain/mathematical audit, primary-citation overhaul, and operational unification across all 13 reports.

### Repository, Metadata, and Packaging
- Removed stray duplicate and internal packaging files (`README - Copy.md` and `COPY_CONTEXT.md`).
- Fixed broken scheme-less `(stunspot.com/#guides)` link in `README.md` to `https://stunspot.com/#guides`.
- Removed ghost `zenodo.json` reference from `CHANGELOG.md` while preserving canonical Zenodo DOI `10.5281/zenodo.21039281`.
- Reconciled `CC BY 4.0` licensing, version `1.1`, release date `2026-12-22`, and `13` Canon Artifact IDs across `README.md`, `manifest.json`, `MANIFEST.md`, `CITATION.cff`, `STATUS.md`, and `docs/`.
- Expanded `MANIFEST.md` and `manifest.json` to account explicitly for 100% of all 50 tracked repository files (including `.github/` templates/workflows, `.editorconfig`, layouts, stylesheets, and brand assets).
- Deterministically regenerated all 4 compiled packs (`vol-1` through `vol-4`) and the complete omnibus with clean H1 titles (removing `[KNOWLEDGE]` prefixes), working GFM `#anchor` tables of contents, bold TOC volume labels and blockquote volume dividers (eliminating H2-over-H1 hierarchy inversions), 100% verbatim byte-parity inclusion of all 13 source reports, and pure LF line endings repository-wide.

### Domain, Mathematical, and Structural Fixes (Reports A–M)
- **Report A (`A-ONT`):** Reconstructed the 5-tier Monetary Pyramid and fenced all T-accounts; corrected BoJ-to-commercial-bank FX swap collateral accounting; distinguished single-layer collateral leverage (`1/h`), infinite rehypothecation cash multiplier (`(1-h)/h`), and realized collateral velocity; updated U.S. eSLR to the April 1, 2026 final rule (`3% + 50%` Method 1 G-SIB surcharge; IDI buffer capped at `1%`); corrected Basel III LCR Level 2A+2B (`40%`) and Level 2B (`15%`) caps; added Q4 2025 COFER imputation details (`10.75%`).
- **Report B (`B-LIQ`):** Updated Fed Standing Repo Facility (SRF) to the December 11, 2025 removal of its `$500B` aggregate cap; aligned FIMA Repo Facility pricing to the top of the FOMC target range and clarified the 5 standing central-bank swap lines; standardized the CIP cross-currency basis equation with explicit quote conventions and a verified numerical benchmark (`x_t = -48.3 bps`); aligned FSB NBFI shares through end-2025 (`52.5%` / `$298.1T`); attributed the quadratic GVC working-capital model to Kim & Shin (2023, BIS WP 1070); updated SEC Treasury clearing compliance dates (`Dec 31, 2026` cash / `June 30, 2027` repo).
- **Report C (`C-REG`):** Reconstructed the multi-layered cycles diagram; added the exact Fisher equation (`(1+i) = (1+r)(1+E[pi])`) and Taylor (1993) policy rule with verified numerical checks; aligned FSB NBFI statistics through end-2025.
- **Report D (`D-CBI`):** Updated SRF and FIMA pricing/caps; added Bank of Japan March 2024 YCC/NIRP exit and normalization through 2026; clarified PBoC repo vs. reverse-repo corridor mechanics; corrected the COVID-19 Fed swap-line peak (`$449B`, May 2020) and added BTFP peak outstanding (`$168B`, Feb 2024); aligned LCR deposit runoff rates with BCBS and Report F; added a verified central-bank floor-system P&L worked example (`-$59.25B`).
- **Report E (`E-FIS`):** Verified and demonstrated the nominal/real sovereign debt-dynamics snowball equation (`Delta d_t = ((r_t - g_t)/(1 + g_t)) * d_{t-1} - pb_t - s_t`) across benign and explosive worked benchmarks; reconstructed all 5 sovereign-constraint and feedback-loop ASCII diagrams; corrected Reserve-Currency Hegemon exit pathways.
- **Report F (`F-CRD`):** Corrected the Bank Balance-Sheet Mechanics Map GAAP accounting by separating ex-ante loan-loss provisioning from provisioned loan charge-offs; verified SVB deposit-beta arithmetic; updated stale 2025 CRE maturity phrasing to the rolling 2026–2027 refinancing wall; added collateral haircut parameter (`Hr`) explicitly to the `Ac` Credit Allocation Constraint Model.
- **Report G (`G-APR`):** Resolved the stock-bond correlation contradiction between Table 4 and prose using inflation-output covariance (Campbell, Pflueger, & Viceira, 2020, 2026); corrected the garbled CIP cross-currency basis equation, commodity cost-of-carry dimensional consistency, Gordon forward P/E payout/retention notation, and the inverted Backwardation definition in the Ontology Registry; reconstructed all 5 missing ASCII flow diagrams and renumbered Tables 1–9 sequentially.
- **Report H (`H-GEO`):** Added Hélène Rey's (2015) Global Financial Cycle Dilemma alongside the Mundell-Fleming trilemma; corrected the false "2024 petrodollar treaty expiration" myth regarding the 1974 U.S.–Saudi Joint Commission on Economic Cooperation.
- **Report I (`I-INV`):** Reconstructed all venture-chain and mortality diagrams; added a verified liquidation-preference waterfall check (1x non-participating vs. 1x participating vs. 2x preference); clarified AI infrastructure rate sensitivity and reframed the "Rubin Paradox" cleanly as hardware-obsolescence collateral mismatch.
- **Report J (`J-NAR`):** Corrected the April 7, 2026 FDIC/OCC final rule (prohibiting federal bank *regulators* from standalone reputation-risk supervision); reconciled SVB March 9, 2023 outflows (`$42B` plus `$100B` queued); removed legacy internal artifact naming; fixed the 33-term Ontology Registry count.
- **Report K (`K-CRI`):** Standardized CIP cross-currency basis sign conventions and defined all Rojas & Thaler (2024) sovereign-bank model variables; updated anachronistic `Libor-OIS` references to `SOFR-OIS / EFFR-OIS` and corrected the 2022–2023 Fed tightening end date (`July 2023`), BoE 2022 gilt facility details (`£65B` cap / `£19.3B` purchased), and FSB NBFI dating.
- **Report L (`L-DIA`):** Corrected the inverted CIP cross-currency basis equation (`x_t = (F_t / S_t) * (1 + r_t^USD) - (1 + r_t^f)`); repaired two GFM-broken tables (`|` inside probability expressions); reconstructed all 3 ASCII diagnostic diagrams.
- **Report M (`M-STR`):** Fixed the startup burn-pressure / runway survival equation; added Canon Operational Artifact `M-STR`; unified all **13 Canon Artifact IDs (`A-ONT` through `M-STR`)** into a **Unified Canon Artifact Registry**, **Macro-Financial Lens-Trigger Routing Matrix (100% coverage)**, and **Anti-Bureaucracy / Decision-Delta Test**.

### Citations and Bibliography Overhaul
- Stripped all ~3,700+ Deep Research inline footnote scars, raw scraped URLs, and low-trust web domains across Reports A–M.
- Replaced raw Deep Research link dumps across all 13 reports (and authored a brand-new 16-entry primary bibliography for Report K, which previously had zero citations) with web-verified **Primary Anchor Bibliography** sections strictly formatted one work per bullet line.

## v1.0 — 2026-06-27

Initial public canon release.

- Added 13 source reports in `knowledge-packs/by-report/`.
- Added 4 compiled packs in `knowledge-packs/compiled-packs/`.
- Added 1 omnibus file in `knowledge-packs/omnibus/`.
- Added public navigation and usage guidance under `docs/`.
- Added release metadata: `MANIFEST.md`, `manifest.json`, `CITATION.cff`, `STATUS.md`, and `LICENSE.md`, archived under Zenodo DOI `10.5281/zenodo.21039281`.
