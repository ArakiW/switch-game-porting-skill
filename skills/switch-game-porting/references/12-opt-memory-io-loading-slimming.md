# 内存池、SD I/O、启动首帧、NRO 与 RomFS 瘦身优化手册

零售版 Nintendo Switch 给普通应用留下的可用物理内存约 **3.2–3.5 GiB**（若误开自动录像或运行在 Applet 模式则会大幅缩水），而 MicroSD 卡随机小文件读取延迟在 `sdmc:`（Horizon `fsp-srv` IPC）下更是灾难级瓶颈。本手册汇总 各移植工作区 全部 **8 大项目** 在 **内存池（Arena）、栈空间回收、SD I/O 缓存与异步日志、冷启动/首帧加速、以及 NRO/RomFS 体积瘦身** 上的实战配方与实测数字。

---

## 一、8 大项目内存预算与 Arena 工程全景表

| 项目 | 内存瓶颈与事故 | 最终工程方案 | 实测收益 |
| --- | --- | --- | --- |
| **`AC-SWITCH`** | `DATA-01` Laguna Seca 加载停在 `2048/3710` 块闪退（一块网格一个 `DkMemBlock`）；E 轮后台缓冲超配 | 不可变赛道块统一装入共享 **`ImmutableMeshArena`**；纹理改用跨度复用 **`TextureArenaSpans`**；保留 **96 MiB 堆安全余量** | 完成全部 `3710` 块加载；E 轮目标瘦身 **−66.75 MiB** |
| **`DIRT2`（Switch 1 & 2）** | 宿主线程默认栈巨大白吃数百 MiB；Switch 1 `svcMapMemory` 2 MiB 对齐空洞翻倍堆耗；Switch 2 `>64 KiB` 对齐绕过 `mimalloc` 返回 `nullptr`（明明剩 8.5 GiB！） | 缩减宿主线程栈（**`64 → 8 MiB`** / **`16 → 2 MiB`**）；对齐严守 `<=64 KiB`（Switch 2）与避免盲目 2 MiB `memalign` | **直接省下 `−430 MiB` 宿主栈内存！** 彻底消除虚假 OOM |
| **`FH1_SWITCH`** | `0xCE01` 代码别名分配失败；3 帧在途浪费显存 | **`16 MiB CodeAliasSlabPool`** + **`1 MiB` tile** 池化；`kFramesInFlight` 回归 **`2`** | 彻底修复 `0xCE01`；省下 **12 MiB** 额外帧缓冲 RAM |
| **`WANGAN_SWITCH_STARTER`** | 单一总池混用导致频繁 `ENOMEM`（19 次） | **v7 内存预算分离**（代码/JIT `112 MiB arena[0]`、纹理、音频、通用堆硬隔离） | **`ENOMEM` 从 `19 → 0`！** |
| **`LaTale-Switch`** | 2D 大地图全量 PNG 解码暴涨峰值内存（room 920 高达 `16.68M` 像素）；切换地图残留旧贴图 | **`32×32` 紧凑 PNG 流送** + `bgsolid` 纯色背景快路径 + **Wave 24 `64 MB` 硬上限与立即驱逐** | room 920 **`16.68M → 3.51M`**；解码峰值仅 **`1.11 MiB`！** |
| **`RealRacing3-switch`** | 启动阶段反复解析大索引与散文件拖慢 120 s；线程栈虚高 | **Pinned 4.2 MB** 常驻核心区；精简调用栈与局部数组 | 关键启动期 **`120 s → 10 ms`**；栈帧 **`8,272 → 2,640 B`** |
| **`ani-switch`** | 高码率 HLS 分片缓存失控与 OOM | 严格限制 **`24 MiB / 6 MiB`** 无缝 HLS 双级缓冲；最多 **2,000 个分片 / 24 MiB** | 长时间连播零 OOM、切集无卡顿 |
| **`ac-android`（跨平台警示）** | 以为磁盘 DDS 很小就够用 | 实测解码为全量 RGBA8 后 Abarth+Magione 达 **`526 MB`**（远超 `192 MB` 早期预算！） | 逼迫工程优先引入压缩纹理与按需流送 |

