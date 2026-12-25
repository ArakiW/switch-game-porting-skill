# 02 · 工具链、CMake、链接器技巧与跨平台构建完全手册

本文完整收录 各移植工作区 全部项目的 devkitPro / SDL3 / Docker / Windows 原生工具链版本基线、**生产级 `SwitchWindows.cmake` 完整模板**、四种构建拓扑、CMake 4.x 与交叉编译常见大坑、Clang 22 ThinLTO 混合链接、多模块静态符号本地化、Mesa NVK C11 ABI 符号重命名、`--wrap` 钩子清单、第三方库 newlib 交叉编译，以及 Windows `.cmd` / PowerShell 5.1 / UTF-8 / `MAX_PATH` 便携包避坑指南。

---

## 一、已验证本地工具链与 SDK 版本矩阵

### 1.1 `<toolchain-root>/dkp/` 与 `<toolchain-root>/sdl3-install/` 精确包版本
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

### 1.2 其他项目使用的环境基线与隔离红线
- **Docker 镜像**：`devkitpro/devkita64:20260219`（GCC **15.2.0**）。**特别警惕**：该镜像内置的 `libdeko3d.a` 是 **2023-11-26** 构建（commit `4d7bbd6`），缺少上游 2024-09-29（`bcf946e`）PitchLinear 自动 `pitchStride` 计算修复，不手动填 `pitchStride` 必崩 `0x1759`！
- **Windows 宿主**（`LaTale-Switch/docs/ENVIRONMENT.md`）：Windows 11、Git 2.55.0、CMake **4.4.3**、Ninja 1.13.2、Python 3.13.14、ccache 4.13.6、MinGW-w64 GCC 16.1.0（UCRT x86_64）、Docker CLI 29.9.2。
- **开源封装工具链隔离红线**：自制运行时统一使用 `devkitPro` 的 `switch-tools`（`elf2nro`、`elf2nso`、`nacptool`、`npdmtool`、`build_romfs`）与修复了 CNMT 摘要的开源打包器；**严禁将非 GNU ABI 的外部工具链或非标 NSO 转换器混入 `libnx`/`deko3d` 构建流**，且所有生成的 `.nso` 必须通过 `liblz4` 解压回读核对段布局与 `.bss` 尺寸。

---

## 二、四种 Switch 构建拓扑与生产模板

### 2.1 零 Docker 原生 Windows CMake（`LaTale-Switch/cmake/SwitchWindows.cmake` 完整原样模板）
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

### 2.2 原生 Windows MSYS2 + devkitPro（`ani-switch`, `dirt2-switch`）
- 冷编约 120 s，增量编译仅 **7.6–20 s**（远快于 Docker）。
- **必关 Unity Build**：`-DBRLS_UNITY_BUILD=OFF -DCMAKE_UNITY_BUILD=OFF`。原因是 MSYS2 CMake 生成的 unity `.cxx` 会写入 `/e/...` POSIX 路径，原生 Windows `aarch64-none-elf-g++.exe` 无法打开！此外 `lunasvg` 在 unity 模式下会触发文件级局部常量重定义。
- **MSYS2 DLL 地狱排障（`dirt2-switch` 探针 1–5, 15–25）**：`cmake.exe` 退出码 `127`，经 `cygcheck` + `ldd` + `pacman -Qo` 查明 `msys-archive-13.dll`、`msys-ssh2-1.dll` 需要 `msys-crypto-4.dll` 而系统 `libopenssl` 仅含 `msys-crypto-3.dll` → 统一同步 `pacman -S libopenssl libcurl libssh2 libngtcp2`。安装 `mingw-w64-x86_64-glslang` 后注意 `glslangValidator.exe` 位于 `/mingw64/bin` 而非 `/usr/bin`。
- **避开 WindowsApps Python 空桩**：显式指定真实 Python 安装路径；**Meson 交叉文件**中编译器路径必须用**正斜杠 + `.exe` 后缀**，`pkg_config_libdir` 改用 POSIX 路径供 MSYS2 `pkg-config` 读取。
- **NVK OCI SDK Windows 符号链接失败（`dirt2-switch` 探针 9）**：`fetch_switch_nvk_sdk.py` 报 `[WinError 1314]`（创建指向 `/opt/devkitpro/...` 的 symlink 需管理员权限）→ 改为直接 `cp -R` 本地 `cmake`/`devkitA64`/`tools`；且用 `aarch64-none-elf-nm` 查发现 OCI 镜像的 `portlibs/switch/lib/lib{avcodec,avformat}.a` **已含 `bink_decode_plane`、`ff_bink_demuxer` 及 ogg/vorbis**，省去了在 Windows 上交叉编译 FFmpeg！

