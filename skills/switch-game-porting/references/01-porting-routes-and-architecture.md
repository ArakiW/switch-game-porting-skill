# 01 · 六大 Switch 移植路线与架构深度剖析

本文完整阐述 各移植工作区 全部已落地项目所采用的六大 Nintendo Switch 移植路线、模块分层原则、生命周期契约、二进制加载与重定位机制、运行时 Hook 模式、静态重编译与动态翻译关键细节，以及 Android / PS Vita / 3DS 等跨平台参考工程留下的通用规律。

---

## 路线总览对比表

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

## 路线 1：洁净室原生引擎重写 + 离线资产管线

适用场景：闭源老游戏没有可用源码，同时原程序强绑定 x86-64 / 闭源反作弊保护模块 / 老旧专有中间件（如 Miles `mss32.dll`、旧版 D3D9、FMOD），无法简单静态重编译或重托管，但资产格式可通过洁净室分析解析。该路线前期开发量最大，但**运行效率、内存控制、MOD 生态和长期维护性最好**。

### 1.1 `AC-SWITCH`（3D 拟真赛车模拟原生 C++17 引擎）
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

### 1.2 `LaTale-Switch`（2D MMORPG 洁净室三层确定性架构，`Ver. 1.24.0`）
`LaTale-Switch` 展示了一个极其严谨的洁净室工程范本，把“确定性逻辑”“可移植运行时”“平台适配”用**静态依赖门禁**彻底锁死：
1. **`lt_worldcore`（纯确定性玩法核心，C++17）**：严禁出现任何文件 I/O、墙钟读取、线程、socket 或平台头文件。该约束不是靠口头约定，而是由 `tools/check_core_dependencies/check.py` 扫描 `compile_commands.json` 静态强制检查，49 个翻译单元 / 108 个文件持续保持 **0 违规**。
   - **收益**：可以直接在 PC 宿主跑无头确定性回放工具 `lt_worldcore_runner`，并用 `tools/compare_worldcore_runs/compare.py` 逐 tick、逐事件 ID、逐 actor/target/value/tag 做精确比对（浮点坐标容差显式锁为 `1e-3`），并配备 seed 偏移和 tick 偏移的反证负控测试，确保重放不是假绿。
2. **`lt_core`（可移植运行时）**：集中放置 `src/core/log.cpp`、`src/platform/{file_system,frame_timing}.cpp`、`src/save/`、`src/persistence/`（多代存储、协调器、故障注入、恢复、迁移链）、`src/client/`（`AppShell`, `GameSession`, `GameplayPresenter`, `AutoSavePolicy`, `StartupFlow`, `TouchControls`, `ActionRouter`, `ScreenNavigator`）、`src/render/`（`DrawList`, `Canvas`, `CompactRaster`, `Viewport`, `TtfFont`）、`src/assets/`（自研零依赖 `inflate` + `png`、内嵌启动图 `splash_logo.png`）与 `src/audio/`（`Mixer`, `AudioDirector`, `SoundEffects`, `Mp3Stream`）。
3. **`src/platform/switch/`（最薄平台壳）**：仅保留 `main_switch.cpp`、`bgm_output.cpp`、`net_transport_switch.cpp`（LDN + BSD UDP）、`screen_surface.cpp`、`vibration_output.cpp`、`controller_state.cpp`、`applet_events.cpp`、`framebuffer_layout.cpp`、`local_content.cpp` 等极薄接口。
- **法律洁净室边界**（`docs/SOURCE_REVIEW.md`）：严禁复制或链接含有商业反作弊绕过代码与闭源音频二进制的上游泄露/非标客户端仓（如 `zdg-kinlon/LaTaleClient`，强依赖 VS2005/x86/D3D9/Miles `mss32.dll`/MSXML4）；公开格式分析工具（`mago960806/latale-tools`、GPL-3.0 的 `winterver/LaTale_SPF_Viewer`）只用于交叉验证文件格式规格并全部独立重写。
- **内容指纹跨波次稳定**：锁定 `resource_id=78cee1b095d56610712cacf991e2dfcda066279d1f6e259e2f19936a4d846e30`，使 Wave 1–24 每次增量更新（如 20.32 MB / 74 文件）都无需玩家重新拷贝 7.04 GB 全量资源（42,969 文件），且完美兼容 v1–v20 历史存档。

