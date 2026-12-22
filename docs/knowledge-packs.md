# Knowledge Packs — Stunspot’s Guide to Macroeconomics

The knowledge packs are the operational corpus files. They are organized for AI/RAG upload, source traceability, and practical reuse.

`docs/` contains guidance only. The actual report corpus lives under `knowledge-packs/`.

## Recommended Default

Use the **compiled packs** unless you have a specific reason not to.

```text
knowledge-packs/compiled-packs/
```

The compiled packs are the best general-purpose upload format because they preserve the canon’s four-part conceptual arc while avoiding both extremes: thirteen separate report files or one very large omnibus file.

## Pack Types

| Pack | Files | Path | Best Use |
|---|---:|---|---|
| Source reports | 13 | `knowledge-packs/by-report/` | Precise retrieval, selective upload, citation, editing, report-level review. |
| Compiled packs | 4 | `knowledge-packs/compiled-packs/` | Recommended default for most AI/RAG systems and project knowledge uploads. |
| Omnibus | 1 | `knowledge-packs/omnibus/` | One-file import, local archive, whole-corpus search, or strong long-context systems. |

## Source Reports

These are the canonical individual units (owning all 13 operational Canon Artifact IDs `A-ONT` through `M-STR`).

| Code | Canon ID | File |
|---|---|---|
| A | `A-ONT` | [Monetary Ontology & Economic Reality Models — The Nature of Money, Credit, Collateral, and Financial Abstraction](https://github.com/Stunspot/stunspots-guide-to-macroeconomics/blob/main/knowledge-packs/by-report/a-monetary-ontology-and-economic-reality-models.md) |
| B | `B-LIQ` | [Liquidity Physics and Global Capital Flow Dynamics — The Mechanics of Liquidity Creation, Destruction, and Transmission Across Financial Systems](https://github.com/Stunspot/stunspots-guide-to-macroeconomics/blob/main/knowledge-packs/by-report/b-liquidity-physics-and-global-capital-flow-dynamics.md) |
| C | `C-REG` | [Macro-Causal Architecture & Economic Regime Theory — A Systems-Level Framework for Economic Cycles, Regime Shifts, and Structural Transitions](https://github.com/Stunspot/stunspots-guide-to-macroeconomics/blob/main/knowledge-packs/by-report/c-macro-causal-architecture-and-economic-regime-theory.md) |
| D | `D-CBI` | [Central Banking Systems & Monetary Intervention Architecture — Institutional Monetary Control, Policy Instruments, and Liquidity Management Systems](https://github.com/Stunspot/stunspots-guide-to-macroeconomics/blob/main/knowledge-packs/by-report/d-central-banking-systems-and-monetary-intervention-architecture.md) |
| E | `E-FIS` | [Fiscal States, Sovereign Debt, and Political Capital Allocation — Government Spending Systems, Debt Structures, and Fiscal Constraint Dynamics](https://github.com/Stunspot/stunspots-guide-to-macroeconomics/blob/main/knowledge-packs/by-report/e-fiscal-states-sovereign-debt-and-political-capital-allocation.md) |
| F | `F-CRD` | [Banking Systems, Credit Allocation, and Financial Intermediation — The Operational Architecture of Credit Creation and Capital Distribution](https://github.com/Stunspot/stunspots-guide-to-macroeconomics/blob/main/knowledge-packs/by-report/f-banking-systems-credit-allocation-and-financial-intermediation.md) |
| G | `G-APR` | [Asset Pricing Regimes & Cross-Market Liquidity Transmission — How Liquidity Conditions Shape Equities, Bonds, Real Estate, Commodities, and Venture Markets](https://github.com/Stunspot/stunspots-guide-to-macroeconomics/blob/main/knowledge-packs/by-report/g-asset-pricing-regimes-and-cross-market-liquidity-transmission.md) |
| H | `H-GEO` | [Global Trade Systems, Currency Hierarchies, and Geoeconomic Power](https://github.com/Stunspot/stunspots-guide-to-macroeconomics/blob/main/knowledge-packs/by-report/h-global-trade-systems-currency-hierarchies-and-geoeconomic-power.md) |
| I | `I-INV` | [Innovation Finance, Venture Liquidity, and Speculative Capital Formation — The Macro Conditions Governing Innovation Funding and Technological Expansion](https://github.com/Stunspot/stunspots-guide-to-macroeconomics/blob/main/knowledge-packs/by-report/i-innovation-finance-venture-liquidity-and-speculative-capital-formation.md) |
| J | `J-NAR` | [Information Liquidity, Narrative Markets, and Attention Allocation Systems — How Financial Conditions Shape Visibility, Media Incentives, and Public-Reality Formation](https://github.com/Stunspot/stunspots-guide-to-macroeconomics/blob/main/knowledge-packs/by-report/j-information-liquidity-narrative-markets-and-attention-allocation-systems.md) |
| K | `K-CRI` | [Financial Instability, Crisis Cascades, and Systemic Collapse Mechanics — Failure Propagation, Contagion Dynamics, and Macro-System Breakdown Patterns](https://github.com/Stunspot/stunspots-guide-to-macroeconomics/blob/main/knowledge-packs/by-report/k-financial-instability-crisis-cascades-and-systemic-collapse-mechanics.md) |
| L | `L-DIA` | [Macro Diagnostics, Regime Detection, and Economic Intelligence Systems — Operational Frameworks for Interpreting Macro Signals and Detecting Structural Transitions](https://github.com/Stunspot/stunspots-guide-to-macroeconomics/blob/main/knowledge-packs/by-report/l-macro-diagnostics-regime-detection-and-economic-intelligence-systems.md) |
| M | `M-STR` | [Institutional Macro Strategy, Adaptive Positioning, and Strategic Coordination — Applying Macro Intelligence to Capital Allocation, Organizational Survival, and Strategic Action](https://github.com/Stunspot/stunspots-guide-to-macroeconomics/blob/main/knowledge-packs/by-report/m-institutional-macro-strategy-adaptive-positioning-and-strategic-coordination.md) |

## Compiled Packs

| Volume | File | Coverage |
|---|---|---|
| Vol. 1 | [Volume 1. A-C — Foundations of Monetary Reality, Liquidity, and Economic Causality](https://github.com/Stunspot/stunspots-guide-to-macroeconomics/blob/main/knowledge-packs/compiled-packs/knowledge-macroeconomics-vol-1-a-c-foundations-of-monetary-reality-liquidity-and-economic-causality.md) | Monetary ontology, liquidity physics, and macro-causal regime theory. |
| Vol. 2 | [Volume 2. D-F — Monetary Governance, Institutional Control, and Policy Transmission](https://github.com/Stunspot/stunspots-guide-to-macroeconomics/blob/main/knowledge-packs/compiled-packs/knowledge-macroeconomics-vol-2-d-f-monetary-governance-institutional-control-and-policy-transmission.md) | Central banking, fiscal states, sovereign debt, banking systems, and credit allocation. |
| Vol. 3 | [Volume 3. G-I — Market Structure, Asset Regimes, and Capital Coordination](https://github.com/Stunspot/stunspots-guide-to-macroeconomics/blob/main/knowledge-packs/compiled-packs/knowledge-macroeconomics-vol-3-g-i-market-structure-asset-regimes-and-capital-coordination.md) | Asset pricing, global trade and currency hierarchy, innovation finance, and venture liquidity. |
| Vol. 4 | [Volume 4. J-M — Information Systems, Strategic Signaling, and Narrative Liquidity](https://github.com/Stunspot/stunspots-guide-to-macroeconomics/blob/main/knowledge-packs/compiled-packs/knowledge-macroeconomics-vol-4-j-m-information-systems-strategic-signaling-and-narrative-liquidity.md) | Information liquidity, crisis mechanics, diagnostics, institutional strategy, and unified canon routing. |

## Omnibus

- [Stunspot’s Guide to Macroeconomics — Complete Omnibus](https://github.com/Stunspot/stunspots-guide-to-macroeconomics/blob/main/knowledge-packs/omnibus/knowledge-macroeconomics-omnibus.md)

Use the omnibus when a tool strongly prefers a single uploaded file, when building a local archive, or when working with long-context systems that can maintain retrieval quality across a large document.

## Upload Guidance by Use Case

| Use Case | Recommended Pack |
|---|---|
| General AI project knowledge | Compiled packs |
| NotebookLM-style exploration | Compiled packs or omnibus |
| RAG with metadata and citations | Source reports |
| Report-by-report review or editing | Source reports |
| One-file local search/archive | Omnibus |
| File-count-limited upload systems | Compiled packs first, omnibus second |
| High-context reasoning with strong long-context models | Omnibus, with source reports retained for citation checks |

## Source Traceability Rule

When accuracy matters, trace claims back to the source reports in `knowledge-packs/by-report/`. The compiled packs and omnibus are deterministically compiled verbatim convenience formats; they should not replace the report-level source map in `MANIFEST.md` and `manifest.json`.
