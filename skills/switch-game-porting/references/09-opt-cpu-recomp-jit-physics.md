# CPU、静态重编译、动态翻译与物理/碰撞深度优化手册

本手册汇总 各移植工作区 全部 Nintendo Switch 移植项目在 **CPU 执行效率、静态重编译（Windows x86 PE / Xbox 360 PPC）、动态翻译（Linux i386 Box64 ARM64 DynaRec）、音频逻辑降频、锁竞争消除、以及 333 Hz 固定步物理与碰撞查询栈**上的完整工程方案。所有数据、地址、寄存器约定、编译参数与代码模板均来自工作区实测源码与设备报告。

> **核心原则（Tegra X1 3 核 Cortex-A57 现实约束）**：零售版 Switch 对应用开放的核心仅 **3 颗 Cortex-A57（Core 0/1/2）**，每核 **32 KiB L1 I-cache / 32 KiB L1 D-cache**，共享 **2 MiB L2**，默认游戏时钟 **1.02 GHz**（超频至 1.22–1.785 GHz 仍受内存带宽制约）。在这个预算下：**指令缓存膨胀、不必要的内存屏障（`dmb ish`）、TLS 查表、虚拟函数/间接跳转开销、每帧自旋轮询、以及单线程重度碰撞查询**，往往比 GPU 像素填充更快成为主瓶颈。

---

## 一、`DIRT2`（Windows x86 PE → AArch64 静态重编译）Wave 1–4 CPU 优化全栈

`DIRT2`（*Colin McRae: DiRT 2* PC v1.1 `dirt2_game.exe`，SHA `<target-exe-sha256>`）在 **Battersea 8 车赛道**上实现了从基线 **14.99–15.61 FPS** → Waves 1–3 **30.93–31.67 FPS** → Waves 4–5 **45.5 avg / 54.9 peak FPS** 的 3× 级跃升。其中 CPU 侧的决定性贡献来自以下 6 层叠加。

### 1.1 Smart-TSO 三级内存序松弛与 `blk_gpr_advances` 修复（消除 ~95% 冗余 `dmb`）

x86-32 强内存序（TSO）若机械翻译为 AArch64，每一次普通内存读写都会被迫插入 `dmb ishld` / `dmb ish`（或 `ldar` / `stlr`），这在 Cortex-A57 上不仅造成严重的流水线停顿，更会把代码体积膨胀 18–25% 从而击穿 32 KiB L1 I-cache。

`DIRT2` 在 `tools/recomp/codegen/fn_lifter.cpp` 与 `runtime/include/recomp/x86.h` 中实现了 **静态分析驱动的 Smart-TSO 三级策略**（严禁盲目全局关掉内存序！）：

| 级别 | 判定条件 | 生成的 AArch64 语义 | 为什么安全 / 收益 |
| --- | --- | --- | --- |
| **Tier 0：严格同步（保留）** | 显式 `lock` 前缀指令、`xchg` 内存操作数、已识别自旋循环（spin-loop）、含同步特征的可写全局状态、所有 host shim 边界 | 完整 `atomic` / `dmb ish` / `ldar` / `stlr` | 保护 x86 无锁 producer→flag→consumer 模式不被 ARM 弱内存序重排撕裂 |
| **Tier 1：局部变量/栈帧（松弛）** | 基于 `esp` / `ebp` 偏移的纯私有栈槽、未逃逸临时槽 | 普通 `ldr` / `str`（零屏障） | 线程私有栈天然不存在跨核数据竞争 |
| **Tier 2：普通堆与只读数据（松弛）** | 非同步上下文中的普通结构体字段读取、只读常量区、静态分析证明无同步副作用的块 | 普通 `ldr` / `str`（零屏障） | 消除热路径 ~95% 的多余 `dmb`，同时大幅缩短基本块 |

#### 关键修复：`blk_gpr_advances` 识别伪共享自旋

在早期 Smart-TSO 验证中，部分带指针递增的紧密循环被保守误判为自旋同步，或相反遗漏了真正的自旋标志检查。修复 `blk_gpr_advances` 后，编译器在块级分析里精确追踪 GPR 是否在前向推进，配合 `dmb` 实测下降：

| 生成分块（代表性重负载 chunk） | 严格 TSO 基线 | Smart-TSO 后 `dmb` 计数与收益 |
| --- | --- | --- |
| `gen_0237` | 密集屏障与栈溢出 | 屏障锐减 ~95%，热点函数 `f_010B96E0` 实测提速 **2.5×** |
| `gen_0453` | 物理/变换热点集中区 | 大幅消除 `dmb ishld` / `dmb ish`，配合 SSA 解锁乱序发射 |
| `gen_0475` | 渲染提交与粒子计算区 | 消除跨调用屏障堆积，显著减轻 I-cache 抖动 |