---

## 路线 2：开源引擎 / 原生应用移植

适用场景：目标项目或同类开源引擎已经支持 Linux / SDL2 / OpenGL / GLFW 等跨平台层，只需要补齐 Horizon OS 平台契约。

### 2.1 `dust2-switch`（Xash3D-Switch / Xash3D-FWGS）
- **最大障碍：Horizon OS 自制环境没有标准 POSIX `dlopen`/`dlsym`**。GoldSrc / Xash3D 引擎原本在运行时动态加载 `client.so`、`server.so` 和 `mainui.so`。
- **静态符号注册表解决方案**（`engine/platform/switch/dll_switch.c` + `Makefile.switch`）：
  - 在 `Makefile.switch` 开启 `-D__SWITCH__ -DSINGLE_BINARY -DXASH_NO_ASYNC_NS_RESOLVE -DXASH_INTERNAL_GAMELIBS -DXASH_ALLOW_SAVERESTORE_OFFSETS`，把全部游戏库静态链接进唯一 NRO：
    `LIBS := -lmpg123 -lEGL -lglapi -ldrm_nouveau -lmainui -lclient -lserver -lSDL2 -lnx -lm -lstdc++`
  - 链接器加 `-Wl,--allow-multiple-definition` 处理多个 GoldSrc 静态模块之间的符号重叠。
  - 在 `dll_switch.c` 中用内存链表 `dll_t` 伪实现 `dlopen`/`dlsym`/`dlclose`/`dlerror`/`dladdr`；启动时由各静态模块调用 `dll_register(const char *name, dllexport_t *exports)` 登记 `{函数名, 函数指针}` 导出表。
- **渲染器选型经验**（`ports/RENDERERS.md` + `vid_switch.c`）：移动端常用的 GL→GLES 翻译器（`NanoGL` GLES1、`gl-wes-v2` GLES2、`regal`）在 Switch 上完全没有必要！Switch 的 Mesa Nouveau 直接提供**原生桌面 OpenGL Compatibility Profile**：
  - `eglBindAPI(EGL_OPENGL_API)` + `EGL_OPENGL_BIT` + `EGL_CONTEXT_OPENGL_COMPATIBILITY_PROFILE_BIT` + `gladLoadGL()` + `setenv("MESA_NO_ERROR", "1", 1)`。
- **动态掌机/底座分辨率**：初始化调一次 `nwindowSetDimensions(win, 1920, 1080)`，每帧轮询 `appletGetOperationMode()` 后只调 `nwindowSetCrop(win, 0, 0, 1920/1280, 1080/720)` + `SCR_VidInit()`，**完全无需重建 EGL 上下文**。

### 2.2 `ani-switch` 与 `reference/wiliwili`（成熟原生栈复用）
- 直接复用 `reference/wiliwili`（`wiliwili 1.6.0`, commit `88e5876bea9502d06f46a8656e3530684d3aaf7d`）验证过的 Switch 组件：`borealis`（XITRIX fork v2.1.0+）、`cpr 1.10.5`（内置 `curl 8.4.0` + `mbedTLS 2.28.10`）、`lunasvg`、`OpenCC`、`QR-Code-generator`、`pystring`、`mongoose 7.7`、`switch-ffmpeg 7.1-5`（averne NVDEC fork）、`switch-libmpv 0.39.0-4`、`switch-libass 0.17.3`、`switch-dav1d`、`switch-glfw`。
- 剔除不兼容组件：禁用 `libpdr`，原因是其包含的 `mongoose.h` 在 `__linux__` 宏误泄漏进 C++ 时会拉取 Horizon 不存在的 `<sys/epoll.h>`。
- 经验提醒：即使复用成熟开源仓，也要严格回归实机退出序列（v28.1 `appletUnlockExit` 蓝灯卡死）、`sdmc:` 文件系统行为（SQLite `EIO`）以及模拟器兼容差异（Eden `stdout` IPC 死锁）。

---

## 路线 3：Android ARM64 `.so` 原生重托管（`RealRacing3-switch`）

目标：在无源码前提下，把 EA *Real Racing 3* Android 14.0.1 `arm64-v8a` APK 的原生库直接装进 Switch Horizon 进程执行（项目早期在 `PORTING.md` 中明确否决了切换 Switchroot Android 系统的方案）。

