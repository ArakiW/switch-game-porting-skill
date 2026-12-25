# 代码行级范式大全、核心子系统手把手实现教导与性能优化实战教程

很多文档只告诉你“应该优化内存序”“应该做好生命周期”“应该自研剖析器”，却没告诉你**具体每一行 C/C++/NEON/GLSL 代码该怎么写才不会在 Switch 实机上踩雷**。本章全部摘自 各移植工作区 真实上机源码，分三部分手把手教导：
1. **20 条 Switch 代码行级范式（`❌ 必踩坑写法` vs `✅ 生产标准范式`）**；
2. **6 大核心底层子系统实现方案手把手教导**（虚拟内存多视图别名、零 TLS 三级间接跳转分发、实机 PC 采样与栈回溯剖析器、Applet 生命周期与休眠重超频、零阻塞日志与共享字库字幕、HLS 广告清洗与硬解回退）；
3. **5 堂从 15 FPS 到 60 FPS 的性能优化实战改造课**（按“症状 → 诊断 → 改造前 → 改造后 → 验收”标准流程教学）。

---

## 一、20 条 Switch 代码行级标准范式（`❌ 错` vs `✅ 对`）

### 1.1 CPU / 编译器 / 访存行级范式

#### 范式 1：客体内存基址隐藏符号 + 函数局部 `__restrict` 指针（源自 `DIRT2 x86.h`）
- ❌ **错误写法**：`extern uint8_t* recomp_mem;` 并在每次访存直接用全局 `recomp_mem[addr]`（走 GOT 查表，且编译器怀疑每次写客体内存都可能覆盖 `X86* c` 结构体，导致寄存器疯狂重装）。
- ✅ **标准范式**：
  ```c
  #define RECOMP_RESTRICT __restrict
  #define RECOMP_HIDDEN   __attribute__((visibility("hidden")))
  extern RECOMP_HIDDEN uint8_t* recomp_mem; // PC-relative 寻址，消掉 GOT 间接层
  // 每个生成函数入口绑定局部 restrict 指针：
  uint8_t* RECOMP_RESTRICT m = recomp_mem;  // 与 X86* RECOMP_RESTRICT c 彻底解除别名冲突
  ```

#### 范式 2：128 位向量按值 SSA 传递（源自 `DIRT2 x86.h`）
- ❌ **错误写法**：用 `union XMM { float f[4]; uint32_t u[4]; }` 做局部变量计算（取地址与 union 成员切换导致 52 次栈溢出）。
- ✅ **标准范式**：
  ```c
  typedef float   recomp_v4f __attribute__((vector_size(16)));
  typedef int32_t recomp_v4i __attribute__((vector_size(16)));
  typedef recomp_v4f XmmVal; // 全程常驻 ARM64 v0..v31 寄存器，0 次栈溢出！
  ```

#### 范式 3：热路径强制内联对齐访问 + 冷路径外联 `noinline` 非对齐回退（源自 `DIRT2 x86.h`）
- ❌ **错误写法**：把 `memcpy + __atomic_thread_fence` 直接全内联进每次 `rd32`（热点函数指令数从 `4,607 → 8,055`，直接撑爆 Cortex-A57 的 32 KiB L1 I-cache）。
- ✅ **标准范式**：
  ```c
  #define RECOMP_MEM_INLINE static inline __attribute__((always_inline))
  #define RECOMP_MEM_COLD   static __attribute__((noinline, unused))

  RECOMP_MEM_COLD uint32_t recomp_rd32_unaligned_m(const uint8_t* m, uint32_t a) {
      uint32_t v; memcpy(&v, m + a, 4);
      __atomic_thread_fence(__ATOMIC_ACQUIRE);
      return v;
  }
  RECOMP_MEM_INLINE uint32_t rd32_acq_m(const uint8_t* RECOMP_RESTRICT m, uint32_t a) {
      const uint8_t* p = m + a;
      if (__builtin_expect(((uintptr_t)p & 3u) == 0, 1))
          return __atomic_load_n((const uint32_t*)p, __ATOMIC_ACQUIRE); // 单条 ldar！
      return recomp_rd32_unaligned_m(m, a);
  }
  ```