> **工程警示（与 `dirt2-switch` 对比）**：盲目切到 Clang 21/22 但保留严格 TSO（`switch-clang-stock`）实测为 **10.25 FPS**（`worker264` 占 92.7–93.7%），且静态库代码体积反而从 `136.8 MB → 161.3 MB`（**+17.9%**）。**必须先上 Smart-TSO + Pure SSA + Native Hooks，再开 ThinLTO。**

### 1.2 Pure SSA `XmmVal`（彻底消灭 `union XMM` 内存溢出）

早期静态重编译代码将每个 x86 `XMM0..XMM7` 寄存器表示为 `union Xmm { float f[4]; uint32_t u[4]; int32_t i[4]; double d[2]; }`，在 GCC/Clang 下极易因类型双关（type-punning）和取地址导致寄存器无法常驻 `v0..v31`，被迫反复落盘到栈上再加载。

改用 **Pure SSA `XmmVal`（按值传递不可变 `float32x4_t` / `uint32x4_t` NEON 向量寄存器类型 + 显式 `vreinterpretq_*`）** 后：
- 典型热点数学/矩阵函数 **`f_009A3D50`** 的寄存器溢出（stack spills）从 **52 次直接降到 0 次**。
- 所有 `movaps` / `mulps` / `addps` / `shufps` / `minps` / `maxps` 全部直接映射为单周期/低延迟 AArch64 NEON 指令（`fadd.4s`、`fmul.4s`、`fmla.4s`、`ext`、`tbl`）。
- 未对齐访问的 `memcpy` + `dmb` 回退从内联热路径剥离为 **`RECOMP_MEM_COLD`** 独立冷函数（避免重蹈 `RECOMP_INLINE_GUEST_MEMORY=1` 将 `f_010716F0` 从 4,607 条指令膨胀到 8,055 条指令从而打爆 32 KiB L1 I-cache 的覆辙）。

### 1.3 三级零 TLS 间接调用分发（`dispatch.cpp`）

x86 二进制中充满 C++ 虚表调用、函数指针回调与 COM 接口跳转。若每次间接调用都查 `thread_local` 或全局大哈希表，在 Switch 上仅查表就会吃掉 10–15% CPU。`DIRT2` 的 `runtime/src/dispatch.cpp` 采用 **三级零 TLS 分发** 架构：

1. **Tier 1 — 调用点内联缓存 `RECOMP_CALL_SITE`（`recomp_call_ic`）**：每个静态间接调用点分配独立的单槽 `{last_guest_va, last_host_fn}` 缓存。C++ 虚表与回调在绝大多数情况下命中同一目标，仅需 1 次比较 + 直接分支。
2. **Tier 2 — 扁平直连表 `g_flat_thunks[65536]` 与 `X86::icache[2048]`**：对多态热点调用，按客体地址哈希直接索引固定数组，零锁、零 TLS 读取。
3. **Tier 3 — 静态大哈希表（524K 槽位）**：仅在冷启动或罕见动态目标未命中时回退，确保完备性而不拖慢热路径。

### 1.4 34 个原生 AArch64 Hooks（`tools/recomp/config/hooks.txt` 与 `shims/misc/crt_hot.cpp`）

静态重编译最大的“免费午餐”是把 CRT 热点、内存搬运、数学函数、锁原语和渲染桥接中的小函数直接替换为原生手写 AArch64 实现。**铁律**：绝不照抄别的 exe SHA 的偏移（如 `dirt2-switch` 曾拒绝套用针对 `<other-build-sha256>` 的 4 个失效返回地址 `009EB920`/`010D3A20`/`010716F0`/`00BF1750`）；每个 hook 必须在目标 SHA（`<target-exe-sha256>`）上通过逆向确认并经过 **70,000 次 Unicorn 差分验证**。

`DIRT2` 的 34 个原生 hooks 按职责分为 6 大类：

