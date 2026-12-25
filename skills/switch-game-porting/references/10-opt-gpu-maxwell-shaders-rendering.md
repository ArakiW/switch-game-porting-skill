# GPU、Maxwell 架构、Shader 翻译与渲染提交深度优化手册

本手册完整记录 各移植工作区 各项目在 **Tegra X1（GM20B Maxwell，256 CUDA Cores，25.6 GB/s LPDDR4 共享带宽）** 上的 GPU、着色器、带宽、命令提交、颜色管线与闪屏排障实战。包含 `FH1_SWITCH` **Pass 1–32 完整演进编年表**、上游 `pinyon-shift` `PB-0..10` 命令录制优化、`DIRT2` `shadow_write.h` **逐字生产代码**、`LaTale-Switch` `framebuffer_layout.cpp` **NEON `vld1q_u8_x4` 逐字生产代码**，以及 `RR3`/`WANGAN`/`AC-SWITCH`/`ani-switch` 的关键 GPU 实战记录。

> **Tegra X1 三大物理定律**：
> 1. **带宽是头号杀手**：25.6 GB/s 共享内存带宽同时喂 CPU、GPU、Display Controller 与 NVDEC。每省掉一次全屏 `RGBA16F` 读写或一次无意义的写合并（WC）全量拷贝，收益远大于减少几千个顶点。
> 2. **GPR 寄存器压力直接决定占用率（Occupancy）**：Maxwell SM 每个 Warp 的并发数受限于最大 GPR 数量（如 `<=32 GPR` 档位并发远高于 `>=64 GPR` 档位）。把大型统一 Uber-Shader 拆成低 GPR 专精变体，常常直接带来 **2× 帧率翻倍**。
> 3. **硬件缓存/压缩/屏障必须严格对齐**：`HwCompression`、`DiscardColor`、`TiledCache`、`DkBarrier` 与 inline `CB_DATA` 推送若出现哪怕一处同步缺口，就会在真机上爆出“模拟器完全正常、实机纯白闪屏”的致命缺陷。

---

## 一、`FH1_SWITCH` Pass 1–32 完整演进编年表（实机与模拟器双轨验证）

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

### 1.1 `FH1_SWITCH` Maxwell 着色器优化核心技法（`fh1_spv_to_glsl.cpp`）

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

### 1.2 上游 `pinyon-shift` GPU 命令录制优化（`PB-0..10`：`2,900 → 1,550 ns/draw`）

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

## 二、`DIRT2` 动态缓冲写合并（WC）拷贝优化：NEON 64B Quiet-NaN 哨兵差异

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

## 三、`LaTale-Switch` 720p 软件光栅帧缓冲 Block-Linear NEON 加速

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

## 四、其他四大项目的 GPU 与着色器专项优化

### 4.1 `RealRacing3-switch`（1,082 个着色器注入与菜单 24→60 FPS）
- **1,082 个 Shader 注入与 3D-only Pass Gate**：将原生 GLES 着色器离线/加载期注入 Switch 适配版本，并加 **3D-only Pass Gate**，确保昂贵的后处理只跑在主 3D 渲染通道，绝不误伤 2D UI 界面。
- **高画质低带宽后处理组合**：**FXAA + SSAO + SSR + Bloom + FP16 CAS（Contrast Adaptive Sharpening）+ 16× AF**。在 Tegra X1 上 `16×` 各向异性过滤对于低视角赛道沥青观感提升极大且开销极低，而 FP16 CAS 在保持清晰度的同时减轻带宽压力。
- **菜单帧率飞跃**：排查出菜单期无效重绘/同步开销并修复后，菜单从 **`24 → 60 FPS`**。

### 4.2 `WANGAN_SWITCH_STARTER`（`.dksh` 去重与 Mesa CSO 两行修复）
- **`.dksh` 着色器二进制去重**：街机 `WMN5r` 存在大量语义完全相同的 Cg→GLSL→DKSH 变体。按编译后指令内容去重后，着色器数量从 **`833 → 410`（−50.8%）**，直接节省 **−27.5% VRAM** 与大量首次管线绑定开销。
- **Mesa CSO 两行关键修复**：针对 `mesa-switch` 常量/着色器对象（CSO）缓存中的状态误复用修复，消除切换赛道/车辆时的材质错乱与重复编译卡顿。

