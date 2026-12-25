# 新项目选型与瓶颈对症下药决策总手册（完整教程篇）

前 16 章已经把全部技术细节、底层 Bug、优化数据、GitHub 复用和实操脚本沉淀齐备。本章把整套知识库浓缩成一份**“拿到新项目直接照着选方案、遇到瓶颈直接对症开处方”的实战教程**：
- 第一节给出 **10 类项目画像 → 一站式全栈技术选型推荐总表**；
- 第二节按 **6 大硬件瓶颈侧重（CPU 密集、GPU 着色器/填充密集、内存带宽与频率敏感、RAM/VRAM 容量紧缺、SD I/O 与流送密集、物理与固定时钟实时密集）** 分别给出精准处方、优化顺序、APM/频率建议与禁忌；
- 第三节给出 **着色器预编译方案 4 选 1 决策树** 与 **图形后端 5 选 1 决策树**；
- 第四节给出 **从零立项到稳定 60 FPS 的五阶段教程路线图** 与 **6 问开工处方模板**。

---

## 一、什么样的项目推荐用什么样的全栈方案？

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

## 二、六大硬件瓶颈侧重：推荐方案、调优顺序与时钟策略

同一个 Switch，不同游戏压爆的硬件子系统完全不同。**选错主攻方向是最常见的无效劳动**（例如 CPU-bound 时狂降分辨率得 **0 FPS 提升**，内存带宽卡死时去扣几条 CPU 微指令毫无感觉）。下面按 6 种侧重逐一开出完整处方：

### 2.1 侧重 A：CPU 密集型游戏（模拟、AI、静态重编译、动态翻译、多单位逻辑）
- **识别信号**：把分辨率从 `544p → 360p` 或 `720p → 540p` **帧率几乎 0 变化**，GPU 占用仅 **30%–45%**，某颗 A57 核心长期跑满 90%+（对标：`DIRT2` Switch 1、早中期 `AC-SWITCH` 碰撞尖峰、`WANGAN` DynaRec）。
- **推荐方案**：
  - **后端首选 `deko3d`**：大幅砍掉 GL/EGL 驱动翻译层的 CPU 提交开销（别在 CPU 已经快爆炸的机器上再叠一层厚重 Mesa 驱动！）。
  - **代码生成与翻译**：静态重编译必须上 **Smart-TSO（−95% `dmb`）+ Pure SSA `XmmVal`（消栈溢出）+ 冷路径外联 `RECOMP_MEM_COLD`（保 32 KiB L1 I-cache）+ 原生 AArch64 Hooks（CRT/数学/锁/COM `[proxy+8]` 直存）+ 仅对 Top-N 最热分块开 ThinLTO**；动态翻译必须上 **固定 `arena[0]` + 2 槽多态 IC（第 3 目标 `NOP`）+ O(1) `dynmap`（`2.37×`）**。
  - **线程与睡眠策略**：严守 **3 颗应用核**现实！优先单线程直解直录（`FH1` Pass 31 `gpu_record_thread=0`），工作线程优先级钳制在 `[0x1E..0x36]`，消灭 `SleepEx(0)` 空转自旋（改 `20–200 µs` 休眠），把轮询 `WaitMultiple` 改为事件驱动，并将音频逻辑降频下限放宽到 **`≥15 Hz + carried dt`**。
- **时钟 / APM 侧重**：CPU 频率（`1020 → 1224 / 1581 / 1785 MHz`）收益最直接；**严禁渲染期残留 `FastLoad`**。
- **绝对禁忌**：盲目降分辨率、只换 Clang 却保留严格 TSO、全内联访存慢路径炸 I-cache、桌面 5-worker/4-sim-worker 多线程照搬、无脑全量 ThinLTO。

### 2.2 侧重 B：GPU 着色器与像素填充密集型游戏（重 3D、重后处理、多层透明/阴影）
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

### 2.3 侧重 C：内存带宽与 EMC 频率敏感型游戏（大缓冲上传、全屏多重后处理、高分辨率贴图/软光栅）
- **识别信号**：提一点 GPU 核频收益很小，但 **拉高 LPDDR4 EMC 频率（`1331 → 1600 MHz`）帧率明显飙升**；剖析显示大量时间花在 `memcpy`、全屏 RT 往返、MSAA resolve、WC 映射或高分辨率纹理采样（对标：`FH1_SWITCH`、`AC-SWITCH`、`DIRT2` 动态 VB、`LaTale-Switch` 720p 软绘）。
- **推荐方案（核心思想：少写、少读、压缩位宽、保持局部性）**：
  - **渲染目标瘦身**：`RGBA16_Float` → **`RG11B10_Float`（带宽减半 + 2× ROP 吞吐！）**；直出 720p Swapchain 做 Tonemap，消除多余全屏中间 RT 读写。
  - **动态缓冲与常量流治理**：绝对禁止读取 Write-Combined 内存；使用 **`DIRT2 shadow_write.h` 64 B NEON Quiet-NaN 哨兵差异上传（−92.2% WC 拷贝！）**；D3D9 用 4 KiB 页跟踪延迟 VB 刷新；命令流 `WriteUboSlice` 从 `768 B → 16–64 B` + 解码器寄存器去重（消 **~84%** 无效 float 常量上传）；**`deko3d_direct_ubo` 保持 `0`**（内联 `0x8e4` 预热 C$/L2 更省带宽也无白闪！）。
  - **贴图与着色器省带宽**：`WANGAN` 式 **`.dksh` 字节级去重（−27.5% VRAM & 更少缓存逐出）**；掌机在三重 Mip-0 保护下启用 `max_tex_size=512`；`h_blk <= 8` 强设 `OneGob`；保留 `16× AF`（对带宽代价极小而路面观感质变）。
  - **软光栅/2D 直出**：必须采用 `LaTale-Switch` `framebuffer_layout.cpp` 的 **`vld1q_u8_x4` 一次吞 64 B + 固定偏移诱导 `STP` + 双线程分带 + 脏列局部重排**。