1. **内存与字符串 CRT（最高调用频次）**：`memcpy`、`memmove`、`memset`、`memcmp`、`strlen`、`strcmp`、`strncmp`、`strcpy`、`strncpy`、`strchr`、`strrchr`、`strstr`、`_stricmp`、`wcslen`、`wcscpy` 等直接映射到 Libnx/Clang 优化的 NEON `mem*`/`str*`，消除按字节翻译的循环开销。
2. **浮点与向量数学热点**：`sinf`/`cosf`/`tanf`/`atan2f`/`sqrtf`/`powf`/`expf`/`logf`/`floorf`/`ceilf`/矩阵乘法与矢量归一化热例程，直接使用 AArch64 硬件 `fsqrt`/`frecpe` 与优化 libm，避免软件 x87/SSE 模拟。
3. **同步原语与递归锁（`FastRecursiveMutex`）**：替换高争用 Win32 `CRITICAL_SECTION` 进入/退出，采用无系统调用的快速路径（owner 线程 ID 比较 + 计数递增），仅在真实跨核竞争时才陷入内核/libnx mutex。
4. **堆分配与对象池**：拦截高频小对象分配/释放路径，减少重入客体 CRT 堆锁的次数。
5. **COM / D3D 桥接热函数（`to_host()` / `proxy_aux()`）**：在 Wave 4 中，放弃早期命中率 83.4% 却无 FPS 增益的 4 路哈希缓存，直接将原生 `IUnknown*` 指针内联存放在 **`[proxy + 8]`**，实现真正的零锁、零查找 `to_host()` 转换。
6. **音频与场景热路径（OpenAL `g_src_cache[1024]`）**：在 `shims/openal` 层建立 **1024 槽源对象直连缓存**，跳过重复的 OpenAL source ID → host 对象映射查表；同时覆盖游戏内高调用频次的只读查询与粒子/变换辅助函数。

### 1.5 Top-95 Clang 22 ThinLTO 分块构建策略

对全部数百个生成 `.c` 文件同时开启 ThinLTO 会导致链接内存爆炸且收益递减；而只针对 **PC 采样确认最热的 Top-95 chunk** 开启 Clang 22 ThinLTO（配合 `-O3` / `-mcpu=cortex-a57` / `-flto=thin`），既能跨块内联关键热点叶函数与 `RECOMP_CALL_SITE`，又能将链接时间与 RAM 占用控制在合理范围内。

---

## 二、`FH1_SWITCH`（Xbox 360 PPC → AArch64 静态重编译）CPU 与音频栈优化

`FH1_SWITCH`（*Forza Horizon 1*，基于 `rexglue-sdk` + `pinyon-shift` v0.9.5）在 3 核 Switch 上必须同时驱动 PowerPC 主模拟线程、渲染线程、音频线程与 GPU 提交线程，优化重点分“上游可复用收益”与“Switch 专属架构取舍”。

### 2.1 上游 `pinyon-shift` / `rexglue-sdk` 已验证 CPU 收益

| 优化编号 / PR | 技术方案 | 实测收益（精确数据） |
| --- | --- | --- |
| **PB-8.1** | `[rexcrt]` 原生替换 `memcpy`/`memmove`/`memset` | 模拟线程周期数 **−11–14%**（`1.37→1.22` 与 `2.63→2.27 Gcycles/s`） |
| **PB-8.2** | `stwcx.` 改为 `std::atomic` CAS，移除多余 `mfmsr` 屏障 | 与 PB-8.1 合并实现上述 −11–14% 周期下降 |
| **PB-3.3** | `REX_STACK_*` 栈访问跳过物理地址选择（栈帧无需 `PhysicalHostOffset`） | Odin 客体指令数：模拟 **−17%**、渲染 **−18%**、音频 **−5%**；二进制 **−5.4–5.7%** |
| **PB-3.12 (`native_pow`)** | 原生接管 `sub_82438EA8`（1,090 万次调用） | 逐位一致且提速 **1.9–2.2×** |
| **PB-3.12 (`native_lzx_decoder`)** | 原生接管 `sub_830F2210` | 提速 **1.8–2.2×**（桌面 `3.47 s → 1.58 s`，Odin 省 ~1 s CPU） |
| **PB-3.12 (`render_idle_sleep_us=200`)** | 替换 `sub_8259F3E8` 的 `SleepEx(0, TRUE)` 空转自旋（1,240 万次/路线） | Odin 渲染 CPU **`477–839 → 242–253 ms/s`**，p99 **`38–40 → 33.6 ms`**，>40 ms 帧 `11–13 → 3–4`；桌面调用 `982k → 14k` |
| **PB-3.12 (`-Bsymbolic-functions`)** | 链接期消除动态库内部 `@plt` 桩（Android `libmain.so`） | `@plt` 占比 **`1.6% → 0.1%`**（渲染 3.7%，模拟 6%） |
| **PB-4.2** | `pinyon_shift_host_simulation_delta`：微秒级 `steady_clock` 夹限 `[0.0001, 0.0334s]` | 消除 120 Hz 下的 8/9 ms 抖动与掉帧后追赶爆发 |
| **E1 (`#463`)** | 事件驱动 POSIX `WaitMultiple`（替代 1 ms 轮询） | Odin 进程 CPU **`1,703→1,606` & `1,909→1,744 ms/s`**；轮询线程 `30→2 ms/s`；音频 **−9–12%** |
| **E4 (`#466`)** | 跨标签 Carry Flush Mode（删掉 12,233/42,445 个条件禁用，占 29%） | Odin 音频线程 **`1.87–2.00 → 1.76–1.86 G insns/s`（−6%）** |
| **E5 (`#467`)** | PowerPC ABI 风格 CR 局部变量（调用/返回仅写回 `cr2–cr4` 且不重载；hook/`setjmp`/`longjmp`/SEH 保留全量同步） | Odin **渲染 −11%**、**模拟 −12%**、**音频 −3%**、**进程 −7%**；桌面二进制 **−9%** |
| **Spin Cap (`4c77124`)** | 临界区先读后暂停 + 有界自旋 | 进程 CPU **`155 → 146 s`**，timer 线程 `4 → 0.4 s`，VSync 线程 `1.4 → 0.03 s` |
| **PR `#498`** | 仅在**未处理**异常时解析 `/proc/self/maps`（已处理故障绝不读） | FH1 实测 **`41.4 → 49.3 fps`**，p99 **`32.8 → 26.8 ms`** |

