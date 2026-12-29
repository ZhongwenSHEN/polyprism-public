# Verifiable Sample Mesh (`samples/`)

This directory provides a real, downloadable PolyPrism mesh generated strictly by the default native C++20 / OCCT backend (no optional SDK front-end) so anyone can independently import it into ANSYS Fluent, inspect topology and quality metrics, and run flow simulations.

## `windsor_automotive_boi.msh.gz`

| Field | Value |
|---|---|
| File | [`windsor_automotive_boi.msh.gz`](windsor_automotive_boi.msh.gz) |
| Format | Fluent XF Binary + deterministic single-member gzip (`mtime=0`) |
| Size | `7,198,966` bytes (`6.87 MiB`) |
| SHA-256 | `e0cd637ed73f1094b9bcf252c4f2762c8b2ca6990c5bfa83bc2d8df370b07f37` |
| Backend | Native C++20 / OCCT (zero-Gmsh) |
| Cells | `62,499` (`17,721` Hexcore + `17,803` prism BL + `26,975` polyhedral transition; `0` tetrahedra) |
| Faces / Nodes | `337,889` faces / `226,309` nodes |
| Hexcore volume fraction | `71.1%` (`28.4%` by cell count) |
| Fluent 2022 R1 `Min OQ` | `0.0500351` (`Max Squish = 0.949965`, `Max AR = 107.18`) |
| Fluent `report-poor-elements` | `0 / 0 / 0 / 0` (too small area / negative volume / bad quality / left-handed interface) |
| Degenerate subtets (Fluent) | `23` (reported separately from the four checks above; see [check log](../benchmarks/fluent_checks/windsor_automotive_boi_check.txt)) |
| Companion config template | [`examples/windsor_boi_v1.json`](../examples/windsor_boi_v1.json) |
| Quality distribution plot | [`assets/15_windsor_oq_distribution.svg`](../assets/15_windsor_oq_distribution.svg) |

## Independent Verification in ANSYS Fluent

Verify the checksum first:

```bash
sha256sum windsor_automotive_boi.msh.gz
# Expected: e0cd637ed73f1094b9bcf252c4f2762c8b2ca6990c5bfa83bc2d8df370b07f37
```

Then run Fluent in headless 3D double-precision mode:

```bash
fluent 3ddp -g -t1 -i verify_windsor.jou
```

With `verify_windsor.jou`:

```scheme
/file/read-case "windsor_automotive_boi.msh.gz"
/mesh/check-verbosity 3
/mesh/check
/mesh/quality
/mesh/repair-improve/report-poor-elements
/define/boundary-conditions/list-zones
/exit yes
```

Expected reference output from ANSYS Fluent 2022 R1 is archived verbatim (with only hostname, local paths, PIDs, license path, and harness markers redacted) in [`benchmarks/fluent_checks/windsor_automotive_boi_check.txt`](../benchmarks/fluent_checks/windsor_automotive_boi_check.txt).

> Note: On Linux, Fluent transparently reads `.msh.gz` via `gunzip -c`. On environments without `gunzip`, decompress locally (`gzip -dk windsor_automotive_boi.msh.gz`) and read the resulting `.msh` binary file.
