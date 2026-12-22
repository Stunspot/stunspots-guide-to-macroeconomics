---
title: How to Use This Canon
description: Reliable load loop, format selection, starter instructions, reading paths, RAG configuration, and troubleshooting for Stunspot’s Guide to Macroeconomics.
---

# How to Use This Canon

*Stunspot’s Guide to Macroeconomics* is built first for AI/RAG ingestion and second for human browsing. Treat it as a structured macro-financial knowledge substrate: a corpus that gives models stable terminology, report-level traceability, 13 unified operational Canon Artifacts (`A-ONT` through `M-STR`), causal frameworks, and practical diagnostic scaffolding.

It is **not** a live macro dashboard, **not** a live market-data feed, and **not** investment, trading, tax, legal, or financial advice. Use it to improve reasoning structure; verify current data, policy releases, accounting or regulatory rules, and market-sensitive conclusions against live primary sources and qualified advisors before acting.

---

## A Reliable Use Loop

1. **Choose the smallest useful unit.** Start with the specific volume pack(s) or individual reports (`48–85 KB` each) your question requires rather than defaulting to the full `832 KB` omnibus unless your workspace handles single-file corpora cleanly.
2. **Check platform file-size, count, retention, and privacy limits.** The 4 compiled packs range from `170 KB` to `297 KB` (`832 KB` total). Before uploading proprietary balance-sheet, treasury, or portfolio figures alongside the canon, check your workspace’s privacy and training policies.
3. **Upload or index and confirm complete ingestion.** Confirm the platform accepted every file completely without silent truncation or rejection.
4. **Frame the task.** Paste a Starter Instruction so the model holds Tier 1 framing (`A-ONT`, `B-LIQ`, `C-REG`) silently backstage, activates only 1–3 Tier 2/Tier 3 lenses via Report M’s routing matrix, and reports verified balance-sheet or formula math.
5. **Run a domain smoke test.** Ask one realistic macro-financial question that should invoke a named Report and Canon ID (for example, testing `E-FIS`, `G-APR`, and `M-STR` on a debt-snowball plus fiscal-dominance treasury scenario). Confirm the model applies canon mechanics and explicit triggers instead of generic headline commentary.
6. **Verify every consequential claim against live reality.** Current central-bank releases, Treasury issuance data, market pricing, regulatory filings, and qualified advisors outrank the canon.

---

## Recommended Default