> **关键教训（E5 前的失败版 PB-3.2）**：朴素 CR 局部变量若在每次函数调用时都全量同步，指令数降幅为 **0%**，反而让 `libmain.so` 膨胀 **+13 MB**、桌面 EXE 膨胀 **+26%**。只有严格遵循 PowerPC ABI（仅易失 CR 跨调用丢弃、非易失 `cr2–cr4` 保存）才能拿到双位数收益并缩减体积。

### 2.2 Switch 3 核专属线程拓扑与优先级钳制

在桌面/Steam Deck（6–16 核）上跑得很好的多线程流水线，搬到 Switch 3 核上往往会因为线程乒乓与抢占而变慢：
- **Pass 26 优先级钳制（`[0x1E..0x36]`）**：Horizon OS 协作+抢占调度下，若客体高优线程或音频线程优先级过高，会饿死 GPU 提交与主线程。统一将工作线程钳制在 `[0x1E..0x36]` 安全区间后，实机 21,300+ 帧稳在 **47.4–48.0 FPS**。
- **Pass 31 单线程直录回归（`gpu_record_thread=0`, `d3d_slice=0`）**：在 Switch 上，`gpu_record_thread=1` 制造的 `step_gate` 争用与跨核唤醒开销高于拆分收益；同时因 Horizon OS 的 `SVC 0x74` 不允许与 `SVC 0x73` 混用做页监视（page-watch），`d3d_slice=2` 退化为逐字比较反而更慢。改为单线程直解直录后，配合 `wait_reg_mem_sleep_us=20` / `render_idle_sleep_us=20`，在 Ryujinx 达到 **60.0–60.1 FPS**。

### 2.3 生产源码模板：`fh1_switch_audio_update.cpp`（30 Hz → 15 Hz 音频降频修复）

**Bug 背景（Pass 31 神级诊断）**：上游 `Interval()` 把音频逻辑更新下限锁在 **≥30 Hz**。结果一旦游戏帧率稍微跌破 **~57 FPS**，`(1/30) / frame_time` 就不够隔帧执行，`Interval()` **自动退回 `1`** —— 恰恰在最需要保 60 FPS 的掉帧瞬间，反过来往 CPU 上多砸了 **3× 音频逻辑开销**！

解决方案是把下限降为 **≥15 Hz**，让 `audio_update_interval=3` 在 **40–60 FPS** 整个区间内持续生效，并把跳过的帧时间精确累计进 `e.carried`，在下次实际执行时一次性补加到 payload `+4` 的 `dt` 字段，保证引擎转速音调、平滑曲线与定时器 100% 准确。

以下为来自 `FH1_SWITCH/projects/switch-platform/src/fh1_switch_audio_update.cpp` 的核心生产代码：