#### 范式 4：单指令非对齐 Relaxed 读写（源自 `DIRT2 x86.h`）
- ❌ **错误写法**：为了防未对齐 UB 手写 4 次单字节移位拼接，或强转 `*(uint32_t*)p`（触发 C 严格别名与对齐 UB）。
- ✅ **标准范式**：
  ```c
  // GCC/Clang 在 ARMv8 下会把定长 2/4/8/16 字节 memcpy 100% 编译成单条原生非对齐 ldr/str！
  RECOMP_MEM_INLINE uint32_t rd32_rlx_m(const uint8_t* RECOMP_RESTRICT m, uint32_t a) {
      uint32_t v; memcpy(&v, m + a, 4); return v;
  }
  ```

#### 范式 5：大端主机（Xbox 360 PPC）小端宿主零 UB 浮点读写（源自 `FH1 audio_update.cpp`）
- ✅ **标准范式**（C++20 `std::bit_cast` + `std::byteswap`）：
  ```cpp
  uint32_t Load32(uint8_t* base, uint32_t addr) {
      uint32_t v; std::memcpy(&v, Host(base, addr), 4); return std::byteswap(v);
  }
  float LoadF32(uint8_t* base, uint32_t addr) { return std::bit_cast<float>(Load32(base, addr)); }
  void StoreF32(uint8_t* base, uint32_t addr, float val) {
      const uint32_t bits = std::byteswap(std::bit_cast<uint32_t>(val));
      std::memcpy(Host(base, addr), &bits, 4);
  }
  ```

---

### 1.2 Horizon OS / 线程 / TLS / ABI 行级范式

#### 范式 6：禁止 `std::thread::detach()`，改用显式 1 MiB 栈 `threadCreate`（源自 `AC-SWITCH` & `ani-switch`）
- ❌ **错误写法**：`std::thread(worker).detach();`（`libnx` `pthread_detach` 返回 `ENOSYS=88` → `std::terminate()`！默认小栈还会在解析 JSON/KN5/HLS 时静默踩栈崩溃）。
- ✅ **标准范式**：
  ```cpp
  Thread worker{};
  // 显式 1 MiB 栈，优先级 0x2c（安全区间 [0x1E..0x36]），cpuid = -2（默认核心）
  Result rc = threadCreate(&worker, run_job, &job, nullptr, 1024 * 1024, 0x2c, -2);
  if (R_SUCCEEDED(rc)) rc = threadStart(&worker);
  // 结束时必须：threadWaitForExit(&worker); threadClose(&worker);
  ```

#### 范式 7：`appletUnlockExit()` 必须在 `main()` 返回**之前**执行（源自 `ani-switch v28.1`）
- ❌ **错误写法**：在 `userAppInit()` 调 `appletLockExit()`，把 `appletUnlockExit()` 放进 `userAppExit()`（`userAppExit` 在 `main()` 返回**之后**运行，违反 `libnx` 契约，按 HOME 退出会卡 15 秒超时并直接**卡死蓝屏**！）。
- ✅ **标准范式**：
  ```cpp
  int main(int argc, char** argv) {
      appletLockExit();
      while (appletMainLoop()) { /* 主循环 */ }
      shutdownAllBackgroundWorkersAndAudio(); // 先停线程与音频/网络
      appletUnlockExit();                     // 必须在 main return 之前解锁！
      return 0;
  }
  ```

#### 范式 8：512 B `.tdata` 零填充防模拟器 TLS `ThreadType::name_pointer` 崩溃（源自 `FH1 fh1_switch_main.cpp`）
- ✅ **标准范式**：
  ```cpp
  // 保证 TPIDRRO_EL0 + 0x1F8 附近的 +0x1A8 永远为 0，防模拟器检查 nn::os::ThreadType::name_pointer 读野指针崩溃
  alignas(16) __attribute__((used)) thread_local uint8_t g_tls_nn_threadtype_pad[512] = {1};
  // main() 第一行锚定防 LTO 裁掉：
  volatile uint8_t tls_pad_anchor = g_tls_nn_threadtype_pad[0]; (void)tls_pad_anchor;
  ```