### 3.1 四 DSO 闭包、重定位统计与严格生命周期（`multi_dso_linker.cpp`）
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

### 3.2 四种在 Horizon W^X 内存模型下绝对安全的运行时 Hook 模式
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

### 3.3 逆向工具链与离线数据桩经验
- **联合工具**：JADX 1.5.6（15,955 类 / 24,649 Java 文件 / 45 个 `com.firemint` 文件）、Ghidra 12.1.3（77/77 JNI 函数 / 168/168 调用树）、自研字级 AArch64 解码器 `tools/guest-analysis/guestfde.py`（踩坑：Capstone 线性扫描 21 MB `.text` 会因内嵌数据失步；字面偏移搜索会漏掉拆分立即数，例如 `mov w8,#0x508; movk w8,#1,lsl#16; add x21,x0,w8; str x20,[x21,#0x10]` 实际访问 `+0x10518`）。
- **零字节占位文件陷阱**（`RR3_TOUCH_STUBS=0`）：为省事创建 0 字节 `doc/ccsn.bin` 会触发 `FMCryptFile` 疯狂报错 `"File ended, its corrupt!"`（3,306 次）；干脆不建占位文件，让 guest 走干净的 `ENOENT` 分支反而一切正常。
- **内置 QA / 作弊动作表**：`0x1E78B70` 处有 317 项函数表（步长 `0x10`），`.bss` `0x1F9D6D8` 为名称表（步长 `0x18`），owner 链 `*(0x1FB2688)->+0x17F8->+0x420`，可直接调用 `Soaks|QUEUE SOAK:RACE LOOP` 等压力测试。`.depot` 加密为 ChaCha20-256 + 96-bit nonce（`"expand 32-byte k"` 在 `0x1B567A0`）。

---

## 路线 4：Windows x86 PE 静态重编译（`DIRT2` / `dirt2-switch`）

项目演进史：**Phase 0**（自研 C++ 8 模块原生重写 + 离线 `.d2tr/.d2cr/.d2lc/.d2au` 烘焙，见 `dust2-switch/audit/DIRT2-Switch-工程盘点报告.md`）→ **Phase 1**（`dirt2-switch` 基于 `XITRIX/Dirt-2-Recomp @ 188336d` 打通 Windows/MSYS2/NVK 构建并验证 Gate 2）→ **Phase 2**（`DIRT2/recomp` v1.5.0 融合 DX11→DXVK→NVK 主后端 + D3D9→`deko3d` 备后端 + Waves 1–5 极限优化 + FAT32 3×NSP + Switch 2 次世代原生后端）。

### 4.1 Zydis Lifter 管线、SHA-256 硬锁定与 Unicorn 差分验证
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

### 4.2 Guest 上下文、SEH、Win32/COM/中间件垫片与 Switch 2
- **平坦栈与 SEH**：`struct X86` 保存 GPR、`eflags`（算术标志位为局部 C 变量并与 `jcc`/`setcc`/`cmovcc` 融合，仅 `pushfd`/`lahf`/28 个 live-in 函数溢出）、`st[8]`、`xmm[8]`、`void* host`、`void* icache`；guest 栈驻留在 guest 内存中，因此在任何跳转目标拆分函数并尾跳都严格语义安全。1,990 个装 `fs:[0]` 的 SEH 函数生成 `setjmp` 落点，`RaiseException` **不可标 `noreturn`**（MSVC `SetThreadName` 抛异常后会继续运行）。
- **关键 Win32 / 中间件垫片**：
  - `kernel32`：186 导入 + 动态 CRT（`Fls*`, `EncodePointer`）、每等待者独立 CV、无锁 CS 查找、同步重叠 `pread`/`pwrite` VFS；**CS 复用防死锁规则**：回收槽位或同地址重调 `InitializeCriticalSection` 必分配**全新**原生互斥量，绝不可复用旧 mutex 泄漏陈旧 owner TID！
  - `xlive` (GFWL)：全部 134 个序号离线化；Switch 软键盘**必须切到 SDL 主线程弹出**（因 `pthread_detach` 返 `ENOSYS=88`）。
  - 旧版启动握手与多媒体层：兼容原程序启动期共享内存映射检查；`binkw32` 视频解码走 FFmpeg 7.1.1；音频走 `OpenAL Soft 1.25.2`（SDL3 后端）+ `libvorbisfile`。