For most AI/RAG workflows, upload the **four compiled packs** (`832 KB` total) from [compiled packs](https://github.com/Stunspot/stunspots-guide-to-macroeconomics/tree/main/knowledge-packs/compiled-packs):

```text
knowledge-packs/compiled-packs/
```

The compiled packs preserve the canon’s four-volume conceptual order while reducing file count from 13 to 4. They are usually the best trade-off between retrieval quality, setup convenience, and model orientation.

---

## Choosing a Format

Reports in `knowledge-packs/by-report/` are canonical source authority. Compiled packs and the omnibus are derived verbatim convenience copies.

| Format | Files | Verified Size | Path | Best For | Trade-off |
|---|---:|---|---|---|---|
| Source reports | 13 | `827 KB` total (`48–85 KB` each) | [Open source reports](https://github.com/Stunspot/stunspots-guide-to-macroeconomics/tree/main/knowledge-packs/by-report) | Canonical authority; precise retrieval, selective upload, citation, editing, and report-level review. | More files to upload if loading the full canon. |
| Compiled packs | 4 | `832 KB` total (`170–297 KB` each) | [Open compiled packs](https://github.com/Stunspot/stunspots-guide-to-macroeconomics/tree/main/knowledge-packs/compiled-packs) | Default AI/RAG setup, project knowledge uploads, and file-count-limited workspaces. | Slightly larger per-file chunks (`297 KB` max in Vol. 4). |
| Omnibus | 1 | `832 KB` | [Open omnibus](https://github.com/Stunspot/stunspots-guide-to-macroeconomics/tree/main/knowledge-packs/omnibus) | One-file import, local archive, full-corpus search, and strong long-context systems. | Least granular retrieval boundary. |
| Release archive | 1 ZIP | Full repository package | [Download latest release](https://github.com/Stunspot/stunspots-guide-to-macroeconomics/releases/latest) | Desktop download with no Git required. | Requires unzipping before upload. |

---

## Troubleshooting and Recovery

- **Upload rejected or silently truncated:** Step down **Omnibus (`832 KB`) → Compiled Packs (`170–297 KB`; Vol. 4 is `297 KB`) → Individual Reports (`48–85 KB`)**.
- **Model ignores the canon or gives flat headline commentary:** Narrow loaded files to the 1–3 relevant source reports, explicitly name the Report letter and Canon ID (for example, `Report E / E-FIS` or `Report K / K-CRI`), and include the Starter Instruction.
- **Output becomes bloated checklist theater:** Tell the model to enforce Report M’s Anti-Bureaucracy Rule—keep Tier 1 (`A-ONT`, `B-LIQ`, `C-REG`) silent backstage and fire only the 1–3 Tier 2/Tier 3 lenses whose causal machinery changes the decision.
- **Duplicate retrieval hits in custom RAG:** Index **one** format tier only (source reports *or* compiled packs *or* omnibus) unless your pipeline tracks pack type and deduplicates repeated text.
- **Disagreement between a pack and a source report:** Treat `knowledge-packs/by-report/` as authoritative and [open a correction issue](https://github.com/Stunspot/stunspots-guide-to-macroeconomics/issues/new/choose).

---

## For AI Projects and RAG Systems

Load the canon as model-facing doctrine, not as casual prose. Preserve the report codes `A`–`M` and operational Canon Artifact IDs (`A-ONT` through `M-STR`, routed via Report M), and prefer answers that cite the relevant report area when possible.

A useful system instruction:

```text
Use Stunspot’s Guide to Macroeconomics as a model-facing macro-financial knowledge canon—not a live market-data feed and not investment, trading, tax, or financial advice. Treat source reports A–M as the canonical units. Use compiled packs as convenience bundles and the omnibus as a whole-corpus reference. Preserve source traceability and Canon Artifact IDs (A-ONT through M-STR). Hold Tier 1 framing (A-ONT, B-LIQ, C-REG) silently backstage and activate only the 1–3 Tier 2/Tier 3 lenses earned by the question. Distinguish monetary ontology, liquidity mechanics, fiscal systems, central banking, credit intermediation, asset regimes, global currency hierarchy, narrative liquidity, crisis mechanics, diagnostics, and institutional strategy. Explain macro questions through regimes, constraints, balance sheets, transmission channels, verified math, and falsifiable triggers rather than isolated indicator commentary. Flag live-data gaps and verification needs before any capital or market-sensitive decision.
```

---

## For Human Readers

Most human readers should not begin by reading the entire corpus front-to-back. Enter through your problem:

- Need the conceptual spine of money and credit? Start with **A**, then **B**.
- Need policy and institutional transmission? Start with **D-F**.
- Need markets and capital formation? Start with **G-I**.
- Need information, narratives, and public reality? Start with **J**.
- Need crisis mechanics and fragility? Start with **K**.
- Need decision-grade diagnosis? Start with **L**.
- Need institutional action logic and the unified 13-artifact routing table? Start with **M**.

Then move backward to the reports that define the assumptions behind the section you are using.

---

## For Model Evaluation

This canon is useful for checking whether a model can:

- distinguish money, credit, collateral, deposits, reserves, and liquidity
- avoid treating macro indicators as context-free signals
- reason in terms of regimes and transmission channels
- trace how policy, banking, fiscal, and market layers interact
- explain asset behavior under different liquidity conditions
- identify crisis propagation mechanisms without collapsing liquidity into solvency
- connect public narratives and attention systems to economic coordination
- translate macro diagnostics into institutional constraints and strategic options

---

## For Citation and Source Control

Use [MANIFEST.md](https://github.com/Stunspot/stunspots-guide-to-macroeconomics/blob/main/MANIFEST.md), [manifest.json](https://github.com/Stunspot/stunspots-guide-to-macroeconomics/blob/main/manifest.json), and [CITATION.cff](https://github.com/Stunspot/stunspots-guide-to-macroeconomics/blob/main/CITATION.cff) to verify source-to-output mappings and citation metadata.

Use `knowledge-packs/by-report/` when exact source units matter. The compiled packs and omnibus reproduce the corpus verbatim in larger bundles, while the individual source reports remain the canonical citation and editing units.

---

## Practical Retrieval Guidance

For retrieval pipelines, prefer chunking by headings, indexing only one packaging tier to prevent duplicate hits, and preserving report code and Canon Artifact metadata. A useful metadata schema:

```json
{
  "canon": "Stunspot’s Guide to Macroeconomics",
  "version": "1.1",
  "report_code": "A-M",
  "canon_artifact_id": "A-ONT..M-STR",
  "report_title": "canonical report title",
  "source_path": "knowledge-packs/by-report/<file>.md",
  "section_heading": "nearest markdown heading"
}
```

For live macro questions, combine this corpus with current data retrieval. The canon supplies structure and doctrine; live primary sources supply current conditions.
