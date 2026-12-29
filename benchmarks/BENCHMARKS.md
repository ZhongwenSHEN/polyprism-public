# PolyPrism Technical Benchmarks

All metrics below come from recorded PolyPrism builds and independent ANSYS Fluent `3ddp -t1` native mesh checks. Where showcase renders use the optional SDK front-end instead of the default native backend, the backend is labeled explicitly.

## 0. Test Environment & Measurement Methodology

| Component | Specification |
|---|---|
| **CPU** | Dual-socket Intel Xeon E5-2680 v2 @ 2.80 GHz (20 physical cores / 40 logical threads) |
| **Memory** | 125 GiB RAM |
| **OS / Kernel** | Ubuntu 22.04 (Linux 5.15, x86_64) |
| **Compiler** | GCC 11.4.0 (`-O3`, C++20 + OpenMP) |
| **Runtime / CAD Kernel** | Python 3.10.12 · Open CASCADE Technology (OCCT) 7.5.1 (LGPL v2.1 + Linking Exception) |
| **Mesh Check Solver** | ANSYS Fluent 2022 R1 (`3ddp -t1` native `/mesh/check`, `/mesh/quality`, `/mesh/repair-improve/report-poor-elements`); `.msh.gz` cross-version readback additionally verified on Fluent 2022 R2 |

- **Timing**: End-to-end CLI wall-clock time from process launch to exit (`s`).
- **Peak RSS**: Process-tree resident set size sampled every `50 ms` (`MiB`). Multi-round repeatability checks (readback and fan 1-core CSR comparisons) report the 3-run median.
- **CPU Utilization**: `100%` corresponds to one full logical core. Total CPU time divided by wall-clock time is reported for each run.
- **Backend Legend**:
  - **Native C++20 / OCCT**: Default backend with zero GPL/AGPL dependency across geometry, surface meshing, boundary layers, Hexcore octree, 3D CDT, and dual polyhedral closure.
  - **OCCT + Optional SDK Front-End + PolyPrism Hexcore/Dual**: Uses PolyPrism's OCCT geometry pipeline with an optional SDK surface/tet front-end prior to PolyPrism's own boundary-layer, octree Hexcore, and dual polyhedral closure stages.

## 1. End-to-End Industrial Showcase Matrix

| Image | Case | Backend | Cells | Faces | Key Metric | Fluent `report-poor-elements` |
|---|---|---|---:|---:|---|---|
| `01` | **Cyclist Aerodynamics** (2-level BOI) | `OCCT + Optional SDK Front-End + PolyPrism Hexcore/Dual` | 954,689 | 3.83M | `580,120` Hexcore (**81.5% vol**); 0% tet; 0 spikes | `0/0/0/0` |
| `02` | **5-Region Francis Turbine** *(SimScale open geometry)* | `OCCT + Optional SDK Front-End + PolyPrism Hexcore/Dual` | 2,719,385 | 14.09M | All 5 regions Poly-Hexcore hybrid (`36,741` Hexcore cells, 0% final tet); `4/4` MRF | `0/0/0/0` |
| `03` | **72-Fin Electronics Heatsink** (3-region CHT) | Native C++20 / OCCT (fluid 0% tet) | 2,469,723 | 13.39M | `binary_gz` `972.88 → 211.82 MiB` (**-78.2%**); readback RSS **-51.1%** | `0/0/0/0` |
| `04` | **Industrial Centrifugal Pump** *(SimScale open geometry)* | Native C++20 / OCCT | 608,764 | 3.31M | `31,747` Hexcore + `515K` poly (**0.00% tet**) | `0/0/0/0` |
| `05` | **Industrial Fan Impeller** | Native C++20 / OCCT | 253,429 | 1.49M | `32,883` Hexcore (**0% tet**); `1→8` threads: `487.19 → 340.72 s` (**1.43×**) | `0/0/0/0` |
| `06` | **Windsor Automotive Body** (wake BOI, [sample `.msh.gz`](../samples/windsor_automotive_boi.msh.gz)) | Native C++20 / OCCT | 62,499 | 0.34M | `17,721` Hexcore (`28.4%` count / `71.1%` vol, **0% tet**); `Min OQ = 0.05004`; `Max AR = 107.18` | `0/0/0/0` |
| `07` | **4-Fin Conformal CHT Heatsink** *(standard benchmark mesh)* | Native C++20 / OCCT | 1,479,072 | 4.48M | `Min OQ = 1.000`* (see §6); 10-layer `80 μm` BL; `1→8` threads: `12.63 → 7.26 s` (**1.74×**) | `0/0/0/0` |
| `08` | **Centrifugal Pump MRF** | Native C++20 / OCCT | 23,254 | 0.16M | `906/906` paired faces; max radial error `3.03×10⁻¹⁵ m` (**0% tet**) | `0/0/0/0` |

