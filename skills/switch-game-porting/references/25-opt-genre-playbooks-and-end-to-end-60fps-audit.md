# 25 · 全引擎与全品类 Switch 游戏通用优化处方（`deko3d` / OpenGL / Vulkan / Unity / Unreal / Godot / 自研 C++）及 60 项终极性能审计表

当一位开发者激活本 Skill 时，他的需求可能是“把一款 PC 老游戏移植到 Switch”，也同样可能是 **“我的 Switch 游戏已经能跑了，但帧率只有 18–28 FPS、进大图爆内存、转弯顿挫 200 ms、掌机发烫掉帧，该怎么系统性地把它优化到稳 30 / 稳 60 FPS？”**

本手册打破特定重编译项目的边界，按 **四大主流图形/引擎技术栈** 与 **五大典型游戏品类** 给出开箱即用的 Switch 专项优化处方，并在文末提供量产上线前必过的 **《Switch 游戏 60 项终极性能工程审计评分表》**。

---

## 一、四大引擎与图形技术栈 Switch 专项调优处方

### 1.1 原生 C++17 / `deko3d` / SDL3 自研与定制引擎栈（性能天花板最高）

| 调优层级 | 必做工程动作 | 预期量化目标 |
| --- | --- | --- |
| **编译器与链接参数** | `-O3 -march=armv8-a+crc+crypto -mtune=cortex-a57 -mtp=soft -fPIE -fno-math-errno -ffp-contract=off`；仅对 PC 采样前 20% 热点 TU 开启 Clang ThinLTO；冷慢路径一律挂 `[[gnu::noinline, gnu::cold]]` | 保住 `48 KiB` L1I 命中率，热循环吞吐 `+15%–35%` |
| **命令录制热路径** | 建立 **Zobrist / Epoch 管线与采样器记忆表** + **按脏槽位增量纹理绑定** + **16–64 B 小粒度 `0x8e4` (`CB_DATA`) 内联常量推送**（禁 `direct_ubo=1`） | 单笔 Draw CPU 录制单价压进 **`1.2 – 2.2 µs / draw`** |
| **GPU 驱动缺陷修补** | 必挂 `--wrap` 修补 `libdeko3d 0.5.0` 的 `BindStorageBuffers` 缺 `PipeNop` 与 `BindBlendStates` 错写 `dstAlpha`，提交前执行 `dsb st`，`3D` 纹理与小图强开 `DkTileSize_OneGob` | 零 SSBO 乱序、零 Alpha 混合失真、零实机右半屏白闪 |
| **显存与帧图** | 部署第 23 章三池隔离 `Deko3dSlabPool`；HDR 用 `RG11B10_Float` + `HwCompression`；仅对主 3D 720p 与多笔 UI 开启智能 `TiledCache` | 2× HDR ROP 填充率，零运行期 `nvMapCreate` 卡顿 |

---

### 1.2 OpenGL / OpenGL ES（Switch Mesa Nouveau）与 Vulkan（NVK / DXVK）栈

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

### 1.3 现代商业与托管运行时引擎（Unity IL2CPP / Unreal / Godot / Lua & 脚本 VM）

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

## 二、五大常见游戏品类“保 60 FPS”定制调优路线图

