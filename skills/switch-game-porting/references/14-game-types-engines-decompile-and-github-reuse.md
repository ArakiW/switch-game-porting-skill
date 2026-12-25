# 游戏/软件类型移植蓝图、平台与引擎反编译指南、GitHub 上游直接复用全景与许可防火墙

本手册正面回答移植新项目开工前最关键的四个问题：
1. **不同类型**的游戏或软件（拟真赛车、开放世界、2D MMORPG、经典 FPS、街机 Linux 3D、手游 Android ARM64、流媒体弹幕应用、主机静态重编译）搬到 Switch 该如何设计架构与最小垂直切片？
2. 面对**不同源平台与游戏引擎**（Xbox 360 PPC XEX / Windows x86 PE / Windows x64 / Android ARM64 `.so` / Linux i386 / PS2 MIPS / GoldSrc / 2005 老式 2D MMORPG），该如何反编译、逆向格式、静态重编译或动态翻译？
3. 本工作区在实战中**到底借鉴和直接落用了哪些 GitHub 开源仓库、具体哪个 commit、哪段逻辑解决哪个痛点**？
4. 如何建立**开源许可证防火墙与清洁室工程纪律**，既站在巨人肩膀上又不踩 GPL 传染、反作弊绕过与版权雷区？

---

## 一、8 大游戏与软件类型的 Switch 移植设计蓝图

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

## 二、源平台 × 游戏引擎：反编译 / 静态重编译 / 逆向工程实战指南

拿到一个新游戏目录后，**第一动作永远是只读鉴定（不启动、不连网、不修改）**：识别 CPU 架构、可执行格式、引擎指纹、依赖 DLL/SO、资源封包头尾与 SHA-256。严禁凭文件名或第三方仓库名做任何假设。

### 2.1 路线选型决策树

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

### 2.2 八大源平台 × 引擎逆向与重编译实操表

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

## 三、GitHub 上游项目与直接落地方案全景表

本节精确列出 各移植工作区 各项目在文档/源码中**实际核验、借鉴或直接采用**的 GitHub 开源仓库，以及**它们解决了什么问题、我们直接用上了什么、我们自己又做了哪些改造**。

### 3.1 `RealRacing3-switch` 直接借鉴的上游仓库

| GitHub 仓库 | 许可 | 从上游直接借鉴/采用的具体方案 | 本项目适配与改造 |
| --- | --- | --- | --- |
| **`https://github.com/EapRules/realracing3-native-arm`**（v2.7.0 ROW） | GPL-3.0 | **9 大核心解决方案**：① Fake JVM (`jni/class_registry.cpp`、`jni/classes/*.cpp`)；② **Cloudcell 离线兼容层**（`get_network_connectivity()=0`、`post()` 触发 `errorCallback`、异步回调队列——**直接解决主菜单卡死！**）；③ **`AssetDownloadService::SkipAssetImpl` Hook**（跳过缺失的其他 GPU 纹理变体——**直接解决 "No WiFi" 下载冻结！**）；④ **`profile.dat` 控制方案发现**（124 B 裸结构，offset `20=7` `Wheel_Manual`、offset `24=0`——**唯一同时支持摇杆转向+手动油门！**）；⑤ **`FMODAudioDevice` 音频泵**（`fmodGetInfo`/`fmodProcess`——**直接解决静音！**）；⑥ **Bionic 符号表与 atomic 反转约定**（`__atomic_cmpxchg` 返回 `0=SUCCESS`！）；⑦ **`SaveManager::CreateTempFileWithSaveGame` 补丁**（修复无点文件名 `rfind→npos→substr out_of_range` 崩溃）；⑧ ARM64 两步 trampoline hook；⑨ GL Vendor Stubs（防 NULL 跳转） | **严格许可隔离**：`reference/realracing3-native-arm/` **不参与编译**；在 `native-switch/source/eap_port/` 下重新声明适配接口对接自有符号解析器与日志，维持主工程 MIT 许可 |
| **`https://github.com/nothings/stb`** | MIT / PD | `stb_truetype.h`（中文字体栅格化） | 直接纳入 RomFS/源码并附许可 |
| **`https://github.com/lieff/minimp3`**（`03b957e6`） | CC0 1.0 | 单头文件 MP3 解码（未修改） | 直接使用并保留上游 `LICENSE` |
| **`https://github.com/switchbrew/libnx`** | ISC | Horizon OS 底层系统调用/输入/音频/显示 | 全项目统一底座 |

