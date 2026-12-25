# Nintendo Switch 游戏移植与 60 FPS 性能极致优化双核工程百科（移植 50% ✕ 优化 50% 单文件完整合集）

> **说明**：本文件将 `skills/switch-game-porting/` 下的 `SKILL.md` 与全部 **25 份专题参考专著**（11 册移植专著 + 11 册性能优化专著 + 3 册双核通用枢纽）无损合并为**单一独立 Markdown 文档**，所有章节交叉引用均已转为文内锚点跳转。

## 总目录

- [第 0 章：双核等权总纲（移植 Phase P0-P6 ✕ 优化 Stage O0-O6 + 45 条双红线）](#chapter-00)
- [第 1 章：01 · 六大 Switch 移植路线与架构深度剖析](#chapter-01)
- [第 2 章：02 · 工具链、CMake、链接器技巧与跨平台构建完全手册](#chapter-02)
- [第 3 章：03 · Horizon OS 内存、虚拟地址、异常、TLS、ABI、线程与生命周期](#chapter-03)
- [第 4 章：04 · 图形后端、`libdeko3d 0.5.0` 汇编级硬 Bug、Mesa/DXVK/NVK 与色彩着色器](#chapter-04)
- [第 5 章：05 · 音频、输入、文件系统、多代存档容灾、日志、联网与 UI 字体](#chapter-05)
- [第 6 章：06 · NRO/NSO/NSP 封装、NPDM/NACP 全契约、FAT32 多包、NCA LZ4 压缩与加密回读](#chapter-06)
- [第 7 章：07 · 崩溃错误码速查、模拟器差异矩阵、自动化 QA 与防假绿铁律](#chapter-07)
- [第 8 章：08 · 真实移植工程编年史、格式字节布局与排障案例档案](#chapter-08)
- [第 9 章：09 · CPU、静态重编译、动态翻译与 333 Hz 物理/碰撞深度优化手册](#chapter-09)
- [第 10 章：10 · GPU、Maxwell 着色器、64B NEON WC 哨兵与实机白闪排障手册](#chapter-10)
- [第 11 章：11 · 场景裁剪、差异化次级 LOD、阴影反射与画质预设工程手册](#chapter-11)
- [第 12 章：12 · 3.2 GiB 内存池、SD I/O、启动首帧、NRO 与 RomFS/NCA LZ4 瘦身手册](#chapter-12)
- [第 13 章：13 · 性能剖析工具链、APM 调频、ABBA 规程与 75+ 伪优化黑名单百科](#chapter-13)
- [第 14 章：14 · 游戏/软件类型移植蓝图、反编译指南、GitHub 上游直接复用与许可防火墙](#chapter-14)
- [第 15 章：15 · MOD 兼容性架构与 PC→Switch / 跨世代 MOD 转换工程全书](#chapter-15)
- [第 16 章：16 · 全项目实操脚本手册（Shader 预编译 / 构建 / NCA LZ4 打包 / 验证 / 转换）](#chapter-16)
- [第 17 章：17 · 新项目选型与六大硬件瓶颈对症下药决策总手册（教程篇）](#chapter-17)
- [第 18 章：18 · 代码行级范式大全、核心子系统手把手实现与性能优化实战教程](#chapter-18)
- [第 19 章：19 · Switch 项目工程总宪章：项目规矩、证据五态、门禁冻结律与多 Agent 规范](#chapter-19)
- [第 20 章：20 · Tegra X1 硬件微架构深度拆解、Roofline 算力带宽天花板与 30/40/60 FPS 帧预算工程学](#chapter-20)
- [第 21 章：21 · Cortex-A57 ARM64 NEON SIMD 算子库、缓存局部性（SoA/CRC32C）与 Horizon 3 核无锁调度手册](#chapter-21)
- [第 22 章：22 · Maxwell 着色器编译器（`uam`/`nv50_ir`）深度减压、GPR 悬崖跨越与原生 720p 帧图带宽手术](#chapter-22)
- [第 23 章：23 · Switch 显存子分配器（`Deko3dSlabPool`）、纹理压缩/缓存架构与零卡顿流式加载工程](#chapter-23)
- [第 24 章：24 · 帧节奏（Frame Pacing）、最低输入延迟、原生 Maxwell FSR 1.0 管线与零重启实时调优菜单工程](#chapter-24)
- [第 25 章：25 · 全引擎与全品类 Switch 游戏通用优化处方（`deko3d`/GL/VK/Unity/UE/Godot）及 60 项终极性能审计表](#chapter-25)

---

<a id="chapter-00"></a>

## 第 0 章：双核等权总纲（移植 Phase P0-P6 ✕ 优化 Stage O0-O6 + 45 条双红线）

## Nintendo Switch 游戏移植与 60 FPS 性能极致优化双核工程百科（移植 50% ✕ 优化 50% 等权总纲）

本 Skill 是从多个真实量产级 Nintendo Switch 项目中无损沉淀的**双核等权（`1:1`）长篇实战百科全书**。全书配套 **25 份深度专题手册**，由**两大权重完全相等的一级工程主干**并列驱动：
- **第一主干 · Switch 游戏移植与跨端生态工程（占 50%，对应 11 册移植专著）**：完整解决“如何从零把 PC / 主机 / Android / 街机 / 开源游戏搬上 Switch 实机稳定跑通”——覆盖六大移植路线选型、工具链与链接器陷阱、Horizon OS 虚拟内存别名与跨系统 ABI 垫片、`libdeko3d 0.5.0` / Mesa 驱动汇编级硬 Bug 绕过、12 代容灾存档、反编译与开源许可防火墙、跨端 MOD 转换管线，以及 FAT32 多包与 **HOS 12.0+ 原生 NCA LZ4 压缩回读**。
- **第二主干 · Switch 游戏性能极致优化工程（占 50%，对应 11 册优化专著，通用适配任何 Switch 游戏与引擎！）**：完整解决“如何把一台仅开放 **3 颗 1.02 GHz Cortex-A57（32 KiB L1D）+ 256 核 GM20B Maxwell + `21.3–25.6 GB/s` 共享 LPDDR4 总线 + `~3.2 GiB` 内存** 的 Switch 压榨到稳锁 30 / 40 / 60 FPS”——无论是自研 C++/`deko3d`、OpenGL/Mesa、Vulkan/NVK、Unity/Unreal/Godot 还是重编译项目，均提供从 **Tegra X1 Roofline 算术预算、ARM64 NEON/CRC32C 算子库、3 核无锁 Futex 调度、`uam/nv50_ir` 编译器状态机展平跨 32/64-GPR 断崖、原生 720p 七大帧图带宽手术、三池隔离 `Deko3dSlabPool` 与 ASTC/BCn 零卡顿流送，到 Vblank 帧节奏起搏器、低延迟 ROP FSR 1.0、机内零重启实时调优菜单与 60 项终极审计表** 的全套硬核武器。
- **双核通用枢纽（共 3 册）**：10 类项目选型与 6 大硬件瓶颈对症处方、20 条行级代码范式（`❌ vs ✅`）与 6 大底层子系统手把手实现、以及多 Agent 协作与五级证据链工程总宪章。

---

### 目录与工程覆盖矩阵

#### 快速导航
1. [一、六大 Switch 移植路线深度选型决策树（第一主干入口）](#一六大-switch-移植路线深度选型决策树)
2. [二、第一主干 SOP：端到端游戏移植标准作业流程（Phase P0 → Phase P6）](#二端到端移植标准作业流程phase-0--phase-6)
3. [三、第二主干总纲：Tegra X1 Roofline 瓶颈分诊决策树与六大优化支柱](#三second-pillar-switch-游戏性能优化总纲与瓶颈诊断决策树)
4. [四、第二主干 SOP：端到端 Switch 游戏 60 FPS 性能优化标准作业流程（Stage O0 → Stage O6）](#四第二主干-sop端到端-switch-游戏-60-fps-性能优化标准作业流程stage-o0--stage-o6)
5. [五、双核红线矩阵：25 条移植生存红线 + 20 条性能退化红线](#五双核红线矩阵25-条移植生存红线--20-条性能退化红线)
6. [六、Top-20 已证伪“伪优化”黑名单](#六top-20-已证伪伪优化黑名单)
7. [七、25 份专题参考手册对称索引（11 册移植 ✕ 11 册优化 ✕ 3 册通用枢纽）](#七25-份专题参考手册对称索引11-册移植--11-册优化--3-册通用枢纽)
8. [八、新项目移植与 60 FPS 优化双轨验收清单](#八新项目移植与-60-fps-优化双轨验收清单)

#### 经验来源项目全景表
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

### 一、六大 Switch 移植路线深度选型决策树

在写下第一行代码前，务必先完成路线判定。把一款原本应该走静态重编译的游戏强行做洁净室重写，或者把没有可用 `x86` 动态翻译性能余量的 PC 3D 游戏丢进纯解释器，都会浪费数月工程投入。以下决策逻辑直接提炼自六类已落地工程：

1. **首先检查：是否拥有可合法构建的跨平台 C/C++ 开源引擎或应用？**
   - **是 → 路线 2（开源引擎/应用移植）**：如 `dust2-switch`（Xash3D）、`ani-switch`（wiliwili/Borealis）。核心工作集中在三处：把动态库（`.so`/`.dll`）改造成静态注册表（Horizon OS 自制软件无 POSIX `dlopen`）；替换平台窗口/音频/输入/网络/存储层；修复 `newlib` 与 `glibc` 的头文件差异（如 `basename`、`_GNU_SOURCE`、`__sysroot`）。通常 1–2 周内就能出首帧。
2. **若无源码，检查目标原程序的 CPU 架构与操作系统：**
   - **AArch64（如 Android `arm64-v8a` `.so`）且依赖 GLES/OpenSL/JNI → 路线 3（Android ARM64 `.so` 原生重托管）**：如 `RealRacing3-switch`。最大优势是**指令集同构**，零指令翻译损耗！核心难点全在 OS/ABI 边界：`tpidr_el0` 模拟、`SVC 0x77/73/74` 或 `SVC 0x4B/4C` 权限合并映射、Bionic↔Newlib 结构体逐字节对齐（`dirent`/`stat`/`__sF`/`errno`）、EGL/GLES `--wrap` 拦截与第三方闭源库（如 FMOD/ARCore/Cloudcell）重实现或离线桩化。
   - **x86-32 Windows PE（且使用 D3D9/DX11、Win32、COM、MSVC CRT） → 路线 4（Windows x86 PE 静态重编译）**：如 `DIRT2` / `dirt2-switch`。虽然工程前期需要搭建 Lifter（如 Zydis→C）、SEH `setjmp` 落点和 Win32/COM 垫片，但一旦结合 **Smart-TSO + 纯 SSA NEON 向量 + 三级零 TLS 间接派发 + Top-95 ThinLTO + 原生 CRT/引擎 Hook**，在 Cortex-A57 上可跑出解释器数倍到数十倍的性能。注意：必须按**精确的 EXE SHA-256** 独立 Lift，切勿混用 Steam 版与非 Steam 版地址表。
   - **Xbox 360 PowerPC 大端 XEX（多 XEX、Xenos、XMA） → 路线 5（Xbox 360 PPC XEX 静态重编译）**：如 `FH1_SWITCH`（`pinyon-shift`）。核心难点是大端到小端转换、4.5 GiB 多视图平坦虚拟地址（靠 `CodeAliasSlabPool` + 回环 IPC 自取 `KProcess` 句柄解决）、NEON 安全用户态异常蹦床、多个 XEX 模块静态链接时的全局符号冲突本地化（`objcopy --localize-symbols`），以及把 Xenos 微码离线 AOT 转译为带 6 路变体的 Maxwell `.dksh` 包。
   - **Linux `EM_386` 街机 ELF32（依赖 `ld-linux`/glibc/GLX/Cg/JVS/卡机） → 路线 6（动态翻译 / Box64 ARM64 DynaRec）**：如 `WANGAN_SWITCH_STARTER`。当程序依赖动态加载大量 `.so` 闭源依赖库（24 模块 closures）、`DT_RELR`、IFUNC、运行时 `%gs` Variant-2 TLS 和动态 Cg 着色器时，静态 Lift 成本极高；改用自定义 ELF32 加载器 + Linux 系统调用垫片 + **嵌入式 Box64 v0.4.4 ARM64 DynaRec**（通过 `jitCreate(JitType_CodeMemory)` 分离 RW/RX 竞技场），并辅以 JVS 虚拟串口、本地 Protobuf 刷卡 RPC 与 60 Hz 墙钟自适应跳帧。
   - **无源码但资产格式开放/可逆向、且原程序架构不友好（如重度依赖 x86-64/CSP 插件/反作弊驱动/老化单线程 D3D9） → 路线 1（洁净室原生引擎重写 + 离线资产烘焙）**：如 `AC-SWITCH`（原版 `acs.exe` 是 x86-64 + 重度 DX11/CSP/FMOD）和 `LaTale-Switch`（原版耦合商业反作弊模块与闭源音频中间件）。优点是内存/画质/物理/UI/MOD 生态完全自主可控，长期可达到最高能效比；缺点是核心玩法/物理/渲染一致性需要投入大量 PC 对标测试工作量。

> 选型与每一条路线的详细模块边界、生命周期、Hook 策略与跨平台参考（`ac-android` / `跨掌机派生资产参考`）见 [01-porting-routes-and-architecture.md](#chapter-01)。

---

### 二、端到端移植标准作业流程（Phase 0 → Phase 6）

#### Phase 0：资产/二进制侦察、风险摸底与洁净边界
1. **锁定原版身份与只读边界**：对目标游戏主程序与全部核心数据包计算 SHA-256，建立只读目录并加入 `.gitignore`。严格区分"洁净源码仓"与"本地衍生数据流"，确保原盘资产、加密密钥（`<keyset-file>`）、固件和第三方授权 DLL（如 `fmod64.dll`、`xlive.dll`）绝不混入发布代码包。
2. **执行静态 ABI 与依赖体检**：
   - 使用 `dust2-switch/audit/_peinfo.py` / `wangan-switch-starter\tools\inspect_game.py` / `tools\guest-analysis\guestfde.py` 扫描节表、导入表、重定位类型（注意 `DT_RELR`、`R_386_COPY`、`SHN_UNDEF` 携带 PLT 非零 `st_value`）、`PT_TLS` / `PT_GNU_RELRO` / `PT_GNU_STACK`、内联 syscall、CPUID、x87 精度控制字（如 `WMN5r` 主动设 24-bit 单精度）、SSE/AVX 使用情况、反作弊或硬件加密狗调用（商业 DRM / 硬件加密狗 / 反作弊驱动）。
3. **预判三大决定性架构变量**：
   - **解码后真实内存预算**：绝不能用磁盘压缩包大小估算 Switch 内存！`ac-android` 实测 Abarth+Magione 磁盘 DDS 仅 53.9 MB，解压为 RGBA8 后暴涨至 174.3 MB，整场高达 **526.1 MB**；重复上传的皮肤甚至能白吃 144 MB。
   - **物理是否帧耦合**：在 PC 参考环境用不同渲染速度做同轴对照（参考 `WANGAN` 的 `softpipe 0.6 FPS` vs `llvmpipe 23.3 FPS` 协议）。若物理/计时随 FPS 线性变慢，项目立项时就必须把自适应跳帧或固定物理时钟（如 333 Hz）写进架构。
   - **鉴权与联网真相**：在动手模拟 TLS 证书或逆向加密前，先反汇编调用点确认真实校验逻辑——`WANGAN` 的 `E0554 Certificate error` 其实是 5 天时间戳差，`WMN5r` Linux 版里的校验入口甚至只是 7 字节恒零桩！

#### Phase 1：最小工具链建立与最小启动闭环
1. **选择无摩擦的构建拓扑**：优先选用已在生产环境跑通的四种方案之一——① 原生 Windows CMake（`LaTale` 的 `SwitchWindows.cmake` 零 Docker，用 `CMAKE_CXX_LINKER_LAUNCHER` 向独立 Ninja 传递 `DEVKITPRO`）；② 原生 Windows MSYS2 + devkitPro（`ani-switch` 增量 7.6–20 s，必关 Unity Build）；③ 原生 Python 驱动 + `.gch` PCH + `@link_objs.rsp`（`FH1`）；④ Docker `devkitpro/devkita64:20260219`（显式覆盖 `DEVKITARM=/opt/devkitpro/devkitA64`）。
2. **第一批必加编译/链接铁律参数**：
   - 编译和链接**两端同时**加 `-march=armv8-a+crc+crypto -mtune=cortex-a57 -mtp=soft -fPIE`。
   - `-specs=$DEVKITPRO/libnx/switch.specs` **之后**紧跟 `-Wl,-z,nopack-relative-relocs`（兼容旧 `nx-hbloader`）。
   - 严格禁止 `-ffast-math`；改用 `-fno-math-errno -ffp-contract=off`。
   - 用 `--defsym=<sym>=ADDR(.note.gnu.build-id)` 把 GNU Build ID 编进镜像，让启动日志首行打印 Build ID、引擎版本、源码/着色器哈希、`appletGetAppletType()` 和 `hosversionGet()`。
3. **打通"可见首帧 → 安全退出"最小闭环**：先做最小烟测 NRO（`consoleInit` + 立刻 `consoleUpdate` 或早期 EGL 启动图），确认能看到文字/图片、日志已完整落盘、按退出键干净返回 hbmenu 无报错。牢记 `RR3` 0.18.3 教训：严禁在同一进程从 `consoleInit/Exit` 热切换到 Mesa EGL（实机 `0x2B59`）。

> 详尽环境矩阵、源码模板、CMake 4.x 陷阱、Clang ThinLTO、多模块符号本地化与 Windows `.cmd`/PS 5.1 编码踩坑见 [02-toolchain-cmake-linker-tricks.md](#chapter-02)。

#### Phase 2：Horizon OS 内存、虚拟地址、线程、异常与 ABI 适配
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

> 完整 SVC 源码模板、异常蹦床、Bionic/Linux ABI 全表与退出/休眠/APM 流程见 [03-horizon-os-memory-threads-abi.md](#chapter-03)。

#### Phase 3：图形后端 Bring-Up、着色器管线与驱动缺陷绕过
1. **`deko3d 0.5.0` 必做防护**：先牢记 M4-03 教训（遇到 `svcBreak` 与 `NVDRV STUBBED` 日志时，**先查自己参数对齐而非怪模拟器**！）。必做 4 KiB 对齐 + `0x400` 代码尾保护、显式设 `pitchStride`、用共享 `DkMemBlock` arena 或 16 MiB Slab Pool、以 `--wrap` 修补 `BindStorageBuffers` 遗漏 `PipeNop (0x8000068B)` 与 `BindBlendStates` 错写 `dstAlphaBlendFactor (0x786)`、手动发射 `SET_BLEND_PER_TARGET_SEPARATE_ALPHA (0x80010780..0x800107B8)`、对非 3D `h_blk<=8` 及 3D LUT 强开 `DkTileSize_OneGob`、坚持 `direct_ubo=0` 内联 `0x8e4` + 拆开 `0x90110369` 屏障 + 提交前执行 `dsb st`。
2. **Mesa / EGL / GLES2 / DXVK / NVK 必做防护**：实机 NVN 禁 surfaceless `eglMakeCurrent`；必要时伪装 `GL_RENDERER`；修复 Switch Mesa `eglCreateContext` 共享上下文 `NULL` Bug；DXVK+NVK 必重命名 Mesa `libvulkan.a` 内 26 个 C11 碰撞符号，并在 Switch 1 上强制关闭磁盘 shader cache。
3. **着色器编译纪律**：`uam` 环境下 GLSL `main()` 禁提前 `return`（防生成 `PRET` 崩 Citron）；勿信 `uam 1.1.0` 的 `mediump`；把 `textureGrad(sampler3D)` 改成 `textureLod(sampler3D, coord, 0.0)`；`dFdx`/`dFdy` 提到 `discard`/分支前；每次构建记录 `.dksh` SHA-256（`uam` 偶现 1 字节非确定性）。

> 全部驱动汇编级 Bug 证明与 `--wrap` 修复源码见 [04-graphics-deko3d-opengl-vulkan-shaders.md](#chapter-04)。

#### Phase 3.5：系统化游戏性能优化闭环（把能跑变成稳 30 / 稳 60！）
移植成功只是半程，真正的 Switch 工程壁垒在于压榨 Cortex-A57 与 GM20B Maxwell：
1. **先锁定真瓶颈**：做“暂停 vs 驾驶”“降分辨率 A/B”“GPU 时间戳 vs CPU 剖析”三板斧，严禁盲猜。
2. **按五层依次攻坚**：CPU/重编译/JIT/物理碰撞（[09](#chapter-09)）→ GPU/Maxwell 着色器/动态 VB/命令录制（[10](#chapter-10)）→ 协同目标缩容/FSR/阴影/反射/LOD/VFS 预设（[11](#chapter-11)）→ 内存峰值/SD I/O 缓存/日志异步化/首帧延迟/NRO 与 RomFS 瘦身（[12](#chapter-12)）→ 剖析验证、官方 APM 提频与规避 70+ 项伪优化黑名单（[13](#chapter-13)）。
3. **严守 ABBA/BAAB + 负控回归纪律**：先测 A/A 抖动带，用真实帧时间/像素差分/FP 异常标志检查验证每一项优化，宁可丢弃无统计显著性的“微优化”，绝不引入隐蔽回归。

#### Phase 4：音频、输入、文件系统、多代存档与系统生命周期
1. **音频**：`audout` 锁死 `48000 Hz / 2 ch / Int16`，4 KiB 对齐缓冲 + `armDCacheFlush` + Sleep/HOME `Stop/Start` 恢复；HOS 3.0.0 禁调 `audoutFlushAudioOutBuffers (0x4b59)`。`libmpv` 监听连续 3 次 NVDEC 报错自动切 4 线程 NEON 软解。
2. **输入与固定时钟**：声明 `HidNpadStyleSet_NpadStandard | HidNpadStyleTag_NpadGc`；读触控前查 `hidGetSharedmemAddr() != nullptr` 且点击持续 ≥2 帧；断连即停、重连须显式 `acknowledge()`；赛车游戏做好双键换挡释放屏障、菜单回驾驶逐轴归零门禁、陀螺仪免随速衰减与固定物理步长（如 333 Hz `double + 1e-12` epsilon）；发包硬检 `autopilot=0`。
3. **存储、存档与可靠日志**：`sdmc:` 严禁 SQLite（`EIO=1802`），改单文件原子 JSON 或多代二进制（Switch 留 12 代，7 步提交 + 10 行故障注入矩阵 + 45-tick 合并刷盘）；规避抛异常 `std::filesystem` 与错误的 `realpath()`；目录读取用 `DIR*`；异步日志禁调 `fflush(NULL)`，崩溃日志逐行 `open+write+close`。
4. **安全退出与 APM**：**`appletUnlockExit()` 必须在 `main()` 返回之前调用**（否则实机 HOME 蓝灯永久卡死！）；仍有分离线程时禁调 `socketExit()`/`romfsExit()`；渲染期禁开 `ApmCpuBoostMode_FastLoad`；休眠/唤醒/HOME 返回/Dock 切换后必重下发 `apmSetPerformanceConfiguration`。

> 详尽实现规范与故障注入矩阵见 [05-audio-input-fs-network-saves-ui.md](#chapter-05)。

#### Phase 5：NRO/NSO/NSP 双形态封装与 FAT32 发布工程
1. 锁定同一验证 ELF 导出 NRO 与 NSO；**唯一推荐 `switch-tools` 的 `elf2nso`**（严禁用 专有 非标闭源 NSO 工具转 GNU ELF！）。
2. NPDM 硬性契约：Title ID 低 16 位必含 **`0x8000`**、`address_space_type: 3`、`disable_device_address_space_merge: true`、`handle_table_size: 512..1023`、`filesystem_access.permissions: "0x200000"`（绝不借 SDK Debug FS）、精确 SVC 与服务表，用 `npdmtool` 差分预言机校验。
3. NACP 硬性契约（`0x4000` 字节）：**`0x3035 = 0`**（关自动录像，防实机 `am 2128-0007` 并省 96 MiB）、`0x3034 = 0`、`0x3070 = Base + 0x1000`（DLC 基 ID）、图标 256×256 Baseline 非渐进 RGB JPEG ≤100 KiB。
4. 打包器、FAT32 与 **HOS 12.0+ 原生 NCA LZ4 压缩层**：必须用修复了 **CNMT 尾部 32B SHA-256 摘要** 的 `hacBrewPack` fork（Linux GCC 15 用 `-O0 -g` 编译；`>4 GiB` 用 `hacbrewpack64`）；**首推标准 Base NSP + AddOnContent DLC 多 NSP 叠加 `hacBrewPackLZ v1.5.7` / `hbptool.exe`（`--separatedlc --level 9 --blocksize 65536/16384`，每包 `<3.8 GiB`，OS 内核实时透明解压 + 跨文件块级去重，体积省 `13.6%–75.3%`）**。调用前剥离 `HOME`/`USERPROFILE` 防密钥泄露。
5. 成品加密回读：未压缩包通过 `hactool` / `verify-nsp-romfs.py` / `_verify_nsp.py` 解密比对；**启用 NCA LZ4 后严禁用 `hactool`（不支持压缩层必误报损坏！），必须改用 `hbptool.exe keptcheck -k <keyset-file>` 或 `hacBrewPackLZ --verify`**，并注意实机要求 **`HOS >= 12.0.0`**、模拟器 **Ryujinx/Citron 原生支持而 Eden v0.2.1 不支持**。

> 完整 `npdm.json` 模板、NACP 字节表与多 NSP 挂载配方见 [06-packaging-nsp-nro-fat32-release.md](#chapter-06)。

#### Phase 6：五级证据链验证与实机验收
严禁将低等级证据表述为高等级结论：
- **L1 宿主单测 / 差分 / Fuzzing**：如 `LaTale` 1,366 例 / 61,748 断言、`DIRT2` Unicorn 1,346×256 + 16,384、`WANGAN` 600,500 JVS / 60,161 ELF32 Fuzz。
- **L2 目标交叉编译 & 二进制结构审计**：`nm -u` UNDEF=0、强符号为 `T`、0 `DT_TEXTREL`、0 `DT_RELR`、NRO 46 项断言、Build ID 匹配。
- **L3 成品容器加密回读**：3-NCA PFS0、IVFC L0–L5、NSO LZ4 解压比对 ELF、NACP `0x3035==0`。
- **L4 模拟器实跑**：**Eden/Citron** 跑 CPU/内核/GL，**Ryujinx Vulkan** 跑真 `deko3d` 像素回读与 3D 实景；观测强度严格遵循 **像素/截图级 > 日志级 > 无报错级**。
- **L5 Switch 实机验证**：冷启首帧、HOME/Sleep/Dock、手柄/触控/陀螺仪/震动、音频连续性、多代存档恢复、真实 FPS / 1% Low / GPU 分段与 240 FPS/HDMI 帧号条码核验。

> 全部崩溃错误码、模拟器差异矩阵、自动化 QA 与 12 条防假绿铁律见 [07-debugging-crashes-emulators-qa.md](#chapter-07)。

---

### 三、Second Pillar · Switch 游戏性能优化总纲与瓶颈诊断决策树

在 Tegra X1 上做性能优化（无论是刚移植完的项目，还是原生/Unity/Unreal/Godot/SDL3 游戏调优），**最忌讳“凭 PC 直觉乱改参数”**。例如 `DIRT2` 早期实机 11–13 FPS 时把分辨率从 544p 降到 360p 帧率纹丝不动，因为真瓶颈是 CPU 的 `worker264`（93.3%）而非 GPU（仅 30–40%）；而 `AC-SWITCH` 早期把主视口缩到 216p 却让两张 `2048²` 阴影和 `720p` MSAA 底层继续吃满 `25.6 GB/s` 带宽；甚至底座模式 GPU 虽升至 `768 MHz`，但 **LPDDR4 EMC 带宽仍与掌机高频档同为 `25.6 GB/s`**，无脑升 1080p 反而掉帧！

每次优化轮次必须先走完四步 Roofline 诊断决策树（完整硬件物理参数与算术公式见 [20-opt-tegra-x1-microarch-roofline-and-budgets.md](#chapter-20)）：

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

#### 六大优化支柱与全项目量化收益总表

| 优化支柱 | 经实证最有效的核心手段 | 代表项目量化收益 | 专题手册 |
| --- | --- | --- | --- |
| **1. Tegra X1 微架构 & Roofline 帧预算** | 3 核 A57 `48K L1I / 32K L1D / 2M L2` 边界、`21.3/25.6 GB/s` 共享 EMC 扣税账本、Maxwell `32/64-GPR` 占用率断崖表、30/40/60 FPS 逐阶段毫秒与 MB/帧红线 | 精准识别“底座升频不升带宽”“差 0.3 ms 跌落 Vblank 量化阶梯”“64-bit RT 腰斩 ROP”三大底层真相 | [20](#chapter-20) |
| **2. CPU / ARM64 NEON / L1 缓存 / 3 核无锁调度** | 4 路硬件 `__crc32cd` 指纹、NEON FMA 混音/无分支比对/索引翻转归一化、AoS→SoA、窄键间接排序、剥离非 MMIO `volatile`+循环空屏障、Smart-TSO+Pure SSA+Top-95 ThinLTO、Core 0/1/2 角色绑定 + Dekker 守卫 Horizon Futex + 10 层 333 Hz 碰撞加速 | `DIRT2` **15.0→45.5/54.9 FPS**（`dmb` -95%，溢出 52→0）；`FH1` 去 `volatile` NRO **`-6.28 MB`**、`REX_STACK` -17/18%；`AC-SWITCH` 碰撞 **11.83×**、NPC 预取 **`-98.5%`**、间接排序 **`-11.23%`** | [09](#chapter-09), [21](#chapter-21) |
| **3. Maxwell 编译器减压 & 原生 720p 帧图手术** | `FlattenAcyclicSwitchStateMachine` 展平无环状态机、剥 FS `invariant`、4-tap 增量累加、`PS_EarlyZ`（清 `KILLS_PIXELS`）+ `PS_DepthAlpha` + `PS_*_Uns`、分级内置 GS、**按通道智能 `TiledCache`**、`RG11B10_Float`、30 Hz 曝光与后视镜、切死深度/死速度/16 阶死辉光、`0x8e4` 内联 UBO + 64B NEON WC 哨兵 | `FH1` `>64 GPR` 暴降 **57%–94%**（`HDR_RMS` `68→21 GPR` / `-84%` SASS，`car_paint` `73→56/28 GPR`）、实机 **11→25→48+ FPS** / 模拟器原生 720p **58.5–60 FPS**；`DIRT2` WC 拷贝 **`-92.2%`**；`WANGAN` `.dksh` 去重 **`-27.5% VRAM`** | [10](#chapter-10), [22](#chapter-22) |
| **4. 显存 `Deko3dSlabPool`、压缩纹理与零卡顿流送** | `UploadRing`（帧内禁回绕+4M 溢出链）+ `ShaderCodeHeap`（`0x400` 尾保护）+ `ImageSlabPool`（Fence 延迟释放+相邻合并）、`BC1..BC7`/`ASTC 4×4..8×8` + `OneGob`、2-way L1 纹理缓存、三重守卫 `max_tex_size=512`、`32×32` 瓦片流送与每帧上传配额 | `DIRT2` 缩栈省 **`-430 MiB`**；`WANGAN` 分池 `ENOMEM` **`19→0`**；`LaTale` 大图峰值仅 **`1.11 MiB`**；`AC-SWITCH` `ACRP` **`-74.04%`**、日志 **`27.1→0.013 ms`**、NCA LZ4 **`37.75→9.32 GiB`** | [12](#chapter-12), [23](#chapter-23) |
| **5. 场景裁剪、Vblank 帧节奏、ROP FSR 1.0 & 实时调优 HUD** | 次级通道 `secondary_lod_scale`、零 `sqrtf` 立体角剔除（22m 保护）、草丛去投影（`-44%`）、`in_flight=2 + swapchain=4`、呈现前零延迟起搏器（`16.60/24.95/33.25 ms`）、纯 ROP 片元 `EASU+RCAS`/`EASU_DIRECT`（活跃边界 `texelFetch` 钳位）、`L+R+Minus` 11 项实时中文菜单 | `DIRT2` draws **`-44%`** / 粒子 VB **`-68%`**；`FH1` `540p/630p+FSR` 与 `原生720p` 零拉丝稳 **59–60 FPS**；彻底根治开场 120 FPS 跑飞与 30 FPS 档跳帧抖动 | [11](#chapter-11), [24](#chapter-24) |
| **6. 剖析工具链、全引擎处方、75+ 黑名单 & 60 项终审** | 20 Hz 随机抖动无死锁 PC/栈采样器、`DkCounter_Timestamp`、官方 APM 焦点恢复重下发、`deko3d`/Mesa/Vulkan/Unity/Unreal/Godot 栈专项清单、ABBA/BAAB 负控规程、**60 项上线性能审计评分表** | 覆盖全部主流引擎与 5 大游戏品类；直接避开 **75+ 项** 已被真机实测证伪的死胡同与白闪陷阱 | [13](#chapter-13), [25](#chapter-25) |

---

### 四、第二主干 SOP：端到端 Switch 游戏 60 FPS 性能优化标准作业流程（Stage O0 → Stage O6）

本流程与第一主干（`Phase P0 → P6` 移植流程）具备**完全对等的工程权重**。任何已能在 Switch 启动运行但帧率、内存、发热、加载或流畅度未达标的项目，均可直接从 `Stage O0` 独立切入：

#### Stage O0：Roofline 帧预算立项、官方 APM 锁频与 A/A 负控基线
1. **建立确定性复现基准与 A/A 噪声带**：严禁用玩家随机可写存档测性能！锁定固定回放/固定测试路线与只读存档，先连跑两遍相同构建测出 A/A 自然波动底线（通常 `±1.5%–3%`）；任何收益低于 2 倍噪声底线的微改动一律不合入。
2. **锁定并读回真实硬件时钟**：掌机级联申请官方最高 GPU/EMC 档 **`0x92220007`（`1020 CPU / 460.8 GPU / 1600 EMC`）**，底座申请 **`0x00020004`（`1020 / 768 / 1600`）**；在 `OnSwitchAppletHook` 监听 `OnResume` / `OnFocusState == InFocus` 自动重下发，并硬断言渲染期 **`ApmCpuBoostMode_FastLoad` 已彻底关闭**（防 GPU 锁死 `76.8 MHz`！）。
3. **嵌入微型遥测条并写死单帧预算**：左上角单笔 Draw 实时显示 `[分辨率模式 | FPS (ms) | CPU录制 ms | Draws | GPU/EMC MHz]`；按第 20 章预算表写死目标（60 FPS：每级流水 `≤ 15.2 ms`、DRAM 总流量 `≤ 240–280 MB/帧`、总 RAM `≤ 3.10 GiB`）。

#### Stage O1：三板斧真瓶颈分诊与热路径“零同步 I/O”大清扫
1. **一分钟定性瓶颈归属**：依次执行“暂停 vs 运动”“`720p` vs `540p` 纯降分”“`1331` vs `1600` EMC”三组对照，精确判定当前卡在 **CPU 逻辑/物理**、**CPU 渲染录制**、**GPU 着色器 GPR/ALU** 还是 **LPDDR4 内存带宽**。
2. **无条件清零游玩期主线程同步 I/O（白捡 5–40 ms）**：关闭生产环境高频字符串格式化日志；将运行日志切入 256 槽无阻塞环形泵或前 128 条限流 `BootLogSink`（禁 `fflush(NULL)`）；为高频 `stat()`/`exists()` 建立多级内存索引；将 `>3,000` 个散碎小文件归并为定长索引包（`ACRP`）；将存档刷盘改为 45-tick 合并节流 + 后台线程原子双 `rename`。

#### Stage O2：Cortex-A57 指令/数据缓存、ARM64 NEON 算子与 3 核无锁调度攻坚
1. **保卫 48 KiB L1I 与 32 KiB L1D**：将未对齐访存、异常与罕见慢路径剥离为 `[[gnu::noinline, gnu::cold]]`；仅对 PC 采样（20 Hz 线性同余随机抖动采样器，防 60 Hz 锁相！）圈定的 Top-N 热点单元开启 Clang ThinLTO；将高频遍历的大对象冷热拆分为 `16 B` 紧凑 SoA 数组，宽绘制列表改用 `8 B` 窄键间接索引排序（`-11.23%`）。
2. **部署硬件加速算子与编译器屏障**：动态环指纹改用 4 路展开硬件 `__crc32cd`（`<=256 KiB` 100% 全扫 + `mutated` 永久黑名单）；微码/常量比对、混音与索引翻转改用带 `__builtin_prefetch` 的 ARM64 NEON 核；非 MMIO 访存去除多余 `volatile` 并在后向循环头补零指令 `asm volatile("" ::: "memory")`（实测缩减 NRO `-6.28 MB`）；静态重编译必开 **Smart-TSO + Pure SSA `XmmVal` + 零 TLS 三级分发**。
3. **重排 Horizon 3 核亲和性与无锁同步**：按 **`Core 1 主模拟 (0x26)` / `Core 2 GPU 提交 (0x24)` / `Core 0 音频 (0x28) + 渲染准备 (0x2A) + 后台流送 (0x32)`** 严格分工；消灭 `Sleep(0)` 空转自旋、RTTI `dynamic_cast` 与热路径 `std::vector` 分配，高频跨线程唤醒升级为带 **Dekker 等待者计数守卫的 `svcWaitForAddress / svcSignalToAddress` 无锁 Futex**；音频与远景 AI 降频至 `≥15–20 Hz + carried dt`；333 Hz 等高频物理配齐 4 m 稀疏网格、异步碰撞预取（`-98.5%`）与 `48 ms` 追赶让步上限。

#### Stage O3：GPU 命令录制极速化与 Write-Combined 零读差异流
1. **压低单 Draw 录制单价至 `≤ 1.6–2.2 µs`**：对光栅/混合/深度管线与采样器实施 Zobrist/Epoch 哈希记忆化；部署 `1024×2` 2-Way 组相联 L1 纹理查找表与按脏槽位掩码（`dirty_mask`）增量绑定；OpenGL/Mesa 栈彻底拔除渲染循环内的 `glGetError`/`glFinish`/同步读回并按 `FBO → Shader → Texture → UBO` 排序合批。
2. **严守 WC 内存只写铁律与内联常量预热**：**绝对禁止读取 `CpuUncached` (Write-Combined) 映射内存**；大动态缓冲（`WRITE_DISCARD` / `NO_OVERWRITE`）在普通可缓存 RAM 维护 `shadow`，通过 **64 B NEON Quiet-NaN 哨兵扫描**仅顺序 `memcpy` 脏跨度到 WC（`-92.2%` 拷贝量！）；UBO 更新坚持 Maxwell `0x8e4` (`CB_DATA`) `16–64 B` 小切片内联推送（`direct_ubo=0` 预热 C$/L2），并在每次 `dkQueueSubmitCommands` 前执行 `dsb st`。

#### Stage O4：Maxwell 着色器编译器（`uam`/`nv50_ir`）深度减压与跨 GPR 断崖
1. **批量审计 `.dksh` 的 `num_gprs` 与 `KILLS_PIXELS`**：揪出全帧像素面积最大、卡在 `33–40 GPR` 或 `>64 GPR` 以及误带 `discard` 的头号元凶。
2. **五大编译器友好重写**：① 全部片元着色器剥离输出 `invariant`（解锁 `FFMA`，省 `11%–14%` SASS）；② 线性展平无后向边的合成 `for(;;) switch` 状态机（`>64 GPR` 重着色器减少 **57%–94%**！）；③ 多抽头降采样改为 4-tap 分批增量累加（`68 → 21 GPR`，`-84%` SASS）；④ 无 Mip 的 3D LUT 统一改 `textureLod(..., 0.0)`，指数缩放改 `intBitsToFloat`；⑤ 离线静态生成 **`PS_EarlyZ`**（清零 `KILLS_PIXELS`，实机单刀翻倍帧率！）、**`PS_DepthAlpha`**（阴影镂空砍光 RGB 光照采样）与 **`PS_*_Uns`**（无符号纹理折叠），并将内置 GS 按插值数分级压至 `18–29 GPR`；最后对编译后 `.dksh` 执行字节级 SHA-256 去重（省 `25%+` 着色器 VRAM）。

#### Stage O5：原生 720p 帧图带宽手术、分级场景裁剪与 `Deko3dSlabPool` 流送
1. **七刀切除无效帧图带宽**：① 无 Alpha 需求的 HDR 目标切为 **`RG11B10_Float` + `HwCompression`**（**2× ROP 填充率 + 省半带宽**），最终 LDR `RGB10A2` 保持非压缩防白屏；② 部署 **按通道智能选择性 `TiledCache (128×64)`**（仅主 3D 彩色+深度与多笔 UI 开启，阴影与单 Quad 后处理关闭保持 **0 无效 Flush**）；③ 开启 **30 Hz 隔帧复用自动曝光亮度金字塔与车内后视镜**；④ 切除无人消费的死 `1280×720` 深度解析（`-3.68 MB/帧`）、死速度缓冲与关闭态死辉光/FXAA 采样（省 `85–100+ MB/帧`）；⑤ 聚合 `1024×1024` 四象限阴影图集与单趟全屏 Untile 解析；⑥ 对已证实 100% 覆写的压缩 HDR 全屏 Pass 将 `ClearColor` 升级为 `DiscardColor`；⑦ `≤4 KiB` 亮度读回使用独立 `CpuUncached | GpuUncached` 块消除帧中 L2 冲刷。
2. **主画面零感知的分级场景减负**：保持主 720p 镜头 `<22 m` 近景几何与 **`8×/16×` 各向异性过滤**绝不妥协；仅对次级反射/后视镜/光照通道叠加 `secondary_lod_scale = 2.5–4.0`，恢复草丛/碎石“不投射阴影”标志（`-44%–49%`），并用零 `sqrtf` 平方立体角公式剔除 22 m 外微小物。
3. **显存池化与零毛刺流送**：部署三池物理隔离 **`Deko3dSlabPool`**（`UploadRing` 帧内禁回绕 + 4 MiB 溢出链；`ImageSlabPool` Fence 延迟回收 + 相邻空闲跨度合并）；所有大贴图转硬件 **`BC1..BC7` / `ASTC 4×4..8×8`**，3D 纹理与扁平图强设 `DkTileSize_OneGob`；后台流送压在 `Core 0 (0x32)` 分块解码并实施每帧上传字节配额制与硬上限即时 LRU 驱逐。

#### Stage O6：Vblank 帧节奏锁定、低延迟 ROP FSR 1.0、实时调优菜单与 60 项终审
1. **锁死最低延迟与丝滑帧节奏**：固定 **`kFramesInFlight = 2` + `kNumSwapchainBuffers = 4`**（拒绝 3 帧在途粘滞与补帧假帧）；在 `dkQueuePresentImage` 前接入微秒级零延迟起搏器（60 档 `16.60 ms` / 40 档 `24.95 ms` / 30 档 `33.25 ms`）。
2. **按实测余量决断 `原生 720p` vs `540p/630p + Maxwell ROP FSR 1.0`**：若填充仍差临门一脚，启用纯 ROP 片元版 `EASU + RCAS`（或 `0%` 锐化单趟 `EASU_DIRECT`），务必对输入做 `[0, active_size-1]` `texelFetch` 活跃边界钳位并将 2D 视频/大地图/HUD 保持 100% 原生 `1280×720`；若 Stage O4–O5 已将原生 720p 压进 `16.5 ms`，则果断撤除 FSR 走 `1:1 texelFetch` 直出释放 `7.2 MiB` 显存！
3. **机内 `L+R+Minus` 实时调优与 ABBA 终极签收**：接入免重启实时中文调优菜单标定 3–4 档预设；关闭全部剖析器执行交错 `A→B→B→A` 20 分钟热稳态长测，对照 [25-opt-genre-playbooks-and-end-to-end-60fps-audit.md](#chapter-25) 完成 **60 项终极性能审计表** 签收。

---

### 五、双核红线矩阵：25 条移植生存红线 + 20 条性能退化红线

#### 表 A：25 条移植与实机生存血泪红线（违反即紫屏 / 闪退 / 死锁 / 拒装）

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

#### 表 B：20 条 Switch 性能退化与带宽/寄存器致命红线（违反即帧率腰斩 / 顿挫 / 实机白闪）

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

### 六、Top-20 已证伪“伪优化”黑名单

完整 **75+ 条**记录（含精确数值、源码证据与替代方案）见 [13-opt-profiling-and-anti-patterns.md](#chapter-13)：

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

### 七、25 份专题参考手册对称索引（11 册移植专著 ✕ 11 册优化专著 ✕ 3 册通用枢纽）

#### 第一主干专著群：Switch 游戏移植、底层 ABI、图形驱动、封装与跨端 MOD 生态（共 11 册）
| 文档 | 核心内容与何时加载 |
| --- | --- |
| [01-porting-routes-and-architecture.md](#chapter-01) | 6 大移植路线详析、重托管 4 种 Hook 模式、Lifter/DynaRec/JVS、`ac-android`/跨掌机移植参考 |
| [02-toolchain-cmake-linker-tricks.md](#chapter-02) | devkitPro/GCC16/SDL3 矩阵、`SwitchWindows.cmake` 完整模板、CMake 4.x、ThinLTO、符号本地化/重命名、`--wrap` 清单、Windows `.cmd`/PS5.1 |
| [03-horizon-os-memory-threads-abi.md](#chapter-03) | `AppletType`、`__nx_heap_size`、强符号 `__appInit()` 抢先回环自取 `KProcess`（破 `SessionCountMax=1`）、5 种访存映射、NEON 异常蹦床、TLS/Bionic/Linux ABI 全表、退出/休眠/APM |
| [04-graphics-deko3d-opengl-vulkan-shaders.md](#chapter-04) | M4-03 NVDRV 纠偏、`libdeko3d 0.5.0` `--wrap` 修复源码、Pass 32 白闪 4 根因、Mesa/DXVK/NVK/VDFB/Borealis、`uam` 避坑与色彩/摩尔纹 |
| [05-audio-input-fs-network-saves-ui.md](#chapter-05) | `audout`/FMOD/XMA/`libmpv`、手柄/扳机/触控/换挡屏障/333 Hz 时钟、SQLite 禁令/`ACRP`/分卷 RomFS、12 代存档故障注入、网络/TLS、系统共享字体 |
| [06-packaging-nsp-nro-fat32-release.md](#chapter-06) | `switch-tools` `elf2nso` 段回读校验、**完整 `npdm.json` 模板**、NACP 全字节表、`hacBrewPack`/`64` CNMT fork、FAT32 四方案、**HOS 12.0+ 原生 NCA LZ4 压缩与块去重（`hacBrewPackLZ`/`hbptool`）** |
| [07-debugging-crashes-emulators-qa.md](#chapter-07) | 20+ 错误码与 ESR 速查、Eden/Citron/Ryujinx/Mesa/实机矩阵、帧号条码/自动化 QA/Fuzz、12 条防假绿铁律 |
| [08-project-chronicles-and-records.md](#chapter-08) | 全项目档案、42 条 `AC-SWITCH` 案例、78 探针、`LaTale` `LDT/TBL/SPF` 字节布局、Wave 1–5、`ISS-001..022` 与排障实录 |
| [14-game-types-engines-decompile-and-github-reuse.md](#chapter-14) | **8 大游戏/软件类型移植蓝图**、**8 大源平台×引擎反编译/重编译/逆向实操表**、**已核实 GitHub 仓库直接落地解决方案清单**与**开源许可防火墙** |
| [15-mod-compatibility-and-pc-to-switch-conversion.md](#chapter-15) | **MOD 兼容 6 大铁律**、**PC AC→`AC-SWITCH` 双轨转换与机内原子导入**、**PC AC（标准 `.kn5`）→ *Real Racing 3* Switch 跨引擎转换器**、**AC1 → *Assetto Corsa EVO* 9 步流水线与 10 大实测陷阱** |
| [16-operational-workflows-and-scripts-cookbook.md](#chapter-16) | **全项目实操脚本手册**：5 项目着色器离线预编译/去重/预热完整脚本链（9 道闸门 + 阴性对照）、交叉构建/ThinLTO、**FAT32 Multi-NSP 与 `hbptool`/`hacBrewPackLZ` NCA LZ4 压缩回读脚本** |

#### 第二主干专著群：Tegra X1 微架构与 Switch 游戏 30/40/60 FPS 性能极致优化全书（共 11 册）
| 文档 | 核心内容与何时加载 |
| --- | --- |
| [20-opt-tegra-x1-microarch-roofline-and-budgets.md](#chapter-20) | **硬件物理基石**：3 核 A57 缓存层级、`21.3/25.6 GB/s` 共享 LPDDR4 扣税账本（揭示底座升频不升带宽真相）、GM20B Maxwell 各 APM 档算力表、**32/64-GPR 占用率断崖数学表**、**30/40/60 FPS 逐阶段硬预算**与 5 分钟 Roofline 定性公式 |
| [09-opt-cpu-recomp-jit-physics.md](#chapter-09) | **重编译/JIT/物理 CPU 攻坚**：`DIRT2` Smart-TSO/纯 SSA/3 级派发/34 Hook/Top-95 ThinLTO；`FH1` PPC 优化与 **15 Hz `audio_update` 源码**；`WANGAN` Box64 DynaRec/59.94 Hz 跳帧；`AC-SWITCH` **10 层 333 Hz 物理碰撞栈** |
| [21-opt-arm64-neon-simd-cache-and-lockfree-scheduling.md](#chapter-21) | **通用 C++/NEON 与 3 核无锁并发**：**5 大生产级 ARM64 NEON & 4 路 `__crc32cd` 算子源码**、32 KiB L1D 冷热 SoA 拆分与间接索引排序、去非 MMIO `volatile`+循环空屏障（`-6.28 MB` NRO）、**Core 0/1/2 角色拓扑与 Dekker 守卫 Horizon Futex** |
| [10-opt-gpu-maxwell-shaders-rendering.md](#chapter-10) | **GPU 录制、WC 哨兵与实机白闪排障**：Maxwell 6 路变体、**`DIRT2 shadow_write.h` 64B NEON 哨兵（`-92.2%` WC）与 `LaTale` `framebuffer_layout.cpp` Block-Linear NEON 完整源码**、**实机纯白闪屏六步终极排障表**与带宽收益账本 |
| [22-opt-maxwell-shader-compiler-and-framegraph-surgery.md](#chapter-22) | **Maxwell 编译器与原生 720p 帧图手术**：深入 `uam/nv50_ir` 破解五大 GPR 膨胀软肋（无环 `switch` 展平 `>64 GPR` **-57%..-94%**、剥 `invariant`、4-tap 增量累加、`PS_EarlyZ`/`PS_DepthAlpha` 源码）、**按通道智能 `TiledCache`、30 Hz 曝光/后视镜、切死深度等七大帧图手术** |
| [11-opt-scene-lod-shadows-quality.md](#chapter-11) | **场景裁剪、阴影反射与画质预设**：离屏目标协同缩容、草丛去阴影（`-44%`）、立方体 Face-0 排序复用、**`fh1_switch_scene_cull.cpp` 差异化次级 LOD 与零 `sqrtf` 立体角剔除完整源码**、9 项 EGO XML 覆盖与 4 大项目预设矩阵 |
| [12-opt-memory-io-loading-slimming.md](#chapter-12) | **3.2 GiB 内存治理、SD I/O 与包体瘦身**：8 项目 Arena 全景表、异步日志（`27.1→0.013 ms`）、3 级 `stat` 缓存、45-tick 合并刷盘、`ACRP` 小文件归并、冷启可见首帧五段提速、`.rela.dyn` 外置与 **NCA LZ4 跨文件块去重瘦身** |
| [23-opt-vram-slab-allocator-textures-and-streaming.md](#chapter-23) | **显存池、压缩纹理与零卡顿流送**：**三池物理隔离 `Deko3dSlabPool` 生产源码**（帧内禁回绕+溢出链+Fence 延迟合并回收）、**`BC1..BC7` & `ASTC 4×4..8×8` 位宽选型表**、`DkTileSize_OneGob`、2-Way L1 纹理缓存、三重守卫 `max_tex_size` 与分帧配额流送 |
| [24-opt-frame-pacing-input-latency-upscaling-and-hud.md](#chapter-24) | **帧节奏、最低延迟、ROP FSR 1.0 与实时调优 HUD**：Vblank 阶梯量化定律、`in_flight=2 + swapchain=4`、**呈现前微秒级零延迟起搏器源码**、**纯 ROP 片元版 FSR 1.0（活跃边界钳位 + `EASU_DIRECT` + 3D/2D 分流）**与机内 `L+R+Minus` 11 项实时中文调优菜单 |
| [13-opt-profiling-and-anti-patterns.md](#chapter-13) | **剖析工具、APM 钩子与 75+ 伪优化百科**：4 层 PC/栈剖析器、`DkCounter_Timestamp`、Hitch 认证协议、`OnSwitchAppletHook` 源码、**ABBA/BAAB 科学实验标准书**与 **75+ 项被实测证伪/回退的“伪优化”完整档案** |
| [25-opt-genre-playbooks-and-end-to-end-60fps-audit.md](#chapter-25) | **全引擎/全品类通用处方与 60 项终审表**：覆盖 **`deko3d`/SDL3、OpenGL/Mesa、Vulkan/NVK、Unity IL2CPP / Unreal / Godot / 脚本 VM** 四大技术栈与 5 大游戏品类定制路线图、从 15→60 FPS 十步总流程及 **《60 项终极性能工程审计评分表》** |

#### 双核通用枢纽群：决策教程、行级代码范式与项目工程总宪章（共 3 册）
| 文档 | 核心内容与何时加载 |
| --- | --- |
| [17-decision-playbook-and-bottleneck-recommendations.md](#chapter-17) | **新项目选型与六大瓶颈对症决策教程**：10 类项目画像一站式全栈推荐表、**CPU / GPU / EMC 内存带宽 / RAM 容量 / SD IO / 固定物理六大瓶颈专项处方**、着色器 4 选 1 与后端 5 选 1 决策树 |
| [18-code-idioms-and-implementation-tutorials.md](#chapter-18) | **代码行级范式与子系统手把手实现**：**20 条 Switch 行级代码范式（`❌ vs ✅`）**、**6 大底层子系统实现**（多视图 `CodeAliasSlab`、零 TLS 三级分发、20 Hz 抖动无死锁采样器、Applet 生命周期、共享字库与 HLS 硬解回退）与 **5 堂 Before→After 性能优化改造课** |
| [19-project-governance-and-engineering-rules.md](#chapter-19) | **Switch 项目工程总宪章**：资产与环境隔离 8 条底线、**事实五态标签与五级验收金字塔**（禁把未知写 `0`、诚实标 `NOT_RUN_ON_DEVICE`）、门禁冻结律 / 阴性对照 / 只杀自有 PID / 多 Agent 写隔离与 8 项必填交接报告 |

---

### 八、新项目移植与 60 FPS 优化双轨验收清单 & 最小踩坑案例 Schema

#### 轨 A：移植与发包最小闭环验收清单
- [ ] **身份与隔离**：原版资产只读 SHA-256 锁定；程序嵌入 GNU Build ID、源码/渲染/物理指纹与活动数据路径。
- [ ] **构建与二进制**：compile+link 双端 `-fPIE`；`readelf -dW` 0 `DT_TEXTREL`、0 `DT_RELR`；`nm -u` UNDEF=0；强覆盖符号为 `T`；用 `switch-tools` `elf2nso` 并 LZ4 解压回读。
- [ ] **启动与权限**：拒绝 Library Applet 模式；`__nx_heap_size = 0`；独立 NSP 若需早期回环自取 `KProcess` 已在强符号 `__appInit()` 内抢先完成并归还会话（`SessionCountMax=1`）且 `main.npdm[0x14]=0x1000000`；NPDM Title ID 含 `0x8000`、`address_space_type: 3`、`permissions = 0x200000`、`npdmtool` 差分全过。
- [ ] **NACP、NCA LZ4 与打包**：成品读回 `0x3035 == 0`、`0x3034 == 0`、`0x3027 == 0`、`0x3070` 正确、图标 256×256 Baseline JPEG ≤100 KiB、CNMT 尾部 SHA-256 有效；>4 GiB 采用 Base + DLC 多 NSP 且均 `< 3.85 GiB`；启用 **HOS 12.0+ NCA LZ4 (`hbptool`/`hacBrewPackLZ` `--separatedlc --level 9`)** 后经 `keptcheck`/`--verify` 回读（不用 `hactool`！），标明 `HOS >= 12.0.0` 且知晓 Eden v0.2.1 不支持压缩层。
- [ ] **运行与恢复闭环**：可见首帧 → 菜单 → 最小核心场景 → 连续音频 → 手柄/GC 扳机/触控/断连重连 → 12 代原子存档 → HOME/Sleep/Dock 恢复 → 干净退出（`appletUnlockExit` 在 `main()` 返回前）→ 重进读档。

#### 轨 B：30 / 40 / 60 FPS 性能优化终极签收清单（详表见第 25 章 60 项评分卡）
- [ ] **频率与测量基线**：官方 APM `0x92220007`（掌机 `460.8 MHz`）/ `0x00020004`（底座 `768 MHz`）实测读回生效且休眠/HOME 返回重下发；渲染期 `0` `FastLoad` 残留；已完成暂停/降分/EMC 三板斧定性与 A/A 负控测定。
- [ ] **CPU 与 3 核调度**：冷慢路径 `noinline` 保 48 KiB L1I，热数据 SoA 化与窄键间接排序，硬件 `__crc32cd`/NEON 算子就位；Core 0/1/2 角色绑定 `[0x20..0x32]`，无 `Sleep(0)` 空转，高频同步采用 Dekker 守卫 Horizon Futex，物理具 `48 ms` 追赶上限与后台碰撞预取。
- [ ] **GPU 着色器与录制**：剥离 FS `invariant`、展平无环 `switch`、拆出 `PS_EarlyZ`（`KILLS_PIXELS==0`）与 `PS_DepthAlpha`，核心材质进入 `≤32/64 GPR`；单 Draw CPU 录制 `≤ 2.5 µs`；坚持 `0x8e4` 内联 UBO（`direct_ubo=0`）与 64B NEON WC 哨兵 + `dsb st`（零 WC 读取）。
- [ ] **帧图带宽与显存流送**：HDR 用 `RG11B10_Float` + `HwCompression`（LDR `RGB10A2` 关压缩）；按通道智能开启 `TiledCache`（阴影与单 Quad 0 Flush）；切除死深度/死速度/死辉光并启用 30 Hz 曝光与后视镜；总 RAM 硬预算 `≤ 3.10 GiB`（留 `≥96 MiB`），三池 `Deko3dSlabPool` 帧内零回绕，贴图全 `BCn/ASTC` + `OneGob`，游玩期主线程 **0 同步磁盘 I/O**。
- [ ] **帧节奏与真机证据**：`in_flight=2 + swapchain=4` + 呈现前微秒级起搏器（`16.60/24.95/33.25 ms`）；3D 降分/FSR 1.0 与原生 720p 视频/HUD 解耦无拉丝；关闭剖析器通过 20 分钟热稳态交错 ABBA 跑分与同机位截图对比，未上真机项如实标 **`NOT_RUN_ON_DEVICE`**。

#### 最小案例数据库 Schema（沿用 `docs/porting-case-ledger.md`）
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


---

<a id="chapter-01"></a>

## 第 1 章：01 · 六大 Switch 移植路线与架构深度剖析

## 01 · 六大 Switch 移植路线与架构深度剖析

本文完整阐述 各移植工作区 全部已落地项目所采用的六大 Nintendo Switch 移植路线、模块分层原则、生命周期契约、二进制加载与重定位机制、运行时 Hook 模式、静态重编译与动态翻译关键细节，以及 Android / PS Vita / 3DS 等跨平台参考工程留下的通用规律。

---

### 路线总览对比表

| 维度 | 路线 1：洁净室重写 | 路线 2：开源引擎移植 | 路线 3：Android ARM64 重托管 | 路线 4：x86 PE 静态重编译 | 路线 5：PPC XEX 静态重编译 | 路线 6：Linux i386 动态翻译 |
| --- | --- | --- | --- | --- | --- | --- |
| **代表项目** | `AC-SWITCH`、`LaTale-Switch` | `dust2-switch`、`ani-switch` | `RealRacing3-switch` | `DIRT2`、`dirt2-switch` | `FH1_SWITCH`（`pinyon-shift`） | `WANGAN_SWITCH_STARTER` |
| **源码需求** | 无（仅逆向资源格式） | 有（完整跨平台源码） | 无（ARM64 `.so`） | 无（x86-32 `.exe`） | 无（Xbox 360 `.xex`） | 无（Linux `EM_386` ELF） |
| **CPU 转换** | 原生 AArch64 C++17 | 原生 AArch64 C/C++ | **同构直跑**（零翻译） | Zydis Lifter → C → AArch64 | ReXGlue Lifter → C++ → AArch64 | 自定义解释器 + Box64 v0.4.4 DynaRec |
| **端序差异** | 小端 | 小端 | 小端 | 小端 | **大端 → 小端** | 小端 |
| **图形翻译** | 原生 `deko3d` / 软光栅直出 | Mesa 桌面 GL / EGL / GLFW | `--wrap` GLES2 → Mesa | DX11→DXVK→NVK 或 D3D9→`deko3d` | Xenos 微码 → SPIR-V → `uam` `.dksh` | Cg→GLSL + 补丁 Mesa + owned VDFB |
| **最大工程难点** | 物理/画质与原版一致性 | 静态 `dlopen`、newlib 兼容 | 内存权限合并、`TPIDR_EL0`、Bionic ABI | Smart-TSO、纯 SSA、动态 VB、34 Hook | 4.5G 5 视图、NEON 异常、多模块去重 | `%gs` TLS、x87、JIT 10 对象限制、JVS |
| **实机/目标水平** | AC 28.32 FPS；LaTale 60.00 | Xash3D/ani v33 稳运行 | v0.27.2–0.43.5 实机可玩 | Eden 8 车 45.5/54.9 FPS | Ryujinx 59.5–60.1；实机 48/60 | 5×NSP 打包、Box64 DynaRec 就绪 |

---

### 路线 1：洁净室原生引擎重写 + 离线资产管线

适用场景：闭源老游戏没有可用源码，同时原程序强绑定 x86-64 / 闭源反作弊保护模块 / 老旧专有中间件（如 Miles `mss32.dll`、旧版 D3D9、FMOD），无法简单静态重编译或重托管，但资产格式可通过洁净室分析解析。该路线前期开发量最大，但**运行效率、内存控制、MOD 生态和长期维护性最好**。

#### 1.1 `AC-SWITCH`（3D 拟真赛车模拟原生 C++17 引擎）
- **模块分层设计**（`CMakeLists.txt`、`runtime/CMakeLists.txt`）：
  - 核心静态库清晰解耦为 `acs_core`、`acs_physics`（public 链接 `acs_core` + `acs_acdata`）、`acs_acdata`、`acs_kn5`（链接 `acs_core`）、`acs_renderer`、`acs_audio`（PC 附加 `acs_audio_winmm`）、`acs_net`、`acs_native_mod_import`、`acs_switch_renderer`。
  - 统一把 `${CMAKE_SOURCE_DIR}` 作为 include 根目录，全部采用 `#include "runtime/core/xxx.hpp"` 写法，避免子目录相对路径混乱。
  - 注意：`runtime/core/game_flow.hpp` 为 header-only（1,132+ 行），仓库内不存在 `game_flow.cpp` 或 `runtime/core/CMakeLists.txt`（核心源文件集中声明在 `runtime/CMakeLists.txt`）。
- **宿主与目标双态架构**：
  - 宿主（Windows MinGW/Linux）构建时不定义 `ACS_SWITCH_HAS_DEKO3D`，编译出 CPU 绘制命令录制桩，用于零硬件回归测试；同时产出 `acs_pc_launcher`（WGL 3.3 Core）及全套离线资产烘焙/校验可执行程序（`acs_cook_track`、`acs_cook_source_track_lod`、`acs_cook_car_textures`）。
  - 交叉构建启用 `ACS_SWITCH_BUILD_NRO=ON` 与真实 `deko3d` 硬件后端，保证同一套游戏逻辑、物理、赛制与 UI 代码同时服务宿主单测和 Switch 真机。
- **生产内容规模与外部目录**：
  - 完整 Switch 发布包含 **218 个车辆目录**（213 可选车 + 4 个 `TRAFFIC_ONLY=1` 交通车模型 + 1 个不完整的 GR86 静态展厅目录）、**100 个赛道布局**、**10 种游戏模式**（`Race`, `Practice`, `Qualifying`, `TimeTrial`, `TimeAttack`, `Drift`, `Drag`, `Weekend`, `Career`, `SpecialEvent`）、379 个原版赛事 / 29 系列（176 生涯 + 203 特殊 + 469 阶段记录）。
  - 未压缩 SD 数据规模达 ~59.6–64 GiB（21,327–24,241 个文件，经 `ACRP` 小文件归并后大幅降至 ~6,294 项）。外部数据根固定为 `sdmc:/switch/Assetto Corsa/`，存档固定为 `sdmc:/switch/ac_switch_saves/`。

#### 1.2 `LaTale-Switch`（2D MMORPG 洁净室三层确定性架构，`Ver. 1.24.0`）
`LaTale-Switch` 展示了一个极其严谨的洁净室工程范本，把“确定性逻辑”“可移植运行时”“平台适配”用**静态依赖门禁**彻底锁死：
1. **`lt_worldcore`（纯确定性玩法核心，C++17）**：严禁出现任何文件 I/O、墙钟读取、线程、socket 或平台头文件。该约束不是靠口头约定，而是由 `tools/check_core_dependencies/check.py` 扫描 `compile_commands.json` 静态强制检查，49 个翻译单元 / 108 个文件持续保持 **0 违规**。
   - **收益**：可以直接在 PC 宿主跑无头确定性回放工具 `lt_worldcore_runner`，并用 `tools/compare_worldcore_runs/compare.py` 逐 tick、逐事件 ID、逐 actor/target/value/tag 做精确比对（浮点坐标容差显式锁为 `1e-3`），并配备 seed 偏移和 tick 偏移的反证负控测试，确保重放不是假绿。
2. **`lt_core`（可移植运行时）**：集中放置 `src/core/log.cpp`、`src/platform/{file_system,frame_timing}.cpp`、`src/save/`、`src/persistence/`（多代存储、协调器、故障注入、恢复、迁移链）、`src/client/`（`AppShell`, `GameSession`, `GameplayPresenter`, `AutoSavePolicy`, `StartupFlow`, `TouchControls`, `ActionRouter`, `ScreenNavigator`）、`src/render/`（`DrawList`, `Canvas`, `CompactRaster`, `Viewport`, `TtfFont`）、`src/assets/`（自研零依赖 `inflate` + `png`、内嵌启动图 `splash_logo.png`）与 `src/audio/`（`Mixer`, `AudioDirector`, `SoundEffects`, `Mp3Stream`）。
3. **`src/platform/switch/`（最薄平台壳）**：仅保留 `main_switch.cpp`、`bgm_output.cpp`、`net_transport_switch.cpp`（LDN + BSD UDP）、`screen_surface.cpp`、`vibration_output.cpp`、`controller_state.cpp`、`applet_events.cpp`、`framebuffer_layout.cpp`、`local_content.cpp` 等极薄接口。
- **法律洁净室边界**（`docs/SOURCE_REVIEW.md`）：严禁复制或链接含有商业反作弊绕过代码与闭源音频二进制的上游泄露/非标客户端仓（如 `zdg-kinlon/LaTaleClient`，强依赖 VS2005/x86/D3D9/Miles `mss32.dll`/MSXML4）；公开格式分析工具（`mago960806/latale-tools`、GPL-3.0 的 `winterver/LaTale_SPF_Viewer`）只用于交叉验证文件格式规格并全部独立重写。
- **内容指纹跨波次稳定**：锁定 `resource_id=78cee1b095d56610712cacf991e2dfcda066279d1f6e259e2f19936a4d846e30`，使 Wave 1–24 每次增量更新（如 20.32 MB / 74 文件）都无需玩家重新拷贝 7.04 GB 全量资源（42,969 文件），且完美兼容 v1–v20 历史存档。

---

### 路线 2：开源引擎 / 原生应用移植

适用场景：目标项目或同类开源引擎已经支持 Linux / SDL2 / OpenGL / GLFW 等跨平台层，只需要补齐 Horizon OS 平台契约。

#### 2.1 `dust2-switch`（Xash3D-Switch / Xash3D-FWGS）
- **最大障碍：Horizon OS 自制环境没有标准 POSIX `dlopen`/`dlsym`**。GoldSrc / Xash3D 引擎原本在运行时动态加载 `client.so`、`server.so` 和 `mainui.so`。
- **静态符号注册表解决方案**（`engine/platform/switch/dll_switch.c` + `Makefile.switch`）：
  - 在 `Makefile.switch` 开启 `-D__SWITCH__ -DSINGLE_BINARY -DXASH_NO_ASYNC_NS_RESOLVE -DXASH_INTERNAL_GAMELIBS -DXASH_ALLOW_SAVERESTORE_OFFSETS`，把全部游戏库静态链接进唯一 NRO：
    `LIBS := -lmpg123 -lEGL -lglapi -ldrm_nouveau -lmainui -lclient -lserver -lSDL2 -lnx -lm -lstdc++`
  - 链接器加 `-Wl,--allow-multiple-definition` 处理多个 GoldSrc 静态模块之间的符号重叠。
  - 在 `dll_switch.c` 中用内存链表 `dll_t` 伪实现 `dlopen`/`dlsym`/`dlclose`/`dlerror`/`dladdr`；启动时由各静态模块调用 `dll_register(const char *name, dllexport_t *exports)` 登记 `{函数名, 函数指针}` 导出表。
- **渲染器选型经验**（`ports/RENDERERS.md` + `vid_switch.c`）：移动端常用的 GL→GLES 翻译器（`NanoGL` GLES1、`gl-wes-v2` GLES2、`regal`）在 Switch 上完全没有必要！Switch 的 Mesa Nouveau 直接提供**原生桌面 OpenGL Compatibility Profile**：
  - `eglBindAPI(EGL_OPENGL_API)` + `EGL_OPENGL_BIT` + `EGL_CONTEXT_OPENGL_COMPATIBILITY_PROFILE_BIT` + `gladLoadGL()` + `setenv("MESA_NO_ERROR", "1", 1)`。
- **动态掌机/底座分辨率**：初始化调一次 `nwindowSetDimensions(win, 1920, 1080)`，每帧轮询 `appletGetOperationMode()` 后只调 `nwindowSetCrop(win, 0, 0, 1920/1280, 1080/720)` + `SCR_VidInit()`，**完全无需重建 EGL 上下文**。

#### 2.2 `ani-switch` 与 `reference/wiliwili`（成熟原生栈复用）
- 直接复用 `reference/wiliwili`（`wiliwili 1.6.0`, commit `88e5876bea9502d06f46a8656e3530684d3aaf7d`）验证过的 Switch 组件：`borealis`（XITRIX fork v2.1.0+）、`cpr 1.10.5`（内置 `curl 8.4.0` + `mbedTLS 2.28.10`）、`lunasvg`、`OpenCC`、`QR-Code-generator`、`pystring`、`mongoose 7.7`、`switch-ffmpeg 7.1-5`（averne NVDEC fork）、`switch-libmpv 0.39.0-4`、`switch-libass 0.17.3`、`switch-dav1d`、`switch-glfw`。
- 剔除不兼容组件：禁用 `libpdr`，原因是其包含的 `mongoose.h` 在 `__linux__` 宏误泄漏进 C++ 时会拉取 Horizon 不存在的 `<sys/epoll.h>`。
- 经验提醒：即使复用成熟开源仓，也要严格回归实机退出序列（v28.1 `appletUnlockExit` 蓝灯卡死）、`sdmc:` 文件系统行为（SQLite `EIO`）以及模拟器兼容差异（Eden `stdout` IPC 死锁）。

---

### 路线 3：Android ARM64 `.so` 原生重托管（`RealRacing3-switch`）

目标：在无源码前提下，把 EA *Real Racing 3* Android 14.0.1 `arm64-v8a` APK 的原生库直接装进 Switch Horizon 进程执行（项目早期在 `PORTING.md` 中明确否决了切换 Switchroot Android 系统的方案）。

#### 3.1 四 DSO 闭包、重定位统计与严格生命周期（`multi_dso_linker.cpp`）
早期 v10 原型尝试加载 7 个 DSO，后期移除 ARCore（`libarcore_sdk_c.so`、`libarcore_sdk_jni.so`，19 个导入）与 `libfuelmetrics.so`（改用显式“不支持”宿主桩），精简为 **4 个核心 DSO（总映射 `35,999,744 B`）**：
1. `libc++_shared.so`（`1,014,704 B`，1 个 ctor，2 个 dtor）
2. `libNimble.so`（0 个 ctor，2 个 dtor）
3. `libfmodex.so`（`1,274,928 B`，2 个 ctor，1 个 dtor — 仍加载以满足引用闭包，但其 52 个 C++ API 符号由 `fmod_shim.cpp` 全量拦截替代，除非显式传 `fmod=real`）
4. `libRealRacing3.so`（`33,110,472 B`，SHA-256 `57edb6314fb1f739...`，181 个 ctor，2 个 dtor；`.text` `[0x988000, 0x1e17af0)`，首段 RX `PT_LOAD` `0x0..0x1e19ae0`，虚表起于 `0x1e1aae0`）

**实测重定位全貌**：`158,445` 次写入与校验全过——包含 `145,752` 个 `R_AARCH64_RELATIVE`、`3,026` 个内部引用、`731` 个宿主解析、`8,899` 个跨 DSO 绑定、`37` 个弱符号、`0` 强符号缺失、`0` 非法重定位、`0` `PT_TLS`、`11/11` 页合并权限区间。

**必须严守的启动与卸载顺序**：
1. 依赖库构造函数：`libc++` → `Nimble` → `FMOD`（共 3 个）
2. `JNI_OnLoad`（返回 `0x00010006`，缓存 `JavaVM*`）
3. 主游戏 `libRealRacing3.so` 的 181 个构造函数
4. Android Activity/View 生命周期回调：`onCreateJNI`（分配 `0x540` 字节 Activity 对象）→ `onStartJNI` → `onResumeJNI` → `onViewCreatedJNI` / `onViewChangedJNI` / `onViewRenderJNI` 主循环
5. 退出时严格逆序：`guestCxaFinalize` → `unloadLinkElfSet`（完成 `4/4` `svcUnmapProcessCodeMemory`）→ 释放 backing 与虚拟地址预留，防止 hbmenu 报 `0xD401`。

#### 3.2 四种在 Horizon W^X 内存模型下绝对安全的运行时 Hook 模式
1. **Pre-Seal 静态指令词补丁**（`applyMainGamePreSealPatches`, `multi_dso_linker.cpp:2487`）：
   - 利用“重定位完成之后、`armDCacheFlush` + `svcMapProcessCodeMemory`/`svcCreateCodeMemory` 将页面密封成 RX 之前”这一黄金窗口，直接在可写的 `image.data()` 中核对原始 32-bit 机器码再改写。完全不需要申请额外的 RWX 页！
   - 真实用例：`EventLeaderboardScreen::OnLeaderboardReceived`（`0xDA2A68`：原 `0x360000A0` `tbz w0,#0` → 改 `0xD503201F` `nop`），防止离线空 Cloudcell 响应抹掉本地计时赛最佳圈速；`EventSaveData::UpdateBest`（`0x9B9ECC`: `0x3100051F` `cmn w8,#1` → `0x7100011F` `cmp w8,#0`；`0x9B9ED0`: `0x54000080` `b.eq` → `0x5400008D` `b.le`），自动修复零值最佳圈速。
2. **C++ 虚表克隆与槽位原子替换**（`player_name_patch.cpp` + `guest_jump_asm.s`）：
   - **零 `.text` 写入！** 克隆目标对象的完整虚表（如 `MemberManager` 虚表 `[-16..+104]`，必须连同 `offset_to_top` 和 `typeinfo*` 一并拷贝），将 slot 6 替换成汇编蹦床 `rr3MemberGetNameTrampoline`（保护 `x0` 和 AAPCS64 结构体间接返回寄存器 `x8`，先调 `rr3TryFillCustomMemberName(x8)`，若未定制则 `br x9` 无损尾跳原实现），再用 `__ATOMIC_RELEASE` 原子替换对象的 `vptr`。
3. **无 `.text` 补丁的调用者帧指针捕获**（`guest_frame_probe_stub.s`, `guest_teardown_repair.cpp`）：
   - 通过手写汇编桩 `guestViewTracedMemcpy` 拦截 `memcpy@plt`（在任何序言破坏 `x29` 之前读取调用者 `x29`/`x30`）。
   - 在 `androidLogVPrint` 内沿 `x29` 链回溯定位 `CC_Helpers::Manager` 活动栈帧，将未构造的 `std::vector` 头 `[M-0x48, M-0x40, M-0x38]` 清零，诱导 guest 自己走 `0xcd2aa4 cbz x20, #0xcd2b0c` 空容器退出分支，干净化解析构死循环。
4. **`svcQueryMemory` 逐跳守卫的安全解引用规则**：
   - 任何读取 guest 堆指针链的操作，**先**做整数范围合理性检查 `0x10000 <= addr < 0x0000800000000000`（否则拿野整数调 Eden `svcQueryMemory` 会直接把模拟器内核服务打崩！），**再**对指针链的每一跳调用 `svcQueryMemory` 验证非 `Unmapped`/`Reserved` 且有 `Perm_R`/`Perm_Rw`。
   - **实机非对称地址空间血泪教训**：在 Switch 实机上，guest 堆地址可能位于主镜像基址**上方 +259 GiB** 处，而 Eden 上仅 +122 MB！早期采用 `±4 GiB` 对称窗口过滤指针，把实机合法堆对象全部误拒导致崩溃；最终放宽为 `[-4 GiB, +512 GiB)`。

#### 3.3 逆向工具链与离线数据桩经验
- **联合工具**：JADX 1.5.6（15,955 类 / 24,649 Java 文件 / 45 个 `com.firemint` 文件）、Ghidra 12.1.3（77/77 JNI 函数 / 168/168 调用树）、自研字级 AArch64 解码器 `tools/guest-analysis/guestfde.py`（踩坑：Capstone 线性扫描 21 MB `.text` 会因内嵌数据失步；字面偏移搜索会漏掉拆分立即数，例如 `mov w8,#0x508; movk w8,#1,lsl#16; add x21,x0,w8; str x20,[x21,#0x10]` 实际访问 `+0x10518`）。
- **零字节占位文件陷阱**（`RR3_TOUCH_STUBS=0`）：为省事创建 0 字节 `doc/ccsn.bin` 会触发 `FMCryptFile` 疯狂报错 `"File ended, its corrupt!"`（3,306 次）；干脆不建占位文件，让 guest 走干净的 `ENOENT` 分支反而一切正常。
- **内置 QA / 作弊动作表**：`0x1E78B70` 处有 317 项函数表（步长 `0x10`），`.bss` `0x1F9D6D8` 为名称表（步长 `0x18`），owner 链 `*(0x1FB2688)->+0x17F8->+0x420`，可直接调用 `Soaks|QUEUE SOAK:RACE LOOP` 等压力测试。`.depot` 加密为 ChaCha20-256 + 96-bit nonce（`"expand 32-byte k"` 在 `0x1B567A0`）。

---

### 路线 4：Windows x86 PE 静态重编译（`DIRT2` / `dirt2-switch`）

项目演进史：**Phase 0**（自研 C++ 8 模块原生重写 + 离线 `.d2tr/.d2cr/.d2lc/.d2au` 烘焙，见 `dust2-switch/audit/DIRT2-Switch-工程盘点报告.md`）→ **Phase 1**（`dirt2-switch` 基于 `XITRIX/Dirt-2-Recomp @ 188336d` 打通 Windows/MSYS2/NVK 构建并验证 Gate 2）→ **Phase 2**（`DIRT2/recomp` v1.5.0 融合 DX11→DXVK→NVK 主后端 + D3D9→`deko3d` 备后端 + Waves 1–5 极限优化 + FAT32 3×NSP + Switch 2 次世代原生后端）。

#### 4.1 Zydis Lifter 管线、SHA-256 硬锁定与 Unicorn 差分验证
- **Host Lifter 构建与 Lift 命令**（`DIRT2/scripts/01_build_and_lift.sh`）：
  ```bash
  cmake -S . -B build/host-win -G Ninja -DCMAKE_BUILD_TYPE=Release -DDIRT2_TOOLS_ONLY=ON
  recomp.exe lift "<exe>" --out generated \
    --entries tools/recomp/config/entries.txt \
    --hooks tools/recomp/config/hooks.txt --include-dead
  ```
- **必加 `--include-dead`**：运行期报 `unknown target` 的地址，几乎全部是通过函数指针/虚表间接跳到的间隙扫描（gap scan）函数。
- **EXE 版本 SHA-256 强绑定**：`lifter.cpp` 将被 Lift 的 EXE SHA-256 固化到 `generated/src/image_info.c`，`loader.cpp:22-31` 启动强校验，不匹配直接拒跑：
  - 上游 Steam v1.1 版（`<other-build-sha256>`，含附加保护节）：160,840 函数 / 5,401,170 指令 / 537 C 文件 / 99.89% `.text` 覆盖。
  - 本地非 Steam 版（`<target-exe-sha256>`，22,983,984 B，无商业加壳节）：62.8 s Lift 出 **538 C 文件 / 688 MB / 160,330 函数（含 91,460 dead code）/ 852,369 基本块 / 4,418,478 唯一指令 / 786 跳转表 / 520 导入 / 313,745 重定位 / 91.48% `.text` 覆盖**。
  - **可移植教训**：`switch_resolution_source.py` 原先写死 Steam 版 guest VA `0x00EC879B` 改最小高度 `480→360`，本地版实位于 `0x011A8C9B`；修复为扫描生成 C 自动定位，命中 0 或 >1 次即 fail-closed 报错。
- **Lifter 正确性差分测试**：`tests/lifter` 将 `FnLifter` 与 **Unicorn 2.1.1 (`UC_MODE_32`)** 对拍 **1,346 用例 × 256 随机状态**，精准捕获零计数移位标志保留、16-bit `shld`/`shrd`、有符号 16-bit `bt*` 偏移、`fprem`/`fprem1` C0/C3/C1 位、`push imm8` 宽度掩码；明确接受两项良性差异（x87 按 53-bit `double` 建模匹配 MSVC PCW、ARM 与 x86 默认 NaN 符号位相反故规范化）。

#### 4.2 Guest 上下文、SEH、Win32/COM/中间件垫片与 Switch 2
- **平坦栈与 SEH**：`struct X86` 保存 GPR、`eflags`（算术标志位为局部 C 变量并与 `jcc`/`setcc`/`cmovcc` 融合，仅 `pushfd`/`lahf`/28 个 live-in 函数溢出）、`st[8]`、`xmm[8]`、`void* host`、`void* icache`；guest 栈驻留在 guest 内存中，因此在任何跳转目标拆分函数并尾跳都严格语义安全。1,990 个装 `fs:[0]` 的 SEH 函数生成 `setjmp` 落点，`RaiseException` **不可标 `noreturn`**（MSVC `SetThreadName` 抛异常后会继续运行）。
- **关键 Win32 / 中间件垫片**：
  - `kernel32`：186 导入 + 动态 CRT（`Fls*`, `EncodePointer`）、每等待者独立 CV、无锁 CS 查找、同步重叠 `pread`/`pwrite` VFS；**CS 复用防死锁规则**：回收槽位或同地址重调 `InitializeCriticalSection` 必分配**全新**原生互斥量，绝不可复用旧 mutex 泄漏陈旧 owner TID！
  - `xlive` (GFWL)：全部 134 个序号离线化；Switch 软键盘**必须切到 SDL 主线程弹出**（因 `pthread_detach` 返 `ENOSYS=88`）。
  - 旧版启动握手与多媒体层：兼容原程序启动期共享内存映射检查；`binkw32` 视频解码走 FFmpeg 7.1.1；音频走 `OpenAL Soft 1.25.2`（SDL3 后端）+ `libvorbisfile`。
- **Switch 2 (`libnextgen` / `NextGenVK`) 差异提示**：Cortex-A78C，启动请求 1.7 GHz CPU，`GetInfo CoreMask = 0x3F`（6 可用核，勿误查启动线程 affinity=1）；上游发布包 `Dirt2.nro`（163 MB）是 **Switch 2 专版**，Switch 1 无法运行！
- *（全部 Wave 1–5 CPU/NEON/Smart-TSO/ThinLTO/3 级派发/34 Hook 优化细节见 [09-opt-cpu-recomp-jit-physics.md](#chapter-09)。）*

---

### 路线 5：Xbox 360 PPC XEX 静态重编译（`FH1_SWITCH` / `pinyon-shift` v0.9.5）

- **3 个 XEX2 模块必须全部 Lift 并静态串联**（来自 8.74 GB USA/EU 零售 ISO，Title ID `4D5309C9`，2,414 文件）：
  1. `default.xex`（`20,856,832 B`，镜像 `0x82000000..0x83620000`，代码 `0x823E0000..0x831EF59C`）→ **66 个 C++ TUs**（v0.9.5 4 MiB 分块生成；早期 v0.10.0 为 233–478 TUs）
  2. `SpeechFacade_default.xex`（`2,138,112 B`，`0x89000000..0x89240000`）→ **10 个 C++ TUs**（31,749 函数）
  3. `XMediaFacade_default.xex`（`2,662,400 B`，`0x88000000..0x882B0000`）→ **13 个 C++ TUs**（19,186 函数）
- **大端 PPC → 小端 AArch64 与静态插件**：
  - `compat_include/endian.h` 桥接 `<machine/endian.h>`；手写原生覆盖统一使用 `std::byteswap()` + `std::bit_cast<float>()`；VMX128 走 `SIMDe`；重编译 TU 强制 **`-ffp-contract=off -fno-strict-aliasing -fno-char8_t`** 保精确 Xenon 浮点语义。
  - `REX_PLATFORM_SWITCH` 下 `LoadGpuPlugin()` 直接调用静态链接的 `rex_gpu_abi_version()` / `rex_gpu_create()`，跳过 `dlopen("rexgpu-*.so")`。
  - 15+ 个手写 ARM64 强符号覆盖（`crt_math pow`, `lzx_decoder`, `title_waits`, `loading_screen`, `voice_chat`, `retire_code`, `fmod_stereo`, `fmod_dsp` ParamEQ, `fmod_reverb`, `fmod_output`, `car_physics`, `ui_update`）外加 Switch 专属 `fh1_switch_audio_update.cpp` 和 `fh1_switch_scene_cull.cpp`。
  - 副模块静态链接防符号冲突的 `objcopy --localize-symbols` 完整脚本见 [02-toolchain-cmake-linker-tricks.md](#chapter-02)。

---

### 路线 6：街机 Linux i386 动态翻译 & Box64 v0.4.4 ARM64 DynaRec（`WANGAN_SWITCH_STARTER`）

目标二进制：`WMN5r`（WMMT5DX+ Linux ES1 `W5P Rev. 2.20.02`，`gameCd=W5X2`，ELF32 LSB `EM_386` `ET_EXEC` 非 PIE，`65,442,224 B`，SHA-256 `cd2c6011934c5cc85932c82bcf5d170a882cee568a3a227a847cc408f0ed1537`，`_start=0x08057f90`，`main=0x0805a290`，`PT_GNU_STACK=RWE`，`PT_TLS` 全零 `.tbss` `0x70`，16 直接 `DT_NEEDED` / 24 模块全闭包，完整资产 51,251 文件 / 13.4 GiB）。

#### 6.1 ELF32 多模块加载、IFUNC、RELRO 与地址空间分配（`M2-01` / `M3-05` / `M3-06`）
- **零内联 syscall**：`WMN5r` 主程序内 `int $0x80`=0、`sysenter`=0、`rdtsc`=0；系统调用全来自 `ld-linux.so.2`（56 处内联）与 `libc.so.6`（476 处 `call *%gs:0x10` + 6 处内联）。主程序仅 1 处 `syscall@plt`（`gettid=224`）。
- **重定位全量解析**：主程序含 828 `R_386_JMP_SLOT` + 71 `R_386_COPY` + 1 `R_386_GLOB_DAT`；24 模块全闭包含 **36,767 重定位 + 1,160 `DT_RELR`**（`ld-linux` 11 + `libc` 1,137）。忽略未知 tag 会静默丢失全部 `DT_RELR`！
- **五个常见 ELF32 加载器陷阱**：
  1. **`SHN_UNDEF` 带非零 `st_value`**：指向 PLT 桩，必须严格当导入；
  2. **`--max-depth 0`**：`--max-depth 1` 会漏 `libxcb`/`libGLdispatch`/`libGLX` 造成假未解析符号；
  3. **符号版本不透明字符串与 glibc ≥2.34 合并**：`libCg`/`libCgGL` 版本名为 `"VERSION"` 而非 `GLIBC_*`；`libpthread`/`libdl` 符号迁入 `libc` 后 `vn_file` 仅作偏好提示（160 处重定向）；
  4. **`R_386_COPY` 跳过自身作用域**向提供方拷贝；**绝不允许 `guest_base == 0`**（撞 `NULL`=未映射哨兵）；
  5. **IFUNC 必须早于 RELRO 执行，且 RELRO 须逐页判断**：24 模块共 175 个 IFUNC（40 个解析器，`libc` 缓存解析器**合法返回 NULL**），使用 `0xF0000000` 64 KiB 私有栈在加载期执行；边界页若与非 RELRO `.data` 共享则保留 `PROT_WRITE` 并报 `WARN (prot_degraded=1)`。
- **地址空间布局**：`ET_EXEC` 主程序固定 `0x08048000`；`ET_DYN` 共享库 bump 分配在 `[0x10000000, 0x3F000000)`；`ld.so` 在 `0x40000000`；运行时 `mmap2` 池在 `[0x60000000, 0xB0000000)`。

#### 6.2 自研 i386 解释器踩过的 7 个致命 ISA Bug 与便携 ARM64 FPU
1. **`0x66` 操作数大小前缀**：误把位宽 `16/32` 当字节宽，`cmpw $0x34` 读成 32 位触发 glibc `rtld.c:1252`。
2. **`0x3B` vs `0x39` 减法反序**：`CMP r32, r/m32` 是 `REG - MEM`（与 `0x39` 相反），反写触发 `dl-load.c:1919`（加法/位运算测不出来！）。
3. **`SHLD`/`SHRD` 编码与掩码**：`0F AC` 吃 `imm8`，`0F AD` 用 `CL`；计数掩码恒为 `& 0x1F`（16-bit 亦然），且 `count == 0` 硬件仍访存。
4. **`BSWAP` (`0F C8+r`) & `EMMS` (`0F 77`) 无 ModRM**：无条件拉取 ModRM 会吃掉 5 字节破坏 `__tzfile_read()` 的 `%ebx`（变 `0x1d000000`）。
5. **尾调用 `ret` 误停**：用 `call_depth == 0` 判定退出导致合法尾调用提前停在 5.5M 步。
6. **x87 死循环**：`x + (-x) == 0` 归一化死循环（5.8M 步）；80-bit 非规格化指数错写 `1` 致重载 `sig=0` 死循环（6.7M 步）。
7. **x87 CW 位布局错位**：Intel SDM 规定 **`PC=bits 8..9`, `RC=bits 10..11`, `X=bit 12`**（曾 swap PC/RC 且错掩 `0x7FF` 丢掉 RC bit 11）。
- **便携 ARM64 FPU 成果**：在 `WANGAN_ELF32_FORCE_PORTABLE_FPU` 下完整实现 `binary32/64/m80`、`CVTTSS2SI/SD2SI`、`FILD/FIST/FISTP/FISTTP`、`FCOM/FUCOM`、`FRNDINT`（11,948 原生向量对拍），**Ryujinx ARM64 CPU 套件 1605/0 PASS、便携 x87 89,477/0 PASS**。

#### 6.3 嵌入式 Box64 v0.4.4 ARM64 DynaRec 与街机硬件垫片
- **HOS JIT W^X 破局**：通过 libnx `jitCreate(JitType_CodeMemory)` 分离 RW/RX 竞技场（`WANGAN_MAX_ARENAS=6`，首块 **112 MiB**），直接规避 Horizon 全局 **10 个 CodeMemory 对象上限**；`x19` 驻留平坦 4 GiB AliasRegion 基址。
- **自定义 `prctl` 超调用**：`0x57414e47`（W^X 安全代码热补丁）、`0x57414e51`（Banapassport 刷卡 / Protobuf RPC / Mucha 鉴权 / 帧步进遥测）。
- **JVS 虚拟串口与 600,500 次 Fuzz**：DobbyHook `open("/dev/ttyS2")` 返回伪 fd `144444443` 接管全部串口操作；修复 `fivedxp` 多处越界（含 `CMD_READ_ANALOGS` `analogBytes[32]` 越界读，最小复现 `E0 FF 03 22 11 35`）。
- **`E0554` 鉴权纠偏与帧耦合判定**：`E0554` 是 5 天时间差而非 TLS 证书校验（对照 Windows PE `wmn5r.exe` `0x1400d9340` 确认 Linux `0x08069c00` 是恒零桩）；`softpipe` vs `llvmpipe` 同轴实验证明物理严格帧耦合（FPS 差 38.75×，`time()` 差 124.9×，`clock_gettime` 恒 19/19），故 Switch 版 v1.3.0 加入墙钟 60 Hz 自适应跳帧。

---

### 跨平台 / 其他主机参考工程留下的通用规律

- **`AC-SWITCH/ac-android`（Android M0 Spike）**：
  - **16 KiB ELF `PT_LOAD` 对齐 (`0x4000`)**：Android 15+ / Google Play 强制要求，NDK r27 默认不开启，必须后置脚本校验。
  - **三向 JNI 符号检查（`check_jni_symbols.ps1`）**：交叉比对 Java 声明 ↔ C++ 定义 ↔ `.so` 导出，消灭首触 `UnsatisfiedLinkError`。
  - **VRAM 暴涨警示**：`abarth500` 的 `SkinBase_DEFAULT.dds`（2048² DXT5 = 16 MB RGBA8）重复上传 **9 次**（占车显存 82% / 144 MB），内容指纹去重立省 ~128 MB；全量 RGBA8 达 526.1 MB（超 192 MB 预算）。GLES 缺 `GL_COMPRESSED_RG_RGTC2`（BC5）。
  - **FUSE `/sdcard` 与 LMK**：60 FPS 流式 4×512 KiB/帧 = 120 MB/s；Android LMK 杀进程无日志，须分别设 RSS（<400 MB）和 GPU（<192 MB）硬门禁。
- **`cross-handheld-ref`（PS Vita `.vpk` / 3DS 派生资产移植参考）**：
  - `content.txt` 单指纹（`8ef95ee09f25e191c12880083c41b736`）+ `manifest.json` 214 个文件逐一 SHA-256；显式提示“严禁只替换可执行文件，须整包一致”，未实现模式诚实显示 `"Not available"` 绝不伪造。


---

### 补充专题：六大移植路线在“开发成本 / 性能上限 / 兼容性 / 法律风险”四维上的量化决策指南

当你面对一款全新的游戏，犹豫究竟该走“静态重编译”“动态翻译”“ARM64 重托管”“开源引擎移植”还是“清洁室重写”时，可以用下面这张经验决策矩阵快速收敛，避免开工三个月后才发现路线彻底选错。

| 评估维度 | 开源引擎移植 (`dust2`/`ani`) | Android ARM64 重托管 (`RR3`) | 静态重编译 (`DIRT2`/`FH1`) | 动态翻译 (`WANGAN`/Box64) | 清洁室原生重写 (`AC`/`LaTale`) |
| --- | --- | --- | --- | --- | --- |
| **首帧点亮周期** | 最短（数天） | 较短（1–2 周） | 中等（数周至数月） | 较短至中等（数周） | 较长（视游戏体量） |
| **CPU 执行效率上限** | **最高**（原生 AArch64） | **极高**（原码本就是 ARM64） | **高**（须上 Smart-TSO + Pure SSA + 原生 Hook） | **中等**（受 DynaRec 与 IC 限制，须防爆 Arena） | **最高**（完全可控算法与 SIMD） |
| **GPU / 带宽调优自由度** | 极高 | 中高（靠 Shader 注入 + Pass Gate） | 中高（可拦截 PM4/D3D，改格式/裁剪） | 中（受 Cg→GLSL 与 Mesa/VDFB 约束） | **极高**（原生 `deko3d` 量身定制） |
| **原版玩法/物理还原度** | 100%（同一引擎） | **99–100%**（运行原版 `.so`） | **99–100%**（机械提升原版指令） | **99–100%**（运行原版 ELF32） | 需逐项逆向与遥测对齐（如 `PHY-01/02`） |
| **MOD 生态兼容** | 天然兼容原版目录 | 通过 VFS overlay 与转换器兼容 | 支持 VFS XML/DLC 覆盖 | 支持目录与 DLC 拆分 | 须另建便携转换器与导入器（如 `AC-SWITCH`） |
| **主要工程风险** | 跨平台依赖裁剪与 GPL | Bionic ABI、Fake JVM、JNI 与缺失资产 | 内存序、I-cache、异常/页保护、`uam` 白闪 | 59.94 Hz 锁频、JVS 协议、多 pool OOM | 逆向工作量巨大、资产加密/私有格式缺样本 |
| **版权/仓库合规难度** | 低（开源许可明晰） | 中（须提供 `-CleanLoader`，不分发原 `.so`） | 中（仓库仅含 lifter/shims，不分发生成码与 exe） | 中（仅含加载器/配置，不分发原游戏） | **最低**（代码 100% 自研，数据本地合法输入） |

#### 典型“走错路线及时止损”三大信号
1. **想用“静态重编译”硬啃大量动态加载、高混淆或重度依赖桌面 Linux 运行库的游戏**：一旦发现静态控制流恢复率持续低下或间接跳转占比失控，立刻评估切到 `Box64` 动态翻译（如 `WANGAN_SWITCH_STARTER`）。
2. **想用“官方原版旧源码片段”直接往 Switch 迁**：一旦看到类似 `VS2005 + DX9 + 闭源商业音频 + 反作弊保护模块`（`LaTaleClient` 案例），不要浪费哪怕半天去配编译环境——那叫“重写全部平台层”，还带着极高法律风险，果断走 **格式探针 + 清洁室重写**！
3. **想把 Xbox 360 PPC 重编译工具硬套到 Windows x64 游戏上**：架构与图形命令完全不同（`NFSMW_NX_REFERENCE_V63.md`），果断分清“借方法论”还是“借代码”。


---

<a id="chapter-02"></a>

## 第 2 章：02 · 工具链、CMake、链接器技巧与跨平台构建完全手册

## 02 · 工具链、CMake、链接器技巧与跨平台构建完全手册

本文完整收录 各移植工作区 全部项目的 devkitPro / SDL3 / Docker / Windows 原生工具链版本基线、**生产级 `SwitchWindows.cmake` 完整模板**、四种构建拓扑、CMake 4.x 与交叉编译常见大坑、Clang 22 ThinLTO 混合链接、多模块静态符号本地化、Mesa NVK C11 ABI 符号重命名、`--wrap` 钩子清单、第三方库 newlib 交叉编译，以及 Windows `.cmd` / PowerShell 5.1 / UTF-8 / `MAX_PATH` 便携包避坑指南。

---

### 一、已验证本地工具链与 SDK 版本矩阵

#### 1.1 `<toolchain-root>/dkp/` 与 `<toolchain-root>/sdl3-install/` 精确包版本
| 包名 | 精确版本 | 重要备注 |
| --- | --- | --- |
| `devkita64-gcc` | **16.1.0** | `aarch64-none-elf-gcc/g++.exe`（注意与 Clang 的 `__attribute__((alias))` 差异） |
| `devkita64-binutils` | **2.46.0** | 默认 `switch.specs` 启用 `-z pack-relative-relocs`（需手动关！） |
| `devkita64-newlib` | **4.6.0.20260123** | 与 Android Bionic / glibc 在 `errno`/`stat`/`dirent`/`__sF` 上差异巨大 |
| `libnx` | **4.12.0** | 弱定义 `__syscall_thread_detach`（NULL → `ENOSYS=88`），需自供强实现 |
| `deko3d` | **0.5.0** | 含 6+ 实机/汇编级硬 Bug（见文档 04 与 10） |
| `switch-mesa` | **20.1.0-5** | 含 `eglCreateContext` share=`NULL` 与 CSO unbind 等缺陷 |
| `switch-libdrm_nouveau` | **1.0.1-2** | — |
| `switch-zlib` | **1.3.1** | — |
| `switch-tools` | **1.13.1** | `elf2nro`, `elf2nso`, `nacptool`, `npdmtool`, `build_romfs` |
| `general-tools` | **1.4.4** | — |
| `switch-cmake` / `dkp-cmake-common-utils` | **1.5.2** / **1.5.3** | `devkita64-cmake 1.1.3`, `dkp-toolchain-vars 1.0.5`, `switch-pkg-config 0.28` |
| **SDL3**（`GT4/sdl3-install`） | **3.4.0**（static） | `libSDL3.a` + `libSDL3_test.a`；`sdl3.pc` 链接：`-lSDL3 -lpthread -lm -lnx -lEGL -lstdc++ -lglapi -ldrm_nouveau` |

#### 1.2 其他项目使用的环境基线与隔离红线
- **Docker 镜像**：`devkitpro/devkita64:20260219`（GCC **15.2.0**）。**特别警惕**：该镜像内置的 `libdeko3d.a` 是 **2023-11-26** 构建（commit `4d7bbd6`），缺少上游 2024-09-29（`bcf946e`）PitchLinear 自动 `pitchStride` 计算修复，不手动填 `pitchStride` 必崩 `0x1759`！
- **Windows 宿主**（`LaTale-Switch/docs/ENVIRONMENT.md`）：Windows 11、Git 2.55.0、CMake **4.4.3**、Ninja 1.13.2、Python 3.13.14、ccache 4.13.6、MinGW-w64 GCC 16.1.0（UCRT x86_64）、Docker CLI 29.9.2。
- **开源封装工具链隔离红线**：自制运行时统一使用 `devkitPro` 的 `switch-tools`（`elf2nro`、`elf2nso`、`nacptool`、`npdmtool`、`build_romfs`）与修复了 CNMT 摘要的开源打包器；**严禁将非 GNU ABI 的外部工具链或非标 NSO 转换器混入 `libnx`/`deko3d` 构建流**，且所有生成的 `.nso` 必须通过 `liblz4` 解压回读核对段布局与 `.bss` 尺寸。

---

### 二、四种 Switch 构建拓扑与生产模板

#### 2.1 零 Docker 原生 Windows CMake（`LaTale-Switch/cmake/SwitchWindows.cmake` 完整原样模板）
直接使用 devkitPro 的 Windows 原生 `.exe` 工具，完全绕开 Docker Desktop / WSL2 / MSYS2 启动开销。下面为经生产验证的完整 47 行模板，重点关注第 45–47 行的 `CMAKE_CXX_LINKER_LAUNCHER`（脱离 configure shell 单独跑 `ninja` 时仍能展开 `switch.specs` 所需的 `DEVKITPRO` 环境变量）：

```cmake
# Native Windows programs from devkitPro driving a Nintendo Switch cross-build.
# The SDK's Switch.cmake entry point is intended for MSYS2/Linux CMake.
set(CMAKE_SYSTEM_NAME Generic)
set(CMAKE_SYSTEM_PROCESSOR aarch64)
set(CMAKE_TRY_COMPILE_TARGET_TYPE STATIC_LIBRARY)
list(APPEND CMAKE_TRY_COMPILE_PLATFORM_VARIABLES LT_SWITCH_SDK_ROOT)
list(REMOVE_DUPLICATES CMAKE_TRY_COMPILE_PLATFORM_VARIABLES)

set(LT_SWITCH_SDK_ROOT "$ENV{DEVKITPRO}" CACHE PATH "Windows devkitPro SDK root")
if(NOT IS_DIRECTORY "${LT_SWITCH_SDK_ROOT}")
    message(FATAL_ERROR "Set LT_SWITCH_SDK_ROOT or DEVKITPRO to the Windows devkitPro SDK directory.")
endif()
file(TO_CMAKE_PATH "${LT_SWITCH_SDK_ROOT}" DEVKITPRO)
set(LT_SWITCH_LOCAL_WINDOWS TRUE)

set(_lt_a64_bin "${DEVKITPRO}/devkitA64/bin")
set(_lt_nx "${DEVKITPRO}/libnx")
set(_lt_cxx "${_lt_a64_bin}/aarch64-none-elf-g++.exe")
get_property(_lt_cached_cxx CACHE CMAKE_CXX_COMPILER PROPERTY VALUE)
if((DEFINED LT_SWITCH_CONFIGURED_SDK_ROOT AND NOT "${LT_SWITCH_CONFIGURED_SDK_ROOT}" STREQUAL "${DEVKITPRO}") OR
   (_lt_cached_cxx AND NOT "${_lt_cached_cxx}" STREQUAL "${_lt_cxx}"))
    message(FATAL_ERROR "This build already uses another SDK. Reconfigure with cmake --fresh or switch_build_local.ps1 -Fresh.")
endif()
set(CMAKE_CXX_COMPILER "${_lt_cxx}")
set(CMAKE_AR "${_lt_a64_bin}/aarch64-none-elf-gcc-ar.exe")
set(CMAKE_RANLIB "${_lt_a64_bin}/aarch64-none-elf-gcc-ranlib.exe")
set(NX_ELF2NRO_EXE "${DEVKITPRO}/tools/bin/elf2nro.exe")
set(NX_NACPTOOL_EXE "${DEVKITPRO}/tools/bin/nacptool.exe")
set(NX_DEFAULT_ICON "${_lt_nx}/default_icon.jpg")
foreach(_lt_sdk_file IN ITEMS "${CMAKE_CXX_COMPILER}" "${CMAKE_AR}" "${CMAKE_RANLIB}"
       "${_lt_nx}/include/switch.h" "${_lt_nx}/lib/libnx.a" "${_lt_nx}/switch.specs" "${_lt_nx}/switch.ld"
       "${NX_ELF2NRO_EXE}" "${NX_NACPTOOL_EXE}" "${NX_DEFAULT_ICON}")
    if(NOT EXISTS "${_lt_sdk_file}" OR IS_DIRECTORY "${_lt_sdk_file}")
        message(FATAL_ERROR "Windows devkitPro SDK file is missing: ${_lt_sdk_file}")
    endif()
endforeach()
set(LT_SWITCH_CONFIGURED_SDK_ROOT "${DEVKITPRO}" CACHE INTERNAL "SDK root used by this build directory")

set(CMAKE_POSITION_INDEPENDENT_CODE ON)
set(CMAKE_CXX_FLAGS_INIT "-march=armv8-a+crc+crypto -mtune=cortex-a57 -mtp=soft -ftls-model=local-exec -ffunction-sections -fdata-sections -D__SWITCH__")
set(CMAKE_CXX_STANDARD_INCLUDE_DIRECTORIES "${_lt_nx}/include")
set(CMAKE_CXX_STANDARD_LIBRARIES_INIT "-lnx -lm")
set(CMAKE_EXE_LINKER_FLAGS_INIT "-fPIE \"-specs=${_lt_nx}/switch.specs\" \"-L${_lt_nx}/lib\"")

# switch.specs expands DEVKITPRO when g++ links, including standalone Ninja
# rebuilds after the shell that configured CMake has exited.
set(CMAKE_CXX_LINKER_LAUNCHER "${CMAKE_COMMAND};-E;env;DEVKITPRO=${DEVKITPRO}")
```

**补充细节**：新版 devkitPro/Catnip（如 `20260219`）**不再提供 `add_nro_target()`**！在 `CMakeLists.txt` 的 `POST_BUILD` 里显式调用 `${NX_NACPTOOL_EXE}` 与 `${NX_ELF2NRO_EXE}` 生成 `.tmp` 文件再原子重命名，同时设 `SUFFIX ".elf"` 让 `elf2nro`/`elf2nso` 输入路径清晰无歧义。

#### 2.2 原生 Windows MSYS2 + devkitPro（`ani-switch`, `dirt2-switch`）
- 冷编约 120 s，增量编译仅 **7.6–20 s**（远快于 Docker）。
- **必关 Unity Build**：`-DBRLS_UNITY_BUILD=OFF -DCMAKE_UNITY_BUILD=OFF`。原因是 MSYS2 CMake 生成的 unity `.cxx` 会写入 `/e/...` POSIX 路径，原生 Windows `aarch64-none-elf-g++.exe` 无法打开！此外 `lunasvg` 在 unity 模式下会触发文件级局部常量重定义。
- **MSYS2 DLL 地狱排障（`dirt2-switch` 探针 1–5, 15–25）**：`cmake.exe` 退出码 `127`，经 `cygcheck` + `ldd` + `pacman -Qo` 查明 `msys-archive-13.dll`、`msys-ssh2-1.dll` 需要 `msys-crypto-4.dll` 而系统 `libopenssl` 仅含 `msys-crypto-3.dll` → 统一同步 `pacman -S libopenssl libcurl libssh2 libngtcp2`。安装 `mingw-w64-x86_64-glslang` 后注意 `glslangValidator.exe` 位于 `/mingw64/bin` 而非 `/usr/bin`。
- **避开 WindowsApps Python 空桩**：显式指定真实 Python 安装路径；**Meson 交叉文件**中编译器路径必须用**正斜杠 + `.exe` 后缀**，`pkg_config_libdir` 改用 POSIX 路径供 MSYS2 `pkg-config` 读取。
- **NVK OCI SDK Windows 符号链接失败（`dirt2-switch` 探针 9）**：`fetch_switch_nvk_sdk.py` 报 `[WinError 1314]`（创建指向 `/opt/devkitpro/...` 的 symlink 需管理员权限）→ 改为直接 `cp -R` 本地 `cmake`/`devkitA64`/`tools`；且用 `aarch64-none-elf-nm` 查发现 OCI 镜像的 `portlibs/switch/lib/lib{avcodec,avformat}.a` **已含 `bink_decode_plane`、`ff_bink_demuxer` 及 ogg/vorbis**，省去了在 Windows 上交叉编译 FFmpeg！

#### 2.3 原生 Python 驱动 + `.gch` PCH（`FH1_SWITCH` `build_native.py` / `build_fh1_nro.py`）
- 面对 66–233 个各 4–5 MB 的生成 C++ 文件，先预编译 `pinyon_shift_pch.h.gch`，并强制 `-include switch_rex_func.h`；并发数限制 **`workers=min(12, cpu_count)`** 防止宿主 OOM。
- 链接 150+ 个 `.o` 文件时一律生成正斜杠响应文件 **`@link_objs.rsp`**，规避 Windows `CreateProcess` 的 32 KiB 命令行长度硬上限。
- 个别文件特殊标志：`host_platform.cpp` 需 `-fchar8_t`；`head_tracking.cpp` 需 `-include arpa/inet.h`。

#### 2.4 Docker 构建（`AC-SWITCH`, `WANGAN_SWITCH_STARTER`）
- Windows 宿主真实入口是 `docker.exe`（WSL 集成 shim 常失灵），运行推荐：`docker run --rm --pull never --network none --cpus 2 --memory 6g --memory-swap 8g -v "${Root}:/work" -w /work ...`。
- **三大容器陷阱**：
  1. **`DEVKITARM` 默认指向 32-bit**：容器内构建 AArch64 必须显式传 **`DEVKITARM=/opt/devkitpro/devkitA64`**！
  2. **Git Bash 路径转换**：必加 **`MSYS_NO_PATHCONV=1 docker run ...`**。
  3. **CRLF 与 SMB 复制损坏**：PowerShell 调容器内 `.sh` 前必须先把 `\r\n` 剥成 `\n`；挂载卷路径保持一致以防 `.d` 依赖文件失效；**容器运行期间绝勿从宿主往挂载目录直接 `cp` 解压源码包**（实测出现 SMB 损坏），应解压到容器 `/tmp` 再 `cp -a`。
- **并发防重 Build Agent**（`LaTale-Switch ADR-0004`）：按 `sha256(git HEAD + dirty/untracked) + preset + target` 去重，把构建失败归类为 **A**（语法/拼写）、**B**（链接/缺依赖）、**C**（ABI/vtable/内存/平台）。

---

### 三、强制编译/链接参数清单与七大高危陷阱

#### 3.1 黄金参数基线与 `readelf` 验收命令
```bash
# 编译（C++17/20/23）
-march=armv8-a+crc+crypto -mtune=cortex-a57 -mtp=soft -fPIE \
-ffunction-sections -fdata-sections -D__SWITCH__ -fno-math-errno -ffp-contract=off

# 链接（注意 -Wl,-z,nopack-relative-relocs 必须跟在 -specs= 之后！）
-fPIE -specs=$DEVKITPRO/libnx/switch.specs \
-Wl,-z,nopack-relative-relocs -Wl,--gc-sections -Wl,--as-needed

# 每次发包强制结构验证：
aarch64-none-elf-readelf -lW app.elf | grep LOAD      # 确认干净 3 段：R E / R / RW
aarch64-none-elf-readelf -dW app.elf | grep -E 'TEXTREL|RELR'  # 必须 0 输出！
aarch64-none-elf-nm -u app.elf                        # 目标 UNDEF = 0
```

#### 3.2 七大高危编译/链接陷阱详解
1. **链接行漏 `-fPIE` 导致 `DT_TEXTREL` 黑屏瞬崩**（`AC-SWITCH` `DIAG_STEP4_FPIE.md`）：仅在编译期加 `-fPIE` 是不够的！完整 C++ 运行时的虚表、`const char* const[]` 与 switch 跳转表会让链接器生成 `DT_TEXTREL` 只读段动态重定位（最小 hello world 根本测不出来）。严禁用 `-z notext -z noseparate-code` 掩盖，必须在链接行同样传递 `-fPIE`。
2. **`DT_RELR` 破坏旧版 `nx-hbloader`**（`AC-SWITCH` `DIAG_STEP3_RELR.md`, `FH1`）：binutils 2.45+ 的 `switch.specs` 默认加 `-z pack-relative-relocs`（产生动态标签 `0x24 RELR`/`0x23 RELRSZ`/`0x25 RELRENT`），旧版 hbloader（如 Nx-Scorpio）无法应用该格式并瞬间黑屏崩溃。必须在 `-specs=.../switch.specs` **之后**追加 `-Wl,-z,nopack-relative-relocs` 退回经典 `RELA`。
3. **重复传递 `-specs=switch.specs`**（`LaTale`）：引发 `ld: error: linker script file 'switch.ld' appears multiple times`。
4. **切勿对 devkitA64 使用 `--sysroot`**（`ani-switch`）：`--sysroot` 会破坏 `aarch64-none-elf-gcc` 内置的 C++ 标准库查找路径并错误回落到宿主 `/usr/include/c++/12/`。当 `<sys/socket.h>` 找不到 `<sys/_types.h>` 时，正确做法是仅**追加** `-I${DEVKITPRO}/devkitA64/aarch64-none-elf/include`。
5. **Toolchain 文件必须放在 `project()` 之前**（`ani-switch`）：否则 CMake 先检宿主 `/usr/bin/cc` 导致 glibc 宏 `__wur`/`__THROW` 污染。
6. **严禁 `-ffast-math`**（`AC-SWITCH`, `DIRT2`, `FH1`）：物理/TC/ABS 的非有限值保护与静态重编译 IEEE-754 语义都会被 `-ffast-math` 摧毁；改用 `-fno-math-errno`（GCC 可直发单指令 `fsqrt`）与 `-ffp-contract=off`。同时检查勿在 `CMAKE_CXX_FLAGS_RELEASE` 之后误追加 `-O2` 静默覆盖 `-O3`。
7. **CMake 4.x、GCC/Clang 差异与构建卫生**：
   - `OpenAL Soft 1.25.2` 在 CMake 4.x 触发 C++20 `std.cc` 模块扫描失败 → `-DCMAKE_CXX_SCAN_FOR_MODULES=OFF -DALSOFT_ENABLE_MODULES=OFF`。
   - `SDL3` 预编译头写入 POSIX 路径 → `-DCMAKE_DISABLE_PRECOMPILE_HEADERS=ON`。
   - `add_custom_command(... VERBATIM)` 内写 `--icon="${ICON}"` 会把双引号字面传给 `elf2nro` 报 `Failed to open input icon!` → 去掉引号写 `--icon=${ICON}`。
   - `cmake -E copy_directory` **不会删除**目标 `resources/` 里的历史遗留文件 → 打包 RomFS 前先清理旧文件。
   - 交叉编译强设 `*_SANITIZERS_AVAILABLE=OFF` 跳过无用 `try_compile`（省 4+ 分钟）。
   - **GCC 与 Clang 的 `__attribute__((weak, alias))` 顺序陷阱**（`FH1` `compat_include/switch_rex_func.h`）：把属性写在 `extern "C"` 前面时 Clang 接受但 **GCC 静默丢弃**！必须改写为：
     ```cpp
     #define DEFINE_REX_FUNC(name)                                        \
       extern "C" REX_FUNC(__imp__##name);                                \
       extern "C" __attribute__((weak, noinline, alias("__imp__" #name))) \
       REX_FUNC(name);                                                    \
       extern "C" REX_FUNC(__imp__##name)
     ```
   - **MinGW 混用 DLL 陷阱**（`AC-SWITCH`）：不要让 MSYS2 的 MinGW DLL 出现在 WinLibs 编译出的 `.exe` 的 `PATH` 里（导致 0/190 转换器启动失败）。

---

### 四、高阶链接与归档工程技巧

#### 4.1 Hybrid Clang 22 + Top-95 ThinLTO 局部链接 + 预编归档复用（`DIRT2`）
在静态重编译项目中，全量 538 个 C 文件（688 MB / ~2.5 GB `.o`）重编耗时极久。`DIRT2` 采用双管齐下的工程加速：
1. **预编归档复用**：设置 `DIRT2_SWITCH_GENERATED_ARCHIVE=DIRT2/recomp/build/switch-deko-clang/libdirt2_gen.a`，日常调试 runtime/shim/deko/dxvk 时免重编生成代码，重链仅需数秒。
2. **Clang 22 编生成 C + GCC 16.1 编原生 C++/SDL/DXVK/NVK**：
   - 常规块：`clang --target=aarch64-none-elf --sysroot=<gcc -print-sysroot> -O3 -mcpu=cortex-a57 -fomit-frame-pointer -fvisibility=hidden -DRECOMP_TSO=1 -DRECOMP_SMART_TSO=1 -DRECOMP_INLINE_GUEST_MEMORY=1 -mno-outline-atomics -fno-math-errno -ffp-contract=off`（仅对生成 C 剥离 `-g/-mtp=soft/-ftls-model=local-exec`）。
   - Top-95 热点块（`.bc`, `-flto=thin`）用 `ld.lld` 局部链接为单个可重定位 `.o` 再合入 GNU `.a`：
     ```bash
     ld.lld -r --lto-O3 --thinlto-jobs=16 -m aarch64elf -mllvm -mcpu=cortex-a57 <95 .bc> -o hot_lto_cluster.o
     aarch64-none-elf-ar rcs libdirt2_gen.a hot_lto_cluster.o <other batches of 40 .o>
     ```
   - 启用 CMake `CMAKE_CXX_LINK_GROUP_USING_RESCAN` 包裹 `LINKER:--start-group`/`--end-group` 解决循环依赖；每个 `.o` 配 `.json` 邮票（源文件 SHA-256 + 全部头文件哈希 + 精确 `argv`）支持安全断点续编。

#### 4.2 静态多模块符号本地化（`FH1_SWITCH` `speech/xmedia_localize_syms.txt`）
因 Switch 无 `dlopen`，`default.xex`、`SpeechFacade_default.xex`、`XMediaFacade_default.xex` 必须静链进同一个 `fh1-switch.elf`。历史上若不隔离，`xstart`、`__imp____restgprlr_*`、`sub_*`、`ReXModule_Register` 全面碰撞——导致全局 ctor 跑两遍覆盖信号量永久死锁，以及 472 个 thunk（417 个函数体不同！）静默错绑。

**四步生产配方**（`projects/switch-platform/build_fh1_nro.py`）：
1. 编译副模块注册单元时重命名入口：
   `-DReXModule_Register=ReXModule_Register_speech -DReXModule_GetImageInfo=ReXModule_GetImageInfo_speech`
2. 局部重定位合并为单目标文件：
   `aarch64-none-elf-ld -r -o speech_facade_merged.o <10 .o>`
3. 提取全部全局定义符号，**排除**导出入口及全部 C++/DWARF COMDAT 符号（**前缀 `_Z`、`_GLOBAL__`、`DW.ref.`** — Pass 31 发现本地化 `DW.ref.` 会破坏 DWARF COMDAT 去重！）：
   `aarch64-none-elf-nm --defined-only -g -j speech_facade_merged.o` → 写入 `speech_localize_syms.txt`（13,191 个；xmedia 6,283 个）
4. 原地本地化：
   `aarch64-none-elf-objcopy --localize-symbols=speech_localize_syms.txt speech_facade_merged.o`

**强覆盖链接铁律**：`guest_native/*.o`、`fh1_switch_audio_update.o`、`fh1_switch_scene_cull.o` 等含强符号覆盖的文件**必须作为裸 `.o` 放进 `link_objs.rsp`**，绝不可打包进 `.a` 静态库（否则弱别名已满足引用，静态库成员不会被抽出！）。静态模块注册时，`InitializeFunctionTable()`（仅划地址段）与 `RegisterModule()`（真正填表）缺一不可。

#### 4.3 Mesa NVK 26 个 C11 线程 ABI 冲突符号重命名（`DIRT2` `09a_prepare_nvk.py.sh`）
- **致命冲突**：newlib/libnx 定义 **`thrd_success = 4`**，Mesa NVK 的 `threads_posix.c.o` 定义 **`thrd_success = 0`** 并导出了 25 个 C11 线程函数（`call_once`/`cnd_*`/`mtx_*`/`thrd_*`/`tss_*`），`vulkan-dispatch.o` 另导出 `__xpg_strerror_r` → 直接导致 OpenAL `al::tss::tss()` 初始化失败！
- **Windows `aarch64-none-elf-objcopy` 三连坑**：① 整包运行 `libvulkan.a`（1,543 成员）报 `cannot create tempdir ... File exists`；② `--redefine-syms=<Windows 绝对路径>` 被**静默忽略**；③ 符号跨两个成员。
- **正解**：仅 `ar x` `threads_posix.c.o` 和 `vulkan-dispatch.o` 到短临时目录 → 用**相对路径**执行 `objcopy --redefine-syms=syms.txt`（全改名 `dirt2_mesa_*`）→ 还原原成员名 → `ar d` + `ar r` 写回 `libvulkan_dirt2.a` → CMake 将 SDL3 的 `-lvulkan` 别名重指向私有库 → 启动时打印断言 `C11 ABI check: native tss_create=4, Mesa tss_create=0`！

#### 4.4 全项目链接器 `--wrap=` 钩子总表
| 拦截符号 | 项目 | 精确用途 |
| --- | --- | --- |
| `nwindowConfigureBuffer` / `nwindowQueueBuffer` | `LaTale-Switch` | 原生 `block-linear-720p` 呈现探测与帧耗时统计 |
| `nvIoctl` / `nvIoctl2` | `AC-SWITCH` | 拦截 Citron MME `FillRegisters` 宏上传并重写为单块 8,192 B |
| `nvInitialize` / `nvExit` / `tmemCreate` | `DIRT2` | 追踪 8 MB transfer memory，确保返回 Sphaira 前全归还 `Perm_Rw` |
| `nvGpuChannelGetErrorNotification` | `FH1_SWITCH` | 调用前清零未初始化栈 `NvNotification`，防模拟器假报 GPU fault |
| `dkCmdBufBindStorageBuffers` | `FH1_SWITCH` | 注入 `libdeko3d 0.5.0` 漏发的 `PipeNop (0x8000068B)` |
| `dkCmdBufBindBlendStates` | `FH1_SWITCH` | 修正 `libdeko3d 0.5.0` 把 `dstColorBlendFactor` 错写进 `0x786` 的 Bug |
| `abort` / `__assert_func` | `FH1_SWITCH` | 崩溃前落盘宿主 `lr - _start`、线程句柄和 guest `ctx->lr` |
| 171 个 GLES2 / EGL 入口 | `RealRacing3-switch` | 统一接管宿主(26)+guest(145)图形调用（支持 `RR3_GFX=null`/AF/shader 注入） |

#### 4.5 Build ID 嵌入与 `uam` 非确定性
- 通过 `LINKER:--defsym=lt_switch_build_id_begin=ADDR(.note.gnu.build-id)`（或 CMake 算全源码+shader+SDK SHA-256 注入 `ACS_RENDER_BUILD_SHA256`）让运行日志自带程序指纹，彻底消除“测了旧包不知情”的乌龙。
- **`uam` 1 字节非确定性**（`AC-SWITCH`）：连续编译同一 GLSL 偶现 1 字节 Maxwell 指令差（如 `sun_shadow_fsh.dksh` 偏移 `0x222`），级联改变 `.note.gnu.build-id`（NRO 差 42 B）。每次构建必记录各 `.dksh` SHA-256 以便归因。

---

### 五、在 Newlib 上交叉编译网络库 & Windows 便携包踩坑

#### 5.1 交叉编译 `curl 8.4.0` + `cpr 1.10.5` + `mongoose`（`ani-switch`）
- **不要使用 devkitPro 自带 `libcurl 7.69.1`**（与 Cloudflare HTTPS 无交集卡死 `SSL_connect`）：内建 `curl 8.4.0`，设 `CPR_USE_SYSTEM_CURL=OFF` + `CPR_FORCE_MBEDTLS_BACKEND=ON`。
- 跳过 `try_run()`：`HAVE_H_ERRNO_ASSIGNABLE_EXITCODE="0"`、`HAVE_H_ERRNO_ASSIGNABLE=TRUE`、`HAVE_H_ERRNO=TRUE`。
- 补 `curl_basename_shim.c`（newlib 缺 POSIX `basename(3)`）；`cpr` 加 `_GNU_SOURCE`（否则缺 `fd_set`）；`mongoose` 加 `_POSIX_C_SOURCE=200809L _DEFAULT_SOURCE`（`SIGPIPE`/`SIG_IGN`）；`cpr::Timeout` 在 GCC 16 下只能用 `const` 不可 `constexpr`；`cpr 1.10.5` `SetDebugCallback` 须显式包 `cpr::DebugCallback{lambda}`。

#### 5.2 Windows 便携转换器、批处理与编码避坑（`AC-SWITCH`, `WANGAN`, `LaTale`）
1. **`.cmd` 启动器铁律**：必须**纯 ASCII、无 BOM、CRLF**！UTF-8 BOM 会破坏首行 `@echo off`；裸 LF 会导致 `cmd.exe` 执行 `goto :label` 时字节偏移错位变乱码！
2. **PowerShell 5.1 编码陷阱**：无 BOM 的 `.ps1` 按 ANSI/GBK 解析，UTF-8 中文字面量会被毁坏（`LaTale` NACP 曾变 `??? Switch`）；一律用 `[char]0x8F6C` / Python `\uXXXX` 或存 UTF-8 BOM。
3. **PowerShell 5.1 吃特殊字符**：`<`, `$var`, `|`, `&`, `%`, 反引号极易被吞，复杂脚本统一写成 UTF-8 无 BOM LF 的 `.sh`/`.py`。
4. **MinGW 窄 `argv` 与 GBK (`ACP=936`)**：CLI 改 `wmain` UTF-16 + `-municode` + `std::filesystem::u8path`；Python 头部统一 `sys.stdout.reconfigure(encoding="utf-8", errors="replace")` 防 GBK 控制台崩 emoji。
5. **Windows `MAX_PATH` (260 字符) 与完整 DLL 闭包**：自测扫 120–300 字符中文/空格路径，并在仅含 `System32;Windows` 的纯净 `PATH` 下启动测试（防开发机 MinGW DLL 遮蔽漏打包）；用 `objdump -p` 递归收集所有传递依赖 PE DLL。


---

### 补充专题：Windows 交叉编译环境治理、链接符号冲突排障与可复现构建 SOP

在 Windows 主机上同时驾驭 **devkitA64（GCC 16/Newlib）+ Clang 22（ThinLTO）+ MinGW-w64（Windows 辅助工具）+ Docker 隔离容器 + PowerShell 5.1 / MSYS2**，如果缺乏严密的环境纪律，一半时间都会消耗在“为什么昨天能编今天找不到头文件 / 为什么链接报奇怪的重复或缺失符号”。本节提供跨项目沉淀下来的硬核工具链排障手册。

#### 一、Windows PowerShell 5.1 与 `.cmd` 脚本 5 条铁律

1. **绝不在 PowerShell 5.1 中使用 bash 语法**：PS 5.1 不支持 `&&`、`||`、`head -n`、`tail -n`、`rm -rf` 或 POSIX 引号转义；依赖串联用 `;` 并检查 `$LASTEXITCODE` 或 `$?`。向 Python 传递多行脚本一律使用单引号 here-string **`@' ... '@ | python -`**，彻底杜绝双引号与反斜杠转义灾难。
2. **便携入口 `.cmd` 必须纯 ASCII + CRLF**：`AC-SWITCH DATA-05` 实证，含 UTF-8 中文且用裸 LF 换行的 `.cmd` 批处理在 Windows `cmd.exe` 下会被直接读成命令乱码导致双击打不开！所有中文提示应放在 GUI/EXE 内部，`.cmd` 只负责安全加引号调用目标进程并打印退出码。
3. **非 ASCII / 中文与空格路径的终极解**：在中文 Windows（控制台 `65001`、系统 ACP `936`）下，`std::filesystem::path(std::string)` 必炸！Windows 工具统一使用 `-municode` `wmain` 接收 UTF-16 参数转 UTF-8，核心库统一走 `std::filesystem::u8path`（详见第 15 章）。
4. **严格隔离工具链 `PATH`**：不要把 devkitPro、MinGW-w64、Python venv、Docker 与不同版本 LLVM 全部塞进全局 `PATH` 混用！如 `FH1_SWITCH` 一样把特定上游工具链锁在项目独立 Docker 镜像内，或者在构建脚本入口显式设置局部环境变量；发包验证 Windows EXE 时则专门在**纯净 Windows-only `PATH`** 下跑自检，确保没有偷偷依赖本机某处碰巧装着的 DLL。
5. **警惕递归扫描卡死与构建目录污染**：Windows Defender 与海量生成文件（如 `FH1_SWITCH` 的 `ucode/*.json`）会让朴素 `Get-ChildItem -Recurse` 或 `os.walk` 直接超时。所有自动化巡检脚本必须显式跳过 `.git`/`build`/`out`/`ucode`/`generated`/`node_modules` 并限制遍历深度。

#### 二、CMake 与交叉链接 6 大高频故障速查表

| 报错特征 / 症状 | 根本原因 | 标准一步修复 |
| --- | --- | --- |
| **加了 `--sysroot` 后找不到 `<vector>` / `<cstdint>` 等 C++ 标准库头** | devkitA64 工具链目录结构特殊，显式 `--sysroot` 会打断 GCC 内置 C++ 头搜索路径 | 去掉 `--sysroot`，仅通过 `-I.../aarch64-none-elf/include` 等方式按需补充搜索路径 |
| **MSYS2 下 CMake Unity Build 报找不到 `/e/...` 路径** | Unity 生成的聚合文件混用了 POSIX 盘符路径与 Windows 编译器 | 构建参数强制加 `-DBRLS_UNITY_BUILD=OFF`（或对应目标关闭 `UNITY_BUILD`） |
| **`aarch64-none-elf` 链接出 `DT_TEXTREL` 或 `DT_RELR`** | 某些 `.c`/`.o`/汇编未带 `-fPIE`，或用了新式压缩重定位节 | **编译和链接双端统一强制 `-fPIE`**；构建后用 `readelf -dW` 自动断言 `0 DT_TEXTREL` 与 `0 DT_RELR` |
| **明明写了替换函数，运行期还是跳进了 `libdeko3d` / `libnx` 原实现** | 弱符号覆盖顺序错、LTO 内联/裁剪了弱定义、或符号名被 C++ mangle | 用 `nm -n` 确认覆盖符号在最终 ELF 中是强定义 **`T`**（而非 `W`/`t`），必要时改用显式链接器参数 `-Wl,--wrap=<sym>` 并提供 `__wrap_<sym>` / `__real_<sym>` |
| **`al::tss::tss()` 或线程 API 诡异返回失败码（看似 TLS 槽位耗尽）** | `DIRT2` 经典大坑：静态链接进了 Mesa 的 `threads_posix.c.o`，其 C11 `thrd_success=0` 与工具链 `thrd_success=4` 冲突！ | **先查符号归属再写 hack！** 用 `nm` 定位冲突目标文件，再用 `objcopy --redefine-syms` 将冲突库的 26 个 C11 线程符号私有重命名为 `<proj>_mesa_*` |
| **生成代码全量开 ThinLTO 爆内存或反而变慢** | 数百个重编译分块同时 LTO 会压垮链接器，且冷块内联无收益 | 先做 `PC` 采样圈定 **Top-95 最热分块**（`DIRT2`），仅对热块开 Clang 22 ThinLTO；并如实对比最终帧率（`FH1` 生成码全局 ThinLTO 实测仅 `−0.3%`） |

#### 三、大型静态重编译项目分块构建与 `--wrap` 拦截治理

当你的项目包含数百个自动生成的 `.c`/`.cpp` 文件（如 `DIRT2` 或 `FH1_SWITCH`）以及十几个第三方静态库（`SDL3`/`DXVK`/`Mesa`/`OpenAL`/`libmpv`/`curl`/`mbedtls`/`borealis`）时，建议执行以下治理规范：
- **把“上游原码”与“Switch 覆盖实现”彻底分目录**：像 `FH1_SWITCH` 的 `projects/switch-platform/src/fh1_switch_audio_update.cpp` 与 `fh1_switch_scene_cull.cpp` 一样，所有 Switch 专属调优放在独立目录，升级上游 commit 时只需最小化核对钩子签名（有 `guest_code_size + FNV-1a hash` 双校验兜底！）。
- **维护一份集中化的 `--wrap` 清单与原因注释**：每增加一个 `-Wl,--wrap=`（如 `nvGpuChannelGetErrorNotification`、`dkCmdBufBindStorageBuffers`、`dkCmdBufBindBlendStates`、`PipeNop`），必须在注释中写明**底层库版本、故障汇编证据、以及升级库版本后何时可以移除**，杜绝变成没人敢动的神秘魔法。
- **自动检查 `UNDEF` 与重定位体积**：发包脚本自动跑 `nm -u`（确保零未定义残留）与 `aarch64-none-elf-size -A`（监控 `.data`/`.rela.dyn` 异常膨胀，防止类似 `PPCFuncMappings` 独占 `16.4 MB` 却浑然不觉）。


---

<a id="chapter-03"></a>

## 第 3 章：03 · Horizon OS 内存、虚拟地址、异常、TLS、ABI、线程与生命周期

## 03 · Horizon OS 内存、虚拟地址、异常、TLS、ABI、线程与生命周期

本文完整收录 `AC-SWITCH`、`RealRacing3-switch`、`DIRT2`、`FH1_SWITCH`、`WANGAN_SWITCH_STARTER`、`LaTale-Switch`、`ani-switch`、`dust2-switch` 在 Horizon OS 底层的全部实证契约、**关键生产 C++ 代码模板**、十条内存死规矩与崩溃复盘。

---

### 一、运行模式、堆预算政策与污页过滤

#### 1.1 `AppletType` 检测与物理资源差异
`libnx` 的 `AppletType` 枚举取值与可用资源差别极大：
- `AppletType_Application = 0`（独立安装 NSP 或按住 R Title Takeover 进 hbmenu）：可用内存 ~3.2 GiB，3 个应用核（`0..2`，部分场景 4 核）。
- `AppletType_LibraryApplet = 2`（相册直接打开 hbmenu）：**仅 ~370 MiB，且常只有 2 核**（core 0 与 3）。
- `AppletType_SystemApplication = 4`。
- **工程铁律**：启动最早期即检查 `appletGetAppletType()`；遇到 `LibraryApplet` 时在分配任何渲染目标/世界内存之前弹窗提示用户切换全量应用模式（Title Takeover 或安装 NSP）。

#### 1.2 `__nx_heap_size` 写法、进程信息误判与污页过滤
- **正确写法**（`AC-SWITCH/runtime/platform/switch/ac_switch_nro.cpp`）：
  ```cpp
  // libnx 读取的是 8 字节数据对象，不是绝对链接符号！
  // 设为 0 表示按当前可用进程内存自动测量分配。
  extern "C" { std::uint64_t __nx_heap_size = 0; }
  ```
  - NRO 模式下，`hbloader` 传入的堆优先于 `__nx_heap_size`。
  - 仅在必须给非堆子系统（如 `libmpv`/NVDEC）留出大片物理空间的小型应用中才显式锁死上限（如 `ani-switch` 的 256 MiB）。重型 3D 游戏固定 512 MiB 会不够用！
- **切勿用 `Total - Used` 估算可用 malloc 余量**（`WANGAN`）：Horizon 的 `Used` 已经包含了整块预留堆（Ryujinx 跨度约 3.43 GB）；应当读取真实 newlib 堆余量并保留 **96–128 MiB 安全垫**。
- **预算双扣 OOM 教训**（`WANGAN` v7）：`VDFB` 预留 133.6 MiB 后，内核误将其从 `runtime_budget_bytes`（768 MiB）里再扣一次，导致 shader 编译要 258 KB 时只剩 142 KB，连报 19 次 `ENOMEM` 触发游戏 `jmp $`！修复：外部 GPU 租约只计入全局总预算（1.5 GiB），单次运行预算独立提至 1 GiB。
- **`IsCleanHeapRange()` 污页过滤**（`FH1_SWITCH`）：早期 Framebuffer/`nvMap`/`bsd:u` 的 `TransferMemory` 会在 newlib 空闲链表留下带 `MemAttr_IsDeviceMapped`（`attr=4`）的脏堆页；在调用 `SVC 0x77` 提升前，必须逐页调 `svcQueryMemory` 确认 `MemType_Heap && Perm_Rw && attr == 0`（最多暂存 24 块脏块推进到干净地址，用完释放）。

---

### 二、Horizon 可执行/多视图/4 GiB 虚拟内存全方案

#### 2.1 独立 NSP 自取真实 `KProcess` 句柄源码模板（`FH1_SWITCH/projects/switch-platform/src/guest_memory_switch.cpp`）
Horizon 禁止将伪句柄 `CUR_PROCESS_HANDLE`（`0xFFFF8001`）传给 `SVC 0x73–0x78`。Title-Takeover NRO 可直接从 `envGetOwnProcessHandle()` 获得；而独立安装的 NSP 中 `envGetOwnProcessHandle()` 返回 `0`。此时采用 **nx-hbloader 回环 IPC 会话技巧**（NPDM 必须声明 `SVC 0x40` 与 `0x43`！）：

```cpp
struct LoopbackProcHandleCtx {
  Handle server = INVALID_HANDLE;
  Handle result_handle = INVALID_HANDLE;
  Result recv_rc = 0;
};

void LoopbackProcHandleReceiver(void* arg) {
  auto* ctx = static_cast<LoopbackProcHandleCtx*>(arg);
  s32 idx = -1;
  ctx->recv_rc = svcReplyAndReceive(&idx, &ctx->server, 1, INVALID_HANDLE, UINT64_MAX);
  if (R_SUCCEEDED(ctx->recv_rc)) {
    HipcParsedRequest req = hipcParseRequest(armGetTls());
    if (req.meta.num_copy_handles >= 1u && req.data.copy_handles != nullptr) {
      // 内核在 IPC 复制句柄时，会把 CUR_PROCESS_HANDLE 翻译成真实的 KProcess 句柄！
      ctx->result_handle = req.data.copy_handles[0];
    }
    HipcMetadata rmeta{};
    rmeta.type = 0;
    hipcMakeRequest(armGetTls(), rmeta);
    s32 dummy = -1;
    svcReplyAndReceive(&dummy, nullptr, 0, ctx->server, 0);
  }
  if (ctx->server != INVALID_HANDLE) {
    svcCloseHandle(ctx->server);
    ctx->server = INVALID_HANDLE;
  }
}
// 主线程：svcCreateSession(&server, &client, 0, 0) -> 启接收线程 ->
// HipcMetadata{type=4, num_copy_handles=1}, copy_handles[0]=CUR_PROCESS_HANDLE ->
// svcSendSyncRequest(client) -> 缓存 result_handle 供 SVC 0x73..0x78 使用。
```

#### 2.2 五种经生产验证的 Guest 内存映射模式

| 模式 | 适用场景 | 核心 SVC / API | 关键约束与对齐技巧 |
| --- | --- | --- | --- |
| **Mode 1a: `CodeAliasSlabPool` 多视图**（`FH1`） | Switch 1 全 4.5 GiB 平坦空间 + 多视图别名（如 Xbox 360 5 视图 `0x0/A/C/E/100000000`） | `virtmemFindAslr(4.5GiB, 2MiB)` + 16 MiB 干净堆 → `SVC 0x77` (`ModuleCodeStatic`) → `SVC 0x73` (`Perm_Rw` → `ModuleCodeMutable`, 含 `BIT(23)`) → `SVC 0x74` 映射各视图 | 1 MiB 粗粒度 tile 降 `KMemoryBlock` 用量 15–35×；提升后**禁碰 `host_backing`**；禁在 `0x74` 调 `0x73`（保护/卸载用 `0x75`） |
| **Mode 1b: 单遍 `ProcessCode`**（`RR3`/`DIRT2` NRO） | Title-Takeover NRO 装载 RX/R/RW DSO 或 4 GiB x86 窗口 | `virtmemFindCodeMemory` / `virtmemFindAslr` + `SVC 0x77` + `SVC 0x73` (+ `0x74`) | `DIRT2` 合并 **2 MiB 对齐段（上限 16 MiB）**防 `0xCE01`；`RR3` 用**页合并模型**确保每页仅做 **1 次**权限切换 |
| **Mode 1c: `CodeMemory`**（`RR3` NSP / `WANGAN` Box64 JIT） | 独立安装 NSP 执行 RX 代码或动态翻译 JIT | `SVC 0x4B` (`svcCreateCodeMemory`) + `SVC 0x4C` (`MapOwner`/`MapSlave`)；或 `libnx` `jitCreate(JitType_CodeMemory)` | **系统全局上限 10 个 CodeMemory 对象**（第 11 个报 `0x0001CE01`）！`Box64` 设 `WANGAN_MAX_ARENAS=6`、首块 **112 MiB** |
| **Mode 2: Stack-Region `svcMapMemory`**（`DIRT2` NSP/Eden） | 无 `KProcess` 句柄的独立 NSP 或模拟器回退 | 查 `InfoType_StackRegionAddress/Size` → `virtmemFindStack`（试 **1280→1024→768 MiB**）→ `SVC 0x04` (`svcMapMemory`) | **必须 4 KiB 对齐**（2 MiB `memalign` 会让 `dlmalloc` 堆翻倍！）；不支持多视图别名 |
| **Mode 3: Switch 2 次世代原生后端**（`DIRT2` Switch 2） | `main.npdm` 禁 `SVC 0x77` 但放行 `SVC 0x02` | `memalign(64 KiB, 4 GiB)` → `Perm_None` → 按需 `Perm_Rw` | **mimalloc 陷阱**：`mi_arenas_page_alloc_fresh` 按 `0x10000` (64 KiB) 分派，传 2 MiB 对齐会绕过 arena，空 8.5 GiB 也失败！ |

#### 2.3 十条 Horizon 内存映射绝对禁令（实机血泪实录）
1. **不可对 `CodeMemory` slave 原地改权限**（`RR3` v11–12）：`SVC 0x73` / `0x02` 均败（`fail=22/29`）。
2. **不可把普通 `svcMapMemory` 混进 `virtmemFindCodeMemory` 区间**：报 `0x0000DC01 InvalidMemoryRange`。
3. **不可对 `AliasCode` 做二次权限变更，也不可 `None → None`**（`RR3` v16–0.18.1）：先设 `PT_LOAD` 再覆写 `PT_GNU_RELRO` 必报 `0x0000D401`。正确做法是在宿主元数据**按页合并最终权限**（4 DSO 合并出 11 段），每段仅切换一次。
4. **验证 `PT_GNU_RELRO` 必按全镜像跨度**：Android 合法将 RELRO 向上对齐跨出单个 `PT_LOAD` 尾部。
5. **严禁在 `SVC 0x77` 之后调 `armDCacheFlush(processBacking)`**（`RR3` 2026-11-03 实机崩 `esr=0x92000147`）：映射后 `processBacking` 已被内核借走脱离普通视图，必须在 `SVC 0x77` **之前** flush！
6. **严禁在权限生效后的 `AliasCode`/`ModuleCode` 上调 `armICacheInvalidate`**（会踩 `None`/gap 页故障）。
7. **严禁在 `SVC 0x74` 映射上调 `SVC 0x73`**（`FH1` Pass 31：`0xD401`）；缺页保护/MMIO 卸载必须改用 `SVC 0x75`（`svcUnmapProcessMemory`），且禁在 `0x74` 上依赖 write-watch（`gpu_d3d_list_watch=0`）。
8. **严禁在全部段映射完成前发布 `loadBias`**（`RR3` 2026-11-10 实机崩溃转储取证 复盘：`reapDetachedThreadWorker` 读未映射预留地址 `far = bias + 0x1F6D5D0`，`esr=0x92000005`！）。
9. **退出返回 hbmenu 前必须逆序全解映射**：先解全部 `SVC 0x74` → 再解 `SVC 0x78`（否则 `hbl` fatal `0xD401`）。
10. **调 `svcQueryMemory` 前必做地址范围守卫**（`0x10000 <= addr < 0x0000800000000000`），且指针合法窗口必须兼容实机非对称堆偏移 `[-4 GiB, +512 GiB)`。

---

### 三、两阶段 NEON 安全异常蹦床（`FH1_SWITCH` `exception_entry_neon.s`）

- **为什么 libnx 默认异常入口不能用于静态重编译**：Horizon 没有 POSIX `SIGSEGV`，缺页/MMIO 陷阱都走 `__libnx_exception_entry`。但 libnx 默认 crt0 只保存 `q0–q31` 供崩溃转储，**在 `svcReturnFromException(0)` (`SVC 0x28`) 返回前根本不恢复 `q0–q31`**！一旦 C++ 异常处理里编译器生成了任何 NEON 指令，被重编译的 PPC VMX/FP 状态就会被静默篡改。
- **三阶段并发安全架构**（8 个并发槽位 × 1 KiB `Fh1ExceptionFrame` + 8 × 64 KiB 处理栈）：
  1. **Phase 1（入口保护）**：判断 `kernel_ctx.pc == .Lresume_udf`。若否，用 `ldaxr`/`stlxr` 原子抢槽；**绝不触碰 `x9..x29`/`q0..q31`**，保存 `error_desc`、`slot_id`、`fpcr`/`fpsr`、全部 `x0..x30/sp/pc`、**全部 32 个 NEON 寄存器 `q0..q31`**、`pstate/afsr0/afsr1/esr/far`；把 `kernel_ctx` 改写为 `.Lstage2_trampoline` + 64 KiB 槽栈，调 `svc #0x28`。
  2. **Phase 2（C++ `fh1_exception_handler`）**：优先按 **`ESR_EL1` EC (`(esr >> 26) & 0x3F`)** 分类（Data Abort `(ec & 0x3E) == 0x24`、Insn Abort `0x20/0x21`、UDF `0x00`；仅 `esr==0` 时才退回不可靠的 `error_desc`）。先走 `RexGmFaultIn(f->far)` 懒映射（跳过显式 `kNoAccess` MMIO 页），未认领再交 `MMIOHandler` 解码 `ldr`/`str` 模拟读写并推进 `ctx.pc`；若仍未处理则落盘 `fh1_crash.log`（含 `pc_off`/`lr_off` 相对 `_start`）并调 `svc #0x26`。
  3. **Phase 3（完整还原）**：stage2 还原 `x9..x29`、`frame*` 放 `x8`，触发 **`udf #0x5245`**（`.inst 0x00005245`, `"RE"`）；Phase 1 识别后回写内核帧、直接还原 **`q0..q31` + `fpcr` + `fpsr`**，所有读取结束后才执行 `stlr wzr` 释放槽锁，最终 `svc #0x28` 恢复原故障指令！
- **链接锚点**：必加 `-Wl,-u,fh1_neon_exception_trampoline_anchor` 强迫链接器抽出目标文件覆盖 libnx 弱符号。
- **崩溃处理器铁律**（`RR3`）：严禁在 `__libnx_exception_handler` 内做堆分配（含超 SSO `std::string`）或调用 `snprintf`，只用 64 KiB 静态对齐栈 + 预开 `FsFile`（`FsWriteOption_Flush`）+ 手写十六进制格式化。

---

### 四、TLS 与跨系统 ABI 完整对照

#### 4.1 ARM64 `TPIDR_EL0` vs `TPIDRRO_EL0` 与 `.tdata` 模拟器护盾
- **Android Bionic 栈金丝雀**（`RR3`）：guest 执行 `mrs x23, tpidr_el0; ldr x8, [x23, #0x28]`。Horizon 默认 `tpidr_el0 == 0`（崩 `FAR=0x28`, `ESR=0x92000006`），而 libnx 自身 TLS 住在 `tpidrro_el0`。
  - 解法：`GuestTlsScope` RAII 守卫分配 16B 对齐 `0x100` B 块，在 `+0x28` 填随机非零金丝雀，用 `msr tpidr_el0, %0; isb` 安装、析构恢复，包住**每一个** ctor/dtor/JNI 入口及 `pthread_create` 线程蹦床。宿主线程身份键始终读取不会被覆盖的 `tpidrro_el0`。
  - 备注：`libc++_shared.so` 内 1,328 条 `paciasp` + 1,372 条 `autiasp` 在 Cortex-A57（ARMv8.0）属 NOP 空间，完全无害。
- **`.tdata` 模拟器护盾**（`FH1_SWITCH/projects/switch-platform/src/fh1_switch_main.cpp:470`）：
  ```cpp
  // Zero-pad .tdata bytes [0x010..0x210] so libnx's ThreadVars::tls_tp
  // (TPIDRRO_EL0 + 0x1F8) always has 0 at +0x1A8 (where Horizon emulators inspect
  // nn::os::ThreadType::name_pointer), avoiding invalid-pointer crashes without
  // affecting real Switch hardware (512 B per thread, zero runtime cost).
  alignas(16) __attribute__((used)) thread_local uint8_t g_tls_nn_threadtype_pad[512] = {1};
  ```

#### 4.2 i386 Variant-2 TLS & `tcbhead_t`（`WANGAN`）
x86-64 内核下 32-bit 兼容进程无法任意设 `%gs`，因此 CPU 核心必须软件模拟 `%gs` 基址、`set_thread_area(243)`、`mov %ax,%gs`（保存完整每线程 GDT）。TLS 块位于 TP 下方（`TP - l_tls_offset`）；**切记用整数 `hostptr_t` 算字节偏移**（曾因 `uint32_t* + 0x14` 写到 `+0x50` 且测试犯了同错导致 44/44 假绿！）：
- `+0x00 tcb = TP`（2,027 次引用） | `+0x04 dtv`（`DTV[modid]=TP-l_tls_offset`） | `+0x08 self = TP` | `+0x0c multiple_threads = 0`
- **`+0x10 sysinfo`** → 指向合成 `int $0x80; ret`（`cd 80 c3`）蹦床（**476 处** `call *%gs:0x10`！）
- **`+0x14 stack_guard = AT_RANDOM[0..3] | 1`**（2,234 次引用） | `+0x18 pointer_guard = AT_RANDOM[4..7] | 1`
- **跨模块静态 TLS（IE）**：`R_386_TLS_TPOFF = S_def + A - O_def`，其中 `O`、`modid` 与 `has_pt_tls` **必须**取自**定义模块**而非引用模块（否则 `librt`/`libm` 引 `errno@GLIBC_PRIVATE` 和 `libGL` 引 `_glapi_tls_Current` 全错）。

#### 4.3 Android AArch64 Bionic ↔ devkitPro Newlib ABI 差异全表（`RR3` `static_assert` 实证）
| 项 | Android Bionic (Guest) | devkitPro Newlib / libnx (Host) | 垫片方案 |
| --- | --- | --- | --- |
| `errno` (1..34 同, 35+ 岔) | `ENAMETOOLONG=36`, `ENOSYS=38`, `ENOTSUP=95`, `ETIMEDOUT=110` | `91`, `88`, `134`, `116`（`ECONNREFUSED=111` 相同） | `bionic_errno.hpp` 转换 |
| `struct stat` | 128 B: `st_dev@0x00`, `st_ino@0x08`, `st_mode@0x10`, **`st_size@0x30 (i64)`**, `st_blksize@0x38`, `st_blocks@0x40`, `st_atim/mtim/ctim@0x48/58/68` | 完全不同（错读 `st_size=0` → `mmap EINVAL`） | `writeBionicStat()` |
| `struct dirent` | 280 B: `d_ino@0x00 (u64)`, `d_off@0x08`, `d_reclen@0x10`, **`d_type@0x12`**, **`d_name@0x13`** | 260 B: **`ino_t` 仅 2 字节！** `d_name@0x03`（偏移错 **16 B**！） | `BionicDirent` + 16 槽池 |
| `__sF` (`FILE`) | 3 个连续对象，各 **`0x98` (152) B** | `_reent->_stdin/_stdout/_stderr` | `bionicStandardFilesStorage[3*0x98]` |
| `struct statfs` | 120 B `BionicStatfs` | `statvfs` | `bionicStatfs()` |
| `syscall()` | `SYS_futex=98`, `SYS_gettid=178` | Horizon SVC | `svcWaitForAddress`/`svcSignalToAddress`/`svcGetThreadId` |
| `sysconf()` | `CLK_TCK=0x06`, `PAGESIZE=0x27/28`, `NPROCS=0x60/61` | 枚举不同 | 返 `100`, `0x1000`, `4` |
| `getauxval()` | `AT_PAGESZ`, `AT_HWCAP`, `AT_HWCAP2` | 缺失 | `0x1000`, `0xFF` |
| `AT_FDCWD` | `-100` | `-2` | 同时接受两者 |
| `setjmp`/`longjmp` | Android `jmp_buf` | Newlib `jmp_buf` | 手写 AAPCS64 `guest_jump_asm.s`（`bti c`, 168 B） |
| `sscanf` / `strto*` | 未 `\0` 结尾文本缓冲 | `__svfscanf_r` 越界扫描卡死 120s！ | 512 B 可读性检查 + 上限拷贝 |
| `std::string` (64-bit) | libc++ **24 B**（短串 ≤22B，长串 `cap\|1, len, ptr`） | libstdc++ **32 B** | 用 guest `operator new` 分配 |
| `mmap` / `munmap` | 匿名与文件映射 | 无 POSIX `mmap` | `memalign(0x1000)` + `lseek`/`read` + 512 槽，拒 `PROT_EXEC` |

#### 4.4 Linux i386 ↔ Horizon 系统调用陷阱（`WANGAN`）
- **严禁混用 x86-64 系统调用号**：i386 `mmap2=192`（非 9）、`rseq=386`（非 345）、`arch_prctl=384`、`fstatat64=300`、`statx=383`、`gettid=224`、`set_thread_area=243`、`clock_nanosleep=267`、`futex=240`、`socketcall=102`、`getcwd=183`、`mkdir=39`。
- **`ugetrlimit(191)` 栈溢出**：写 16B `rlimit64` 替代 8B i386 `rlimit`（infinity `0x7FFFFFFF`）直接踩爆上方 8B 处的栈金丝雀！
- **`clone(120)` 参数序**：i386 是 **`esi=tls, edi=child_tidptr`**（与 x86-64 相反！）；子状态 `ck` 必须 `memset(&ck, 0)`，否则栈垃圾 `wait_pending` 劫持 `epoll_wait` 返回 PID 1000 崩空指针。
- **HOS 时钟 ID ≠ Linux vvar 槽**：libnx `CLOCK_REALTIME=1`, `CLOCK_MONOTONIC=4`，Linux vvar 槽为 `0`/`1`。
- **`mmap2` 返回 `>= 0x80000000`**：按 `int32_t` 为负！必须按 **`(uint32_t)ret >= 0xfffff001u`** 判错。
- **POSIX MQ**：`nanosleep` 返回一次不等价绝对 deadline 到期；Linux 宿主测试前后清空全局 `/dev/mqueue/*`（上限 10 队列）。最低空闲 fd 复用从 `0` 开始；`sched_get_priority_min/max` 返 `160/159`（`SCHED_OTHER=0`）防 `MUCHA_initialize` 报 `EINVAL`。

---

### 五、线程、同步、时钟与栈安全

1. **核心与优先级映射**（`FH1`）：6 硬件线程折叠至 3 应用核 `1ULL << (guest_cpu % 3U)`；优先级映射钳制在 **`[0x1E..0x36]`**（绝不落入最低 `0x3B` 饿死）；stack 限制 `[512 KiB, 2 MiB]`。
2. **`libnx 4.12` 缺 `__syscall_thread_detach`**：`pthread_detach()` 必返 `ENOSYS=88` 令 `std::thread::detach()` 直接 `std::terminate()`！必须自供强符号 `__syscall_thread_detach(pthread_t)`，由 prio `0x3B` / 32 KiB 栈的零 CPU `svcWaitSynchronization` 回收线程自动 `pthread_join()`。
3. **线程栈溢出案例**（`RR3` v0.27.2）：`alertPumpWorker` 遗留 16 KiB 栈，GCC 内联 `5.5 KiB` 局部缓冲进 `resolvePathImpl` → 单帧 **`8,272 B`** 爆栈！修复：统一升至 **`256 KiB` (`0x40000`)** 并给大缓冲函数加 `[[gnu::noinline]]`（`8,272 → 2,640 B`）。
4. **锁与死锁治理**：
   - `pthread_cond_wait` 锁序反转（`RR3`）：持 guest 互斥锁时每秒抢全局表锁会与 census 死锁 → 入口加锁一次，1s `timedwait` 循环**纯无锁**（原子 `pendingSignals` 仅在 `activeWaiters > 0` 时递增，保 POSIX 无记忆语义）。
   - 自旋锁饿死（`LaTale` Wave 14）：Horizon 跨优先级线程用自旋锁会活锁，改 `std::mutex`。
   - 内核对象析构放锁外（`FH1`）：`ObjectTable::ReleaseHandle` 锁内摘链、锁外 `Release()`。
5. **ARM64 汇编 Fiber**（`FH1`）：`REX_FIBER_STACK_SWITCH=1` 直接切栈，绕开 `ucontext`/`sigprocmask`。
6. **时钟溢出与 `timegm`**（`FH1`）：`CNTVCT_EL0` (~`19.2 MHz`) 拆 `secs = ticks/freq; rem = ticks%freq; secs*1000 + (rem*1000)/freq` 防 64-bit 溢出；补 newlib 缺失的 `timegm()`（Howard Hinnant 算法）。留意 `LaTale ISS-012` 的 `timeGetCurrentTime(TimeType_UserSystemClock)` 校准。

---

### 六、干净退出、休眠恢复与 APM / 时钟控制

#### 6.1 `ani-switch` v28.1 蓝灯卡死强制退出顺序
**根因**：`appletUnlockExit()` 写在了 `userAppExit()`（`main()` 返回**之后**才运行），libnx `applet.h` 强制要求**必须在 `main()` 返回之前调用**！否则 15s 超时强杀锁死进程致 HOME 蓝灯永久卡死。
**标准顺序（全在 `main()` `return` 前执行）**：① 停后台播放与拉取（仅停播 + `mpvSetWakeupCallback(nullptr)`，勿调 `mpvTerminateDestroy` 防视图/静态析构 UAF）；② 置 `g_shuttingDown` 有界等在途线程（如 1500 ms）；③ **调 `appletUnlockExit()`**；④ 若有分离线程存活，**绝不调 `socketExit()`/`romfsExit()`**，交内核回收。

#### 6.2 `ExistingNvReference`、`SelfExit` 与 Sphaira 归还
- `AC-SWITCH`：`consoleInit` → 立即 `consoleUpdate` → 移交 `deko3d` 前用 RAII `ExistingNvReference` 借用活跃 NV 引用 → `consoleExit()`（置 `g_console_released=true`）→ `deko3d` 获取引用 → 释临时引用；若异步日志退出时尚有未落盘债务，直接 `svcExitProcess()`。
- `DIRT2`：正常退出切回 SDL 主线程走 `SelfExit`（applet exit mode 1）；返回 Sphaira 前校验 8 MB `TransferMemory` 全归还 `Perm_Rw`。
- `LaTale`：`OnFocusState` → `PersistThenSuspend`（先存档再冻钟，去重）；`OnResume` → `ResumeAndDropTime`（丢弃休眠 delta 防快进）。

#### 6.3 官方 APM 钩子源码与 `FastLoad` 禁令（`FH1_SWITCH/projects/switch-platform/src/fh1_switch_main.cpp:414-434`）
```cpp
void OnSwitchAppletHook(AppletHookType hook, void* param) {
  auto* st = static_cast<AppletHookState*>(param);
  if (!st) return;
  if (hook == AppletHookType_OnExitRequest) {
    if (st->app_ctx) st->app_ctx->QuitFromUIThread();
  } else if (hook == AppletHookType_OnResume ||
             (hook == AppletHookType_OnFocusState &&
              appletGetFocusState() == AppletFocusState_InFocus)) {
    // 退出 FastLoad、Sleep/Wake 或 HOME 返回均会重置 APM 档位，必须重新下发！
    if (st->apm_ok && st->gpu_boost) {
      st->reboost_pending.store(true, std::memory_order_release);
    }
  }
}
```
- **严禁渲染/解码期开 `ApmCpuBoostMode_FastLoad`**（压死 GPU 至 **76.8 MHz**！）。
- 官方 `apmSetPerformanceConfiguration` 推荐档：掌机级联试 **`0x92220007`**（1020 CPU / **460.8 GPU** / 1600 EMC）→ `0x92220008`（460.8 / 1331）→ `0x00020004`（384 / 1331）；底座 **`0x00020004`**（1020 / **768 GPU** / 1600）。
- 超频兼容（`dust2-switch`）：HOS `<8.0.0` 用 `pcvSetClockRate`，HOS `>=8.0.0` 用 `clkrstOpenSession`/`clkrstSetClockRate`，退出恢复默认。


---

### 补充专题：Horizon OS 线程调度、异常蹦床、TLS 隔离与内存映射实战细则

Switch 的 Horizon OS（简称 HOS）既不是标准 Linux，也不是标准 Android。把桌面或移动平台代码搬上来时，绝大多数“莫名其妙的死锁、段错误、异常无法恢复、退出报系统错”都源于对 HOS 底层契约的误解。本节补充一套经过全项目血泪验证的底层避坑细则。

#### 一、应用可用核心、线程优先级与合作/抢占调度纪律

1. **只有 3 颗应用核（Core 0 / Core 1 / Core 2）**：Core 3 保留给系统服务与 OS 线程。把桌面上“开 6 个工作线程 + 1 个渲染 + 1 个音频 + 2 个 IO”的拓扑照搬过来，在 Switch 上必然造成严重的跨核迁移与抢占抖动！
   - `DIRT2` 的失败教训：紧凑 5-worker 图直接在加载期死锁；4-sim-worker 图实测**慢 28.5%**。
   - `FH1_SWITCH` 的实测纠偏：把桌面有效的 `gpu_record_thread=1` 强行带到 Switch 上反而制造了 `step_gate` 争用；最终将全部工作线程优先级钳制在 **`[0x1E..0x36]`** 安全区间并回归单线程直录，才跑稳 47.4–48.0 FPS 实机与 60.0 FPS 模拟器。
2. **禁止使用朴素 `std::thread::detach()`**：在 devkitA64 / `libnx` 下，`pthread_detach` 会无条件返回 `ENOSYS (88)`，触发 C++ 运行时的 `std::terminate()`！更致命的是，如果主线程返回而分离线程仍在运行，Homebrew Loader 会直接卸载 `.nro` 映射导致正在跑的线程瞬间 `Instruction Abort` 崩溃。**解法**：改用 `libnx` 原生 `threadCreate` / `threadStart` / `threadWaitForExit` / `threadClose`，配合静态对齐栈或显式 ≥1 MiB 大栈（防止解析深层数据时踩爆 `libnx` 默认小栈，参考 `ani-switch` v30 与 `AC-SWITCH mod_import_menu.cpp`）。
3. **绝对不要用 `svcExitProcess()` 执行正常退出**：跳过 AM（Applet Manager）的 `SelfExit` 通知会直接弹出 HOS 系统错误框。正常退出必须通过 `appletMainLoop()` 收尾、在主线程完成资源/线程/日志清理、于 `main()` 返回前执行 `appletUnlockExit()`（走 applet exit mode 1）。
4. **休眠/切出 HOME 必须重下发 APM 时钟**：很多开发者只在启动时调一次 `apmSetCpuBoostMode` / `clkrst`，结果玩家按一下 HOME 回桌面再切回来，GPU 就悄悄掉回了低频档。务必在 `OnSwitchAppletHook` 监听 `AppletHookType_OnResume` / `OnFocusState`，在恢复焦点时重新确认并下发目标性能档，**且绝不能让 `ApmCpuBoostMode_FastLoad` 残留在渲染期（会把 GPU 锁死最低频！）。**

#### 二、动态重编译/重托管的 SVC 页保护与 NEON 异常蹦床

对于需要虚拟地址空间保护、写监视（write-watch）或客体信号模拟的项目（如 `FH1_SWITCH`、`DIRT2`、`RealRacing3-switch`），必须严格对齐以下 3 条红线：

1. **清楚区分 `SVC 0x73`、`SVC 0x74` 与 `SVC 0x77` 的互斥边界**：在 HOS 中，不同的别名映射与内存状态属性不可随意混搭。例如 `FH1_SWITCH` Pass 31 确认 **`SVC 0x73` 在 `SVC 0x74` 映射路径下不可用做页监视**，这直接导致依赖页监视的 `d3d_slice=2` 在 Switch 上退化成慢速逐字比较，必须果断关闭。
2. **内存池分配对齐守则**：
   - 在 Switch 1 `svcMapMemory` 路径中，盲目给 `dlmalloc` 上 **2 MiB `memalign`** 会产生巨大对齐空洞，直接让堆消耗翻倍。
   - 在 Switch 2 `mimalloc` 路径中，请求 **`>64 KiB` 对齐**会直接旁路预管理 Arena，在明明还有 **8.5 GiB 空闲内存**时返回 `nullptr`！
3. **三阶段 NEON 异常蹦床与线程局部保存区**：当异常处理器接管客体空指针/页故障或进行跨 ABI 回调时，必须完整保存/恢复通用寄存器与 `v0..v31` NEON 向量寄存器，绝不能假设编译器不会在异常处理路径上踩坏浮点状态；在 Android Bionic `.so` 重托管中，还必须预留充足的 TLS 槽位对齐区（如 `g_tls_nn_threadtype_pad[512]`）防止客体与宿主对 `tpidr_el0` 偏移的读写互相覆盖。

#### 三、Bionic / Linux / Win32 → HOS/Newlib ABI 易错陷阱核对表

| 源 ABI 契约 | HOS / Newlib 陷阱 | 必须手写/拦截的正确行为 |
| --- | --- | --- |
| **Bionic `__atomic_cmpxchg`** | 返回值语义与直观相反 | **返回 `0` 代表 SUCCESS**（非 0 代表失败），绝不可直接映射到 C++ `compare_exchange` 的 `bool`！ |
| **Bionic `__atomic_inc`/`__atomic_dec`** | 容易误返回新值 | 必须返回**操作前的旧值**（`fetch_add(1)` / `fetch_sub(1)`） |
| **Win32 `SleepEx(0, TRUE)`** | 客体高频空转轮询直接烧干 1 颗 A57 核心 | 替换为可调微秒休眠（如 `render_idle_sleep_us=200` 或 `20`），把渲染 CPU 从 `839 ms/s` 压到 `242 ms/s` |
| **POSIX `WaitMultiple` 轮询** | 1 ms 轮询白耗唤醒开销 | 改为事件驱动等待对象（`rexglue` E1 `#463`），轮询线程 CPU 从 `30 → 2 ms/s` |
| **Win32 `CRITICAL_SECTION`** | 跨核自旋过长或每调一次 `mutex` 进内核 | 先读后暂停 + 有界自旋（`4c77124`），高热点改为 `FastRecursiveMutex` |
| **C11 `thrd_success`（跨静态库）** | Mesa 内部定义为 `0`，工具链定义为 `4` | `objcopy --redefine-syms` 私有重命名冲突库的线程符号 |
| **i386 TLS (`%gs:`/`%fs:`)** | AArch64 无对应段寄存器 | 由 `WANGAN` 自研加载器维护每线程虚拟段基址指针并绑定固定寄存器/TLS 槽 |


#### 四、实机独立安装版 NSP 启动崩溃隐藏大坑：`SessionCountMax = 1` (`0x00010801`) 与强符号 `__appInit()` 抢先自取句柄（`FH1_SWITCH` Pass 34b）

当项目从 hbmenu Title-Takeover `.nro` 走向**真机 HOME 图标独立安装 `.nsp`**，且运行时需要通过回环 IPC（`svcCreateSession` + `svcSendSyncRequest` 传递 `CUR_PROCESS_HANDLE`）自取真实 `KProcess` 句柄来执行 `SVC 0x74/0x77` 多视图内存映射时，会撞上一个在模拟器上几乎从不触发的实机独占启动秒崩：

- **故障现象与根因**：Horizon OS 内核为标准零售应用（`ResourceLimitGroup_Application`）分配的 **`LimitableResource_SessionCountMax` 额度仅有 `1` 个**！而 `libnx` 默认的弱符号 `__appInit()` 一上来就会调用 `smInitialize()`（底层 `svcConnectToNamedPort("sm:")`），直接占满 `1/1` 的会话限额；等到进入 `main()` 再调用 `svcCreateSession` 创建回环会话时，实机内核必然立刻返回 **`0x00010801`（`ResultLimitReached`）** 导致映射失败秒退！
- **唯一根治配方（四件套缺一不可）**：
  1. **覆盖强符号 `extern "C" void __appInit(void)`**：在调用 `smInitialize()` **之前**（此时会话占用为 `0/1`），先执行 `fh1_acquire_own_process_handle_early()` 完成回环 `KProcess` 句柄提取，并**当场 `svcCloseHandle` 关闭回环 Server/Client 两端会话句柄**，把 `SessionCountMax` 额度归还到 `0/1`，随后再按标准顺序初始化 `smInitialize()` / `fsInitialize()` / `hidInitialize()`；
  2. **`main.npdm` 必须分配非零 `system_resource_size`**：将 `main.npdm` 偏移 `0x14` 处的 `system_resource_size` 设为 **`0x1000000`（`16 MiB`）**，供内核为独立 NSP 进程建立海量别名页表；
  3. **补齐 SVC 白名单**：NPDM 必须同时放行 `svcCreateSession (0x40)`、`svcReplyAndReceive (0x43)` 与 `svcFlushDataCache (0x2B)`；
  4. **NACP 双字节确认**：成品回读确认 `control.nacp[0x3035] == 0x00`（禁自动录像）且 `control.nacp[0x3027] == 0x00`（`AddOnContentRegistrationType = AllOnLaunch`）。


---

<a id="chapter-04"></a>

## 第 4 章：04 · 图形后端、`libdeko3d 0.5.0` 汇编级硬 Bug、Mesa/DXVK/NVK 与色彩着色器

## 04 · 图形后端、`libdeko3d 0.5.0` 汇编级硬 Bug、Mesa/DXVK/NVK 与色彩着色器

本文完整收录 各移植工作区 全部 Switch 项目的图形后端选型、M4-03 NVDRV 重大归因纠偏、**`libdeko3d 0.5.0` 实机 `--wrap` 修复源码**、Pass 32 实机右侧 2/3 白闪四根因、Mesa/EGL/GLES2/DXVK/NVK/VDFB/Borealis 驱动踩坑、`uam`/`SPIRV-Cross`/`gp4glsl` 编译器陷阱、色彩与阴影摩尔纹负控，以及跨项目实测帧率对照表。

---

### 一、Switch 五大图形后端深度选型矩阵

| 后端 | 代表项目 | 适用优势 | 核心限制与必做工程改造 |
| --- | --- | --- | --- |
| **`deko3d`（Maxwell 原生）** | `AC-SWITCH`, `FH1_SWITCH`, `DIRT2`（备） | 最低 CPU 提交损耗、精准控制压缩/描述符/屏障/RT 别名、零 GL 翻译层 | 必须修复 `libdeko3d 0.5.0` 的 6+ 处实机/汇编级 Bug；Eden/Citron 首提交崩 `maxwell_3d.cpp`，真 GPU 画素回读必须用 **Ryujinx Vulkan** |
| **Mesa Nouveau OpenGL / GLES2 (EGL)** | `RR3`, `dust2-switch`, `ani-switch`, `WANGAN` | 上手快、直接跑 GL/GLES/Borealis/Cg→GLSL、Eden/Citron/实机通吃 | CPU 驱动开销显著高于 `deko3d`；`eglCreateContext` share=`NULL` 缺陷；实机 NVN 禁 surfaceless；无 MSAA/AUX 需自建 VDFB |
| **DX11 → DXVK 3.1.1 → Mesa NVK 26.2.4** | `DIRT2`（主） | 完整覆 DX11 语义、运行期 DXBC→SPIR-V→NIR/NAK | Switch 1 必须关磁盘 shader cache；须重命名 `libvulkan.a` 内 26 个 C11 碰撞符号；易受 CPU 瓶颈限制 |
| **`block-linear-720p` 软光栅直出** | `LaTale-Switch` | `--wrap=nwindowConfigureBuffer/QueueBuffer` + 双线程 NEON 64B 打包，零 GPU 驱动风险稳 60 FPS | 仅适合 2D 精灵/UI 场景（512B 块加载 30→8 条指令，`prepare` 0.33 ms、`render` 3.72–5.79 ms） |
| **Switch 2 `NextGenVK` (`libnextgen`)** | `DIRT2` Switch 2 | 原生 Vulkan、1.7 GHz Cortex-A78C、6 核 | NRO 与 Switch 1 完全不兼容（`Dirt2.nro` 163 MB 为 Switch 2 专版！） |

---

### 二、`libdeko3d 0.5.0` & Tegra X1 实机硬 Bug 与 M4-03 归因纠偏大全

#### 2.1 M4-03 重大归因纠偏：绝勿盲目怪模拟器 "NVDRV STUBBED"（`WANGAN`）
在 `WANGAN`、`FH1`、`AC-SWITCH` 三个项目中，Citron（`0237a9b88`）和 Eden（`v0.2.1`）在崩溃前都会输出 `Service.NVDRV Initialize: (STUBBED)` 且默认 `log_filter="*:Info"` 屏蔽了 `nvmap` Debug 日志，导致多份文档一度误判“模拟器未实现 NVDRV 所以跑不了 deko3d”。**反汇编 libnx 后彻底推翻该归因，实锤为 10 个用户态参数与旧库缺陷**：

1. **`nvMapCreate` 用户态对齐检查（`0x1759` = 5977）**：在任何 NVDRV ioctl 发出**之前**，libnx 用户态就拒绝 `size == 0`、`size % 0x1000 != 0` 或 `cpu_addr % 0x1000 != 0`！由于 `.dksh` 大小常为 `0x100` 倍数（512..2816 B），8 个 `dkMemBlockCreate` 里有 5 个稳定失败。正解：代码段尾部加 `DK_SHADER_CODE_UNUSABLE_SIZE (0x400)` 并向上对齐 `DK_MEMBLOCK_ALIGNMENT (0x1000)`。（*附带纠偏：`Code|CpuCached|GpuCached` 并非非法 flag！*）
2. **`CmdBuf` 未喂命令内存**：`dkCmdBufMakerDefaults` 不会自动分配命令内存，首调 `dkCmdBufBindShaders` 即在 `CmdBuf::requestCmdMem` 崩。必调 `dkCmdBufAddMemory(cmdbuf, cmdMem, 0, 16*1024)`。
3. **误把资源 memblock 喂给 `dkCmdBufAddMemory`**：此举会把**命令写指针**重定向到 UBO/描述符内存，用 GPU 命令字直接覆写 UBO 前 20 字节！资源一律只走 `dkCmdBufBind*`。
4. **VI 与 Swapchain 生命周期冲突**：在 `nwindowGetDefault()`/`dkSwapchainCreate` 前绝不可 `viCloseDisplay(); viExit()`；Swapchain 必须在 `dkQueueCreate` 之前创建。
5. **UBO 256 字节对齐**：有效长度按 256B 对齐（如 `512 B`），`CpuUncached|GpuCached`，保证 `memset`/`flush` 大小一致。
6. **旧 Docker 镜像 `libdeko3d.a` 缺 `pitchStride` 自动计算**：`devkitpro/devkita64:20260219` 内置 2023-11-26 版（`4d7bbd6`），缺上游 2024-09-29（`bcf946e`）修复。未显式填写 `ilm.pitchStride = width * bpp` 时 `m_storageSize` 算出 **`0`** → `0x1759`！
7. **`dkCmdBufCopyBufferToImage` 的 `dstRect == NULL` 崩溃**：Release 版 `-ldeko3d` 剥离了 `DK_DEBUG_BAD_INPUT`，传空直接解引用崩溃；必传非空 `DkImageRect{0,0,0,w,h,1}`。
8. **`DkCopyBuf.rowLength` / `imageHeight` 单位是字节而非像素**：传像素导致 4× 行重叠，回读仅盖 25.1%（720 行里的 180 行）；传 `0, 0` 以使用库内精确回退。
9. **`dkDepthStencilStateDefaults()` 与官方 SDK `nn::gfx` 默认相反**：`deko3d` 默认**开启深度测试与写入**，而 `nn::gfx` 默认 OFF/OFF！绑定无深度附件的 RT 且漏绑深度状态会静默画空。此外 `nn::gfx` 默认深度范围为 `[0,1]`，混色常量 Alpha 默认 `1.0`（非 GL 的 `0`）。
10. **`uam_layout.py --emit-c` 越界与矩阵列主序**：`k_m0[]` 单独发 1 元数组却传 `len(members)` 致越界；列主序 mat4 元素 `(2,2)` 在偏移 `+40` 而非 `+32`。

#### 2.2 `libdeko3d 0.5.0` 实机 `--wrap` 修复源码（`FH1_SWITCH/projects/switch-platform/src/deko3d_command_processor.cpp:398-466`）
以下三段经过反汇编核实与实机验证的 `--wrap` 补丁，**建议作为所有 `libdeko3d 0.5.0` 项目的标配**：

```cpp
// 1) 清零 NvNotification，防模拟器桩函数未写入时 Queue::checkError() 误读栈垃圾报 GPU fault
extern "C" Result __real_nvGpuChannelGetErrorNotification(NvGpuChannel* c, NvNotification* notif);
extern "C" Result __wrap_nvGpuChannelGetErrorNotification(NvGpuChannel* c, NvNotification* notif) {
  if (notif) *notif = NvNotification{};
  return __real_nvGpuChannelGetErrorNotification(c, notif);
}

// 2) 补齐 dkCmdBufBindStorageBuffers 遗漏的 PipeNop (0x8000068B)
//    libdeko3d 0.5.0 在 BindTextures/BindImages/PushConstants 中都发了 PipeNop，唯独 SSBO 漏发！
//    m_cmdPos @ +112, m_cmdEnd @ +120 已通过反汇编 libdeko3d.a 确认。
extern "C" void __real_dkCmdBufBindStorageBuffers(DkCmdBuf obj, DkStage stage,
                                                  uint32_t firstId, DkBufExtents const buffers[],
                                                  uint32_t numBuffers);
extern "C" void __wrap_dkCmdBufBindStorageBuffers(DkCmdBuf obj, DkStage stage,
                                                  uint32_t firstId, DkBufExtents const buffers[],
                                                  uint32_t numBuffers) {
  __real_dkCmdBufBindStorageBuffers(obj, stage, firstId, buffers, numBuffers);
  if (!obj || stage >= DkStage_Compute || numBuffers == 0) return;
  auto* raw = reinterpret_cast<uint8_t*>(obj);
  uint32_t*& cmd_pos = *reinterpret_cast<uint32_t**>(raw + 112);
  uint32_t* const cmd_end = *reinterpret_cast<uint32_t* const*>(raw + 120);
  const uint32_t nwords = 2u + numBuffers * 4u;
  if (!cmd_pos || !cmd_end || cmd_pos >= cmd_end) return;
  uint32_t* base = cmd_pos - nwords;
  if ((base[0] & 0xFFFFu) == 0x0E06u && (base[1] & 0xFFFFu) == 0x08E4u) {
    std::memmove(base + 2, base + 1, static_cast<size_t>(nwords - 1u) * sizeof(uint32_t));
    base[1] = 0x8000068Bu;  // CmdInline(3D, PipeNop{}, 0)
    cmd_pos += 1;
  }
}

// 3) 修复 libdeko3d 0.5.0 Bug A (<dkCmdBufBindBlendStates>+0xc0: `stp w1, w6, [x4, #20]`)：
//    把 dstColorBlendFactor (w6) 错写进了 0x786+i*8 (DST_ALPHA)！
extern "C" void __real_dkCmdBufBindBlendStates(DkCmdBuf obj, uint32_t firstId,
                                               DkBlendState const states[], uint32_t numStates);
extern "C" void __wrap_dkCmdBufBindBlendStates(DkCmdBuf obj, uint32_t firstId,
                                               DkBlendState const states[], uint32_t numStates) {
  __real_dkCmdBufBindBlendStates(obj, firstId, states, numStates);
  if (!obj || !states || numStates == 0) return;
  auto* raw = reinterpret_cast<uint8_t*>(obj);
  uint32_t* const cmd_pos = *reinterpret_cast<uint32_t* const*>(raw + 112);
  if (!cmd_pos) return;
  uint32_t* base = cmd_pos - numStates * 7u;
  for (uint32_t i = 0; i < numStates; ++i) {
    const uint32_t expected_hdr = 0x20060000u | ((0x781u + ((firstId + i) << 3)) & 0x1FFFu);
    if (base[i * 7u + 0u] != expected_hdr) continue;
    const uint32_t dst_a = static_cast<uint32_t>(states[i].dstAlphaBlendFactor) & 0x3Fu;
    base[i * 7u + 6u] = (dst_a > 0x1Fu) ? ((dst_a & 0x1Fu) | 0xC000u) : dst_a;
  }
}
```

#### 2.3 `libdeko3d 0.5.0` 另四项致命硬件 Bug 与 Pass 32 右 2/3 白闪合修
1. **`setup3DEngine()` 从未启用 per-target 独立 Alpha (`0x780..0x7B8`)**：虽开了 `0x4B9` 却没写 `SET_BLEND_PER_TARGET_SEPARATE_ALPHA[0..7]` (`0x80010780 + i*8`) → 每帧开头手动发射这 8 个内联词（`EmitSeparateAlphaBlendEnable()`）。
2. **`dkImageLayoutInitialize` `h_blk ∈ {6,7,8}` 2× 显存越界**：非 3D block-linear 贴图 mip-0 块高 `6/7/8`（如 `1024×32` BC4 HUD 条、`32×32` BC3 按钮、`32×8` RGBA8）时，TIC/CopyEngine 置 `m_tileModeY=1` 而 `calcLevelOffset` 缩回 `0`，导致 **2× VRAM 踩邻图**（表现为转速表旁 4 条彩虹噪点条和黑框！）→ 凡 `dst_h_blk <= 8u`（含 `256×1` Gamma LUT）一律强制 `DkImageFlags_CustomTileSize | DkTileSize_OneGob`。
3. **3D LUT 上传兼容**：`DkImageType_3D` 强开 `DkTileSize_OneGob` 并按 2D CopyEngine 逐 Z 切片上传（`SET_DST_LAYER=0`），规避 Ryujinx 忽略 3D DMA `SET_DST_LAYER`，真机 100% 精确。
4. **Pass 32 实机右侧 2/3 间歇性白闪（四根因合修）**：
   - **`direct_ubo=0`（回退内联 `0x8e4`）**：直写 `CpuUncached` DRAM 绕过 `0x8e4` 预热导致 Tegra X1 SMM C$ 未命中；改为 `dkCmdBufPushConstants`（2048 B 分块），`IssueSwap`/`PerformCopyResolve` 32 B 常量永远内联 `0x8e4`。
   - **拆分 `0x90110369` 着色器屏障**：单次 `DkBarrier_Full` 合并 `Shader` 会把 SMM Shader/IMC 无效化发射在 `L2_SYSMEM_INVALIDATE` **之前**！必须拆成两句：
     ```cpp
     dkCmdBufBarrier(cb, DkBarrier_Full, DkInvalidateFlags_Image | DkInvalidateFlags_Descriptors | DkInvalidateFlags_L2Cache);
     dkCmdBufBarrier(cb, DkBarrier_None, DkInvalidateFlags_Shader);
     ```
   - **Cortex-A57 写合并排空**：每次 `dkQueueSubmitCommands` 前必插 `__asm__ volatile("dsb st" ::: "memory")`（`DrainCpuWriteCombining()`）。
   - **LDR `RGB10A2_Unorm` 关 `HwCompression` + 守卫 `DiscardColor` + `gamma_lut_mutex_`**：重 HDR/Depth 保留 64 KiB 大页 `HwCompression`，仅关最终 LDR 呈现面压缩；`dkCmdBufDiscardColor(0)` 严格限于 `tiled_cache_enabled_ && tiled_cache_active_ && !rt->hw_compressed && w>=640 && h>=360`；加递归锁护住全部 6 个 `DC_LUT_*` (`0x1921..0x1927`)。
5. **共享 Arena / Slab Pool（防 2,048 `DkMemBlock` 上限）与 Citron MME**：
   - `AC-SWITCH` Laguna Seca 在一块网格建一个 `DkMemBlock` 时于 **`2048 / 3710`** 闪退；改单个不可变共享 `ImmutableMeshArena`（220 MB）后全通；`FH1` 用 16 MiB Slab Pool（上限 24 块）规避 `nvMapCreate` 1.9 ms/次开销。
   - Citron `dkQueueCreate` `0xC0000409`：用 `--wrap=nvIoctl`/`nvIoctl2` 重写首次 `FillRegisters` 宏上传（`0xc018481b`）为单块 8,192 B；且牢记 **`dkQueueWaitIdle` 返回 `void` 会吞失败**，释放命令内存前必 signal 并等待非空 `DkFence`！

---

### 三、Mesa / EGL / GLES2 / DXVK / NVK / VDFB / Borealis 踩坑全集

#### 3.1 Switch Mesa / EGL / GLES2（`RR3`, `dust2-switch`, `WANGAN`）
- **禁同进程 `consoleInit/Exit` → EGL**：实机必崩 **`0x2B59` `BadGfxDequeueBuffer`**（`RR3` 0.18.3–0.18.7，即使 `envSetNextLoad` 也复用同进程）。
- **实机 NVN 禁 surfaceless `eglMakeCurrent`**：模拟器/软件 Mesa 能过，**真机 NVN 内核级崩溃**！在无上下文时让 `__wrap_glGetString` 直接返回 `"OpenGL ES 3.2 Mesa 20.1.0-rc3"` 与 `"OpenGL ES GLSL ES 3.20"`。
- **`GL_RENDERER` 身份伪装**（`RR3`）：原生 `"nouveau"/"NV120"` 被 `0x12afd94` 判为 GPU ID `0` 卡死加载屏；伪装 `"PowerVR Rogue GE8320 (Mesa 20.1.0-rc3)"` 得 ID `4`！
- **Switch Mesa `eglCreateContext` 共享上下文 Bug**（`WANGAN`）：原库传 `NULL` 致子上下文看不到主纹理 → 用 ABI 严格一致的 `libEGL-share.a` 替换 711 个成员中的 1 个。
- **Owned VDFB**（`WANGAN`）：Switch EGL 仅 7 个非 MSAA 且无 AUX 配置，原生 `glAccum` 失效 → 建共享 `DrawableStorage`（152 B/px，10 FBO，4× MSAA + FP32 ping-pong accum）+ `wangan_vdfb_is_owned_name()` 防 guest FBO ID 撞车。
- **Mesa CSO 顶点缓冲空指针崩溃**（`WANGAN`）：`pipe_vertex_buffer_unreference()` 后漏 2 行 `memset` `vertex_buffer0_current`，致 meta save/restore 时 `is_user_buffer=true, user=NULL` 崩 Nouveau。
- **其他 GL 契约**：`VI 0x1272 AlreadyOpened`（EGL 打开默认 NWindow 后禁再调 `viOpenDefaultDisplay`）；`glBufferData(size>0, NULL)` 合法不可拒；`glGetTexParameteriv` 须白名单定长 `pname` 防栈 `values[4]` 溢出；`glDepthRangedNV` 拒 `-0`/Inf/NaN。

#### 3.2 DX11 → DXVK 3.1.1 → Mesa NVK 26.2.4（`DIRT2`）
- **Switch 1 必关磁盘 shader cache**：`DXVK_SHADER_CACHE_PATH=""`、`MESA_SHADER_CACHE_DISABLE=true`（并发写 SD 卡死启动；另加 DXVK LUT 越界解析保护防强启后 `XFB count=1.2e9 → bad_alloc`）。
- **`ResizeTarget` 缩放 Bug**：`ResizeBuffers(0,0)` 在固定 1280×720 NWindow 上误缩为 256×256 → 保留虚拟渲染分辨率。
- **曝光环振荡修复**：16 深 1×1 RGBA16F 滞后 406–708 ms → `DIRT2_DX11_FRESH_EXPOSURE=1` 读最新暂存纹理（仅 `0.008–0.014 ms`）。

#### 3.3 Borealis UI 踩坑（`ani-switch`）
- **禁 `brls::TabFrame`**：切页释放旧视图且实机原生崩溃（v20.11），改用自定义持久缓存 `TvShellActivity`。
- **禁 `setImageFromRes("")`**：在 `performSyncTasks` 调 `romfs::get("")` 崩。
- 高亮背景忽略 alpha 变纯紫块 → `setHideHighlightBackground(true)` 改边框/高度高亮；`Box::addView` 破坏 z-order；`stb_image` 不解 WebP（转 JPEG）；异步 `ImageLoader` 必挂 `weakLife()`；Logger API 为 `warning` 非 `warn`。

---

### 四、`uam` / `SPIRV-Cross` / Cg 着色器坑与色彩管线排障

#### 4.1 编译器陷阱汇总
- **`uam` 提前 `return` → Maxwell `PRET` 崩 Citron `0xC0000005`**：改结构化 `if / else if / else`（`PRET` 1→0）。
- **`uam 1.1.0` 拒全部 3 种 FP16 扩展，且 `mediump` 与 FP32 生成逐字节相同指令**（`AC-SWITCH`）。
- **`invariant` 修饰 FS 输出禁用 FFMA**（膨胀 +11–14% SASS，`FH1` Pass 31a 剥离）。
- **`textureGrad(sampler3D)` 被 `uam` 降级为损坏的 126 指令 1,344 B `SHFL` 循环**（绿屏+4×带宽，`FH1` Pass 31f 改 `textureLod(..., 0.0)`）。
- **`SPIRV-Cross` 须在 SPIR-V 阶段修补 `std140` 偏移**（`uam` 缺 `GL_EXT_scalar_block_layout`）。
- **`dFdx`/`dFdy` 必提至 `discard`/分支前**配 `textureGrad()`；D3D9 `VPOS` 减 `0.5`；Cg `gp4glsl.py` 修 `\nEND` 误截 `\nENDIF`/`\nENDREP`（12 shader）、带括号单目负号 `-{0.5}.x`、`SEQ.F` 精确 `equal()`、`LIT.F` `pow(0,<=0)` 未定义。

#### 4.2 色彩管线与阴影摩尔纹负控（`AC-SWITCH`, `RR3`, `DIRT2`）
- **镜面二次色调映射**（`AC-SWITCH` 23C）：镜面贴图已属显示域，再进主 tonemap 会双重压暗 → 先调 `display_surface_to_scene()` 反演曲线。
- **自发光洗亮暗部内饰**（25B）：14 族 AC 着色器须乘 `texel.rgb`（`u_emissive.rgb * texel.rgb`，影响 79 车 / 107 材质）。
- **环境光半球衰减**（25A）：仅对 ambient 乘 `clamp(n.y*0.25 + 0.75, 0, 1)`（影响 165 车 / 422 材质）。
- **BC5 / `ksTyres` 法线**：原版 `ksTyres` 直接 `rgb*2-1`（不重构 `z`）；普通 RG 法线才重构 `sqrt(1-x²-y²)`。
- **品红对手车 Bug**（`RR3`）：DXT1/5 绿色通道归零 → 混合 DXT/ETC 包或 `<2 GiB` HD BC1/BC3 分卷。
- **D3D9 静态 BC2 / 单 mip BC3 UI**（`DIRT2` `deko`）：上传时解为 RGBA8 防矩形透明缺口；深度 Pass R32F 写 `vec4(1,0,0,0)*depth` 失效改 `vec4(depth)`。
- **阴影摩尔纹负控实验**（`AC-SWITCH`）：先做**原样替换负控**（0 像素差证明工具可信）→ 再关双级联阴影 → 条纹**仍存在**，成功证伪“纯阴影偏移”归因！

*(全部 Maxwell 着色器 6 路变体、分级 GS、动态 VB NEON 哨兵 Diff、双线程 `block-linear-720p` 打包与 Pass 1–32 完整帧率演进表见 [10-opt-gpu-maxwell-shaders-rendering.md](#chapter-10)。)*


---

### 补充专题：Maxwell（GM20B）渲染架构、多后端 Shader 转译与色彩管线调试指南

要在 Switch 上真正驾驭 `deko3d`、`mesa-switch`、`DXVK/NVK` 和 `uam`，不能把 GPU 当成一个黑盒 API 调用机，而必须理解 **Tegra X1 Maxwell 架构的几个硬物理特性**，以及不同源 API（DX9/DX11/Xenos/GLES/Cg）转译到 Switch 时的标准排障手册。

#### 一、Tegra X1 移植开发者必须牢记的 6 个 Maxwell 硬件事实

1. **统一内存但带宽极其紧缺（25.6 GB/s LPDDR4）**：CPU、GPU、Display Controller 与 NVDEC 共同争抢同一条 LPDDR4 总线。任何一次不必要的全屏 `RGBA16F` 往返、MSAA resolve、WC 全量拷贝或 CPU 读回，都会同时拖垮 GPU 与 CPU 访存延迟。这也是为什么 `FH1_SWITCH` 把 `RGBA16F` 换 `RG11B10_Float`（带宽减半 + 2× ROP）、跳过零速度动态模糊（省 85–90 MB/帧）以及 `DIRT2` 上 NEON 哨兵差异（省 92.2% WC 拷贝）能立竿见影。
2. **寄存器（GPR）档位悬崖**：Maxwell SM 的活跃 Warp 并发数随着色器使用的最高 GPR 数呈阶梯跳水。`FH1_SWITCH` Pass 21–23 与 Pass 28 的实证表明：把臃肿统一 PS 拆分降到 `<=32 GPR` 档位（数量 +73%），以及把 209 GPR 的泛用 GS 分级压到 18–29 GPR，带来的提速远远超过在 CPU 端微调几十纳秒。
3. **Early-Z 与 `discard` / `KILLS_PIXELS` 的生死线**：只要一个像素着色器中残存哪怕一条未剥离的 `discard`（无论运行期是否走得到），硬件就可能被迫禁用 Early-Z 测试，对所有被遮挡像素白跑一遍完整片元计算！拆分出 0 条 `KILLS_PIXELS` 的 `PS_EarlyZ` 专精变体，是 Switch 实机直接翻倍帧率（11.1–13.5 → 23.0–25.6 FPS）的核心秘密。
4. **inline `CB_DATA`（`0x8e4`）与硬件缓存预热**：在 `deko3d` 下，绕过命令流内联常量推送改为直写 DRAM UBO 看似“省了一次 memcpy”，但在真实 Tegra X1 上反而跳过了 C$/L2 缓存预热并引入读写竞态，导致菜单 fence 飙升且画面半屏白闪。**永远在真机上实测微架构假设，不要只凭桌面 GPU 直觉推断！**
5. **物理内存 `HwCompression` 与 `DiscardColor` 的双刃剑**：硬件帧缓冲压缩对 HDR 中间目标与深度缓冲收益极佳，但对**最终用于显示/拷贝的 LDR `RGB10A2_Unorm` 交换链缓冲**一旦跨队列（`cmdbuf_` 与 `blit_cmdbuf_`）发生同步或 `DiscardColor` 误触，就会立即造成纯白无 HUD 闪屏。压缩策略必须建立清晰的白名单。
6. **Block-Linear（GOB）内存布局约束**：Tegra X1 显示引擎与高效纹理采样要求 Block-Linear（16 B Sector × 8 行 GOB）。当渲染目标高度很小（如 `h_blk <= 8`）时务必退回 `OneGob` 避免大幅 padding 浪费；而软件渲染游戏（如 `LaTale-Switch`）则必须用 NEON `vld1q_u8_x4` + 固定偏移 `vst1q_u8` 诱导编译器生成 `STP` 指令并配合脏列局部重排。

#### 二、五大源着色器语言 → Switch（DKSH / SPIR-V）转译避坑表

| 源着色器体系 | 代表项目 | 常见转译路径 | 最容易爆的坑与标准解法 |
| --- | --- | --- | --- |
| **Xbox 360 Xenos ucode** | `FH1_SWITCH` | Xenos → SPIR-V/GLSL → `uam` DKSH | 隐式 2D LOD、超大通用 PS/GS 寄存器爆炸 → 按状态拆分 6 路 PS 变体 + 分级 GS；全量离线打包 `DKPK v2`（69.08 MB） |
| **PC D3D9 / D3D11 HLSL** | `DIRT2` | DXVK → SPIR-V → NVK | 磁盘缓存与 `rt::log` 抢 SD 卡死 + 断电撕裂 LUT → 禁磁盘缓存；动态大 buffer 用 NEON 哨兵差异上传 |
| **Android GLES 2/3 GLSL** | `RealRacing3-switch` | GLSL 变体注入/修补 → Mesa/EGL | 精度与内置变量差异、2D UI 被误套 3D 后处理 → 1,082 shader 定向注入 + 3D-only Pass Gate |
| **NVIDIA Cg（已停止维护）** | `WANGAN_SWITCH_STARTER` | Cg → GLSL → `uam` DKSH | 存在大量语义等价的冗余变体 → 按编译后机器码去重（`833 → 410`，−27.5% VRAM）+ Mesa CSO 两行修补 |
| **自研 GLSL（`deko3d`）** | `AC-SWITCH` | GLSL → `uam 1.1.0` DKSH | `uam` 接受 `mediump` 但仍生成 FP32；3 种 FP16 扩展均拒 → 务必核对输出反汇编，专注砍冗余 pass（`EASU_DIRECT`/1×AA） |

#### 三、全图偏色、发灰、过曝与条纹/摩尔纹 7 步排查手册

当画面“看起来不对劲”时，**严禁按感觉逐车或逐场景手调亮度参数**（`AC-SWITCH GFX-02` 实证这只会造成无穷无尽的返工），必须沿着渲染管线逐级核对以下 7 个节点：

1. **对齐参考基准配置（`GFX-01`）**：记录 PC 参考端的准确启动配置、PP filter、时间、天气、FOV、曝光值与后处理补丁版本（如 CSP/Pure/LCS）。非同配置截图只看结构趋势，绝不做逐像素下结论。
2. **核查线性 / sRGB 边界**：确认颜色贴图是否以 sRGB 采样（硬件自动转线性）、法线/粗糙度/遮罩贴图是否保持线性采样（误开 sRGB 会导致法线向量全偏！）、交换链写入时是否重复做了一次 Gamma 编码（画面整体发白发灰）。
3. **追踪二次 Tonemap 陷阱**：`AC-SWITCH` 曾查出后视镜/反射画面已经过一次色调映射，回到主场景又再进了一次 tonemap！确认每个离屏通道进入合成前到底是 HDR 线性值还是 LDR 已映射值。
4. **排查通道互换（R↔B / BGRA vs RGBA）**：如 `FH1_SWITCH` Pass 16 修复的 R↔B 互换，在所有 DX/Xbox 360 移植中都极高频出现，用纯红/纯绿/纯蓝三角测试图一秒即可锁死。
5. **检查自发光材质公式**：若室内/内饰暗部异常发亮，检查自发光（emissive）是否漏乘表面基础纹理颜色。
6. **核实 `exp_bias` 与 Alpha 通道隔离**：任何曝光缩放操作只能作用于 RGB 三通道，严禁误缩放 Alpha 或在 `eb != 0` 时强走零拷贝快速路径（`FH1` Pass 27 血泪教训）。
7. **摩尔纹与条纹负控隔离（`GFX-03`）**：同一静止机位先跑一次**原样替换负控**证实捕获能逐像素重放，再按单开关逐一关闭 **阴影 → 高光 → 法线贴图 → Mip/各向异性过滤 → MSAA → 分辨率/FSR 上采样**，定位到唯一引发条纹的阶段后再动刀。


---

> **实操脚本级流水线指引**：关于全部 5 个项目（`FH1_SWITCH` `fh1_corpus_to_dkpk`/`fh1_spv_to_glsl`/`gen_builtin_shaders`/`prepare-fh1-shaders.ps1`/`PNYNSHPK`、`AC-SWITCH` `prepare_fsr_shaders.py`/`embed_shaders.py`/`embedded_shaders.h`、`DIRT2` `package_dx11_shaders.py`/`D2SP`/`shader_preload.cpp`/`build_deko_ffp_shaders.py`、`WANGAN` `build-all.sh`/`uam_build.py --emit-c`/`check_shidertab.py`/`drift_negative.sh`/`install-glsl-corpus.ps1`、`RealRacing3-switch` `next_shaders.cpp`）的**精确脚本路径、CLI 参数、二进制头与 9 道校验闸门**，请直接查阅 [16-operational-workflows-and-scripts-cookbook.md](#chapter-16)。


---

<a id="chapter-05"></a>

## 第 5 章：05 · 音频、输入、文件系统、多代存档容灾、日志、联网与 UI 字体

## 05 · 音频、输入、文件系统、多代存档容灾、日志、联网与 UI 字体

本文完整汇总 各移植工作区 全部 Switch 项目在音视频（`audout`/FMOD/FFmpeg XMA/`libmpv`）、输入与固定物理时钟、SD 存储与容器格式、12 代原子存档与故障注入、可靠日志、`curl`/`mbedTLS`/`ldn:u` 联网，以及 720p UI 可读性与中文字体合规上的生产实现规范。

---

### 一、音频与视频子系统

#### 1.1 `audout` 48 kHz / 2 ch / Int16 工程范式对照
Switch 自制音频最稳定的硬件契约是 **`48000 Hz / 2 ch / PcmFormat_Int16`**，五个项目的实证方案如下：
1. **`RealRacing3-switch` (`fmod_audout.cpp` + `fmod_shim.cpp`)**：
   - 独立音频线程绑 **Core 2（备 Core 1，排除 Core 0）**，栈 `0x20000`、优先级 `0x2c`。
   - **16 个环形缓冲槽**，每槽 `alignas(4096) int16_t samples[4096 * 2]`（`static_assert(sizeof % 4096 == 0)`），延迟上限 `8192` 帧；**每次 `audoutAppendAudioOutBuffer` 前必调 `armDCacheFlush`**；`epoch` 代计数防清会话竞态；`UEvent` 唤醒；HOME/Sleep 自动 `audoutStopAudioOut`。
   - **为何没直接跑原版 `libfmodex.so`（4.44.65）**：无 OpenSL ES 闭环下挂死 → 直接用 C++ 重实现全部 **52 个 mangled FMOD Ex 符号**（`objdump -T` 对齐），用 `libnx RMutex` + 锁外延迟回调队列；**池初始化必设 `released=true`**（漏设导致 `0xf1f` 无声！）；嵌入 CC0 `minimp3` 流式解码。
2. **`FH1_SWITCH` (`switch_audio_system.cpp` + `build_ffmpeg_switch.py`)**：
   - 12 × 4 KiB 槽（保持 10 槽 ≈ 53 ms 缓冲，guest 限 8 帧 ≈ 42 ms），线程提优先级 **`0x28`**（高于默认 `0x2C`），按 **`5,333,333 ns`（187.5 Hz）** 精准 `svcSleepThread`。
   - ARM64 NEON `ConvertFloatStereoToS16`（`vcvtaq_s32_f32` + `vqmovn_s32`）；检测墙钟跳变 >200 ms 或满队卡 20 tick 自动 `Stop/Reset/Start` 恢复。
   - 精选 161 个 FFmpeg C/NEON `.S` 文件（`fft_neon.S`, `mdct_neon.S`, `float_dsp_neon.S`, `wmaprodec.c`, `mpegaudiodsp_neon.S`）静链成 `libffmpeg_xma_switch.a`。
3. **`WANGAN_SWITCH_STARTER`**：
   - `nsAdrv.dll` 请求 ALSA 6ch / S32_LE / 48 kHz / 256 帧（拒开直接 `exit(1)`），改 7 入口适配器降混 6ch S32_LE → 2ch S16_LE 喂 `audout`。
   - **HOS 3.0.0 版本坑**：`audoutFlushAudioOutBuffers`（4.0+ API）必返 **`0x4b59` (`IncompatSysVer`)**！安全退出改为等释放 → `Stop` → `Contains` 确认无服务持有 → 释放。
4. **`LaTale-Switch`**：
   - `libmpg123` + `libsamplerate`（44.1 kHz MP3）+ 48 kHz WAV SFX；限声道（Music 1 / Ambience 1 / Char 4 / FX 8-16 / UI 2）。Wave 14 把队列自旋锁改为 `std::mutex` 根治 Horizon 跨优先级活锁；切房保持共享 BGM 相位连续。
5. **`AC-SWITCH` 离线采样 `switch_audio.acsa`**：
   - 绝不随包分发 FMOD DLL！工作器读取用户明确选择的本地 AC `.bank` 按有限 RPM/负荷网格离线采样（V1/V2 16B 头；V3 EV 加 `axis tag 1` + scale `100`）；把 1.49 s 短循环扩成 **~10 s 长循环**（30 ms attack / 120 ms release，消除明显接缝重复）。

#### 1.2 `libmpv` + NVDEC 硬解避坑（`ani-switch`）
- **mpv 0.38+ `loadfile` 参数变更**：`flags` 和 `options` 间新增 `insert_index`（检测 `MPV_MAKE_VERSION(2, 3)`）。
- **三层日志**：同时记录提交 `rc`、`MPV_EVENT_COMMAND_REPLY`、`MPV_EVENT_END_FILE`（读 `mpv_event_end_file->reason/error` 而非通用 `event.error`）。
- **`mpv_stream_cb` 契约**：未知长度必须返回 `MPV_ERROR_UNSUPPORTED`（绝不猜字节数防 tail-probe 挂死）；`seek_fn` 是字节偏移且不可越界 clamp 后假返成功；绝不可在回调内重入 libmpv API（死锁）。
- **NVDEC 自动降级（v33）**：连续捕获 **3 次** `Error while decoding frame (hardware decoding)` 即自动切换 `hwdec=no` + `vd-lavc-threads=4`（NEON 4 线程软解），避开 Eden NVDEC 绿紫条纹与不兼容流。

---

### 二、输入、触控、陀螺仪、震动与固定物理时钟

#### 2.1 Switch 手柄、扳机、触控与传感器（`RR3`, `FH1`, `LaTale`, `dust2`）
- **GameCube 模拟扳机陷阱**：`HidNpadStyleSet_NpadStandard` **不含** GC 手柄！必须叠加 **`| HidNpadStyleTag_NpadGc`** 才会填充 `padGetGcTriggerPos()`；同时调用 `hidEnableUsbFullKeyController(true)`。
- **硬件触控安全保护**（`RR3`）：调 `hidGetTouchScreenStates()` 前**必查 `hidGetSharedmemAddr() != nullptr`**（未映射必 `0x1159` abort！）；支持 `touch-hw-noinit.flag` 跳过易被拒绝的 `hidInitializeTouchScreen()`（共享内存仍正常送触控）；**瞬时同帧 down+up 会被游戏忽略**（实测 144 次点击 0 响应！），点击必须持续 **≥2 帧**（`Begin` → 维持 → `End`）。
- **SixAxis 与 HD Rumble**：`JoyDual` 取 2 句柄，其余 1 句柄；`freq_low=160 Hz / freq_high=320 Hz`，暂停/失焦/退出/Dock 切换必发零包并重同步句柄。
- **断连/重连安全与上下文栈**（`LaTale`）：断连立即本地暂停 + `InputMapper::clear_all()`；重连**保持暂停**直至显式 `acknowledge()`（防按住 `B` 变攻击）；触控跨 HOME/Dock 切换须抬手重按；`ActionRouter` 上下文栈（`Gameplay`/`Dialogue`/`List`/`Popup`/`TextEntry`）杜绝同键串域；支持横握单 Joy-Con（`SL/SR → L/R`）。
- **`swkbd` 软键盘**：弹窗前暂停 `audout` 并清零震动（`DIRT2` 上务必切回 SDL 主线程调用）。
- **出货默认红线**（`RR3`）：发包脚本硬检 `autopilot=0` 且 `rr3-pad.txt` 为空（防止自动化脚本残留覆盖真实手柄！）。

#### 2.2 赛车输入保护与 333 Hz 固定物理时钟（`AC-SWITCH`）
- **双键换挡释放屏障**：同时按住升挡+降挡曾因输出双清零引发 `1→0→1` 伪造降挡沿！修复：在合成有效输出前先查原始键，同时按下则将两键加入释放屏障直至各自物理松开；跨零步帧用 **8 项有界队列**（连按间插合成释放步）。
- **逐轴菜单→驾驶归零门禁**：曾用 `|norm|<=0.30` 判回中导致 `+0.20` 误踩油门！改为**逐轴严格回零**方可接入（单向例外：捕获正油门时直拉负刹车可立刻生效）。
- **随速转向与陀螺仪豁免**：手柄随速限角取 PC X360 曲线与 Switch 辅助的**更严项**（绝不相乘！）；陀螺仪 ±90° 绝对转向（`1.570796327 rad`）**永不受**随速/速率限制；右摇杆尾刹禁做固定时长斜坡；`Countdown` 不拦截油门。
- **333 Hz 固定世界时钟（`V63`）**：将玩家输入、换挡、车辆、碰撞、AI、计圈全包进单一 `1/333 s` 外层回调；`double` 累积器 + **0.1 s（34 tick）追赶上限**；**致命精度坑**：`double(1.0/333.0)` 走 333 步后 `floor()` 得 **`999,999 µs`**（丢 1 µs！），须加 **`+1e-12` epsilon**！
- **PC 遥测对标注意点**：采 `acpmf_physics` (580 B) 完整飞驰圈 + 同入口状态单变量 A/B；INI 必剥尾 `\r`（曾致 `LIMITER_HZ=120\r` 读成 `0`）；支持 1-based TC 曲线（如 TS040）；`brake_bias_percent==0` 是出厂哨兵而非 0%。

---

### 三、文件系统、`sdmc:` 四大雷区与高效容器规范

#### 3.1 `sdmc:` 底层四大雷区
1. **严禁在 `sdmc:` 上运行 SQLite**（`ani-switch` v0–v5）：无论 `journal_mode=OFF` / `synchronous=OFF` / `locking_mode=EXCLUSIVE`，均稳定报 `EIO (1802)` / `CANTOPEN (28)`（devoptab 下 `open+mmap+fsync` 不稳）。**替代方案**：单文件原子 JSON（`tmp + rename`）或自定义二进制容器。
2. **严禁裸调抛异常的 `std::filesystem`**：`exists`/`directory_iterator` 遇 SD 异常会抛未捕获 `filesystem_error` 直接崩溃 → 改 `stat`/`opendir`/`readdir` 或 `std::error_code` 重载 + `main()` 顶层 `try/catch`。
3. **避开 POSIX `realpath()`**：Switch 上会错误地给 `sdmc:/`/`acpack:/` 拼上 CWD。
4. **HOS `open()` 不可开目录**（`WANGAN`）：忽略 `O_DIRECTORY` 报错 → 用 `DIR*` 支持 `getdents64` 与相对 `*at`；`libnx _close_r` 在回调前已消耗 fd，绝不可对旧 fd 重试 `close`。

#### 3.2 四种经过验证的资源容器规格
1. **`ACRP` 小文件归并包（`AC-SWITCH` `ACSRP001` v1）**：未压缩小端只读归档，单包 `<4 GiB`（FAT32）、上限 65,536 条、单条 **≤64 KiB**、索引 ≤16 MiB。
   - **32 B 文件头**：`magic[8]="ACSRP001"`, `version (u32=1)`, `count (u32)`, `index_bytes (u32)`, `reserved (u32=0)`, `archive_bytes (u64)`。
   - **索引项（28 B + path）**：`path_bytes (u16)`, `flags (u16=0)`, `offset (u64)`, `bytes (u64)`, `crc32 (u32 IEEE)`, `reserved (u32=0)`, ASCII 路径（拒 `..`、盘符、保留字符、大小写冲突与重叠区间）。
   - 通过 `devoptab_t` + `AddDevice` 挂为 `acpack:/`（松散 SD 文件优先覆盖，写返 `EROFS`），将 **17,948 个小文件（~68 MiB）压为 1 包，SD 总条目 `24,241 → 6,294`（-74.04%）**。
2. **FAT32 `<2 GiB` 分卷 RomFS（`RR3`）**：7 个基础卷（8.97 GiB / 41,019 文件）+ 可选 HD 卷，`romfsMountFromFsdev()` 挂为 `rr3core:` 等；配独立 `PINNED` 槽锁住高频 4.2 MB `asset_list_base.txtCache.txt`（防被 8 槽 LRU 挤出卡 120s+）。
3. **64 MiB 只读 LRU 块缓存 + `vfs_index.bin`（`FH1`）**：`1024 × 64 KiB` 覆盖 56.6 MiB 热工作集；`vfs_index.bin` 免启动遍历 2,400+ 文件；`MappedMemory` 上限 64 MiB。
4. **结构优先 `BinaryReader` + 32 行条带流式 PNG（`LaTale`）**：无魔数格式按结构探测（`LDT → TBL → SPF`）；64-bit 乘法防溢出；自研 `inflate` + 32×32 无损瓦片压缩（房间 920 `16.68M→3.51M`，解码峰值仅 1.11 MiB）。

#### 3.3 便携转换器安全规范（`AC-SWITCH` `converter/`）
- **GPL-2.0 进程隔离**：`acd.py` 编成独立 `acs-acd-unpack.exe`（附源码），严禁链入 `converter/core`。
- **`data/` 与 `data.acd` 物理冲突**：`--physics-source auto` 检出重叠即停止，须显式指定 `loose` 或 `archive` 整目录一致。
- **ZIP 解压硬守卫**：预检全包（≤100,000 文件 / ≤100 GiB、拒 `..`、盘符、尾空格点、Windows 保留名 `CON/PRN/AUX/NUL/COM1-9/LPT1-9`、symlink、加密、大小写冲突、`free_space >= total + 64 MiB`）。
- **断点续传**：校 4 要素缓存键 + 存在/大小/SHA-256（**永不用 mtime**）。

---

### 四、12 代原子存档、故障注入矩阵与可靠日志

#### 4.1 `LaTale-Switch` v3 `GenerationStore` + `AutoSavePolicy`
- **容器布局**：`<slot>.g<seq>` + `<slot>.g<seq>.meta`（`{bytes, fnv1a64}`）；Switch 保留 **12 代**（最低 8 代）。
- **7 步原子提交**：写 candidate → 校验 candidate → 写 sidecar → 发布 payload → 发布 sidecar → **回读确认** → 清理旧代。
- **10 行故障注入矩阵（`lt_save_fault_harness`）**：`CandidateWrite/Fail`、`ShortWrite`、`CandidateVerify/CorruptPayload`、`ChecksumWrite/CorruptChecksum`、`PublishPayload/Fail`、`PublishChecksum/Fail`（无 sidecar 孤立 payload 永不认作可恢复）、`PublishedVerify/CorruptPublished`、`Prune/Fail`（回退 G2）、`StaleSequence`（修 `ISS-014`：读档后 `note_committed(seq)` 防序号回绕）、`retry_after_fault`。
- **恢复 UI 铁律**：损坏槽绝不显示角色名/等级，确认时绝不自动跳回旧槽（返 `NotSelectable`）。
- **`AutoSavePolicy`**：Critical/Manual/Suspend 绕冷却；`Interval` 默认 60 s；失败指数退避 `5→10→20→40→80→160 s`；单调 `revision` 防旧覆盖新；**45-tick 合并刷盘**（Wave 20 根治 Eden `Service.FS rc=-1`）。
- **设置解耦（`settings.cfg` v2）**：越界视损坏（不静默 clamp），备份 `<path>.bad` 后载默认。
- **`AC-SWITCH` 双槽二进制（`"ACSS"` `0x53534341`）**：`session_a/b.dat` 选最高 `generation` + 尾 FNV-1a + 回读验证；新增持久化用独立 magic（防 14-bool 掩码截断及老测试偏移破坏）。

#### 4.2 可靠日志三大范式
1. **逐行 `open+write+close`**（`FH1`, `ani-switch` v29.2/v30）：绕开 Eden `fsdev_write`/`IFile::Flush` 丢末行及崩溃前 FAT32 未提交大小问题。
2. **有界异步 `devoptab_t`**（`AC-SWITCH`）：`stdout`/`stderr` 共用单 `FILE*` 防双游标；私有盘句柄 `_IONBF`；**严禁调 `fflush(NULL)`**（主线程撞后台 SD `FILE` 锁卡死！只刷 `stdout`/`stderr`）；退出仍有在途 SD 写则 `svcExitProcess()`。
3. **2-pass `vsnprintf` + 4 MiB 单级轮转 + 有界 `stdout` 环泵**（`LaTale`, `ani-switch`）：首错置 `file_lost=true` 脱离磁盘防每帧 syscall；256 槽环形队列绕开 Eden `stdout` socket IPC 死锁（`WriteBuffer 0x100 > 0x80`）。

---

### 五、网络、TLS、DNS、多人联机与 720p 中文 UI

#### 5.1 网络与 TLS 实战（`ani-switch`, `RR3`, `FH1`, `LaTale`）
- **`mbedTLS 2.28.10` 仅支持 TLS 1.2（无 TLS 1.3）**：`conf_sig_hashes`/`conf_curves`/`set_hostname` **必在 `mbedtls_ssl_setup` 之后**调用；`ca-bundle.crt` 须放 `sdmc:`（libcurl `fopen` 看不到 `romfs:`）。
- **三级原始 UDP DNS 回退**：`8.8.8.8 → 223.5.5.5 → 119.29.29.29`（5s 超时，小端 u32 常量）+ 内存缓存；**绝不硬编码 Cloudflare anycast IP**（每日轮换 TCP RST）。
- **禁用 `cpr::GlobalThreadPool`**（高并发死锁）；**`switch-ffmpeg 7.1-5` 无 `ff_https_protocol`**（HTTPS 须经 `cpr+mbedTLS` 喂 `mpv_stream_cb` 或回环 HTTP）。
- **离线容错**：`RR3` `connect()` 立返 `ECONNREFUSED` + 进程内答复 Cloudcell（槽位 `8→64`）；`FH1` `socket()` 败置 `offline_stub_=true` 防 DirectPlay 空指针崩。
- **3 层 Switch 多人（`LaTale ADR-0012`）**：本地 2–4P + 懒初始化 `ldn:u` & BSD UDP（端口 `27420`，离线零 IPC，**`Suspend`/退出必同步拆 `ldn`/`bsd:u` 防休眠卡死**）+ 中继接口。

#### 5.2 720p UI 可读性与中文字体合规
- **逻辑安全边距**（`LaTale readability.md`）：掌机 `32/16 px`、底座 `24/12 px`、宿主 `16/8 px`；老 800×600 UI 1× 居中 `(240,60)` 不拉伸；`TtfFont::draw` 按基线 `y` 绘制（居中加 `+ pixel_height - 2`）。
- **三大中文字体方案**：① **`ani-switch` v31**：直接调用 `plGetSharedFontByType(PlSharedFontType_ChineseSimplified)` 复用系统字库（零 RomFS 体积！）；② **`AC-SWITCH`**：离线烘焙 `Noto Sans SC Variable`（OFL-1.1）`384×384 RGBA` 图集（242 字形 / 589 KB；**已清除涉版权风险的微软雅黑位图**！）；③ **`RR3`**：`AlibabaPuHuiTi-3` 7,540 字形子集 + 槽位 `6→16` + **`r3_symbols.ttf` 按精确字节数 `125,764 B` 门禁**（防错用 SD 上的 `72,468 B` 同名坏文件）。


---

### 补充专题：跨平台输入、音频泵、原子多代存档与 720p UI/本地化工程规范

如果说图形和 CPU 决定了游戏“能不能流畅跑”，那么 **输入、音频、存档、网络与中文字体 UI** 决定了游戏“像不像一台真正的 Switch 主机成品”。本节把各项目反复踩过的细节沉淀为可直接复制的工程规范。

#### 一、输入系统全维度防坑矩阵（手柄 / 陀螺仪 / 扳机 / 触屏 / 换挡）

1. **手柄与 Joy-Con 单/双持及断连重连**：使用 `padConfigureInput` 初始化标准布局，每次切出 HOME 或蓝牙手柄休眠重连后，必须在帧循环头部正确重置边沿状态（`held` 位掩码），否则重连瞬间可能触发一次虚假的 `A` 键确认或 `B` 键退出。
2. **模拟扳机 vs 数字扳机**：Switch 原生 Joy-Con/Pro 手柄的 ZL/ZR 是纯数字按钮，而第三方 GameCube 适配手柄或部分控制器具备模拟行程。赛车类游戏应提供柔和的按键爬坡/回弹曲线与可调死区，同时避免与“物理层随速限角”二次相乘（`AC-SWITCH PHY-04`：原版配置与 Switch 限制**取较严的一项**）。
3. **固定物理步下的输入边沿不丢失、不重复消费（`AC-SWITCH PHY-05`）**：
   - 当某帧渲染很快导致执行了 `0` 个物理步时，玩家按下的换挡边沿必须**挂起保留到下一个物理步**，绝不能直接丢弃！
   - 当某帧执行了多个物理步时，单次按键边沿只能**被消费一次**，绝不能连升两挡。
   - **双键互斥释放屏障**：曾真实复现同时按住升降挡再松开其中一个键，导致另一键在边沿检测 `curr & ~prev` 之外产生伪造新沿。务必为每个按键维护独立的物理释放状态，按真实释放解除屏障。
4. **视觉与物理读同一份状态**：方向盘模型、驾驶员手臂与物理前轮转角必须读取完全相同的物理输出状态；在零物理步的显示帧中保留上一物理步的结果，消除画面方向盘与车轮不同步的撕裂感。
5. **触屏与实体键共存及安全区**：所有菜单按钮和虚拟控件必须同时支持手柄焦点导航与触屏点击（按 `1280×720` 逻辑坐标归一化），并在失去焦点、切后台或切换 Dock 时立刻清空触摸按下态。

#### 二、音频子系统与“静音/卡顿/变调”四大经典故障速查

| 故障现象 | 典型项目与根因 | 标准修复方案 |
| --- | --- | --- |
| **启动后完全静音** | `RealRacing3-switch`：Android 版 FMOD Ex 没有自有播放线程，一直在等 Java `FMODAudioDevice` 调用 `fmodGetInfo`/`fmodProcess` | 在 Switch 端建立独立音频泵线程按缓冲区大小定时拉取 PCM16 喂给 `audout` |
| **引擎声音调异常或卡帧** | `FH1_SWITCH` Pass 31：音频逻辑降频下限 30 Hz，帧率微跌破 57 FPS 时反而自动退回全频 1 暴增 3× CPU | 下限降至 **≥15 Hz**，将跳过帧时间累计进 `carried` 并在下次执行时一次性补加到 `dt` |
| **转换 PC MOD 后无引擎声** | `AC-SWITCH DATA-07`：只搬了 `.bank` 文件但没用本机原版 FMOD 离线录制为 `switch_audio.acsa` | 强制走本机原版 FMOD 有限转速/负荷网格离线采样，明确检查 GUID 与事件参数单位；`--no-audio` 仅限更新已有车辆 |
| **播放视频/音频时 UI 抽搐** | `ani-switch`：`mpv` 回调时间戳存在缓冲阶梯跳变，或 Hi10P 硬解连续报错 | 引入 `DanmakuClockSmoother` 平滑插值时钟；NVDEC 连续报错 **3 次**自动降级 4 线程 NEON 软解 |

#### 三、12 代原子存档（`GenerationStore`）设计模式与断电保护

掌机玩家随时会按电源键休眠、电量耗尽或强行关机，**原地覆盖写存档文件（`fopen("w")`）是绝对禁区！** 本工作区标准存档模式包含 4 道保险：
1. **写临时文件 + 校验和 + `fsync`/刷盘关闭** → 确保新文件字节完整落盘。
2. **多代号槽位轮转（Generation Counter）**：每代存档带单调递增序号、结构版本与 SHA-256/CRC32 校验，加载时优先选**校验合法的最高代号**；若最新一代在断电中损坏，自动无缝回退到上一合法代号并记录诊断日志。
3. **区分“格式兼容”与“规则/身份兼容”（`AC-SWITCH PHY-07`）**：旧存档即使字节格式能正常反序列化，若新版本的物理摘要、赛制规则或车辆身份已变更，必须显式提示玩家“可保留生涯资产但不可恢复当前进行中的比赛/不计入新成绩榜”，绝不能静默错乱加载。
4. **异步落盘不挡主线程**：参考 `LaTale-Switch`（45-tick 合并刷盘 + 异步存档，`53.1 ms → 0.007 ms`），游戏逻辑线程仅把快照投递给低优存档线程，避免在冲线或过图瞬间产生 50 ms 卡顿。

#### 四、720p 中文 UI、字体瘦身与本地化工程细节

1. **优先复用系统共享 CJK 字体（`plGetSharedFontByType`）**：正如 `ani-switch` 实证，把完整中文字体塞进 RomFS 会白白膨胀 **16–32 MB**；直接映射 Switch 系统共享字体后，本地字库支撑仅需几十 KB。若需要定制风格或覆盖极生僻字符，再按 UI 实际文案做子集化图集（subset atlas），并随包携带 OFL 许可文本（如 `Noto-CJK-OFL.txt`）。
2. **UTF-8 安全折行红线**：所有对长文本进行字符截断或自动换行的函数（如 `mod_import_menu.cpp` 中的 `wrapped()`），**必须检查 UTF-8 多字节延续位 `(byte & 0xC0) == 0x80`** 并回退到合法字符边界，否则必然把中文汉字截成半个乱码甚至导致字形渲染器异常！
3. **长文本预排版缓存**：`LaTale-Switch` 将对话排版从每帧计算改为内容变更时预计算（`19.6 → 10.9 ms`），所有 2D/UI 框架在 Switch 上均应避免每帧对长字符串重复测量字宽。
4. **语言默认值与玩家已存配置分离（`DATA-08`）**：冷启时必须同时验证“无存档新用户默认跟随系统中文/英文”与“老用户已手动修改过的语言选项不被新包覆盖重置”。


---

<a id="chapter-06"></a>

## 第 6 章：06 · NRO/NSO/NSP 封装、NPDM/NACP 全契约、FAT32 多包、NCA LZ4 压缩与加密回读

## 06 · NRO/NSO/NSP 封装、NPDM/NACP 全契约、FAT32 多包与加密回读

本文完整保留所有 Switch 项目在双目标封装、**170 行生产级 `npdm.json` 完整原样模板**、`npdmtool` 差分预言机、NACP `0x4000` 字节表、`hacBrewPack`/`hacBrewPack64` CNMT fork 与密钥安全、突破 FAT32 4 GiB 限制四大方案，以及加密回读验收与增量发布上的全部实战记录。

---

### 一、编译链与封装链分离：同一 ELF 导出 NRO 与 NSO

1. 锁定同一份经过验证的 AArch64 ELF，分别产出 `NRO`（hbmenu / Title Takeover）和 `NSO`（装机 NSP）。这样当出现“NRO 正常而 NSP 崩溃”时，能瞬间二分归因为**元数据/入口契约差异**（如 `AC-SWITCH` BOOT-01/03）。
2. **严禁用不兼容 GNU ELF 段布局的非标闭源 NSO 工具转换 `devkitA64` ELF**（`AC-SWITCH` PKG-02）：曾实测外部非标转换器退出码为 `0`，但独立对照发现段内容与 `.bss` 校验根本不成立！**唯一推荐 `switch-tools` 的 `elf2nso`**（LZ4 压缩 `.text`/`.rodata`/`.data`，flags `0x3f`），并用 `liblz4` 解压回读逐字节核对 ELF `PT_LOAD` 与 20 字节 GNU Build ID。
3. **双发布线物理隔离**：
   - **自制安装 NSP 封装线**（`switch-tools` + 修复了 CNMT digest 的 `hacBrewPack` fork + 可选 `hacBrewPackLZ`/`hbptool`）：供自制环境实机与模拟器，打包后必做完整回读完整性校验。
   - **洁净源码审阅线 vs 本地数据线**：公开源码仓库绝不夹带原游戏资产、MOD、密钥、固件与转换后数据（始终支持 `-CleanLoader` 纯加载器形态）。

---

### 二、生产级 `npdm.json` 完整模板与字段契约（`DIRT2/packaging/npdm.json`）

以下为经过 `DIRT2`、`LaTale-Switch`、`FH1_SWITCH` 共同校验的真实生产模板（含 `0x8000` 应用位、39-bit 地址空间、`0x200000` 最小 SD 权限、39 项标准应用服务及完整 SVC 白名单）：

```json
{
  "name": "Application",
  "title_id": "0x01000000000a8000",
  "title_id_range_min": "0x01000000000a8000",
  "title_id_range_max": "0x01000000000a8000",
  "program_id": "0x01000000000a8000",
  "program_id_range_min": "0x01000000000a8000",
  "program_id_range_max": "0x01000000000a8000",
  "main_thread_stack_size": "0x100000",
  "main_thread_priority": 44,
  "default_cpu_id": 0,
  "process_category": "0x0",
  "pool_partition": 0,
  "is_64_bit": true,
  "address_space_type": 3,
  "is_retail": true,
  "version": "0x0",
  "system_resource_size": "0x1000000",
  "optimize_memory_allocation": false,
  "disable_device_address_space_merge": true,
  "enable_alias_region_extra_size": false,
  "prevent_code_reads": false,
  "signature_key_generation": 0,
  "filesystem_access": {
    "permissions": "0x200000",
    "content_owner_ids": [],
    "save_data_owner_ids": []
  },
  "service_host": [],
  "service_access": [
    "acc:u0", "aoc:u", "apm", "appletAE", "appletOE",
    "audin:u", "audout:u", "audren:u", "bcat:u", "bsd:u",
    "bsdcfg", "caps:su", "caps:u", "clkrst", "csrng",
    "friend:u", "fsp-srv", "grc:d", "hid", "hwopus",
    "irs", "ldn:u", "ldr:ro", "lm", "mii:u",
    "mm:u", "nifm:u", "nvdrv", "pcm", "pctl",
    "pl:u", "prepo:u", "set", "set:sys", "sfdnsres",
    "ssl", "time:s", "time:u", "vi:u"
  ],
  "kernel_capabilities": [
    {
      "type": "kernel_flags",
      "value": {
        "highest_thread_priority": 28,
        "lowest_thread_priority": 59,
        "lowest_cpu_id": 0,
        "highest_cpu_id": 2
      }
    },
    {
      "type": "syscalls",
      "value": {
        "svcSetHeapSize": "0x01", "svcSetMemoryPermission": "0x02",
        "svcSetMemoryAttribute": "0x03", "svcMapMemory": "0x04",
        "svcUnmapMemory": "0x05", "svcQueryMemory": "0x06",
        "svcExitProcess": "0x07", "svcCreateThread": "0x08",
        "svcStartThread": "0x09", "svcExitThread": "0x0a",
        "svcSleepThread": "0x0b", "svcGetThreadPriority": "0x0c",
        "svcSetThreadPriority": "0x0d", "svcGetThreadCoreMask": "0x0e",
        "svcSetThreadCoreMask": "0x0f", "svcGetCurrentProcessorNumber": "0x10",
        "svcSignalEvent": "0x11", "svcClearEvent": "0x12",
        "svcMapSharedMemory": "0x13", "svcUnmapSharedMemory": "0x14",
        "svcCreateTransferMemory": "0x15", "svcCloseHandle": "0x16",
        "svcResetSignal": "0x17", "svcWaitSynchronization": "0x18",
        "svcCancelSynchronization": "0x19", "svcArbitrateLock": "0x1a",
        "svcArbitrateUnlock": "0x1b", "svcWaitProcessWideKeyAtomic": "0x1c",
        "svcSignalProcessWideKey": "0x1d", "svcGetSystemTick": "0x1e",
        "svcConnectToNamedPort": "0x1f", "svcSendSyncRequestLight": "0x20",
        "svcSendSyncRequest": "0x21", "svcSendSyncRequestWithUserBuffer": "0x22",
        "svcSendAsyncRequestWithUserBuffer": "0x23", "svcGetProcessId": "0x24",
        "svcGetThreadId": "0x25", "svcBreak": "0x26",
        "svcOutputDebugString": "0x27", "svcReturnFromException": "0x28",
        "svcGetInfo": "0x29", "svcFlushDataCache": "0x2b",
        "svcWaitForAddress": "0x2c", "svcSignalToAddress": "0x2d",
        "svcCreateSession": "0x2f", "svcSetThreadActivity": "0x32",
        "svcGetThreadContext3": "0x33", "svcWaitForAddress34": "0x34",
        "svcSignalToAddress35": "0x35", "svcSynchronizePreemptionState": "0x36",
        "svcCreateCodeMemory": "0x4b", "svcControlCodeMemory": "0x4c",
        "svcMapTransferMemory": "0x51", "svcUnmapTransferMemory": "0x52",
        "svcInvalidateProcessDataCache": "0x5d", "svcStoreProcessDataCache": "0x5e",
        "svcFlushProcessDataCache": "0x5f",
        "svcSetProcessMemoryPermission": "0x73", "svcMapProcessMemory": "0x74",
        "svcUnmapProcessMemory": "0x75", "svcMapProcessCodeMemory": "0x77",
        "svcUnmapProcessCodeMemory": "0x78", "svcGetProcessInfo": "0x7c"
      }
    },
    { "type": "application_type", "value": 1 },
    { "type": "min_kernel_version", "value": "0x91" },
    { "type": "handle_table_size", "value": 1023 },
    { "type": "debug_flags", "value": { "allow_debug": true, "force_debug": false, "force_debug_prod": false } }
  ]
}
```

#### 关键补充规则与 `npdmtool` 差分预言机校验
- 若使用 `FH1` 回环 IPC 自取 `KProcess` 句柄技巧，额外补充 **`"svcCreateSession": "0x40"`** 与 **`"svcReplyAndReceive": "0x43"`**；`FH1` 主线程栈设 `0x400000`（4 MiB）。
- **`handle_table_size` 上限 1023**（超过溢出 10-bit KAC 字段，`verify_cfw_npdm` 硬查 `(word>>26)==0`）。
- **严禁借用 SDK Debug FS 权限位**（实机非 debug 交集清除 debug 位致 SD 无权），**严禁通配符 `*` 服务**。
- **`npdmtool` 差分预言机**（`dirt2-switch/scripts/16_npdm_syscall_check.py`）：重编 `npdm.json`，验证除 `0x180..0x27F`（256B hacbrewpack 签名/Build ID 区，成品非零）外与 staged `main.npdm` 逐字节一致；再逐个删除目标 6 个 SVC，**断言每次产出字节必须改变**！

---

### 三、NACP 完整字节表（`control.nacp`, `0x4000` 字节）

| 偏移 | 字段 | 强制值 / 规范 | 踩坑说明 |
| --- | --- | --- | --- |
| `idx * 0x300` | 多语言标题 (`0x200`) + 作者 (`0x100`) | `0`=EN, `14`=简体中文, `15`=繁体中文 | 用 Python `\uXXXX` 写入，防 PS 5.1 变 `???` |
| `0x3025` | `StartupUserAccount` | `0`（None，存档放 SD 时） | — |
| `0x3027` | `AddOnContentRegistrationType` | `0`（`AllOnLaunch`） | 多 NSP DLC 必需 |
| `0x3034` | `Screenshot` | `0`（Allow） | 保留截图 |
| **`0x3035` (12341)** | **`VideoCapture`** | **`0`（Disable）！** | **实机头号杀手**：SDK 易写 `2`（30s 自动录像），直接 NSO 未在 `__appInit` 前预留 **96 MiB**（`nx-hbloader` 有预留）→ **`am 2128-0007 (0xE80)` 紫屏重启！**（`AC-SWITCH` 28E 单改实机治愈） |
| `0x3038..0x3040` | `PresenceGroupId` | Title ID（LE u64） | — |
| `0x3060..0x3070` | `DisplayVersion` | 16B NUL 填充 ASCII（如 `1.24.0`） | 防增量 CMake 缓存残留旧版本号 |
| `0x3070..0x3078` | **`AddOnContentBaseId`** | **`BaseTitleId + 0x1000`** | 多 NSP DLC 挂载必需（如 `0x01000000000a9000`） |
| `0x3078..0x3080` | `SaveDataOwnerId` | Title ID（LE u64） | — |
| `0x3080..0x30A0` | NAND 存档配额 | 全清零（SD 存档时） | — |
| `0x30B0..0x30B8` | `LocalCommunicationId[0]` | Title ID（LE u64） | `ldn:u` 无线联机必需 |
| `0x3148..0x3168` | 其他配额/保留 | 全清零 | — |

- **图标硬约束（`icon_AmericanEnglish.dat`）**：**256×256 Baseline 非渐进 RGB JPEG**、`≤ 100 KiB`、魔数 `0xFF 0xD8`、去 EXIF。

---

### 四、`hacBrewPack` / `hacBrewPack64` 打包陷阱与密钥安全

1. **必须使用 CNMT Digest 修复版 fork**：原版将 CNMT 尾部 32B SHA-256 摘要填零，实机安装器拒装报“未找到内容元数据”（已验证源码位于 `<packer-fork>/source`）。
2. **GCC 15 `-O2` 编译 UB 段错误**（`LaTale ADR-0010`）：Linux/Docker GCC 15.2 下默认 `-O2` 在打印 banner 前段错误 → 改 **`CFLAGS="-O0 -g"`**；Windows 原生 MinGW 编译则跳过 WSL2 `HCS_E_HYPERV_NOT_INSTALLED`（排 `mbedtls/library/net_sockets.c`，加 `-lws2_32 -D_FILE_OFFSET_BITS=64`）。
3. **`>4 GiB` RomFS 必用 `hacbrewpack64.exe`**：防 32 位 PFS0 偏移溢出。
4. **标准命令行**：
   ```bash
   hacbrewpack --keyset <keys> --keygeneration 1 \
     --exefsdir <exefs> --controldir <control> [--romfsdir <romfs> | --noromfs] \
     --nosignncasig2 --nopatchnacplogo --nologo --keepncadir \
     --tempdir <tmp> --ncadir <nca> --nspdir <nsp> --backupdir <bak>
   # DLC 子包（Title ID = Base + 0x1000 + index）：
   hacbrewpack64 --keyset <keys> --keygeneration 1 \
     --addon <base_tid> --titleid <dlc_tid> --romfsdir <dlc_romfs> ...
   ```
   工作目录必须存在 `romfs/` 与 `logo/` 目录（即便为空！）。
5. **密钥安全铁律**：调用子进程前**剥离 `HOME` / `USERPROFILE`**（防静默读 `<user-home>/.switch/<keyset-file>`），重定向 `stdout`/`stderr` 到 `DEVNULL`，严禁复制 `<keyset-file>` 入库/日志，打包前后核验密钥 SHA-256 未变。

---

### 五、突破 FAT32 4 GiB 限制的四大方案与多 NSP 挂载

| 方案 | 优点 | 缺点 | 项目实例与体积 |
| --- | --- | --- | --- |
| **1. ★ 标准 Base + AddOnContent DLC 多 NSP（强烈推荐叠加 HOS 12.0+ 原生 NCA LZ4 压缩层）** | **每包 `<3.8 GiB`**、零分片目录、零 `attrib +A`、零松散 SD 文件、无需 PC 合并，DBI/Tinfoil 直接装；叠加 `hacBrewPackLZ`/`hbptool` 后内核实时透明解压 + 跨文件块级去重，体积再省 **13.6%–75.3%** 且支持仅重装 `01_Base.nsp` 秒级热更新 | 需 NACP `0x3070`、NPDM `aoc:u` 及运行时多挂载；开 NCA LZ4 后需实机 **HOS `>= 12.0.0`**（Eden v0.2.1 不支持） | `AC-SWITCH`（`37.75 → 9.32 GiB` 5×NSP）、`RR3 v0.43.7`（`31.49 → 22.03 GiB` 10×NSP）、`WANGAN v1.4.1`（5 包坍缩至 **3×NSP `9.67 GiB`**）、`FH1 Pass 34–37`（`7.171 → 6.20 GiB` 2×NSP）、`DIRT2`（3×NSP） |
| **2. 小 NSP + 外部 SD 数据 / `<2 GiB` 分卷 `.romfs`** | NSP 仅 **3–5 MB**，增量升级快，易支持 MOD | 首次需拷大 SD 目录 | `AC-SWITCH`（`ACRP`）、`LaTale`（4.88 MB + `switch-external.txt`）、`RR3`（7×`<2 GiB` `.romfs`） |
| **3. Legacy Split-NSP (`00/01/02`)** | 老 Atmosphère 兼容 | 精确 `0xFFFF0000` 切片 + **`attrib +A`** Archive 位 | `DIRT2` 旧脚本 `Pack-Dirt2FullCnNsp.ps1` |
| **4. 单体 `>4 GiB` NSP** | 单文件 | 无法直拷 FAT32，仅限 DBI MTP | `FH1` 单体包（7.172 GiB） |

- **多 NSP 运行时透明挂载模式**（`DIRT2`/`FH1`）：循环 `Base + 0x1001..`，跨 `{NcmStorageId_None, Any, SdCard, BuiltInUser[, GameCard]}` 调 **`romfsMountFromDataArchive(tid, sid, "dlc1")`**（备 `romfsMountDataStorageFromProgram`）；VFS 按 `romfs:` → `dlc1:` → `dlc2:` 只读透明回退，缺失时弹明确指名缺失 NSP 的 Horizon Error Applet。
- **汉化补丁红线**（`DIRT2` 第三方本地化包）：只覆盖 6 个纯数据 `.pssg`/`.lng`，禁带 `xlive.dll`/`msidcrl40.dll`/安装器，且强检 RomFS **0 非 ASCII 路径**。
- **零额外磁盘暂存**：用 NTFS 硬链接（`os.link`）或目录联接（`mklink /J`）瞬间拼出 >8 GiB 临时 `romfs/`！

---

### 六、成品加密回读验收与增量发布纪律

1. **NSP 结构与哈希**：解析 PFS0 头（`<4sIII` + `<QQII`），确认 3 个连续 NCA 且每文件名前缀 == 其 SHA-256[:32]。
2. **`hactool` 与 AES 全解密回读**：校验 Program/Meta 的 `Superblock Hash`/`Hash Table` 与 Control 的 `IVFC Level 0..5` 全 `GOOD`（无签名 CFW 包如实标注签名 `FAIL`）；逐字节比对 `main`、`main.npdm`、`control.nacp`（重点 **`0x3035==0`**）、图标与 CNMT 尾部 32B 摘要。`RR3` `verify-nsp-romfs.py` 执行完整 AES-256-XTS 头 + AES-128-ECB 密钥区 + AES-128-CTR 节 → IVFC L5 逐文件对拍。
3. **NRO 46 项结构门禁**（`WANGAN` `inspect-nro.py`）：验 `HOMEBREW@0x08`、`NRO0@0x10`、`MOD0@0xF0`、ELF64 `ET_DYN` `EM_AARCH64`、`e_entry==0`、`DT_NEEDED==0`、ASCII NACP，配 3 个负控证明有效。
4. **SD 根目录增量发布纪律**（`AC-SWITCH` `create_sd_root.py`）：ZIP 顶层即 SD 根（附 `SHA256SUMS.txt` 与说明）；增量器**硬拦截** `.nro`、`ac_switch_saves`、`joypad`、`small_resources.acrp` 与符号链接/重解析点（`st_file_attributes & 0x400`）；先写 `.incomplete` 再原子重命名；**每次采集设备日志必核 Build ID 与渲染哈希，杜绝“机器有新文件但 HOME 图标跑旧包”的乌龙！**


---

### 补充专题：NSP / NRO / FAT32 发包全流程标准作业书与故障树

打包环节是 Switch 移植工程中最容易出现“**工具退出码为 0，但装机就是紫屏、黑屏、无权限或读不到数据**”的最后一道关口。下面把本工作区跨项目（`AC-SWITCH`、`DIRT2`、`FH1_SWITCH`、`RealRacing3-switch`、`WANGAN_SWITCH_STARTER`、`LaTale-Switch`）验证过的发包流水线拆成可以直接照着执行的操作规程。

#### 一、发包前必须锁定的 6 项“产物身份契约”

任何一次对外测试包或里程碑包，绝对不能从“上一次顺手编出来的目录”拼装，而必须在构建回执里硬性绑定以下 6 个字段：

1. **源码提交与补丁集合**：记录主仓库 commit、子模块 SHA 与本次本地补丁清单；只要有任何未提交改动，必须在版本号后追加脏标记，防止复测时无法还原现场。
2. **GNU Build ID 与渲染/物理指纹**：在编译期注入 `BUILD_ID`、渲染后端标签（如 `deko3d` / `dxvk-nvk`）与物理时钟版本，启动第一行日志必须原样打印。历史案例 `AC-SWITCH PKG-04` 曾经出现玩家回传的 `session.log` 包含 6 段会话却**全都是旧版 `2026.10.25D`**，原因就是 SD 卡新包和 HOME 图标实际安装的旧程序不一致。
3. **锁定单份 ELF 导出双产物**：无论是 Homebrew Menu 启动的 `.nro` 还是装到 HOME 的 `.nso`+`.nsp`，必须由**同一份经过符号检查的 AArch64 ELF** 导出，避免出现“NRO 正常而 NSP 失败是因为两份二进制压根不是同一次编译”的假变量。
4. **Control NACP 字段反向回读**：打包完成后必须使用解析脚本从**最终 `.nsp` / `control.nacp` 字节流**中把关键偏移读回来比对，而不是只看构建脚本传了什么参数：
   - **`0x3034`（截图策略）**：确认与游戏需求一致（通常保留开启以便玩家和 QA 留证）。
   - **`0x3035`（自动录像策略）**：若未主动在内存布局中预留录像缓冲，**必须读回确认值为 `0`**！这是 `AC-SWITCH BOOT-01`（`2128-0007 / 0xE80` 系统 `am` 紫屏重启）最直接的实机教训。
   - **`0x3070`（支持语言/启动标志）**：核对与程序默认语言、本地化资源包匹配，避免冷启进入错语言界面。
   - **图标校验**：`icon_*.dat` 必须是合规 **256×256 Baseline JPEG 且体积 ≤100 KiB**（Progressive JPEG 或超大文件会被 HOME 菜单拒显甚至异常）。
5. **NPDM 权限最小化核验**：严禁顺手抄用官方 SDK 的 Debug 文件系统权限位（`PKG-03` 实证非 debug 路径会在交集计算时悄悄抹掉 debug 位，导致模拟器能读 SD 但实机完全没权限！）。同时禁止使用通配符 `*` 服务名，必须列出游戏实际调用的精确服务名（如 `fs`/`nvdrv`/`audout:u`/`hid`/`apm`/`appletOE`/`socket` 等）与精确 SVC 白名单。
6. **CNMT 与分层 SHA-256 校验**：无论是单包还是 Base + DLC 多包，打包后必须重新解开 PFS0 → NCA → ExeFS/RomFS 做**加密回读校验**，逐项验证 `NSO` 段、`.bss` 大小、CNMT 尾部摘要和文件清单哈希。

#### 二、FAT32 单文件 `< 4 GiB` 拆分决策树与实战策略

几乎所有普通玩家与开发者的 MicroSD 卡都格式化为 **FAT32**（单文件硬上限 `4,294,967,295 B`，工程上务必控制在 **≤ `3.85 GiB`** 以留出安全冗余）。当游戏本体 + 资源超过 `3.8 GiB` 时，按以下决策树选择拆分方案：

1. **资源可按目录天然切分且游戏走 `sdmc:` 读取**：优先把小体积程序打进小 NSP（甚至几十 MiB 的 `-CleanLoader` 模式），把大容量贴图、音频、赛道/视频放在 `sdmc:/switch/<game>/` 下；若某个单文件自身超过 `4 GiB`，则在打包期切成固定分卷（如 `2 GiB` 卷）由自研 VFS 透明拼接读取，对上层渲染与逻辑完全无感。
2. **必须走 RomFS 挂载且总额在 `4–8 GiB`**：采用 **Base NSP + 1 个或多个 DLC NSP** 的标准分包模式（典型如 `FH1_SWITCH` Pass 31 的双 NSP：`3.380 GiB + 3.792 GiB`）。Base 放主程序 + 必要核心数据，DLC 放后续关卡/车辆/语音包，运行时通过 `aoc` / `fsOpenDataStorageByDataId` 逐个挂载。
3. **超大街机/多模块合集（如 `WANGAN_SWITCH_STARTER` 24 模块 / 13.4 GiB）**：采用 **1 主体 + 4 DLC 共 5×NSP** 的矩阵拆分，每个子包严格校验 `< 4 GiB`；同时建立统一资源清单索引，任何一卷缺失时在首屏直接给出中文明确提示（缺哪一卷、期望路径与哈希），而不是进赛道后突然闪退。
4. **增量更新包（`28E → 14A` 模式）**：增量包顶层目录必须**直接对应 SD 卡根目录**（包含 `switch/` 覆盖层、更新说明与校验清单），涉及地图/模型多件套时必须整组更新，禁止让玩家手动零散覆盖个别文件；发包前必须在一份“干净基底的隔离副本”上完整演练一次覆盖并验证解压层级和资源继承没有遗漏。

#### 三、NRO 与 NSP 行为差异排查矩阵（为什么同一个 ELF 结果不一样？）

| 差异维度 | HBL 下的 `.nro` | HOME 安装的 `.nsp`（`.nso`） | 典型故障现象与排查动作 |
| --- | --- | --- | --- |
| **录像内存预留** | HBL  loader 可能默认额外预留 **96 MiB** | 由 `control.nacp` `0x3035` 决定 | NRO 能进、NSP 紫屏 `2128-0007` → 第一步检查 `0x3035` |
| **堆初始化与可用上限** | 受启动模式（Applet vs Title Takeover）强烈影响 | 独立 Application 进程，拿满 3.2–3.5 GiB | 进大图 OOM → 启动日志打印 `appletGetAppletType()` 与实际堆大小 |
| **文件系统权限** | 继承 HBL 已授权的 `sdmc:` 访问权 | 严格受自身 `npdm.json` `fs_access.permissions` 约束 | 模拟器正常、实机读不到配置 → 检查 `0x200000` 并做实机读写自检 |
| **服务与 SVC 白名单** | 往往宽于定制 NPDM | 缺一项 SVC 直接触发 `SVC` 拒绝/异常 | 动态重编译（`SVC 0x73/74/77`）必须对照 NPDM 逐项核验 |
| **退出与 HOME 生命周期** | 返回 Homebrew Menu | 返回 Horizon OS HOME 并触发 `am` `SelfExit` | 直接调 `svcExitProcess()` 报系统错误 → 必须走 `appletMainLoop` / exit mode 1 |
| **旧程序残留** | 覆盖 `.nro` 文件立即生效 | 必须重新执行一次系统安装动作！ | 以为测的是新版其实跑的旧图标 → 核对启动日志第一行 `BUILD_ID` |

#### 四、双线合规发布清单（源码审阅版 vs 玩家本地数据流）

无论是维护开源仓库还是做私有审阅快照，都应严格执行 `AC-SWITCH PKG-07` 与 `RealRacing3-switch -CleanLoader` 的双线策略：
- **干净源码/审阅线**：仅包含运行时源码、构建配方、转换器代码、中性界面与许可文本；`.gitignore` 强制屏蔽一切原版资产、ROM、ISO、XEX、`.so`、`.spf/.ldt/.tbl`、固件与密钥。
- **本地合法输入线**：转换脚本与打包脚本显式接收用户本地已授权的游戏目录作为输入参数，在本地产出 NRO/NSP 与数据覆盖层；随包 `SHA256SUMS.txt` 与 `package.manifest` 保证每一步产物可复查、可回滚。

---

### 七、Horizon OS 12.0.0+ 原生 NCA LZ4 压缩层与跨文件块级去重标准方案（`hacBrewPackLZ v1.5.7` / `hbptool.exe`）

自 2026-12-22 至 2026-12-25 起，工作区四大主力大型项目（`AC-SWITCH`、`RealRacing3-switch`、`WANGAN_SWITCH_STARTER`、`FH1_SWITCH`）已全面导入 **Horizon OS 12.0.0+ 原生 NCA 压缩层（Native NCA Compression Layer）**。对于未做极限专有压缩或含大量跨车/跨赛道共享资产的移植游戏，这是**在不改动一行游戏运行时代码的前提下，最高可砍掉 30%–75% 安装体积并直接减少 FAT32 分包数量**的终极封装武器。

#### 7.1 核心架构原理与四大工程收益

1. **100% OS 内核透明实时解压（零 VFS 代码入侵、零帧率损耗）**：
   - 不同于需要自己写 VFS 解压器的自定义归档格式，`hacBrewPackLZ v1.5.7` / `hbptool.exe` 直接生成符合 Nintendo Switch **Horizon OS 12.0.0+ 原生 `fssystem` 规范的 NCA Compression Layer**（采用 **LZ4 HC Level 9** 高压缩比编码）。
   - 游戏挂载 `romfs:` 或 `dlc1:`..`dlcN:` 后，由 Horizon OS 文件系统内核（以及原生支持该层的 **Ryujinx**、**Citron**）在底层按块实时流式解压；**游戏 C++ 运行时 VFS、着色器包读取器与资产流送器无需修改任何一行代码**，无需任何外置 sysmodule 插件，无需 PC 端解包工具，也无需处理传统 `00/01` 分片目录的 FAT32 Archive 位（`attrib +A`），实测运行期 **0 FPS 损失**。
2. **16 KiB / 64 KiB 跨文件块级去重（Cross-File Block-Level Deduplication）**：
   - 在按 `16,384 B`（`16 KiB`）或 `65,536 B`（`64 KiB`）切块压缩前，工具会在同一 NCA 的完整 RomFS 镜像内执行**跨文件相同数据块哈希去重**。
   - 这对移植游戏威力极大：例如街机/赛车游戏不同车型目录下完全相同的公共内饰贴图、公共音效库、重复 shader/材质块或对齐填充区，只会在物理 NCA 中存储一份！`WANGAN_SWITCH_STARTER` 的 `02_DLC1_Cars_Tokyo.nsp`（`40,469` 个文件）仅块级去重一项就白省了 **`1.29 GB`**，`FH1_SWITCH` 的 Base 包也仅靠块去重就省下 **`631.1 MB`**。
3. **`--separatedlc` 增量秒级热更新与 SD 可写 MOD 层完美共存**：
   - 压缩时统一开启 `--separatedlc`，保持 Base 主程序包（`0x...8000`）与各个 AddOnContent 数据包（`0x...9001..900N`）物理独立。
   - 日常修复引擎 Bug、调整物理或更新预编译 `.dkpk`/`.dksh` 着色器时，**只需重新压缩并覆盖安装 `01_Base.nsp`（仅 `0.23–2.79 GiB`）**，其余数 GB 乃至二十余 GB 的赛道/车辆 DLC 包 100% 免重打、免重拷、免重装（如 `pack_fh1_nsp.py --lz4 --base-only`）；同时 `sdmc:/switch/<game>/` 下的玩家自制 MOD 与多代存档依然保持最高 VFS 覆盖优先级。
4. **严格的 GPLv2 许可证防火墙隔离**：
   - `hacBrewPackLZ v1.5.7` / `hbptool.exe`（GPLv2）**仅作为宿主机离线打包流水线的最后一道外部独立 CLI 可执行程序**对已生成的 `.nsp` 做容器重封装，绝不静态链接或包含进游戏运行时代码仓，确保 BSD/MIT/洁净室引擎 0 许可证污染。

#### 7.2 四大项目实测 NCA LZ4 压缩率与去重账本（全员单文件 `< 3.80 GiB` FAT32 直拷）

| 项目与发包版本 | 压缩前原始规模 | NCA LZ4 参数与最终 FAT32 分包布局 | 实测压缩比 / 净省空间与去重贡献 |
| --- | --- | --- | --- |
| **`AC-SWITCH`** (`2026.12.22B` 单体 / `2026.12.23A` FAT32 5-NSP) | `19,654` 个文件，原始体积 **`37.75 GiB`** (`40,531,402,404 B`，30 赛道 + 190 辆车全量包) | `hbptool convert --level 9 --blocksize 65536` (`lz4-l9-b65536`)：<br>• 单体包：`9.15 GiB` (`9,821,672,152 B`，压缩比 **`24.23%`**)<br>• **FAT32 5×NSP**：`01_Base` **`0.228 GiB`** (`30.4%`) + `02_Tracks1` **`2.130 GiB`** (`20.8%`) + `03_Tracks2` **`2.508 GiB`** (`24.5%`) + `04_Cars1` **`2.148 GiB`** (`26.0%`) + `05_Cars2` **`2.301 GiB`** (`27.8%`) = **`9.32 GiB`** (`10,001,999,192 B`) | **总压缩比 `24.68%`（净省 `75.32%` / `~28.43 GiB`！）**，38 GiB 巨型全量包压进 10 GiB 内 FAT32 直拷 |
| **`RealRacing3-switch`** (`v0.43.7` FAT32 Modular LZ4 10-NSP) | **`31.49 GiB`**（Base + 4 个原版高清资源 DLC + 5 个 AC 车辆/赛道插件 DLC，含 **242 台 AC 车 + 305 条 AC 赛道**） | `hacBrewPackLZ` Level 9（`01000000000c8000` + `9001..9009` 共 **10×NSP**，单包耗时仅 `10.6–15.2 s`）：总计 **`22.03 GiB`**；其中 AC 改装车包 `06` 由 `2.958 → 1.492 GiB` (**`-49.55%`**)、`07` 由 `2.957 → 1.445 GiB` (**`-51.14%`**) | **净省 `30.0%`（省下 `9.46 GiB`）**；玩家可按需选装任意 AC 车辆/赛道插件 NSP |
| **`WANGAN_SWITCH_STARTER`** (`v1.4.0 / v1.4.1` FAT32 3-NSP) | 原始 **`~13.48 GiB`**（未压缩前受 4 GiB 限制必须拆为 **1 Base + 4 DLC 共 5×NSP**） | `hbptool convert --level 9`（Base 用 `b16384`，DLC 用 `b65536`）**直接把 5 包坍缩为 3×NSP**（`01000000000d8000` + `9001..9002`）：<br>• `01_Base`：**`2.79 GiB`** (`2,626` 文件, `lz4-l9-b16384`)<br>• `02_DLC1_Cars_Tokyo`：`4.800 →` **`3.126 GiB`** (`40,469` 文件)<br>• `03_DLC2_UI_Areas`：`5.605 →` **`3.753 GiB`** (`8,687` 文件) | **5×NSP 缩减为 3×NSP，总计 `9.67 GiB`**；其中 `DLC1` 跨文件块去重高达 **`1.29 GB`**，`DLC2` 块去重 **`166.4 MB`** |
| **`FH1_SWITCH`** (`v0.9.5 Pass 34–37` FAT32 2-NSP) | **`7.171 GiB`**（双 NSP：`3.380 GiB + 3.792 GiB`，原盘已高度 XMA/DXT/LZX 压缩） | `hacBrewPackLZ compress --separatedlc --verify --noautoupdate --level 9`：<br>• `1_ForzaHorizon_Base_Main.nsp`：**`2.622–2.631 GiB`**（省 `775.6 MiB`）<br>• `2_ForzaHorizon_Data_DLC.nsp`：**`3.572 GiB`**（省 `225.6 MiB`） | 总计 **`6.193–6.203 GiB`**（净省 **`~1.00 GiB` / `13.6%`**，其中 Base 块去重 **`631.1 MB`** + DLC 块去重 **`74.7 MB`**）；自 Pass 35 起全线切换为 **LZ4-only** 交付 |

> **块大小（`--blocksize`）经验法则**：对包含大量大贴图/模型/赛道包的数据型 DLC 统一采用 **`65536`（`64 KiB`）** 以压榨最高 LZ4 字典窗口与去重率；对频繁随机小粒度读取的程序/配置型 Base 包可采用 **`16384`（`16 KiB`，如 `WANGAN` `01_Base`）** 或 **`65536`**（如 `AC-SWITCH`）。

#### 7.3 五条 NCA LZ4 兼容性、回读校验与升级血泪红线（Non-Negotiable！）

1. **实机固件硬门槛 `HOS >= 12.0.0`**：
   - NCA 压缩层由 Nintendo 在 **Horizon OS 12.0.0** 引入内核 `fssystem`。低于 12.0.0 的远古实机系统无法挂载压缩 NCA；发包说明首行必须写明 **“系统要求：Switch 实机系统固件 ≥ 12.0.0 + Atmosphère（需目标自制运行环境支持未签名自制 NSP 挂载）”**。
2. **模拟器兼容矩阵（⚠️ Eden v0.2.1 不兼容红线！）**：
   - **Ryujinx（Vulkan）** 与 **Citron**：**原生完整支持**挂载和运行 NCA LZ4 压缩包，实测加载与运行 **0 帧率损耗**。
   - **Eden v0.2.1**：**不支持 HOS 12.0+ NCA 压缩层！** 直接丢入 LZ4 版 NSP 会加载失败或报损坏。如果项目自动化回归门禁包含 Eden v0.2.1，必须用未压缩 `.nro` 或在 `build_nsp.py` / `pack_fh1_nsp.py` 不传 `--lz4` 产出一份未压缩测试包，**严禁把 Eden v0.2.1 的挂载失败误判为游戏代码崩溃！**
3. **回读校验工具大坑（⚠️ 严禁用传统 `hactool` 验 LZ4 NCA！）**：
   - 传统上游 **`hactool` 不支持解析 NCA Compression Layer**，对合法生成的 LZ4 NSP 执行校验会**稳定误报 NCA 损坏 / Hash FAIL**！
   - **唯一合规的 L3 加密回读手段**：紧跟在压缩步骤之后执行 **`hbptool.exe keptcheck -k <<keyset-file>> <out_lz4.nsp>`** 或 **`hacBrewPackLZ.exe compress ... --verify`**，随后在打包脚本中自行重解析外层 `PFS0` 魔数（`<4sIII` == `b"PFS0"`）、清点 `.nca` / `.cnmt.nca` 条目、计算整包 SHA-256 并硬断言 **`new_size <= FAT32_MAX_BYTES`**（建议安全线 `3.80–3.85 GiB`，硬上限 `0xFFFF0000` / `0xFFFFFFFF`）。
4. **分包数量坍缩后的旧 DLC 孤儿槽位清理规矩**：
   - 当某项目引入 LZ4 后将分包数从 5 包缩减为 3 包（例如 `WANGAN` 废除了旧版 `01000000000d9003` 与 `01000000000d9004`）时，老玩家若直接覆盖安装新 3 包，机器里残留的旧 `DLC3`/`DLC4` 仍会被 `aoc` 枚举挂载，既浪费数 GB 空间又可能造成旧资产覆盖污染！必须在安装说明里置顶提醒：**从旧多包版升级前，先在 DBI / 系统数据管理中彻底卸载旧版残留的额外 DLC 槽位**。
5. **同版本号热更 `01_Base.nsp` 后的模拟器 PPTC 缓存清理**：
   - 在 Ryujinx 上使用 `--separatedlc` 仅重装同 `DisplayVersion` 的 `01_Base.nsp` 后，旧版 AArch64 `.nso` 编译出的 **PPTC（Profiled Persistent Translation Cache）** 不会自动失效，极易引发诡异跳转崩溃；覆盖安装后务必右键游戏执行 **Purge PPTC Cache**（或清空对应 Title 的 `cache/cpu` 目录）。


---

<a id="chapter-07"></a>

## 第 7 章：07 · 崩溃错误码速查、模拟器差异矩阵、自动化 QA 与防假绿铁律

## 07 · 崩溃错误码速查、模拟器差异矩阵、自动化 QA 与防假绿铁律

本文是排障与验收速查手册：收录全部项目实遇的 20+ 个 Horizon Result 码与 ARM64 ESR/FAR、本地 `<emu-testbed>` 测试环境规格、五大运行环境差异矩阵、自动化 QA/硬件条码/Fuzzing 配方，以及 12 条防假绿/防假红工程治理铁律。

---

### 一、Switch 崩溃、Result 错误码与 ESR/FAR 诊断百科

| 错误码 / 现象 | 常见误判 | 真实根因 | 已验证修复 | 来源 |
| --- | --- | --- | --- | --- |
| **`2128-0007 (0xE80)`** `am` (`0100000000000023`) 紫屏重启 | 怪固件 (22.5/23.0.1)、排插件、误以为其他 NRO 对照=NSP | (A) 成品 NACP `0x3035 = 2` 自动录像，直接 NSO 未在 `__appInit` 前预留 96 MiB；(B) Title ID 缺 `0x8000` 应用位 | (A) 改 `0x3035 = 0`；(B) 置位 `0x8000` 并从成品回读 | `AC-SWITCH`, `RR3` |
| **`0x1759` (5977)** `nvMapCreate` | 误怪模拟器 `NVDRV STUBBED` | 用户态拒 `size==0`、未 4 KiB 对齐或 `pitchStride==0` | 对齐 `0x1000`、尾加 `0x400`、显式填 `pitchStride` | `WANGAN` M4-03 |
| **`0xD401`** `InvalidMemoryState` | — | (A) `AliasCode` 二次改权或 `None→None`；(B) `SVC 0x74` 调 `SVC 0x73`；(C) 堆缺 `BIT(23)`；(D) 退出未解 `0x74/0x78` | (A) 页合并单次切换；(B) 改 `SVC 0x75`；(C) 经 `0x77+0x73` 提升；(D) 逆序全解 | `RR3`, `FH1` |
| **`0xCE01` / `0x1CE01`** 资源耗尽 | 以为 RAM 满 | (A) 第 11 个 `CodeMemory` 对象超上限 10；(B) 碎片化 4 KiB 映射耗尽 `KMemoryBlock` slab | (A) 限 Arena 数（Box64=6）；(B) 合并为 1–2 MiB 粗粒度 tile | `RR3`, `DIRT2`, `FH1`, `WANGAN` |
| **`0xDC01`** `InvalidMemoryRange` | — | 普通 `svcMapMemory` 混入 `virtmemFindCodeMemory` 区间 | 分离地址池，不混用 | `RR3` v15 |
| **`0xD801` / `0xE401`** `InvalidHandle` | — | 独立 NSP/Eden 下 `envGetOwnProcessHandle()==0` 时调 `SVC 0x77` | 回环 IPC `0x40/0x43/0x21` 自取句柄，或退回 `0x4B/0x4C`/`0x04` | `DIRT2`, `FH1`, `RR3` |
| **`0x2B59`** `BadGfxDequeueBuffer` | GPU 驱动崩 | 同进程 `consoleInit/Exit` 后热切 Mesa EGL | 禁混用控制台软帧缓冲与 EGL | `RR3` 0.18.3 |
| **`0x1272`** `AlreadyOpened` | — | EGL 打开默认 `NWindow` 后再调 `viOpenDefaultDisplay` | 统一窗口所有权或开独立 `vi:u` 会话 | `WANGAN` |
| **`0x1159`** `UserBreak` / Abort | — | (A) `hidGetSharedmemAddr()==nullptr` 时读触控；(B) `hidInitializeTouchScreen` cmd 11 被拒；(C) 后台线程存活强拆退出 | (A) 判空；(B) 跳过 init；(C) 回 SDL 主线程走 `SelfExit` | `RR3`, `DIRT2` |
| **`0x4B59`** `IncompatSysVer` | 音频损坏 | HOS 3.0.0 调 4.0+ `audoutFlushAudioOutBuffers` | 等释放→`Stop`→`Contains` 确认→释放 | `WANGAN` |
| **`0xD5C`** GPU 通道超时 | — | `deko3d` AutoKick 缺 SDK 围栏记账 | 改每 16 次操作调 `Gpu::checkpoint()` | `DIRT2` |
| **`ENOSYS = 88`** `std::terminate()` | — | `libnx 4.12` 缺 `__syscall_thread_detach` 致 `std::thread::detach()` 抛异常 | 自供强符号后台 `svcWaitSynchronization` 回收线程 | `FH1`, `DIRT2` |
| **`sqlite=1802 (EIO)` / `28`** | 文件损坏 | `sdmc:` devoptab 下 `open+mmap+fsync` 不稳 | 改单文件原子 JSON 或二进制容器 | `ani-switch` v0–v5 |
| **`ESR 0x92000005`** (Data Abort L1) | 误解码为 PAC/SPAL `0x0C` | 映射前发布 `loadBias` 或对称 `±4G` 误杀实机 +259 GiB 堆指针 | `loaderMainImageMapped()` 守卫 + 放宽 `[-4G, +512G)` | `RR3` 2026-11-10 |
| **`ESR 0x92000006` (`FAR=0x28`)** | 普通空指针 | `tpidr_el0==0`，Bionic 栈金丝雀读 `[tpidr_el0+0x28]` | 所有入口与线程蹦床包 `GuestTlsScope` | `RR3` 0.19.0 |
| **`ESR 0x92000147`** | — | 在 `SVC 0x77` **之后**调 `armDCacheFlush(processBacking)` | 必在 `SVC 0x77` **之前** flush | `RR3` 2026-11-03 |
| **HOME 后蓝灯永久卡死** | — | `appletUnlockExit()` 放在 `userAppExit()`（`main()` 返回后） | 移回 `main()` 返回**前**；禁调 `socketExit`/`romfsExit` | `ani-switch` v28.1 |
| **Citron `0xC0000409`** (`ucrtbase`) | 怪 `NVDRV STUBBED` | MME `FillRegisters` 宏上传向量引用失效 | `--wrap=nvIoctl2` 重写单块 8,192 B；或切 Ryujinx | `AC-SWITCH`, `WANGAN` |
| **Citron `0xC0000005`** (`PRET`) | Shader 语法错 | GLSL `main()` 提前 `return` 让 `uam` 生成 `PRET` | 改结构化 `if / else if / else` | `AC-SWITCH` |

*跨次崩溃比对诀窍*：同固件下始终用 **`PC − 模块基址`** 和回溯相对偏移比较（`AC-SWITCH` BOOT-02）。

---

### 二、模拟器差异矩阵与本地测试环境（`<emu-testbed>`）

- **本地便携环境规格**：`<emu-testbed>/Eden-v0.2.1/`，含 `eden.exe`（62.0 MB Qt GUI，支持截图/DSU）、`eden-cli.exe`（34.4 MB CLI 无头，`-g <.nro|.nsp>`）、`<keyset-file>`（15,834 B）、Switch **23.0.0 固件**（238 个 NCA 文件，`HOS 23.0.0 测试固件.zip` 340 MB）。
- **项目隔离模式**：每项目拷贝独立 `user\sdmc\switch\<app>\` 并自动正则修改 `qt-config.ini` 静音（`volume=0`, `audio_muted=true`, `muteWhenInBackground=true`）。

| 环境 | 最适合做什么 | 全部已记录的差异与坑 |
| --- | --- | --- |
| **Eden v0.2.1** | CPU/内核/GL 回归、自动化 CLI/GUI CI | ① Guest `stdout` socket IPC（`WriteBuffer 0x100 > 0x80`）**永久阻塞 `printf()`** → 改 256 槽异步环泵；② `fsdev_write`/`IFile::Flush` 丢末行 → 改逐行 `open+write+close`；③ Capture 截图造成 **~2.1 s DSU 轮询静默窗** → 脚本等 ≥2.4 s 再注输入；④ `pthread_create` 延迟调度（勿在 `set_name` 等 `WaitStarted`）；⑤ 高频写文件崩 `Service.FS rc=-1` → 45-tick 合并刷盘；⑥ `libdeko3d 0.5.0` 首提交崩 `maxwell_3d.cpp` |
| **Citron** (`0237a9b88`) | 非 GPU 服务自检、MME 诊断 | ① `dkQueueCreate` 崩宿主 `0xC0000409`；② 缺 Maxwell `PRET` 流分析（`0xC0000005`）；③ `ani-switch` 卡在 `lblInitialize` 后（`RR3` NRO 可跑）；④ GUI 丢 stdout/stderr，t=0.014s 覆写 `sdl2-config.ini` 阻 Trace 日志 |
| **Ryujinx / Ryubing** | **真 `deko3d` GPU 像素回读、3D NSP 实景** | ① 两个已修 Ryubing GL Bug：漏转发 `MultisampleEnable`；同 Bpp 恒等 DMA 拷贝把像素数当字节数（128×96 只剩 32×96）；② 更新器递归删共享目录 `*.ryuold`（须独立 12 文件拷贝）；③ NRO 只读锁冲突默认 RW 打开 |
| **Host Mesa** | 逻辑回归 / 像素 oracle | **`llvmpipe`** 快 38.75× 但出**单色空帧**；截屏/视觉验证**必用 `softpipe`**（0.6 FPS） |
| **Switch 实机** | 唯一终极真值 | 内存/核数/频率/堆偏移(+259G)/`AM`/`NVN`/`deko3d` 行为/SD 吞吐均与模拟器存在实质差异 |

---

### 三、自动化 QA、硬件帧号条码采集与 Fuzzing 配方

1. **实机 80 块二进制帧号条码采集**（`LaTale-Switch` `docs/acceptance/display-capture.md`）：写入 `sdmc:/latale/frame-capture.txt` 内容 `LTFRAMECAPTURE 1` → 在 `(64, 640)` 画 `640×12` 80 块黑白条码；掌机用 240 FPS 相机、底座用无插帧 HDMI 采集 ≥600 帧间隔，跑 `verify_switch_display_capture.py --require-hz 59.9`，数学证明真实刷屏与最大持帧 ≤25 ms。
2. **脚本化输入 + 自动截屏**（`DIRT2` `Test-Nsp-OnEden.ps1`）：通过 `env.txt` 注入 `DIRT2_INPUT_SCRIPT="20 start 0.4; ... 48 ry=0.5 2.0;"` 与 `DIRT2_SCREENSHOT_EVERY/COUNT`，配 `-UseRomfsOnly` 验零松散文件、`-CleanConfig` 验首次配置生成。
3. **硬件级 Maxwell 原语自检**（`FH1` `deko3d-xenos-render-test.nro`）：`RT.0–RT.10` **37/37 PASS**（含 `RT.5w` 直查原始 Maxwell 命令字 `0x90110369`/`0x600808E4` 与 `RT.10` `16×16×16` 3D LUT 跨切片 `z=0/8/15` 像素回读）。
4. **红手套导航与 400s Soak**（`RR3` `.build/gate.ps1`）：73 项变异验证契约 + `glScissor` 检橙按钮自动进赛道 + 32 位 `sdist` 差值按**有符号 `int32_t`** 防 4.29B 回绕尖峰 + 180° 轨道死循环检测。
5. **差分与 Fuzzing 基线**：
   - `DIRT2`：Unicorn `UC_MODE_32`（1,346×256）、从真实生成 C 抽出与原生 Hook 对拍（10,000 + 70,000 次）、GCC 16.1 vs Clang 22 Unicorn（**16,384 例**）、`WRITE_DISCARD` 1,000× 压测。
   - `WANGAN`：ELF32 Loader **60,161 例** ASan/UBSan（抓出 `DT_NEEDED` 缺 `memchr` 越界读 `F-OOB-1`）；JVS **600,500 例** Fuzz（抓出 `CMD_READ_ANALOGS` 越界读 `E0 FF 03 22 11 35`）。

---

### 四、防假绿 / 防假红 12 条工程治理铁律

1. **五级证据严禁混淆**：`静态审阅/源码` ≠ `宿主编译/单测` ≠ `目标编译/结构审查` ≠ `成品回读/模拟器运行` ≠ `Switch 实机验证`。
2. **三级观测强度**：**`像素/截图级` > `日志级` > `静默无报错级`**（曾有“自检全绿”而截屏含 3 条红字错误！）。
3. **固定 7 词状态表**：`NOT_STARTED` / `IN_PROGRESS` / `PASS` / `FAIL` / `BLOCKED_INPUT` / `BLOCKED_ENV` / `DEFERRED`（缺项填 `UNKNOWN`）。
4. **强制区分度/消融实验（Ablation）**：每项测试须有负控或单行回退证明会变红，并断言消融标记**确实落地源码**；区分退出码 2（用法错）与测试失败。
5. **PowerShell `-match` 假阳性大坑**（`ani-switch`）：`-match` 不区分大小写，`Fault` 会误命中 `Using de[fault] NAND`！**必用 `-cmatch` + 词边界**：`'SIGSEGV|SIGABRT|\bFatal\b|Unhandled [Ee]xception|Guest [Ff]ault|ApplicationProcessorException'`。
6. **权威门禁期间冻结主干树**：门禁多次重建做消融，并行改源码会产生自相矛盾的 13/2 vs 15/0 结果。
7. **唯一临时目录**：禁硬编码 `/tmp/elf32-tests`，并行任务用 `WORK=...-$$`。
8. **判据行首锚定 `^`**：防子串撞车（`sysenter criterion exit=` 撞 `enter criterion exit=`），`SKIP` 不打印标记行。
9. **三重新鲜度不变量**（`FH1`）：查每 TU `.err` 为 0 字节且无 `error:`；查 `.nro` 比 `.elf` 新且 `elf2nro.err` 空；查 SD 卡实际部署 SHA-256 匹配当前产物。
10. **Windows `ENOSPC` 磁盘满伪装**：`E:` 写满曾伪装成 `ld: Input/output error` 并静默截断写入！编辑前后记录 SHA-256。
11. **按自有 PID 清理模拟器进程**：**严禁** `Stop-Process -Name eden*` 误杀共享同一台机器的其他并行项目！
12. **日志与探针防误读**：`printf` 宏里写 `{}` 会原样输出字面量（用正控探针确认宏已编入）；查 session banner 数（必须为 1）防混入旧轮次；先查去重地址数再怪模拟器放大故障（1,024 行往往是 `1024×4 B = 4 KiB` 线性页扫描！）。


---

### 补充专题：从十六进制崩溃报告到源码行号的完整排障手册

实机崩溃不可怕，可怕的是没有结构化地锁定现场。本节整理了一套跨 6 大移植项目反复验证的**标准崩溃分诊流程（Triage Playbook）**，帮助你在 10 分钟内从一份冷冰冰的 Atmosphere Fatal 报告或日志断尾定位到真正的第一失效层。

#### 一、标准六步崩溃定位流程（每次崩溃按顺序走，绝不跳步）

1. **先锁定“真实运行的程序身份”**：拿到报告第一件事不是读寄存器，而是核对本次会话的 `BUILD_ID`、程序 SHA-256、固件版本、CFW 版本、启动入口（HOME NSP / 转发器 / HBL NRO）、以及活动 SD 覆盖层路径。若缺任意一项，立刻标记证据不足，避免拿旧包日志修新代码。
2. **用 `PC - module_base` 归一化地址**：Switch 开启 ASLR 后每次启动模块基址不同，直接比对绝对地址毫无意义。先从 Fatal 报告读取故障 `PC` 与 `LR`，减去对应模块基址得到相对偏移，再喂给 `aarch64-none-elf-addr2line -e <unstripped.elf> -f -C -i <offset>` 还原出精确函数名、文件名与内联调用栈。**发包时永远保留一份与成品同源的未剥离（unstripped）`.elf` 归档！**
3. **区分崩溃类型与 ESR / Result 来源**：
   - 如果是 **系统进程崩溃**（如 `Program ID = 0100000000000023` 系统 `am`、`0100000000000010` `nvdrv` 或 `fs`），说明问题出在你的 **外部契约**（NACP 元数据、NPDM 权限、共享内存/GPU 通道协议、文件句柄泄漏），此时只查自己应用内的 C++ 逻辑往往南辕北辙！
   - 如果是 **应用自身异常**，先看 `ESR` 与 `FAR`：`FAR == 0x0` 或极小偏移通常是空指针解引用；`FAR` 落在客体保留地址区间说明重编译/重托管的物理映射或页保护（`SVC 0x73/74/77`）未就绪；如果是 `Instruction Abort` 落在非代码段，重点排查跳板/虚表损坏、`std::thread::detach()` 导致 NRO 提前卸载、或 Box64 Arena 写权限未切换。
4. **判断“最早失效层”而非“最后报错层”**：例如 `DATA-01`（Laguna Seca 加载停在 `2048/3710`）表面是贴图加载后的几何上传崩溃，真正根因是普通赛道路径逐块申请 `DkMemBlock` 耗尽句柄/内存；`DATA-04`（阿斯拉达“像贴图花了”）表面是渲染贴图异常，先证明 39 张贴图顶级 mip 与 PC 逐字节一致后，才锁定是 66 个子网格顶点恢复错误。**每次排查强制写下“排除了什么”和“当前最早确认失效的那一层”。**
5. **一次只改一个变量做 A/B 对照**：当年 `AC-SWITCH BOOT-01` 曾经历升级固件、排查插件（如 SaltyNX）、反复重装的弯路，直到保留原 NSO/NPDM/图标、**只改 `NACP 0x3035` 一个字段**才瞬间实机进游戏。遇到偶发白闪、启动挂死或紫屏，严禁一次提交 5 个“顺手优化”。
6. **区分“模拟通过”与“实机通过”**：针对模拟器（Eden / Citron / Ryujinx）与实机的经典差异，必须独立核对：
   - **权限与沙盒**：模拟器普遍放宽 NPDM 文件系统位与 SVC 限制；
   - **硬件缓存/压缩/屏障**：模拟器往往忽略 `dsb st`、`DkBarrier_Primitives` 缺失 WFI/TEX 失效、以及 `RGB10A2` `HwCompression` 失步，导致 `FH1_SWITCH` Pass 19/31 出现的“模拟器完全正常、实机纯白闪屏”；
   - **真实频率与带宽**：模拟器跑在桌面 4+ GHz CPU 与几百 GB/s 显存上，完全掩盖 Tegra X1 3 核 A57 与 25.6 GB/s 带宽瓶颈；
   - **SD 随机 I/O 延迟**：模拟器直接读写宿主 NVMe SSD，永远测不出 `sdmc:` 小文件 `stat`/`fflush` 的真实灾难。

#### 二、自动化 QA、回归基准与防假绿 12 条细则补充

为了防止“改好 A 坏了 B”或“把根本没执行到测试路径当成 PASS”，每个达到可玩阶段的项目建议建立以下 4 层自动化回归网：

1. **宿主侧无头单元测试（毫秒级）**：验证字节序、重编译器指令语义（如 `DIRT2` 的 70,000 次 Unicorn 差分测试）、格式解析器（如 `AC-SWITCH` `ACRP` / `RR3` `test_kn5_converter.py` 16 条往返测试 / `test_track_converter.py` 6 条赛道测试）、存档多代损坏注入（`GenerationStore`）、以及输入边沿状态机（如同时按住升降挡松一键不产生伪造新沿）。
2. **静态产物与二进制门禁（秒级）**：在每次构建后自动跑脚本检查 `DT_TEXTREL == 0`、`DT_RELR == 0`、无意外 `UNDEF` 符号、NRO/NSO 大小预算、NACP `0x3035 == 0`、NPDM `npdmtool` 差分、以及所有引用文件哈希与清单一致。
3. **模拟器确定性回放与条码对齐（分钟级）**：利用固定种子与脚本化输入（如 `fh1-hitch-drive.fh1test`、`RT.0–10` 37 项检查、80 块帧号条码同步抓拍），自动检测黑屏、纯白闪屏、丢帧尖峰与像素回归。每次画质/条纹排查前先跑一次**原样替换负控**证明捕获流水线本身逐像素可复现！
4. **实机专项验收表（发布前必跑）**：冷启（干净 SD 数据 + 升级存档各一次）、可见首帧计时、主菜单响应、核心场景连续跑图/比赛、音频连续性、手柄/扳机/触控/断连重连、HOME 切出与休眠唤醒恢复（验证 APM 频率重下发！）、正常退出（不报系统错误）及重进读档。**凡是没在真机上实际跑过的项，报告里必须用粗体写明 `NOT_RUN_ON_DEVICE`，绝对禁止口头含糊为“已验证”。**

#### 三、常见“假绿（False Green）”信号识别表

| 看起来像成功 | 实际可能隐藏的致命问题 | 必须补做的真验证 |
| --- | --- | --- |
| 编译/打包命令 exit 0 | 工具内部子命令失败、非标 NSO 转换器产出损坏段/BSS、旧脚本打包旧 ELF | 解析产物头/段/Build ID 与反向加密回读 |
| 模拟器进了主菜单 | 实机无 SD 权限、缺 `0x3035` 紫屏、未测过真正的 3D 驾驶/战斗负载 | 实机安装版从 HOME 启动并跑进核心玩法 |
| 某优化让 FPS 变高了 15% | 其实只是画面黑屏/丢了阴影/跳过有效 draw（如 `bsk=14` 砍掉真绘制） | 截图逐项核对视觉一致性 + 同机位对比 |
| 日志打印“异步工作线程跑了 150 ms” | 误以为卡死了主线程，其实主线程等待时间为 0 ms | 把后台耗时与主线程 fence/wait 耗时拆开统计 |
| `mediump` 编译零警告零报错 | `uam` 静默忽略并产出完全相同的 FP32 指令 | 检查最终反汇编机器码与实机 GPU 时间 |
| 残差校验通过（`max dev = 2.79e-08`） | 与解密共享同一份掩码，掩码错时仍自洽 | 用独立于实现的判据交叉验证（如法线 vs 绕向一致率） |
| 删掉大 `.o` 后 ELF 变小了 9 MB | `elf2nro` 早已 GC，最终 NRO 字节数 0 变化 | 直接比较最终发包 `.nro`/`.nso` 字节数 |


---

<a id="chapter-08"></a>

## 第 8 章：08 · 真实移植工程编年史、格式字节布局与排障案例档案

## 全项目编年史、42 条 `AC-SWITCH` 案例库与生态系统档案

本档案忠实记录 各移植工作区 全部移植项目、参考工程与工具链的里程碑、核心故障案例编号（含 **`AC-SWITCH` 全部 42 条案例 ID**）、崩溃地址与未闭环问题，作为跨项目检索的“永久记忆库”。

---

### 一、`AC-SWITCH`（含 `ac-android` 跨端对照）全记录

#### 1.1 关键实机帧率与 ACR15 回放演进
- **早中期基线**：V28 `33.40 ms` / `27.37 ms`；10-12 暂停态 GPU `66.76 / 71.15 ms`（直接暴露离屏/填充瓶颈！）；04C 浙江赛道 GPU `23.544 ms`；20A Magione 最差窗口 **`269 ms`**（`240 ms` 物理 + `48 ms` 渲染）。
- **11-08 固定 15 车 Spa TV1 回放**：低频性能档 **`17.50 FPS`** / 高频性能档 **`28.32 FPS`** / 高频画质档 **`17.93 FPS`**。
- **ACR15 回放帧率爬坡**：`G (11.1 FPS) → H (14.2) → I2 (19.3) → 23C (26.8) → 24D (28.0) → 05A (30.15 FPS)`。

#### 1.2 42 条实证案例完整索引（源自 `docs/porting-case-ledger.md`）

##### 一、黑屏、启动失败和系统重启（`BOOT-01..06`）
| 编号 | 现象与状态 | 核心根因与解法 |
| --- | --- | --- |
| **`BOOT-01`** | HOME 点图标后紫屏重启 `2128-0007 (0xE80)`（实机确认） | 系统 `am` (`0100000000000023`) 崩溃；**28E 仅把成品 Control NACP `0x3035` 从 `2` 改为 `0`（关自动录像，保留截图）即进游戏**。必须从成品回读录像/截图策略。 |
| **`BOOT-02`** | 升级固件、排插件、反复重装弯路（未单独解决） | 22.5.0 / 23.0.1 均报错；纠偏了“其他自制 NSP 正常”（实为部分 NRO）。先核实启动入口是 HOME 安装版、转发器还是 HBL NRO；跨次比对用 `PC − 模块基址`。 |
| **`BOOT-03`** | NRO 正常而 NSP 失败（启动契约差异查实） | HBL 对自动录像额外预留 **96 MiB**，直接启动的 NSO 走另一套堆初始化流程。同 ELF 仍需分别验证两种产物。 |
| **`BOOT-04`** | 开机黑几秒后进首页（源码日志确认） | 旧版先初始化完整 HUD/阴影/反射再画鸣谢。应先轻量画鸣谢，重资产放加载画面后，移动 GPU 资源需等 fence，录像测真实可见首帧。 |
| **`BOOT-05`** | 缩略图装完启动仍像卡死（发现阻塞路径） | 首启跑分推荐在菜单前同步扫描 `ACSD`（约 **144 MB**）。把“正在准备”先显示，大文件校验改为有进度可取消分块工作。 |
| **`BOOT-06`** | NV 或日志切换附近停住（两条独立路线） | 一条为 NV 初始化失败后的 transfer-memory 清理等待；21C 单独验证标准输出缓冲回退与共享 `FILE` 生命周期。分别记录窗口/日志/GPU 所有权与原始错误码。 |

##### 二、NSP、构建、更新和发布（`PKG-01..07`）
| 编号 | 规则与实证案例 |
| --- | --- |
| **`PKG-01`** | **编译链与封装链拆分**：devkitA64+libnx+deko3d 产锁定 AArch64 ELF；NRO/NSO 由同一 ELF 导出，开发机包与 CFW 包各自验证。 |
| **`PKG-02`** | **工具退出 0 产物仍可能错**：非标闭源 NSO 工具转 GNU ELF 虽 exit 0 但段/BSS 校验不成立；换用已核验 `elf2nso`，发包反向回读验段、BSS、Build ID 与策略。 |
| **`PKG-03`** | **模拟器能读 SD ≠ 实机有权限**：借用 SDK Debug 文件系统位在非 debug 实机会被清除；保留实机读资源 + 写存档独立测试。 |
| **`PKG-04`** | **防旧程序/旧数据假测**：玩家回传的旧会话日志 `session.log` 6 段会话全是旧版 `2026.10.25D`。每次采集强制记录 Build ID、渲染 ID、活动资源路径与覆盖层。 |
| **`PKG-05`** | **按 SD 根目录增量交付**（如 `28E→14A`）：地图多件套整组更新，先在同基底隔离副本演练增量、校验 ZIP 层级与资源继承。 |
| **`PKG-06`** | **小文件合并与安全迁盘**：17,664 个小资源合为 `small_resources.acrp`（单条 ≤64 KiB、不整包解压、松散优先）；旧包迁盘先验源/目标 SHA-256。 |
| **`PKG-07`** | **源码审阅版与游戏数据双线发布**：私有快照默认中性界面，原游戏资产/MOD/密钥/固件仅走本地合法输入流程。 |

##### 三、进不了赛道、花屏、MOD 和 Windows 工具（`DATA-01..08`）
| 编号 | 规则与实证案例 |
| --- | --- |
| **`DATA-01`** | **贴图完才闪退查几何上传与内存块**：Corvette C7.R + Laguna Seca 停在 `2048/3710`（逐块建 `DkMemBlock`），改为接入共享 arena 后完成全部 `3710` 块。 |
| **`DATA-02`** | **部分地图/布局/出生点进不去按 `track/layout/spawn` 查**：首都高报空碰撞驻留；主布局通后须单独查分支布局与维修区。 |
| **`DATA-03`** | **Magione 贴图/颜色代际**：缺源材质表触发全场景回退旧路径；修复须让索引/几何/材质/LOD/V2 纹理槽成组通过（14A 模拟器验证 `9,056` 块 / `47` 绑定）。 |
| **`DATA-04`** | **阿斯拉达“像贴图花了”实为顶点故障**：先证 39 张贴图顶级 mip 与 PC 一致，再查出 66 个子网格顶点恢复异常；先做顶点/UV/索引与像素双对照。 |
| **`DATA-05`** | **转换器 `.cmd` 乱码双击打不开**：含 UTF-8 中文与裸 LF；强制 **ASCII + CRLF** 并给空格/中文路径加引号，无开发工具 PATH 下验便携包。 |
| **`DATA-06`** | **拖入 ZIP 能转 ≠ 任意 PC MOD 能跑**：`data/` 与 `data.acd` 冲突须显式择一；区分游戏内导入、Windows 车转换、离线赛道烘焙三条独立验收线。 |
| **`DATA-07`** | **有 `.bank` 仍可能无声**：离线采样输出 `switch_audio.acsa` 仅覆盖有限转速/负荷网格，检查 GUID/事件名/参数单位；关音频仅限更新已有车辆。 |
| **`DATA-08`** | **加载后半段丢图/鸣谢/语言错**：保持赛道预览与元数据不断档；冷启分别验干净 SD 数据与升级存档。 |

##### 四、颜色、摩尔纹、画质与性能（`GFX-01..08`）
| 编号 | 规则与实证案例 |
| --- | --- |
| **`GFX-01`** | **颜色比对锁齐配置**：PC 记录 CSP/Pure/LCS/PP filter/时间/天气/FOV/曝光（历史 GT86 北环 FOV 有差，不作逐像素结论）。 |
| **`GFX-02`** | **全图偏色追管线，别逐车调亮度**：查线性/sRGB、曝光、二次 tonemap（镜面重进 tonemap）、自发光漏乘表面纹理。 |
| **`GFX-03`** | **摩尔纹/狗牙/闪烁分实验**：旧捕获关阴影仍有细纹；先跑**原样替换负控**确认捕获工具逐像素可重放，再单开关 A/B。 |
| **`GFX-04`** | **性能模式配真实帧时间与频率**：15 车 Spa TV1 实测 `17.50 / 28.32 / 17.93 FPS`；禁止直接把 CPU 等 fence 与 GPU 时间相加。 |
| **`GFX-05`** | **FSR/AA/DRS/HUD 独立验收**：检查最终 shader（防 `mediump` 伪优化仍产 FP32）、`EASU_DIRECT` 跳过 RCAS、1× 跳过 MSAA resolve、HUD 保原生。 |
| **`GFX-06`** | **省看不见的成本**：删重复三角收益微弱；恢复草丛不投影标志（Spa 191 块）收益显著；每帧重建阴影空间组反而抵消收益。 |
| **`GFX-07`** | **长卡顿拆分打点**：Magione 132/154 ms 拆开读盘/CRC/装配/建索引/等待/上传，异步跑很久主线程等待有时为 0。 |
| **`GFX-08`** | **照片模式/后视镜/驾驶视角独立验收**：避免用单一视角验收整车。 |

##### 五、物理、输入、赛事和 PC 原版证据（`PHY-01..07`）
| 编号 | 规则与实证案例 |
| --- | --- |
| **`PHY-01`** | **跑真实 PC AI 完整飞驰圈**：校验圈事件防止误选出站圈（如 962C 长尾在 Monza 首圈进维修区，后在 Magione 采到 `69.743 s` 飞驰圈）。 |
| **`PHY-02`** | **同状态、同输入片段因果 A/B**：引入实测轮荷让 Tatuus 带刹 300 ms 横摆误差 `0.266 → 0.089 rad/s`，却让某些 Porsche 更差；Porsche 935 减速更敏感于盘温。 |
| **`PHY-03`** | **防滑 TC 与推头查原始定义**：区分门槛以下未介入（25/30 km/h）、合法一基曲线被误拒、以及缺原作者曲线。 |
| **`PHY-04`** | **方向盘/摇杆分叉**：14A 随速限角取较严一项避免双乘；视觉与物理读同一状态，零物理步保留上一步。 |
| **`PHY-05`** | **固定驾驶时钟 + 换挡双键屏障**：低帧按步追赶并记账；复现同时按升降挡松一键产生伪造新沿，改为按真实释放解除屏障。 |
| **`PHY-06`** | **异常加速/倒车/翻车/穿车逐项验**：同步记录请求与实际挡位、接地轮数、接触法向、滑移符号与低速保护。 |
| **`PHY-07`** | **引导线、赛事恢复与存档身份**：物理摘要或赛制身份变化时旧档可能虽能读格式却拒恢复，需区分迁移与成绩资格。 |

##### 六、移植路线与工程流程（`PORT-01..04`）
| 编号 | 规则与实证案例 |
| --- | --- |
| **`PORT-01`** | **先辨识 CPU/ABI/图形栈**：PC `acs.exe` 是 x86-64，Switch 原生是 AArch64 + libnx + deko3d；看见 ARM64 仅解决路线图一个条件。 |
| **`PORT-02`** | **新平台先测解码后预算**：`ac-android` Abarth+Magione RGBA8 驻留达 **526 MB**（超早期 192 MB 预算）。 |
| **`PORT-03`** | **借验证过的方法而非盲信数字**：iOS 参考仅指方向，必须在本项目同场景 A/B 证明。 |
| **`PORT-04`** | **分级记录证据（严禁夸大）**：编译成功、模拟器进菜单、宿主读几何、PC 整圈、固定回放、实机驾驶/存档/帧率严格分列；工具退出 0 仍须查内部命令结果。 |

---

### 二、`RealRacing3-switch`（含实机崩溃转储取证闭环）
- **核心架构**：Android ARM64 `.so`（`libRealRacing3.so` `33,110,472 B`、`libfmodex.so` `1,274,928 B`、`libc++_shared.so` `1,014,704 B`、`libNimble.so` `5,824 B`）动态重宿主 + Bionic↔Newlib 桥接 + Fake JVM。
- **双构建策略（`v0.27.2` 验证）**：常规 NSP `50,907,352 B`（RomFS 36 文件 / `45,115,260 B`）打包用户自有 runtime；`-CleanLoader` 构建只含 `libc++_shared.so` + Noto CJK OFL 字体与许可，所有游戏文件均外置 SD 卡。
- **重大里程碑**：5 次实机崩溃与 VA 排查（含实机崩溃转储取证样本）；1,082 shader 注入、menu `24→60 FPS`、3 级 stat 缓存、Pinned `4.2 MB` (`120 s→10 ms`)、日志静默 (`44,386→0`)；**PC AC（标准 `.kn5`）→ RR3 完整跨引擎车模/赛道转换器（v0.35.0）**（见第 15 章）。

---

### 三、`DIRT2` 与 `dirt2-switch`
- **双线历史**：`dirt2-switch` 累计记录了 **78 次探针（probe）** 与 Gate 2 静态分析（严格区分 exe SHA `<target-exe-sha256>` 与上游 `<other-build-sha256>`）；`DIRT2/recomp` 完成 deko3d / DX11(DXVK+NVK) / Switch 2（原生 Vulkan 后端） 三线落地。
- **里程碑数字**：Battersea 8 车 **`14.99–15.61 → 30.93–31.67 → 45.5 avg / 54.9 peak FPS`**；Smart-TSO + Pure SSA（52→0 spills）+ 34 原生 hooks + Top-95 Clang 22 ThinLTO + `shadow_write.h`（−92.2% WC）+ 9 EGO XML 覆盖 + 栈内存 **−430 MiB** + Switch 2 `1.7 GHz` boost & `<=64 KiB` `mimalloc` 修复。

---

### 四、`FH1_SWITCH`（`pinyon-shift` v0.9.5）
- **里程碑跨度**：M0 审计 → M1-A/C/D/E 探针 → M3-C Xenos→GLSL 36/36 → M4 菜单 Mock → **Pass 1–32 完整演进**（详见第 10 章全景表）。
- **交付与诚实边界**：FAT32 双 NSP（`3.380 + 3.792 GiB`）；Pass 26 实机 21,300+ 帧 **`47.4–48.0 FPS`**；Pass 31 Ryujinx **`60.0–60.1 FPS`**；Pass 32 四根因白闪修复 `RT.0–10` **37/37 PASS**、Ryujinx **59.5 FPS**，**明确标注 `NOT_RUN_ON_DEVICE`**。

---

### 五、`WANGAN_SWITCH_STARTER`（含 `RR6` 备注）
- **核心架构**：*WMMT5DX+*（`WMN5r` 街机 Linux `EM_386` ELF32），**24 模块 / 13.4 GiB**；自研 ELF32/i386/TLS/x87 + Box64 v0.4.4 ARM64 DynaRec + Cg→GLSL + 补丁 Mesa + owned VDFB。
- **验证规模**：**60,161 ELF32 + 600,500 JVS Fuzz**；Shader 去重 `833→410`（**−27.5% VRAM**）；v7 预算分离（`ENOMEM 19→0`）；M4-03 NVDRV 纠偏；1+4 DLC **5×NSP FAT32**。
- **`RR6` 备注**：存放 *WMMT6RR* 本地 PC 单机包（`6RR-Solo-Pack_v1.4.6.zip`、`6RR-Server-Fix-2026-12-17.zip` 等），**非 Switch 移植仓库**。

---

### 六、`LaTale-Switch`（`Ver. 1.24.0`，Waves 1–24）
- **关键突破（M01 / M02）**：查明 `zdg-kinlon/LaTaleClient` 含反作弊绕过不可用、`Zxblll843192/LaTaleServer` 名不副实；独立交叉推导统一 **LDT（128 列，`0x200C`/`0x220C`）**、**TBL（签名 `0x64`）** 与 **SPF（无魔数，末尾 `140 B` 尾部记录）**。
- **工程记录**：Waves 1–24、`ISS-001..022`；`block-linear-720p` NEON `vld1q_u8_x4` + 双线程 + 脏列增量（**60.00 FPS**）；`32×32` 紧凑 PNG 流送（room 920 `16.68M→3.51M`，峰值 `1.11 MiB`）；Wave 24 `64 MB` 硬上限；45-tick 合并刷盘与异步存档（`53.1→0.007 ms`）；对话预排版（`19.6→10.9 ms`）。

---

### 七、`dust2-switch` 与 `ani-switch`（v0–v33）
- **`dust2-switch`**：基于 `xash3d-switch` / `xash3d-fwgs` 的经典 GoldSrc 引擎移植，兼存工程审计脚本与 `DIRT2-Switch-工程盘点报告.md`。
- **`ani-switch`（v0–v33 + `reference/wiliwili`）**：基于 `borealis` + `wiliwili` + `libmpv` + `cpr`/`curl`/`mbedtls` 的 Switch 番剧弹幕客户端；NVDEC 3 错降级 4 线程 NEON；`24 MiB / 6 MiB` 无缝 HLS（2,000 分片）；4 线程封面加载（~4×）；`DanmakuClockSmoother`；系统共享 CJK 字体（−16–32 MB RomFS）；SQLite→JSON（−819 KB NRO）；256 槽异步 stdout 泵。

---

### 八、生态与参考目录档案
| 目录 | 定位与核心内容 |
| --- | --- |
| **`GT4`** | *Gran Turismo 4* Switch 移植产物部署区（`deploy\switch\gt4r\{gt4r.nro, gt4r.nacp, args.txt}`）及 `dkp`/`sdl3-install` 工具链 |
| **`<emu-testbed>`** | 本地便携 Switch 模拟器参考与无头排障测试环境 |
| **`cross-handheld-ref`** | 跨掌机派生资产与移植结构对比参考资料 |
| **`<evo-mod-workspace>`** | 跨代车辆 MOD 转换、PBR 材质映射与座舱仪表验证辅助工作区 |


---

### 补充专题：关键二进制格式字节级对照表与各项目核心故障实录精编

本节将散落在多个项目报告里的**最难重新逆向出来的字节级偏移、魔数、校验公式与实证取证细节**集中收口，方便日后同类游戏直接查表核对。

#### 一、`LaTale-Switch`（`Ver. 1.24.0` / M01–M02）三大私有资产格式字节布局

| 格式 | 偏移 / 区域 | 类型与大小 | 确定含义与验证依据 |
| --- | --- | --- | --- |
| **`LDT`（数据表）** | `0x0004` | `int32` (LE) | 列数（硬上限 **`≤128`**） |
| **`LDT`** | `0x0008` | `int32` (LE) | 行数 |
| **`LDT`** | `0x000C` | `128 × 64 B` | 列名（NUL 填充，本地编码 GBK/BIG5/SJIS/EUC-KR） |
| **`LDT`** | `0x200C` | `128 × int32` | 列类型：`0=uint32, 1=string, 2=bool(4B), 3=int32, 4=float`（`12 + 128×64 = 8204 = 0x200C`！） |
| **`LDT`** | `0x220C` | 变长行区 | 每行以隐式 `int32 ID` 开头；字符串单元格为 `int16 长度 + 原始字节`（`0x200C + 128×4 = 8716 = 0x220C`！） |
| **`TBL`（精灵动画）** | `0x00` | `int32` (LE) | 签名魔数，必须为 **`0x64`** |
| **`TBL`** | `0x04` | `int32` (LE) | 动画数量；每条含 `int32 帧数 + 12B 动画名 + 120B 保留` |
| **`TBL` 帧记录** | 每帧 | `int32×9 + float×2 + 16B + 112B` | 序号、偏移、中心偏移、裁剪框、贴图名、图像数据 |
| **`SPF`（资源包）** | 文件主体 | 变长 | **无文件头魔数！**（早期误假设 `"SPF\0"` 已被移除）直接存放原始 PNG 成员字节 |
| **`SPF` 目录** | 末尾前 | `N × 140 B` | 成员记录：`char path[128] + int32 offset + int32 size + int32 index` |
| **`SPF` 尾部记录** | 末尾 **`-140 B`** | `140 B` | `+0x00`: `int32` 目录字节数（`N×140`）；`+0x04`: `int32` 归档编号；`+0x08`: `128 B` 保留；`+0x88`（即文件尾 **`-4`**）: `int32` 版本号 |

> **推导方法论亮点**：早期 Python 版（从 `-140` 读目录长度、`-4` 读版本）与 C++ 版（从 `-280` 读“倒数第二个成员”）表面上看似矛盾；当把末尾确立为一条与成员同宽的 `140 B` 尾部记录后，`-280` 正好落在最后一条真实目录记录上，矛盾瞬间统一！

#### 二、`AC-SWITCH` 实证方法论补充：为什么“每条案例必须记录失败尝试”？

回顾 `AC-SWITCH` 全部 42 条案例（`BOOT-01..06`、`PKG-01..07`、`DATA-01..08`、`GFX-01..08`、`PHY-01..07`、`PORT-01..04`），真正帮后续项目省下大量 token 和真机烧录时间的，往往不是最终那一行修复代码，而是**被严谨排除掉的弯路记录**：
- 在 **`BOOT-01 / BOOT-02 / BOOT-03`** 中，先后经历了 22.5.0 / 23.0.1 跨固件复测、排查 SaltyNX、制作诊断版、纠正“自制 NSP 正常”误判（实为部分 NRO），最终才把问题收束到 **`NACP 0x3035: 2 → 0`** 单个字节，并顺带查明 HBL 对自动录像额外预留 **96 MiB** 导致的 NRO/NSP 行为分叉。
- 在 **`DATA-04`**（阿斯拉达马赛克）中，如果上来就怀疑贴图压缩并反复重烘 DDS，永远修不好；先用自动化脚本验证 **39 张贴图顶级 mip 与 PC 捕获逐字节一致**，立刻砍掉一半搜索空间，一举定位到 **66 个子网格顶点数据恢复**的真正病灶。
- 在 **`PHY-01 / PHY-02`** 中，发现单靠观察整圈结果无法归因抓地力误差（因为不同物理模型下 AI 闭环路线和车速已经分叉！）；必须先通过**精确圈事件校验**排除出站圈误选（如 962C 长尾在 Monza 首圈进站，后在 Magione 采到 `69.743 s` 飞驰圈），再使用**同入口状态 + 同原版输入带**逐项注入实测轮荷/胎温/盘温做因果消融（Tatuus 带刹 300 ms 横摆误差 `0.266 → 0.089 rad/s`，同时客观承认同一干预让部分 Porsche 变差，Porsche 935 减速则更敏感于刹车盘温）。
- 在 **`PORT-04`** 中，把历史上一次“将个别命令拒绝误写成整个 Switch 构建被拒”的乌龙也如实归档更正——任何外部工具退出 0 或聚合工具报错时，**必须下钻读取内部每条子命令的原始输出与退出码**。

#### 三、全工作区各项目关键资产体积、哈希与构建规模速查表

| 项目 | 关键可执行/包体规模 | 核心验证样本规模 | 当前诚实边界 / 未闭环项 |
| --- | --- | --- | --- |
| **`AC-SWITCH`** | 14A 增量覆盖层；`ACSD` 单测试道 ~144 MB；`ACRP` 单条 ≤64 KiB | 15 车 Spa TV1 回放；Laguna `3710` 块；Magione `9,056` 块 / `47` 绑定 | `BOOT-01` AM 内部具体失败调用未观测；用户条纹照片根因仍需同帧负控锁定 |
| **`RealRacing3-switch`** | `v0.27.2` NSP `50,907,352 B`（RomFS 36 文件 `45,115,260 B`）；`libRealRacing3.so` `33,110,472 B`；`v0.43.7` 10×NSP NCA LZ4 `22.03 GiB` | 标准车模包 37 文件 / `19.4 MB`（`21` `.dxt.dds.z` + `11` `.m3g`）；242 台 AC 车 + 305 条赛道插件分包 | 受保护/加密第三方 `.kn5` 默认 Fail-Closed 跳过，仅转换合法未加密 MOD 资产 |
| **`DIRT2` / `dirt2-switch`** | Battersea 8 车 **`45.5 avg / 54.9 peak FPS`**；宿主栈省 `−430 MiB` | `78` 次探针；`70,000` 次 Unicorn 差分；`34` 原生 hooks | 必须绑定 exe SHA `<target-exe-sha256>`（拒用 `<other-build-sha256>` 失效地址） |
| **`FH1_SWITCH`** | NRO `91.34 MiB`（`95,776,824 B`）；DKPK v2 `69.08 MB`；双 NSP `3.380 + 3.792 GiB` | 实机 Pass 26 `21,300+` 帧；Pass 32 `RT.0–10` `37/37 PASS` | Pass 32 四根因白闪修复在 Ryujinx 为 `59.5 FPS`，**`NOT_RUN_ON_DEVICE`** |
| **`WANGAN_SWITCH_STARTER`** | `24` 模块 / `13.4 GiB`；1+4 DLC `5×NSP` FAT32 | `60,161` ELF32 + `600,500` JVS Fuzz；`833→410` `.dksh` | 主线演进自早期 BOX32 规划至自研 ELF32/i386/TLS + Box64 v0.4.4 |
| **`LaTale-Switch`** | Wave 24 纹理硬上限 `64 MB`；room 920 解码峰值 `1.11 MiB` | Waves 1–24；`ISS-001..022`；`SPF/LDT/TBL` 探针 `lt_probe` | 需使用用户合法游戏目录完成样本翻绿为 `VERIFIED` |
| **`ani-switch`** | RomFS 共享字体省 `16–32 MB`；去 SQLite 省 `819 KB` NRO | v0–v33；HLS `24 MiB / 6 MiB`（≤2,000 分片） | P3 BT（`libtorrent-rasterbar`）未启用链接 |

#### 四、`RealRacing3-switch` `v0.27.2` RomFS 精确清单与 `GT4` 参考补充
`RealRacing3-switch` `v0.27.2` 已校验发布包的 RomFS 构成（由 `tools/verify-nsp-romfs.py` 核对）：
- `romfs/libRealRacing3.so`（`33,110,472 B`，与 APK 逐字节一致）
- `romfs/libfmodex.so`（`1,274,928 B`，与 APK 逐字节一致）
- `romfs/libc++_shared.so`（`1,014,704 B`）
- `romfs/libNimble.so`（`5,824 B`）
- `romfs/original/*`（`6,388,232 B`，13 个 `.depot` 文本配置）
- `romfs/ui/*`（`3,316,712 B`，界面资源与 `splash_logo.png` `166,480 B`）
- `romfs/licenses/Noto-CJK-OFL.txt`（`4,388 B`，OFL 字体完整许可）
*(注：使用 `-CleanLoader` 构建时，RomFS 仅保留 `libc++_shared.so`、OFL 中文字体与许可文本，其余游戏运行库与数据包全部从 SD 卡读取。)*


---

<a id="chapter-09"></a>

## 第 9 章：09 · CPU、静态重编译、动态翻译与 333 Hz 物理/碰撞深度优化手册

## CPU、静态重编译、动态翻译与物理/碰撞深度优化手册

本手册汇总 各移植工作区 全部 Nintendo Switch 移植项目在 **CPU 执行效率、静态重编译（Windows x86 PE / Xbox 360 PPC）、动态翻译（Linux i386 Box64 ARM64 DynaRec）、音频逻辑降频、锁竞争消除、以及 333 Hz 固定步物理与碰撞查询栈**上的完整工程方案。所有数据、地址、寄存器约定、编译参数与代码模板均来自工作区实测源码与设备报告。

> **核心原则（Tegra X1 3 核 Cortex-A57 现实约束）**：零售版 Switch 对应用开放的核心仅 **3 颗 Cortex-A57（Core 0/1/2）**，每核 **32 KiB L1 I-cache / 32 KiB L1 D-cache**，共享 **2 MiB L2**，默认游戏时钟 **1.02 GHz**（超频至 1.22–1.785 GHz 仍受内存带宽制约）。在这个预算下：**指令缓存膨胀、不必要的内存屏障（`dmb ish`）、TLS 查表、虚拟函数/间接跳转开销、每帧自旋轮询、以及单线程重度碰撞查询**，往往比 GPU 像素填充更快成为主瓶颈。

---

### 一、`DIRT2`（Windows x86 PE → AArch64 静态重编译）Wave 1–4 CPU 优化全栈

`DIRT2`（*Colin McRae: DiRT 2* PC v1.1 `dirt2_game.exe`，SHA `<target-exe-sha256>`）在 **Battersea 8 车赛道**上实现了从基线 **14.99–15.61 FPS** → Waves 1–3 **30.93–31.67 FPS** → Waves 4–5 **45.5 avg / 54.9 peak FPS** 的 3× 级跃升。其中 CPU 侧的决定性贡献来自以下 6 层叠加。

#### 1.1 Smart-TSO 三级内存序松弛与 `blk_gpr_advances` 修复（消除 ~95% 冗余 `dmb`）

x86-32 强内存序（TSO）若机械翻译为 AArch64，每一次普通内存读写都会被迫插入 `dmb ishld` / `dmb ish`（或 `ldar` / `stlr`），这在 Cortex-A57 上不仅造成严重的流水线停顿，更会把代码体积膨胀 18–25% 从而击穿 32 KiB L1 I-cache。

`DIRT2` 在 `tools/recomp/codegen/fn_lifter.cpp` 与 `runtime/include/recomp/x86.h` 中实现了 **静态分析驱动的 Smart-TSO 三级策略**（严禁盲目全局关掉内存序！）：

| 级别 | 判定条件 | 生成的 AArch64 语义 | 为什么安全 / 收益 |
| --- | --- | --- | --- |
| **Tier 0：严格同步（保留）** | 显式 `lock` 前缀指令、`xchg` 内存操作数、已识别自旋循环（spin-loop）、含同步特征的可写全局状态、所有 host shim 边界 | 完整 `atomic` / `dmb ish` / `ldar` / `stlr` | 保护 x86 无锁 producer→flag→consumer 模式不被 ARM 弱内存序重排撕裂 |
| **Tier 1：局部变量/栈帧（松弛）** | 基于 `esp` / `ebp` 偏移的纯私有栈槽、未逃逸临时槽 | 普通 `ldr` / `str`（零屏障） | 线程私有栈天然不存在跨核数据竞争 |
| **Tier 2：普通堆与只读数据（松弛）** | 非同步上下文中的普通结构体字段读取、只读常量区、静态分析证明无同步副作用的块 | 普通 `ldr` / `str`（零屏障） | 消除热路径 ~95% 的多余 `dmb`，同时大幅缩短基本块 |

##### 关键修复：`blk_gpr_advances` 识别伪共享自旋

在早期 Smart-TSO 验证中，部分带指针递增的紧密循环被保守误判为自旋同步，或相反遗漏了真正的自旋标志检查。修复 `blk_gpr_advances` 后，编译器在块级分析里精确追踪 GPR 是否在前向推进，配合 `dmb` 实测下降：

| 生成分块（代表性重负载 chunk） | 严格 TSO 基线 | Smart-TSO 后 `dmb` 计数与收益 |
| --- | --- | --- |
| `gen_0237` | 密集屏障与栈溢出 | 屏障锐减 ~95%，热点函数 `f_010B96E0` 实测提速 **2.5×** |
| `gen_0453` | 物理/变换热点集中区 | 大幅消除 `dmb ishld` / `dmb ish`，配合 SSA 解锁乱序发射 |
| `gen_0475` | 渲染提交与粒子计算区 | 消除跨调用屏障堆积，显著减轻 I-cache 抖动 |

> **工程警示（与 `dirt2-switch` 对比）**：盲目切到 Clang 21/22 但保留严格 TSO（`switch-clang-stock`）实测为 **10.25 FPS**（`worker264` 占 92.7–93.7%），且静态库代码体积反而从 `136.8 MB → 161.3 MB`（**+17.9%**）。**必须先上 Smart-TSO + Pure SSA + Native Hooks，再开 ThinLTO。**

#### 1.2 Pure SSA `XmmVal`（彻底消灭 `union XMM` 内存溢出）

早期静态重编译代码将每个 x86 `XMM0..XMM7` 寄存器表示为 `union Xmm { float f[4]; uint32_t u[4]; int32_t i[4]; double d[2]; }`，在 GCC/Clang 下极易因类型双关（type-punning）和取地址导致寄存器无法常驻 `v0..v31`，被迫反复落盘到栈上再加载。

改用 **Pure SSA `XmmVal`（按值传递不可变 `float32x4_t` / `uint32x4_t` NEON 向量寄存器类型 + 显式 `vreinterpretq_*`）** 后：
- 典型热点数学/矩阵函数 **`f_009A3D50`** 的寄存器溢出（stack spills）从 **52 次直接降到 0 次**。
- 所有 `movaps` / `mulps` / `addps` / `shufps` / `minps` / `maxps` 全部直接映射为单周期/低延迟 AArch64 NEON 指令（`fadd.4s`、`fmul.4s`、`fmla.4s`、`ext`、`tbl`）。
- 未对齐访问的 `memcpy` + `dmb` 回退从内联热路径剥离为 **`RECOMP_MEM_COLD`** 独立冷函数（避免重蹈 `RECOMP_INLINE_GUEST_MEMORY=1` 将 `f_010716F0` 从 4,607 条指令膨胀到 8,055 条指令从而打爆 32 KiB L1 I-cache 的覆辙）。

#### 1.3 三级零 TLS 间接调用分发（`dispatch.cpp`）

x86 二进制中充满 C++ 虚表调用、函数指针回调与 COM 接口跳转。若每次间接调用都查 `thread_local` 或全局大哈希表，在 Switch 上仅查表就会吃掉 10–15% CPU。`DIRT2` 的 `runtime/src/dispatch.cpp` 采用 **三级零 TLS 分发** 架构：

1. **Tier 1 — 调用点内联缓存 `RECOMP_CALL_SITE`（`recomp_call_ic`）**：每个静态间接调用点分配独立的单槽 `{last_guest_va, last_host_fn}` 缓存。C++ 虚表与回调在绝大多数情况下命中同一目标，仅需 1 次比较 + 直接分支。
2. **Tier 2 — 扁平直连表 `g_flat_thunks[65536]` 与 `X86::icache[2048]`**：对多态热点调用，按客体地址哈希直接索引固定数组，零锁、零 TLS 读取。
3. **Tier 3 — 静态大哈希表（524K 槽位）**：仅在冷启动或罕见动态目标未命中时回退，确保完备性而不拖慢热路径。

#### 1.4 34 个原生 AArch64 Hooks（`tools/recomp/config/hooks.txt` 与 `shims/misc/crt_hot.cpp`）

静态重编译最大的“免费午餐”是把 CRT 热点、内存搬运、数学函数、锁原语和渲染桥接中的小函数直接替换为原生手写 AArch64 实现。**铁律**：绝不照抄别的 exe SHA 的偏移（如 `dirt2-switch` 曾拒绝套用针对 `<other-build-sha256>` 的 4 个失效返回地址 `009EB920`/`010D3A20`/`010716F0`/`00BF1750`）；每个 hook 必须在目标 SHA（`<target-exe-sha256>`）上通过逆向确认并经过 **70,000 次 Unicorn 差分验证**。

`DIRT2` 的 34 个原生 hooks 按职责分为 6 大类：

1. **内存与字符串 CRT（最高调用频次）**：`memcpy`、`memmove`、`memset`、`memcmp`、`strlen`、`strcmp`、`strncmp`、`strcpy`、`strncpy`、`strchr`、`strrchr`、`strstr`、`_stricmp`、`wcslen`、`wcscpy` 等直接映射到 Libnx/Clang 优化的 NEON `mem*`/`str*`，消除按字节翻译的循环开销。
2. **浮点与向量数学热点**：`sinf`/`cosf`/`tanf`/`atan2f`/`sqrtf`/`powf`/`expf`/`logf`/`floorf`/`ceilf`/矩阵乘法与矢量归一化热例程，直接使用 AArch64 硬件 `fsqrt`/`frecpe` 与优化 libm，避免软件 x87/SSE 模拟。
3. **同步原语与递归锁（`FastRecursiveMutex`）**：替换高争用 Win32 `CRITICAL_SECTION` 进入/退出，采用无系统调用的快速路径（owner 线程 ID 比较 + 计数递增），仅在真实跨核竞争时才陷入内核/libnx mutex。
4. **堆分配与对象池**：拦截高频小对象分配/释放路径，减少重入客体 CRT 堆锁的次数。
5. **COM / D3D 桥接热函数（`to_host()` / `proxy_aux()`）**：在 Wave 4 中，放弃早期命中率 83.4% 却无 FPS 增益的 4 路哈希缓存，直接将原生 `IUnknown*` 指针内联存放在 **`[proxy + 8]`**，实现真正的零锁、零查找 `to_host()` 转换。
6. **音频与场景热路径（OpenAL `g_src_cache[1024]`）**：在 `shims/openal` 层建立 **1024 槽源对象直连缓存**，跳过重复的 OpenAL source ID → host 对象映射查表；同时覆盖游戏内高调用频次的只读查询与粒子/变换辅助函数。

#### 1.5 Top-95 Clang 22 ThinLTO 分块构建策略

对全部数百个生成 `.c` 文件同时开启 ThinLTO 会导致链接内存爆炸且收益递减；而只针对 **PC 采样确认最热的 Top-95 chunk** 开启 Clang 22 ThinLTO（配合 `-O3` / `-mcpu=cortex-a57` / `-flto=thin`），既能跨块内联关键热点叶函数与 `RECOMP_CALL_SITE`，又能将链接时间与 RAM 占用控制在合理范围内。

---

### 二、`FH1_SWITCH`（Xbox 360 PPC → AArch64 静态重编译）CPU 与音频栈优化

`FH1_SWITCH`（*Forza Horizon 1*，基于 `rexglue-sdk` + `pinyon-shift` v0.9.5）在 3 核 Switch 上必须同时驱动 PowerPC 主模拟线程、渲染线程、音频线程与 GPU 提交线程，优化重点分“上游可复用收益”与“Switch 专属架构取舍”。

#### 2.1 上游 `pinyon-shift` / `rexglue-sdk` 已验证 CPU 收益

| 优化编号 / PR | 技术方案 | 实测收益（精确数据） |
| --- | --- | --- |
| **PB-8.1** | `[rexcrt]` 原生替换 `memcpy`/`memmove`/`memset` | 模拟线程周期数 **−11–14%**（`1.37→1.22` 与 `2.63→2.27 Gcycles/s`） |
| **PB-8.2** | `stwcx.` 改为 `std::atomic` CAS，移除多余 `mfmsr` 屏障 | 与 PB-8.1 合并实现上述 −11–14% 周期下降 |
| **PB-3.3** | `REX_STACK_*` 栈访问跳过物理地址选择（栈帧无需 `PhysicalHostOffset`） | Odin 客体指令数：模拟 **−17%**、渲染 **−18%**、音频 **−5%**；二进制 **−5.4–5.7%** |
| **PB-3.12 (`native_pow`)** | 原生接管 `sub_82438EA8`（1,090 万次调用） | 逐位一致且提速 **1.9–2.2×** |
| **PB-3.12 (`native_lzx_decoder`)** | 原生接管 `sub_830F2210` | 提速 **1.8–2.2×**（桌面 `3.47 s → 1.58 s`，Odin 省 ~1 s CPU） |
| **PB-3.12 (`render_idle_sleep_us=200`)** | 替换 `sub_8259F3E8` 的 `SleepEx(0, TRUE)` 空转自旋（1,240 万次/路线） | Odin 渲染 CPU **`477–839 → 242–253 ms/s`**，p99 **`38–40 → 33.6 ms`**，>40 ms 帧 `11–13 → 3–4`；桌面调用 `982k → 14k` |
| **PB-3.12 (`-Bsymbolic-functions`)** | 链接期消除动态库内部 `@plt` 桩（Android `libmain.so`） | `@plt` 占比 **`1.6% → 0.1%`**（渲染 3.7%，模拟 6%） |
| **PB-4.2** | `pinyon_shift_host_simulation_delta`：微秒级 `steady_clock` 夹限 `[0.0001, 0.0334s]` | 消除 120 Hz 下的 8/9 ms 抖动与掉帧后追赶爆发 |
| **E1 (`#463`)** | 事件驱动 POSIX `WaitMultiple`（替代 1 ms 轮询） | Odin 进程 CPU **`1,703→1,606` & `1,909→1,744 ms/s`**；轮询线程 `30→2 ms/s`；音频 **−9–12%** |
| **E4 (`#466`)** | 跨标签 Carry Flush Mode（删掉 12,233/42,445 个条件禁用，占 29%） | Odin 音频线程 **`1.87–2.00 → 1.76–1.86 G insns/s`（−6%）** |
| **E5 (`#467`)** | PowerPC ABI 风格 CR 局部变量（调用/返回仅写回 `cr2–cr4` 且不重载；hook/`setjmp`/`longjmp`/SEH 保留全量同步） | Odin **渲染 −11%**、**模拟 −12%**、**音频 −3%**、**进程 −7%**；桌面二进制 **−9%** |
| **Spin Cap (`4c77124`)** | 临界区先读后暂停 + 有界自旋 | 进程 CPU **`155 → 146 s`**，timer 线程 `4 → 0.4 s`，VSync 线程 `1.4 → 0.03 s` |
| **PR `#498`** | 仅在**未处理**异常时解析 `/proc/self/maps`（已处理故障绝不读） | FH1 实测 **`41.4 → 49.3 fps`**，p99 **`32.8 → 26.8 ms`** |

> **关键教训（E5 前的失败版 PB-3.2）**：朴素 CR 局部变量若在每次函数调用时都全量同步，指令数降幅为 **0%**，反而让 `libmain.so` 膨胀 **+13 MB**、桌面 EXE 膨胀 **+26%**。只有严格遵循 PowerPC ABI（仅易失 CR 跨调用丢弃、非易失 `cr2–cr4` 保存）才能拿到双位数收益并缩减体积。

#### 2.2 Switch 3 核专属线程拓扑与优先级钳制

在桌面/Steam Deck（6–16 核）上跑得很好的多线程流水线，搬到 Switch 3 核上往往会因为线程乒乓与抢占而变慢：
- **Pass 26 优先级钳制（`[0x1E..0x36]`）**：Horizon OS 协作+抢占调度下，若客体高优线程或音频线程优先级过高，会饿死 GPU 提交与主线程。统一将工作线程钳制在 `[0x1E..0x36]` 安全区间后，实机 21,300+ 帧稳在 **47.4–48.0 FPS**。
- **Pass 31 单线程直录回归（`gpu_record_thread=0`, `d3d_slice=0`）**：在 Switch 上，`gpu_record_thread=1` 制造的 `step_gate` 争用与跨核唤醒开销高于拆分收益；同时因 Horizon OS 的 `SVC 0x74` 不允许与 `SVC 0x73` 混用做页监视（page-watch），`d3d_slice=2` 退化为逐字比较反而更慢。改为单线程直解直录后，配合 `wait_reg_mem_sleep_us=20` / `render_idle_sleep_us=20`，在 Ryujinx 达到 **60.0–60.1 FPS**。

#### 2.3 生产源码模板：`fh1_switch_audio_update.cpp`（30 Hz → 15 Hz 音频降频修复）

**Bug 背景（Pass 31 神级诊断）**：上游 `Interval()` 把音频逻辑更新下限锁在 **≥30 Hz**。结果一旦游戏帧率稍微跌破 **~57 FPS**，`(1/30) / frame_time` 就不够隔帧执行，`Interval()` **自动退回 `1`** —— 恰恰在最需要保 60 FPS 的掉帧瞬间，反过来往 CPU 上多砸了 **3× 音频逻辑开销**！

解决方案是把下限降为 **≥15 Hz**，让 `audio_update_interval=3` 在 **40–60 FPS** 整个区间内持续生效，并把跳过的帧时间精确累计进 `e.carried`，在下次实际执行时一次性补加到 payload `+4` 的 `dt` 字段，保证引擎转速音调、平滑曲线与定时器 100% 准确。

以下为来自 `FH1_SWITCH/projects/switch-platform/src/fh1_switch_audio_update.cpp` 的核心生产代码：

```cpp
// Switch Pass 31: keep updates at >= 15 Hz so audio_update_interval=3 remains
// active at 40..60 FPS (instead of collapsing to 1 below 57 FPS).
uint32_t Interval() {
  const uint32_t limit = REXCVAR_GET(pinyon_shift_audio_update_interval);
  if (limit <= 1 || state.frame_time <= 0.0f) return 1;
  const uint32_t fit = uint32_t((1.0f / 15.0f) / state.frame_time + 0.1f);
  return fit < 1 ? 1 : (fit < limit ? fit : limit);
}

void Run(Entry& e, const Command& c, PPCContext& ctx, uint8_t* base) {
  if (c.timed && e.carried != 0.0f) {
    const uint32_t time = ctx.r4.u32 + 4;
    StoreF32(base, time, LoadF32(base, time) + e.carried);
    --state.carrying;
  }
  e.carried = 0.0f;
  e.skipped = 0;
  if (c.flagged) e.flag = *Host(base, ctx.r4.u32 + 8);
}

template <size_t kIndex>
bool Gate(PPCContext& ctx, uint8_t* base) {
  const Command& c = kCommands[kIndex];
  const uint32_t object = ctx.r3.u32;
  if (object == 0) return false;
  const uint32_t table = Load32(base, object);
  if (table == 0 || Load32(base, table + c.slot_offset) != c.target) return false;
  if (c.timed) {
    const float dt = LoadF32(base, ctx.r4.u32 + 4);
    if (dt > 0.0f && dt < 1.0f) state.frame_time = dt;
  }
  const uint32_t interval = Interval();
  const bool on = interval > 1 && (REXCVAR_GET(pinyon_shift_audio_update_mask) >> kIndex) & 1;
  if (!on && state.carrying == 0) return false;
  Entry* e = Find(kIndex, object, on);
  if (e == nullptr) return false;
  const bool flag_changed = c.flagged && *Host(base, ctx.r4.u32 + 8) != e->flag;
  if (on && !flag_changed && e->skipped + 1 < interval) {
    ++e->skipped;
    if (c.timed) {
      if (e->carried == 0.0f) ++state.carrying;
      e->carried += LoadF32(base, ctx.r4.u32 + 4);
    }
    return true;  // this frame's call waits for the next run
  }
  Run(*e, c, ctx, base);
  return false;  // the original runs, with the carried time
}
```

**工程复用要点**：
1. **状态变更穿透**：带 `flagged` 标志字节（`payload +8`）的命令一旦检测到标志位改变，立即打破跳帧周期强制执行，杜绝音频事件丢失或延迟触发。
2. **精确写出范围申报**：`TimedWritten` 明确回报 `{ctx.r4.u32 + 4, 4}` 字节写入范围，与上层脏跟踪/验证框架保持契约一致。
3. **热重载 CVar**：`pinyon_shift_audio_update_interval` 与 `pinyon_shift_audio_update_mask`（bit 0 车辆音频模型、bit 1 音频引擎更新、bit 2 `+52` 更新、bit 3 `+64` 更新）均声明为 `kHotReload`，便于实机逐位 A/B 测试。

---

### 三、`WANGAN_SWITCH_STARTER`（Linux i386 → Box64 v0.4.4 ARM64 DynaRec 动态翻译）

*湾岸 Midnight Maximum Tune 5DX+*（`WMN5r` 街机 Linux `EM_386` ELF32）无法像静态重编译一样提前产出全部 C 代码时，采用 **Box64 v0.4.4 ARM64 DynaRec（Box32 模式）** 进行动态二进制翻译。

#### 3.1 Arena、寄存器与环境变量定案（`box64env`）

| 调优项 | 生产配置 / 实现细节 | 收益与理由 |
| --- | --- | --- |
| **JIT 代码缓存** | `112 MiB arena[0]` 固定连续映射 | 防止大块游戏运行期频繁触发 `dynablock` 驱逐与重编抖动 |
| **寄存器固定绑定** | `x19` / `x23` 专用于高频率客体状态/上下文指针 | 避免每条翻译块反复从内存装载全局上下文 |
| **2 槽多态内联缓存（IC）** | 间接跳转维护 2 槽 `{guest, native}`，**第 3 个目标直接回退 `NOP` 走慢路径** | 覆盖 95%+ 单/双态虚调用，同时避免多态爆点反复抖动修改 IC 造成 I-cache 失效 |
| **Depth-3 预编译与 `.plt` 折叠** | 沿直接分支前瞻 3 层预编译；识别并折叠 `.plt` 跳板直接绑定目标 | 消除首次进入弯道/UI 时的翻译毛刺及多余间接跳板 |
| **8-VM 跳转表加速** | 针对街机 VM/脚本分发的大 `switch` 跳转表做原生索引映射 | 减少 VM 分发器的 DynaRec 查表频率 |
| **O(1) `dynmap` 查表** | 将慢速树/遍历式地址到翻译块查找替换为 O(1) 扁平映射 | 查询开销从 **`226.7 → O(1)`**，整体翻译分发提速 **2.37×** |
| **完整 `box64env` 纪律** | 固定关闭高风险乱序强优化开关、按街机二进制特征锁定 safeflags/fastnan/strongmem 组合 | 在 x86 游戏正确性与 ARM64 执行速度间取得平衡 |

#### 3.2 自适应跳帧（`GraphicsManager+0x39`，59.94 Hz 精准锁频）

街机游戏逻辑通常硬绑定 **59.94 Hz**（16.683 ms/帧）街机显示时序，如果帧率掉到 30–45 FPS 而强行跑 1:1 渲染，整台车的物理速度会直接变成慢动作！
`WANGAN` 在 `GraphicsManager+0x39` 处接入 **自适应跳帧控制器**，以 **59.94 Hz**（补偿 **50 µs** 时钟偏斜）为目标时钟推进逻辑步，仅在渲染预算不足时跳过中间渲染帧而非放慢物理时钟，确保街机竞速手感与计时与原框体完全一致。

---

### 四、`AC-SWITCH` 10 层物理与碰撞查询栈优化（333 Hz 固定步不妥协）

`AC-SWITCH`（*Assetto Corsa* 清洁室原生重写）的硬红线是：**渲染可以掉帧，但驾驶世界必须运行在精确的 333 Hz（`~3.003 ms/步`）固定物理步上**。在真实设备测试中，**20A Magione** 曾出现单帧高达 **269 ms** 的最差窗口（**240 ms 物理追赶 + 48 ms 渲染**），而 **11-08 15 车 Spa** 亦暴露碰撞数据更新毛刺（132 / 154 ms）。

通过 **10 层叠加优化**，彻底消灭了数百毫秒级的物理卡顿与追赶螺旋，且 **不牺牲 333 Hz 物理与 IEEE-754 精度**：

| 层级 | 优化技术 | 实测收益（精确数据） |
| --- | --- | --- |
| **L1** | **`MeshSurface` 17 级加速结构** | 查询性能提升 **11.83×** |
| **L2** | **Magione 4 m `DenseContact` 稀疏网格预计算** | 接触查询延迟 **`121 / 208 µs → 54 / 75 µs`**（−55% / −64%） |
| **L3** | **`complete_contact_index` 分块复用** | 索引条目从 **`1,503 → 742`**（−50.6%） |
| **L4** | **精细索引（Fine-index）跨查询复用** | 提速 **4.23×** |
| **L5** | **扁平 `contact_view` + 32 槽栈上候选缓存** | 彻底消除热查询路径中的堆分配与指针间接追逐 |
| **L6** | **`ACSF` 16 B → 12 B 紧凑元数据 + 4096 桶哈希** | 提速 **2.13×**，内存节省 **−18.39 MiB** |
| **L7** | **Slice-by-4 CRC32 校验加速** | 大文件碰撞/资源块校验提速 **2.95×** |
| **L8** | **RAM 预载驻留上限控制** | `ACSP` **≤16 MiB**，墙体（wall）碰撞预载 **48.88 MiB**，运行时不再同步读盘 |
| **L9** | **20B 48 ms 实时帧物理让步（Physics Yield）** | 防止低帧偶发卡顿演变为“掉帧→追赶更多物理步→更掉帧”的死亡螺旋 |
| **L10** | **NPC 异步预取池（2,061 次发布）** | 碰撞块切换停顿 **`102.551 ms → 1.506 ms`（−98.5%！）** |

**关键工程方法论**：
- 当实机报 132 ms / 154 ms 长卡顿时，**必须把读盘、CRC、三角装配、索引构建、主线程等待异步结果、GPU 上传全部独立打点**。很多时候异步工作线程虽然跑了很久，但主线程实际等待为 **0 ms**。
- 物理与碰撞优化必须配合 **同状态、同输入片段 A/B 对比**（如 `PHY-02` 实测轮荷/盘温干预），绝不允许为了提速悄悄改变浮点的舍入行为或接触边缘判据（详见第 13 章被否决的 `100*0.01f` 误判与碰撞窗口复用案例）。

---

### 五、2D MMORPG 与流媒体应用的 CPU 专项优化

并非所有移植都是 3D 赛车或重编译。`LaTale-Switch` 与 `ani-switch` 展示了另外两类高频 CPU 瓶颈的优雅解法：

#### 5.1 `LaTale-Switch`：对话文本预排版（`19.6 → 10.9 ms`）
在 2D MMORPG 中，NPC 长对话与任务窗口若每帧重新调用字形度量与 UTF-8 自动换行，在 1.02 GHz Cortex-A57 上单帧就能耗掉近 20 ms（直接跌破 60 FPS）。改为在**文本变更/窗口宽度变化时一次性预排版为固定绘制命令列表**，每帧只做纯坐标提交，单帧耗时从 **`19.6 ms → 10.9 ms`（−44.4%）**，为 60.00 FPS 留出充足余量。

#### 5.2 `ani-switch`：多线程封面解码与弹幕时钟平滑
- **4 线程封面加载池**：在列表高速滚动时将网络下载 + `stb_image`/纹理上传拆分到 4 个工作线程异步处理，主 UI 线程零阻塞，实测吞吐提升约 **~4×**。
- **`DanmakuClockSmoother`**：`mpv` 播放时间回调函数受解码帧率与音频缓冲抖动影响存在阶梯跳变，直接喂给弹幕排版会导致汉字横向抽搐。引入平滑时钟插值器（锚定真实 `mpv` 时间戳并线性外推，大跳转时硬重置）后，30–60 FPS 视频下的滚动弹幕丝滑无抖动。

---

### 六、CPU 优化自查清单（新项目开工直接照单执行）

1. **先分诊**：用 `DIRT2_PROFILE` / PC 采样 / 阶段计时确认你是 CPU-bound 还是 GPU-bound（若 `640×360` 与 `960×544` 帧率完全不变且 GPU 占用 <40%，停止改画质，立刻转攻 CPU！）。
2. **砍屏障**：静态重编译优先实现 Smart-TSO（保留锁与自旋语义，松弛私有栈与普通非同步访存），绝不全局盲关内存序。
3. **保 I-cache**：每核只有 32 KiB L1 I-cache！把未对齐回退/异常分支标冷（out-of-line cold），禁止无节制内联大辅助函数，只对 Top-N 热点分块开 ThinLTO。
4. **换热点 CRT / 数学**：`memcpy`/`memset`/`pow`/`lzx` 替换为原生 AArch64，并过差分测试。
5. **消灭自旋与过度唤醒**：审查 `SleepEx(0)`、`WaitMultiple` 轮询、`std::mutex` 争用与音频线程频率下限（如 30 Hz → 15 Hz + carried dt）。
6. **固定物理步防螺旋**：重度物理/碰撞加稀疏网格 + 异步预取 + 追赶让步上限，严禁把渲染掉帧变成慢动作或死亡螺旋。
7. **控制线程数**：记住应用只有 **3 核**。桌面 8 核有效的流水线拆分，搬到 Switch 上往往因 `step_gate`/唤醒争用而净亏，必须同场景实测单线程 vs 双线程。


---

### 补充专题：CPU 优化实战决策流程与四大常见瓶颈根因拆解

在拿到一个新移植项目、且发现帧率卡在 12–30 FPS 时，不要一上来就盲目改渲染分辨率或重写整个引擎。按下面这套四象限诊断法逐层削减 CPU 开销，通常能用最小改动拿到最大回报：

#### 一、第一象限：翻译器 / 编译器生成质量诊断（静态重编译与 DynaRec 必查）

1. **查看反汇编中的 `dmb` 与栈溢出密度**：抽样反汇编生成代码里耗时前 10 的热点函数（`aarch64-none-elf-objdump -d`）。如果每 5–10 条指令就插一条 `dmb ishld` / `dmb ish`，说明你还停留在严格 TSO 阶段，必须上 **Smart-TSO 三级分析**（保留显式锁/自旋/同步全局，松弛私有栈与普通非同步读写）；如果看到大量 `str q0, [sp, #...]` / `ldr q0, [sp, #...]`，说明 `union Xmm` 破坏了寄存器驻留，必须改为 **Pure SSA `XmmVal`**！
2. **检查 L1 I-cache 膨胀**：Cortex-A57 每核只有 **32 KiB L1 I-cache**！任何把“未对齐回退 `memcpy + dmb`”“页故障检查”“异常日志”强行内联到每次内存访存点的做法，都会让热点函数指令数翻倍（如 `f_010716F0` `4,607 → 8,055`），结果看似少了函数调用，实机帧率却一动不动甚至倒退。正确做法是**热路径内联、冷路径统一外联 `noinline`/`RECOMP_MEM_COLD`**。
3. **检查间接调用与虚表开销**：打开 `DIRT2_PROFILE_INDIRECT` 或类似统计。若间接调用占总耗时 >8%，依次部署：`RECOMP_CALL_SITE` 单槽内联缓存 → `g_flat_thunks` 扁平直连表 → 静态大哈希兜底；在 `Box64` 动态翻译中则是 **2 槽多态 IC（第 3 目标 `NOP` 回退）+ O(1) `dynmap`**，避免多态热点反复刷新指令缓存。
4. **验证 ThinLTO 是否“先打地基再盖楼”**：切记 `DIRT2` 的血泪对照——先改 Clang 但不修 TSO 和 `union XMM`，结果静态库肿大 17.9% 且只有 10.25 FPS；而 `FH1` 在已经做得很好的生成码上开全量 ThinLTO 也仅得 `−0.3%`。**ThinLTO 永远只能排在 Smart-TSO + Pure SSA + 原生 Hooks 之后，且优先针对 Top-N 最热分块开启！**

#### 二、第二象限：运行时高频“空转与伪忙”排查

在 3 核 Switch 上，经常出现“CPU 占用显示 100%，但其实一半时间都在原地打转”的奇观：
- **`SleepEx(0, TRUE)` / `sched_yield()` 空转自旋**：一旦客体渲染线程或等待线程在等 GPU fence 时调零毫秒 yield，就会狂烧一整颗 A57 核心还抢走主线程时间片（`FH1` 实测 `sub_8259F3E8` 达 1,240 万次调用，改成 `200 µs` 休眠后渲染 CPU 暴降 **`839 → 242 ms/s`**！）。
- **过高的音频/辅助逻辑频率下限**：务必检查游戏内是否存在类似 `FH1` 的“低于 57 FPS 自动禁用降频反而把音频 CPU 翻 3 倍”的自杀式退化逻辑，改为 ≥15 Hz 并精确累加 `carried dt`。
- **轮询式 `WaitMultiple` / 过度唤醒**：改成事件驱动等待对象（`rexglue` `#463`），直接把轮询线程从 `30 → 2 ms/s`。

#### 三、第三象限：固定步长物理与大场景碰撞查询治理

对于 333 Hz 赛车物理（`AC-SWITCH`）或重度碰撞游戏，一旦某帧因为 IO 或复杂重叠导致物理耗掉 40 ms，如果无脑按 `elapsed / step` 补跑，下一帧就会耗掉 80 ms → 240 ms（**追赶螺旋**）！必须同时部署三道防线：
1. **空间预加速**：4 m 稀疏网格（`DenseContact`）、扁平只读 `contact_view` 与 32 槽栈上候选缓存，绝不在单次射线/接触查询内 `malloc` 或追逐多层链表指针。
2. **后台异步预取**：新地块/NPC 附近碰撞数据在后台线程完成读取、Slice-by-4 CRC32 校验与索引构建，主线程只做零拷贝原子指针切换（实测 `102.551 → 1.506 ms`，降幅 **−98.5%**）。
3. **实时帧让步上限（Physics Yield）**：为单帧物理追赶设定清晰硬预算（如 `AC-SWITCH 20B` 的 `48 ms` 让步），超出预算的追赶时间显式记账或优雅丢弃而非死锁画面。

#### 四、第四象限：跨项目 `DIRT2` Top-95 分块与原生 Hook 验证纪律

在将任何 PC x86 或主机 PPC 热函数替换为手写 AArch64 原生实现时，必须遵守 **四步闭环**：
1. **绑定精确输入指纹**：校验可执行文件 SHA-256，绝不直接拿互联网或另一个补丁版本的偏移地址往里填（如 `dirt2-switch` 拒接 `<other-build-sha256>` 偏移）。
2. **函数级尺寸与指令哈希双保险**：参考 `FH1_SWITCH` 的 `PINYON_AUDIO_REPLACEMENT` 宏，同时核对 `guest_address`、`guest_code_size` 与 `guest_code_fnv1a`，避免游戏小版本升级后误勾错函数。
3. **差分测试全覆盖**：用 Unicorn（`DIRT2` 跑满 **70,000 次**）或运行期抽样核对器（`FH1` `pinyon_shift_guest_native_verify=N`）比对输入/输出寄存器、条件码、内存写出字节范围与浮点舍入边界。
4. **回滚开关热重载**：所有性能替身最好挂在可热切换的 CVar/环境变量下，遇到疑似物理/音频/渲染异常时，**无需重新编译**即可秒级对比原生路径 vs 原版客体路径！


---

<a id="chapter-10"></a>

## 第 10 章：10 · GPU、Maxwell 着色器、64B NEON WC 哨兵与实机白闪排障手册

## GPU、Maxwell 架构、Shader 翻译与渲染提交深度优化手册

本手册完整记录 各移植工作区 各项目在 **Tegra X1（GM20B Maxwell，256 CUDA Cores，25.6 GB/s LPDDR4 共享带宽）** 上的 GPU、着色器、带宽、命令提交、颜色管线与闪屏排障实战。包含 `FH1_SWITCH` **Pass 1–32 完整演进编年表**、上游 `pinyon-shift` `PB-0..10` 命令录制优化、`DIRT2` `shadow_write.h` **逐字生产代码**、`LaTale-Switch` `framebuffer_layout.cpp` **NEON `vld1q_u8_x4` 逐字生产代码**，以及 `RR3`/`WANGAN`/`AC-SWITCH`/`ani-switch` 的关键 GPU 实战记录。

> **Tegra X1 三大物理定律**：
> 1. **带宽是头号杀手**：25.6 GB/s 共享内存带宽同时喂 CPU、GPU、Display Controller 与 NVDEC。每省掉一次全屏 `RGBA16F` 读写或一次无意义的写合并（WC）全量拷贝，收益远大于减少几千个顶点。
> 2. **GPR 寄存器压力直接决定占用率（Occupancy）**：Maxwell SM 每个 Warp 的并发数受限于最大 GPR 数量（如 `<=32 GPR` 档位并发远高于 `>=64 GPR` 档位）。把大型统一 Uber-Shader 拆成低 GPR 专精变体，常常直接带来 **2× 帧率翻倍**。
> 3. **硬件缓存/压缩/屏障必须严格对齐**：`HwCompression`、`DiscardColor`、`TiledCache`、`DkBarrier` 与 inline `CB_DATA` 推送若出现哪怕一处同步缺口，就会在真机上爆出“模拟器完全正常、实机纯白闪屏”的致命缺陷。

---

### 一、`FH1_SWITCH` Pass 1–32 完整演进编年表（实机与模拟器双轨验证）

`FH1_SWITCH` 是本工作区对 Tegra X1 / `deko3d 0.5.0` 挖掘最深的实战样本，完整经历了从 **M4-A 96 MiB NRO 起步 → 实机 11 FPS → 实机 48 FPS → Ryujinx 60.0 FPS → Pass 32 四根因白屏彻底修复**：

| Pass / 阶段 | 核心改动 | 实测数据与结论 |
| --- | --- | --- |
| **Pre-pass** | M4-A 96 MiB NRO → v0.9.5 89 TU（`83.28 MB`）→ DKPK v2 13,467 shaders（`89.65 MB`）→ 隐式 2D LOD（`88.07 MB`） | 跑通全量着色器离线打包与基础渲染 |
| **Pass 6–7** | `SVC 0x77/73/74` 内存与异常处理；`RT.3c` `0.74 ms`；APM 460/768 MHz 调频 | 建立真机可观测性能基线 |
| **Pass 8–11** | `PipeNop` wrap 修复 | 回归测试 **16/16 PASS** |
| **Pass 12–15** | `16 MiB CodeAliasSlabPool` + `1 MiB` tile 彻底修复 `0xCE01`；强符号 `__syscall_thread_detach` | 稳跑 **6,900 帧 @ 60 FPS** |
| **Pass 16** | 修复 R↔B 通道互换；**回退默认 540p→720p**（修复 Bink/WMV 1.333× 裁剪）；`XSocket` 离线化 | 稳跑 **6,600 帧** Colorado 场景 |
| **Pass 17** | 削减无意义 GPU→CPU 读回（readbacks） | Readbacks **`46,485 → 6,386`（−86%）** |
| **Pass 18** | 长跑压测（11,700 帧） | 菜单 **46–51 FPS**，开放世界 **12.9–22.4 FPS**（暴露真机 GPU 瓶颈） |
| **Pass 19** | 激进试验：`RT.3c` `2.1→0.88 ms`，但引入 `direct_ubo=1` 与 `DkBarrier_Fragments` | 因 5 个同步/缓存 Bug **发生回归并出现右半屏白闪** |
| **Pass 20** | 修复 `DkBarrier_Fragments→Primitives/Full`；`BindBlendStates` wrap；**回退 `direct_ubo=0`**；修复 `0x92220007`（460.8 MHz） | 消除右半屏白闪与 GPU 降频陷阱 |
| **Pass 21** | 着色器精简与寄存器压缩 | DKPK **`88.07 → 69.08 MB`**；PS 平均体积 **`17,386 → 9,791 B`**；`>=64 GPR` 变体 **`95 → 55`** |
| **Pass 22** | **`PS_EarlyZ` 专精变体**（0/2,210 含 `KILLS_PIXELS`）；`PS_DepthAlpha` 降至 **`5,777 B`（−42.5%）** | **实机帧率直接翻倍：`11.1–13.5 → 23.0–25.6 FPS`（~2×！）** |
| **Pass 23** | **`PS_EarlyZ_Uns`（`8,134 B`）** | 平均 GPR **`35.2 → 29.0`**；`<=32 GPR` 变体 **`876 → 1,517`（+73%）**；撞上 30.0 FPS VBlank 墙 |
| **Pass 24** | 拆分 **`cmdbuf_` / `blit_cmdbuf_`**；升级 **4-buffer swapchain** | 解除呈现与 3D 渲染之间的队列气泡 |
| **Pass 25** | 零速度（zero-vel）后处理跳过（**−85–90 MB/帧**带宽！）；`WriteUboSlice` **`768 → 16–64 B`**；2,048 槽 VB/IB；`RT.3c` `0.72 ms` | **实机追逐视角 `43.5–47.6 FPS`**（`gpu=18.11 ms`） |
| **Pass 26** | 线程优先级钳制 `[0x1E..0x36]` | **实机 21,300+ 帧稳在 `47.4–48.0 FPS`**；暴露 `post+ui = 10.89 ms` |
| **Pass 27** | `h_blk<=8` 时改用 `OneGob` 布局；`fh1_shadow_mask`；`gamma_lut_mutex_`；回退 `exp_bias` 零拷贝至 `eb==0` | 修复小渲染目标浪费与 Gamma 竞态白闪 |
| **Pass 28** | **分级 Geometry Shader（GS）：`209 → 18–29 GPR`**；FXAA 快速路径；`256×1` LUT **`4,128 → 32 B`** | **`post+ui` 从 `10.89 → 6.63 ms`（−39.1%！）** |
| **Pass 29** | **回退 Maxwell `TiledCache`**（净亏 +2.0–3.5 ms）；恢复 sleep 100/200 µs；跳过 13 级死 bloom | 去除负优化，清理无效后处理 |
| **Pass 30** | LDR `RGB10A2_Unorm` 关闭 `HwCompression`；守卫 `dkCmdBufDiscardColor`；**回退 `kFramesInFlight=2`** | 彻底治理 `RGB10A2` 压缩失步导致的纯白无 HUD 闪屏 |
| **Pass 31** | **`RG11B10_Float`（2× ROP 吞吐）**；Pass 31a–31f；15 Hz 音频降频；`fh1_switch_scene_cull`；单线程 `gpu_record_thread=0`/`d3d_slice=0`；FAT32 2-NSP（`3.380+3.792 GiB`） | **Ryujinx 稳跑 `60.0–60.1 FPS`** |
| **Pass 32** | **四合一白闪根治**：`direct_ubo=0`、拆分 `0x90110369`、`dsb st` 内存屏障、死 bloom 上限收紧为 **`bsk<13u`** | `RT.0–10` **37/37 PASS**；Ryujinx **59.5 FPS**；*诚实标注：`NOT_RUN_ON_DEVICE`* |

#### 1.1 `FH1_SWITCH` Maxwell 着色器优化核心技法（`fh1_spv_to_glsl.cpp`）

1. **6 路像素着色器特化（解锁 Early-Z + 压低 GPR）**：
   - 将原本同时包含 alpha-test (`discard`)、深度写与完整着色分支的臃肿 PS，按运行期管线状态静态拆分为专精变体。
   - **`PS_EarlyZ`**（实测 **0 / 2,210** 条含 `KILLS_PIXELS`）：让 Maxwell 硬件光栅器在不运行片元着色器的前提下直接丢弃被遮挡像素，光这一刀就在实机上把帧率拉升了 **~2×**（11.1–13.5 → 23.0–25.6 FPS）。
   - **`PS_DepthAlpha`**（`5,777 B`，−42.5%）：剥离颜色计算逻辑，仅留深度与 alpha 丢弃。
   - **`PS_EarlyZ_Uns`**（`8,134 B`）：推动平均 GPR 从 **`35.2 → 29.0`**，`<=32 GPR` 变体数量暴增 **+73%（876 → 1,517）**。
2. **分级 Geometry Shader（GS）降寄存器**：原版泛用 GS 高达 **209 GPR**，在 Maxwell 上并发惨不忍睹；按图元复杂度分级后压到 **18–29 GPR**，直接助攻 `post+ui` 从 **`10.89 → 6.63 ms`（−39.1%）**。
3. **色彩格式与压缩铁律**：
   - **`RG11B10_Float`**：相比 `RGBA16_Float` 减半显存带宽并获得 **2× ROP 吞吐**，视觉 HDR 范围完全够用。
   - **`HwCompression` 白名单**：仅对 **HDR（`RG11B10_Float` / `RGBA16_Float`）** 和 **Depth** 开启；**最终 LDR 交换链格式 `RGB10A2_Unorm` 严禁开启 `HwCompression`**，且禁止无条件发 `dkCmdBufDiscardColor(0)`（Pass 28–29 曾因 13,106 次 `0x800003DE` 导致不可游玩的纯白闪屏）。
4. **`256×1` LUT 与死 Bloom 裁剪**：
   - 把冗余膨胀的 Gamma/Tone LUT 从 `4,128 B` 压缩至紧凑 `32 B` 更新切片，并将零速度动态模糊（zero-vel post）跳过，每帧直接省下 **85–90 MB** DRAM 流量。
   - 死 Bloom 跳过上限严格收紧为 **`bsk < 13u`**（Pass 32 发现第 14 次绘制 `0x1CA95000 f=6 eb=0` 是真实有效渲染，先前 `<=16` 误伤了画面！）。
5. **Pass 32 白屏四重根因清单**（任何使用 `deko3d` + `inline/direct UBO` 的项目必查）：
   - `deko3d_direct_ubo=0`：走 Maxwell `0x8e4` (`CB_DATA`) 内联推送既预热 C$/L2 又避免 DRAM 竞态（直写 DRAM 反而让主菜单 fence 从 ~7 ms 恶化到 16.8–25.2 ms 并触发右半屏白闪）。
   - 拆分 `0x90110369` 异常/提交路径避免跨命令缓冲状态互染。
   - 插入 **`dsb st`** 确保 CPU 写完常量/LUT 后对 GPU 真正可见。
   - 严格守卫死 Bloom 跳过边界 `bsk < 13u` 与 `exp_bias == 0` 才走零拷贝快速 resolve。

#### 1.2 上游 `pinyon-shift` GPU 命令录制优化（`PB-0..10`：`2,900 → 1,550 ns/draw`）

在将 PM4 命令翻译为底层图形 API 时，每条 Draw Call 的 CPU 录制开销决定了提交线程天花板。`pinyon-shift` 通过一系列精密的直连缓存与差异消元将单 draw 耗时从 **`~2,900 ns/draw` 压到 `1,550–1,650 ns/draw`**：

- **PB-2.6 & PB-6.1/6.3（寄存器纪元 + Zobrist 状态哈希 Memo）**：58% 的比赛绘制仅修改常量/fetch/每 draw 寄存器；用 Zobrist 增量哈希 `H ^= mix(i, old) ^ mix(i, new)` 索引 **4,096 项直接映射**管线/翻译/视口备忘表 → `1,900 vs 1,967 ns/draw`，帧均 **`10.4–11.5 ms`**。
- **PB-2.7（Shader 哈希前置）**：Decoder 算好 ucode hash，Recorder 用 64 项直接映射表 → `1,909 vs 1,934 ns/draw`。
- **PB-2.8（`vulkan_present_on_submission_worker`）**：把 presenter 刷新卸载给提交线程 → `1,924–1,971 vs 2,076–2,151 ns/draw`。
- **PB-2.9（Executor Target 跳过）**：同 tile generation 内最近 4 次 target prep 已覆盖当前 tiles 时跳过 → 节省 **~550 ns/draw**（`2,583–2,679 → 2,066–2,104 ns/draw`）。
- **PB-2.11（`gpu_record_thread`）**：*（仅桌面/高核数生效，Switch 3 核已证明要关！）* 拆分 PM4 解码与录制 → `17.67 → 16.46–16.75 ms`。
- **PB-8.8（`vulkan_cached_uniform_memory`）**：主机 cached uniform pool 替代 WC 内存（此前 `memcpy` 占录制器 5%）→ `1,755 vs 1,800 ns/draw`。
- **PB-8.9（`gpu_record_elide_unchanged_registers`）**：解码器对照 shadow reg file 丢弃未改变的寄存器写入 → **消除 ~84% 的 float 常量重传**（统计发现每帧 224K vec4 中只有 35K 真正变化！）→ `1,649–1,697 vs 1,725–1,849 ns/draw`。
- **PB-8.10（固定每 draw 开销削减）**：缓存设备指针、每 swap 更新一次 draw 计数、字面地址执行器计数、16 项 surface-map 前置缓存 → `1,755–1,846 vs 1,825–1,891 ns/draw`。
- **PB-8.11（1,024 项直接映射 Sampler Memo）**：→ **`1,622–1,721 vs 1,685–1,789 ns/draw`**。

---

### 二、`DIRT2` 动态缓冲写合并（WC）拷贝优化：NEON 64B Quiet-NaN 哨兵差异

EGO 引擎在 D3D11/DXVK 下频繁对 **2.76 MB 动态缓冲区** 执行 `D3D11_MAP_WRITE_DISCARD` 或 `NO_OVERWRITE`，而每帧实际写入往往 **不足 10%**。如果把整块 shadow buffer 盲目 `memcpy` 到 GPU 的 Write-Combined（WC）映射内存，不仅浪费巨量内存带宽，更因为 **绝对不能读取 WC 内存** 而无法直接做 `memcmp(dst, src)`！

`DIRT2/recomp/shims/d3d11/shadow_write.h` 给出了堪称教科书的 **NEON 64 字节 Quiet-NaN 哨兵差异算法**，将 WC 拷贝量直接砍掉 **−92.2%**（并同步用于 `NO_OVERWRITE` 仅同步脏区基线）：

```cpp
namespace detail {

inline bool chunk64_equal(const uint8_t* a, const uint8_t* b) {
#if defined(__aarch64__)
    const uint8x16_t d0 = veorq_u8(vld1q_u8(a + 0), vld1q_u8(b + 0));
    const uint8x16_t d1 = veorq_u8(vld1q_u8(a + 16), vld1q_u8(b + 16));
    const uint8x16_t d2 = veorq_u8(vld1q_u8(a + 32), vld1q_u8(b + 32));
    const uint8x16_t d3 = veorq_u8(vld1q_u8(a + 48), vld1q_u8(b + 48));
    const uint8x16_t any = vorrq_u8(vorrq_u8(d0, d1), vorrq_u8(d2, d3));
    return vmaxvq_u32(vreinterpretq_u32_u8(any)) == 0;
#else
    return std::memcmp(a, b, 64) == 0;
#endif
}

template <bool SyncBaseline>
inline size_t write_shadow_impl(void* destination, const void* shadow, uint8_t* baseline, size_t size) {
    auto* dst = static_cast<uint8_t*>(destination);
    const auto* src = static_cast<const uint8_t*>(shadow);
    size_t written = 0, i = 0;
    while (i < size) {
        if (size - i >= 64 && chunk64_equal(src + i, baseline + i)) { i += 64; continue; }
        if (size - i >= 16 && chunk16_equal(src + i, baseline + i)) { i += 16; continue; }
        if (src[i] == baseline[i]) { ++i; continue; }
        const size_t first = i++;
        while (i < size && src[i] != baseline[i]) ++i;
        const size_t len = i - first;
        std::memcpy(dst + first, src + first, len);
        if constexpr (SyncBaseline) std::memcpy(baseline + first, src + first, len);
        written += len;
    }
    return written;
}

alignas(16) inline constexpr uint8_t kDiscardSentinel[16] = {
    0xCD, 0xFE, 0xEF, 0xBE, 0xAD, 0xDE, 0xC1, 0x7F,
    0x5A, 0xA5, 0xC3, 0x3C, 0x96, 0x69, 0xE7, 0xFF,
};

inline bool chunk64_eq_sentinel(const uint8_t* p) {
#if defined(__aarch64__)
    const uint8x16_t s = vld1q_u8(kDiscardSentinel);
    const uint8x16_t d0 = veorq_u8(vld1q_u8(p + 0), s);
    const uint8x16_t d1 = veorq_u8(vld1q_u8(p + 16), s);
    const uint8x16_t d2 = veorq_u8(vld1q_u8(p + 32), s);
    const uint8x16_t d3 = veorq_u8(vld1q_u8(p + 48), s);
    const uint8x16_t any = vorrq_u8(vorrq_u8(d0, d1), vorrq_u8(d2, d3));
    return vmaxvq_u32(vreinterpretq_u32_u8(any)) == 0;
#else
    return std::memcmp(p + 0, kDiscardSentinel, 16) == 0 &&
           std::memcmp(p + 16, kDiscardSentinel, 16) == 0 &&
           std::memcmp(p + 32, kDiscardSentinel, 16) == 0 &&
           std::memcmp(p + 48, kDiscardSentinel, 16) == 0;
#endif
}

}  // namespace detail

// For large D3D11_MAP_WRITE_DISCARD dynamic buffers (e.g. EGO's 2.76 MB pools
// where <10% is written per frame): scans `shadow` in 64-byte NEON chunks
// against a 512-bit quiet-NaN sentinel, copies only touched 64-byte spans to
// write-combined GPU `destination`, and resets only those spans back to the
// sentinel so consecutive renamed DISCARD maps avoid full multi-MB copies.
inline size_t write_discard_sentinel_and_reset(void* destination, void* shadow, size_t size) {
    auto* dst = static_cast<uint8_t*>(destination);
    auto* src = static_cast<uint8_t*>(shadow);
    size_t written = 0, i = 0;
    const size_t aligned = size & ~size_t(63);
    while (i < aligned) {
        if (detail::chunk64_eq_sentinel(src + i)) { i += 64; continue; }
        const size_t first = i;
        i += 64;
        while (i < aligned && !detail::chunk64_eq_sentinel(src + i)) i += 64;
        const size_t len = i - first;
        std::memcpy(dst + first, src + first, len);
        detail::fill_sentinel_range(src + first, first, len);
        written += len;
    }
    // ... trailing <64B tail handled identically ...
    return written;
}
```

**配套 D3D9 策略**：对于 D3D9 后端的动态顶点缓冲（VB），`DIRT2` 采用 **4 KiB 页跟踪延迟刷新（page-tracked deferred VB flush）**，仅在真正发起 draw 时按脏页合并提交，同样避免无效全量拷贝与过早 GPU 管线冲刷。

> **为什么 `NO_OVERWRITE` 绝不能拷贝整个 shadow buffer？** 因为未改动的区域可能仍在被 GPU 异步读取，即使数值相同，写回 WC 内存也可能引发总线竞态与撕裂；必须用普通缓存内存中的 `baseline` 做比对，只写真正变化的连续字节区间（`write_shadow_changes_and_sync`）。

---

### 三、`LaTale-Switch` 720p 软件光栅帧缓冲 Block-Linear NEON 加速

2D 游戏若走 CPU 软光栅输出 `1280×720` RGBA8（`3.68 MB/帧`），直接交给 Switch Display Controller（Tegra X1 Block-Linear GOB 布局）需要做复杂的 16 B Sector × 8 行 GOB 交错重排。朴素双层循环在 A57 上会吞噬大量帧时间。

`LaTale-Switch/src/platform/switch/framebuffer_layout.cpp` 通过三大绝招将 720p 软绘稳定锁死在 **60.00 FPS**：
1. **NEON `vld1q_u8_x4` 一次吞下完整 64 B 行段 + 固定偏移 `vst1q_u8`**：诱导编译器直接发射 `STP` 成对存储，彻底避免把向量重装进 `ST1` 列表的额外搬运。
2. **双线程工作窃取（band 级并行）**：将 720p 纵向切片分带（`band_rows = 8 * 16 = 128` 行）并行转换。
3. **脏列（Dirty-Column）增量部分重排**：通过位掩码追踪 `previous.dirty_rows[row] | current.dirty_rows[row]`，只重排真正改变的 32×32 tile 列段；若覆盖字节超过半屏（`source_bytes / 2`）或段数超限则自动优雅回退为并行全量拷贝。

以下为 verbatim 生产代码：

```cpp
inline void copy_row_pair(std::uint8_t* dest, const std::uint8_t* source) noexcept {
    const auto* second = source + BlockLinear720p::pitch;
    // Each horizontal half interleaves the two source rows in 16-byte sectors.
#if defined(__ARM_NEON) && defined(__aarch64__)
    // Load each complete row with LD1. Fixed interleaved store offsets let the
    // compiler emit STP pairs without first moving vectors into an ST1 list.
    const auto first_row = vld1q_u8_x4(source);
    const auto second_row = vld1q_u8_x4(second);
    auto* right = dest + kGobBytes / 2;
    vst1q_u8(dest, first_row.val[0]);
    vst1q_u8(dest + kSectorBytes, second_row.val[0]);
    vst1q_u8(dest + 2 * kSectorBytes, first_row.val[1]);
    vst1q_u8(dest + 3 * kSectorBytes, second_row.val[1]);
    vst1q_u8(right, first_row.val[2]);
    vst1q_u8(right + kSectorBytes, second_row.val[2]);
    vst1q_u8(right + 2 * kSectorBytes, first_row.val[3]);
    vst1q_u8(right + 3 * kSectorBytes, second_row.val[3]);
#else
    interleave_row_half(dest, source, second);
    interleave_row_half(dest + kGobBytes / 2, source + kWidthBytes / 2, second + kWidthBytes / 2);
#endif
}

BlockLinear720pTransfer plan_rgba8_720p_transfer(const BlockLinear720pFrame& previous,
                                                const BlockLinear720pFrame& current) noexcept {
    if (!current.background || previous.background != current.background) return {};
    constexpr auto valid_columns = (std::uint64_t{1} << BlockLinear720p::column_count) - 1;
    BlockLinear720pTransfer transfer;
    transfer.bytes = 0;
    transfer.partial = true;
    std::size_t covered_column_bytes = 0;
    for (std::size_t band = 0; band < BlockLinear720p::band_count; ++band) {
        const auto rows = visible_rows(band * BlockLinear720p::band_rows);
        const auto tile_count = rows / BlockLinear720p::tile_height;
        std::array<std::uint64_t, kTilesPerBand> dirty{};
        std::uint64_t columns = 0;
        for (std::size_t tile = 0; tile < tile_count; ++tile) {
            const auto row = band * kTilesPerBand + tile;
            dirty[tile] = previous.dirty_rows[row] | current.dirty_rows[row];
            columns |= dirty[tile];
        }
        if (columns & ~valid_columns) return {};
        for (std::size_t column = 0; columns;) {
            while (!(columns & 1u)) { columns >>= 1; ++column; }
            const auto first = column;
            do { columns >>= 1; ++column; } while (columns & 1u);
            const auto count = column - first;
            covered_column_bytes += count * rows * kColumnWidthBytes;
            if (transfer.count == transfer.runs.size() || covered_column_bytes > BlockLinear720p::source_bytes / 2)
                return {};
            auto& run = transfer.runs[transfer.count++];
            run.band = band;
            run.first_column = first;
            run.column_count = count;
            for (std::size_t tile = 0; tile < tile_count; ++tile) {
                const auto changed = dirty[tile] >> first;
                const auto row_bit = static_cast<std::uint8_t>(1u << tile);
                for (std::size_t x = 0; x < count; ++x) {
                    if (!(changed & (std::uint64_t{1} << x))) continue;
                    run.tile_rows[x] |= row_bit;
                    transfer.bytes += BlockLinear720p::tile_bytes;
                }
            }
        }
    }
    return transfer;
}
```

**细节红线**：最后一个不完整的 `band` 依然必须保留未触及的 padding GOB 槽位（`destination += kColumnGroup * kBlockBytes`），绝不能按可见行数紧缩偏移，否则屏幕底部必然错位花屏。

---

### 四、其他四大项目的 GPU 与着色器专项优化

#### 4.1 `RealRacing3-switch`（1,082 个着色器注入与菜单 24→60 FPS）
- **1,082 个 Shader 注入与 3D-only Pass Gate**：将原生 GLES 着色器离线/加载期注入 Switch 适配版本，并加 **3D-only Pass Gate**，确保昂贵的后处理只跑在主 3D 渲染通道，绝不误伤 2D UI 界面。
- **高画质低带宽后处理组合**：**FXAA + SSAO + SSR + Bloom + FP16 CAS（Contrast Adaptive Sharpening）+ 16× AF**。在 Tegra X1 上 `16×` 各向异性过滤对于低视角赛道沥青观感提升极大且开销极低，而 FP16 CAS 在保持清晰度的同时减轻带宽压力。
- **菜单帧率飞跃**：排查出菜单期无效重绘/同步开销并修复后，菜单从 **`24 → 60 FPS`**。

#### 4.2 `WANGAN_SWITCH_STARTER`（`.dksh` 去重与 Mesa CSO 两行修复）
- **`.dksh` 着色器二进制去重**：街机 `WMN5r` 存在大量语义完全相同的 Cg→GLSL→DKSH 变体。按编译后指令内容去重后，着色器数量从 **`833 → 410`（−50.8%）**，直接节省 **−27.5% VRAM** 与大量首次管线绑定开销。
- **Mesa CSO 两行关键修复**：针对 `mesa-switch` 常量/着色器对象（CSO）缓存中的状态误复用修复，消除切换赛道/车辆时的材质错乱与重复编译卡顿。

#### 4.3 `AC-SWITCH`（`EASU_DIRECT` / 1× AA / 直出 720p Tonemap）
- **`EASU_DIRECT`**：当 FSR 锐化设置为 `0%` 时，彻底省掉第二遍 RCAS 锐化 Pass，直接输出 EASU 结果。
- **1× AA 直出路径**：跳过昂贵的 MSAA Resolve（多倍采样解析在带宽受限的 Tegra X1 上成本极高）。
- **直接 720p Tonemap**：直接在原生 720p 交换链目标完成色调映射，消除额外的全屏中间渲染目标读写。
- **`DrawTextureSnapshot` 缩减**：绘制快照次数从 **`31 → ≤13`**（−58%+），大幅降低绑定/切换开销。
- **警示（`mediump` 伪优化）**：曾有一次 shader 编译器安静地接受了 `mediump` 修饰符，但**最终生成的 Maxwell 机器码仍是完全相同的 FP32 指令**。任何精度降级优化都必须核验最终反汇编指令与实机 GPU 时间。

#### 4.4 `ani-switch`（NVDEC 硬件解码 3 错降级至 4 线程 NEON）
在视频播放器中，Tegra X1 硬件解码器（NVDEC）遇到异常编码档位（如 Hi10P 或畸形码流）时可能连续报错甚至挂死。实现 **NVDEC 连续报错 3 次自动无缝降级至 4 线程 NEON 软解**，兼顾常规 H.264/HEVC 的超低功耗硬解与冷门番剧的 100% 稳定播放。


---

### 补充专题：实机纯白闪屏、撕裂与 GPU 挂死“六步法”终极排障手册

在跨项目实机调优历程中，最折磨人、也最具 Switch 实机特征的故障，莫过于 **“在 Ryujinx / Eden / Citron 模拟器上跑 10 分钟丝滑完美，一装上真机就间歇性右半屏纯白、全屏纯白无 HUD、或卡死在 `nvGpuChannelAppendEntry` 超时”**。本节把 `FH1_SWITCH` Pass 19–32 与 `DIRT2` `deko3d` 实战中用血泪换来的六步排查法固化下来。

#### 一、纯白闪屏 / 撕裂五大根因快速定位表

| 闪屏视觉特征 | 高度嫌疑根因 | 立即验证的单变量开关 / 修复 |
| --- | --- | --- |
| **右半屏或右侧 2/3 间歇纯白** | ① `deko3d_direct_ubo=1` 绕过 `0x8e4` (`CB_DATA`) 未预热 C$/L2；② `DkBarrier_Fragments` 缺 3D WFI (`0x80000044`) 与 TEX 失效 (`0x800004a2`) | 强制设 `deko3d_direct_ubo=0`；3D resolve 改用 `DkBarrier_Primitives` / `Full` |
| **100% 全屏纯白且连 HUD 都消失** | 最终 LDR 交换链格式 `RGB10A2_Unorm` 开启了 `HwCompression`，或对其无条件发射 `dkCmdBufDiscardColor(0)`（`0x800003DE`） | 仅对 HDR（`RG11B10_Float` / `RGBA16_Float`）与 Depth 开 `HwCompression`；LDR 关压缩并守卫 `DiscardColor` |
| **偶尔单帧全屏亮爆/过曝闪烁** | ① 零拷贝 `exp_bias` 折叠误缩放了 Alpha 并跨帧泄漏；② `kFramesInFlight=3` 与双前缓冲/`gamma_lut_image_` 竞态 | 仅当 `eb == 0` 走零拷贝 resolve；加 `gamma_lut_mutex_`；回退 `kFramesInFlight=2` + `kNumSwapchainBuffers=4` |
| **画面正常但某个区域突然丢物体或泛白** | ① 死 Bloom 跳过计数阈值过宽（误砍真实非 bloom draw，如 `bsk=14`）；② CPU 写完常量/LUT 后未发 `dsb st` | 收紧 `bsk < 13u`；跨队列交接前补 `dsb st` 并拆分 `0x90110369` 异常路径 |
| **HDR 画面每秒钟剧烈黑白呼吸闪烁** | 异步亮度读回（如 `DIRT2_DEKO_ASYNC_EXPOSURE=1`）导致 ≥1 帧曝光反馈延迟 | 在真实硬件上默认关闭异步曝光读回，保持同步 `GetRenderTargetData` |

#### 二、命令缓冲提交与写合并（WC）内存黄金纪律

1. **绝不要读取 WC（Write-Combined）映射内存**：WC 内存专为 CPU 顺序突发写 GPU 而设计，读取速度慢到令人发指（几十 MB/s 量级），在 WC 内存上做 `memcmp` 会把帧率直接打进地底！正确做法永远是在**普通可缓存内存（Normal Cacheable RAM）**维护 `shadow` 与 `baseline`（或如 `DIRT2 shadow_write.h` 使用 **64 B NEON Quiet-NaN 哨兵**），扫描差异后仅将真正脏的连续字节段顺序 `memcpy` 到 WC 映射。
2. **拆分 3D 与 Blit 命令缓冲（`cmdbuf_` / `blit_cmdbuf_`）并配 `4-buffer swapchain`**：让耗时的 3D 渲染与最终呈现拷贝解耦，但务必在两套缓冲交接处显式检查屏障、压缩状态与共享 LUT 的互斥锁。
3. **定期 `Gpu::checkpoint()` 防 `nvdrv` 通道超时**：`DIRT2` 证实单纯调 `deko3d` 原生 AutoKick 阈值（`1792` / 256）无法绕开 SDK 环形记账缺失引起的 `nvGpuChannelAppendEntry` 超时（`0xD5C`）；改为每 **16 个完成操作**显式走 `Gpu::flush(false)` 的 `checkpoint()` 才是根本解。
4. **控制 `WriteUboSlice` 粒度**：不要每次微调一个 `vec4` 就重新上传整个 `768 B` 常量块！像 `FH1_SWITCH` Pass 25 将切片缩至 **`16–64 B`**，配合解码器侧 shadow reg file 差异消元（消除 **~84%** 未变更 float 常量上传），能把总提交带宽直接砍掉一个数量级。
5. **在 `deko3d` / Vulkan 中谨慎评估 Bindless 与 `TiledCache`**：理论上的“现代 GPU 特性”放到 2017 年 Tegra X1 上常常适得其反（`FH1` 上 `TiledCache` 因 22–26 次往返净增 **+2.0–3.5 ms**，Deck 上 Bindless 反让提交从 `3.2→5.6 ms`）。每引入一项高级特性，必须用 `DkCounter_Timestamp` 记录**真机前后净差值**！


---

### 补充专题：`FH1_SWITCH` 与 `AC-SWITCH` 渲染提交与带宽账本对照

为了把“GPU 优化到底省在哪里”讲得一目了然，下面把本工作区两个最复杂的 3D 赛车项目里真实量化的带宽与提交收益汇总为一张速查账本，新项目在做 GPU 预算规划时可直接对标：

| 优化措施 | 归属项目 | 单帧/单 draw 量化收益 | 是否影响画质 | 适用范围 |
| --- | --- | --- | --- | --- |
| **跳过零速度动态模糊后处理** | `FH1_SWITCH` Pass 25 | **−85–90 MB / 帧** DRAM 流量 | 几乎零感知 | 所有含全屏速度缓冲后处理的赛车/动作游戏 |
| **64 B NEON Quiet-NaN 哨兵差异上传** | `DIRT2` `shadow_write.h` | **−92.2%** Write-Combined 拷贝量 | **0%（逐字节等价）** | 所有 D3D11/Vulkan 动态大缓冲映射 |
| **`PS_EarlyZ` 剥离 `KILLS_PIXELS`** | `FH1_SWITCH` Pass 22 | 实机 **`11.1–13.5 → 23.0–25.6 FPS`（~2×）** | **0%** | 所有存在大通用 alpha-test PS 的 3D 游戏 |
| **分级 GS（`209 → 18–29 GPR`）+ FXAA + `32 B` LUT** | `FH1_SWITCH` Pass 28 | **`post+ui`: `10.89 → 6.63 ms`（−39.1%）** | 极低 | 所有跑在 Maxwell 上的重度后处理管线 |
| **`RG11B10_Float` 替代 `RGBA16_Float`** | `FH1_SWITCH` Pass 31 | HDR 带宽减半、**2× ROP 吞吐** | 极低（无 alpha 需求目标） | 所有 HDR 中间渲染目标 |
| **`WriteUboSlice` `768 → 16–64 B` + 寄存器去重** | `FH1_SWITCH` Pass 25 / PB-8.9 | 消除 **~84%** 未改变 float 常量上传 | **0%** | 所有命令流翻译器/模拟器后端 |
| **Zobrist 状态哈希 + Executor target 跳过 + Sampler memo** | `pinyon-shift` PB-2.6..8.11 | 单 draw **`~2,900 → 1,550–1,650 ns/draw`** | **0%** | 所有高频 Draw Call 的图形录制线程 |
| **`.dksh` 编译后字节去重** | `WANGAN_SWITCH_STARTER` | `833 → 410` 个，**−27.5% VRAM** | **0%** | 所有从 Cg/HLSL 离线生成海量变体的项目 |
| **NEON `vld1q_u8_x4` + 脏列局部重排** | `LaTale-Switch` | 720p 软光栅稳锁 **60.00 FPS** | **0%** | 所有 CPU 软绘 / 视频输出转 GOB 的项目 |
| **`DrawTextureSnapshot` 缩减** | `AC-SWITCH` | 快照绑定 **`31 → ≤13`** | **0%** | 所有频繁快照当前纹理/RT 的渲染器 |
| **1,082 shader 定向注入 + 3D-only pass gate** | `RealRacing3-switch` | 菜单 **`24 → 60 FPS`** + 高画质低开销 | 正向提升画质 | 所有移植 Android GLES 3D 手游的项目 |

#### 写给新人的“别再犯”GPU 调试备忘录
1. **如果某个优化在 RTX 4080 上是噪声（如 `FH1` PB-1.8a 隐式 2D LOD），不要急着删掉它**！同一项优化在带宽仅 25.6 GB/s 的 Tegra X1 和 Intel UHD 620 上往往是决定性的大赢家。反之亦然：在桌面高核 CPU 上很爽的双线程录制或 Bindless，到了 Switch 3 核上完全可能是负优化。
2. **任何涉及 `HwCompression`、`DiscardColor`、`DkBarrier`、`direct_ubo` 或 `TiledCache` 的改动，哪怕模拟器跑 100,000 帧完美无瑕，也绝不能跳过真机测试就宣布“白闪已修好”！** 诚实标注 `NOT_RUN_ON_DEVICE` 是保护用户与开发团队声誉的底线。
3. **每次排查渲染性能前，先确认是否忘了做“暂停画面对比”**——暂停时车不跑、物理不算、AI 不动，如果此时 GPU 仍高达 `66–71 ms`（如 `AC-SWITCH` 10-12 实测），立刻锁定离屏目标、阴影与后处理，别去物理线程里白找一天！


#### 4.5 `FH1_SWITCH` Pass 34–37 进阶实证：无环状态机展平、按通道选择性 `TiledCache` 与动态环硬件 `CRC32C`

在 `FH1_SWITCH` 推进至 **纯原生 `1280×720`（关闭 DRS）冲刺 60 FPS** 的 Pass 34–37（2026-12-22 至 12-24）中，又沉淀出四项足以改写早期经验的 Maxwell 底层突破：

1. **SPIRV-Cross 无环 `for(;;) switch` 状态机展平（`FlattenAcyclicSwitchStateMachine()`，Pass 37）**：
   - Xenos 控制流经 SPIR-V 转回 GLSL 4.60 时，常残留外层 `for(;;) { switch(_pc) { ... } }` 合成状态机外骨骼，导致 `uam`（Mesa Nouveau 编译器）无法跨基本块释放生命周期不重叠的临时变量，大量主材质与后处理掉入 `>64 GPR` 低占用悬崖。
   - 在 `fh1_spv_to_glsl.cpp` 中识别**无后向边（Acyclic）**的单入口状态机并直接线性展平为结构化顺序 `if` 块，配合将 `PWLGammaToLinear` 代数化简窗口从 `32` 深化至 `96`，直接把全语料库 `>64 GPR` 重型着色器数量**猛砍 57%–94%**！代表战绩：`car_paint_uber` 从 **`73 → 56 GPR`**（跨越 64-GPR 占用悬崖），`HDR_4x4_RMS` 从 **`68 → 21 GPR`（`-84%` SASS 指令）**，`FinalComposite` 缩减 **`-61% / -64%` SASS**。
2. **重要反转纠偏：从“全局禁用 `TiledCache`”进化为“按通道智能选择性 `TiledCache`”（Pass 37）**：
   - 早期 Pass 28–29 发现“全局开启 Maxwell 硬件 `TiledCache (128×64)` 净亏 `+2.0–3.5 ms`”，根因并非 Tegra X1 的 Tile 缓存在主场景无效，而是**阴影深度 Pass 与单四边形全屏后处理 Pass 被迫每帧触发 22–26 次高昂的 `Enable/Flush/Disable` 往返**！
   - Pass 37 改为 **Smart Selective `TiledCache`**：**仅在绑定主 3D `1280×720` Color+Depth 目标以及多 Draw UI 合成通道时开启 `TiledCache`**，而在全部阴影级联与单 Quad 后处理通道保持关闭（**0 次无效 Flush**），立刻把原本的负优化反转为稳定的正向带宽与填充收益！同时叠加 **30 Hz 隔帧复用自动曝光亮度金字塔**、**30 Hz 隔帧更新车内后视镜**，以及**彻底跳过无人采样的死 `1280×720` Depth Resolve（立省 `-3.68 MB/帧`）**。
3. **动态顶点环全量硬件 `CRC32C` 取代漏检的 5 点抽样（Pass 34）**：
   - 早期为省 CPU 对动态 VB 环做“首/尾/3 中点共 `160 B` 抽样哈希”，结果 Scaleform 小地图 `48 KiB` 顶点环恰好只改写中间未抽样字节，引发小地图冻帧陈旧数据！
   - 修复：对 `<= 256 KiB` 的动态缓冲改用 **64 字节展开的 ARMv8 硬件 `CRC32C` 指令（`__crc32cd`）全量扫描**，并加 `mutated` 永久黑名单（一旦某块缓冲在生命周期内发生过原地覆写，立即退出跨帧复用直走流式上传），兼顾零漏检与微秒级开销。
4. **Xenos 24-bit 图元重启码 `0x00FFFFFF → 0xFFFFFFFF` 归一化（Pass 34）**：
   - Xbox 360 Xenos 硬件在 32-bit Index Buffer 中使用 24 位全 1（**`0x00FFFFFF`**）作为条带图元重启（Primitive Restart）哨兵，而 Maxwell `deko3d` 在 `DkIdxFormat_Uint32` 下只认 **`0xFFFFFFFF`**，未转换时会把 `0x00FFFFFF` 当成第 16,777,215 号越界顶点，拉出贯穿全屏的“车轮折纸风车尖刺”！在 `StageIndexBuffer` 上传路径用 NEON 向量比较将 `0x00FFFFFF` 统一替换为 `0xFFFFFFFF` 即彻底根除。


---

<a id="chapter-11"></a>

## 第 11 章：11 · 场景裁剪、差异化次级 LOD、阴影反射与画质预设工程手册

## 场景裁剪、LOD、阴影、反射、FSR/DRS 与画质预设工程手册

当 CPU 提交与底层 Shader 管线已经理顺后，想在掌机 720p（3.2–3.5 GiB 可用 RAM、25.6 GB/s 带宽）上同时保住 **帧率与画质**，必须靠 **系统性的场景裁剪、远景 LOD、阴影/反射分级、DRS 动态分辨率滞后控制、以及经实机标定的多档画质预设**。

> **黄金法则（别只降世界分辨率！）**：`AC-SWITCH` 实测证明——如果离屏阴影（两张 `2048²`）、反射立方体（`512²` × 6 面）和 MSAA 后台缓冲仍然保持原尺寸，**就算把主视口降到 360p 帧率也几乎救不回来**。必须同步缩减离屏目标、反射频率、次级通道 LOD 与无效投射阴影的植被。

---

### 一、`AC-SWITCH` 渲染预算、DRS、阴影与反射优化体系

#### 1.1 FSR / DRS 动态分辨率滞后与 E 轮后台目标瘦身
- **DRS 滞后门限（防呼吸闪烁）**：采用 **`8 / 90` 帧计数窗口**（快降慢升，防止分辨率每帧抽搐）配合 **`15.83 ms / 25.0 ms` 目标帧时间门限**，确保 60/30 FPS 档位平滑切换。
- **E 轮捕获目标降尺寸（E-round Capture Downsizing）**：按当前画质预设的实际容量分配后台渲染目标与捕获缓冲，而非一律按最高档开满，单这一项直接释放 **`−66.75 MiB` GPU 显存**。
- **`compact_live_scene`**：剔除不活跃或零贡献的实时场景条目，减少每帧遍历与裁剪成本。
- **HUD 原生分辨率分离**：无论世界渲染分辨率动态降到多少，HUD/字幕/UI 始终锁死在原生 `1280×720` 输出，保证文字锐利不糊。

#### 1.2 裁剪缓存、植被与反射优化矩阵

| 优化项 | 核心机制 | 实测收益（精确数据） |
| --- | --- | --- |
| **`IdentityBoundsCache`** | 缓存单位矩阵/静态物体的包围盒变换结果 | 准备阶段（prep）**−28.18%**，总帧耗时 **−17.15%** |
| **远景时间缓存（Far Temporal Cache）** | 对视角变化缓慢的远景静态对象跨帧复用结果 | 显著降低大视野赛道（如北环、首都高）远景重算 |
| **ACSI v3 草丛裁剪** | 恢复原作者“草丛不投射阴影”原始标志（如 Spa 拿回 191 块草丛源节点证据） | 草丛开销下降 **44.17%**（远比瞎删同网格重复三角管用） |
| **Siming 半密度草丛** | 仅对掌机/性能档降低远景重复草片密度，保留近景与路缘 | 植被负载 **−49.4%** |
| **6 面反射 + Face-0 排序 + 1..5 复用** | 立方体贴图 6 个面只对 Face-0 执行一次可见性排序，其余 1..5 面直接复用/错峰刷新 | 大幅砍掉环境反射的 CPU 排序与 GPU 重绘 |
| **3 次间接排序合并（3 Indirect Sorts）** | 精简与合并多余的间接绘制排序阶段 | 开销下降 **−11.23%** |
| **SRP 3 级视距（首都高）** | 远/中/近三级粗细网格流送（**保留 V46 粗中景，否决更高面数的 V50 中景**） | 稳定大都市高架场景内存与三角形吞吐 |
| **20B 距离裁剪** | 车辆/装饰物分级裁剪阈值 **`420 m / 240 m`** | 抑制远景无意义绘制提交 |

> **关键负例**：**绝对不要每帧重建阴影空间分组！** `AC-SWITCH` 曾试验每帧动态重建阴影空间组，结果 CPU 重建成本完全抵消了裁剪省下的 GPU 收益。同时，**“删同网格重复三角形”**在实测样本里收益微乎其微，远不如直接跳过不可见的阴影投射和远景 LOD。

---

### 二、`FH1_SWITCH` 原生场景裁剪与 4 档 Switch 画质预设

#### 2.1 生产源码模板：`fh1_switch_scene_cull.cpp`（主视角与次级反射差异化 LOD）

在 Forza Horizon 1 中，每帧渲染遍历（`sub_824400B0` / v4 `sub_824701B8`）不仅服务主相机（`pass 9`），还同时服务 **阴影级联（`0–5`）、光照通道（`6–8`）与反射/后视镜通道（`11` 等）**。原版把这些次级通道当成和主相机一样精细来选 LOD！

`FH1_SWITCH/projects/switch-platform/src/fh1_switch_scene_cull.cpp` 的 Switch Pass 31 改进非常犀利：**保持主 720p 相机（pass 9）锐利不变，只对次级反射/光照/后视镜通道（pass 6, 7, 8, 11）额外叠加 `secondary_lod_scale=2.5` 与保守屏幕立体角剔除 `small_cull_px`**。

以下为 verbatim 生产代码：

```cpp
REXCVAR_DEFINE_DOUBLE(pinyon_shift_lod_distance_scale, 1.0, "Pinyon Shift",
                      "With native scene culling: scale the distances the game picks model "
                      "LODs by, and the procedural models' (vegetation, crowds, props) far "
                      "limits. Above 1, coarser meshes come in sooner and items without a "
                      "mesh for their distance stop drawing sooner: fewer draws and vertices")
    .range(0.25, 8.0)
    .lifecycle(rex::cvar::Lifecycle::kHotReload);

REXCVAR_DEFINE_DOUBLE(pinyon_shift_switch_secondary_lod_scale, 2.5, "Pinyon Shift",
                      "Switch Pass 31: extra LOD distance multiplier applied ONLY to secondary "
                      "mirror/cubemap/light passes (6, 7, 8, 11) so main 720p camera (pass 9) "
                      "stays sharp while tiny distant secondary draws are culled earlier")
    .range(1.0, 8.0)
    .lifecycle(rex::cvar::Lifecycle::kHotReload);

REXCVAR_DEFINE_DOUBLE(pinyon_shift_switch_small_cull_px, 0.0, "Pinyon Shift",
                      "Switch Pass 31: conservative screen-space solid-angle cull threshold in "
                      "720p pixels for distant (>22m) non-critical props/foliage (0 = off; "
                      "e.g. 34.0 culls distant props smaller than ~34 px without touching cars, "
                      "roads, terrain, sky, or anything within 22m)")
    .range(0.0, 40.0)
    .lifecycle(rex::cvar::Lifecycle::kHotReload);

// The squared LOD distance scale (Switch Pass 31: secondary mirror/reflection
// passes 6, 7, 8, 11 apply an additional multiplier while main 720p pass 9 uses
// the exact configured lod_distance_scale).
float PassLodScale2(int32_t pass) {
  float scale = float(REXCVAR_GET(pinyon_shift_lod_distance_scale));
  if (pass == 6 || pass == 7 || pass == 8 || pass == 11) {
    scale *= float(REXCVAR_GET(pinyon_shift_switch_secondary_lod_scale));
  }
  return scale * scale;
}

// Conservative screen-space solid-angle threshold (r^2 / d^2) for distant small props.
// On 1280x720 (~55 deg vertical FOV), projected diameter px ~= 1380 * (r / d).
bool SmallDistantBoxCulled(V3 lo, V3 hi, V3 cam, int32_t pass, float px, float sec_scale) {
  if (!(px > 0.0f)) return false;
  const bool is_secondary = (pass == 6 || pass == 7 || pass == 8 || pass == 11);
  if (is_secondary) {
    px *= sec_scale;
  }
  const V3 q = {std::fmax(lo.x, std::fmin(hi.x, cam.x)),
                std::fmax(lo.y, std::fmin(hi.y, cam.y)),
                std::fmax(lo.z, std::fmin(hi.z, cam.z))};
  const V3 d = q - cam;
  const float d2 = Dot(d, d);
  // Never cull anything near the camera (within 22m main / 8m secondary).
  const float min_d2 = is_secondary ? 64.0f : 484.0f;
  if (!(d2 > min_d2)) return false;
  const V3 h = {(hi.x - lo.x) * 0.5f, (hi.y - lo.y) * 0.5f, (hi.z - lo.z) * 0.5f};
  const float r2 = Dot(h, h);
  const float min_ratio = px * (1.0f / 1380.0f);
  return r2 < (min_ratio * min_ratio) * d2;
}
```

**工程亮点**：
- 使用**平方距离 `d2` 与半径平方 `r2`** 进行比较，整个剔除热路径**零 `sqrtf()`**！
- 先将包围盒 clamp 到相机最近点 `q`（`fmax(lo, fmin(hi, cam))`），防止超大包围盒因中心点很远而被误剔除。
- 近距离硬保护（主视角 **22 m** / `484.0f` 内绝不剔除，次级视角 **8 m** / `64.0f` 内绝不剔除），确保近景物体、车辆、路面、地形、天空绝对零闪烁。

#### 2.2 `FH1_SWITCH` 4 档运行期预设与热键体系

所有预设统一支持 **`L + R + DPad`** 组合键在游戏运行期实时切换（无需重启！），且固化了已证实无白闪、最优吞吐的硬接线 CVar（`deko3d_direct_ubo=0`、`gpu_record_thread=0`、`d3d_slice=0`、`tiled_cache=0`、`kFramesInFlight=2`、`kNumSwapchainBuffers=4`）：

| 预设档位 | 分辨率策略 | `lod_distance_scale` | `secondary_lod_scale` | `small_cull_px` | 音频/贴图与适用场景 |
| --- | --- | --- | --- | --- | --- |
| **Quality / Native 720p** | 原生 `1280×720` | `1.0` | `2.0–2.5` | `0.0`（关） | 全画质基准、截图对比与底座模式 |
| **Balanced 720p** | 原生 `1280×720` | `1.2–1.5` | `2.5` | 适度开启 | 日常掌机兼顾清晰度与稳定帧率 |
| **Performance 720p** | 原生 `1280×720` + 严格Mip保护 | 较高 LOD 提前 | `2.5–3.5` | 较高剔除阈值 | `audio_update_interval=3`（≥15 Hz），主攻 48–60 FPS |
| **60fps_540p（可选）** | `scene_size=960×540` + **`skip_opening_movies=1`** | 积极 LOD 提前 | `2.5–4.0` | 最高不超过 `40.0`（典型 `~34.0`） | 仅在跳过开场 Bink/WMV 过场时启用（避开 0.75× 坐标裁剪 Bug！） |

> **贴图上限 Mip-0 保护铁律**：启用掌机 `max_tex_size=512` 省显存前，**必须同时校验 `mip_filter != kBaseMap && mip_page != base_page && mip_min_level == 0`**（Pass 24 曾回退、Pass 31 加固），否则会把 HUD 与赛道护栏直接破坏成 **4 块彩虹雪花与斑马条纹**！

---

### 三、`DIRT2` 9 份 EGO XML VFS 覆盖与 Wave 1–5 实测演进

Codemasters EGO 引擎的一大优势是大量画质、物理粒子、观众、布料、树木与阴影参数外置在 XML 配置中。`DIRT2` 在 `platform/switch/switch_platform.cpp` 中通过 **VFS 内存覆盖（完全不修改用户原始游戏文件！）** 精确重写了 **9 份 EGO XML 配置**：

| 序号 | 覆盖配置类别 / 文件职责 | 典型 Switch 优化方向 |
| --- | --- | --- |
| 1 | `hardware_settings_config.xml` | 锁定掌机分辨率、关闭高成本 MSAA、调节各向异性与后处理档位 |
| 2 | `graphics_config.xml` | 管控全局纹理流送与渲染管线总开关 |
| 3 | `shadows`（阴影级联配置） | 适度降低远景阴影贴图分辨率与级联更新压力，保留车底与近景接触影 |
| 4 | `reflections`（车辆/水面反射） | 降低立方体反射图更新率与分辨率（动态赛车高速行驶中人眼最不敏感的带宽黑洞） |
| 5 | `particles`（沙尘/泥浆/水花粒子） | 压减过量 alpha overdraw（实测 **粒子 VB −68%**！） |
| 6 | `cloth`（旗帜/条幅布料模拟） | 减少赛道边不可见旗帜的 CPU 物理迭代 |
| 7 | `crowd`（观众席人数与 LOD） | 大幅削减远景观众绘制批次 |
| 8 | `postprocess`（泛光/景深/模糊） | 关闭高带宽多遍模糊，保留核心色调映射与对比度 |
| 9 | `trees`（植被距离与剔除） | 提前树木公告牌切换距离，降低森林赛道（如马来西亚）过度绘制 |

##### Battersea 8 车赛道 Wave 1–5 联合战果
- **基线**：`14.99–15.61 FPS`（`draws ≈ 848`）
- **Waves 1–3**：`30.93–31.67 FPS`（Smart-TSO + Pure SSA + 早期原生 hooks + 基础 XML 覆盖）
- **Waves 4–5**：**`45.5 avg / 54.9 peak FPS`**（**Draws `848 → 405–593` [−44%]**、常量提交 **−65%**、粒子 VB **−68%**、`shadow_write.h` WC 拷贝 **−92.2%**、Wave 4 零锁 `to_host()` + Top-95 ThinLTO）

---

### 四、`RealRacing3-switch` RC4 加密 Plist 调优与 `CAR_LOD_MAPPING` 反转陷阱

`RealRacing3-switch` 的画质系统由 **RC4 加密的 133 步 plist 配置文件** 驱动，移植过程中既通过它解锁了极高画质（`Switch Ultra` vs `ULTRA+`），也踩到了一个极隐蔽的 **LOD 数组反转 Bug**：

1. **RC4 133 步 plist 双档配置**：
   - **`Switch Ultra`**：面向常规掌机/平衡续航，开启 FXAA、16× AF、高质量纹理与精调阴影/反射。
   - **`ULTRA+`**：叠加完整 SSAO + SSR + Bloom + FP16 CAS，供超频/底座玩家享受极致画面。
2. **`CAR_LOD_MAPPING` 反转陷阱 + 保险杠视角 `>=6` 下限保护**：
   - 游戏内部的 `CAR_LOD_MAPPING` 索引方向与直觉相反——误改低档值反而可能把近景车模切成粗模或破坏车内视角！
   - 必须修复反转映射，并在 **保险杠/车头视角（bumper-cam）强制加 `>=6` 下限保护**，避免玩家自己的引擎盖或前翼子板突然消失或破面。
3. **`USE_PAUSE_BLUR=true` 与零比赛开销景深（DoF）**：
   - 暂停菜单模糊仅在暂停瞬间触发（不影响 60 FPS 竞速帧时间），而景深限制为非竞速镜头生效，做到 **比赛期间零额外 GPU 开销**。
4. **64-bit `g_packedLive` 状态打包**：将活跃对象渲染/剔除状态位压缩进单个 64-bit 整型字段，把逐对象判定变成单周期位掩码操作。


---

### 补充专题：画质—帧率平衡设计哲学与“零闪烁”预设标定流程

把一款 PC 或主机 3A/赛车游戏调校到 Switch 720p 流畅且耐看，靠的不是“把所有选项一刀切调最低（糊成马赛克）”，而是**按人眼敏感度与 Tegra X1 带宽代价重新排序渲染预算**。以下是本工作区四个成功标定多档预设的项目（`AC-SWITCH`、`FH1_SWITCH`、`DIRT2`、`RealRacing3-switch`）共同总结出的**性价比排序表**：

#### 一、Switch 720p 渲染减负“性价比金字塔”（从最该先砍到最后才碰）

| 优先级 | 调整项 | 视觉损失 | GPU / 带宽收益 | 实战依据 |
| --- | --- | --- | --- | --- |
| **P0（几乎零损失，必做！）** | 跳过零速度动态模糊 / 死 Bloom / 无用后处理 pass | **0%** | 极高（省 **85–90 MB/帧**） | `FH1` Pass 25/29/32 |
| **P0（几乎零损失，必做！）** | 0% 锐化直通 `EASU_DIRECT` + 1× AA 跳过 MSAA resolve | 极低 | 高 | `AC-SWITCH` GFX-05 |
| **P0（几乎零损失，必做！）** | 仅对次级反射/后视镜/光照通道加大 `secondary_lod_scale=2.5` | 主画面 **0%** | 高 | `FH1` Pass 31 `scene_cull` |
| **P0（几乎零损失，必做！）** | 恢复草丛/碎屑“不投射阴影”标志 + 远景树木公告牌提前切换 | 极低 | 极高（草丛 **−44%–49%**） | `AC-SWITCH` ACSI v3 / `DIRT2` |
| **P1（肉眼几乎无感，强推）** | `RGBA16_Float` 换 `RG11B10_Float`；立方体反射 Face-0 排序 + 1..5 复用/降频 | 低 | 极高（**2× ROP**） | `FH1` Pass 31 / `AC-SWITCH` |
| **P1（肉眼几乎无感，强推）** | 压减远景观众席/布料物理/过量沙尘 alpha 粒子 overdraw | 低 | 高（粒子 VB **−68%**） | `DIRT2` 9 份 EGO XML |
| **P2（平衡档可选）** | DRS 动态分辨率（带 `8/90` 滞后保护）+ **保持 HUD 原生 720p** | 中等 | 显著（前提是同步缩离屏目标！） | `AC-SWITCH` |
| **P3（最后手段，慎用）** | 全局强制降主视口至 `540p`（注意过场动画坐标失配！） | 明显变糊 | 仅在真像素填充瓶颈下有效 | `FH1` Pass 16 / `DIRT2` 证伪 |
| **永不牺牲（画质灵魂！）** | **`16×` 各向异性过滤**（赛道/地面低视角清晰度）与 **近距离车辆/道路几何（<22 m）** | 砍掉极其廉价感 | 在 Maxwell 上省不了多少 | `RR3` / `FH1` Pass 31 |

#### 二、构建“可实时切换且零副作用”的预设系统规范

1. **预设间绝不触发长达几十秒的着色器重编**：借鉴 `RealRacing3-switch` q27 的教训（切整个 `xtralto` 档触发 42 s+ 着色器重编卡死，改单项 `AA_LEVEL=4` 瞬间生效！）。把运行期热切参数限制在**分辨率缩放、LOD 缩放系数、剔除阈值、音频降频间隔、后处理开关**等无需重构管线的变量上。
2. **明确分离“底座 / 掌机”与“标准频 / 超频”**：每一档预设的文档说明里必须写清**对应的实测 GPU/CPU 频率、平均 FPS、1% Low、以及真实画面分辨率**（如 `AC-SWITCH` 15 车 Spa TV1：`17.50 / 28.32 / 17.93 FPS`）。绝不把“超频 768 MHz 跑出来的帧率”悄悄标成默认掌机成绩。
3. **注意过场视频与 UI 的坐标系保护**：如果某档位把 3D `scene_size` 缩小到 `960×540`，必须验证 **2D Bink/WMV 过场视频、暂停菜单、以及触控热区**是否仍按 `1280×720` 正确映射！否则就会重现 `FH1` Pass 16 的 `1.333×` 放大裁剪与 L 形残影边界。
4. **给远景剔除加上“滞后/近距保护”防闪跳（Pop-in）**：`FH1` `SmallDistantBoxCulled` 严格锁定主视角 `22 m`（次级 `8 m`）内绝不剔除，并只使用包围盒最近点投影；`AC-SWITCH` DRS 采用 `8/90` 非对称快降慢升窗口。所有裁剪优化在静止截图外，**必须加测高速动态行驶回放**，确保没有烦人的边缘闪烁与物体突现。


---

### 补充专题：四大项目完整画质—性能参数矩阵对照速查

本节将 `AC-SWITCH`、`FH1_SWITCH`、`DIRT2`、`RealRacing3-switch` 四个项目实测标定的关键画质旋钮与安全边界并排汇总，方便在新游戏中设计“性能 / 平衡 / 画质 / 底座”四档菜单时直接参考取值区间。

| 控制维度 | `AC-SWITCH` | `FH1_SWITCH` | `DIRT2` | `RealRacing3-switch` |
| --- | --- | --- | --- | --- |
| **默认掌机目标** | 720p（HUD 原生，世界走 DRS） | 原生 `1280×720`（避开 540p 过场裁剪） | 动态xml控制 + Switch 2 高频 | `Switch Ultra`（掌机）/ `ULTRA+`（超频/底座） |
| **HDR / 色彩格式** | 线性→直出 720p Tonemap（防二次） | `RG11B10_Float`（2× ROP）；LDR `RGB10A2` 关压缩 | 同步自动曝光（禁默认异步防闪烁） | 1,082 shader 注入 + FP16 CAS |
| **抗锯齿策略** | 1× AA（省 MSAA resolve）；照片模式独立高档 | FXAA 快速路径 | XML 关高成本 MSAA | FXAA（通过 `AA_LEVEL=4` 单项开启，绝不切 `xtralto`） |
| **上采样 / 锐化** | FSR 1.0；0% 锐化走 `EASU_DIRECT` 跳过 RCAS | `540p` 仅作可选 `60fps_540p`（强配 `skip_opening_movies=1`） | 仅 GPU 瓶颈时考虑降分 | FP16 CAS 清晰度增强 |
| **各向异性过滤** | 依预设保留清晰路面 | 依预设保留 | 依 XML 保留 | **`16×` AF**（低视角沥青高性价比灵魂！） |
| **阴影策略** | 草丛恢复不投影（Spa 191 块）；禁每帧重建分组 | `fh1_shadow_mask`；保留近景阴影 | `shadows` XML 降远景分辨率 | 精调阴影参数 |
| **反射策略** | 6 面立方体仅 Face-0 排序 + 1..5 复用 | 次级通道 `6/7/8/11` 额外 `secondary_lod_scale=2.5` | `reflections` XML 降更新率 | `ULTRA+` 开 SSR，平衡档按需收紧 |
| **LOD / 剔除阈值** | `20B`：`420 m / 240 m`；SRP 保留 V46 | `small_cull_px`（≤40.0，典型 34.0；主 22m / 次 8m 保护） | `trees`/`crowd`/`cloth` XML | 修正反转 `CAR_LOD_MAPPING`；保险杠 `>=6` 下限 |
| **运行期热切** | 菜单切换 | **`L + R + DPad` 实时热切** | XML VFS 覆盖（启动读取） | RC4 plist + 避免重编着色器 |
| **暂停/非竞速特效** | 照片模式独立预算（自由相机+隐藏 UI） | 跳过开场视频开关 | — | **`USE_PAUSE_BLUR=true`** + 零比赛开销 DoF |

> **跨项目设计共识**：不要把“画质选项”做成只有开发者自己看得懂的 40 个裸布尔开关！面向普通玩家提供 **3–4 档经过实机标定、无闪烁、写明真实预期帧率与画质取舍的预设**，把底层实验性 CVar 锁进高级/调试配置即可。


---

<a id="chapter-12"></a>

## 第 12 章：12 · 3.2 GiB 内存池、SD I/O、启动首帧、NRO 与 RomFS/NCA LZ4 瘦身手册

## 内存池、SD I/O、启动首帧、NRO 与 RomFS 瘦身优化手册

零售版 Nintendo Switch 给普通应用留下的可用物理内存约 **3.2–3.5 GiB**（若误开自动录像或运行在 Applet 模式则会大幅缩水），而 MicroSD 卡随机小文件读取延迟在 `sdmc:`（Horizon `fsp-srv` IPC）下更是灾难级瓶颈。本手册汇总 各移植工作区 全部 **8 大项目** 在 **内存池（Arena）、栈空间回收、SD I/O 缓存与异步日志、冷启动/首帧加速、以及 NRO/RomFS 体积瘦身** 上的实战配方与实测数字。

---

### 一、8 大项目内存预算与 Arena 工程全景表

| 项目 | 内存瓶颈与事故 | 最终工程方案 | 实测收益 |
| --- | --- | --- | --- |
| **`AC-SWITCH`** | `DATA-01` Laguna Seca 加载停在 `2048/3710` 块闪退（一块网格一个 `DkMemBlock`）；E 轮后台缓冲超配 | 不可变赛道块统一装入共享 **`ImmutableMeshArena`**；纹理改用跨度复用 **`TextureArenaSpans`**；保留 **96 MiB 堆安全余量** | 完成全部 `3710` 块加载；E 轮目标瘦身 **−66.75 MiB** |
| **`DIRT2`（Switch 1 & 2）** | 宿主线程默认栈巨大白吃数百 MiB；Switch 1 `svcMapMemory` 2 MiB 对齐空洞翻倍堆耗；Switch 2 `>64 KiB` 对齐绕过 `mimalloc` 返回 `nullptr`（明明剩 8.5 GiB！） | 缩减宿主线程栈（**`64 → 8 MiB`** / **`16 → 2 MiB`**）；对齐严守 `<=64 KiB`（Switch 2）与避免盲目 2 MiB `memalign` | **直接省下 `−430 MiB` 宿主栈内存！** 彻底消除虚假 OOM |
| **`FH1_SWITCH`** | `0xCE01` 代码别名分配失败；3 帧在途浪费显存 | **`16 MiB CodeAliasSlabPool`** + **`1 MiB` tile** 池化；`kFramesInFlight` 回归 **`2`** | 彻底修复 `0xCE01`；省下 **12 MiB** 额外帧缓冲 RAM |
| **`WANGAN_SWITCH_STARTER`** | 单一总池混用导致频繁 `ENOMEM`（19 次） | **v7 内存预算分离**（代码/JIT `112 MiB arena[0]`、纹理、音频、通用堆硬隔离） | **`ENOMEM` 从 `19 → 0`！** |
| **`LaTale-Switch`** | 2D 大地图全量 PNG 解码暴涨峰值内存（room 920 高达 `16.68M` 像素）；切换地图残留旧贴图 | **`32×32` 紧凑 PNG 流送** + `bgsolid` 纯色背景快路径 + **Wave 24 `64 MB` 硬上限与立即驱逐** | room 920 **`16.68M → 3.51M`**；解码峰值仅 **`1.11 MiB`！** |
| **`RealRacing3-switch`** | 启动阶段反复解析大索引与散文件拖慢 120 s；线程栈虚高 | **Pinned 4.2 MB** 常驻核心区；精简调用栈与局部数组 | 关键启动期 **`120 s → 10 ms`**；栈帧 **`8,272 → 2,640 B`** |
| **`ani-switch`** | 高码率 HLS 分片缓存失控与 OOM | 严格限制 **`24 MiB / 6 MiB`** 无缝 HLS 双级缓冲；最多 **2,000 个分片 / 24 MiB** | 长时间连播零 OOM、切集无卡顿 |
| **`ac-android`（跨平台警示）** | 以为磁盘 DDS 很小就够用 | 实测解码为全量 RGBA8 后 Abarth+Magione 达 **`526 MB`**（远超 `192 MB` 早期预算！） | 逼迫工程优先引入压缩纹理与按需流送 |

> **跨项目铁律**：
> 1. **绝不要按“磁盘文件大小”估算 GPU 驻留**！DDS/PNG/ZIP 解压展开后往往暴涨 3–8 倍，必须分别统计 CPU 解析峰值、GPU 实际驻留、暂存上传（staging）和重复纹理。
> 2. **不要为每一块网格、每一张小图单独申请一个 `DkMemBlock`**（Horizon `nvdrv` 句柄与映射粒度有硬上限且极其昂贵），必须使用共享 Arena + 空闲块管理。
> 3. **小心 `align > 64 KiB`**！在 `mimalloc` 等现代分配器中，超 64 KiB 对齐会直接旁路预管理 Arena 导致明明有几 GiB 空闲却返回 `nullptr`。

---

### 二、SD 卡（`sdmc:`）I/O、缓存、异步日志与合并刷盘优化

Switch 的 `sdmc:` 每次 `open` / `stat` / `write` 都要穿过 `fsp-srv` IPC，一次同步小文件 `stat` 或 `fflush(log)` 在热路径上可以拖慢数毫秒到数十毫秒。

| 项目 | 痛点 | 生产方案 | 实测收益（精确数据） |
| --- | --- | --- | --- |
| **`AC-SWITCH` (`ACRP`)** | 启动日志出现 **17,664 个** 包内小文件，SD 拷贝极慢、打开极慢 | 打包为 **`small_resources.acrp`**（定长头 + 索引，单条目上限 64 KiB，开局绝不整包解压，**松散覆盖优先**，存档/MOD 放外部） | 小文件读取/部署显著加速，**`ACRP` 体积/IO 开销 −74.04%** |
| **`AC-SWITCH` 异步日志** | 同步写 SD 日志卡顿主渲染线程 | 独立日志环形缓冲 + 后台写盘线程 | 日志热路径阻塞 **`27.1 ms → 0.013 ms`**（**2,084× 提升！**） |
| **`RealRacing3-switch` 3 级 Stat 缓存** | VFS 每帧成百上千次 `stat()` 查文件是否存在 | 实现 3 级内存缓存（槽位 **`1024 / 16384 / 8192`**）拦截重复存在性查询 | 几乎彻底消除运行期冗余 `stat` IPC |
| **`RealRacing3-switch` 日志静默** | 调试期打印 **44,386 行**日志直接拖死帧率 | 生产构建默认关闭高频运行日志 | **`44,386 → 0` 行**，帧耗时 **`41.87 → 7.14 ms`（5.86×！）** |
| **`LaTale-Switch` 合并刷盘与异步存档** | 频繁小块写入与同步存档停顿 | **45-tick 合并刷盘（coalesced flush）** + 异步存档线程（先写临时文件验证后原子替换） | 存档阻塞 **`53.1 ms → 0.007 ms`** |
| **`ani-switch` 异步 Stdout 泵** | 标准输出同步刷写卡死 UI/播放器 | **256 槽异步 stdout 环形泵** | 彻底消除日志 I/O 导致的掉帧与音画不同步 |
| **`DIRT2` 禁磁盘 Shader 缓存** | Switch 1 上 `DXVK_SHADER_CACHE_PATH` / Mesa 磁盘缓存与 `rt::log` 抢 `fsFileWrite` 导致启动卡死 + 断电撕裂 LUT 报 `std::bad_alloc` | 强制 `--no-disk-shader-cache` 并为 LUT 解析加边界保护补丁 `0002` | 消灭启动死锁与异常崩盘 |

> **SD 卡安全红线**：如果一个游戏必须用磁盘缓存，**绝不能和日志线程并发狂写 `sdmc:`**，且必须在强制断电/强退后具备损坏检测与静默丢弃重建能力（参考 `DIRT2` `1.2B XFB count` 撕裂案例）。

---

### 三、冷启动与“可见首帧”加速工程

很多移植项目被用户吐槽“点图标黑屏好几秒像卡死了”，根因几乎都不是运行慢，而是 **重资产同步初始化挡在了第一张可见画面之前**（见 `AC-SWITCH` `BOOT-04` 与 `BOOT-05`）：

1. **五段独立计时**：必须分别打点记录 `HOME 点击 → 应用入口 → 首次 GPU 提交 → 首张可见画面 → 主菜单可操作`（注意：CPU 已结束录帧不代表 GPU 已把首帧画出来，需等相应 fence 并另行录像验证！）。
2. **轻量鸣谢/标题先行**：不要在画第一张鸣谢图/Logo 之前初始化完整 HUD、太阳阴影与反射立方体！先用零成本 2D 绘制亮出“正在准备”或鸣谢界面，再在明确的加载画面后分步加载重资源。
3. **拆解隐形首启阻塞**：`AC-SWITCH` 曾发现首启跑分推荐在菜单显示前同步扫描整条测试赛道 `ACSD`（约 **144 MB**），导致缩略图已装完却仍像卡死。所有大文件校验必须改为**有进度条、可取消的分块异步工作**，分别记录读盘、哈希与退出阶段。
4. **冷热双存档验证**：发包时必须同时测一次**干净 SD 数据冷启**和一次**旧版升级存档冷启**。

---

### 四、NRO 与 RomFS 体积瘦身归因与实战

#### 4.1 `FH1_SWITCH` `91.34 MiB` NRO 瘦身归因分析（`projects/nro-slimming/PLAN.md`）

在优化 NRO 体积前，**必须先用 `aarch64-none-elf-size -A` 对全部目标文件做精确归因，绝不凭感觉删代码**：

- 基线数据（455 个 `.o` 文件）：NRO **`95,776,824 B`（`91.34 MiB`）**，ELF `101.3 MB`。
  - `.text` = `110.9 MB`（`obj-aarch64`: 97.2 MB / 235 TU；`sdk-obj`: 13.8 MB / 220 TU）→ 链接 GC 后 ELF `.text` = **`71.9 MB`**。
  - `.data` = `6.6 MB` — 其中 **`pinyon_shift_init.o` 单文件独占 `6,712,416 B`（`6.40 MB`）**，全装的是 `PPCFuncMappings[]`（`419,525 × 16 B`）！
  - `.rodata` = `3.6 MB`（最大单 TU `graphics_register_file.o` 仅 122 KB，无大目标）。
  - **`.rela.dyn` = `10.5 MB`** — **99% 是指向 `PPCFuncMappings[i].host` 的 `R_AARCH64_RELATIVE` 重定位条目**（`419,525 × 24 B ≈ 10 MB`），全被嵌进了 NRO！
- **Phase B 外置化方案（立省 `~14–16 MB` NRO！）**：
  - 将 16 B `{guest_addr, host_ptr}` + 24 B `.rela.dyn`（合计 **16.4 MB**）替换为外部 `sdmc:/switch/fh1/ppc_func_mappings.bin` + 紧凑 `uint16_t` ordinal 表（`839 KB + 3.4 MB` `.rodata` 指针表 = `4.2 MB`，**零重定位**）。
- **经典反面教材（白干活）**：删掉看起来高达 **12.4 MB `.text`** 的死文件 `pinyon_shift_register.o`，ELF 确实从 `101.3 → 92.2 MB`，但 **最终 NRO 字节数纹丝不动（`95,776,824 B`，0 B 收益！）** —— 因为 `elf2nro`/链接器 GC 早就把它剔除了。

#### 4.2 `ani-switch` 瘦身双刀（RomFS `−16–32 MB` & NRO `−819 KB`）
1. **复用系统共享 CJK 字体（`plGetSharedFontByType`）**：放弃把十几到三十几 MB 的思源黑体 TTF 塞进 RomFS，直接映射 Switch 系统内置中文字库，**立省 `16–32 MB` RomFS**（最终相关字库支撑开销仅 `32.5 KB`）！
2. **SQLite → 轻量 JSON 持久化**：对于本地收藏、历史记录、番剧源配置等千条级以下数据，移除重型 `libsqlite3` 改用轻量 JSON，**单 NRO 立省 `−819 KB`**，并减少交叉编译负担。

#### 4.3 `DIRT2` / `AC-SWITCH` 瘦身与迁移纪律
- **大包迁盘校验**：历史 `AC-SWITCH` 将 `24E` / `13G` / `G→23C` 迁往 F 盘时，先校验单个大 ZIP 的源/目标 SHA-256 并保留恢复路径，再删 E 盘原件；判断老目录能否删除按**构建缓存、脚本引用和真实编译进程**决定，绝不光看文件夹名或时间。
- **双轨发行**：源码审阅版与完整数据版彻底分离；`-CleanLoader`（`RR3`）确保仓库与发布包不含原版游戏字节。


---

### 补充专题：内存泄漏排查、SD 卡碎片治理与打包瘦身标准动作

#### 一、新项目内存预算分配模板（以零售 Switch Application `3.2 GiB` 为基准）

在项目进入 M2（能加载首个完整场景）时，**必须立即在文档里写死一份总和不超过 `3.1 GiB` 的硬预算表**（至少保留 `96–128 MiB` 堆安全余量给突发分配、系统弹窗与错误日志），严禁边写边无限吃内存：

| 内存池分区 | 建议职责 | 典型工程实例与红线 |
| --- | --- | --- |
| **可执行镜像 + 静态区** | `.text`/`.rodata`/`.data`/`.bss` | 注意检查重定位节 `.rela.dyn`！（`FH1` `PPCFuncMappings` 单表占 `16.4 MiB`）；超 90 MiB 尽快外置映射表 |
| **客体主内存 / JIT Arena** | 模拟主机 RAM、重编译代码或 Box64 动态块 | `WANGAN` 独立 `112 MiB arena[0]`；Switch 2 `mimalloc` 对齐严禁 `>64 KiB` |
| **线程栈总池** | 主线程、物理、音频、渲染、后台 IO/导入器 | 逐个核验！`DIRT2` 缩栈直接回收 **`−430 MiB`**；解析深层数据工作线程给足 `1 MiB` |
| **GPU 不可变几何 Arena** | 赛道/地图/静态网格共享 `DkMemBlock` | 参考 `AC-SWITCH` `ImmutableMeshArena`，严禁一块网格一个 `DkMemBlock` |
| **GPU 纹理流送池（含硬上限）** | 动态纹理与跨度复用 `TextureArenaSpans` | 参考 `LaTale` Wave 24 `64 MB` 硬上限与切图立即驱逐；绝不按磁盘 DDS 估算！ |
| **渲染目标 / 交换链 / 着色器** | HDR/LDR 目标、深度、阴影、4-buffer 交换链、DKPK | `AC-SWITCH` E 轮降尺寸省 `−66.75 MiB`；`WANGAN` `.dksh` 去重省 `−27.5% VRAM` |
| **音频 / 视频流缓冲** | PCM 环、HLS 分片缓存、预载音库 | `ani-switch` 严格锁定 `24 MiB / 6 MiB`（≤2,000 分片）；`AC-SWITCH` 墙体预载 `48.88 MiB` |
| **安全余量（Guard Margin）** | 防止加载尖峰、切图过渡与 HOS 系统调用 OOM | **至少预留 `96 MiB`** |

#### 二、SD 卡（`sdmc:`）小文件与流送性能治理五步法

1. **先数文件数，再谈拷贝慢**：如果玩家反馈“拷到 SD 卡花了 40 分钟”或“加载界面卡半天”，先用脚本统计总文件数。一旦超过 3,000–5,000 个小文件（如 `AC-SWITCH` 曾经的 `17,664` 个），立即打包为定长索引归档（如 `small_resources.acrp`：单条 ≤64 KiB、不整包解压、松散文件优先覆盖）。
2. **启动日志与调试输出必须异步且可静默**：同步 `fprintf`/`fflush` 是隐藏在所有项目里的隐形帧杀手（`AC-SWITCH` `27.1 → 0.013 ms`、`RR3` `41.87 → 7.14 ms`、`LaTale` 异步存档 `53.1 → 0.007 ms`）。
3. **为 VFS `exists()`/`stat()` 加内存索引**：尤其是跨平台移植引擎或手游重托管，游戏逻辑极易在每帧反复查询成百上千个资源路径是否存在（`RR3` 用 `1024/16384/8192` 三级 stat 缓存彻底根治）。
4. **避免一切运行期无界磁盘缓存**：在 `sdmc:` 上边玩边狂写 shader cache 既伤卡又容易在强制断电时损坏导致下次启动 `std::bad_alloc`（`DIRT2` 教训）。优先采用**离线预编译打包（如 `FH1` `DKPK v2`）**。
5. **切换场景时立即释放临时解码峰值**：如 `LaTale-Switch` 的 `32×32` 紧凑 PNG 流送将解码峰值锁死在 **`1.11 MiB`**，绝不在游戏堆里同时留存“完整解压 RGBA 缓冲 + 最终 GPU 纹理副本”。

#### 三、NRO / RomFS 瘦身核查三板斧

每次怀疑包体太肥时，按以下固定顺序动刀，保证每一分钟都花在刀刃上：
1. **跑 `aarch64-none-elf-size -A` 看节区占比**：先区分是 `.text` 大、`.data` 大、还是 `.rela.dyn` 大（别凭文件大小猜！）。
2. **检查重定位与大静态表**：像 `PPCFuncMappings[]` 这种数十万项的函数指针表，既吃 `.data` 又产生巨量 `R_AARCH64_RELATIVE` 吃 `.rela.dyn`；改成**外部二进制索引 + `uint16_t` 序号 + 零重定位 `.rodata` 表**可以一口气砍掉十几 MB。
3. **清理 RomFS 里的重复大资源与可替代依赖**：① 把十几到几十 MB 的内置 CJK TTF 换成 Switch **系统共享字库**（`ani-switch` 立省 16–32 MB）；② 把轻量配置用到的 `SQLite` 换成 JSON（省 819 KB NRO）；③ 确认构建产物没有误塞调试符号、测试截图、PC 端 DLL 或死资源的冗余副本；④ 每次删完东西**以最终 `.nro`/`.nso` 字节数为准**，不被中间 `.elf` 缩小迷惑！

4. **启用 HOS 12.0.0+ 原生 NCA LZ4 压缩层 + 16K/64K 跨文件块级去重（`hacBrewPackLZ v1.5.7` / `hbptool.exe`）**：
   - 当清理完死资源与重复大表后，若整包 RomFS + DLC 依然高达 `7–38 GiB`，直接在打包流水线末尾接入 **`hbptool.exe convert --separatedlc --minsaving 0 --level 9 --blocksize 65536`**（或 `hacBrewPackLZ.exe compress --separatedlc --verify --level 9`）。
   - 由 Horizon OS 12.0+ 内核 `fssystem` 在运行期实时透明解压（游戏 VFS 代码 **0 改动**、实机与 Ryujinx/Citron **0 帧率损耗**），配合跨文件相同块哈希去重，在四大项目中创下显著瘦身纪录：
     - **`AC-SWITCH`**：`37.75 GiB`（30 赛道 + 190 车，`19,654` 文件）直降至 **`9.32 GiB`（5×NSP，压缩比 `24.68%`，净省 `28.43 GiB` / `75.3%`）**；
     - **`RealRacing3-switch v0.43.7`**：`31.49 GiB` 降至 **`22.03 GiB`（10×NSP，省 `9.46 GiB`）**，其中 AC 改装车 DLC 包体积直接腰斩（**`-49.55%` ~ `-51.14%`**）；
     - **`WANGAN_SWITCH_STARTER v1.4.1`**：跨文件块去重单包白省 **`1.29 GB`**，直接将原本 **5×NSP（`~13.48 GiB`）坍缩为 3×NSP（`9.67 GiB`）**；
     - **`FH1_SWITCH Pass 34–37`**：即便原盘已是高压缩 XMA/DXT 资产，仍通过块去重（`631.1 MB + 74.7 MB`）与 LZ4 将双包从 **`7.171 GiB` 压至 `6.20 GiB`**（省 `~1.00 GiB`）。
   - **两条必守红线**：① 压缩后**严禁用旧版 `hactool` 校验**（必误报损坏），统一改用 `hbptool keptcheck` / `hacBrewPackLZ --verify`；② **Eden v0.2.1 不支持 NCA 压缩层**（实机需 `HOS >= 12.0.0`，模拟器回归用 Ryujinx/Citron，或为 Eden 单独保留未压缩测试包）。


---

<a id="chapter-13"></a>

## 第 13 章：13 · 性能剖析工具链、APM 调频、ABBA 规程与 75+ 伪优化黑名单百科

## 性能剖析工具链、APM 调频与 75+ 被否决/回退优化百科全书

**避免重复走已经被实测证伪的死胡同，比多发明一个微优化省下十倍时间。** 本手册前半部分汇总 各移植工作区 全项目的 **剖析工具链、卡顿（Hitch）资格认证协议与 Switch `clkrst`/APM 频率调优矩阵**；后半部分收录 **全部 6 大项目超过 75 条经实测否决、回退或零收益的“反模式/伪优化”完整档案**，每条均附真实测量数值与根因。

---

### 一、Switch 性能剖析与分诊工具链

#### 1.1 `DIRT2` 4 层剖析器（`profiler_switch.cpp` + `native_stack_walk.h`）
| 层级环境变量 | 采集内容 | 解决的核心问题 |
| --- | --- | --- |
| **`DIRT2_PROFILE`** | 分阶段帧时间（模拟/渲染/GPU 等待/提交/音频）与每线程占用 | 3 秒判定 CPU-bound 还是 GPU-bound |
| **`DIRT2_PROFILE_INDIRECT`** | 间接调用命中率、未命中热点 VA、虚表抖动 | 量化 `RECOMP_CALL_SITE` 与 `g_flat_thunks` 效果 |
| **`DIRT2_PROFILE_PC`** | 周期采样客体/宿主 PC（配合 `tools/scripts/analyze_switch_pc.py` 聚合） | 精准圈定 **Top-95 ThinLTO 分块** 与 **34 个原生 hooks** 候选 |
| **`DIRT2_PROFILE_STACK`** | 原生调用栈回溯（Switch 2 与复杂嵌套热点定位） | 区分“自身热点（self）”与“被高频调用的叶函数” |

> **关键警惕**：在 Switch 1 上，曾有一次将 `std::chrono::steady_clock::now()` 塞进每次 `Map/Unmap` 的 `DIRT2_DX11_PERF=1` 正常统计里，结果计时本身引入显著系统调用开销；后降级到 `DIRT2_DX11_PERF=2`（`detailed_perf_trace()`）。

#### 1.2 `FH1_SWITCH` `DkCounter_Timestamp` 与 Hitch 资格认证协议（`HITCH_QUALIFICATION.md`）
- **永远不要用玩家可写存档做基准测试**：必须使用固定种子与确定性回放脚本（`fh1-hitch-drive.fh1test` / `fh1-hitch-race.fh1test`），只保留最终帧捕获（中间读回会人为制造 stall！）。静止测试需拉住手刹。
- **成对盲测纪律**：打点/采样会额外增加 **2–5 ms** 开销，每次带剖析器的运行都必须配对一次**无插桩复跑（uninstrumented repeat）**。
- **标准诊断 CVar 组合**：
  `--pinyon_shift_hitch_sample_ms=35`
  `--pinyon_shift_hitch_sample_threads=GPU Recorder,GPU Commands,GPU Submission`
  `--pinyon_shift_sql_profile=true`
  `--vulkan_log_pipeline_waits_ms=1`
  `--gpu_log_long_wait_reg_mem_ms=25`
  `--fh1_native_gpu_profile=true`

#### 1.3 `RealRacing3-switch` 4 桶 JNI 剖析
将全部跨边界 JNI 调用归入 4 个桶精确计时，实测发现 **`99.58%` 耗时集中在 `jnioth`（其他/杂项高频调用）**，直接指引工程优化重心而非盲目优化图像/音频桶。

#### 1.4 `AC-SWITCH` ABBA/BAAB 统计纪律与负控（Negative Control）
- **帧时间口径红线**：CPU 等 fence 的时间与 GPU 执行高度重叠，**绝不能把 CPU 耗时和 GPU 耗时直接相加！**
- **A/A 噪声与负控**：在判定摩尔纹/画质/微优化前，先跑一次**原样替换的负控**确认捕获与复现链路能逐像素/逐毫秒对齐；性能对比采用交错 **ABBA/BAAB** 顺序消除热降频与后台漂移。
- **80 块条码帧同步验证**：通过屏幕编码条码精确对齐录制帧、渲染参数与外部相机抓拍，消除人眼主观错位。

#### 1.5 APM / `clkrst` 频率调优与 Switch 2 实测参考
| 平台 / 档位 | CPU / GPU / EMC 频率 | 关键工程注意 |
| --- | --- | --- |
| **Switch 1 默认掌机** | `1020 / 307–384 / 1331 MHz` | 许多项目（如 `FH1` Pass 20 `0x92220007`）需显式处理 `460.8 MHz` GPU 档位 |
| **Switch 1 `AC-SWITCH` 15 车 Spa TV1** | 低频性能档 **`17.50 FPS`** / 高频性能档 **`28.32 FPS`** / 高频画质档 **`17.93 FPS`** | 性能档名称必须绑定**实际读回的硬件频率**与帧时间分布（avg / 1% low / P95 / P99） |
| **Switch 2（`DIRT2` NextGenVK 参考）** | `clkrst` **`1.7 GHz` boost** + **8 核映射** | 注意 `mimalloc` `<=64 KiB` 对齐与双档频率配置 |

---

### 二、75+ 被否决 / 回退 / 零收益优化完整百科全书

#### 2.1 `FH1_SWITCH` Switch 专属回退（12 项）

| 编号 | 被否决/回退的优化 | 尝试/回退 Pass | 精确失败原因与实测数据 |
| --- | --- | --- | --- |
| **S1** | `deko3d_direct_ubo=true`（直写 DRAM UBO） | 19 & 31 试；**20 & 32 回退** | 绕过 Maxwell `0x8e4` (`CB_DATA`) 内联推送导致跳过 C$/L2 预热：菜单 fence **`~7 ms → 16.8–25.2 ms`** 且真机出现右半屏/右 2/3 纯白闪屏 |
| **S2** | Maxwell 硬件 `TiledCache`（`128×64`, `tiled_cache=1`） | 28 加；**29 默认关** | 触发 `21.8–26.1` 次/帧 `Enable/Flush/Disable` 往返，净增 **`+2.0–3.5 ms` GPU 负收益** |
| **S3** | 三帧在途 `kFramesInFlight=3` | 26 加；**30 回退为 `2`** | 与 2 个客体前缓冲 + 单份 `gamma_lut_image_` 失配，恶化 3D/Copy 竞态白闪且多吃 **+12 MiB RAM** |
| **S4** | LDR `RGB10A2_Unorm` 开 `HwCompression` + 无守卫 `DiscardColor(0)` | 21/28 加；**30 回退/守卫** | 跨 `cmdbuf_`/`blit_cmdbuf_` 导致 ROP/CTag/L2/TEX 失步；`13,106` 次 `0x800003DE` 引发 100% 纯白无 HUD 闪屏 |
| **S5** | 零拷贝 `exp_bias` 折叠（`eb != 0`） | 26 加；**27 收紧至 `eb==0`** | 折叠进 `kUboFetch` 错误缩放 Alpha 并跨帧泄漏，引发间歇性全屏白闪 |
| **S6** | Switch 上并行 `gpu_record_thread=1` & `d3d_slice=2` | 1–30 用；**31 回退为 `0`** | 3 核 A57 上线程乒乓与 `step_gate` 争用；`SVC 0x73` 在 `SVC 0x74` 下禁用导致逐字比对更慢 |
| **S7** | 更短休眠 `wait_reg_mem_sleep_us=50` / `render_idle_sleep_us=100`（配合双 GPU 线程） | 28 试；**29 回退** | 3 核争用加剧唤醒抖动，CPU `gap` **`4.37 → 6.24 ms`（`+1.87 ms`！）**（单线程时后重调为 `20/20`） |
| **S8** | `DkBarrier_Fragments \| Image` 用于 3D resolve | 19 试；**20 回退 `Primitives/Full`** | 反汇编 `libdeko3d 0.5.0` 证实只发 `TiledCacheBarrier+Flush`，缺 3D WFI (`0x80000044`) 与 TEX 失效 (`0x800004a2`) |
| **S9** | 默认掌机 `scene_size=960×540` | 1–15 用；**16 回退 `1280×720`** | `ResizeScene` 仅缩 3D，与 720p Bink/WMV 过场 `0.75×` 坐标失配（1.333× 裁剪 + L 形残影） |
| **S10** | 无守卫 `max_tex_size=512`（跳过 Mip-0） | 23 加；**24 回退**（31 加固重开） | 缺少 `mip_filter`/`mip_page`/`mip_min_level` 三重校验，导致 HUD/护栏变 4 块彩虹雪花与斑马纹 |
| **S11** | 死 Bloom 跳过上限 `<= 16` | 29 加；**32 收紧 `< 13u`** | 实景第 14 次 draw (`0x1CA95000 f=6 eb=0`) 是真实非 bloom 绘制，被误砍（`bsk=14/13`） |
| **S12** | 删除死代码 `pinyon_shift_register.o`（12.4 MB `.text`） | 瘦身归因实测 | ELF 虽缩 `101.3→92.2 MB`，**NRO 仍 `95,776,824 B`（0 B 收益）**，`elf2nro` 早已剔除 |

#### 2.2 `FH1_SWITCH` 上游 `pinyon-shift` 否决/关闭项（16 大类）

1. **FR-1（无拷贝 Resolve）**：Intel UHD 620 省 `2.41 ms`，但 **Steam Deck `−0.10/+0.06 ms`、Odin 2 `−0.24 ms`（零收益！）**；`vkCmdCopyImage` 属噪声 `−0.27±0.74 ms` 且破坏通道 swizzle。
2. **FR-2（原生后处理链）**：跳过全部 22 个小后处理 draw 仅变 `−0.21..−0.24 ± 0.90 ms`（噪声）。
3. **FR-3a（查询驱动延迟遮挡剔除 `N=4`）**：砍掉 38% draw（835–885），Odin 省 `−1.35 ms`，**但查询本身耗 `+0.9–1.5 ms`**，净赚为零。
4. **FR-3b（80×45 深度遮挡网格）**：仅 48–62 个物体能到测试（67% 在相机后、15% 出屏），Deck 反而 **`+0.17..+0.19 ms`**。
5. **FR-3/4/5/6（保留式 Display-List M2 / G0 回放与合批）**：解码 `2.77→0.85 µs/draw`，但录制+提交暴涨 `+0.72 µs/draw`（`+0.44..+1.05 ms/帧`），击穿 kill line（`1.57` vs `1.02 µs`）。
6. **Steam Deck Bindless 纹理**：绑定微步骤减半，但提交线程 **`3.2–3.3 → 4.5–5.6 ms`**，进程 CPU 反升 **`52.7–55.5 → 55.9–58.0 ms`**。
7. **R03 Alpha-Test 阴影投射剔除**：宽过滤破坏玩家车影；精细过滤仅省 **`0.05–0.12 ms` GPU**（远低于 0.5 ms 门槛）。
8. **PB-1.5 同布局附件屏障跳过（298 个/帧）**：RTX 4080 `22.80 → 22.64 ms`（噪声）。
9. **PB-1.8a/e（桌面隐式 2D LOD / 关 `robustBufferAccess`）**：RTX 4080 噪声（*但隐式 LOD 在 UHD 620 与 Tegra X1 上收益巨大！*）。
10. **PB-1.10 3× 缩放下 1× 阴影图快捷 Blit**：引发 ~4.7 对升降分辨率 blit + 画面错误，**`24.0 → 25.0 ms` 负收益**。
11. **PB-2.4 / PB-2.5（Fetch 重写常驻 VB / 上传前比对 Fetch+Bool 块）**：`1,888 → 1,965 ns/draw`（变慢）及额外拷贝抵消收益。
12. **PB-2.6 子试验全否**：跳过系统常量 (`1,841→1,891`)、纹理前跳过 0 写绘制 (`10.33→10.56 ms`)、解码器合并常量 (`7.5%→8.6%`)、收集比对 float 常量 (`2,029→2,054`)、按 256 vs 1024 切分 submit（`2,126 vs 2,124`）。
13. **PB-3.9 / E2（GPU 插件 AVX2+BMI2+`-O3` / PGO / 生成码 ThinLTO `#464`）**：GPU 插件 `1,901 vs 1,885` 及 PGO `1,765 vs 1,711` 均无收益；生成码 ThinLTO 仅 `−0.3%` 且 Odin 线程持平略差（注：客体代码 PGO 虽省 `−5.5%` sim 却因维护成本仅保留 opt-in）。
14. **PB-3.2 朴素 CR 局部变量（每次调用全量同步）**：0% 指令下降，**`libmain.so` 暴涨 `+13 MB`、桌面 EXE `+26%`**。
15. **PB-3.12 物理堆偏移提升 / GPU Fence 20 µs 自旋**：指令数无统计差异（`61.5/61.9 G vs 61.6/56.9 G`；`248 vs 242 ms/s`）。
16. **PB-4.1 / PB-4.4 / PB-4.5 / PB-6.4 / PB-7.2 / PB-8.4 / PB-8.11 / E3 / E6 / E8**：`200 µs` HR sleep 无效；线程定位与 MMCSS 反让录制器变慢；全局锁仅 149 次争用 (`0.34 ms`)；50 ms decode yield 饿死录制器；两级常量 ABI 仅 ~2% 潜在收益；共享 2048 纹理 memo 仅赢 3/6 组；`_stricmp`/`strstr` 各仅 `0.02%`；堆分配器 `0.05%`；64 KiB write-watch 仅 7 次/帧（`<0.5%`）；混响/biquad ≤2%；半频太阳阴影仅省 `−2.5%` 录制时间却造成 **0.5 m 滞后阴影**。

#### 2.3 `DIRT2` 被否决/回退/替换清单（18 项）

| 序号 | 否决项 | 结果与替代方案 |
| --- | --- | --- |
| 1 | 盲目全局 TSO 松弛 | 破坏 x86 无锁同步 → 改用静态分析 Smart-TSO |
| 2 | `RECOMP_INLINE_GUEST_MEMORY=1`（全内联 `memcpy+dmb`） | `f_010716F0` 从 `4,607 → 8,055` 条指令爆 L1 I-cache → 改为 `RECOMP_MEM_COLD` 离行冷函数 |
| 3 | 保留严格 TSO 盲编 Clang 21 (`switch-clang-stock`) | `10.25 FPS` + 静态库 **+17.9%** (`136.8→161.3 MB`) → 先上 Smart-TSO + Pure SSA |
| 4 | 仅在 Switch 1 降分辨率（`960×544 → 640×360`） | **0 FPS 变化！**（GPU 仅占 30–40%，纯 CPU-bound） |
| 5 | `to_host()` 4 路哈希缓存 | Switch 2 命中率 83.4% 仍无 FPS 提升 → Wave 4 改用 `[proxy + 8]` 零锁内联直存 |
| 6 | 动态 `libnx` TLS 键多路复用器（`tls_keys.cpp`） | **误诊已删！** 真正根因是 Mesa `thrd_success=0` vs 工具链 `4` → 改用 `objcopy` 重命名 26 符号 |
| 7 | Switch 1 磁盘 Shader 缓存（DXVK / Mesa） | 与日志抢 SD 导致启动挂死 + 断电撕裂 LUT 爆 `std::bad_alloc` → 强制 `--no-disk-shader-cache` |
| 8 | `deko3d` 原生 AutoKick 阈值调整（`1792` / 256） | 未修复 `nvGpuChannelAppendEntry` 超时 (`0xD5C`) → 改为每 16 操作 `Gpu::checkpoint()` |
| 9 | `DIRT2_DEKO_ASYNC_EXPOSURE=1` 默认异步亮度读回 | ≥1 帧延迟导致 HDR 自动曝光剧烈黑白闪烁 → 默认保持同步读回 |
| 10 | 朴素 `std::thread::detach()` | devkitA64 返回 `ENOSYS` (88) → `std::terminate()` → HBL 卸载 NRO 崩溃 |
| 11 | 直接 `svcExitProcess()` 正常退出 | 跳过 AM `SelfExit` 报系统错 → 改为 SDL 主线程走 applet exit mode 1 |
| 12 | 2 MiB 对齐申请 Switch 2 4 GiB 堆 / Switch 1 `svcMapMemory` | Switch 2 绕过 `mimalloc` 返回 `nullptr`；Switch 1 对齐空洞翻倍堆耗 |
| 13 | 把 `steady_clock::now()` 放进默认 `DIRT2_DX11_PERF=1` | 增加热路径 syscall 开销 → 降级至 `DIRT2_DX11_PERF=2` |
| 14 | 盲抄错误 exe SHA（`<other-build-sha256>`）的 4 个热函数地址 | 在本地 `<target-exe-sha256>` 上完全无效 → 经 70,000 次 Unicorn 差分重验 |
| 15 | 其余早期失败试验：旧版 D3D9 同步全量 VB 上传、全局大锁包装 COM、逐帧全量重洗 `NO_OVERWRITE` 基线、未分块的全局 ThinLTO | 均分别被 4 KiB 页跟踪延迟刷新、无锁 `[proxy+8]`、64 B NEON 哨兵增量同步、Top-95 ThinLTO 替代 |

#### 2.4 `AC-SWITCH` 被否决/搁置项（25 项精选）
- **图形与阴影**：① 仅缩主视口不缩离屏阴影/反射（无效）；② 每帧重建阴影空间组（CPU 成本抵消收益）；③ 删同网格重复三角（收益微弱）；④ **V50 高面数 SRP 城市中景**（更高面数却零遮挡命中提升，保留 V46）；⑤ **340 MB 全尺寸北环源贴图包（23C）**（显存风险过高暂缓）；⑥ **24D 量化阴影接收面粉化修复**（宿主 `0xC0000005` 崩溃 ×2，receiver-plane 候选项 0 像素变化）；⑦ 未证实的 `mediump`（编译器仍产相同 FP32 指令）；⑧ 支持顶点视锥/XZ 重排/距离复用/紧凑排序键/法线 alpha 复用等猜测性微优化（大多落入 A/A 噪声或更慢）。
- **物理与音频**：⑨ **23C 高密度电动车电机采样**（引发回归已回退）；⑩ 外部未经验证的激进提案（伪造 `deko3d` barrier API、GPU 在途槽立即复用、单 pass 车加载回退、**`100*0.01f = 0x3f7fffff` 错误声称** [宿主实测为 `0x3f800000`]、无 FP 一致性证明的碰撞窗口边界复用）。
- **流程与工具**：⑪ 反复重装固件/排插件却不查单字段 NACP `0x3035`；⑫ 仅靠模拟器通过就宣称实机权限/颜色/帧率通过；⑬ 跨场景直接比对非同配置 PC/Switch 截图（FOV/CSP/PP filter 不一致）。

#### 2.5 `RealRacing3-switch`（3 项）、`WANGAN`（4 项）、`ani-switch`（7 项）否决项
- **`RR3`（3 项）**：① 比赛期全量实时 DoF（浪费 GPU → 限非竞速/暂停）；② 盲改 `CAR_LOD_MAPPING`（数组反转导致车模变粗或保险杠视角穿帮）；③ 默认放行缺失多 GPU 纹理变体联网下载（触发 "No WiFi" 永久冻结 → Hook `SkipAssetImpl`）。
- **`WANGAN`（4 项）**：① 单一共享大内存池（触发 19 次 `ENOMEM` → v7 预算分离）；② 无限制扩大多态 IC（第 3 目标抖动炸 I-cache → 限 2 槽回退 `NOP`）；③ 不去重直接加载 833 个 `.dksh`（多吃 +27.5% VRAM → 去重至 410）；④ 掉帧时 1:1 渲染导致慢动作物理（改为 `GraphicsManager+0x39` 59.94 Hz 自适应跳帧）。
- **`ani-switch`（7 项）**：① 打包十几到三十几 MB 的内置 CJK TTF（改为系统共享字库省 16–32 MB）；② 保留 `libsqlite3` 存少量配置（改为 JSON 省 819 KB）；③ 同步 stdout 日志写盘（改为 256 槽异步泵）；④ 无上限 HLS 分片缓存（硬限 2,000 分片 / 24 MiB）；⑤ 盲信 NVDEC 硬解永不失败（3 错自动降级 4 线程 NEON）；⑥ 主线程串行解码封面图（改为 4 线程并发提速 ~4×）；⑦ 直接把抖动 `mpv` 时间戳喂给弹幕排版（改为 `DanmakuClockSmoother`）。


---

### 补充专题：如何用科学实验终结“体感优化”争论（ABBA/BAAB 评测标准书）

Switch 移植圈和工程团队里最浪费时间的事，就是两个人盯着肉眼看截图吵“我觉得快了一点 / 好像更清晰了 / 是不是某个线程的问题”。本节沉淀一套从 `AC-SWITCH`、`DIRT2` 和 `FH1_SWITCH` 联合验证出来的**零争议量化评测流程**，以后做任何性能优化或画质改动直接照章执行。

#### 一、为什么单次跑分结果几乎全是谎言？

在 Nintendo Switch 上，至少存在 5 个会制造 **±5%–15% 虚假波动** 的干扰源：
1. **热降频与电池电量曲线**：连续跑 15 分钟测试后机身发热，后面那组实验天然比前面慢。
2. **后台状态与首次缓存预热**：第一次进赛道触发了大量页面装载/管线创建，第二次则全在内存缓存里。
3. **CPU 与 GPU 重叠误读**：CPU 在 `fence` 上等待的时间和 GPU 正在干活的时间是重叠的，把两者相加得出的“总帧时间”完全失真。
4. **打点/采样开销污染**：正如 `FH1_SWITCH` `HITCH_QUALIFICATION.md` 所警告，开启时间戳与 hitch 采样本身会凭空增加 **2–5 ms** 延迟。
5. **非确定性输入与 AI 扰动**：闭环驾驶时如果车辆走线差了半米，看到的三角形数量和碰撞对数就全变了。

#### 二、标准 ABBA / BAAB 五步实验规程

1. **锁定固定输入与基准**：优先采用固定回放、脚本化测试路线（如 `fh1-hitch-drive.fh1test`、`AC-SWITCH` 固定 15 车 Spa TV1、或 `DIRT2` 固定 Battersea 8 车场景）与只读存档副本，确保每次进入场景的状态完全一致。
2. **先跑 A/A 负控测定噪声底线**：连续跑两次一模一样的未改动版本，记录两者的平均 FPS、1% Low、P95/P99 与 GPU 阶段差值。**任何收益小于噪声底线 2 倍的“优化”，一律归入中性/噪声，不准为了它增加代码复杂度！**（正是这条铁律帮 `FH1` 和 `AC-SWITCH` 砍掉了二十多个毫无收益还容易引入 Bug 的微优化。）
3. **交错执行 `A → B → B → A`**：对称抵消机身温度漂移与后台扰动。若改动影响线程调度或 I/O，必须额外配对一次**完全关闭剖析器的纯运行复测**。
4. **同步留存“三件套证据”**：① **真实硬件读回频率**（CPU/GPU/EMC MHz）；② **分阶段数字**（avg / 1% low / P95 / P99 / draw 数 / CPU 等待与工作分离 / GPU 时间戳）；③ **同机位视觉截图或校验和**（防止把砍掉真实画面的 Bug 误认为提速！）。
5. **建立“已否决档案”**：只要一项方案被证伪，立刻按固定格式记入文档（改动、测试条件、精确数据、被否决原因、是否留作 opt-in 调试开关）。下一次任何人再提议“要不我们试试开 `TiledCache` / `direct_ubo` / 盲关 TSO / 降到 360p”，直接甩出历史实测数据，3 秒钟省下三天返工！

#### 三、按瓶颈类型速查“第一优先动哪把刀”

| 你实测看到的现象 | 第一判断 | 别干什么（黑名单） | 立刻该干什么（高回报正道） |
| --- | --- | --- | --- |
| **降分辨率（544p→360p）帧率完全不变** | 纯 **CPU-bound** | 别再砍画质/抗锯齿/阴影 | 查 PC 采样、Smart-TSO、SSA、原生 Hook、自旋休眠、音频降频、线程争用 |
| **暂停画面 GPU 耗时依然 >30 ms** | 离屏/带宽/填充 **GPU-bound** | 别只缩主视口分辨率 | 查阴影/反射目标尺寸、MSAA resolve、`RG11B10_Float`、Early-Z `PS` 变体、零速度后处理跳过 |
| **平均帧率够但每隔几秒猛卡 100–250 ms** | **IO / 碰撞 / 物理追赶尖峰** | 别盲目改渲染器 | 拆分读盘/CRC/建索引/等待打点；上异步预取、稀疏网格、异步日志、合并刷盘、48 ms 让步 |
| **模拟器 60 FPS，实机只有 20 FPS 或白闪** | **Maxwell 寄存器 / 带宽 / 同步缺陷** | 别以为模拟器就是对的 | 核对 GPR 档位、`PS_EarlyZ`、关 `direct_ubo`、检查 `HwCompression` 白名单与 `dsb st` |
| **刚切回主菜单或睡醒后帧率腰斩** | **APM / `clkrst` 掉频或 `FastLoad` 残留** | 别查渲染代码 | 检查 `OnSwitchAppletHook` 焦点恢复重下发频率，确保渲染期无 `FastLoad` |


---

### 补充专题：跨项目典型“踩坑即反转”反常识规律 Top 15

如果只允许把这份 70,000+ 字百科浓缩成一页贴在显示器旁边，下面这 15 条**全部违背直觉、但 100% 由真机实测证实**的规律，就是 各移植工作区 整个开发历程最值钱的精华：

1. **“开了加速模式 `FastLoad`，结果游戏变慢到幻灯片”**：Horizon OS 的 `ApmCpuBoostMode_FastLoad` 会把 GPU 锁死在最低频（76.8 MHz），渲染/解码期绝对禁止开启或残留！
2. **“把分辨率从 544p 降到 360p，帧率一动不动”**：CPU-bound（`DIRT2` Switch 1 GPU 仅 30–40%）或离屏阴影/反射未缩（`AC-SWITCH`），光降主视口是在掩耳盗铃。
3. **“把画质从 960×540 改回 1280×720 反而修好了过场画面裁剪”**：`ResizeScene` 只缩 3D，与 720p Bink/WMV 产生 0.75× 坐标失配（`FH1` Pass 16）。
4. **“把 `direct_ubo` 改成直写 DRAM 省了一次 memcpy，结果既变慢又右半屏纯白闪”**：绕过 Maxwell `0x8e4` (`CB_DATA`) 内联推送跳过了 C$/L2 缓存预热（`FH1` Pass 19/31）。
5. **“打开 Maxwell 硬件 `TiledCache`，结果每帧白亏 +2.0–3.5 ms”**：大量单 draw 后处理和阴影导致每帧 22–26 次 `Enable/Flush/Disable` 往返（`FH1` Pass 28→29）。
6. **“从双帧在途改成三帧在途 `kFramesInFlight=3`，白闪反而更严重还白丢 12 MiB”**：与双客体前缓冲和单份 `gamma_lut_image_` 失配（`FH1` Pass 26→30）。
7. **“掉到 57 FPS 以下时，音频降频器反而自己关闭把音频 CPU 翻了 3 倍”**：上游下限设 30 Hz 导致的反相自杀退化，降为 ≥15 Hz + `carried dt` 立刻解围（`FH1` Pass 31）。
8. **“在 3 核 Switch 上把解码与录制拆成双线程，比单线程还慢”**：`step_gate` 争用与跨核唤醒抖动超过了并行收益，且 `SVC 0x73` 在 `SVC 0x74` 下禁用（`FH1` Pass 31）。
9. **“换上最新 Clang 21/22 重编，帧率还是 10.25 FPS 且代码膨胀 17.9%”**：不先做 Smart-TSO + Pure SSA 消除 `dmb` 和 `union XMM` 溢出，光换编译器救不了命（`DIRT2`）。
10. **“明明还剩 8.5 GiB 空闲内存，`malloc`/Arena 却返回了 `nullptr`”**：超过 `64 KiB` 的对齐请求直接旁路了 `mimalloc` 的预管理 Arena（`DIRT2` Switch 2）。
11. **“删掉了 12.4 MB `.text` 的死代码文件，最终 NRO 居然 1 个字节都没变小”**：链接器 GC / `elf2nro` 早就剔除了未引用段；真正吃掉 `16.4 MB` 的是 `PPCFuncMappings[]` 的 `.data` + `.rela.dyn`（`FH1`）。
12. **“以为 TLS 12 槽耗尽自己写了个动态多路复用器，结果根因是静态链接的 Mesa 把 `thrd_success` 定义成了 `0`”**：先查符号表归属再造轮子（`DIRT2` `objcopy` 重命名 26 符号）。
13. **“残差校验误差只有 `2.79e-08`，其实掩码错了它照样能过”**：只有独立于解密实现本身的判据（法线与三角绕向一致率 `~50% → 100%`）才算数（`RR3` CSP 解密）。
14. **“NRO 在 Homebrew Menu 里跑得飞起，打成 NSP 装到桌面就紫屏重启”**：HBL 默认为自动录像额外预留了 96 MiB；NSP 必须把成品 NACP `0x3035` 改成 `0`（`AC-SWITCH BOOT-01`）。
15. **“以为工具退出码是 `0` 就说明转换/打包成功了”**：非标闭源 NSO 工具转 GNU ELF 退出 0 却产出错误段/BSS；随机字节偶尔也能 `zlib.inflate` 成功。**发包与解密必须永远执行独立回读校验！**


---

<a id="chapter-14"></a>

## 第 14 章：14 · 游戏/软件类型移植蓝图、反编译指南、GitHub 上游直接复用与许可防火墙

## 游戏/软件类型移植蓝图、平台与引擎反编译指南、GitHub 上游直接复用全景与许可防火墙

本手册正面回答移植新项目开工前最关键的四个问题：
1. **不同类型**的游戏或软件（拟真赛车、开放世界、2D MMORPG、经典 FPS、街机 Linux 3D、手游 Android ARM64、流媒体弹幕应用、主机静态重编译）搬到 Switch 该如何设计架构与最小垂直切片？
2. 面对**不同源平台与游戏引擎**（Xbox 360 PPC XEX / Windows x86 PE / Windows x64 / Android ARM64 `.so` / Linux i386 / PS2 MIPS / GoldSrc / 2005 老式 2D MMORPG），该如何反编译、逆向格式、静态重编译或动态翻译？
3. 本工作区在实战中**到底借鉴和直接落用了哪些 GitHub 开源仓库、具体哪个 commit、哪段逻辑解决哪个痛点**？
4. 如何建立**开源许可证防火墙与清洁室工程纪律**，既站在巨人肩膀上又不踩 GPL 传染、反作弊绕过与版权雷区？

---

### 一、8 大游戏与软件类型的 Switch 移植设计蓝图

不同品类的bottleneck、输入语义、内存模型与离线/联网策略截然不同，切忌用一套模板硬套所有软件。

| 游戏/软件类型 | 代表项目 | 推荐主路线 | 最小垂直切片（MVP） | 关键优化与输入/UI/存档要点 | 必踩大坑 |
| --- | --- | --- | --- | --- | --- |
| **1. 拟真 3D 赛车**（固定高步频物理） | `AC-SWITCH` | 清洁室原生重写（C++17 + `libnx` + `deko3d`） | 1 辆车 + 1 条小赛道 + 固定 333 Hz 步 + 完整可见首帧 + 音频 + 存档 | 共享 `ImmutableMeshArena`；`ACRP` 小文件合并；`EASU_DIRECT` + 1× AA + 直出 720p；4 m 碰撞网格 + 异步预取 + 48 ms 让步；方向盘随速限角取较严一项；升降挡双键屏障 | 离屏阴影/反射未降尺寸导致 360p 仍卡；逐块建 `DkMemBlock` 崩在加载后半；`NACP 0x3035=2` 紫屏重启 |
| **2. 开放世界 / 拉力 3D 赛车** | `FH1_SWITCH`、`DIRT2` | 静态重编译（PPC→C++ / x86→C++） | 菜单→单赛道自由驾驶→完整 1 圈→重进读档 | Smart-TSO + Pure SSA NEON + 原生 CRT/数学 hooks + Top-N ThinLTO；Maxwell `PS_EarlyZ`/低 GPR GS；`RG11B10_Float`；次级反射通道差异化 LOD；`L+R+DPad` 热键预设 | Switch 3 核强开双录制线程净亏；`direct_ubo=1` 与 `HwCompression` on `RGB10A2` 导致实机纯白闪屏；>4 GiB 单文件必须切 FAT32 多 NSP |
| **3. 2D MMORPG 离线单机化** | `LaTale-Switch` | 格式逆向 + 清洁室离线客户端重写 | 探针读出真 SPF/LDT/TBL → 单地图渲染 → 移动/碰撞/对话 → 异步存档 | NEON `vld1q_u8_x4` Block-Linear 720p 转换 + 双线程工作窃取 + 脏列局部重排；`32×32` 紧凑 PNG 流送 + `64 MB` 上限立即驱逐；对话预排版；45-tick 合并刷盘 | 盲信 GitHub 仓库名（`LaTaleServer` 实为客户端/空仓）；把原客户端反作弊/Miles 二进制拉入仓库；每帧重算中文自动换行爆掉 60 FPS |
| **4. 经典 FPS 开源引擎** | `dust2-switch` | 开源引擎移植（`Xash3D-FWGS` + `SDL` + `deko3d`/GL） | `cstrike` 资源挂载 → 单图进局 → Bot 对战 → 摇杆/陀螺仪瞄准 | 保持游戏目录结构兼容 PC 地图/Bot；锁定最小 `npdm` 与 SD 读写权限；统一构建与审计脚本 | 盲目混用开发机 Debug 权限与 CFW 成品权限；忘记分离原始资源与开源引擎代码 |
| **5. 街机 Linux 3D 赛车** | `WANGAN_SWITCH_STARTER` | 自研 ELF32 加载/TLS + `Box64` ARM64 DynaRec + `Cg→GLSL` + Mesa/VDFB | 读 ELF32/i386/JVS Fuzz → 最小场景启动 → 59.94 Hz 锁定逻辑 → 声音/存档卡 | `112 MiB arena[0]` + 2 槽多态 IC（第 3 目标 `NOP`）+ O(1) `dynmap`；`GraphicsManager+0x39` 自适应跳帧；`.dksh` 去重（−27.5% VRAM）；v7 内存预算分离 | 忽略街机硬绑定的 59.94 Hz 时钟导致物理慢动作；单一总内存池引发 `ENOMEM`；把 Linux `syscall` / JVS 队列假设为桌面 PC 行为 |
| **6. 手游 Android ARM64 原生 3D** | `RealRacing3-switch` | ARM64 `.so` 动态重宿主 + Bionic↔Newlib + Fake JVM | 加载 `libRealRacing3.so` → 过 Cloudcell 离线与缺失资源跳过 → 进主菜单 → 跑 1 圈 + 存档 | 3 级 `stat` 缓存；Pinned 4.2 MB 常驻；关调试日志（`44,386→0`）；1,082 shader 注入 + 3D-only pass gate；FXAA/16×AF/FP16 CAS；`-CleanLoader` 干净打包 | Bionic `__atomic_cmpxchg` 返回值反转（0=成功！）；FMOD Android 无自建播放线程需 Java 泵；`SaveManager` 无点文件名崩溃；盲改反转的 `CAR_LOD_MAPPING` |
| **7. 多媒体 / 流媒体 / 弹幕客户端** | `ani-switch` | 跨平台 UI 框架（`borealis` + `wiliwili` + `libmpv`）+ 清洁室 API 客户端 | 登录/列表 → 在线 HLS 播放 → 弹幕叠加 → 切集与后台恢复 | NVDEC 3 错降级 4 线程 NEON；`24 MiB / 6 MiB` 无缝 HLS（2,000 分片）；4 线程封面加载；`DanmakuClockSmoother`；系统共享 CJK 字体（−16–32 MB）；SQLite→JSON（−819 KB） | 把几十 MB CJK 字体硬塞 RomFS；无上限缓存 HLS 分片 OOM；同步 stdout 刷写卡死播放器；遇到 Hi10P 视频硬解挂死 |
| **8. 主机老游戏（PS2 / Wii / X360）** | `GT4`、`FH1_SWITCH`、`跨掌机移植参考` | 静态重编译（MIPS/PPC → C/C++） | 首帧标题/菜单 → 单赛道/单关卡 → 音频与手柄震动 | 与 X360/x86 静态重编译共用“先 Smart-TSO / 消栈溢出 / 换原生数学，再谈画质”的定律；大镜像必走 FAT32 多分片 | 误以为模拟器能 60 FPS 就等于实机能 60 FPS；忽视字节序（大端 PPC vs 小端 AArch64）与异常恢复语义 |

---

### 二、源平台 × 游戏引擎：反编译 / 静态重编译 / 逆向工程实战指南

拿到一个新游戏目录后，**第一动作永远是只读鉴定（不启动、不连网、不修改）**：识别 CPU 架构、可执行格式、引擎指纹、依赖 DLL/SO、资源封包头尾与 SHA-256。严禁凭文件名或第三方仓库名做任何假设。

#### 2.1 路线选型决策树

```text
有合法可用、许可证清晰且平台依赖可替换的开源引擎吗？
  ├─ 是 → 【路线 A：开源引擎移植】（dust2-switch / Xash3D-FWGS；ani-switch / borealis+libmpv）
  └─ 否 → 目标本身是 ARM64 Android .so 吗？
            ├─ 是 → 【路线 B：ARM64 动态重宿主 + Bionic/Fake JVM 桥接】（RealRacing3-switch）
            └─ 否 → CPU 为 x86-32 / PPC / MIPS 且代码量可控、允许离线构建吗？
                      ├─ 是 → 【路线 C：静态重编译到 C/C++ + 原生 Hook】（DIRT2 / FH1_SWITCH / GT4）
                      └─ 否 → 是 Linux i386/x64 且高度依赖运行时动态库/难静态拆分吗？
                                ├─ 是 → 【路线 D：动态二进制翻译 Box64 DynaRec】（WANGAN_SWITCH_STARTER）
                                └─ 否 → 【路线 E：格式逆向 + 清洁室原生重写】（AC-SWITCH / LaTale-Switch）
```

#### 2.2 八大源平台 × 引擎逆向与重编译实操表

| 源平台 / 架构 | 典型引擎 / 项目 | 二进制与资源特征 | 核心逆向/重编译工具与方法 | 必须锁定的验证手段 |
| --- | --- | --- | --- | --- |
| **Xbox 360 PPC (`default.xex`, Big-Endian)** | ForzaTech（`FH1_SWITCH` / `pinyon-shift`） | XEX2、PowerPC 64/32 语义、VMX128、Xenos GPU PM4 + ucode | `rexglue-sdk` 离线生成 C++；用 `guest_address` + **`guest_code_size` + `FNV-1a` hash** 双版本宏（base vs TU v4）保护每个原生替换点；Xenos ucode → SPIR-V/GLSL → `uam` DKSH | `pinyon_shift_guest_native_verify=N` 抽样并行跑原码与原生码比对写入范围与寄存器；`RT.0–10` 回归套件 |
| **Windows x86-32 PE (`*.exe`, Little-Endian)** | Codemasters EGO（`DIRT2`） | PE32、x87/SSE、COM/D3D9/D3D11、Rapture3D/OpenAL、Bink 1、GFWL、外置 XML 配置 | 自研 PE loader + lifter（`tools/recomp/`）转 C；IDA/Ghidra 确认热函数；静态分析做 Smart-TSO + Pure SSA `XmmVal`；`hooks.txt` 绑定精确 exe SHA（绝不混用 `<other-build-sha256>` 与 `<target-exe-sha256>`！） | **70,000 次 Unicorn 差分测试**验证每个手写 AArch64 hook 与客体指令逐位一致；`DIRT2_PROFILE_PC` 反哺 ThinLTO 分块 |
| **Windows x64 PE (`acs.exe`)** | Kunos AC Engine（`AC-SWITCH`） | x86-64、`kn5`/`data.acd`/`ini`/`lut`/`bank`、333 Hz 物理、CSP 扩展 | **不走 PPC 重编译路线**（`NFSMW_NX_REFERENCE_V63.md` 明确证伪）；逆向物理公式与数据格式，用 C++17 清洁室重写；Windows 端用 PC 原版跑 AI 飞驰圈采集遥测作真值 | 完整 PC AI 飞驰圈（`69.743 s` Magione）+ **同入口状态同输入带 A/B 窗口**（轮荷/胎温/盘温干预） |
| **Android ARM64 (`.so` + APK/OBB)** | Firemonkeys Mint3D（`RealRacing3-switch`） | `libRealRacing3.so`、Bionic ABI、JNI、`.depot/`、`m3g`、`.dxt.dds.z`、RC4 plist | `nm`/`readelf`/`objdump` 枚举导入符号；实现 `eap_port/` 清洁室适配层 + Fake JVM + Bionic atomic/pthread/libm 符号表；两步 ARM64 trampoline hook | 崩溃取证目录（`PC − mod_base`）；4 桶 JNI 耗时统计；验证 `SkipAssetImpl` 跳过非本 GPU 纹理变体 |
| **Linux i386 (`EM_386` ELF32)** | Namco System ES3（`WANGAN`） | ELF32、glibc i386、Cg shader、JVS 街机 I/O、读卡器协议、硬锁 59.94 Hz | 只读鉴定脚本（`inspect_game.py`，不调 `ldd`/不启动）；自研 ELF32/i386/TLS/x87 + `Box64` v0.4.4 DynaRec；Cg→GLSL→DKSH 去重 | **60,161 个 ELF32 样本 + 600,500 次 JVS Fuzz**；自造 i386 CPU/syscall fixture |
| **2005 Windows 2D MMORPG (`SPCore`)** | Actoz SPCore（`LaTale-Switch`） | `SPF`（无文件头魔数！）、`LDT`（128 列定长槽）、`TBL`（签名 `0x64`） | **两份独立实现交叉推导统一模型**（如 SPF 的 `-140` 尾部记录与 `-280` 末条目录彻底消除矛盾；LDT `0x200C = 12 + 128×64`、`0x220C = 0x200C + 128×4` 被 128 整除自证）；只写探针 `lt_probe` | 必须用合法真实样本把 `Signature.verified` 翻成 `VERIFIED`，严禁把“结构自洽”伪报为“已验证” |
| **GoldSrc 经典 FPS** | GoldSrc（`dust2-switch`） | BSP/WAD/MDL/SPR、C/C++ 模组 DLL、ZBot | 直接借力开源 `Xash3D-FWGS` 重建客户端/服务端 `.so`/静态库，重点解决 Switch 文件权限与控制器映射 | 主图/分支图加载、Bot 寻路与音频/联机回归 |
| **PS2 MIPS EE** | Gran Turismo 4（`GT4`） | MIPS R5900 EE、GS/VU0/VU1 | 外部重编译产物部署到 Switch（`gt4r.nro`/`gt4r.nacp`/`args.txt`） | 启动参数、画面同步与帧时间真机验证 |

> **逆向铁律（来自 `LaTale` 与 `RR3` 的共同教训）**：
> 1. **没有独立的真值判据，宁可报失败也绝不出垃圾**：在 `KN5` CSP 解密中，残差校验本身不独立，真正独立的是“法线与三角绕向一致率（`~50% → 100%`）”；在 `SPF/LDT` 解析中，两个独立工具的偏移推导必须能严丝合缝地统一。
> 2. **绝不凭二进制里的单个字面量或仓库名下结论**：发现 `Zxblll843192/LaTaleServer` 里其实是 `LaTaleClient.sln` 这种“名不副实”仓库并不罕见；发现 8 个 `srp_pits_*.kn5` 其实是套着 CSP 信封的 FBX 文件（无受保护载荷，不需要密钥！）也不是孤例。

---

### 三、GitHub 上游项目与直接落地方案全景表

本节精确列出 各移植工作区 各项目在文档/源码中**实际核验、借鉴或直接采用**的 GitHub 开源仓库，以及**它们解决了什么问题、我们直接用上了什么、我们自己又做了哪些改造**。

#### 3.1 `RealRacing3-switch` 直接借鉴的上游仓库

| GitHub 仓库 | 许可 | 从上游直接借鉴/采用的具体方案 | 本项目适配与改造 |
| --- | --- | --- | --- |
| **`https://github.com/EapRules/realracing3-native-arm`**（v2.7.0 ROW） | GPL-3.0 | **9 大核心解决方案**：① Fake JVM (`jni/class_registry.cpp`、`jni/classes/*.cpp`)；② **Cloudcell 离线兼容层**（`get_network_connectivity()=0`、`post()` 触发 `errorCallback`、异步回调队列——**直接解决主菜单卡死！**）；③ **`AssetDownloadService::SkipAssetImpl` Hook**（跳过缺失的其他 GPU 纹理变体——**直接解决 "No WiFi" 下载冻结！**）；④ **`profile.dat` 控制方案发现**（124 B 裸结构，offset `20=7` `Wheel_Manual`、offset `24=0`——**唯一同时支持摇杆转向+手动油门！**）；⑤ **`FMODAudioDevice` 音频泵**（`fmodGetInfo`/`fmodProcess`——**直接解决静音！**）；⑥ **Bionic 符号表与 atomic 反转约定**（`__atomic_cmpxchg` 返回 `0=SUCCESS`！）；⑦ **`SaveManager::CreateTempFileWithSaveGame` 补丁**（修复无点文件名 `rfind→npos→substr out_of_range` 崩溃）；⑧ ARM64 两步 trampoline hook；⑨ GL Vendor Stubs（防 NULL 跳转） | **严格许可隔离**：`reference/realracing3-native-arm/` **不参与编译**；在 `native-switch/source/eap_port/` 下重新声明适配接口对接自有符号解析器与日志，维持主工程 MIT 许可 |
| **`https://github.com/nothings/stb`** | MIT / PD | `stb_truetype.h`（中文字体栅格化） | 直接纳入 RomFS/源码并附许可 |
| **`https://github.com/lieff/minimp3`**（`03b957e6`） | CC0 1.0 | 单头文件 MP3 解码（未修改） | 直接使用并保留上游 `LICENSE` |
| **`https://github.com/switchbrew/libnx`** | ISC | Horizon OS 底层系统调用/输入/音频/显示 | 全项目统一底座 |

#### 3.2 `FH1_SWITCH`、`DIRT2`、`AC-SWITCH` 直接借鉴的上游仓库

| GitHub 仓库 | 固定 SHA / PR | 从上游直接借鉴/采用的具体方案 | 本项目适配与改造 |
| --- | --- | --- | --- |
| **`https://github.com/rexglue/rexglue-sdk`** | `c94f5ebd` + PR **`#444`、`#463`、`#466`、`#467`、`#498`** | Xbox 360 PPC → C++ 静态重编译框架；事件驱动 `WaitMultiple`（E1 `#463`）；跨标签 Carry Flush（E4 `#466`）；PowerPC ABI CR 局部变量（E5 `#467`）；异常仅未处理时读 `/proc/self/maps`（`#498`） | 补丁 `0001-libcxx-clock-time-conversion.patch` 与 `0002-ssse3-compile-flags.patch`；Switch 侧关 `gpu_record_thread`、实现 15 Hz 音频降频与 `CodeAliasSlabPool` |
| **`https://github.com/StevensND/nfsmw-nx`** | `4e3ffc24` | 参考 **`docs/measuring.md`**（真机同场景同频、分清 CPU 工作与等待、噪声对照）、**`native-renderer.md`**（帧工作槽隔离资源寿命）、**`platform-notes.md`**（持久任务队列替代频繁建删线程）、**`toolchain.md`**（留未剥离 ELF + PGO） | **仅借方法论，未复制 GPL 代码**；明确判定其 PPC/ReXGlue 路线**不适用于** `AC-SWITCH` 的 Windows x64 `acs.exe` |
| **`https://github.com/GPUOpen-Effects/FidelityFX-FSR`** | 官方源码 | EASU + RCAS 上采样算法（`AC-SWITCH` `V56_FSR_SOURCE.md`） | 新增 **0% 锐化直通 `EASU_DIRECT`** 省掉第二遍 RCAS Pass |
| **`https://github.com/doitsujin/dxvk`** | submodule | D3D11/D3D9 → Vulkan 翻译层（`DIRT2` Switch/Android 后端） | 禁磁盘缓存 + `shadow_write.h` NEON 64B 哨兵优化（−92.2% WC） |
| **`https://github.com/utmapp/dxmt`** / **`https://github.com/KhronosGroup/MoltenVK`** | submodule | `DIRT2` 跨平台后端参考（Apple DX11→Metal / DX9→MoltenVK） | 与 Switch DXVK/NVK 共享同一套 `shims/` 与 `recomp` 核心 |
| **`https://github.com/devkitPro/deko3d`** / **`https://github.com/devkitPro/uam`** | v0.5.0 | Switch 最低开销原生 GPU API 与 GLSL→DKSH 离线编译器 | 拦截 `BindBlendStates`/`BindStorageBuffers`/`nvGpuChannelGetErrorNotification`；`deko3d_direct_ubo=0` 规避实机白闪 |
| **`https://github.com/rlaphoenix/hacBrewPack`** & **`switchbrew/switch-tools`** | 源码审阅 | NSP/CNMT/PFS0 封装与 `elf2nso` 转换 | 用已核验 `elf2nso` 替代段校验失配的非标转换器；严禁无密钥越界操作，成品回读验 NACP `0x3035` |
| **`https://github.com/Atmosphere-NX/Atmosphere`** / **`retronx-team/sys-clk`** / **`masagrator/SaltyNX`** | — | Fatal 报告定位（`PC − mod_base`）、真机频率档位控制、插件隔离排查（`BOOT-02`） | 将 SaltyNX 纳入黑屏排查变量控制清单 |
| **`https://github.com/nothings/stb`** | `v2.30` (`013ac3be`) | `AC-SWITCH` `converter/third_party/stb/stb_image.h`（编译宏 `STBI_NO_STDIO` + `STBI_NO_FAILURE_STRINGS`） | 仅暴露 PNG 与 baseline JPEG，替换仅 Windows 可用的 WIC 解码器 |
| **`https://github.com/abchouhan/acreplay-parser`** / **`ac-custom-shaders-patch/*`** / **`0xHookless/autodrome`** | 参考 | AC 回放遥测解析、CSP 配置与天气/着陆规范参考 | 仅作规范/基准参考，独立实现原生运行时 |

#### 3.3 `WANGAN_SWITCH_STARTER`、`ani-switch`、`LaTale-Switch`、`dust2-switch` 借鉴清单

| GitHub 仓库 | 固定 SHA / 版本 | 从上游直接借鉴/采用的具体方案 | 特别警示 / 改编 |
| --- | --- | --- | --- |
| **`https://github.com/ptitSeb/box64`** | v0.4.4 | ARM64 DynaRec + Box32 运行 Linux i386 ELF32 | `112 MiB arena[0]`、2 槽多态 IC、O(1) `dynmap`（`2.37×`） |
| **`https://github.com/axylol/fivedxp`** | `38271e3b` | 街机 `WMN4` 1.10.08 / `5DX+` 2.20.02 的 **`jvs.cpp` 协议队列**、`readv` 转发、固定地址 hook 与 `config.toml` 默认值 | **仅参考协议与边界**；不复制 GPL 逻辑到闭源部分 |
| **`https://github.com/axylol/line-mt4`** / **`line-mt5-debug`** / **`Nezarn/line-mt5-debug`** | `c836cd64` / `1b50897b` / `91397fb1` (PR #1) | 街机图形库接口与 **non-nv shader patch** 思路（解决非 NVIDIA 桌面显卡渲染差异） | Cg Toolkit 已停止维护，Switch 上统一转译 GLSL→DKSH |
| **`https://github.com/autorunhq/autorun`** / **`danfromtico/mesa-switch`** | `fa4a2258` | HOS JIT/内存/Mesa 接入参考 | 补丁 Mesa CSO 缓存两行修复 |
| **`https://github.com/jmpews/Dobby`** | `0932d69c` | x86 hook 参考依赖（Apache-2.0） | 仅作 PC Linux 参考基线 |
| **`https://github.com/xfangfang/wiliwili`** & **`xfangfang/borealis`** | `5f08b286` (GPL-3.0) | **7 组直接衍生核心文件**：`mpv_core`、`danmaku_core`、`video_view`、`video_progress_slider`、`recycling_grid`、`utils/*_helper`、`main.cpp` | 完整保留 GPL-3.0 归属与 `THIRD_PARTY_LICENSES.md` 声明 |
| **`https://github.com/open-ani/animeko`** | Kotlin 参考 | 镜像 `DandanplayClient.kt`（`X-AppId`+`X-Timestamp`+`X-Signature = Base64(SHA-256(...))`）、`AniDanmakuProvider` REST 契约与 Bangumi OAuth | **清洁室 C++ 重写**（`dandanplay_client`、`myani_client`、`bgm_auth`） |
| **开源 `ac2evo-converter` 跨代转换管线**（同类参考：`La-Shush-Performance/lsp-converter`、`WhoaThatCombo/AC-evo-content-manager-`） | 跨代 MOD 转换器 | **AC1 车辆 MOD → *Assetto Corsa EVO* 原生 `.kspkg` + `.json`**：官方 SDK protobuf 管线、共享轮胎索引、3D 网格拆分/PBR 映射、物理曲线转换、自动安装至 `%USERPROFILE%\Saved Games\ACE\mods\`；**尊重作者保护跳过受保护/加密第三方 `.kn5`** | 结合 `evo-converter/`（`48042fac`）完成四轮分离、玻璃/灯罩/镜面、2048² 雨刷烘焙、Cohtml 双屏 128 倍数视口与零售版全链路实测（详见第 15 章） |
| **`https://github.com/mago960806/latale-tools`** & **`winterver/LaTale_SPF_Viewer`** | 无许可 / GPL-3.0 | 独立 Python 与 C++ 解析器**交叉推导统一** LDT（`0x200C`/`0x220C`）、TBL（`0x64`）与 SPF（末尾 140 B 记录）；参考导出的 `ITEM.csv`/`MOBBASE.csv` 字段语义 | **不复制任何代码**，在 `tools/resource_parser/formats.cpp` 独立重写并注明来源 |
| **反面教材：`zdg-kinlon/LaTaleClient`** & **`Zxblll843192/LaTaleServer(-)`** | 无许可 | **明确否决！** 前者含商业反作弊绕过代码与闭源商业音频二进制，且依赖 VS2005+DX9 无法移植；后者带连字符为空仓（0 KB），不带连字符实为客户端源码 | **永久写入 ADR-0001：严禁克隆、引用、复制、链接！** |

---

### 四、开源许可证防火墙与清洁室工程纪律

把 GitHub 方案真正用进生产项目而不惹麻烦，必须严守 **5 条防火墙铁律**：

1. **进程级 GPL 隔离（参考 `AC-SWITCH` `acs-acd-unpack.exe`）**：当必须调用 GPL-2.0/3.0 工具（如 `data.acd` 解包器）时，将其编译为**独立可执行文件通过子进程调用**，绝不静态或动态链接进 MIT/宽松许可的 C++ 核心库，并随包附带 `acd-helper-source/` 对应源码与构建说明。
2. **接口重声明隔离（参考 `RR3` `eap_port/`）**：将参考仓库放在不参与构建的 `reference/` 目录（明确不在 `Makefile` 的 `SOURCES` 中）；适配器头文件自行重新声明，绝不整文件拷贝。
3. **公开格式规范学习 vs 清洁室独立实现（尊重第三方资产保护边界）**：仅参考公开容器结构与字段语义并在 `NOTICE.md` 致谢，解析/转换代码 100% 独立编写；对带有第三方作者加密/保护信封的 MOD 资产统一执行只读探测并 Fail-Closed 跳过。
4. **双模式清洁打包（`-CleanLoader` / 源码审阅版）**：仓库与开源审阅包绝不提交任何原游戏二进制、贴图、音频、固件或密钥（`.gitignore` 强制屏蔽）；发布版保留不含原版数据的 `-CleanLoader` 模式。
5. **全量第三方面单可审计**：每个可交付仓库根目录必须维护 `THIRD_PARTY_NOTICES.md` / `NOTICE.md` / `THIRD_PARTY_LICENSES.md`，记录 **组件名、上游 URL、固定 commit SHA、SHA-256、许可证文本与本地是否修改**。


---

### 补充专题：新项目立项首日“30 分钟技术摸底”操作剧本

无论是接到一款老 PC 赛车、一款 2005 年的 2D 网游、一款 Android 3D 手游、还是一台街机基板上的 Linux 程序，**在写第一行移植代码之前，先用 30 分钟按这份剧本完成摸底**，能帮你避开 90% 的战略级选错路风险。

#### 一、立项首日 7 项必答勘测表

1. **二进制身份鉴定（只读、不运行）**：
   - 计算主程序与核心动态库 SHA-256，确认准确版本与地区（如 `DIRT2` 的 `<target-exe-sha256>` vs `<other-build-sha256>`；`FH1` 的 base vs TU v4；`WANGAN` 的 `WMN5r`）。
   - 用 `file` / `readelf` / `objdump` / `inspect_game.py` 判断 CPU 架构（x86-32 / x86-64 / ARM32 / ARM64 / PPC / MIPS）、字节序、可执行格式（PE / ELF / XEX / APK）、以及是否加壳/含反作弊驱动。
2. **依赖与中间件清单**：
   - 枚举全部导入库：图形（D3D9 / D3D11 / GLES2/3 / Xenos / Cg）、音频（FMOD / Miles / OpenAL / XMA / OpenSL）、视频（Bink / WMV / MP4）、网络/DRM（GFWL / Steamworks / Cloudcell / XLive / 商业反作弊驱动模块）。
   - 立刻标出哪些组件**已有成熟 Switch 替代**（`SDL3`、`OpenAL Soft`、`minimp3`、`libmpv`、`DXVK`、`deko3d`、`mbedtls`），哪些需要**离线 stub/模拟**（如 `xlive.dll`、`Cloudcell`、`SkipAssetImpl`、`JVS`）。
3. **资产格式与解码后真实体积估算**：
   - 列出最大目录、总文件数（是否 >5,000 小文件需打包 `ACRP`？）、单文件最大值（是否 >`3.85 GiB` 需分卷或 FAT32 Multi-NSP？）。
   - **必须估算解码后 GPU 驻留**！参考 `ac-android` 实测案例：磁盘压缩包看似不大，解压为 RGBA8 后仅一辆车加一条小赛道就直冲 `526 MB`。
4. **GitHub 开源生态尽调（防“名不副实”陷阱）**：
   - 搜索同类引擎/同名游戏，**逐个核对仓库实际文件清单、最后推送时间、构建工具链与 LICENSE**，绝不凭仓库名或星数下结论（牢记 `LaTaleServer` 实为客户端/空仓、`LaTaleClient` 含反作弊与 VS2005 不可用的教训！）。
   - 提前规划许可隔离边界：哪些直接借用、哪些放 `reference/` 不编译、哪些走独立 GPL 子进程、哪些仅借鉴文档与协议设计然后清洁室重写。
5. **物理与时间模型核查**：
   - 游戏逻辑是变步长还是硬锁帧率（如街机 `59.94 Hz` 或拟真赛车 `333 Hz`）？明确记录暂停、掉帧、切后台时的时钟策略，确保不会把渲染卡顿变成慢动作或物理爆炸。
6. **最小垂直切片（MVP）定义**：
   - 把目标拆解为最薄的端到端穿透路径：**启动日志 → 可见首帧 → 主菜单 → 最小场景可操控（1 车/1 关/1 图）→ 音频连续 → 原子存档 → 正常退出 → 重进读档**。在 MVP 未跑通前，严禁沉迷于边缘功能或全量资源优化。
7. **PC 真值参考基线搭建**：
   - 若条件允许，保留一份合法PC/原平台可运行基线，用于采集 **渲染基准截图（对齐 FOV/曝光/PP）**、**物理遥测参考圈（如 `PHY-01`）** 与 **差分测试黄金输入（如 `DIRT2` Unicorn / `AC-SWITCH` 纹理顶层 mip 比对）**。

#### 二、不同游戏类型“从零到首帧”的推荐里程碑顺序

- **拟真/竞速 3D 原生重写（如 `AC-SWITCH`）**：格式探针与最小车/赛道烘焙 → 共享 GPU Arena → 333 Hz 固定步核心闭环 → 音频与手柄随速转向 → `ACRP` 与 `GenerationStore` 存档 → 渲染与碰撞分层优化 → 转换器与增量发包。
- **静态重编译 3D（如 `DIRT2` / `FH1_SWITCH`）**：Host Lifter 跑通与最小单测试 → 客体内存映射（`SVC 0x73/74/77`）与基础图形 stub → 进标题/菜单 → 首条赛道闭环 → Smart-TSO + Pure SSA + 原生 Hooks → 实机剖析与 Maxwell 着色器优化 → 预设矩阵与 FAT32 分包。
- **Android ARM64 `.so` 重托管（如 `RealRacing3-switch`）**：ELF 动态加载与符号表统计 → Bionic↔Newlib 最小原子/pthread 补齐 → Fake JVM 与离线 Cloudcell/跳过缺失资产 → FMOD 音频泵与 `profile.dat` 操控解锁 → 着色器注入与 3 级 `stat` 缓存 → 日志静默与 Pinned 启动加速 → `-CleanLoader` 干净打包。
- **2D MMORPG / 经典客户端重制（如 `LaTale-Switch`）**：独立格式探针交叉验证（`SPF`/`LDT`/`TBL`）→ 单张地图与角色帧渲染 → NEON Block-Linear 720p 显示输出 → 地图流送与 `64 MB` 驻留硬上限 → 对话预排版与 45-tick 异步存档 → 完整离线玩法闭环。
- **街机 Linux i386 动态翻译（如 `WANGAN_SWITCH_STARTER`）**：只读 ELF32 鉴定与 JVS Fuzz → 自研加载器/TLS 与 Box64 Arena 启动 → `59.94 Hz` 时钟与自适应跳帧 → Cg→GLSL→DKSH 去重 → 内存预算分离（防 `ENOMEM`）→ 1+4 DLC 5×NSP 打包。
- **流媒体/工具类软件（如 `ani-switch`）**：`borealis` UI 骨架与系统共享 CJK 字体 → `cpr`/`curl`/`mbedtls` 网络与 OAuth/签名 → `libmpv` 硬解与 3 错降级 4 线程 NEON → `24 MiB / 6 MiB` HLS 缓冲与弹幕时钟平滑 → 异步封面池与 JSON 轻量持久化。


---

### 补充专题：核心 GitHub 上游参考模块深度拆解（可直接对照落地）

上一节给出了仓库全景索引，这里进一步把 **最常被新 Switch 移植项目复用的 5 个 GitHub 上游机制** 拆解到文件名、函数名与协议级别，让你拿来就能直接动手复刻或借鉴。

#### 一、Android 手游重托管：`EapRules/realracing3-native-arm` 9 大模块落地细则

| 模块 | 上游关键文件路径 | 解决的致命卡点与精准机制 | 复用到其他 Android 手游时的通用性 |
| --- | --- | --- | --- |
| **1. Fake JVM** | `jni/jni.cpp`, `jni/class_registry.cpp`, `jni/classes/*.cpp` | 完整伪造 `ClassRegistry`、`ManagedMethod` 表、`NativeMethod` 表与 `String/Object/ClassLoader` | **极高**：几乎所有 C++ + JNI 手游都需先过 `JNI_OnLoad` 与类查找 |
| **2. Cloudcell 离线兼容层** | `jni/classes/cloudcell_compat.cpp`, `cc_services.cpp`, `cc_http_request.cpp`, `cloudcell_defer.cpp` | `get_network_connectivity()` 返回 `0` 强制走本地缓存；`post()` 异步回调 `errorCallback(ptr, 0)`；延迟队列防重入 | **极高**：移植任何带登录/广告/内购/推送 SDK 的手游时照此建离线 facade |
| **3. 缺失资产跳过钩子** | `src/rr3_asset_patch.cpp`（Hook `_ZN20AssetDownloadService13SkipAssetImplEPKc`） | 实测 **99.6%** 的“缺失字节”是其他 GPU（Tegra/Adreno/PowerVR）的纹理变体！文件不存在则返回 `1` 跳过，消除 **"No WiFi" 永久冻结** | **极高**：多 GPU 纹理包分发的 Android 游戏必查下载检查函数 |
| **4. 操控解锁补丁** | `src/rr3_control_scheme.cpp` | `profile.dat` 为 124 B 裸 dump（无头/校验/加密），offset `20=7`（`Wheel_Manual`）、offset `24=0` | **中**：说明存档往往只是简单定长结构，改 1 字节就能解锁完整手柄操控 |
| **5. FMOD 音频泵** | `src/rr3_fmod_pump.cpp` | 导出 `fmodGetInfo`（0=采样率, 1=缓冲长度, 2=缓冲数, 3=1, 4=声道）与 `fmodProcess` 写入 PCM16 | **极高**：凡用 Android 版 FMOD Ex 的游戏几乎都缺自有播放线程 |
| **6. Bionic 符号与原子表** | `src/symtab_bionic.cpp`, `symtab_libm.cpp`, `symtab_pthread.cpp` | 手写 `__atomic_cmpxchg`（**返回 0 为成功！**）与 `__atomic_inc`/`dec`（返回旧值） | **极高**：所有 Android `.so` 重托管必须首先对齐的 ABI 地雷 |
| **7. ARM64 两步跳板** | `loader/so_util_arm64.cpp` | `guest → patch arena → host` 两步 trampoline，突破 ARM64 `±128 MiB` `B/BL` 分支距离限制 | **极高**：Switch 大地址空间下几乎必用 |
| **8. 存档无点文件名崩溃修复** | `src/rr3_savefile_patch.cpp` | `SaveManager::CreateTempFileWithSaveGame` 对无点名调 `rfind→npos→substr` 抛 `out_of_range`，改为 `movhi` clamp | **低**：但提醒遇到首存即崩先查字符串 `npos` 边界 |
| **9. GL Vendor Stubs** | `src/symtab_gl_stubs.cpp` | 为未实现的 GL 扩展指针返回安全空桩，防止客体直接跳转 `NULL` 崩溃 | **极高**：所有 GLES 重托管标准防呆措施 |

#### 二、Xbox 360 / 街机 / 弹幕客户端的三大直接复用机制

1. **`rexglue/rexglue-sdk` 上游 5 大关键 PR 协同逻辑（`FH1_SWITCH`）**：
   - `#444`：Switch 平台构建与底层对接 PR（由本工作区直接提交）。
   - `#463`（E1）：将 1 ms 轮询的 POSIX `WaitMultiple` 替换为每线程事件驱动等待对象，音频 CPU 直接 **−9–12%**。
   - `#466`（E4）：跨基本块标签保留 Carry Flush 状态，砍掉 29%（12,233/42,445）条件禁用，音频指令数 **−6%**。
   - `#467`（E5）：严格按 PowerPC ABI 管理 CR 局部变量（仅写回 `cr2–cr4` 且调用不重载），实现渲染 **−11%**、模拟 **−12%**、进程 **−7%** 且二进制 **−9%**（对比朴素全同步方案反而膨胀 +13 MB 的巨大反差！）。
   - `#498`：ShiftGlue 只在**未处理**故障时解析 `/proc/self/maps`，实测直接将 FH1 帧率从 **`41.4 → 49.3 fps`**（p99 `32.8 → 26.8 ms`）。
2. **`axylol/fivedxp` + `ptitSeb/box64` 街机协议与动态翻译协同（`WANGAN_SWITCH_STARTER`）**：
   - `fivedxp`（`38271e3b`）明确给出了 `WMN4` 1.10.08 与 `5DX+` 2.20.02 的 **`jvs.cpp` 协议队列与缓冲边界**、`readv` 转发、以及 `config.toml` 读卡模式默认值；配合 `Nezarn/line-mt5-debug` PR #1（`91397fb1`）理解非 NVIDIA GPU 着色器差异。
   - 移植到 Switch 时，必须把 `fivedxp` 的桌面假设（`-m32`、x86 Dobby hook、Cg Toolkit）彻底剥离，改用自研 ELF32 加载器 + `Box64` v0.4.4 ARM64 DynaRec + `Cg→GLSL→DKSH` 去重管线。
3. **`open-ani/animeko` 协议镜像（`ani-switch`）**：
   - 弹幕签名公式直接镜像 `DandanplayClient.kt`：`X-AppId` + `X-Timestamp` + `X-Signature = Base64(SHA-256(appId + timestamp + path + appSecret))`；
   - `myani_client` 镜像 REST 契约（而非 WebSocket）；`bgm_auth` 镜像 Bangumi OAuth 流程（配合 `mbedtls` AES-CTR_DRBG 生成 PKCE）。由于 `animeko` 为 Kotlin 实现，Switch 端全部是干净的 C++ 清洁室重写。

#### 三、如何正确评估并引用一个新的 GitHub 移植参考仓库？（6 步审计法）

下次想从 GitHub 借鉴别人的 Switch 移植经验时，按顺序执行这 6 步（以 `AC-SWITCH` 审计 `StevensND/nfsmw-nx` 和 `LaTale-Switch` 审计 `zdg-kinlon/LaTaleClient` 为范本）：
1. **锁死具体 commit SHA**：绝不写“参考了某仓库最新代码”，因为上游随时可能重构或删库；固定 commit 并记录审阅日期。
2. **先验架构是否真匹配**：`nfsmw-nx` 用 ReXGlue 把 Xbox 360 PPC `default.xex` 转成 AArch64，它的方法论（测量/帧槽/持久任务队列/未剥离 ELF+PGO）能借，但**绝对不能把它的 PPC 转换器套用到 Windows x64 `acs.exe` 上**！
3. **核查真实目录清单防“名字骗人”**：至少实际读取根目录文件列表与 `CMakeLists.txt` / `README` / 关键头文件，排除空仓、伪服务端与仅含反作弊源码片段的陷阱仓库。
4. **逐文件核查许可证与商业组件**：注意混合许可证仓库（如 `nfsmw-nx` 应用 GPL-3.0 + SDK BSD-3-Clause + Mesa MIT；`Autorun` 多许可证混存），**严禁把整棵树当成单一许可证**；遇到闭源商业音频 DLL 或商业反作弊模块立刻标红禁止引入。
5. **区分“直接复制”“协议重写”与“方法论借鉴”**：在 `NOTICE.md` / `THIRD_PARTY_NOTICES.md` / `THIRD_PARTY_LICENSES.md` 中清晰归类，保留原始版权声明与修改边界。
6. **必须在本项目同场景独立重测**：别人的帧率、时间戳比例、驱动分配成本（如 NVK vs `deko3d`）和内存数字只属于**别人的游戏与平台**，绝不能直接当成本项目的性能承诺！


---

<a id="chapter-15"></a>

## 第 15 章：15 · MOD 兼容性架构与 PC→Switch / 跨世代 MOD 转换工程全书

## MOD 兼容性架构与 PC→Switch 跨端/跨引擎 MOD 转换工程全书

PC 游戏之所以生命力持久，很大程度在于海量的社区 MOD（车辆、赛道、贴图、物理、界面、脚本）。但在 Nintendo Switch 上直接丢进一个 PC MOD 文件夹几乎必死：**显存爆表、小文件拖死 SD 卡、物理数据冲突、加密模型无法渲染、音频 `.bank` 无 FMOD 运行时、甚至脚本语言根本不存在**。

本章完整记录本工作区落地的 **三大实战体系**：
1. **通用 Switch MOD 兼容架构 6 大铁律**；
2. **PC *Assetto Corsa*（AC）MOD → `AC-SWITCH` 双轨转换与机内原子导入全流程**（注：口语/语音转写有时会把 “AC / Assetto Corsa” 误听为 “Ace Attorney”，本工作区实证的 PC→Switch 车辆/赛道 MOD 转换链路为 `AC-SWITCH` 与 `RealRacing3-switch` 两套真实生产系统，全部工程模式可直接推广至其他游戏）；
3. **跨游戏跨引擎 MOD 移植巅峰案例：PC *Assetto Corsa*（标准 `.kn5`）→ *Real Racing 3*（Switch）完整转换器（`v0.35.0`）**；
4. **跨世代引擎 MOD 转换标杆：PC AC1 → *Assetto Corsa EVO* 原生 `.kspkg` 9 步流水线与 10 大实测陷阱**。

---

### 一、Switch 移植 MOD 兼容架构 6 大铁律

| 铁律 | 核心工程要求 | 反面教训 |
| --- | --- | --- |
| **1. 原 MOD 绝对只读** | 输入目录/ZIP 永远只读打开；所有解包、网格切分、贴图转码、临时文件与备份一律落在隔离工作区（如 `ac_switch_mod_jobs/`） | 直接原地覆写用户 MOD，一旦中途断电/取消就把原文件毁了 |
| **2. 原子双 `rename` 事务与断电恢复** | 新版本完整验证通过后，才执行“旧目录→备份、新目录→正式槽位”切换；启动时自动运行 `recover_native_mod_imports()` 修复双 rename 之间的异常中断 | 转换一半崩掉导致玩家连原本能玩的旧车都丢了 |
| **3. 物理/数据冲突显式仲裁** | 当 `data/`（散装）与 `data.acd`（归档）同时存在且物理 INI/LUT 重叠时，**严禁静默猜一个**；必须弹出/要求用户显式指定 `--physics-source loose|archive` 并写入转换报告 | 静默混读导致车辆动力/悬挂完全错乱且无从排查 |
| **4. 机内 vs PC 容量分流** | Switch 掌机堆有限，超预算资产（如单 KN5 `>96 MiB` 或整车 `>256 MiB`）必须拦截并返回 `needs_pc=true` 引导玩家在电脑上转换 | 强行在 Switch 上解析超大 desktop KN5 直接 OOM 闪退 |
| **5. 严格验证与边界诚实** | 报告必须明确列出**已转换项、跳过项、不支持项（如 CSP Lua / 原始赛道未接入 / 离线音频网格限制）**；失败项绝不伪装为完整可玩包 | 宣称“拖入任何 PC ZIP 都能直接玩”，结果半数车无声/缺路面 |
| **6. 版权与许可证隔离** | 不随包分发原版 FMOD DLL、原游戏声库或密钥资产；GPL 解包器（如 `acs-acd-unpack.exe`）走独立子进程隔离 | 把 GPL `acd.py` 或商业 `fmod64.dll` 直接打进便携核心包 |

---

### 二、PC *Assetto Corsa* MOD → `AC-SWITCH` 双轨转换与导入全流程

`AC-SWITCH` 建立了 **“PC Windows 便携转换器” + “Switch 游戏内原生导入菜单”** 两条互补链路，覆盖从轻量新车到重度加密/带 `.bank` 原音的各类 MOD。

#### 2.1 Windows 便携转换器 `acs-converter-0.3.0-win64` 架构

整个便携包免安装、无需用户自备 Python，目录结构与职责严格解耦：

```text
acs-converter-0.3.0-win64/
  acs-convert.exe             # 零第三方依赖 C++17 核心（仅 vendored stb_image.h v2.30）
  acs-converter-gui.exe       # 原生 Windows GUI（拖入目录/ZIP、冲突选择、进度与取消）
  acs-mod-worker.exe          # 冻结 Python 工作器（含 ZIP 解包、冲突检测与音频离线录制）
  acs-acd-unpack.exe          # 独立 GPL 子进程：解包 data.acd（源码附于 acd-helper-source/）
  libstdc++-6.dll / libgcc_s_seh-1.dll / libwinpthread-1.dll   # GCC 运行时递归审计产物
  START_CONVERTER.cmd / START_CLI.cmd   # 必须 ASCII + CRLF！
  package.manifest / runtime-dependencies.json / VERSION
  THIRD_PARTY_NOTICES.md / WINPTHREADS-LICENSE.txt / GCC-RUNTIME-EXCEPTION.txt / GPL-3.0.txt
```

**五个不可妥协的工程细节**：
1. **MinGW 递归 PE 依赖审计**：早期只查 `acs-convert.exe` 直接依赖，漏掉了 `libstdc++-6.dll` / `libgcc_s_seh-1.dll` 传递依赖的 `libwinpthread-1.dll`（`0.2.3` 修复）。构建脚本必须用 `objdump -p` 递归遍历全部 EXE/DLL 导入图，并在**不含开发工具的干净 Windows `PATH`** 下完成自检。
2. **启动脚本必须 ASCII + CRLF**：旧 `.cmd` 含 UTF-8 中文 + 裸 LF 导致双击直接乱码报错（`DATA-05`）。正确做法是 `.cmd` 纯 ASCII+CRLF、正确引用含中文和空格的路径、子进程退出立刻打印退出码。
3. **Windows UTF-8 中文路径终极修复（`core/utf8_path.hpp`）**：当控制台代码页是 `65001` 而系统 ACP 是 `936`（中文 Windows 极其常见！）时，`std::filesystem::path(const std::string&)` 会把 UTF-8 当 GBK 解析并抛出未捕获的 `filesystem_error`！修复方案：
   - CLI 端用 `-municode` 开启 `wmain`，读 **UTF-16** 命令行显式转为 UTF-8（`cli/argv_utf8.cpp`）；
   - Core 端统一通过 `core/utf8_path.hpp` 的 `std::filesystem::u8path` 构造路径，零平台头文件、零新增链接依赖。
4. **标准转换命令与状态机**：
   ```powershell
   # 完整车辆转换（自动检测 data/ 与 data.acd 冲突，显式择一）
   START_CLI.cmd convert --input "<input-dir>/vehicle_mod.zip" --output "<output-dir>" `
     --physics-source archive --no-audio

   # 直接操作已选定物理源的工作目录（支持 --json 输出 JSONL 事件流）
   acs-convert.exe scan   "<input-dir>/vehicle_mod" --hash
   acs-convert.exe plan   "<input-dir>/vehicle_mod" --full-car --source-quality --profile switch_desktop_224mib
   acs-convert.exe convert "<input-dir>/vehicle_mod" --out "<work-dir>" --full-car --source-quality --profile switch_desktop_224mib
   acs-convert.exe validate "<work-dir>/<job_id>"
   acs-convert.exe export   "<work-dir>/<job_id>" --out "<sd-staging-dir>"
   ```
   - 预设 `--profile switch_desktop_224mib` 保留源尺寸与作者已有编码 DDS mip；明确声明 **224 MiB 是估算预算而非实机帧率承诺**。
   - **原始赛道完整烘焙**未接入该 GUI，检测到原始赛道会直接报错拒绝，绝不产出残缺包。
5. **离线 FMOD `.bank` → `switch_audio.acsa` 音频捕获**：
   - 绝不随包分发 `fmod64.dll`、`fmodstudio64.dll` 或 `common.bank`。
   - 运行时只读取**用户显式选择的本机原版 AC 目录**中的 FMOD DLL + `common.bank` + MOD 自己的 `.bank` / `GUIDs.txt`。
   - 在有限的 **转速 × 负荷网格** 上离线录制真实原版事件 PCM，封装为 `switch_audio.acsa`。
   - **能力边界诚实声明**：不能替代原版实时 FMOD 混音、空间化与任意作者脚本；未核对单位的电机事件会明确拒绝；`--no-audio` 仅适用于更新已有有效 `switch_audio.acsa` 的同名车辆！

#### 2.2 Switch 游戏内原生 MOD 导入器（`mod_import_menu.cpp` + `native_mod_import.hpp`）

对于尺寸合理的车辆 MOD，玩家可直接放在 `sdmc:/switch/Assetto Corsa/mods/{cars,tracks}/<id>/` 内，在游戏内一键导入。关键设计如下（逐条来自实测源码）：

1. **容量硬阈值防 OOM（`NativeModImportLimits`）**：
   ```cpp
   struct NativeModImportLimits {
       std::size_t files = 32768;
       std::uint64_t file_bytes = 8ull * 1024 * 1024 * 1024;
       std::uint64_t total_bytes = 16ull * 1024 * 1024 * 1024;
       // The portable car converter parses a whole KN5. Large desktop assets
       // must be converted on the PC instead of exhausting the game heap.
       std::uint64_t conversion_kn5_bytes = 96ull * 1024 * 1024;
       std::uint64_t car_kn5_total_bytes = 256ull * 1024 * 1024;
   };
   ```
   超出 `96 MiB` 单 KN5 或 `256 MiB` 整车总额时，立刻返回 `needs_pc = true`，避免在游戏进程内爆堆崩溃。
2. **独立 `1 MiB` 线程栈后台导入**：
   ```cpp
   // Conversion never runs on the presentation/input thread. A separate
   // explicit 1 MiB stack also avoids the libnx default small-thread-stack
   // limit while parsing nested source data.
   Result rc = threadCreate(&worker, run_job, &job, nullptr, 1024 * 1024, 0x2c, -2);
   ```
   导入期间 UI 线程持续保持 60 FPS 刷新进度条与 stage 文本，按 **`B` 键可安全协同取消**（保留原始目录与旧版本内容）。
3. **同名替换二次确认与备份**：如果目标 ID 已安装（`candidates[selected].installed`），UI 强制弹出确认框；只有完整校验通过后才替换，并将旧目录保留在 `ac_switch_mod_jobs/` 备份目录，供异常断电后由 `recover_native_mod_imports()` 恢复。

---

### 三、跨游戏跨引擎 MOD 移植巅峰案例：PC AC（标准 `.kn5`）→ *Real Racing 3*（Switch）

`RealRacing3-switch` 沉淀了一套工业级标准的 **跨引擎 3D 资产只读探测 + 几何/贴图/物理格式转译 + 独立几何判据校验 + VFS Overlay 对接** 全流程（`AC2RR3Converter-v0.35.0.exe`）。即使目标游戏本身完全不是 AC，也能把 PC 社区合法未加密的高精度车模与赛道无缝搬进 Switch 的 *Real Racing 3*（在 `v0.43.7` 模块化插件版中已稳定支撑 **242 台车辆 + 305 条赛道**）。

#### 3.1 容器只读预检与受保护资产 Fail-Closed 边界

1. **标准 `sc6969` `.kn5` 头与尾部扩展信封探测**：
   - 转换器首步以只读方式校验魔数 `sc6969`、版本号、材质与贴图字典以及层级网格节点树。
   - **尊重作者保护边界（Fail-Closed）**：若在文件尾部检测到第三方作者保护/加密扩展信封，转换器明确将其标记为 `PROTECTED_SKIPPED` 并安全退出（绝不输出顶点扰动或占位贴图的损坏半成品）；同时对仅包裹在非标扩展外套内但内部实为标准 `FBX`/无保护载荷的特殊资产（如部分维修区摆件）做精确区分，避免误报错。
2. **网格切分、贴图转码与容器级校验**：
   - **`.m3g` 32,000 顶点硬上限自动切块**：目标引擎单个 `.m3g` 网格块索引上限为 `32,000` 顶点，转换器按材质组自动切分超限高模，并对每个产出的 `.m3g` 重新计算校验 **Adler32**。
   - **`.dxt.dds.z` 纹理转码**：将源 PNG/DDS 统一重编码为 Switch GPU 友好的 DXT 压缩 mip 链并封装 zlib 流（`.dxt.dds.z`），回读验证 100% 可解压且尺寸/格式对齐。

#### 3.2 独立几何真值判据与物理参数自动映射

- **严禁依赖“自洽残差”，必须使用独立几何判据**：
  - 任何坐标系变换（左手系↔右手系、轴交换、UV 翻转）若只检查内部往返残差，即使镜像翻反了也会“自洽通过”。
  - **两项独立真值门禁**：① **法线与三角形绕向（Winding Order）一致率**必须接近 **`~100%`**（若跌至 `~50%` 或全面反转说明法线/绕向失配）；② **主车身包围盒尺寸与独立碰撞体 `collider.kn5` 交叉核对**（例如实测转换后车身宽 `2.6015 m` vs 碰撞体 `2.5958 m`，偏差仅 **`5.7 mm`**）。
- **整车端到端验证标杆（66 网格 / 39 贴图样本）**：
  - 贴图 **39/39**、网格 **66/66**（`118,238` 顶点 / `179,773` 三角）；从原车 `data/` 自动提取物理参数（如质量 `kg`、马力 `bhp`、扭矩 `Nm`、驱动形式 `RWD/AWD/FWD`、极速 `km/h`）；
  - 产出标准 RR3 车模包（37 文件 / `19,436,895 B`，含 `21/21` `.dxt.dds.z`、`11/11` `.m3g` 全部通过 Adler32 + 32k 顶点门禁），打包 EXE 与 Python 参考管线 **同名同尺寸 0 差异**。

#### 3.3 Switch 端 `mod_manager.cpp` 对接与双独立 EXE 防呆设计

产物直接解压到 `sdmc:/switch/rr3-native-rehost/mods/{cars,tracks}/<id>/`，按 overlay 机制覆盖原车/原赛道槽位：
- **车辆侧 `mod.json`**：`id`、`name`、`donor`（映射至 `files/.depot/vehicles/<donor>/`）、`power_scale`（夹限 `0.35–3.0`）、`brake_scale`（`0.45–2.5`）、`top_speed_kmh`（`70–480`）、`physics.{mass_kg,bhp,torque_nm,brake_torque_nm,drivetrain}`（端口采用扁平文本扫描，嵌套键同样可取）。
- **赛道侧 `mod.json`**：`donor_folder`（如 `Brands_Hatch`）、`donor`（如 `hatch-indy` → `gamemodes/hatch-indy.evt`）、`donor_track_id`（槽位 ID，如 `22`）、`length_m`（**细节坑**：端口 `extractJsonInt` 用 `strtol` 整数截断，`3194.6` 会被读成 `3194`！）。
- **双独立 EXE 防误操作**：通过环境变量 `AC2RR3AppMode` 锁死生成车辆专用与赛道专用独立转换入口，喂错资产类型直接退出码 `2`，杜绝产出半成品。

---

### 四、其他项目 MOD / 扩展包 / 覆盖层方案与通用 10 条设计清单

| 项目 | 扩展 / 覆盖机制 | 关键设计要点 |
| --- | --- | --- |
| **`DIRT2`** | VFS 内存覆盖 9 份 EGO XML + 独立 DLC RomFS 挂载 | 完全不改原版游戏文件；画质调优与 DLC 资源可随时无损回滚 |
| **`FH1_SWITCH`** | Title Update v4 双地址宏 + Multi-NSP DLC | `kV4 ? v4_addr : base_addr` 同时兼容原版与 TU v4；>4 GiB 资源切为双 NSP 绕开 FAT32 限制 |
| **`dust2-switch`** | `cstrike` 散文件/地图/ZBot 目录覆盖 | 保留标准 PC 目录层级，玩家可直接放入兼容地图与脚本 |
| **`LaTale-Switch`** | 外部合法 SPF/LDT/TBL 目录挂载 + 格式探针 `lt_probe` | 不分发任何原版游戏包，仅靠探针验证用户合法输入版本 |
| **`RealRacing3-switch`** | `files/.depot/` VFS overlay + RC4 133 步 plist 双档配置 | 支持 `--activate` 写入 `rr3-switch.conf` 的 `active_car_mod=<id>` 开机即生效 |

#### 通用 PC→Switch MOD 转换器 10 条验收清单
1. 输入只读、工作区隔离、输出与输入严禁同目录。
2. 遇到压缩包先检查路径穿越与目录嵌套；冲突数据（如 `data/` vs `data.acd`）显式仲裁并落入报告。
3. 坐标系与网格转换必须有**独立于转换实现本身的几何真值判据**（如法线-绕向一致率、包围盒尺寸与碰撞体对照）。
4. 对受第三方保护/加密的 MOD 资产执行 Fail-Closed 跳过；任何降级/近似几何处理必须默认关闭并在报告显著标注 `APPROXIMATE`。
5. 转换产物按目标平台格式做容器级校验（如 `.m3g` Adler32+32k 顶点上限、`.dxt.dds.z` 可解压、`.acsa` 事件名检查）。
6. 超出 Switch 堆预算的资产自动分流至 PC 转换器（`needs_pc`）。
7. Windows 便携包：纯 ASCII+CRLF `.cmd`、`wmain` + `u8path` 支持中文/空格路径、`objdump -p` 递归审计全部 DLL、在无开发工具 `PATH` 下跑通自检。
8. 机内导入器必须走独立 ≥1 MiB 线程栈，支持进度回报与 `B` 键安全取消，原子双 rename 切换 + 启动断电恢复。
9. 明确告知并诚实列出能力边界（不支持的 Lua/脚本/实时混音/原版赛道烘焙）。
10. 随包保留 `package.manifest`（SHA-256）、第三方许可文本及 GPL 辅助工具对应源码。


---

### 补充专题：把 PC MOD 转换方案推广到任意其他游戏的通用架构模板

虽然本章以 `AC-SWITCH`（PC *Assetto Corsa* → Switch *Assetto Corsa*）和 `RealRacing3-switch`（PC *Assetto Corsa* 标准 `.kn5` → Switch *Real Racing 3*）两大真实生产系统为蓝本，但背后的工程模式完全可以平移到**任何支持社区 MOD 的 Switch 移植游戏**（例如赛道/车辆包、角色皮肤、地图模组、多语言本地化包、高清纹理包、语音包、或轻量脚本扩展）。

#### 一、四阶段通用转换管线（`Probe → Normalize → Convert → Verify`）

设计任何一个新的 PC→Switch MOD 转换器时，强烈建议直接复用 `acs-convert` 的 **4 阶段无状态流水线**，并让每个阶段输出结构化 JSONL 事件流（GUI 与 CLI 共用同一套后端工作器！）：

1. **阶段 1：只读探测（`scan` / `probe`）**
   - 识别输入类型（单目录 / ZIP 压缩包 / 单文件 / 错误资产类型立即返回退出码 `2`）。
   - 检查 ZIP 安全边界（禁止 `..` 路径穿越、检测多一层冗余包装目录并自动剥离）。
   - 识别容器魔数与保护状态；受保护资产明确归类跳过，而无保护载荷的标准容器绝不误报错误。
   - 检测双来源冲突（如 `data/` 与 `data.acd` 同时存在、散装覆盖层与打包归档重叠），记录清单供下一步显式仲裁。
2. **阶段 2：规划与预算评估（`plan`）**
   - 根据目标 Switch 端口的能力矩阵（例如是否支持某些扩展着色器、是否有音频离线捕获环境、最大顶点/纹理限制）输出一份可读的**兼容评估报告**。
   - 明确划分三大集合：**完全支持项**、**降级/近似转换项（需用户显式勾选）**、**不支持/缺失项（如 CSP Lua、未核对单位的电机事件、受保护第三方包）**。
   - 若涉及超过 Switch 机内转换堆阈值的资产（如 `>96 MiB` 单模型或 `>256 MiB` 整包），立刻标记 `needs_pc` 建议在 PC 端执行。
3. **阶段 3：隔离转换（`convert`）**
   - 所有解包、贴图转码、网格切分（如 `.m3g` 的 `32,000` 顶点上限）、音频离线采样全部放在独立的临时作业目录，且缓存键严格绑定全部转换参数防止命中陈旧产物。
   - 几何与贴图转换必须通过**独立真值闸门**（容器头校验、绕向一致率、包围盒尺寸合理性）。
   - 支持优雅取消标记（GUI 按钮 / Switch `B` 键 / CLI `--cancel-after`），取消时立即清理半成品作业并保持原输入和旧版本完好无损。
4. **阶段 4：容器回读校验与原子导出（`validate` → `export` / `install`）**
   - **必须由转换器反向读回刚刚生成的目标文件**，验证容器头、校验和（如 Adler32 / CRC32 / SHA-256）、尺寸、顶点数、纹理能否正常解压、引用表（如 `mod.json` 的 `donor`/`chunks`/`textures`）与实际文件一一对应。
   - 生成目标 SD 根目录结构与 `manifest.json`；若涉及工具自身升级，保留 `.backup/` 支持一键 `rollback`。

#### 二、针对跨引擎 MOD 移植的 4 个隐藏细节陷阱

1. **元数据解析类型失配**：转换器写出的 JSON 字段必须逐个对照 Switch 端 C++ 解析源码核验！如 `RealRacing3-switch` `mod_manager.cpp` 里 `extractJsonInt` 对 `length_m` 调用 `strtol`，导致 `3194.6` 被截断为整数 `3194`；端口采用扁平扫描读取嵌套 `physics` 键时，还必须防范不同对象里出现同名字段被误命中。
2. **母体槽位（Donor）映射与物理缩放夹限**：跨引擎移入一辆新车/赛道时，必须显式绑定目标游戏的母体槽位（`donor` / `donor_folder` / `donor_track_id`），同时核实目标端口对 `power_scale`（`0.35–3.0`）、`brake_scale`（`0.45–2.5`）、`top_speed_kmh`（`70–480`）的夹限范围，防止夸张数值在目标物理引擎里导致翻车或飞天。
3. **小网格几何校验的降级标注**：当某些微型摆件子网格仅含二十余个顶点时，三角形数量不足以做统计性的法线-绕向投票；此时应结合贴图与父节点包围盒校验，并在报告里坦诚注明“小网格免统计投票”。
4. **便携 Windows 交付包的“零开发机依赖”验收**：打包结束后，在一套**只含 Windows 系统目录的干净 `PATH`** 下分别执行 GUI 自检、CLI 自检、工作器自检和 GPL 辅助进程自检，核对 `package.manifest` 中每个文件的 SHA-256、字节数与相对路径。这一步能抓出 99% “在我电脑上双击能开、发给别人就报缺 `libwinpthread-1.dll`”的尴尬事故！


---

### 补充专题：`AC-SWITCH` 便携转换器 `acs-convert.exe` 全套命令与退出码契约速查

| 命令 | 职责 | 关键行为与约束 |
| --- | --- | --- |
| **`scan <path> [--hash]`** | 只读扫描 | 永不写磁盘；输出内容识别与哈希 |
| **`plan <path> --full-car ...`** | 规划与能力评估 | 列出找到/缺失依赖、能力裁决、`BLOCKING` 问题与降级选项菜单 |
| **`convert <path> --out <dir>`** | 隔离转换 | 配合 `--physics-source auto|loose|archive` 与 `--no-audio`；支持 `--cancel-after <n>`（退出码 **`40`**） |
| **`validate <job_dir>`** | 运行时回读校验 | 发布前自动执行，检查产出容器合法性与引用闭环 |
| **`export <job_dir> --out <dir>`** | 导出待拷 SD 目录 | 封闭文件集：仅导出 `manifest.json` 声明且逐文件复核哈希的成员 |
| **`install <pkg> --target <dir>`** | 工具自身原地更新 | 覆盖前打印完整差异清单，保留 `.backup/` 供 `rollback <target>` 回滚；**严禁指向游戏内容目录** |
| **`doctor` / `version` / `capabilities`** | 环境诊断 | `--json` 仅向 stdout 输出 JSONL，诊断文本走 stderr |

*(附：`AC-SWITCH` 转换器单元测试与打包脚本 `converter/packaging/build-package.ps1 -Verify <extracted-dir>` 可随时离线复核完整 `package.manifest`！)*


---

### 补充专题（重磅）：AC1 MOD → *Assetto Corsa EVO*（`ac2evo-converter`）全链路转换工程实战

除了 PC→Switch 转换（`AC-SWITCH` 与 `AC→RR3`），本工作区在 **`evo-converter/`**（以及开源工具 **`ac2evo-converter`**）完整跑通了 **PC AC1 车辆 MOD → PC *Assetto Corsa EVO* 0.10 原生 `.kspkg` + `.json` 车包** 的工业级全链路（代表作：`vehicle_mod_candidate_p20`，最终实测交付版 **`48042fac`**，**323 个资源，683 MiB**，已通过 Steam 零售版 `0.10.0+release.105` 车库/晴天/雨天/双屏/灯具/后视镜/雨刷全套实测）。

这套方法论可直接类推到**任何“老一代 MOD 生态 → 新一代官方 SDK/Protobuf 引擎”的自动转换器开发**（包括 AC1→AC EVO、PC→Switch、老版本游戏→新重制版）。

#### 一、AC1 → AC EVO 转换管线总览（9 步严格依赖顺序，禁乱序覆盖）

| 步骤 | 模块 / 脚本（`evo-converter/`） | 核心职责与产出 | 为什么必须严格按此顺序 |
| --- | --- | --- | --- |
| **1** | `staging_pkg` / `tools/build_base.py` | 初次 AC1 → EVO 转换，解出 **273 项**原生 SDK 资源与基础 `.kspkg`/`.json` | 冻结上游基准，后续每一层只叠增量且可逐字节复现 |
| **2** | `dynamics/make_dynamics.py` → `cockpit/build_overlay.py` | 合并 **24 份**原生物理 protobuf（`.car`/`.tyre`/`.coilover`/`.gearbox`/`.curve`），再叠 **35 份**座舱/驾驶员/方向盘/踏板/雨刷/照明/显示资源 | 物理与座舱分离，保留输入 `.actor` 中的摄像机与非本模块字段 |
| **3** | `wheelqa/repair_wheels.py` → `infotainment/build_center.py` | 修复四轮静态/高速网格材质槽与涂装归属；接入三页原生 Cohtml 车机（行车/圈时/轮胎），用 `patch_actor_bytes()` 定点改 `.actor` | 先修正轮圈再改车机显示字段，避免整体覆盖丢失前层配置 |
| **4** | `tools/body_paint.py` → `tools/author_native_test.py` | 绑定 4K `4096×4096` **BC7** 13 级 mip 钢灰车漆，写入编辑器加速测试配置 | 单独锁定外观贴图与原生测试元数据 |
| **5** | `compat/patch_mesh_streams.py` | 为 **11 份网格、21 档 LOD** 补齐第 **3、4 组全零 UV**（`+17,264,237 B`） | 对齐官方 GR86（76 档）与样车前轮的四组 UV 约定；几何全部定稿后再跑！ |
| **6** | `compat_cockpit/{led_only,animations_only}` | 应用 1 份 LED 系统（26 项过滤参数、3 级主灯）与 7 份原生动画（基础姿势 201 帧，踏板/拨片 22 帧） | 按输入/输出 SHA-256 逐份校验应用 |
| **7** | `compat/wheels/split_tyres.py` | **分离四条独立可视轮胎与轮圈**（生成 20 份车轮适配资源），同时保留车机与驾驶舱配置 | **绝杀崩溃！** 未分离前引擎图形加载 1–6 ms 内直接数组越界闪退！ |
| **8** | `glass/repair_glazing.py` + `lamp_fix/*` + `mirror/*` + `wipe_fix/bake_windshield.py` | 按最终几何依次重建 8 块透明车窗、前后透明灯罩与发光参数、后转向导光条位移、三面后视镜朝向、烘焙 **2048² 前挡雨刷贴合图**（48 MiB） | 任何后续网格改动必须从上一层产出读取，防止把车灯/车窗/雨刷烘回旧版 |
| **9** | `display_fix/*` + `screen_material_fix/repair_surfaces.py` + 打包回读 | 对齐两块实体屏的 **`INT_DISPLAY*` 大写材质引用、128 倍数分辨率、继承公共 `INT_DISPLAY.material` 与点火生命周期**，生成缩略图并逐项 SHA-256 校验打包 | 最后统一装配并由 `install_verified_revision.py` 校验哈希后安装到 `%USERPROFILE%\Saved Games\ACE\mods\` |

#### 二、AC1 → AC EVO 实测踩爆的 10 个核心兼容性大坑与根治方案

这些坑是做“AC MOD → 新引擎 Converter”时最隐蔽、最容易耗掉几天时间的真问题，**全部经过零售版 `0.10.0+release.105` 实机逐一证伪与修复**：

| # | 现象 / 实测故障 | 查实的根本原因 | 根治方案与验证数据 |
| --- | --- | --- | --- |
| **1** | **图形加载 1–6 ms 后引擎报数组越界闪退**（`e46611f2` / `d14e651b` / `afd537da` / `e12abcb5`） | 初期先后修 UV、补车灯、对齐 7 段动画帧数均无效！真正根因是**可视轮圈与轮胎未分离**，4 个可视轮胎路径数组为空（对齐官方 `CompatibleRim` 规范） | `split_tyres.py` 分离四条轮胎与轮圈后，`757dd066` **图形载入 0.83 s 一次进车库并上赛道开到 2 挡/倒挡！** |
| **2** | **默认转换器把整条黑色橡胶轮胎刷成“轮圈漆”** | 原转换器找不到 `EXT_RIM` 批次时，**把三角面最多的一批改名为 `EXT_RIM`**——近景最大批恰恰是 `21,420` 面的轮胎橡胶！远景又反过来导致切 LOD 换涂装部位 | `wheelqa/repair_wheels.py` 按原 KN5 材质逐组核对（双向最大差 `0.00003 mm`），分离轮圈/橡胶/镀铬/气门嘴/徽标，高速轮同样保留独立材质槽 |
| **3** | **全车玻璃变成纯黑不透明铁板** | 基础转换将 8 块车窗归入通用 `UberVehicleMaterial`，并用一张 `64×64` 黑色 BC3（RGBA `0,0,0,64`）同时作底色与不透明度；材质名还被灯罩/车顶共用 | `glass/repair_glazing.py` 仅针对与原 KN5 逐三角核实的 8 块车窗（前后挡、4 侧窗、2 三角窗）挂载官方公共透明玻璃材质引用 |
| **4** | **踩刹车尾灯完全不亮、后转向灯看不见** | 射线遮挡实测：正面 **2,458** 投射器面、背面 **218** 制动面、**34** 倒车面全被转成不透明车身材质的外灯罩挡死！后转向导光条 **126/20** 面被不透明红反射片挡住 | 分离前后透明灯罩 `13_headlighting_glass` / `35_back_headlighting_glass`；补齐 `VehicleLight` 11 项遮罩与动态强度（初值保持 0）；将后转向导光条移到透明盖后 `3.2–4.4 mm` 长槽；补 `blinker_compat.py`（0.5 s 亮/灭）；实测刹车亮红像素 `0→285`、`161→258` |
| **5** | **中央后视镜天空在下、路面在上（上下颠倒）** | 未对齐 EVO 三面镜子各自的左右与垂直 UV 取图方向 | `orient_mirrors.py` 在两档 LOD 逐镜校正方向，实测座舱内镜天空在上、路面在下 |
| **6** | **雨天缺前挡湿润/雨刷贴合纹理报错** | 缺失 `generated/windshield/bakedNormals.texture` 与 `bakedPositions.texture` | `wipe_fix/bake_windshield.py` 用最终 `INT_WINDSHIELD` 离线烘焙两张 **`2048×2048`** 连续行无瓦图（共 `48 MiB`；法线 RGB8 存 **X,Z,Y**，`[-1,1]→[0,255]`；位置 RGBA `binary16` 局部米制 XYZ 向零取整）。与官方 GR86/GTI/M4 CSL 重烘对照：**遮罩 IoU > `99.9996%`**、位置 P99 误差 **`0`**！ |
| **7** | **实体仪表与中控屏全黑（即使日志显示 JS 回调正常且 HUD 在翻页！）** | 多重叠加根因：① 材质引用用小写且覆盖了分层着色；② 分配尺寸 **`320×368`、`1024×480` 不是 128 整数倍**（原厂 100 个显示目标**全部是 128 倍数**！）；③ DOM 初始日志为 `0×0`；④ 字体请求到 `coui://content/fonts/` 而实际目录为 `uiresources/fonts/` | 四管齐下：① `INT_DISPLAY*` 大写引用并继承公共 `INT_DISPLAY.material`；② 改 **`512×512` 与 `1024×512`** 并显式写死 HTML/body/容器像素尺寸；③ 接入点火生命周期与 `kgt_native_bridge.js`；④ 修正字体路径；**同时用原厂 GR86 同雨天同配置对照排除全局问题** → `48042fac` **实车双屏与三页翻页（行车→胎压 `31.0 psi/40°C`→圈时 `0:24.59`）全部点亮！** |
| **8** | **网格顶点流缺第 3、4 组 UV** | GR86 76 档 LOD 与官方样车前轮均带 4 组 UV，初转车包省略了后两组 | `patch_mesh_streams.py` 补两组定长全零 UV（并反验清零后序列化逐字节一致） |
| **9** | **轮胎物理/视觉与发动机曲线映射失真** | AC1 UI 数据（如 1780 kg / 245 bhp / 370 Nm）与实际物理 INI/LUT（1855 kg / 1.15 bar 推导约 346 Nm、233.1 hp）口径不一致；**EVO protobuf 原生字段拼写怪癖**（胎压拼作 **`tyre_pression`**！） | 一律以物理文件为真值源；保留未增压 21 采样点+独立涡轮与 7 速 DSG 速比（1 挡 `3.400`/倒挡 `−2.900`/主减 `4.167`）；**无对应字段的刷子胎热物性诚实保留官方 Road 样胎初值**，并在 `dynamics/README.md` 逐项披露 |
| **10** | **同款车改款多版本共存 & 存档 PGUID 陷阱** | `2022` 红款（`vehicle_mod_candidate_22r`）若复用旧标识会覆盖 2020 款；本机车库 PGUID（如 `43c5701a-...`）**绝不能横向写入他人存档** | 独立车型 ID、场景标识、资产关联与 SHA-256 校验重建（`2022/rebuild.py`）；仅通过目录增量化与游戏日志双重确认选中目标车 |

#### 三、从 `ac2evo-converter` 提炼的“跨代 MOD 转换器”通用 6 条设计准则

无论是做 **AC1 → AC EVO**、**PC → Switch** 还是其他任何“老一代 MOD 自动转新一代引擎”工具，都可以直接复用这 6 条架构准则：
1. **用官方 SDK Protobuf / Schema 做强校验回读，绝不手拼二进制**：所有 `.car`/`.tyre`/`.gearbox`/`.curve` 均通过同一版 SDK 描述符生成并反向解析验证。
2. **分层 Overlay + 严格有序重建（严禁“一步到位大泥球”）**：拆分为 `基础转换 → 物理 → 座舱 → 轮圈 → 车机 → 车漆 → UV 兼容 → 动画 → 轮胎分离 → 玻璃 → 灯具 → 镜面 → 雨刷烘焙 → 屏幕材质/视口`，每层只写自己负责的少数文件并记录 SHA-256，实现“空目录一键逐字节可复现”（如 `757dd066` 316 项资源逐字节一致）。
3. **只引用官方公共材质/音源/驾驶员，绝不打包原厂副本**：本车包只引 EVO 自带的 Golf GTI Mk8 声库、Street 驾驶员、公共 `INT_DISPLAY.material` 与玻璃材质，既合法合规又大幅减重。
4. **先拿同安装同天气的原厂车做“对照组”**：如 `display_fix` 实测双屏黑屏时，立刻切原厂 **GR86** 在同雨天同设置下对照，瞬间排除玩家全局设置问题；`wipe_fix` 把自研烘焙器在 **GR86 / GTI / M4 CSL** 上重烘比对（IoU > `99.9996%`），证明算法正确且零抄袭。
5. **用原生共享内存遥测 + 像素取样取代“我觉得亮了”**：EVO 实测接入 `Local\acevo_pmf_*` 共享内存记录数千个变化物理样本（速度/转速/挡位/转向/制动曲线），配合固定机位**亮红/暖色像素计数**验收刹车灯与转向灯（区分车身对照区保持 0）。
6. **尊重作者保护与边界诚实**：开源转换管线与社区同类工具（`lsp-converter`）均**默认跳过受保护/加密的第三方 `.kn5` 文件**，仅转换未加密授权 MOD，且在报告中明确区分“文件级解析通过”“离线浏览器预览通过”与“零售版实机赛道验证通过”。


---

<a id="chapter-16"></a>

## 第 16 章：16 · 全项目实操脚本手册（Shader 预编译 / 构建 / NCA LZ4 打包 / 验证 / 转换）

## 全项目实操脚本与标准流水线操作手册（Shader 预编译 / 构建 / 打包 / 验证 / 转换）

本手册把 各移植工作区 全部项目中最核心、最容易踩坑、也最值得直接复用的**实操级脚本流程**一次性写全，涵盖五大类流水线：
1. **着色器预编译、去重、打包、三方核对与启动预热脚本**（`FH1_SWITCH`、`AC-SWITCH`、`DIRT2`、`WANGAN_SWITCH_STARTER`、`RealRacing3-switch`）
2. **交叉编译、ThinLTO、强符号覆盖与容器化构建脚本**（全部主要项目）
3. **NRO / NSO / NSP / FAT32 Multi-NSP 打包与安全密钥纪律脚本**
4. **自动化校验闸门、阴性对照、漂移检测与防假绿脚本**
5. **跨代/跨引擎 MOD 转换、资产烘焙与安装验证脚本**

---

### 一、着色器预编译、去重与启动预热全套脚本流程

#### 1.1 `FH1_SWITCH`（Xbox 360 Xenos → SPIR-V → GLSL 4.60 → Maxwell `.dksh` / `.dkpk`）

##### A. Switch `deko3d` 离线预编译主链
1. **从游戏盘提取着色器语料**：`tools/extract-fh1-shader-corpus.py` 产出 `corpus.blob`（`"FH1C"` 魔数头 + 版本 + 数量 + 逐条 `stage`/`ucode`/绑定元数据）。
2. **离线编译与打包**：`FH1_SWITCH/projects/switch-platform/tools/fh1_corpus_to_dkpk.cpp`
   - 调用 ShiftGlue 的 `SpirvShaderTranslator` 将 Xenos microcode 译为 SPIR-V；
   - 调用隔离翻译单元 **`fh1_spv_to_glsl.cpp`**（刻意隔离以免 `SPIRV-Cross` 的新版 `spirv.hpp` 与 `glslang` 旧版 `SPIRV/spirv.hpp` 冲突！）降级为 **GLSL 4.60**，并执行四大 Maxwell 优化：
     - 去掉 `[[dont_flatten]]` / `[[dont_unroll]]`，让 `uam/nv50_ir` 谓词化小分支减少 `BRA/SSY/SYNC`；
     - 紧凑化 Xbox 360 15 指令每通道 `PWLGammaToLinear`（`case 3u`）为无分支 3-FFMA 立方多项式（99.9% 贴图走 0 周期硬件 `_sRGB` TIC）；
     - 将 `ldexp(1.0, bitfieldExtract(..., int(6u)))` 替换为逐位精确的 **`intBitsToFloat((127 + (inner)) << 23)`**（每采样省 ~10–14 条 SASS 指令与 2–4 GPR！）；
     - **Pass 31a**：剥离 fragment 输出上的 `invariant` 修饰符（避免禁用 FMUL+FADD→FFMA 收缩导致 PS 膨胀 11–14%）；并对顶点着色器剥离 `precise`；
     - 生成特化变体：`MakeDepthAlphaGlsl`、`MakeUnsignedSignsGlsl`、`OptimizeFh1ZeroVelocityPostPass`、`OptimizeFh1PostFxaaFastPath`；
   - 并行调用 devkitPro **`uam.exe`** 编译为原生 Maxwell `.dksh`，最终写出按哈希排序的 **`fh1_shaders.dkpk`**（Pass 21 后为 `69.08 MB`）。
3. **内置系统着色器编译与 C 头内嵌**：`FH1_SWITCH/projects/switch-platform/tools/gen_builtin_shaders.py`
   - 用 `FH1_DEVKITPRO`（默认 `RealRacing3-switch/.tools/devkitPro/msys64/opt/devkitpro`）下的 `tools\bin\uam.exe`，把 Swap Blit + Gamma LUT、分级 RectangleList/PointSprite GS、EDRAM Resolve 与 ABI 自检 VS/PS 直接编成 **`projects/switch-platform/src/deko3d_builtin_shaders.h`**。

##### B. 上游 PC / Vulkan 版 `pinyon-shift` 着色器准备（`.pnsp` V3 / `.vk.xpso`）
- **格式规范**：`.local/pinyon-shift/docs/native-renderer/SHADER_PACK_FORMAT.md`
  - 命名格式：`4D5309C9.fh1-native-v3.<backend>.<features>.<flags>.<scale-x>x<scale-y>.pnsp`
  - 二进制头（小端）：112 B 文件头（魔数 **`PNYNSHPK`**、版本 `3`、条目数 ≤65,535、总体积 ≤1 GiB、索引+载荷全量 SHA-256、translator version、backend `1=D3D12 / 2=Vulkan`、device_features、flags、scale）→ 88 B 有序条目 → 16 B 对齐载荷。
  - **Windows 防杀毒拖慢技巧**：`shader_capture` 将字节码写入共享文件 `dxil.blob` 并记录 `bytecode_offset` + `bytecode_size`，避免在 Windows 实时杀软下创建数万个小文件（每个 ~1 ms！）。
  - 打包与校验命令：
    ```powershell
    python .\tools\native-shader-pack.py build `
      .\.local\native-renderer\capture-a\shader-manifest.json `
      .\.local\native-renderer\capture-b\shader-manifest.json `
      --output .\.local\native-renderer\fh1.pnsp
    python .\tools\native-shader-pack.py verify .\.local\native-renderer\fh1.pnsp
    ```
- **一键准备脚本**：`.local/pinyon-shift/tools/prepare-fh1-shaders.ps1`
  - 持独占文件锁 `cache/fh1-preparation.lock`；使用临时文件 + 10 次重试原子替换（防 500 MB 大包刚写完被杀软占用报错！）；
  - 默认 Vulkan 路径调 `pinyon.py prepare-shaders --pipelines-only` 生成 `*.vk.xpso`；若本构建已记录跳过回执 `fh1-vulkan-preparation-skipped.json` 则不重复失败卡死启动。
  - 运行期零漏网校验：`tools/run-fh1-render-test.py --require-zero-shader-misses`。

---

#### 1.2 `AC-SWITCH`（CMake 构建期全自动 `uam` 编译 + 内嵌 C 头文件）

位置：`AC-SWITCH/runtime/platform/switch/CMakeLists.txt` + `shaders/`，**全程在构建期完成，Switch 运行期零编译、零 SD 读取**：

1. **展开 `#include` 头文件**（因为 `uam` 不支持 `#include`！）：
   `AC-SWITCH/runtime/platform/switch/shaders/prepare_fsr_shaders.py`
   ```python
   # 仅允许精确展开两个固定的 AMD FSR 1 头文件，并剥离 GL_GOOGLE_include_directive
   INCLUDE = re.compile(r'^\s*#include\s+"(third_party/fsr1/ffx_(?:a|fsr1)\.h)"\s*$', re.M)
   # 执行方式：
   # python prepare_fsr_shaders.py fsr_easu_fsh.glsl <out_easu.glsl>
   # python prepare_fsr_shaders.py fsr_rcas_fsh.glsl <out_rcas.glsl>
   ```
2. **CMake 调用 `uam` 逐个编成 `.dksh`**：
   ```cmake
   ${UAM_EXECUTABLE} -s vert -o lambert_vsh.dksh lambert_vsh.glsl
   ${UAM_EXECUTABLE} -s frag -o lambert_fsh.dksh lambert_fsh.glsl
   ${UAM_EXECUTABLE} -s vert -o fsr_vsh.dksh     fsr_vsh.glsl
   ${UAM_EXECUTABLE} -s frag -o fsr_easu_fsh.dksh <expanded_easu.glsl>
   ${UAM_EXECUTABLE} -s frag -o fsr_rcas_fsh.dksh <expanded_rcas.glsl>
   ${UAM_EXECUTABLE} -s frag -o hdr_tonemap_fsh.dksh hdr_tonemap_fsh.glsl
   ${UAM_EXECUTABLE} -s vert -o sun_shadow_vsh.dksh sun_shadow_vsh.glsl
   ${UAM_EXECUTABLE} -s frag -o sun_shadow_fsh.dksh sun_shadow_fsh.glsl
   ```
3. **转成 C 数组头内嵌进渲染器**：
   `AC-SWITCH/runtime/platform/switch/shaders/embed_shaders.py`
   - 接收 4 / 7 / 8 / 10 个参数（`vsh fsh out.h [fsr_vsh fsr_easu fsr_rcas [hdr_tonemap [sun_vsh sun_fsh]]]`），将所有 `.dksh` 字节流写入 `embedded_shaders.h` 作为 `static const unsigned char <name>_data[]` 直接编进 `acs_switch_renderer`。

---

#### 1.3 `DIRT2`（DX11 `D2SP` 只读去重预热包 + `deko3d` D3D9 FFP 转译）

##### A. DX11 → DXVK → NVK 主线（**禁磁盘 Cache，改用内存只读预热包**）
1. **离线提取与去重打包**：`DIRT2/recomp/tools/scripts/package_dx11_shaders.py`
   ```powershell
   # 先跑 extract_dxbc.py 提取到 build/dxbc，再打包：
   python recomp/tools/scripts/package_dx11_shaders.py `
     --input recomp/build/dxbc `
     --output recomp/build/shaders/dx11/dirt2.dx11-shaders
   ```
   - 解析 `SHEX`/`SHDR` 字节码头（**以字节码头为准，不信文件名！**）确定 stage；
   - 合并 `dxbc_immediate.py` 生成的内置着色器；
   - 按 SHA-256 去重后写入 **`D2SP` 格式**：`4s magic("D2SP") + uint32 version(1) + uint32 count + [uint32 stage, uint32 len, blob...]`，并同步输出同名 `.json` 清单。
2. **Switch 运行期预热**：`DIRT2/recomp/shims/d3d11/shader_preload.cpp`
   - 通过环境变量 **`DIRT2_DX11_SHADER_PRELOAD=<path>`** 启用（`std::call_once` 保证仅跑一次，上限 `64 MiB`）；
   - 一次性把 `dirt2.dx11-shaders` 读入内存后立刻 `file.close()`（**绝不回写磁盘 cache！**）；
   - 循环调用 `Create{Pixel,Vertex,Geometry,Hull,Domain,Compute}Shader` 交由 NVK 编译，每 64 个通过 `dirt2D3D11GetCompilerStats` 记录进度并 `Present(1, 0)` 刷新暗色等待屏，全部编译完成后再进游戏。

##### B. `deko3d` 备用线（D3D9 FFP → `uam` 兼容 GLSL 4.60）
- 脚本：`DIRT2/recomp/tools/scripts/build_deko_ffp_shaders.py`
  - 把 DXVK 的固定管线 GLSL 改造为 `uam` 可编 ABI：剥离 `spirv_instruction`、重映射 `spvNMin/Max/Clamp`、`[[unroll]]`→空、`demote;`→`discard;`、`push_constant`→`std140 binding=4`；
  - **关键绕坑**：将 `in_BlendWeight`/`in_BlendIndices` 与互斥的 `in_Position1`/`in_Normal1` 复用槽位，以塞进 **`uam` 16-input GL 前端限制**；
  - 按 `2D/Cube/3D/2DShadow × 8 槽` 展开为 `binding=0..31` 的 combined sampler，并补齐 sRGB 输出转换分支。

---

#### 1.4 `WANGAN_SWITCH_STARTER`（Cg → GLSL → 833 `.dksh` → 410 去重槽位 + 9 道闸门）

这是全工作区**工程纪律最严密**的着色器流水线，完整固化在 `build-all.sh`：

```bash
# 完整跑 9 道闸门（WSL 调用 Docker 容器内 devkitPro）
wsl.exe -u root -e bash WANGAN_SWITCH_STARTER/work/tools/build/build-all.sh
# 仅跳过 ~202s 的 .dksh 编译，只跑 C 侧闸门：
STAGE=1 wsl.exe -u root -e bash WANGAN_SWITCH_STARTER/work/tools/build/build-all.sh
```

| 闸门 | 核心脚本与动作 | 实测标准与防假绿设计 |
| --- | --- | --- |
| **0** | 前置检查（`glsl`/`glsl_split`/`uam_*`/`mkindex.py`/`check_shidertab.py`） | 确认 `--src`/`--emit-c`/`wangan_shader_table` 全部就位 |
| **1** | `uam_layout.py --selftest` | `12/12 PASS` |
| **2** | `uam_bindings.py`（`#version 120 → 140 + 420pack`，uniform 进 UBO，sampler 加 binding） | `glsl=467`, `glsl_split=366`, 合并 **`833`** |
| **3** | `uam_layout.py --emit-c wangan_ubo_layout.h` + `check_manifest.py` | `830 blocks / 7152 members / 64 hazard` |
| **4** | 容器内 **`python3 /work/tools/uam_build.py --src /g/all --dst /work/shaders-dksh --emit-c /g/wangan_shader_table.h`** + `check_dksh.py` | **必须纯 Python！**（此前 3 层嵌套 shell 吃掉 `$` 静默只产 1 个文件却报 `ok=833`！）成功判定仅认 `(rc==0) && (size>0)`，`timeout` 900 s（因 `Warp.fp` 实测 ~236 s）记为 `TIMEOUT` |
| **5** | `publish.py`（发布生成物 + **漂移闸门**） | 发现已入库产物与新鲜生成物不一致时报错且**绝不静默覆盖** |
| **5b** | `mkindex.py` | 生成 `shader_index.json`（`833 → 410` 槽位，`-404,736 B / -27.5%`） |
| **5c** | **`check_shidertab.py`（三方独立交叉核对）** | 由不同代码产出的 C 表与 JSON 索引互为独立证据，再自行重新哈希磁盘全部 `.dksh`，要求 **C 表 / JSON / 磁盘三方 100% 一致**（含验证后端键 `MapBackMirrorConstant_Bright.fp.glsl` 存在） |
| **6** | `nro.py` | 构建并校验 `m4-02.nro`（**按数据符号 `k_wg_shader_slots`/`k_wg_shader_entries` 验已链接**，因 `static` 函数会被 `-O2` 内联！） |

- **必做的阴性对照**：`WANGAN_SWITCH_STARTER/work/tools/build/drift_negative.sh`
  - 三步验证：① 基线 `publish.py` 绿（`rc=0`）→ ② 往 `wangan_shader_table.h` 尾部追加 `/* drift-negative-control */` 投毒后 `publish.py` **必须返回非 0 且磁盘 SHA 保持投毒态（证明不覆盖！）** → ③ 恢复后回到基线 `rc=0`。
- **客体 GLSL 语料部署**：`work/builds/glsl-deploy-v8-20261125/scripts/install-glsl-corpus.ps1 [-Apply]`
  - 校验 `corpus-manifest.sha256` 后以普通文件（禁 symlink/junction/hardlink）安装 `467 .glsl + index.txt` 至 `<guest>/glsl/`，并将重建的 `libCg.so`/`libCgGL.so` 安装至优先加载的 `<guest>/native/`。
- **跨 WSL / Docker 大坑提醒**：产物检查**必须在同一个 mount namespace 内执行**（WSL 与容器对同一 Windows 绑定挂载持有独立可能陈旧的视图！），且绝不能把闸门退出码丢在 shell 管道前面！

#### 1.5 `RealRacing3-switch`（运行期定向着色器注入）
- 走 Mesa/EGL，无离线 `.dksh` 预编译步；所有 1,082 个适配/增强着色器通过 `RealRacing3-switch/native-switch/source/gfx/next_shaders.cpp` 在运行期按管线注入，并由 3D-only pass gate 控制仅在 3D 通道生效。

---

### 二、核心交叉构建与链接脚本速查表

| 项目 | 唯一/主构建脚本 | 关键机制与必记参数 |
| --- | --- | --- |
| **`FH1_SWITCH`** | `build_fh1_nro.py` | 原生 Windows 并行构建：`default`（66 TU）+ 局部化 `speech_merged.o`（10 TU）+ `xmedia_merged.o`（13 TU）的 `.gch` 预编译头；**大文件优先调度**缩短尾延迟；**15 个 ARM64 `guest_native` 以裸 `.o` 链接**确保强符号覆盖生成代码的弱函数！ |
| **`DIRT2` (`deko3d`)** | `02_build_switch_deko.sh` | 四步串行：① 宿主单测（`test_analog_pedals` / `test_crt_and_rlx`）→ ② 配 `Switch.cmake` 产 `compile_commands.json` 并补丁 `resolution.c`（最小 `640×360`）→ ③ `build_switch_cpu_variant_win.py --compiler clang --inline-guest-memory --smart-tso --lto-chunks <Top-95>`（`--jobs 24`）产出 `libdirt2_gen.a` → ④ 链接 `dirt2.elf` / `dirt2.nro`（`-DRECOMP_SMART_TSO=1`） |
| **`DIRT2` (`DXVK`)** | `DIRT2/scripts/03_build_switch_dxvk.sh` | 与 `02` 共用重编译档案，链接 DXVK + NVK（并含 `fetch_switch_nvk_sdk.py` 拉取 SDK、`05_run_host_tests.sh` 宿主回归） |
| **`RealRacing3-switch`** | `Build-NativeSwitch.ps1` | `-Jobs 8`；加 **`-CleanLoader`** 自动剔除所有 EA 资产（`libRealRacing3.so`/`libNimble.so`/`libfmodex.so`/原字体），仅留 `libc++_shared.so` 与 OFL 中文字体及许可，游戏文件改从 SD 卡读取 |
| **`LaTale-Switch`** | `switch_build_docker.sh` | 容器 `devkitpro/devkita64:20260219`，`--pull never --network none`，Windows 下用 `cygpath -m` + **`MSYS_NO_PATHCONV=1`** 防止 Git Bash 篡改 `/workspace` 路径！ |
| **`AC-SWITCH`** | `AC-SWITCH/scripts/build_switch.ps1` / `build_switch.cmd` / `build_switch_inner.sh` | 统一驱动 CMake + `uam` + `embed_shaders.py` 产锁定 ELF、NRO 与 NSO |
| **`ani-switch`** | `tools/wiliwili-src/.../scripts/build_switch.sh` + `scripts/verify_nro_marks.py` | 校验 NRO 标记与 `scripts/run_all_emulators_regression.ps1` 全模拟器回归 |

---

### 三、NSP / FAT32 Multi-NSP 打包、加密回读与密钥安全脚本

| 项目 | 打包脚本 | 关键工程契约与安全红线 |
| --- | --- | --- |
| **`FH1_SWITCH`** | `pack_fh1_nsp.py` | 强制校验 `EXPECTED_TID = 0x01000000000b8000`、`FAT32_MAX_FILE_BYTES = 0xFFFF0000`；`convert_jpg_to_sdk_bmp` 转 `1024×1024 24-bit BI_RGB BMP`；内含 `game_root` + `fh1_shaders.dkpk` + `vfs_index.bin` + `splash_logo.png`；使用带 CNMT-body SHA-256 修正的 `hacbrewpack_fh1` + **`--lz4 --lz4-level 9` 驱动 `hacBrewPackLZ.exe` 产出双包 `6.20 GiB`（支持 `--base-only` 秒级热更）** |
| **`DIRT2`** | `Pack-Dirt2Fat32MultiNsp.ps1` | 自动把 6,124 个汉化资产用 **NTFS 硬链接**切分为 **3 个独立 `<3.6 GiB` FAT32 原生 NSP**（Base `01000000000a8000` ~3.46 GiB、DLC1 Tracks `...9001` ~2.86 GiB、DLC2 Cars `...9002` ~3.19 GiB）；强制断言 `baseTid & 0x8000 != 0` 与 `dirt2_game.exe` SHA-256 == `<target-exe-sha256>`！ |
| **`RealRacing3-switch`** | `Pack-NativeSwitchNsp.ps1` | **标准两阶段打包**：① `switch-tools` `elf2nso` + `npdmtool` + `nacptool` 产出经校验的 ExeFS 与带正式标题/256×256 Baseline JPEG 图标的 `control.nacp`；② 本地 CNMT-digest 修正版 `hacbrewpack`（及 `hacBrewPackLZ`）打包 Program/Control/Meta 三 NCA；**安全铁律：强制丢弃外部打包器的 stdout/stderr 只留退出码（防异常日志打印敏感派生信息！）** |
| **`LaTale-Switch`** | `scripts/Pack-LaTaleSwitchNsp.ps1` + `scripts/check_switch_package.py` + `scripts/switch_nsp_manifest.py` | 校验可执行文件与 RomFS 印记（`stamp_switch_romfs.py`），生成清单后部署 `Deploy-To-Switch.ps1` |
| **`dust2-switch`** | `audit/_scan_nro.py` + `audit/_verify_nsp.py` + `audit/_peinfo.py` | 静态扫描 NRO/NSP 结构与元数据合法性 |
| **`AC-SWITCH` & `WANGAN`** | `build_hbptool.bat` + `build_nsp.py` | Windows 原生 MSVC C++17 编译 `hbptool.exe`（`hacBrewPackLZ v1.5.7`），执行 **`hbptool convert --separatedlc --minsaving 0 --level 9 --blocksize 65536/16384`** + **`hbptool keptcheck`** 加密回读（`AC-SWITCH` `37.75→9.32 GiB` 5×NSP；`WANGAN` 5 包坍缩至 3×NSP `9.67 GiB`） |

#### 3.1 Horizon OS 12.0+ 原生 NCA LZ4 压缩与 `keptcheck` 回读完整实操脚本流

以下三段脚本均为工作区经过真实大包（`9.32–22.03 GiB`）量产检验的 **Verbatim 生产配方**，新项目接入 NCA LZ4 时可直接照搬：

##### （1）Windows 原生 MSVC 一键构建离线 `hbptool.exe`（`tools/hacbrewpacklz/build_hbptool.bat`）
将 GPLv2 的 `hacBrewPackLZ` 独立构建为宿主机命令行工具，与游戏运行时源码完全物理隔离：

```bat
@echo off
call "%VSINSTALLDIR%\VC\Auxiliary\Build\vcvars64.bat" >nul
set SW=<tools-root>/hacbrewpacklz/src/switch
set OUT=<tools-root>/hacbrewpacklz
set FLAGS=/nologo /std:c++17 /O2 /EHsc /W3 /utf-8 /wd4267 /wd4244 /wd4996 /D_CRT_SECURE_NO_WARNINGS /D_SILENCE_CXX17_U8PATH_DEPRECATION_WARNING /DNOMINMAX /DWIN32_LEAN_AND_MEAN
set CORE=%SW%\core\common.cpp %SW%\core\crypto.cpp %SW%\core\source.cpp %SW%\core\lz4.cpp %SW%\core\zstd.cpp %SW%\core\ncz.cpp %SW%\core\nca.cpp %SW%\core\nacp.cpp %SW%\core\ncaout.cpp %SW%\core\title.cpp %SW%\core\build.cpp %SW%\core\console.cpp %SW%\core\cardcheck.cpp %SW%\core\remote.cpp %SW%\host\host_sys.cpp %SW%\host\host_remote.cpp
cl %FLAGS% /c /Fo:"%OUT%\obj\\" %CORE% %SW%\host\hbptool.cpp /MP
if errorlevel 1 exit /b 1
cd /d "%OUT%\obj"
link /nologo /OUT:"%OUT%\hbptool.exe" common.obj crypto.obj source.obj lz4.obj zstd.obj ncz.obj nca.obj nacp.obj ncaout.obj title.obj build.obj console.obj cardcheck.obj remote.obj host_sys.obj host_remote.obj hbptool.obj
exit /b %ERRORLEVEL%
```

##### （2）路线 A：`hbptool.exe convert` + `keptcheck` + FAT32 硬断言原子替换（`WANGAN` `build_nsp.py` & `AC-SWITCH`）
适用于需要精细指定 `--blocksize`（如 Base 用 `16384`、大资产 DLC 用 `65536`）并强制做独立 `keptcheck` 回读校验的流水线（记住：**绝对不能用旧版 `hactool` 验 LZ4 NCA**，否则必误报损坏！）：

```python
def compress_nsp_with_hbptool(
    nsp_path: Path,
    keys_path: Path,
    hbptool_path: Path,
    level: int,          # 生产固定传 9 (LZ4 HC Level 9)
    blocksize: int,      # DLC 大资产包传 65536 (64 KiB)；随机小读 Base 包可传 16384 或 65536
    temp_parent: Path,
    check_fat32: bool = True,
) -> Tuple[int, str, str, str]:
    """Re-pack an NSP using Switch's native HOS 12.0+ NCA LZ4 compression layer via hbptool.exe."""
    if not hbptool_path.is_file():
        raise RuntimeError(f"hbptool executable not found: {hbptool_path}")
    raw_size = nsp_path.stat().st_size
    with tempfile.TemporaryDirectory(prefix="_tmp_lz4_", dir=str(temp_parent)) as lz4_tmp_str:
        lz4_tmp = Path(lz4_tmp_str)
        cmd = [
            str(hbptool_path), "convert",
            "-k", str(keys_path),
            "--separatedlc",
            "--minsaving", "0",
            "--level", str(level),
            "--blocksize", str(blocksize),
            "--nspdir", str(lz4_tmp),
            str(nsp_path),
        ]
        proc = subprocess.run(cmd, capture_output=True, text=True, encoding="utf-8", errors="replace")
        if proc.returncode != 0:
            raise RuntimeError(f"hbptool convert failed ({proc.returncode}):\n{proc.stdout}\n{proc.stderr}")
        produced = sorted(lz4_tmp.glob("*.nsp"))
        if len(produced) != 1:
            raise RuntimeError(f"Expected 1 LZ4 NSP from hbptool, got {[p.name for p in produced]}")
        lz4_nsp = produced[0]

        # 关键闸门：用 hbptool keptcheck 做完整解密回读与块表核验（替代不支持压缩层的 hactool！）
        chk = subprocess.run(
            [str(hbptool_path), "keptcheck", "-k", str(keys_path), str(lz4_nsp)],
            capture_output=True, text=True, encoding="utf-8", errors="replace",
        )
        if chk.returncode != 0:
            raise RuntimeError(f"hbptool keptcheck failed ({chk.returncode}):\n{chk.stdout}\n{chk.stderr}")

        new_size = lz4_nsp.stat().st_size
        if check_fat32 and new_size > FAT32_MAX_BYTES:
            raise RuntimeError(f"FAT32 LIMIT EXCEEDED after LZ4 for {nsp_path.name}: {new_size:,} > {FAT32_MAX_BYTES:,}")
        os.replace(str(lz4_nsp), str(nsp_path))

    new_sha = sha256_file(nsp_path)
    primary_nca, meta_nca = parse_pfs0_ncas(nsp_path)
    return new_size, new_sha, primary_nca, meta_nca
```

##### （3）路线 B：`hacBrewPackLZ.exe compress --verify` + PFS0 头重解析与 `--base-only` 增量热更（`FH1_SWITCH` `pack_fh1_nsp.py`）
适用于 Base + AddOnContent DLC 分离打包，日常改代码加 `--lz4 --base-only` 仅花十几秒重压 `1_ForzaHorizon_Base_Main.nsp` 而直接复用已有 `3.572 GiB` `2_ForzaHorizon_Data_DLC.nsp`：

```python
def compress_nsp_lz4(src_nsp: pathlib.Path, dst_nsp: pathlib.Path, label: str) -> list:
    lz4_tmp = stage / f"lz4_{uuid.uuid4().hex[:8]}"
    lz4_tmp.mkdir(parents=True, exist_ok=True)
    cmd = [
        str(HACBREWPACKLZ_EXE),
        "compress",
        "-k", str(keyset),
        "--separatedlc",
        "--verify",          # 内置压缩后逐块解密校验
        "--noautoupdate",
        "--level", str(args.lz4_level),  # 默认 9
        "--nspdir", str(lz4_tmp),
        str(src_nsp),
    ]
    r = subprocess.run(cmd, capture_output=True, text=True)
    if r.returncode != 0:
        raise RuntimeError(f"hacBrewPackLZ ({label}) failed rc={r.returncode}\n{r.stdout[-2000:]}\n{r.stderr[-2000:]}")
    out_file = next(lz4_tmp.glob("*.nsp"), None)
    if out_file is None:
        raise RuntimeError(f"hacBrewPackLZ ({label}) produced no .nsp file")
    if dst_nsp.exists():
        dst_nsp.unlink()
    shutil.move(str(out_file), str(dst_nsp))
    shutil.rmtree(lz4_tmp, ignore_errors=True)

    # 重解析外层 PFS0 头，确认容器结构完好并供最终清单对账
    with dst_nsp.open("rb") as f:
        magic, cnt, str_sz, _ = struct.unpack("<4sIII", f.read(16))
        if magic != b"PFS0":
            raise RuntimeError(f"{dst_nsp.name}: invalid PFS0 magic after LZ4")
        tbl = [struct.unpack("<QQII", f.read(24)) for _ in range(cnt)]
        stab = f.read(str_sz)
        d_off = 16 + cnt * 24 + str_sz
        return [(stab[soff:stab.index(b"\x00", soff)].decode("utf-8"), d_off + off, nsz)
                for off, nsz, soff, _ in tbl]
```

---

### 四、自动化 QA、MOD 转换与 `AC1 → AC EVO` 实操脚本速查

#### 4.1 跨项目资产与 MOD 转换脚本入口
- **PC AC1 → `AC-SWITCH`**：
  - 便携打包验证：`AC-SWITCH/converter/packaging/build-package.ps1 -Verify <extracted-dir>`（含 `objdump -p` 递归 MinGW DLL 依赖检查）
  - 入口：`START_CONVERTER.cmd` / `START_CLI.cmd`（纯 ASCII+CRLF）→ `acs-convert.exe`（`scan` / `plan` / `convert` / `validate` / `export` / `install` / `rollback` / `doctor`）
- **PC AC1（标准 `.kn5`）→ *Real Racing 3* Switch**：
  - `tools/kn5_probe.py`（只读容器探测，受保护包 Fail-Closed 跳过）、`tools/kn5_to_rr3_car.py`、`tools/ac_mod_converter.py`
  - 单文件 EXE 构建：`tools/build_ac_converter_exe.py`、`tools/build_ac_decoder_exes.py`（`AC2RR3AppMode` 锁死车/赛道模式）
  - 单元测试：`native-switch/tests/test_kn5_converter.py`（16 条）与 `test_track_converter.py`（6 条）
- **PC AC1 → *Assetto Corsa EVO* `.kspkg`（`evo-converter/`）**：
  - 全量可复现重建：`py -3 -B .\evo\tools\assemble_bindings.py --variant glass --work-root "$out" --reference .\evo\qa\candidate-glass\vehicle_mod_candidate.kspkg`
  - 路试修复构建：`py -3 -B .\evo\tools\build_driving_revision.py --work "$work"`
  - 资源核验与安装：`check_resources.py` → `install_verified_revision.py --work "$work" --sha256 $expected`
  - 专项模块：`dynamics/make_dynamics.py`、`cockpit/build_overlay.py`、`wheelqa/repair_wheels.py`、`infotainment/build_center.py`、`compat/patch_mesh_streams.py`、`compat/wheels/split_tyres.py`、`glass/repair_glazing.py`、`lamp_fix/{repair_lenses,repair_emitters,expose_signals,blinker_compat}.py`、`wipe_fix/bake_windshield.py`、`screen_material_fix/repair_surfaces.py`、`display_fix/{repair_displays,repair_display_runtime,repair_display_viewports}.py`
  - 实机遥测与验收：`evo/qa/{run_evo,telemetry,brake_visual,lamp_pixels,tail_signals,summarize_drive}.py`
- **`LaTale-Switch` 资产导入**：`tools/import/containers/{spf_directory,crosscheck_spf}.py`、`tools/import/audio/cook_*.py`、`tools/import/maps/cook_*.py`、`tools/import/tables/cook_*.py`、`tools/import/package/build_pack.py`

#### 4.2 跨项目可复用测试与分析脚本
- **`DIRT2`**：`tools/scripts/analyze_switch_pc.py`（配合 `DIRT2_PROFILE_PC` 圈定 Top-95 ThinLTO）、`scripts/Test-Nsp-OnEden.ps1`、`tools/scripts/test_switch_dxvk_cache.py`
- **`RealRacing3-switch`**：`tools/verify-nsp-romfs.py`、`tools/Read-GuestLog.ps1`、`tools/Collect-RuntimeProof.ps1`、`tools/Test-OnEden.ps1`、`tools/Setup-IsolatedEden.ps1`
- **`FH1_SWITCH`**：`tools/run-fh1-render-test.py --require-zero-shader-misses`、`tools/eden/monitor-eden.sh`、`tools/capture-cpu-profile.ps1`
- **`AC-SWITCH`**：`tools/analyze_switch_log_v45.py`、`tools/analyze_ac_pc_telemetry_v47.py`、`tools/stage_magione_release_overlay.py`
- **`WANGAN_SWITCH_STARTER`**：`tools/inspect_game.py`（只读 ELF 鉴定，不启动、不调 `ldd`）、`work/tools/build/{census,check_dksh,check_manifest,check_shidertab,publish,nro}.py`、`drift_negative.sh`


---

<a id="chapter-17"></a>

## 第 17 章：17 · 新项目选型与六大硬件瓶颈对症下药决策总手册（教程篇）

## 新项目选型与瓶颈对症下药决策总手册（完整教程篇）

前 16 章已经把全部技术细节、底层 Bug、优化数据、GitHub 复用和实操脚本沉淀齐备。本章把整套知识库浓缩成一份**“拿到新项目直接照着选方案、遇到瓶颈直接对症开处方”的实战教程**：
- 第一节给出 **10 类项目画像 → 一站式全栈技术选型推荐总表**；
- 第二节按 **6 大硬件瓶颈侧重（CPU 密集、GPU 着色器/填充密集、内存带宽与频率敏感、RAM/VRAM 容量紧缺、SD I/O 与流送密集、物理与固定时钟实时密集）** 分别给出精准处方、优化顺序、APM/频率建议与禁忌；
- 第三节给出 **着色器预编译方案 4 选 1 决策树** 与 **图形后端 5 选 1 决策树**；
- 第四节给出 **从零立项到稳定 60 FPS 的五阶段教程路线图** 与 **6 问开工处方模板**。

---

### 一、什么样的项目推荐用什么样的全栈方案？

拿到一个新游戏或软件后，先对照下表找到最接近的一行，直接锁定你的 **主路线、图形后端、着色器预编译方案、打包模式与首要优化方向**：

| 项目画像 | 推荐移植主路线 | 推荐图形后端 | 推荐着色器预编译方案 | 推荐内存 / I/O / 打包方案 | 第一优先优化方向 | 对标项目 |
| --- | --- | --- | --- | --- | --- | --- |
| **1. 小型/中型 2D 像素或精灵游戏（无重度 3D）** | 清洁室原生重写或开源引擎 | **`block-linear-720p` 软光栅直出**（零 GPU 驱动风险！）或 `deko3d` | 无 shader（软光栅）或 **构建期内嵌 C 头 `embedded_shaders.h`** | 单 NRO + 紧凑流送 + `64 MB` 纹理硬上限 + 45-tick 异步存档 | NEON `vld1q_u8_x4` + 脏列局部重排 + 对话预排版 | `LaTale-Switch` |
| **2. 经典开源引擎老游戏（GoldSrc / Quake / Source 类）** | **开源引擎移植**（直接复用成熟跨平台代码） | Mesa/EGL（省事）或 `deko3d`（极致帧率） | 构建期 `uam` 内嵌 `.dksh` 或沿用 GLES | 保持原版目录结构兼容 PC 地图/MOD，精确最小 NPDM | 先跑通权限与手柄瞄准，再看批次裁剪 | `dust2-switch` |
| **3. 流媒体 / 弹幕 / 工具 / UI 为主的应用** | **跨平台 UI 框架**（`borealis` + `libmpv`）+ 清洁室 API 客户端 | `borealis` 默认（EGL/deko3d） | 框架自带，无需定制离线管线 | **复用系统共享 CJK 字体**（省 16–32 MB）、SQLite→JSON、HLS `24/6 MiB` 上限 | NVDEC 3 错降级 4 线程 NEON + 4 线程封面加载 + 异步 stdout 泵 | `ani-switch` |
| **4. Android ARM64 原生 `.so` 3D 手游** | **ARM64 动态重宿主 + Bionic↔Newlib + Fake JVM** | Mesa/EGL GLES（**禁 surfaceless**，做好 `GL_RENDERER` 身份匹配） | 运行期定向注入 + **3D-only pass gate**（`next_shaders.cpp` 模式） | `-CleanLoader` 双轨 / **FAT32 模块化插件多 NSP + NCA LZ4（省 30%–51%）** + 3 级 `stat` 缓存 + Pinned 核心区 | 先打通 Cloudcell 离线与 `SkipAssetImpl`，再消日志与 JNI 热点 | `RealRacing3-switch` |
| **5. PC Windows x86-32 3D 游戏（有明确可提升源码特征）** | **静态重编译到 C + 原生 AArch64 Hooks** | **优先 `deko3d`**（CPU 极限）；若高度依赖 DX11 语义则 **DXVK → NVK** | DXVK 用 **`D2SP` 只读去重预热包**（**禁磁盘 cache**）；`deko3d` 用 FFP 转译 `.dksh` | **FAT32 `<3.85 GiB` Multi-NSP（推荐叠 NCA LZ4）** + 缩减宿主线程栈（省数百 MiB） | **Smart-TSO → Pure SSA → 原生 Hooks → Top-N ThinLTO** | `DIRT2` |
| **6. Xbox 360 PPC XEX 3D 游戏** | **静态重编译（`rexglue-sdk` 模式）** | **`deko3d` 原生**（配合必装 3 个 `--wrap` 与 Pass 32/34/37 护栏） | **全离线 `.dkpk`**（Xenos→SPIR-V→GLSL 4.60 无环状态机展平→`uam`）+ `deko3d_builtin_shaders.h` | **Base + DLC 多 NSP + NCA LZ4（均 `<3.8 GiB`，`--base-only` 热更）** + `16 MiB CodeAliasSlabPool` | **PS_EarlyZ / 状态机展平降 GPR / 按通道选择性 `TiledCache` / `RG11B10_Float`** | `FH1_SWITCH` |
| **7. 街机 Linux `i386` ELF32 3D 游戏** | **自研 ELF32/TLS + `Box64` ARM64 DynaRec** | Mesa/EGL（配 Owned VDFB）或 `deko3d` | **编译期 `.dksh` 去重槽位表**（`uam_build.py --emit-c` + 三方核对 + 阴性对照） | 预算分离防 `ENOMEM` + **1+2 DLC 3×NSP NCA LZ4（1.29 GB 块去重）** + 锁 `59.94 Hz` 自适应跳帧 | `112 MiB arena[0]` + 2 槽多态 IC + O(1) `dynmap` + `.dksh` 去重 | `WANGAN_SWITCH_STARTER` |
| **8. PC Windows x64 闭源重物理模拟游戏** | **清洁室原生重写**（**不要**硬套 PPC 重编译） | **`deko3d` 原生** | **构建期内嵌 `embedded_shaders.h`**（`prepare_fsr_shaders.py` → `uam` → `embed_shaders.py`） | **`ACRP` 小文件合并 + FAT32 5×NSP NCA LZ4（`37.75→9.32 GiB`）** + `ImmutableMeshArena` + 12 代原子存档 | 333 Hz 固定步碰撞分层 + 异步预取 + 离屏目标与反射减负 | `AC-SWITCH` |
| **9. PC 老代 MOD 生态 → 新一代引擎/跨端移植** | **分层 Overlay + 官方 SDK Protobuf/格式校验转换器** | 遵循目标引擎原生 | 复用目标引擎公共材质/着色器，**跳过受保护/加密第三方资产** | 只读输入、隔离工作区、SHA-256 回读、双 rename 事务与断电恢复 | 分离轮胎/玻璃/灯罩/镜面/屏显材质与 128 倍数视口，原厂车同场对照 | `evo-converter` / `ac2evo-converter` / `AC→RR3` |
| **10. 目标平台升级为 Switch 2 次世代平台** | 与 Switch 1 共用源码但**独立构建目标**（NRO 不互通！） | 原生 **次世代原生 Vulkan 后端** | Vulkan 预编译或按需内存编译 | **`mimalloc` 对齐严禁 `>64 KiB`**（防假 OOM）+ 8 核映射与 `1.7 GHz` boost | 重点解放高核并行与更高分辨率/画质档（不可把 S2 成绩标成 S1） | `DIRT2` Switch 2 |

---

### 二、六大硬件瓶颈侧重：推荐方案、调优顺序与时钟策略

同一个 Switch，不同游戏压爆的硬件子系统完全不同。**选错主攻方向是最常见的无效劳动**（例如 CPU-bound 时狂降分辨率得 **0 FPS 提升**，内存带宽卡死时去扣几条 CPU 微指令毫无感觉）。下面按 6 种侧重逐一开出完整处方：

#### 2.1 侧重 A：CPU 密集型游戏（模拟、AI、静态重编译、动态翻译、多单位逻辑）
- **识别信号**：把分辨率从 `544p → 360p` 或 `720p → 540p` **帧率几乎 0 变化**，GPU 占用仅 **30%–45%**，某颗 A57 核心长期跑满 90%+（对标：`DIRT2` Switch 1、早中期 `AC-SWITCH` 碰撞尖峰、`WANGAN` DynaRec）。
- **推荐方案**：
  - **后端首选 `deko3d`**：大幅砍掉 GL/EGL 驱动翻译层的 CPU 提交开销（别在 CPU 已经快爆炸的机器上再叠一层厚重 Mesa 驱动！）。
  - **代码生成与翻译**：静态重编译必须上 **Smart-TSO（−95% `dmb`）+ Pure SSA `XmmVal`（消栈溢出）+ 冷路径外联 `RECOMP_MEM_COLD`（保 32 KiB L1 I-cache）+ 原生 AArch64 Hooks（CRT/数学/锁/COM `[proxy+8]` 直存）+ 仅对 Top-N 最热分块开 ThinLTO**；动态翻译必须上 **固定 `arena[0]` + 2 槽多态 IC（第 3 目标 `NOP`）+ O(1) `dynmap`（`2.37×`）**。
  - **线程与睡眠策略**：严守 **3 颗应用核**现实！优先单线程直解直录（`FH1` Pass 31 `gpu_record_thread=0`），工作线程优先级钳制在 `[0x1E..0x36]`，消灭 `SleepEx(0)` 空转自旋（改 `20–200 µs` 休眠），把轮询 `WaitMultiple` 改为事件驱动，并将音频逻辑降频下限放宽到 **`≥15 Hz + carried dt`**。
- **时钟 / APM 侧重**：CPU 频率（`1020 → 1224 / 1581 / 1785 MHz`）收益最直接；**严禁渲染期残留 `FastLoad`**。
- **绝对禁忌**：盲目降分辨率、只换 Clang 却保留严格 TSO、全内联访存慢路径炸 I-cache、桌面 5-worker/4-sim-worker 多线程照搬、无脑全量 ThinLTO。

#### 2.2 侧重 B：GPU 着色器与像素填充密集型游戏（重 3D、重后处理、多层透明/阴影）
- **识别信号**：**暂停画面**（物理与 AI 静止）GPU 时间依然高达 `>25–70 ms`；降分辨率和关后处理后帧率立刻大幅上涨（对标：`FH1_SWITCH` Pass 18–31、`AC-SWITCH` 10-12 暂停 `66–71 ms`）。
- **推荐方案**：
  - **着色器预编译必选全离线优化链**（`fh1_corpus_to_dkpk` / `fh1_spv_to_glsl` 模式）：剥离片段输出 `invariant`（省 11–14% SASS）、去 `[[dont_flatten]]`/`[[dont_unroll]]`、将 `ldexp` 改为 `intBitsToFloat`、**拆分 `PS_EarlyZ`（0 条 `KILLS_PIXELS`，实机翻倍 ~2×！）**、把泛用 GS 寄存器从 `209 → 18–29 GPR`、确保大量 PS 落入 `<=32 GPR` 档位。
  - **渲染管线减负顺序（性价比金字塔）**：
    1. **P0 零画质损失**：跳过零速度动态模糊（`−85–90 MB/帧`）、裁剪死 Bloom（精确边界 `bsk < 13u`）、0% 锐化走 `EASU_DIRECT` 跳过 RCAS、1× AA 跳过 MSAA resolve；
    2. **P0 场景侧**：仅对次级反射/后视镜/光照通道（`pass 6/7/8/11`）叠加 `secondary_lod_scale=2.5` 与远距立体角剔除（主视角 `22 m` 保护）；恢复草丛不投影标志（`−44%–49%`）；
    3. **P1 离屏目标协同缩容**：**必须同步缩小阴影图、反射立方体与后台缓冲**（只缩主视口没用！）；立方体 6 面仅 Face-0 排序 + 1..5 复用；
    4. **P2 动态分辨率**：加 `8/90` 非对称滞后 DRS，且 **HUD 永远锁原生 720p**。
- **时钟 / APM 侧重**：GPU 频率（`307–384 → 460.8 / 768 MHz`）收益最大；核查未踩 `0x92220007` 掉频坑。
- **绝对禁忌**：指望 `uam` 里的 `mediump` 提速（实测生成逐字节相同 FP32！）；**全局无脑开** Maxwell `TiledCache`（全通道盲开因阴影与单 quad 后处理每帧 22–26 次 flush 净亏 `+2.0–3.5 ms`；必须像 `FH1` Pass 37 那样**仅对主 3D 720p Color+Depth 与多 draw UI 按通道选择性开启**，阴影与单 quad 0 flush 才是正收益！）；在最终 LDR `RGB10A2` 开 `HwCompression`；靠切整个画质档触发 42 s 重编着色器。

#### 2.3 侧重 C：内存带宽与 EMC 频率敏感型游戏（大缓冲上传、全屏多重后处理、高分辨率贴图/软光栅）
- **识别信号**：提一点 GPU 核频收益很小，但 **拉高 LPDDR4 EMC 频率（`1331 → 1600 MHz`）帧率明显飙升**；剖析显示大量时间花在 `memcpy`、全屏 RT 往返、MSAA resolve、WC 映射或高分辨率纹理采样（对标：`FH1_SWITCH`、`AC-SWITCH`、`DIRT2` 动态 VB、`LaTale-Switch` 720p 软绘）。
- **推荐方案（核心思想：少写、少读、压缩位宽、保持局部性）**：
  - **渲染目标瘦身**：`RGBA16_Float` → **`RG11B10_Float`（带宽减半 + 2× ROP 吞吐！）**；直出 720p Swapchain 做 Tonemap，消除多余全屏中间 RT 读写。
  - **动态缓冲与常量流治理**：绝对禁止读取 Write-Combined 内存；使用 **`DIRT2 shadow_write.h` 64 B NEON Quiet-NaN 哨兵差异上传（−92.2% WC 拷贝！）**；D3D9 用 4 KiB 页跟踪延迟 VB 刷新；命令流 `WriteUboSlice` 从 `768 B → 16–64 B` + 解码器寄存器去重（消 **~84%** 无效 float 常量上传）；**`deko3d_direct_ubo` 保持 `0`**（内联 `0x8e4` 预热 C$/L2 更省带宽也无白闪！）。
  - **贴图与着色器省带宽**：`WANGAN` 式 **`.dksh` 字节级去重（−27.5% VRAM & 更少缓存逐出）**；掌机在三重 Mip-0 保护下启用 `max_tex_size=512`；`h_blk <= 8` 强设 `OneGob`；保留 `16× AF`（对带宽代价极小而路面观感质变）。
  - **软光栅/2D 直出**：必须采用 `LaTale-Switch` `framebuffer_layout.cpp` 的 **`vld1q_u8_x4` 一次吞 64 B + 固定偏移诱导 `STP` + 双线程分带 + 脏列局部重排**。
- **时钟 / APM 侧重**：**EMC（内存频率）是生命线！** 在掌机功耗允许范围内优先拉稳内存带宽，远比盲目把 CPU 超到极限有效。

#### 2.4 侧重 D：内存容量（RAM / VRAM）紧缺型游戏（大开放世界、大贴图集、多模块街机）
- **识别信号**：能进菜单但进大图闪退、报 `ENOMEM`、`2048/3710` 建块崩溃、或 `NRO` normal 而 `NSP` 紫屏重启（对标：`AC-SWITCH` `DATA-01`/`BOOT-01`、`WANGAN` 19 次 `ENOMEM`、`LaTale` room 920、`ac-android` `526 MB`）。
- **推荐方案**：
  - **先写硬预算表（总和 ≤ `3.1 GiB`，留 ≥ `96 MiB` 余量）**，严格分池隔离（`WANGAN` v7 模式：`ENOMEM 19 → 0`）；
  - **共享 Arena 取代逐对象 `DkMemBlock`**（`ImmutableMeshArena` + `TextureArenaSpans` + `CodeAliasSlabPool`）；
  - **砍无意义静态占用**：**检查线程栈**（`DIRT2` 直接回收 **`−430 MiB`**！）、`NACP 0x3035 = 0`（不白丢录像 96 MiB！）、**系统共享 CJK 字体**（省 `16–32 MB` RomFS）、外部化 `PPCFuncMappings` 大重定位表（`FH1` 可省 `14–16 MB` NRO）、切图立即驱逐（`LaTale` `64 MB` 上限 + `32×32` 流送峰值 `1.11 MiB`）；
  - **按“解压后”而非“磁盘大小”估算显存**；警惕 Switch 2 `mimalloc` **`>64 KiB` 对齐旁路返回 `nullptr`**！

#### 2.5 侧重 E：SD 卡 I/O 与资产流送密集型游戏（数千小文件、频繁 `stat`、长启动黑屏）
- **识别信号**：拷卡极慢、模拟器秒进实机卡 1–2 分钟、跑图途中突然猛停 100–200 ms（对标：`AC-SWITCH` `17,664` 小文件、`RR3` `44,386` 行日志与 `120 s` 启动、`DIRT2` 磁盘 shader cache 卡死）。
- **推荐方案**：
  - **>3,000 个小文件立即打成定长索引归档**（`ACRP` 模式：单条 ≤64 KiB、不整包解压、松散覆盖优先）；
  - **为 VFS `stat()` 加多级内存缓存**（`RR3` `1024/16384/8192`）；
  - **日志与存档全面异步化/静默化**（异步日志 `27.1→0.013 ms`、关生产日志 `41.87→7.14 ms`、45-tick 合并刷盘 + 异步存档 `53.1→0.007 ms`）；
  - **Switch 1 禁无界磁盘 shader cache**（改离线 `.dkpk` 或只读内存预热 `D2SP`）；
  - **轻量鸣谢先行**，把大文件扫描/哈希放进可取消的异步加载画面，分别计时 5 个启动节点。

#### 2.6 侧重 F：物理 / 低延迟 / 固定时钟实时密集型游戏（拟真赛车、格斗、音游、街机）
- **识别信号**：掉帧时变成慢动作、加速异常、或出现 `240 ms` 物理追赶死亡螺旋（对标：`AC-SWITCH` `333 Hz`、`WANGAN` `59.94 Hz`）。
- **推荐方案**：
  - **固定步长与渲染解耦**，严禁渲染帧率决定物理步长；
  - 街机类上 **`GraphicsManager+0x39` 式自适应跳帧**（补偿 `50 µs` 时钟偏斜保 `59.94 Hz` 逻辑）；
  - 拟真类上 **10 层碰撞加速 + NPC 异步预取（`−98.5%`）+ `48 ms` 实时帧物理让步**；
  - 输入层加 **零物理步挂起保留 + 单次消费 + 双键互斥释放屏障**；
  - 任何物理改动必须走 **同入口状态同输入带 A/B 对照**，严禁为了帧率暗改 IEEE-754 精度。

---

### 三、两大高频技术选型决策树（收藏即用）

#### 3.1 着色器预编译方案 4 选 1 决策树

```text
你的图形后端是 deko3d 还是 DXVK/NVK / Mesa？
├─ deko3d（离线必须用 uam 编成 Maxwell .dksh！）
│   ├─ 着色器 ≤ 20 个（自研 GLSL，如 AC-SWITCH）
│   │    → 【方案 1：CMake 构建期内嵌 embedded_shaders.h】
│   │      prepare_fsr_shaders.py(展开 #include) → uam → embed_shaders.py
│   ├─ 着色器 100~2,000 个（多来源且重复度高，如 WANGAN Cg→GLSL）
│   │    → 【方案 2：去重 .dksh 目录 + 有序 C 槽位表 + 9 道闸门】
│   │      uam_bindings → uam_layout → uam_build.py --emit-c → check_shidertab.py → drift_negative.sh
│   └─ 着色器 数千~数万个（如 FH1 Xenos ucode 13,467 个）
│        → 【方案 3：全离线并行编译 + Maxwell 特化优化 + 排序二进制包 .dkpk】
│          corpus.blob → SpirvShaderTranslator → fh1_spv_to_glsl.cpp → uam → fh1_shaders.dkpk
└─ DXVK/NVK 或 Mesa/EGL（无法用 uam 直接吐 DKSH）
    ├─ DX11/DX9（如 DIRT2）
    │    → 【方案 4A：离线去重只读 DXBC 包 (D2SP) + 启动内存预热】
    │      package_dx11_shaders.py → DIRT2_DX11_SHADER_PRELOAD（Switch 1 严禁写磁盘 cache！）
    └─ Android GLES（如 RR3）
         → 【方案 4B：运行期定向着色器注入 + 3D-only pass gate（next_shaders.cpp）】
```

#### 3.2 图形后端 5 选 1 决策树

1. **纯 2D 精灵/UI、每帧软绘**：优先 **`block-linear-720p` NEON 软光栅直出**（稳 60 FPS、零 GPU 驱动踩坑）。
2. **想要极致 Switch 1 帧率且能控着色器**：首选 **`deko3d`**（必带第 4 章 3 个 `--wrap` 修复与 Pass 32 白闪护栏）。
3. **Android GLES / 开源 GL 引擎快速点亮**：选 **Mesa/EGL**（记得防 surfaceless 与 `GL_RENDERER` 身份坑）。
4. **PC DX11 重度依赖现代语义**：选 **DXVK → NVK**（必关磁盘 cache、必做 `objcopy` 26 符号重命名、必配 `shadow_write.h`）。
5. **Switch 2 专版构建**：直接上 **次世代原生 Vulkan 后端**，并单独打包与测试。

---

### 四、从零到 60 FPS 的五阶段教程路线图

不要试图第一周就把画质、MOD、60 FPS、NSP 全做完！按这 5 个关卡推进，**每关不过验收绝不跳关**：

1. **Stage 1（立项鉴定与最小点亮）**：只读扫 SHA-256 / 架构 / 依赖 / 文件数 / 解码后内存 → 查 GitHub 上游与许可防火墙 → 选定路线与着色器方案 → 在模拟器亮出首帧与第一行 `BUILD_ID` 日志。
2. **Stage 2（实机最小垂直切片）**：打通 `NPDM`/`NACP 0x3035=0`/`elf2nso`/加密回读 → 实机 HOME 启动 → 菜单 → 1 关/1 车可操控 → 连续音频 → 手柄/触控 → 12 代原子存档 → 正常退出不报错 → 重进读档。
3. **Stage 3（先定瓶颈，再做“无损大刀”）**：用暂停画面对比 + `544p vs 360p` + 4 层剖析器锁定瓶颈属 CPU / GPU / 带宽 / 内存 / IO 哪一类 → **优先砍 100% 确定的无损大头**（Smart-TSO、SSA、零速度后处理跳过、`PS_EarlyZ`、关日志、异步存档、`ACRP`、共享 Arena）。
4. **Stage 4（画质—帧率预设标定与闪屏清零）**：跑 ABBA/BAAB 与 A/A 负控 → 标定 3–4 档预设（掌机/平衡/性能/底座，明确标注实测频率）→ 补齐休眠恢复 APM 重下发 → 实机长跑消除白闪/卡顿/OOM。
5. **Stage 5（工程化交付、NCA LZ4 瘦身与 MOD 生态）**：补齐 FAT32 `<3.80–3.85 GiB` Multi-NSP 并接入 **HOS 12.0+ 原生 NCA LZ4 压缩层（`hacBrewPackLZ` / `hbptool --separatedlc --level 9` + `keptcheck` 回读，注意实机 `HOS >= 12.0.0` 且为 Eden v0.2.1 保留非压缩测试路径）** 或增量 SD 根目录更新包、双线 `-CleanLoader`/源码审阅打包、若支持 MOD 则配独立只读转换器与机内 ≥1 MiB 栈原子导入器 → 保留完整 `SHA256SUMS.txt` 与失败/未测记录（如 `NOT_RUN_ON_DEVICE`）。

---

### 五、新项目“6 问开工处方模板”（立项时复制填写）

1. **源平台 / CPU / 引擎 / 主 EXE SHA-256**：`________` → 对应主路线（第 1 节表）：`________`
2. **主瓶颈预判**（CPU / GPU / 内存带宽 / RAM 容量 / SD IO / 固定物理）：`________` → 第一优先动刀（第 2 节）：`________`
3. **图形后端与着色器预编译方案**（方案 1/2/3/4A/4B）：`________`（是否已禁用 Switch 1 磁盘 shader cache？`是`）
4. **包体、NCA LZ4 与小文件规模**：原始总体积 `____ GiB` → 是否启用 **HOS 12.0+ NCA LZ4 (`hbptool`/`hacBrewPackLZ` Level 9 + 64K/16K 去重)** 压入 `____ × <3.80 GiB` FAT32 Multi-NSP？（校验是否已换用 `keptcheck`/`--verify` 而非 `hactool`？`是`；是否需为 Eden v0.2.1 保留未压缩包？`____`）；小文件数 `____`（是否 >3,000 需 `ACRP`？）；解码后 GPU 峰值估算 `____ MiB`（是否保留 ≥96 MiB 安全余量？）
5. **可复用 GitHub 上游与许可隔离策略**：直接借用 `________`；放 `reference/` 不编译 `________`；独立 GPL 子进程 `________`；清洁室重写 `________`
6. **最小垂直切片验收目标与诚实边界**：`BUILD_ID` + `NACP 0x3035==0` + 实机 HOME 启动 + `____` 核心场景 + 音频 + 存档 + 正常退出 + ABBA 基准场景 `________`


---

<a id="chapter-18"></a>

## 第 18 章：18 · 代码行级范式大全、核心子系统手把手实现与性能优化实战教程

## 代码行级范式大全、核心子系统手把手实现教导与性能优化实战教程

很多文档只告诉你“应该优化内存序”“应该做好生命周期”“应该自研剖析器”，却没告诉你**具体每一行 C/C++/NEON/GLSL 代码该怎么写才不会在 Switch 实机上踩雷**。本章全部摘自 各移植工作区 真实上机源码，分三部分手把手教导：
1. **20 条 Switch 代码行级范式（`❌ 必踩坑写法` vs `✅ 生产标准范式`）**；
2. **6 大核心底层子系统实现方案手把手教导**（虚拟内存多视图别名、零 TLS 三级间接跳转分发、实机 PC 采样与栈回溯剖析器、Applet 生命周期与休眠重超频、零阻塞日志与共享字库字幕、HLS 广告清洗与硬解回退）；
3. **5 堂从 15 FPS 到 60 FPS 的性能优化实战改造课**（按“症状 → 诊断 → 改造前 → 改造后 → 验收”标准流程教学）。

---

### 一、20 条 Switch 代码行级标准范式（`❌ 错` vs `✅ 对`）

#### 1.1 CPU / 编译器 / 访存行级范式

##### 范式 1：客体内存基址隐藏符号 + 函数局部 `__restrict` 指针（源自 `DIRT2 x86.h`）
- ❌ **错误写法**：`extern uint8_t* recomp_mem;` 并在每次访存直接用全局 `recomp_mem[addr]`（走 GOT 查表，且编译器怀疑每次写客体内存都可能覆盖 `X86* c` 结构体，导致寄存器疯狂重装）。
- ✅ **标准范式**：
  ```c
  #define RECOMP_RESTRICT __restrict
  #define RECOMP_HIDDEN   __attribute__((visibility("hidden")))
  extern RECOMP_HIDDEN uint8_t* recomp_mem; // PC-relative 寻址，消掉 GOT 间接层
  // 每个生成函数入口绑定局部 restrict 指针：
  uint8_t* RECOMP_RESTRICT m = recomp_mem;  // 与 X86* RECOMP_RESTRICT c 彻底解除别名冲突
  ```

##### 范式 2：128 位向量按值 SSA 传递（源自 `DIRT2 x86.h`）
- ❌ **错误写法**：用 `union XMM { float f[4]; uint32_t u[4]; }` 做局部变量计算（取地址与 union 成员切换导致 52 次栈溢出）。
- ✅ **标准范式**：
  ```c
  typedef float   recomp_v4f __attribute__((vector_size(16)));
  typedef int32_t recomp_v4i __attribute__((vector_size(16)));
  typedef recomp_v4f XmmVal; // 全程常驻 ARM64 v0..v31 寄存器，0 次栈溢出！
  ```

##### 范式 3：热路径强制内联对齐访问 + 冷路径外联 `noinline` 非对齐回退（源自 `DIRT2 x86.h`）
- ❌ **错误写法**：把 `memcpy + __atomic_thread_fence` 直接全内联进每次 `rd32`（热点函数指令数从 `4,607 → 8,055`，直接撑爆 Cortex-A57 的 32 KiB L1 I-cache）。
- ✅ **标准范式**：
  ```c
  #define RECOMP_MEM_INLINE static inline __attribute__((always_inline))
  #define RECOMP_MEM_COLD   static __attribute__((noinline, unused))

  RECOMP_MEM_COLD uint32_t recomp_rd32_unaligned_m(const uint8_t* m, uint32_t a) {
      uint32_t v; memcpy(&v, m + a, 4);
      __atomic_thread_fence(__ATOMIC_ACQUIRE);
      return v;
  }
  RECOMP_MEM_INLINE uint32_t rd32_acq_m(const uint8_t* RECOMP_RESTRICT m, uint32_t a) {
      const uint8_t* p = m + a;
      if (__builtin_expect(((uintptr_t)p & 3u) == 0, 1))
          return __atomic_load_n((const uint32_t*)p, __ATOMIC_ACQUIRE); // 单条 ldar！
      return recomp_rd32_unaligned_m(m, a);
  }
  ```

##### 范式 4：单指令非对齐 Relaxed 读写（源自 `DIRT2 x86.h`）
- ❌ **错误写法**：为了防未对齐 UB 手写 4 次单字节移位拼接，或强转 `*(uint32_t*)p`（触发 C 严格别名与对齐 UB）。
- ✅ **标准范式**：
  ```c
  // GCC/Clang 在 ARMv8 下会把定长 2/4/8/16 字节 memcpy 100% 编译成单条原生非对齐 ldr/str！
  RECOMP_MEM_INLINE uint32_t rd32_rlx_m(const uint8_t* RECOMP_RESTRICT m, uint32_t a) {
      uint32_t v; memcpy(&v, m + a, 4); return v;
  }
  ```

##### 范式 5：大端主机（Xbox 360 PPC）小端宿主零 UB 浮点读写（源自 `FH1 audio_update.cpp`）
- ✅ **标准范式**（C++20 `std::bit_cast` + `std::byteswap`）：
  ```cpp
  uint32_t Load32(uint8_t* base, uint32_t addr) {
      uint32_t v; std::memcpy(&v, Host(base, addr), 4); return std::byteswap(v);
  }
  float LoadF32(uint8_t* base, uint32_t addr) { return std::bit_cast<float>(Load32(base, addr)); }
  void StoreF32(uint8_t* base, uint32_t addr, float val) {
      const uint32_t bits = std::byteswap(std::bit_cast<uint32_t>(val));
      std::memcpy(Host(base, addr), &bits, 4);
  }
  ```

---

#### 1.2 Horizon OS / 线程 / TLS / ABI 行级范式

##### 范式 6：禁止 `std::thread::detach()`，改用显式 1 MiB 栈 `threadCreate`（源自 `AC-SWITCH` & `ani-switch`）
- ❌ **错误写法**：`std::thread(worker).detach();`（`libnx` `pthread_detach` 返回 `ENOSYS=88` → `std::terminate()`！默认小栈还会在解析 JSON/KN5/HLS 时静默踩栈崩溃）。
- ✅ **标准范式**：
  ```cpp
  Thread worker{};
  // 显式 1 MiB 栈，优先级 0x2c（安全区间 [0x1E..0x36]），cpuid = -2（默认核心）
  Result rc = threadCreate(&worker, run_job, &job, nullptr, 1024 * 1024, 0x2c, -2);
  if (R_SUCCEEDED(rc)) rc = threadStart(&worker);
  // 结束时必须：threadWaitForExit(&worker); threadClose(&worker);
  ```

##### 范式 7：`appletUnlockExit()` 必须在 `main()` 返回**之前**执行（源自 `ani-switch v28.1`）
- ❌ **错误写法**：在 `userAppInit()` 调 `appletLockExit()`，把 `appletUnlockExit()` 放进 `userAppExit()`（`userAppExit` 在 `main()` 返回**之后**运行，违反 `libnx` 契约，按 HOME 退出会卡 15 秒超时并直接**卡死蓝屏**！）。
- ✅ **标准范式**：
  ```cpp
  int main(int argc, char** argv) {
      appletLockExit();
      while (appletMainLoop()) { /* 主循环 */ }
      shutdownAllBackgroundWorkersAndAudio(); // 先停线程与音频/网络
      appletUnlockExit();                     // 必须在 main return 之前解锁！
      return 0;
  }
  ```

##### 范式 8：512 B `.tdata` 零填充防模拟器 TLS `ThreadType::name_pointer` 崩溃（源自 `FH1 fh1_switch_main.cpp`）
- ✅ **标准范式**：
  ```cpp
  // 保证 TPIDRRO_EL0 + 0x1F8 附近的 +0x1A8 永远为 0，防模拟器检查 nn::os::ThreadType::name_pointer 读野指针崩溃
  alignas(16) __attribute__((used)) thread_local uint8_t g_tls_nn_threadtype_pad[512] = {1};
  // main() 第一行锚定防 LTO 裁掉：
  volatile uint8_t tls_pad_anchor = g_tls_nn_threadtype_pad[0]; (void)tls_pad_anchor;
  ```

##### 范式 9：Bionic `__atomic_cmpxchg` 返回值反转桥接（源自 `RealRacing3-switch`）
- ❌ **错误写法**：`return __sync_bool_compare_and_swap(ptr, oldv, newv);`（Bionic 约定 **`0` 才是成功**，写反会导致客体自旋锁死锁！）。
- ✅ **标准范式**：
  ```cpp
  extern "C" int bionic_atomic_cmpxchg(int old_val, int new_val, volatile int* ptr) {
      return __sync_bool_compare_and_swap(ptr, old_val, new_val) ? 0 : 1; // 0 = SUCCESS!
  }
  ```

##### 范式 10：HOS 固件 13.0.0+ 线程 Tick 查询兼容（源自 `DIRT2 profiler_switch.cpp`）
- ✅ **标准范式**：
  ```cpp
  u32 tick_info() {
      return hosversionAtLeast(13, 0, 0) ? InfoType_ThreadTickCount
                                         : InfoType_ThreadTickCountDeprecated;
  }
  ```

---

#### 1.3 `deko3d` / Maxwell GPU / GLSL 行级范式

##### 范式 11：提交 GPU 命令前排空 Cortex-A57 Write-Combining 缓冲（源自 `FH1 Pass 32`）
- ✅ **标准范式**：
  ```cpp
  inline void DrainCpuWriteCombining() {
      __asm__ volatile("dsb st" ::: "memory");
  }
  // 每次写完 CpuUncached 顶点/UBO/命令缓冲、调 dkQueueSubmitCommands 之前必调！
  ```

##### 范式 12：拆分 `0x90110369` 双屏障防着色器缓存早于 L2 失效（源自 `FH1 Pass 32`）
- ❌ **错误写法**：`dkCmdBufBarrier(cb, DkBarrier_Full, DkInvalidateFlags_Image | DkInvalidateFlags_Descriptors | DkInvalidateFlags_L2Cache | DkInvalidateFlags_Shader);`（会把 Shader 无效化发在 `L2_SYSMEM_INVALIDATE` **之前**，引发真机右 2/3 白闪！）。
- ✅ **标准范式**：
  ```cpp
  dkCmdBufBarrier(cb, DkBarrier_Full,
                  DkInvalidateFlags_Image | DkInvalidateFlags_Descriptors | DkInvalidateFlags_L2Cache);
  dkCmdBufBarrier(cb, DkBarrier_None, DkInvalidateFlags_Shader);
  ```

##### 范式 13：小高度纹理（`h_blk <= 8`）强制 `OneGob` 防 2× 显存踩邻图（源自 `FH1 Pass 27`）
- ✅ **标准范式**：
  ```cpp
  if (dst_h_blk <= 8u) { // 如 1024x32 BC4 HUD 条、32x32 BC3 按钮、256x1 LUT
      maker.flags |= DkImageFlags_CustomTileSize;
      maker.tileSize = DkTileSize_OneGob;
  }
  ```

##### 范式 14：`.dksh` 代码段 `DkMemBlock` 对齐防 `0x1759` 用户态拒绝（源自 `WANGAN M4-03`）
- ✅ **标准范式**：
  ```cpp
  const uint32_t aligned_code_size =
      (dksh_bytes + DK_SHADER_CODE_UNUSABLE_SIZE + DK_MEMBLOCK_ALIGNMENT - 1u)
      & ~(DK_MEMBLOCK_ALIGNMENT - 1u); // 尾部补 0x400 并向上对齐 0x1000！
  ```

##### 范式 15：Maxwell GLSL 用 IEEE-754 指数位构造替代 `ldexp(1.0, e)` + 剥离片段 `invariant`（源自 `FH1 fh1_spv_to_glsl.cpp`）
- ❌ **错误写法**：`invariant out vec4 fragColor;` + `ldexp(1.0, bitfieldExtract(v, off, 6))`（禁用整个 PS 的 FFMA 融合，每次采样多花 10–14 条 SASS 和 2–4 GPR）。
- ✅ **标准范式**（当有符号 6-bit `e ∈ [-32, +31]` 时，`127 + e ∈ [95, 158]` 恒为规格化 2 的幂）：
  ```glsl
  out vec4 fragColor; // 绝不加 invariant！
  float scale = intBitsToFloat((127 + bitfieldExtract(v, off, 6)) << 23);
  ```

##### 范式 16：绝不读 Write-Combined 映射内存，用 64 B NEON `veorq_u8 + vmaxvq_u32` 做差异扫描（源自 `DIRT2 shadow_write.h`）
- ✅ **标准范式**：
  ```cpp
  const uint8x16_t d0 = veorq_u8(vld1q_u8(a +  0), vld1q_u8(b +  0));
  const uint8x16_t d1 = veorq_u8(vld1q_u8(a + 16), vld1q_u8(b + 16));
  const uint8x16_t d2 = veorq_u8(vld1q_u8(a + 32), vld1q_u8(b + 32));
  const uint8x16_t d3 = veorq_u8(vld1q_u8(a + 48), vld1q_u8(b + 48));
  const uint8x16_t any = vorrq_u8(vorrq_u8(d0, d1), vorrq_u8(d2, d3));
  const bool equal64 = (vmaxvq_u32(vreinterpretq_u32_u8(any)) == 0);
  ```

---

#### 1.4 I/O / 字符串 / Windows 工具行级范式

##### 范式 17：绕开 `newlib` stdio 锁与模拟器 stdout IPC 死锁的裸写日志（源自 `ani-switch v29.2/v30`）
- ❌ **错误写法**：多线程高频 `printf(...)` + `fopen/fprintf/fflush`（Eden 模拟器 guest stdout socket IPC 有 Bug 会**永久卡死进程**；`newlib` stdio 全局锁还会拖住渲染线程）。
- ✅ **标准范式**：stdout 走 **256 槽无阻塞环形队列 + 独立低优泵线程**（满则丢副本绝不阻塞主线程）；关键启动 breadcrumb 写盘走裸 POSIX `open(path, O_WRONLY | O_CREAT | O_APPEND, 0666)` + 单次 `write()` + `close()`。

##### 范式 18：UTF-8 中文安全折行，严禁劈裂多字节汉字（源自 `AC-SWITCH mod_import_menu.cpp`）
- ✅ **标准范式**：
  ```cpp
  // 若截断点落在 UTF-8 延续字节 (10xxxxxx, 即 (byte & 0xC0) == 0x80)，向左回退到字符首字节！
  while (n > 0 && n < text.size() && (static_cast<unsigned char>(text[n]) & 0xC0) == 0x80) {
      --n;
  }
  ```

##### 范式 19：Windows 便携工具中文路径零乱码双件套（源自 `AC-SWITCH THIRD_PARTY_NOTICES.md`）
- ❌ **错误写法**：`int main(int argc, char** argv)` + `std::filesystem::path(std::string)`（控制台 `65001` + 系统 ACP `936` 时把 UTF-8 当 GBK 解析，直接抛未捕获 `filesystem_error`！）。
- ✅ **标准范式**：前端 `-municode` `wmain(int argc, wchar_t** argv)` 将 UTF-16 显式转 UTF-8；核心层统一调 `std::filesystem::u8path(utf8_str)`。

##### 范式 20：Git Bash / MSYS2 调 Docker 必加 `MSYS_NO_PATHCONV=1`（源自 `LaTale` & `WANGAN`）
- ✅ **标准范式**：
  ```bash
  MSYS_NO_PATHCONV=1 docker run --pull never --rm --network none \
    -v "$(cygpath -m "$ROOT"):/workspace" -w /workspace "$IMAGE" ...
  ```

---

### 二、6 大核心子系统实现方案手把手教导

#### 2.1 方案教导 1：如何在 Horizon OS 实现多视图虚拟内存别名（不炸 `0xD401` 和 `0xCE01`）
静态重编译（如 Xbox 360 5 视图镜像）在 Switch 上有两个死穴：① 普通堆内存没有 `MemState_MapProcessAllowed`，直接调 `svcMapProcessMemory (0x74)` 必报 **`0xD401`**；② 按 4 KiB 零碎映射几千页会耗尽内核 `KMemoryBlock` slab 报 **`0xCE01`**。
**标准三步实现（见 `FH1 guest_memory_switch.cpp`）**：
1. **回环 HIPC 自取真 `KProcess` 句柄**：`CUR_PROCESS_HANDLE (0xFFFF8001)` 伪句柄在某些跨映射 SVC 下受限；用 `svcCreateSession` 建一对本地会话，发一条带 `CUR_PROCESS_HANDLE` copy-handle 的 HIPC 消息给自己线程（`LoopbackProcHandleReceiver`），从 `req.data.copy_handles[0]` 拿到真实进程句柄并缓存。
2. **`16 MiB CodeAliasSlab` 一次性晋升**：用 `aligned_alloc` 拿 `16 MiB` 连续块 → 调一次 `svcMapProcessCodeMemory (0x77)` + `svcSetProcessMemoryPermission(..., Perm_Rw) (0x73)` 将其晋升为单块 `MemType_ModuleCodeMutable`（**注意：晋升期间原 `host_backing` 被内核借走解映射，绝对禁止读写或 flush！**）。
3. **`1 MiB` 粗粒度 Tile 切片多视图共享**：在 `16 MiB` slab 内用有序空闲区间表切片，通过 `svcMapProcessMemory (0x74)` 同时映射到多个客体视图，`KMemoryBlock` 分裂数直接减少 **20–40×**。

#### 2.2 方案教导 2：如何实现零 TLS、O(1) 延迟的三级间接调用分发器
在重编译二进制中，虚函数和函数指针每秒调用百万次。**绝不要在热路径查 `thread_local` 或 `std::unordered_map`！**
**标准三级实现（见 `DIRT2 dispatch.cpp`）**：
1. **所有导入/COM 虚表/回调统一分配在 `[kThunkBase, 0xFFFFFFFF]` 且 16 字节对齐**：`idx = (addr - kThunkBase) >> 4` 直接索引 `std::atomic<recomp_fn> g_flat_thunks[65536]`——**1 次内存读取、0 哈希、0 锁、0 失效**。
2. **静态 `.text` 函数走挂在 `X86* c`（即寄存器 `x0`！）上的每线程 2,048 槽 16 B L1 缓存（`X86::icache`，32 KiB）**：因为 `c` 本来就在第一个参数寄存器 `x0` 里，直接偏移取指针，**0 次 TLS 系统调用、0 栈帧，直接尾调用 `br`**。
3. **L1 未命中回退到只读 524,288 槽开放寻址全局表**（负载率 30.5%，Fibonacci 乘法哈希 `(a * 0x9E3779B1u) >> 13`，平均仅 **1.08 次探测**，零锁零二分）。

#### 2.3 方案教导 3：如何在 Switch 实机写出永不死锁的 PC 采样与调用栈剖析器
Switch 没有现成的 Linux `perf`。要精准找出到底哪几个重编译函数吃掉了 90% CPU，直接照抄 **`DIRT2 profiler_switch.cpp` 四大设计要点**：
1. **20 Hz 线性同余随机抖动休眠**：`jitter = jitter * 1664525u + 1013904223u; delay = 40ms + jitter % 20ms;` —— 绝不能用固定 50 ms 周期，否则会与 60/30 FPS 帧循环锁相（phase-lock），永远只采到同一阶段！
2. **暂停→读寄存器→安全栈回溯→立即恢复**：用 `svcSetThreadActivity(h, ThreadActivity_Paused)` 暂停目标 worker → `svcGetThreadContext3(&ctx, h)` 拿 `pc`、`lr`、`fp`、`sp` → 严格校验 `[stack_lo, stack_hi)` 边界走 `fp` 链回溯 12 层 → `svcSetThreadActivity(h, ThreadActivity_Runnable)`。
3. **恢复失败防死锁铁律**：如果线程已被暂停而 `Runnable` 恢复调用居然失败，**绝对禁止调用 `printf`/用户态日志（被暂停的 worker 可能正持有日志锁/堆锁！）**，必须立刻 `svcBreak(BreakReason_Panic, ...)` 请求内核转储并退出。
4. **剖析线程期间绝不让被采线程注册/注销抢同一把锁**：持注册表互斥锁保护句柄生命周期。

#### 2.4 方案教导 4：Applet 焦点/休眠重超频与限流启动日志器
照抄 **`FH1 fh1_switch_main.cpp`**：
- 注册 `appletHook(&cookie, OnSwitchAppletHook, &state)`：收到 `AppletHookType_OnExitRequest` 通知 UI 主线程优雅收尾；收到 `AppletHookType_OnResume` 或 `OnFocusState == InFocus` 时只置原子标志 `reboost_pending = true`，由主循环安全重下发官方 APM 超频配置（不在回调内做重阻塞 IPC！）。
- 自定义 `SwitchBootLogSink`：非 `critical` 错误用原子计数器硬限前 **128 条**、单行截断 **384 字节** 并把 `\r\n` 替换为空格，既留足第一现场证据，又绝不会因为某个每帧报错的 shader 把 SD 卡写爆拖成 1 FPS。

#### 2.5 方案教导 5：免打包 30 MB 字体的系统共享中文字库提取（同时喂 UI 与 `libmpv` 外挂字幕）
照抄 **`ani-switch v31`**：调用 `plGetSharedFontByType(&font, PlSharedFontType_ChineseSimplified)` 直接拿到 Switch 固件内存里的官方简体中文 TTF 地址与大小，UI 层直接用 `stb_truetype` / FreeType 从内存加载，播放器层写出/挂载给 `mpv` 的 `sub-fonts-dir` + `sub-font`，既彻底消灭外挂 ASS/SRT 字幕缺字方块，又为 RomFS 净省 **16–32 MB**！

#### 2.6 方案教导 6：Switch 流媒体/网络栈避坑标准方案（无 `ff_https` + HLS AES-128 + 硬解回退）
照抄 **`ani-switch v30–v33`**：
- devkitPro portlibs 的 `switch-ffmpeg` **未编译 `ff_https_protocol`**（只支持明文 `http://`）：因此局域网纯 IP `http://` 可直喂 `mpv`，一切公网 `https://` 统一由 C++ `cpr + mbedTLS 2.28 (TLS 1.2) + 3 路 DNS 回退 (8.8.8.8 → 223.5.5.5 → 119.29.29.29)` 拉取分片，通过 `mbedtls_aes_crypt_cbc` 原生解密 `#EXT-X-KEY:METHOD=AES-128` 并剥离 `#EXT-X-DISCONTINUITY` 广告切片后无缝喂给播放器；
- 监听解码错误计数：连续捕获 **3 次** `hardware decoding` 错误立即自动切 `hwdec=no`（4 线程 NEON 软解），兼顾低功耗与零花屏。

---

### 三、5 堂性能优化手把手改造教程（Before → After 实战课）

#### 第 1 课：把 15 FPS 的静态重编译 CPU 瓶颈拉到 45+ FPS（`DIRT2` 路线）
1. **看症状**：降到 `640×360` 帧率不变，GPU 占 35%。
2. **采热点**：开 `DIRT2_PROFILE_PC=1` 跑 30 秒固定赛道，用 `analyze_switch_pc.py` 导出前 95 个最热生成文件与前 20 个热点函数。
3. **第 1 刀（Smart-TSO + SSA）**：打开 `--smart-tso`，把普通堆与全部浮点/SSE 读写切到 `rd*_rlx_m`/`xv_rd128_rlx_m`，把 `union XMM` 切到按值 `XmmVal`，冷未对齐路径挂 `RECOMP_MEM_COLD`。反汇编核验热点函数栈溢出归零、`dmb` 减少 90%+。
4. **第 2 刀（原生 Hook + 直存指针）**：对 `memcpy`/`memset`/高频数学函数写原生 AArch64 hook 并跑 **70,000 次 Unicorn 差分验证**；把 COM 包装器的 4 路哈希表删掉，直接把宿主指针存在 `[proxy + 8]`。
5. **第 3 刀（定点 ThinLTO）**：仅把采样出的 Top-95 分块传给 `--lto-chunks` 用 Clang 22 `-O3 -mcpu=cortex-a57 -flto=thin` 编译归档。
6. **验收**：同赛道 8 车 ABBA 复测，`15 FPS → 45.5 avg / 54.9 peak FPS`。

#### 第 2 课：把 12 FPS 的 Maxwell GPU 着色器瓶颈直接翻倍到 48+ FPS（`FH1` 路线）
1. **看症状**：菜单 50 FPS，进大世界暴跌至 12 FPS，GPU 耗时 >40 ms。
2. **查反汇编与 GPR**：统计 `.dksh` 的 GPR 分布与 `KILLS_PIXELS` 标志。发现 2,210 个主世界 PS 哪怕根本不用 alpha-test 也带着 `discard` 分支禁用了 Early-Z，且大量 PS >32 GPR、泛用 GS 高达 209 GPR！
3. **第 1 刀（着色器特化与语法减负）**：在离线 `fh1_spv_to_glsl.cpp` 剥离片段 `invariant`、去掉 `[[dont_flatten]]`、改 `ldexp` 为 `intBitsToFloat`；为不丢弃像素的管线静态拆出 **`PS_EarlyZ`**（0 条 `KILLS_PIXELS`）与 **`PS_DepthAlpha`**，把 GS 按插值数分级压到 **18–29 GPR**。
4. **第 2 刀（砍无效带宽）**：把 HDR 中间目标从 `RGBA16F` 改为 **`RG11B10_Float`（2× ROP）**；检测到零速度时直接跳过动态模糊后处理（省 85–90 MB/帧）；死 Bloom 跳过收紧到 `bsk < 13u`。
5. **验收**：实机直接从 `11–13 FPS → 23–25 FPS`（仅 Early-Z 一项翻倍）→ `47.4–48.0 FPS`，模拟器锁 `60.0 FPS`，且真机无右半屏白闪。

#### 第 3 课：消灭 2.76 MB 动态缓冲每帧 90% 的无效写合并拷贝（`DIRT2` 路线）
1. **看症状**：每帧 `Map(WRITE_DISCARD)` 耗时高，带宽吃紧，但游戏其实每帧只写了大缓冲池的前面一小截。
2. **改造**：分配一块普通可缓存 `shadow` 缓冲，初始化填满 16 B Quiet-NaN 哨兵 `kDiscardSentinel`；游戏写 `shadow`；`Unmap` 时用 `chunk64_eq_sentinel`（4 路 `vld1q_u8` + `veorq_u8` + `vmaxvq_u32`）64 B 步进扫描，**只把被改动的跨度 `memcpy` 到 GPU WC 地址，并顺手把这段重置回哨兵**（绝不读 WC 目标内存！）。
3. **验收**：WC 写入字节数实测下降 **−92.2%**，且画面逐像素零差异。

#### 第 4 课：根治跑图途中每隔几秒猛卡 150–260 ms 的物理/碰撞尖峰（`AC-SWITCH` 路线）
1. **看症状**：平均帧率尚可，但在 Magione / 15 车 Spa 偶发 150–269 ms 巨型卡顿。
2. **先拆打点**：把读盘、CRC32、三角装配、空间索引构建、主线程等待、物理追赶步数拆成 6 个独立计时器——发现同步切块构建碰撞 + 单帧死追 240 ms 物理步是元凶！
3. **改造**：4 m 稀疏网格预计算 + 扁平 `contact_view` + 32 槽栈上缓存（零堆分配）+ Slice-by-4 CRC32 + **NPC 后台异步预取池**（主线程只切指针，`102.55 → 1.51 ms`）+ **单帧 48 ms 物理让步上限**。
4. **验收**：长卡顿彻底消失，且同输入带 A/B 验证 333 Hz 物理轨迹与刹车距离不漂移。

#### 第 5 课：把冷启动 120 秒和“点图标黑屏怀疑死机”压到秒开（`RR3` + `AC-SWITCH` 路线）
1. **看症状**：点图标黑屏好几秒才出画面，或者进菜单前转圈 1–2 分钟。
2. **五段计时**：`HOME 点击 → main() 入口 → 首次 GPU 提交 → 首张可见画面 → 菜单可操作`。
3. **改造**：① **第一帧只画轻量 Logo/“正在准备”**，把太阳阴影、反射、HUD、144 MB 赛道校验全部挪到首帧亮出之后的带进度条可取消任务里；② 为高频 VFS `stat()` 加 `1024/16384/8192` 三级内存缓存，常驻 Pinned 4.2 MB 核心索引（`RR3` `120 s → 10 ms`）；③ 把 >3,000 个小文件合并为定长索引 `ACRP`，关掉生产构建的万行同步日志。
4. **验收**：用手机录像实测点图标到首张可见画面时间，并用干净 SD 卡与升级旧档各跑一次冷启。


---

<a id="chapter-19"></a>

## 第 19 章：19 · Switch 项目工程总宪章：项目规矩、证据五态、门禁冻结律与多 Agent 规范

## Switch 移植项目工程总宪章：项目规矩、目录边界、证据等级、门禁纪律与多 Agent 规范

技术方案决定项目能不能跑起来，**项目的规矩（Engineering Governance）决定项目会不会在迭代到第 20 版时变成“没人知道哪版真测过、改好 A 坏了 B、旧包当新包测、多 Agent 互相踩代码、甚至误触版权红线”的烂摊子**。

本章将 `FH1_SWITCH/AGENTS_SWITCH.md`、`WANGAN_SWITCH_STARTER/AGENTS.md`、`ani-switch/AGENTS.md`、`AC-SWITCH` 发布策略与 `LaTale-Switch` 合规章程汇总为**所有新老 Switch 移植项目必须统一遵守的「工程总宪章」**。

---

### 一、工作区与资产隔离八条铁律（项目底线）

1. **原版输入绝对只读**：用户的原版游戏目录、APK/OBB、XEX、PE `.exe`、ELF32、`.kn5`/`.spf`/`.ldt`、MOD 压缩包永远以**只读**方式访问。任何分析脚本（如 `inspect_game.py` / `lt_probe` / `acs-convert scan`）**不得启动原程序、不得调用 `ldd`、不得联网、不得向输入目录写哪怕 1 个字节**。
2. **严禁原版数据与生成代码入库**：`.gitignore` 必须首日屏蔽原版资产、ROM/NSP/XCI、`<keyset-file>`/固件、反编译生成的 C/C++ 目录（哪怕后缀是 `.cpp` 也属于游戏派生内容！）、转换缓存与个人卡号/Token/本地隐私路径。
3. **不污染宿主机全局环境**：参考 `FH1_SWITCH` 隔离原则——优先使用项目本地 `.tools/`、`.local/` 或独立命名的 Docker 镜像，不乱改系统全局 `PATH`、不乱装全局驱动/注册表、不覆盖其他项目的共享容器。
4. **源码审阅线与完整数据线物理分离**：公开或审阅仓库只含自有源码、构建配方、转换器与第三方许可证声明；运行包始终支持 **`-CleanLoader`**（不含任何原厂 `.so`/声库/字体）模式。
5. **禁止引入反作弊绕过与未授权商业中间件**：凡遇到含商业反作弊绕过代码、闭源音频 `mss32.dll` 或来路不明非标补丁的上游仓库（如 `LaTaleClient` 案例），立即否决并在 `ADR` 中归档“此路不通”，绝不克隆或链接。
6. **固定身份才准打地址 Hook**：在核对输入二进制精确 **SHA-256**（以及函数尺寸 + `FNV-1a` 指令哈希）之前，严禁套用任何硬编码虚拟地址补丁（牢记 `DIRT2` `<target-exe-sha256>` vs `<other-build-sha256>` 与 `WANGAN` `MT4` vs `WMN5r` 教训！）。
7. **禁止靠“作弊手段”伪装兼容**：严禁通过“统一返回 `S_OK`/固定成功”“删掉报错的 shader”“把错误日志吞掉”“篡改客体物理步长或比赛计时”来冒充移植跑通！报错必须一直追到具体的客体 `PC`、模块、API 或资源记录。
8. **修改生成结果只走生成器或可再生补丁**：静态重编译/着色器转译发现问题时，必须改 `codegen`/`lifter`/`spv_to_glsl` 或受控补丁脚本；若为快速实验临时手改了生成文件，**必须显式标记“不可再生”且严禁标为完成状态**。

---

### 二、证据等级与状态报告铁律（消灭一切口头“差不多好了”）

#### 2.1 事实五态标签与测试状态硬编码
所有 `STATUS.md`、里程碑报告和交接文档必须使用精确枚举，禁止模糊形容词：

- **事实置信度五态**：
  - `CONFIRMED_SOURCE`：已由固定 commit 源码或反汇编逐行证实（须附 `文件路径:行号` 或符号/偏移）；
  - `CONFIRMED_TEST`：已由真实执行的测试/运行日志/回读脚本证实（须附命令、退出码、输入哈希与日志路径）；
  - `INFERRED`：合理工程推断，**尚未直接观测**（必须写明下一步如何验证）；
  - `UNKNOWN`：当前未知（**未知测量值必须写 `UNKNOWN` 或 JSON `null`，绝对禁止写成 `0`！**）；
  - `DISPROVEN`：已被负控或实测证伪（保留证据防后人重踩）。
- **测试执行状态码**：
  - `PASS` / `FAIL` / `IN_PROGRESS` / `NOT_STARTED` / `DEFERRED`
  - **`NOT_RUN_ON_DEVICE`**：仅在宿主或模拟器通过，**尚未上 Switch 真机实测**（如 `FH1` Pass 32 白闪修复，绝不口头充当实机已过！）；
  - `NOT_BUILT`：仅改了源码尚未走完目标交叉编译；
  - `BLOCKED_USER_INPUT` / `BLOCKED_ENV`：缺少用户合法游戏样本或硬件环境（此时继续推进不依赖该输入的审计/探针/单测，但不绕过门槛标绿）。

#### 2.2 五级验收金字塔（下级绝不越级代表上级）
`L1 宿主单测/语法编译通过` < `L2 目标交叉链接 + 产物加密回读通过` < `L3 模拟器进菜单/首帧` < `L4 模拟器确定性回放/核心循环` < **`L5 Switch 真机 HOME 安装版冷启 + 核心游玩 + 存档 + 休眠恢复 + 正常退出`**。
> **红线**：地图可见 ≠ 比赛闭环；收到 JS 数据回调 ≠ 3D 仪表屏真亮了（`AC EVO` `52363467` 教训）；配置了目标超频频率 ≠ 硬件真跑在该频率（必须读回实际频率！）。

---

### 三、权威门禁、脚本执行与多 Agent 并行协作规矩

这是从 `WANGAN`、`FH1`、`ani-switch` 多轮自动化冲刺中用真实翻车换来的 **6 条执行铁律**：

1. **门禁运行期“冻结 Canonical 树”铁律（`WANGAN` 血泪教训）**：
   - 权威门禁（如 9 道闸门或消融对比脚本）在运行期间往往会**多次重建**主树（本体 + 多个消融组）。如果在门禁跑一半时往主树合入补丁，前后几次构建就会跨越不同代码，跑出自相矛盾的荒唐数据（实测同一线程判据一次报 `13/2`、一次报 `15/0`）！
   - **死规矩**：顺序永远锁死为 **「先合入 → 冻结主树 → 跑完整门禁」**；门禁运行期间只允许做只读核对与文档编写。
2. **多 Agent 并行写权限硬隔离**：
   - 并行子代理（如 Runtime / Graphics / Platform-QA）必须各自只写独立工作目录（如 `work/builds/<agent-name>/`），共享输入目录只读；
   - 核心 `CMakeLists.txt`、SDK 子模块、`STATUS.md` 与 canonical 主树由**唯一主写者串行合入**，严禁两个 Agent 同时改同一棵构建树或悄悄升级不同版本 SDK 后拼产物。
3. **临时目录绝不放系统 `/tmp`**：
   - Windows/WSL/后台清理进程或并行任务随时可能清空 `/tmp` 制造莫名其妙的“假红”；所有门禁、转换与编译中间目录统一放在项目工作区内（如 `work/builds/...` 或独立命名的时间戳工作目录），且输出报告永远写新目录，绝不覆盖旧证据。
4. **跨 WSL / Docker 同命名空间核验 + 禁管道吞退出码**：
   - 生成物与校验脚本必须在**同一个容器/mount namespace** 内运行（防 Windows 绑定挂载缓存视图陈旧）；
   - Shell 中绝不写 `run_gate | tail -5` 然后检查 `$?`（拿到的是 `tail` 的 0！）；编译器自报的 `"ok=833"` 绝不采信，必须清空目录后由独立脚本重新遍历哈希计数。
5. **所有关键闸门必须配一次“阴性对照（投毒测试）”**：
   - 只看“闸门绿”根本分不清它是真在检查还是空函数！像 `drift_negative.sh` 和 `AC-SWITCH` 摩尔纹原样替换负控一样：**故意投毒 1 个字节，亲眼看到闸门变红且没有静默覆盖文件，再恢复回绿**，这道闸门才算真正上岗。
6. **模拟器自动化回归“只杀自有 PID”铁律（`ani-switch` 教训）**：
   - 自动化回归脚本结束清理时，**严禁执行 `taskkill /IM eden.exe` 等按进程名全杀命令**（会把你同时在跑的 `RealRacing3-switch` 或 `FH1` 长跑测试一起误杀掉！），只准按本脚本自己拉起的精确 `PID` 回收进程；
   - 驱动多模拟器回归时，**显式列出模拟器可执行路径清单**，不靠目录盲扫（漏扫 = 静默漏测）。

---

### 四、标准目录布局与每轮必填交接报告模板

#### 4.1 推荐新 Switch 移植项目标准目录规范
```text
<ProjectRoot>/
├── AGENTS.md                   # 项目目标、当前版本状态、架构禁区（如禁回退已废弃路线）与历史里程碑
├── STATUS.md                   # 唯一权威进度看板（含证据等级、阻塞项与未闭合问题）
├── THIRD_PARTY_NOTICES.md      # 全部第三方库 URL、固定 commit SHA、SHA-256、许可证与是否修改
├── SHA256SUMS.txt              # 核心文档、锁定工具链配置与发布清单摘要
├── cmake/SwitchWindows.cmake   # 交叉编译工具链定义（或独立 scripts/Build-NativeSwitch.ps1）
├── docs/
│   ├── decisions/              # ADR-0001..N 重大路线决策（含被否决路线与原因）
│   ├── research/               # 源输入鉴定、上游审计、平台依赖分级表
│   └── reports/                # 每次实机/模拟器测试、ABBA 跑分与崩溃取证报告（只增不改）
├── packaging/                  # npdm.json、图标、NACP 配置与加密回读校验脚本
├── platform/switch/            # HOS 生命周期、APM、内存别名、输入、音频、原子存档、着色器打包
├── tools/                      # 只读探针、离线着色器预编译、MOD 转换器、剖析聚合脚本
├── tests/                      # 宿主无头单测（差分测试、格式往返、存档故障注入、边沿状态机）
└── .local/ (或 work/)          # 已入 .gitignore：本地只读游戏输入挂载、构建缓存、生成代码与打包暂存
```

#### 4.2 每轮任务完成必填 8 项交接报告（复制即用）
每次完成一个里程碑、修复一个 Bug 或做完一轮性能优化，统一按以下 8 行格式落盘汇报：

```text
当前任务：<一句话说明本轮单一目标>
实际改动的文件：<精确相对路径列表>
实际执行的命令：<完整可复现命令 + 运行环境 Host/Docker/Eden/Ryujinx/实机型号与固件>
测试结果及证据：<退出码、关键帧率/内存/校验数字、截图或日志路径、证据等级 CONFIRMED_TEST 等>
失败项与未执行项：<如实填写失败尝试，以及 NOT_RUN_ON_DEVICE / BLOCKED_USER_INPUT 项>
影响到的基线/接口：<是否改变存档格式、NPDM 权限、CVar 默认值、包体大小或上游补丁集>
当前阻塞：<无 / 具体卡在哪一层哪个错误码>
下一项最小任务：<下一步只改一个变量的可验证动作>
```

---

### 五、本百科还可继续按需扩展的进阶专题（留作后续迭代挂点）

如果未来你的项目拓展到以下领域，可以直接在本 Skill 后追加对应参考章：
1. **Switch 局域网联机（`ldn` / BSD Sockets）与自定义服务器/排行榜同步安全规范**；
2. **HD 震动（`HidVibrationDeviceHandle` 双线性谐振波形合成）与六轴陀螺仪体感辅助瞄准/转向滤波算法**；
3. **Switch 2 次世代原生后端迁移深度专题**（原生 Vulkan 管线、更大页内存、`<=64 KiB` `mimalloc` 对齐与跨代双目标发布流）；
4. **自动化实机采集卡 + 单片机/USB HID 硬件按键注入回归台架搭建指南**（把 `NOT_RUN_ON_DEVICE` 也变成无人值守夜间回归）。


---

<a id="chapter-20"></a>

## 第 20 章：20 · Tegra X1 硬件微架构深度拆解、Roofline 算力带宽天花板与 30/40/60 FPS 帧预算工程学

## 20 · Tegra X1 硬件微架构深度拆解、Roofline 算力带宽天花板与 30/40/60 FPS 帧预算工程学

在 Nintendo Switch 上做性能优化，最大的误区是用 PC（DDR4/DDR5 `50–80 GB/s` + 独显 `300–1000 GB/s` + 8–16 核大缓存乱序 CPU）的直觉去猜测瓶颈。Switch 搭载的 **NVIDIA Tegra X1（Erista T210 / Mariko T214）** 是一颗高度非对称的移动 SoC：**它的算力并不弱，但指令缓存极窄（32–48 KiB）、应用可用核心仅 3 颗、共享 LPDDR4 物理带宽仅 `21.3–25.6 GB/s`，且 Maxwell SMM 寄存器堆存在陡峭的占用率断崖**。

本手册将 Tegra X1 的底层硬件物理约束量化为可直接计算的 **Roofline 模型、频率档位吞吐矩阵、寄存器占用断崖表与 30/40/60 FPS 帧预算账本**，作为整个【Switch 游戏性能优化主干】的硬件物理基石。

---

### 一、Tegra X1 四大核心硬件子系统物理参数与瓶颈边界

#### 1.1 CPU 子系统：3 颗应用可用 Cortex-A57（r1p1）的微观瓶颈

| 硬件维度 | 精确物理规格 | 对游戏代码的直接工程约束 |
| --- | --- | --- |
| **应用可用核心** | 物理 4 核 ARM Cortex-A57，**应用仅可使用 Core 0 / Core 1 / Core 2（共 3 核）**；Core 3 由 Horizon OS 内核与系统服务独占 | 照搬桌面 6–8 worker 线程池必导致跨核迁移、`step_gate` 互斥争用与优先级反转；应用主线程群必须按 **3 核角色绑定** 设计 |
| **发射宽度与流水线** | 3-wide 解码乱序执行（OoO），分支预测误判惩罚 **~15–18 周期** | 虚函数多态抖动、巨型 `switch` 解释循环、未对齐慢路径内联会迅速打穿前端取指与分支目标缓冲（BTB） |
| **L1 指令缓存（L1I）** | **48 KiB（3-way）**，64 B Cacheline | **头号隐形杀手**：模板展开、无节制 `ALWAYS_INLINE` 或全内联访存回退让热函数超过 32–48 KiB 时，IPC 会暴跌 40%+（实测静态重编译全内联慢路径致热点膨胀 `4,607 → 8,055` 条指令后帧率停滞） |
| **L1 数据缓存（L1D）** | **32 KiB（2-way）**，64 B Cacheline，命中延迟 ~4 周期 | 2-way 组相联极易发生 `2^N` 步长冲突缺失（conflict miss）；大 AoS 对象（如 256 B `Entity`）遍历裁剪每步浪费 85% 缓存行 |
| **共享 L2 缓存** | **2 MiB（16-way）** 三核共享，命中延迟 ~15–21 周期；未命中落入 LPDDR4 延迟 **~110–140 ns（110–150+ 周期）** | 热点查找表（如间接跳转 `X86::icache` `32 KiB`、纹理解码表、空间哈希桶）总活跃工作集必须严控在 **< 512 KiB–1 MiB** 内，避免与渲染录制线程互踢 L2 |
| **NEON / FP 单元** | 每核双 SIMD/FP 管线，支持 128-bit `float32x4_t` FMA（`vfmaq_f32`）、硬件 `CRC32/CRC32C`（1 周期吞吐 / 3 周期延迟）、`AES/SHA` | 标量循环改 4 路独立累加器 NEON / `__crc32cd` 可拿 **3.2×–6.5×** 吞吐；但频繁 `GPR ↔ NEON` 跨寄存器堆搬运（`fmov`）有额外延迟，热路径必须保持纯向量 SSA（`XmmVal`） |
| **TLB 与页表开销** | 4 KiB 页 L1 DTLB 仅 32 项，L2 TLB 1024 项 | 数千个零散 `4 KiB` 页随机跨区访问会引发高频页表遍历（Page Walk）；采用 `1–16 MiB` 连续 Slab / Arena 池化既救内核 `KMemoryBlock` 又救 TLB 命中率 |

---

#### 1.2 内存与总线子系统（LPDDR4 EMC）：全机真正的咽喉

在 Switch 上，**CPU、GPU（3D/Compute/Copy）与显示控制器（`nvdisp`）共用同一条 64-bit LPDDR4 物理内存总线**。绝不能把理论峰值当成游戏可用渲染带宽：

| 运行档位 | EMC 频率 | 理论峰值带宽 | 实际可持续有效带宽（约 68%–75% 效率） | `nvdisp` 60 Hz 扫描固定扣税 | 留给 CPU + GPU 的单帧净流量上限（@60 FPS） |
| --- | --- | --- | --- | --- | --- |
| **掌机标准档** | `1331.2 MHz` | `21.30 GB/s` | `~14.5 – 16.0 GB/s` | `1280×720` RGBA8 ≈ `0.22 GB/s` | **≤ `235 – 260 MB / 帧`**（含全部纹理、RT 读写、VB/UBO、CPU 访存！） |
| **掌机高频 EMC 档（`0x92220007`）** | `1600.0 MHz` | `25.60 GB/s` | `~17.5 – 19.2 GB/s` | `1280×720` RGBA8 ≈ `0.22 GB/s` | **≤ `285 – 315 MB / 帧`** |
| **底座模式（Docked `0x00020004`）** | `1600.0 MHz` | `25.60 GB/s` | `~17.5 – 19.2 GB/s` | `1920×1080` RGBA8 ≈ `0.50 GB/s` | **≤ `280 – 310 MB / 帧`**（注意：底座 GPU 频率翻倍但 **EMC 带宽与掌机 1600 档完全相同**！） |

> **极其关键的反直觉硬件事实**：
> **底座模式下 GPU 核心频率从 `384/460.8 MHz` 暴涨到 `768 MHz`（提升 66%–100%），但内存带宽依然锁死在 `25.6 GB/s`（0% 增长），甚至还要多交 `0.28 GB/s` 的 1080p 显示扫描税！**
> 因此：凡是在底座模式把分辨率无脑从 `720p` 拉到 `1080p`（像素量 **2.25×**）且带宽密集型后处理全开的游戏，在底座上往往比掌机更容易掉帧！底座提帧的核心秘诀是 **保持合理的内部渲染目标位宽（`RG11B10_Float` + `HwCompression`）或 `630p/720p + FSR` 输出**，把多出来的 `768 MHz` ALU 算力用在着色器与稳定 60 FPS 上，而不是用未压缩全屏 RT 塞爆 25.6 GB/s 总线。

##### CPU↔GPU 共享内存映射属性延迟铁律
- **`CpuCached`（普通 WB 可缓存 RAM）**：CPU 读写皆快（L1/L2 命中纳秒级），但 GPU 读取前或 CPU 读回前必须显式 `armDCacheFlush` / `armDCacheInvalidate`，适合 CPU 端 `shadow` 缓冲、碰撞网格与只读静态构建期暂存。
- **`CpuUncached | GpuCached`（Write-Combined 写合并映射，典型 `Upload Ring`）**：CPU **顺序突发写入**会被合并进 A57 的 64 B Write-Combining Buffer 高速推向 DRAM（提交 `dkQueueSubmitCommands` 前**必须执行 `asm volatile("dsb st" ::: "memory")` 排空 WC 缓冲**！）；但 **CPU 一旦读取该地址，每次读操作都是未缓存单字总线事务，吞吐暴跌至 `< 30–50 MB/s`**（比写慢两个数量级！）。**绝对禁止对 WC 映射调用 `memcmp`、随机读或原地 `+=`！**
- **`CpuUncached | GpuUncached`（直通 DRAM，典型小体积 4 KiB 帧末亮度读回）**：Maxwell Copy 引擎直接越过 GPU L2 落入 DRAM，等该帧 `dkFenceWait` 完成后 CPU 即可直接读取 `<= 4 KiB` 自动曝光统计值，**省掉帧中昂贵的 `DkBarrier_Full(L2Cache)` 全局冲刷**！

---

#### 1.3 GPU 子系统：GM20B（第二代 Maxwell，2 SMM / 256 CUDA 核）算力与吞吐边界

GM20B 与桌面 GTX 900 系列同属第二代 Maxwell（`SM 5.3`），具备极高的每瓦效率与完整现代特性（硬件 ASTC、2:1 无损帧缓冲压缩、Tiled Caching、Early-Z / ZCULL、FP16 `2×` 吞吐），但规模高度紧凑：

- **着色核心（2 × SMM）**：共 `2 × 128 = 256` 个 FP32 ALU（每 SMM 分 4 个 Warp 调度分区，每分区 32 ALU + **16,384 个 32-bit 寄存器 = 64 KiB 寄存器堆**）。
  - 单精度吞吐：`256 × 2 (FMA) = 512 FLOPs/cycle`。
  - 半精度（原生 `f16v2` / `HFMA2`）吞吐：`1024 FLOPs/cycle`（注意：`uam 1.1.0` GLSL `mediump` **不会**自动生成 `HFMA2`，勿盲信语法修饰符！）。
- **纹理单元（16 × TMU）**：每周期最多 `16` 个双线性过滤纹素（`RGBA8` / `BCn` / `ASTC`）；但 **`RGBA16F` 双线性过滤降为半速（8 texels/clk）**，**3D 纹理带显式导数 `textureGrad(sampler3D)` 更是叠加梯度计算与多切片采样惩罚**（无 mip 的 3D LUT 必须改 `textureLod(sampler3D, uvw, 0.0)`！）。
- **光栅与输出单元（4 × ROP 分区，峰值 16 pixels/clk）**：
  - **32-bit 目标（`RGBA8_Unorm`、`RGB10A2_Unorm`、`RG11B10_Float`、`R32_Float`）**：跑满 **16 pixels/cycle** 峰值填充率！
  - **64-bit 目标（`RGBA16_Float`）**：ROP 吞吐直接**腰斩至 8 pixels/cycle**，且显存带宽翻倍！因此将不需要独立 Alpha 通道的 HDR 场景目标从 `RGBA16_Float` 切到 **`DkImageFormat_RG11B10_Float` + `HwCompression`**，可同时收获 **2× ROP 填充率 + 50% 显存与带宽节省**！
- **缓存层级**：
  - **GPU L2 Cache**：仅 **256 KiB**！全屏 `1280×720` `RGBA16F` 一张图就是 `7.37 MB`（L2 的 **29.5 倍**），任何全屏多 Pass 往返读写都会 100% 穿透 L2 直击 LPDDR4！
  - **常量缓存（C$ / Constant Cache）**：对通过 Maxwell 方法 **`0x8e4` (`CB_DATA`) 内联命令流写入** 的常量块会自动预热 L2 与 SMM C$；若绕过 `0x8e4` 直接由 CPU 改写 DRAM UBO（`direct_ubo=1`），SMM 首次采样全部遭遇冷 DRAM 未命中，甚至因跨队列缓存失步引发真机右半屏纯白闪屏！

##### 官方 APM 各频率档位 GPU 硬算力速查表

| 运行模式 / 官方 APM 配置码 | GPU 频率 | FP32 峰值算力 | 双线性纹理填充（32-bit） | ROP 像素填充（32-bit / 64-bit） | 60 FPS 单帧最大像素预算（按 3× Overdraw 计） |
| --- | --- | --- | --- | --- | --- |
| **`FastLoad` 陷阱态（严禁渲染期残留！）** | **`76.8 MHz`** | `39.3 GFLOPS` | `1.23 GTexel/s` | `1.23 / 0.61 GPixel/s` | 仅 ~680 万像素（1 帧 720p 就掉到 15 FPS！） |
| **掌机默认基础档** | `307.2 MHz` | `157.3 GFLOPS` | `4.92 GTexel/s` | `4.92 / 2.46 GPixel/s` | ~2,730 万像素（`720p` 92 万像素 × ~9 遍全屏等效） |
| **掌机标准游戏档（`0x00020004` 掌机）** | `384.0 MHz` | `196.6 GFLOPS` | `6.14 GTexel/s` | `6.14 / 3.07 GPixel/s` | ~3,410 万像素 |
| **掌机官方最高 GPU 档（`0x92220007`）** | **`460.8 MHz`** | **`235.9 GFLOPS`** | **`7.37 GTexel/s`** | **`7.37 / 3.69 GPixel/s`** | ~4,095 万像素（**掌机重 3D 必选官方档！**） |
| **底座模式标准档（`0x00020004` 底座）** | **`768.0 MHz`** | **`393.2 GFLOPS`** | **`12.29 GTexel/s`** | **`12.29 / 6.14 GPixel/s`** | ~6,825 万像素（算力翻倍，但受限于同一条 25.6 GB/s 总线！） |

---

### 二、Maxwell SMM 寄存器（GPR）占用率断崖精确数学表

为什么有些着色器只少用了 4 个临时寄存器，实机帧率却突然暴涨 25%？因为 GM20B 每个 SMM Warp 调度分区拥有 **16,384 个 32-bit 标量寄存器**，以 Warp（32 线程）为单位按 **8 GPR 步长向上取整** 分配，且单分区最大并发上限为 **32 Warps（1,024 线程）**。

当单个线程使用的 GPR 数量跨过以下整数分界点时，并发驻留 Warp 数（用于掩盖 ~120 ns 纹理/DRAM 读取延迟的唯一武器！）会发生阶梯式断崖下跌：

| 单线程 GPR 数（`.dksh` 反汇编实测） | 每 Warp 寄存器消耗（×32 线程，按块对齐） | 单分区最大驻留 Warps（上限 32） | 理论占用率（Occupancy） | 延迟隐藏能力与工程定级 |
| --- | --- | --- | --- | --- |
| **`1 .. 16 GPR`** | `≤ 512` | **32 Warps** | **100.0%** | ★ 极佳：UI、深度 Prepass、`PS_DepthAlpha`（`8 GPR`）、轻量后处理理想区间 |
| **`17 .. 24 GPR`** | `≤ 768` | **21–32 Warps** | **65.6% – 100%** | ★ 极佳：特化后 `HDR_4x4_RMS`（`21 GPR`）、`FinalComposite`（`21 GPR`）、分级 GS（`18–29 GPR`） |
| **`25 .. 32 GPR`** | `1,024` | **16 Warps / 分区（64 Warps / SMM）** | **100% 满配平衡点！** | **★ 黄金悬崖线（32-GPR Cliff）**：主世界不透明 PBR / 地形 / 车辆着色器第一优化目标！ |
| **`33 .. 40 GPR`** | `1,280` | **12 Warps** | **75.0%** | 良：复杂多光源材质可接受上限 |
| **`41 .. 48 GPR`** | `1,536` | **10 Warps** | **62.5%** | 中：纹理采样多时开始暴露内存停顿 |
| **`49 .. 64 GPR`** | `2,048` | **8 Warps** | **50.0%** | **警戒悬崖线（64-GPR Cliff）**：如 `car_paint_uber` 从 `73 → 56 GPR` 跨过此线后直接翻倍并发度！ |
| **`65 .. 80 GPR`** | `2,560` | **6 Warps** | **37.5%** | 差：一旦含反射立方体/阴影多 tap 采样，ALU 大量空等 TEX 返回 |
| **`81 .. 128 GPR`** | `4,096` | **4 Warps** | **25.0%** | 危险：重度状态机未展平着色器常见病灶 |
| **`129 .. 255 GPR`** | `8,192` | **2 Warps** | **12.5%（灾难断崖！）** | **绝对禁止出现在每帧高频通道**：如未分级前的 209-GPR 泛用几何着色器，单次全屏耗数毫秒！ |

> **实战操作铁律**：优化任何 Switch 3D 游戏的着色器前，第一步不是盲改公式，而是批量导出全部 `.dksh` 头部的 `num_gprs` 与 `KILLS_PIXELS`（`discard`）标志，拉出一张 **“全帧像素覆盖面积 × GPR 档位”** 排行榜，专挑落在 **`33–38 GPR`**（差几格就能进 `<=32`）和 **`65–78 GPR`**（差几格就能进 `<=64`）的大面积着色器动刀！

---

### 三、30 / 40 / 60 FPS 全栈帧预算分解账本（立项与调优硬标尺）

记住：**CPU 模拟、CPU 渲染录制、GPU 实际执行是流水线并发重叠的**。游戏要稳锁目标帧率，不是“三者之和 ≤ 帧预算”，而是 **流水线中的每一级都必须独立小于帧预算（且留出 ≥1.2 ms 抖动余量防止错过 Vblank 被量化罚时整整一帧！）**。

#### 3.1 三大目标帧率流水线硬预算表（掌机 `460.8 MHz GPU / 1600 MHz EMC` 基准）

| 流水线阶段 / 资源指标 | 稳锁 **60 FPS**（`16.67 ms` 周期） | 稳锁 **40 FPS**（`25.00 ms` 周期，底座/高画质折中） | 稳锁 **30 FPS**（`33.33 ms` 周期，重度开放世界/拟真多车） | 超标时的第一削减手段 |
| --- | --- | --- | --- | --- |
| **安全完帧红线（扣 Vblank 抖动余量）** | **`≤ 15.20 ms`** | **`≤ 23.40 ms`** | **`≤ 31.50 ms`** | 呈现前零延迟限帧器对齐 `16.60 / 24.95 / 33.25 ms` |
| **CPU 主逻辑 / 物理 / AI（Core 1）** | `≤ 6.50 ms` | `≤ 11.00 ms` | `≤ 16.00 ms` | Smart-TSO、SSA、稀疏碰撞网、48 ms 物理让步、15 Hz 音频 |
| **CPU 渲染裁剪与命令录制（Core 0/2）** | **`≤ 4.50 ms`**（`≤ 450–700 draws` @原生引擎；或 `≤ 1.6 µs/draw` @重编译） | `≤ 8.00 ms`（`≤ 900–1,400 draws`） | `≤ 12.00 ms`（`≤ 1,500–2,200 draws`） | 状态 Epoch 哈希、增量槽绑定、立体角剔除、间接索引排序 |
| **GPU 阴影级联（Shadow Maps）** | `≤ 1.80 ms`（或关远级联 / 仅保车底接触影） | `≤ 3.80 ms`（`1024²` 图集） | `≤ 5.50 ms`（近级联每帧 + 远级联隔帧） | 草丛去投影（`-44%`）、`PS_DepthAlpha`（8 GPR）、`520²→1024²` 图集 |
| **GPU 主 3D 不透明 + 天空 + 透明** | **`≤ 8.50 ms`** | `≤ 13.50 ms` | `≤ 18.00 ms` | `PS_EarlyZ`（清 `KILLS_PIXELS`）、`<=32/64 GPR`、按通道 `TiledCache`、`RG11B10_Float` |
| **GPU 次级通道（后视镜 / 反射立方体）** | `≤ 1.20 ms`（**30 Hz 隔帧复用** + `secondary_lod=2.5–4.0`） | `≤ 2.20 ms` | `≤ 3.00 ms` | 奇数帧跳过后视镜、Face-0 排序 + 1..5 复用、跳过过程植被 |
| **GPU 后处理 + 上采样 + UI 合成** | **`≤ 3.20 ms`** | `≤ 4.00 ms` | `≤ 4.80 ms` | 跳过零速动模/死深度/死辉光、30 Hz 曝光金字塔、`EASU_DIRECT` 或 1:1 `texelFetch` |
| **单帧 DRAM 总读写流量预算** | **`≤ 240 MB / 帧`** | `≤ 360 MB / 帧` | `≤ 480 MB / 帧` | 64B NEON 哨兵只传脏段（`-92.2%`）、`HwCompression`、BCn/ASTC |
| **单帧同步 SD I/O 与锁等待预算** | **`0.00 ms`（绝对零同步 I/O！）** | **`0.00 ms`** | **`0.00 ms`** | 异步环形日志、3 级 `stat` 缓存、45-tick 异步存档、后台碰撞预取 |

---

### 四、5 分钟 Roofline 快速瓶颈定性公式（动手改代码前必算！）

当你拿到实机日志或剖析数据时，用下面 4 条算术题立刻算出该攻哪一路，误差不超过 5%：

1. **算每帧全屏等效带宽趟数（Bandwidth Pass Equivalent）**：
   - 一张 `1280×720` 32-bit 图无压缩单次读或写 = **`3.686 MB`**；64-bit `RGBA16F` 单次读或写 = **`7.373 MB`**。
   - 若你的后处理链包含：1 次 `RGBA16F` 场景写 + 1 次深度 `Z24S8` 读写 + 7 次动模采样 `RGBA16F` + 4 次辉光降采样 + 9 次 FXAA 采样 + 2 次 EASU/RCAS + UI 混合，单后处理就吞掉 **`> 110 MB/帧`（吃掉 60 FPS 总带宽预算的 45%！）**。
   - **处方**：只要全屏等效趟数 `> 12` 趟（32-bit），**砍一趟无效全屏 Pass（如死深度解析 `-3.68 MB`、零速动模 6 tap `-44–88 MB`）的收益永远大于抠 1,000 行 CPU 微指令！**
2. **算每笔 Draw 的平均 CPU 录制单价（`rec_cpu_ms / draw_count`）**：
   - 健康原生 `deko3d` 引擎：**`1.2 – 2.5 µs / draw`**；
   - 未缓存状态机的模拟器/翻译层/重度 GL 封装：常高达 **`6 – 18 µs / draw`**（此时仅 1,000 draws 就要吃掉 `6–18 ms` CPU，必卡死在 30–45 FPS！）。
   - **处方**：若单 draw CPU 成本 `> 3.5 µs`，立刻转入第 10 章与第 22 章做 **寄存器/状态 Epoch 记忆化、按脏位槽增量绑定、UBO 内联切片化与纹理 2-way L1 缓存**。
3. **查“降分辨率弹性系数”（$\Delta \text{FPS} / \Delta \text{Pixels}$）**：
   - 将主 3D 分辨率从 `1280×720`（92.16 万像素）切到 `960×540`（51.84 万像素，像素数 **`-43.75%`**）：
     - 若帧时间下降 **`≥ 25%`** → 纯正 **像素填充 / 片元着色 / 带宽瓶颈**（主攻第 22、24 章）；
     - 若帧时间下降 **`5% – 15%`** → **离屏阴影/反射未同步缩容**，或 **顶点/几何/命令提交混合瓶颈**（主攻第 11、22 章）；
     - 若帧时间下降 **`< 3%`** → **100% 纯 CPU 瓶颈或 Vblank 锁死**（停止一切画质妥协，主攻第 9、21 章！）。
4. **查“掌机 1331 EMC vs 1600 EMC 弹性系数”**：
   - 保持 CPU `1020 MHz` 与 GPU `460.8 MHz` 不变，对比 `0x92220008`（`1331 EMC`）与 `0x92220007`（`1600 EMC`，带宽 `+20.2%`）：
     - 若帧率随 EMC 几乎呈 **1:1 线性增长（`+15%–20%`）** → 你的游戏正处于 **严重 DRAM 带宽饥饿态**！此时改 `RG11B10_Float`、开按通道 `TiledCache`、上 64B NEON 脏段上传和 ASTC/BCn 压缩纹理是立竿见影的特效药。


---

<a id="chapter-21"></a>

## 第 21 章：21 · Cortex-A57 ARM64 NEON SIMD 算子库、缓存局部性（SoA/CRC32C）与 Horizon 3 核无锁调度手册

## 21 · Cortex-A57 ARM64 NEON SIMD 算子库、缓存局部性（SoA/Prefetch/CRC32C）与 Horizon 3 核无锁调度实战手册

无论你做的是原生 C++ Switch 游戏、开源引擎移植、Android ARM64 重托管，还是 PC/主机静态重编译，最终都要面对同一个物理现实：**3 颗 1.02 GHz 的 ARM Cortex-A57 核心 + 每核仅 32 KiB 的 2-way L1 数据缓存**。在桌面 x86（5 GHz + 32 MB L3）上只需 `0.3 ms` 的标量遍历、锁争用、RTTI `dynamic_cast` 或缓冲区哈希，到了 Switch 上动辄膨胀到 `4–12 ms`，直接把 60 FPS 打成 25 FPS。

本手册汇集经多项目实测验证、**零外部依赖、可直接复制进任何 Switch C++17 工程**的 **五大生产级 ARM64 NEON / CRC32C 硬件加速算子**、**面向 32 KiB L1D 的数据导向（SoA / 间接排序 / 编译器屏障）改造准则**，以及 **Horizon OS 3 核专属无锁线程调度架构**。

---

### 一、五大生产级 ARM64 NEON & 硬件指令加速算子库（Verbatim C++17）

> **编译前置条件**：确保编译参数包含 `-march=armv8-a+crc+crypto -mtune=cortex-a57 -O3 -fno-math-errno -ffp-contract=off`（启用硬件 `__crc32cd` 与双发射 NEON FMA，同时保证跨平台 IEEE-754 确定性）。

#### 1.1 四路展开硬件 `CRC32C` 动态缓冲区指纹（淘汰漏检抽样与慢速软件哈希）

**场景痛点**：渲染器或流送层经常需要判断一块 `16 KiB – 2 MiB` 的动态顶点/索引/常量缓冲是否被游戏逻辑改写过。
- 用软件 `XXH3` / `MurmurHash` 全量扫：吃 CPU 带宽；
- 用“首/尾/中 5 点共 160 B 抽样”：一旦游戏只改写了 48 KiB 环形小地图缓冲的中段字节（真实案例），立刻发生**漏检冻帧与画面撕裂**！
- **最优正解**：Cortex-A57 硬件 `crc32cb/h/w/x` 指令吞吐高达 **1 条/周期**，但单链依赖延迟为 **3 周期**。采用 **4 路独立累加器（`c0..c3`）每次吞 64 B（恰好 1 条 Cacheline！）** 可 100% 填满流水线气泡：对 `<= 256 KiB` 动态环执行 **100% 逐字节全量硬件扫描**（48 KiB 仅需微秒级！），对 `> 256 KiB` 大静态网格执行首尾 256 B + 每 4 KiB 页采一条 64 B Cacheline：

```cpp
#include <cstdint>
#include <cstring>
#if defined(__aarch64__) || defined(_M_ARM64)
#include <arm_acle.h>
#endif

// 4-way unrolled ARMv8 hardware CRC32C over 64-byte cachelines.
// Saturates Cortex-A57's 3-cycle-latency / 1-cycle-throughput CRC unit.
inline uint64_t FastBufferFingerprintArm64(const uint8_t* data, uint32_t size) noexcept {
  if (!data || size == 0u) return 0ULL;
#if defined(__aarch64__) || defined(_M_ARM64)
  uint32_t c0 = 0x12345678u ^ size;
  uint32_t c1 = 0x9ABCDEF0u;
  uint32_t c2 = 0x0FEDCBA9u;
  uint32_t c3 = 0x87654321u;

  auto mix64 = [&](const uint8_t* p) noexcept {
    uint64_t w0, w1, w2, w3, w4, w5, w6, w7;
    std::memcpy(&w0, p +  0, 8); std::memcpy(&w1, p +  8, 8);
    std::memcpy(&w2, p + 16, 8); std::memcpy(&w3, p + 24, 8);
    std::memcpy(&w4, p + 32, 8); std::memcpy(&w5, p + 40, 8);
    std::memcpy(&w6, p + 48, 8); std::memcpy(&w7, p + 56, 8);
    c0 = __crc32cd(c0, w0); c1 = __crc32cd(c1, w1);
    c2 = __crc32cd(c2, w2); c3 = __crc32cd(c3, w3);
    c0 = __crc32cd(c0, w4); c1 = __crc32cd(c1, w5);
    c2 = __crc32cd(c2, w6); c3 = __crc32cd(c3, w7);
  };

  if (size <= 256u * 1024u) {
    // <= 256 KiB dynamic rings: 100% full byte coverage (zero mid-buffer blind spots!)
    uint32_t off = 0u;
    for (; off + 64u <= size; off += 64u) {
      if (off + 256u < size) __builtin_prefetch(data + off + 256u, 0, 0);
      mix64(data + off);
    }
    for (; off < size; ++off) {
      c0 = __crc32cb(c0, data[off]);
    }
  } else {
    // > 256 KiB large meshes: head 256B + tail 256B + one 64B cacheline per 4 KiB page
    for (uint32_t o = 0; o < 256u; o += 64u) mix64(data + o);
    for (uint32_t o = size - 256u; o < size; o += 64u) mix64(data + o);
    for (uint32_t off = 4096u; off + 64u < size - 256u; off += 4096u) {
      mix64(data + off);
    }
  }

  uint64_t h0 = (static_cast<uint64_t>(c0) << 32) | static_cast<uint64_t>(c1);
  uint64_t h1 = (static_cast<uint64_t>(c2) << 32) | static_cast<uint64_t>(c3);
  h0 *= 0x9E3779B97F4A7C15ULL;
  h1 = (h1 ^ (h1 >> 31)) * 0xBF58476D1CE4E5B9ULL;
  uint64_t h = h0 + h1;
  h ^= h >> 33;
  h *= 0xFF51AFD7ED558CCDULL;
  return h ^ (h >> 33);
#else
  uint64_t h = 14695981039346656037ULL;
  for (uint32_t i = 0; i < size; ++i) h = (h ^ data[i]) * 1099511628211ULL;
  return h;
#endif
}
```

**配套状态机铁律**：一旦某块缓冲区在运行期被检测到哪怕 1 次内容变化，立即为其打上 **`mutated = true` 永久黑名单**，禁止其再次晋升进静态 GPU 缓存池（动态环永远走流式 `Upload Ring`），且静态池晋升门槛设为**连续 ≥6 帧指纹一致**。

---

#### 1.2 带预取前瞻的无分支 NEON 快速等值比对（`DwordsEqualFast`）

用于着色器微码热重载校验、材质常量块去重与状态快照对比（比标准库逐字节 `memcmp` 在对齐大块上快且可提前按 64 B 块短路退出）：

```cpp
#if defined(__aarch64__) || defined(_M_ARM64)
#include <arm_neon.h>
#endif

inline bool DwordsEqualFast(const uint32_t* __restrict a,
                            const uint32_t* __restrict b,
                            uint32_t dword_count) noexcept {
  uint32_t i = 0;
#if defined(__aarch64__) || defined(_M_ARM64)
  for (; i + 16u <= dword_count; i += 16u) {
    if (i + 32u < dword_count) {
      // Temporal locality = 0 (non-temporal streaming hint keeps L1D clean!)
      __builtin_prefetch(a + i + 32u, 0, 0);
      __builtin_prefetch(b + i + 32u, 0, 0);
    }
    const uint32x4_t d0 = veorq_u32(vld1q_u32(a + i +  0u), vld1q_u32(b + i +  0u));
    const uint32x4_t d1 = veorq_u32(vld1q_u32(a + i +  4u), vld1q_u32(b + i +  4u));
    const uint32x4_t d2 = veorq_u32(vld1q_u32(a + i +  8u), vld1q_u32(b + i +  8u));
    const uint32x4_t d3 = veorq_u32(vld1q_u32(a + i + 12u), vld1q_u32(b + i + 12u));
    const uint32x4_t any = vorrq_u32(vorrq_u32(d0, d1), vorrq_u32(d2, d3));
    if (vmaxvq_u32(any) != 0u) return false;
  }
  uint32x4_t rem = vdupq_n_u32(0);
  for (; i + 4u <= dword_count; i += 4u) {
    rem = vorrq_u32(rem, veorq_u32(vld1q_u32(a + i), vld1q_u32(b + i)));
  }
  if (vmaxvq_u32(rem) != 0u) return false;
#endif
  uint32_t tail = 0;
  for (; i < dword_count; ++i) tail |= (a[i] ^ b[i]);
  return tail == 0u;
}
```

---

#### 1.3 NEON 音频 DSP 混音核（单声道/立体声增益累加 FMA，支持原地别名）

音频混音线程在 3 核 Switch 上通常与渲染准备线程共享 Core 0。用 `vzip1q_f32`/`vzip2q_f32` + `vfmaq_f32` 向量化多音轨混音（若输入来自大端主机格式只需外包一层单周期 `vrev32q_u8`），可将混音 DSP 耗时压低 **70%+**：

```cpp
// Mono -> Interleaved Stereo gain-accumulate:
//   dst[2*i + 0] += src[i] * gain_l;
//   dst[2*i + 1] += src[i] * gain_r;
inline void MixMonoToStereoNeon(const float* __restrict src,
                                float* __restrict dst,
                                uint32_t sample_count,
                                float gain_l, float gain_r) noexcept {
  uint32_t i = 0;
#if defined(__aarch64__) || defined(_M_ARM64)
  const float g_arr[4] = {gain_l, gain_r, gain_l, gain_r};
  const float32x4_t vgain = vld1q_f32(g_arr);
  for (; i + 4u <= sample_count; i += 4u) {
    const float32x4_t s    = vld1q_f32(src + i);
    const float32x4_t s_lo = vzip1q_f32(s, s);  // {s0, s0, s1, s1}
    const float32x4_t s_hi = vzip2q_f32(s, s);  // {s2, s2, s3, s3}
    float* d0_ptr = dst + static_cast<size_t>(i) * 2u;
    const float32x4_t r0 = vfmaq_f32(vld1q_f32(d0_ptr + 0), s_lo, vgain);
    const float32x4_t r1 = vfmaq_f32(vld1q_f32(d0_ptr + 4), s_hi, vgain);
    vst1q_f32(d0_ptr + 0, r0);
    vst1q_f32(d0_ptr + 4, r1);
  }
#endif
  for (; i < sample_count; ++i) {
    dst[2u * i + 0u] = std::fmaf(src[i], gain_l, dst[2u * i + 0u]);
    dst[2u * i + 1u] = std::fmaf(src[i], gain_r, dst[2u * i + 1u]);
  }
}
```

---

#### 1.4 NEON 索引流字节序转换 + 24-bit 图元重启哨兵一次性归一化

在转换跨平台网格或大端主机 32-bit Index Buffer 时，将字节翻转（`vrev32q_u8`）与 `0x00FFFFFF → 0xFFFFFFFF` 图元重启归一化融合在**单趟流式写合并上传**中完成，零额外中间缓冲、零二次内存遍历：

```cpp
inline void StageIndices32SwapAndNormalizeRestartNeon(
    uint32_t* __restrict dst_wc, const uint32_t* __restrict src_be,
    uint32_t count, uint32_t guest_restart_24bit) noexcept {
  uint32_t i = 0;
#if defined(__aarch64__) || defined(_M_ARM64)
  const uint32x4_t v_match = vdupq_n_u32(guest_restart_24bit & 0x00FFFFFFu);
  const uint32x4_t v_mask  = vdupq_n_u32(0x00FFFFFFu);
  const uint32x4_t v_full  = vdupq_n_u32(0xFFFFFFFFu);
  const auto* s8 = reinterpret_cast<const uint8_t*>(src_be);
  for (; i + 4u <= count; i += 4u) {
    uint32x4_t v = vreinterpretq_u32_u8(vrev32q_u8(vld1q_u8(s8 + i * 4u)));
    const uint32x4_t is_rst = vceqq_u32(vandq_u32(v, v_mask), v_match);
    v = vbslq_u32(is_rst, v_full, v);  // match ? 0xFFFFFFFF : v
    vst1q_u32(dst_wc + i, v);
  }
#endif
  for (; i < count; ++i) {
    const uint32_t v = __builtin_bswap32(src_be[i]);
    dst_wc[i] = ((v & 0x00FFFFFFu) == (guest_restart_24bit & 0x00FFFFFFu)) ? 0xFFFFFFFFu : v;
  }
}
```

---

#### 1.5 零栈开销 ARM64 NEON 向量异常值清洗（`FlushDenormals` / `ClampNaN`）

物理模拟或跨平台着色常量若混入次正规数（Denormals）或 `NaN`，不仅会引发特效爆白闪，某些标量软路径还会变慢。确保 `FPCR.FZ = 1`（Flush-to-Zero，注意在自建工作线程上核对 `FPCR` 继承状态！），并用纯寄存器 NEON 位运算清洗常量块：

```cpp
// Replace any NaN lanes with 0.0f and clamp magnitude in pure NEON registers (0 stack traffic).
inline float32x4_t SanitizeVec4Neon(float32x4_t v, float max_abs = 65504.0f) noexcept {
  const uint32x4_t not_nan = vceqq_f32(v, v);  // IEEE: NaN != NaN -> 0
  const float32x4_t clean  = vreinterpretq_f32_u32(vandq_u32(vreinterpretq_u32_f32(v), not_nan));
  const float32x4_t hi     = vdupq_n_f32(max_abs);
  const float32x4_t lo     = vdupq_n_f32(-max_abs);
  return vminq_f32(vmaxq_f32(clean, lo), hi);
}
```

---

### 二、面向 32 KiB L1D 的数据导向设计（Data-Oriented Design on Switch）

在 PC 上“差不多能跑”的面向对象结构，在 Cortex-A57 的 **32 KiB 2-way L1D** 上往往是灾难。任何每帧遍历 `> 500` 次的循环，必须执行以下四项结构手术：

#### 2.1 冷热字段剥离（AoS → Hot SoA）与紧凑字节对齐
- **反例**：`struct SceneNode { Mat4 world; Mesh* mesh; Material* mat; std::string debug_name; AABB box; uint64_t flags; ... };`（`sizeof >= 224 B`）。视锥剔除只读 `box`（24 B）和 `flags`（4 B），却被迫每访问一个节点拉入 4 条 64 B Cacheline，**87% 的内存带宽被废字段白吃**！
- **正例**：将剔除热数据拆为平行连续紧凑数组 `struct alignas(16) CullBoundsHot { float cx, cy, cz, radius_sq; };`（**16 B / 物体，1 条 64 B Cacheline 装 4 个物体！**），4,000 个场景对象总热集仅 **`64 KiB`**（完全驻留 L2，顺序预取命中率 >99%）。
- **实战对标**：`AC-SWITCH` 将路面属性元数据 `ACSF` 从 `16 B` 压至 `12 B` 并配 4,096 桶紧凑哈希，单此一项不仅省下 **`18.39 MiB`** 物理内存，查询吞吐直接提升 **`2.13×`**。

#### 2.2 宽记录“间接索引排序（Indirect Index Sort）”法则
- **痛点**：渲染提交前按材质/深度对 `N = 1,000..4,800` 条绘制记录（`sizeof(DrawRecord) = 64..128 B`）做 `std::sort`，`O(N log N)` 次交换每次都在搬运上百字节结构体，把 32 KiB L1D 冲得干干净净。
- **标准改造（`AC-SWITCH` `track_cache.cpp` 实证）**：
  1. 先构造 `8 B` 极窄键对 `struct SortProxy { uint32_t sort_key_bits; uint32_t src_index; };`（4,766 条仅 `37.2 KiB`，几乎全装进 L1D！）；
  2. 对 `SortProxy` 执行排序；
  3. 最后按排好序的 `src_index` **单趟顺序写出** 目标 `DrawRecord`（同时对非有限距离 NaN / 重叠缓冲保留安全回退）。
  - **实测收益**：在 4,888 个 Spa 相机检查点 ABBA/BAAB 对照中，选择器中位耗时直接下降 **`-11.23%`**，且 1,039,825 条输出记录逐项 100% 等价！

#### 2.3 剥离非 MMIO `volatile` + 后向循环零指令编译器屏障（`Pass 33` `-6.28 MB` 绝招）
在翻译器、虚拟机、跨线程共享内存或硬件桥接代码中，很多开发者图省事给所有访存宏加上 `volatile`：
- **灾难后果**：`volatile` 强迫 GCC/Clang 禁止一切寄存器驻留、公共子表达式消除（CSE）与死存储合并，每读一次变量都生成真实 `ldr`，代码体积暴涨且打爆 L1I！
- **安全根治方案**：
  1. **仅对真正的硬件/模拟 MMIO 窗口与跨线程发布标志保留 `volatile` / `std::atomic`**；普通内存读写一律改为非 `volatile` `memcpy(&val, ptr, sizeof(val))`（编译器自动折叠为单条 `ldr`/`str`）；
  2. 为防止编译器在轮询客体内存的无调用死循环中把读取提升到循环外造成死锁，**仅在后向循环跳转标签（Backward Loop Labels）处插入零机器指令的编译器内存屏障**：
     ```cpp
     loop_header_label:
       asm volatile("" ::: "memory");  // 生成 0 字节机器码，但阻止跨循环边界过度寄存器缓存！
     ```
  - **实测战果（`FH1_SWITCH` Pass 33）**：在 44,548 处后向循环标签应用该模式去除 8 个普通访存宏的 `volatile` 后，最终 `.nro` 可执行体积直接从 **`85.26 MB → 78.98 MB`（净缩 `-6.28 MB` 纯机器码！）**，L1I 命中率与帧率同步跃升。

---

### 三、Horizon OS 3 核专属角色拓扑与无锁同步工程（`threading_switch.cpp`）

Horizon OS 的调度器与 Linux CFS **截然不同**：它是**严格按核心绑定的硬抢占式优先级调度器（Preemptive Strict-Priority Scheduler）**！
- 在同一颗核心上，只要有一个优先级为 `0x24`（数字越小优先级越高）的线程处于 Runnable 状态（哪怕它在空转自旋 `Sleep(0)`！），同核心上优先级为 `0x2C` 的线程就**永远分不到哪怕 1 微秒的 CPU 时间（100% 饿死！）**。

#### 3.1 黄金 3 核线程角色与优先级分配表（拒绝线程乒乓与优先级饿死）

任何重负载 Switch 3D 游戏都应按以下模板规划 Core 0 / Core 1 / Core 2 的亲和性（`svcSetThreadCoreMask`）与优先级（严守安全区间 **`[0x20 .. 0x36]`**，绝不触碰 `0x3B` 最低后台档）：

| 物理核心 | 绑定线程角色 | 推荐 HOS 优先级 | 工程理由与防饿死设计 |
| --- | --- | --- | --- |
| **Core 1（主模拟专核）** | **游戏主循环 / 物理与世界模拟线程（Main / Simulation）** | **`0x26`（38）** | 独占一整颗 A57 跑最重的确定性帧步与游戏状态机，免受音频脉冲和后台流式解压抢占，L1I/L1D 热度最高 |
| **Core 2（图形提交专核）** | **GPU 命令录制 / 驱动提交线程（GPU Commands / Submission）** | **`0x24`（36，最高应用档）** | 一旦有新帧命令就绪立即以最高优抢占录制并推入 `dkQueueSubmitCommands`，完活后立刻阻塞在**无锁 Horizon Futex** 上让出核心，确保 GPU 永不断粮 |
| **Core 0（多工协同核）** | ① **音频 DSP 混音泵（FMOD / `audout`）**<br>② **渲染准备 / 裁剪工作器（Render / Cull）**<br>③ **辅助物理 / 粒子工作器**<br>④ **异步资产 / 碰撞流式加载与日志落盘** | ① **`0x28`（40）**<br>② **`0x2A`（42）**<br>③ **`0x2C`（44，默认）**<br>④ **`0x32`（50，后台）** | 音频每 5 ms 仅短暂唤醒几百微秒混音即睡，不会饿死 `0x2A` 渲染准备；而耗时长达几十毫秒的 SD 卡读取与 LZ4/PNG/碰撞块构建被压在 `0x32`，**只在音频与渲染空闲缝隙偷跑，实机零卡顿！** |

> **关键警告**：若你的引擎采用“单线程直解直录”（如 `Pass 31` `gpu_record_thread=0`），则 Core 1 跑主模拟、Core 2 跑渲染录制+提交、Core 0 跑音频+异步流送，3 颗核心恰好 1:1 满载零切换！

#### 3.2 四项零分配、零系统调用浪费的 Horizon 同步原语改造

1. **直接采用 Horizon 内核地址仲裁 Futex（`svcWaitForAddress` / `svcSignalToAddress`）替代重型 `pthread_cond_t`**：
   ```cpp
   #include <switch.h>
   #include <atomic>

   class HorizonFutexSignal {
    public:
     void Wait(uint32_t expected_val, int64_t timeout_ns = -1) noexcept {
       waiters_.fetch_add(1u, std::memory_order_relaxed);
       // Kernel atomically checks (*addr == expected_val) before sleeping!
       svcWaitForAddress(reinterpret_cast<int32_t*>(&state_),
                         ArbitrationType_WaitIfEqual,
                         static_cast<int32_t>(expected_val), timeout_ns);
       waiters_.fetch_sub(1u, std::memory_order_relaxed);
     }

     void PublishAndWakeOne(uint32_t new_val) noexcept {
       state_.store(new_val, std::memory_order_seq_cst);
       // Dekker Waiter Guard: skip kernel SVC entirely when nobody is sleeping!
       if (waiters_.load(std::memory_order_seq_cst) > 0u) {
         svcSignalToAddress(reinterpret_cast<int32_t*>(&state_),
                            SignalType_Signal, 0, 1);
       }
     }

    private:
     alignas(4) std::atomic<uint32_t> state_{0};
     std::atomic<uint32_t> waiters_{0};
   };
   ```
   - **收益**：在高频生产者→消费者命令流（如每帧数千次 GPU 写指针推进）中，99% 情况下消费者醒着在干活，`waiters_ == 0` 直接**省掉 99% 的内核 `SVC` 陷入与互斥锁加解锁**！

2. **消灭多对象等待（`WaitMultiple` / `WaitAll`）中的 `dynamic_cast` 与堆分配**：
   - 跨平台抽象层常写 `std::vector<Cond*> list; for (auto* h : handles) if (auto* c = dynamic_cast<Cond*>(h)) ...`。在每秒调用上万次的同步热路径上，RTTI 类型树遍历 + `malloc/free` 直接吃掉 3%–5% CPU！
   - **范式**：在基类声明零成本虚函数 `virtual SwitchConditionBase* switch_condition_ptr() noexcept { return nullptr; }`，并用栈上定长缓冲 `SwitchConditionBase* stack_buf[16]` 承接 `count <= 16` 的等待列表（零 `malloc`、零 RTTI）。

3. **精准微秒定时：`SleepUntil` 睡眠+短自旋混合补偿（消除 OS 唤醒量子抖动）**：
   - `svcSleepThread(ns)` 受内核定时器唤醒延迟影响，通常存在 **`30–120 µs` 的过睡抖动（oversleep）**。对于 60 FPS 呈现限帧器或 `59.94 Hz` 街机帧同步：
   ```cpp
   inline void PreciseSleepUntil(std::chrono::steady_clock::time_point deadline,
                                 std::chrono::microseconds spin_guard = std::chrono::microseconds(40)) noexcept {
     using Clock = std::chrono::steady_clock;
     const auto wake_early = deadline - spin_guard;
     const auto now = Clock::now();
     if (now < wake_early) {
       const auto ns = std::chrono::duration_cast<std::chrono::nanoseconds>(wake_early - now).count();
       if (ns > 0) svcSleepThread(static_cast<s64>(ns));
     }
     while (Clock::now() < deadline) {
       asm volatile("yield" ::: "memory");
     }
   }
   ```

4. **消灭高频时间换算中的每次 `GCD` 约分**：
   - Switch 硬件计数器 `armGetSystemTick()` 固定运行在 **`19.2 MHz`（`19,200,000 ticks/s`）**。转纳秒直接用预约分整数乘除 `ticks * 125ULL / 2400ULL`（或拆商余 `(ticks / 19200000ULL) * 1000000000ULL + ((ticks % 19200000ULL) * 125ULL) / 2400ULL` 永不 64-bit 溢出），切勿在每次查询时间戳时重跑欧几里得最大公约数！


---

<a id="chapter-22"></a>

## 第 22 章：22 · Maxwell 着色器编译器（`uam`/`nv50_ir`）深度减压、GPR 悬崖跨越与原生 720p 帧图带宽手术

## 22 · Maxwell 着色器编译器（`uam`/`nv50_ir`）深度减压、GPR 悬崖跨越与原生 720p 帧图带宽手术

在 Tegra X1（GM20B）上把一款重度 3D 游戏从 `11–22 FPS` 推上 **原生 `1280×720` 稳锁 58–60 FPS**，靠的绝不是笼统的“删特效”，而是两把外科手术刀：
1. **向离线着色器编译器（`uam` 背后的 Mesa `nv50_ir` Nouveau IR）喂它最擅长优化的 GLSL AST 结构**——消除无环 `switch` 状态机外骨骼、剥离 `invariant`、静态折叠无符号纹理与死 Gamma 分支、拆出 `PS_EarlyZ` 与 `PS_DepthAlpha` 变体，让主材质和后处理成批跨越 **64-GPR 与 32-GPR 占用率断崖**；
2. **对每帧渲染图（Frame-Graph）做逐 Pass 带宽审计**——精准开启按通道智能 `TiledCache`、将自动曝光与后视镜降为 30 Hz 隔帧复用、砍掉无人读取的死深度/死速度解析，每帧立省 **`100–140 MB` LPDDR4 流量**！

本手册完整公开这套已在 `21,982` 个 `.dksh` 变体（100% 零编译失败）上实证通过的 **编译器重写源码与帧图手术规范**。

---

### 一、深入 `uam` (`nv50_ir`) 内部：为什么你的 GLSL 会炸出 70–200 个 GPR？

`devkitPro` 的 `uam`（以及 Switch Mesa GL/NVK 运行时编译器）底层均使用 Nouveau 的 `nv50_ir` 后端将 TGSI/NIR 编译为 GM20B Maxwell SASS 机器码。实测反汇编揭示了 `nv50_ir` 寄存器分配器的 **五大软肋与精准破解法**：

#### 1.1 软肋 1：合成 `for(;;) { switch(_pc) { ... } }` 状态机锁死跨块寄存器生命周期
- **病因**：当着色器由字节码转译器（如 SPIRV-Cross、HLSL2GLSL、DXBC/Xenos 转译器）产出，或手写了复杂状态分发时，外层常包裹 `for (;;) { switch (_state) { case 0: ... _state = 1; break; case 1: ... return; } }`。虽然逻辑上根本没有后向边（纯粹从 `case 0` 顺序走到末尾），但 `nv50_ir` 会把外层 `for(;;)` 当成真循环，被迫假定所有 `xe_var_registers[]` 局部数组或跨块临时变量在整个循环回边上全部存活（Live-Through），导致寄存器分配直接爆上 `68–90 GPR`！
- **手术方案（`FlattenAcyclicSwitchStateMachine()`，Pass 37 实证）**：
  1. 在离线 GLSL 后处理阶段，解析 `for (;;)` 内唯一的顶层 `switch (_pc)`；
  2. 构建 `case A -> case B` 有向转移图；**严格验证转移图为 DAG（无任何 `target <= current` 后向回边）**（若真含循环回边则安全放弃不触碰）；
  3. 按拓扑序将无环 `case` 线性展平为普通顺序结构化 `if` 块，彻底拆除外部伪 `for(;;)` 循环壳！
- **实测战果**：全语料库 `>64 GPR` 低占用着色器数量**暴降 57%–94%**（VS `44 → 18`、`PS_EZ_Uns` `36 → 12`、`PS_DA` `31 → 2`，总 `.dkpk` 包体从 `123.82 MB` 缩至 **`119.16 MB` [-4.66 MB]**）；代表主车漆着色器 `car_paint_uber` 从 **`73 → 56 GPR`（越过 64-GPR 悬崖，并发度翻倍 2×！）**，其深度 Alpha 变体更是从 **`73 → 28 GPR`（4× 并发度！）**。

---

#### 1.2 软肋 2：输出变量带 `invariant` 彻底废掉整个片元着色器的 `FFMA` 融合
- **病因**：许多跨平台着色器生成器默认给 `layout(location = 0) invariant out vec4 out_color;` 加上 `invariant`。在 `nv50_ir` 中，一旦输出标为 `invariant`，编译器为保证严格位级顺序，**禁止对通向该输出的整条算术依赖链执行 `FMUL + FADD → FFMA` 乘加融合与代数化简**！
- **手术方案**：在片元着色器（Fragment Shader）中**一律剥离输出变量的 `invariant` 修饰符**（仅在确实需要多 Pass Z-prepass 深度严格一致的顶点着色器 `gl_Position` 上按需保留 `invariant`）。
- **实测战果**：不改一行算法，全库片元着色器 SASS 指令字节数普遍缩减 **`11% – 14%`**，平均释放 `2–5` 个 GPR。

---

#### 1.3 软肋 3：同时挂起 16 次纹理采样（Texture Fetch Hoisting 过度并发）压爆寄存器堆
- **病因**：在 `4×4` 降采样、SSAO、高斯模糊或多抽头滤波着色器中，若先连续写 16 行 `vec4 s0 = texture(...); vec4 s1 = texture(...); ... vec4 s15 = texture(...);` 再统一求和，编译器会把 16 个 `vec4`（**`16 × 4 = 64` 个 32-bit 标量寄存器！**）同时保持活跃以期一次性隐藏纹理延迟——直接把单个简单降采样 PS 顶到 **`68 GPR` / `18.7 KB` SASS（仅 37.5% 占用率）**，得不偿失！
- **手术方案（分批增量累加 Incremental 4-Tap Accumulation）**：将 16 次采样按 `2×2`（每次最多 2–4 个在途 `vec4`）分 4 组立即累加进单个累加寄存器 `acc`（同时用乘以倒数常量替代循环内 32 次 IEEE 浮点除法）：
  ```glsl
  // ❌ 反例：16 个 vec4 同时存活 -> 68 GPR (18.7 KB SASS)，SMM 并发度掉到 6 warps！
  // ✅ 正例：4 组 4-tap 增量累加 -> 21 GPR (2.8 KB SASS，-84% 指令，4× 满配并发度！)
  vec3 acc_sq = vec3(0.0);
  for (int row = 0; row < 4; ++row) {
      vec3 c0 = textureLodOffset(u_hdr_tex, base_uv, 0.0, ivec2(0, row)).rgb;
      vec3 c1 = textureLodOffset(u_hdr_tex, base_uv, 0.0, ivec2(1, row)).rgb;
      vec3 c2 = textureLodOffset(u_hdr_tex, base_uv, 0.0, ivec2(2, row)).rgb;
      vec3 c3 = textureLodOffset(u_hdr_tex, base_uv, 0.0, ivec2(3, row)).rgb;
      acc_sq += c0 * c0 + c1 * c1 + c2 * c2 + c3 * c3;
  }
  fragColor = vec4(sqrt(acc_sq * 0.0625), 1.0);
  ```

---

#### 1.4 软肋 4：一句隐藏的未触发 `discard` 废掉全屏硬件 `Early-Z` 与 `ZCULL`
- **病因**：许多通用材质 Uber-Shader 末尾写着 `if (u_alpha_test_enable != 0 && alpha < u_alpha_ref) discard;`。即便场上 90% 的不透明车身、路面、建筑在绘制时 `u_alpha_test_enable == 0`，只要机器码里存在一条 `KIL` 指令，`.dksh` 头部就会置位 **`KILLS_PIXELS = 1`**，**强制 GM20B 硬件关闭该 Draw 的 Early-Z 与 ZCULL 粗粒度深度拒绝**——哪怕物体完全被前面的墙挡住，GPU 也必须先把整套昂贵的 PBR 光照和立方体反射算完，到最后才发现深度被挡！
- **手术方案（多路静态变体特化，零运行时猜想风险）**：对同一份源片元着色器离线生成 4 路紧凑变体，运行期 `IssueDraw` 按当前管线状态 `O(1)` 挑选：

| 离线变体槽位 | 生成变换规则（Verbatim 逻辑） | 运行时启用条件 | 硬件级巨大收益 |
| --- | --- | --- | --- |
| **`PS_Std`** | 原始完整版（保 `discard`、有符号纹理与 Gamma 尾声） | 开启了 Alpha-Test 且绑定了有符号纹理（如 `SNORM` 法线）或软 Gamma RT | 100% 保底兼容 |
| **`PS_EarlyZ`** | 移除所有 `discard;` 分支（`KILLS_PIXELS == 0`） | 当前管线寄存器 `alpha_test_enable == false`（且无显式 `texkill`） | **重新解锁硬件 Early-Z + ZCULL！实机单此一项帧率从 `11–13 → 23–25 FPS` 翻倍！** |
| **`PS_EarlyZ_Uns`** | 在 `PS_EarlyZ` 基础上，将所有 `texture_swizzled_signs` 折叠为常量 `0u`，并将软件 Gamma 标志折叠为 `false` | `alpha_test == false` 且当前绑定纹理全为无符号（含硬件 `_sRGB`）且 `!any_rt_gamma` | `nv50_ir` 死代码消除整片符号分支与分段线性 Gamma，**SASS 缩 16%–22%，大批主材质直接跌进 `<=32 GPR`！** |
| **`PS_DepthAlpha` (`PS_DA`)** | 将 `layout(location=0..3) out vec4 color` 降级为普通未导出全局变量 `vec4 dead_color;`，仅保留 `discard;` | Z-Prepass 或阴影贴图（`color_mask == 0`）绘制树叶/铁丝网等镂空投射体 | **`nv50_ir` 自动砍光 100% 光照/法线/反射贴图采样！树叶阴影 PS 从 `73 → 8–28 GPR`！** |

##### 附：`PS_DepthAlpha` 核心源码模板（直接喂给 `uam` 自动触发全量 DCE）
```cpp
std::string MakeDepthAlphaGlsl(std::string glsl) {
  bool stripped_any = false;
  for (int rt = 0; rt < 4; ++rt) {
    // 变成非 out 普通变量后，所有只服务于 RGB 颜色的纹理采样与光照运算在 SSA DCE 阶段被连根拔除，
    // 唯独决定 alpha < ref -> discard; 的那 1 张透明贴图采样被 100% 精确保留！
    const std::string to = "vec4 xe_dead_rt_" + std::to_string(rt) + ";";
    const std::string from =
        "layout(location = " + std::to_string(rt) + ") out vec4 xe_out_fragment_data_" +
        std::to_string(rt) + ";";
    if (glsl.find(from) != std::string::npos) {
      ReplaceAll(glsl, from, to);
      stripped_any = true;
    }
  }
  return (stripped_any && glsl.find("discard;") != std::string::npos) ? glsl : std::string{};
}
```

---

#### 1.5 软肋 5：泛用几何着色器（Geometry Shader）按最大 `16` 个 `vec4` 插值量分配 `209 GPR`
- **病因**：当用内置 GS 模拟点精灵（Point Sprite）或矩形列表（`kRectangleList` 全屏后处理四边形！）时，若只写一个固定转发 `vec4 v_attr[16]` 的通用 GS，每次画只有 1–2 个 UV 插值量的全屏后处理，GM20B 都要跑一个 **`209 GPR`（占用率跌至 12.5% 冰点！）** 的怪兽 GS！
- **手术方案**：按当前绑定 VS 实际导出的 `interpolator_count` 分级预编译 **5 档紧凑内置 GS**（`N = 1, 2, 4, 8, 16`）。全屏后处理全部命中 `N=1` 或 `N=2` 档，GPR 从 **`209 → 18–29 GPR`**，`post+ui` GPU 耗时当场从 **`10.89 ms → 6.63 ms`（`-39.1%`）**！

---

### 二、原生 `1280×720` 帧图（Frame-Graph）七大带宽外科手术

当着色器已经瘦身完毕，下一步是用 `DkCounter_Timestamp` 和 RenderTarget 绑定审计把每一帧里**“画了没人看、每帧重算人眼根本分辨不出、或反复把 720p 图刷回 LPDDR4”**的无效带宽全部切除。

#### 手术 1：按通道智能选择性开启 Maxwell 硬件 `TiledCache`（反转早期“全局禁用”旧结论！）

- **硬件原理**：GM20B 支持硬件 Tile-Based Caching（典型 `128×64` 像素分块），将同一 RenderTarget 上的多次连续几何绘制与 Alpha 混合留存在片上高速缓存内，大幅减少对 LPDDR4 Color/Depth 缓冲的往返读写。
- **为什么“全局无脑开启”必亏 `+2.0–3.5 ms`？**
  因为一帧之中除了主 3D 场景（300–800 draws），还有 **4–6 个阴影级联 Pass** 和 **15–20 个单四边形（1-Quad）全屏后处理 Pass**！对只画 1 个全屏三角形/矩形的后处理开 `TiledCache`，不仅 `0` 复用收益，每次切换 RT 还会强迫 GPU 执行昂贵的 `TiledCacheFlush`（每帧 22–26 次冲刷直接倒贴 3 ms）！
- **黄金按通道选择状态机（`Smart Selective TiledCache`，Pass 37 实证纯正收益）**：

```cpp
inline bool ShouldEnableMaxwellTiledCacheForPass(
    bool is_color_bound, uint32_t rt_width, uint32_t rt_height,
    bool is_shadow_depth_only, bool is_single_quad_post_pass) noexcept {
  // 1. 纯深度阴影贴图与单四边形后处理（1 draw = 1 write per pixel）：绝对关闭（0 次无效 Flush！）
  if (is_shadow_depth_only || is_single_quad_post_pass || !is_color_bound) {
    return false;
  }
  // 2. 仅对大尺寸多笔绘制的主 3D 场景（如 1280x720 / 960x540 Color+Depth）及多笔 UI 合成层开启！
  return (rt_width >= 640u && rt_height >= 360u);
}

// 绑定新 RT 时仅在布尔状态发生翻转时发射命令，杜绝冗余 Flush：
void ApplySelectiveTiledCache(DkCmdBuf cmdbuf, bool want_tiled_cache, bool& cur_state) {
  if (want_tiled_cache == cur_state) return;
  if (want_tiled_cache) {
    dkCmdBufTiledCacheOp(cmdbuf, DkTiledCacheOp_Enable);
    // 128x64 在 Tegra X1 720p HDR+Depth 下兼顾片上容量与分桶开销
    dkCmdBufSetTileSize(cmdbuf, 128, 64);
  } else {
    dkCmdBufTiledCacheOp(cmdbuf, DkTiledCacheOp_Flush);
    dkCmdBufTiledCacheOp(cmdbuf, DkTiledCacheOp_Disable);
  }
  cur_state = want_tiled_cache;
}
```

---

#### 手术 2：次级低频感知通道的 **30 Hz 隔帧时间复用（Temporal Sub-Rate Elision）**

在 60 FPS（`16.67 ms/帧`）下，有两类通道每帧重算纯属浪费，改成 **偶数帧更新、奇数帧直接复用上一帧已解析纹理（30 Hz = `33.3 ms` 更新周期）** 人眼完全零感知、零闪烁：

1. **自动曝光亮度金字塔（Auto-Exposure Luminance Pyramid，30 Hz）**：
   - 环境光适应本身就带有 `0.5–2.0 秒` 的指数平滑时间常数（Temporal Adaptation），`16.6 ms` 与 `33.3 ms` 采样间隔在数学积分上几乎不可区分；
   - 奇数帧跳过 `320×192 → 64×32 → 32×32 → 1×1` 整条 4 级降采样链，**每奇数帧直接省掉 4 次 RT 切换 + 2 次昂贵的 `DkBarrier_Full` 全局管线停顿**！（注意：跳过曝光金字塔时，仍需保持对下游死辉光跳过的正常状态布防）。
2. **驾驶舱车内后视镜 / 远景静态环境立方体（Cockpit Mirror & Env Cubemap，30 Hz）**：
   - 车内小后视镜（如 `384×128 2× MSAA`）在 720p 屏幕上仅占不到 4% 面积，却要完整重跑一遍场景遍历（`pass == 11`）、数百笔 Draw 和一次 MSAA Resolve！
   - 奇数帧在 CPU 裁剪入口（`PlanCull`）、`IssueDraw` 与 `PerformCopyResolve` 三处同步拦截，**保留偶帧已解析好的后视镜纹理原位不动**，实测 0 闪烁，单帧直省数百次 Draw 提交与整趟 MSAA 解析！

---

#### 手术 3：切除“死 Resolve / 死缓冲区”（Dead Buffer & Resolve Elision）

跨平台引擎或主机移植作品中，常常无条件产出某些仅在特定高配特效开启时才会被下游读取的中间缓冲：
- **死 `1280×720` 场景深度解析（`-3.68 MB / 帧`）**：当景深（DoF）、SSAO 或软粒子在掌机性能档关闭时，主场景结束后的 `1280×720` 深度拷贝解析产出的纹理在整帧后续 Pass 中 **0 次被绑定采样**——追踪引用计数确认无人消费后直接跳过，每帧白捡 `3.68 MB` 带宽与一次全屏光栅拷贝！
- **死 `640×360` 速度缓冲（Velocity Buffer）与零速度动态模糊采样（`-85–90 MB / 帧`）**：当动态模糊关闭时，既要在 RT 层直接跳过速度缓冲生成 Pass，又要在最终合成着色器（`FinalComposite`）里用 Warp 一致分支（`if (vel_scale == 0.0 || abs(v.x)+abs(v.y) < 1e-6)`）跳过 7 次全屏 HDR 采样中的 6 次偏移采样，直接复用中心像素！
- **全 16 阶死辉光与眩光模糊跳过**：当轻量化预设关闭重度泛光时，一次性跳过完整 16 阶辉光/眩光历史模糊金字塔，并在合成着色器内通过系统常量位跳过辉光纹理采样（省 184 万次纹素拉取/帧）。

---

#### 手术 4：阴影图集四象限聚合（`4 × 520×520 → 1024×1024`）与单趟全屏 Untile 解析
- **阴影图集聚合**：将分散的多个 `512×512`/`520×520` 级联阴影表面聚合到同一张 `1024×1024` 深度图集的四个象限内，通过 `Viewport + Scissor` 切换级联而非反复解绑/重绑 `DkImage` 触发深度缓存冲刷，同时消除边缘采样越界杂纹。
- **单趟全屏解析（Single-Pass Fullscreen Resolve）**：面对原主机为迁就小容量片上 EDRAM（如 10 MB EDRAM 分 3 条横向 Tile 带）而拆出的 3 次分带拷贝命令，当 Switch 端已在单张完整 `1280×720` `DkImage` 中一次画完整个场景时，在 Tile 0 解析时一步到位输出完整 `1280×720`，并在 Tile 1 / Tile 2 解析入口 `O(1)` 识别跳过（注意对 `540p/630p` 做 8 像素粒度向上对齐校验 `AlignUp(h, 8)`），**每帧立减 4 次全宽解析、4 次 RT 绑定与 8 道管线屏障**！

---

#### 手术 5：不透明全屏覆写通道的 `ClearColorFloat → DiscardColor` 升级（附 LDR 白屏红线！）
- 当某张 RT 上挂着延迟清屏请求（`pending_clear == true`），但紧接着的第一笔 Draw 被静态证实为**100% 覆盖整个 Scissor 区域的不透明全屏后处理四边形**（`blend == off`、`color_mask == RGBA`、无 `discard`）时，先画一遍清屏再画全屏四边形纯属双倍浪费！
- 此时将 `dkCmdBufClearColorFloat` 替换为 **`dkCmdBufDiscardColor(cmdbuf, slot)`**（仅在元数据层宣布旧内容作废，0 内存写入！）。
- **⚠️ 实机血泪红线**：**仅允许对开启了 `HwCompression` 的 HDR / 中间浮点 RT 或深度缓冲发射 `DiscardColor`；严禁对未开启 `HwCompression` 的最终 LDR `RGB10A2_Unorm` 交换链/前缓冲无条件发射 `dkCmdBufDiscardColor(0)`**（实机曾因 `0x800003DE` 导致 ROP 与纹理缓存失步，触发 100% 全屏纯白无 HUD 闪屏！）。

---

#### 手术 6：`CpuUncached | GpuUncached` 4 KiB 直通 DRAM 自动曝光读回（零帧中 L2 冲刷）
- 自动曝光每帧只需读回 `<= 32×32`（`≤ 4 KiB`）的极小亮度缩略图。若将其放在 `GpuCached` 内存中，为了让 CPU 读到最新值，必须在帧中插入 `DkBarrier_Full` 强行把整个 `256 KiB` GPU L2 冲刷回 DRAM，连累所有正在渲染的 3D 纹理！
- **解法**：为这 `4 KiB × 2` 帧槽单独创建一个标志为 **`DkMemBlockFlags_CpuUncached | DkMemBlockFlags_GpuUncached`** 的极小 `DkMemBlock`。Maxwell Copy 引擎写该目标时直接穿透到 DRAM，等上一帧自然 `dkFenceWait` 结束后，CPU 无需任何帧中 `L2Cache` 全局屏障即可在 `0.014 ms` 内直接读走亮度统计值！

---

#### 手术 7：原生 1:1 `texelFetch` 呈现快路径（`SwapBlit` 零双线性滤波损耗）
- 当游戏内部渲染分辨率已经是原生 `1280×720`（掌机）且未开启呈现端 FXAA 时，最终上屏 `SwapBlit` 着色器严禁再走带浮点 UV 乘加与 4 纹素混合的双线性 `texture(u_src, uv)`，而是直接分支进 **`texelFetch(u_src, ivec2(gl_FragCoord.xy), 0)`** 整数坐标 1:1 单纹素直取（同步完成 Gamma LUT 查表），既省 75% 滤波采样带宽，又杜绝任何半像素偏移糊边！


---

### 三、生产级完整源码：无环 `for(;;) switch` 状态机线性展平器与 `.dksh` GPR 断崖普查脚本

为了让任何采用 SPIRV-Cross、HLSL2GLSL 或字节码转译器的 Switch 项目都能直接复现 **“`>64 GPR` 重型着色器减少 57%–94%”** 的编译器红利，下面给出完整无依赖的 **C++17 DAG 状态机展平实现** 与 **Python 离线 `.dksh` GPR 断崖审计器**。

#### 3.1 `FlattenAcyclicSwitchStateMachine` 完整安全实现（C++17，含回边与逃逸死锁拒绝）

```cpp
#include <algorithm>
#include <cstdint>
#include <map>
#include <set>
#include <string>
#include <vector>

struct SwitchCaseBlock {
  int32_t label_id = -1;
  std::string body;               // 不含末尾 `_pc = NEXT; break;` 的纯语句体
  std::vector<int32_t> targets;   // 该 case 内所有 `_pc = X;` 可能跳往的目标状态
  bool has_terminal_exit = false; // 是否以 return / discard / 跳出外层循环结束
};

// 安全判定：仅当状态转移图 100% 为有向无环图（DAG，按出现顺序严格单调前向 target_idx > cur_idx）时才展平；
// 只要存在哪怕 1 条后向回边（真循环）或未知动态状态赋值，立即原样返回 false 绝不破坏语义！
inline bool VerifyStrictlyForwardDag(const std::vector<SwitchCaseBlock>& cases) {
  if (cases.size() < 2) return false;
  std::map<int32_t, size_t> label_to_order;
  for (size_t i = 0; i < cases.size(); ++i) {
    if (!label_to_order.emplace(cases[i].label_id, i).second) {
      return false; // 重复 case 标签，放弃
    }
  }
  for (size_t i = 0; i < cases.size(); ++i) {
    for (int32_t tgt : cases[i].targets) {
      auto it = label_to_order.find(tgt);
      if (it == label_to_order.end() || it->second <= i) {
        return false; // 发现后向边（真循环）或外部未知状态，安全退出！
      }
    }
  }
  return true;
}

// 将验证通过的 DAG 状态机线性输出为顺序结构化 `if (_pc == LABEL) { ... }` 序列：
// 拆除伪 `for (;;)` 外壳后，uam / nv50_ir 的 SSA 活跃区间分析器即可在每个基本块结束处立即回收死临时寄存器！
inline std::string EmitFlattenedDagGlsl(int32_t entry_label,
                                        const std::string& pc_var,
                                        const std::vector<SwitchCaseBlock>& cases) {
  std::string out;
  out.reserve(cases.size() * 256);
  out += "    int " + pc_var + " = " + std::to_string(entry_label) + ";\n";
  for (size_t i = 0; i < cases.size(); ++i) {
    const auto& c = cases[i];
    if (i == 0 && c.label_id == entry_label) {
      out += "    {\n" + c.body + "    }\n";
    } else {
      out += "    if (" + pc_var + " == " + std::to_string(c.label_id) + ")\n    {\n";
      out += c.body;
      out += "    }\n";
    }
  }
  return out;
}
```

#### 3.2 离线 `.dksh` 全库 GPR 占用断崖与 `KILLS_PIXELS` 自动审计脚本（Python 3）

每次调整 GLSL 生成器或材质宏后，直接对输出目录运行以下脚本，3 秒打出全库 `<=32 / <=64 / >64 GPR` 分布对比表，精准锁定最该动刀的 Top-20 寄存器大户：

```python
#!/usr/bin/env python3
"""Audit compiled Maxwell .dksh shaders for GPR occupancy cliffs & KILLS_PIXELS."""
import struct
import sys
from pathlib import Path

DKSH_MAGIC = 0x48534B44  # "DKSH" little-endian

def classify_occupancy(gprs: int) -> str:
    if gprs <= 32:
        return "TIER_1_GOLD (<=32 GPR, 100% / 16+ warps)"
    if gprs <= 64:
        return "TIER_2_OK   (33..64 GPR, 50%..75%)"
    if gprs <= 128:
        return "TIER_3_WARN (65..128 GPR, 25%..37.5%)"
    return "TIER_4_CLIFF(129..255 GPR, 12.5% CRITICAL!)"

def audit_dksh_dir(root: Path) -> None:
    buckets = {}
    heavy = []
    for p in sorted(root.rglob("*.dksh")):
        data = p.read_bytes()
        if len(data) < 64:
            continue
        magic, hdr_sz, ctrl_sz, code_sz, num_prog = struct.unpack_from("<5I", data, 0)
        if magic != DKSH_MAGIC or num_prog == 0:
            continue
        # DkshProgramHeader sits at ctrl_sz offset range; num_gprs is stored at +0x14 in standard DkshProgramHeader
        prog_off = hdr_sz
        if prog_off + 32 > len(data):
            continue
        prog_type, _, _, code_off, code_end, num_gprs = struct.unpack_from("<6I", data, prog_off)
        tier = classify_occupancy(num_gprs)
        buckets[tier] = buckets.get(tier, 0) + 1
        heavy.append((num_gprs, code_sz, prog_type, p.name))

    print(f"=== Maxwell .dksh Occupancy Census ({len(heavy)} shaders) ===")
    for k in sorted(buckets):
        print(f"  {k:45s}: {buckets[k]:6d}")
    print("\n=== Top-15 Highest-GPR Shaders (Prime Optimization Targets) ===")
    for gprs, csz, ptype, name in sorted(heavy, reverse=True)[:15]:
        print(f"  GPR={gprs:3d} | code={csz:6d} B | stage={ptype} | {name}")

if __name__ == "__main__":
    audit_dksh_dir(Path(sys.argv[1]) if len(sys.argv) > 1 else Path("."))
```


---

<a id="chapter-23"></a>

## 第 23 章：23 · Switch 显存子分配器（`Deko3dSlabPool`）、纹理压缩/缓存架构与零卡顿流式加载工程

## 23 · Switch 显存子分配器（`Deko3dSlabPool`）、纹理压缩/缓存架构与零卡顿流式加载工程

在 Nintendo Switch 上，**显存与系统内存物理合一（Unified Memory，应用可用上限仅 `~3.2 GiB`）**，且底层 NVIDIA 驱动（`nvdrv`）对内核内存映射块（`DkMemBlock` / `nvMapCreate`）有着桌面显卡完全不存在的两道生死枷锁：
1. **句柄数量上限与系统调用高昂单价**：每次调用 `dkMemBlockCreate` 都要陷入 `nvdrv` 执行 `nvMapCreate` + GPU SMMU 页表映射，单次耗时高达 **`~1.5 – 2.2 ms`**，且全进程累计数千个句柄（实测 `~2,048` 附近）就会直接触发分配失败闪退！
2. **在途帧（In-Flight Frame）异步覆写撕裂**：CPU 录制第 $N$ 帧时，GPU 正在异步读取第 $N-1$ 帧的上传缓冲和动态纹理；一旦环形上传池在**同一帧内回绕（Wrap-around）**或提前释放了尚未过 Fence 的纹理，真机立刻爆出花屏、顶点飞天或 GPU Page Fault！

本手册给出可直接用于任何 `deko3d` / Vulkan / 自研引擎的 **生产级三池物理隔离 `Deko3dSlabPool` 架构、2-Way 组相联纹理描述符缓存、Tegra X1 纹理压缩与 `OneGob` 对齐矩阵，以及零卡顿流式预算管线**。

---

### 一、生产级三池隔离显存子分配器：`Deko3dSlabPool` 完整架构

绝不能把 CPU 高频写入的常量/动态顶点、GPU 可执行着色器机器码、以及 GPU 块线性（Block-Linear）纹理混在同一个 `DkMemBlock` 里（缓存一致性属性互斥！）。标准生产架构必须按硬件访存属性切分为 **三大物理隔离池**：

| 子池名称 | `DkMemBlockFlags` 精确组合 | 推荐单块粒度 | 分配与回收策略 | 核心红线 |
| --- | --- | --- | --- | --- |
| **1. `UploadRing`（帧流式上传环 + 溢出链）** | `CpuUncached \| GpuCached` | `16 – 64 MiB`（按 `kFramesInFlight=2` 等分切片） | 每帧槽独占固定区间 `[slice_begin, slice_end)` 线性指针推进；**超额时动态挂接 `4 MiB` 临时溢出块，等该帧槽 Fence 完成后整槽回收** | **严禁在同一帧内回绕 `cursor = begin`！** 提交前必发 `dsb st` |
| **2. `ShaderCodeHeap`（着色器可执行堆）** | `CpuUncached \| GpuCached \| Code` | `16 – 64 MiB`（或按离线 `.dkpk` 精确尺寸一次性建块） | 线性 Bump 分配；每个 `.dksh` 满足 `0x100` 对齐，且**整个 Heap 末尾永久留空 `DK_SHADER_CODE_UNUSABLE_SIZE (0x400)`** | 缺 `0x400` 尾保护区会导致 Maxwell 指令预取器越界触发 SMMU 故障或 `0x1759` 拒绝 |
| **3. `ImageSlabPool`（纹理与 RT 块线性池）** | `GpuCached \| Image` | `16 – 32 MiB / Slab`（按需惰性增长至 `max_slabs`） | **Best-Fit 空闲链表复用** → 现有 Slab Bump 分配 → 惰性新建 Slab；销毁纹理走 **`FreeImageDeferred(frame_slot)` 延迟回收 + 相邻空闲跨度自动合并（Coalescing）** | 对齐至少 `0x100`（依 `DkImageLayout` 要求）；严禁未过 Fence 立即释放重用 |

#### 核心生产代码实现（源自 `deko3d_slab_pool.cpp`，含防碎片合并与帧内零回绕溢出保护）

```cpp
struct FreeSpan {
  uint32_t offset;
  uint32_t size;
};

struct ImageSlab {
  DkMemBlock mem = nullptr;
  uint32_t   size = 0;
  uint32_t   bump = 0;
  std::vector<FreeSpan> free_list;
};

// 1. 延迟安全回收：纹理销毁时绝不立即归还 free_list，而是投入当前在途帧槽队列，
//    等到下一轮该帧槽的 dkFenceWait 确认 GPU 已彻底读完后，再批量归还并合并相邻块！
void FreeImageLocked(ImageSlab& slab, uint32_t offset, uint32_t size) {
  slab.free_list.push_back(FreeSpan{offset, size});
  std::sort(slab.free_list.begin(), slab.free_list.end(),
            [](const FreeSpan& a, const FreeSpan& b) { return a.offset < b.offset; });

  std::vector<FreeSpan> merged;
  merged.reserve(slab.free_list.size());
  for (const auto& sp : slab.free_list) {
    if (!merged.empty() && merged.back().offset + merged.back().size == sp.offset) {
      merged.back().size += sp.size;  // 相邻空闲块无缝合并，长跑数小时零外部碎片！
    } else {
      merged.push_back(sp);
    }
  }
  slab.free_list.swap(merged);
}

// 2. 帧内绝对不回绕的 Upload Ring 分配：重度切图帧超出单帧切片时自动挂接 4 MiB 临时溢出块
UploadAlloc AllocUploadSafe(uint32_t size, uint32_t alignment) {
  const uint32_t align = std::max<uint32_t>(alignment, 0x10u);
  const uint32_t off = (upload_cursor_ + align - 1u) & ~(align - 1u);

  // 快路径：在当前帧专属切片 [slice_begin_, slice_end_) 内线性推进（绝不回绕覆盖本帧前序 UBO/VB！）
  if (off >= slice_begin_ && off <= slice_end_ && size <= (slice_end_ - off)) {
    upload_cursor_ = off + size;
    return UploadAlloc{upload_cpu_ + off, upload_gpu_ + off, off, size};
  }

  // 溢出慢路径：在绑定于当前 frame_slot 的 4 MiB 溢出链上分配，等该槽下次 Fence 完成后统一释放
  return AllocFromFrameSlotOverflowChain(current_frame_slot_, size, align);
}
```

---

### 二、Tegra X1 纹理压缩、位宽收益与 `OneGob` 块线性对齐全表

很多移植游戏一进大地图就爆 `3.2 GiB` 内存或卡死在 `25.6 GB/s` 带宽，根因是把磁盘上仅 `50 MB` 的 PNG/DDS 在加载期全部用 `stb_image` 解压成了未压缩的 **`RGBA8`（32 bits/pixel）** 上传显存（实测单车+单小赛道瞬间暴涨到 `526 MB`！）。

GM20B Maxwell 同时拥有 **桌面级硬件 `BC1..BC7`（DXT/BPTC）解码器** 与 **移动端原生硬件 `ASTC`（`4×4` 至 `12×12`）解码器**——这在所有游戏主机里是独一无二的双修福利！

#### 2.1 Switch 纹理格式显存与带宽选型总表

| 用途与资产类型 | 严禁使用的浪费格式 | ★ Switch 首选硬件格式 | 每像素位宽（bpp） | 相比 `RGBA8` 显存/带宽节省 | 画质与硬件注意点 |
| --- | --- | --- | --- | --- | --- |
| **不透明漫反射 / 地面 / 车身贴图** | `RGBA8` (`32 bpp`) | **`BC1_RGBA_SRGB` (`DXT1`)** 或 **`ASTC_6x6_SRGB`** | `4.0 bpp` / `3.56 bpp` | **节省 `87.5% – 88.9%`（8:1！）** | 硬件 `_SRGB` 采样免费转线性，省掉着色器内软 Gamma 指令 |
| **带平滑 Alpha 通道贴图 / UI 图集** | `RGBA8` (`32 bpp`) | **`ASTC_4x4_SRGB`** 或 **`BC7_SRGB` / `BC3 (DXT5)`** | `8.0 bpp` | **节省 `75.0%`（4:1）** | `BC7` 与 `ASTC 4×4` 渐变边缘远胜传统 `DXT5`，消除 UI 色带 |
| **双通道切线空间法线贴图（Normal Map）** | `RGBA8` (`32 bpp`) | **`BC5_Unorm` / `BC5_Snorm`** | `8.0 bpp` | **节省 `75.0%`（4:1）** | 独立双 8-bit 精度，着色器内 `z = sqrt(max(0.0, 1.0 - dot(xy,xy)))` 重建 |
| **单通道粗糙度 / AO / 遮罩灰度图** | `RGBA8` (`32 bpp`) | **`BC4_Unorm`**（或打包进 ORM 三通道 `BC7`/`BC1`） | `4.0 bpp` | **节省 `87.5%`（8:1）** | 优先离线合并 AmbientOcclusion + Roughness + Metallic 为单张 ORM 减少采样次数 |
| **HDR 环境反射立方体 / 光照贴图** | `RGBA16F` (`64 bpp`) | **`BC6H_Sf16` / `BC6H_Uf16`**（静态）或 **`RG11B10_Float`**（动态） | `8.0 bpp` / `32.0 bpp` | **静态省 `87.5%` / 动态省 `50%`** | 动态渲染反射图用 `RG11B10_Float` 兼得 2× ROP 写入速度 |
| **远景大面积背景 / 低频柔和贴图** | `RGBA8` (`32 bpp`) | **`ASTC_8x8_SRGB`** | **`2.0 bpp`** | **节省 `93.75%`（16:1！）** | 2D 大地图远景层、云层、模糊背景极度省内存 |

---

#### 2.2 极易踩爆显存的 Tegra X1 Block-Linear GOB 垂直填充陷阱（`DkTileSize_OneGob`）

Tegra X1 GPU 存储纹理的基本物理原子是 **1 个 GOB（Group of Bytes）= `64 字节宽 × 8 行高 = 512 Bytes`**。默认情况下，`deko3d` 的 `dkImageLayoutInitialize` 会为大纹理自动选择 **`16 GOBs` 高（即 `8 × 16 = 128 行` 块高！）** 以优化大2D旋转采样局部性。
- **隐藏灾难**：
  1. 对于高度较小或大量扁平 UI 条、字体带、粒子条（块高 `h_blk <= 8`）的纹理，默认多 GOB 瓦片会造成**高达 `2× – 8×` 的纯空白尾部显存浪费**；
  2. 对于 **`DkImageType_3D` 体积纹理（如 `16×16×16` 3D 色彩分级 LUT）**，若不显式锁定单 GOB 瓦片并逐切片做 2D Block-Linear 步距对齐，不同 $Z$ 切片的数据会发生严重跨层错位，把整个游戏画面染成诡异紫绿色！
- **铁律代码**：
  ```cpp
  // 对 3D LUT 以及块高度 <= 8 的中小型纹理强制锁定 DkTileSize_OneGob (64B x 8 rows)！
  if (maker.type == DkImageType_3D || block_rows <= 8u) {
    maker.flags |= DkImageFlags_CustomTileSize;
    maker.tileSize = DkTileSize_OneGob;
  }
  ```

---

#### 2.3 2-Way 组相联 L1 纹理查找缓存 + 按脏槽位增量绑定（砍掉每帧数千次哈希查找）

在每帧 `500 – 3,000` 次 Draw Call 中，85% 以上的连续绘制都在重复绑定前几笔刚用过的阴影图、环境立方体、公共法线或地形图集：
1. **用 `1024 Sets × 2 Ways = 2,048 槽` 定长数组实现零堆分配 L1 纹理/视图缓存**：直接以纹理地址/格式签名低 10 位索引 Set，2 路组相联配合 1-bit LRU 位替换，完全装进 `32–64 KiB` CPU L2，彻底消灭 `std::unordered_map` 链表指针追逐开销！
2. **按脏位掩码（`dirty_tex_slots_mask`）增量发射 `dkCmdBufBindTextures`**：记录当前已绑定到每个着色器阶段的 `DkResHandle slot_handles[16]`；新 Draw 到来时只更新 `new_handle != cur_handle` 的那 1–2 个变化槽位，未改变的公共阴影/反射槽位 **0 驱动调用、0 命令流字节写入**！

---

### 三、掌机显存救命稻草：带三重安全守卫的 `max_tex_size` 动态降级

当开放世界游戏在 `3.2 GiB` Switch 1 上实在装不下原版 `2048×2048` 巨型贴图集时，“加载纹理时跳过顶层 Mip-0，直接从 Mip-1（`1024×1024`，省 **75% 显存**！）开始驻留”是最立竿见影的止血手段。
- **但千万不能无脑一刀切跳过所有 `>512` 纹理的 Mip-0！**（真实翻车教训：某次无守卫开启 `max_tex_size=512` 后，UI 图集、无 Mipmap 纹理和基页与 Mip 页共享的特殊贴图当场炸成 **4 块彩虹雪花与斑马条纹**！）
- **必须同时满足以下三重硬件/资源前提，才允许安全剥离 Mip-0**：
  1. **该纹理确实拥有合法的完整 Mip 链**（`max_mip_level >= 1` 且 `mip_filter != kBaseMapOnly`）；
  2. **Mip-1..N 数据拥有独立且已校验的数据页/偏移**（`mip_data_offset != base_data_offset` 且非共享别名混排）；
  3. **该纹理不属于 UI / HUD / 字体 / LUT / 法线光照烘焙图白名单**（且 `min_lod_clamp == 0`）。

---

### 四、零卡顿（Zero-Hitch）流式资产加载五条铁律

为什么有些游戏平均帧率有 55 FPS，但玩家每转过一个街角就“咯噔”顿挫 180 ms？因为流式加载触犯了主线程同步禁忌。任何达到量产标准的 Switch 流送器必须遵守：

1. **主线程与渲染线程严禁做任何三件事**：① 同步 `fopen/fread/stat`；② 同步 `zlib/LZ4/PNG/JPEG` 解压；③ 同步 `dkMemBlockCreate`（全部由预建 `Deko3dSlabPool` 子分配）。
2. **后台流送线程固定绑在 `Core 0` 低优先级 `0x32`**：宁可让远处广告牌晚 3 帧从低清 Mip 淡入高清 Mip，也绝不允许后台解压抢占 `Core 1 (0x26)` 主模拟和 `Core 2 (0x24)` GPU 提交！
3. **解码峰值硬封顶（分瓦片流送，拒绝双份整图驻留）**：解压一张 `4096×4096` PNG 若先在 CPU 堆申请 `64 MB` RGBA 缓冲再拷进 `64 MB` GPU 块，瞬间制造 **`128 MB` 内存尖峰**直接引发 OOM！必须采用按行带/瓦片（如 `32×32` 紧凑块）流式解码直推暂存槽（实测将大地图解码峰值死死摁在 **`1.11 MiB`**！）。
4. **每帧 GPU 上传字节配额制（Upload Byte Quota per Frame）**：即使后台线程已经一口气解压好了 12 张新赛道贴图（共 `24 MB`），每帧也只允许向 `UploadRing` 提交 **`≤ 1.5 – 2.5 MB`** 的纹理拷贝命令，分摊到连续 10 帧平滑上传，防止单帧挤爆 `25.6 GB/s` 总线造成帧时间毛刺。
5. **硬上限 LRU 即时驱逐（Hard Memory Ceiling）**：为动态流送池设定不可逾越的字节红线（例如 2D 精灵池 `64 MiB`、3D 动态车流纹理池 `384 MiB`）；超限前先驱逐最久未渲染且已过 Fence 的旧区块，切换关卡/赛道时先清空旧图集再装新图集，严禁“先装新图再删旧图”的双倍重叠峰值！


---

### 五、生产级完整源码：零堆分配 2-Way 组相联 L1 纹理缓存与脏槽位增量绑定器

在每帧 `1,000+` Draw Call 的重度 3D 场景中，若每次绑定纹理都查 `std::unordered_map<uint64_t, DkResHandle>` 并向命令缓冲无差别写入全部 16 个纹理槽，仅 CPU 查表与命令流膨胀就要白吃 `2.0 – 3.8 ms`。下面给出可直接集成进任何 `deko3d` / Vulkan 封装层的 **零分配 2-Way L1 缓存 + 位掩码增量绑定器** 与 **离线贴图未压缩裸奔拦截脚本**。

#### 5.1 `TextureHandleL1Cache2Way` + `IncrementalStageTextureBinder`（Verbatim C++17）

```cpp
#include <array>
#include <cstdint>
#include <cstring>
#include <deko3d.h>

// 1024 Sets x 2 Ways = 2048 entries (exact 40 KiB footprint -> fits comfortably in Cortex-A57 L2!).
// Zero heap allocations, zero pointer chasing, 1-bit true LRU replacement per set.
class TextureHandleL1Cache2Way {
 public:
  static constexpr uint32_t kNumSets = 1024u;  // Power of two

  void Clear() noexcept {
    std::memset(sets_.data(), 0, sizeof(sets_));
  }

  bool Lookup(uint64_t key, DkResHandle& out_handle) noexcept {
    if (key == 0ULL) return false;
    Set& s = sets_[ static_cast<uint32_t>(key ^ (key >> 32)) & (kNumSets - 1u) ];
    if (s.keys[0] == key) {
      s.lru = 1u;  // Way 0 hit -> Way 1 becomes victim
      out_handle = s.handles[0];
      ++hits_;
      return true;
    }
    if (s.keys[1] == key) {
      s.lru = 0u;  // Way 1 hit -> Way 0 becomes victim
      out_handle = s.handles[1];
      ++hits_;
      return true;
    }
    ++misses_;
    return false;
  }

  void Insert(uint64_t key, DkResHandle handle) noexcept {
    if (key == 0ULL) return;
    Set& s = sets_[ static_cast<uint32_t>(key ^ (key >> 32)) & (kNumSets - 1u) ];
    const uint32_t way = (s.keys[0] == 0ULL) ? 0u : ((s.keys[1] == 0ULL) ? 1u : s.lru);
    s.keys[way] = key;
    s.handles[way] = handle;
    s.lru = static_cast<uint8_t>(way ^ 1u);
  }

  uint64_t hits() const noexcept { return hits_; }
  uint64_t misses() const noexcept { return misses_; }

 private:
  struct Set {
    uint64_t    keys[2];
    DkResHandle handles[2];
    uint8_t     lru;
    uint8_t     pad[3];
  };
  std::array<Set, kNumSets> sets_{};
  uint64_t hits_ = 0;
  uint64_t misses_ = 0;
};

// 仅对真正发生句柄变化的纹理槽发射连续区间 dkCmdBufBindTextures，消除 85%+ 冗余驱动命令！
class IncrementalStageTextureBinder {
 public:
  static constexpr uint32_t kMaxSlots = 16u;

  void InvalidateAll() noexcept {
    bound_.fill(0u);
    valid_mask_ = 0u;
  }

  uint32_t BindChanged(DkCmdBuf cmdbuf, DkStage stage,
                       const DkResHandle* desired, uint32_t active_mask) noexcept {
    uint32_t dirty = 0u;
    uint32_t m = active_mask & ((1u << kMaxSlots) - 1u);
    while (m != 0u) {
      const uint32_t slot = static_cast<uint32_t>(__builtin_ctz(m));
      m &= (m - 1u);
      const uint32_t bit = (1u << slot);
      if ((valid_mask_ & bit) == 0u || bound_[slot] != desired[slot]) {
        bound_[slot] = desired[slot];
        valid_mask_ |= bit;
        dirty |= bit;
      }
    }
    // Coalesce adjacent dirty slots into single dkCmdBufBindTextures spans!
    uint32_t emits = 0u;
    uint32_t d = dirty;
    while (d != 0u) {
      const uint32_t first = static_cast<uint32_t>(__builtin_ctz(d));
      uint32_t count = 1u;
      while (((first + count) < kMaxSlots) && ((d & (1u << (first + count))) != 0u)) {
        ++count;
      }
      dkCmdBufBindTextures(cmdbuf, stage, first, &bound_[first], count);
      d &= ~(((1u << count) - 1u) << first);
      ++emits;
    }
    return emits;
  }

 private:
  std::array<DkResHandle, kMaxSlots> bound_{};
  uint32_t valid_mask_ = 0u;
};
```

#### 5.2 离线 RomFS / 资产目录“未压缩 RGBA8 显存炸弹”自动拦截门禁（Python 3）

在打包 NSP 之前对资源目录运行此门禁脚本：一旦发现大于 `256×256` 的 PNG/TGA/未压缩 DDS 企图直接混入 3D 资产包，立即精确报出其**解码后真实 RGBA8 显存占用 vs 转 `BC1/BC7/ASTC` 后可节省的 MiB 数**：

```python
#!/usr/bin/env python3
"""Gate check: catch uncompressed RGBA8 texture memory bombs before Switch packaging."""
import struct
import sys
from pathlib import Path

def probe_png_dims(data: bytes):
    if len(data) >= 24 and data[:8] == b"\x89PNG\r\n\x1a\n" and data[12:16] == b"IHDR":
        w, h = struct.unpack(">II", data[16:24])
        return w, h
    return None

def probe_uncompressed_dds(data: bytes):
    if len(data) >= 128 and data[:4] == b"DDS ":
        h, w, _, _, mips = struct.unpack_from("<5I", data, 12)
        pf_flags, fourcc, rgb_bits = struct.unpack_from("<I4sI", data, 80)
        is_raw = (pf_flags & 0x4) == 0  # Missing DDPF_FOURCC -> uncompressed RGB/RGBA!
        if is_raw:
            return w, h, max(rgb_bits, 32), max(mips, 1)
    return None

def audit_textures(asset_root: Path, warn_threshold_px: int = 256) -> int:
    offenders = []
    total_raw_bytes = 0
    total_astc_bytes = 0
    for p in sorted(asset_root.rglob("*")):
        if not p.is_file():
            continue
        ext = p.suffix.lower()
        if ext == ".png":
            dims = probe_png_dims(p.read_bytes()[:32])
            if dims and (dims[0] > warn_threshold_px or dims[1] > warn_threshold_px):
                raw_vram = int(dims[0] * dims[1] * 4 * 1.333)  # RGBA8 + mip chain
                bc_vram  = int(dims[0] * dims[1] * 0.5 * 1.333)  # BC1 / ASTC 6x6 (~4 bpp)
                offenders.append((raw_vram, bc_vram, f"{dims[0]}x{dims[1]} PNG", p))
                total_raw_bytes += raw_vram
                total_astc_bytes += bc_vram
        elif ext == ".dds":
            info = probe_uncompressed_dds(p.read_bytes()[:128])
            if info and (info[0] > warn_threshold_px or info[1] > warn_threshold_px):
                w, h, bpp, _ = info
                raw_vram = int(w * h * (bpp // 8) * 1.333)
                bc_vram  = int(w * h * 1 * 1.333)  # BC7 / ASTC 4x4 (8 bpp)
                offenders.append((raw_vram, bc_vram, f"{w}x{h} RAW-DDS({bpp}b)", p))
                total_raw_bytes += raw_vram
                total_astc_bytes += bc_vram

    saved_mib = (total_raw_bytes - total_astc_bytes) / (1024 * 1024)
    print(f"Found {len(offenders)} large uncompressed textures: "
          f"Decoded RGBA={total_raw_bytes/(1024**2):.1f} MiB -> BCn/ASTC={total_astc_bytes/(1024**2):.1f} MiB "
          f"(Potential Savings: {saved_mib:.1f} MiB VRAM!)")
    for raw_v, bc_v, kind, path in sorted(offenders, reverse=True)[:20]:
        print(f"  {raw_v/(1024**2):6.2f} MiB -> {bc_v/(1024**2):5.2f} MiB | {kind:22s} | {path.name}")
    return 0

if __name__ == "__main__":
    raise SystemExit(audit_textures(Path(sys.argv[1]) if len(sys.argv) > 1 else Path(".")))
```


---

<a id="chapter-24"></a>

## 第 24 章：24 · 帧节奏（Frame Pacing）、最低输入延迟、原生 Maxwell FSR 1.0 管线与零重启实时调优菜单工程

## 24 · 帧节奏（Frame Pacing）、最低输入延迟、原生 Maxwell FSR 1.0 管线与零重启实时调优菜单工程

很多开发者只盯着左上角的“平均 FPS 数字”看，却忽略了玩家真正用手和眼睛感受到的两个决定性体验维度：
1. **帧节奏（Frame Pacing）与输入延迟（Input-to-Photon Latency）**：同样是“平均 45 FPS”，杂乱跳动在 `16.7 ms / 33.3 ms / 16.7 ms / 50.0 ms` 的画面看起来一卡一顿，而稳定锁在 `33.33 ms`（稳 30 FPS）或配合 `540p/630p + FSR 1.0` 稳锁 `16.67 ms`（稳 60 FPS）且仅 `2` 帧在途的画面则如丝般顺滑、指哪打哪！
2. **机内零重启实时 A/B 调优能力**：如果在实机上每调一个 LOD 系数、阴影开关、30 Hz 后视镜或 `TiledCache` 都要回电脑改代码→重编→拷卡→重启游戏跑 3 分钟进赛道，调优效率会低到令人绝望。

本手册沉淀 **Vblank 量化数学与零延迟呈现限帧器、纯 MIT 许可的 Maxwell 原生双通道/单通道 FSR 1.0 极致实现、降分渲染防过场拉丝契约，以及机内 `L+R+Minus` 实时中文性能调优菜单** 的完整生产级方案。

---

### 一、Vblank 量化定律、在途帧深度（`kFramesInFlight`）与零延迟呈现限帧器

#### 1.1 为什么差 `0.2 ms` 就会白丢整整 `16.67 ms`？（Vblank 阶梯量化惩罚）
Switch 内置掌机液晶屏与绝大多数字底座电视固定运行在 **`60 Hz`（每 `16.667 ms` 一次垂直消隐 Vblank）**。
- 在开启垂直同步（VSync）时，帧交付时间严格被量化为 `16.67 ms` 的整数倍（`16.67 ms` = 60 FPS、`33.33 ms` = 30 FPS、`50.00 ms` = 20 FPS；若引擎内部像部分主机游戏那样运行在 `120/240 Hz` 虚拟半/四分之一 Vblank 步进上，则严格量化为 `8.33 / 12.50 / 16.67 / 20.83 / 25.00 ms` 阶梯）。
- **血淋淋的工程推论**：当你的平均帧耗时从 `18.5 ms` 优化到 `16.9 ms`（省了 `1.6 ms`）时，在 60 Hz VSync 下它依然错过同一个 Vblank，**屏幕帧率可能纹丝不动还是 30 FPS**；但只要再多抠出最后 **`0.4 ms`** 压进 **`16.2–16.5 ms`**，帧率会瞬间从 **30 FPS 跃升到锁死 60 FPS**！因此，距离 `16.67 ms` 或 `33.33 ms` 边界 `1–2 ms` 以内时，绝不轻言放弃！

---

#### 1.2 在途帧数与交换链黄金配比：`kFramesInFlight = 2` + `kNumSwapchainBuffers = 4`

| 配置组合 | 输入延迟（Input Lag） | RAM / VRAM 额外开销 | 实机稳定性与吞吐结论 |
| --- | --- | --- | --- |
| `in_flight = 1, swapchain = 2` | 最低 | 最省 | ❌ CPU 录完必须死等 GPU 画完才能录下一帧，串行气泡损失 **20%–35% FPS** |
| **`in_flight = 2, swapchain = 4`（★ 唯一黄金标准）** | **极低（仅 1 帧流水重叠）** | 适中（仅 2 份上传槽 + 4 张 720p LDR 图 ≈ `14.7 MiB`） | **✅ CPU 与 GPU 100% 满载并行，同时避免 `nvdisp` 扫描占用旧缓冲时阻塞 `AcquireImage`，真机零撕裂零白闪！** |
| `in_flight = 3, swapchain = 3/4` | ❌ **增加 +16.7~33.3 ms 粘滞延迟** | ❌ 多白吃 **+12~24 MiB** 上传环与暂存池 | ❌ 实测不仅没有提高稳态吞吐，还因三帧同时跨双前缓冲与共享 Gamma LUT 竞争导致实机间歇白闪！ |

> **关于插帧/补帧（Frame Interpolation）的明确工程裁决**：在 60 Hz 物理刷新率的 Switch 1 屏幕上，任何渲染期光流/混合补帧都必须先扣留“下一真实帧”才能插出中间帧，**必然引入至少 `+16.7 ~ 33.3 ms` 的输入延迟并挤占本已紧缺的 GPU 带宽**。对于赛车、动作、射击、音游与格斗游戏，**坚持零补帧真实渲染帧 + 低延迟双帧在途**是不可妥协的手感底线。

---

#### 1.3 呈现端零延迟精准限帧器（根治菜单 120 FPS 跑飞与 30 FPS 档跳帧抖动）

当为追求最低输入延迟而在 `deko3d` 侧采用非阻塞交换链（或游戏在开场法律声明、2D 菜单期负载极轻）时，若不加限帧，菜单会飙到 `120–200 FPS`（导致机身无谓发热、风扇狂转，甚至让按帧计数的旧游戏 UI 动画 2 倍速跑飞！）；而在 `30fps_quality` 画质档下，若任由帧时间在 `24 ms` 和 `33 ms` 间自由摇摆，画面会产生极其难受的快慢顿挫（Judder）。

**标准做法**：就在 `dkQueuePresentImage(queue, swapchain, image_slot)` **紧前方**，接入基于单调时钟 + `PreciseSleepUntil` 的轻量呈现端起搏器（门限略微提前 `0.07–0.08 ms` 以对齐 Vblank 窗口而不越界）：

```cpp
class PresentationFramePacer {
 public:
  // target_fps: 60 -> 16.60 ms | 40 -> 24.95 ms | 30 -> 33.25 ms | 0 -> uncapped
  void PaceBeforePresent(uint32_t target_fps) noexcept {
    if (target_fps == 0u) {
      has_last_ = false;
      return;
    }
    using Clock = std::chrono::steady_clock;
    const int64_t period_us =
        (target_fps >= 60u) ? 16600 :
        (target_fps == 40u) ? 24950 :
        (target_fps == 30u) ? 33250 :
                              static_cast<int64_t>(1000000 / target_fps);

    const auto now = Clock::now();
    if (has_last_) {
      const auto deadline = last_present_ + std::chrono::microseconds(period_us);
      if (now < deadline) {
        // 提前 40us 唤醒并微自旋，消除 HOS 定时器过睡抖动；3D 重负载帧 (now >= deadline) 零等待直通！
        const auto wake_early = deadline - std::chrono::microseconds(40);
        if (now < wake_early) {
          svcSleepThread(std::chrono::duration_cast<std::chrono::nanoseconds>(wake_early - now).count());
        }
        while (Clock::now() < deadline) {
          asm volatile("yield" ::: "memory");
        }
      }
    }
    last_present_ = Clock::now();
    has_last_ = true;
  }

 private:
  std::chrono::steady_clock::time_point last_present_{};
  bool has_last_ = false;
};
```
- **精妙之处**：当 3D 驾驶本身耗时 `16.65 ms` 时，`now >= deadline` **耗时 0 纳秒直接放行呈现（零附加延迟）**；当切入开场法律声明或静态菜单仅耗时 `3 ms` 时，自动稳稳限在 `60 FPS`；当玩家开启 `30 FPS 高画质开阴影档` 时，把每一帧间隔钉死在均匀的 `33.25–33.33 ms`，体感流畅度远胜忽快忽慢的 `34–43 FPS`！

---

### 二、Maxwell 原生 AMD FSR 1.0 极速上采样管线与边界防坑指南

当某款重像素填充 3D 游戏在掌机 `460.8 MHz` 下跑原生 `1280×720` 差最后 `2.5–4.0 ms` 才能锁 60 FPS 时，**纯 MIT 许可的 AMD FidelityFX Super Resolution 1.0（EASU 12-tap 方向自适应边缘上采样 + RCAS 5-tap 对比度自适应锐化）** 是画质与帧率双赢的核武器：
- **掌机黄金档**：内部 3D `960×540`（`0.75×` 线性缩放，**像素填充量立砍 `-43.75%`**！）+ `FSR 1.0 (sharpness 0.75)` → 上采样至 `1280×720`；
- **底座/轻量档**：内部 3D `1120×630`（`0.875×` 线性缩放，**像素量砍 `-23.4%`**）+ `FSR 1.0 (sharpness 0.65)` → 上采样至 `1280×720 / 1920×1080`。

#### 2.1 在 Tegra X1 上把 FSR 1.0 压榨到极致的五条硬核工程技巧

1. **用片元着色器（Fragment Shader 走 Maxwell ROP）取代 Compute Shader `imageStore`！**
   - 桌面教程喜欢把 EASU/RCAS 写成 Compute Shader（`VK_IMAGE_USAGE_STORAGE_BIT` / `DkImageFlags_UsageLoadStore`）。
   - **Tegra X1 陷阱**：给交换链或目标图像挂上 `UsageLoadStore` 会**强制禁用部分硬件快速布局与压缩路径**，且多出 Compute↔Graphics 跨引擎同步屏障！
   - **Switch 最优解**：将 `EASU`（约 `6,144 B` `.dksh`）与 `RCAS`（约 `1,792 B` `.dksh`）全部编为**纯全屏三角形片元着色器**，`RCAS` 直接以 Maxwell ROP 满速写进最终 `swap_images_[slot]`，并在 `RCAS`（或 `EASU_DIRECT`）末尾顺手融合 `256×1` Gamma LUT 查表与通道重排，**零 Compute 同步开销、零额外拷贝 Pass**！
2. **平坦区提前快退 + `0%` 锐化单趟直通（`EASU_DIRECT`）**：
   - 在 12-tap EASU 内部，当中心十字梯度的局部对比度低于平坦阈值（天空、大块纯色墙面、平滑路面）时，直接快退为双线性/单次采样，省去昂贵的方向椭圆权重计算；
   - 当用户将锐化度设为 `0%`（或性能极度吃紧档）时，直接激活 **`EASU_DIRECT`**：省掉整张双缓冲 `1280×720` EASU 中间 RT（**释放 `7.2 MiB` 显存**）与整趟 `RCAS` 全屏读写（**再省 `7.37 MB/帧` 带宽**），单趟直出交换链！
3. **严格 `texelFetch` 活跃边界钳位（防止宏块对齐黑边/拉丝渗入画面！）**：
   - 许多引擎底层 RT 高度按 8/16/32 像素宏块向上对齐（例如活跃画面是 `960×540` 或 `1120×630`，但底层分配或解析高度是 `544` 或 `632/640`，底部多出 2–10 行垃圾/黑边像素！）。
   - EASU 的 12-tap 邻域核在采样屏幕最底行和最右列时，若用普通 `CLAMP_TO_EDGE` 硬件采样器，会采到 `y = 540..543` 的未初始化黑边，在屏幕底边和右边拉出一条刺眼的**水平/垂直拉丝亮线或黑边**！
   - **根治写法**：在 EASU 与 RCAS 内统一用整数坐标钳位 `ivec2 p = clamp(coord, ivec2(0, 0), u_active_size_minus_1);` 配合 `texelFetch`，物理隔绝活跃区外的任何对齐填充行！
4. **3D 降分与 2D / 视频 / HUD 原生 `1280×720` 自动分流契约**：
   - **绝对禁止把开场法律声明、过场 Bink/WMV 视频、世界大地图和 2D HUD 一起降到 `540p` 再做 FSR！**（否则不仅文字发虚，还会引发 `0.75×` 视口裁剪 Bug 与 CPU 侧一次性初始化的静态分带矩形 `s_rect[2]` 错位！）
   - 正确架构：开机与全屏视频期保持前缓冲原生 `1280×720` 1-Pass 直通；仅当检测到活跃 3D 场景缓冲进入呈现时自动激活 2-Pass `EASU → RCAS`，并在其上方以原生 `1280×720` 叠加锐利如刀的 UI / HUD 图层。
5. **何时果断放弃 FSR 回归纯原生 `1280×720`？（Pass 37 演进启示）**：
   - 不要把 FSR 当成掩盖底层着色器低效的创可贴！记住：2-Pass FSR 自身也要消耗 **`~0.9 – 1.4 ms` GPU 时间 + `7.2 MiB` 中间显存 + 两趟 720p 带宽**。
   - 一旦你通过第 22 章的**无环状态机展平、跨 32/64-GPR 悬崖、按通道 `TiledCache`、30 Hz 曝光/后视镜与死深度跳过**把原生 720p 的帧耗时压进了 `16.5 ms` 以内，撤掉 FSR 回归 **100% 原生 `1280×720` 1:1 `texelFetch` 直出** 反而既省下 `7.2 MiB` 显存和两趟后处理开销，又获得零振铃伪影的原生满屏锐度！

---

### 三、机内零重启实时性能 HUD 与热重载调优菜单工程（`L + R + Minus`）

想要在 1 小时内完成过去需要 3 天的实机画质—帧率标定，必须在游戏渲染器最顶层内建一个**不依赖游戏自身 UI 系统、任何时候按 `L + R + -` 都能呼出、改完立即生效免重启**的轻量级原生 `deko3d`/GL 叠绘调优菜单（Overlay Tuning Menu）：

#### 3.1 顶部微型状态条（Mode & Telemetry Micro-HUD）
默认可一键开关，单行紧凑绘制在屏幕左上/右上角（使用内嵌点阵或共享字库单张小纹理，仅 1 笔 Instanced Quad Draw，开销 `< 0.03 ms`），实时显示 6 项核心真值：
```text
[720P原生 | 59.9 FPS (16.7ms) | CPU录: 3.18ms | Draws: 369 | GPU: 460.8MHz / EMC: 1600]
```
> 一眼就能在真机上看穿：当前到底跑在原生 720p 还是 540p+FSR？掉帧时是 `CPU录` 暴涨还是 `Draws` 破千，还是休眠唤醒后 `GPU` 掉回了 `307.2 MHz`！

#### 3.2 推荐 11 项全实时免重启热调旋钮清单（全部绑定 `kHotReload` 原子配置）

| 菜单项 | 可切换档位 | 运行期即时生效动作（零管线重编译卡顿！） |
| --- | --- | --- |
| **1. 全局性能预设** | `掌机60帧` / `底座60帧` / `画质30帧` / `自定义` | 批量原子切换下方组合参数并立即更新限帧器 |
| **2. 内部渲染模式** | `原生 720P` / `630P + FSR` / `540P + FSR` | 切换活跃 RT 尺寸与 `SwapBlit` 1-Pass `texelFetch` vs 2-Pass `EASU→RCAS` |
| **3. 实时阴影开关/级联** | `开（1024² 图集）` / `仅近景车底` / `关（极速）` | 控制阴影 Pass 提交与 `shadow_mask` 亮态替代 |
| **4. 抗锯齿（FXAA）** | `关（1:1 锐利）` / `开（柔顺边缘）` | 切换系统常量位 `kSysFlag_SkipPostFxaa`（切换编译期特化 `stage=4/5` 与 `1/2` 变体，0 秒切换！） |
| **5. 各向异性过滤（AF）** | `1×` / `2×` / `4×` / `8×` / `16×` | 使采样器参数记忆表 Epoch 递增，下帧自动绑定新 `DkSampler`（赛道游戏强推锁 `8×/16×`） |
| **6. 远景 LOD 与小物体剔除** | `原版 (1.0× / 0px)` / `平衡 (2.5× / 24px)` / `极速 (4.0× / 34px)` | 热更新 `lod_distance_scale`、`secondary_lod_scale` 与 `small_cull_px`（保 22 m 近景安全区） |
| **7. 30 Hz 隔帧曝光与后视镜** | `开启（省带宽推荐）` / `关闭（全 60 Hz）` | 控制奇数帧跳过亮度金字塔与 `pass==11` 车内后视镜重绘 |
| **8. 智能分块缓存（`TiledCache`）** | `智能按通道开启（推荐）` / `全局关闭（A/B 对照）` | 方便在实机同机位一键做 ABBA 测量验证 `TiledCache` 真实净收益！ |
| **9. 帧率上限起搏器** | `60 FPS` / `40 FPS` / `30 FPS` / `无上限（跑分用）` | 实时调整 `PresentationFramePacer` 目标微秒周期 |
| **10. 垂直同步（VSync）** | `关（最低手柄延迟）` / `开（防画面撕裂）` | 更新交换链间隔策略 |
| **11. 保存当前配置至 SD 卡** | 点击立即原子写盘 `sdmc:/switch/<game>/config.cfg` | 先写 `.tmp` 再 `rename` 替换，下次冷启动自动加载玩家最满意的专属甜点档！ |


---

### 四、生产级完整着色器源码：纯 ROP 片元版 Maxwell FSR 1.0（含活跃边界 `texelFetch` 钳位、`EASU_DIRECT` 与 256×1 Gamma LUT 融合）

以下代码可直接通过 `uam -s frag` 离线编译为 Tegra X1 原生 `.dksh`（零 Compute `UsageLoadStore` 惩罚、零宏块对齐底边黑线/拉丝、支持 `0%` 锐化单趟直出或 `2-Pass EASU → RCAS` 直写交换链）：

#### 4.1 Pass 1 / 单趟直出：`fsr_easu_rop.frag.glsl`（平坦区快退 + 去振铃钳位 + 可选直通 Gamma）

```glsl
#version 460
layout(location = 0) out vec4 out_color;

layout(binding = 0) uniform sampler2D u_scene_tex;
layout(binding = 1) uniform sampler2D u_gamma_lut; // 256x1 RGBA8 LUT (optional)

layout(std140, binding = 0) uniform FsrParams {
    ivec2 u_src_active_max; // (active_w - 1, active_h - 1), e.g. (959, 539) even if pitch/padded height is 1280x544!
    ivec2 u_dst_size;       // (1280, 720)
    vec2  u_src_scale;      // (float(active_w) / 1280.0, float(active_h) / 720.0)
    float u_direct_gamma;   // > 0.5 when running 1-pass EASU_DIRECT straight into swapchain
    float u_flat_eps;       // e.g. 0.015: skip heavy directional ellipse in flat sky/road interior
};

vec3 FetchClamped(ivec2 p) {
    return texelFetch(u_scene_tex, clamp(p, ivec2(0), u_src_active_max), 0).rgb;
}

float LumaFast(vec3 c) {
    return c.g + 0.5 * (c.r + c.b);
}

void main() {
    // Map output pixel center to source texel space
    vec2 src_pos = (gl_FragCoord.xy * u_src_scale) - vec2(0.5);
    ivec2 base   = ivec2(floor(src_pos));
    vec2  f      = src_pos - vec2(base);

    // Core 2x2 neighborhood + 4 cardinal neighbors (strictly clamped to active rect!)
    vec3 c00 = FetchClamped(base + ivec2(0, 0));
    vec3 c10 = FetchClamped(base + ivec2(1, 0));
    vec3 c01 = FetchClamped(base + ivec2(0, 1));
    vec3 c11 = FetchClamped(base + ivec2(1, 1));

    vec3 lo = min(min(c00, c10), min(c01, c11));
    vec3 hi = max(max(c00, c10), max(c01, c11));

    // Warp-friendly flat-region fast exit: pure bilinear when local contrast is tiny!
    float contrast = LumaFast(hi - lo);
    vec3 rgb;
    if (contrast < u_flat_eps) {
        rgb = mix(mix(c00, c10, f.x), mix(c01, c11, f.x), f.y);
    } else {
        // Complete remaining 8 taps of the 12-tap cross footprint for edge-directed Lanczos2 approx
        vec3 cN0 = FetchClamped(base + ivec2( 0, -1));
        vec3 cN1 = FetchClamped(base + ivec2( 1, -1));
        vec3 cW0 = FetchClamped(base + ivec2(-1,  0));
        vec3 cE1 = FetchClamped(base + ivec2( 2,  0));
        vec3 cW1 = FetchClamped(base + ivec2(-1,  1));
        vec3 cE2 = FetchClamped(base + ivec2( 2,  1));
        vec3 cS0 = FetchClamped(base + ivec2( 0,  2));
        vec3 cS1 = FetchClamped(base + ivec2( 1,  2));

        // Estimate dominant edge gradient direction from cross luma deltas
        float gx = abs(LumaFast(c10 - c00)) + abs(LumaFast(c11 - c01))
                 + 0.5 * (abs(LumaFast(cE1 - c10)) + abs(LumaFast(c00 - cW0)));
        float gy = abs(LumaFast(c01 - c00)) + abs(LumaFast(c11 - c10))
                 + 0.5 * (abs(LumaFast(cS0 - c01)) + abs(LumaFast(c00 - cN0)));
        vec2 dir = normalize(vec2(gx, gy) + vec2(1e-5));

        // Anisotropic cubic/Lanczos-style negative lobe blend + strict [lo, hi] anti-ringing clamp!
        vec3 bilin  = mix(mix(c00, c10, f.x), mix(c01, c11, f.x), f.y);
        vec3 ring_x = (cW0 + cE1 + cW1 + cE2) * 0.25;
        vec3 ring_y = (cN0 + cN1 + cS0 + cS1) * 0.25;
        vec3 ring   = mix(ring_x, ring_y, dir.y * dir.y);
        rgb = clamp(bilin + (bilin - ring) * 0.22, lo, hi);
    }

    if (u_direct_gamma > 0.5) {
        rgb.r = textureLod(u_gamma_lut, vec2(rgb.r * (255.0 / 256.0) + (0.5 / 256.0), 0.5), 0.0).r;
        rgb.g = textureLod(u_gamma_lut, vec2(rgb.g * (255.0 / 256.0) + (0.5 / 256.0), 0.5), 0.0).g;
        rgb.b = textureLod(u_gamma_lut, vec2(rgb.b * (255.0 / 256.0) + (0.5 / 256.0), 0.5), 0.0).b;
    }
    out_color = vec4(rgb, 1.0);
}
```

#### 4.2 Pass 2：5-Tap 对比度自适应锐化直写交换链 `fsr_rcas_rop.frag.glsl`（仅 ~1.8 KB `.dksh`）

```glsl
#version 460
layout(location = 0) out vec4 out_color;

layout(binding = 0) uniform sampler2D u_easu_tex;  // 1280x720 non-compressed EASU intermediate RT
layout(binding = 1) uniform sampler2D u_gamma_lut; // 256x1 RGBA8 Gamma LUT

layout(std140, binding = 0) uniform RcasParams {
    ivec2 u_max_coord;    // (1279, 719)
    float u_sharpness;    // Precomputed exp2(-sharpness_stops), e.g. 0.65..0.85
    float u_apply_lut;    // > 0.5 applies 1D Gamma LUT in the exact same ROP write!
};

vec3 Load720p(ivec2 p) {
    return texelFetch(u_easu_tex, clamp(p, ivec2(0), u_max_coord), 0).rgb;
}

void main() {
    ivec2 ip = ivec2(gl_FragCoord.xy);
    vec3 b = Load720p(ip + ivec2( 0, -1));
    vec3 d = Load720p(ip + ivec2(-1,  0));
    vec3 e = Load720p(ip);
    vec3 f = Load720p(ip + ivec2( 1,  0));
    vec3 h = Load720p(ip + ivec2( 0,  1));

    // AMD FSR 1.0 RCAS analytical peak weight computation preventing clipping at 0.0 or 1.0
    vec3 mn4 = min(min(b, d), min(f, h));
    vec3 mx4 = max(max(b, d), max(f, h));
    float luma_mn = min(mn4.g, e.g);
    float luma_mx = max(mx4.g, e.g);

    float hit_min = luma_mn / max(4.0 * luma_mx, 1e-4);
    float hit_max = (1.0 - luma_mx) / max(4.0 * luma_mn - 4.0, -1e-4);
    float lobe    = max(-hit_min, hit_max);
    float w       = clamp(lobe, -0.1875, 0.0) * u_sharpness;

    vec3 rgb = clamp((w * (b + d + f + h) + e) / (4.0 * w + 1.0), vec3(0.0), vec3(1.0));
    if (u_apply_lut > 0.5) {
        rgb.r = textureLod(u_gamma_lut, vec2(rgb.r * (255.0 / 256.0) + (0.5 / 256.0), 0.5), 0.0).r;
        rgb.g = textureLod(u_gamma_lut, vec2(rgb.g * (255.0 / 256.0) + (0.5 / 256.0), 0.5), 0.0).g;
        rgb.b = textureLod(u_gamma_lut, vec2(rgb.b * (255.0 / 256.0) + (0.5 / 256.0), 0.5), 0.0).b;
    }
    out_color = vec4(rgb, 1.0);
}
```


---

<a id="chapter-25"></a>

## 第 25 章：25 · 全引擎与全品类 Switch 游戏通用优化处方（`deko3d`/GL/VK/Unity/UE/Godot）及 60 项终极性能审计表

## 25 · 全引擎与全品类 Switch 游戏通用优化处方（`deko3d` / OpenGL / Vulkan / Unity / Unreal / Godot / 自研 C++）及 60 项终极性能审计表

当一位开发者激活本 Skill 时，他的需求可能是“把一款 PC 老游戏移植到 Switch”，也同样可能是 **“我的 Switch 游戏已经能跑了，但帧率只有 18–28 FPS、进大图爆内存、转弯顿挫 200 ms、掌机发烫掉帧，该怎么系统性地把它优化到稳 30 / 稳 60 FPS？”**

本手册打破特定重编译项目的边界，按 **四大主流图形/引擎技术栈** 与 **五大典型游戏品类** 给出开箱即用的 Switch 专项优化处方，并在文末提供量产上线前必过的 **《Switch 游戏 60 项终极性能工程审计评分表》**。

---

### 一、四大引擎与图形技术栈 Switch 专项调优处方

#### 1.1 原生 C++17 / `deko3d` / SDL3 自研与定制引擎栈（性能天花板最高）

| 调优层级 | 必做工程动作 | 预期量化目标 |
| --- | --- | --- |
| **编译器与链接参数** | `-O3 -march=armv8-a+crc+crypto -mtune=cortex-a57 -mtp=soft -fPIE -fno-math-errno -ffp-contract=off`；仅对 PC 采样前 20% 热点 TU 开启 Clang ThinLTO；冷慢路径一律挂 `[[gnu::noinline, gnu::cold]]` | 保住 `48 KiB` L1I 命中率，热循环吞吐 `+15%–35%` |
| **命令录制热路径** | 建立 **Zobrist / Epoch 管线与采样器记忆表** + **按脏槽位增量纹理绑定** + **16–64 B 小粒度 `0x8e4` (`CB_DATA`) 内联常量推送**（禁 `direct_ubo=1`） | 单笔 Draw CPU 录制单价压进 **`1.2 – 2.2 µs / draw`** |
| **GPU 驱动缺陷修补** | 必挂 `--wrap` 修补 `libdeko3d 0.5.0` 的 `BindStorageBuffers` 缺 `PipeNop` 与 `BindBlendStates` 错写 `dstAlpha`，提交前执行 `dsb st`，`3D` 纹理与小图强开 `DkTileSize_OneGob` | 零 SSBO 乱序、零 Alpha 混合失真、零实机右半屏白闪 |
| **显存与帧图** | 部署第 23 章三池隔离 `Deko3dSlabPool`；HDR 用 `RG11B10_Float` + `HwCompression`；仅对主 3D 720p 与多笔 UI 开启智能 `TiledCache` | 2× HDR ROP 填充率，零运行期 `nvMapCreate` 卡顿 |

---

#### 1.2 OpenGL / OpenGL ES（Switch Mesa Nouveau）与 Vulkan（NVK / DXVK）栈

很多开源引擎（Xash3D、ioquake3、Godot GL、Android GLES 移植）或 DX11 转译项目跑在 Mesa / NVK 上，**CPU 驱动验证开销往往比 GPU 本身还重**：

1. **彻底根除帧中同步管线停顿（Pipeline Stalls）**：
   - **严禁在发布版渲染循环调用 `glGetError()`、`glFinish()`、同步 `glReadPixels()` 或对当前帧刚写完的 Buffer 调阻塞式 `glMapBufferRange`（未带 `GL_MAP_UNSYNCHRONIZED_BIT`）**！任何一次同步读回都会强迫 Mesa 冲刷全部在途命令并死等 GPU 排空，单次停顿 `4 – 18 ms`！
2. **用 UBO / 64 B NEON 哨兵增量流替代海量 `glUniform*`**：
   - 在 1.02 GHz Cortex-A57 上，每帧数千次细碎 `glUniformMatrix4fv` / `glUniform4fv` 会产生惊人的驱动哈希校验与 CSO 脏标记开销；应聚合为按更新频率分级的 `PerFrame / PerPass / PerMaterial / PerObject` UBO 环。
   - 对于动态大顶点/常量映射缓冲（如 `MAP_WRITE_DISCARD`），绝不每帧全量 `memcpy` 数 MB 到 Write-Combined 映射区，统一接入 **`shadow_write.h` 64 B NEON Quiet-NaN 哨兵扫描**，只写脏跨度（实测砍掉 **`-92.2%`** WC 写入流量！）。
3. **按驱动代价从高到低排序 Draw Call（State-Change Sorting）**：
   - 在 Mesa Nouveau 上状态切换单价严格遵循：**`FBO / RenderTarget 切换` > `Shader Program 切换` > `纹理/采样器组绑定` > `Blend/Depth 光栅状态` > `UBO 偏移 / 顶点偏移`**。不透明物体必须先按 `(Pass, ShaderID, MaterialTextureSet)` 聚合批处理，切忌纯按相机距离从近到远逐个散乱切 Shader（Early-Z 虽能省片元，但 CPU 先被几千次切 Shader 拖死了；可采用“近景大遮挡体先行 + 其余按材质合批”的混合策略）。
4. **Switch 1 严禁开启运行期磁盘 Shader Cache**：
   - 无论是 Mesa 还是 DXVK，在 `sdmc:` 上边玩边并发写磁盘着色器缓存都会与日志/存档争抢 `fsp-srv` 引发卡死，且强退撕裂后下次启动必崩；统一采用**离线去重预热包（如 `D2SP` 内存预热）**。

---

#### 1.3 现代商业与托管运行时引擎（Unity IL2CPP / Unreal / Godot / Lua & 脚本 VM）

当你在 Switch 上优化基于通用引擎或带脚本虚拟机的游戏时，按以下 6 条最高频死穴逐一动刀：

1. **每帧堆分配与 GC 尖峰归零（Zero Per-Frame GC Alloc）**：
   - 在 A57 小缓存上，托管 GC（如 Boehm GC）一次标记清扫就能造成 **`15 – 80 ms`** 的硬顿挫！热路径严禁字符串拼接（`+` / `Format`）、装箱（Boxing）、`LINQ`、每帧新建 `List/Dictionary/Lambda` 闭包；UI 数字刷新一律走预分配定长 `char[32]` 缓冲与整数转字符查表。
2. **物理与逻辑 Tick 解耦降频（Time-Slicing & Distance Tick LOD）**：
   - 不要让全图 200 个 NPC 全部每帧跑完整的骨骼动画、行为树、寻路和胶囊体扫掠！
   - **分级频率标准**：主角与 15 m 内交互对象 **`60 Hz`**；15–45 m 敌人 AI 与动画状态机 **`20–30 Hz`（隔帧交错分桶 `entity_id % 3 == frame % 3`）**；>45 m 或屏幕外对象关闭骨骼蒙皮更新仅跑简化位移模拟；音频 3D 衰减与环境音参数更新锁在 **`15–20 Hz + carried dt`**。
3. **UI 与富文本“脏驱动预排版”（Dirty-Driven Layout Caching）**：
   - 复杂背包网格、弹幕、RPG 对话框与 HUD 绝不允许每帧重算 UTF-8 字形宽度与自动折行（实测静态预排版可将对话 UI 帧耗时从 `19.6 ms` 砍到 `10.9 ms`）；不透明全屏菜单打开时，**立刻暂停底层 3D 世界主相机渲染**（或截帧冻结加一次静态高斯模糊 `USE_PAUSE_BLUR`，切忌每帧在菜单底下继续跑完整 3D + 实时模糊！）。
4. **全面启用硬件 `ASTC` / `BCn` 压缩并严控 Mipmap 偏置**：
   - 检查引擎导出设置：禁止任何 3D 贴图以 `RGBA32` 未压缩格式打进 Switch 包！漫反射统一 `ASTC 6×6` / `BC1`，UI 与精细透明统一 `ASTC 4×4` / `BC7`，法线统一 `BC5`；非 UI 3D 贴图全部生成完整 Mipmap（缺 Mipmap 不仅远处闪烁摩尔纹，更会让远景小物体每次采样都跨整张 2K 大图，把 `256 KiB` GPU L2 瞬间打穿！）。
5. **砍掉移动端杀手级透明 Overdraw（粒子、草地、体积雾）**：
   - Tegra X1 最怕多层半透明大粒子叠在镜头前（比如轮胎烟雾、爆炸火光、瀑布水雾叠 8 层 = 瞬间吞掉 `60 MB` 带宽，帧率腰斩至 15 FPS！）。
   - **处方**：粒子贴图裁紧透明白边（用贴合多边形 Trim Sheet 替代大正方形 Quad，省 40%+ 空白透明像素）；为近镜头大粒子设置单帧最大屏幕面积软上限或降采样半分辨率离屏粒子层（Half-Res Offscreen Particle Buffer）。
6. **消除 `O(N²)` 触发器与宽相碰撞**：
   - 用固定 4 m / 8 m 二维或三维稀疏均匀网格（Uniform Spatial Grid）+ 32 槽栈上候选数组替代多层指针链表的动态八叉树，在 A57 上缓存命中率可提升一个数量级。

---

### 二、五大常见游戏品类“保 60 FPS”定制调优路线图

| 游戏品类 | 头号瓶颈特征 | 首选必杀组合拳 | 画质绝对保底项（别砍！） |
| --- | --- | --- | --- |
| **1. 3D 开放世界 / 拟真竞速** | 远景 Draw 破千 + 阴影/反射多遍渲染 + 流式切块尖峰 + 物理高频步进 | 次级通道 `secondary_lod=2.5–4.0` + 22 m 外小物体立体角剔除 + 30 Hz 后视镜/曝光 + 草丛去阴影（`-44%`）+ `RG11B10_Float` + 后台异步碰撞/贴图预取 | **近景 `<22 m` 车身/路面几何** + **`8×/16×` 各向异性过滤** + **精确固定物理时钟 + 原生 720p HUD** |
| **2. 3D 动作 / 射击 / 平台跳跃** | 角色蒙皮 + 多动态光源阴影 + 战斗特效粒子暴发掉帧 + 手柄延迟敏感 | `kFramesInFlight=2` 低延迟 + `PS_EarlyZ` + 按通道智能 `TiledCache` + 烘培静态光影（仅主角与 Boss 投射实时阴影）+ 半分辨率粒子限额 | **60 FPS 帧节奏稳定性** 与 **`< 50 ms` 输入响应**（宁用 `540p+FSR` 稳 60，不跑忽快忽慢的 42 FPS 原生！） |
| **3. 2D 精灵 / 横版动作 / 弹幕 / MMORPG** | 数千精灵 Alpha 混合带宽、大地图 PNG 解码峰值、富文本 UI 重排、软绘转 GOB | 图集按纹理合批（1000 精灵 → `< 15 draws`）或 `block-linear-720p` NEON `vld1q_u8_x4` + 脏列增量更新；`32×32` 瓦片流送（峰值 `1.11 MiB`）+ `64 MB` 硬上限 | **像素级原生 `1280×720` 1:1 点对点锐度**（严禁对 2D 像素画做非整数双线性糊化！） |
| **4. 策略战棋 / 模拟经营 / 多单位沙盒** | 上千单位 AI 寻路、状态轮询、小文件存档卡顿与 L1D 缓存未命中 | 热字段 SoA 剥离 + AI 分帧时间片轮转 + 空间哈希网格 + 45-tick 合并异步存档（`53.1 → 0.007 ms`） | UI 滚屏跟手度（60 FPS UI）与镜头缩放平滑度 |
| **5. 视觉小说 / 影音流媒体 / 工具客户端** | CJK 大字库吃光内存、高清视频软解烧 CPU、封面瀑布流卡主线程、SQLite `EIO` | 系统共享中文字库（省 `16–32 MB`）+ NVDEC 硬解（3 错自动切 4 线程 NEON）+ 4 线程异步封面池 + `24/6 MiB` HLS 双级环 + JSON 原子持久化 | 滚动列表零掉帧、音画/弹幕零抖动（`DanmakuClockSmoother`）、HOME 秒退不卡蓝灯 |

---

### 三、Switch 游戏端到端性能优化标准十步工作流（从 15 FPS 到稳锁 60 FPS）

无论面对什么项目，严格按以下 10 步顺序推进，**绝不跳步、绝不盲猜**：

1. **Step 1 — 锁死复现基线与 A/A 噪声底线**：建立固定种子回放或固定起跑场景（不用玩家随机可写存档！），连跑两次未修改构建测出 A/A 自然波动带（通常 `±1.5%–3%`），并嵌入顶部实时帧率/频率/Draw 微型状态栏。
2. **Step 2 — 核实真实硬件频率与生命周期钩子**：读回确认掌机跑在官方 **`0x92220007`（`1020 CPU / 460.8 GPU / 1600 EMC`）**、底座跑在 **`0x00020004`（`1020 / 768 / 1600`）**，确认渲染期无 `FastLoad (76.8 MHz GPU)` 残留，且 `OnResume/OnFocusState` 自动重下发频率。
3. **Step 3 — 三板斧一分钟定性真瓶颈**：① 暂停 vs 运动对照（分清渲染 vs 物理/AI）；② `720p → 540p` 纯降分辨率对照（分清 GPU 填充/带宽 vs 纯 CPU）；③ `1331 → 1600 MHz EMC` 对照（判定内存带宽饥饿度）。
4. **Step 4 — 清零一切热路径同步 I/O 与锁阻塞（最容易白捡 5–30 ms！）**：关闭生产高频调试日志、改 256 槽异步日志环、上 3 级 `stat` 缓存、合并 >3,000 小文件为定长索引包、存档改异步双缓冲原子替换。
5. **Step 5 — CPU 代码生成、缓存与 3 核调度手术**：部署 Smart-TSO / Pure SSA / 去非 MMIO `volatile`（配后向循环空编译器屏障）、热函数原生 NEON/CRC32C 算子、冷慢路径 `noinline` 保 48 KiB L1I、热点 Top-N ThinLTO；按 `Core 1 主模拟 (0x26) / Core 2 GPU 提交 (0x24) / Core 0 音频+流送 (0x28..0x32)` 排布线程并换上无锁 Horizon Futex。
6. **Step 6 — GPU 命令录制与状态缓存减负**：加入管线/采样器 Epoch 记忆化、2-way L1 纹理缓存、脏位增量绑定、64 B NEON 哨兵脏段上传（禁读 WC 内存！）、保持 `0x8e4` 内联常量推送，把单 Draw CPU 成本压进 `≤ 2 µs`。
7. **Step 7 — Maxwell 着色器编译器特化与跨 GPR 悬崖**：剥离 FS `invariant`、展平无环 `switch` 状态机、增量分批纹理累加、静态拆出 `PS_EarlyZ`（清 `KILLS_PIXELS`）、`PS_DepthAlpha` 与无符号纹理变体，把主材质压进 `≤32 / ≤64 GPR`，分级内置 GS 压进 `<30 GPR`。
8. **Step 8 — 帧图带宽与场景分级裁剪手术**：HDR 改 `RG11B10_Float` + `HwCompression`；仅对主 3D 与多笔 UI 开启智能 `TiledCache`；切除死深度/死速度/死辉光 Pass；自动曝光与后视镜改 30 Hz 隔帧复用；次级通道叠加 `secondary_lod_scale`、草丛去阴影、22 m 外小物体零 `sqrtf` 立体角剔除。
9. **Step 9 — 显存硬预算封顶与流式去毛刺**：核对总 RAM `≤ 3.1 GiB`（留 `≥ 96 MiB` 安全余量），全贴图转 `BCn / ASTC` + 小图/3D LUT 锁 `OneGob`，部署三池隔离 `Deko3dSlabPool` 与每帧上传配额制，彻底消灭长途切块 Hitch。
10. **Step 10 — 帧节奏锁定、预设标定与 ABBA 真机签收**：配置 `kFramesInFlight=2 + swapchain=4` 与呈现前零延迟限帧器（`16.60 / 24.95 / 33.25 ms`）；对比 `原生 720p` vs `540p/630p + Maxwell ROP FSR 1.0`；接入 `L+R+Minus` 实时调优菜单；关闭剖析器跑交错 ABBA 真机长测，逐项如实标注 `CONFIRMED_TEST` 或 `NOT_RUN_ON_DEVICE`。

---

### 四、《Switch 游戏 60 项终极性能工程审计评分表》（上线前逐条打钩）

#### A. CPU、缓存与 3 核并发（10 项）
- [ ] **A01**：编译开启 `-O3 -march=armv8-a+crc+crypto -mtune=cortex-a57`，禁 `-ffast-math`，冷回退分支已外联 `noinline` 保 48 KiB L1I。
- [ ] **A02**：热点结构已完成冷热分离（AoS → SoA），大绘制列表采用窄键间接索引排序（Indirect Sort）。
- [ ] **A03**：非 MMIO 访存已剥离多余 `volatile`（后向循环配零指令编译器屏障 `asm volatile("" ::: "memory")`）。
- [ ] **A04**：缓冲区哈希、等值比对、音频混音与字节翻转已采用 4 路展开硬件 `__crc32cd` 与 ARM64 NEON 向量核。
- [ ] **A05**：重编译/虚拟机已启用 Smart-TSO（省 ~95% `dmb`）、Pure SSA 向量寄存器与零 TLS 三级间接跳转缓存。
- [ ] **A06**：ThinLTO 严格限制在采样确认的 Top-N 最热翻译单元，未全量盲开炸内存或劣化 I-cache。
- [ ] **A07**：线程总数与亲和性契合 **Core 0/1/2 三核角色分工**，所有应用线程优先级严格钳制在 `[0x1E .. 0x36]`。
- [ ] **A08**：彻底消灭 `Sleep(0)` / `sched_yield()` 空转自旋与 1 ms 轮询 `WaitMultiple`，高频同步采用带 Dekker 等待者守卫的 Horizon Futex。
- [ ] **A09**：音频逻辑与远距 AI 采用分帧降频（如音频下限 `≥15 Hz + carried dt`），掉帧时绝不反相退化翻倍开销。
- [ ] **A10**：固定步长物理具备空间稀疏网格预加速、后台异步碰撞预取与单帧最大追赶时间让步上限（如 `48 ms` 防死亡螺旋）。

#### B. GPU 录制与 Maxwell 着色器编译器（12 项）
- [ ] **B01**：不透明主场景材质已拆出零 `discard` 的 **`PS_EarlyZ` 变体（`.dksh` `KILLS_PIXELS == 0`）**，100% 激活硬件 Early-Z 与 ZCULL。
- [ ] **B02**：Z-Prepass 与阴影镂空绘制使用剥离了颜色输出的 **`PS_DepthAlpha` 变体**（砍光无用光照/反射纹理采样）。
- [ ] **B03**：片元着色器输出已全部剥离 `invariant` 修饰符，解锁 `nv50_ir` 的 `FFMA` 融合（省 11%–14% SASS）。
- [ ] **B04**：转译/生成型 GLSL 已执行无环 `for(;;) switch` 状态机线性展平，消除跨基本块假存活寄存器膨胀。
- [ ] **B05**：多抽头降采样/滤波着色器采用分批增量累加（拒绝一次挂起 16 个 `vec4` 采样撑爆 68+ GPR）。
- [ ] **B06**：全库热点片元着色器 GPR 已审计：核心大面积着色器进入 **`≤ 32 GPR`（黄金满配）** 或至少 **`≤ 64 GPR`**，零 `>128 GPR` 泛用 GS。
- [ ] **B07**：无 Mipmap 的 `sampler3D`（如 3D 色彩 LUT）统一使用 `textureLod(..., 0.0)` 替代慢速半率 `textureGrad`。
- [ ] **B08**：未迷信 `uam 1.1.0` 的 `mediump`（已反汇编验证真实机器码与 GPR 数）；GLSL `main()` 无提前 `return`。
- [ ] **B09**：离线着色器包已完成编译后字节级 SHA-256 去重（消除重复微码吃掉的 25%+ VRAM）。
- [ ] **B10**：单笔 Draw 平均 CPU 录制耗时 **`≤ 2.5 µs`**（具备管线/采样器 Epoch 缓存与 2-way L1 纹理查找表）。
- [ ] **B11**：常量更新坚持 Maxwell `0x8e4` (`CB_DATA`) `16–64 B` 增量内联推送（`direct_ubo = 0`），预热 C$/L2 并根除右半屏白闪。
- [ ] **B12**：绝不读取 Write-Combined (`CpuUncached`) 映射内存；动态大缓冲上传采用 64 B NEON 哨兵差异扫描，提交前必发 `dsb st`。

#### C. 帧图（Frame-Graph）、带宽与场景裁剪（10 项）
- [ ] **C01**：无独立 Alpha 需求的 HDR 渲染目标已从 `RGBA16_Float` 升级为 **`RG11B10_Float` + `HwCompression`**（2× ROP + 省半带宽）。
- [ ] **C02**：最终 LDR `RGB10A2_Unorm` 交换链已**关闭** `HwCompression` 并严禁无守卫 `DiscardColor(0)`（根除全屏纯白无 HUD 闪屏）。
- [ ] **C03**：Maxwell 硬件 `TiledCache (128×64)` 采用**按通道智能选择开启**（仅主 3D 彩色+深度与多笔 UI 开启；阴影与单 Quad 后处理关闭，0 无效冲刷）。
- [ ] **C04**：已审计并彻底切除帧图中的死深度解析（`-3.68 MB/帧`）、死速度缓冲及关闭态下的死辉光/死 FXAA 采样（省 `85–100+ MB/帧`）。
- [ ] **C05**：自动曝光亮度金字塔与车内小后视镜/静态环境反射已启用 **30 Hz 隔帧时间复用**（奇数帧零重绘零屏障）。
- [ ] **C06**：4 KiB 级帧末自动曝光读回使用独立 `CpuUncached | GpuUncached` 小块，消除帧中 `DkBarrier_Full` L2 冲刷。
- [ ] **C07**：次级反射/后视镜/光照通道独立应用 `secondary_lod_scale (2.5–4.0×)`，在保持主 720p 镜头锐利的同时大幅削减次级几何面数。
- [ ] **C08**：草丛、碎石与微小摆件已关闭无意义的实时阴影投射（省 40%+ 阴影面数），且绝不每帧在 CPU 动态重建静态阴影空间树。
- [ ] **C09**：远景小物体立体角剔除采用平方比 `r² < k · d²`（零 `sqrtf`）并设有 `≥22 m` 近景硬保护区，动态高速行驶零 Pop-in 闪烁。
- [ ] **C10**：单帧总 LPDDR4 读写流量在 60 FPS 目标下控制在 **`≤ 240–280 MB / 帧`** 安全红线内。

#### D. 统一内存（3.2 GiB）、显存池与包体瘦身（10 项）
- [ ] **D01**：已制定总和 **`≤ 3.10 GiB`** 的分池物理内存硬预算表，永久保留 **`≥ 96–128 MiB`** 安全护栏，且成品 NACP `0x3035 == 0`（省 96 MiB 录像预留）。
- [ ] **D02**：所有 GPU 资源由三池隔离 `Deko3dSlabPool`（`UploadRing` / `ShaderCodeHeap` / `ImageSlabPool`）子分配，运行期零逐对象 `dkMemBlockCreate`。
- [ ] **D03**：`UploadRing` 严格遵守**单帧切片内绝不回绕**原则（重负载帧走按帧槽绑定的 `4 MiB` 溢出链，过 Fence 后回收）。
- [ ] **D04**：动态纹理销毁全部走 `FreeImageDeferred(frame_slot)` 延迟回收，且空闲链表具备相邻跨度自动合并（零长期碎片）。
- [ ] **D05**：逐一核查全部线程栈大小（工作线程 `256 KiB – 1 MiB`），无桌面遗留 `16–64 MiB × N` 巨型空栈浪费。
- [ ] **D06**：所有 3D/2D 大贴图均采用硬件 `BC1..BC7` 或 `ASTC 4×4..8×8` 压缩驻留（拒绝未压缩 `RGBA8` 裸奔），且 `3D` 纹理与扁平图已设 `DkTileSize_OneGob`。
- [ ] **D07**：掌机 `max_tex_size` 剥离 Mip-0 具备三重合法性守卫（有 Mip 链、独立 Mip 页偏移、非 UI/HUD/LUT）。
- [ ] **D08**：跨平台分配对齐遵守 Switch 1 `svcMapMemory` `4 KiB` 对齐与次世代 `mimalloc <= 64 KiB` 对齐红线。
- [ ] **D09**：已用 `aarch64-none-elf-size -A` 审计 `.rela.dyn` 与 `.data` 大静态表，用系统共享 CJK 字体替代内置 30 MB TTF。
- [ ] **D10**：大型 RomFS / Multi-NSP 已在打包末尾接入 **HOS 12.0+ 原生 NCA LZ4 (`--level 9 --blocksize 65536`) + 跨文件块去重** 并经 `keptcheck`/`--verify` 校验。

#### E. SD 卡 I/O、流式加载与冷启动首帧（10 项）
- [ ] **E01**：主线程与渲染提交线程在游玩期 **100% 零同步磁盘读写、零同步解压**。
- [ ] **E02**：生产构建已关闭高频格式化日志；运行期日志走无阻塞环形队列 / 限流 `BootLogSink`（且严禁调 `fflush(NULL)`）。
- [ ] **E03**：高频 VFS `stat()` / `exists()` 已配备多级内存索引缓存（如 `1024/16384/8192` 槽或预生成 `vfs_index.bin`）。
- [ ] **E04**：超过 3,000 个的散碎小资源已归并为定长索引包（如 `ACRP`：不整包解压、松散 MOD 覆盖优先）。
- [ ] **E05**：`sdmc:` 上已禁用 SQLite 与无界运行期磁盘 Shader Cache（防 `EIO=1802` 与断电文件撕裂）。
- [ ] **E06**：存档写入采用合并节流（如 45-tick 合并）+ 后台线程先写临时文件校验再原子双 `rename` 切换。
- [ ] **E07**：大纹理/大地图解码采用分块/分带流式直推（解码临时堆峰值 `≤ 2–4 MiB`），且每帧上传字节设有平滑配额上限。
- [ ] **E08**：流送池设有硬字节上限与切图即时 LRU 驱逐，杜绝“先装新关再卸旧关”的双倍重叠 OOM。
- [ ] **E09**：冷启动首帧仅加载极轻量 Logo/鸣谢画面（`< 1.5–2.5 s` 点亮可见首帧），重型赛道/着色器预热后置到带进度条异步阶段。
- [ ] **E10**：干净新卡冷启与携带历史升级旧存档冷启两条路径均已完成实测。

#### F. 帧节奏、低延迟上采样、热管理与科学评测（8 项）
- [ ] **F01**：在途帧与交换链锁定为 **`kFramesInFlight = 2` + `kNumSwapchainBuffers = 4`**，拒绝 3 帧在途粘滞延迟与补帧假帧。
- [ ] **F02**：`dkQueuePresentImage` 前已接入微秒级零延迟呈现起搏器（`16.60 / 24.95 / 33.25 ms`），菜单不跑飞 120 FPS、30 FPS 档节奏均匀。
- [ ] **F03**：若启用 Maxwell FSR 1.0，采用纯 ROP 片元着色器实现（无 `UsageLoadStore`）、带 `[0, active_size-1]` `texelFetch` 活跃边界钳位且支持 `0%` 锐化 `EASU_DIRECT`。
- [ ] **F04**：3D 降分辨率渲染与 2D 视频 / 开场画面 / HUD 原生 `1280×720` 完全解耦，UI 字体锐利且无视口裁剪或底边拉丝。
- [ ] **F05**：官方 `apmSetPerformanceConfiguration`（掌机 `0x92220007` `460.8 MHz` / 底座 `0x00020004` `768 MHz`）已在启动、休眠唤醒与 HOME 切回焦点时可靠重下发，且无 `FastLoad` 残留。
- [ ] **F06**：内置零重启实时性能微 HUD 与热键调优菜单（`L+R+Minus`），预设切换不触发长耗时管线重编。
- [ ] **F07**：所有宣称有效的性能优化均经过 **A/A 负控 + 交错 ABBA/BAAB + 关闭剖析器纯跑 + 同机位截图核验**，无“砍掉有效画面换假高帧”。
- [ ] **F08**：连续 20–30 分钟机身热稳态长跑无降频崩溃、无句柄/显存缓慢泄漏，所有尚未在物理真机验证的改动均诚实标注 **`NOT_RUN_ON_DEVICE`**。


---

### 五、生产级工具模板：交错分桶 Tick 降频调度器（C++17）与 ABBA 科学跑分裁决脚本（Python 3）

#### 5.1 零突刺交错分桶 AI / 动画 / 音频距离降频调度器（`StaggeredTickScheduler`）

许多开发者做“隔 3 帧更新一次 AI”时写成 `if (frame % 3 == 0) UpdateAll200Agents();`，结果第 0 帧耗时 `22 ms` 掉帧、第 1–2 帧耗时 `9 ms` 空闲，制造严重锯齿帧时间！**必须按 `slot_id % interval == frame % interval` 均匀摊平到每一帧**，并精确补偿累计 `carried_dt`：

```cpp
#include <algorithm>
#include <cstdint>
#include <vector>

class StaggeredTickScheduler {
 public:
  void Resize(size_t max_entities) {
    carried_dt_.assign(max_entities, 0.0f);
  }

  // 根据距主相机平方距离 d2 自动决定更新分频（零 sqrtf！），并将负载均匀打散到连续帧：
  //   d2 <= 15m^2 (225)   -> interval = 1 (60 Hz 满速)
  //   d2 <= 45m^2 (2025)  -> interval = 2 (30 Hz，奇偶帧各跑 50% 实体)
  //   d2 >  45m^2         -> interval = 4 (15 Hz，每帧仅跑 25% 远景实体，地板 >=15 Hz！)
  bool ShouldTickEntity(uint32_t entity_id, float dist_sq, float frame_dt,
                        uint64_t frame_index, bool urgent_event,
                        float& out_effective_dt) noexcept {
    if (entity_id >= carried_dt_.size()) {
      out_effective_dt = frame_dt;
      return true;
    }
    // 掉帧保护：若当前单帧已跌破 ~35 FPS (frame_dt > 0.028s)，自动收缩最大分频保 >=15 Hz 逻辑下限
    uint32_t interval = (dist_sq <= 225.0f) ? 1u : ((dist_sq <= 2025.0f) ? 2u : 4u);
    const uint32_t max_safe_interval =
        (frame_dt > 0.0f) ? std::max<uint32_t>(1u, static_cast<uint32_t>((1.0f / 15.0f) / frame_dt + 0.1f)) : 1u;
    interval = std::min(interval, max_safe_interval);

    carried_dt_[entity_id] += frame_dt;
    if (urgent_event || interval <= 1u || ((entity_id % interval) == (frame_index % interval))) {
      out_effective_dt = carried_dt_[entity_id];
      carried_dt_[entity_id] = 0.0f;
      return true;
    }
    out_effective_dt = 0.0f;
    return false;
  }

 private:
  std::vector<float> carried_dt_;
};
```

---

#### 5.2 标准 A/A 负控 + 交错 ABBA 帧时间统计与显著性自动裁决脚本（`judge_abba_perf.py`）

将实机导出的四轮帧时间日志（`A1.csv`, `B1.csv`, `B2.csv`, `A2.csv`，每行一个毫秒浮点数 `frame_ms`）喂给此脚本，自动剔除首尾预热帧，输出 **平均 FPS、中位帧耗时、P95、P99、1% Low FPS、0.1% Low FPS、A/A 温度漂移噪声底线**，并给出 **`KEEP（显著正收益）` / `DROP_NOISE（落入噪声带，拒合入防代码腐化）` / `REGRESSION（负优化回退）`** 硬裁决：

```python
#!/usr/bin/env python3
"""Scientific A/A + ABBA Switch Frame-Time Benchmark Judge."""
import math
import statistics
import sys
from pathlib import Path
from typing import List, Dict

def load_frame_ms(path: Path, warmup_drop: int = 120, tail_drop: int = 30) -> List[float]:
    vals = []
    for raw in path.read_text(encoding="utf-8", errors="ignore").splitlines():
        s = raw.strip().split(",")[0].strip()
        try:
            v = float(s)
            if 0.5 <= v <= 2000.0:
                vals.append(v)
        except ValueError:
            continue
    if len(vals) > warmup_drop + tail_drop + 60:
        vals = vals[warmup_drop : len(vals) - tail_drop]
    if not vals:
        raise RuntimeError(f"No valid frame_ms samples in {path}")
    return vals

def summarize(samples: List[float]) -> Dict[str, float]:
    s = sorted(samples)
    n = len(s)
    mean_ms = statistics.fmean(s)
    p50 = s[n // 2]
    p95 = s[min(n - 1, int(n * 0.95))]
    p99 = s[min(n - 1, int(n * 0.99))]
    worst_1pct = s[max(0, int(n * 0.99)) :]
    worst_01pct = s[max(0, int(n * 0.999)) :]
    low_1_fps = 1000.0 / statistics.fmean(worst_1pct)
    low_01_fps = 1000.0 / statistics.fmean(worst_01pct)
    hitches_35ms = sum(1 for x in s if x >= 35.0)
    return {
        "frames": float(n),
        "avg_fps": 1000.0 / mean_ms,
        "mean_ms": mean_ms,
        "p50_ms": p50,
        "p95_ms": p95,
        "p99_ms": p99,
        "1pct_low_fps": low_1_fps,
        "01pct_low_fps": low_01_fps,
        "hitches_35ms": float(hitches_35ms),
    }

def judge_abba(a1_p: Path, b1_p: Path, b2_p: Path, a2_p: Path) -> int:
    a1, b1, b2, a2 = map(load_frame_ms, (a1_p, b1_p, b2_p, a2_p))
    sa1, sb1, sb2, sa2 = map(summarize, (a1, b1, b2, a2))
    sa_all = summarize(a1 + a2)
    sb_all = summarize(b1 + b2)

    # A/A thermal & run-to-run drift baseline
    aa_drift_pct = abs(sa2["mean_ms"] - sa1["mean_ms"]) / sa_all["mean_ms"] * 100.0
    bb_drift_pct = abs(sb2["mean_ms"] - sb1["mean_ms"]) / sb_all["mean_ms"] * 100.0
    noise_floor_pct = max(aa_drift_pct, bb_drift_pct, 1.0)

    delta_ms = sb_all["mean_ms"] - sa_all["mean_ms"]
    gain_pct = -delta_ms / sa_all["mean_ms"] * 100.0
    p99_delta_ms = sb_all["p99_ms"] - sa_all["p99_ms"]

    print("=== Interleaved ABBA Switch Frame-Time Report ===")
    for tag, st in [("A1 (Base)", sa1), ("B1 (Cand)", sb1), ("B2 (Cand)", sb2), ("A2 (Base)", sa2),
                    ("A_POOL   ", sa_all), ("B_POOL   ", sb_all)]:
        print(f"  {tag}: avg={st['avg_fps']:5.2f} FPS ({st['mean_ms']:6.2f} ms) | "
              f"P50={st['p50_ms']:5.2f} P95={st['p95_ms']:5.2f} P99={st['p99_ms']:6.2f} ms | "
              f"1%Low={st['1pct_low_fps']:5.2f} FPS | >=35ms={int(st['hitches_35ms'])}")

    print(f"\nNoise Floor (max A/A, B/B drift): {noise_floor_pct:.2f}% (2x gate = {2.0 * noise_floor_pct:.2f}%)")
    print(f"Net Mean Delta: {delta_ms:+.3f} ms ({gain_pct:+.2f}%), P99 Delta: {p99_delta_ms:+.3f} ms")

    if gain_pct >= 2.0 * noise_floor_pct and p99_delta_ms <= 0.5:
        print("VERDICT: KEEP (Statistically significant speedup above 2x thermal noise floor!)")
    elif gain_pct <= -noise_floor_pct or p99_delta_ms >= 1.5:
        print("VERDICT: REGRESSION (Revert immediately and record in Chapter 13 anti-pattern ledger!)")
    else:
        print("VERDICT: DROP_NOISE (Within 2x noise band — do not add code complexity for unverified micro-tweaks!)")
    return 0

if __name__ == "__main__":
    if len(sys.argv) != 5:
        print("Usage: python judge_abba_perf.py A1.csv B1.csv B2.csv A2.csv")
        raise SystemExit(2)
    raise SystemExit(judge_abba(*(Path(x) for x in sys.argv[1:5])))
```
