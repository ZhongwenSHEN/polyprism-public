<div align="center">

# PolyPrism

**自研 C++20 / OCCT 多面体与 Poly-Hexcore CFD 网格引擎**

[English](README.md) · [简体中文](README_zh.md)

[![Status](https://img.shields.io/badge/status-Public%20Technical%20Preview-2563eb.svg)](benchmarks/BENCHMARKS.md)
[![Kernel](https://img.shields.io/badge/kernel-C%2B%2B20%20%2F%20OCCT%20(LGPL%20v2.1)-0f766e.svg)](docs/ARCHITECTURE.md)
[![Fluent Check](https://img.shields.io/badge/Fluent%203ddp%20--t1-0%2F0%2F0%2F0-16a34a.svg)](benchmarks/fluent_checks/)
[![Tests](https://img.shields.io/badge/regression-973%20passed-16a34a.svg)](benchmarks/BENCHMARKS.md)
[![Showcase License](https://img.shields.io/badge/showcase%20docs-Apache--2.0-64748b.svg)](LICENSE)
[![Core Engine](https://img.shields.io/badge/core%20engine-proprietary%20(closed--source)-334155.svg)](NOTICE)

</div>

> **公开技术展示仓库** — 本仓库展示 **PolyPrism** 的整体架构、工程实测基准、可直接下载导入 Fluent 检验的样例网格（`.msh.gz`）、Fluent 原生检查日志、2.5K 3D 剖切渲染图、原生 SVG 2D 矢量剖面、Fluent 流场验证图以及示例配置模板。核心 C++20/OCCT 网格内核保持闭源（详见 [NOTICE](NOTICE)）。

---

## 核心亮点

- **自研 C++20 / OCCT 网格生成内核 + 可选双后端协同** — 基于 **Open CASCADE Technology（OCCT，LGPL v2.1 + Linking Exception）** 与 **C++20** 独立开发参数曲面剖分、带狭缝保护的推进边界层、2:1 平衡八叉树 Hexcore、约束 Delaunay 四面体（CDT）与对偶多面体闭合，默认原生模式无 GPL/AGPL 依赖；同时保留可选 SDK 前端模式用于对照与部分复杂多域场景。
- **外部工业 STEP 模型测试结果** — 在 **31 个未参与开发的外部工业 STEP 模型**测试中，默认原生后端端到端通过 **23 / 31（74.2%）**，历史 SDK 参考方案并集通过 **22 / 31（71.0%）**（8 例未通过原因分类见 [benchmarks/BENCHMARKS.md](benchmarks/BENCHMARKS.md#5-external-industrial-step-test-results--failure-taxonomy)）。
- **基于 CSR 的紧凑面连接存储（`PackedFaces`）** — 不可变 `int64` CSR 面连接存储（`pack()` 中位耗时 **~295 ns O(1) 零拷贝**），将 **1,339 万面**大网读回峰值 RSS 降低 **51.1%**（`4,935.7 → 2,412.2 MiB`），148 万胞共形 CHT 冷建 RSS 降低 **39.1%**（`2,413.6 → 1,469.4 MiB`）。
- **零第三方依赖 Fluent XF 二进制与 Gzip 导出** — 相较默认 `ascii` 格式，显式 `--format binary`（`3010`/`2013` IEEE-754）导出最高加速 **20.7×**（5 域水轮机）、读回最高加速 **8.49×**（72 鳍片散热器）；启用确定性 `--format binary_gz`（`.msh.gz`）后，250 万胞网格文件体积缩减 **72.5%–78.2%**（72 鳍片散热器 `972.88 → 211.82 MiB`）。默认保持标准 `ascii`。
- **确定性 OpenMP 多核并行** — Stage 1（按 CAD 面并行）与 Stage 2–5 / 导出共享 `POLYPRISM_CPP_THREADS=N`，默认严格保持操作系统单线程 `Threads == 1`，在 `1 / 2 / 4 / 8` 线程下产出**字节级一致 SHA-256**。同版本 `1→8` 线程加速比在 25 万–247 万胞大算例上为 **1.43×–1.77×**（2 万–6 万胞小算例受串行阶段占比限制为 **1.03×–1.16×**）。
- **自动化回归测试与 Fluent 独立网格检查** — 全仓 **973 项自动化回归测试全部通过**（`0` 失败、`0` 跳过），并通过独立 ANSYS Fluent `3ddp -t1` **`0/0/0/0`** `report-poor-elements` 检查（零过小面、零负体积、零低质量面、零左手接口面）。

---

## 可下载样例网格与独立验证

无需公开源码，任何人均可直接下载以下样例网格导入 ANSYS Fluent 复核拓扑与质量：

- **可下载样例网格**：[`samples/windsor_automotive_boi.msh.gz`](samples/windsor_automotive_boi.msh.gz)（`6.87 MiB`，SHA-256 `e0cd637ed73f1094b9bcf252c4f2762c8b2ca6990c5bfa83bc2d8df370b07f37`）— `62,499` 单元（`17,721` Hexcore + `17,803` 棱柱 BL + `26,975` 多面体过渡，`0%` 四面体），完全由默认 **自研 C++20 / OCCT** 后端生成。
- **Fluent 复核步骤**：[`samples/README.md`](samples/README.md)（含可直接复制执行的 `fluent 3ddp -g -t1` 命令）。
- **Fluent 原生检查日志**：[`benchmarks/fluent_checks/windsor_automotive_boi_check.txt`](benchmarks/fluent_checks/windsor_automotive_boi_check.txt) · [`benchmarks/fluent_checks/cht_4fin_heatsink_check.txt`](benchmarks/fluent_checks/cht_4fin_heatsink_check.txt)。

![Windsor Automotive Body OQ Distribution](assets/15_windsor_oq_distribution.svg)

*与 Fluent 2022 R1 `/mesh/quality` 7 位有效数字完全吻合：`Min OQ = 0.0500351`，`0` 个单元 `< 0.05`，`0.38%` `< 0.10`，`76.11% ≥ 0.50`，`40.85% ≥ 0.80`，中位数 `0.713`。最差单元（`ID 21650`）位于车底近地面多面体缓冲过渡区（`z = 3.16 mm`）。*

---

## 3D 工业网格展示（2.5K QHD）

以下全部 8 张 3D 图像均由真实 PolyPrism 导出网格通过 **VTK Crinkle-Clip 实体剖切**（`2560×1440` 超采样）直接渲染生成，无艺术修饰或合成几何。**后端图例**：
- **`自研 C++20 / OCCT`**：默认原生后端（全流程无 GPL/AGPL 依赖）。
- **`OCCT + 可选 SDK 前端 + PolyPrism 六面体核心/对偶`**：使用 PolyPrism 的 OCCT 几何管线搭配可选 SDK 表面/四面体前端，再交由 PolyPrism 自研边界层、八叉树 Hexcore 与对偶多面体闭合模块完成体网格生成。

### 外流空气动力学与两级 BOI 加密

![Cyclist Aerodynamics Poly-Hexcore 2-Level BOI](assets/01_cyclist_boi_3d_cutaway.png)

*954,689 单元 · 383 万面 · 580,120 Hexcore（**体积占比 81.5%**）· 0% 四面体 · 两级尾迹 BOI · `OCCT + 可选 SDK 前端 + PolyPrism 六面体核心/对偶` · Fluent `0/0/0/0`。*

### 多域旋转机械（5 域混流式水轮机 — SimScale 开源几何）

![5-Region Francis Turbine All-Poly-Hexcore MRF](assets/02_francis_turbine_5region_mrf.png)

*2,719,385 单元 · 1,409 万面 · 5 个计算域（蜗壳、固定导叶、活动导叶、转轮、尾水管）均采用 Poly-Hexcore 混合网格，含 36,741 个 Hexcore 单元，最终四面体单元占比 0% · `4/4` MRF 接口 · `OCCT + 可选 SDK 前端 + PolyPrism 六面体核心/对偶` · 几何下载自 SimScale 开源 CAD 模型。*

### 高密度共形共轭传热（72 鳍片三域电子散热器）

![72-Fin 3-Region Electronics Heatsink Conformal CHT](assets/03_electronics_72fin_cht_3d.png)

*2,469,723 单元 · 1,339 万面 · 3 域共形耦合（流体 Hexcore 0% 四面体 + 双侧各 36 片铜鳍片固体）· `binary_gz` `972.88 → 211.82 MiB`（**-78.2%**）· 读回峰值 RSS 降低 **51.1%** · `自研 C++20 / OCCT` · Fluent `0/0/0/0`。*

### 工业离心泵蜗壳（SimScale 开源几何）

![Industrial Centrifugal Pump Poly-Hexcore](assets/04_centrifugal_pump_volute_3d.png)

*608,764 单元 · 331 万面 · 31,747 Hexcore + 51.5 万多面体（**0.00% 四面体**）· `自研 C++20 / OCCT` · 几何下载自 SimScale 开源 CAD 模型 · Fluent `0/0/0/0`。*

### 工业风机叶轮与汽车外流空气动力学

![Industrial Fan Impeller Rotating Domain Poly-Hexcore](assets/05_industrial_fan_impeller_3d.png)

*253,429 单元 · 32,883 Hexcore（**0% 四面体**）· `自研 C++20 / OCCT` · `1→8` 线程：`487.19 → 340.72 s`（**1.43×**）· Fluent `0/0/0/0`。*

![Windsor Automotive Body Wake BOI](assets/06_windsor_automotive_boi_3d.png)

*62,499 单元 · 17,721 Hexcore（数量占 `28.4%` / 体积占 `71.1%`，**0% 四面体**）· `Min OQ = 0.05004` · `Max AR = 107.18` · `自研 C++20 / OCCT` · [下载 `.msh.gz`](samples/windsor_automotive_boi.msh.gz) · Fluent `0/0/0/0`。*

### 共形 CHT 精密边界层与多域 MRF

![4-Fin Conformal CHT Heatsink 10-Layer BL](assets/07_conformal_cht_4fin_3d.png)

*标准基准网格：1,479,072 单元（流体 `1,099,456` + 固体 `379,616`）· 10 层 `80 μm` 边界层 · 规则正交几何，`Min OQ = 1.000`（说明见[质量背景](benchmarks/BENCHMARKS.md#6-mesh-quality-context--diagnostics)）· `1→8` 线程：`12.63 → 7.26 s`（**1.74×**）· `自研 C++20 / OCCT` · [Fluent 日志](benchmarks/fluent_checks/cht_4fin_heatsink_check.txt)。*

![Centrifugal Pump MRF Sliding Interface](assets/08_centrifugal_pump_mrf_3d.png)

*23,254 单元 · 0% 四面体 · `906/906` 对配对 MRF 接口 · 最大径向误差 `3.03×10⁻¹⁵ m` · `自研 C++20 / OCCT` · Fluent `0/0/0/0`。*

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
        S4["Stage 4 · 自研 3D CDT 约束四面体<br/>边界与缓冲约束精确恢复、多面空腔重建与辅助点局部撤回"]
        S5["Stage 5 · 对偶多面体闭合与提质<br/>顶点对偶装配、质心正性保障、跨面扇自交清零与正交质量精修"]
        S1 --> S2 --> S3 --> S4 --> S5
    end

    subgraph T3["内存存储与导出验证"]
        CSR["PackedFaces CSR 面连接存储<br/>不可变 int64 面连接数组，O(1) 零拷贝打包（约 295 ns）"]
        EXP["Fluent XF 多格式导出器<br/>零依赖 ASCII、IEEE-754 Binary 与确定性 Gzip（.msh.gz）"]
        CHK["回归测试与 Fluent 独立检查<br/>离线几何检查 + 独立 ANSYS Fluent 3ddp -t1 原生检查（0/0/0/0）"]
        CSR --> EXP --> CHK
    end

    S0 --> S1
    S5 --> CSR
```

各阶段工程细节、内存布局、XF 二进制格式、确定性 OpenMP 机制与四层验证框架详见 [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md)。

---

## 性能实测总览

| 算例 | 后端 | 单元数 | 核心亮点 | Fluent 检查 |
|---|---|---:|---|---|
| **骑行者外流（两级 BOI）** | `OCCT + 可选 SDK 前端 + PolyPrism 六面体核心/对偶` | 954,689 | `81.5%` Hex 体积；0% 四面体；原生 8 核峰值 RSS 降低 **41.7%** *（129 万原生跑次）* | `0/0/0/0` |
| **5 域混流式水轮机** *(SimScale)* | `OCCT + 可选 SDK 前端 + PolyPrism 六面体核心/对偶` | 2,719,385 | 5 域均采用 Poly-Hexcore 混合网格（`36,741` Hexcore，最终 0% 四面体）；`4/4` MRF *（导出测试为 250 万原生转轮 Hexcore，gzip **-72.5%**）* | `0/0/0/0` |
| **72 鳍片三域共形 CHT** | `自研 C++20 / OCCT` | 2,469,723 | `binary_gz` **-78.2%**（`972.88 → 211.82 MiB`）；读回峰值 RSS 降低 **51.1%** | `0/0/0/0` |
| **工业离心泵蜗壳** *(SimScale)* | `自研 C++20 / OCCT` | 608,764 | `31,747` Hexcore + 51.5 万多面体（**0.00% 四面体**） | `0/0/0/0` |
| **工业风机叶轮** | `自研 C++20 / OCCT` | 253,429 | `1→8` 线程：`487.19 → 340.72 s`（**1.43×**）；8 核平均 CPU `206.9%` | `0/0/0/0` |
| **4 鳍片共形 CHT** *（标准网）* | `自研 C++20 / OCCT` | 1,479,072 | `Min OQ = 1.000`*；`1→8` 线程：`12.63 → 7.26 s`（**1.74×**）；CSR 峰值 RSS 降低 **39.1%** | `0/0/0/0` |
| **Windsor 车身** | `自研 C++20 / OCCT` | 62,499 | `Min OQ = 0.05004`；`76.11% ≥ 0.50`；`Max AR = 107.18`（[样例 `.msh.gz`](samples/windsor_automotive_boi.msh.gz)） | `0/0/0/0` |
| **离心泵 MRF** | `自研 C++20 / OCCT` | 23,254 | `906/906` 接口面；径向误差 `3.03×10⁻¹⁵ m` | `0/0/0/0` |

*\*规则正交几何走正交前沿与张量顶点对偶路径，说明见[质量背景](benchmarks/BENCHMARKS.md#6-mesh-quality-context--diagnostics)。完整基准（测试环境、CSR、XF binary/gzip、同版本 OpenMP `1→8`、外部 STEP 失败分类、四层验证体系）见 [benchmarks/BENCHMARKS.md](benchmarks/BENCHMARKS.md)。*

---

## CLI 工作流预览

```bash
# 1. STEP 拓扑检查与先导间隙探测
python -m polyprism inspect model.step --pilot-probe --out inspect.json

# 2. 自动生成 Poly-Hexcore 工程配置
python -m polyprism auto-config model.step --core poly_hexcore --out project.json --report auto.json

# 3. 几何与分区预检
python -m polyprism preflight project.json

# 4. 8 线程原生构建，并导出确定性 gzip XF 二进制网格
POLYPRISM_CPP_THREADS=8 python -m polyprism mesh project.json \
  --output-dir out_gz --format binary_gz --no-plots

# 5. 网格提质并支持跨格式转换（.msh.gz -> binary .msh）
python -m polyprism improve out_gz/model.msh.gz --project project.json \
  --out out_imp/improved.msh --format binary --target-min-oq 0.15
```

示例配置模板位于 [`examples/`](examples/)：
- [`examples/windsor_boi_v1.json`](examples/windsor_boi_v1.json)
- [`examples/cht_heatsink_v2.json`](examples/cht_heatsink_v2.json)
- [`examples/periodic_sector_v1.json`](examples/periodic_sector_v1.json)

---

## 路线图

```mermaid
flowchart TD
    A["当前能力<br/>自研 C++20/OCCT 网格管线  ·  PackedFaces CSR 面连接存储<br/>Fluent XF Binary 与确定性 Gzip 导出  ·  确定性 OpenMP 多核并行（1 / 2 / 4 / 8 线程）"]
    B["近期演进<br/>多域 3D Hexcore CHT 内存峰值优化  ·  狭腔原生 CDT 过渡单元精修<br/>模块化单域分治 MRF 拼接工作流"]
    C["后续分发<br/>公开 Docker / 评估版二进制预览  ·  标准化可复现 CLI 基准套件"]
    A --> B --> C
```

## 许可与声明

- 本仓库的公开文档、基准报告、配置模板、渲染图集与样例评估网格（`samples/`）采用 **[Apache-2.0](LICENSE)** 许可。
- PolyPrism 核心网格引擎源码与二进制保持**闭源（保留所有权利）**。完整声明、双后端归属与开源几何来源标注见 **[NOTICE](NOTICE)**。
