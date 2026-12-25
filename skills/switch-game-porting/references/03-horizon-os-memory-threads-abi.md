# 03 · Horizon OS 内存、虚拟地址、异常、TLS、ABI、线程与生命周期

本文完整收录 `AC-SWITCH`、`RealRacing3-switch`、`DIRT2`、`FH1_SWITCH`、`WANGAN_SWITCH_STARTER`、`LaTale-Switch`、`ani-switch`、`dust2-switch` 在 Horizon OS 底层的全部实证契约、**关键生产 C++ 代码模板**、十条内存死规矩与崩溃复盘。

---

## 一、运行模式、堆预算政策与污页过滤

### 1.1 `AppletType` 检测与物理资源差异
`libnx` 的 `AppletType` 枚举取值与可用资源差别极大：
- `AppletType_Application = 0`（独立安装 NSP 或按住 R Title Takeover 进 hbmenu）：可用内存 ~3.2 GiB，3 个应用核（`0..2`，部分场景 4 核）。
- `AppletType_LibraryApplet = 2`（相册直接打开 hbmenu）：**仅 ~370 MiB，且常只有 2 核**（core 0 与 3）。
- `AppletType_SystemApplication = 4`。
- **工程铁律**：启动最早期即检查 `appletGetAppletType()`；遇到 `LibraryApplet` 时在分配任何渲染目标/世界内存之前弹窗提示用户切换全量应用模式（Title Takeover 或安装 NSP）。

### 1.2 `__nx_heap_size` 写法、进程信息误判与污页过滤
- **正确写法**（`AC-SWITCH/runtime/platform/switch/ac_switch_nro.cpp`）：
  ```cpp
  // libnx 读取的是 8 字节数据对象，不是绝对链接符号！
  // 设为 0 表示按当前可用进程内存自动测量分配。
  extern "C" { std::uint64_t __nx_heap_size = 0; }
  ```
  - NRO 模式下，`hbloader` 传入的堆优先于 `__nx_heap_size`。
  - 仅在必须给非堆子系统（如 `libmpv`/NVDEC）留出大片物理空间的小型应用中才显式锁死上限（如 `ani-switch` 的 256 MiB）。重型 3D 游戏固定 512 MiB 会不够用！
- **切勿用 `Total - Used` 估算可用 malloc 余量**（`WANGAN`）：Horizon 的 `Used` 已经包含了整块预留堆（Ryujinx 跨度约 3.43 GB）；应当读取真实 newlib 堆余量并保留 **96–128 MiB 安全垫**。
- **预算双扣 OOM 教训**（`WANGAN` v7）：`VDFB` 预留 133.6 MiB 后，内核误将其从 `runtime_budget_bytes`（768 MiB）里再扣一次，导致 shader 编译要 258 KB 时只剩 142 KB，连报 19 次 `ENOMEM` 触发游戏 `jmp $`！修复：外部 GPU 租约只计入全局总预算（1.5 GiB），单次运行预算独立提至 1 GiB。
- **`IsCleanHeapRange()` 污页过滤**（`FH1_SWITCH`）：早期 Framebuffer/`nvMap`/`bsd:u` 的 `TransferMemory` 会在 newlib 空闲链表留下带 `MemAttr_IsDeviceMapped`（`attr=4`）的脏堆页；在调用 `SVC 0x77` 提升前，必须逐页调 `svcQueryMemory` 确认 `MemType_Heap && Perm_Rw && attr == 0`（最多暂存 24 块脏块推进到干净地址，用完释放）。

---

## 二、Horizon 可执行/多视图/4 GiB 虚拟内存全方案

### 2.1 独立 NSP 自取真实 `KProcess` 句柄源码模板（`FH1_SWITCH/projects/switch-platform/src/guest_memory_switch.cpp`）
Horizon 禁止将伪句柄 `CUR_PROCESS_HANDLE`（`0xFFFF8001`）传给 `SVC 0x73–0x78`。Title-Takeover NRO 可直接从 `envGetOwnProcessHandle()` 获得；而独立安装的 NSP 中 `envGetOwnProcessHandle()` 返回 `0`。此时采用 **nx-hbloader 回环 IPC 会话技巧**（NPDM 必须声明 `SVC 0x40` 与 `0x43`！）：

