<div align="center">

# Nintendo Switch 游戏移植与 60 FPS 性能优化双核 Skill (`switch-game-porting`)

[![Ko-fi](https://img.shields.io/badge/Ko--fi-请我喝冰可乐%20%7C%20Buy%20me%20a%20Cold%20Cola-FF5E5B?style=for-the-badge&logo=ko-fi&logoColor=white)](https://ko-fi.com/arakiw)

一套采用 **“游戏移植工程 50% ✕ 游戏性能优化工程 50%” 双核等权（`1:1`）架构**、从多个真实量产级 Nintendo Switch 项目中无损提炼的**生产级 AI Agent Skill 与完整工程百科全书**。

</div>

[English](README_EN.md) | **简体中文**

![Architecture](https://img.shields.io/badge/architecture-50%25%20%E7%A7%BB%E6%A4%8D%20%C3%97%2050%25%20%E4%BC%98%E5%8C%96-brightgreen)
![Manuals](https://img.shields.io/badge/manuals-SKILL.md%20%2B%2025%20%E5%86%8C%E4%B8%93%E8%91%97-blue)
![Platform](https://img.shields.io/badge/target-Nintendo%20Switch%20(Tegra%20X1)-red)
![Compatibility](https://img.shields.io/badge/agents-Antigravity%20%7C%20npx%20skills%20%7C%20Claude%20Code%20%7C%20Cursor%20%7C%20Codex-purple)
![License](https://img.shields.io/badge/license-MIT-blue)

---

## 双核等权架构总览 | Dual-Core 50:50 Architecture

| 维度 | 第一主干：Switch 游戏移植与跨端生态工程（50% · 11 册专著） | 第二主干：Switch 游戏 60 FPS 性能极致优化工程（50% · 11 册专著） |
| --- | --- | --- |
| **适用场景** | 从零把 PC / 主机 / Android / 街机 / 开源引擎游戏搬上 Switch 实机并打包发布 | 把**任何已在 Switch 运行的游戏或引擎**从 15–25 FPS 优化至稳锁 30/40/60 FPS、消除顿挫/OOM/白闪 |
| **标准总流程** | `Phase P0 → Phase P6` 七阶段端到端移植闭环 | `Stage O0 → Stage O6` 七阶段端到端性能优化闭环 + 10 步改造流 |
| **红线与防坑** | **25 条移植与实机生存红线**（防 `2128-0007` 紫屏、死锁、拒装） | **20 条性能退化红线** + **75+ 项已实测证伪的“伪优化”黑名单** |
| **硬件/底层深度** | 6 大移植路线、5 种 HOS 虚拟内存映射、NEON 异常蹦床、Bionic/Linux/Win32 ABI、`libdeko3d 0.5.0` `--wrap` 驱动修复、FAT32 Multi-NSP + **HOS 12.0+ 原生 NCA LZ4 压缩** | Tegra X1 Roofline 带宽模型（揭示底座 `768 MHz` 不升带宽真相）、**Maxwell 32/64-GPR 断崖表**、ARM64 NEON/`__crc32cd` 算子库、3 核无锁 Horizon Futex、`uam/nv50_ir` 状态机展平、**原生 720p 七大帧图带宽手术**、按通道 `TiledCache`、`Deko3dSlabPool`、纯 ROP FSR 1.0 与 **60 项终审评分卡** |

---

## 核心覆盖能力 | What's Inside

### 第一主干：Switch 游戏移植与封装生态（11 册专著：`01`–`08`, `14`–`16`）
1. **六大移植路线选型与架构蓝图**：洁净室原生 C++17 重写、开源跨平台引擎/UI 移植（Xash3D / Borealis + `libmpv` NVDEC）、Android ARM64 `.so` 同进程重托管、Windows x86-32 PE 静态重编译、Xbox 360 PPC XEX 静态重编译、街机 Linux `i386` ELF32 `Box64` ARM64 DynaRec。
2. **工具链、Horizon OS 内核与图形驱动避坑**：零 Docker `SwitchWindows.cmake`、强符号 `__appInit()` 抢先自取 `KProcess`（破 `SessionCountMax=1` 独立 NSP 秒崩）、`libdeko3d 0.5.0` 汇编级驱动缺陷 `--wrap` 修补、12 代容灾原子存档与安全退出（防 HOME 蓝灯卡死）。
3. **跨端 MOD 转换、FAT32 分包与 HOS 12.0+ 原生 NCA LZ4 压缩**：生产级 `npdm.json`、NACP `0x3035 == 0` 铁律、`switch-tools` `elf2nso` 段回读、Base + AddOnContent DLC 多 NSP，以及 **`hacBrewPackLZ` / `hbptool` 原生 NCA LZ4 + 16K/64K 跨文件块去重脚本流（省 `13.6%–75.3%` 体积）**。

### 第二主干：Switch 游戏 30/40/60 FPS 性能极致优化（11 册专著：`09`–`13`, `20`–`25`）
1. **Tegra X1 微架构与 Roofline 帧预算工程学（`20`）**：3 颗应用核 Cortex-A57（`48K L1I / 32K L1D / 2M L2`）、`21.3 / 25.6 GB/s` 共享 LPDDR4 扣税账本、GM20B 各官方 APM 档算力、**32/64-GPR 占用率断崖表**与 30/40/60 FPS 逐阶段毫秒 & MB/帧硬预算。
2. **ARM64 NEON SIMD 算子库、L1D 局部性与 3 核无锁调度（`09`, `21`）**：4 路展开硬件 `__crc32cd` 动态环指纹、NEON FMA 混音/无分支比对/索引翻转归一化、冷热 SoA 剥离、窄键间接索引排序、去非 MMIO `volatile` + 后向循环空屏障（缩 NRO `-6.28 MB`）、Smart-TSO + Pure SSA、**Core 0/1/2 角色拓扑 + Dekker 守卫 Horizon Futex** 与 10 层 333 Hz 碰撞加速栈。
3. **Maxwell 编译器（`uam/nv50_ir`）减压与原生 720p 帧图手术（`10`, `22`）**：无环 `for(;;) switch` 状态机线性展平（`>64 GPR` 重着色器减少 **57%–94%**）、剥离 FS `invariant`、4-tap 增量累加、静态拆出 `PS_EarlyZ`（清 `KILLS_PIXELS`，实机单刀翻倍帧率）与 `PS_DepthAlpha`、**按通道智能选择性 `TiledCache`（阴影与单 Quad 0 Flush）**、`RG11B10_Float`（2× ROP）、30 Hz 曝光与后视镜、切死深度/死速度/死辉光，以及 64B NEON WC 哨兵（`-92.2%` 拷贝量）。
4. **显存 `Deko3dSlabPool`、压缩纹理与零卡顿流送（`12`, `23`）**：三池物理隔离 `Deko3dSlabPool`（`UploadRing` 帧内禁回绕 + 4 MiB 溢出链 + `ImageSlabPool` Fence 延迟合并回收）、`BC1..BC7` 与 `ASTC 4×4..8×8` 位宽矩阵、`DkTileSize_OneGob`、2-Way L1 纹理缓存、三重守卫 `max_tex_size=512` 与分帧配额无毛刺流送。
5. **帧节奏、最低输入延迟、纯 ROP FSR 1.0 与全引擎 60 项终审（`11`, `13`, `24`, `25`）**：Vblank 量化定律、`in_flight=2 + swapchain=4`、呈现前微秒级零延迟起搏器、纯 ROP 片元版 FSR 1.0（活跃边界钳位 + `EASU_DIRECT` + 3D/2D 分流）、机内 `L+R+Minus` 11 项实时中文调优菜单、**`deko3d`/OpenGL/Vulkan/Unity/Unreal/Godot 全栈优化处方**、75+ 伪优化黑名单与 **《60 项终极性能工程审计评分表》**。

---

## 快速安装 | Installation

### 方式 1：通过 `skills` CLI 一键安装（推荐）
```bash
npx skills add ArakiW/switch-game-porting-skill
```

### 方式 2：在 Antigravity 中安装
- **全局安装**（所有工作区生效）：将 `skills/switch-game-porting` 复制到 `~/.gemini/config/skills/switch-game-porting`
- **项目级安装**（随项目版本库共享）：将 `skills/switch-game-porting` 复制到项目根目录 `.agents/skills/switch-game-porting`

### 方式 3：在 Claude Code / Cursor / Codex 中使用
将 `skills/switch-game-porting` 复制到对应工具的 `skills/` 目录（如 `~/.claude/skills/` 或 `.agents/skills/`），或直接阅读单文件完整合集：
- 单文件离线通读版（全 26 章带文内锚点跳转）：[`docs/switch-game-porting-compendium.md`](./docs/switch-game-porting-compendium.md)

---

## 仓库目录结构 | Repository Structure

```text
switch-game-porting-skill/
├── skills/
│   └── switch-game-porting/
│       ├── SKILL.md                                                   # 双核等权总纲（Phase P0-P6 移植 ✕ Stage O0-O6 优化 + 45 条双红线）
│       └── references/
│           ├── [第一主干：Switch 游戏移植与跨端生态专著群 · 11 册]
│           ├── 01-porting-routes-and-architecture.md                  # 六大移植路线与架构剖析
│           ├── 02-toolchain-cmake-linker-tricks.md                    # 工具链、CMake、ThinLTO 与链接器技巧
│           ├── 03-horizon-os-memory-threads-abi.md                    # HOS 内存别名、__appInit 会话抢占、异常蹦床与 ABI
│           ├── 04-graphics-deko3d-opengl-vulkan-shaders.md            # deko3d 0.5.0 驱动修复、Mesa/DXVK/NVK 与 uam 避坑
│           ├── 05-audio-input-fs-network-saves-ui.md                  # 音频、输入、文件系统、12 代原子存档与共享字体
│           ├── 06-packaging-nsp-nro-fat32-release.md                  # NRO/NSO/NSP、NPDM/NACP、FAT32 多包与 NCA LZ4 压缩
│           ├── 07-debugging-crashes-emulators-qa.md                   # 错误码速查、模拟器差异矩阵与防假绿 QA
│           ├── 08-project-chronicles-and-records.md                   # 真实移植工程里程碑、格式字节布局与排障案例档案
│           ├── 14-game-types-engines-decompile-and-github-reuse.md    # 8 类游戏蓝图、反编译指南、开源复用与许可防火墙
│           ├── 15-mod-compatibility-and-pc-to-switch-conversion.md    # MOD 兼容架构与跨端/跨代 MOD 转换工程
│           ├── 16-operational-workflows-and-scripts-cookbook.md       # 着色器预编译、构建、NCA LZ4 打包与 QA 实操脚本
│           │
│           ├── [第二主干：Tegra X1 微架构与 60 FPS 性能优化专著群 · 11 册]
│           ├── 09-opt-cpu-recomp-jit-physics.md                       # CPU、Smart-TSO、Pure SSA、Box64 DynaRec 与 333Hz 碰撞栈
│           ├── 10-opt-gpu-maxwell-shaders-rendering.md                # GPU 录制、64B NEON WC 哨兵、软绘转 GOB 与白闪六步排障
│           ├── 11-opt-scene-lod-shadows-quality.md                    # 场景裁剪、次级通道差异化 LOD、阴影反射与画质预设
│           ├── 12-opt-memory-io-loading-slimming.md                   # 3.2 GiB 内存治理、SD I/O 缓存、首帧加速与包体瘦身
│           ├── 13-opt-profiling-and-anti-patterns.md                  # 剖析工具链、APM 调频、ABBA 规程与 75+ 伪优化黑名单
│           ├── 20-opt-tegra-x1-microarch-roofline-and-budgets.md      # Tegra X1 微架构、25.6GB/s 带宽扣税、GPR 断崖与帧预算账本
│           ├── 21-opt-arm64-neon-simd-cache-and-lockfree-scheduling.md# ARM64 NEON/CRC32C 算子库、32K L1D SoA 与 3 核无锁 Futex
│           ├── 22-opt-maxwell-shader-compiler-and-framegraph-surgery.md# uam/nv50_ir 状态机展平、Early-Z 与原生 720p 七大帧图手术
│           ├── 23-opt-vram-slab-allocator-textures-and-streaming.md   # Deko3dSlabPool 三池显存子分配、BCn/ASTC/OneGob 与无毛刺流送
│           ├── 24-opt-frame-pacing-input-latency-upscaling-and-hud.md # Vblank 帧节奏起搏器、低延迟纯 ROP FSR 1.0 与实时调优菜单
│           ├── 25-opt-genre-playbooks-and-end-to-end-60fps-audit.md   # 全引擎(deko3d/GL/VK/Unity/UE/Godot)优化处方与 60 项终审表
│           │
│           └── [双核通用枢纽群 · 3 册]
│               ├── 17-decision-playbook-and-bottleneck-recommendations.md # 10 类项目选型与 6 大硬件瓶颈对症决策教程
│               ├── 18-code-idioms-and-implementation-tutorials.md     # 20 条行级代码范式、6 大子系统实现与 5 堂优化改造课
│               └── 19-project-governance-and-engineering-rules.md     # 工程总宪章、证据五态、门禁冻结律与多 Agent 规范
├── docs/
│   └── switch-game-porting-compendium.md                              # 单文件完整合并版（全 26 章目录与文内锚点跳转）
├── LICENSE                                                            # MIT License
├── README.md                                                          # 简体中文主页（含双语切换）
└── README_EN.md                                                       # Full English Homepage & 26-Document Reference Guide
```

---

## 合规与洁净室声明 | Clean-Room & Legal Notice

本仓库**仅包含纯技术文档、开源工具链用法（`devkitPro` / `libnx` / `deko3d` / `uam` / `Mesa`）与通用洁净室工程模式示例**，不包含也不提供任何商业游戏资产、受版权保护的二进制文件、专有 SDK 组件、固件、加密密钥或绕过第三方保护的内容。所有涉及本地游戏的测试与格式转换均须基于用户合法持有的正版软件副本在本地离线环境中进行。

## License

Released under the [MIT License](./LICENSE).
