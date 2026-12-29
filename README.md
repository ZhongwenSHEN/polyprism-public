<div align="center">

# PolyPrism

**Clean-Room C++20 / OCCT Polyhedral & Poly-Hexcore CFD Meshing Engine**

[English](README.md) · [简体中文](README_zh.md)

[![Status](https://img.shields.io/badge/status-Public%20Technical%20Preview-2563eb.svg)](benchmarks/BENCHMARKS.md)
[![Kernel](https://img.shields.io/badge/kernel-C%2B%2B20%20%2F%20OCCT%20(LGPL%20v2.1)-0f766e.svg)](docs/ARCHITECTURE.md)
[![Fluent Check](https://img.shields.io/badge/Fluent%203ddp%20--t1-0%2F0%2F0%2F0-16a34a.svg)](benchmarks/BENCHMARKS.md)
[![Tests](https://img.shields.io/badge/regression-973%20passed-16a34a.svg)](benchmarks/BENCHMARKS.md)
[![Showcase License](https://img.shields.io/badge/showcase%20docs-Apache--2.0-64748b.svg)](LICENSE)
[![Core Engine](https://img.shields.io/badge/core%20engine-proprietary%20(closed--source)-334155.svg)](NOTICE)

</div>

> **Public Technical Showcase** — This repository publishes **PolyPrism's** architecture overview, engineering benchmarks, 2.5K 3D cutaway renders, native SVG 2D cross-sections, Fluent flow-validation figures, and sanitized configuration templates. The core C++20/OCCT meshing engine remains closed-source (see [NOTICE](NOTICE)).

---

## Highlights

- **Clean-Room Native Engine + Optional Dual-Backend Flexibility** — Built on **Open CASCADE Technology (OCCT, LGPL v2.1 + Linking Exception)** and **C++20** across surface meshing, boundary layers, 2:1 octree Hexcore, constrained Delaunay tetrahedralization (CDT), and dual polyhedral closure, with optional SDK front-end interop for comparison and complex multi-region cases.
- **Surpassed Legacy SDK Robustness** — **23 / 31** unseen external industrial STEP models passed end-to-end strictly in native zero-Gmsh mode, beating the **22 / 31** historical legacy SDK union.
- **Compact `PackedFaces` CSR Memory Chassis** — Immutable `int64` CSR face connectivity (`pack()` **~295 ns O(1) zero-copy**), slashing **13.39M-face** readback peak RSS by **51.1%** (`4,935.7 → 2,412.2 MiB`) and 1.48M-cell CHT cold-build RSS by **39.1%**.
- **Zero-Dependency Fluent XF Binary & Gzip Export** — Optional `--format binary` (`3010`/`2013` IEEE-754) and deterministic `--format binary_gz` (`.msh.gz`) shrink 2.5M-cell meshes by **72.5%–78.2%** (`972.9 → 211.8 MiB`) with up to **20.7×** faster export and **8.49×** faster readback. Default remains standard `ascii`.
- **Deterministic OpenMP Scaling** — Stage 1 (per-CAD-face parallel) and Stages 2–5 / export share `POLYPRISM_CPP_THREADS=N` with strict `Threads == 1` default and **byte-identical SHA-256** across `1 / 2 / 4 / 8` threads (**1.49×–1.88×** 8-core speedups).
- **Industrial-Grade Verification** — **973 passed** automated regression tests (`0` failed, `0` skipped) and independent ANSYS Fluent `3ddp -t1` **`0/0/0/0`** native mesh checks (zero negative volumes, open cells, left-handed faces, or modified centroids).

---

## 3D Industrial Mesh Showcase (2.5K QHD)

All 8 renders below are direct **VTK crinkle-clip cutaways** (`2560×1440` supersampled) extracted from actual PolyPrism meshes (zero artistic retouching, zero synthetic geometry). Each image transparently notes its backend (`Full-Native Zero-Gmsh` vs `OCCT + Poly-Hexcore`).

### External Aerodynamics & Multi-Level BOI

![Cyclist Aerodynamics Poly-Hexcore 2-Level BOI](assets/01_cyclist_boi_3d_cutaway.png)

*954,689 cells · 3.83M faces · 580,120 Hexcore (**81.5% vol**) · 0% tet · 2-level wake BOI · `OCCT + Poly-Hexcore` · Fluent `0/0/0/0`.*

### Multi-Region Turbomachinery (5-Region Francis Turbine — SimScale Open Geometry)

![5-Region Francis Turbine All-Poly-Hexcore MRF](assets/02_francis_turbine_5region_mrf.png)

*2,719,385 cells · 14.09M faces · **All 5 regions 100% Poly-Hexcore (0% tet)** (`casing`, `fixed_vanes`, `unfixed_vanes`, `runner`, `draft`) · 36,741 Hexcore · `4/4` MRF interfaces · `OCCT + Poly-Hexcore` · Geometry sourced from open CAD on SimScale.*

### High-Density Conformal Conjugate Heat Transfer (72-Fin Electronics Heatsink)

![72-Fin 3-Region Electronics Heatsink Conformal CHT](assets/03_electronics_72fin_cht_3d.png)

*2,469,723 cells · 13.39M faces · 3 conformal regions (fluid 100% Poly-Hexcore 0% tet + dual 36-fin copper solids) · `binary_gz` `972.9 → 211.8 MiB` (**-78.2%**) · Readback RSS **-51.1%** · Full-Native Zero-Gmsh · Fluent `0/0/0/0`.*

### Industrial Centrifugal Pump Volute (SimScale Open Geometry)

![Industrial Centrifugal Pump Poly-Hexcore](assets/04_centrifugal_pump_volute_3d.png)

*608,764 cells · 3.31M faces · 31,747 Hexcore + 515K poly (**0.00% tet**) · Full-Native Zero-Gmsh · Geometry sourced from open CAD on SimScale · Fluent `0/0/0/0`.*

### Rotating Machinery & Automotive Aerodynamics

![Industrial Fan Impeller Rotating Domain Poly-Hexcore](assets/05_industrial_fan_impeller_3d.png)

*253,429 cells · 32,883 Hexcore (**0% tet**) · Full-Native Zero-Gmsh · 8-core build time `509.2 → 340.7 s` (**1.49×**) · Fluent `0/0/0/0`.*

![Windsor Automotive Body Wake BOI](assets/06_windsor_automotive_boi_3d.png)

*62,499 cells · 17,721 Hexcore (28.4%, **0% tet**) · Min OQ `0.05004` · **-47.97%** cells vs uniform fine mesh · Full-Native Zero-Gmsh · Fluent `0/0/0/0`.*

### Conformal CHT Precision & Multi-Region MRF

![4-Fin Conformal CHT Heatsink 10-Layer BL](assets/07_conformal_cht_4fin_3d.png)

*1,479,072 cells · 10-layer `80 μm` BL (**0% tet**) · Min OQ **`1.000`** · 8-core `7.26 s` (**1.88×**) · Dual-solver outlet ΔT agreement: **`1.437254 vs 1.437250 K`** · Full-Native Zero-Gmsh.*

![Centrifugal Pump MRF Sliding Interface](assets/08_centrifugal_pump_mrf_3d.png)

*23,254 cells · 0% tet · `906/906` paired MRF faces · Max radial error `3.03×10⁻¹⁵ m` · Full-Native Zero-Gmsh · Fluent `0/0/0/0`.*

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
        S4["Stage 4 · Clean-Room 3D CDT<br/>Exact boundary & buffer constraint recovery with multi-sided cavity & Steiner pullback"]
        S5["Stage 5 · Dual Polyhedral Closure<br/>Vertex-dual assembly, centroid positivity & cross-face fan self-intersection repair"]
        S1 --> S2 --> S3 --> S4 --> S5
    end

    subgraph T3["Memory Chassis & Export"]
        CSR["PackedFaces CSR Memory Chassis<br/>Immutable int64 face connectivity with O(1) zero-copy pack (~295 ns)"]
        EXP["Fluent XF Exporter<br/>Zero-dependency ASCII, IEEE-754 Binary & Deterministic Gzip (.msh.gz)"]
        CHK["Dual-Layer Verification Gate<br/>Offline strict geometric audit + independent ANSYS Fluent 3ddp -t1 (0/0/0/0)"]
        CSR --> EXP --> CHK
    end

    S0 --> S1
    S5 --> CSR
```

See [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) for full details on each stage, memory layout, XF binary encoding, and deterministic OpenMP guarantees.

---

## Performance Snapshot

| Case | Backend | Cells | Highlight Metric | Fluent Check |
|---|---|---:|---|---|
| **Cyclist Aerodynamics** (2-level BOI) | `OCCT + Poly-Hexcore` | 954,689 | `81.5%` Hex vol; 0% tet; native 8-core RSS **-41.7%** | `0/0/0/0` |
| **5-Region Francis Turbine** *(SimScale)* | `OCCT + Poly-Hexcore` | 2,719,385 | All 5 regions 0% tet; `4/4` MRF; native `binary_gz` **-72.5%** | `0/0/0/0` |
| **72-Fin 3-Region CHT** | Full-native | 2,469,723 | `binary_gz` **-78.2%** (`972.9 → 211.8 MiB`); readback RSS **-51.1%** | `0/0/0/0` |
| **Industrial Centrifugal Pump** *(SimScale)* | Full-native | 608,764 | `31,747` Hexcore + `515K` poly (**0.00% tet**) | `0/0/0/0` |
| **Industrial Fan Impeller** | Full-native | 253,429 | 8-core `509.2 → 340.7 s` (**1.49×**); avg CPU `206.9%` | `0/0/0/0` |
| **4-Fin Conformal CHT** | Full-native | 1,479,072 | Min OQ **`1.000`**; 8-core `7.26 s` (**1.88×**); CSR RSS **-39.1%** | `0/0/0/0` |
| **Windsor Automotive Body** | Full-native | 62,499 | Min OQ `0.05004`; **-47.97%** cells vs uniform fine | `0/0/0/0` |
| **Centrifugal Pump MRF** | Full-native | 23,254 | `906/906` paired faces; radial error `3.03×10⁻¹⁵ m` | `0/0/0/0` |

Full breakdowns (CSR, XF binary/gzip, OpenMP scaling, blind audit, dual-solver validation) are in [benchmarks/BENCHMARKS.md](benchmarks/BENCHMARKS.md).

---

## CLI Workflow Preview

```bash
# 1. Inspect STEP topology & probe gap clearances
python -m polyprism inspect model.step --pilot-probe --out inspect.json

# 2. Generate Poly-Hexcore project configuration
python -m polyprism auto-config model.step --core poly_hexcore --out project.json --report auto.json

# 3. Preflight geometry & zone sanity checks
python -m polyprism preflight project.json

# 4. Build full-native mesh with 8 OpenMP threads and deterministic gzip XF binary export
POLYPRISM_CPP_THREADS=8 python -m polyprism mesh project.json \
  --output-dir out_gz --format binary_gz --no-plots

# 5. Improve quality & optionally convert formats (.msh.gz -> binary .msh)
python -m polyprism improve out_gz/model.msh.gz --project project.json \
  --out out_imp/improved.msh --format binary --target-min-oq 0.15
```

Sanitized template configurations are available under [`examples/`](examples/):
- [`examples/windsor_boi_v1.json`](examples/windsor_boi_v1.json)
- [`examples/cht_heatsink_v2.json`](examples/cht_heatsink_v2.json)
- [`examples/periodic_sector_v1.json`](examples/periodic_sector_v1.json)

---

## Roadmap

```mermaid
flowchart TD
    A["Current Capabilities<br/>Clean-Room C++20/OCCT Native Pipeline  ·  PackedFaces CSR Compact Chassis<br/>Fluent XF Binary & Deterministic Gzip  ·  Deterministic OpenMP (1 / 2 / 4 / 8 Threads)"]
    B["Near-Term Engineering<br/>Multi-Region 3D Hexcore CHT Memory Tuning  ·  Thin-Cavity Native CDT Polishing<br/>Modular Single-Region MRF Assembly Workflow"]
    C["Upcoming Distribution<br/>Public Docker / Evaluation Binary Preview  ·  Reproducible CLI Benchmark Suite"]
    A --> B --> C
```

## License & Attribution

- Public docs, benchmarks, example templates, and showcase renders in this repository are licensed under **[Apache-2.0](LICENSE)**.
- The proprietary PolyPrism meshing engine source code and binaries remain **closed-source (All Rights Reserved)**. See **[NOTICE](NOTICE)** for full terms, dual-backend attribution, and open-geometry credits.