- **时钟 / APM 侧重**：**EMC（内存频率）是生命线！** 在掌机功耗允许范围内优先拉稳内存带宽，远比盲目把 CPU 超到极限有效。

### 2.4 侧重 D：内存容量（RAM / VRAM）紧缺型游戏（大开放世界、大贴图集、多模块街机）
- **识别信号**：能进菜单但进大图闪退、报 `ENOMEM`、`2048/3710` 建块崩溃、或 `NRO` normal 而 `NSP` 紫屏重启（对标：`AC-SWITCH` `DATA-01`/`BOOT-01`、`WANGAN` 19 次 `ENOMEM`、`LaTale` room 920、`ac-android` `526 MB`）。
- **推荐方案**：
  - **先写硬预算表（总和 ≤ `3.1 GiB`，留 ≥ `96 MiB` 余量）**，严格分池隔离（`WANGAN` v7 模式：`ENOMEM 19 → 0`）；
  - **共享 Arena 取代逐对象 `DkMemBlock`**（`ImmutableMeshArena` + `TextureArenaSpans` + `CodeAliasSlabPool`）；
  - **砍无意义静态占用**：**检查线程栈**（`DIRT2` 直接回收 **`−430 MiB`**！）、`NACP 0x3035 = 0`（不白丢录像 96 MiB！）、**系统共享 CJK 字体**（省 `16–32 MB` RomFS）、外部化 `PPCFuncMappings` 大重定位表（`FH1` 可省 `14–16 MB` NRO）、切图立即驱逐（`LaTale` `64 MB` 上限 + `32×32` 流送峰值 `1.11 MiB`）；
  - **按“解压后”而非“磁盘大小”估算显存**；警惕 Switch 2 `mimalloc` **`>64 KiB` 对齐旁路返回 `nullptr`**！

### 2.5 侧重 E：SD 卡 I/O 与资产流送密集型游戏（数千小文件、频繁 `stat`、长启动黑屏）
- **识别信号**：拷卡极慢、模拟器秒进实机卡 1–2 分钟、跑图途中突然猛停 100–200 ms（对标：`AC-SWITCH` `17,664` 小文件、`RR3` `44,386` 行日志与 `120 s` 启动、`DIRT2` 磁盘 shader cache 卡死）。
- **推荐方案**：
  - **>3,000 个小文件立即打成定长索引归档**（`ACRP` 模式：单条 ≤64 KiB、不整包解压、松散覆盖优先）；
  - **为 VFS `stat()` 加多级内存缓存**（`RR3` `1024/16384/8192`）；
  - **日志与存档全面异步化/静默化**（异步日志 `27.1→0.013 ms`、关生产日志 `41.87→7.14 ms`、45-tick 合并刷盘 + 异步存档 `53.1→0.007 ms`）；
  - **Switch 1 禁无界磁盘 shader cache**（改离线 `.dkpk` 或只读内存预热 `D2SP`）；
  - **轻量鸣谢先行**，把大文件扫描/哈希放进可取消的异步加载画面，分别计时 5 个启动节点。

### 2.6 侧重 F：物理 / 低延迟 / 固定时钟实时密集型游戏（拟真赛车、格斗、音游、街机）
- **识别信号**：掉帧时变成慢动作、加速异常、或出现 `240 ms` 物理追赶死亡螺旋（对标：`AC-SWITCH` `333 Hz`、`WANGAN` `59.94 Hz`）。
- **推荐方案**：
  - **固定步长与渲染解耦**，严禁渲染帧率决定物理步长；
  - 街机类上 **`GraphicsManager+0x39` 式自适应跳帧**（补偿 `50 µs` 时钟偏斜保 `59.94 Hz` 逻辑）；
  - 拟真类上 **10 层碰撞加速 + NPC 异步预取（`−98.5%`）+ `48 ms` 实时帧物理让步**；
  - 输入层加 **零物理步挂起保留 + 单次消费 + 双键互斥释放屏障**；
  - 任何物理改动必须走 **同入口状态同输入带 A/B 对照**，严禁为了帧率暗改 IEEE-754 精度。

---