```cpp
struct LoopbackProcHandleCtx {
  Handle server = INVALID_HANDLE;
  Handle result_handle = INVALID_HANDLE;
  Result recv_rc = 0;
};

void LoopbackProcHandleReceiver(void* arg) {
  auto* ctx = static_cast<LoopbackProcHandleCtx*>(arg);
  s32 idx = -1;
  ctx->recv_rc = svcReplyAndReceive(&idx, &ctx->server, 1, INVALID_HANDLE, UINT64_MAX);
  if (R_SUCCEEDED(ctx->recv_rc)) {
    HipcParsedRequest req = hipcParseRequest(armGetTls());
    if (req.meta.num_copy_handles >= 1u && req.data.copy_handles != nullptr) {
      // 内核在 IPC 复制句柄时，会把 CUR_PROCESS_HANDLE 翻译成真实的 KProcess 句柄！
      ctx->result_handle = req.data.copy_handles[0];
    }
    HipcMetadata rmeta{};
    rmeta.type = 0;
    hipcMakeRequest(armGetTls(), rmeta);
    s32 dummy = -1;
    svcReplyAndReceive(&dummy, nullptr, 0, ctx->server, 0);
  }
  if (ctx->server != INVALID_HANDLE) {
    svcCloseHandle(ctx->server);
    ctx->server = INVALID_HANDLE;
  }
}
// 主线程：svcCreateSession(&server, &client, 0, 0) -> 启接收线程 ->
// HipcMetadata{type=4, num_copy_handles=1}, copy_handles[0]=CUR_PROCESS_HANDLE ->
// svcSendSyncRequest(client) -> 缓存 result_handle 供 SVC 0x73..0x78 使用。
```

### 2.2 五种经生产验证的 Guest 内存映射模式

| 模式 | 适用场景 | 核心 SVC / API | 关键约束与对齐技巧 |
| --- | --- | --- | --- |
| **Mode 1a: `CodeAliasSlabPool` 多视图**（`FH1`） | Switch 1 全 4.5 GiB 平坦空间 + 多视图别名（如 Xbox 360 5 视图 `0x0/A/C/E/100000000`） | `virtmemFindAslr(4.5GiB, 2MiB)` + 16 MiB 干净堆 → `SVC 0x77` (`ModuleCodeStatic`) → `SVC 0x73` (`Perm_Rw` → `ModuleCodeMutable`, 含 `BIT(23)`) → `SVC 0x74` 映射各视图 | 1 MiB 粗粒度 tile 降 `KMemoryBlock` 用量 15–35×；提升后**禁碰 `host_backing`**；禁在 `0x74` 调 `0x73`（保护/卸载用 `0x75`） |
| **Mode 1b: 单遍 `ProcessCode`**（`RR3`/`DIRT2` NRO） | Title-Takeover NRO 装载 RX/R/RW DSO 或 4 GiB x86 窗口 | `virtmemFindCodeMemory` / `virtmemFindAslr` + `SVC 0x77` + `SVC 0x73` (+ `0x74`) | `DIRT2` 合并 **2 MiB 对齐段（上限 16 MiB）**防 `0xCE01`；`RR3` 用**页合并模型**确保每页仅做 **1 次**权限切换 |
| **Mode 1c: `CodeMemory`**（`RR3` NSP / `WANGAN` Box64 JIT） | 独立安装 NSP 执行 RX 代码或动态翻译 JIT | `SVC 0x4B` (`svcCreateCodeMemory`) + `SVC 0x4C` (`MapOwner`/`MapSlave`)；或 `libnx` `jitCreate(JitType_CodeMemory)` | **系统全局上限 10 个 CodeMemory 对象**（第 11 个报 `0x0001CE01`）！`Box64` 设 `WANGAN_MAX_ARENAS=6`、首块 **112 MiB** |
| **Mode 2: Stack-Region `svcMapMemory`**（`DIRT2` NSP/Eden） | 无 `KProcess` 句柄的独立 NSP 或模拟器回退 | 查 `InfoType_StackRegionAddress/Size` → `virtmemFindStack`（试 **1280→1024→768 MiB**）→ `SVC 0x04` (`svcMapMemory`) | **必须 4 KiB 对齐**（2 MiB `memalign` 会让 `dlmalloc` 堆翻倍！）；不支持多视图别名 |
| **Mode 3: Switch 2 次世代原生后端**（`DIRT2` Switch 2） | `main.npdm` 禁 `SVC 0x77` 但放行 `SVC 0x02` | `memalign(64 KiB, 4 GiB)` → `Perm_None` → 按需 `Perm_Rw` | **mimalloc 陷阱**：`mi_arenas_page_alloc_fresh` 按 `0x10000` (64 KiB) 分派，传 2 MiB 对齐会绕过 arena，空 8.5 GiB 也失败！ |