#### 范式 9：Bionic `__atomic_cmpxchg` 返回值反转桥接（源自 `RealRacing3-switch`）
- ❌ **错误写法**：`return __sync_bool_compare_and_swap(ptr, oldv, newv);`（Bionic 约定 **`0` 才是成功**，写反会导致客体自旋锁死锁！）。
- ✅ **标准范式**：
  ```cpp
  extern "C" int bionic_atomic_cmpxchg(int old_val, int new_val, volatile int* ptr) {
      return __sync_bool_compare_and_swap(ptr, old_val, new_val) ? 0 : 1; // 0 = SUCCESS!
  }
  ```

#### 范式 10：HOS 固件 13.0.0+ 线程 Tick 查询兼容（源自 `DIRT2 profiler_switch.cpp`）
- ✅ **标准范式**：
  ```cpp
  u32 tick_info() {
      return hosversionAtLeast(13, 0, 0) ? InfoType_ThreadTickCount
                                         : InfoType_ThreadTickCountDeprecated;
  }
  ```

---

### 1.3 `deko3d` / Maxwell GPU / GLSL 行级范式

#### 范式 11：提交 GPU 命令前排空 Cortex-A57 Write-Combining 缓冲（源自 `FH1 Pass 32`）
- ✅ **标准范式**：
  ```cpp
  inline void DrainCpuWriteCombining() {
      __asm__ volatile("dsb st" ::: "memory");
  }
  // 每次写完 CpuUncached 顶点/UBO/命令缓冲、调 dkQueueSubmitCommands 之前必调！
  ```

#### 范式 12：拆分 `0x90110369` 双屏障防着色器缓存早于 L2 失效（源自 `FH1 Pass 32`）
- ❌ **错误写法**：`dkCmdBufBarrier(cb, DkBarrier_Full, DkInvalidateFlags_Image | DkInvalidateFlags_Descriptors | DkInvalidateFlags_L2Cache | DkInvalidateFlags_Shader);`（会把 Shader 无效化发在 `L2_SYSMEM_INVALIDATE` **之前**，引发真机右 2/3 白闪！）。
- ✅ **标准范式**：
  ```cpp
  dkCmdBufBarrier(cb, DkBarrier_Full,
                  DkInvalidateFlags_Image | DkInvalidateFlags_Descriptors | DkInvalidateFlags_L2Cache);
  dkCmdBufBarrier(cb, DkBarrier_None, DkInvalidateFlags_Shader);
  ```

#### 范式 13：小高度纹理（`h_blk <= 8`）强制 `OneGob` 防 2× 显存踩邻图（源自 `FH1 Pass 27`）
- ✅ **标准范式**：
  ```cpp
  if (dst_h_blk <= 8u) { // 如 1024x32 BC4 HUD 条、32x32 BC3 按钮、256x1 LUT
      maker.flags |= DkImageFlags_CustomTileSize;
      maker.tileSize = DkTileSize_OneGob;
  }
  ```

#### 范式 14：`.dksh` 代码段 `DkMemBlock` 对齐防 `0x1759` 用户态拒绝（源自 `WANGAN M4-03`）
- ✅ **标准范式**：
  ```cpp
  const uint32_t aligned_code_size =
      (dksh_bytes + DK_SHADER_CODE_UNUSABLE_SIZE + DK_MEMBLOCK_ALIGNMENT - 1u)
      & ~(DK_MEMBLOCK_ALIGNMENT - 1u); // 尾部补 0x400 并向上对齐 0x1000！
  ```

#### 范式 15：Maxwell GLSL 用 IEEE-754 指数位构造替代 `ldexp(1.0, e)` + 剥离片段 `invariant`（源自 `FH1 fh1_spv_to_glsl.cpp`）
- ❌ **错误写法**：`invariant out vec4 fragColor;` + `ldexp(1.0, bitfieldExtract(v, off, 6))`（禁用整个 PS 的 FFMA 融合，每次采样多花 10–14 条 SASS 和 2–4 GPR）。
- ✅ **标准范式**（当有符号 6-bit `e ∈ [-32, +31]` 时，`127 + e ∈ [95, 158]` 恒为规格化 2 的幂）：
  ```glsl
  out vec4 fragColor; // 绝不加 invariant！
  float scale = intBitsToFloat((127 + bitfieldExtract(v, off, 6)) << 23);
  ```