```cpp
// Switch Pass 31: keep updates at >= 15 Hz so audio_update_interval=3 remains
// active at 40..60 FPS (instead of collapsing to 1 below 57 FPS).
uint32_t Interval() {
  const uint32_t limit = REXCVAR_GET(pinyon_shift_audio_update_interval);
  if (limit <= 1 || state.frame_time <= 0.0f) return 1;
  const uint32_t fit = uint32_t((1.0f / 15.0f) / state.frame_time + 0.1f);
  return fit < 1 ? 1 : (fit < limit ? fit : limit);
}

void Run(Entry& e, const Command& c, PPCContext& ctx, uint8_t* base) {
  if (c.timed && e.carried != 0.0f) {
    const uint32_t time = ctx.r4.u32 + 4;
    StoreF32(base, time, LoadF32(base, time) + e.carried);
    --state.carrying;
  }
  e.carried = 0.0f;
  e.skipped = 0;
  if (c.flagged) e.flag = *Host(base, ctx.r4.u32 + 8);
}

template <size_t kIndex>
bool Gate(PPCContext& ctx, uint8_t* base) {
  const Command& c = kCommands[kIndex];
  const uint32_t object = ctx.r3.u32;
  if (object == 0) return false;
  const uint32_t table = Load32(base, object);
  if (table == 0 || Load32(base, table + c.slot_offset) != c.target) return false;
  if (c.timed) {
    const float dt = LoadF32(base, ctx.r4.u32 + 4);
    if (dt > 0.0f && dt < 1.0f) state.frame_time = dt;
  }
  const uint32_t interval = Interval();
  const bool on = interval > 1 && (REXCVAR_GET(pinyon_shift_audio_update_mask) >> kIndex) & 1;
  if (!on && state.carrying == 0) return false;
  Entry* e = Find(kIndex, object, on);
  if (e == nullptr) return false;
  const bool flag_changed = c.flagged && *Host(base, ctx.r4.u32 + 8) != e->flag;
  if (on && !flag_changed && e->skipped + 1 < interval) {
    ++e->skipped;
    if (c.timed) {
      if (e->carried == 0.0f) ++state.carrying;
      e->carried += LoadF32(base, ctx.r4.u32 + 4);
    }
    return true;  // this frame's call waits for the next run
  }
  Run(*e, c, ctx, base);
  return false;  // the original runs, with the carried time
}
```

**工程复用要点**：
1. **状态变更穿透**：带 `flagged` 标志字节（`payload +8`）的命令一旦检测到标志位改变，立即打破跳帧周期强制执行，杜绝音频事件丢失或延迟触发。
2. **精确写出范围申报**：`TimedWritten` 明确回报 `{ctx.r4.u32 + 4, 4}` 字节写入范围，与上层脏跟踪/验证框架保持契约一致。
3. **热重载 CVar**：`pinyon_shift_audio_update_interval` 与 `pinyon_shift_audio_update_mask`（bit 0 车辆音频模型、bit 1 音频引擎更新、bit 2 `+52` 更新、bit 3 `+64` 更新）均声明为 `kHotReload`，便于实机逐位 A/B 测试。

---

## 三、`WANGAN_SWITCH_STARTER`（Linux i386 → Box64 v0.4.4 ARM64 DynaRec 动态翻译）

*湾岸 Midnight Maximum Tune 5DX+*（`WMN5r` 街机 Linux `EM_386` ELF32）无法像静态重编译一样提前产出全部 C 代码时，采用 **Box64 v0.4.4 ARM64 DynaRec（Box32 模式）** 进行动态二进制翻译。

### 3.1 Arena、寄存器与环境变量定案（`box64env`）

| 调优项 | 生产配置 / 实现细节 | 收益与理由 |
| --- | --- | --- |
| **JIT 代码缓存** | `112 MiB arena[0]` 固定连续映射 | 防止大块游戏运行期频繁触发 `dynablock` 驱逐与重编抖动 |
| **寄存器固定绑定** | `x19` / `x23` 专用于高频率客体状态/上下文指针 | 避免每条翻译块反复从内存装载全局上下文 |
| **2 槽多态内联缓存（IC）** | 间接跳转维护 2 槽 `{guest, native}`，**第 3 个目标直接回退 `NOP` 走慢路径** | 覆盖 95%+ 单/双态虚调用，同时避免多态爆点反复抖动修改 IC 造成 I-cache 失效 |
| **Depth-3 预编译与 `.plt` 折叠** | 沿直接分支前瞻 3 层预编译；识别并折叠 `.plt` 跳板直接绑定目标 | 消除首次进入弯道/UI 时的翻译毛刺及多余间接跳板 |
| **8-VM 跳转表加速** | 针对街机 VM/脚本分发的大 `switch` 跳转表做原生索引映射 | 减少 VM 分发器的 DynaRec 查表频率 |
| **O(1) `dynmap` 查表** | 将慢速树/遍历式地址到翻译块查找替换为 O(1) 扁平映射 | 查询开销从 **`226.7 → O(1)`**，整体翻译分发提速 **2.37×** |
| **完整 `box64env` 纪律** | 固定关闭高风险乱序强优化开关、按街机二进制特征锁定 safeflags/fastnan/strongmem 组合 | 在 x86 游戏正确性与 ARM64 执行速度间取得平衡 |