> **Configuration Provenance Notes (preventing cross-experiment mixing)**:
> - **Cyclist**: Showcase image `01` shows the `954,689`-cell optional-SDK-front-end build (`0` spikes). Separately, the **native** C++20 / OCCT Cyclist pipeline (`1,289,779` cells, used in §4 OpenMP scaling) cut 8-thread peak RSS from `16,773.8 → 9,787.5 MiB` (**-41.7%**) after fixing a recursive closure reference retention bug, with `1→8` thread scaling of **1.67×** (`2,079.01 → 1,245.46 s`). Its native CDT buffer still creates thin transition cells inside the narrow wheel/arm cavity (tracked for future polishing).
> - **5-Region Francis Turbine**: Showcase image `02` (`2,719,385` cells, all 5 regions Poly-Hexcore hybrid containing `36,741` Hexcore cells and `0%` final tetrahedra) uses the optional SDK front-end. Export compression benchmarks in §3 (`2,495,205` cells, runner Hexcore + 4 poly regions) were measured on the **native** C++20 / OCCT backend (`0/0/0/0` in Fluent).
> - **4-Fin Conformal CHT**: Showcase image `07` and §2/§4 benchmarks use the **standard mesh** (`1,479,072` cells: `1,099,456` fluid + `379,616` solid). The dual-solver thermal cross-check in §7 uses a **locally refined variant** (`1,586,921` cells: `1,176,678` fluid + `410,243` solid) with 16 added fin leading/trailing-edge refinement boxes on the same CAD geometry.
> - **Windsor Automotive Body**: All metrics in this table (`62,499` cells, `Min OQ = 0.05004`, `Max AR = 107.18`) belong strictly to the downloadable [`samples/windsor_automotive_boi.msh.gz`](../samples/windsor_automotive_boi.msh.gz) mesh and match [`fluent_checks/windsor_automotive_boi_check.txt`](fluent_checks/windsor_automotive_boi_check.txt).

## 2. CSR Face-Connectivity Storage (`PackedFaces`) Impact

Replacing heap-heavy Python `list[list[int]]` face connectivity with an immutable `int64` CSR store (`PackedFaces`):

| Benchmark | Metric | Before CSR | After CSR | Change |
|---|---|---:|---:|---:|
| **4-Fin CHT Heatsink** (1.48M, 1-core) | Peak RSS / Wall Time | 2,413.6 MiB / 39.58 s | 1,469.4 MiB / 32.68 s | **-39.1% / -17.4%** |
| **4-Fin CHT Heatsink** (1.48M, 8-core) | Peak RSS / Wall Time | 2,500.2 MiB / 26.95 s | 1,527.8 MiB / 18.50 s | **-38.9% / -31.3%** |
| **72-Fin CHT Readback** (13.39M faces, 3-run median) | Peak RSS / Read Time | 4,935.7 MiB / 36.35 s | 2,412.2 MiB / 26.01 s | **-51.1% / -28.4%** |
| **Industrial Fan Impeller** (253K, 1-core, 3-run median) | Peak RSS / Wall Time | 2,821.7 MiB / 651.75 s | 2,254.5 MiB / 617.02 s | **-20.1% / -5.3%** |
| **10-Case Suite** | Large list `pack()` calls (`>100K` faces) | 315 | 0 | **-100%** |
| **Microbenchmark** (1 to 2M faces, median) | `pack()` latency | O(N) copy | ~295 ns | **O(1) zero-copy** |