#### 范式 16：绝不读 Write-Combined 映射内存，用 64 B NEON `veorq_u8 + vmaxvq_u32` 做差异扫描（源自 `DIRT2 shadow_write.h`）
- ✅ **标准范式**：
  ```cpp
  const uint8x16_t d0 = veorq_u8(vld1q_u8(a +  0), vld1q_u8(b +  0));
  const uint8x16_t d1 = veorq_u8(vld1q_u8(a + 16), vld1q_u8(b + 16));
  const uint8x16_t d2 = veorq_u8(vld1q_u8(a + 32), vld1q_u8(b + 32));
  const uint8x16_t d3 = veorq_u8(vld1q_u8(a + 48), vld1q_u8(b + 48));
  const uint8x16_t any = vorrq_u8(vorrq_u8(d0, d1), vorrq_u8(d2, d3));
  const bool equal64 = (vmaxvq_u32(vreinterpretq_u32_u8(any)) == 0);
  ```

---

### 1.4 I/O / 字符串 / Windows 工具行级范式

#### 范式 17：绕开 `newlib` stdio 锁与模拟器 stdout IPC 死锁的裸写日志（源自 `ani-switch v29.2/v30`）
- ❌ **错误写法**：多线程高频 `printf(...)` + `fopen/fprintf/fflush`（Eden 模拟器 guest stdout socket IPC 有 Bug 会**永久卡死进程**；`newlib` stdio 全局锁还会拖住渲染线程）。
- ✅ **标准范式**：stdout 走 **256 槽无阻塞环形队列 + 独立低优泵线程**（满则丢副本绝不阻塞主线程）；关键启动 breadcrumb 写盘走裸 POSIX `open(path, O_WRONLY | O_CREAT | O_APPEND, 0666)` + 单次 `write()` + `close()`。

#### 范式 18：UTF-8 中文安全折行，严禁劈裂多字节汉字（源自 `AC-SWITCH mod_import_menu.cpp`）
- ✅ **标准范式**：
  ```cpp
  // 若截断点落在 UTF-8 延续字节 (10xxxxxx, 即 (byte & 0xC0) == 0x80)，向左回退到字符首字节！
  while (n > 0 && n < text.size() && (static_cast<unsigned char>(text[n]) & 0xC0) == 0x80) {
      --n;
  }
  ```

#### 范式 19：Windows 便携工具中文路径零乱码双件套（源自 `AC-SWITCH THIRD_PARTY_NOTICES.md`）
- ❌ **错误写法**：`int main(int argc, char** argv)` + `std::filesystem::path(std::string)`（控制台 `65001` + 系统 ACP `936` 时把 UTF-8 当 GBK 解析，直接抛未捕获 `filesystem_error`！）。
- ✅ **标准范式**：前端 `-municode` `wmain(int argc, wchar_t** argv)` 将 UTF-16 显式转 UTF-8；核心层统一调 `std::filesystem::u8path(utf8_str)`。

#### 范式 20：Git Bash / MSYS2 调 Docker 必加 `MSYS_NO_PATHCONV=1`（源自 `LaTale` & `WANGAN`）
- ✅ **标准范式**：
  ```bash
  MSYS_NO_PATHCONV=1 docker run --pull never --rm --network none \
    -v "$(cygpath -m "$ROOT"):/workspace" -w /workspace "$IMAGE" ...
  ```

---

## 二、6 大核心子系统实现方案手把手教导