### 2.3 十条 Horizon 内存映射绝对禁令（实机血泪实录）
1. **不可对 `CodeMemory` slave 原地改权限**（`RR3` v11–12）：`SVC 0x73` / `0x02` 均败（`fail=22/29`）。
2. **不可把普通 `svcMapMemory` 混进 `virtmemFindCodeMemory` 区间**：报 `0x0000DC01 InvalidMemoryRange`。
3. **不可对 `AliasCode` 做二次权限变更，也不可 `None → None`**（`RR3` v16–0.18.1）：先设 `PT_LOAD` 再覆写 `PT_GNU_RELRO` 必报 `0x0000D401`。正确做法是在宿主元数据**按页合并最终权限**（4 DSO 合并出 11 段），每段仅切换一次。
4. **验证 `PT_GNU_RELRO` 必按全镜像跨度**：Android 合法将 RELRO 向上对齐跨出单个 `PT_LOAD` 尾部。
5. **严禁在 `SVC 0x77` 之后调 `armDCacheFlush(processBacking)`**（`RR3` 2026-11-03 实机崩 `esr=0x92000147`）：映射后 `processBacking` 已被内核借走脱离普通视图，必须在 `SVC 0x77` **之前** flush！
6. **严禁在权限生效后的 `AliasCode`/`ModuleCode` 上调 `armICacheInvalidate`**（会踩 `None`/gap 页故障）。
7. **严禁在 `SVC 0x74` 映射上调 `SVC 0x73`**（`FH1` Pass 31：`0xD401`）；缺页保护/MMIO 卸载必须改用 `SVC 0x75`（`svcUnmapProcessMemory`），且禁在 `0x74` 上依赖 write-watch（`gpu_d3d_list_watch=0`）。
8. **严禁在全部段映射完成前发布 `loadBias`**（`RR3` 2026-11-10 实机崩溃转储取证 复盘：`reapDetachedThreadWorker` 读未映射预留地址 `far = bias + 0x1F6D5D0`，`esr=0x92000005`！）。
9. **退出返回 hbmenu 前必须逆序全解映射**：先解全部 `SVC 0x74` → 再解 `SVC 0x78`（否则 `hbl` fatal `0xD401`）。
10. **调 `svcQueryMemory` 前必做地址范围守卫**（`0x10000 <= addr < 0x0000800000000000`），且指针合法窗口必须兼容实机非对称堆偏移 `[-4 GiB, +512 GiB)`。

---

## 三、两阶段 NEON 安全异常蹦床（`FH1_SWITCH` `exception_entry_neon.s`）

- **为什么 libnx 默认异常入口不能用于静态重编译**：Horizon 没有 POSIX `SIGSEGV`，缺页/MMIO 陷阱都走 `__libnx_exception_entry`。但 libnx 默认 crt0 只保存 `q0–q31` 供崩溃转储，**在 `svcReturnFromException(0)` (`SVC 0x28`) 返回前根本不恢复 `q0–q31`**！一旦 C++ 异常处理里编译器生成了任何 NEON 指令，被重编译的 PPC VMX/FP 状态就会被静默篡改。
- **三阶段并发安全架构**（8 个并发槽位 × 1 KiB `Fh1ExceptionFrame` + 8 × 64 KiB 处理栈）：
  1. **Phase 1（入口保护）**：判断 `kernel_ctx.pc == .Lresume_udf`。若否，用 `ldaxr`/`stlxr` 原子抢槽；**绝不触碰 `x9..x29`/`q0..q31`**，保存 `error_desc`、`slot_id`、`fpcr`/`fpsr`、全部 `x0..x30/sp/pc`、**全部 32 个 NEON 寄存器 `q0..q31`**、`pstate/afsr0/afsr1/esr/far`；把 `kernel_ctx` 改写为 `.Lstage2_trampoline` + 64 KiB 槽栈，调 `svc #0x28`。
  2. **Phase 2（C++ `fh1_exception_handler`）**：优先按 **`ESR_EL1` EC (`(esr >> 26) & 0x3F`)** 分类（Data Abort `(ec & 0x3E) == 0x24`、Insn Abort `0x20/0x21`、UDF `0x00`；仅 `esr==0` 时才退回不可靠的 `error_desc`）。先走 `RexGmFaultIn(f->far)` 懒映射（跳过显式 `kNoAccess` MMIO 页），未认领再交 `MMIOHandler` 解码 `ldr`/`str` 模拟读写并推进 `ctx.pc`；若仍未处理则落盘 `fh1_crash.log`（含 `pc_off`/`lr_off` 相对 `_start`）并调 `svc #0x26`。
  3. **Phase 3（完整还原）**：stage2 还原 `x9..x29`、`frame*` 放 `x8`，触发 **`udf #0x5245`**（`.inst 0x00005245`, `"RE"`）；Phase 1 识别后回写内核帧、直接还原 **`q0..q31` + `fpcr` + `fpsr`**，所有读取结束后才执行 `stlr wzr` 释放槽锁，最终 `svc #0x28` 恢复原故障指令！
