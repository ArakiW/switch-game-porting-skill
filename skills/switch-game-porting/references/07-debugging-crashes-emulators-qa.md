# 07 · 崩溃错误码速查、模拟器差异矩阵、自动化 QA 与防假绿铁律

本文是排障与验收速查手册：收录全部项目实遇的 20+ 个 Horizon Result 码与 ARM64 ESR/FAR、本地 `<emu-testbed>` 测试环境规格、五大运行环境差异矩阵、自动化 QA/硬件条码/Fuzzing 配方，以及 12 条防假绿/防假红工程治理铁律。

---

## 一、Switch 崩溃、Result 错误码与 ESR/FAR 诊断百科

| 错误码 / 现象 | 常见误判 | 真实根因 | 已验证修复 | 来源 |
| --- | --- | --- | --- | --- |
| **`2128-0007 (0xE80)`** `am` (`0100000000000023`) 紫屏重启 | 怪固件 (22.5/23.0.1)、排插件、误以为其他 NRO 对照=NSP | (A) 成品 NACP `0x3035 = 2` 自动录像，直接 NSO 未在 `__appInit` 前预留 96 MiB；(B) Title ID 缺 `0x8000` 应用位 | (A) 改 `0x3035 = 0`；(B) 置位 `0x8000` 并从成品回读 | `AC-SWITCH`, `RR3` |
| **`0x1759` (5977)** `nvMapCreate` | 误怪模拟器 `NVDRV STUBBED` | 用户态拒 `size==0`、未 4 KiB 对齐或 `pitchStride==0` | 对齐 `0x1000`、尾加 `0x400`、显式填 `pitchStride` | `WANGAN` M4-03 |
| **`0xD401`** `InvalidMemoryState` | — | (A) `AliasCode` 二次改权或 `None→None`；(B) `SVC 0x74` 调 `SVC 0x73`；(C) 堆缺 `BIT(23)`；(D) 退出未解 `0x74/0x78` | (A) 页合并单次切换；(B) 改 `SVC 0x75`；(C) 经 `0x77+0x73` 提升；(D) 逆序全解 | `RR3`, `FH1` |
| **`0xCE01` / `0x1CE01`** 资源耗尽 | 以为 RAM 满 | (A) 第 11 个 `CodeMemory` 对象超上限 10；(B) 碎片化 4 KiB 映射耗尽 `KMemoryBlock` slab | (A) 限 Arena 数（Box64=6）；(B) 合并为 1–2 MiB 粗粒度 tile | `RR3`, `DIRT2`, `FH1`, `WANGAN` |
| **`0xDC01`** `InvalidMemoryRange` | — | 普通 `svcMapMemory` 混入 `virtmemFindCodeMemory` 区间 | 分离地址池，不混用 | `RR3` v15 |
| **`0xD801` / `0xE401`** `InvalidHandle` | — | 独立 NSP/Eden 下 `envGetOwnProcessHandle()==0` 时调 `SVC 0x77` | 回环 IPC `0x40/0x43/0x21` 自取句柄，或退回 `0x4B/0x4C`/`0x04` | `DIRT2`, `FH1`, `RR3` |
| **`0x2B59`** `BadGfxDequeueBuffer` | GPU 驱动崩 | 同进程 `consoleInit/Exit` 后热切 Mesa EGL | 禁混用控制台软帧缓冲与 EGL | `RR3` 0.18.3 |
| **`0x1272`** `AlreadyOpened` | — | EGL 打开默认 `NWindow` 后再调 `viOpenDefaultDisplay` | 统一窗口所有权或开独立 `vi:u` 会话 | `WANGAN` |
| **`0x1159`** `UserBreak` / Abort | — | (A) `hidGetSharedmemAddr()==nullptr` 时读触控；(B) `hidInitializeTouchScreen` cmd 11 被拒；(C) 后台线程存活强拆退出 | (A) 判空；(B) 跳过 init；(C) 回 SDL 主线程走 `SelfExit` | `RR3`, `DIRT2` |
| **`0x4B59`** `IncompatSysVer` | 音频损坏 | HOS 3.0.0 调 4.0+ `audoutFlushAudioOutBuffers` | 等释放→`Stop`→`Contains` 确认→释放 | `WANGAN` |
| **`0xD5C`** GPU 通道超时 | — | `deko3d` AutoKick 缺 SDK 围栏记账 | 改每 16 次操作调 `Gpu::checkpoint()` | `DIRT2` |
| **`ENOSYS = 88`** `std::terminate()` | — | `libnx 4.12` 缺 `__syscall_thread_detach` 致 `std::thread::detach()` 抛异常 | 自供强符号后台 `svcWaitSynchronization` 回收线程 | `FH1`, `DIRT2` |
| **`sqlite=1802 (EIO)` / `28`** | 文件损坏 | `sdmc:` devoptab 下 `open+mmap+fsync` 不稳 | 改单文件原子 JSON 或二进制容器 | `ani-switch` v0–v5 |
| **`ESR 0x92000005`** (Data Abort L1) | 误解码为 PAC/SPAL `0x0C` | 映射前发布 `loadBias` 或对称 `±4G` 误杀实机 +259 GiB 堆指针 | `loaderMainImageMapped()` 守卫 + 放宽 `[-4G, +512G)` | `RR3` 2026-11-10 |
| **`ESR 0x92000006` (`FAR=0x28`)** | 普通空指针 | `tpidr_el0==0`，Bionic 栈金丝雀读 `[tpidr_el0+0x28]` | 所有入口与线程蹦床包 `GuestTlsScope` | `RR3` 0.19.0 |
| **`ESR 0x92000147`** | — | 在 `SVC 0x77` **之后**调 `armDCacheFlush(processBacking)` | 必在 `SVC 0x77` **之前** flush | `RR3` 2026-11-03 |
| **HOME 后蓝灯永久卡死** | — | `appletUnlockExit()` 放在 `userAppExit()`（`main()` 返回后） | 移回 `main()` 返回**前**；禁调 `socketExit`/`romfsExit` | `ani-switch` v28.1 |
| **Citron `0xC0000409`** (`ucrtbase`) | 怪 `NVDRV STUBBED` | MME `FillRegisters` 宏上传向量引用失效 | `--wrap=nvIoctl2` 重写单块 8,192 B；或切 Ryujinx | `AC-SWITCH`, `WANGAN` |
| **Citron `0xC0000005`** (`PRET`) | Shader 语法错 | GLSL `main()` 提前 `return` 让 `uam` 生成 `PRET` | 改结构化 `if / else if / else` | `AC-SWITCH` |