### 3.2 自适应跳帧（`GraphicsManager+0x39`，59.94 Hz 精准锁频）

街机游戏逻辑通常硬绑定 **59.94 Hz**（16.683 ms/帧）街机显示时序，如果帧率掉到 30–45 FPS 而强行跑 1:1 渲染，整台车的物理速度会直接变成慢动作！
`WANGAN` 在 `GraphicsManager+0x39` 处接入 **自适应跳帧控制器**，以 **59.94 Hz**（补偿 **50 µs** 时钟偏斜）为目标时钟推进逻辑步，仅在渲染预算不足时跳过中间渲染帧而非放慢物理时钟，确保街机竞速手感与计时与原框体完全一致。

---

## 四、`AC-SWITCH` 10 层物理与碰撞查询栈优化（333 Hz 固定步不妥协）

`AC-SWITCH`（*Assetto Corsa* 清洁室原生重写）的硬红线是：**渲染可以掉帧，但驾驶世界必须运行在精确的 333 Hz（`~3.003 ms/步`）固定物理步上**。在真实设备测试中，**20A Magione** 曾出现单帧高达 **269 ms** 的最差窗口（**240 ms 物理追赶 + 48 ms 渲染**），而 **11-08 15 车 Spa** 亦暴露碰撞数据更新毛刺（132 / 154 ms）。

通过 **10 层叠加优化**，彻底消灭了数百毫秒级的物理卡顿与追赶螺旋，且 **不牺牲 333 Hz 物理与 IEEE-754 精度**：

| 层级 | 优化技术 | 实测收益（精确数据） |
| --- | --- | --- |
| **L1** | **`MeshSurface` 17 级加速结构** | 查询性能提升 **11.83×** |
| **L2** | **Magione 4 m `DenseContact` 稀疏网格预计算** | 接触查询延迟 **`121 / 208 µs → 54 / 75 µs`**（−55% / −64%） |
| **L3** | **`complete_contact_index` 分块复用** | 索引条目从 **`1,503 → 742`**（−50.6%） |
| **L4** | **精细索引（Fine-index）跨查询复用** | 提速 **4.23×** |
| **L5** | **扁平 `contact_view` + 32 槽栈上候选缓存** | 彻底消除热查询路径中的堆分配与指针间接追逐 |
| **L6** | **`ACSF` 16 B → 12 B 紧凑元数据 + 4096 桶哈希** | 提速 **2.13×**，内存节省 **−18.39 MiB** |
| **L7** | **Slice-by-4 CRC32 校验加速** | 大文件碰撞/资源块校验提速 **2.95×** |
| **L8** | **RAM 预载驻留上限控制** | `ACSP` **≤16 MiB**，墙体（wall）碰撞预载 **48.88 MiB**，运行时不再同步读盘 |
| **L9** | **20B 48 ms 实时帧物理让步（Physics Yield）** | 防止低帧偶发卡顿演变为“掉帧→追赶更多物理步→更掉帧”的死亡螺旋 |
| **L10** | **NPC 异步预取池（2,061 次发布）** | 碰撞块切换停顿 **`102.551 ms → 1.506 ms`（−98.5%！）** |

**关键工程方法论**：
- 当实机报 132 ms / 154 ms 长卡顿时，**必须把读盘、CRC、三角装配、索引构建、主线程等待异步结果、GPU 上传全部独立打点**。很多时候异步工作线程虽然跑了很久，但主线程实际等待为 **0 ms**。
- 物理与碰撞优化必须配合 **同状态、同输入片段 A/B 对比**（如 `PHY-02` 实测轮荷/盘温干预），绝不允许为了提速悄悄改变浮点的舍入行为或接触边缘判据（详见第 13 章被否决的 `100*0.01f` 误判与碰撞窗口复用案例）。

---

## 五、2D MMORPG 与流媒体应用的 CPU 专项优化

并非所有移植都是 3D 赛车或重编译。`LaTale-Switch` 与 `ani-switch` 展示了另外两类高频 CPU 瓶颈的优雅解法：

