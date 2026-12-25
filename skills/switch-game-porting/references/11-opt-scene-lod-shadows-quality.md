# 场景裁剪、LOD、阴影、反射、FSR/DRS 与画质预设工程手册

当 CPU 提交与底层 Shader 管线已经理顺后，想在掌机 720p（3.2–3.5 GiB 可用 RAM、25.6 GB/s 带宽）上同时保住 **帧率与画质**，必须靠 **系统性的场景裁剪、远景 LOD、阴影/反射分级、DRS 动态分辨率滞后控制、以及经实机标定的多档画质预设**。

> **黄金法则（别只降世界分辨率！）**：`AC-SWITCH` 实测证明——如果离屏阴影（两张 `2048²`）、反射立方体（`512²` × 6 面）和 MSAA 后台缓冲仍然保持原尺寸，**就算把主视口降到 360p 帧率也几乎救不回来**。必须同步缩减离屏目标、反射频率、次级通道 LOD 与无效投射阴影的植被。

---

## 一、`AC-SWITCH` 渲染预算、DRS、阴影与反射优化体系

### 1.1 FSR / DRS 动态分辨率滞后与 E 轮后台目标瘦身
- **DRS 滞后门限（防呼吸闪烁）**：采用 **`8 / 90` 帧计数窗口**（快降慢升，防止分辨率每帧抽搐）配合 **`15.83 ms / 25.0 ms` 目标帧时间门限**，确保 60/30 FPS 档位平滑切换。
- **E 轮捕获目标降尺寸（E-round Capture Downsizing）**：按当前画质预设的实际容量分配后台渲染目标与捕获缓冲，而非一律按最高档开满，单这一项直接释放 **`−66.75 MiB` GPU 显存**。
- **`compact_live_scene`**：剔除不活跃或零贡献的实时场景条目，减少每帧遍历与裁剪成本。
- **HUD 原生分辨率分离**：无论世界渲染分辨率动态降到多少，HUD/字幕/UI 始终锁死在原生 `1280×720` 输出，保证文字锐利不糊。

### 1.2 裁剪缓存、植被与反射优化矩阵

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

## 二、`FH1_SWITCH` 原生场景裁剪与 4 档 Switch 画质预设

### 2.1 生产源码模板：`fh1_switch_scene_cull.cpp`（主视角与次级反射差异化 LOD）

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

### 2.2 `FH1_SWITCH` 4 档运行期预设与热键体系

所有预设统一支持 **`L + R + DPad`** 组合键在游戏运行期实时切换（无需重启！），且固化了已证实无白闪、最优吞吐的硬接线 CVar（`deko3d_direct_ubo=0`、`gpu_record_thread=0`、`d3d_slice=0`、`tiled_cache=0`、`kFramesInFlight=2`、`kNumSwapchainBuffers=4`）：

| 预设档位 | 分辨率策略 | `lod_distance_scale` | `secondary_lod_scale` | `small_cull_px` | 音频/贴图与适用场景 |
| --- | --- | --- | --- | --- | --- |
| **Quality / Native 720p** | 原生 `1280×720` | `1.0` | `2.0–2.5` | `0.0`（关） | 全画质基准、截图对比与底座模式 |
| **Balanced 720p** | 原生 `1280×720` | `1.2–1.5` | `2.5` | 适度开启 | 日常掌机兼顾清晰度与稳定帧率 |
| **Performance 720p** | 原生 `1280×720` + 严格Mip保护 | 较高 LOD 提前 | `2.5–3.5` | 较高剔除阈值 | `audio_update_interval=3`（≥15 Hz），主攻 48–60 FPS |
| **60fps_540p（可选）** | `scene_size=960×540` + **`skip_opening_movies=1`** | 积极 LOD 提前 | `2.5–4.0` | 最高不超过 `40.0`（典型 `~34.0`） | 仅在跳过开场 Bink/WMV 过场时启用（避开 0.75× 坐标裁剪 Bug！） |

> **贴图上限 Mip-0 保护铁律**：启用掌机 `max_tex_size=512` 省显存前，**必须同时校验 `mip_filter != kBaseMap && mip_page != base_page && mip_min_level == 0`**（Pass 24 曾回退、Pass 31 加固），否则会把 HUD 与赛道护栏直接破坏成 **4 块彩虹雪花与斑马条纹**！

---

## 三、`DIRT2` 9 份 EGO XML VFS 覆盖与 Wave 1–5 实测演进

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

#### Battersea 8 车赛道 Wave 1–5 联合战果
- **基线**：`14.99–15.61 FPS`（`draws ≈ 848`）
- **Waves 1–3**：`30.93–31.67 FPS`（Smart-TSO + Pure SSA + 早期原生 hooks + 基础 XML 覆盖）
- **Waves 4–5**：**`45.5 avg / 54.9 peak FPS`**（**Draws `848 → 405–593` [−44%]**、常量提交 **−65%**、粒子 VB **−68%**、`shadow_write.h` WC 拷贝 **−92.2%**、Wave 4 零锁 `to_host()` + Top-95 ThinLTO）

---

## 四、`RealRacing3-switch` RC4 加密 Plist 调优与 `CAR_LOD_MAPPING` 反转陷阱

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

## 补充专题：画质—帧率平衡设计哲学与“零闪烁”预设标定流程

把一款 PC 或主机 3A/赛车游戏调校到 Switch 720p 流畅且耐看，靠的不是“把所有选项一刀切调最低（糊成马赛克）”，而是**按人眼敏感度与 Tegra X1 带宽代价重新排序渲染预算**。以下是本工作区四个成功标定多档预设的项目（`AC-SWITCH`、`FH1_SWITCH`、`DIRT2`、`RealRacing3-switch`）共同总结出的**性价比排序表**：

### 一、Switch 720p 渲染减负“性价比金字塔”（从最该先砍到最后才碰）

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

### 二、构建“可实时切换且零副作用”的预设系统规范

1. **预设间绝不触发长达几十秒的着色器重编**：借鉴 `RealRacing3-switch` q27 的教训（切整个 `xtralto` 档触发 42 s+ 着色器重编卡死，改单项 `AA_LEVEL=4` 瞬间生效！）。把运行期热切参数限制在**分辨率缩放、LOD 缩放系数、剔除阈值、音频降频间隔、后处理开关**等无需重构管线的变量上。
2. **明确分离“底座 / 掌机”与“标准频 / 超频”**：每一档预设的文档说明里必须写清**对应的实测 GPU/CPU 频率、平均 FPS、1% Low、以及真实画面分辨率**（如 `AC-SWITCH` 15 车 Spa TV1：`17.50 / 28.32 / 17.93 FPS`）。绝不把“超频 768 MHz 跑出来的帧率”悄悄标成默认掌机成绩。
3. **注意过场视频与 UI 的坐标系保护**：如果某档位把 3D `scene_size` 缩小到 `960×540`，必须验证 **2D Bink/WMV 过场视频、暂停菜单、以及触控热区**是否仍按 `1280×720` 正确映射！否则就会重现 `FH1` Pass 16 的 `1.333×` 放大裁剪与 L 形残影边界。
4. **给远景剔除加上“滞后/近距保护”防闪跳（Pop-in）**：`FH1` `SmallDistantBoxCulled` 严格锁定主视角 `22 m`（次级 `8 m`）内绝不剔除，并只使用包围盒最近点投影；`AC-SWITCH` DRS 采用 `8/90` 非对称快降慢升窗口。所有裁剪优化在静止截图外，**必须加测高速动态行驶回放**，确保没有烦人的边缘闪烁与物体突现。


---

## 补充专题：四大项目完整画质—性能参数矩阵对照速查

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