| 游戏品类 | 头号瓶颈特征 | 首选必杀组合拳 | 画质绝对保底项（别砍！） |
| --- | --- | --- | --- |
| **1. 3D 开放世界 / 拟真竞速** | 远景 Draw 破千 + 阴影/反射多遍渲染 + 流式切块尖峰 + 物理高频步进 | 次级通道 `secondary_lod=2.5–4.0` + 22 m 外小物体立体角剔除 + 30 Hz 后视镜/曝光 + 草丛去阴影（`-44%`）+ `RG11B10_Float` + 后台异步碰撞/贴图预取 | **近景 `<22 m` 车身/路面几何** + **`8×/16×` 各向异性过滤** + **精确固定物理时钟 + 原生 720p HUD** |
| **2. 3D 动作 / 射击 / 平台跳跃** | 角色蒙皮 + 多动态光源阴影 + 战斗特效粒子暴发掉帧 + 手柄延迟敏感 | `kFramesInFlight=2` 低延迟 + `PS_EarlyZ` + 按通道智能 `TiledCache` + 烘培静态光影（仅主角与 Boss 投射实时阴影）+ 半分辨率粒子限额 | **60 FPS 帧节奏稳定性** 与 **`< 50 ms` 输入响应**（宁用 `540p+FSR` 稳 60，不跑忽快忽慢的 42 FPS 原生！） |
| **3. 2D 精灵 / 横版动作 / 弹幕 / MMORPG** | 数千精灵 Alpha 混合带宽、大地图 PNG 解码峰值、富文本 UI 重排、软绘转 GOB | 图集按纹理合批（1000 精灵 → `< 15 draws`）或 `block-linear-720p` NEON `vld1q_u8_x4` + 脏列增量更新；`32×32` 瓦片流送（峰值 `1.11 MiB`）+ `64 MB` 硬上限 | **像素级原生 `1280×720` 1:1 点对点锐度**（严禁对 2D 像素画做非整数双线性糊化！） |
| **4. 策略战棋 / 模拟经营 / 多单位沙盒** | 上千单位 AI 寻路、状态轮询、小文件存档卡顿与 L1D 缓存未命中 | 热字段 SoA 剥离 + AI 分帧时间片轮转 + 空间哈希网格 + 45-tick 合并异步存档（`53.1 → 0.007 ms`） | UI 滚屏跟手度（60 FPS UI）与镜头缩放平滑度 |
| **5. 视觉小说 / 影音流媒体 / 工具客户端** | CJK 大字库吃光内存、高清视频软解烧 CPU、封面瀑布流卡主线程、SQLite `EIO` | 系统共享中文字库（省 `16–32 MB`）+ NVDEC 硬解（3 错自动切 4 线程 NEON）+ 4 线程异步封面池 + `24/6 MiB` HLS 双级环 + JSON 原子持久化 | 滚动列表零掉帧、音画/弹幕零抖动（`DanmakuClockSmoother`）、HOME 秒退不卡蓝灯 |

---

## 三、Switch 游戏端到端性能优化标准十步工作流（从 15 FPS 到稳锁 60 FPS）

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

## 四、《Switch 游戏 60 项终极性能工程审计评分表》（上线前逐条打钩）

### A. CPU、缓存与 3 核并发（10 项）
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

### B. GPU 录制与 Maxwell 着色器编译器（12 项）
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

### C. 帧图（Frame-Graph）、带宽与场景裁剪（10 项）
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

### D. 统一内存（3.2 GiB）、显存池与包体瘦身（10 项）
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

### E. SD 卡 I/O、流式加载与冷启动首帧（10 项）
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

### F. 帧节奏、低延迟上采样、热管理与科学评测（8 项）
- [ ] **F01**：在途帧与交换链锁定为 **`kFramesInFlight = 2` + `kNumSwapchainBuffers = 4`**，拒绝 3 帧在途粘滞延迟与补帧假帧。
- [ ] **F02**：`dkQueuePresentImage` 前已接入微秒级零延迟呈现起搏器（`16.60 / 24.95 / 33.25 ms`），菜单不跑飞 120 FPS、30 FPS 档节奏均匀。
- [ ] **F03**：若启用 Maxwell FSR 1.0，采用纯 ROP 片元着色器实现（无 `UsageLoadStore`）、带 `[0, active_size-1]` `texelFetch` 活跃边界钳位且支持 `0%` 锐化 `EASU_DIRECT`。
- [ ] **F04**：3D 降分辨率渲染与 2D 视频 / 开场画面 / HUD 原生 `1280×720` 完全解耦，UI 字体锐利且无视口裁剪或底边拉丝。
- [ ] **F05**：官方 `apmSetPerformanceConfiguration`（掌机 `0x92220007` `460.8 MHz` / 底座 `0x00020004` `768 MHz`）已在启动、休眠唤醒与 HOME 切回焦点时可靠重下发，且无 `FastLoad` 残留。
- [ ] **F06**：内置零重启实时性能微 HUD 与热键调优菜单（`L+R+Minus`），预设切换不触发长耗时管线重编。
- [ ] **F07**：所有宣称有效的性能优化均经过 **A/A 负控 + 交错 ABBA/BAAB + 关闭剖析器纯跑 + 同机位截图核验**，无“砍掉有效画面换假高帧”。
- [ ] **F08**：连续 20–30 分钟机身热稳态长跑无降频崩溃、无句柄/显存缓慢泄漏，所有尚未在物理真机验证的改动均诚实标注 **`NOT_RUN_ON_DEVICE`**。


---

## 五、生产级工具模板：交错分桶 Tick 降频调度器（C++17）与 ABBA 科学跑分裁决脚本（Python 3）

### 5.1 零突刺交错分桶 AI / 动画 / 音频距离降频调度器（`StaggeredTickScheduler`）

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

### 5.2 标准 A/A 负控 + 交错 ABBA 帧时间统计与显著性自动裁决脚本（`judge_abba_perf.py`）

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
