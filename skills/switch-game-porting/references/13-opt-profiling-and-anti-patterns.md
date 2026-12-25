# 性能剖析工具链、APM 调频与 75+ 被否决/回退优化百科全书

**避免重复走已经被实测证伪的死胡同，比多发明一个微优化省下十倍时间。** 本手册前半部分汇总 各移植工作区 全项目的 **剖析工具链、卡顿（Hitch）资格认证协议与 Switch `clkrst`/APM 频率调优矩阵**；后半部分收录 **全部 6 大项目超过 75 条经实测否决、回退或零收益的“反模式/伪优化”完整档案**，每条均附真实测量数值与根因。

---

## 一、Switch 性能剖析与分诊工具链

### 1.1 `DIRT2` 4 层剖析器（`profiler_switch.cpp` + `native_stack_walk.h`）
| 层级环境变量 | 采集内容 | 解决的核心问题 |
| --- | --- | --- |
| **`DIRT2_PROFILE`** | 分阶段帧时间（模拟/渲染/GPU 等待/提交/音频）与每线程占用 | 3 秒判定 CPU-bound 还是 GPU-bound |
| **`DIRT2_PROFILE_INDIRECT`** | 间接调用命中率、未命中热点 VA、虚表抖动 | 量化 `RECOMP_CALL_SITE` 与 `g_flat_thunks` 效果 |
| **`DIRT2_PROFILE_PC`** | 周期采样客体/宿主 PC（配合 `tools/scripts/analyze_switch_pc.py` 聚合） | 精准圈定 **Top-95 ThinLTO 分块** 与 **34 个原生 hooks** 候选 |
| **`DIRT2_PROFILE_STACK`** | 原生调用栈回溯（Switch 2 与复杂嵌套热点定位） | 区分“自身热点（self）”与“被高频调用的叶函数” |

> **关键警惕**：在 Switch 1 上，曾有一次将 `std::chrono::steady_clock::now()` 塞进每次 `Map/Unmap` 的 `DIRT2_DX11_PERF=1` 正常统计里，结果计时本身引入显著系统调用开销；后降级到 `DIRT2_DX11_PERF=2`（`detailed_perf_trace()`）。

### 1.2 `FH1_SWITCH` `DkCounter_Timestamp` 与 Hitch 资格认证协议（`HITCH_QUALIFICATION.md`）
- **永远不要用玩家可写存档做基准测试**：必须使用固定种子与确定性回放脚本（`fh1-hitch-drive.fh1test` / `fh1-hitch-race.fh1test`），只保留最终帧捕获（中间读回会人为制造 stall！）。静止测试需拉住手刹。
- **成对盲测纪律**：打点/采样会额外增加 **2–5 ms** 开销，每次带剖析器的运行都必须配对一次**无插桩复跑（uninstrumented repeat）**。
- **标准诊断 CVar 组合**：
  `--pinyon_shift_hitch_sample_ms=35`
  `--pinyon_shift_hitch_sample_threads=GPU Recorder,GPU Commands,GPU Submission`
  `--pinyon_shift_sql_profile=true`
  `--vulkan_log_pipeline_waits_ms=1`
  `--gpu_log_long_wait_reg_mem_ms=25`
  `--fh1_native_gpu_profile=true`

### 1.3 `RealRacing3-switch` 4 桶 JNI 剖析
将全部跨边界 JNI 调用归入 4 个桶精确计时，实测发现 **`99.58%` 耗时集中在 `jnioth`（其他/杂项高频调用）**，直接指引工程优化重心而非盲目优化图像/音频桶。

### 1.4 `AC-SWITCH` ABBA/BAAB 统计纪律与负控（Negative Control）
- **帧时间口径红线**：CPU 等 fence 的时间与 GPU 执行高度重叠，**绝不能把 CPU 耗时和 GPU 耗时直接相加！**
- **A/A 噪声与负控**：在判定摩尔纹/画质/微优化前，先跑一次**原样替换的负控**确认捕获与复现链路能逐像素/逐毫秒对齐；性能对比采用交错 **ABBA/BAAB** 顺序消除热降频与后台漂移。
- **80 块条码帧同步验证**：通过屏幕编码条码精确对齐录制帧、渲染参数与外部相机抓拍，消除人眼主观错位。

