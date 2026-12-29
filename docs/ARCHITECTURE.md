# PolyPrism Architecture Overview

> This document describes the high-level architecture and engineering design of **PolyPrism** without exposing proprietary kernel source code.

## 1. Native Geometry & Meshing Stack

PolyPrism uses an **independently developed C++20 meshing engine** built on top of **Open CASCADE Technology (OCCT, LGPL v2.1 + Linking Exception)**. The default native mode has zero GPL/AGPL dependency across meshing stages, while an optional SDK front-end mode remains available for comparison and selected complex multi-region workflows.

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

## 2. Pipeline Stages

| Stage | Responsibility | Key Engineering Properties |
|---|---|---|
| **Stage 0 — CAD & Preflight** | STEP import, unit normalization, degenerate-pole filtering, segmented solid volume integration, outlier-area guards, pilot gap probing, MRF overlap checks | Prevents silent CAD corruption from propagating into meshing |
| **Stage 1 — Native Surface Mesh** | Per-face parallel 1D curve discretization and 2D UV parametric triangulation with curvature, proximity, and multi-level BOI sizing | OpenMP-parallel across independent CAD faces |
| **Stage 2 — Boundary Layer** | Normal extrusion / swept prism layers with opposing-wall angle-consistent gap checks, automatic local layer compression, and thin-slot protection | Preserves BL coverage across sharp fillets and narrow gaps |
| **Stage 3 — Hexcore Octree** | Axis-aligned 2:1 balanced octree core with strict clearance stripping (`K = 1 / 2 / 3` buffer control) and BOI refinement | Maximizes orthogonal Hex volume fraction (`hex_min_oq = 1.0` in interior core) |
| **Stage 4 — Native 3D CDT** | Constrained Delaunay tetrahedralization for pure-poly domains and Hexcore transition buffers, with multi-sided cavity recovery and Steiner pullback | Handles tight industrial gaps and multi-region turbomachinery domains |
| **Stage 5 — Polyhedral Closure** | Vertex-dual polyhedralization, centroid-positivity enforcement, cross-face fan self-intersection elimination, and orthogonal-quality polishing | Targets zero negative volumes, zero open cells, zero left-handed faces, and zero modified centroids |

## 3. Compact Face-Connectivity Storage (`PackedFaces` CSR)

PolyPrism replaces heap-heavy Python `list[list[int]]` face connectivity with an immutable **`int64` Compressed Sparse Row (CSR)** backing store:

- **O(1) zero-copy `pack()`**: ~295 ns median constant time from 1 face up to 2,000,000+ faces.
- **Eliminated transient boxing**: Large list-packing operations (`>100K` faces) dropped from **315 → 0** across the 10-case benchmark suite.
- **Reduced memory footprint**: 13.39M-face mesh readback peak RSS fell **51.1%** (`4,935.7 → 2,412.2 MiB`), and 1.48M-cell conformal CHT cold-build RSS fell **39.1%** (`2,413.6 → 1,469.4 MiB`).

## 4. Zero-Dependency Fluent XF Binary & Gzip Export

PolyPrism supports three export formats through a single CLI flag (`--format`) or project config (`"export": {"format": ...}`):

| Format | Extension | Encoding | Primary Use Case |
|---|---|---|---|
| `ascii` (default) | `.msh` | Standard Fluent ASCII | Maximum backward compatibility with legacy tooling and text inspection |
| `binary` | `.msh` | XF `3010` IEEE-754 `float64` nodes + `2013` signed `int32` faces + ASCII zone metadata | Fastest write & local readback (up to **20.7×** faster export, **8.49×** faster readback) |
| `binary_gz` | `.msh.gz` | Single-member deterministic gzip (`mtime=0`) wrapping XF binary | Archiving, CI artifacts, and cross-machine transfer (**72.5%–78.2%** smaller, natively readable by Fluent) |

All three formats preserve cell/face zone metadata, periodic pairs, MRF interfaces, and `polyprism.hexcore.v1` Hexcore annotations.

## 5. Deterministic OpenMP Parallelism

- **Explicit thread control**: `POLYPRISM_CPP_THREADS=N` enables OpenMP parallelism across both the OCCT surface extension (Stage 1) and C++20 meshing/export kernels (Stages 2–5).
- **Zero-leak default**: When unset or set to `1`, the runtime keeps OS thread count strictly at `Threads == 1` (verified via `/proc/self/status`, CPU utilization `99.7%–100.4%`).
- **Bit-exact determinism**: Across `N = 1, 2, 4, 8` threads, benchmarked cases produce byte-identical SHA-256 outputs.

## 6. Four-Tier Verification Framework

PolyPrism separates mesh verification into four distinct tiers (see [`benchmarks/BENCHMARKS.md`](../benchmarks/BENCHMARKS.md) for full details and raw logs):

1. **Topology Validity**: Closed watertight cells, positive volumes, zero orphan nodes, zero left-handed interface faces — checked offline and via ANSYS Fluent `3ddp -t1` `/mesh/repair-improve/report-poor-elements` (`0/0/0/0`).
2. **Geometric Quality**: Orthogonal quality, cell squish index, aspect ratio, expansion ratio, boundary-layer coverage, face wrap ratio, and Fluent degenerate-subtet counts.
3. **Solver Readiness & Cross-Solver Consistency**: Convergence stability and numerical agreement between two independent solvers run on the **same mesh** (e.g., 4-fin CHT refined mesh outlet ΔT `1.437254 vs 1.437250 K`).
4. **Physical Accuracy**: Grid-independence studies and comparison against experimental benchmarks (outside the current scope of this public showcase).
