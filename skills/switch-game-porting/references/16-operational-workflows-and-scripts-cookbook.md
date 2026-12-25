# 全项目实操脚本与标准流水线操作手册（Shader 预编译 / 构建 / 打包 / 验证 / 转换）

本手册把 各移植工作区 全部项目中最核心、最容易踩坑、也最值得直接复用的**实操级脚本流程**一次性写全，涵盖五大类流水线：
1. **着色器预编译、去重、打包、三方核对与启动预热脚本**（`FH1_SWITCH`、`AC-SWITCH`、`DIRT2`、`WANGAN_SWITCH_STARTER`、`RealRacing3-switch`）
2. **交叉编译、ThinLTO、强符号覆盖与容器化构建脚本**（全部主要项目）
3. **NRO / NSO / NSP / FAT32 Multi-NSP 打包与安全密钥纪律脚本**
4. **自动化校验闸门、阴性对照、漂移检测与防假绿脚本**
5. **跨代/跨引擎 MOD 转换、资产烘焙与安装验证脚本**

---

## 一、着色器预编译、去重与启动预热全套脚本流程

### 1.1 `FH1_SWITCH`（Xbox 360 Xenos → SPIR-V → GLSL 4.60 → Maxwell `.dksh` / `.dkpk`）

#### A. Switch `deko3d` 离线预编译主链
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

#### B. 上游 PC / Vulkan 版 `pinyon-shift` 着色器准备（`.pnsp` V3 / `.vk.xpso`）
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

### 1.2 `AC-SWITCH`（CMake 构建期全自动 `uam` 编译 + 内嵌 C 头文件）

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

### 1.3 `DIRT2`（DX11 `D2SP` 只读去重预热包 + `deko3d` D3D9 FFP 转译）

#### A. DX11 → DXVK → NVK 主线（**禁磁盘 Cache，改用内存只读预热包**）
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

#### B. `deko3d` 备用线（D3D9 FFP → `uam` 兼容 GLSL 4.60）
- 脚本：`DIRT2/recomp/tools/scripts/build_deko_ffp_shaders.py`
  - 把 DXVK 的固定管线 GLSL 改造为 `uam` 可编 ABI：剥离 `spirv_instruction`、重映射 `spvNMin/Max/Clamp`、`[[unroll]]`→空、`demote;`→`discard;`、`push_constant`→`std140 binding=4`；
  - **关键绕坑**：将 `in_BlendWeight`/`in_BlendIndices` 与互斥的 `in_Position1`/`in_Normal1` 复用槽位，以塞进 **`uam` 16-input GL 前端限制**；
  - 按 `2D/Cube/3D/2DShadow × 8 槽` 展开为 `binding=0..31` 的 combined sampler，并补齐 sRGB 输出转换分支。

---

### 1.4 `WANGAN_SWITCH_STARTER`（Cg → GLSL → 833 `.dksh` → 410 去重槽位 + 9 道闸门）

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

### 1.5 `RealRacing3-switch`（运行期定向着色器注入）
- 走 Mesa/EGL，无离线 `.dksh` 预编译步；所有 1,082 个适配/增强着色器通过 `RealRacing3-switch/native-switch/source/gfx/next_shaders.cpp` 在运行期按管线注入，并由 3D-only pass gate 控制仅在 3D 通道生效。

---

## 二、核心交叉构建与链接脚本速查表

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

## 三、NSP / FAT32 Multi-NSP 打包、加密回读与密钥安全脚本