- **链接锚点**：必加 `-Wl,-u,fh1_neon_exception_trampoline_anchor` 强迫链接器抽出目标文件覆盖 libnx 弱符号。
- **崩溃处理器铁律**（`RR3`）：严禁在 `__libnx_exception_handler` 内做堆分配（含超 SSO `std::string`）或调用 `snprintf`，只用 64 KiB 静态对齐栈 + 预开 `FsFile`（`FsWriteOption_Flush`）+ 手写十六进制格式化。

---

## 四、TLS 与跨系统 ABI 完整对照

### 4.1 ARM64 `TPIDR_EL0` vs `TPIDRRO_EL0` 与 `.tdata` 模拟器护盾
- **Android Bionic 栈金丝雀**（`RR3`）：guest 执行 `mrs x23, tpidr_el0; ldr x8, [x23, #0x28]`。Horizon 默认 `tpidr_el0 == 0`（崩 `FAR=0x28`, `ESR=0x92000006`），而 libnx 自身 TLS 住在 `tpidrro_el0`。
  - 解法：`GuestTlsScope` RAII 守卫分配 16B 对齐 `0x100` B 块，在 `+0x28` 填随机非零金丝雀，用 `msr tpidr_el0, %0; isb` 安装、析构恢复，包住**每一个** ctor/dtor/JNI 入口及 `pthread_create` 线程蹦床。宿主线程身份键始终读取不会被覆盖的 `tpidrro_el0`。
  - 备注：`libc++_shared.so` 内 1,328 条 `paciasp` + 1,372 条 `autiasp` 在 Cortex-A57（ARMv8.0）属 NOP 空间，完全无害。
- **`.tdata` 模拟器护盾**（`FH1_SWITCH/projects/switch-platform/src/fh1_switch_main.cpp:470`）：
  ```cpp
  // Zero-pad .tdata bytes [0x010..0x210] so libnx's ThreadVars::tls_tp
  // (TPIDRRO_EL0 + 0x1F8) always has 0 at +0x1A8 (where Horizon emulators inspect
  // nn::os::ThreadType::name_pointer), avoiding invalid-pointer crashes without
  // affecting real Switch hardware (512 B per thread, zero runtime cost).
  alignas(16) __attribute__((used)) thread_local uint8_t g_tls_nn_threadtype_pad[512] = {1};
  ```

### 4.2 i386 Variant-2 TLS & `tcbhead_t`（`WANGAN`）
x86-64 内核下 32-bit 兼容进程无法任意设 `%gs`，因此 CPU 核心必须软件模拟 `%gs` 基址、`set_thread_area(243)`、`mov %ax,%gs`（保存完整每线程 GDT）。TLS 块位于 TP 下方（`TP - l_tls_offset`）；**切记用整数 `hostptr_t` 算字节偏移**（曾因 `uint32_t* + 0x14` 写到 `+0x50` 且测试犯了同错导致 44/44 假绿！）：
- `+0x00 tcb = TP`（2,027 次引用） | `+0x04 dtv`（`DTV[modid]=TP-l_tls_offset`） | `+0x08 self = TP` | `+0x0c multiple_threads = 0`
- **`+0x10 sysinfo`** → 指向合成 `int $0x80; ret`（`cd 80 c3`）蹦床（**476 处** `call *%gs:0x10`！）
- **`+0x14 stack_guard = AT_RANDOM[0..3] | 1`**（2,234 次引用） | `+0x18 pointer_guard = AT_RANDOM[4..7] | 1`
- **跨模块静态 TLS（IE）**：`R_386_TLS_TPOFF = S_def + A - O_def`，其中 `O`、`modid` 与 `has_pt_tls` **必须**取自**定义模块**而非引用模块（否则 `librt`/`libm` 引 `errno@GLIBC_PRIVATE` 和 `libGL` 引 `_glapi_tls_Current` 全错）。

