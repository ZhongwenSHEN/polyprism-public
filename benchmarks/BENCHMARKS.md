# PolyPrism Technical Benchmarks

All numbers below are measured from real PolyPrism builds and verified with independent ANSYS Fluent `3ddp -t1` native mesh checks (`0/0/0/0`). Where showcase renders use the optional SDK comparison front-end instead of the full-native zero-Gmsh engine, the backend is labeled explicitly.

## 1. End-to-End Industrial Showcase Matrix

| Image | Case | Backend | Cells | Faces | Key Metric | Fluent Check |
|---|---|---|---:|---:|---|---|
| `01` | **Cyclist Aerodynamics** (2-level BOI) | `OCCT + Poly-Hexcore` | 954,689 | 3.83M | `580,120` Hexcore (**81.5% vol**); 0% tet; 0 spikes | `0/0/0/0` |
| `02` | **5-Region Francis Turbine** *(SimScale open geometry)* | `OCCT + Poly-Hexcore` | 2,719,385 | 14.09M | **All 5 regions 100% Poly-Hexcore (0% tet)**; `36,741` Hexcore; `4/4` MRF | `0/0/0/0` |
| `03` | **72-Fin Electronics Heatsink** (3-region CHT) | Full-native zero-Gmsh (fluid 0% tet) | 2,469,723 | 13.39M | `binary_gz` `972.88 → 211.82 MiB` (**-78.2%**); readback RSS **-51.1%** | `0/0/0/0` |
| `04` | **Industrial Centrifugal Pump** *(SimScale open geometry)* | Full-native zero-Gmsh | 608,764 | 3.31M | `31,747` Hexcore + `515K` poly (**0.00% tet**) | `0/0/0/0` |
| `05` | **Industrial Fan Impeller** | Full-native zero-Gmsh | 253,429 | 1.49M | `32,883` Hexcore (**0% tet**); 8-core `509.21 → 340.72 s` (**1.49×**) | `0/0/0/0` |
| `06` | **Windsor Automotive Body** (wake BOI) | Full-native zero-Gmsh | 62,499 | 0.34M | `17,721` Hexcore (`28.4%`, **0% tet**); Min OQ `0.05004`; **-47.97%** cells vs uniform fine | `0/0/0/0` |
| `07` | **4-Fin Conformal CHT Heatsink** | Full-native zero-Gmsh | 1,479,072 | 4.48M | Min OQ **`1.000`**; 10-layer `80 μm` BL; 8-core `7.26 s` (**1.88×**) | `0/0/0/0` |
| `08` | **Centrifugal Pump MRF** | Full-native zero-Gmsh | 23,254 | 0.16M | `906/906` paired faces; max radial error `3.03×10⁻¹⁵ m` (**0% tet**) | `0/0/0/0` |

> **Full-Native Notes**:
> - For the **Cyclist** full-native zero-Gmsh pipeline (1,289,779 cells), OpenMP + lifecycle cleanup cut 8-core peak RSS from `16,773.8 → 9,787.5 MiB` (**-41.7%**) with `1.84×` speedup vs the recovery-only baseline (`0/0/0/0` in Fluent). Showcase image `01` displays the smoother `954,689`-cell `OCCT + Poly-Hexcore` build because the native CDT buffer still produces thin high-aspect transition cells inside the narrow wheel/arm cavity (tracked for upcoming quality polishing).
> - For the **5-Region Francis Turbine**, `binary_gz` export compression benchmarks below were measured on the `2,495,205`-cell full-native runner-Hexcore build (`0/0/0/0` in Fluent). Showcase image `02` displays the `2,719,385`-cell all-5-region Poly-Hexcore build (`0.0%` tetrahedra in every domain).

## 2. `PackedFaces` CSR Memory Chassis Impact

