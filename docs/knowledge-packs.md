---
title: Knowledge Packs
description: Verified pack sizes, canonical source authority rules, upload guidance, and recovery steps for Stunspot’s Guide to Macroeconomics.
---

# Knowledge Packs — Stunspot’s Guide to Macroeconomics

> **Release:** `v1.2` (`2026-12-24`) · **OKF v0.3 bundle root:** `knowledge-packs/by-report/` (`13` reports: `11` `Reference`, `2` `Playbook`, plus `index.md` and `log.md`).

The knowledge packs are the operational corpus files. They are organized for AI/RAG upload, source traceability, and practical reuse.

`docs/` contains guidance only. The actual report corpus lives under `knowledge-packs/`.

**Canonical source rule:** Files in `knowledge-packs/by-report/` are canonical source authority. Files in `knowledge-packs/compiled-packs/` and `knowledge-packs/omnibus/` are derived verbatim packaging copies. If a pack and a source report ever disagree, the source report wins. Avoid indexing multiple tiers in the same RAG store without deduplication.

Need an offline archive without Git? Grab the packaged ZIP from [Download latest release](https://github.com/Stunspot/stunspots-guide-to-macroeconomics/releases/latest).

---

## Recommended Default

Use the **compiled packs** unless you have a specific reason not to.

```text
knowledge-packs/compiled-packs/
```

The four compiled packs total **`839 KB`** (`171–300 KB` per file). They preserve the canon’s four-part conceptual arc while avoiding both extremes: thirteen separate report files or one single omnibus file.

---

## Pack Types

| Pack | Files | Verified Size | Path | Best Use |
|---|---:|---|---|---|
| Source reports | 13 | `853 KB` total (`50–87 KB` each) | [Open source reports](https://github.com/Stunspot/stunspots-guide-to-macroeconomics/tree/main/knowledge-packs/by-report) | Canonical authority; precise retrieval, selective upload, citation, editing, and report-level review. |
| Compiled packs | 4 | `839 KB` total (`171–300 KB` each) | [Open compiled packs](https://github.com/Stunspot/stunspots-guide-to-macroeconomics/tree/main/knowledge-packs/compiled-packs) | Recommended default for most AI/RAG systems and project knowledge uploads. |
| Omnibus | 1 | `839 KB` | [Open omnibus](https://github.com/Stunspot/stunspots-guide-to-macroeconomics/tree/main/knowledge-packs/omnibus) | One-file import, local archive, whole-corpus search, or strong long-context systems. |

---

## Compiled Packs

| Volume | Size | File | Coverage |
|---|---:|---|---|
| Vol. 1 | 174 KB | [Volume 1. A-C — Foundations of Monetary Reality, Liquidity, and Economic Causality](https://github.com/Stunspot/stunspots-guide-to-macroeconomics/blob/main/knowledge-packs/compiled-packs/knowledge-macroeconomics-vol-1-a-c-foundations-of-monetary-reality-liquidity-and-economic-causality.md) | Monetary ontology, liquidity physics, and macro-causal regime theory (`A-ONT`, `B-LIQ`, `C-REG`). |
| Vol. 2 | 193 KB | [Volume 2. D-F — Monetary Governance, Institutional Control, and Policy Transmission](https://github.com/Stunspot/stunspots-guide-to-macroeconomics/blob/main/knowledge-packs/compiled-packs/knowledge-macroeconomics-vol-2-d-f-monetary-governance-institutional-control-and-policy-transmission.md) | Central banking, fiscal states, sovereign debt, banking systems, and credit allocation (`D-CBI`, `E-FIS`, `F-CRD`). |
| Vol. 3 | 171 KB | [Volume 3. G-I — Market Structure, Asset Regimes, and Capital Coordination](https://github.com/Stunspot/stunspots-guide-to-macroeconomics/blob/main/knowledge-packs/compiled-packs/knowledge-macroeconomics-vol-3-g-i-market-structure-asset-regimes-and-capital-coordination.md) | Asset pricing, global trade and currency hierarchy, innovation finance, and venture liquidity (`G-APR`, `H-GEO`, `I-INV`). |
| Vol. 4 | 300 KB | [Volume 4. J-M — Information Systems, Strategic Signaling, and Narrative Liquidity](https://github.com/Stunspot/stunspots-guide-to-macroeconomics/blob/main/knowledge-packs/compiled-packs/knowledge-macroeconomics-vol-4-j-m-information-systems-strategic-signaling-and-narrative-liquidity.md) | Information liquidity, crisis mechanics, diagnostics, institutional strategy, and unified canon routing (`J-NAR`, `K-CRI`, `L-DIA`, `M-STR`). |

---

## Source Reports

These are the canonical individual units (owning all 13 operational Canon Artifact IDs `A-ONT` through `M-STR`).

| Code | Canon ID | Size | File |
|---|---|---:|---|
| A | `A-ONT` | 58 KB | [Monetary Ontology & Economic Reality Models — The Nature of Money, Credit, Collateral, and Financial Abstraction](https://github.com/Stunspot/stunspots-guide-to-macroeconomics/blob/main/knowledge-packs/by-report/a-monetary-ontology-and-economic-reality-models.md) |
| B | `B-LIQ` | 50 KB | [Liquidity Physics and Global Capital Flow Dynamics — The Mechanics of Liquidity Creation, Destruction, and Transmission Across Financial Systems](https://github.com/Stunspot/stunspots-guide-to-macroeconomics/blob/main/knowledge-packs/by-report/b-liquidity-physics-and-global-capital-flow-dynamics.md) |
| C | `C-REG` | 69 KB | [Macro-Causal Architecture & Economic Regime Theory — A Systems-Level Framework for Economic Cycles, Regime Shifts, and Structural Transitions](https://github.com/Stunspot/stunspots-guide-to-macroeconomics/blob/main/knowledge-packs/by-report/c-macro-causal-architecture-and-economic-regime-theory.md) |
| D | `D-CBI` | 51 KB | [Central Banking Systems & Monetary Intervention Architecture — Institutional Monetary Control, Policy Instruments, and Liquidity Management Systems](https://github.com/Stunspot/stunspots-guide-to-macroeconomics/blob/main/knowledge-packs/by-report/d-central-banking-systems-and-monetary-intervention-architecture.md) |
| E | `E-FIS` | 76 KB | [Fiscal States, Sovereign Debt, and Political Capital Allocation — Government Spending Systems, Debt Structures, and Fiscal Constraint Dynamics](https://github.com/Stunspot/stunspots-guide-to-macroeconomics/blob/main/knowledge-packs/by-report/e-fiscal-states-sovereign-debt-and-political-capital-allocation.md) |
| F | `F-CRD` | 69 KB | [Banking Systems, Credit Allocation, and Financial Intermediation — The Operational Architecture of Credit Creation and Capital Distribution](https://github.com/Stunspot/stunspots-guide-to-macroeconomics/blob/main/knowledge-packs/by-report/f-banking-systems-credit-allocation-and-financial-intermediation.md) |
| G | `G-APR` | 67 KB | [Asset Pricing Regimes & Cross-Market Liquidity Transmission — How Liquidity Conditions Shape Equities, Bonds, Real Estate, Commodities, and Venture Markets](https://github.com/Stunspot/stunspots-guide-to-macroeconomics/blob/main/knowledge-packs/by-report/g-asset-pricing-regimes-and-cross-market-liquidity-transmission.md) |
| H | `H-GEO` | 52 KB | [Global Trade Systems, Currency Hierarchies, and Geoeconomic Power](https://github.com/Stunspot/stunspots-guide-to-macroeconomics/blob/main/knowledge-packs/by-report/h-global-trade-systems-currency-hierarchies-and-geoeconomic-power.md) |
| I | `I-INV` | 55 KB | [Innovation Finance, Venture Liquidity, and Speculative Capital Formation — The Macro Conditions Governing Innovation Funding and Technological Expansion](https://github.com/Stunspot/stunspots-guide-to-macroeconomics/blob/main/knowledge-packs/by-report/i-innovation-finance-venture-liquidity-and-speculative-capital-formation.md) |
| J | `J-NAR` | 87 KB | [Information Liquidity, Narrative Markets, and Attention Allocation Systems — How Financial Conditions Shape Visibility, Media Incentives, and Public-Reality Formation](https://github.com/Stunspot/stunspots-guide-to-macroeconomics/blob/main/knowledge-packs/by-report/j-information-liquidity-narrative-markets-and-attention-allocation-systems.md) |
| K | `K-CRI` | 80 KB | [Financial Instability, Crisis Cascades, and Systemic Collapse Mechanics — Failure Propagation, Contagion Dynamics, and Macro-System Breakdown Patterns](https://github.com/Stunspot/stunspots-guide-to-macroeconomics/blob/main/knowledge-packs/by-report/k-financial-instability-crisis-cascades-and-systemic-collapse-mechanics.md) |
| L | `L-DIA` | 58 KB | [Macro Diagnostics, Regime Detection, and Economic Intelligence Systems — Operational Frameworks for Interpreting Macro Signals and Detecting Structural Transitions](https://github.com/Stunspot/stunspots-guide-to-macroeconomics/blob/main/knowledge-packs/by-report/l-macro-diagnostics-regime-detection-and-economic-intelligence-systems.md) |
| M | `M-STR` | 82 KB | [Institutional Macro Strategy, Adaptive Positioning, and Strategic Coordination — Applying Macro Intelligence to Capital Allocation, Organizational Survival, and Strategic Action](https://github.com/Stunspot/stunspots-guide-to-macroeconomics/blob/main/knowledge-packs/by-report/m-institutional-macro-strategy-adaptive-positioning-and-strategic-coordination.md) |

---

## Omnibus

| Pack | Size | File | Best Use |
|---|---:|---|---|
| Complete Omnibus | 841 KB | [Stunspot’s Guide to Macroeconomics — Complete Omnibus](https://github.com/Stunspot/stunspots-guide-to-macroeconomics/blob/main/knowledge-packs/omnibus/knowledge-macroeconomics-omnibus.md) | Single-file import, local archive, whole-corpus search, or strong long-context systems. |

Use the omnibus when a tool strongly prefers a single uploaded file, when building a local archive, or when working with long-context systems that maintain retrieval precision across an `839 KB` document.

---

## Use and Recovery

1. **Choose the smallest pack that fits your task.** Check your platform’s file-size, count, retention, and privacy limits before uploading.
2. **Confirm full ingestion.** Verify the workspace accepted every file completely without silent truncation.
3. **Run a domain smoke test.** Ask one realistic macro-financial question that should surface a named Report and Canon ID (for example, `Report E / E-FIS` + `Report M / M-STR`), and check that the answer uses balance-sheet or formula mechanics rather than generic commentary.
4. **Recover by stepping down.** If upload fails or retrieval loses focus, step down **Omnibus (`839 KB`) → Compiled Packs (`171–300 KB`) → Individual Reports (`50–87 KB`)**. If responses emit unnecessary checklist overhead, instruct the model to follow Report M’s Anti-Bureaucracy Rule (Tier 1 silent backstage; 1–3 Tier 2/Tier 3 lenses max).

For the complete load loop, starter instructions, and RAG metadata schema, see [How to Use This Canon](./how-to-use-this-canon.md).

---

## Upload Guidance by Use Case

| Use Case | Recommended Pack |
|---|---|
| General AI project knowledge | Compiled packs (`4` files, `171–300 KB` each) |
| NotebookLM-style exploration | Compiled packs or omnibus (`839 KB`) |
| RAG with metadata and citations | Source reports (`13` files, `50–87 KB` each) |
| Report-by-report review or editing | Source reports |
| One-file local search/archive | Omnibus (`839 KB`) |
| File-count-limited upload systems | Compiled packs first, omnibus second |
| High-context reasoning with strong long-context models | Omnibus, with source reports retained for citation checks |

---

## Source Traceability and Duplicate Prevention

When accuracy matters, trace claims back to the canonical source reports in `knowledge-packs/by-report/`. The compiled packs and omnibus reproduce source-report bodies verbatim for upload convenience; if a pack and a source report ever disagree, the source report wins.

Index **one** packaging tier at a time in a RAG pipeline—do not index `by-report/`, `compiled-packs/`, and `omnibus/` together unless your pipeline explicitly tracks pack type and deduplicates repeated text. This canon is not a live market-data feed and not investment, trading, tax, or financial advice.

## OKF v0.3 Agent Bundle

`knowledge-packs/by-report/` is a self-contained **OKF v0.3** knowledge bundle (`11` `Reference` reports, `2` `Playbook` workflows, `index.md`, and `log.md`). Compiled packs (`839 KB`) and the omnibus (`841 KB`) live outside the bundle root and are deterministically compiled via `scripts/build_and_verify.py`.