### 2.1 方案教导 1：如何在 Horizon OS 实现多视图虚拟内存别名（不炸 `0xD401` 和 `0xCE01`）
静态重编译（如 Xbox 360 5 视图镜像）在 Switch 上有两个死穴：① 普通堆内存没有 `MemState_MapProcessAllowed`，直接调 `svcMapProcessMemory (0x74)` 必报 **`0xD401`**；② 按 4 KiB 零碎映射几千页会耗尽内核 `KMemoryBlock` slab 报 **`0xCE01`**。
**标准三步实现（见 `FH1 guest_memory_switch.cpp`）**：
1. **回环 HIPC 自取真 `KProcess` 句柄**：`CUR_PROCESS_HANDLE (0xFFFF8001)` 伪句柄在某些跨映射 SVC 下受限；用 `svcCreateSession` 建一对本地会话，发一条带 `CUR_PROCESS_HANDLE` copy-handle 的 HIPC 消息给自己线程（`LoopbackProcHandleReceiver`），从 `req.data.copy_handles[0]` 拿到真实进程句柄并缓存。
2. **`16 MiB CodeAliasSlab` 一次性晋升**：用 `aligned_alloc` 拿 `16 MiB` 连续块 → 调一次 `svcMapProcessCodeMemory (0x77)` + `svcSetProcessMemoryPermission(..., Perm_Rw) (0x73)` 将其晋升为单块 `MemType_ModuleCodeMutable`（**注意：晋升期间原 `host_backing` 被内核借走解映射，绝对禁止读写或 flush！**）。
3. **`1 MiB` 粗粒度 Tile 切片多视图共享**：在 `16 MiB` slab 内用有序空闲区间表切片，通过 `svcMapProcessMemory (0x74)` 同时映射到多个客体视图，`KMemoryBlock` 分裂数直接减少 **20–40×**。

### 2.2 方案教导 2：如何实现零 TLS、O(1) 延迟的三级间接调用分发器
在重编译二进制中，虚函数和函数指针每秒调用百万次。**绝不要在热路径查 `thread_local` 或 `std::unordered_map`！**
**标准三级实现（见 `DIRT2 dispatch.cpp`）**：
1. **所有导入/COM 虚表/回调统一分配在 `[kThunkBase, 0xFFFFFFFF]` 且 16 字节对齐**：`idx = (addr - kThunkBase) >> 4` 直接索引 `std::atomic<recomp_fn> g_flat_thunks[65536]`——**1 次内存读取、0 哈希、0 锁、0 失效**。
2. **静态 `.text` 函数走挂在 `X86* c`（即寄存器 `x0`！）上的每线程 2,048 槽 16 B L1 缓存（`X86::icache`，32 KiB）**：因为 `c` 本来就在第一个参数寄存器 `x0` 里，直接偏移取指针，**0 次 TLS 系统调用、0 栈帧，直接尾调用 `br`**。
3. **L1 未命中回退到只读 524,288 槽开放寻址全局表**（负载率 30.5%，Fibonacci 乘法哈希 `(a * 0x9E3779B1u) >> 13`，平均仅 **1.08 次探测**，零锁零二分）。

### 2.3 方案教导 3：如何在 Switch 实机写出永不死锁的 PC 采样与调用栈剖析器
Switch 没有现成的 Linux `perf`。要精准找出到底哪几个重编译函数吃掉了 90% CPU，直接照抄 **`DIRT2 profiler_switch.cpp` 四大设计要点**：
1. **20 Hz 线性同余随机抖动休眠**：`jitter = jitter * 1664525u + 1013904223u; delay = 40ms + jitter % 20ms;` —— 绝不能用固定 50 ms 周期，否则会与 60/30 FPS 帧循环锁相（phase-lock），永远只采到同一阶段！
2. **暂停→读寄存器→安全栈回溯→立即恢复**：用 `svcSetThreadActivity(h, ThreadActivity_Paused)` 暂停目标 worker → `svcGetThreadContext3(&ctx, h)` 拿 `pc`、`lr`、`fp`、`sp` → 严格校验 `[stack_lo, stack_hi)` 边界走 `fp` 链回溯 12 层 → `svcSetThreadActivity(h, ThreadActivity_Runnable)`。
3. **恢复失败防死锁铁律**：如果线程已被暂停而 `Runnable` 恢复调用居然失败，**绝对禁止调用 `printf`/用户态日志（被暂停的 worker 可能正持有日志锁/堆锁！）**，必须立刻 `svcBreak(BreakReason_Panic, ...)` 请求内核转储并退出。
4. **剖析线程期间绝不让被采线程注册/注销抢同一把锁**：持注册表互斥锁保护句柄生命周期。

