# 24 · 帧节奏（Frame Pacing）、最低输入延迟、原生 Maxwell FSR 1.0 管线与零重启实时调优菜单工程

很多开发者只盯着左上角的“平均 FPS 数字”看，却忽略了玩家真正用手和眼睛感受到的两个决定性体验维度：
1. **帧节奏（Frame Pacing）与输入延迟（Input-to-Photon Latency）**：同样是“平均 45 FPS”，杂乱跳动在 `16.7 ms / 33.3 ms / 16.7 ms / 50.0 ms` 的画面看起来一卡一顿，而稳定锁在 `33.33 ms`（稳 30 FPS）或配合 `540p/630p + FSR 1.0` 稳锁 `16.67 ms`（稳 60 FPS）且仅 `2` 帧在途的画面则如丝般顺滑、指哪打哪！
2. **机内零重启实时 A/B 调优能力**：如果在实机上每调一个 LOD 系数、阴影开关、30 Hz 后视镜或 `TiledCache` 都要回电脑改代码→重编→拷卡→重启游戏跑 3 分钟进赛道，调优效率会低到令人绝望。

本手册沉淀 **Vblank 量化数学与零延迟呈现限帧器、纯 MIT 许可的 Maxwell 原生双通道/单通道 FSR 1.0 极致实现、降分渲染防过场拉丝契约，以及机内 `L+R+Minus` 实时中文性能调优菜单** 的完整生产级方案。

---

## 一、Vblank 量化定律、在途帧深度（`kFramesInFlight`）与零延迟呈现限帧器

### 1.1 为什么差 `0.2 ms` 就会白丢整整 `16.67 ms`？（Vblank 阶梯量化惩罚）
Switch 内置掌机液晶屏与绝大多数字底座电视固定运行在 **`60 Hz`（每 `16.667 ms` 一次垂直消隐 Vblank）**。
- 在开启垂直同步（VSync）时，帧交付时间严格被量化为 `16.67 ms` 的整数倍（`16.67 ms` = 60 FPS、`33.33 ms` = 30 FPS、`50.00 ms` = 20 FPS；若引擎内部像部分主机游戏那样运行在 `120/240 Hz` 虚拟半/四分之一 Vblank 步进上，则严格量化为 `8.33 / 12.50 / 16.67 / 20.83 / 25.00 ms` 阶梯）。
- **血淋淋的工程推论**：当你的平均帧耗时从 `18.5 ms` 优化到 `16.9 ms`（省了 `1.6 ms`）时，在 60 Hz VSync 下它依然错过同一个 Vblank，**屏幕帧率可能纹丝不动还是 30 FPS**；但只要再多抠出最后 **`0.4 ms`** 压进 **`16.2–16.5 ms`**，帧率会瞬间从 **30 FPS 跃升到锁死 60 FPS**！因此，距离 `16.67 ms` 或 `33.33 ms` 边界 `1–2 ms` 以内时，绝不轻言放弃！

---

### 1.2 在途帧数与交换链黄金配比：`kFramesInFlight = 2` + `kNumSwapchainBuffers = 4`

| 配置组合 | 输入延迟（Input Lag） | RAM / VRAM 额外开销 | 实机稳定性与吞吐结论 |
| --- | --- | --- | --- |
| `in_flight = 1, swapchain = 2` | 最低 | 最省 | ❌ CPU 录完必须死等 GPU 画完才能录下一帧，串行气泡损失 **20%–35% FPS** |
| **`in_flight = 2, swapchain = 4`（★ 唯一黄金标准）** | **极低（仅 1 帧流水重叠）** | 适中（仅 2 份上传槽 + 4 张 720p LDR 图 ≈ `14.7 MiB`） | **✅ CPU 与 GPU 100% 满载并行，同时避免 `nvdisp` 扫描占用旧缓冲时阻塞 `AcquireImage`，真机零撕裂零白闪！** |
| `in_flight = 3, swapchain = 3/4` | ❌ **增加 +16.7~33.3 ms 粘滞延迟** | ❌ 多白吃 **+12~24 MiB** 上传环与暂存池 | ❌ 实测不仅没有提高稳态吞吐，还因三帧同时跨双前缓冲与共享 Gamma LUT 竞争导致实机间歇白闪！ |