| Benchmark | Metric | Before CSR | After CSR | Change |
|---|---|---:|---:|---:|
| **4-Fin CHT Heatsink** (1-core) | Peak RSS | — | — | **-39.1%** |
| **4-Fin CHT Heatsink** (8-core) | Peak RSS / Wall Time | — | — | **-38.9% / -31.3%** |
| **72-Fin CHT Readback** (13.39M faces) | Peak RSS | 4,935.7 MiB | 2,412.2 MiB | **-51.1%** |
| **72-Fin CHT Readback** (13.39M faces) | Wall Time | — | — | **-28.4%** |
| **Industrial Fan Impeller** (1-core) | Peak RSS / Wall Time | — | — | **-20.1% / -5.3%** |
| **10-Case Suite** | Large list `pack()` calls (`>100K` faces) | 315 | 0 | **-100%** |
| **Microbenchmark** (1 to 2M faces) | `pack()` latency | O(N) copy | ~295 ns | **O(1) zero-copy** |

## 3. Fluent XF Binary & Gzip Export Performance

| Case | Format | File Size | Export Time | Local Readback | Size Reduction |
|---|---|---:|---:|---:|---:|
| **72-Fin CHT** (2.47M cells) | `ascii` | 972.88 MiB | 53.30 s | 11.88 s | baseline |
| **72-Fin CHT** (2.47M cells) | `binary` | 528.94 MiB | 14.20 s (**3.75×**) | 1.40 s (**8.49×**) | **-45.6%** |
| **72-Fin CHT** (2.47M cells) | `binary_gz` | **211.82 MiB** | 23.04 s | 4.37 s | **-78.2%** |
| **5-Region Francis Turbine** (2.50M cells) | `ascii` | 556.45 MiB | 19.42 s | 6.67 s | baseline |
| **5-Region Francis Turbine** (2.50M cells) | `binary` | 312.07 MiB | 0.94 s (**20.7×**) | 0.90 s (**7.41×**) | **-43.9%** |
| **5-Region Francis Turbine** (2.50M cells) | `binary_gz` | **153.15 MiB** | 7.35 s | 2.80 s | **-72.5%** |

- Fluent `3ddp -t1` native verification: **24/24** `0/0/0/0` (zero errors, zero warnings).
- Cross-version readback: Fluent `binary_gz` **12/12** direct read verified on Fluent 2022 R2.

## 4. OpenMP 8-Thread Scaling

| Case | Single-Thread Optimized Baseline (s) | OpenMP 8-Thread (s) | Speedup | Avg CPU Utilization |
|---|---:|---:|---:|---:|
| **4-Fin CHT Heatsink** | 13.69 | 7.26 | **1.88×** | 211.0% → 229.5% |
| **Industrial Fan Impeller** | 509.21 | 340.72 | **1.49×** | 153.6% → 206.9% |
| **72-Fin CHT Heatsink** | 1,031.59 | 750.48 | **1.37×** | 175.5% → 209.6% |
| **Centrifugal Pump MRF** | 109.02 | 79.56 | **1.37×** | 112.1% → 128.8% |
| **Windsor Automotive Body** | 97.62 | 77.96 | **1.25×** | 134.9% → 159.0% |
| **Cyclist (2-Level BOI, native)** | recovery baseline | — | **1.84×** (`1→8`: **1.67×**) | 146.1% → 215.6% |

- Default `N = 1` strictly maintains OS `Threads == 1`.
- Multi-thread outputs (`N = 1, 2, 4, 8`) match byte-for-byte via SHA-256.

## 5. Blind Unseen STEP Robustness & Regression Gate

- **Unseen External STEP Blind Audit**: **23 / 31** eligible industrial CAD models passed end-to-end strictly in native zero-Gmsh mode, surpassing the **22 / 31** historical legacy SDK union.
- **Automated Regression Suite**:
  - Host full suite: **973 passed, 25 subtests passed, 0 failed, 0 skipped**
  - Zero-Gmsh isolated suite: **940 passed, 0 failed, 0 skipped**
- **Dual-Solver Thermal Cross-Check (4-Fin CHT, 1.59M cells)**:
  - Independent solver vs Fluent 22.1 outlet mass-weighted ΔT: **`1.437254 K` vs `1.437250 K`** (6-significant-digit agreement, static pressure drop difference `-0.125%`).