*跨次崩溃比对诀窍*：同固件下始终用 **`PC − 模块基址`** 和回溯相对偏移比较（`AC-SWITCH` BOOT-02）。

---

## 二、模拟器差异矩阵与本地测试环境（`<emu-testbed>`）

- **本地便携环境规格**：`<emu-testbed>/Eden-v0.2.1/`，含 `eden.exe`（62.0 MB Qt GUI，支持截图/DSU）、`eden-cli.exe`（34.4 MB CLI 无头，`-g <.nro|.nsp>`）、`<keyset-file>`（15,834 B）、Switch **23.0.0 固件**（238 个 NCA 文件，`HOS 23.0.0 测试固件.zip` 340 MB）。
- **项目隔离模式**：每项目拷贝独立 `user\sdmc\switch\<app>\` 并自动正则修改 `qt-config.ini` 静音（`volume=0`, `audio_muted=true`, `muteWhenInBackground=true`）。

| 环境 | 最适合做什么 | 全部已记录的差异与坑 |
| --- | --- | --- |
| **Eden v0.2.1** | CPU/内核/GL 回归、自动化 CLI/GUI CI | ① Guest `stdout` socket IPC（`WriteBuffer 0x100 > 0x80`）**永久阻塞 `printf()`** → 改 256 槽异步环泵；② `fsdev_write`/`IFile::Flush` 丢末行 → 改逐行 `open+write+close`；③ Capture 截图造成 **~2.1 s DSU 轮询静默窗** → 脚本等 ≥2.4 s 再注输入；④ `pthread_create` 延迟调度（勿在 `set_name` 等 `WaitStarted`）；⑤ 高频写文件崩 `Service.FS rc=-1` → 45-tick 合并刷盘；⑥ `libdeko3d 0.5.0` 首提交崩 `maxwell_3d.cpp` |
| **Citron** (`0237a9b88`) | 非 GPU 服务自检、MME 诊断 | ① `dkQueueCreate` 崩宿主 `0xC0000409`；② 缺 Maxwell `PRET` 流分析（`0xC0000005`）；③ `ani-switch` 卡在 `lblInitialize` 后（`RR3` NRO 可跑）；④ GUI 丢 stdout/stderr，t=0.014s 覆写 `sdl2-config.ini` 阻 Trace 日志 |
| **Ryujinx / Ryubing** | **真 `deko3d` GPU 像素回读、3D NSP 实景** | ① 两个已修 Ryubing GL Bug：漏转发 `MultisampleEnable`；同 Bpp 恒等 DMA 拷贝把像素数当字节数（128×96 只剩 32×96）；② 更新器递归删共享目录 `*.ryuold`（须独立 12 文件拷贝）；③ NRO 只读锁冲突默认 RW 打开 |
| **Host Mesa** | 逻辑回归 / 像素 oracle | **`llvmpipe`** 快 38.75× 但出**单色空帧**；截屏/视觉验证**必用 `softpipe`**（0.6 FPS） |
| **Switch 实机** | 唯一终极真值 | 内存/核数/频率/堆偏移(+259G)/`AM`/`NVN`/`deko3d` 行为/SD 吞吐均与模拟器存在实质差异 |

---

## 三、自动化 QA、硬件帧号条码采集与 Fuzzing 配方

1. **实机 80 块二进制帧号条码采集**（`LaTale-Switch` `docs/acceptance/display-capture.md`）：写入 `sdmc:/latale/frame-capture.txt` 内容 `LTFRAMECAPTURE 1` → 在 `(64, 640)` 画 `640×12` 80 块黑白条码；掌机用 240 FPS 相机、底座用无插帧 HDMI 采集 ≥600 帧间隔，跑 `verify_switch_display_capture.py --require-hz 59.9`，数学证明真实刷屏与最大持帧 ≤25 ms。
2. **脚本化输入 + 自动截屏**（`DIRT2` `Test-Nsp-OnEden.ps1`）：通过 `env.txt` 注入 `DIRT2_INPUT_SCRIPT="20 start 0.4; ... 48 ry=0.5 2.0;"` 与 `DIRT2_SCREENSHOT_EVERY/COUNT`，配 `-UseRomfsOnly` 验零松散文件、`-CleanConfig` 验首次配置生成。
3. **硬件级 Maxwell 原语自检**（`FH1` `deko3d-xenos-render-test.nro`）：`RT.0–RT.10` **37/37 PASS**（含 `RT.5w` 直查原始 Maxwell 命令字 `0x90110369`/`0x600808E4` 与 `RT.10` `16×16×16` 3D LUT 跨切片 `z=0/8/15` 像素回读）。
4. **红手套导航与 400s Soak**（`RR3` `.build/gate.ps1`）：73 项变异验证契约 + `glScissor` 检橙按钮自动进赛道 + 32 位 `sdist` 差值按**有符号 `int32_t`** 防 4.29B 回绕尖峰 + 180° 轨道死循环检测。
5. **差分与 Fuzzing 基线**：
   - `DIRT2`：Unicorn `UC_MODE_32`（1,346×256）、从真实生成 C 抽出与原生 Hook 对拍（10,000 + 70,000 次）、GCC 16.1 vs Clang 22 Unicorn（**16,384 例**）、`WRITE_DISCARD` 1,000× 压测。
   - `WANGAN`：ELF32 Loader **60,161 例** ASan/UBSan（抓出 `DT_NEEDED` 缺 `memchr` 越界读 `F-OOB-1`）；JVS **600,500 例** Fuzz（抓出 `CMD_READ_ANALOGS` 越界读 `E0 FF 03 22 11 35`）。

---

## 四、防假绿 / 防假红 12 条工程治理铁律

1. **五级证据严禁混淆**：`静态审阅/源码` ≠ `宿主编译/单测` ≠ `目标编译/结构审查` ≠ `成品回读/模拟器运行` ≠ `Switch 实机验证`。
2. **三级观测强度**：**`像素/截图级` > `日志级` > `静默无报错级`**（曾有“自检全绿”而截屏含 3 条红字错误！）。
3. **固定 7 词状态表**：`NOT_STARTED` / `IN_PROGRESS` / `PASS` / `FAIL` / `BLOCKED_INPUT` / `BLOCKED_ENV` / `DEFERRED`（缺项填 `UNKNOWN`）。
4. **强制区分度/消融实验（Ablation）**：每项测试须有负控或单行回退证明会变红，并断言消融标记**确实落地源码**；区分退出码 2（用法错）与测试失败。
5. **PowerShell `-match` 假阳性大坑**（`ani-switch`）：`-match` 不区分大小写，`Fault` 会误命中 `Using de[fault] NAND`！**必用 `-cmatch` + 词边界**：`'SIGSEGV|SIGABRT|\bFatal\b|Unhandled [Ee]xception|Guest [Ff]ault|ApplicationProcessorException'`。
6. **权威门禁期间冻结主干树**：门禁多次重建做消融，并行改源码会产生自相矛盾的 13/2 vs 15/0 结果。
7. **唯一临时目录**：禁硬编码 `/tmp/elf32-tests`，并行任务用 `WORK=...-$$`。
8. **判据行首锚定 `^`**：防子串撞车（`sysenter criterion exit=` 撞 `enter criterion exit=`），`SKIP` 不打印标记行。
9. **三重新鲜度不变量**（`FH1`）：查每 TU `.err` 为 0 字节且无 `error:`；查 `.nro` 比 `.elf` 新且 `elf2nro.err` 空；查 SD 卡实际部署 SHA-256 匹配当前产物。
10. **Windows `ENOSPC` 磁盘满伪装**：`E:` 写满曾伪装成 `ld: Input/output error` 并静默截断写入！编辑前后记录 SHA-256。
11. **按自有 PID 清理模拟器进程**：**严禁** `Stop-Process -Name eden*` 误杀共享同一台机器的其他并行项目！
12. **日志与探针防误读**：`printf` 宏里写 `{}` 会原样输出字面量（用正控探针确认宏已编入）；查 session banner 数（必须为 1）防混入旧轮次；先查去重地址数再怪模拟器放大故障（1,024 行往往是 `1024×4 B = 4 KiB` 线性页扫描！）。


---

## 补充专题：从十六进制崩溃报告到源码行号的完整排障手册

实机崩溃不可怕，可怕的是没有结构化地锁定现场。本节整理了一套跨 6 大移植项目反复验证的**标准崩溃分诊流程（Triage Playbook）**，帮助你在 10 分钟内从一份冷冰冰的 Atmosphere Fatal 报告或日志断尾定位到真正的第一失效层。

### 一、标准六步崩溃定位流程（每次崩溃按顺序走，绝不跳步）

1. **先锁定“真实运行的程序身份”**：拿到报告第一件事不是读寄存器，而是核对本次会话的 `BUILD_ID`、程序 SHA-256、固件版本、CFW 版本、启动入口（HOME NSP / 转发器 / HBL NRO）、以及活动 SD 覆盖层路径。若缺任意一项，立刻标记证据不足，避免拿旧包日志修新代码。
2. **用 `PC - module_base` 归一化地址**：Switch 开启 ASLR 后每次启动模块基址不同，直接比对绝对地址毫无意义。先从 Fatal 报告读取故障 `PC` 与 `LR`，减去对应模块基址得到相对偏移，再喂给 `aarch64-none-elf-addr2line -e <unstripped.elf> -f -C -i <offset>` 还原出精确函数名、文件名与内联调用栈。**发包时永远保留一份与成品同源的未剥离（unstripped）`.elf` 归档！**
3. **区分崩溃类型与 ESR / Result 来源**：
   - 如果是 **系统进程崩溃**（如 `Program ID = 0100000000000023` 系统 `am`、`0100000000000010` `nvdrv` 或 `fs`），说明问题出在你的 **外部契约**（NACP 元数据、NPDM 权限、共享内存/GPU 通道协议、文件句柄泄漏），此时只查自己应用内的 C++ 逻辑往往南辕北辙！
   - 如果是 **应用自身异常**，先看 `ESR` 与 `FAR`：`FAR == 0x0` 或极小偏移通常是空指针解引用；`FAR` 落在客体保留地址区间说明重编译/重托管的物理映射或页保护（`SVC 0x73/74/77`）未就绪；如果是 `Instruction Abort` 落在非代码段，重点排查跳板/虚表损坏、`std::thread::detach()` 导致 NRO 提前卸载、或 Box64 Arena 写权限未切换。
4. **判断“最早失效层”而非“最后报错层”**：例如 `DATA-01`（Laguna Seca 加载停在 `2048/3710`）表面是贴图加载后的几何上传崩溃，真正根因是普通赛道路径逐块申请 `DkMemBlock` 耗尽句柄/内存；`DATA-04`（阿斯拉达“像贴图花了”）表面是渲染贴图异常，先证明 39 张贴图顶级 mip 与 PC 逐字节一致后，才锁定是 66 个子网格顶点恢复错误。**每次排查强制写下“排除了什么”和“当前最早确认失效的那一层”。**
5. **一次只改一个变量做 A/B 对照**：当年 `AC-SWITCH BOOT-01` 曾经历升级固件、排查插件（如 SaltyNX）、反复重装的弯路，直到保留原 NSO/NPDM/图标、**只改 `NACP 0x3035` 一个字段**才瞬间实机进游戏。遇到偶发白闪、启动挂死或紫屏，严禁一次提交 5 个“顺手优化”。
6. **区分“模拟通过”与“实机通过”**：针对模拟器（Eden / Citron / Ryujinx）与实机的经典差异，必须独立核对：
   - **权限与沙盒**：模拟器普遍放宽 NPDM 文件系统位与 SVC 限制；
   - **硬件缓存/压缩/屏障**：模拟器往往忽略 `dsb st`、`DkBarrier_Primitives` 缺失 WFI/TEX 失效、以及 `RGB10A2` `HwCompression` 失步，导致 `FH1_SWITCH` Pass 19/31 出现的“模拟器完全正常、实机纯白闪屏”；
   - **真实频率与带宽**：模拟器跑在桌面 4+ GHz CPU 与几百 GB/s 显存上，完全掩盖 Tegra X1 3 核 A57 与 25.6 GB/s 带宽瓶颈；
   - **SD 随机 I/O 延迟**：模拟器直接读写宿主 NVMe SSD，永远测不出 `sdmc:` 小文件 `stat`/`fflush` 的真实灾难。

### 二、自动化 QA、回归基准与防假绿 12 条细则补充

为了防止“改好 A 坏了 B”或“把根本没执行到测试路径当成 PASS”，每个达到可玩阶段的项目建议建立以下 4 层自动化回归网：

1. **宿主侧无头单元测试（毫秒级）**：验证字节序、重编译器指令语义（如 `DIRT2` 的 70,000 次 Unicorn 差分测试）、格式解析器（如 `AC-SWITCH` `ACRP` / `RR3` `test_kn5_converter.py` 16 条往返测试 / `test_track_converter.py` 6 条赛道测试）、存档多代损坏注入（`GenerationStore`）、以及输入边沿状态机（如同时按住升降挡松一键不产生伪造新沿）。
2. **静态产物与二进制门禁（秒级）**：在每次构建后自动跑脚本检查 `DT_TEXTREL == 0`、`DT_RELR == 0`、无意外 `UNDEF` 符号、NRO/NSO 大小预算、NACP `0x3035 == 0`、NPDM `npdmtool` 差分、以及所有引用文件哈希与清单一致。
3. **模拟器确定性回放与条码对齐（分钟级）**：利用固定种子与脚本化输入（如 `fh1-hitch-drive.fh1test`、`RT.0–10` 37 项检查、80 块帧号条码同步抓拍），自动检测黑屏、纯白闪屏、丢帧尖峰与像素回归。每次画质/条纹排查前先跑一次**原样替换负控**证明捕获流水线本身逐像素可复现！
4. **实机专项验收表（发布前必跑）**：冷启（干净 SD 数据 + 升级存档各一次）、可见首帧计时、主菜单响应、核心场景连续跑图/比赛、音频连续性、手柄/扳机/触控/断连重连、HOME 切出与休眠唤醒恢复（验证 APM 频率重下发！）、正常退出（不报系统错误）及重进读档。**凡是没在真机上实际跑过的项，报告里必须用粗体写明 `NOT_RUN_ON_DEVICE`，绝对禁止口头含糊为“已验证”。**

### 三、常见“假绿（False Green）”信号识别表

| 看起来像成功 | 实际可能隐藏的致命问题 | 必须补做的真验证 |
| --- | --- | --- |
| 编译/打包命令 exit 0 | 工具内部子命令失败、非标 NSO 转换器产出损坏段/BSS、旧脚本打包旧 ELF | 解析产物头/段/Build ID 与反向加密回读 |
| 模拟器进了主菜单 | 实机无 SD 权限、缺 `0x3035` 紫屏、未测过真正的 3D 驾驶/战斗负载 | 实机安装版从 HOME 启动并跑进核心玩法 |
| 某优化让 FPS 变高了 15% | 其实只是画面黑屏/丢了阴影/跳过有效 draw（如 `bsk=14` 砍掉真绘制） | 截图逐项核对视觉一致性 + 同机位对比 |
| 日志打印“异步工作线程跑了 150 ms” | 误以为卡死了主线程，其实主线程等待时间为 0 ms | 把后台耗时与主线程 fence/wait 耗时拆开统计 |
| `mediump` 编译零警告零报错 | `uam` 静默忽略并产出完全相同的 FP32 指令 | 检查最终反汇编机器码与实机 GPU 时间 |
| 残差校验通过（`max dev = 2.79e-08`） | 与解密共享同一份掩码，掩码错时仍自洽 | 用独立于实现的判据交叉验证（如法线 vs 绕向一致率） |
| 删掉大 `.o` 后 ELF 变小了 9 MB | `elf2nro` 早已 GC，最终 NRO 字节数 0 变化 | 直接比较最终发包 `.nro`/`.nso` 字节数 |
