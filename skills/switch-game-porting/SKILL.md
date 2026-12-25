---
name: switch-game-porting
description: >-
  Comprehensive Nintendo Switch game porting and performance optimization encyclopedia synthesized
  from real production projects covering clean-room native rewrites (AC-SWITCH, LaTale-Switch),
  open-source engine ports (dust2-switch/Xash3D, ani-switch/wiliwili), Android ARM64 .so binary
  rehosting (RealRacing3-switch), Windows x86 PE static recompilation (DIRT2/dirt2-switch),
  Xbox 360 PPC XEX static recompilation (FH1_SWITCH/pinyon-shift), and arcade Linux i386
  dynamic translation with Box64 ARM64 DynaRec (WANGAN_SWITCH_STARTER).
  Use this skill whenever the user plans, implements, compiles, links, debugs, profiles, optimizes
  (CPU, GPU, Maxwell/uam shaders, Smart-TSO, Pure SSA NEON, ThinLTO, Box64 DynaRec, FSR 1.0/DRS,
  LOD/culling/shadows/reflections, collision/physics/333Hz clock, memory arenas/stack/I/O/ACRP,
  NRO/RomFS slimming, HOS 12.0+ native NCA LZ4 compression via hacBrewPackLZ/hbptool, APM/clkrst clocks, 60 FPS tuning), designs game-type/engine decompilation
  or GitHub upstream reuse with license isolation, builds PC-to-Switch and cross-generation MOD conversion pipelines
  (including Assetto Corsa AC1-to-AC-SWITCH, AC1-to-AC-EVO .kspkg converter, and cross-engine KN5-to-RR3 overlay conversion), packages
  (NRO/NSO/NSP/FAT32 Multi-NSP DLC/NCA LZ4), or validates (Eden/Citron/Ryujinx/real Switch hardware)
  a Nintendo Switch game or native homebrew port.
---

# Nintendo Switch 游戏移植与性能优化完整工程百科

本 Skill 是从多个真实 Nintendo Switch 移植、重编译、重托管与原生应用工程中无损沉淀的**长篇实战百科全书**。它不仅回答“如何把游戏搬到 Switch 上跑起来”，更完整覆盖了“如何排查实机独占崩溃”“如何绕过 `libnx` / `libdeko3d 0.5.0` / `Switch Mesa` / `uam` / `hacBrewPack` 的底层缺陷”“如何突破 FAT32 4 GiB 限制并完成加密回读”，以及**“如何把一台 2017 年的 Tegra X1（4 核 Cortex-A57，仅 3 个应用核 + ~3.2 GiB 内存 + 384/460.8/768 MHz GPU）压榨到 60 FPS”**。

本文档及配套的 **19 份专题参考手册**保留了所有经过实测验证的技术方案、关键源码模板（Verbatim C++/CMake/JSON/GLSL/NEON）、20 条代码行级标准范式（`❌ vs ✅`）、6 大底层子系统手把手实现教导、5 堂性能优化实战课、十六进制偏移与错误码、汇编级驱动 Bug 证据、完整 Pass/Wave 性能演进数据、**75+ 项被否定/回退的“伪优化”黑名单**、不同游戏/软件类型蓝图、平台与引擎反编译指南、GitHub 上游直接复用全景、PC→Switch / AC1→AC EVO 跨代 MOD 转换工程、全部实操级构建/着色器预编译/打包/校验脚本手册、新项目选型与六大瓶颈对症决策教程，以及**整个 Switch 移植项目的工程总宪章与多 Agent 协作规矩**。

---

## 目录与工程覆盖矩阵

