# Nintendo Switch Game Porting & 60 FPS Optimization Skill (`switch-game-porting`)

一套从多个真实 Nintendo Switch 移植、静态重编译、动态二进制重托管与洁净室原生重写项目中提炼的**生产级 AI Agent Skill 与完整工程百科全书**（支持 **Antigravity**、`npx skills`、**Claude Code**、**Codex**、**Cursor** 等支持 `SKILL.md` 规范的 AI 编程助手）。

A production-grade AI Agent Skill and engineering encyclopedia for porting, rehosting, statically recompiling, packaging, and optimizing games & native applications for Nintendo Switch (`libnx` / `deko3d` / `Mesa` / `DXVK+NVK` / Cortex-A57 / GM20B Maxwell).

---

## 核心覆盖能力 | What's Inside

- **六大移植路线选型与架构蓝图**：
  1. 洁净室原生 C++17 引擎重写 + 离线资产烘焙（*Assetto Corsa* / *LaTale* 级）
  2. 开源跨平台引擎 / UI 应用原生移植（Xash3D / Borealis + `libmpv` NVDEC）
  3. Android ARM64 `.so` 同进程原生重托管（Bionic ↔ Newlib 逐字节 ABI 垫片 + Fake JVM）
  4. Windows x86-32 PE 静态重编译（Smart-TSO + Pure SSA NEON + Top-N Clang ThinLTO）
  5. Xbox 360 PowerPC XEX 静态重编译（ReXGlue + 4.5 GiB 多视图内存 + NEON 安全异常蹦床 + 离线 `.dkpk`）
  6. 街机 Linux `i386` ELF32 动态翻译（自研 ELF32/Variant-2 TLS + 嵌入式 `Box64` ARM64 DynaRec）
- **Tegra X1 (Cortex-A57 + GM20B Maxwell) 五层 60 FPS 深度优化体系**：
  - CPU / 静态重编译 / JIT / 333 Hz 固定步物理与碰撞加速
  - GPU / `libdeko3d 0.5.0` 汇编级驱动 Bug `--wrap` 修复 / `uam` 着色器 GPR 悬崖突破 / 按通道选择性 `TiledCache` / 实机纯白闪屏六步排障法
  - 离屏目标协同缩容 / FSR 1.0 `EASU_DIRECT` / 阴影与反射减负 / 动态分辨率（DRS）
  - 3.2 GiB 内存硬预算池 / `ACRP` 小文件归并 / 异步日志与 12 代容灾原子存档
  - 4 层实机 PC/FP 采样剖析器、官方 APM 时钟钩子与 **75+ 项已实测证伪的“伪优化”黑名单**
- **封装、FAT32 多包与 HOS 12.0+ 原生 NCA LZ4 压缩**：
  - 生产级 `npdm.json`、NACP `0x3035 == 0` 防紫屏契约、`switch-tools` `elf2nso` 回读、Base + AddOnContent DLC 多 NSP，以及 **`hacBrewPackLZ` / `hbptool` 原生 NCA LZ4 + 16K/64K 跨文件块级去重标准流水线**
- **代码行级范式（`❌ vs ✅`）、跨端 MOD 转换管线与项目工程总宪章**：
  - 20 条行级代码范式、6 大底层子系统手把手实现、5 类着色器预编译脚本链、洁净室与开源许可证防火墙、五级验收证据链与多 Agent 协作隔离规范。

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
将 `skills/switch-game-porting` 复制到对应工具的 `skills/` 目录（如 `~/.claude/skills/` 或 `.agents/skills/`），或直接让人类开发者阅读单文件完整合集：
- 单文件离线通读版：[`docs/switch-game-porting-compendium.md`](./docs/switch-game-porting-compendium.md)

---

## 仓库目录结构 | Repository Structure

```text
switch-game-porting-skill/
├── skills/
│   └── switch-game-porting/
│       ├── SKILL.md                                                   # Skill 入口总纲、路线决策树与 25 条实机红线
│       └── references/
│           ├── 01-porting-routes-and-architecture.md                  # 六大移植路线与架构剖析
│           ├── 02-toolchain-cmake-linker-tricks.md                    # 工具链、CMake、ThinLTO 与链接器技巧
│           ├── 03-horizon-os-memory-threads-abi.md                    # HOS 内存别名、异常蹦床、TLS、ABI 与生命周期
│           ├── 04-graphics-deko3d-opengl-vulkan-shaders.md            # deko3d 0.5.0 驱动修复、Mesa/DXVK/NVK 与 uam
│           ├── 05-audio-input-fs-network-saves-ui.md                  # 音频、输入、文件系统、12 代原子存档与共享字体
│           ├── 06-packaging-nsp-nro-fat32-release.md                  # NRO/NSO/NSP、NPDM/NACP、FAT32 多包与 NCA LZ4 压缩
│           ├── 07-debugging-crashes-emulators-qa.md                   # 错误码速查、模拟器差异矩阵与防假绿 QA
│           ├── 08-project-chronicles-and-records.md                   # 真实移植工程里程碑、格式布局与排障案例档案
│           ├── 09-opt-cpu-recomp-jit-physics.md                       # CPU、静态重编译、Box64 DynaRec 与物理碰撞优化
│           ├── 10-opt-gpu-maxwell-shaders-rendering.md                # GPU、Maxwell 着色器、NEON 哨兵与白闪终极排障
│           ├── 11-opt-scene-lod-shadows-quality.md                    # 场景裁剪、LOD、阴影、FSR 1.0/DRS 与预设工程
│           ├── 12-opt-memory-io-loading-slimming.md                   # 内存预算、SD I/O 缓存、启动延迟与包体瘦身
│           ├── 13-opt-profiling-and-anti-patterns.md                  # 性能剖析器、APM 调频与 75+ 伪优化黑名单
│           ├── 14-game-types-engines-decompile-and-github-reuse.md    # 8 类游戏蓝图、反编译指南、开源复用与许可防火墙
│           ├── 15-mod-compatibility-and-pc-to-switch-conversion.md    # MOD 兼容架构与跨端/跨代 MOD 转换工程
│           ├── 16-operational-workflows-and-scripts-cookbook.md       # 着色器预编译、构建、NCA LZ4 打包与 QA 实操脚本
│           ├── 17-decision-playbook-and-bottleneck-recommendations.md # 10 类项目画像与 6 大硬件瓶颈对症决策教程
│           ├── 18-code-idioms-and-implementation-tutorials.md         # 20 条行级范式、6 大子系统实现与 5 堂优化实战课
│           └── 19-project-governance-and-engineering-rules.md         # 工程总宪章、证据五态、门禁冻结律与多 Agent 规范
├── docs/
│   └── switch-game-porting-compendium.md                              # 单文件完整合并版（含全书目录与文内锚点跳转）
├── LICENSE                                                            # MIT License
└── README.md
```

---

## 合规与洁净室声明 | Clean-Room & Legal Notice

本仓库**仅包含纯技术文档、开源工具链用法（`devkitPro` / `libnx` / `deko3d` / `uam` / `Mesa`）与通用洁净室工程模式示例**，不包含也不提供任何商业游戏资产、受版权保护的二进制文件、专有 SDK 组件、固件、加密密钥或绕过第三方保护的内容。所有涉及本地游戏的测试与格式转换均须基于用户合法持有的正版软件副本在本地离线环境中进行。

## License

Released under the [MIT License](./LICENSE).