- **Switch 2 (`libnextgen` / `NextGenVK`) 差异提示**：Cortex-A78C，启动请求 1.7 GHz CPU，`GetInfo CoreMask = 0x3F`（6 可用核，勿误查启动线程 affinity=1）；上游发布包 `Dirt2.nro`（163 MB）是 **Switch 2 专版**，Switch 1 无法运行！
- *（全部 Wave 1–5 CPU/NEON/Smart-TSO/ThinLTO/3 级派发/34 Hook 优化细节见 [09-opt-cpu-recomp-jit-physics.md](./09-opt-cpu-recomp-jit-physics.md)。）*

---

## 路线 5：Xbox 360 PPC XEX 静态重编译（`FH1_SWITCH` / `pinyon-shift` v0.9.5）

- **3 个 XEX2 模块必须全部 Lift 并静态串联**（来自 8.74 GB USA/EU 零售 ISO，Title ID `4D5309C9`，2,414 文件）：
  1. `default.xex`（`20,856,832 B`，镜像 `0x82000000..0x83620000`，代码 `0x823E0000..0x831EF59C`）→ **66 个 C++ TUs**（v0.9.5 4 MiB 分块生成；早期 v0.10.0 为 233–478 TUs）
  2. `SpeechFacade_default.xex`（`2,138,112 B`，`0x89000000..0x89240000`）→ **10 个 C++ TUs**（31,749 函数）
  3. `XMediaFacade_default.xex`（`2,662,400 B`，`0x88000000..0x882B0000`）→ **13 个 C++ TUs**（19,186 函数）
- **大端 PPC → 小端 AArch64 与静态插件**：
  - `compat_include/endian.h` 桥接 `<machine/endian.h>`；手写原生覆盖统一使用 `std::byteswap()` + `std::bit_cast<float>()`；VMX128 走 `SIMDe`；重编译 TU 强制 **`-ffp-contract=off -fno-strict-aliasing -fno-char8_t`** 保精确 Xenon 浮点语义。
  - `REX_PLATFORM_SWITCH` 下 `LoadGpuPlugin()` 直接调用静态链接的 `rex_gpu_abi_version()` / `rex_gpu_create()`，跳过 `dlopen("rexgpu-*.so")`。
  - 15+ 个手写 ARM64 强符号覆盖（`crt_math pow`, `lzx_decoder`, `title_waits`, `loading_screen`, `voice_chat`, `retire_code`, `fmod_stereo`, `fmod_dsp` ParamEQ, `fmod_reverb`, `fmod_output`, `car_physics`, `ui_update`）外加 Switch 专属 `fh1_switch_audio_update.cpp` 和 `fh1_switch_scene_cull.cpp`。
  - 副模块静态链接防符号冲突的 `objcopy --localize-symbols` 完整脚本见 [02-toolchain-cmake-linker-tricks.md](./02-toolchain-cmake-linker-tricks.md)。

---

## 路线 6：街机 Linux i386 动态翻译 & Box64 v0.4.4 ARM64 DynaRec（`WANGAN_SWITCH_STARTER`）

目标二进制：`WMN5r`（WMMT5DX+ Linux ES1 `W5P Rev. 2.20.02`，`gameCd=W5X2`，ELF32 LSB `EM_386` `ET_EXEC` 非 PIE，`65,442,224 B`，SHA-256 `cd2c6011934c5cc85932c82bcf5d170a882cee568a3a227a847cc408f0ed1537`，`_start=0x08057f90`，`main=0x0805a290`，`PT_GNU_STACK=RWE`，`PT_TLS` 全零 `.tbss` `0x70`，16 直接 `DT_NEEDED` / 24 模块全闭包，完整资产 51,251 文件 / 13.4 GiB）。