> **跨项目铁律**：
> 1. **绝不要按“磁盘文件大小”估算 GPU 驻留**！DDS/PNG/ZIP 解压展开后往往暴涨 3–8 倍，必须分别统计 CPU 解析峰值、GPU 实际驻留、暂存上传（staging）和重复纹理。
> 2. **不要为每一块网格、每一张小图单独申请一个 `DkMemBlock`**（Horizon `nvdrv` 句柄与映射粒度有硬上限且极其昂贵），必须使用共享 Arena + 空闲块管理。
> 3. **小心 `align > 64 KiB`**！在 `mimalloc` 等现代分配器中，超 64 KiB 对齐会直接旁路预管理 Arena 导致明明有几 GiB 空闲却返回 `nullptr`。

---

## 二、SD 卡（`sdmc:`）I/O、缓存、异步日志与合并刷盘优化

Switch 的 `sdmc:` 每次 `open` / `stat` / `write` 都要穿过 `fsp-srv` IPC，一次同步小文件 `stat` 或 `fflush(log)` 在热路径上可以拖慢数毫秒到数十毫秒。

| 项目 | 痛点 | 生产方案 | 实测收益（精确数据） |
| --- | --- | --- | --- |
| **`AC-SWITCH` (`ACRP`)** | 启动日志出现 **17,664 个** 包内小文件，SD 拷贝极慢、打开极慢 | 打包为 **`small_resources.acrp`**（定长头 + 索引，单条目上限 64 KiB，开局绝不整包解压，**松散覆盖优先**，存档/MOD 放外部） | 小文件读取/部署显著加速，**`ACRP` 体积/IO 开销 −74.04%** |
| **`AC-SWITCH` 异步日志** | 同步写 SD 日志卡顿主渲染线程 | 独立日志环形缓冲 + 后台写盘线程 | 日志热路径阻塞 **`27.1 ms → 0.013 ms`**（**2,084× 提升！**） |
| **`RealRacing3-switch` 3 级 Stat 缓存** | VFS 每帧成百上千次 `stat()` 查文件是否存在 | 实现 3 级内存缓存（槽位 **`1024 / 16384 / 8192`**）拦截重复存在性查询 | 几乎彻底消除运行期冗余 `stat` IPC |
| **`RealRacing3-switch` 日志静默** | 调试期打印 **44,386 行**日志直接拖死帧率 | 生产构建默认关闭高频运行日志 | **`44,386 → 0` 行**，帧耗时 **`41.87 → 7.14 ms`（5.86×！）** |
| **`LaTale-Switch` 合并刷盘与异步存档** | 频繁小块写入与同步存档停顿 | **45-tick 合并刷盘（coalesced flush）** + 异步存档线程（先写临时文件验证后原子替换） | 存档阻塞 **`53.1 ms → 0.007 ms`** |
| **`ani-switch` 异步 Stdout 泵** | 标准输出同步刷写卡死 UI/播放器 | **256 槽异步 stdout 环形泵** | 彻底消除日志 I/O 导致的掉帧与音画不同步 |
| **`DIRT2` 禁磁盘 Shader 缓存** | Switch 1 上 `DXVK_SHADER_CACHE_PATH` / Mesa 磁盘缓存与 `rt::log` 抢 `fsFileWrite` 导致启动卡死 + 断电撕裂 LUT 报 `std::bad_alloc` | 强制 `--no-disk-shader-cache` 并为 LUT 解析加边界保护补丁 `0002` | 消灭启动死锁与异常崩盘 |

> **SD 卡安全红线**：如果一个游戏必须用磁盘缓存，**绝不能和日志线程并发狂写 `sdmc:`**，且必须在强制断电/强退后具备损坏检测与静默丢弃重建能力（参考 `DIRT2` `1.2B XFB count` 撕裂案例）。

---

## 三、冷启动与“可见首帧”加速工程

很多移植项目被用户吐槽“点图标黑屏好几秒像卡死了”，根因几乎都不是运行慢，而是 **重资产同步初始化挡在了第一张可见画面之前**（见 `AC-SWITCH` `BOOT-04` 与 `BOOT-05`）：