### 1.5 APM / `clkrst` 频率调优与 Switch 2 实测参考
| 平台 / 档位 | CPU / GPU / EMC 频率 | 关键工程注意 |
| --- | --- | --- |
| **Switch 1 默认掌机** | `1020 / 307–384 / 1331 MHz` | 许多项目（如 `FH1` Pass 20 `0x92220007`）需显式处理 `460.8 MHz` GPU 档位 |
| **Switch 1 `AC-SWITCH` 15 车 Spa TV1** | 低频性能档 **`17.50 FPS`** / 高频性能档 **`28.32 FPS`** / 高频画质档 **`17.93 FPS`** | 性能档名称必须绑定**实际读回的硬件频率**与帧时间分布（avg / 1% low / P95 / P99） |
| **Switch 2（`DIRT2` NextGenVK 参考）** | `clkrst` **`1.7 GHz` boost** + **8 核映射** | 注意 `mimalloc` `<=64 KiB` 对齐与双档频率配置 |

---

## 二、75+ 被否决 / 回退 / 零收益优化完整百科全书

### 2.1 `FH1_SWITCH` Switch 专属回退（12 项）

| 编号 | 被否决/回退的优化 | 尝试/回退 Pass | 精确失败原因与实测数据 |
| --- | --- | --- | --- |
| **S1** | `deko3d_direct_ubo=true`（直写 DRAM UBO） | 19 & 31 试；**20 & 32 回退** | 绕过 Maxwell `0x8e4` (`CB_DATA`) 内联推送导致跳过 C$/L2 预热：菜单 fence **`~7 ms → 16.8–25.2 ms`** 且真机出现右半屏/右 2/3 纯白闪屏 |
| **S2** | Maxwell 硬件 `TiledCache`（`128×64`, `tiled_cache=1`） | 28 加；**29 默认关** | 触发 `21.8–26.1` 次/帧 `Enable/Flush/Disable` 往返，净增 **`+2.0–3.5 ms` GPU 负收益** |
| **S3** | 三帧在途 `kFramesInFlight=3` | 26 加；**30 回退为 `2`** | 与 2 个客体前缓冲 + 单份 `gamma_lut_image_` 失配，恶化 3D/Copy 竞态白闪且多吃 **+12 MiB RAM** |
| **S4** | LDR `RGB10A2_Unorm` 开 `HwCompression` + 无守卫 `DiscardColor(0)` | 21/28 加；**30 回退/守卫** | 跨 `cmdbuf_`/`blit_cmdbuf_` 导致 ROP/CTag/L2/TEX 失步；`13,106` 次 `0x800003DE` 引发 100% 纯白无 HUD 闪屏 |
| **S5** | 零拷贝 `exp_bias` 折叠（`eb != 0`） | 26 加；**27 收紧至 `eb==0`** | 折叠进 `kUboFetch` 错误缩放 Alpha 并跨帧泄漏，引发间歇性全屏白闪 |
| **S6** | Switch 上并行 `gpu_record_thread=1` & `d3d_slice=2` | 1–30 用；**31 回退为 `0`** | 3 核 A57 上线程乒乓与 `step_gate` 争用；`SVC 0x73` 在 `SVC 0x74` 下禁用导致逐字比对更慢 |
| **S7** | 更短休眠 `wait_reg_mem_sleep_us=50` / `render_idle_sleep_us=100`（配合双 GPU 线程） | 28 试；**29 回退** | 3 核争用加剧唤醒抖动，CPU `gap` **`4.37 → 6.24 ms`（`+1.87 ms`！）**（单线程时后重调为 `20/20`） |
| **S8** | `DkBarrier_Fragments \| Image` 用于 3D resolve | 19 试；**20 回退 `Primitives/Full`** | 反汇编 `libdeko3d 0.5.0` 证实只发 `TiledCacheBarrier+Flush`，缺 3D WFI (`0x80000044`) 与 TEX 失效 (`0x800004a2`) |
| **S9** | 默认掌机 `scene_size=960×540` | 1–15 用；**16 回退 `1280×720`** | `ResizeScene` 仅缩 3D，与 720p Bink/WMV 过场 `0.75×` 坐标失配（1.333× 裁剪 + L 形残影） |
| **S10** | 无守卫 `max_tex_size=512`（跳过 Mip-0） | 23 加；**24 回退**（31 加固重开） | 缺少 `mip_filter`/`mip_page`/`mip_min_level` 三重校验，导致 HUD/护栏变 4 块彩虹雪花与斑马纹 |
| **S11** | 死 Bloom 跳过上限 `<= 16` | 29 加；**32 收紧 `< 13u`** | 实景第 14 次 draw (`0x1CA95000 f=6 eb=0`) 是真实非 bloom 绘制，被误砍（`bsk=14/13`） |
| **S12** | 删除死代码 `pinyon_shift_register.o`（12.4 MB `.text`） | 瘦身归因实测 | ELF 虽缩 `101.3→92.2 MB`，**NRO 仍 `95,776,824 B`（0 B 收益）**，`elf2nro` 早已剔除 |