### 2.3 原生 Python 驱动 + `.gch` PCH（`FH1_SWITCH` `build_native.py` / `build_fh1_nro.py`）
- 面对 66–233 个各 4–5 MB 的生成 C++ 文件，先预编译 `pinyon_shift_pch.h.gch`，并强制 `-include switch_rex_func.h`；并发数限制 **`workers=min(12, cpu_count)`** 防止宿主 OOM。
- 链接 150+ 个 `.o` 文件时一律生成正斜杠响应文件 **`@link_objs.rsp`**，规避 Windows `CreateProcess` 的 32 KiB 命令行长度硬上限。
- 个别文件特殊标志：`host_platform.cpp` 需 `-fchar8_t`；`head_tracking.cpp` 需 `-include arpa/inet.h`。

### 2.4 Docker 构建（`AC-SWITCH`, `WANGAN_SWITCH_STARTER`）
- Windows 宿主真实入口是 `docker.exe`（WSL 集成 shim 常失灵），运行推荐：`docker run --rm --pull never --network none --cpus 2 --memory 6g --memory-swap 8g -v "${Root}:/work" -w /work ...`。
- **三大容器陷阱**：
  1. **`DEVKITARM` 默认指向 32-bit**：容器内构建 AArch64 必须显式传 **`DEVKITARM=/opt/devkitpro/devkitA64`**！
  2. **Git Bash 路径转换**：必加 **`MSYS_NO_PATHCONV=1 docker run ...`**。
  3. **CRLF 与 SMB 复制损坏**：PowerShell 调容器内 `.sh` 前必须先把 `\r\n` 剥成 `\n`；挂载卷路径保持一致以防 `.d` 依赖文件失效；**容器运行期间绝勿从宿主往挂载目录直接 `cp` 解压源码包**（实测出现 SMB 损坏），应解压到容器 `/tmp` 再 `cp -a`。
- **并发防重 Build Agent**（`LaTale-Switch ADR-0004`）：按 `sha256(git HEAD + dirty/untracked) + preset + target` 去重，把构建失败归类为 **A**（语法/拼写）、**B**（链接/缺依赖）、**C**（ABI/vtable/内存/平台）。

---

## 三、强制编译/链接参数清单与七大高危陷阱

### 3.1 黄金参数基线与 `readelf` 验收命令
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

### 3.2 七大高危编译/链接陷阱详解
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

## 四、高阶链接与归档工程技巧

### 4.1 Hybrid Clang 22 + Top-95 ThinLTO 局部链接 + 预编归档复用（`DIRT2`）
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

### 4.2 静态多模块符号本地化（`FH1_SWITCH` `speech/xmedia_localize_syms.txt`）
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

