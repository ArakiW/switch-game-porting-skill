# 04 · 图形后端、`libdeko3d 0.5.0` 汇编级硬 Bug、Mesa/DXVK/NVK 与色彩着色器

本文完整收录 各移植工作区 全部 Switch 项目的图形后端选型、M4-03 NVDRV 重大归因纠偏、**`libdeko3d 0.5.0` 实机 `--wrap` 修复源码**、Pass 32 实机右侧 2/3 白闪四根因、Mesa/EGL/GLES2/DXVK/NVK/VDFB/Borealis 驱动踩坑、`uam`/`SPIRV-Cross`/`gp4glsl` 编译器陷阱、色彩与阴影摩尔纹负控，以及跨项目实测帧率对照表。

---

## 一、Switch 五大图形后端深度选型矩阵

| 后端 | 代表项目 | 适用优势 | 核心限制与必做工程改造 |
| --- | --- | --- | --- |
| **`deko3d`（Maxwell 原生）** | `AC-SWITCH`, `FH1_SWITCH`, `DIRT2`（备） | 最低 CPU 提交损耗、精准控制压缩/描述符/屏障/RT 别名、零 GL 翻译层 | 必须修复 `libdeko3d 0.5.0` 的 6+ 处实机/汇编级 Bug；Eden/Citron 首提交崩 `maxwell_3d.cpp`，真 GPU 画素回读必须用 **Ryujinx Vulkan** |
| **Mesa Nouveau OpenGL / GLES2 (EGL)** | `RR3`, `dust2-switch`, `ani-switch`, `WANGAN` | 上手快、直接跑 GL/GLES/Borealis/Cg→GLSL、Eden/Citron/实机通吃 | CPU 驱动开销显著高于 `deko3d`；`eglCreateContext` share=`NULL` 缺陷；实机 NVN 禁 surfaceless；无 MSAA/AUX 需自建 VDFB |
| **DX11 → DXVK 3.1.1 → Mesa NVK 26.2.4** | `DIRT2`（主） | 完整覆 DX11 语义、运行期 DXBC→SPIR-V→NIR/NAK | Switch 1 必须关磁盘 shader cache；须重命名 `libvulkan.a` 内 26 个 C11 碰撞符号；易受 CPU 瓶颈限制 |
| **`block-linear-720p` 软光栅直出** | `LaTale-Switch` | `--wrap=nwindowConfigureBuffer/QueueBuffer` + 双线程 NEON 64B 打包，零 GPU 驱动风险稳 60 FPS | 仅适合 2D 精灵/UI 场景（512B 块加载 30→8 条指令，`prepare` 0.33 ms、`render` 3.72–5.79 ms） |
| **Switch 2 `NextGenVK` (`libnextgen`)** | `DIRT2` Switch 2 | 原生 Vulkan、1.7 GHz Cortex-A78C、6 核 | NRO 与 Switch 1 完全不兼容（`Dirt2.nro` 163 MB 为 Switch 2 专版！） |

---

## 二、`libdeko3d 0.5.0` & Tegra X1 实机硬 Bug 与 M4-03 归因纠偏大全

### 2.1 M4-03 重大归因纠偏：绝勿盲目怪模拟器 "NVDRV STUBBED"（`WANGAN`）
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

### 2.2 `libdeko3d 0.5.0` 实机 `--wrap` 修复源码（`FH1_SWITCH/projects/switch-platform/src/deko3d_command_processor.cpp:398-466`）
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

### 2.3 `libdeko3d 0.5.0` 另四项致命硬件 Bug 与 Pass 32 右 2/3 白闪合修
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

## 三、Mesa / EGL / GLES2 / DXVK / NVK / VDFB / Borealis 踩坑全集