### 6.1 ELF32 多模块加载、IFUNC、RELRO 与地址空间分配（`M2-01` / `M3-05` / `M3-06`）
- **零内联 syscall**：`WMN5r` 主程序内 `int $0x80`=0、`sysenter`=0、`rdtsc`=0；系统调用全来自 `ld-linux.so.2`（56 处内联）与 `libc.so.6`（476 处 `call *%gs:0x10` + 6 处内联）。主程序仅 1 处 `syscall@plt`（`gettid=224`）。
- **重定位全量解析**：主程序含 828 `R_386_JMP_SLOT` + 71 `R_386_COPY` + 1 `R_386_GLOB_DAT`；24 模块全闭包含 **36,767 重定位 + 1,160 `DT_RELR`**（`ld-linux` 11 + `libc` 1,137）。忽略未知 tag 会静默丢失全部 `DT_RELR`！
- **五个常见 ELF32 加载器陷阱**：
  1. **`SHN_UNDEF` 带非零 `st_value`**：指向 PLT 桩，必须严格当导入；
  2. **`--max-depth 0`**：`--max-depth 1` 会漏 `libxcb`/`libGLdispatch`/`libGLX` 造成假未解析符号；
  3. **符号版本不透明字符串与 glibc ≥2.34 合并**：`libCg`/`libCgGL` 版本名为 `"VERSION"` 而非 `GLIBC_*`；`libpthread`/`libdl` 符号迁入 `libc` 后 `vn_file` 仅作偏好提示（160 处重定向）；
  4. **`R_386_COPY` 跳过自身作用域**向提供方拷贝；**绝不允许 `guest_base == 0`**（撞 `NULL`=未映射哨兵）；
  5. **IFUNC 必须早于 RELRO 执行，且 RELRO 须逐页判断**：24 模块共 175 个 IFUNC（40 个解析器，`libc` 缓存解析器**合法返回 NULL**），使用 `0xF0000000` 64 KiB 私有栈在加载期执行；边界页若与非 RELRO `.data` 共享则保留 `PROT_WRITE` 并报 `WARN (prot_degraded=1)`。
- **地址空间布局**：`ET_EXEC` 主程序固定 `0x08048000`；`ET_DYN` 共享库 bump 分配在 `[0x10000000, 0x3F000000)`；`ld.so` 在 `0x40000000`；运行时 `mmap2` 池在 `[0x60000000, 0xB0000000)`。

### 6.2 自研 i386 解释器踩过的 7 个致命 ISA Bug 与便携 ARM64 FPU
1. **`0x66` 操作数大小前缀**：误把位宽 `16/32` 当字节宽，`cmpw $0x34` 读成 32 位触发 glibc `rtld.c:1252`。
2. **`0x3B` vs `0x39` 减法反序**：`CMP r32, r/m32` 是 `REG - MEM`（与 `0x39` 相反），反写触发 `dl-load.c:1919`（加法/位运算测不出来！）。
3. **`SHLD`/`SHRD` 编码与掩码**：`0F AC` 吃 `imm8`，`0F AD` 用 `CL`；计数掩码恒为 `& 0x1F`（16-bit 亦然），且 `count == 0` 硬件仍访存。
4. **`BSWAP` (`0F C8+r`) & `EMMS` (`0F 77`) 无 ModRM**：无条件拉取 ModRM 会吃掉 5 字节破坏 `__tzfile_read()` 的 `%ebx`（变 `0x1d000000`）。
5. **尾调用 `ret` 误停**：用 `call_depth == 0` 判定退出导致合法尾调用提前停在 5.5M 步。
6. **x87 死循环**：`x + (-x) == 0` 归一化死循环（5.8M 步）；80-bit 非规格化指数错写 `1` 致重载 `sig=0` 死循环（6.7M 步）。
7. **x87 CW 位布局错位**：Intel SDM 规定 **`PC=bits 8..9`, `RC=bits 10..11`, `X=bit 12`**（曾 swap PC/RC 且错掩 `0x7FF` 丢掉 RC bit 11）。
- **便携 ARM64 FPU 成果**：在 `WANGAN_ELF32_FORCE_PORTABLE_FPU` 下完整实现 `binary32/64/m80`、`CVTTSS2SI/SD2SI`、`FILD/FIST/FISTP/FISTTP`、`FCOM/FUCOM`、`FRNDINT`（11,948 原生向量对拍），**Ryujinx ARM64 CPU 套件 1605/0 PASS、便携 x87 89,477/0 PASS**。