### 2.2 `FH1_SWITCH` 上游 `pinyon-shift` 否决/关闭项（16 大类）

1. **FR-1（无拷贝 Resolve）**：Intel UHD 620 省 `2.41 ms`，但 **Steam Deck `−0.10/+0.06 ms`、Odin 2 `−0.24 ms`（零收益！）**；`vkCmdCopyImage` 属噪声 `−0.27±0.74 ms` 且破坏通道 swizzle。
2. **FR-2（原生后处理链）**：跳过全部 22 个小后处理 draw 仅变 `−0.21..−0.24 ± 0.90 ms`（噪声）。
3. **FR-3a（查询驱动延迟遮挡剔除 `N=4`）**：砍掉 38% draw（835–885），Odin 省 `−1.35 ms`，**但查询本身耗 `+0.9–1.5 ms`**，净赚为零。
4. **FR-3b（80×45 深度遮挡网格）**：仅 48–62 个物体能到测试（67% 在相机后、15% 出屏），Deck 反而 **`+0.17..+0.19 ms`**。
5. **FR-3/4/5/6（保留式 Display-List M2 / G0 回放与合批）**：解码 `2.77→0.85 µs/draw`，但录制+提交暴涨 `+0.72 µs/draw`（`+0.44..+1.05 ms/帧`），击穿 kill line（`1.57` vs `1.02 µs`）。
6. **Steam Deck Bindless 纹理**：绑定微步骤减半，但提交线程 **`3.2–3.3 → 4.5–5.6 ms`**，进程 CPU 反升 **`52.7–55.5 → 55.9–58.0 ms`**。
7. **R03 Alpha-Test 阴影投射剔除**：宽过滤破坏玩家车影；精细过滤仅省 **`0.05–0.12 ms` GPU**（远低于 0.5 ms 门槛）。
8. **PB-1.5 同布局附件屏障跳过（298 个/帧）**：RTX 4080 `22.80 → 22.64 ms`（噪声）。
9. **PB-1.8a/e（桌面隐式 2D LOD / 关 `robustBufferAccess`）**：RTX 4080 噪声（*但隐式 LOD 在 UHD 620 与 Tegra X1 上收益巨大！*）。
10. **PB-1.10 3× 缩放下 1× 阴影图快捷 Blit**：引发 ~4.7 对升降分辨率 blit + 画面错误，**`24.0 → 25.0 ms` 负收益**。
11. **PB-2.4 / PB-2.5（Fetch 重写常驻 VB / 上传前比对 Fetch+Bool 块）**：`1,888 → 1,965 ns/draw`（变慢）及额外拷贝抵消收益。
12. **PB-2.6 子试验全否**：跳过系统常量 (`1,841→1,891`)、纹理前跳过 0 写绘制 (`10.33→10.56 ms`)、解码器合并常量 (`7.5%→8.6%`)、收集比对 float 常量 (`2,029→2,054`)、按 256 vs 1024 切分 submit（`2,126 vs 2,124`）。
13. **PB-3.9 / E2（GPU 插件 AVX2+BMI2+`-O3` / PGO / 生成码 ThinLTO `#464`）**：GPU 插件 `1,901 vs 1,885` 及 PGO `1,765 vs 1,711` 均无收益；生成码 ThinLTO 仅 `−0.3%` 且 Odin 线程持平略差（注：客体代码 PGO 虽省 `−5.5%` sim 却因维护成本仅保留 opt-in）。
14. **PB-3.2 朴素 CR 局部变量（每次调用全量同步）**：0% 指令下降，**`libmain.so` 暴涨 `+13 MB`、桌面 EXE `+26%`**。
15. **PB-3.12 物理堆偏移提升 / GPU Fence 20 µs 自旋**：指令数无统计差异（`61.5/61.9 G vs 61.6/56.9 G`；`248 vs 242 ms/s`）。
16. **PB-4.1 / PB-4.4 / PB-4.5 / PB-6.4 / PB-7.2 / PB-8.4 / PB-8.11 / E3 / E6 / E8**：`200 µs` HR sleep 无效；线程定位与 MMCSS 反让录制器变慢；全局锁仅 149 次争用 (`0.34 ms`)；50 ms decode yield 饿死录制器；两级常量 ABI 仅 ~2% 潜在收益；共享 2048 纹理 memo 仅赢 3/6 组；`_stricmp`/`strstr` 各仅 `0.02%`；堆分配器 `0.05%`；64 KiB write-watch 仅 7 次/帧（`<0.5%`）；混响/biquad ≤2%；半频太阳阴影仅省 `−2.5%` 录制时间却造成 **0.5 m 滞后阴影**。