*Note: All peak RSS values measure the 50 ms sampled CLI process tree (may double-count shared pages). The 72-fin readback and 1-core fan timings report 3-run medians; the 4-fin CHT rows report paired main-queue builds.*

## 3. Fluent XF Binary & Gzip Export Performance

| Case & Backend | Format | File Size | Export Time | Local Readback | Size Reduction |
|---|---|---:|---:|---:|---:|
| **72-Fin CHT** (Native, 2.47M cells) | `ascii` | 972.88 MiB | 53.30 s | 11.88 s | baseline |
| **72-Fin CHT** (Native, 2.47M cells) | `binary` | 528.94 MiB | 14.20 s (**3.75×**) | 1.40 s (**8.49×**) | **-45.6%** |
| **72-Fin CHT** (Native, 2.47M cells) | `binary_gz` | **211.82 MiB** | 23.04 s | 4.37 s | **-78.2%** |
| **5-Region Francis Turbine** (Native runner-Hexcore, 2.50M cells) | `ascii` | 556.45 MiB | 19.42 s | 6.67 s | baseline |
| **5-Region Francis Turbine** (Native runner-Hexcore, 2.50M cells) | `binary` | 312.07 MiB | 0.94 s (**20.7×**) | 0.90 s (**7.41×**) | **-43.9%** |
| **5-Region Francis Turbine** (Native runner-Hexcore, 2.50M cells) | `binary_gz` | **153.15 MiB** | 7.35 s | 2.80 s | **-72.5%** |

- Fluent 2022 R1 `3ddp -t1` native verification: **24/24** `0/0/0/0` (zero mesh errors/warnings; host file-buffer cache notices tracked separately).
- Cross-version readback: Fluent `binary_gz` **12/12** direct read verified on Fluent 2022 R2.

## 4. OpenMP Scaling (Same-Revision `1 → 8` Threads)

All rows below compare `POLYPRISM_CPP_THREADS=1` vs `POLYPRISM_CPP_THREADS=8` on the **exact same engine revision**. At `N = 1`, OS thread count is strictly `Threads == 1` (verified via `/proc/self/status`) with CPU utilization `99.7%–100.4%`.

| Case (Native C++20 / OCCT) | Cells | `1-Thread` (s) | `1-Thread` CPU% | `8-Thread` (s) | `8-Thread` CPU% | `1→8` Speedup |
|---|---:|---:|---:|---:|---:|---:|
| **72-Fin CHT Heatsink** | 2,469,723 | 1,327.83 | 100.0% | 750.48 | 209.6% | **1.77×** |
| **4-Fin CHT Heatsink** *(standard)* | 1,479,072 | 12.63 | 99.7% | 7.26 | 229.5% | **1.74×** |
| **Cyclist (2-Level BOI, native)** | 1,289,779 | 2,079.01 | 100.0% | 1,245.46 | 215.6% | **1.67×** |
| **Industrial Fan Impeller** | 253,429 | 487.19 | 100.0% | 340.72 | 206.9% | **1.43×** |
| **Windsor Automotive Body** | 62,499 | 90.36 | 99.9% | 77.96 | 159.0% | **1.16×** |
| **Centrifugal Pump MRF** | 23,254 | 81.90 | 100.4% | 79.56 | 128.8% | **1.03×** |