### 4.3 Android AArch64 Bionic ↔ devkitPro Newlib ABI 差异全表（`RR3` `static_assert` 实证）
| 项 | Android Bionic (Guest) | devkitPro Newlib / libnx (Host) | 垫片方案 |
| --- | --- | --- | --- |
| `errno` (1..34 同, 35+ 岔) | `ENAMETOOLONG=36`, `ENOSYS=38`, `ENOTSUP=95`, `ETIMEDOUT=110` | `91`, `88`, `134`, `116`（`ECONNREFUSED=111` 相同） | `bionic_errno.hpp` 转换 |
| `struct stat` | 128 B: `st_dev@0x00`, `st_ino@0x08`, `st_mode@0x10`, **`st_size@0x30 (i64)`**, `st_blksize@0x38`, `st_blocks@0x40`, `st_atim/mtim/ctim@0x48/58/68` | 完全不同（错读 `st_size=0` → `mmap EINVAL`） | `writeBionicStat()` |
| `struct dirent` | 280 B: `d_ino@0x00 (u64)`, `d_off@0x08`, `d_reclen@0x10`, **`d_type@0x12`**, **`d_name@0x13`** | 260 B: **`ino_t` 仅 2 字节！** `d_name@0x03`（偏移错 **16 B**！） | `BionicDirent` + 16 槽池 |
| `__sF` (`FILE`) | 3 个连续对象，各 **`0x98` (152) B** | `_reent->_stdin/_stdout/_stderr` | `bionicStandardFilesStorage[3*0x98]` |
| `struct statfs` | 120 B `BionicStatfs` | `statvfs` | `bionicStatfs()` |
| `syscall()` | `SYS_futex=98`, `SYS_gettid=178` | Horizon SVC | `svcWaitForAddress`/`svcSignalToAddress`/`svcGetThreadId` |
| `sysconf()` | `CLK_TCK=0x06`, `PAGESIZE=0x27/28`, `NPROCS=0x60/61` | 枚举不同 | 返 `100`, `0x1000`, `4` |
| `getauxval()` | `AT_PAGESZ`, `AT_HWCAP`, `AT_HWCAP2` | 缺失 | `0x1000`, `0xFF` |
| `AT_FDCWD` | `-100` | `-2` | 同时接受两者 |
| `setjmp`/`longjmp` | Android `jmp_buf` | Newlib `jmp_buf` | 手写 AAPCS64 `guest_jump_asm.s`（`bti c`, 168 B） |
| `sscanf` / `strto*` | 未 `\0` 结尾文本缓冲 | `__svfscanf_r` 越界扫描卡死 120s！ | 512 B 可读性检查 + 上限拷贝 |
| `std::string` (64-bit) | libc++ **24 B**（短串 ≤22B，长串 `cap\|1, len, ptr`） | libstdc++ **32 B** | 用 guest `operator new` 分配 |
| `mmap` / `munmap` | 匿名与文件映射 | 无 POSIX `mmap` | `memalign(0x1000)` + `lseek`/`read` + 512 槽，拒 `PROT_EXEC` |

### 4.4 Linux i386 ↔ Horizon 系统调用陷阱（`WANGAN`）
- **严禁混用 x86-64 系统调用号**：i386 `mmap2=192`（非 9）、`rseq=386`（非 345）、`arch_prctl=384`、`fstatat64=300`、`statx=383`、`gettid=224`、`set_thread_area=243`、`clock_nanosleep=267`、`futex=240`、`socketcall=102`、`getcwd=183`、`mkdir=39`。
- **`ugetrlimit(191)` 栈溢出**：写 16B `rlimit64` 替代 8B i386 `rlimit`（infinity `0x7FFFFFFF`）直接踩爆上方 8B 处的栈金丝雀！
- **`clone(120)` 参数序**：i386 是 **`esi=tls, edi=child_tidptr`**（与 x86-64 相反！）；子状态 `ck` 必须 `memset(&ck, 0)`，否则栈垃圾 `wait_pending` 劫持 `epoll_wait` 返回 PID 1000 崩空指针。
- **HOS 时钟 ID ≠ Linux vvar 槽**：libnx `CLOCK_REALTIME=1`, `CLOCK_MONOTONIC=4`，Linux vvar 槽为 `0`/`1`。
- **`mmap2` 返回 `>= 0x80000000`**：按 `int32_t` 为负！必须按 **`(uint32_t)ret >= 0xfffff001u`** 判错。
- **POSIX MQ**：`nanosleep` 返回一次不等价绝对 deadline 到期；Linux 宿主测试前后清空全局 `/dev/mqueue/*`（上限 10 队列）。最低空闲 fd 复用从 `0` 开始；`sched_get_priority_min/max` 返 `160/159`（`SCHED_OTHER=0`）防 `MUCHA_initialize` 报 `EINVAL`。

---

## 五、线程、同步、时钟与栈安全

1. **核心与优先级映射**（`FH1`）：6 硬件线程折叠至 3 应用核 `1ULL << (guest_cpu % 3U)`；优先级映射钳制在 **`[0x1E..0x36]`**（绝不落入最低 `0x3B` 饿死）；stack 限制 `[512 KiB, 2 MiB]`。
2. **`libnx 4.12` 缺 `__syscall_thread_detach`**：`pthread_detach()` 必返 `ENOSYS=88` 令 `std::thread::detach()` 直接 `std::terminate()`！必须自供强符号 `__syscall_thread_detach(pthread_t)`，由 prio `0x3B` / 32 KiB 栈的零 CPU `svcWaitSynchronization` 回收线程自动 `pthread_join()`。
3. **线程栈溢出案例**（`RR3` v0.27.2）：`alertPumpWorker` 遗留 16 KiB 栈，GCC 内联 `5.5 KiB` 局部缓冲进 `resolvePathImpl` → 单帧 **`8,272 B`** 爆栈！修复：统一升至 **`256 KiB` (`0x40000`)** 并给大缓冲函数加 `[[gnu::noinline]]`（`8,272 → 2,640 B`）。
4. **锁与死锁治理**：
   - `pthread_cond_wait` 锁序反转（`RR3`）：持 guest 互斥锁时每秒抢全局表锁会与 census 死锁 → 入口加锁一次，1s `timedwait` 循环**纯无锁**（原子 `pendingSignals` 仅在 `activeWaiters > 0` 时递增，保 POSIX 无记忆语义）。
   - 自旋锁饿死（`LaTale` Wave 14）：Horizon 跨优先级线程用自旋锁会活锁，改 `std::mutex`。
   - 内核对象析构放锁外（`FH1`）：`ObjectTable::ReleaseHandle` 锁内摘链、锁外 `Release()`。