### 2.3 `DIRT2` 被否决/回退/替换清单（18 项）

| 序号 | 否决项 | 结果与替代方案 |
| --- | --- | --- |
| 1 | 盲目全局 TSO 松弛 | 破坏 x86 无锁同步 → 改用静态分析 Smart-TSO |
| 2 | `RECOMP_INLINE_GUEST_MEMORY=1`（全内联 `memcpy+dmb`） | `f_010716F0` 从 `4,607 → 8,055` 条指令爆 L1 I-cache → 改为 `RECOMP_MEM_COLD` 离行冷函数 |
| 3 | 保留严格 TSO 盲编 Clang 21 (`switch-clang-stock`) | `10.25 FPS` + 静态库 **+17.9%** (`136.8→161.3 MB`) → 先上 Smart-TSO + Pure SSA |
| 4 | 仅在 Switch 1 降分辨率（`960×544 → 640×360`） | **0 FPS 变化！**（GPU 仅占 30–40%，纯 CPU-bound） |
| 5 | `to_host()` 4 路哈希缓存 | Switch 2 命中率 83.4% 仍无 FPS 提升 → Wave 4 改用 `[proxy + 8]` 零锁内联直存 |
| 6 | 动态 `libnx` TLS 键多路复用器（`tls_keys.cpp`） | **误诊已删！** 真正根因是 Mesa `thrd_success=0` vs 工具链 `4` → 改用 `objcopy` 重命名 26 符号 |
| 7 | Switch 1 磁盘 Shader 缓存（DXVK / Mesa） | 与日志抢 SD 导致启动挂死 + 断电撕裂 LUT 爆 `std::bad_alloc` → 强制 `--no-disk-shader-cache` |
| 8 | `deko3d` 原生 AutoKick 阈值调整（`1792` / 256） | 未修复 `nvGpuChannelAppendEntry` 超时 (`0xD5C`) → 改为每 16 操作 `Gpu::checkpoint()` |
| 9 | `DIRT2_DEKO_ASYNC_EXPOSURE=1` 默认异步亮度读回 | ≥1 帧延迟导致 HDR 自动曝光剧烈黑白闪烁 → 默认保持同步读回 |
| 10 | 朴素 `std::thread::detach()` | devkitA64 返回 `ENOSYS` (88) → `std::terminate()` → HBL 卸载 NRO 崩溃 |
| 11 | 直接 `svcExitProcess()` 正常退出 | 跳过 AM `SelfExit` 报系统错 → 改为 SDL 主线程走 applet exit mode 1 |
| 12 | 2 MiB 对齐申请 Switch 2 4 GiB 堆 / Switch 1 `svcMapMemory` | Switch 2 绕过 `mimalloc` 返回 `nullptr`；Switch 1 对齐空洞翻倍堆耗 |
| 13 | 把 `steady_clock::now()` 放进默认 `DIRT2_DX11_PERF=1` | 增加热路径 syscall 开销 → 降级至 `DIRT2_DX11_PERF=2` |
| 14 | 盲抄错误 exe SHA（`<other-build-sha256>`）的 4 个热函数地址 | 在本地 `<target-exe-sha256>` 上完全无效 → 经 70,000 次 Unicorn 差分重验 |
| 15 | 其余早期失败试验：旧版 D3D9 同步全量 VB 上传、全局大锁包装 COM、逐帧全量重洗 `NO_OVERWRITE` 基线、未分块的全局 ThinLTO | 均分别被 4 KiB 页跟踪延迟刷新、无锁 `[proxy+8]`、64 B NEON 哨兵增量同步、Top-95 ThinLTO 替代 |

