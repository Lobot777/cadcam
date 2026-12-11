# Representation-Bounded Acceptance for LLM-Generated NC Programs

[![Python 3.11+](https://img.shields.io/badge/Python-3.11%2B-1B4965.svg)](https://www.python.org/)
[![License: MIT](https://img.shields.io/badge/License-MIT-1B7F79.svg)](LICENSE)
[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24361565.svg)](https://doi.org/10.5281/zenodo.24361565)
[![Journal](https://img.shields.io/badge/Target-Advanced%20Engineering%20Informatics-C84B31.svg)](https://www.sciencedirect.com/journal/advanced-engineering-informatics)

Official code, benchmark datasets, and verification pipelines for:

> **Representation-bounded acceptance for LLM-generated NC programs: Exposing shared-discretisation blind spots and deriving the one-cell safety margin**  
> Weiqiang Chen, Meng Chen\*, Yusong Qiao, Purui Li, Wenhao Chen  
> *Shenyang Institute of Computing Technology, Chinese Academy of Sciences · University of Chinese Academy of Sciences · Shenyang CASNC Technology Co., Ltd.*

<p align="center">
  <img src="assets/graphical_abstract.png" alt="Graphical Abstract: Representation-Bounded Acceptance for LLM-Generated NC Programs" width="100%"/>
</p>

---

## Key Empirical Findings

When an automated generator and its verifier share the same discrete representation (text, virtual twin, or a height-field/voxel grid), agreement between them certifies **only that discrete representation**—not physical manufacturability. Across typed Model Context Protocol (MCP) tool contracts, 0.5 mm height-field simulation, and independent continuous-geometry kernels (**CAMotics 1.2.0** and **OpenCAMLib 2023.1**), this repository reproduces:

| Verification Layer | Benchmark Scope | Key Quantitative Result |
| :--- | :--- | :--- |
| **Layer 1: Typed MCP Contracts** | 3 local LLM families (800-token budget, 72 runs/arm) | Reference agreement rises from **4.2%** (3/72, free-form scripts) to **55.6%** (40/72, typed contracts) |
| **Layer 1: Legality vs. Semantics** | 15 cloud & local LLMs (30-order + 20-order harder sets) | **100%** syntactic/interface legality across all 15 models vs. **0.462–1.000** removed-volume IoU |
| **Layer 2: Decoupled Reference** | Independent Boolean target reconstruction | Exposes shared-executor omissions (e.g., **0.933** whole-solid IoU alongside **0.000** removed-volume IoU) |
| **Layer 3: External Kernel Audit** | 130 unseen multi-layer MFCAD parts (OpenCAMLib 2023.1) | Internal 0.5 mm grid passes **130/130** (0.0 mm gouge), yet continuous cutter–mesh flags **72.3%** (94/130) deep gouges (up to **71.1 mm**) |
| **One-Cell Safety Margin** | 130 unseen MFCAD parts (`0-cell` → `0.5-cell` → `1.0-cell`) | Full **1.0-cell (0.50 mm)** guard clears deep violations to **0.0%** (0/130; worst depth **0.43 mm**) at **4.85×** stock and **96.9%** (126/130) re-based acceptance |

---

## Repository Structure

```text
cadcam/
├── src/cadcam/
│   ├── adapters/           # FreeCAD B-rep subprocess adapter & mock kernel
│   ├── gateway/            # Typed MCP 13-tool gateway, JSON schema guard, snapshot/rollback
│   ├── modalities/
│   │   ├── brep/           # Progressive L0–L2 B-rep geometric digests
│   │   ├── mfr/            # GraphSAGE face-level feature recognition + geometric cross-check
│   │   └── cam/            # Tooling library, operation DAG, region-masked G-code emitter
│   ├── verify/             # 0.5 mm Z-dexel height-field simulator & dual-line verifier
│   └── orchestrator/       # Deterministic 8-state machine, blackboard, bounded retry (<= 3)
├── scripts/                # Reproduction, benchmark aggregation, external OCL/CAMotics audits
├── data/zenodo_rptu/       # 10 multi-level anchor parts (CC-BY 4.0) + face-level annotations
├── reports/                # Archived JSON benchmark outputs (incl. 15-model & 130-part audits)
├── docs/                   # Reproduction guide, data card, and architecture decision records
├── assets/                 # Graphical abstract
└── tests/                  # Automated unit & integration test suite (pytest)
```

---

## Quick Start

### 1. Environment Setup

Core simulation, verification, orchestration, and benchmark reproduction require only Python 3.11+ (`numpy`, `matplotlib`, `pytest`):

```bash
pip install -e ".[dev]"
```

Optional external runtime kernels (not bundled; required only for live CAD gateway execution or re-running third-party continuous-geometry audits):
- **FreeCAD 1.1.4+** (LGPL-2.0+): set `FREECAD_CMD` to `freecadcmd` / `freecadcmd.exe`.
- **OpenCAMLib 2023.1.11** (LGPL-2.1): `pip install opencamlib`.
- **CAMotics 1.2.0** (GPL): optional surface-mesh volume cross-check.

### 2. Run Verification & Reproduction Commands

```bash
# Run full unit & integration test suite
PYTHONPATH=src python -m pytest tests -q

# End-to-end single-part demo (STEP -> plan -> G-code -> height-field check -> orchestration)
make demo

# Recompute archived benchmark ledger -> reports/bench.md
make bench

# Start the typed MCP stdio gateway server
PYTHONPATH=src python -m cadcam.gateway.server
```

Detailed reproduction instructions and dataset provenance are documented in [docs/REPRODUCE.md](docs/REPRODUCE.md) and [docs/DATA-CARD.md](docs/DATA-CARD.md).

---

## Archived Audit Artifacts

Key empirical files in `reports/` corresponding directly to the tables and figures in the manuscript:
- `reports/m5_all_models.json` & `reports/m5_extra_all.json`: 15-model evaluation across 30-order and 20-order harder sets.
- `reports/m3_cam_eval.json` & `reports/m3_heightmap_eval.json`: 10-part anchor comparison across Route A (FreeCAD Path), B1 (bounding-box), and B2 (region-masked).
- `reports/m6_ocl.json`: Grid-refinement paradox sweep ($r = 0.50 \to 0.25 \to 0.125\text{ mm}$) on Anchor Part 10.
- `reports/m6_ocl_external.json` & `reports/m6_ocl_guard_1cell.json`: 130-part external MFCAD OpenCAMLib audits across 0-cell, 0.5-cell, and 1.0-cell safety margins.

---

## Data Provenance & Licensing

- **Code**: Released under the [MIT License](LICENSE).
- **Anchor Benchmark (`data/zenodo_rptu/`)**: Derived from Schmitz et al., *Benchmark Dataset of 10 Multi-Feature Models for Single-Setup 3-Axis Milling* ([Zenodo 17035762](https://doi.org/10.5281/zenodo.17035762), CC-BY 4.0). See [DATA-LICENSE.md](DATA-LICENSE.md) for full attribution.
- **External Validation Set**: MFCAD (MIT) and Durham CAD benchmark (CC-BY 4.0); see [docs/DATA-CARD.md](docs/DATA-CARD.md).

---

## Citation

If you use this codebase, benchmark, or geometric margin protocol in your research, please cite:

```bibtex
@article{Chen2026BoundedAcceptance,
  title   = {Representation-bounded acceptance for LLM-generated NC programs: Exposing shared-discretisation blind spots and deriving the one-cell safety margin},
  author  = {Chen, Weiqiang and Chen, Meng and Qiao, Yusong and Li, Purui and Chen, Wenhao},
  journal = {Advanced Engineering Informatics},
  year    = {2026},
  note    = {Submitted; code and benchmark archived at \url{https://doi.org/10.5281/zenodo.24361565}}
}
```