5. **ARM64 汇编 Fiber**（`FH1`）：`REX_FIBER_STACK_SWITCH=1` 直接切栈，绕开 `ucontext`/`sigprocmask`。
6. **时钟溢出与 `timegm`**（`FH1`）：`CNTVCT_EL0` (~`19.2 MHz`) 拆 `secs = ticks/freq; rem = ticks%freq; secs*1000 + (rem*1000)/freq` 防 64-bit 溢出；补 newlib 缺失的 `timegm()`（Howard Hinnant 算法）。留意 `LaTale ISS-012` 的 `timeGetCurrentTime(TimeType_UserSystemClock)` 校准。

---

## 六、干净退出、休眠恢复与 APM / 时钟控制

### 6.1 `ani-switch` v28.1 蓝灯卡死强制退出顺序
**根因**：`appletUnlockExit()` 写在了 `userAppExit()`（`main()` 返回**之后**才运行），libnx `applet.h` 强制要求**必须在 `main()` 返回之前调用**！否则 15s 超时强杀锁死进程致 HOME 蓝灯永久卡死。
**标准顺序（全在 `main()` `return` 前执行）**：① 停后台播放与拉取（仅停播 + `mpvSetWakeupCallback(nullptr)`，勿调 `mpvTerminateDestroy` 防视图/静态析构 UAF）；② 置 `g_shuttingDown` 有界等在途线程（如 1500 ms）；③ **调 `appletUnlockExit()`**；④ 若有分离线程存活，**绝不调 `socketExit()`/`romfsExit()`**，交内核回收。

### 6.2 `ExistingNvReference`、`SelfExit` 与 Sphaira 归还
- `AC-SWITCH`：`consoleInit` → 立即 `consoleUpdate` → 移交 `deko3d` 前用 RAII `ExistingNvReference` 借用活跃 NV 引用 → `consoleExit()`（置 `g_console_released=true`）→ `deko3d` 获取引用 → 释临时引用；若异步日志退出时尚有未落盘债务，直接 `svcExitProcess()`。
- `DIRT2`：正常退出切回 SDL 主线程走 `SelfExit`（applet exit mode 1）；返回 Sphaira 前校验 8 MB `TransferMemory` 全归还 `Perm_Rw`。
- `LaTale`：`OnFocusState` → `PersistThenSuspend`（先存档再冻钟，去重）；`OnResume` → `ResumeAndDropTime`（丢弃休眠 delta 防快进）。

### 6.3 官方 APM 钩子源码与 `FastLoad` 禁令（`FH1_SWITCH/projects/switch-platform/src/fh1_switch_main.cpp:414-434`）
```cpp
void OnSwitchAppletHook(AppletHookType hook, void* param) {
  auto* st = static_cast<AppletHookState*>(param);
  if (!st) return;
  if (hook == AppletHookType_OnExitRequest) {
    if (st->app_ctx) st->app_ctx->QuitFromUIThread();
  } else if (hook == AppletHookType_OnResume ||
             (hook == AppletHookType_OnFocusState &&
              appletGetFocusState() == AppletFocusState_InFocus)) {
    // 退出 FastLoad、Sleep/Wake 或 HOME 返回均会重置 APM 档位，必须重新下发！
    if (st->apm_ok && st->gpu_boost) {
      st->reboost_pending.store(true, std::memory_order_release);
    }
  }
}
```
- **严禁渲染/解码期开 `ApmCpuBoostMode_FastLoad`**（压死 GPU 至 **76.8 MHz**！）。
- 官方 `apmSetPerformanceConfiguration` 推荐档：掌机级联试 **`0x92220007`**（1020 CPU / **460.8 GPU** / 1600 EMC）→ `0x92220008`（460.8 / 1331）→ `0x00020004`（384 / 1331）；底座 **`0x00020004`**（1020 / **768 GPU** / 1600）。
- 超频兼容（`dust2-switch`）：HOS `<8.0.0` 用 `pcvSetClockRate`，HOS `>=8.0.0` 用 `clkrstOpenSession`/`clkrstSetClockRate`，退出恢复默认。


