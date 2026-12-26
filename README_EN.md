<div align="center">

# Nintendo Switch Game Porting & 60 FPS Optimization Skill

[![Ko-fi](https://img.shields.io/badge/Ko--fi-Buy%20me%20a%20Cold%20Cola-FF5E5B?style=for-the-badge&logo=ko-fi&logoColor=white)](https://ko-fi.com/arakiw)

A dual-core, equal-weight (**50% End-to-End Game Porting ✕ 50% Hardcore Tegra X1 30/40/60 FPS Performance Optimization**) AI Agent Skill and production engineering encyclopedia for Nintendo Switch.

</div>

> **Clean-Room & Source-Only Notice**: This repository contains **pure engineering documentation, open-source toolchain recipes (`devkitPro` / `libnx` / `deko3d` / `uam` / `Mesa`), and clean-room C++17 / ARM64 NEON / GLSL code idioms**. It ships **zero** proprietary game assets, copyrighted binaries, NDA SDK components, firmware, cryptographic keys, or DRM/protection bypasses.

**English** | [简体中文](README.md)

![Architecture](https://img.shields.io/badge/architecture-50%25%20Porting%20%C3%97%2050%25%20Optimization-brightgreen)
![Manuals](https://img.shields.io/badge/manuals-SKILL.md%20%2B%2025%20Volumes-blue)
![Platform](https://img.shields.io/badge/target-Nintendo%20Switch%20(Tegra%20X1)-red)
![Compatibility](https://img.shields.io/badge/agents-Antigravity%20%7C%20npx%20skills%20%7C%20Claude%20Code%20%7C%20Cursor%20%7C%20Codex-purple)
![License](https://img.shields.io/badge/license-MIT-blue)

---

## Why This Skill Exists

Most AI coding assistants apply generic desktop x86/PC assumptions when asked to port or optimize a Nintendo Switch title — recommending multi-threaded job graphs that starve Horizon OS's **3 usable application cores**, leaving `invariant` or dead `discard` branches that destroy **GM20B Maxwell `FFMA` fusion and hardware `Early-Z`**, reading **Write-Combined (`CpuUncached`) memory** at `<50 MB/s`, or forgetting `control.nacp[0x3035] = 0` and crashing real retail consoles with `am 2128-0007 (0xE80)`.

Synthesized from **8+ real production-scale Nintendo Switch ports, static recompilations, binary rehosts, and clean-room native engines** (`~670 KB` / `6,300+` lines of battle-tested blueprints, verbatim C++17/NEON/GLSL templates, hex offsets, disassembly proofs, and **75+ disproven "pseudo-optimizations"**), this Skill turns your AI coding agent into a **veteran Switch systems & graphics performance engineer**.

> **Language Note for AI Agents**: All technical identifiers, register names, SVC numbers, compiler flags, C++17/ARM64 NEON/GLSL snippets, and CLI scripts are preserved verbatim in English; explanatory prose is written in high-density Chinese so modern multilingual LLMs consume ~40% fewer context tokens per manual while answering fluently in **English, Chinese, Japanese, or any language you prompt in**.

---

## Dual-Core `50 : 50` Equal-Weight Architecture

This Skill is engineered around **two co-equal first-class pillars** (`11` dedicated volumes each + `3` shared bridge volumes):

| Dimension | Pillar I: End-to-End Switch Game Porting (`50%` · 11 Volumes) | Pillar II: Tegra X1 30/40/60 FPS Optimization (`50%` · 11 Volumes) |
| --- | --- | --- |
| **When to Use** | Bringing a PC, Xbox 360, Android, Arcade Linux, or open-source C/C++ title to Switch hardware from scratch and packaging it cleanly | Pushing **any Switch game or engine** (`deko3d`, OpenGL/Mesa, Vulkan/NVK/DXVK, Unity, Unreal, Godot, SDL3, custom C++) from `12–28 FPS` to locked `30 / 40 / 60 FPS`, eliminating hitches, OOMs, and white-screen flashes |
| **Master Workflow** | `Phase P0 → Phase P6` 7-stage end-to-end porting & packaging pipeline | `Stage O0 → Stage O6` 7-stage performance optimization SOP + 10-step turnaround checklist |
| **Hard Guardrails** | **25 Real-Hardware Survival Redlines** (preventing `2128-0007` purple screens, `SessionCountMax=1` crashes, HOME blue-LED hangs, and broken CNMT digests) | **20 Performance Regression Redlines** + **75+ Disproven Anti-Patterns Ledger** (with exact measured frame-time deltas) |
| **Technical Depth** | 6 porting routes, 5 HOS virtual-memory alias strategies, NEON-safe exception trampolines, byte-exact Bionic/Linux/Win32↔Newlib ABIs, `libdeko3d 0.5.0` `--wrap` binary bug fixes, 12-generation atomic saves, cross-engine MOD pipelines, FAT32 Multi-NSP & **HOS 12.0+ native NCA LZ4 compression** | Tegra X1 Roofline & `21.3/25.6 GB/s` LPDDR4 bandwidth tax ledger, **Maxwell 32/64-GPR occupancy cliff math**, ARM64 NEON & 4-way `__crc32cd` kernels, 32 KiB L1D SoA & indirect sorting, **3-core lock-free Horizon Futex scheduling**, `uam/nv50_ir` acyclic `switch` flattening, **7 native-720p frame-graph bandwidth surgeries**, smart selective `TiledCache`, `Deko3dSlabPool`, pure-ROP Maxwell FSR 1.0 & **60-Item Final Audit Scorecard** |

---

## Real-World Measured Engineering Breakthroughs Inside

| Domain | Proven Technique Documented in This Skill | Measured Production Impact |
| --- | --- | --- |
| **Maxwell Hardware `Early-Z`** | Offline splitting `PS_EarlyZ` (`KILLS_PIXELS == 0`) & `PS_DepthAlpha` (stripping RGB outputs for SSA DCE on foliage shadows) | **Real Switch hardware `11.1–13.5 → 23.0–25.6 FPS` (~2× speedup from a single pass!)**; foliage shadow PS `73 → 8–28 GPR` |
| **Maxwell Compiler (`uam`/`nv50_ir`)** | `FlattenAcyclicSwitchStateMachine()` + stripping fragment `invariant` + 4-tap incremental RMS downsample + tiered built-in GS | **`>64 GPR` heavy shaders cut by `57%–94%`** (`car_paint` `73→56 GPR`, `HDR_4x4_RMS` `68→21 GPR` / **`-84%` SASS**, `post+ui` **`10.89 → 6.63 ms` [`-39.1%`]**) |
| **Native 720p Frame-Graph Surgery** | **Smart Selective `TiledCache`** (ON only for main 3D 720p + multi-draw UI; 0 flushes on shadows & 1-quad post), `RG11B10_Float` (2× ROP), 30 Hz auto-exposure & cockpit mirror, dead depth/velocity/bloom elision | Reverses global `TiledCache` `-2.0..3.5 ms` loss into net gain; **saves `85–110+ MB/frame` DRAM traffic**; locks **58.5–60.0 FPS @ pure native `1280×720`** |
| **CPU Static Recomp & L1 Cache** | Static-analysis **Smart-TSO** (`-95%` `dmb`) + **Pure SSA `XmmVal`** + out-of-line `RECOMP_MEM_COLD` + zero-TLS 3-tier dispatch + Top-95 Clang ThinLTO + non-MMIO `volatile` removal with loop compiler barriers | **`15.0 → 45.5 avg / 54.9 peak FPS`** (~3× speedup, register spills `52 → 0`); NRO code size **`85.26 → 78.98 MB` (`-6.28 MB`)** |
| **Write-Combined & Soft-Raster NEON** | 64-byte NEON Quiet-NaN sentinel diff upload (`shadow_write.h`, zero WC reads!) & dual-thread `vld1q_u8_x4` + dirty-column Block-Linear GOB packer | **`-92.2%` Write-Combined copy volume**; 2D `1280×720` software rasterizer locked at **60.00 FPS (`3.7–5.8 ms`)** |
| **333 Hz Physics & Zero-Hitch I/O** | 4 m sparse contact grid + flat `contact_view` + async NPC collision prefetch + `48 ms` physics yield + 256-slot async log ring + 45-tick coalesced async save + `ACRP` small-file archive | Collision query **`11.83×` faster**; chunk switch hitch **`102.55 → 1.51 ms` (`-98.5%`)**; log spike **`27.1 → 0.013 ms`**; save stall **`53.1 → 0.007 ms`** |
| **RAM Budgets & HOS 12.0+ NCA LZ4** | Thread-stack right-sizing, NACP `0x3035=0`, system shared CJK fonts, `32×32` tile PNG streaming, and **`hacBrewPackLZ` / `hbptool` Level-9 NCA LZ4 + 64 KiB cross-file block deduplication** | **`-430 MiB` thread-stack RAM reclaimed**; map decode peak **`1.11 MiB`**; full 30-track/190-car package compressed **`37.75 GiB → 9.32 GiB` (`75.3%` saved, 0 VFS changes, 0 FPS loss!)** |

---

## Quick Installation

### Option 1: One-Command Install via `skills` CLI (Recommended)
```bash
npx skills add ArakiW/switch-game-porting-skill
```

### Option 2: Install in Google Antigravity
- **Global (active across all workspaces)**: Copy `skills/switch-game-porting` to `~/.gemini/config/skills/switch-game-porting`
- **Workspace-scoped (shared via Git)**: Copy `skills/switch-game-porting` to `<your-repo>/.agents/skills/switch-game-porting`

### Option 3: Install in Claude Code / Cursor / Codex
Copy `skills/switch-game-porting` into your agent's skills directory (e.g., `~/.claude/skills/switch-game-porting` or `.agents/skills/switch-game-porting`).

### Option 4: Standalone Human Reading (Single-File Edition)
Want to read or search the entire 26-chapter encyclopedia in one file with internal clickable anchors? Open:
- **[`docs/switch-game-porting-compendium.md`](./docs/switch-game-porting-compendium.md)** (`6,306` lines · `~654 KiB` · all 26 chapters unified)

---

## Complete 26-Document Reference Index

### Entry Point
- **[`skills/switch-game-porting/SKILL.md`](./skills/switch-game-porting/SKILL.md)** — Dual-Core Master Playbook: 6-route porting decision tree, `Phase P0→P6` Porting SOP, Tegra X1 Roofline diagnostic tree, `Stage O0→O6` 60 FPS Optimization SOP, **45 Hard Redlines (25 Porting + 20 Optimization)**, Top-20 Disproven Anti-Patterns, and Dual-Track Sign-off Checklists.

### Pillar I: Switch Game Porting, OS/ABI, Drivers, Packaging & MOD Ecosystem (11 Volumes)

| Volume | Scope & Key Engineering Contents |
| --- | --- |
| **[01 · Porting Routes & Architecture](./skills/switch-game-porting/references/01-porting-routes-and-architecture.md)** | Deep dive into all 6 porting routes (Clean-Room C++17, Open-Source Engine, Android ARM64 `.so` Rehost, Win32 x86 Static Recomp, Xbox 360 PPC Static Recomp, Arcade Linux i386 `Box64` DynaRec), 4 binary hook patterns, and early stop-loss signals. |
| **[02 · Toolchain, CMake & Linker Tricks](./skills/switch-game-porting/references/02-toolchain-cmake-linker-tricks.md)** | `devkitA64` GCC 16 / Clang 22 ThinLTO matrix, zero-Docker native Windows `SwitchWindows.cmake` template, `-fPIE` & `-Wl,-z,nopack-relative-relocs`, multi-module symbol localization, `objcopy` C11 symbol renaming, and `--wrap` recipes. |
| **[03 · Horizon OS Memory, Threads & ABI](./skills/switch-game-porting/references/03-horizon-os-memory-threads-abi.md)** | `AppletType` gate, `__nx_heap_size = 0`, strong `__appInit()` early loopback `KProcess` acquisition (fixing standalone NSP `SessionCountMax = 1` `0x00010801` crash!), 5 virtual-memory mapping modes (`SVC 0x73/74/75/77/78` & `CodeMemory`), NEON exception trampoline, `tpidr_el0` / i386 `%gs` TLS, byte-exact Bionic/Linux↔Newlib ABI tables, clean `appletUnlockExit`, and `OnSwitchAppletHook` APM clock restoration. |
| **[04 · Graphics Backends & Driver Bug Fixes](./skills/switch-game-porting/references/04-graphics-deko3d-opengl-vulkan-shaders.md)** | `nvMapCreate` `0x1759` alignment truth, assembly-verified `--wrap` fixes for `libdeko3d 0.5.0` bugs (missing SSBO `PipeNop`, broken `dstAlphaBlendFactor`, missing per-target separate alpha `0x780..0x7B8`), Mesa/EGL surfaceless & shared-context fixes, DXVK+NVK disk-cache disablement, and `uam` GLSL rules. |
| **[05 · Audio, Input, Storage, Atomic Saves & Fonts](./skills/switch-game-porting/references/05-audio-input-fs-network-saves-ui.md)** | `audout` 48 kHz PCM16 & NVDEC 3-error fallback to 4-thread NEON, GameCube analog triggers/gyro/shift barriers, 333 Hz fixed timestep, why SQLite fails on `sdmc:` (`EIO 1802`), 12-generation fault-injected atomic saves, `cpr`+`mbedTLS` TLS 1.2 + 3-DNS fallback, and `plGetSharedFontByType` CJK shared fonts (`-16..32 MB` RomFS). |
| **[06 · NRO/NSO/NSP, NPDM/NACP, FAT32 & NCA LZ4](./skills/switch-game-porting/references/06-packaging-nsp-nro-fat32-release.md)** | `switch-tools` `elf2nso` LZ4 segment readback, **verbatim 170-line production `npdm.json`**, `npdmtool` differential oracle, NACP `0x4000` byte map (`0x3035 = 0` video-capture purple-screen fix!), CNMT-digest-fixed `hacBrewPack`, 4 FAT32 `<3.85 GiB` strategies, and **HOS 12.0.0+ native NCA LZ4 compression + 16K/64K cross-file block deduplication (`hacBrewPackLZ` / `hbptool`)**. |
| **[07 · Crash Codes, Emulator Matrix & QA](./skills/switch-game-porting/references/07-debugging-crashes-emulators-qa.md)** | 20+ Horizon Result codes & ARM64 `ESR/FAR` lookup table, behavioral differences across Eden v0.2.1 / Citron / Ryujinx Vulkan / real Switch hardware, 80-bar binary frame-number hardware capture verification, and 12 anti-false-green rules. |
| **[08 · Project Chronicles & Format Ledgers](./skills/switch-game-porting/references/08-project-chronicles-and-records.md)** | Cross-project milestones, 42 real hardware root-cause cases (`BOOT/PKG/DATA/GFX/PHY/PORT`), byte-level `LDT/TBL/SPF` container specs, and honest `NOT_RUN_ON_DEVICE` boundaries. |
| **[14 · Genre Blueprints, Decompilation & License Firewall](./skills/switch-game-porting/references/14-game-types-engines-decompile-and-github-reuse.md)** | 8 game/app genre porting blueprints, 8 source-platform × engine reverse-engineering & static-recompilation playbooks, vetted open-source GitHub building blocks, and the 5-rule GPL/clean-room license firewall. |
| **[15 · MOD Compatibility & Cross-Gen MOD Converters](./skills/switch-game-porting/references/15-mod-compatibility-and-pc-to-switch-conversion.md)** | 6 laws of Switch MOD safety, dual-track PC→Switch vehicle/track conversion & on-console `1 MiB`-stack atomic importer, cross-engine `.kn5 → .m3g/.dxt.dds.z` pipeline (fail-closed on protected envelopes), and the 9-stage AC1 → *Assetto Corsa EVO* `.kspkg` pipeline. |
| **[16 · Operational Workflows & Scripts Cookbook](./skills/switch-game-porting/references/16-operational-workflows-and-scripts-cookbook.md)** | End-to-end build, shader offline precompilation (`DKPK`, `embedded_shaders.h`, `D2SP`, deduplicated `.dksh` slot tables + 9 gates + poison negative control), and **verbatim MSVC `build_hbptool.bat` + Python `hbptool convert/keptcheck` & `hacBrewPackLZ --verify` scripts**. |

### Pillar II: Tegra X1 Microarchitecture & 30/40/60 FPS Performance Optimization (11 Volumes)

| Volume | Scope & Key Engineering Contents |
| --- | --- |
| **[20 · Tegra X1 Microarchitecture, Roofline & Frame Budgets](./skills/switch-game-porting/references/20-opt-tegra-x1-microarch-roofline-and-budgets.md)** | **Hardware Physics Foundation**: 3-core Cortex-A57 (`48K L1I / 32K L1D / 2M L2`), `21.3 / 25.6 GB/s` shared LPDDR4 bandwidth tax ledger (why Docked `768 MHz` has **0% more memory bandwidth** than Handheld 1600!), GM20B GFLOPS/GTexel/GPixel tables across all official APM clocks, **exact Maxwell 32/64-GPR occupancy cliff table**, 30/40/60 FPS per-stage ms & MB/frame budgets, and 5-minute Roofline diagnostic formulas. |
| **[09 · CPU, Static Recompilation, DynaRec & 333 Hz Physics](./skills/switch-game-porting/references/09-opt-cpu-recomp-jit-physics.md)** | 3-tier **Smart-TSO**, **Pure SSA `XmmVal`**, 3-tier zero-TLS indirect call dispatch, 34 native AArch64 hooks, Top-95 Clang ThinLTO, PowerPC ABI CR localization, **verbatim 15 Hz `audio_update` floor fix**, `Box64` `112 MiB arena[0]` + 2-slot IC + O(1) `dynmap` + `59.94 Hz` adaptive frameskip, and the 10-layer 333 Hz collision acceleration stack. |
| **[21 · ARM64 NEON Kernels, L1D Cache & 3-Core Lock-Free Scheduling](./skills/switch-game-porting/references/21-opt-arm64-neon-simd-cache-and-lockfree-scheduling.md)** | **5 Verbatim C++17 ARM64 NEON & Hardware `CRC32C` Kernels** (4-way `__crc32cd` ring fingerprint, prefetch-lookahead `DwordsEqualFast`, NEON FMA audio mixer, fused endian-swap + `0x00FFFFFF→0xFFFFFFFF` index normalizer, zero-stack NaN sanitizer), AoS→SoA & indirect index sorting (`-11.23%`), stripping non-MMIO `volatile` with loop compiler barriers (`-6.28 MB` NRO), and **Core 0/1/2 role pinning + Dekker-guarded lock-free Horizon Futex (`svcWaitForAddress`)**. |
| **[10 · GPU Command Recording, WC Sentinels & White-Flash Debugging](./skills/switch-game-porting/references/10-opt-gpu-maxwell-shaders-rendering.md)** | **`shadow_write.h` 64-byte NEON Quiet-NaN sentinel diff upload (`-92.2%` WC traffic)**, **`framebuffer_layout.cpp` `vld1q_u8_x4` + dirty-column Block-Linear 720p packer**, Zobrist state epoch memoization, and the **6-Step Real-Hardware White-Flash & GPU Hang Ultimate Troubleshooting Matrix**. |
| **[22 · Maxwell Shader Compiler (`uam`/`nv50_ir`) & 720p Frame-Graph Surgery](./skills/switch-game-porting/references/22-opt-maxwell-shader-compiler-and-framegraph-surgery.md)** | Cracking `nv50_ir`'s 5 register-bloat traps: **verbatim C++17 `FlattenAcyclicSwitchStateMachine` DAG flattener** (`>64 GPR` shaders cut by **57%–94%**!), fragment `invariant` stripping, 4-tap incremental downsample, `PS_EarlyZ` & `PS_DepthAlpha` generators, Python `.dksh` GPR cliff auditor, plus **7 Native-720p Frame-Graph Bandwidth Surgeries** (**Smart Selective `TiledCache`**, 30 Hz luminance pyramid & mirror, dead depth/velocity/bloom elision, `1024²` shadow atlas, guarded `DiscardColor`, `CpuUncached|GpuUncached` 4 KiB readback, and 1:1 `texelFetch` present). |
| **[11 · Scene Culling, Differentiated Secondary LOD & Quality Presets](./skills/switch-game-porting/references/11-opt-scene-lod-shadows-quality.md)** | Coordinated offscreen target downsizing, foliage shadow-cast removal (`-44%`), cubemap Face-0 sort reuse, **verbatim `fh1_switch_scene_cull.cpp` (`secondary_lod_scale` on passes 6/7/8/11 + zero-`sqrtf` solid-angle culling with 22 m near guard)**, 9 EGO XML VFS overrides, and 4-title preset matrices. |
| **[12 · 3.2 GiB RAM Governance, SD I/O Caching & Package Slimming](./skills/switch-game-porting/references/12-opt-memory-io-loading-slimming.md)** | Hard `≤ 3.10 GiB` RAM budget template (`≥96 MiB` guard), thread-stack slimming (`-430 MiB`), 3-tier `stat()` cache, 256-slot async logging (`27.1→0.013 ms`), 45-tick coalesced saves, `ACRP` small-file merging (`-74%`), first-visible-frame acceleration, `.rela.dyn` externalization, and NCA LZ4 slimming attribution. |
| **[23 · VRAM `Deko3dSlabPool`, Texture Compression & Zero-Hitch Streaming](./skills/switch-game-porting/references/23-opt-vram-slab-allocator-textures-and-streaming.md)** | **Verbatim 3-Pool Isolated `Deko3dSlabPool`** (never-wrap-mid-frame `UploadRing` + 4 MiB overflow chain, `0x400`-guarded `ShaderCodeHeap`, fence-deferred coalescing `ImageSlabPool`), **`BC1..BC7` & `ASTC 4×4..8×8` bandwidth matrix**, `DkTileSize_OneGob` padding fix, **verbatim zero-alloc `1024×2` 2-Way L1 Texture Cache + dirty-slot binder**, 3-guard `max_tex_size=512`, per-frame upload byte quotas, and Python uncompressed-RGBA8 bomb detector. |
| **[24 · Frame Pacing, Input Latency, Pure-ROP Maxwell FSR 1.0 & Live HUD](./skills/switch-game-porting/references/24-opt-frame-pacing-input-latency-upscaling-and-hud.md)** | Vblank step-quantization math, why `kFramesInFlight=2 + swapchain=4` beats triple-in-flight & frame interpolation, **verbatim microsecond `PresentationFramePacer` (`16.60 / 24.95 / 33.25 ms`)**, **complete GLSL 4.60 Maxwell ROP `fsr_easu_rop` + `fsr_rcas_rop` shaders** (with `[0, active_size-1]` `texelFetch` border clamping, flat-region early exit, `EASU_DIRECT`, and fused 256×1 Gamma LUT), 3D/2D resolution decoupling, and `L+R+Minus` 11-item zero-restart live tuning overlay. |
| **[13 · Profiling Toolchains, APM Clocks & 75+ Disproven Anti-Patterns](./skills/switch-game-porting/references/13-opt-profiling-and-anti-patterns.md)** | 4-tier PC/stack profiler, `DkCounter_Timestamp` & Hitch Qualification Protocol, official `apmSetPerformanceConfiguration` (`0x92220007` `460.8 MHz` / `0x00020004` `768 MHz`), scientific `ABBA/BAAB` protocol, Top-15 counter-intuitive hardware truths, and the **75+ Disproven Optimization Encyclopedia**. |
| **[25 · Universal Engine Playbooks (Unity/UE/Godot/GL/VK/`deko3d`) & 60-Item Audit](./skills/switch-game-porting/references/25-opt-genre-playbooks-and-end-to-end-60fps-audit.md)** | Dedicated Switch checklists for **Native C++/`deko3d`/SDL3, OpenGL/Mesa, Vulkan/NVK/DXVK, and Unity IL2CPP / Unreal / Godot / Script VMs**, 5 game-genre roadmaps, **verbatim `StaggeredTickScheduler` (C++17) & `judge_abba_perf.py` statistical verdict script**, and the **Master 60-Item Switch Performance Engineering Audit Scorecard**. |

### Shared Dual-Core Bridge (3 Volumes)

| Volume | Scope & Key Engineering Contents |
| --- | --- |
| **[17 · Project Selection & 6-Bottleneck Prescription Playbook](./skills/switch-game-porting/references/17-decision-playbook-and-bottleneck-recommendations.md)** | 10 project archetypes → full-stack recommendations, targeted prescriptions for **CPU / GPU / EMC Memory Bandwidth / RAM Capacity / SD I/O / Real-Time Physics** bottlenecks, 4-way shader precompile & 5-way backend decision trees. |
| **[18 · 20 Line-Level Code Idioms (`❌ vs ✅`) & Subsystem Tutorials](./skills/switch-game-porting/references/18-code-idioms-and-implementation-tutorials.md)** | 20 copy-paste Switch C++/GLSL/CMake idioms, 6 step-by-step subsystem tutorials (multi-view `CodeAliasSlab`, zero-TLS 3-tier dispatcher, 20 Hz jittered deadlock-free PC sampler, Applet lifecycle, shared CJK fonts, HLS AES-128 + NVDEC fallback), and 5 Before→After optimization walkthroughs. |
| **[19 · Project Governance & Multi-Agent Engineering Constitution](./skills/switch-game-porting/references/19-project-governance-and-engineering-rules.md)** | 8 clean-room isolation rules, 5-state evidence tags (`CONFIRMED_SOURCE` / `CONFIRMED_TEST` / `NOT_RUN_ON_DEVICE`), 5-tier verification pyramid, canonical-tree freeze rule during gates, poison negative controls, own-PID-only emulator cleanup, and 8-field handoff template. |

---

## Example Prompts (Works in English or Chinese)

Once installed, your AI agent automatically activates `switch-game-porting` whenever your task touches Nintendo Switch development or optimization:

- *"My Unity / SDL3 / OpenGL Switch game is stuck at 22 FPS in handheld mode and dropping resolution from 720p to 540p barely helped. Walk me through diagnosing and fixing the bottleneck."*
- *"Audit our `deko3d` renderer against the 60-item Switch performance scorecard — specifically check our `DkMemBlock` allocation pattern, `TiledCache` usage, HDR RT formats, and UBO updates."*
- *"Port this C++17 / CMake / OpenGL PC engine to Nintendo Switch `libnx` with static plugin registration, 48 kHz `audout`, atomic multi-generation saves, and FAT32 `<3.8 GiB` Multi-NSP + HOS 12.0+ NCA LZ4 packaging."*
- *"Our Maxwell `.dksh` pixel shaders compile to 68–76 GPRs under `uam` and real Switch hardware shows intermittent white flashes on the right half of the screen. Apply the GPR cliff reduction and Pass 32 white-flash fixes."*

---

## License

Released under the [MIT License](./LICENSE) © 2026 ArakiW.