### 3.1 Switch Mesa / EGL / GLES2（`RR3`, `dust2-switch`, `WANGAN`）
- **禁同进程 `consoleInit/Exit` → EGL**：实机必崩 **`0x2B59` `BadGfxDequeueBuffer`**（`RR3` 0.18.3–0.18.7，即使 `envSetNextLoad` 也复用同进程）。
- **实机 NVN 禁 surfaceless `eglMakeCurrent`**：模拟器/软件 Mesa 能过，**真机 NVN 内核级崩溃**！在无上下文时让 `__wrap_glGetString` 直接返回 `"OpenGL ES 3.2 Mesa 20.1.0-rc3"` 与 `"OpenGL ES GLSL ES 3.20"`。
- **`GL_RENDERER` 身份伪装**（`RR3`）：原生 `"nouveau"/"NV120"` 被 `0x12afd94` 判为 GPU ID `0` 卡死加载屏；伪装 `"PowerVR Rogue GE8320 (Mesa 20.1.0-rc3)"` 得 ID `4`！
- **Switch Mesa `eglCreateContext` 共享上下文 Bug**（`WANGAN`）：原库传 `NULL` 致子上下文看不到主纹理 → 用 ABI 严格一致的 `libEGL-share.a` 替换 711 个成员中的 1 个。
- **Owned VDFB**（`WANGAN`）：Switch EGL 仅 7 个非 MSAA 且无 AUX 配置，原生 `glAccum` 失效 → 建共享 `DrawableStorage`（152 B/px，10 FBO，4× MSAA + FP32 ping-pong accum）+ `wangan_vdfb_is_owned_name()` 防 guest FBO ID 撞车。
- **Mesa CSO 顶点缓冲空指针崩溃**（`WANGAN`）：`pipe_vertex_buffer_unreference()` 后漏 2 行 `memset` `vertex_buffer0_current`，致 meta save/restore 时 `is_user_buffer=true, user=NULL` 崩 Nouveau。
- **其他 GL 契约**：`VI 0x1272 AlreadyOpened`（EGL 打开默认 NWindow 后禁再调 `viOpenDefaultDisplay`）；`glBufferData(size>0, NULL)` 合法不可拒；`glGetTexParameteriv` 须白名单定长 `pname` 防栈 `values[4]` 溢出；`glDepthRangedNV` 拒 `-0`/Inf/NaN。

### 3.2 DX11 → DXVK 3.1.1 → Mesa NVK 26.2.4（`DIRT2`）
- **Switch 1 必关磁盘 shader cache**：`DXVK_SHADER_CACHE_PATH=""`、`MESA_SHADER_CACHE_DISABLE=true`（并发写 SD 卡死启动；另加 DXVK LUT 越界解析保护防强启后 `XFB count=1.2e9 → bad_alloc`）。
- **`ResizeTarget` 缩放 Bug**：`ResizeBuffers(0,0)` 在固定 1280×720 NWindow 上误缩为 256×256 → 保留虚拟渲染分辨率。
- **曝光环振荡修复**：16 深 1×1 RGBA16F 滞后 406–708 ms → `DIRT2_DX11_FRESH_EXPOSURE=1` 读最新暂存纹理（仅 `0.008–0.014 ms`）。

### 3.3 Borealis UI 踩坑（`ani-switch`）
- **禁 `brls::TabFrame`**：切页释放旧视图且实机原生崩溃（v20.11），改用自定义持久缓存 `TvShellActivity`。
- **禁 `setImageFromRes("")`**：在 `performSyncTasks` 调 `romfs::get("")` 崩。
- 高亮背景忽略 alpha 变纯紫块 → `setHideHighlightBackground(true)` 改边框/高度高亮；`Box::addView` 破坏 z-order；`stb_image` 不解 WebP（转 JPEG）；异步 `ImageLoader` 必挂 `weakLife()`；Logger API 为 `warning` 非 `warn`。

---

## 四、`uam` / `SPIRV-Cross` / Cg 着色器坑与色彩管线排障