### 5.1 `LaTale-Switch`：对话文本预排版（`19.6 → 10.9 ms`）
在 2D MMORPG 中，NPC 长对话与任务窗口若每帧重新调用字形度量与 UTF-8 自动换行，在 1.02 GHz Cortex-A57 上单帧就能耗掉近 20 ms（直接跌破 60 FPS）。改为在**文本变更/窗口宽度变化时一次性预排版为固定绘制命令列表**，每帧只做纯坐标提交，单帧耗时从 **`19.6 ms → 10.9 ms`（−44.4%）**，为 60.00 FPS 留出充足余量。

### 5.2 `ani-switch`：多线程封面解码与弹幕时钟平滑
- **4 线程封面加载池**：在列表高速滚动时将网络下载 + `stb_image`/纹理上传拆分到 4 个工作线程异步处理，主 UI 线程零阻塞，实测吞吐提升约 **~4×**。
- **`DanmakuClockSmoother`**：`mpv` 播放时间回调函数受解码帧率与音频缓冲抖动影响存在阶梯跳变，直接喂给弹幕排版会导致汉字横向抽搐。引入平滑时钟插值器（锚定真实 `mpv` 时间戳并线性外推，大跳转时硬重置）后，30–60 FPS 视频下的滚动弹幕丝滑无抖动。

---

## 六、CPU 优化自查清单（新项目开工直接照单执行）

1. **先分诊**：用 `DIRT2_PROFILE` / PC 采样 / 阶段计时确认你是 CPU-bound 还是 GPU-bound（若 `640×360` 与 `960×544` 帧率完全不变且 GPU 占用 <40%，停止改画质，立刻转攻 CPU！）。
2. **砍屏障**：静态重编译优先实现 Smart-TSO（保留锁与自旋语义，松弛私有栈与普通非同步访存），绝不全局盲关内存序。
3. **保 I-cache**：每核只有 32 KiB L1 I-cache！把未对齐回退/异常分支标冷（out-of-line cold），禁止无节制内联大辅助函数，只对 Top-N 热点分块开 ThinLTO。
4. **换热点 CRT / 数学**：`memcpy`/`memset`/`pow`/`lzx` 替换为原生 AArch64，并过差分测试。
5. **消灭自旋与过度唤醒**：审查 `SleepEx(0)`、`WaitMultiple` 轮询、`std::mutex` 争用与音频线程频率下限（如 30 Hz → 15 Hz + carried dt）。
6. **固定物理步防螺旋**：重度物理/碰撞加稀疏网格 + 异步预取 + 追赶让步上限，严禁把渲染掉帧变成慢动作或死亡螺旋。
7. **控制线程数**：记住应用只有 **3 核**。桌面 8 核有效的流水线拆分，搬到 Switch 上往往因 `step_gate`/唤醒争用而净亏，必须同场景实测单线程 vs 双线程。


---

## 补充专题：CPU 优化实战决策流程与四大常见瓶颈根因拆解

在拿到一个新移植项目、且发现帧率卡在 12–30 FPS 时，不要一上来就盲目改渲染分辨率或重写整个引擎。按下面这套四象限诊断法逐层削减 CPU 开销，通常能用最小改动拿到最大回报：

### 一、第一象限：翻译器 / 编译器生成质量诊断（静态重编译与 DynaRec 必查）

1. **查看反汇编中的 `dmb` 与栈溢出密度**：抽样反汇编生成代码里耗时前 10 的热点函数（`aarch64-none-elf-objdump -d`）。如果每 5–10 条指令就插一条 `dmb ishld` / `dmb ish`，说明你还停留在严格 TSO 阶段，必须上 **Smart-TSO 三级分析**（保留显式锁/自旋/同步全局，松弛私有栈与普通非同步读写）；如果看到大量 `str q0, [sp, #...]` / `ldr q0, [sp, #...]`，说明 `union Xmm` 破坏了寄存器驻留，必须改为 **Pure SSA `XmmVal`**！
2. **检查 L1 I-cache 膨胀**：Cortex-A57 每核只有 **32 KiB L1 I-cache**！任何把“未对齐回退 `memcpy + dmb`”“页故障检查”“异常日志”强行内联到每次内存访存点的做法，都会让热点函数指令数翻倍（如 `f_010716F0` `4,607 → 8,055`），结果看似少了函数调用，实机帧率却一动不动甚至倒退。正确做法是**热路径内联、冷路径统一外联 `noinline`/`RECOMP_MEM_COLD`**。
3. **检查间接调用与虚表开销**：打开 `DIRT2_PROFILE_INDIRECT` 或类似统计。若间接调用占总耗时 >8%，依次部署：`RECOMP_CALL_SITE` 单槽内联缓存 → `g_flat_thunks` 扁平直连表 → 静态大哈希兜底；在 `Box64` 动态翻译中则是 **2 槽多态 IC（第 3 目标 `NOP` 回退）+ O(1) `dynmap`**，避免多态热点反复刷新指令缓存。
4. **验证 ThinLTO 是否“先打地基再盖楼”**：切记 `DIRT2` 的血泪对照——先改 Clang 但不修 TSO 和 `union XMM`，结果静态库肿大 17.9% 且只有 10.25 FPS；而 `FH1` 在已经做得很好的生成码上开全量 ThinLTO 也仅得 `−0.3%`。**ThinLTO 永远只能排在 Smart-TSO + Pure SSA + 原生 Hooks 之后，且优先针对 Top-N 最热分块开启！**