## 三、两大高频技术选型决策树（收藏即用）

### 3.1 着色器预编译方案 4 选 1 决策树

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

### 3.2 图形后端 5 选 1 决策树

1. **纯 2D 精灵/UI、每帧软绘**：优先 **`block-linear-720p` NEON 软光栅直出**（稳 60 FPS、零 GPU 驱动踩坑）。
2. **想要极致 Switch 1 帧率且能控着色器**：首选 **`deko3d`**（必带第 4 章 3 个 `--wrap` 修复与 Pass 32 白闪护栏）。
3. **Android GLES / 开源 GL 引擎快速点亮**：选 **Mesa/EGL**（记得防 surfaceless 与 `GL_RENDERER` 身份坑）。
4. **PC DX11 重度依赖现代语义**：选 **DXVK → NVK**（必关磁盘 cache、必做 `objcopy` 26 符号重命名、必配 `shadow_write.h`）。
5. **Switch 2 专版构建**：直接上 **次世代原生 Vulkan 后端**，并单独打包与测试。

---

## 四、从零到 60 FPS 的五阶段教程路线图

不要试图第一周就把画质、MOD、60 FPS、NSP 全做完！按这 5 个关卡推进，**每关不过验收绝不跳关**：

1. **Stage 1（立项鉴定与最小点亮）**：只读扫 SHA-256 / 架构 / 依赖 / 文件数 / 解码后内存 → 查 GitHub 上游与许可防火墙 → 选定路线与着色器方案 → 在模拟器亮出首帧与第一行 `BUILD_ID` 日志。
2. **Stage 2（实机最小垂直切片）**：打通 `NPDM`/`NACP 0x3035=0`/`elf2nso`/加密回读 → 实机 HOME 启动 → 菜单 → 1 关/1 车可操控 → 连续音频 → 手柄/触控 → 12 代原子存档 → 正常退出不报错 → 重进读档。
3. **Stage 3（先定瓶颈，再做“无损大刀”）**：用暂停画面对比 + `544p vs 360p` + 4 层剖析器锁定瓶颈属 CPU / GPU / 带宽 / 内存 / IO 哪一类 → **优先砍 100% 确定的无损大头**（Smart-TSO、SSA、零速度后处理跳过、`PS_EarlyZ`、关日志、异步存档、`ACRP`、共享 Arena）。
4. **Stage 4（画质—帧率预设标定与闪屏清零）**：跑 ABBA/BAAB 与 A/A 负控 → 标定 3–4 档预设（掌机/平衡/性能/底座，明确标注实测频率）→ 补齐休眠恢复 APM 重下发 → 实机长跑消除白闪/卡顿/OOM。
5. **Stage 5（工程化交付、NCA LZ4 瘦身与 MOD 生态）**：补齐 FAT32 `<3.80–3.85 GiB` Multi-NSP 并接入 **HOS 12.0+ 原生 NCA LZ4 压缩层（`hacBrewPackLZ` / `hbptool --separatedlc --level 9` + `keptcheck` 回读，注意实机 `HOS >= 12.0.0` 且为 Eden v0.2.1 保留非压缩测试路径）** 或增量 SD 根目录更新包、双线 `-CleanLoader`/源码审阅打包、若支持 MOD 则配独立只读转换器与机内 ≥1 MiB 栈原子导入器 → 保留完整 `SHA256SUMS.txt` 与失败/未测记录（如 `NOT_RUN_ON_DEVICE`）。

---

## 五、新项目“6 问开工处方模板”（立项时复制填写）

1. **源平台 / CPU / 引擎 / 主 EXE SHA-256**：`________` → 对应主路线（第 1 节表）：`________`
2. **主瓶颈预判**（CPU / GPU / 内存带宽 / RAM 容量 / SD IO / 固定物理）：`________` → 第一优先动刀（第 2 节）：`________`
3. **图形后端与着色器预编译方案**（方案 1/2/3/4A/4B）：`________`（是否已禁用 Switch 1 磁盘 shader cache？`是`）
4. **包体、NCA LZ4 与小文件规模**：原始总体积 `____ GiB` → 是否启用 **HOS 12.0+ NCA LZ4 (`hbptool`/`hacBrewPackLZ` Level 9 + 64K/16K 去重)** 压入 `____ × <3.80 GiB` FAT32 Multi-NSP？（校验是否已换用 `keptcheck`/`--verify` 而非 `hactool`？`是`；是否需为 Eden v0.2.1 保留未压缩包？`____`）；小文件数 `____`（是否 >3,000 需 `ACRP`？）；解码后 GPU 峰值估算 `____ MiB`（是否保留 ≥96 MiB 安全余量？）
5. **可复用 GitHub 上游与许可隔离策略**：直接借用 `________`；放 `reference/` 不编译 `________`；独立 GPL 子进程 `________`；清洁室重写 `________`
6. **最小垂直切片验收目标与诚实边界**：`BUILD_ID` + `NACP 0x3035==0` + 实机 HOME 启动 + `____` 核心场景 + 音频 + 存档 + 正常退出 + ABBA 基准场景 `________`