### 4.3 Mesa NVK 26 个 C11 线程 ABI 冲突符号重命名（`DIRT2` `09a_prepare_nvk.py.sh`）
- **致命冲突**：newlib/libnx 定义 **`thrd_success = 4`**，Mesa NVK 的 `threads_posix.c.o` 定义 **`thrd_success = 0`** 并导出了 25 个 C11 线程函数（`call_once`/`cnd_*`/`mtx_*`/`thrd_*`/`tss_*`），`vulkan-dispatch.o` 另导出 `__xpg_strerror_r` → 直接导致 OpenAL `al::tss::tss()` 初始化失败！
- **Windows `aarch64-none-elf-objcopy` 三连坑**：① 整包运行 `libvulkan.a`（1,543 成员）报 `cannot create tempdir ... File exists`；② `--redefine-syms=<Windows 绝对路径>` 被**静默忽略**；③ 符号跨两个成员。
- **正解**：仅 `ar x` `threads_posix.c.o` 和 `vulkan-dispatch.o` 到短临时目录 → 用**相对路径**执行 `objcopy --redefine-syms=syms.txt`（全改名 `dirt2_mesa_*`）→ 还原原成员名 → `ar d` + `ar r` 写回 `libvulkan_dirt2.a` → CMake 将 SDL3 的 `-lvulkan` 别名重指向私有库 → 启动时打印断言 `C11 ABI check: native tss_create=4, Mesa tss_create=0`！

### 4.4 全项目链接器 `--wrap=` 钩子总表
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

### 4.5 Build ID 嵌入与 `uam` 非确定性
- 通过 `LINKER:--defsym=lt_switch_build_id_begin=ADDR(.note.gnu.build-id)`（或 CMake 算全源码+shader+SDK SHA-256 注入 `ACS_RENDER_BUILD_SHA256`）让运行日志自带程序指纹，彻底消除“测了旧包不知情”的乌龙。
- **`uam` 1 字节非确定性**（`AC-SWITCH`）：连续编译同一 GLSL 偶现 1 字节 Maxwell 指令差（如 `sun_shadow_fsh.dksh` 偏移 `0x222`），级联改变 `.note.gnu.build-id`（NRO 差 42 B）。每次构建必记录各 `.dksh` SHA-256 以便归因。

---

## 五、在 Newlib 上交叉编译网络库 & Windows 便携包踩坑

### 5.1 交叉编译 `curl 8.4.0` + `cpr 1.10.5` + `mongoose`（`ani-switch`）
- **不要使用 devkitPro 自带 `libcurl 7.69.1`**（与 Cloudflare HTTPS 无交集卡死 `SSL_connect`）：内建 `curl 8.4.0`，设 `CPR_USE_SYSTEM_CURL=OFF` + `CPR_FORCE_MBEDTLS_BACKEND=ON`。
- 跳过 `try_run()`：`HAVE_H_ERRNO_ASSIGNABLE_EXITCODE="0"`、`HAVE_H_ERRNO_ASSIGNABLE=TRUE`、`HAVE_H_ERRNO=TRUE`。
- 补 `curl_basename_shim.c`（newlib 缺 POSIX `basename(3)`）；`cpr` 加 `_GNU_SOURCE`（否则缺 `fd_set`）；`mongoose` 加 `_POSIX_C_SOURCE=200809L _DEFAULT_SOURCE`（`SIGPIPE`/`SIG_IGN`）；`cpr::Timeout` 在 GCC 16 下只能用 `const` 不可 `constexpr`；`cpr 1.10.5` `SetDebugCallback` 须显式包 `cpr::DebugCallback{lambda}`。

### 5.2 Windows 便携转换器、批处理与编码避坑（`AC-SWITCH`, `WANGAN`, `LaTale`）
1. **`.cmd` 启动器铁律**：必须**纯 ASCII、无 BOM、CRLF**！UTF-8 BOM 会破坏首行 `@echo off`；裸 LF 会导致 `cmd.exe` 执行 `goto :label` 时字节偏移错位变乱码！
2. **PowerShell 5.1 编码陷阱**：无 BOM 的 `.ps1` 按 ANSI/GBK 解析，UTF-8 中文字面量会被毁坏（`LaTale` NACP 曾变 `??? Switch`）；一律用 `[char]0x8F6C` / Python `\uXXXX` 或存 UTF-8 BOM。
3. **PowerShell 5.1 吃特殊字符**：`<`, `$var`, `|`, `&`, `%`, 反引号极易被吞，复杂脚本统一写成 UTF-8 无 BOM LF 的 `.sh`/`.py`。
4. **MinGW 窄 `argv` 与 GBK (`ACP=936`)**：CLI 改 `wmain` UTF-16 + `-municode` + `std::filesystem::u8path`；Python 头部统一 `sys.stdout.reconfigure(encoding="utf-8", errors="replace")` 防 GBK 控制台崩 emoji。
5. **Windows `MAX_PATH` (260 字符) 与完整 DLL 闭包**：自测扫 120–300 字符中文/空格路径，并在仅含 `System32;Windows` 的纯净 `PATH` 下启动测试（防开发机 MinGW DLL 遮蔽漏打包）；用 `objdump -p` 递归收集所有传递依赖 PE DLL。