### 3.2 `FH1_SWITCH`、`DIRT2`、`AC-SWITCH` 直接借鉴的上游仓库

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

### 3.3 `WANGAN_SWITCH_STARTER`、`ani-switch`、`LaTale-Switch`、`dust2-switch` 借鉴清单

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

## 四、开源许可证防火墙与清洁室工程纪律

把 GitHub 方案真正用进生产项目而不惹麻烦，必须严守 **5 条防火墙铁律**：

1. **进程级 GPL 隔离（参考 `AC-SWITCH` `acs-acd-unpack.exe`）**：当必须调用 GPL-2.0/3.0 工具（如 `data.acd` 解包器）时，将其编译为**独立可执行文件通过子进程调用**，绝不静态或动态链接进 MIT/宽松许可的 C++ 核心库，并随包附带 `acd-helper-source/` 对应源码与构建说明。
2. **接口重声明隔离（参考 `RR3` `eap_port/`）**：将参考仓库放在不参与构建的 `reference/` 目录（明确不在 `Makefile` 的 `SOURCES` 中）；适配器头文件自行重新声明，绝不整文件拷贝。
3. **公开格式规范学习 vs 清洁室独立实现（尊重第三方资产保护边界）**：仅参考公开容器结构与字段语义并在 `NOTICE.md` 致谢，解析/转换代码 100% 独立编写；对带有第三方作者加密/保护信封的 MOD 资产统一执行只读探测并 Fail-Closed 跳过。
4. **双模式清洁打包（`-CleanLoader` / 源码审阅版）**：仓库与开源审阅包绝不提交任何原游戏二进制、贴图、音频、固件或密钥（`.gitignore` 强制屏蔽）；发布版保留不含原版数据的 `-CleanLoader` 模式。
5. **全量第三方面单可审计**：每个可交付仓库根目录必须维护 `THIRD_PARTY_NOTICES.md` / `NOTICE.md` / `THIRD_PARTY_LICENSES.md`，记录 **组件名、上游 URL、固定 commit SHA、SHA-256、许可证文本与本地是否修改**。


---

## 补充专题：新项目立项首日“30 分钟技术摸底”操作剧本

无论是接到一款老 PC 赛车、一款 2005 年的 2D 网游、一款 Android 3D 手游、还是一台街机基板上的 Linux 程序，**在写第一行移植代码之前，先用 30 分钟按这份剧本完成摸底**，能帮你避开 90% 的战略级选错路风险。

### 一、立项首日 7 项必答勘测表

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

### 二、不同游戏类型“从零到首帧”的推荐里程碑顺序