### 4.1 编译器陷阱汇总
- **`uam` 提前 `return` → Maxwell `PRET` 崩 Citron `0xC0000005`**：改结构化 `if / else if / else`（`PRET` 1→0）。
- **`uam 1.1.0` 拒全部 3 种 FP16 扩展，且 `mediump` 与 FP32 生成逐字节相同指令**（`AC-SWITCH`）。
- **`invariant` 修饰 FS 输出禁用 FFMA**（膨胀 +11–14% SASS，`FH1` Pass 31a 剥离）。
- **`textureGrad(sampler3D)` 被 `uam` 降级为损坏的 126 指令 1,344 B `SHFL` 循环**（绿屏+4×带宽，`FH1` Pass 31f 改 `textureLod(..., 0.0)`）。
- **`SPIRV-Cross` 须在 SPIR-V 阶段修补 `std140` 偏移**（`uam` 缺 `GL_EXT_scalar_block_layout`）。
- **`dFdx`/`dFdy` 必提至 `discard`/分支前**配 `textureGrad()`；D3D9 `VPOS` 减 `0.5`；Cg `gp4glsl.py` 修 `\nEND` 误截 `\nENDIF`/`\nENDREP`（12 shader）、带括号单目负号 `-{0.5}.x`、`SEQ.F` 精确 `equal()`、`LIT.F` `pow(0,<=0)` 未定义。

### 4.2 色彩管线与阴影摩尔纹负控（`AC-SWITCH`, `RR3`, `DIRT2`）
- **镜面二次色调映射**（`AC-SWITCH` 23C）：镜面贴图已属显示域，再进主 tonemap 会双重压暗 → 先调 `display_surface_to_scene()` 反演曲线。
- **自发光洗亮暗部内饰**（25B）：14 族 AC 着色器须乘 `texel.rgb`（`u_emissive.rgb * texel.rgb`，影响 79 车 / 107 材质）。
- **环境光半球衰减**（25A）：仅对 ambient 乘 `clamp(n.y*0.25 + 0.75, 0, 1)`（影响 165 车 / 422 材质）。
- **BC5 / `ksTyres` 法线**：原版 `ksTyres` 直接 `rgb*2-1`（不重构 `z`）；普通 RG 法线才重构 `sqrt(1-x²-y²)`。
- **品红对手车 Bug**（`RR3`）：DXT1/5 绿色通道归零 → 混合 DXT/ETC 包或 `<2 GiB` HD BC1/BC3 分卷。
- **D3D9 静态 BC2 / 单 mip BC3 UI**（`DIRT2` `deko`）：上传时解为 RGBA8 防矩形透明缺口；深度 Pass R32F 写 `vec4(1,0,0,0)*depth` 失效改 `vec4(depth)`。
- **阴影摩尔纹负控实验**（`AC-SWITCH`）：先做**原样替换负控**（0 像素差证明工具可信）→ 再关双级联阴影 → 条纹**仍存在**，成功证伪“纯阴影偏移”归因！

*(全部 Maxwell 着色器 6 路变体、分级 GS、动态 VB NEON 哨兵 Diff、双线程 `block-linear-720p` 打包与 Pass 1–32 完整帧率演进表见 [10-opt-gpu-maxwell-shaders-rendering.md](./10-opt-gpu-maxwell-shaders-rendering.md)。)*


---

## 补充专题：Maxwell（GM20B）渲染架构、多后端 Shader 转译与色彩管线调试指南

要在 Switch 上真正驾驭 `deko3d`、`mesa-switch`、`DXVK/NVK` 和 `uam`，不能把 GPU 当成一个黑盒 API 调用机，而必须理解 **Tegra X1 Maxwell 架构的几个硬物理特性**，以及不同源 API（DX9/DX11/Xenos/GLES/Cg）转译到 Switch 时的标准排障手册。

### 一、Tegra X1 移植开发者必须牢记的 6 个 Maxwell 硬件事实

