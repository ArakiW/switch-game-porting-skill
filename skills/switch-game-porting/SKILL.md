---
name: switch-game-porting
description: >-
  Dual-core (50% Porting / 50% Performance Optimization) Nintendo Switch engineering encyclopedia
  synthesized from real production titles covering both end-to-end game porting (clean-room C++17
  rewrites, open-source engine ports, Android ARM64 .so rehosting, Windows x86 PE & Xbox 360 PPC
  static recompilation, Linux i386 Box64 ARM64 DynaRec, PC-to-Switch & cross-gen MOD pipelines,
  NRO/NSO/NSP/FAT32 Multi-NSP & HOS 12.0+ native NCA LZ4 packaging) AND hardcore Tegra X1 30/40/60 FPS
  game performance optimization for ANY Switch game or engine (deko3d, OpenGL/Mesa, Vulkan/NVK/DXVK,
  Unity/Unreal/Godot/SDL3/custom C++: Cortex-A57 L1I/L1D/L2 cache & SoA layout, ARM64 NEON/CRC32C
  SIMD kernels, Smart-TSO & Pure SSA, Horizon 3-core lock-free Futex scheduling, GM20B Maxwell
  25.6 GB/s EMC roofline & 32/64-GPR occupancy cliffs, uam/nv50_ir state-machine flattening &
  PS_EarlyZ/PS_DepthAlpha specialization, native 720p frame-graph bandwidth surgery, selective
  TiledCache, RG11B10_Float 2x ROP, 30Hz temporal sub-rate passes, Deko3dSlabPool VRAM suballocation,
  BCn/ASTC/OneGob streaming, Vblank frame pacing, zero-lag Maxwell ROP FSR 1.0, live tuning HUD,
  and 75+ disproven anti-patterns). Activate whenever porting OR optimizing any Nintendo Switch game.
---

# Nintendo Switch 游戏移植与 60 FPS 性能极致优化双核工程百科（移植 50% ✕ 优化 50% 等权总纲）

本 Skill 是从多个真实量产级 Nintendo Switch 项目中无损沉淀的**双核等权（`1:1`）长篇实战百科全书**。全书配套 **25 份深度专题手册**，由**两大权重完全相等的一级工程主干**并列驱动：
- **第一主干 · Switch 游戏移植与跨端生态工程（占 50%，对应 11 册移植专著）**：完整解决“如何从零把 PC / 主机 / Android / 街机 / 开源游戏搬上 Switch 实机稳定跑通”——覆盖六大移植路线选型、工具链与链接器陷阱、Horizon OS 虚拟内存别名与跨系统 ABI 垫片、`libdeko3d 0.5.0` / Mesa 驱动汇编级硬 Bug 绕过、12 代容灾存档、反编译与开源许可防火墙、跨端 MOD 转换管线，以及 FAT32 多包与 **HOS 12.0+ 原生 NCA LZ4 压缩回读**。
- **第二主干 · Switch 游戏性能极致优化工程（占 50%，对应 11 册优化专著，通用适配任何 Switch 游戏与引擎！）**：完整解决“如何把一台仅开放 **3 颗 1.02 GHz Cortex-A57（32 KiB L1D）+ 256 核 GM20B Maxwell + `21.3–25.6 GB/s` 共享 LPDDR4 总线 + `~3.2 GiB` 内存** 的 Switch 压榨到稳锁 30 / 40 / 60 FPS”——无论是自研 C++/`deko3d`、OpenGL/Mesa、Vulkan/NVK、Unity/Unreal/Godot 还是重编译项目，均提供从 **Tegra X1 Roofline 算术预算、ARM64 NEON/CRC32C 算子库、3 核无锁 Futex 调度、`uam/nv50_ir` 编译器状态机展平跨 32/64-GPR 断崖、原生 720p 七大帧图带宽手术、三池隔离 `Deko3dSlabPool` 与 ASTC/BCn 零卡顿流送，到 Vblank 帧节奏起搏器、低延迟 ROP FSR 1.0、机内零重启实时调优菜单与 60 项终极审计表** 的全套硬核武器。
- **双核通用枢纽（共 3 册）**：10 类项目选型与 6 大硬件瓶颈对症处方、20 条行级代码范式（`❌ vs ✅`）与 6 大底层子系统手把手实现、以及多 Agent 协作与五级证据链工程总宪章。

---

## 目录与工程覆盖矩阵

