<div align="center">

# PolyPrism

**Independently Developed C++20 / OCCT Polyhedral & Poly-Hexcore CFD Meshing Engine**

[English](README.md) · [简体中文](README_zh.md)

[![Status](https://img.shields.io/badge/status-Public%20Technical%20Preview-2563eb.svg)](benchmarks/BENCHMARKS.md)
[![Kernel](https://img.shields.io/badge/kernel-C%2B%2B20%20%2F%20OCCT%20(LGPL%20v2.1)-0f766e.svg)](docs/ARCHITECTURE.md)
[![Fluent Check](https://img.shields.io/badge/Fluent%203ddp%20--t1-0%2F0%2F0%2F0-16a34a.svg)](benchmarks/fluent_checks/)
[![Tests](https://img.shields.io/badge/regression-973%20passed-16a34a.svg)](benchmarks/BENCHMARKS.md)
[![Showcase License](https://img.shields.io/badge/showcase%20docs-Apache--2.0-64748b.svg)](LICENSE)
[![Core Engine](https://img.shields.io/badge/core%20engine-proprietary%20(closed--source)-334155.svg)](NOTICE)

</div>

> **Public Technical Showcase** — This repository publishes **PolyPrism's** architecture overview, engineering benchmarks, a downloadable evaluation mesh (`.msh.gz`), Fluent native check logs, 2.5K 3D cutaway renders, native SVG 2D cross-sections, Fluent flow-validation figures, and example configuration templates. The core C++20/OCCT meshing engine remains closed-source (see [NOTICE](NOTICE)).

---

## Highlights

- **Native C++20 / OCCT Engine + Optional Dual-Backend Flexibility** — Independently developed on **Open CASCADE Technology (OCCT, LGPL v2.1 + Linking Exception)** and **C++20** with zero GPL/AGPL dependency in default native mode across surface meshing, boundary layers, 2:1 octree Hexcore, constrained Delaunay tetrahedralization (CDT), and dual polyhedral closure. An optional SDK front-end mode remains available for comparison and selected complex multi-region cases.
- **External Industrial STEP Evaluation** — Across **31 unseen external industrial STEP models**, the default native backend passed **23 / 31 (74.2%)** end-to-end, compared with **22 / 31 (71.0%)** for the historical legacy SDK reference union (failure taxonomy in [benchmarks/BENCHMARKS.md](benchmarks/BENCHMARKS.md#5-external-industrial-step-test-results--failure-taxonomy)).
- **Compact CSR Face-Connectivity Storage (`PackedFaces`)** — Immutable `int64` CSR face connectivity (`pack()` **~295 ns O(1) zero-copy** median), reducing **13.39M-face** readback peak RSS by **51.1%** (`4,935.7 → 2,412.2 MiB`) and 1.48M-cell CHT cold-build RSS by **39.1%** (`2,413.6 → 1,469.4 MiB`).
- **Zero-Dependency Fluent XF Binary & Gzip Export** — Relative to default `ascii`, explicit `--format binary` (`3010`/`2013` IEEE-754) achieves up to **20.7×** faster export (5-region Francis turbine) and **8.49×** faster readback (72-fin CHT), while deterministic `--format binary_gz` (`.msh.gz`) reduces 2.5M-cell mesh file sizes by **72.5%–78.2%** (`972.88 → 211.82 MiB` on 72-fin CHT). Default remains standard `ascii`.
- **Deterministic OpenMP Scaling** — Stage 1 (per-CAD-face parallel) and Stages 2–5 / export share `POLYPRISM_CPP_THREADS=N` with strict OS `Threads == 1` default and **byte-identical SHA-256** across `1 / 2 / 4 / 8` threads. Same-revision `1→8` thread scaling reaches **1.43×–1.77×** on 253K–2.47M-cell meshes (`1.03×–1.16×` on smaller 23K–62K-cell meshes).
- **Automated Regression & Independent Fluent Checks** — **973 passed** automated regression tests (`0` failed, `0` skipped) and ANSYS Fluent `3ddp -t1` **`0/0/0/0`** `report-poor-elements` checks (zero small-area faces, negative volumes, bad-quality faces, or left-handed interface faces).

---

## Downloadable Sample Mesh & Independent Verification

No source code is required to independently inspect PolyPrism's mesh topology and quality inside ANSYS Fluent:

- **Downloadable Mesh**: [`samples/windsor_automotive_boi.msh.gz`](samples/windsor_automotive_boi.msh.gz) (`6.87 MiB`, SHA-256 `e0cd637ed73f1094b9bcf252c4f2762c8b2ca6990c5bfa83bc2d8df370b07f37`) — `62,499` cells (`17,721` Hexcore + `17,803` prism BL + `26,975` poly transition, `0%` tet), generated strictly by the default **Native C++20 / OCCT** backend.
- **Verification Instructions**: [`samples/README.md`](samples/README.md) (copy-paste `fluent 3ddp -g -t1` commands).
- **Fluent Native Check Logs**: [`benchmarks/fluent_checks/windsor_automotive_boi_check.txt`](benchmarks/fluent_checks/windsor_automotive_boi_check.txt) · [`benchmarks/fluent_checks/cht_4fin_heatsink_check.txt`](benchmarks/fluent_checks/cht_4fin_heatsink_check.txt).

![Windsor Automotive Body OQ Distribution](assets/15_windsor_oq_distribution.svg)

*Exact 7-digit match to Fluent 2022 R1 `/mesh/quality`: `Min OQ = 0.0500351`, `0` cells `< 0.05`, `0.38%` `< 0.10`, `76.11% ≥ 0.50`, `40.85% ≥ 0.80`, median `0.713`. Worst cell (`ID 21650`) sits in the underbody near-ground polyhedral transition buffer (`z = 3.16 mm`).*

---

## 3D Industrial Mesh Showcase (2.5K QHD)

All 8 renders below are direct **VTK crinkle-clip cutaways** (`2560×1440` supersampled) extracted from actual PolyPrism meshes (zero artistic retouching, zero synthetic geometry). **Backend legend**:
- **`Native C++20 / OCCT`**: Default backend (zero GPL/AGPL dependency across all meshing stages).
- **`OCCT + Optional SDK Front-End + PolyPrism Hexcore/Dual`**: PolyPrism's OCCT geometry pipeline paired with an optional SDK surface/tet front-end prior to PolyPrism's own boundary-layer, octree Hexcore, and dual polyhedral closure stages.

### External Aerodynamics & Multi-Level BOI

![Cyclist Aerodynamics Poly-Hexcore 2-Level BOI](assets/01_cyclist_boi_3d_cutaway.png)

*954,689 cells · 3.83M faces · 580,120 Hexcore (**81.5% vol**) · 0% tet · 2-level wake BOI · `OCCT + Optional SDK Front-End + PolyPrism Hexcore/Dual` · Fluent `0/0/0/0`.*

### Multi-Region Turbomachinery (5-Region Francis Turbine — SimScale Open Geometry)

![5-Region Francis Turbine All-Poly-Hexcore MRF](assets/02_francis_turbine_5region_mrf.png)

*2,719,385 cells · 14.09M faces · All 5 regions (`casing`, `fixed_vanes`, `unfixed_vanes`, `runner`, `draft`) use Poly-Hexcore hybrid meshing with 36,741 Hexcore cells and 0% final tetrahedra · `4/4` MRF interfaces · `OCCT + Optional SDK Front-End + PolyPrism Hexcore/Dual` · Geometry sourced from open CAD on SimScale.*

### High-Density Conformal Conjugate Heat Transfer (72-Fin Electronics Heatsink)

![72-Fin 3-Region Electronics Heatsink Conformal CHT](assets/03_electronics_72fin_cht_3d.png)

*2,469,723 cells · 13.39M faces · 3 conformal regions (fluid Hexcore 0% tet + dual 36-fin copper solids) · `binary_gz` `972.88 → 211.82 MiB` (**-78.2%**) · Readback RSS **-51.1%** · `Native C++20 / OCCT` · Fluent `0/0/0/0`.*

### Industrial Centrifugal Pump Volute (SimScale Open Geometry)

![Industrial Centrifugal Pump Poly-Hexcore](assets/04_centrifugal_pump_volute_3d.png)

*608,764 cells · 3.31M faces · 31,747 Hexcore + 515K poly (**0.00% tet**) · `Native C++20 / OCCT` · Geometry sourced from open CAD on SimScale · Fluent `0/0/0/0`.*

### Rotating Machinery & Automotive Aerodynamics

![Industrial Fan Impeller Rotating Domain Poly-Hexcore](assets/05_industrial_fan_impeller_3d.png)

*253,429 cells · 32,883 Hexcore (**0% tet**) · `Native C++20 / OCCT` · `1→8` threads: `487.19 → 340.72 s` (**1.43×**) · Fluent `0/0/0/0`.*

![Windsor Automotive Body Wake BOI](assets/06_windsor_automotive_boi_3d.png)

*62,499 cells · 17,721 Hexcore (`28.4%` count / `71.1%` vol, **0% tet**) · `Min OQ = 0.05004` · `Max AR = 107.18` · `Native C++20 / OCCT` · [Download `.msh.gz`](samples/windsor_automotive_boi.msh.gz) · Fluent `0/0/0/0`.*

### Conformal CHT Precision & Multi-Region MRF

![4-Fin Conformal CHT Heatsink 10-Layer BL](assets/07_conformal_cht_4fin_3d.png)

*Standard benchmark mesh: 1,479,072 cells (`1,099,456` fluid + `379,616` solid) · 10-layer `80 μm` BL · rectilinear geometry, `Min OQ = 1.000` (see [quality context](benchmarks/BENCHMARKS.md#6-mesh-quality-context--diagnostics)) · `1→8` threads: `12.63 → 7.26 s` (**1.74×**) · `Native C++20 / OCCT` · [Fluent log](benchmarks/fluent_checks/cht_4fin_heatsink_check.txt).*

![Centrifugal Pump MRF Sliding Interface](assets/08_centrifugal_pump_mrf_3d.png)

*23,254 cells · 0% tet · `906/906` paired MRF faces · Max radial error `3.03×10⁻¹⁵ m` · `Native C++20 / OCCT` · Fluent `0/0/0/0`.*

---

## 2D Vector Cross-Sections (SVG) & Fluent Flow Validation

Pure 2D mesh cross-sections below are rendered as **native SVG vector graphics** directly from mesh slices for infinite zoom sharpness; Fluent flow-field plots are preserved at 300 DPI.

### Hexcore Buffer Transitions (`K = 1 / 2 / 3`, SVG)

![Hexcore Buffer Layers K1 K2 K3](assets/09_2d_hexcore_buffer_k1_k2_k3.svg)

*Slotted 2-element airfoil mid-span (`Y = 0`): octree Hexcore buffer width comparison (`K = 1`, `K = 2` default, `K = 3`).*

### 4-Fin Conformal CHT Cross-Section (SVG)

![4-Fin CHT Cross Section](assets/10_2d_cht_heatsink_section.svg)

*Full cross-section, 8 mm fin channel with root boundary layer, and 4 mm top clearance at `X = 0.06 m`.*

### Windsor Body Centerline Mesh (SVG)

![Windsor Mesh Centerline](assets/11_2d_windsor_mesh_section.svg)

*Full car and ground, 50 mm underbody gap, and fastback wake boundary-layer detail at `Y = 0 m`.*

### Windsor Body Fluent Velocity Field (300 DPI)

![Windsor Fluent Flow Field](assets/12_2d_windsor_fluent_flow.png)

*Solved Fluent centerline speed, in-plane streamlines, and total-pressure coefficient ($C_{p0}$) at `Y = 0 m`.*

### Slotted 2-Element Wing — Slot Jet & $C_p$ Validation (300 DPI)

![Slotted Wing Fluent Validation](assets/13_2d_slotted_wing_fluent_validation.png)

*Mid-span velocity streamlines, throat/flap leading-edge slot jet, static pressure contours, and surface $C_p$ distribution.*

### 45° Butterfly Valve — Wake & Cutaway Mesh (SVG)

![Butterfly Valve Cross Section](assets/14_2d_butterfly_valve_section.svg)

*Pipe inlet, 45° inclined disc, 6D wake development, and local hub boundary-layer resolution at `Z = 0 m`.*

---

## Architecture at a Glance

```mermaid
flowchart TD
    subgraph T1["Geometry & Preflight"]
        STEP["Watertight STEP Geometry<br/>Single-Region & Multi-Region CAD Assemblies (OCCT LGPL v2.1)"]
        S0["Stage 0 · CAD Audit & Preflight<br/>Unit normalization, degenerate-pole filtering, volume integration & pilot gap probing"]
        STEP --> S0
    end

    subgraph T2["Core Meshing Pipeline"]
        S1["Stage 1 · Native 1D/2D Surface Mesh<br/>OpenMP per-face parallel curve & UV parametric triangulation with BOI sizing"]
        S2["Stage 2 · Advancing Boundary Layer<br/>Gap-aware anisotropic prism extrusion with opposing-wall & thin-slot protection"]
        S3["Stage 3 · 2:1 Balanced Octree Hexcore<br/>Clearance-stripped orthogonal core (K = 1 / 2 / 3 buffer) & multi-level BOI"]
        S4["Stage 4 · Native 3D CDT<br/>Exact boundary & buffer constraint recovery with multi-sided cavity & Steiner pullback"]
        S5["Stage 5 · Dual Polyhedral Closure<br/>Vertex-dual assembly, centroid positivity & cross-face fan self-intersection repair"]
        S1 --> S2 --> S3 --> S4 --> S5
    end

    subgraph T3["Memory Storage & Export"]
        CSR["PackedFaces CSR Storage<br/>Immutable int64 face connectivity with O(1) zero-copy pack (~295 ns)"]
        EXP["Fluent XF Exporter<br/>Zero-dependency ASCII, IEEE-754 Binary & Deterministic Gzip (.msh.gz)"]
        CHK["Regression & Fluent Check<br/>Offline geometric audit + independent ANSYS Fluent 3ddp -t1 (0/0/0/0)"]
        CSR --> EXP --> CHK
    end

    S0 --> S1
    S5 --> CSR
```

See [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) for full details on each stage, memory layout, XF binary encoding, deterministic OpenMP guarantees, and the four-tier verification framework.

---

## Performance Snapshot

| Case | Backend | Cells | Highlight Metric | Fluent Check |
|---|---|---:|---|---|
| **Cyclist Aerodynamics** (2-level BOI) | `OCCT + Optional SDK Front-End + PolyPrism Hexcore/Dual` | 954,689 | `81.5%` Hex vol; 0% tet; native 8-core RSS **-41.7%** *(1.29M native run)* | `0/0/0/0` |
| **5-Region Francis Turbine** *(SimScale)* | `OCCT + Optional SDK Front-End + PolyPrism Hexcore/Dual` | 2,719,385 | All 5 regions Poly-Hexcore hybrid (`36,741` Hexcore, 0% final tet); `4/4` MRF *(export bench: 2.50M native runner-Hexcore, **-72.5%** gzip)* | `0/0/0/0` |
| **72-Fin 3-Region CHT** | `Native C++20 / OCCT` | 2,469,723 | `binary_gz` **-78.2%** (`972.88 → 211.82 MiB`); readback RSS **-51.1%** | `0/0/0/0` |
| **Industrial Centrifugal Pump** *(SimScale)* | `Native C++20 / OCCT` | 608,764 | `31,747` Hexcore + `515K` poly (**0.00% tet**) | `0/0/0/0` |
| **Industrial Fan Impeller** | `Native C++20 / OCCT` | 253,429 | `1→8` threads: `487.19 → 340.72 s` (**1.43×**); 8-core CPU `206.9%` | `0/0/0/0` |
| **4-Fin Conformal CHT** *(standard)* | `Native C++20 / OCCT` | 1,479,072 | `Min OQ = 1.000`*; `1→8` threads: `12.63 → 7.26 s` (**1.74×**); CSR RSS **-39.1%** | `0/0/0/0` |
| **Windsor Automotive Body** | `Native C++20 / OCCT` | 62,499 | `Min OQ = 0.05004`; `76.11% ≥ 0.50`; `Max AR = 107.18` ([sample `.msh.gz`](samples/windsor_automotive_boi.msh.gz)) | `0/0/0/0` |
| **Centrifugal Pump MRF** | `Native C++20 / OCCT` | 23,254 | `906/906` paired faces; radial error `3.03×10⁻¹⁵ m` | `0/0/0/0` |

*\*Rectilinear geometry routed to orthogonal-front + tensor-vertex-dual; see [quality context](benchmarks/BENCHMARKS.md#6-mesh-quality-context--diagnostics). Full breakdowns (test environment, CSR, XF binary/gzip, same-revision OpenMP `1→8`, external STEP failure taxonomy, 4-tier verification) are in [benchmarks/BENCHMARKS.md](benchmarks/BENCHMARKS.md).*

---

## CLI Workflow Preview

```bash
# 1. Inspect STEP topology & probe gap clearances
python -m polyprism inspect model.step --pilot-probe --out inspect.json

# 2. Generate Poly-Hexcore project configuration
python -m polyprism auto-config model.step --core poly_hexcore --out project.json --report auto.json

# 3. Preflight geometry & zone sanity checks
python -m polyprism preflight project.json

# 4. Build native mesh with 8 OpenMP threads and deterministic gzip XF binary export
POLYPRISM_CPP_THREADS=8 python -m polyprism mesh project.json \
  --output-dir out_gz --format binary_gz --no-plots

# 5. Improve quality & optionally convert formats (.msh.gz -> binary .msh)
python -m polyprism improve out_gz/model.msh.gz --project project.json \
  --out out_imp/improved.msh --format binary --target-min-oq 0.15
```

Example configuration templates are available under [`examples/`](examples/):
- [`examples/windsor_boi_v1.json`](examples/windsor_boi_v1.json)
- [`examples/cht_heatsink_v2.json`](examples/cht_heatsink_v2.json)
- [`examples/periodic_sector_v1.json`](examples/periodic_sector_v1.json)

---

## Roadmap

```mermaid
flowchart TD
    A["Current Capabilities<br/>Native C++20/OCCT Pipeline  ·  PackedFaces CSR Storage<br/>Fluent XF Binary & Deterministic Gzip  ·  Deterministic OpenMP (1 / 2 / 4 / 8 Threads)"]
    B["Near-Term Engineering<br/>Multi-Region 3D Hexcore CHT Memory Tuning  ·  Thin-Cavity Native CDT Polishing<br/>Modular Single-Region MRF Assembly Workflow"]
    C["Upcoming Distribution<br/>Public Docker / Evaluation Binary Preview  ·  Reproducible CLI Benchmark Suite"]
    A --> B --> C
```

## License & Attribution

- Public docs, benchmarks, example templates, showcase renders, and the sample evaluation mesh (`samples/`) in this repository are licensed under **[Apache-2.0](LICENSE)**.
- The proprietary PolyPrism meshing engine source code and binaries remain **closed-source (All Rights Reserved)**. See **[NOTICE](NOTICE)** for full terms, dual-backend attribution, and open-geometry credits.