- **Scaling takeaway**: Large meshes (`253K–2.47M` cells) achieve **`1.43×–1.77×`** end-to-end scaling from `1` to `8` threads; smaller cases (`23K–62K` cells) are dominated by serial CAD/setup phases (`1.03×–1.16×`).
- **Bit-exact determinism**: Across `N = 1, 2, 4, 8` threads, benchmarked cases produce byte-identical SHA-256 mesh outputs.
- **Note on cross-revision 8-thread optimization gains**: Compared against the pre-optimization revision *at 8 threads* (not single-thread), total 8-thread wall-clock speedups were `1.06×–1.88×` (for example, 4-Fin CHT `13.69 → 7.26 s`, `211.0% → 229.5%` CPU, **1.88×**; Fan Impeller `509.21 → 340.72 s`, `153.6% → 206.9%` CPU, **1.49×**; 72-Fin CHT `1,031.59 → 750.48 s`, `175.5% → 209.6%` CPU, **1.37×**; Centrifugal Pump MRF `109.02 → 79.56 s`, **1.37×**; Windsor `97.62 → 77.96 s`, **1.25×**). An earlier table mistakenly labeled those pre-optimization 8-thread baselines as single-thread; both metrics are now separated cleanly.

## 5. External Industrial STEP Test Results & Failure Taxonomy

In an evaluation across **31 unseen external industrial STEP models** (not used during development):

- **Native C++20 / OCCT backend**: **23 / 31 (74.2%)** passed end-to-end (with `0/0/0/0` in Fluent check).
- **Legacy SDK reference union**: **22 / 31 (71.0%)** passed historically.
- Because the sample size is 31 models (a 1-model difference), this result demonstrates **comparable practical coverage**, not a universal robustness claim.

### Breakdown of the 8 Non-Passing Models (Native Backend)

| Failure Category | Count | Details |
|---|---:|---|
| Input CAD multi-solid topology defects / Boolean failure | 4 | 3 models with non-manifold/disconnected solids or degenerate vertices caught cleanly by preflight; 1 multi-blade assembly hitting Boolean fusion timeout |
| Dirty CAD with open free & degenerate edges | 1 | Passed surface meshing after edge tolerance handling, then failed in volume CDT due to coincident coordinates |
| High-face-count assembly exceeding single-core budget | 3 | 1 model timed out in surface meshing (7-solid assembly); 2 models timed out in dual/planarization closure stages |

### Automated Regression Suite

- Host full suite: **973 passed, 25 subtests passed, 0 failed, 0 skipped** (includes 29 legacy SDK comparison fixtures).
- Zero-Gmsh isolated suite: **940 passed, 0 failed, 0 skipped** (`0` blocked SDK import hits).

## 6. Mesh Quality Context & Diagnostics

### Why 4-Fin Conformal CHT (`1,479,072` cells) Reports `Min OQ = 1.000`

- **Geometry & routing**: This benchmark consists of **rectilinear, axis-aligned walls** (rectangular substrate + 4 straight rectangular fins + rectangular duct). PolyPrism detects the orthogonal topology and routes the fluid domain (`1,099,456` cells) to the orthogonal-front path and the solid domain (`379,616` cells) to the tensor-vertex-dual path, producing **axis-aligned hexahedral cells across both domains**.
- **Fluent native verification** ([`fluent_checks/cht_4fin_heatsink_check.txt`](fluent_checks/cht_4fin_heatsink_check.txt)):
  - `Minimum Orthogonal Quality = 1.00000e+00` (exact across both `fluid_domain` and `solid_domain`)
  - `Maximum Cell Squish Index = 0.00000e+00`
  - `Maximum Aspect Ratio = 4.17548e+01` (from 10-layer `80 μm` boundary-layer stretching)
  - `Minimum Expansion Ratio = 8.00000e-01`
  - `0` degenerate subtets; coupled wall / shadow areas match identically (`0.017952 m²` each).
- *For unstructured, curved industrial geometries (such as the pump, fan, turbine, cyclist, and Windsor body), orthogonal quality varies naturally across transition zones as shown below.*

### Windsor Automotive Body (`62,499` cells) Quality Distribution

![Windsor Automotive Body OQ Distribution](../assets/15_windsor_oq_distribution.svg)

Computed directly on the downloadable [`samples/windsor_automotive_boi.msh.gz`](../samples/windsor_automotive_boi.msh.gz) using the offline effective OQ metric (exact 7-digit match to Fluent 2022 R1):