### 快速导航
1. [一、六大 Switch 移植路线深度选型决策树](#一六大-switch-移植路线深度选型决策树)
2. [二、端到端移植标准作业流程（Phase 0 → Phase 6）](#二端到端移植标准作业流程phase-0--phase-6)
3. [三、Switch 游戏性能优化总纲与瓶颈诊断决策树](#三switch-游戏性能优化总纲与瓶颈诊断决策树)
4. [四、25 条实机血泪红线（Non-Negotiable Redlines）](#四25-条实机血泪红线)
5. [五、Top-20 已证伪“伪优化”黑名单](#五top-20-已证伪伪优化黑名单)
6. [六、19 份专题参考手册索引](#六19-份专题参考手册索引)
7. [七、新项目全阶段验收清单与最小踩坑案例 Schema](#七新项目全阶段验收清单与最小踩坑案例-schema)

### 经验来源项目全景表
| 项目目录 | 目标游戏与原平台 | 核心技术路线 | 关键规模与最新实测里程碑 |
| --- | --- | --- | --- |
| `AC-SWITCH` (+ `ac-android` 跨端对照) | *Assetto Corsa* (Windows x86-64 PC) | 洁净室原生 C++17 引擎 + `deko3d` + 333 Hz 物理 + 离线烘焙/便携转换器 | 218 车目录（213 可选）/ 100 布局 / 10 模式；实机 15 车高频性能档 **28.32 FPS**；碰撞网格 **11.83×**、NPC 预取 **-98.5%**、ACRP **-74.04%**；**NCA LZ4 5×NSP `37.75 → 9.32 GiB`（`24.68%`）** |
| `LaTale-Switch` | *LaTale* S4 (Windows x86 D3D9 2D MMORPG) | 洁净室三层确定性核心（`lt_worldcore`/`lt_core`/`switch`）+ `block-linear-720p` 软光栅直出 | `Ver. 1.24.0` Waves 1–24；1,366 测试 / 61,748 断言 0 败；4.88 MB NSP + 7.04 GB SD；Eden 稳 **60.00 FPS**（`render 3.7–5.8 ms`） |
| `dust2-switch` | *CS 1.6 / Half-Life* (Xash3D-FWGS) | 开源引擎移植 + 静态 `dlopen` 注册表 + Mesa 桌面 GL 兼容模式 | `Makefile.switch`、`dll_switch.c`、`nwindowSetCrop` 零重建分辨率切换、`_verify_nsp.py` 等盘点工具 |
| `ani-switch` (+ `reference/wiliwili`) | *Animeko* / Bangumi 动画客户端 | 开源原生 UI/媒体栈（Borealis + `curl 8.4` + `mbedTLS 2.28` + `libmpv`/NVDEC） | v33（35.17 MB NRO）；根治实机退出蓝灯卡死、SQLite `EIO`、Eden `stdout` IPC 死锁；共享字库省 **16–32 MB RomFS** |
| `RealRacing3-switch` (Android ARM64 重托管实证) | *Real Racing 3* 14.0.1 (Android ARM64 APK) | Android ARM64 `.so` 同进程原生重托管 + Bionic↔Newlib 垫片 + Mesa GLES2 + 52 符号 FMOD | 基线 `v0.27.2` / 发布 **`v0.43.7`**；4 DSO / 158,445 重定位 / 1,082 shader 注入 / Pinned 槽 **120s→10 ms**；242 AC 车+305 赛道 **10×NSP NCA LZ4 `31.49 → 22.03 GiB`（车包 `-51.1%`）** |
| `DIRT2` (+ `dirt2-switch`) | *DiRT 2* (Windows x86-32 PE, D3D9/DX11) | Zydis 静态重编译（`--include-dead`）+ Clang 22 ThinLTO + Smart-TSO + DXVK/NVK & `deko3d` 双后端 | v1.5.0 Waves 1–5；160,330 函数 / 538 C 文件；Eden 8 车 **15.0→31.7→45.5/54.9 FPS**；draws **-44%**、VB 拷贝 **-92.2%**、3×NSP FAT32；Switch 2 次世代原生后端 |
| `FH1_SWITCH` (`pinyon-shift` v0.9.5) | *Forza Horizon 1* (Xbox 360 PPC 3×XEX) | ReXGlue/ShiftGlue PPC 静态重编译 + 4.5 GiB 5 视图内存 + 原生 `deko3d` Xenos + NEON 异常蹦床 | **Pass 37**（2026-12-24）；21,982 `.dksh` 0 败 + 状态机展平 `>64 GPR` **-57%..-94%** + 按通道 `TiledCache`；Ryujinx 720p **60 FPS** / 实机 **48–60 FPS**；**2×NSP NCA LZ4 `7.17 → 6.20 GiB`** |
| `WANGAN_SWITCH_STARTER` (+ `RR6` 备注) | *WMMT5DX+* (`WMN5r` 街机 Linux `EM_386` ELF32) | 自研 ELF32/i386/TLS/x87 + Box64 v0.4.4 ARM64 DynaRec + Cg→GLSL + 补丁 Mesa + owned VDFB | `v1.4.1`；24 模块 / 13.48 GiB；60,161 ELF32 + 600,500 JVS Fuzz；Shader 去重 **-27.5% VRAM**；**NCA LZ4 + `1.29 GB` 块去重将 5×NSP 坍缩至 3×NSP `9.67 GiB`** |
| `GT4` / 跨平台工具链与模拟器测试台 | 工具链、模拟器与跨平台参考 | devkitA64 GCC 16.1 + libnx 4.12 + deko3d 0.5 + SDL3 3.4.0 + Eden v0.2.1 / Ryujinx / Citron | 提供完整本地交叉编译包版本基线、外部 `args.txt` 参数传递与容器 manifest 校验范式 |

---

## 一、六大 Switch 移植路线深度选型决策树

在写下第一行代码前，务必先完成路线判定。把一款原本应该走静态重编译的游戏强行做洁净室重写，或者把没有可用 `x86` 动态翻译性能余量的 PC 3D 游戏丢进纯解释器，都会浪费数月工程投入。以下决策逻辑直接提炼自六类已落地工程：

1. **首先检查：是否拥有可合法构建的跨平台 C/C++ 开源引擎或应用？**
   - **是 → 路线 2（开源引擎/应用移植）**：如 `dust2-switch`（Xash3D）、`ani-switch`（wiliwili/Borealis）。核心工作集中在三处：把动态库（`.so`/`.dll`）改造成静态注册表（Horizon OS 自制软件无 POSIX `dlopen`）；替换平台窗口/音频/输入/网络/存储层；修复 `newlib` 与 `glibc` 的头文件差异（如 `basename`、`_GNU_SOURCE`、`__sysroot`）。通常 1–2 周内就能出首帧。
2. **若无源码，检查目标原程序的 CPU 架构与操作系统：**
   - **AArch64（如 Android `arm64-v8a` `.so`）且依赖 GLES/OpenSL/JNI → 路线 3（Android ARM64 `.so` 原生重托管）**：如 `RealRacing3-switch`。最大优势是**指令集同构**，零指令翻译损耗！核心难点全在 OS/ABI 边界：`tpidr_el0` 模拟、`SVC 0x77/73/74` 或 `SVC 0x4B/4C` 权限合并映射、Bionic↔Newlib 结构体逐字节对齐（`dirent`/`stat`/`__sF`/`errno`）、EGL/GLES `--wrap` 拦截与第三方闭源库（如 FMOD/ARCore/Cloudcell）重实现或离线桩化。
   - **x86-32 Windows PE（且使用 D3D9/DX11、Win32、COM、MSVC CRT） → 路线 4（Windows x86 PE 静态重编译）**：如 `DIRT2` / `dirt2-switch`。虽然工程前期需要搭建 Lifter（如 Zydis→C）、SEH `setjmp` 落点和 Win32/COM 垫片，但一旦结合 **Smart-TSO + 纯 SSA NEON 向量 + 三级零 TLS 间接派发 + Top-95 ThinLTO + 原生 CRT/引擎 Hook**，在 Cortex-A57 上可跑出解释器数倍到数十倍的性能。注意：必须按**精确的 EXE SHA-256** 独立 Lift，切勿混用 Steam 版与非 Steam 版地址表。
   - **Xbox 360 PowerPC 大端 XEX（多 XEX、Xenos、XMA） → 路线 5（Xbox 360 PPC XEX 静态重编译）**：如 `FH1_SWITCH`（`pinyon-shift`）。核心难点是大端到小端转换、4.5 GiB 多视图平坦虚拟地址（靠 `CodeAliasSlabPool` + 回环 IPC 自取 `KProcess` 句柄解决）、NEON 安全用户态异常蹦床、多个 XEX 模块静态链接时的全局符号冲突本地化（`objcopy --localize-symbols`），以及把 Xenos 微码离线 AOT 转译为带 6 路变体的 Maxwell `.dksh` 包。
   - **Linux `EM_386` 街机 ELF32（依赖 `ld-linux`/glibc/GLX/Cg/JVS/卡机） → 路线 6（动态翻译 / Box64 ARM64 DynaRec）**：如 `WANGAN_SWITCH_STARTER`。当程序依赖动态加载大量 `.so` 闭源依赖库（24 模块 closures）、`DT_RELR`、IFUNC、运行时 `%gs` Variant-2 TLS 和动态 Cg 着色器时，静态 Lift 成本极高；改用自定义 ELF32 加载器 + Linux 系统调用垫片 + **嵌入式 Box64 v0.4.4 ARM64 DynaRec**（通过 `jitCreate(JitType_CodeMemory)` 分离 RW/RX 竞技场），并辅以 JVS 虚拟串口、本地 Protobuf 刷卡 RPC 与 60 Hz 墙钟自适应跳帧。
   - **无源码但资产格式开放/可逆向、且原程序架构不友好（如重度依赖 x86-64/CSP 插件/反作弊驱动/老化单线程 D3D9） → 路线 1（洁净室原生引擎重写 + 离线资产烘焙）**：如 `AC-SWITCH`（原版 `acs.exe` 是 x86-64 + 重度 DX11/CSP/FMOD）和 `LaTale-Switch`（原版耦合商业反作弊模块与闭源音频中间件）。优点是内存/画质/物理/UI/MOD 生态完全自主可控，长期可达到最高能效比；缺点是核心玩法/物理/渲染一致性需要投入大量 PC 对标测试工作量。

> 选型与每一条路线的详细模块边界、生命周期、Hook 策略与跨平台参考（`ac-android` / `跨掌机派生资产参考`）见 [01-porting-routes-and-architecture.md](./references/01-porting-routes-and-architecture.md)。

---

## 二、端到端移植标准作业流程（Phase 0 → Phase 6）

### Phase 0：资产/二进制侦察、风险摸底与洁净边界
1. **锁定原版身份与只读边界**：对目标游戏主程序与全部核心数据包计算 SHA-256，建立只读目录并加入 `.gitignore`。严格区分"洁净源码仓"与"本地衍生数据流"，确保原盘资产、加密密钥（`<keyset-file>`）、固件和第三方授权 DLL（如 `fmod64.dll`、`xlive.dll`）绝不混入发布代码包。
2. **执行静态 ABI 与依赖体检**：
   - 使用 `dust2-switch/audit/_peinfo.py` / `wangan-switch-starter\tools\inspect_game.py` / `tools\guest-analysis\guestfde.py` 扫描节表、导入表、重定位类型（注意 `DT_RELR`、`R_386_COPY`、`SHN_UNDEF` 携带 PLT 非零 `st_value`）、`PT_TLS` / `PT_GNU_RELRO` / `PT_GNU_STACK`、内联 syscall、CPUID、x87 精度控制字（如 `WMN5r` 主动设 24-bit 单精度）、SSE/AVX 使用情况、反作弊或硬件加密狗调用（商业 DRM / 硬件加密狗 / 反作弊驱动）。
3. **预判三大决定性架构变量**：
   - **解码后真实内存预算**：绝不能用磁盘压缩包大小估算 Switch 内存！`ac-android` 实测 Abarth+Magione 磁盘 DDS 仅 53.9 MB，解压为 RGBA8 后暴涨至 174.3 MB，整场高达 **526.1 MB**；重复上传的皮肤甚至能白吃 144 MB。
   - **物理是否帧耦合**：在 PC 参考环境用不同渲染速度做同轴对照（参考 `WANGAN` 的 `softpipe 0.6 FPS` vs `llvmpipe 23.3 FPS` 协议）。若物理/计时随 FPS 线性变慢，项目立项时就必须把自适应跳帧或固定物理时钟（如 333 Hz）写进架构。
   - **鉴权与联网真相**：在动手模拟 TLS 证书或逆向加密前，先反汇编调用点确认真实校验逻辑——`WANGAN` 的 `E0554 Certificate error` 其实是 5 天时间戳差，`WMN5r` Linux 版里的校验入口甚至只是 7 字节恒零桩！

### Phase 1：最小工具链建立与最小启动闭环
1. **选择无摩擦的构建拓扑**：优先选用已在生产环境跑通的四种方案之一——① 原生 Windows CMake（`LaTale` 的 `SwitchWindows.cmake` 零 Docker，用 `CMAKE_CXX_LINKER_LAUNCHER` 向独立 Ninja 传递 `DEVKITPRO`）；② 原生 Windows MSYS2 + devkitPro（`ani-switch` 增量 7.6–20 s，必关 Unity Build）；③ 原生 Python 驱动 + `.gch` PCH + `@link_objs.rsp`（`FH1`）；④ Docker `devkitpro/devkita64:20260219`（显式覆盖 `DEVKITARM=/opt/devkitpro/devkitA64`）。
2. **第一批必加编译/链接铁律参数**：
   - 编译和链接**两端同时**加 `-march=armv8-a+crc+crypto -mtune=cortex-a57 -mtp=soft -fPIE`。
   - `-specs=$DEVKITPRO/libnx/switch.specs` **之后**紧跟 `-Wl,-z,nopack-relative-relocs`（兼容旧 `nx-hbloader`）。
   - 严格禁止 `-ffast-math`；改用 `-fno-math-errno -ffp-contract=off`。
   - 用 `--defsym=<sym>=ADDR(.note.gnu.build-id)` 把 GNU Build ID 编进镜像，让启动日志首行打印 Build ID、引擎版本、源码/着色器哈希、`appletGetAppletType()` 和 `hosversionGet()`。
3. **打通"可见首帧 → 安全退出"最小闭环**：先做最小烟测 NRO（`consoleInit` + 立刻 `consoleUpdate` 或早期 EGL 启动图），确认能看到文字/图片、日志已完整落盘、按退出键干净返回 hbmenu 无报错。牢记 `RR3` 0.18.3 教训：严禁在同一进程从 `consoleInit/Exit` 热切换到 Mesa EGL（实机 `0x2B59`）。

> 详尽环境矩阵、源码模板、CMake 4.x 陷阱、Clang ThinLTO、多模块符号本地化与 Windows `.cmd`/PS 5.1 编码踩坑见 [02-toolchain-cmake-linker-tricks.md](./references/02-toolchain-cmake-linker-tricks.md)。

### Phase 2：Horizon OS 内存、虚拟地址、线程、异常与 ABI 适配
1. **强制校验运行模式（Application Mode）**：在主窗口或大内存分配之前检测 `appletGetAppletType()`。若为 `AppletType_LibraryApplet`（值 `2`，仅 ~370 MiB 且常只有 2 个核可用），直接显示友好提示要求用户通过 Title Takeover（按住 R 启动任意游戏进 hbmenu）或安装 NSP 运行。
2. **正确声明堆政策与多模式虚拟内存映射**：
   - 通用大型游戏必须定义 8 字节数据对象 `extern "C" std::uint64_t __nx_heap_size = 0;`（而非误用 `--defsym`），交由 libnx 按真实可用进程内存动态申请。
   - 按启动形态分层选择访存策略：Title-Takeover NRO 用 `envGetOwnProcessHandle()` + `SVC 0x77/0x73/0x74`（配合 1–2 MiB 粗粒度 tile 与 `IsCleanHeapRange()` 污页过滤）；独立安装 NSP 要么走 `nx-hbloader` 同款回环 IPC 技巧（`SVC 0x40/0x43/0x21` 传递 `CUR_PROCESS_HANDLE`）自取真实 `KProcess` 句柄，要么走 `SVC 0x4B/0x4C` `CodeMemory`（严守系统全局 **10 个对象上限**）；无权限模拟器回退 `virtmemFindStack` + `SVC 0x04`（必用 **4 KiB 对齐**防 `dlmalloc` 翻倍堆耗！）。
   - 遵守十条内存死规矩：`armDCacheFlush(backing)` 必在 `SVC 0x77` **之前**；`SVC 0x74` 区域禁调 `SVC 0x73`（保护/卸载走 `SVC 0x75`）；映射完成前禁发布 `loadBias`；退出时先解全部 `0x74` 再解 `0x78`。
3. **安装 NEON 安全异常蹦床与 TLS 护盾**：
   - 若涉及静态重编译懒加载或 MMIO 陷阱，必装两阶段 `exception_entry_neon.s`（`udf #0x5245` 恢复全部 `q0–q31`/`fpcr`/`fpsr`，用 `-Wl,-u` 强制链接）。
   - Android ARM64 guest 必在所有 ctor/dtor/JNI/`pthread_create` 入口包 `GuestTlsScope` 设置 `tpidr_el0`（`+0x28` 金丝雀）；Linux i386 guest 必在 CPU 核心模拟 `%gs` Variant-2 TLS 和 `tcbhead_t`（尤其 `+0x10 sysinfo -> cd 80 c3`）。
   - 崩溃处理器严禁堆分配与 `snprintf`，只用 64 KiB 静态对齐栈和预开 `FsFile`。
4. **补全线程与 ABI 垫片**：
   - 将 guest 多核折叠到 Switch 3 个应用核（`0..2`），优先级钳制 `[0x1E..0x36]` 防 `0x3B` 饿死；`libnx 4.12` 缺 `__syscall_thread_detach` 必须自供强符号后台回收线程；工作线程栈至少 **256 KiB–2 MiB**。
   - 严格逐字节对照 `errno`、`stat`（128 B）、`dirent`（newlib `ino_t` 仅 2 B 错位 16 B！）、`__sF`（`0x98` B）、`rlimit`（8 B vs 16 B）、`clone`（`esi/edi` 顺序）、HOS 时钟 ID（`1/4` vs `0/1`）和 `mmap2 >= 0x80000000` 无符号判断。

> 完整 SVC 源码模板、异常蹦床、Bionic/Linux ABI 全表与退出/休眠/APM 流程见 [03-horizon-os-memory-threads-abi.md](./references/03-horizon-os-memory-threads-abi.md)。

### Phase 3：图形后端 Bring-Up、着色器管线与驱动缺陷绕过
1. **`deko3d 0.5.0` 必做防护**：先牢记 M4-03 教训（遇到 `svcBreak` 与 `NVDRV STUBBED` 日志时，**先查自己参数对齐而非怪模拟器**！）。必做 4 KiB 对齐 + `0x400` 代码尾保护、显式设 `pitchStride`、用共享 `DkMemBlock` arena 或 16 MiB Slab Pool、以 `--wrap` 修补 `BindStorageBuffers` 遗漏 `PipeNop (0x8000068B)` 与 `BindBlendStates` 错写 `dstAlphaBlendFactor (0x786)`、手动发射 `SET_BLEND_PER_TARGET_SEPARATE_ALPHA (0x80010780..0x800107B8)`、对非 3D `h_blk<=8` 及 3D LUT 强开 `DkTileSize_OneGob`、坚持 `direct_ubo=0` 内联 `0x8e4` + 拆开 `0x90110369` 屏障 + 提交前执行 `dsb st`。
2. **Mesa / EGL / GLES2 / DXVK / NVK 必做防护**：实机 NVN 禁 surfaceless `eglMakeCurrent`；必要时伪装 `GL_RENDERER`；修复 Switch Mesa `eglCreateContext` 共享上下文 `NULL` Bug；DXVK+NVK 必重命名 Mesa `libvulkan.a` 内 26 个 C11 碰撞符号，并在 Switch 1 上强制关闭磁盘 shader cache。
3. **着色器编译纪律**：`uam` 环境下 GLSL `main()` 禁提前 `return`（防生成 `PRET` 崩 Citron）；勿信 `uam 1.1.0` 的 `mediump`；把 `textureGrad(sampler3D)` 改成 `textureLod(sampler3D, coord, 0.0)`；`dFdx`/`dFdy` 提到 `discard`/分支前；每次构建记录 `.dksh` SHA-256（`uam` 偶现 1 字节非确定性）。

> 全部驱动汇编级 Bug 证明与 `--wrap` 修复源码见 [04-graphics-deko3d-opengl-vulkan-shaders.md](./references/04-graphics-deko3d-opengl-vulkan-shaders.md)。

### Phase 3.5：系统化游戏性能优化闭环（把能跑变成稳 30 / 稳 60！）
移植成功只是半程，真正的 Switch 工程壁垒在于压榨 Cortex-A57 与 GM20B Maxwell：
1. **先锁定真瓶颈**：做“暂停 vs 驾驶”“降分辨率 A/B”“GPU 时间戳 vs CPU 剖析”三板斧，严禁盲猜。
2. **按五层依次攻坚**：CPU/重编译/JIT/物理碰撞（[09](./references/09-opt-cpu-recomp-jit-physics.md)）→ GPU/Maxwell 着色器/动态 VB/命令录制（[10](./references/10-opt-gpu-maxwell-shaders-rendering.md)）→ 协同目标缩容/FSR/阴影/反射/LOD/VFS 预设（[11](./references/11-opt-scene-lod-shadows-quality.md)）→ 内存峰值/SD I/O 缓存/日志异步化/首帧延迟/NRO 与 RomFS 瘦身（[12](./references/12-opt-memory-io-loading-slimming.md)）→ 剖析验证、官方 APM 提频与规避 70+ 项伪优化黑名单（[13](./references/13-opt-profiling-and-anti-patterns.md)）。
3. **严守 ABBA/BAAB + 负控回归纪律**：先测 A/A 抖动带，用真实帧时间/像素差分/FP 异常标志检查验证每一项优化，宁可丢弃无统计显著性的“微优化”，绝不引入隐蔽回归。

### Phase 4：音频、输入、文件系统、多代存档与系统生命周期
1. **音频**：`audout` 锁死 `48000 Hz / 2 ch / Int16`，4 KiB 对齐缓冲 + `armDCacheFlush` + Sleep/HOME `Stop/Start` 恢复；HOS 3.0.0 禁调 `audoutFlushAudioOutBuffers (0x4b59)`。`libmpv` 监听连续 3 次 NVDEC 报错自动切 4 线程 NEON 软解。
2. **输入与固定时钟**：声明 `HidNpadStyleSet_NpadStandard | HidNpadStyleTag_NpadGc`；读触控前查 `hidGetSharedmemAddr() != nullptr` 且点击持续 ≥2 帧；断连即停、重连须显式 `acknowledge()`；赛车游戏做好双键换挡释放屏障、菜单回驾驶逐轴归零门禁、陀螺仪免随速衰减与固定物理步长（如 333 Hz `double + 1e-12` epsilon）；发包硬检 `autopilot=0`。
3. **存储、存档与可靠日志**：`sdmc:` 严禁 SQLite（`EIO=1802`），改单文件原子 JSON 或多代二进制（Switch 留 12 代，7 步提交 + 10 行故障注入矩阵 + 45-tick 合并刷盘）；规避抛异常 `std::filesystem` 与错误的 `realpath()`；目录读取用 `DIR*`；异步日志禁调 `fflush(NULL)`，崩溃日志逐行 `open+write+close`。
4. **安全退出与 APM**：**`appletUnlockExit()` 必须在 `main()` 返回之前调用**（否则实机 HOME 蓝灯永久卡死！）；仍有分离线程时禁调 `socketExit()`/`romfsExit()`；渲染期禁开 `ApmCpuBoostMode_FastLoad`；休眠/唤醒/HOME 返回/Dock 切换后必重下发 `apmSetPerformanceConfiguration`。

> 详尽实现规范与故障注入矩阵见 [05-audio-input-fs-network-saves-ui.md](./references/05-audio-input-fs-network-saves-ui.md)。

### Phase 5：NRO/NSO/NSP 双形态封装与 FAT32 发布工程
1. 锁定同一验证 ELF 导出 NRO 与 NSO；**唯一推荐 `switch-tools` 的 `elf2nso`**（严禁用 专有 非标闭源 NSO 工具转 GNU ELF！）。
2. NPDM 硬性契约：Title ID 低 16 位必含 **`0x8000`**、`address_space_type: 3`、`disable_device_address_space_merge: true`、`handle_table_size: 512..1023`、`filesystem_access.permissions: "0x200000"`（绝不借 SDK Debug FS）、精确 SVC 与服务表，用 `npdmtool` 差分预言机校验。
3. NACP 硬性契约（`0x4000` 字节）：**`0x3035 = 0`**（关自动录像，防实机 `am 2128-0007` 并省 96 MiB）、`0x3034 = 0`、`0x3070 = Base + 0x1000`（DLC 基 ID）、图标 256×256 Baseline 非渐进 RGB JPEG ≤100 KiB。
4. 打包器、FAT32 与 **HOS 12.0+ 原生 NCA LZ4 压缩层**：必须用修复了 **CNMT 尾部 32B SHA-256 摘要** 的 `hacBrewPack` fork（Linux GCC 15 用 `-O0 -g` 编译；`>4 GiB` 用 `hacbrewpack64`）；**首推标准 Base NSP + AddOnContent DLC 多 NSP 叠加 `hacBrewPackLZ v1.5.7` / `hbptool.exe`（`--separatedlc --level 9 --blocksize 65536/16384`，每包 `<3.8 GiB`，OS 内核实时透明解压 + 跨文件块级去重，体积省 `13.6%–75.3%`）**。调用前剥离 `HOME`/`USERPROFILE` 防密钥泄露。
5. 成品加密回读：未压缩包通过 `hactool` / `verify-nsp-romfs.py` / `_verify_nsp.py` 解密比对；**启用 NCA LZ4 后严禁用 `hactool`（不支持压缩层必误报损坏！），必须改用 `hbptool.exe keptcheck -k <keyset-file>` 或 `hacBrewPackLZ --verify`**，并注意实机要求 **`HOS >= 12.0.0`**、模拟器 **Ryujinx/Citron 原生支持而 Eden v0.2.1 不支持**。

> 完整 `npdm.json` 模板、NACP 字节表与多 NSP 挂载配方见 [06-packaging-nsp-nro-fat32-release.md](./references/06-packaging-nsp-nro-fat32-release.md)。

### Phase 6：五级证据链验证与实机验收
严禁将低等级证据表述为高等级结论：
- **L1 宿主单测 / 差分 / Fuzzing**：如 `LaTale` 1,366 例 / 61,748 断言、`DIRT2` Unicorn 1,346×256 + 16,384、`WANGAN` 600,500 JVS / 60,161 ELF32 Fuzz。
- **L2 目标交叉编译 & 二进制结构审计**：`nm -u` UNDEF=0、强符号为 `T`、0 `DT_TEXTREL`、0 `DT_RELR`、NRO 46 项断言、Build ID 匹配。
- **L3 成品容器加密回读**：3-NCA PFS0、IVFC L0–L5、NSO LZ4 解压比对 ELF、NACP `0x3035==0`。
- **L4 模拟器实跑**：**Eden/Citron** 跑 CPU/内核/GL，**Ryujinx Vulkan** 跑真 `deko3d` 像素回读与 3D 实景；观测强度严格遵循 **像素/截图级 > 日志级 > 无报错级**。
- **L5 Switch 实机验证**：冷启首帧、HOME/Sleep/Dock、手柄/触控/陀螺仪/震动、音频连续性、多代存档恢复、真实 FPS / 1% Low / GPU 分段与 240 FPS/HDMI 帧号条码核验。

> 全部崩溃错误码、模拟器差异矩阵、自动化 QA 与 12 条防假绿铁律见 [07-debugging-crashes-emulators-qa.md](./references/07-debugging-crashes-emulators-qa.md)。

---

## 三、Switch 游戏性能优化总纲与瓶颈诊断决策树

在 Tegra X1 上做优化，**最忌讳“凭直觉改参数”**。例如 `DIRT2` 早期实机 11–13 FPS 时把分辨率从 544p 降到 360p 帧率纹丝不动，因为真瓶颈是 CPU 的 `worker264`（93.3%）而非 GPU（仅 30–40%）；而 `AC-SWITCH` 早期把世界缩到 216p 却让两张 `2048²` 阴影和 `720p` MSAA 底层继续跑满带宽。每次优化轮次必须先走完三步诊断决策树：

```text
第 1 步：暂停 vs 驾驶对照（同时打印 physics_ms / render_ms / gpu_ms）
  ├─ 暂停（physics=0）依然 GPU 65–71 ms？ → GPU 渲染/带宽/离屏 Pass 瓶颈
  │    案例：AC-SWITCH 10-12 日志暂停仍 66.76/71.15 ms → 转向目标缩容/阴影/FSR/着色器
  └─ 暂停很快但驾驶暴涨至 150–289 ms？ → CPU 物理/碰撞/AI/流式/同步 I/O 瓶颈
       案例：AC-SWITCH 20A Frame 1531 = 240 ms 物理 + 48 ms 渲染 → 转向 4m 网格/48ms 让步/异步预取

第 2 步：纯降分辨率 A/B（例如 960×544 → 640×360，保持其他不变）
  ├─ FPS 几乎不变且 GPU 占用 <45%？ → 严格 CPU 瓶颈（guest 逻辑或 GPU 命令录制线程）
  │    案例：DIRT2 实机 11.6 FPS，worker264=93.3%，Present=0.057 ms → 转向 [09] 与 [10 §四]
  └─ FPS 明显上涨？ → 像素填充 / ROP / MSAA / 显存带宽瓶颈
       → 转向 [10 §一–三]（Early-Z/32-GPR/RG11B10/VB 哨兵 Diff）与 [11]（离屏缩容/LOD/草丛阴影）

第 3 步：拆解 CPU 阶段 vs GPU 时间戳（切记：CPU 等 fence 与 GPU 执行高度重叠，严禁直接相加！）
  ├─ CPU 命令录制慢 → 状态缓存、间接排序、Zobrist Memo、去冗余常量/原子递增、合并屏障
  ├─ GPU post+ui 占比过高（FH1 Pass 26 占 54%/10.89 ms） → 分级内置 GS、Gamma LUT 纹理化、跳过死 Bloom/FXAA
  ├─ GPU 3D world/shadow 过慢 → 去 KILLS_PIXELS 解锁 Early-Z/ZCULL、Unsigned PS 跨 32-GPR 悬崖、RG11B10、草丛不投影
  └─ 周期性长卡顿（100–250 ms Hitch） → SD I/O 64 MiB 块缓存、Pinned 索引、异步日志、45-tick 合并写盘、预取池
```

### 五大优化支柱与全项目量化收益总表

| 优化支柱 | 经实证最有效的核心手段 | 代表项目量化收益 | 专题手册 |
| --- | --- | --- | --- |
| **1. CPU / 重编译 / JIT / 物理** | Smart-TSO（区分自旋与遍历）+ 纯 SSA `XmmVal` + NEON SSE 内联 + 3 级零 TLS 派发 + Top-95 ThinLTO + 34 原生 Hook + 36,610 内联叶；PPC CR 本地化/固定 FP/3 核单线程/`audio_update` 15 Hz 地板；Box64 112 MiB `arena[0]`/2-slot IC/深度 3 预编/自适应跳帧；4 m 稀疏碰撞网 + 48 ms 物理让步 + NPC 异步预取 | `DIRT2` **15.0→45.5/54.9 FPS**（`dmb` -95%+，栈溢出 52→0）；`FH1` `REX_STACK` -17/18%、CR 本地化 -11/12%；`AC-SWITCH` 碰撞 **11.83×**、NPC 刷新 **-98.5%**、CRC32 **2.95×**；`RR3` 菜单 **24→60 FPS** | [09-opt-cpu-recomp-jit-physics.md](./references/09-opt-cpu-recomp-jit-physics.md) |
| **2. GPU / Maxwell 着色器 / 录制** | `PS_EarlyZ`（清 `KILLS_PIXELS`）+ `PS_DepthAlpha` + `PS_*_Uns` 跨 32-GPR 悬崖 + 剥 FS `invariant` + 3D `textureLod` + 分级 GS + `RG11B10_Float` + 拆 `cmdbuf`/`blit_cmdbuf` + NEON 64B VB 哨兵 Diff + `block-linear-720p` 双线程 NEON 打包 + `dksh` SHA-256 去重 | `FH1` 实机 **11→25→48 FPS**、`post+ui` **10.89→6.63 ms (-39.1%)**、SASS **17.4K→8.1K B**、`<=32 GPR` **+73%**；`DIRT2` WC 拷贝 **-92.2%**；`WANGAN` VRAM **-27.5%**；`LaTale` 稳 **60.00 FPS** | [10-opt-gpu-maxwell-shaders-rendering.md](./references/10-opt-gpu-maxwell-shaders-rendering.md) |
| **3. 场景 / LOD / 阴影 / FSR / 预设** | 离屏目标协同缩容 + `EASU_DIRECT` + 1× AA 跳 resolve + 远阴影/反射时间缓存 + `IdentityBoundsCache` + ACSI v3 草丛不投影 + `fh1_switch_scene_cull` 立体角剔除 + 9 项 EGO XML 覆盖 + `CAR_LOD_MAPPING` 反转纠偏 | `DIRT2` draws **-44%** / 常量 **-65%** / 粒子 VB **-68%**；`AC-SWITCH` 阴影准备 **-28.18%** / 草丛占近级联 **44.17%** / 离屏省 **66.75 MiB**；`FH1` 关日影保头灯省 **~10+10 ms** | [11-opt-scene-lod-shadows-quality.md](./references/11-opt-scene-lod-shadows-quality.md) |
| **4. 内存 / I/O / 启动 / 瘦身** | NACP `0x3035=0`、降宿主线程栈、32×32 无损瓦片流式 PNG、64 MB 图集上限、`ACRP` 小文件归并、64 MiB LRU 块缓存、Pinned 4.2 MB 槽、关热路径日志格式化、45-tick 刷盘、异步日志/stdout、24 MiB HLS、`PPCFuncMappings` 外置、共享 CJK 字体、SQLite→JSON | `DIRT2` 省 **~430 MiB** RAM；`AC-SWITCH` 文件数 **-74.04%**、日志尖峰 **27.1→0.013 ms**；`RR3` 索引 **120s→10 ms**、资产日志 **44,386→0**；`LaTale` 存档帧 **53.1→0.007 ms**；`FH1` 拟省 **14–16 MB NRO**；`ani-switch` 省 **16–32 MB RomFS + 819 KB NRO** | [12-opt-memory-io-loading-slimming.md](./references/12-opt-memory-io-loading-slimming.md) |
| **5. 剖析工具 / APM 提频 / 黑名单** | 4 层 PC/FP 采样器、`DkCounter_Timestamp` 5 段、4 桶 JNI、ABBA/BAAB 负控、官方 `apmSetPerformanceConfiguration`（`0x92220007` 460.8 MHz / `0x00020004` 768 MHz）及休眠/返回重下发 | `FH1` 实机 `gpu=460.8 MHz` 稳态生效；避开 **70+ 项**经实测证实无效、变慢或致闪的伪优化 | [13-opt-profiling-and-anti-patterns.md](./references/13-opt-profiling-and-anti-patterns.md) |

---

## 四、25 条实机血泪红线

| # | 红线 | 违反后果与根因 | 唯一正确做法 | 来源 |
| --- | --- | --- | --- | --- |
| 1 | Control NACP `0x3035` 必须为 `0` | SDK 易写 `2`（30s 自动录像），直接 NSO 未在 `__appInit` 前预留 96 MiB，实机点图标紫屏重启 `am 2128-0007 (0xE80)` | 从**成品**回读 `0x3035 == 0`（兼省 ~96 MiB RAM） | `AC-SWITCH`, `LaTale` |
| 2 | Title ID 必置位 `0x8000` 应用位 | `0x0001` 等形态被 `am` 误判为内核模块，启动即崩 `2128-0007` | 打包脚本硬断言 `(tid & 0x8000) != 0` | `RR3`, `DIRT2`, `LaTale` |
| 3 | 链接时必加 `-fPIE` | 完整 C++ 运行时产生 `DT_TEXTREL` 只读段重定位，黑屏瞬崩（最小程序测不出） | compile+link 双端 `-fPIE`，查 `readelf -dW` 0 `TEXTREL` | `AC-SWITCH` |
| 4 | `-specs=switch.specs` 后加 `-Wl,-z,nopack-relative-relocs` | binutils 2.45 生成 `DT_RELR`，旧 `nx-hbloader` 崩溃 | 显式关闭 packed relocs，且勿重复传 `-specs=` | `AC-SWITCH`, `FH1`, `LaTale` |
| 5 | 严禁用非标闭源 NSO 工具转 GNU ELF | 退出码为 `0` 但段内容/BSS 校验失效 | 统一用 `switch-tools` `elf2nso` 并 LZ4 解压回读 | `AC-SWITCH` PKG-02 |
| 6 | 禁用上游原版 `hacBrewPack`；**禁用 `hactool` 验 LZ4 包** | 原版 CNMT 尾部 32B 填零拒装；`hactool` 不认识 HOS 12.0+ NCA LZ4 必误报损坏（且 Eden v0.2.1 不支持 LZ4） | 用修复 `cnmt.c` 的 fork；LZ4 包必用 **`hbptool keptcheck` / `hacBrewPackLZ --verify`** 且实机 `HOS>=12.0.0` | `AC-SWITCH`, `WANGAN`, `FH1`, `RR3` |
| 7 | `appletUnlockExit()` 必须在 `main()` 返回前执行 | 写在 `userAppExit()` 会让 15s 超时强杀锁死进程，HOME 蓝灯永久卡死 | 移入 `main()` 返回前；有分离线程禁调 `socketExit`/`romfsExit` | `ani-switch` v28.1 |
| 8 | 渲染/解码期禁开 `ApmCpuBoostMode_FastLoad` | 官方行为将 GPU 压死在 **76.8 MHz / 最低频**，跳过主菜单易永久残留 | 仅加载期短开，退出/休眠/HOME 后立刻重设 APM GPU 档 | 全 4 项目 |
| 9 | 禁止 `consoleInit/Exit` 后同进程热切 EGL | 实机 libnx Result `0x2B59` `BadGfxDequeueBuffer` | 直接走纯 EGL/deko3d 启动图，或严格单向管理窗口 | `RR3`, `WANGAN` |
| 10 | 实机 NVN 禁止 surfaceless `eglMakeCurrent` | 模拟器能过，实机触发内核故障 | 无上下文时 `__wrap_glGetString` 直接返回固定字符串 | `RR3` 2026-11-02 |
| 11 | `armDCacheFlush(backing)` 必在 `SVC 0x77` **之前** | 映射后原 backing 脱离进程视图，事后 flush 必崩 `esr=0x92000147` | 先 flush 再 `svcMapProcessCodeMemory`；全段映射完才发布 `loadBias` | `RR3` 2026-11-03/10 |
| 12 | `SVC 0x74` 禁调 `SVC 0x73`；退出先解 `0x74` 再解 `0x78` | Mesosphere 返 `0xD401 InvalidMemoryState`（含返 hbmenu 崩） | 保护/卸载统一走 `SVC 0x75`，退出严格逆序 | `FH1` Pass 31, `RR3` |
| 13 | 重编译/懒加载必装 NEON 安全异常蹦床 | libnx 默认不恢复 `q0–q31`，静默损坏 VMX/FP 状态 | `exception_entry_neon.s` + `udf #0x5245` + `-Wl,-u` 锚点 | `FH1` |
| 14 | Android ARM64 guest 必装 `GuestTlsScope` (`tpidr_el0`) | Horizon 默认 `tpidr_el0==0`，读栈金丝雀崩 `FAR=0x28`, `ESR=0x92000006` | 所有 ctor/dtor/JNI/`pthread_create` 设 `+0x28` 随机金丝雀 | `RR3` 0.19.0 |
| 15 | `libnx 4.12` 必须自供强 `__syscall_thread_detach` | 弱 NULL 致 `std::thread::detach()` 抛 `ENOSYS=88` 直接 `terminate` | `svcWaitSynchronization` 后台回收线程或改用 `join` | `FH1`, `DIRT2` |
| 16 | `nvMapCreate` 参数必做 4 KiB 对齐 + `0x400` 尾保护 | 用户态拒 `0x1759`（极易误怪模拟器 `NVDRV STUBBED`！） | 对齐 `0x1000` 并显式设 `pitchStride` | `WANGAN` M4-03 |
| 17 | 不要一块网格/贴图建一个 `DkMemBlock` | 达 ~2,048 个句柄上限闪退，且每次 `nvMapCreate` 耗 ~1.9 ms | 共享 `ImmutableMeshArena` / 16 MiB Slab Pool + fence 延迟回收 | `AC-SWITCH`, `FH1` |
| 18 | 修复 `libdeko3d 0.5.0` 的实机硬 Bug | SSBO 丢描述符、Alpha 混合错位、2× 显存越界花屏、白闪 | `--wrap` 补 `PipeNop`/`dstAlpha`、`OneGob`、`direct_ubo=0` + 拆屏障 + `dsb st` | `FH1` Pass 32 |
| 19 | GLSL `main()` 禁提前 `return`；禁信 `uam` `mediump` | 生成 `PRET` 崩 Citron `0xC0000005`；`mediump` 与 FP32 同指令 | 改结构化 `if/else`；`textureGrad(3D)` 改 `textureLod(..., 0)` | `AC-SWITCH`, `FH1` |
| 20 | Switch 1 上关闭 DXVK/Mesa 磁盘 shader cache | 并发写 SD 卡卡死启动，强启损坏 LUT 致 `std::bad_alloc` | `DXVK_SHADER_CACHE_PATH=""` + 离线预热 + 解析越界保护 | `DIRT2` |
| 21 | `sdmc:` 严禁运行 SQLite | `open+mmap+fsync` 在 devoptab 稳定报 `EIO (1802)` / `CANTOPEN (28)` | 改单文件原子 JSON 或多代二进制容器 | `ani-switch` v0–v6 |
| 22 | 异步日志禁调 `fflush(NULL)`；崩溃日志逐行 `open+write+close` | 主线程撞后台 SD `FILE` 锁卡死；Eden `IFile::Flush` 丢末行 | 只刷 `stdout`/`stderr`；未完成 SD 写时调 `svcExitProcess()` | `AC-SWITCH`, `ani-switch`, `FH1` |
| 23 | 勿借 SDK Debug FS 权限位，也勿加通配符 `*` 服务 | 非 debug 路径交集清除 debug 位致实机无 SD 权限 | NPDM `permissions: "0x200000"` + 精确服务表 | `AC-SWITCH` PKG-03 |
| 24 | Switch 交叉编译慎用 `--sysroot` 与 CMake Unity Build | `--sysroot` 断 GCC C++ 头；MSYS2 Unity 写 `/e/...` 失败 | 只追加 `-I.../aarch64-none-elf/include`；`-DBRLS_UNITY_BUILD=OFF` | `ani-switch` |
| 25 | 永远把"无报错"当无效证据，必须有负控与像素/实机回读 | 把假绿、旧包、空画面当已修复 | 5 级证据链 + 3 级观测强度 + Build ID 对齐 | 全项目铁律 |

---

## 五、Top-20 已证伪“伪优化”黑名单

完整 **75+ 条**记录（含精确数值、源码证据与替代方案）见 [13-opt-profiling-and-anti-patterns.md](./references/13-opt-profiling-and-anti-patterns.md)：

| # | 伪优化方案 | 实测后果与被否决原因 | 项目 |
| --- | --- | --- | --- |
| 1 | 渲染/解码期开 `ApmCpuBoostMode_FastLoad` | **GPU 锁死 76.8 MHz / 最低频**，跳过主菜单易永久残留 | 全 4 项目 |
| 2 | `uam 1.1.0` 里开 FP16 / `mediump` | 3 种 FP16 扩展全被拒；`mediump` 生成**逐字节相同的 FP32 指令** | `AC-SWITCH` |
| 3 | `deko3d_direct_ubo=true`（直写 DRAM UBO） | 跳过 `0x8e4` 导致 C$/L2 未预热：**menu fence 7→25 ms + 实机右 2/3 白闪** | `FH1` Pass 19/31 |
| 4 | **全局无脑开** Maxwell 硬件 `TiledCache (128×64)` | 阴影与单 quad 后处理触发每帧 22–26 次 `Enable/Flush/Disable`，**净增 +2.0–3.5 ms GPU**（注：Pass 37 仅对主 3D 720p + 多 draw UI **按通道选择性开启**则转为正收益） | `FH1` Pass 28→29 / 37 |
| 5 | `kFramesInFlight=3`（与双 frontbuffer 失配） | 加剧 3D/Copy 白闪竞态并白吃 +12 MiB RAM；最优 `in_flight=2 + swapchain=4` | `FH1` Pass 26→30 |
| 6 | Switch 3 核开 `gpu_record_thread=1` / `d3d_slice=2` | 3 核线程弹跳与 `step_gate` 争用反慢，且缺 `SVC 0x73` page-watch | `FH1` Pass 31 |
| 7 | `DIRT2` 紧凑 5-worker 图 / 4-sim-worker 图 | 5-worker **加载永久死锁**；4-sim-worker 实测 **慢 28.5%** | `DIRT2` |
| 8 | 仅换 Clang 21 重编但保留严格 TSO 与 `union XMM` | **10.25 FPS 无提升**且文本膨胀 **+17.9%**（须搭 Smart-TSO + SSA + ThinLTO） | `DIRT2` |
| 9 | GCC 全内联访存（含 `memcpy+dmb` 慢路径） | 代码膨胀 +20.7% 压爆 A57 32 KiB L1I（必须冷路径外联 `noinline`） | `DIRT2` |
| 10 | 仅给 `X86* c` 加 `__restrict` 或独立 `DIRT2_COM_CACHE` | 静态指令 **0 变化**；COM 缓存虽 83.4% 命中但 **0 FPS 提升** | `DIRT2` |
| 11 | Switch 1 CPU 瓶颈下盲目把 544p 降到 360p / 216p | `DIRT2` GPU 仅 30–40% → **0 FPS 提升**；`AC-SWITCH` 不缩大离屏 pass 掩耳盗铃 | `DIRT2`, `AC-SWITCH` |
| 12 | `AABB` 支持顶点视锥测试 / `XZ` 提前重排 | 支持顶点法 **慢 36%** 且改 FP 标志；`XZ` 提前法触发异常坐标 FP 陷阱 | `AC-SWITCH` |
| 13 | 静态阴影每帧构建空间分组 / 删精确重复三角面 | 阴影分组近级联 P95 **变差**；Spa 精确重复三角仅 **8 / 2,155,639 (0.00037%)** | `AC-SWITCH` |
| 14 | `lambert_fsh` 法线透明测试 + 法线贴图双采样复用 | RenderDoc 实证双命中 **0 像素**，且 0 减少静态采样指令、反增分支 | `AC-SWITCH` |
| 15 | 宿主自建 `2048×1152` 离屏超采样 FBO | **帧率跌至 55%** 且被后续清屏擦空（改 guest `view=WxH` + `AA_LEVEL=4`） | `RR3` q76–q80 |
| 16 | 切画质档 `xtralto` 来开 AA | 触发 **42s+** 着色器重编并挂死（改单项 `AA_LEVEL=4`） | `RR3` q27 |
| 17 | `FR-3a` 查询遮挡剔除 / `FR-3b` 80×45 深度网格 | Early-Z 已剔掉隐藏 draw，查询耗 **+0.9–1.5 ms** 净零/负收益 | `FH1` upstream |
| 18 | Steam Deck / 类似驱动盲上 Bindless Textures | 虽减半 bind 耗时，但提交暴涨 **`3.2→5.6 ms`** | `FH1` upstream |
| 19 | `ani-switch` 3 线程并行 HLS + `cpr::ProgressCallback` | 默认小线程栈 + 回调引发 **100% `Unmapped Read8` 崩溃** | `ani-switch` v30 |
| 20 | 删掉无引用的 `pinyon_shift_register.o` (12.4 MB `.text`) 瘦身 NRO | ELF 虽小 9.1 MB，但 **`elf2nro` 早已 GC，NRO 省 0 B** | `FH1` nro-slimming |

---

## 六、19 份专题参考手册索引

### A. 移植架构、工具链、底层 ABI、图形驱动、系统子系统、打包与排障
| 文档 | 核心内容与何时加载 |
| --- | --- |
| [01-porting-routes-and-architecture.md](./references/01-porting-routes-and-architecture.md) | 6 大移植路线详析、重托管 4 种 Hook 模式、Lifter/DynaRec/JVS、`ac-android`/`跨掌机移植参考` 参考 |
| [02-toolchain-cmake-linker-tricks.md](./references/02-toolchain-cmake-linker-tricks.md) | devkitPro/GCC16/SDL3 矩阵、`SwitchWindows.cmake` 完整模板、CMake 4.x、ThinLTO、符号本地化/重命名、`--wrap` 清单、Windows `.cmd`/PS5.1 |
| [03-horizon-os-memory-threads-abi.md](./references/03-horizon-os-memory-threads-abi.md) | `AppletType`、`__nx_heap_size`、回环 IPC 自取 `KProcess` 源码、5 种访存映射、NEON 异常蹦床、TLS/Bionic/Linux ABI 全表、退出/休眠/APM |
| [04-graphics-deko3d-opengl-vulkan-shaders.md](./references/04-graphics-deko3d-opengl-vulkan-shaders.md) | M4-03 NVDRV 纠偏、`libdeko3d 0.5.0` `--wrap` 修复源码、Pass 32 白闪 4 根因、Mesa/DXVK/NVK/VDFB/Borealis、`uam` 避坑与色彩/摩尔纹 |
| [05-audio-input-fs-network-saves-ui.md](./references/05-audio-input-fs-network-saves-ui.md) | `audout`/FMOD/XMA/`libmpv`、手柄/扳机/触控/换挡屏障/333 Hz 时钟、SQLite 禁令/`ACRP`/分卷 RomFS、12 代存档故障注入、网络/TLS、字体 |
| [06-packaging-nsp-nro-fat32-release.md](./references/06-packaging-nsp-nro-fat32-release.md) | `switch-tools` `elf2nso` 段回读校验、**完整 `npdm.json` 模板**、NACP 全字节表、`hacBrewPack`/`64` CNMT fork、FAT32 四方案、**HOS 12.0+ 原生 NCA LZ4 压缩与块去重（`hacBrewPackLZ`/`hbptool`）**、加密回读 |
| [07-debugging-crashes-emulators-qa.md](./references/07-debugging-crashes-emulators-qa.md) | 20+ 错误码与 ESR 速查、Eden/Citron/Ryujinx/Mesa/实机矩阵、帧号条码/自动化 QA/Fuzz、12 条防假绿铁律 |
| [08-project-chronicles-and-records.md](./references/08-project-chronicles-and-records.md) | 全项目档案、42 条 `AC-SWITCH` 案例、78 探针、Pass 32、Wave 1–5、`ISS-001..022`、关键 ELF VA 与证据路径 |

### B. 游戏性能优化五大专题大全
| 文档 | 核心内容与何时加载 |
| --- | --- |
| [09-opt-cpu-recomp-jit-physics.md](./references/09-opt-cpu-recomp-jit-physics.md) | `DIRT2` Smart-TSO/纯 SSA NEON/3 级派发/34 Hook/Top-95 ThinLTO 全名单；`FH1` PPC 优化与 `audio_update` 源码；`WANGAN` Box64 DynaRec/跳帧；锁/COM/OpenAL；`AC-SWITCH` 10 层物理碰撞优化 |
| [10-opt-gpu-maxwell-shaders-rendering.md](./references/10-opt-gpu-maxwell-shaders-rendering.md) | **`FH1` Pass 1–32 完整演进全表**、Maxwell 着色器 6 路变体/分级 GS、`RR3`/`AC-SWITCH`/`WANGAN` 着色器、**`shadow_write.h` 与 `framebuffer_layout.cpp` 完整 NEON 源码**、命令录制与状态缓存大全 |
| [11-opt-scene-lod-shadows-quality.md](./references/11-opt-scene-lod-shadows-quality.md) | 协同目标缩容/FSR 1.0/`EASU_DIRECT`/DRS、阴影与反射减负、**`fh1_switch_scene_cull.cpp` 与 9 项 EGO XML 精确配置**、4 大项目完整画质—性能预设矩阵 |
| [12-opt-memory-io-loading-slimming.md](./references/12-opt-memory-io-loading-slimming.md) | 8 项目 RAM 治理总表、SD I/O 多级缓存与日志静默、45-tick 刷盘与异步存档、HLS 缓冲、首帧延迟、NRO/RomFS 包体瘦身与 **NCA LZ4 跨文件去重归因** |
| [13-opt-profiling-and-anti-patterns.md](./references/13-opt-profiling-and-anti-patterns.md) | 4 层 PC/FP 剖析器、`DkCounter_Timestamp`、JNI 4 桶、Hitch 评测协议、**`OnSwitchAppletHook` APM 源码**、**75+ 项已证伪“伪优化”完整黑名单** |

### C. 游戏类型/引擎反编译、GitHub 上游直接复用与 PC→Switch MOD 转换
| 文档 | 核心内容与何时加载 |
| --- | --- |
| [14-game-types-engines-decompile-and-github-reuse.md](./references/14-game-types-engines-decompile-and-github-reuse.md) | **8 大游戏/软件类型移植蓝图**、**8 大源平台×引擎反编译/重编译/逆向实操表**、**全部已核实 GitHub 仓库与直接落地解决方案清单**（`EapRules`、`nfsmw-nx`、`rexglue`、`box64`、`fivedxp`、`wiliwili`/`animeko`、`latale-tools` 等）、**开源许可防火墙与清洁室纪律** |
| [15-mod-compatibility-and-pc-to-switch-conversion.md](./references/15-mod-compatibility-and-pc-to-switch-conversion.md) | **MOD 兼容 6 大铁律**、**PC AC→`AC-SWITCH` 双轨转换与机内原子导入**、**PC AC（标准 `.kn5`）→ *Real Racing 3* Switch 跨引擎转换器 `v0.35.0`**、**AC1 → *Assetto Corsa EVO* 转换器（`ac2evo-converter` + `evo-converter/` 9 步流水线与 10 大实测大坑）**与通用转换器架构 |
| [16-operational-workflows-and-scripts-cookbook.md](./references/16-operational-workflows-and-scripts-cookbook.md) | **全项目实操脚本手册**：5 项目着色器预编译/去重/预热完整脚本链（`DKPK`/`PNYNSHPK`/`embedded_shaders.h`/`D2SP`/`wangan_shader_table.h` + 9 道闸门 + 阴性对照）、交叉构建/ThinLTO、**NSP/FAT32 Multi-NSP 与 `hbptool`/`hacBrewPackLZ` NCA LZ4 压缩回读脚本**、MOD 转换与自动化 QA 脚本速查 |
| [17-decision-playbook-and-bottleneck-recommendations.md](./references/17-decision-playbook-and-bottleneck-recommendations.md) | **新项目选型与瓶颈对症下药决策总手册（教程篇）**：10 类项目画像一站式全栈推荐表、**CPU / GPU / 内存带宽与频率 / RAM 容量 / SD IO / 固定物理六大瓶颈专项处方**、着色器 4 选 1 与后端 5 选 1 决策树、五阶段教程路线图与 6 问开工处方模板 |
| [18-code-idioms-and-implementation-tutorials.md](./references/18-code-idioms-and-implementation-tutorials.md) | **代码行级范式、子系统实现教导与优化实战课**：**20 条 Switch 行级范式（`❌ vs ✅`）**、**6 大底层子系统手把手实现**（多视图 `CodeAliasSlab`、零 TLS 三级分发、实机 PC/栈采样剖析器、Applet 生命周期与 `appletUnlockExit`、共享字库与裸写环形日志、HLS AES-128 与硬解回退）、**5 堂从 15→60 FPS 改造课** |
| [19-project-governance-and-engineering-rules.md](./references/19-project-governance-and-engineering-rules.md) | **Switch 移植项目工程总宪章（项目规矩）**：资产与环境隔离 8 条底线、**事实五态标签与五级验收金字塔**（禁把未知写 `0`、禁越级宣称实机通过）、**门禁运行期冻结律 / 禁 `/tmp` / 阴性对照 / 只杀自有 PID / 多 Agent 并行写隔离**、标准目录模板与 8 项必填交接报告 |

---

## 七、新项目全阶段验收清单 & 最小踩坑案例 Schema

### 新项目上机最小闭环清单
- [ ] **身份与隔离**：原版资产只读 SHA-256 锁定；程序嵌入 GNU Build ID、源码/渲染/物理指纹与活动数据路径。
- [ ] **构建与二进制**：compile+link 双端 `-fPIE`；`readelf -dW` 0 `DT_TEXTREL`、0 `DT_RELR`；`nm -u` UNDEF=0；强覆盖符号为 `T`；用 `elf2nso` 并 LZ4 解压回读。
- [ ] **启动与权限**：拒绝 Library Applet 模式；`__nx_heap_size = 0`；NPDM Title ID 含 `0x8000`、`address_space_type: 3`、`permissions = 0x200000`、精确 SVC 与服务列表；`npdmtool` 差分预言机全过。
- [ ] **NACP、NCA LZ4 与打包**：成品读回 `0x3035 == 0`、`0x3034 == 0`、`0x3027 == 0`、`0x3070` 正确、图标 256×256 Baseline JPEG ≤100 KiB、CNMT 尾部 SHA-256 有效；>4 GiB 采用 Base + DLC 多 NSP 且均 `< 3.85 GiB`；若启用 **HOS 12.0+ NCA LZ4 (`hbptool`/`hacBrewPackLZ` `--separatedlc --level 9`)**，已通过 `hbptool keptcheck` / `--verify` 回读（不用 `hactool`！）、注明 `HOS >= 12.0.0` 且知晓 Eden v0.2.1 不支持压缩层。
- [ ] **性能优化与频率**：已完成真瓶颈定位（暂停/驾驶、分辨率 A/B、GPU 时间戳）；官方 APM `0x92220007` / `0x00020004` 生效且休眠/返回重下发；无 `FastLoad` 残留；无同步日志/高频 SD 写尖峰；留存平均 FPS / 1% Low / P95 / GPU 分段日志。
- [ ] **运行与恢复闭环**：可见首帧 → 菜单 → 最小核心场景 → 连续音频 → 手柄/GC 扳机/触控/断连重连 → 原子多代存档 → HOME/Sleep/Dock 恢复 → 干净退出（`appletUnlockExit` 在 `main()` 返回前）→ 重进读档。
- [ ] **证据归档**：分别记录 L1/L2/L3/L4/L5 结果，保留失败试验日志与退出码，未测项如实标 `NOT_RUN_ON_DEVICE` / `UNKNOWN`。

### 最小案例数据库 Schema（沿用 `docs/porting-case-ledger.md`）
每条新踩坑案例建议至少保存下列字段，后续复测追加证据而不覆写旧结论：

| 字段 | 说明与示例 |
| --- | --- |
| `case_id` / `project` / `subsystem` | `BOOT-01` / `AC-SWITCH` / `startup` |
| `symptom` / `repro_steps` | 现象与稳定复现步骤：HOME 点安装版图标后紫屏重启 |
| `environment` | 实机型号、固件（如 23.0.1）、CFW、启动入口（HOME NSP vs hbmenu NRO）、频率档 |
| `build_identity` / `data_identity` | ELF/NRO/NSP SHA-256、Build ID、SD 基底及覆盖层版本 |
| `observed` / `candidate_cause` | 客观观测与当前确认到的根因层次：`am` `2128-0007 (0xE80)`；成品 NACP `0x3035=2` 未预留 96 MiB |
| `failed_attempts` | 已排除的弯路与结论：升级固件、排插件、误将 NRO 对照当成 NSP 对照 |
| `change` / `verification` | 单次改变的单一变量与真实回归验证：仅改 `0x3035: 2 -> 0`，保留同 NSO/NPDM/图标，实机确认进入游戏 |
| `evidence_level` / `open_questions` | 当前证据等级与未闭合问题：实机启动已确认；AM 内部具体失败调用仍未观测 |
| `sources` | 日志、截图、构建回执、对照报告与关联条目路径 |
