<p align="center">
  <img src="./docs/assets/brand/readme-hero.png" alt="Stunspot’s Guide to Macroeconomics — The Macroeconomic Systems Canon.">
</p>

# Stunspot’s Guide to Macroeconomics

**A model-facing macroeconomics canon for monetary systems, liquidity regimes, financial instability, and institutional strategy.**

![Status](https://img.shields.io/badge/status-v1.2-darkgreen)
![OKF](https://img.shields.io/badge/OKF-v0.3_conformant-teal)
![Source reports](https://img.shields.io/badge/source_reports-13-blue)
![Canon artifacts](https://img.shields.io/badge/canon_artifacts-13-teal)
![Compiled packs](https://img.shields.io/badge/compiled_packs-4-blueviolet)
![License: CC BY 4.0](https://img.shields.io/badge/license-CC_BY_4.0-darkgrey)
[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.21039281.svg)](https://doi.org/10.5281/zenodo.21039281)

*Stunspot’s Guide to Macroeconomics* is a Markdown-native knowledge canon by Sam “stunspot” Walker, built primarily for AI/RAG ingestion rather than casual textbook reading.

Its main audience is the model.

When loaded into an AI workspace, retrieval pipeline, project knowledge base, long-context session, agent memory layer, or NotebookLM-style research environment, the guide gives the assisting model a structured macro-financial substrate: monetary ontology, liquidity mechanics, credit creation, central-bank operations, fiscal constraint dynamics, global currency hierarchy, asset-pricing regimes, narrative liquidity, crisis propagation, regime diagnostics, and institutional action logic.

Human readers can use it as a field manual. The deeper purpose is practical augmentation: to make AI systems better at reasoning about macroeconomic structure, financial-system plumbing, policy transmission, market regimes, institutional vulnerability, and the difference between isolated indicators and decision-relevant economic signals.

At its core is a simple systems premise:

> Macroeconomics is not a set of disconnected indicators. It is a layered operating system of money, credit, collateral, liquidity, institutional balance sheets, expectations, policy constraints, and narrative coordination. Good macro reasoning means identifying the active regime, tracing the transmission channels, and converting signals into usable strategic judgment.

Use it as reference material.  
Use it as RAG substrate.  
Use it as project knowledge.  
Use it as doctrine for AI agents tasked with explaining, critiquing, stress-testing, or applying macroeconomic intelligence.

Part of the Stunspot’s Guide to… Advanced Knowledge Base Library  
Browse the full library: [Gateway Repo](https://github.com/Stunspot/stunspots-guides) · [stunspot.com](https://stunspot.com/#guides)

---

## Start Here

- [Latest Release](https://github.com/Stunspot/stunspots-guide-to-macroeconomics/releases/latest) — download the packaged release ZIP directly (no Git required).
- [Canon Map](./docs/canon-map.md) — report sequence (`A`–`M`), 13 Canon Artifact IDs (`A-ONT`–`M-STR`), and build order.
- [How to Use This Canon](./docs/how-to-use-this-canon.md) — reliable use loop, starter instructions, reading paths, RAG metadata, and troubleshooting.
- [Knowledge Packs](./docs/knowledge-packs.md) — exact pack sizes, canonical source rules, and format trade-offs.
- [Manifest](./MANIFEST.md) · [Status](./STATUS.md)

---

## 60-Second Quickstart

### 1. Get the files

Pick whichever route fits your setup:

- **No Git required (recommended for most users):** Download the release ZIP from [Latest Release](https://github.com/Stunspot/stunspots-guide-to-macroeconomics/releases/latest) and extract `knowledge-packs/`.
- **Download individual Markdown files:** Open [`knowledge-packs/compiled-packs/`](./knowledge-packs/compiled-packs/) (4 volume bundles, `171–300 KB` each; `839 KB` total) or [`knowledge-packs/by-report/`](./knowledge-packs/by-report/) (13 individual reports, `50–87 KB` each) and download only the `.md` files you need.
- **Clone with Git:**

```bash
git clone https://github.com/Stunspot/stunspots-guide-to-macroeconomics.git
```

### 2. Upload the smallest useful pack

All 4 compiled packs total **`839 KB`** (`171–300 KB` per file), fitting cleanly inside most AI project workspaces. If you want tight single-topic focus or operate inside a very small context window, upload just the 1–3 relevant source reports (`50–87 KB` each) from `knowledge-packs/by-report/`.

### 3. Paste a Starter Instruction

```text
Use Stunspot’s Guide to Macroeconomics as a model-facing macro-financial knowledge canon—not a live market-data feed and not investment, trading, tax, or financial advice. Treat knowledge-packs/by-report/ (Reports A–M) as canonical units. Preserve report codes A–M and Canon Artifact IDs (A-ONT through M-STR) when citing or routing across the canon. Hold Tier 1 framing (A-ONT, B-LIQ, C-REG) silently backstage and use Report M’s Macro-Financial Lens-Trigger Routing Matrix to activate only the 1–3 Tier 2/Tier 3 lenses earned by the question. Satisfy Report M’s Macro Decision-Delta Test by stating verified balance-sheet or formula math, the active regime and binding constraint, and concrete falsifiable triggers. Flag live-data gaps, stale-data risks, and primary-source verification requirements before any capital or market-sensitive action.
```

### 4. 1-Prompt Smoke Test ("How to tell it worked")

Ask your configured workspace:

> *"A sovereign at 120% debt-to-GDP faces nominal interest rates (`r`) at 5.5%, nominal GDP growth (`g`) at 3.0%, and a primary deficit of 2.0% of GDP, while a corporate treasury holding long-duration sovereign bonds and relying on uncommitted bank credit lines prepares for a shift toward fiscal dominance. Diagnose the debt dynamics, portfolio correlation shift, and treasury vulnerabilities using the loaded canon."*

- **Cold generic answer (canon not active):** Remarks broadly that high debt is risky, rates may stay elevated, and the company should diversify or keep more cash—skipping the debt-snowball math, equity-bond correlation flip, and uncommitted-line fragility.
- **Canon-grounded answer (loaded cleanly):** Holds Tier 1 (`A-ONT`, `B-LIQ`, `C-REG`) silently backstage and selectively activates **`E-FIS`** (computes the `r - g` debt-snowball equation `Delta d_t = ((r_t - g_t) / (1 + g_t)) * d_{t-1} - pb_t - s_t`, diagnoses Staged Fiscal Dominance, and calculates the stabilizing primary balance), **`G-APR`** (identifies the equity-bond correlation flip from negative to positive under fiscal dominance), and **`M-STR`** (calls out the "dry powder illusion" on uncommitted credit facilities, structures Operating/Contingency/Strategic cash buckets, and specifies falsifiable early-warning triggers)—without emitting all 13 schemas.

### 5. Quick Recovery

- **Upload rejected or truncated:** Step down **Omnibus (`839 KB`) → Compiled Packs (`171–300 KB`; Vol. 4 is largest at `300 KB`) → Individual Reports (`50–87 KB`)**.
- **Model ignores the canon or gives flat headline commentary:** Narrow loaded files to the 1–3 relevant reports, explicitly name the Report letter and Canon ID (for example, `Report E / E-FIS` or `Report K / K-CRI`), and restate the Starter Instruction.
- **Output turns into bloated checklist theater:** Tell the model to enforce Report M’s Anti-Bureaucracy Rule—keep Tier 1 (`A-ONT`, `B-LIQ`, `C-REG`) silent backstage and activate only the 1–3 Tier 2/Tier 3 lenses earned by the decision.

---

## Corpus Shape

This repository separates navigation from corpus files. Reports under [`knowledge-packs/by-report/`](./knowledge-packs/by-report/) are the **canonical source authority**.

| Area | Path | Role |
|---|---|---|
| Public guides | [`docs/`](./docs/) | GitHub Pages navigation, orientation, and usage guidance. |
| Source reports | [`knowledge-packs/by-report/`](./knowledge-packs/by-report/) | The 13 canonical individual reports (`A`–`M`), each owning an operational Canon Artifact ID (`A-ONT` through `M-STR`, 13 total) and curated primary bibliography. |
| Compiled packs | [`knowledge-packs/compiled-packs/`](./knowledge-packs/compiled-packs/) | Four grouped upload packs compiled verbatim from the source reports. Recommended default for most AI/RAG workflows. |
| Omnibus | [`knowledge-packs/omnibus/`](./knowledge-packs/omnibus/) | One whole-corpus bundle for systems that handle large single-file context well. |

`docs/` is not the report corpus. It is the navigation and guidance layer. Individual source reports live in `knowledge-packs/by-report/`; compiled upload packs live in `knowledge-packs/compiled-packs/`; the whole-corpus bundle lives in `knowledge-packs/omnibus/`.

---

## What This Canon Covers

The canon is organized across **13 reports**, from **A** through **M**, unified in Report M through **13 operational Canon Artifact IDs (`A-ONT` through `M-STR`)** and a selective Lens-Trigger Routing Matrix.

It covers:

- monetary hierarchy, settlement assets, inside money, credit-money, collateral, and financial abstraction (`A-ONT`)
- liquidity creation, destruction, transmission, and global dollar funding mechanics (`B-LIQ`)
- macro-causal architecture, regime shifts, endogenous instability, and structural transitions (`C-REG`)
- central banking systems, policy instruments, reserves, QE/QT, swap lines, and dealer-of-last-resort functions (`D-CBI`)
- fiscal states, sovereign debt, public balance sheets, debt sustainability, and political capital allocation (`E-FIS`)
- banking systems, credit allocation, intermediation, shadow banking, and balance-sheet constraints (`F-CRD`)
- asset pricing regimes across equities, bonds, real estate, commodities, venture markets, and liquidity-sensitive assets (`G-APR`)
- global trade systems, reserve-currency hierarchy, geoeconomic power, and external-sector constraint (`H-GEO`)
- innovation finance, venture liquidity, and speculative capital formation (`I-INV`)
- information liquidity, narrative markets, attention allocation, and public-reality formation (`J-NAR`)
- financial instability, crisis cascades, contagion dynamics, and systemic collapse mechanics (`K-CRI`)
- macro diagnostics, regime detection, nowcasting, signal interpretation, and economic intelligence systems (`L-DIA`)
- institutional macro strategy, adaptive positioning, governance coordination, and strategic action under regime pressure (`M-STR`)

---

## Canon Sequence

| Code | Canon ID | Report | Function in the Canon |
|---|---|---|---|
| A | `A-ONT` | [Monetary Ontology & Economic Reality Models](./knowledge-packs/by-report/a-monetary-ontology-and-economic-reality-models.md) | Establishes the monetary map: money vs. credit, settlement hierarchy, balance-sheet promises, and financial abstraction. |
| B | `B-LIQ` | [Liquidity Physics and Global Capital Flow Dynamics](./knowledge-packs/by-report/b-liquidity-physics-and-global-capital-flow-dynamics.md) | Explains how liquidity is created, transmitted, withdrawn, and amplified across global financial systems. |
| C | `C-REG` | [Macro-Causal Architecture & Economic Regime Theory](./knowledge-packs/by-report/c-macro-causal-architecture-and-economic-regime-theory.md) | Builds the regime model: cycles, constraints, endogenous fragility, and structural transitions. |
| D | `D-CBI` | [Central Banking Systems & Monetary Intervention Architecture](./knowledge-packs/by-report/d-central-banking-systems-and-monetary-intervention-architecture.md) | Maps policy instruments, reserves, rate systems, emergency facilities, and liquidity backstops. |
| E | `E-FIS` | [Fiscal States, Sovereign Debt, and Political Capital Allocation](./knowledge-packs/by-report/e-fiscal-states-sovereign-debt-and-political-capital-allocation.md) | Connects state spending, sovereign debt, fiscal capacity, and political allocation constraints. |
| F | `F-CRD` | [Banking Systems, Credit Allocation, and Financial Intermediation](./knowledge-packs/by-report/f-banking-systems-credit-allocation-and-financial-intermediation.md) | Details bank balance sheets, credit creation, funding channels, intermediation, and constraint propagation. |
| G | `G-APR` | [Asset Pricing Regimes & Cross-Market Liquidity Transmission](./knowledge-packs/by-report/g-asset-pricing-regimes-and-cross-market-liquidity-transmission.md) | Connects macro-liquidity conditions to asset classes, valuation regimes, risk premia, and market structure. |
| H | `H-GEO` | [Global Trade Systems, Currency Hierarchies, and Geoeconomic Power](./knowledge-packs/by-report/h-global-trade-systems-currency-hierarchies-and-geoeconomic-power.md) | Frames international trade, currency hierarchy, reserve systems, and geopolitical economic leverage. |
| I | `I-INV` | [Innovation Finance, Venture Liquidity, and Speculative Capital Formation](./knowledge-packs/by-report/i-innovation-finance-venture-liquidity-and-speculative-capital-formation.md) | Explains how liquidity regimes govern venture funding, speculative technology cycles, and innovation expansion. |
| J | `J-NAR` | [Information Liquidity, Narrative Markets, and Attention Allocation Systems](./knowledge-packs/by-report/j-information-liquidity-narrative-markets-and-attention-allocation-systems.md) | Treats narratives, attention, media capacity, and public reality as macro-financial transmission channels. |
| K | `K-CRI` | [Financial Instability, Crisis Cascades, and Systemic Collapse Mechanics](./knowledge-packs/by-report/k-financial-instability-crisis-cascades-and-systemic-collapse-mechanics.md) | Models contagion, leverage, forced selling, liquidity spirals, collapse mechanics, and crisis escalation. |
| L | `L-DIA` | [Macro Diagnostics, Regime Detection, and Economic Intelligence Systems](./knowledge-packs/by-report/l-macro-diagnostics-regime-detection-and-economic-intelligence-systems.md) | Converts the doctrine into signal interpretation, regime detection, nowcasting, and decision-grade diagnostics. |
| M | `M-STR` | [Institutional Macro Strategy, Adaptive Positioning, and Strategic Coordination](./knowledge-packs/by-report/m-institutional-macro-strategy-adaptive-positioning-and-strategic-coordination.md) | Applies macro intelligence to capital allocation, organizational resilience, governance, strategic execution, and unifies all 13 Canon Artifacts. |

---

## Knowledge Packs

For AI Projects, RAG systems, NotebookLM-style tools, long-context workspaces, and local knowledge stores, the guide includes bundled upload formats. `knowledge-packs/by-report/` is canonical; if a pack and a source report ever disagree, the source report wins. Avoid indexing multiple tiers in the same RAG store without deduplication.

| Pack | Location | Files | Verified Size | Best Use |
|---|---|---:|---|---|
| **By Report** | [`knowledge-packs/by-report/`](./knowledge-packs/by-report/) | 13 | `853 KB` total (`50–87 KB` each) | Canonical source authority. Highest traceability for report-level citations, selective upload, or surgical editing. |
| **Compiled Packs** | [`knowledge-packs/compiled-packs/`](./knowledge-packs/compiled-packs/) | 4 | `839 KB` total (Vol. 1: `174 KB`, Vol. 2: `193 KB`, Vol. 3: `171 KB`, Vol. 4: `300 KB`) | Recommended default. Preserves sequence while reducing file count and grouping reports by conceptual arc. |
| **Omnibus** | [`knowledge-packs/omnibus/`](./knowledge-packs/omnibus/) | 1 | `839 KB` | Best for archival, local search, or strong long-context systems that handle single-file corpora well. |

Most users should start with the **compiled packs**. See [Knowledge Packs](./docs/knowledge-packs.md) for per-report sizes and selection guidance.

---

## Evidence, Limitations, and Scope

This canon was constructed through AI-assisted Deep Research synthesis using GPT and Gemini Deep Research, followed by a **v1.1** reconciliation, notation-standardization, citation-cleaning, and deterministic pack-compilation pass. That method enables broad macro-financial synthesis; it does not make every claim timeless, empirically exhaustive, or applicable to every economy or market structure.

- **What `v1.2` guarantees:** All 13 planned source reports (`A`–`M`), 13 unified Canon Artifact IDs (`A-ONT`–`M-STR`), 4 deterministically compiled volume packs, 1 complete omnibus, manifests, and public navigation files are present, structurally aligned, and verified for verbatim pack parity and LF line-ending hygiene.
- **What `v1.2` does not claim:** It is not a claim of independently verified empirical accuracy for every model or historical figure, predictive market performance, benchmarked model lift, or suitability for any specific portfolio, balance sheet, or trading decision.
- **Reality wins:** Macroeconomic regimes, central-bank facilities, balance-sheet rules, and market structures evolve continuously. When current official data releases, central-bank operations, market pricing, or primary sources contradict the canon, current reality wins and the canon should be corrected.
- **Non-advice boundary:** *Stunspot’s Guide to Macroeconomics* is **not investment, trading, tax, legal, or financial advice**, and it is **not a live market-data feed**. Verify current macroeconomic data, policy releases, accounting and regulatory rules, and consult qualified financial, treasury, tax, or legal advisors before acting on capital or market-sensitive decisions.

If you find an error, formula mismatch, or source-quality gap, please [open a correction or source-quality issue](https://github.com/Stunspot/stunspots-guide-to-macroeconomics/issues/new/choose) with the affected report, passage, and supporting primary evidence.

---

## Citation, License, and Support

- **Release:** Version **1.2** (2026-12-24, OKF v0.3; v1.1 reconciliation: 2026-12-22; initial v1.0 release: 2026-06-27) · [Latest Release](https://github.com/Stunspot/stunspots-guide-to-macroeconomics/releases/latest) · [Release Status](./STATUS.md) · [Manifest](./MANIFEST.md)
- **Inventory:** **13** source reports (`A`–`M`), **13** operational Canon Artifact IDs (`A-ONT`–`M-STR`), **4** compiled packs, **1** omnibus
- **Author:** **Sam “stunspot” Walker / Collaborative Dynamics**
- **DOI and Archive:** [10.5281/zenodo.21039281](https://doi.org/10.5281/zenodo.21039281) · [Citation metadata (`CITATION.cff`)](./CITATION.cff)
- **License:** [Creative Commons Attribution 4.0 International (CC BY 4.0)](./LICENSE.md). Provided as-is for educational, research, design, AI/RAG, and reference use.
- **Project Links and Governance:** [GitHub repository](https://github.com/Stunspot/stunspots-guide-to-macroeconomics) · [GitHub Pages site](https://stunspot.github.io/stunspots-guide-to-macroeconomics/) · [Support](./SUPPORT.md) · [Security](./SECURITY.md) · [Contributing](./CONTRIBUTING.md)

## OKF v0.3 Agent Bundle

`knowledge-packs/by-report/` is a self-contained **Open Knowledge Format (OKF) v0.3** knowledge bundle (`index.md`, `log.md`, and canonical source reports tagged `Reference` and `Playbook`). Compiled packs and the omnibus remain outside the bundle root and are deterministically generated via `scripts/build_and_verify.py`.