| 项目 | 打包脚本 | 关键工程契约与安全红线 |
| --- | --- | --- |
| **`FH1_SWITCH`** | `pack_fh1_nsp.py` | 强制校验 `EXPECTED_TID = 0x01000000000b8000`、`FAT32_MAX_FILE_BYTES = 0xFFFF0000`；`convert_jpg_to_sdk_bmp` 转 `1024×1024 24-bit BI_RGB BMP`；内含 `game_root` + `fh1_shaders.dkpk` + `vfs_index.bin` + `splash_logo.png`；使用带 CNMT-body SHA-256 修正的 `hacbrewpack_fh1` + **`--lz4 --lz4-level 9` 驱动 `hacBrewPackLZ.exe` 产出双包 `6.20 GiB`（支持 `--base-only` 秒级热更）** |
| **`DIRT2`** | `Pack-Dirt2Fat32MultiNsp.ps1` | 自动把 6,124 个汉化资产用 **NTFS 硬链接**切分为 **3 个独立 `<3.6 GiB` FAT32 原生 NSP**（Base `01000000000a8000` ~3.46 GiB、DLC1 Tracks `...9001` ~2.86 GiB、DLC2 Cars `...9002` ~3.19 GiB）；强制断言 `baseTid & 0x8000 != 0` 与 `dirt2_game.exe` SHA-256 == `<target-exe-sha256>`！ |
| **`RealRacing3-switch`** | `Pack-NativeSwitchNsp.ps1` | **标准两阶段打包**：① `switch-tools` `elf2nso` + `npdmtool` + `nacptool` 产出经校验的 ExeFS 与带正式标题/256×256 Baseline JPEG 图标的 `control.nacp`；② 本地 CNMT-digest 修正版 `hacbrewpack`（及 `hacBrewPackLZ`）打包 Program/Control/Meta 三 NCA；**安全铁律：强制丢弃外部打包器的 stdout/stderr 只留退出码（防异常日志打印敏感派生信息！）** |
| **`LaTale-Switch`** | `scripts/Pack-LaTaleSwitchNsp.ps1` + `scripts/check_switch_package.py` + `scripts/switch_nsp_manifest.py` | 校验可执行文件与 RomFS 印记（`stamp_switch_romfs.py`），生成清单后部署 `Deploy-To-Switch.ps1` |
| **`dust2-switch`** | `audit/_scan_nro.py` + `audit/_verify_nsp.py` + `audit/_peinfo.py` | 静态扫描 NRO/NSP 结构与元数据合法性 |
| **`AC-SWITCH` & `WANGAN`** | `build_hbptool.bat` + `build_nsp.py` | Windows 原生 MSVC C++17 编译 `hbptool.exe`（`hacBrewPackLZ v1.5.7`），执行 **`hbptool convert --separatedlc --minsaving 0 --level 9 --blocksize 65536/16384`** + **`hbptool keptcheck`** 加密回读（`AC-SWITCH` `37.75→9.32 GiB` 5×NSP；`WANGAN` 5 包坍缩至 3×NSP `9.67 GiB`） |

### 3.1 Horizon OS 12.0+ 原生 NCA LZ4 压缩与 `keptcheck` 回读完整实操脚本流

以下三段脚本均为工作区经过真实大包（`9.32–22.03 GiB`）量产检验的 **Verbatim 生产配方**，新项目接入 NCA LZ4 时可直接照搬：

#### （1）Windows 原生 MSVC 一键构建离线 `hbptool.exe`（`tools/hacbrewpacklz/build_hbptool.bat`）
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

#### （2）路线 A：`hbptool.exe convert` + `keptcheck` + FAT32 硬断言原子替换（`WANGAN` `build_nsp.py` & `AC-SWITCH`）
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

#### （3）路线 B：`hacBrewPackLZ.exe compress --verify` + PFS0 头重解析与 `--base-only` 增量热更（`FH1_SWITCH` `pack_fh1_nsp.py`）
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

## 四、自动化 QA、MOD 转换与 `AC1 → AC EVO` 实操脚本速查

### 4.1 跨项目资产与 MOD 转换脚本入口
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

### 4.2 跨项目可复用测试与分析脚本
- **`DIRT2`**：`tools/scripts/analyze_switch_pc.py`（配合 `DIRT2_PROFILE_PC` 圈定 Top-95 ThinLTO）、`scripts/Test-Nsp-OnEden.ps1`、`tools/scripts/test_switch_dxvk_cache.py`
- **`RealRacing3-switch`**：`tools/verify-nsp-romfs.py`、`tools/Read-GuestLog.ps1`、`tools/Collect-RuntimeProof.ps1`、`tools/Test-OnEden.ps1`、`tools/Setup-IsolatedEden.ps1`
- **`FH1_SWITCH`**：`tools/run-fh1-render-test.py --require-zero-shader-misses`、`tools/eden/monitor-eden.sh`、`tools/capture-cpu-profile.ps1`
- **`AC-SWITCH`**：`tools/analyze_switch_log_v45.py`、`tools/analyze_ac_pc_telemetry_v47.py`、`tools/stage_magione_release_overlay.py`
- **`WANGAN_SWITCH_STARTER`**：`tools/inspect_game.py`（只读 ELF 鉴定，不启动、不调 `ldd`）、`work/tools/build/{census,check_dksh,check_manifest,check_shidertab,publish,nro}.py`、`drift_negative.sh`