### 2.4 方案教导 4：Applet 焦点/休眠重超频与限流启动日志器
照抄 **`FH1 fh1_switch_main.cpp`**：
- 注册 `appletHook(&cookie, OnSwitchAppletHook, &state)`：收到 `AppletHookType_OnExitRequest` 通知 UI 主线程优雅收尾；收到 `AppletHookType_OnResume` 或 `OnFocusState == InFocus` 时只置原子标志 `reboost_pending = true`，由主循环安全重下发官方 APM 超频配置（不在回调内做重阻塞 IPC！）。
- 自定义 `SwitchBootLogSink`：非 `critical` 错误用原子计数器硬限前 **128 条**、单行截断 **384 字节** 并把 `\r\n` 替换为空格，既留足第一现场证据，又绝不会因为某个每帧报错的 shader 把 SD 卡写爆拖成 1 FPS。

### 2.5 方案教导 5：免打包 30 MB 字体的系统共享中文字库提取（同时喂 UI 与 `libmpv` 外挂字幕）
照抄 **`ani-switch v31`**：调用 `plGetSharedFontByType(&font, PlSharedFontType_ChineseSimplified)` 直接拿到 Switch 固件内存里的官方简体中文 TTF 地址与大小，UI 层直接用 `stb_truetype` / FreeType 从内存加载，播放器层写出/挂载给 `mpv` 的 `sub-fonts-dir` + `sub-font`，既彻底消灭外挂 ASS/SRT 字幕缺字方块，又为 RomFS 净省 **16–32 MB**！

### 2.6 方案教导 6：Switch 流媒体/网络栈避坑标准方案（无 `ff_https` + HLS AES-128 + 硬解回退）
照抄 **`ani-switch v30–v33`**：
- devkitPro portlibs 的 `switch-ffmpeg` **未编译 `ff_https_protocol`**（只支持明文 `http://`）：因此局域网纯 IP `http://` 可直喂 `mpv`，一切公网 `https://` 统一由 C++ `cpr + mbedTLS 2.28 (TLS 1.2) + 3 路 DNS 回退 (8.8.8.8 → 223.5.5.5 → 119.29.29.29)` 拉取分片，通过 `mbedtls_aes_crypt_cbc` 原生解密 `#EXT-X-KEY:METHOD=AES-128` 并剥离 `#EXT-X-DISCONTINUITY` 广告切片后无缝喂给播放器；
- 监听解码错误计数：连续捕获 **3 次** `hardware decoding` 错误立即自动切 `hwdec=no`（4 线程 NEON 软解），兼顾低功耗与零花屏。

---

## 三、5 堂性能优化手把手改造教程（Before → After 实战课）

### 第 1 课：把 15 FPS 的静态重编译 CPU 瓶颈拉到 45+ FPS（`DIRT2` 路线）
1. **看症状**：降到 `640×360` 帧率不变，GPU 占 35%。
2. **采热点**：开 `DIRT2_PROFILE_PC=1` 跑 30 秒固定赛道，用 `analyze_switch_pc.py` 导出前 95 个最热生成文件与前 20 个热点函数。
3. **第 1 刀（Smart-TSO + SSA）**：打开 `--smart-tso`，把普通堆与全部浮点/SSE 读写切到 `rd*_rlx_m`/`xv_rd128_rlx_m`，把 `union XMM` 切到按值 `XmmVal`，冷未对齐路径挂 `RECOMP_MEM_COLD`。反汇编核验热点函数栈溢出归零、`dmb` 减少 90%+。
4. **第 2 刀（原生 Hook + 直存指针）**：对 `memcpy`/`memset`/高频数学函数写原生 AArch64 hook 并跑 **70,000 次 Unicorn 差分验证**；把 COM 包装器的 4 路哈希表删掉，直接把宿主指针存在 `[proxy + 8]`。
5. **第 3 刀（定点 ThinLTO）**：仅把采样出的 Top-95 分块传给 `--lto-chunks` 用 Clang 22 `-O3 -mcpu=cortex-a57 -flto=thin` 编译归档。
6. **验收**：同赛道 8 车 ABBA 复测，`15 FPS → 45.5 avg / 54.9 peak FPS`。

