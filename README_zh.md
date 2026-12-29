<div align="center">

# PolyPrism

**净室 C++20 / OCCT 多面体与 Poly-Hexcore CFD 网格引擎**

[English](README.md) · [简体中文](README_zh.md)

[![Status](https://img.shields.io/badge/status-Public%20Technical%20Preview-2563eb.svg)](benchmarks/BENCHMARKS.md)
[![Kernel](https://img.shields.io/badge/kernel-C%2B%2B20%20%2F%20OCCT%20(LGPL%20v2.1)-0f766e.svg)](docs/ARCHITECTURE.md)
[![Fluent Check](https://img.shields.io/badge/Fluent%203ddp%20--t1-0%2F0%2F0%2F0-16a34a.svg)](benchmarks/BENCHMARKS.md)
[![Tests](https://img.shields.io/badge/regression-973%20passed-16a34a.svg)](benchmarks/BENCHMARKS.md)
[![Showcase License](https://img.shields.io/badge/showcase%20docs-Apache--2.0-64748b.svg)](LICENSE)
[![Core Engine](https://img.shields.io/badge/core%20engine-proprietary%20(closed--source)-334155.svg)](NOTICE)

</div>

> **公开技术展示仓库** — 本仓库展示 **PolyPrism** 的整体架构、工程实测基准、2.5K 3D 剖切渲染图、原生 SVG 2D 矢量剖面、Fluent 流场验证图以及脱敏配置模板。核心 C++20/OCCT 网格内核保持闭源（详见 [NOTICE](NOTICE)）。

---

## 核心亮点

- **净室全原生内核 + 可选双后端灵活协同** — 基于 **Open CASCADE Technology（OCCT，LGPL v2.1 + Linking Exception）** 与 **C++20** 从零自研参数曲面剖分、带狭缝保护的推进边界层、2:1 平衡八叉树 Hexcore、约束 Delaunay 四面体（CDT）与对偶多面体闭合，同时保留可选 SDK 前端对照与复杂多域互操作能力。
- **盲测鲁棒性反超历史 SDK** — 在 **31 个未见外部工业 STEP 模型**盲测中，全原生零 Gmsh 模式端到端通过 **23 / 31**，超越历史旧版 SDK 并集（**22 / 31**）。
- **紧凑 `PackedFaces` CSR 内存底盘** — 不可变 `int64` CSR 面连接存储（`pack()` **~295 ns O(1) 零拷贝**），将 **1,339 万面**大网读回峰值 RSS 压降 **51.1%**（`4,935.7 → 2,412.2 MiB`），148 万胞共形 CHT 冷建 RSS 压降 **39.1%**。
- **零第三方依赖 Fluent XF 二进制与 Gzip 导出** — 支持显式 `--format binary`（`3010`/`2013` IEEE-754）与确定性 `--format binary_gz`（`.msh.gz`），250 万胞网格体积缩减 **72.5%–78.2%**（`972.9 → 211.8 MiB`），导出最高提速 **20.7×**、读回提速 **8.49×**；默认保持标准 `ascii`。
- **确定性 OpenMP 多核并行** — Stage 1（按 CAD 面并行）与 Stage 2–5 / 导出共享 `POLYPRISM_CPP_THREADS=N`，默认严格保持单线程 `Threads == 1`，在 `1 / 2 / 4 / 8` 线程下产出**字节级一致 SHA-256**（8 核提速 **1.49×–1.88×**）。
- **工业级双层质量门控** — 全仓 **973 项自动化回归测试全部通过**（`0` 失败、`0` 跳过），并通过独立 ANSYS Fluent `3ddp -t1` 原生 **`0/0/0/0`** 体检（零负体积、零开放单元、零左手面、零修正形心）。

---

## 3D 工业网格展示（2.5K QHD）

以下全部 8 张 3D 图像均由真实 PolyPrism 导出网格通过 **VTK Crinkle-Clip 实体剖切**（`2560×1440` 超采样）直接渲染生成，无艺术修饰或合成几何；每张图均如实标注所用后端（`Full-Native Zero-Gmsh` 与 `OCCT + Poly-Hexcore`）。

### 外流空气动力学与两级 BOI 加密

![Cyclist Aerodynamics Poly-Hexcore 2-Level BOI](assets/01_cyclist_boi_3d_cutaway.png)

*954,689 单元 · 383 万面 · 580,120 Hexcore（**体积占比 81.5%**）· 0% 四面体 · 两级尾迹 BOI · `OCCT + Poly-Hexcore` · Fluent `0/0/0/0`。*

### 多域旋转机械（5 域混流式水轮机 — SimScale 开源几何）

![5-Region Francis Turbine All-Poly-Hexcore MRF](assets/02_francis_turbine_5region_mrf.png)

*2,719,385 单元 · 1,409 万面 · **全 5 域 100% Poly-Hexcore（0% 四面体）**（蜗壳、固定导叶、活动导叶、转轮、尾水管）· 36,741 Hexcore · `4/4` MRF 接口 · `OCCT + Poly-Hexcore` · 几何下载自 SimScale 开源 CAD 模型。*

### 高密度共形共轭传热（72 鳍片三域电子散热器）

![72-Fin 3-Region Electronics Heatsink Conformal CHT](assets/03_electronics_72fin_cht_3d.png)

*2,469,723 单元 · 1,339 万面 · 3 域共形耦合（流体 100% Poly-Hexcore 0% 四面体 + 双侧各 36 片铜鳍片固体）· `binary_gz` `972.9 → 211.8 MiB`（**-78.2%**）· 读回 RSS **-51.1%** · 全原生零 Gmsh · Fluent `0/0/0/0`。*

### 工业离心泵蜗壳（SimScale 开源几何）

![Industrial Centrifugal Pump Poly-Hexcore](assets/04_centrifugal_pump_volute_3d.png)

*608,764 单元 · 331 万面 · 31,747 Hexcore + 51.5 万多面体（**0.00% 四面体**）· 全原生零 Gmsh · 几何下载自 SimScale 开源 CAD 模型 · Fluent `0/0/0/0`。*

### 工业风机叶轮与汽车外流空气动力学

![Industrial Fan Impeller Rotating Domain Poly-Hexcore](assets/05_industrial_fan_impeller_3d.png)

*253,429 单元 · 32,883 Hexcore（**0% 四面体**）· 全原生零 Gmsh · 8 核耗时 `509.2 → 340.7 s`（**1.49×**）· Fluent `0/0/0/0`。*

![Windsor Automotive Body Wake BOI](assets/06_windsor_automotive_boi_3d.png)

*62,499 单元 · 17,721 Hexcore（28.4%，**0% 四面体**）· Min OQ `0.05004` · 较均匀细网单元数降低 **-47.97%** · 全原生零 Gmsh · Fluent `0/0/0/0`。*

### 共形 CHT 精密边界层与多域 MRF

![4-Fin Conformal CHT Heatsink 10-Layer BL](assets/07_conformal_cht_4fin_3d.png)

*1,479,072 单元 · 10 层 `80 μm` 边界层（**0% 四面体**）· Min OQ **`1.000`** · 8 核耗时 `7.26 s`（**1.88×**）· 双求解器出口温升一致：**`1.437254 vs 1.437250 K`** · 全原生零 Gmsh。*

![Centrifugal Pump MRF Sliding Interface](assets/08_centrifugal_pump_mrf_3d.png)

*23,254 单元 · 0% 四面体 · `906/906` 对配对 MRF 接口 · 最大径向误差 `3.03×10⁻¹⁵ m` · 全原生零 Gmsh · Fluent `0/0/0/0`。*

---

## 2D 矢量网格剖面（SVG）与 Fluent 流场验证

纯 2D 网格剖面均由真实网格切片直接导出为**原生 SVG 矢量图**，任意放大不失真；含连续云图的 Fluent 流场图保留 300 DPI 高清输出。

### Hexcore 缓冲层过渡（`K = 1 / 2 / 3`，SVG）

![Hexcore Buffer Layers K1 K2 K3](assets/09_2d_hexcore_buffer_k1_k2_k3.svg)

*双段开缝翼中展截面（`Y = 0`）：八叉树 Hexcore 缓冲层宽度对比（`K = 1`、`K = 2` 默认、`K = 3` 加宽）。*

### 4 鳍片共形 CHT 散热器剖面（SVG）

![4-Fin CHT Cross Section](assets/10_2d_cht_heatsink_section.svg)

*`X = 0.06 m` 全截面、8 mm 翅间流道与根部边界层、以及 4 mm 顶隙细节。*

### Windsor 车身对称面网格（SVG）

![Windsor Mesh Centerline](assets/11_2d_windsor_mesh_section.svg)

*`Y = 0 m` 整车与地面、50 mm 底盘间隙及斜背尾迹边界层局部放大。*

### Windsor 车身 Fluent 速度场（300 DPI）

![Windsor Fluent Flow Field](assets/12_2d_windsor_fluent_flow.png)

*Fluent 实算对称面速度云图、面内流线与总压系数（$C_{p0}$）分布。*

### 双段开缝翼 — 缝隙射流与 $C_p$ 验证（300 DPI）

![Slotted Wing Fluent Validation](assets/13_2d_slotted_wing_fluent_validation.png)

*中展面速度与流线、喉道/襟翼前缘射流细节、静压云图与翼面 $C_p$ 分布。*

### 45° 蝶阀 — 尾迹与剖面网格（SVG）

![Butterfly Valve Cross Section](assets/14_2d_butterfly_valve_section.svg)

*`Z = 0 m` 入口、45° 倾斜阀盘、6D 尾迹及轮毂局部边界层网格。*

---

## 架构概览

```mermaid
flowchart TD
    subgraph T1["几何前端与预检"]
        STEP["水密 STEP 几何输入<br/>单域与多域工业装配 CAD（OCCT LGPL v2.1 + Linking Exception）"]
        S0["Stage 0 · 几何审计与预检<br/>单位归一化、退化极点过滤、分段体积积分与先导间隙探测"]
        STEP --> S0
    end

    subgraph T2["核心网格生成管线"]
        S1["Stage 1 · 原生 1D/2D 参数曲面剖分<br/>OpenMP 按面并行曲线离散与 UV 参数三角剖分（支持曲率与 BOI 尺寸）"]
        S2["Stage 2 · 推进边界层生成<br/>狭缝感知的各向异性棱柱层推进、对壁夹角检查与薄缝自动压缩保层"]
        S3["Stage 3 · 2:1 平衡八叉树 Hexcore<br/>严格净高剥离正交核心（K = 1 / 2 / 3 缓冲控制）与多级尾迹 BOI 加密"]
        S4["Stage 4 · 净室 3D CDT 约束四面体<br/>边界与缓冲约束精确恢复、多面空腔重建与辅助点局部撤回"]
        S5["Stage 5 · 对偶多面体闭合与提质<br/>顶点对偶装配、质心正性保障、跨面扇自交清零与正交质量精修"]
        S1 --> S2 --> S3 --> S4 --> S5
    end

    subgraph T3["内存底盘与导出验证"]
        CSR["PackedFaces CSR 紧凑内存底盘<br/>不可变 int64 面连接数组，O(1) 零拷贝打包（约 295 ns）"]
        EXP["Fluent XF 多格式导出器<br/>零依赖 ASCII、IEEE-754 Binary 与确定性 Gzip（.msh.gz）"]
        CHK["双层严格验证门控<br/>离线严格几何体检 + 独立 ANSYS Fluent 3ddp -t1 原生检查（0/0/0/0）"]
        CSR --> EXP --> CHK
    end

    S0 --> S1
    S5 --> CSR
```

各阶段工程细节、内存布局、XF 二进制格式与确定性 OpenMP 机制详见 [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md)。

---

## 性能实测总览

| 算例 | 后端 | 单元数 | 核心亮点 | Fluent 体检 |
|---|---|---:|---|---|
| **骑行者外流（两级 BOI）** | `OCCT + Poly-Hexcore` | 954,689 | `81.5%` Hex 体积；0% 四面体；全原生 8 核 RSS **-41.7%** | `0/0/0/0` |
| **5 域混流式水轮机** *(SimScale)* | `OCCT + Poly-Hexcore` | 2,719,385 | 全 5 域 0% 四面体；`4/4` MRF；全原生 `binary_gz` **-72.5%** | `0/0/0/0` |
| **72 鳍片三域共形 CHT** | 全原生 | 2,469,723 | `binary_gz` **-78.2%**（`972.9 → 211.8 MiB`）；读回 RSS **-51.1%** | `0/0/0/0` |
| **工业离心泵蜗壳** *(SimScale)* | 全原生 | 608,764 | `31,747` Hexcore + 51.5 万多面体（**0.00% 四面体**） | `0/0/0/0` |
| **工业风机叶轮** | 全原生 | 253,429 | 8 核耗时 `509.2 → 340.7 s`（**1.49×**）；平均 CPU `206.9%` | `0/0/0/0` |
| **4 鳍片共形 CHT** | 全原生 | 1,479,072 | Min OQ **`1.000`**；8 核耗时 `7.26 s`（**1.88×**）；CSR RSS **-39.1%** | `0/0/0/0` |
| **Windsor 车身（尾迹 BOI）** | 全原生 | 62,499 | Min OQ `0.05004`；较均匀细网减少 **-47.97%** 单元 | `0/0/0/0` |
| **离心泵 MRF** | 全原生 | 23,254 | `906/906` 接口面；径向误差 `3.03×10⁻¹⁵ m` | `0/0/0/0` |

完整基准对比（CSR、XF binary/gzip、OpenMP 扩展性、盲测与双求解器核验）见 [benchmarks/BENCHMARKS.md](benchmarks/BENCHMARKS.md)。

---

## CLI 工作流预览

```bash
# 1. STEP 拓扑体检与先导间隙探测
python -m polyprism inspect model.step --pilot-probe --out inspect.json

# 2. 自动生成 Poly-Hexcore 工程配置
python -m polyprism auto-config model.step --core poly_hexcore --out project.json --report auto.json

# 3. 几何与分区预检
python -m polyprism preflight project.json

# 4. 8 线程全原生构建，并导出确定性 gzip XF 二进制网格
POLYPRISM_CPP_THREADS=8 python -m polyprism mesh project.json \
  --output-dir out_gz --format binary_gz --no-plots

# 5. 网格提质并支持跨格式转换（.msh.gz -> binary .msh）
python -m polyprism improve out_gz/model.msh.gz --project project.json \
  --out out_imp/improved.msh --format binary --target-min-oq 0.15
```

脱敏配置模板位于 [`examples/`](examples/)：
- [`examples/windsor_boi_v1.json`](examples/windsor_boi_v1.json)
- [`examples/cht_heatsink_v2.json`](examples/cht_heatsink_v2.json)
- [`examples/periodic_sector_v1.json`](examples/periodic_sector_v1.json)

---

## 路线图

```mermaid
flowchart TD
    A["当前能力<br/>净室 C++20/OCCT 全原生管线  ·  PackedFaces CSR 紧凑内存底盘<br/>Fluent XF Binary 与确定性 Gzip 导出  ·  确定性 OpenMP 多核并行（1 / 2 / 4 / 8 线程）"]
    B["近期演进<br/>多域 3D Hexcore CHT 内存峰值优化  ·  狭腔原生 CDT 过渡单元精修<br/>模块化单域分治 MRF 拼接工作流"]
    C["后续分发<br/>公开 Docker / 评估版二进制预览  ·  标准化可复现 CLI 基准套件"]
    A --> B --> C
```

## 许可与声明

- 本仓库的公开文档、基准报告、配置模板与渲染图集采用 **[Apache-2.0](LICENSE)** 许可。
- PolyPrism 核心网格引擎源码与二进制保持**闭源（保留所有权利）**。完整声明、双后端归属与开源几何来源标注见 **[NOTICE](NOTICE)**。