---

## 补充专题：Horizon OS 线程调度、异常蹦床、TLS 隔离与内存映射实战细则

Switch 的 Horizon OS（简称 HOS）既不是标准 Linux，也不是标准 Android。把桌面或移动平台代码搬上来时，绝大多数“莫名其妙的死锁、段错误、异常无法恢复、退出报系统错”都源于对 HOS 底层契约的误解。本节补充一套经过全项目血泪验证的底层避坑细则。

### 一、应用可用核心、线程优先级与合作/抢占调度纪律

1. **只有 3 颗应用核（Core 0 / Core 1 / Core 2）**：Core 3 保留给系统服务与 OS 线程。把桌面上“开 6 个工作线程 + 1 个渲染 + 1 个音频 + 2 个 IO”的拓扑照搬过来，在 Switch 上必然造成严重的跨核迁移与抢占抖动！
   - `DIRT2` 的失败教训：紧凑 5-worker 图直接在加载期死锁；4-sim-worker 图实测**慢 28.5%**。
   - `FH1_SWITCH` 的实测纠偏：把桌面有效的 `gpu_record_thread=1` 强行带到 Switch 上反而制造了 `step_gate` 争用；最终将全部工作线程优先级钳制在 **`[0x1E..0x36]`** 安全区间并回归单线程直录，才跑稳 47.4–48.0 FPS 实机与 60.0 FPS 模拟器。
2. **禁止使用朴素 `std::thread::detach()`**：在 devkitA64 / `libnx` 下，`pthread_detach` 会无条件返回 `ENOSYS (88)`，触发 C++ 运行时的 `std::terminate()`！更致命的是，如果主线程返回而分离线程仍在运行，Homebrew Loader 会直接卸载 `.nro` 映射导致正在跑的线程瞬间 `Instruction Abort` 崩溃。**解法**：改用 `libnx` 原生 `threadCreate` / `threadStart` / `threadWaitForExit` / `threadClose`，配合静态对齐栈或显式 ≥1 MiB 大栈（防止解析深层数据时踩爆 `libnx` 默认小栈，参考 `ani-switch` v30 与 `AC-SWITCH mod_import_menu.cpp`）。
3. **绝对不要用 `svcExitProcess()` 执行正常退出**：跳过 AM（Applet Manager）的 `SelfExit` 通知会直接弹出 HOS 系统错误框。正常退出必须通过 `appletMainLoop()` 收尾、在主线程完成资源/线程/日志清理、于 `main()` 返回前执行 `appletUnlockExit()`（走 applet exit mode 1）。
4. **休眠/切出 HOME 必须重下发 APM 时钟**：很多开发者只在启动时调一次 `apmSetCpuBoostMode` / `clkrst`，结果玩家按一下 HOME 回桌面再切回来，GPU 就悄悄掉回了低频档。务必在 `OnSwitchAppletHook` 监听 `AppletHookType_OnResume` / `OnFocusState`，在恢复焦点时重新确认并下发目标性能档，**且绝不能让 `ApmCpuBoostMode_FastLoad` 残留在渲染期（会把 GPU 锁死最低频！）。**

### 二、动态重编译/重托管的 SVC 页保护与 NEON 异常蹦床

对于需要虚拟地址空间保护、写监视（write-watch）或客体信号模拟的项目（如 `FH1_SWITCH`、`DIRT2`、`RealRacing3-switch`），必须严格对齐以下 3 条红线：

1. **清楚区分 `SVC 0x73`、`SVC 0x74` 与 `SVC 0x77` 的互斥边界**：在 HOS 中，不同的别名映射与内存状态属性不可随意混搭。例如 `FH1_SWITCH` Pass 31 确认 **`SVC 0x73` 在 `SVC 0x74` 映射路径下不可用做页监视**，这直接导致依赖页监视的 `d3d_slice=2` 在 Switch 上退化成慢速逐字比较，必须果断关闭。
2. **内存池分配对齐守则**：
   - 在 Switch 1 `svcMapMemory` 路径中，盲目给 `dlmalloc` 上 **2 MiB `memalign`** 会产生巨大对齐空洞，直接让堆消耗翻倍。
   - 在 Switch 2 `mimalloc` 路径中，请求 **`>64 KiB` 对齐**会直接旁路预管理 Arena，在明明还有 **8.5 GiB 空闲内存**时返回 `nullptr`！