### 第 2 课：把 12 FPS 的 Maxwell GPU 着色器瓶颈直接翻倍到 48+ FPS（`FH1` 路线）
1. **看症状**：菜单 50 FPS，进大世界暴跌至 12 FPS，GPU 耗时 >40 ms。
2. **查反汇编与 GPR**：统计 `.dksh` 的 GPR 分布与 `KILLS_PIXELS` 标志。发现 2,210 个主世界 PS 哪怕根本不用 alpha-test 也带着 `discard` 分支禁用了 Early-Z，且大量 PS >32 GPR、泛用 GS 高达 209 GPR！
3. **第 1 刀（着色器特化与语法减负）**：在离线 `fh1_spv_to_glsl.cpp` 剥离片段 `invariant`、去掉 `[[dont_flatten]]`、改 `ldexp` 为 `intBitsToFloat`；为不丢弃像素的管线静态拆出 **`PS_EarlyZ`**（0 条 `KILLS_PIXELS`）与 **`PS_DepthAlpha`**，把 GS 按插值数分级压到 **18–29 GPR**。
4. **第 2 刀（砍无效带宽）**：把 HDR 中间目标从 `RGBA16F` 改为 **`RG11B10_Float`（2× ROP）**；检测到零速度时直接跳过动态模糊后处理（省 85–90 MB/帧）；死 Bloom 跳过收紧到 `bsk < 13u`。
5. **验收**：实机直接从 `11–13 FPS → 23–25 FPS`（仅 Early-Z 一项翻倍）→ `47.4–48.0 FPS`，模拟器锁 `60.0 FPS`，且真机无右半屏白闪。

### 第 3 课：消灭 2.76 MB 动态缓冲每帧 90% 的无效写合并拷贝（`DIRT2` 路线）
1. **看症状**：每帧 `Map(WRITE_DISCARD)` 耗时高，带宽吃紧，但游戏其实每帧只写了大缓冲池的前面一小截。
2. **改造**：分配一块普通可缓存 `shadow` 缓冲，初始化填满 16 B Quiet-NaN 哨兵 `kDiscardSentinel`；游戏写 `shadow`；`Unmap` 时用 `chunk64_eq_sentinel`（4 路 `vld1q_u8` + `veorq_u8` + `vmaxvq_u32`）64 B 步进扫描，**只把被改动的跨度 `memcpy` 到 GPU WC 地址，并顺手把这段重置回哨兵**（绝不读 WC 目标内存！）。
3. **验收**：WC 写入字节数实测下降 **−92.2%**，且画面逐像素零差异。

### 第 4 课：根治跑图途中每隔几秒猛卡 150–260 ms 的物理/碰撞尖峰（`AC-SWITCH` 路线）
1. **看症状**：平均帧率尚可，但在 Magione / 15 车 Spa 偶发 150–269 ms 巨型卡顿。
2. **先拆打点**：把读盘、CRC32、三角装配、空间索引构建、主线程等待、物理追赶步数拆成 6 个独立计时器——发现同步切块构建碰撞 + 单帧死追 240 ms 物理步是元凶！
3. **改造**：4 m 稀疏网格预计算 + 扁平 `contact_view` + 32 槽栈上缓存（零堆分配）+ Slice-by-4 CRC32 + **NPC 后台异步预取池**（主线程只切指针，`102.55 → 1.51 ms`）+ **单帧 48 ms 物理让步上限**。
4. **验收**：长卡顿彻底消失，且同输入带 A/B 验证 333 Hz 物理轨迹与刹车距离不漂移。

### 第 5 课：把冷启动 120 秒和“点图标黑屏怀疑死机”压到秒开（`RR3` + `AC-SWITCH` 路线）
1. **看症状**：点图标黑屏好几秒才出画面，或者进菜单前转圈 1–2 分钟。
2. **五段计时**：`HOME 点击 → main() 入口 → 首次 GPU 提交 → 首张可见画面 → 菜单可操作`。
3. **改造**：① **第一帧只画轻量 Logo/“正在准备”**，把太阳阴影、反射、HUD、144 MB 赛道校验全部挪到首帧亮出之后的带进度条可取消任务里；② 为高频 VFS `stat()` 加 `1024/16384/8192` 三级内存缓存，常驻 Pinned 4.2 MB 核心索引（`RR3` `120 s → 10 ms`）；③ 把 >3,000 个小文件合并为定长索引 `ACRP`，关掉生产构建的万行同步日志。
4. **验收**：用手机录像实测点图标到首张可见画面时间，并用干净 SD 卡与升级旧档各跑一次冷启。