| Region / Statistic | Cell Count | Share | Min OQ | Median OQ |
|---|---:|---:|---:|---:|
| **All cells** | 62,499 | 100.0% | **0.0500351** | **0.7134** (mean `0.6894`) |
| Prism Boundary Layer (`99.79%` wall coverage) | 17,803 | 28.5% | 0.0548 | 0.8392 |
| Polyhedral Transition Buffer | 26,975 | 43.2% | 0.0500 | 0.5082 |
| Octree Hexcore (`71.1%` volume)* | 17,721 | 28.4% | 0.4397 | 0.9045 |

*\*Interior Hexcore cells have geometric `OQ = 1.000`; lower effective values (`min 0.440`) occur on hanging-face transition interfaces under Fluent's effective OQ weighting.*

- **Quantiles**: `P1 = 0.1578` · `P5 = 0.2685` · `P10 = 0.3314` · `P25 = 0.5144` · `P50 = 0.7134` · `P75 = 0.9045` · `P90 = 0.9752`.
- **Low-OQ tail**: **`0` cells** `< 0.05` (`0.000%`) · **`236` cells** `< 0.10` (`0.378%`: `12` BL, `224` poly buffer, `0` Hexcore) · **`1,240` cells** `< 0.20` (`1.984%`) · **`47,566` cells** `≥ 0.50` (`76.11%`) · **`25,530` cells** `≥ 0.80` (`40.85%`).
- **Worst-cell location**: Single worst cell (`ID 21650`, `OQ = 0.0500351`, `Max Squish = 0.949965`) lies at `(0.252, 0.144, 0.00316) m` in the underbody near-ground polyhedral transition buffer. Among the 10 lowest-OQ cells (`0.05004–0.05064`), 7 sit near the underbody/wheel-ground transition (`z ≤ 0.04 m`) and 3 near the farfield/sidewall buffer transition.
- **Additional Fluent check notes** ([`fluent_checks/windsor_automotive_boi_check.txt`](fluent_checks/windsor_automotive_boi_check.txt)): `Max AR = 107.18`, `Max Face Wrap Ratio = 1.85`, `Min Expansion Ratio = 0.0343`, and `23` degenerate subtets reported by Fluent's particle-tracking validity check (disclosed separately from the `0/0/0/0` `report-poor-elements` gate). These arise from internal polyhedral subtet decomposition (consistent with `0%` final tetrahedral cells) and prompt Fluent to enable DPM high-resolution tracking guards; eliminating residual degenerate subtets for DPM readiness is tracked as an explicit near-term algorithm optimization target.

## 7. Four-Tier Verification Hierarchy & Scope

To avoid conflating mesh legality with physical accuracy, PolyPrism separates verification into four explicit tiers:

| Tier | What It Verifies | Current Evidence in This Repository |
|---|---|---|
| **1. Topology Validity** | Closed watertight cells, positive volumes, consistent face orientation, zero orphan nodes or left-handed interface faces | Offline checks + Fluent `3ddp -t1` `report-poor-elements` **`0/0/0/0`** on every reported mesh (raw logs in [`fluent_checks/`](fluent_checks/)) |
| **2. Geometric Quality** | Orthogonal quality, squish index, aspect ratio, expansion ratio, BL wall coverage, face wrap ratio, Fluent degenerate subtets | Reported per case; full Windsor OQ histogram & quantiles in §6 |
| **3. Solver Readiness & Cross-Solver Consistency** | Convergence, conservation, and numerical agreement between two solvers **on the same mesh** | Fluent flow fields (`12`, `13`) + 4-Fin CHT refined mesh (`1,586,921` cells: `1,176,678` fluid + `410,243` solid) outlet mass-weighted ΔT: **`1.437254 K` vs `1.437250 K`**, pressure-drop diff `-0.125%` |
| **4. Physical Accuracy** | Grid-independence studies and comparison against experimental/wind-tunnel measurements | **Not yet included** in this public showcase (dual-solver consistency on the same mesh does not by itself establish experimental accuracy) |