---

## 补充专题：Windows 交叉编译环境治理、链接符号冲突排障与可复现构建 SOP

在 Windows 主机上同时驾驭 **devkitA64（GCC 16/Newlib）+ Clang 22（ThinLTO）+ MinGW-w64（Windows 辅助工具）+ Docker 隔离容器 + PowerShell 5.1 / MSYS2**，如果缺乏严密的环境纪律，一半时间都会消耗在“为什么昨天能编今天找不到头文件 / 为什么链接报奇怪的重复或缺失符号”。本节提供跨项目沉淀下来的硬核工具链排障手册。

### 一、Windows PowerShell 5.1 与 `.cmd` 脚本 5 条铁律

1. **绝不在 PowerShell 5.1 中使用 bash 语法**：PS 5.1 不支持 `&&`、`||`、`head -n`、`tail -n`、`rm -rf` 或 POSIX 引号转义；依赖串联用 `;` 并检查 `$LASTEXITCODE` 或 `$?`。向 Python 传递多行脚本一律使用单引号 here-string **`@' ... '@ | python -`**，彻底杜绝双引号与反斜杠转义灾难。
2. **便携入口 `.cmd` 必须纯 ASCII + CRLF**：`AC-SWITCH DATA-05` 实证，含 UTF-8 中文且用裸 LF 换行的 `.cmd` 批处理在 Windows `cmd.exe` 下会被直接读成命令乱码导致双击打不开！所有中文提示应放在 GUI/EXE 内部，`.cmd` 只负责安全加引号调用目标进程并打印退出码。
3. **非 ASCII / 中文与空格路径的终极解**：在中文 Windows（控制台 `65001`、系统 ACP `936`）下，`std::filesystem::path(std::string)` 必炸！Windows 工具统一使用 `-municode` `wmain` 接收 UTF-16 参数转 UTF-8，核心库统一走 `std::filesystem::u8path`（详见第 15 章）。
4. **严格隔离工具链 `PATH`**：不要把 devkitPro、MinGW-w64、Python venv、Docker 与不同版本 LLVM 全部塞进全局 `PATH` 混用！如 `FH1_SWITCH` 一样把特定上游工具链锁在项目独立 Docker 镜像内，或者在构建脚本入口显式设置局部环境变量；发包验证 Windows EXE 时则专门在**纯净 Windows-only `PATH`** 下跑自检，确保没有偷偷依赖本机某处碰巧装着的 DLL。
5. **警惕递归扫描卡死与构建目录污染**：Windows Defender 与海量生成文件（如 `FH1_SWITCH` 的 `ucode/*.json`）会让朴素 `Get-ChildItem -Recurse` 或 `os.walk` 直接超时。所有自动化巡检脚本必须显式跳过 `.git`/`build`/`out`/`ucode`/`generated`/`node_modules` 并限制遍历深度。

### 二、CMake 与交叉链接 6 大高频故障速查表