### 快速导航
1. [一、六大 Switch 移植路线深度选型决策树（第一主干入口）](#一六大-switch-移植路线深度选型决策树)
2. [二、第一主干 SOP：端到端游戏移植标准作业流程（Phase P0 → Phase P6）](#二端到端移植标准作业流程phase-0--phase-6)
3. [三、第二主干总纲：Tegra X1 Roofline 瓶颈分诊决策树与六大优化支柱](#三second-pillar-switch-游戏性能优化总纲与瓶颈诊断决策树)
4. [四、第二主干 SOP：端到端 Switch 游戏 60 FPS 性能优化标准作业流程（Stage O0 → Stage O6）](#四第二主干-sop端到端-switch-游戏-60-fps-性能优化标准作业流程stage-o0--stage-o6)
5. [五、双核红线矩阵：25 条移植生存红线 + 20 条性能退化红线](#五双核红线矩阵25-条移植生存红线--20-条性能退化红线)
6. [六、Top-20 已证伪“伪优化”黑名单](#六top-20-已证伪伪优化黑名单)
7. [七、25 份专题参考手册对称索引（11 册移植 ✕ 11 册优化 ✕ 3 册通用枢纽）](#七25-份专题参考手册对称索引11-册移植--11-册优化--3-册通用枢纽)
8. [八、新项目移植与 60 FPS 优化双轨验收清单](#八新项目移植与-60-fps-优化双轨验收清单)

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

## 三、Second Pillar · Switch 游戏性能优化总纲与瓶颈诊断决策树

在 Tegra X1 上做性能优化（无论是刚移植完的项目，还是原生/Unity/Unreal/Godot/SDL3 游戏调优），**最忌讳“凭 PC 直觉乱改参数”**。例如 `DIRT2` 早期实机 11–13 FPS 时把分辨率从 544p 降到 360p 帧率纹丝不动，因为真瓶颈是 CPU 的 `worker264`（93.3%）而非 GPU（仅 30–40%）；而 `AC-SWITCH` 早期把主视口缩到 216p 却让两张 `2048²` 阴影和 `720p` MSAA 底层继续吃满 `25.6 GB/s` 带宽；甚至底座模式 GPU 虽升至 `768 MHz`，但 **LPDDR4 EMC 带宽仍与掌机高频档同为 `25.6 GB/s`**，无脑升 1080p 反而掉帧！

每次优化轮次必须先走完四步 Roofline 诊断决策树（完整硬件物理参数与算术公式见 [20-opt-tegra-x1-microarch-roofline-and-budgets.md](./references/20-opt-tegra-x1-microarch-roofline-and-budgets.md)）：

```text
第 1 步：核查真实硬件频率与暂停 vs 运动对照（同时记录 physics_ms / rec_cpu_ms / gpu_ms / MHz）
  ├─ 刚进场景或休眠返回后帧率腰斩？ → 优先查 FastLoad (76.8 MHz GPU!) 残留或漏重下发 APM 0x92220007
  ├─ 暂停（physics=0）依然 GPU >25–70 ms？ → 纯 GPU 渲染/离屏阴影反射/帧图带宽瓶颈 → 转 [10][22][24]
  └─ 暂停飞快但运动暴涨至 150–289 ms？ → CPU 物理追赶螺旋/碰撞切块/同步 SD I/O → 转 [09][21][23]

第 2 步：纯降 3D 分辨率弹性测试（1280×720 → 960×540，像素量 -43.75%，保持离屏与逻辑不变）
  ├─ Δ帧时间 < 3% 且 GPU 占用 <45%？ → 100% 严格 CPU 瓶颈（主逻辑、L1I/L1D 失配或 GPU 录制线程）→ 转 [09][21]
  ├─ Δ帧时间 5%–15%？ → 离屏阴影/反射未同步缩容，或顶点/命令提交混合瓶颈 → 转 [11][22]
  └─ Δ帧时间 ≥ 25%？ → 纯像素填充 / Maxwell GPR 低占用 / ROP 位宽瓶颈 → 转 [20][22][24]

第 3 步：掌机 EMC 内存频率敏感度测试（固定 460.8 MHz GPU，对比 1331 MHz vs 1600 MHz EMC [+20.2%]）
  └─ 帧率随 EMC 近 1:1 线性上涨？ → 严重 LPDDR4 带宽饥饿（>240 MB/帧）！
       → 立刻上 RG11B10_Float (2× ROP)、按通道智能 TiledCache、砍死深度/零速动模、64B NEON 脏段上传、BCn/ASTC [22][23]

第 4 步：拆解单笔 Draw 录制单价与长尾毛刺（切记：CPU 等 Fence 与 GPU 执行高度重叠，严禁直接相加！）
  ├─ rec_cpu_ms / draws > 3.0 µs？ → 状态切换重：上 Epoch 记忆表、2-way L1 纹理缓存、脏槽增量绑定 [10][23][25]
  ├─ .dksh 含 KILLS_PIXELS 或 >32/64 GPR？ → 展平无环 switch、剥 FS invariant、拆 PS_EarlyZ & PS_DepthAlpha [22]
  └─ 平均 55 FPS 但偶发 120–250 ms 顿挫？ → 清零主线程 I/O、Deko3dSlabPool 预池化、分帧上传配额、异步预取 [12][23]
```

### 六大优化支柱与全项目量化收益总表

| 优化支柱 | 经实证最有效的核心手段 | 代表项目量化收益 | 专题手册 |
| --- | --- | --- | --- |
| **1. Tegra X1 微架构 & Roofline 帧预算** | 3 核 A57 `48K L1I / 32K L1D / 2M L2` 边界、`21.3/25.6 GB/s` 共享 EMC 扣税账本、Maxwell `32/64-GPR` 占用率断崖表、30/40/60 FPS 逐阶段毫秒与 MB/帧红线 | 精准识别“底座升频不升带宽”“差 0.3 ms 跌落 Vblank 量化阶梯”“64-bit RT 腰斩 ROP”三大底层真相 | [20](./references/20-opt-tegra-x1-microarch-roofline-and-budgets.md) |
| **2. CPU / ARM64 NEON / L1 缓存 / 3 核无锁调度** | 4 路硬件 `__crc32cd` 指纹、NEON FMA 混音/无分支比对/索引翻转归一化、AoS→SoA、窄键间接排序、剥离非 MMIO `volatile`+循环空屏障、Smart-TSO+Pure SSA+Top-95 ThinLTO、Core 0/1/2 角色绑定 + Dekker 守卫 Horizon Futex + 10 层 333 Hz 碰撞加速 | `DIRT2` **15.0→45.5/54.9 FPS**（`dmb` -95%，溢出 52→0）；`FH1` 去 `volatile` NRO **`-6.28 MB`**、`REX_STACK` -17/18%；`AC-SWITCH` 碰撞 **11.83×**、NPC 预取 **`-98.5%`**、间接排序 **`-11.23%`** | [09](./references/09-opt-cpu-recomp-jit-physics.md), [21](./references/21-opt-arm64-neon-simd-cache-and-lockfree-scheduling.md) |
| **3. Maxwell 编译器减压 & 原生 720p 帧图手术** | `FlattenAcyclicSwitchStateMachine` 展平无环状态机、剥 FS `invariant`、4-tap 增量累加、`PS_EarlyZ`（清 `KILLS_PIXELS`）+ `PS_DepthAlpha` + `PS_*_Uns`、分级内置 GS、**按通道智能 `TiledCache`**、`RG11B10_Float`、30 Hz 曝光与后视镜、切死深度/死速度/16 阶死辉光、`0x8e4` 内联 UBO + 64B NEON WC 哨兵 | `FH1` `>64 GPR` 暴降 **57%–94%**（`HDR_RMS` `68→21 GPR` / `-84%` SASS，`car_paint` `73→56/28 GPR`）、实机 **11→25→48+ FPS** / 模拟器原生 720p **58.5–60 FPS**；`DIRT2` WC 拷贝 **`-92.2%`**；`WANGAN` `.dksh` 去重 **`-27.5% VRAM`** | [10](./references/10-opt-gpu-maxwell-shaders-rendering.md), [22](./references/22-opt-maxwell-shader-compiler-and-framegraph-surgery.md) |
| **4. 显存 `Deko3dSlabPool`、压缩纹理与零卡顿流送** | `UploadRing`（帧内禁回绕+4M 溢出链）+ `ShaderCodeHeap`（`0x400` 尾保护）+ `ImageSlabPool`（Fence 延迟释放+相邻合并）、`BC1..BC7`/`ASTC 4×4..8×8` + `OneGob`、2-way L1 纹理缓存、三重守卫 `max_tex_size=512`、`32×32` 瓦片流送与每帧上传配额 | `DIRT2` 缩栈省 **`-430 MiB`**；`WANGAN` 分池 `ENOMEM` **`19→0`**；`LaTale` 大图峰值仅 **`1.11 MiB`**；`AC-SWITCH` `ACRP` **`-74.04%`**、日志 **`27.1→0.013 ms`**、NCA LZ4 **`37.75→9.32 GiB`** | [12](./references/12-opt-memory-io-loading-slimming.md), [23](./references/23-opt-vram-slab-allocator-textures-and-streaming.md) |
| **5. 场景裁剪、Vblank 帧节奏、ROP FSR 1.0 & 实时调优 HUD** | 次级通道 `secondary_lod_scale`、零 `sqrtf` 立体角剔除（22m 保护）、草丛去投影（`-44%`）、`in_flight=2 + swapchain=4`、呈现前零延迟起搏器（`16.60/24.95/33.25 ms`）、纯 ROP 片元 `EASU+RCAS`/`EASU_DIRECT`（活跃边界 `texelFetch` 钳位）、`L+R+Minus` 11 项实时中文菜单 | `DIRT2` draws **`-44%`** / 粒子 VB **`-68%`**；`FH1` `540p/630p+FSR` 与 `原生720p` 零拉丝稳 **59–60 FPS**；彻底根治开场 120 FPS 跑飞与 30 FPS 档跳帧抖动 | [11](./references/11-opt-scene-lod-shadows-quality.md), [24](./references/24-opt-frame-pacing-input-latency-upscaling-and-hud.md) |
| **6. 剖析工具链、全引擎处方、75+ 黑名单 & 60 项终审** | 20 Hz 随机抖动无死锁 PC/栈采样器、`DkCounter_Timestamp`、官方 APM 焦点恢复重下发、`deko3d`/Mesa/Vulkan/Unity/Unreal/Godot 栈专项清单、ABBA/BAAB 负控规程、**60 项上线性能审计评分表** | 覆盖全部主流引擎与 5 大游戏品类；直接避开 **75+ 项** 已被真机实测证伪的死胡同与白闪陷阱 | [13](./references/13-opt-profiling-and-anti-patterns.md), [25](./references/25-opt-genre-playbooks-and-end-to-end-60fps-audit.md) |

---

## 四、第二主干 SOP：端到端 Switch 游戏 60 FPS 性能优化标准作业流程（Stage O0 → Stage O6）

本流程与第一主干（`Phase P0 → P6` 移植流程）具备**完全对等的工程权重**。任何已能在 Switch 启动运行但帧率、内存、发热、加载或流畅度未达标的项目，均可直接从 `Stage O0` 独立切入：

### Stage O0：Roofline 帧预算立项、官方 APM 锁频与 A/A 负控基线
1. **建立确定性复现基准与 A/A 噪声带**：严禁用玩家随机可写存档测性能！锁定固定回放/固定测试路线与只读存档，先连跑两遍相同构建测出 A/A 自然波动底线（通常 `±1.5%–3%`）；任何收益低于 2 倍噪声底线的微改动一律不合入。
2. **锁定并读回真实硬件时钟**：掌机级联申请官方最高 GPU/EMC 档 **`0x92220007`（`1020 CPU / 460.8 GPU / 1600 EMC`）**，底座申请 **`0x00020004`（`1020 / 768 / 1600`）**；在 `OnSwitchAppletHook` 监听 `OnResume` / `OnFocusState == InFocus` 自动重下发，并硬断言渲染期 **`ApmCpuBoostMode_FastLoad` 已彻底关闭**（防 GPU 锁死 `76.8 MHz`！）。
3. **嵌入微型遥测条并写死单帧预算**：左上角单笔 Draw 实时显示 `[分辨率模式 | FPS (ms) | CPU录制 ms | Draws | GPU/EMC MHz]`；按第 20 章预算表写死目标（60 FPS：每级流水 `≤ 15.2 ms`、DRAM 总流量 `≤ 240–280 MB/帧`、总 RAM `≤ 3.10 GiB`）。

### Stage O1：三板斧真瓶颈分诊与热路径“零同步 I/O”大清扫
1. **一分钟定性瓶颈归属**：依次执行“暂停 vs 运动”“`720p` vs `540p` 纯降分”“`1331` vs `1600` EMC”三组对照，精确判定当前卡在 **CPU 逻辑/物理**、**CPU 渲染录制**、**GPU 着色器 GPR/ALU** 还是 **LPDDR4 内存带宽**。
2. **无条件清零游玩期主线程同步 I/O（白捡 5–40 ms）**：关闭生产环境高频字符串格式化日志；将运行日志切入 256 槽无阻塞环形泵或前 128 条限流 `BootLogSink`（禁 `fflush(NULL)`）；为高频 `stat()`/`exists()` 建立多级内存索引；将 `>3,000` 个散碎小文件归并为定长索引包（`ACRP`）；将存档刷盘改为 45-tick 合并节流 + 后台线程原子双 `rename`。

### Stage O2：Cortex-A57 指令/数据缓存、ARM64 NEON 算子与 3 核无锁调度攻坚
1. **保卫 48 KiB L1I 与 32 KiB L1D**：将未对齐访存、异常与罕见慢路径剥离为 `[[gnu::noinline, gnu::cold]]`；仅对 PC 采样（20 Hz 线性同余随机抖动采样器，防 60 Hz 锁相！）圈定的 Top-N 热点单元开启 Clang ThinLTO；将高频遍历的大对象冷热拆分为 `16 B` 紧凑 SoA 数组，宽绘制列表改用 `8 B` 窄键间接索引排序（`-11.23%`）。
2. **部署硬件加速算子与编译器屏障**：动态环指纹改用 4 路展开硬件 `__crc32cd`（`<=256 KiB` 100% 全扫 + `mutated` 永久黑名单）；微码/常量比对、混音与索引翻转改用带 `__builtin_prefetch` 的 ARM64 NEON 核；非 MMIO 访存去除多余 `volatile` 并在后向循环头补零指令 `asm volatile("" ::: "memory")`（实测缩减 NRO `-6.28 MB`）；静态重编译必开 **Smart-TSO + Pure SSA `XmmVal` + 零 TLS 三级分发**。
3. **重排 Horizon 3 核亲和性与无锁同步**：按 **`Core 1 主模拟 (0x26)` / `Core 2 GPU 提交 (0x24)` / `Core 0 音频 (0x28) + 渲染准备 (0x2A) + 后台流送 (0x32)`** 严格分工；消灭 `Sleep(0)` 空转自旋、RTTI `dynamic_cast` 与热路径 `std::vector` 分配，高频跨线程唤醒升级为带 **Dekker 等待者计数守卫的 `svcWaitForAddress / svcSignalToAddress` 无锁 Futex**；音频与远景 AI 降频至 `≥15–20 Hz + carried dt`；333 Hz 等高频物理配齐 4 m 稀疏网格、异步碰撞预取（`-98.5%`）与 `48 ms` 追赶让步上限。

### Stage O3：GPU 命令录制极速化与 Write-Combined 零读差异流
1. **压低单 Draw 录制单价至 `≤ 1.6–2.2 µs`**：对光栅/混合/深度管线与采样器实施 Zobrist/Epoch 哈希记忆化；部署 `1024×2` 2-Way 组相联 L1 纹理查找表与按脏槽位掩码（`dirty_mask`）增量绑定；OpenGL/Mesa 栈彻底拔除渲染循环内的 `glGetError`/`glFinish`/同步读回并按 `FBO → Shader → Texture → UBO` 排序合批。
2. **严守 WC 内存只写铁律与内联常量预热**：**绝对禁止读取 `CpuUncached` (Write-Combined) 映射内存**；大动态缓冲（`WRITE_DISCARD` / `NO_OVERWRITE`）在普通可缓存 RAM 维护 `shadow`，通过 **64 B NEON Quiet-NaN 哨兵扫描**仅顺序 `memcpy` 脏跨度到 WC（`-92.2%` 拷贝量！）；UBO 更新坚持 Maxwell `0x8e4` (`CB_DATA`) `16–64 B` 小切片内联推送（`direct_ubo=0` 预热 C$/L2），并在每次 `dkQueueSubmitCommands` 前执行 `dsb st`。

### Stage O4：Maxwell 着色器编译器（`uam`/`nv50_ir`）深度减压与跨 GPR 断崖
1. **批量审计 `.dksh` 的 `num_gprs` 与 `KILLS_PIXELS`**：揪出全帧像素面积最大、卡在 `33–40 GPR` 或 `>64 GPR` 以及误带 `discard` 的头号元凶。
2. **五大编译器友好重写**：① 全部片元着色器剥离输出 `invariant`（解锁 `FFMA`，省 `11%–14%` SASS）；② 线性展平无后向边的合成 `for(;;) switch` 状态机（`>64 GPR` 重着色器减少 **57%–94%**！）；③ 多抽头降采样改为 4-tap 分批增量累加（`68 → 21 GPR`，`-84%` SASS）；④ 无 Mip 的 3D LUT 统一改 `textureLod(..., 0.0)`，指数缩放改 `intBitsToFloat`；⑤ 离线静态生成 **`PS_EarlyZ`**（清零 `KILLS_PIXELS`，实机单刀翻倍帧率！）、**`PS_DepthAlpha`**（阴影镂空砍光 RGB 光照采样）与 **`PS_*_Uns`**（无符号纹理折叠），并将内置 GS 按插值数分级压至 `18–29 GPR`；最后对编译后 `.dksh` 执行字节级 SHA-256 去重（省 `25%+` 着色器 VRAM）。

### Stage O5：原生 720p 帧图带宽手术、分级场景裁剪与 `Deko3dSlabPool` 流送
1. **七刀切除无效帧图带宽**：① 无 Alpha 需求的 HDR 目标切为 **`RG11B10_Float` + `HwCompression`**（**2× ROP 填充率 + 省半带宽**），最终 LDR `RGB10A2` 保持非压缩防白屏；② 部署 **按通道智能选择性 `TiledCache (128×64)`**（仅主 3D 彩色+深度与多笔 UI 开启，阴影与单 Quad 后处理关闭保持 **0 无效 Flush**）；③ 开启 **30 Hz 隔帧复用自动曝光亮度金字塔与车内后视镜**；④ 切除无人消费的死 `1280×720` 深度解析（`-3.68 MB/帧`）、死速度缓冲与关闭态死辉光/FXAA 采样（省 `85–100+ MB/帧`）；⑤ 聚合 `1024×1024` 四象限阴影图集与单趟全屏 Untile 解析；⑥ 对已证实 100% 覆写的压缩 HDR 全屏 Pass 将 `ClearColor` 升级为 `DiscardColor`；⑦ `≤4 KiB` 亮度读回使用独立 `CpuUncached | GpuUncached` 块消除帧中 L2 冲刷。
2. **主画面零感知的分级场景减负**：保持主 720p 镜头 `<22 m` 近景几何与 **`8×/16×` 各向异性过滤**绝不妥协；仅对次级反射/后视镜/光照通道叠加 `secondary_lod_scale = 2.5–4.0`，恢复草丛/碎石“不投射阴影”标志（`-44%–49%`），并用零 `sqrtf` 平方立体角公式剔除 22 m 外微小物。
3. **显存池化与零毛刺流送**：部署三池物理隔离 **`Deko3dSlabPool`**（`UploadRing` 帧内禁回绕 + 4 MiB 溢出链；`ImageSlabPool` Fence 延迟回收 + 相邻空闲跨度合并）；所有大贴图转硬件 **`BC1..BC7` / `ASTC 4×4..8×8`**，3D 纹理与扁平图强设 `DkTileSize_OneGob`；后台流送压在 `Core 0 (0x32)` 分块解码并实施每帧上传字节配额制与硬上限即时 LRU 驱逐。

### Stage O6：Vblank 帧节奏锁定、低延迟 ROP FSR 1.0、实时调优菜单与 60 项终审
1. **锁死最低延迟与丝滑帧节奏**：固定 **`kFramesInFlight = 2` + `kNumSwapchainBuffers = 4`**（拒绝 3 帧在途粘滞与补帧假帧）；在 `dkQueuePresentImage` 前接入微秒级零延迟起搏器（60 档 `16.60 ms` / 40 档 `24.95 ms` / 30 档 `33.25 ms`）。
2. **按实测余量决断 `原生 720p` vs `540p/630p + Maxwell ROP FSR 1.0`**：若填充仍差临门一脚，启用纯 ROP 片元版 `EASU + RCAS`（或 `0%` 锐化单趟 `EASU_DIRECT`），务必对输入做 `[0, active_size-1]` `texelFetch` 活跃边界钳位并将 2D 视频/大地图/HUD 保持 100% 原生 `1280×720`；若 Stage O4–O5 已将原生 720p 压进 `16.5 ms`，则果断撤除 FSR 走 `1:1 texelFetch` 直出释放 `7.2 MiB` 显存！
3. **机内 `L+R+Minus` 实时调优与 ABBA 终极签收**：接入免重启实时中文调优菜单标定 3–4 档预设；关闭全部剖析器执行交错 `A→B→B→A` 20 分钟热稳态长测，对照 [25-opt-genre-playbooks-and-end-to-end-60fps-audit.md](./references/25-opt-genre-playbooks-and-end-to-end-60fps-audit.md) 完成 **60 项终极性能审计表** 签收。

---

## 五、双核红线矩阵：25 条移植生存红线 + 20 条性能退化红线

### 表 A：25 条移植与实机生存血泪红线（违反即紫屏 / 闪退 / 死锁 / 拒装）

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

### 表 B：20 条 Switch 性能退化与带宽/寄存器致命红线（违反即帧率腰斩 / 顿挫 / 实机白闪）

| # | 性能红线 | 违反后果与硬件根因 | 唯一正确工程规范 | 详解章节 |
| --- | --- | --- | --- | --- |
| P1 | **严禁读取 `CpuUncached`（Write-Combined）内存** | 单字未缓存总线读 `<50 MB/s`，一次 `memcmp` 拖慢数十毫秒 | 在 `CpuCached` RAM 维护 `shadow`，用 64B NEON 哨兵只写脏段并 `dsb st` | [10], [20], [21] |
| P2 | **严禁底座模式无脑把重带宽管线翻倍至原生 1080p** | 底座 GPU 虽升 `768 MHz`，但 **EMC 带宽仍锁死 `25.6 GB/s`**（像素却暴涨 2.25×！） | 优先保 60 FPS：用 `RG11B10_Float` + `HwCompression` 或 `720p/630p + FSR` | [20], [24] |
| P3 | **严禁不透明主材质残留未触发的 `discard` 分支** | `.dksh` 置位 `KILLS_PIXELS=1`，**硬件强制关闭整景 Early-Z 与 ZCULL** | 静态拆出零 `discard` 的 `PS_EarlyZ` 变体（实机单刀翻倍 `12→25 FPS`） | [10], [22] |
| P4 | **严禁片元着色器输出保留 `invariant` 或未展平伪状态机** | 禁掉 `nv50_ir` 的 `FFMA` 融合并锁死跨块寄存器，打落 `>64 GPR` 断崖 | 剥离 FS `invariant` + 线性展平无环 `for(;;) switch`（`>64 GPR` 减 57%–94%） | [20], [22] |
| P5 | **严禁单趟滤波同时挂起 16 次纹理采样或泛用 16-插值 GS** | 16 `vec4` 占满 `68+ GPR`，泛用 GS 占 `209 GPR`（仅 12.5% 占用率！） | 改为 4-tap 分批增量累加（`21 GPR`）+ 按插值数分级 5 档紧凑 GS（`18–29 GPR`） | [10], [22] |
| P6 | **严禁无 Alpha 需求 HDR 目标继续用 64-bit `RGBA16_Float`** | Tegra X1 ROP 填充率直接**腰斩（16 → 8 px/clk）**且带宽翻倍 | 切换为 32-bit `DkImageFormat_RG11B10_Float` + `HwCompression` | [20], [22] |
| P7 | **严禁在最终 LDR `RGB10A2` 开 `HwCompression` 或无守卫 `DiscardColor`** | 跨队列 ROP/CTag/TEX 失步，真机 100% 全屏纯白无 HUD 闪屏 | LDR 交换链关压缩；`DiscardColor` 仅用于已证实全屏覆写的压缩 HDR RT | [10], [22] |
| P8 | **严禁全局盲开 `TiledCache`，也勿因盲开变慢就彻底弃用** | 阴影与单 Quad 后处理每帧触发 22–26 次 Flush 倒贴 `+2.0–3.5 ms` | **按通道智能开启**：仅主 3D 彩色+深度与多笔 UI 开，阴影与单 Quad 关（0 Flush） | [22] |
| P9 | **严禁 `UploadRing` 在同一帧切片内回绕（Wrap-around）** | 静默覆写本帧前序尚未提交执行的 UBO/VB，重流送帧画面撕裂飞天 | 单帧固定切片绝不回绕；超额自动挂接按帧槽绑定的 `4 MiB` 溢出链，过 Fence 回收 | [23] |
| P10 | **严禁未压缩 `RGBA8` 3D 贴图裸奔，或 3D/扁平图漏设 `OneGob`** | 显存与带宽暴涨 `4×–8×`；默认 16-GOB 块高造成 `2×–8×` 填充浪费及 3D LUT 偏色 | 全面采用硬件 `BC1..BC7` / `ASTC 4×4..8×8`；`3D` 图与 `h_blk<=8` 强设 `OneGob` | [23] |
| P11 | **严禁无三重守卫盲剥 Mip-0（`max_tex_size=512`）** | 无 Mip 或共享基页的 UI/护栏贴图直接炸成 4 块彩虹雪花与斑马纹 | 必须同时验证：存在 Mip 链、独立 Mip 页偏移、且非 UI/HUD/字体/LUT | [11], [23] |
| P12 | **严禁热路径全内联慢速回退分支或滥用非 MMIO `volatile`** | 代码暴涨打穿 A57 `48 KiB` L1I；`volatile` 封死寄存器分配多出数 MB 机器码 | 慢路径挂 `noinline`；去非 MMIO `volatile` 并在后向循环补零指令空编译器屏障 | [09], [21] |
| P13 | **严禁照搬桌面 5–8 worker 线程图或放任 `Sleep(0)` 空转自旋** | 3 颗应用核上高优自旋线程 100% 饿死同核低优渲染/流送线程 | 严守 Core 0/1/2 三核角色绑定（`[0x20..0x32]`），空转改微秒休眠 + Dekker Futex | [09], [21] |
| P14 | **严禁游玩期主线程执行任何同步磁盘读写、日志刷盘或解压** | `fsp-srv` 单次 IPC 抖动即造成 `25–200 ms` 可感知硬顿挫 | 256 槽异步日志、3 级 `stat` 缓存、`ACRP` 归并、Core 0 `0x32` 后台分帧配额上传 | [12], [23], [25] |
| P15 | **严禁固定 50 ms 周期采样剖析或把 CPU 等 Fence 与 GPU 相加** | 与 60/30 FPS 锁相只采到同一函数；重叠时间相加得出荒谬假帧时 | 用 20 Hz 随机抖动采样器；严格分离 `CPU busy`、`CPU fence wait` 与 `GPU span` | [13], [18], [20] |
| P16 | **严禁 5 点稀疏抽样校验动态环形缓冲** | 漏检 48 KiB 小地图/UI 环中段写入，误晋升静态池导致画面冻结 16–32 帧 | `<=256 KiB` 用 4 路硬件 `__crc32cd` 100% 全量扫，一旦变动打 `mutated` 永久黑名单 | [10], [21] |
| P17 | **严禁掉帧时让音频降频器退回全速，或物理无上限死追步数** | `<57 FPS` 时音频 CPU 反翻 3 倍；偶发卡顿引发 `40→80→240 ms` 物理死亡螺旋 | 音频下限放宽至 `≥15 Hz + carried dt`；固定步物理设 `48 ms` 实时帧让步上限 | [09] |
| P18 | **严禁在 Tegra X1 用 Compute `UsageLoadStore` 跑 FSR 或漏钳活跃边界** | 禁用硬件快速压缩并增跨引擎屏障；宏块填充行（`544→540`）渗入底边拉出亮/黑线 | 用纯 ROP 片元版 `EASU+RCAS`/`EASU_DIRECT`，并用 `[0, active-1]` `texelFetch` 钳位 | [24] |
| P19 | **严禁把 2D 视频 / 法律声明 / HUD 与 3D 场景绑在一起降分辨率** | 文字糊化、开场动画 `0.75×` 视口裁剪及一次性静态分带矩形错位拉丝 | 开场与视频直通原生 `1280×720`，3D 独立缩放上采样后再叠原生 `1280×720` HUD | [11], [24] |
| P20 | **严禁用 `kFramesInFlight=3` 或插帧假帧换取账面帧率** | 额外吃 `+12~24 MiB`、诱发双前缓冲白闪并增加 `+16.7~33.3 ms` 粘滞输入延迟 | 锁死 `in_flight=2 + swapchain=4` + `dkQueuePresentImage` 前零延迟起搏器 | [24] |

---

## 六、Top-20 已证伪“伪优化”黑名单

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

## 七、25 份专题参考手册对称索引（11 册移植专著 ✕ 11 册优化专著 ✕ 3 册通用枢纽）

### 第一主干专著群：Switch 游戏移植、底层 ABI、图形驱动、封装与跨端 MOD 生态（共 11 册）
| 文档 | 核心内容与何时加载 |
| --- | --- |
| [01-porting-routes-and-architecture.md](./references/01-porting-routes-and-architecture.md) | 6 大移植路线详析、重托管 4 种 Hook 模式、Lifter/DynaRec/JVS、`ac-android`/跨掌机移植参考 |
| [02-toolchain-cmake-linker-tricks.md](./references/02-toolchain-cmake-linker-tricks.md) | devkitPro/GCC16/SDL3 矩阵、`SwitchWindows.cmake` 完整模板、CMake 4.x、ThinLTO、符号本地化/重命名、`--wrap` 清单、Windows `.cmd`/PS5.1 |
| [03-horizon-os-memory-threads-abi.md](./references/03-horizon-os-memory-threads-abi.md) | `AppletType`、`__nx_heap_size`、强符号 `__appInit()` 抢先回环自取 `KProcess`（破 `SessionCountMax=1`）、5 种访存映射、NEON 异常蹦床、TLS/Bionic/Linux ABI 全表、退出/休眠/APM |
| [04-graphics-deko3d-opengl-vulkan-shaders.md](./references/04-graphics-deko3d-opengl-vulkan-shaders.md) | M4-03 NVDRV 纠偏、`libdeko3d 0.5.0` `--wrap` 修复源码、Pass 32 白闪 4 根因、Mesa/DXVK/NVK/VDFB/Borealis、`uam` 避坑与色彩/摩尔纹 |
| [05-audio-input-fs-network-saves-ui.md](./references/05-audio-input-fs-network-saves-ui.md) | `audout`/FMOD/XMA/`libmpv`、手柄/扳机/触控/换挡屏障/333 Hz 时钟、SQLite 禁令/`ACRP`/分卷 RomFS、12 代存档故障注入、网络/TLS、系统共享字体 |
| [06-packaging-nsp-nro-fat32-release.md](./references/06-packaging-nsp-nro-fat32-release.md) | `switch-tools` `elf2nso` 段回读校验、**完整 `npdm.json` 模板**、NACP 全字节表、`hacBrewPack`/`64` CNMT fork、FAT32 四方案、**HOS 12.0+ 原生 NCA LZ4 压缩与块去重（`hacBrewPackLZ`/`hbptool`）** |
| [07-debugging-crashes-emulators-qa.md](./references/07-debugging-crashes-emulators-qa.md) | 20+ 错误码与 ESR 速查、Eden/Citron/Ryujinx/Mesa/实机矩阵、帧号条码/自动化 QA/Fuzz、12 条防假绿铁律 |
| [08-project-chronicles-and-records.md](./references/08-project-chronicles-and-records.md) | 全项目档案、42 条 `AC-SWITCH` 案例、78 探针、`LaTale` `LDT/TBL/SPF` 字节布局、Wave 1–5、`ISS-001..022` 与排障实录 |
| [14-game-types-engines-decompile-and-github-reuse.md](./references/14-game-types-engines-decompile-and-github-reuse.md) | **8 大游戏/软件类型移植蓝图**、**8 大源平台×引擎反编译/重编译/逆向实操表**、**已核实 GitHub 仓库直接落地解决方案清单**与**开源许可防火墙** |
| [15-mod-compatibility-and-pc-to-switch-conversion.md](./references/15-mod-compatibility-and-pc-to-switch-conversion.md) | **MOD 兼容 6 大铁律**、**PC AC→`AC-SWITCH` 双轨转换与机内原子导入**、**PC AC（标准 `.kn5`）→ *Real Racing 3* Switch 跨引擎转换器**、**AC1 → *Assetto Corsa EVO* 9 步流水线与 10 大实测陷阱** |
| [16-operational-workflows-and-scripts-cookbook.md](./references/16-operational-workflows-and-scripts-cookbook.md) | **全项目实操脚本手册**：5 项目着色器离线预编译/去重/预热完整脚本链（9 道闸门 + 阴性对照）、交叉构建/ThinLTO、**FAT32 Multi-NSP 与 `hbptool`/`hacBrewPackLZ` NCA LZ4 压缩回读脚本** |

### 第二主干专著群：Tegra X1 微架构与 Switch 游戏 30/40/60 FPS 性能极致优化全书（共 11 册）
| 文档 | 核心内容与何时加载 |
| --- | --- |
| [20-opt-tegra-x1-microarch-roofline-and-budgets.md](./references/20-opt-tegra-x1-microarch-roofline-and-budgets.md) | **硬件物理基石**：3 核 A57 缓存层级、`21.3/25.6 GB/s` 共享 LPDDR4 扣税账本（揭示底座升频不升带宽真相）、GM20B Maxwell 各 APM 档算力表、**32/64-GPR 占用率断崖数学表**、**30/40/60 FPS 逐阶段硬预算**与 5 分钟 Roofline 定性公式 |
| [09-opt-cpu-recomp-jit-physics.md](./references/09-opt-cpu-recomp-jit-physics.md) | **重编译/JIT/物理 CPU 攻坚**：`DIRT2` Smart-TSO/纯 SSA/3 级派发/34 Hook/Top-95 ThinLTO；`FH1` PPC 优化与 **15 Hz `audio_update` 源码**；`WANGAN` Box64 DynaRec/59.94 Hz 跳帧；`AC-SWITCH` **10 层 333 Hz 物理碰撞栈** |
| [21-opt-arm64-neon-simd-cache-and-lockfree-scheduling.md](./references/21-opt-arm64-neon-simd-cache-and-lockfree-scheduling.md) | **通用 C++/NEON 与 3 核无锁并发**：**5 大生产级 ARM64 NEON & 4 路 `__crc32cd` 算子源码**、32 KiB L1D 冷热 SoA 拆分与间接索引排序、去非 MMIO `volatile`+循环空屏障（`-6.28 MB` NRO）、**Core 0/1/2 角色拓扑与 Dekker 守卫 Horizon Futex** |
| [10-opt-gpu-maxwell-shaders-rendering.md](./references/10-opt-gpu-maxwell-shaders-rendering.md) | **GPU 录制、WC 哨兵与实机白闪排障**：Maxwell 6 路变体、**`DIRT2 shadow_write.h` 64B NEON 哨兵（`-92.2%` WC）与 `LaTale` `framebuffer_layout.cpp` Block-Linear NEON 完整源码**、**实机纯白闪屏六步终极排障表**与带宽收益账本 |
| [22-opt-maxwell-shader-compiler-and-framegraph-surgery.md](./references/22-opt-maxwell-shader-compiler-and-framegraph-surgery.md) | **Maxwell 编译器与原生 720p 帧图手术**：深入 `uam/nv50_ir` 破解五大 GPR 膨胀软肋（无环 `switch` 展平 `>64 GPR` **-57%..-94%**、剥 `invariant`、4-tap 增量累加、`PS_EarlyZ`/`PS_DepthAlpha` 源码）、**按通道智能 `TiledCache`、30 Hz 曝光/后视镜、切死深度等七大帧图手术** |
| [11-opt-scene-lod-shadows-quality.md](./references/11-opt-scene-lod-shadows-quality.md) | **场景裁剪、阴影反射与画质预设**：离屏目标协同缩容、草丛去阴影（`-44%`）、立方体 Face-0 排序复用、**`fh1_switch_scene_cull.cpp` 差异化次级 LOD 与零 `sqrtf` 立体角剔除完整源码**、9 项 EGO XML 覆盖与 4 大项目预设矩阵 |
| [12-opt-memory-io-loading-slimming.md](./references/12-opt-memory-io-loading-slimming.md) | **3.2 GiB 内存治理、SD I/O 与包体瘦身**：8 项目 Arena 全景表、异步日志（`27.1→0.013 ms`）、3 级 `stat` 缓存、45-tick 合并刷盘、`ACRP` 小文件归并、冷启可见首帧五段提速、`.rela.dyn` 外置与 **NCA LZ4 跨文件块去重瘦身** |
| [23-opt-vram-slab-allocator-textures-and-streaming.md](./references/23-opt-vram-slab-allocator-textures-and-streaming.md) | **显存池、压缩纹理与零卡顿流送**：**三池物理隔离 `Deko3dSlabPool` 生产源码**（帧内禁回绕+溢出链+Fence 延迟合并回收）、**`BC1..BC7` & `ASTC 4×4..8×8` 位宽选型表**、`DkTileSize_OneGob`、2-Way L1 纹理缓存、三重守卫 `max_tex_size` 与分帧配额流送 |
| [24-opt-frame-pacing-input-latency-upscaling-and-hud.md](./references/24-opt-frame-pacing-input-latency-upscaling-and-hud.md) | **帧节奏、最低延迟、ROP FSR 1.0 与实时调优 HUD**：Vblank 阶梯量化定律、`in_flight=2 + swapchain=4`、**呈现前微秒级零延迟起搏器源码**、**纯 ROP 片元版 FSR 1.0（活跃边界钳位 + `EASU_DIRECT` + 3D/2D 分流）**与机内 `L+R+Minus` 11 项实时中文调优菜单 |
| [13-opt-profiling-and-anti-patterns.md](./references/13-opt-profiling-and-anti-patterns.md) | **剖析工具、APM 钩子与 75+ 伪优化百科**：4 层 PC/栈剖析器、`DkCounter_Timestamp`、Hitch 认证协议、`OnSwitchAppletHook` 源码、**ABBA/BAAB 科学实验标准书**与 **75+ 项被实测证伪/回退的“伪优化”完整档案** |
| [25-opt-genre-playbooks-and-end-to-end-60fps-audit.md](./references/25-opt-genre-playbooks-and-end-to-end-60fps-audit.md) | **全引擎/全品类通用处方与 60 项终审表**：覆盖 **`deko3d`/SDL3、OpenGL/Mesa、Vulkan/NVK、Unity IL2CPP / Unreal / Godot / 脚本 VM** 四大技术栈与 5 大游戏品类定制路线图、从 15→60 FPS 十步总流程及 **《60 项终极性能工程审计评分表》** |

### 双核通用枢纽群：决策教程、行级代码范式与项目工程总宪章（共 3 册）
| 文档 | 核心内容与何时加载 |
| --- | --- |
| [17-decision-playbook-and-bottleneck-recommendations.md](./references/17-decision-playbook-and-bottleneck-recommendations.md) | **新项目选型与六大瓶颈对症决策教程**：10 类项目画像一站式全栈推荐表、**CPU / GPU / EMC 内存带宽 / RAM 容量 / SD IO / 固定物理六大瓶颈专项处方**、着色器 4 选 1 与后端 5 选 1 决策树 |
| [18-code-idioms-and-implementation-tutorials.md](./references/18-code-idioms-and-implementation-tutorials.md) | **代码行级范式与子系统手把手实现**：**20 条 Switch 行级代码范式（`❌ vs ✅`）**、**6 大底层子系统实现**（多视图 `CodeAliasSlab`、零 TLS 三级分发、20 Hz 抖动无死锁采样器、Applet 生命周期、共享字库与 HLS 硬解回退）与 **5 堂 Before→After 性能优化改造课** |
| [19-project-governance-and-engineering-rules.md](./references/19-project-governance-and-engineering-rules.md) | **Switch 项目工程总宪章**：资产与环境隔离 8 条底线、**事实五态标签与五级验收金字塔**（禁把未知写 `0`、诚实标 `NOT_RUN_ON_DEVICE`）、门禁冻结律 / 阴性对照 / 只杀自有 PID / 多 Agent 写隔离与 8 项必填交接报告 |

---

## 八、新项目移植与 60 FPS 优化双轨验收清单 & 最小踩坑案例 Schema

### 轨 A：移植与发包最小闭环验收清单
- [ ] **身份与隔离**：原版资产只读 SHA-256 锁定；程序嵌入 GNU Build ID、源码/渲染/物理指纹与活动数据路径。
- [ ] **构建与二进制**：compile+link 双端 `-fPIE`；`readelf -dW` 0 `DT_TEXTREL`、0 `DT_RELR`；`nm -u` UNDEF=0；强覆盖符号为 `T`；用 `switch-tools` `elf2nso` 并 LZ4 解压回读。
- [ ] **启动与权限**：拒绝 Library Applet 模式；`__nx_heap_size = 0`；独立 NSP 若需早期回环自取 `KProcess` 已在强符号 `__appInit()` 内抢先完成并归还会话（`SessionCountMax=1`）且 `main.npdm[0x14]=0x1000000`；NPDM Title ID 含 `0x8000`、`address_space_type: 3`、`permissions = 0x200000`、`npdmtool` 差分全过。
- [ ] **NACP、NCA LZ4 与打包**：成品读回 `0x3035 == 0`、`0x3034 == 0`、`0x3027 == 0`、`0x3070` 正确、图标 256×256 Baseline JPEG ≤100 KiB、CNMT 尾部 SHA-256 有效；>4 GiB 采用 Base + DLC 多 NSP 且均 `< 3.85 GiB`；启用 **HOS 12.0+ NCA LZ4 (`hbptool`/`hacBrewPackLZ` `--separatedlc --level 9`)** 后经 `keptcheck`/`--verify` 回读（不用 `hactool`！），标明 `HOS >= 12.0.0` 且知晓 Eden v0.2.1 不支持压缩层。
- [ ] **运行与恢复闭环**：可见首帧 → 菜单 → 最小核心场景 → 连续音频 → 手柄/GC 扳机/触控/断连重连 → 12 代原子存档 → HOME/Sleep/Dock 恢复 → 干净退出（`appletUnlockExit` 在 `main()` 返回前）→ 重进读档。

### 轨 B：30 / 40 / 60 FPS 性能优化终极签收清单（详表见第 25 章 60 项评分卡）
- [ ] **频率与测量基线**：官方 APM `0x92220007`（掌机 `460.8 MHz`）/ `0x00020004`（底座 `768 MHz`）实测读回生效且休眠/HOME 返回重下发；渲染期 `0` `FastLoad` 残留；已完成暂停/降分/EMC 三板斧定性与 A/A 负控测定。
- [ ] **CPU 与 3 核调度**：冷慢路径 `noinline` 保 48 KiB L1I，热数据 SoA 化与窄键间接排序，硬件 `__crc32cd`/NEON 算子就位；Core 0/1/2 角色绑定 `[0x20..0x32]`，无 `Sleep(0)` 空转，高频同步采用 Dekker 守卫 Horizon Futex，物理具 `48 ms` 追赶上限与后台碰撞预取。
- [ ] **GPU 着色器与录制**：剥离 FS `invariant`、展平无环 `switch`、拆出 `PS_EarlyZ`（`KILLS_PIXELS==0`）与 `PS_DepthAlpha`，核心材质进入 `≤32/64 GPR`；单 Draw CPU 录制 `≤ 2.5 µs`；坚持 `0x8e4` 内联 UBO（`direct_ubo=0`）与 64B NEON WC 哨兵 + `dsb st`（零 WC 读取）。
- [ ] **帧图带宽与显存流送**：HDR 用 `RG11B10_Float` + `HwCompression`（LDR `RGB10A2` 关压缩）；按通道智能开启 `TiledCache`（阴影与单 Quad 0 Flush）；切除死深度/死速度/死辉光并启用 30 Hz 曝光与后视镜；总 RAM 硬预算 `≤ 3.10 GiB`（留 `≥96 MiB`），三池 `Deko3dSlabPool` 帧内零回绕，贴图全 `BCn/ASTC` + `OneGob`，游玩期主线程 **0 同步磁盘 I/O**。
- [ ] **帧节奏与真机证据**：`in_flight=2 + swapchain=4` + 呈现前微秒级起搏器（`16.60/24.95/33.25 ms`）；3D 降分/FSR 1.0 与原生 720p 视频/HUD 解耦无拉丝；关闭剖析器通过 20 分钟热稳态交错 ABBA 跑分与同机位截图对比，未上真机项如实标 **`NOT_RUN_ON_DEVICE`**。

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