1. **五段独立计时**：必须分别打点记录 `HOME 点击 → 应用入口 → 首次 GPU 提交 → 首张可见画面 → 主菜单可操作`（注意：CPU 已结束录帧不代表 GPU 已把首帧画出来，需等相应 fence 并另行录像验证！）。
2. **轻量鸣谢/标题先行**：不要在画第一张鸣谢图/Logo 之前初始化完整 HUD、太阳阴影与反射立方体！先用零成本 2D 绘制亮出“正在准备”或鸣谢界面，再在明确的加载画面后分步加载重资源。
3. **拆解隐形首启阻塞**：`AC-SWITCH` 曾发现首启跑分推荐在菜单显示前同步扫描整条测试赛道 `ACSD`（约 **144 MB**），导致缩略图已装完却仍像卡死。所有大文件校验必须改为**有进度条、可取消的分块异步工作**，分别记录读盘、哈希与退出阶段。
4. **冷热双存档验证**：发包时必须同时测一次**干净 SD 数据冷启**和一次**旧版升级存档冷启**。

---

## 四、NRO 与 RomFS 体积瘦身归因与实战

### 4.1 `FH1_SWITCH` `91.34 MiB` NRO 瘦身归因分析（`projects/nro-slimming/PLAN.md`）

在优化 NRO 体积前，**必须先用 `aarch64-none-elf-size -A` 对全部目标文件做精确归因，绝不凭感觉删代码**：

- 基线数据（455 个 `.o` 文件）：NRO **`95,776,824 B`（`91.34 MiB`）**，ELF `101.3 MB`。
  - `.text` = `110.9 MB`（`obj-aarch64`: 97.2 MB / 235 TU；`sdk-obj`: 13.8 MB / 220 TU）→ 链接 GC 后 ELF `.text` = **`71.9 MB`**。
  - `.data` = `6.6 MB` — 其中 **`pinyon_shift_init.o` 单文件独占 `6,712,416 B`（`6.40 MB`）**，全装的是 `PPCFuncMappings[]`（`419,525 × 16 B`）！
  - `.rodata` = `3.6 MB`（最大单 TU `graphics_register_file.o` 仅 122 KB，无大目标）。
  - **`.rela.dyn` = `10.5 MB`** — **99% 是指向 `PPCFuncMappings[i].host` 的 `R_AARCH64_RELATIVE` 重定位条目**（`419,525 × 24 B ≈ 10 MB`），全被嵌进了 NRO！
- **Phase B 外置化方案（立省 `~14–16 MB` NRO！）**：
  - 将 16 B `{guest_addr, host_ptr}` + 24 B `.rela.dyn`（合计 **16.4 MB**）替换为外部 `sdmc:/switch/fh1/ppc_func_mappings.bin` + 紧凑 `uint16_t` ordinal 表（`839 KB + 3.4 MB` `.rodata` 指针表 = `4.2 MB`，**零重定位**）。
- **经典反面教材（白干活）**：删掉看起来高达 **12.4 MB `.text`** 的死文件 `pinyon_shift_register.o`，ELF 确实从 `101.3 → 92.2 MB`，但 **最终 NRO 字节数纹丝不动（`95,776,824 B`，0 B 收益！）** —— 因为 `elf2nro`/链接器 GC 早就把它剔除了。

### 4.2 `ani-switch` 瘦身双刀（RomFS `−16–32 MB` & NRO `−819 KB`）
1. **复用系统共享 CJK 字体（`plGetSharedFontByType`）**：放弃把十几到三十几 MB 的思源黑体 TTF 塞进 RomFS，直接映射 Switch 系统内置中文字库，**立省 `16–32 MB` RomFS**（最终相关字库支撑开销仅 `32.5 KB`）！
2. **SQLite → 轻量 JSON 持久化**：对于本地收藏、历史记录、番剧源配置等千条级以下数据，移除重型 `libsqlite3` 改用轻量 JSON，**单 NRO 立省 `−819 KB`**，并减少交叉编译负担。