1. **统一内存但带宽极其紧缺（25.6 GB/s LPDDR4）**：CPU、GPU、Display Controller 与 NVDEC 共同争抢同一条 LPDDR4 总线。任何一次不必要的全屏 `RGBA16F` 往返、MSAA resolve、WC 全量拷贝或 CPU 读回，都会同时拖垮 GPU 与 CPU 访存延迟。这也是为什么 `FH1_SWITCH` 把 `RGBA16F` 换 `RG11B10_Float`（带宽减半 + 2× ROP）、跳过零速度动态模糊（省 85–90 MB/帧）以及 `DIRT2` 上 NEON 哨兵差异（省 92.2% WC 拷贝）能立竿见影。
2. **寄存器（GPR）档位悬崖**：Maxwell SM 的活跃 Warp 并发数随着色器使用的最高 GPR 数呈阶梯跳水。`FH1_SWITCH` Pass 21–23 与 Pass 28 的实证表明：把臃肿统一 PS 拆分降到 `<=32 GPR` 档位（数量 +73%），以及把 209 GPR 的泛用 GS 分级压到 18–29 GPR，带来的提速远远超过在 CPU 端微调几十纳秒。
3. **Early-Z 与 `discard` / `KILLS_PIXELS` 的生死线**：只要一个像素着色器中残存哪怕一条未剥离的 `discard`（无论运行期是否走得到），硬件就可能被迫禁用 Early-Z 测试，对所有被遮挡像素白跑一遍完整片元计算！拆分出 0 条 `KILLS_PIXELS` 的 `PS_EarlyZ` 专精变体，是 Switch 实机直接翻倍帧率（11.1–13.5 → 23.0–25.6 FPS）的核心秘密。
4. **inline `CB_DATA`（`0x8e4`）与硬件缓存预热**：在 `deko3d` 下，绕过命令流内联常量推送改为直写 DRAM UBO 看似“省了一次 memcpy”，但在真实 Tegra X1 上反而跳过了 C$/L2 缓存预热并引入读写竞态，导致菜单 fence 飙升且画面半屏白闪。**永远在真机上实测微架构假设，不要只凭桌面 GPU 直觉推断！**
5. **物理内存 `HwCompression` 与 `DiscardColor` 的双刃剑**：硬件帧缓冲压缩对 HDR 中间目标与深度缓冲收益极佳，但对**最终用于显示/拷贝的 LDR `RGB10A2_Unorm` 交换链缓冲**一旦跨队列（`cmdbuf_` 与 `blit_cmdbuf_`）发生同步或 `DiscardColor` 误触，就会立即造成纯白无 HUD 闪屏。压缩策略必须建立清晰的白名单。
6. **Block-Linear（GOB）内存布局约束**：Tegra X1 显示引擎与高效纹理采样要求 Block-Linear（16 B Sector × 8 行 GOB）。当渲染目标高度很小（如 `h_blk <= 8`）时务必退回 `OneGob` 避免大幅 padding 浪费；而软件渲染游戏（如 `LaTale-Switch`）则必须用 NEON `vld1q_u8_x4` + 固定偏移 `vst1q_u8` 诱导编译器生成 `STP` 指令并配合脏列局部重排。

### 二、五大源着色器语言 → Switch（DKSH / SPIR-V）转译避坑表

| 源着色器体系 | 代表项目 | 常见转译路径 | 最容易爆的坑与标准解法 |
| --- | --- | --- | --- |
| **Xbox 360 Xenos ucode** | `FH1_SWITCH` | Xenos → SPIR-V/GLSL → `uam` DKSH | 隐式 2D LOD、超大通用 PS/GS 寄存器爆炸 → 按状态拆分 6 路 PS 变体 + 分级 GS；全量离线打包 `DKPK v2`（69.08 MB） |
| **PC D3D9 / D3D11 HLSL** | `DIRT2` | DXVK → SPIR-V → NVK | 磁盘缓存与 `rt::log` 抢 SD 卡死 + 断电撕裂 LUT → 禁磁盘缓存；动态大 buffer 用 NEON 哨兵差异上传 |
| **Android GLES 2/3 GLSL** | `RealRacing3-switch` | GLSL 变体注入/修补 → Mesa/EGL | 精度与内置变量差异、2D UI 被误套 3D 后处理 → 1,082 shader 定向注入 + 3D-only Pass Gate |
| **NVIDIA Cg（已停止维护）** | `WANGAN_SWITCH_STARTER` | Cg → GLSL → `uam` DKSH | 存在大量语义等价的冗余变体 → 按编译后机器码去重（`833 → 410`，−27.5% VRAM）+ Mesa CSO 两行修补 |
| **自研 GLSL（`deko3d`）** | `AC-SWITCH` | GLSL → `uam 1.1.0` DKSH | `uam` 接受 `mediump` 但仍生成 FP32；3 种 FP16 扩展均拒 → 务必核对输出反汇编，专注砍冗余 pass（`EASU_DIRECT`/1×AA） |