### 4.3 `AC-SWITCH`（`EASU_DIRECT` / 1× AA / 直出 720p Tonemap）
- **`EASU_DIRECT`**：当 FSR 锐化设置为 `0%` 时，彻底省掉第二遍 RCAS 锐化 Pass，直接输出 EASU 结果。
- **1× AA 直出路径**：跳过昂贵的 MSAA Resolve（多倍采样解析在带宽受限的 Tegra X1 上成本极高）。
- **直接 720p Tonemap**：直接在原生 720p 交换链目标完成色调映射，消除额外的全屏中间渲染目标读写。
- **`DrawTextureSnapshot` 缩减**：绘制快照次数从 **`31 → ≤13`**（−58%+），大幅降低绑定/切换开销。
- **警示（`mediump` 伪优化）**：曾有一次 shader 编译器安静地接受了 `mediump` 修饰符，但**最终生成的 Maxwell 机器码仍是完全相同的 FP32 指令**。任何精度降级优化都必须核验最终反汇编指令与实机 GPU 时间。

### 4.4 `ani-switch`（NVDEC 硬件解码 3 错降级至 4 线程 NEON）
在视频播放器中，Tegra X1 硬件解码器（NVDEC）遇到异常编码档位（如 Hi10P 或畸形码流）时可能连续报错甚至挂死。实现 **NVDEC 连续报错 3 次自动无缝降级至 4 线程 NEON 软解**，兼顾常规 H.264/HEVC 的超低功耗硬解与冷门番剧的 100% 稳定播放。


---

## 补充专题：实机纯白闪屏、撕裂与 GPU 挂死“六步法”终极排障手册

在跨项目实机调优历程中，最折磨人、也最具 Switch 实机特征的故障，莫过于 **“在 Ryujinx / Eden / Citron 模拟器上跑 10 分钟丝滑完美，一装上真机就间歇性右半屏纯白、全屏纯白无 HUD、或卡死在 `nvGpuChannelAppendEntry` 超时”**。本节把 `FH1_SWITCH` Pass 19–32 与 `DIRT2` `deko3d` 实战中用血泪换来的六步排查法固化下来。

### 一、纯白闪屏 / 撕裂五大根因快速定位表

| 闪屏视觉特征 | 高度嫌疑根因 | 立即验证的单变量开关 / 修复 |
| --- | --- | --- |
| **右半屏或右侧 2/3 间歇纯白** | ① `deko3d_direct_ubo=1` 绕过 `0x8e4` (`CB_DATA`) 未预热 C$/L2；② `DkBarrier_Fragments` 缺 3D WFI (`0x80000044`) 与 TEX 失效 (`0x800004a2`) | 强制设 `deko3d_direct_ubo=0`；3D resolve 改用 `DkBarrier_Primitives` / `Full` |
| **100% 全屏纯白且连 HUD 都消失** | 最终 LDR 交换链格式 `RGB10A2_Unorm` 开启了 `HwCompression`，或对其无条件发射 `dkCmdBufDiscardColor(0)`（`0x800003DE`） | 仅对 HDR（`RG11B10_Float` / `RGBA16_Float`）与 Depth 开 `HwCompression`；LDR 关压缩并守卫 `DiscardColor` |
| **偶尔单帧全屏亮爆/过曝闪烁** | ① 零拷贝 `exp_bias` 折叠误缩放了 Alpha 并跨帧泄漏；② `kFramesInFlight=3` 与双前缓冲/`gamma_lut_image_` 竞态 | 仅当 `eb == 0` 走零拷贝 resolve；加 `gamma_lut_mutex_`；回退 `kFramesInFlight=2` + `kNumSwapchainBuffers=4` |
| **画面正常但某个区域突然丢物体或泛白** | ① 死 Bloom 跳过计数阈值过宽（误砍真实非 bloom draw，如 `bsk=14`）；② CPU 写完常量/LUT 后未发 `dsb st` | 收紧 `bsk < 13u`；跨队列交接前补 `dsb st` 并拆分 `0x90110369` 异常路径 |
| **HDR 画面每秒钟剧烈黑白呼吸闪烁** | 异步亮度读回（如 `DIRT2_DEKO_ASYNC_EXPOSURE=1`）导致 ≥1 帧曝光反馈延迟 | 在真实硬件上默认关闭异步曝光读回，保持同步 `GetRenderTargetData` |