### 4.3 `DIRT2` / `AC-SWITCH` 瘦身与迁移纪律
- **大包迁盘校验**：历史 `AC-SWITCH` 将 `24E` / `13G` / `G→23C` 迁往 F 盘时，先校验单个大 ZIP 的源/目标 SHA-256 并保留恢复路径，再删 E 盘原件；判断老目录能否删除按**构建缓存、脚本引用和真实编译进程**决定，绝不光看文件夹名或时间。
- **双轨发行**：源码审阅版与完整数据版彻底分离；`-CleanLoader`（`RR3`）确保仓库与发布包不含原版游戏字节。


---

## 补充专题：内存泄漏排查、SD 卡碎片治理与打包瘦身标准动作

### 一、新项目内存预算分配模板（以零售 Switch Application `3.2 GiB` 为基准）

在项目进入 M2（能加载首个完整场景）时，**必须立即在文档里写死一份总和不超过 `3.1 GiB` 的硬预算表**（至少保留 `96–128 MiB` 堆安全余量给突发分配、系统弹窗与错误日志），严禁边写边无限吃内存：

| 内存池分区 | 建议职责 | 典型工程实例与红线 |
| --- | --- | --- |
| **可执行镜像 + 静态区** | `.text`/`.rodata`/`.data`/`.bss` | 注意检查重定位节 `.rela.dyn`！（`FH1` `PPCFuncMappings` 单表占 `16.4 MiB`）；超 90 MiB 尽快外置映射表 |
| **客体主内存 / JIT Arena** | 模拟主机 RAM、重编译代码或 Box64 动态块 | `WANGAN` 独立 `112 MiB arena[0]`；Switch 2 `mimalloc` 对齐严禁 `>64 KiB` |
| **线程栈总池** | 主线程、物理、音频、渲染、后台 IO/导入器 | 逐个核验！`DIRT2` 缩栈直接回收 **`−430 MiB`**；解析深层数据工作线程给足 `1 MiB` |
| **GPU 不可变几何 Arena** | 赛道/地图/静态网格共享 `DkMemBlock` | 参考 `AC-SWITCH` `ImmutableMeshArena`，严禁一块网格一个 `DkMemBlock` |
| **GPU 纹理流送池（含硬上限）** | 动态纹理与跨度复用 `TextureArenaSpans` | 参考 `LaTale` Wave 24 `64 MB` 硬上限与切图立即驱逐；绝不按磁盘 DDS 估算！ |
| **渲染目标 / 交换链 / 着色器** | HDR/LDR 目标、深度、阴影、4-buffer 交换链、DKPK | `AC-SWITCH` E 轮降尺寸省 `−66.75 MiB`；`WANGAN` `.dksh` 去重省 `−27.5% VRAM` |
| **音频 / 视频流缓冲** | PCM 环、HLS 分片缓存、预载音库 | `ani-switch` 严格锁定 `24 MiB / 6 MiB`（≤2,000 分片）；`AC-SWITCH` 墙体预载 `48.88 MiB` |
| **安全余量（Guard Margin）** | 防止加载尖峰、切图过渡与 HOS 系统调用 OOM | **至少预留 `96 MiB`** |

### 二、SD 卡（`sdmc:`）小文件与流送性能治理五步法

1. **先数文件数，再谈拷贝慢**：如果玩家反馈“拷到 SD 卡花了 40 分钟”或“加载界面卡半天”，先用脚本统计总文件数。一旦超过 3,000–5,000 个小文件（如 `AC-SWITCH` 曾经的 `17,664` 个），立即打包为定长索引归档（如 `small_resources.acrp`：单条 ≤64 KiB、不整包解压、松散文件优先覆盖）。
2. **启动日志与调试输出必须异步且可静默**：同步 `fprintf`/`fflush` 是隐藏在所有项目里的隐形帧杀手（`AC-SWITCH` `27.1 → 0.013 ms`、`RR3` `41.87 → 7.14 ms`、`LaTale` 异步存档 `53.1 → 0.007 ms`）。
3. **为 VFS `exists()`/`stat()` 加内存索引**：尤其是跨平台移植引擎或手游重托管，游戏逻辑极易在每帧反复查询成百上千个资源路径是否存在（`RR3` 用 `1024/16384/8192` 三级 stat 缓存彻底根治）。
4. **避免一切运行期无界磁盘缓存**：在 `sdmc:` 上边玩边狂写 shader cache 既伤卡又容易在强制断电时损坏导致下次启动 `std::bad_alloc`（`DIRT2` 教训）。优先采用**离线预编译打包（如 `FH1` `DKPK v2`）**。
5. **切换场景时立即释放临时解码峰值**：如 `LaTale-Switch` 的 `32×32` 紧凑 PNG 流送将解码峰值锁死在 **`1.11 MiB`**，绝不在游戏堆里同时留存“完整解压 RGBA 缓冲 + 最终 GPU 纹理副本”。