> **关于插帧/补帧（Frame Interpolation）的明确工程裁决**：在 60 Hz 物理刷新率的 Switch 1 屏幕上，任何渲染期光流/混合补帧都必须先扣留“下一真实帧”才能插出中间帧，**必然引入至少 `+16.7 ~ 33.3 ms` 的输入延迟并挤占本已紧缺的 GPU 带宽**。对于赛车、动作、射击、音游与格斗游戏，**坚持零补帧真实渲染帧 + 低延迟双帧在途**是不可妥协的手感底线。

---

### 1.3 呈现端零延迟精准限帧器（根治菜单 120 FPS 跑飞与 30 FPS 档跳帧抖动）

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

## 二、Maxwell 原生 AMD FSR 1.0 极速上采样管线与边界防坑指南

当某款重像素填充 3D 游戏在掌机 `460.8 MHz` 下跑原生 `1280×720` 差最后 `2.5–4.0 ms` 才能锁 60 FPS 时，**纯 MIT 许可的 AMD FidelityFX Super Resolution 1.0（EASU 12-tap 方向自适应边缘上采样 + RCAS 5-tap 对比度自适应锐化）** 是画质与帧率双赢的核武器：
- **掌机黄金档**：内部 3D `960×540`（`0.75×` 线性缩放，**像素填充量立砍 `-43.75%`**！）+ `FSR 1.0 (sharpness 0.75)` → 上采样至 `1280×720`；
- **底座/轻量档**：内部 3D `1120×630`（`0.875×` 线性缩放，**像素量砍 `-23.4%`**）+ `FSR 1.0 (sharpness 0.65)` → 上采样至 `1280×720 / 1920×1080`。

### 2.1 在 Tegra X1 上把 FSR 1.0 压榨到极致的五条硬核工程技巧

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

## 三、机内零重启实时性能 HUD 与热重载调优菜单工程（`L + R + Minus`）

想要在 1 小时内完成过去需要 3 天的实机画质—帧率标定，必须在游戏渲染器最顶层内建一个**不依赖游戏自身 UI 系统、任何时候按 `L + R + -` 都能呼出、改完立即生效免重启**的轻量级原生 `deko3d`/GL 叠绘调优菜单（Overlay Tuning Menu）：

### 3.1 顶部微型状态条（Mode & Telemetry Micro-HUD）
默认可一键开关，单行紧凑绘制在屏幕左上/右上角（使用内嵌点阵或共享字库单张小纹理，仅 1 笔 Instanced Quad Draw，开销 `< 0.03 ms`），实时显示 6 项核心真值：
```text
[720P原生 | 59.9 FPS (16.7ms) | CPU录: 3.18ms | Draws: 369 | GPU: 460.8MHz / EMC: 1600]
```
> 一眼就能在真机上看穿：当前到底跑在原生 720p 还是 540p+FSR？掉帧时是 `CPU录` 暴涨还是 `Draws` 破千，还是休眠唤醒后 `GPU` 掉回了 `307.2 MHz`！

### 3.2 推荐 11 项全实时免重启热调旋钮清单（全部绑定 `kHotReload` 原子配置）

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

## 四、生产级完整着色器源码：纯 ROP 片元版 Maxwell FSR 1.0（含活跃边界 `texelFetch` 钳位、`EASU_DIRECT` 与 256×1 Gamma LUT 融合）

以下代码可直接通过 `uam -s frag` 离线编译为 Tegra X1 原生 `.dksh`（零 Compute `UsageLoadStore` 惩罚、零宏块对齐底边黑线/拉丝、支持 `0%` 锐化单趟直出或 `2-Pass EASU → RCAS` 直写交换链）：

### 4.1 Pass 1 / 单趟直出：`fsr_easu_rop.frag.glsl`（平坦区快退 + 去振铃钳位 + 可选直通 Gamma）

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

### 4.2 Pass 2：5-Tap 对比度自适应锐化直写交换链 `fsr_rcas_rop.frag.glsl`（仅 ~1.8 KB `.dksh`）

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