### 2.4 `AC-SWITCH` 被否决/搁置项（25 项精选）
- **图形与阴影**：① 仅缩主视口不缩离屏阴影/反射（无效）；② 每帧重建阴影空间组（CPU 成本抵消收益）；③ 删同网格重复三角（收益微弱）；④ **V50 高面数 SRP 城市中景**（更高面数却零遮挡命中提升，保留 V46）；⑤ **340 MB 全尺寸北环源贴图包（23C）**（显存风险过高暂缓）；⑥ **24D 量化阴影接收面粉化修复**（宿主 `0xC0000005` 崩溃 ×2，receiver-plane 候选项 0 像素变化）；⑦ 未证实的 `mediump`（编译器仍产相同 FP32 指令）；⑧ 支持顶点视锥/XZ 重排/距离复用/紧凑排序键/法线 alpha 复用等猜测性微优化（大多落入 A/A 噪声或更慢）。
- **物理与音频**：⑨ **23C 高密度电动车电机采样**（引发回归已回退）；⑩ 外部未经验证的激进提案（伪造 `deko3d` barrier API、GPU 在途槽立即复用、单 pass 车加载回退、**`100*0.01f = 0x3f7fffff` 错误声称** [宿主实测为 `0x3f800000`]、无 FP 一致性证明的碰撞窗口边界复用）。
- **流程与工具**：⑪ 反复重装固件/排插件却不查单字段 NACP `0x3035`；⑫ 仅靠模拟器通过就宣称实机权限/颜色/帧率通过；⑬ 跨场景直接比对非同配置 PC/Switch 截图（FOV/CSP/PP filter 不一致）。

### 2.5 `RealRacing3-switch`（3 项）、`WANGAN`（4 项）、`ani-switch`（7 项）否决项
- **`RR3`（3 项）**：① 比赛期全量实时 DoF（浪费 GPU → 限非竞速/暂停）；② 盲改 `CAR_LOD_MAPPING`（数组反转导致车模变粗或保险杠视角穿帮）；③ 默认放行缺失多 GPU 纹理变体联网下载（触发 "No WiFi" 永久冻结 → Hook `SkipAssetImpl`）。
- **`WANGAN`（4 项）**：① 单一共享大内存池（触发 19 次 `ENOMEM` → v7 预算分离）；② 无限制扩大多态 IC（第 3 目标抖动炸 I-cache → 限 2 槽回退 `NOP`）；③ 不去重直接加载 833 个 `.dksh`（多吃 +27.5% VRAM → 去重至 410）；④ 掉帧时 1:1 渲染导致慢动作物理（改为 `GraphicsManager+0x39` 59.94 Hz 自适应跳帧）。
- **`ani-switch`（7 项）**：① 打包十几到三十几 MB 的内置 CJK TTF（改为系统共享字库省 16–32 MB）；② 保留 `libsqlite3` 存少量配置（改为 JSON 省 819 KB）；③ 同步 stdout 日志写盘（改为 256 槽异步泵）；④ 无上限 HLS 分片缓存（硬限 2,000 分片 / 24 MiB）；⑤ 盲信 NVDEC 硬解永不失败（3 错自动降级 4 线程 NEON）；⑥ 主线程串行解码封面图（改为 4 线程并发提速 ~4×）；⑦ 直接把抖动 `mpv` 时间戳喂给弹幕排版（改为 `DanmakuClockSmoother`）。


---

## 补充专题：如何用科学实验终结“体感优化”争论（ABBA/BAAB 评测标准书）

Switch 移植圈和工程团队里最浪费时间的事，就是两个人盯着肉眼看截图吵“我觉得快了一点 / 好像更清晰了 / 是不是某个线程的问题”。本节沉淀一套从 `AC-SWITCH`、`DIRT2` 和 `FH1_SWITCH` 联合验证出来的**零争议量化评测流程**，以后做任何性能优化或画质改动直接照章执行。

### 一、为什么单次跑分结果几乎全是谎言？