3. **三阶段 NEON 异常蹦床与线程局部保存区**：当异常处理器接管客体空指针/页故障或进行跨 ABI 回调时，必须完整保存/恢复通用寄存器与 `v0..v31` NEON 向量寄存器，绝不能假设编译器不会在异常处理路径上踩坏浮点状态；在 Android Bionic `.so` 重托管中，还必须预留充足的 TLS 槽位对齐区（如 `g_tls_nn_threadtype_pad[512]`）防止客体与宿主对 `tpidr_el0` 偏移的读写互相覆盖。

### 三、Bionic / Linux / Win32 → HOS/Newlib ABI 易错陷阱核对表

| 源 ABI 契约 | HOS / Newlib 陷阱 | 必须手写/拦截的正确行为 |
| --- | --- | --- |
| **Bionic `__atomic_cmpxchg`** | 返回值语义与直观相反 | **返回 `0` 代表 SUCCESS**（非 0 代表失败），绝不可直接映射到 C++ `compare_exchange` 的 `bool`！ |
| **Bionic `__atomic_inc`/`__atomic_dec`** | 容易误返回新值 | 必须返回**操作前的旧值**（`fetch_add(1)` / `fetch_sub(1)`） |
| **Win32 `SleepEx(0, TRUE)`** | 客体高频空转轮询直接烧干 1 颗 A57 核心 | 替换为可调微秒休眠（如 `render_idle_sleep_us=200` 或 `20`），把渲染 CPU 从 `839 ms/s` 压到 `242 ms/s` |
| **POSIX `WaitMultiple` 轮询** | 1 ms 轮询白耗唤醒开销 | 改为事件驱动等待对象（`rexglue` E1 `#463`），轮询线程 CPU 从 `30 → 2 ms/s` |
| **Win32 `CRITICAL_SECTION`** | 跨核自旋过长或每调一次 `mutex` 进内核 | 先读后暂停 + 有界自旋（`4c77124`），高热点改为 `FastRecursiveMutex` |
| **C11 `thrd_success`（跨静态库）** | Mesa 内部定义为 `0`，工具链定义为 `4` | `objcopy --redefine-syms` 私有重命名冲突库的线程符号 |
| **i386 TLS (`%gs:`/`%fs:`)** | AArch64 无对应段寄存器 | 由 `WANGAN` 自研加载器维护每线程虚拟段基址指针并绑定固定寄存器/TLS 槽 |


### 四、实机独立安装版 NSP 启动崩溃隐藏大坑：`SessionCountMax = 1` (`0x00010801`) 与强符号 `__appInit()` 抢先自取句柄（`FH1_SWITCH` Pass 34b）

当项目从 hbmenu Title-Takeover `.nro` 走向**真机 HOME 图标独立安装 `.nsp`**，且运行时需要通过回环 IPC（`svcCreateSession` + `svcSendSyncRequest` 传递 `CUR_PROCESS_HANDLE`）自取真实 `KProcess` 句柄来执行 `SVC 0x74/0x77` 多视图内存映射时，会撞上一个在模拟器上几乎从不触发的实机独占启动秒崩：

- **故障现象与根因**：Horizon OS 内核为标准零售应用（`ResourceLimitGroup_Application`）分配的 **`LimitableResource_SessionCountMax` 额度仅有 `1` 个**！而 `libnx` 默认的弱符号 `__appInit()` 一上来就会调用 `smInitialize()`（底层 `svcConnectToNamedPort("sm:")`），直接占满 `1/1` 的会话限额；等到进入 `main()` 再调用 `svcCreateSession` 创建回环会话时，实机内核必然立刻返回 **`0x00010801`（`ResultLimitReached`）** 导致映射失败秒退！
- **唯一根治配方（四件套缺一不可）**：
  1. **覆盖强符号 `extern "C" void __appInit(void)`**：在调用 `smInitialize()` **之前**（此时会话占用为 `0/1`），先执行 `fh1_acquire_own_process_handle_early()` 完成回环 `KProcess` 句柄提取，并**当场 `svcCloseHandle` 关闭回环 Server/Client 两端会话句柄**，把 `SessionCountMax` 额度归还到 `0/1`，随后再按标准顺序初始化 `smInitialize()` / `fsInitialize()` / `hidInitialize()`；
  2. **`main.npdm` 必须分配非零 `system_resource_size`**：将 `main.npdm` 偏移 `0x14` 处的 `system_resource_size` 设为 **`0x1000000`（`16 MiB`）**，供内核为独立 NSP 进程建立海量别名页表；
  3. **补齐 SVC 白名单**：NPDM 必须同时放行 `svcCreateSession (0x40)`、`svcReplyAndReceive (0x43)` 与 `svcFlushDataCache (0x2B)`；
  4. **NACP 双字节确认**：成品回读确认 `control.nacp[0x3035] == 0x00`（禁自动录像）且 `control.nacp[0x3027] == 0x00`（`AddOnContentRegistrationType = AllOnLaunch`）。