| 报错特征 / 症状 | 根本原因 | 标准一步修复 |
| --- | --- | --- |
| **加了 `--sysroot` 后找不到 `<vector>` / `<cstdint>` 等 C++ 标准库头** | devkitA64 工具链目录结构特殊，显式 `--sysroot` 会打断 GCC 内置 C++ 头搜索路径 | 去掉 `--sysroot`，仅通过 `-I.../aarch64-none-elf/include` 等方式按需补充搜索路径 |
| **MSYS2 下 CMake Unity Build 报找不到 `/e/...` 路径** | Unity 生成的聚合文件混用了 POSIX 盘符路径与 Windows 编译器 | 构建参数强制加 `-DBRLS_UNITY_BUILD=OFF`（或对应目标关闭 `UNITY_BUILD`） |
| **`aarch64-none-elf` 链接出 `DT_TEXTREL` 或 `DT_RELR`** | 某些 `.c`/`.o`/汇编未带 `-fPIE`，或用了新式压缩重定位节 | **编译和链接双端统一强制 `-fPIE`**；构建后用 `readelf -dW` 自动断言 `0 DT_TEXTREL` 与 `0 DT_RELR` |
| **明明写了替换函数，运行期还是跳进了 `libdeko3d` / `libnx` 原实现** | 弱符号覆盖顺序错、LTO 内联/裁剪了弱定义、或符号名被 C++ mangle | 用 `nm -n` 确认覆盖符号在最终 ELF 中是强定义 **`T`**（而非 `W`/`t`），必要时改用显式链接器参数 `-Wl,--wrap=<sym>` 并提供 `__wrap_<sym>` / `__real_<sym>` |
| **`al::tss::tss()` 或线程 API 诡异返回失败码（看似 TLS 槽位耗尽）** | `DIRT2` 经典大坑：静态链接进了 Mesa 的 `threads_posix.c.o`，其 C11 `thrd_success=0` 与工具链 `thrd_success=4` 冲突！ | **先查符号归属再写 hack！** 用 `nm` 定位冲突目标文件，再用 `objcopy --redefine-syms` 将冲突库的 26 个 C11 线程符号私有重命名为 `<proj>_mesa_*` |
| **生成代码全量开 ThinLTO 爆内存或反而变慢** | 数百个重编译分块同时 LTO 会压垮链接器，且冷块内联无收益 | 先做 `PC` 采样圈定 **Top-95 最热分块**（`DIRT2`），仅对热块开 Clang 22 ThinLTO；并如实对比最终帧率（`FH1` 生成码全局 ThinLTO 实测仅 `−0.3%`） |

### 三、大型静态重编译项目分块构建与 `--wrap` 拦截治理

当你的项目包含数百个自动生成的 `.c`/`.cpp` 文件（如 `DIRT2` 或 `FH1_SWITCH`）以及十几个第三方静态库（`SDL3`/`DXVK`/`Mesa`/`OpenAL`/`libmpv`/`curl`/`mbedtls`/`borealis`）时，建议执行以下治理规范：
- **把“上游原码”与“Switch 覆盖实现”彻底分目录**：像 `FH1_SWITCH` 的 `projects/switch-platform/src/fh1_switch_audio_update.cpp` 与 `fh1_switch_scene_cull.cpp` 一样，所有 Switch 专属调优放在独立目录，升级上游 commit 时只需最小化核对钩子签名（有 `guest_code_size + FNV-1a hash` 双校验兜底！）。
- **维护一份集中化的 `--wrap` 清单与原因注释**：每增加一个 `-Wl,--wrap=`（如 `nvGpuChannelGetErrorNotification`、`dkCmdBufBindStorageBuffers`、`dkCmdBufBindBlendStates`、`PipeNop`），必须在注释中写明**底层库版本、故障汇编证据、以及升级库版本后何时可以移除**，杜绝变成没人敢动的神秘魔法。
- **自动检查 `UNDEF` 与重定位体积**：发包脚本自动跑 `nm -u`（确保零未定义残留）与 `aarch64-none-elf-size -A`（监控 `.data`/`.rela.dyn` 异常膨胀，防止类似 `PPCFuncMappings` 独占 `16.4 MB` 却浑然不觉）。