在 Nintendo Switch 上，至少存在 5 个会制造 **±5%–15% 虚假波动** 的干扰源：
1. **热降频与电池电量曲线**：连续跑 15 分钟测试后机身发热，后面那组实验天然比前面慢。
2. **后台状态与首次缓存预热**：第一次进赛道触发了大量页面装载/管线创建，第二次则全在内存缓存里。
3. **CPU 与 GPU 重叠误读**：CPU 在 `fence` 上等待的时间和 GPU 正在干活的时间是重叠的，把两者相加得出的“总帧时间”完全失真。
4. **打点/采样开销污染**：正如 `FH1_SWITCH` `HITCH_QUALIFICATION.md` 所警告，开启时间戳与 hitch 采样本身会凭空增加 **2–5 ms** 延迟。
5. **非确定性输入与 AI 扰动**：闭环驾驶时如果车辆走线差了半米，看到的三角形数量和碰撞对数就全变了。

### 二、标准 ABBA / BAAB 五步实验规程

1. **锁定固定输入与基准**：优先采用固定回放、脚本化测试路线（如 `fh1-hitch-drive.fh1test`、`AC-SWITCH` 固定 15 车 Spa TV1、或 `DIRT2` 固定 Battersea 8 车场景）与只读存档副本，确保每次进入场景的状态完全一致。
2. **先跑 A/A 负控测定噪声底线**：连续跑两次一模一样的未改动版本，记录两者的平均 FPS、1% Low、P95/P99 与 GPU 阶段差值。**任何收益小于噪声底线 2 倍的“优化”，一律归入中性/噪声，不准为了它增加代码复杂度！**（正是这条铁律帮 `FH1` 和 `AC-SWITCH` 砍掉了二十多个毫无收益还容易引入 Bug 的微优化。）
3. **交错执行 `A → B → B → A`**：对称抵消机身温度漂移与后台扰动。若改动影响线程调度或 I/O，必须额外配对一次**完全关闭剖析器的纯运行复测**。
4. **同步留存“三件套证据”**：① **真实硬件读回频率**（CPU/GPU/EMC MHz）；② **分阶段数字**（avg / 1% low / P95 / P99 / draw 数 / CPU 等待与工作分离 / GPU 时间戳）；③ **同机位视觉截图或校验和**（防止把砍掉真实画面的 Bug 误认为提速！）。
5. **建立“已否决档案”**：只要一项方案被证伪，立刻按固定格式记入文档（改动、测试条件、精确数据、被否决原因、是否留作 opt-in 调试开关）。下一次任何人再提议“要不我们试试开 `TiledCache` / `direct_ubo` / 盲关 TSO / 降到 360p”，直接甩出历史实测数据，3 秒钟省下三天返工！

### 三、按瓶颈类型速查“第一优先动哪把刀”

| 你实测看到的现象 | 第一判断 | 别干什么（黑名单） | 立刻该干什么（高回报正道） |
| --- | --- | --- | --- |
| **降分辨率（544p→360p）帧率完全不变** | 纯 **CPU-bound** | 别再砍画质/抗锯齿/阴影 | 查 PC 采样、Smart-TSO、SSA、原生 Hook、自旋休眠、音频降频、线程争用 |
| **暂停画面 GPU 耗时依然 >30 ms** | 离屏/带宽/填充 **GPU-bound** | 别只缩主视口分辨率 | 查阴影/反射目标尺寸、MSAA resolve、`RG11B10_Float`、Early-Z `PS` 变体、零速度后处理跳过 |
| **平均帧率够但每隔几秒猛卡 100–250 ms** | **IO / 碰撞 / 物理追赶尖峰** | 别盲目改渲染器 | 拆分读盘/CRC/建索引/等待打点；上异步预取、稀疏网格、异步日志、合并刷盘、48 ms 让步 |
| **模拟器 60 FPS，实机只有 20 FPS 或白闪** | **Maxwell 寄存器 / 带宽 / 同步缺陷** | 别以为模拟器就是对的 | 核对 GPR 档位、`PS_EarlyZ`、关 `direct_ubo`、检查 `HwCompression` 白名单与 `dsb st` |
| **刚切回主菜单或睡醒后帧率腰斩** | **APM / `clkrst` 掉频或 `FastLoad` 残留** | 别查渲染代码 | 检查 `OnSwitchAppletHook` 焦点恢复重下发频率，确保渲染期无 `FastLoad` |


---

## 补充专题：跨项目典型“踩坑即反转”反常识规律 Top 15