- **拟真/竞速 3D 原生重写（如 `AC-SWITCH`）**：格式探针与最小车/赛道烘焙 → 共享 GPU Arena → 333 Hz 固定步核心闭环 → 音频与手柄随速转向 → `ACRP` 与 `GenerationStore` 存档 → 渲染与碰撞分层优化 → 转换器与增量发包。
- **静态重编译 3D（如 `DIRT2` / `FH1_SWITCH`）**：Host Lifter 跑通与最小单测试 → 客体内存映射（`SVC 0x73/74/77`）与基础图形 stub → 进标题/菜单 → 首条赛道闭环 → Smart-TSO + Pure SSA + 原生 Hooks → 实机剖析与 Maxwell 着色器优化 → 预设矩阵与 FAT32 分包。
- **Android ARM64 `.so` 重托管（如 `RealRacing3-switch`）**：ELF 动态加载与符号表统计 → Bionic↔Newlib 最小原子/pthread 补齐 → Fake JVM 与离线 Cloudcell/跳过缺失资产 → FMOD 音频泵与 `profile.dat` 操控解锁 → 着色器注入与 3 级 `stat` 缓存 → 日志静默与 Pinned 启动加速 → `-CleanLoader` 干净打包。
- **2D MMORPG / 经典客户端重制（如 `LaTale-Switch`）**：独立格式探针交叉验证（`SPF`/`LDT`/`TBL`）→ 单张地图与角色帧渲染 → NEON Block-Linear 720p 显示输出 → 地图流送与 `64 MB` 驻留硬上限 → 对话预排版与 45-tick 异步存档 → 完整离线玩法闭环。
- **街机 Linux i386 动态翻译（如 `WANGAN_SWITCH_STARTER`）**：只读 ELF32 鉴定与 JVS Fuzz → 自研加载器/TLS 与 Box64 Arena 启动 → `59.94 Hz` 时钟与自适应跳帧 → Cg→GLSL→DKSH 去重 → 内存预算分离（防 `ENOMEM`）→ 1+4 DLC 5×NSP 打包。
- **流媒体/工具类软件（如 `ani-switch`）**：`borealis` UI 骨架与系统共享 CJK 字体 → `cpr`/`curl`/`mbedtls` 网络与 OAuth/签名 → `libmpv` 硬解与 3 错降级 4 线程 NEON → `24 MiB / 6 MiB` HLS 缓冲与弹幕时钟平滑 → 异步封面池与 JSON 轻量持久化。


---

## 补充专题：核心 GitHub 上游参考模块深度拆解（可直接对照落地）

上一节给出了仓库全景索引，这里进一步把 **最常被新 Switch 移植项目复用的 5 个 GitHub 上游机制** 拆解到文件名、函数名与协议级别，让你拿来就能直接动手复刻或借鉴。

### 一、Android 手游重托管：`EapRules/realracing3-native-arm` 9 大模块落地细则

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

### 二、Xbox 360 / 街机 / 弹幕客户端的三大直接复用机制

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

### 三、如何正确评估并引用一个新的 GitHub 移植参考仓库？（6 步审计法）

下次想从 GitHub 借鉴别人的 Switch 移植经验时，按顺序执行这 6 步（以 `AC-SWITCH` 审计 `StevensND/nfsmw-nx` 和 `LaTale-Switch` 审计 `zdg-kinlon/LaTaleClient` 为范本）：
1. **锁死具体 commit SHA**：绝不写“参考了某仓库最新代码”，因为上游随时可能重构或删库；固定 commit 并记录审阅日期。
2. **先验架构是否真匹配**：`nfsmw-nx` 用 ReXGlue 把 Xbox 360 PPC `default.xex` 转成 AArch64，它的方法论（测量/帧槽/持久任务队列/未剥离 ELF+PGO）能借，但**绝对不能把它的 PPC 转换器套用到 Windows x64 `acs.exe` 上**！
3. **核查真实目录清单防“名字骗人”**：至少实际读取根目录文件列表与 `CMakeLists.txt` / `README` / 关键头文件，排除空仓、伪服务端与仅含反作弊源码片段的陷阱仓库。
4. **逐文件核查许可证与商业组件**：注意混合许可证仓库（如 `nfsmw-nx` 应用 GPL-3.0 + SDK BSD-3-Clause + Mesa MIT；`Autorun` 多许可证混存），**严禁把整棵树当成单一许可证**；遇到闭源商业音频 DLL 或商业反作弊模块立刻标红禁止引入。
5. **区分“直接复制”“协议重写”与“方法论借鉴”**：在 `NOTICE.md` / `THIRD_PARTY_NOTICES.md` / `THIRD_PARTY_LICENSES.md` 中清晰归类，保留原始版权声明与修改边界。
6. **必须在本项目同场景独立重测**：别人的帧率、时间戳比例、驱动分配成本（如 NVK vs `deko3d`）和内存数字只属于**别人的游戏与平台**，绝不能直接当成本项目的性能承诺！