### 二、第二象限：运行时高频“空转与伪忙”排查

在 3 核 Switch 上，经常出现“CPU 占用显示 100%，但其实一半时间都在原地打转”的奇观：
- **`SleepEx(0, TRUE)` / `sched_yield()` 空转自旋**：一旦客体渲染线程或等待线程在等 GPU fence 时调零毫秒 yield，就会狂烧一整颗 A57 核心还抢走主线程时间片（`FH1` 实测 `sub_8259F3E8` 达 1,240 万次调用，改成 `200 µs` 休眠后渲染 CPU 暴降 **`839 → 242 ms/s`**！）。
- **过高的音频/辅助逻辑频率下限**：务必检查游戏内是否存在类似 `FH1` 的“低于 57 FPS 自动禁用降频反而把音频 CPU 翻 3 倍”的自杀式退化逻辑，改为 ≥15 Hz 并精确累加 `carried dt`。
- **轮询式 `WaitMultiple` / 过度唤醒**：改成事件驱动等待对象（`rexglue` `#463`），直接把轮询线程从 `30 → 2 ms/s`。

### 三、第三象限：固定步长物理与大场景碰撞查询治理

对于 333 Hz 赛车物理（`AC-SWITCH`）或重度碰撞游戏，一旦某帧因为 IO 或复杂重叠导致物理耗掉 40 ms，如果无脑按 `elapsed / step` 补跑，下一帧就会耗掉 80 ms → 240 ms（**追赶螺旋**）！必须同时部署三道防线：
1. **空间预加速**：4 m 稀疏网格（`DenseContact`）、扁平只读 `contact_view` 与 32 槽栈上候选缓存，绝不在单次射线/接触查询内 `malloc` 或追逐多层链表指针。
2. **后台异步预取**：新地块/NPC 附近碰撞数据在后台线程完成读取、Slice-by-4 CRC32 校验与索引构建，主线程只做零拷贝原子指针切换（实测 `102.551 → 1.506 ms`，降幅 **−98.5%**）。
3. **实时帧让步上限（Physics Yield）**：为单帧物理追赶设定清晰硬预算（如 `AC-SWITCH 20B` 的 `48 ms` 让步），超出预算的追赶时间显式记账或优雅丢弃而非死锁画面。

### 四、第四象限：跨项目 `DIRT2` Top-95 分块与原生 Hook 验证纪律

在将任何 PC x86 或主机 PPC 热函数替换为手写 AArch64 原生实现时，必须遵守 **四步闭环**：
1. **绑定精确输入指纹**：校验可执行文件 SHA-256，绝不直接拿互联网或另一个补丁版本的偏移地址往里填（如 `dirt2-switch` 拒接 `<other-build-sha256>` 偏移）。
2. **函数级尺寸与指令哈希双保险**：参考 `FH1_SWITCH` 的 `PINYON_AUDIO_REPLACEMENT` 宏，同时核对 `guest_address`、`guest_code_size` 与 `guest_code_fnv1a`，避免游戏小版本升级后误勾错函数。
3. **差分测试全覆盖**：用 Unicorn（`DIRT2` 跑满 **70,000 次**）或运行期抽样核对器（`FH1` `pinyon_shift_guest_native_verify=N`）比对输入/输出寄存器、条件码、内存写出字节范围与浮点舍入边界。
4. **回滚开关热重载**：所有性能替身最好挂在可热切换的 CVar/环境变量下，遇到疑似物理/音频/渲染异常时，**无需重新编译**即可秒级对比原生路径 vs 原版客体路径！