如果只允许把这份 70,000+ 字百科浓缩成一页贴在显示器旁边，下面这 15 条**全部违背直觉、但 100% 由真机实测证实**的规律，就是 各移植工作区 整个开发历程最值钱的精华：

1. **“开了加速模式 `FastLoad`，结果游戏变慢到幻灯片”**：Horizon OS 的 `ApmCpuBoostMode_FastLoad` 会把 GPU 锁死在最低频（76.8 MHz），渲染/解码期绝对禁止开启或残留！
2. **“把分辨率从 544p 降到 360p，帧率一动不动”**：CPU-bound（`DIRT2` Switch 1 GPU 仅 30–40%）或离屏阴影/反射未缩（`AC-SWITCH`），光降主视口是在掩耳盗铃。
3. **“把画质从 960×540 改回 1280×720 反而修好了过场画面裁剪”**：`ResizeScene` 只缩 3D，与 720p Bink/WMV 产生 0.75× 坐标失配（`FH1` Pass 16）。
4. **“把 `direct_ubo` 改成直写 DRAM 省了一次 memcpy，结果既变慢又右半屏纯白闪”**：绕过 Maxwell `0x8e4` (`CB_DATA`) 内联推送跳过了 C$/L2 缓存预热（`FH1` Pass 19/31）。
5. **“打开 Maxwell 硬件 `TiledCache`，结果每帧白亏 +2.0–3.5 ms”**：大量单 draw 后处理和阴影导致每帧 22–26 次 `Enable/Flush/Disable` 往返（`FH1` Pass 28→29）。
6. **“从双帧在途改成三帧在途 `kFramesInFlight=3`，白闪反而更严重还白丢 12 MiB”**：与双客体前缓冲和单份 `gamma_lut_image_` 失配（`FH1` Pass 26→30）。
7. **“掉到 57 FPS 以下时，音频降频器反而自己关闭把音频 CPU 翻了 3 倍”**：上游下限设 30 Hz 导致的反相自杀退化，降为 ≥15 Hz + `carried dt` 立刻解围（`FH1` Pass 31）。
8. **“在 3 核 Switch 上把解码与录制拆成双线程，比单线程还慢”**：`step_gate` 争用与跨核唤醒抖动超过了并行收益，且 `SVC 0x73` 在 `SVC 0x74` 下禁用（`FH1` Pass 31）。
9. **“换上最新 Clang 21/22 重编，帧率还是 10.25 FPS 且代码膨胀 17.9%”**：不先做 Smart-TSO + Pure SSA 消除 `dmb` 和 `union XMM` 溢出，光换编译器救不了命（`DIRT2`）。
10. **“明明还剩 8.5 GiB 空闲内存，`malloc`/Arena 却返回了 `nullptr`”**：超过 `64 KiB` 的对齐请求直接旁路了 `mimalloc` 的预管理 Arena（`DIRT2` Switch 2）。
11. **“删掉了 12.4 MB `.text` 的死代码文件，最终 NRO 居然 1 个字节都没变小”**：链接器 GC / `elf2nro` 早就剔除了未引用段；真正吃掉 `16.4 MB` 的是 `PPCFuncMappings[]` 的 `.data` + `.rela.dyn`（`FH1`）。
12. **“以为 TLS 12 槽耗尽自己写了个动态多路复用器，结果根因是静态链接的 Mesa 把 `thrd_success` 定义成了 `0`”**：先查符号表归属再造轮子（`DIRT2` `objcopy` 重命名 26 符号）。
13. **“残差校验误差只有 `2.79e-08`，其实掩码错了它照样能过”**：只有独立于解密实现本身的判据（法线与三角绕向一致率 `~50% → 100%`）才算数（`RR3` CSP 解密）。
14. **“NRO 在 Homebrew Menu 里跑得飞起，打成 NSP 装到桌面就紫屏重启”**：HBL 默认为自动录像额外预留了 96 MiB；NSP 必须把成品 NACP `0x3035` 改成 `0`（`AC-SWITCH BOOT-01`）。
15. **“以为工具退出码是 `0` 就说明转换/打包成功了”**：非标闭源 NSO 工具转 GNU ELF 退出 0 却产出错误段/BSS；随机字节偶尔也能 `zlib.inflate` 成功。**发包与解密必须永远执行独立回读校验！**