### 二、命令缓冲提交与写合并（WC）内存黄金纪律

1. **绝不要读取 WC（Write-Combined）映射内存**：WC 内存专为 CPU 顺序突发写 GPU 而设计，读取速度慢到令人发指（几十 MB/s 量级），在 WC 内存上做 `memcmp` 会把帧率直接打进地底！正确做法永远是在**普通可缓存内存（Normal Cacheable RAM）**维护 `shadow` 与 `baseline`（或如 `DIRT2 shadow_write.h` 使用 **64 B NEON Quiet-NaN 哨兵**），扫描差异后仅将真正脏的连续字节段顺序 `memcpy` 到 WC 映射。
2. **拆分 3D 与 Blit 命令缓冲（`cmdbuf_` / `blit_cmdbuf_`）并配 `4-buffer swapchain`**：让耗时的 3D 渲染与最终呈现拷贝解耦，但务必在两套缓冲交接处显式检查屏障、压缩状态与共享 LUT 的互斥锁。
3. **定期 `Gpu::checkpoint()` 防 `nvdrv` 通道超时**：`DIRT2` 证实单纯调 `deko3d` 原生 AutoKick 阈值（`1792` / 256）无法绕开 SDK 环形记账缺失引起的 `nvGpuChannelAppendEntry` 超时（`0xD5C`）；改为每 **16 个完成操作**显式走 `Gpu::flush(false)` 的 `checkpoint()` 才是根本解。
4. **控制 `WriteUboSlice` 粒度**：不要每次微调一个 `vec4` 就重新上传整个 `768 B` 常量块！像 `FH1_SWITCH` Pass 25 将切片缩至 **`16–64 B`**，配合解码器侧 shadow reg file 差异消元（消除 **~84%** 未变更 float 常量上传），能把总提交带宽直接砍掉一个数量级。
5. **在 `deko3d` / Vulkan 中谨慎评估 Bindless 与 `TiledCache`**：理论上的“现代 GPU 特性”放到 2017 年 Tegra X1 上常常适得其反（`FH1` 上 `TiledCache` 因 22–26 次往返净增 **+2.0–3.5 ms**，Deck 上 Bindless 反让提交从 `3.2→5.6 ms`）。每引入一项高级特性，必须用 `DkCounter_Timestamp` 记录**真机前后净差值**！


---

## 补充专题：`FH1_SWITCH` 与 `AC-SWITCH` 渲染提交与带宽账本对照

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

### 写给新人的“别再犯”GPU 调试备忘录
1. **如果某个优化在 RTX 4080 上是噪声（如 `FH1` PB-1.8a 隐式 2D LOD），不要急着删掉它**！同一项优化在带宽仅 25.6 GB/s 的 Tegra X1 和 Intel UHD 620 上往往是决定性的大赢家。反之亦然：在桌面高核 CPU 上很爽的双线程录制或 Bindless，到了 Switch 3 核上完全可能是负优化。
2. **任何涉及 `HwCompression`、`DiscardColor`、`DkBarrier`、`direct_ubo` 或 `TiledCache` 的改动，哪怕模拟器跑 100,000 帧完美无瑕，也绝不能跳过真机测试就宣布“白闪已修好”！** 诚实标注 `NOT_RUN_ON_DEVICE` 是保护用户与开发团队声誉的底线。
3. **每次排查渲染性能前，先确认是否忘了做“暂停画面对比”**——暂停时车不跑、物理不算、AI 不动，如果此时 GPU 仍高达 `66–71 ms`（如 `AC-SWITCH` 10-12 实测），立刻锁定离屏目标、阴影与后处理，别去物理线程里白找一天！


### 4.5 `FH1_SWITCH` Pass 34–37 进阶实证：无环状态机展平、按通道选择性 `TiledCache` 与动态环硬件 `CRC32C`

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