### 三、全图偏色、发灰、过曝与条纹/摩尔纹 7 步排查手册

当画面“看起来不对劲”时，**严禁按感觉逐车或逐场景手调亮度参数**（`AC-SWITCH GFX-02` 实证这只会造成无穷无尽的返工），必须沿着渲染管线逐级核对以下 7 个节点：

1. **对齐参考基准配置（`GFX-01`）**：记录 PC 参考端的准确启动配置、PP filter、时间、天气、FOV、曝光值与后处理补丁版本（如 CSP/Pure/LCS）。非同配置截图只看结构趋势，绝不做逐像素下结论。
2. **核查线性 / sRGB 边界**：确认颜色贴图是否以 sRGB 采样（硬件自动转线性）、法线/粗糙度/遮罩贴图是否保持线性采样（误开 sRGB 会导致法线向量全偏！）、交换链写入时是否重复做了一次 Gamma 编码（画面整体发白发灰）。
3. **追踪二次 Tonemap 陷阱**：`AC-SWITCH` 曾查出后视镜/反射画面已经过一次色调映射，回到主场景又再进了一次 tonemap！确认每个离屏通道进入合成前到底是 HDR 线性值还是 LDR 已映射值。
4. **排查通道互换（R↔B / BGRA vs RGBA）**：如 `FH1_SWITCH` Pass 16 修复的 R↔B 互换，在所有 DX/Xbox 360 移植中都极高频出现，用纯红/纯绿/纯蓝三角测试图一秒即可锁死。
5. **检查自发光材质公式**：若室内/内饰暗部异常发亮，检查自发光（emissive）是否漏乘表面基础纹理颜色。
6. **核实 `exp_bias` 与 Alpha 通道隔离**：任何曝光缩放操作只能作用于 RGB 三通道，严禁误缩放 Alpha 或在 `eb != 0` 时强走零拷贝快速路径（`FH1` Pass 27 血泪教训）。
7. **摩尔纹与条纹负控隔离（`GFX-03`）**：同一静止机位先跑一次**原样替换负控**证实捕获能逐像素重放，再按单开关逐一关闭 **阴影 → 高光 → 法线贴图 → Mip/各向异性过滤 → MSAA → 分辨率/FSR 上采样**，定位到唯一引发条纹的阶段后再动刀。


---

> **实操脚本级流水线指引**：关于全部 5 个项目（`FH1_SWITCH` `fh1_corpus_to_dkpk`/`fh1_spv_to_glsl`/`gen_builtin_shaders`/`prepare-fh1-shaders.ps1`/`PNYNSHPK`、`AC-SWITCH` `prepare_fsr_shaders.py`/`embed_shaders.py`/`embedded_shaders.h`、`DIRT2` `package_dx11_shaders.py`/`D2SP`/`shader_preload.cpp`/`build_deko_ffp_shaders.py`、`WANGAN` `build-all.sh`/`uam_build.py --emit-c`/`check_shidertab.py`/`drift_negative.sh`/`install-glsl-corpus.ps1`、`RealRacing3-switch` `next_shaders.cpp`）的**精确脚本路径、CLI 参数、二进制头与 9 道校验闸门**，请直接查阅 [16-operational-workflows-and-scripts-cookbook.md](./16-operational-workflows-and-scripts-cookbook.md)。