### 三、NRO / RomFS 瘦身核查三板斧

每次怀疑包体太肥时，按以下固定顺序动刀，保证每一分钟都花在刀刃上：
1. **跑 `aarch64-none-elf-size -A` 看节区占比**：先区分是 `.text` 大、`.data` 大、还是 `.rela.dyn` 大（别凭文件大小猜！）。
2. **检查重定位与大静态表**：像 `PPCFuncMappings[]` 这种数十万项的函数指针表，既吃 `.data` 又产生巨量 `R_AARCH64_RELATIVE` 吃 `.rela.dyn`；改成**外部二进制索引 + `uint16_t` 序号 + 零重定位 `.rodata` 表**可以一口气砍掉十几 MB。
3. **清理 RomFS 里的重复大资源与可替代依赖**：① 把十几到几十 MB 的内置 CJK TTF 换成 Switch **系统共享字库**（`ani-switch` 立省 16–32 MB）；② 把轻量配置用到的 `SQLite` 换成 JSON（省 819 KB NRO）；③ 确认构建产物没有误塞调试符号、测试截图、PC 端 DLL 或死资源的冗余副本；④ 每次删完东西**以最终 `.nro`/`.nso` 字节数为准**，不被中间 `.elf` 缩小迷惑！

4. **启用 HOS 12.0.0+ 原生 NCA LZ4 压缩层 + 16K/64K 跨文件块级去重（`hacBrewPackLZ v1.5.7` / `hbptool.exe`）**：
   - 当清理完死资源与重复大表后，若整包 RomFS + DLC 依然高达 `7–38 GiB`，直接在打包流水线末尾接入 **`hbptool.exe convert --separatedlc --minsaving 0 --level 9 --blocksize 65536`**（或 `hacBrewPackLZ.exe compress --separatedlc --verify --level 9`）。
   - 由 Horizon OS 12.0+ 内核 `fssystem` 在运行期实时透明解压（游戏 VFS 代码 **0 改动**、实机与 Ryujinx/Citron **0 帧率损耗**），配合跨文件相同块哈希去重，在四大项目中创下显著瘦身纪录：
     - **`AC-SWITCH`**：`37.75 GiB`（30 赛道 + 190 车，`19,654` 文件）直降至 **`9.32 GiB`（5×NSP，压缩比 `24.68%`，净省 `28.43 GiB` / `75.3%`）**；
     - **`RealRacing3-switch v0.43.7`**：`31.49 GiB` 降至 **`22.03 GiB`（10×NSP，省 `9.46 GiB`）**，其中 AC 改装车 DLC 包体积直接腰斩（**`-49.55%` ~ `-51.14%`**）；
     - **`WANGAN_SWITCH_STARTER v1.4.1`**：跨文件块去重单包白省 **`1.29 GB`**，直接将原本 **5×NSP（`~13.48 GiB`）坍缩为 3×NSP（`9.67 GiB`）**；
     - **`FH1_SWITCH Pass 34–37`**：即便原盘已是高压缩 XMA/DXT 资产，仍通过块去重（`631.1 MB + 74.7 MB`）与 LZ4 将双包从 **`7.171 GiB` 压至 `6.20 GiB`**（省 `~1.00 GiB`）。
   - **两条必守红线**：① 压缩后**严禁用旧版 `hactool` 校验**（必误报损坏），统一改用 `hbptool keptcheck` / `hacBrewPackLZ --verify`；② **Eden v0.2.1 不支持 NCA 压缩层**（实机需 `HOS >= 12.0.0`，模拟器回归用 Ryujinx/Citron，或为 Eden 单独保留未压缩测试包）。