### 6.3 嵌入式 Box64 v0.4.4 ARM64 DynaRec 与街机硬件垫片
- **HOS JIT W^X 破局**：通过 libnx `jitCreate(JitType_CodeMemory)` 分离 RW/RX 竞技场（`WANGAN_MAX_ARENAS=6`，首块 **112 MiB**），直接规避 Horizon 全局 **10 个 CodeMemory 对象上限**；`x19` 驻留平坦 4 GiB AliasRegion 基址。
- **自定义 `prctl` 超调用**：`0x57414e47`（W^X 安全代码热补丁）、`0x57414e51`（Banapassport 刷卡 / Protobuf RPC / Mucha 鉴权 / 帧步进遥测）。
- **JVS 虚拟串口与 600,500 次 Fuzz**：DobbyHook `open("/dev/ttyS2")` 返回伪 fd `144444443` 接管全部串口操作；修复 `fivedxp` 多处越界（含 `CMD_READ_ANALOGS` `analogBytes[32]` 越界读，最小复现 `E0 FF 03 22 11 35`）。
- **`E0554` 鉴权纠偏与帧耦合判定**：`E0554` 是 5 天时间差而非 TLS 证书校验（对照 Windows PE `wmn5r.exe` `0x1400d9340` 确认 Linux `0x08069c00` 是恒零桩）；`softpipe` vs `llvmpipe` 同轴实验证明物理严格帧耦合（FPS 差 38.75×，`time()` 差 124.9×，`clock_gettime` 恒 19/19），故 Switch 版 v1.3.0 加入墙钟 60 Hz 自适应跳帧。

---

## 跨平台 / 其他主机参考工程留下的通用规律

- **`AC-SWITCH/ac-android`（Android M0 Spike）**：
  - **16 KiB ELF `PT_LOAD` 对齐 (`0x4000`)**：Android 15+ / Google Play 强制要求，NDK r27 默认不开启，必须后置脚本校验。
  - **三向 JNI 符号检查（`check_jni_symbols.ps1`）**：交叉比对 Java 声明 ↔ C++ 定义 ↔ `.so` 导出，消灭首触 `UnsatisfiedLinkError`。
  - **VRAM 暴涨警示**：`abarth500` 的 `SkinBase_DEFAULT.dds`（2048² DXT5 = 16 MB RGBA8）重复上传 **9 次**（占车显存 82% / 144 MB），内容指纹去重立省 ~128 MB；全量 RGBA8 达 526.1 MB（超 192 MB 预算）。GLES 缺 `GL_COMPRESSED_RG_RGTC2`（BC5）。
  - **FUSE `/sdcard` 与 LMK**：60 FPS 流式 4×512 KiB/帧 = 120 MB/s；Android LMK 杀进程无日志，须分别设 RSS（<400 MB）和 GPU（<192 MB）硬门禁。
- **`cross-handheld-ref`（PS Vita `.vpk` / 3DS 派生资产移植参考）**：
  - `content.txt` 单指纹（`8ef95ee09f25e191c12880083c41b736`）+ `manifest.json` 214 个文件逐一 SHA-256；显式提示“严禁只替换可执行文件，须整包一致”，未实现模式诚实显示 `"Not available"` 绝不伪造。


---

## 补充专题：六大移植路线在“开发成本 / 性能上限 / 兼容性 / 法律风险”四维上的量化决策指南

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

### 典型“走错路线及时止损”三大信号
1. **想用“静态重编译”硬啃大量动态加载、高混淆或重度依赖桌面 Linux 运行库的游戏**：一旦发现静态控制流恢复率持续低下或间接跳转占比失控，立刻评估切到 `Box64` 动态翻译（如 `WANGAN_SWITCH_STARTER`）。
2. **想用“官方原版旧源码片段”直接往 Switch 迁**：一旦看到类似 `VS2005 + DX9 + 闭源商业音频 + 反作弊保护模块`（`LaTaleClient` 案例），不要浪费哪怕半天去配编译环境——那叫“重写全部平台层”，还带着极高法律风险，果断走 **格式探针 + 清洁室重写**！
3. **想把 Xbox 360 PPC 重编译工具硬套到 Windows x64 游戏上**：架构与图形命令完全不同（`NFSMW_NX_REFERENCE_V63.md`），果断分清“借方法论”还是“借代码”。
