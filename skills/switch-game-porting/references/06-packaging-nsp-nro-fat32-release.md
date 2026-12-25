# 06 · NRO/NSO/NSP 封装、NPDM/NACP 全契约、FAT32 多包与加密回读

本文完整保留所有 Switch 项目在双目标封装、**170 行生产级 `npdm.json` 完整原样模板**、`npdmtool` 差分预言机、NACP `0x4000` 字节表、`hacBrewPack`/`hacBrewPack64` CNMT fork 与密钥安全、突破 FAT32 4 GiB 限制四大方案，以及加密回读验收与增量发布上的全部实战记录。

---

## 一、编译链与封装链分离：同一 ELF 导出 NRO 与 NSO

1. 锁定同一份经过验证的 AArch64 ELF，分别产出 `NRO`（hbmenu / Title Takeover）和 `NSO`（装机 NSP）。这样当出现“NRO 正常而 NSP 崩溃”时，能瞬间二分归因为**元数据/入口契约差异**（如 `AC-SWITCH` BOOT-01/03）。
2. **严禁用不兼容 GNU ELF 段布局的非标闭源 NSO 工具转换 `devkitA64` ELF**（`AC-SWITCH` PKG-02）：曾实测外部非标转换器退出码为 `0`，但独立对照发现段内容与 `.bss` 校验根本不成立！**唯一推荐 `switch-tools` 的 `elf2nso`**（LZ4 压缩 `.text`/`.rodata`/`.data`，flags `0x3f`），并用 `liblz4` 解压回读逐字节核对 ELF `PT_LOAD` 与 20 字节 GNU Build ID。
3. **双发布线物理隔离**：
   - **自制安装 NSP 封装线**（`switch-tools` + 修复了 CNMT digest 的 `hacBrewPack` fork + 可选 `hacBrewPackLZ`/`hbptool`）：供自制环境实机与模拟器，打包后必做完整回读完整性校验。
   - **洁净源码审阅线 vs 本地数据线**：公开源码仓库绝不夹带原游戏资产、MOD、密钥、固件与转换后数据（始终支持 `-CleanLoader` 纯加载器形态）。

---

## 二、生产级 `npdm.json` 完整模板与字段契约（`DIRT2/packaging/npdm.json`）

以下为经过 `DIRT2`、`LaTale-Switch`、`FH1_SWITCH` 共同校验的真实生产模板（含 `0x8000` 应用位、39-bit 地址空间、`0x200000` 最小 SD 权限、39 项标准应用服务及完整 SVC 白名单）：

```json
{
  "name": "Application",
  "title_id": "0x01000000000a8000",
  "title_id_range_min": "0x01000000000a8000",
  "title_id_range_max": "0x01000000000a8000",
  "program_id": "0x01000000000a8000",
  "program_id_range_min": "0x01000000000a8000",
  "program_id_range_max": "0x01000000000a8000",
  "main_thread_stack_size": "0x100000",
  "main_thread_priority": 44,
  "default_cpu_id": 0,
  "process_category": "0x0",
  "pool_partition": 0,
  "is_64_bit": true,
  "address_space_type": 3,
  "is_retail": true,
  "version": "0x0",
  "system_resource_size": "0x1000000",
  "optimize_memory_allocation": false,
  "disable_device_address_space_merge": true,
  "enable_alias_region_extra_size": false,
  "prevent_code_reads": false,
  "signature_key_generation": 0,
  "filesystem_access": {
    "permissions": "0x200000",
    "content_owner_ids": [],
    "save_data_owner_ids": []
  },
  "service_host": [],
  "service_access": [
    "acc:u0", "aoc:u", "apm", "appletAE", "appletOE",
    "audin:u", "audout:u", "audren:u", "bcat:u", "bsd:u",
    "bsdcfg", "caps:su", "caps:u", "clkrst", "csrng",
    "friend:u", "fsp-srv", "grc:d", "hid", "hwopus",
    "irs", "ldn:u", "ldr:ro", "lm", "mii:u",
    "mm:u", "nifm:u", "nvdrv", "pcm", "pctl",
    "pl:u", "prepo:u", "set", "set:sys", "sfdnsres",
    "ssl", "time:s", "time:u", "vi:u"
  ],
  "kernel_capabilities": [
    {
      "type": "kernel_flags",
      "value": {
        "highest_thread_priority": 28,
        "lowest_thread_priority": 59,
        "lowest_cpu_id": 0,
        "highest_cpu_id": 2
      }
    },
    {
      "type": "syscalls",
      "value": {
        "svcSetHeapSize": "0x01", "svcSetMemoryPermission": "0x02",
        "svcSetMemoryAttribute": "0x03", "svcMapMemory": "0x04",
        "svcUnmapMemory": "0x05", "svcQueryMemory": "0x06",
        "svcExitProcess": "0x07", "svcCreateThread": "0x08",
        "svcStartThread": "0x09", "svcExitThread": "0x0a",
        "svcSleepThread": "0x0b", "svcGetThreadPriority": "0x0c",
        "svcSetThreadPriority": "0x0d", "svcGetThreadCoreMask": "0x0e",
        "svcSetThreadCoreMask": "0x0f", "svcGetCurrentProcessorNumber": "0x10",
        "svcSignalEvent": "0x11", "svcClearEvent": "0x12",
        "svcMapSharedMemory": "0x13", "svcUnmapSharedMemory": "0x14",
        "svcCreateTransferMemory": "0x15", "svcCloseHandle": "0x16",
        "svcResetSignal": "0x17", "svcWaitSynchronization": "0x18",
        "svcCancelSynchronization": "0x19", "svcArbitrateLock": "0x1a",
        "svcArbitrateUnlock": "0x1b", "svcWaitProcessWideKeyAtomic": "0x1c",
        "svcSignalProcessWideKey": "0x1d", "svcGetSystemTick": "0x1e",
        "svcConnectToNamedPort": "0x1f", "svcSendSyncRequestLight": "0x20",
        "svcSendSyncRequest": "0x21", "svcSendSyncRequestWithUserBuffer": "0x22",
        "svcSendAsyncRequestWithUserBuffer": "0x23", "svcGetProcessId": "0x24",
        "svcGetThreadId": "0x25", "svcBreak": "0x26",
        "svcOutputDebugString": "0x27", "svcReturnFromException": "0x28",
        "svcGetInfo": "0x29", "svcFlushDataCache": "0x2b",
        "svcWaitForAddress": "0x2c", "svcSignalToAddress": "0x2d",
        "svcCreateSession": "0x2f", "svcSetThreadActivity": "0x32",
        "svcGetThreadContext3": "0x33", "svcWaitForAddress34": "0x34",
        "svcSignalToAddress35": "0x35", "svcSynchronizePreemptionState": "0x36",
        "svcCreateCodeMemory": "0x4b", "svcControlCodeMemory": "0x4c",
        "svcMapTransferMemory": "0x51", "svcUnmapTransferMemory": "0x52",
        "svcInvalidateProcessDataCache": "0x5d", "svcStoreProcessDataCache": "0x5e",
        "svcFlushProcessDataCache": "0x5f",
        "svcSetProcessMemoryPermission": "0x73", "svcMapProcessMemory": "0x74",
        "svcUnmapProcessMemory": "0x75", "svcMapProcessCodeMemory": "0x77",
        "svcUnmapProcessCodeMemory": "0x78", "svcGetProcessInfo": "0x7c"
      }
    },
    { "type": "application_type", "value": 1 },
    { "type": "min_kernel_version", "value": "0x91" },
    { "type": "handle_table_size", "value": 1023 },
    { "type": "debug_flags", "value": { "allow_debug": true, "force_debug": false, "force_debug_prod": false } }
  ]
}
```

### 关键补充规则与 `npdmtool` 差分预言机校验
- 若使用 `FH1` 回环 IPC 自取 `KProcess` 句柄技巧，额外补充 **`"svcCreateSession": "0x40"`** 与 **`"svcReplyAndReceive": "0x43"`**；`FH1` 主线程栈设 `0x400000`（4 MiB）。
- **`handle_table_size` 上限 1023**（超过溢出 10-bit KAC 字段，`verify_cfw_npdm` 硬查 `(word>>26)==0`）。
- **严禁借用 SDK Debug FS 权限位**（实机非 debug 交集清除 debug 位致 SD 无权），**严禁通配符 `*` 服务**。
- **`npdmtool` 差分预言机**（`dirt2-switch/scripts/16_npdm_syscall_check.py`）：重编 `npdm.json`，验证除 `0x180..0x27F`（256B hacbrewpack 签名/Build ID 区，成品非零）外与 staged `main.npdm` 逐字节一致；再逐个删除目标 6 个 SVC，**断言每次产出字节必须改变**！

---

## 三、NACP 完整字节表（`control.nacp`, `0x4000` 字节）

| 偏移 | 字段 | 强制值 / 规范 | 踩坑说明 |
| --- | --- | --- | --- |
| `idx * 0x300` | 多语言标题 (`0x200`) + 作者 (`0x100`) | `0`=EN, `14`=简体中文, `15`=繁体中文 | 用 Python `\uXXXX` 写入，防 PS 5.1 变 `???` |
| `0x3025` | `StartupUserAccount` | `0`（None，存档放 SD 时） | — |
| `0x3027` | `AddOnContentRegistrationType` | `0`（`AllOnLaunch`） | 多 NSP DLC 必需 |
| `0x3034` | `Screenshot` | `0`（Allow） | 保留截图 |
| **`0x3035` (12341)** | **`VideoCapture`** | **`0`（Disable）！** | **实机头号杀手**：SDK 易写 `2`（30s 自动录像），直接 NSO 未在 `__appInit` 前预留 **96 MiB**（`nx-hbloader` 有预留）→ **`am 2128-0007 (0xE80)` 紫屏重启！**（`AC-SWITCH` 28E 单改实机治愈） |
| `0x3038..0x3040` | `PresenceGroupId` | Title ID（LE u64） | — |
| `0x3060..0x3070` | `DisplayVersion` | 16B NUL 填充 ASCII（如 `1.24.0`） | 防增量 CMake 缓存残留旧版本号 |
| `0x3070..0x3078` | **`AddOnContentBaseId`** | **`BaseTitleId + 0x1000`** | 多 NSP DLC 挂载必需（如 `0x01000000000a9000`） |
| `0x3078..0x3080` | `SaveDataOwnerId` | Title ID（LE u64） | — |
| `0x3080..0x30A0` | NAND 存档配额 | 全清零（SD 存档时） | — |
| `0x30B0..0x30B8` | `LocalCommunicationId[0]` | Title ID（LE u64） | `ldn:u` 无线联机必需 |
| `0x3148..0x3168` | 其他配额/保留 | 全清零 | — |

- **图标硬约束（`icon_AmericanEnglish.dat`）**：**256×256 Baseline 非渐进 RGB JPEG**、`≤ 100 KiB`、魔数 `0xFF 0xD8`、去 EXIF。

---

## 四、`hacBrewPack` / `hacBrewPack64` 打包陷阱与密钥安全

1. **必须使用 CNMT Digest 修复版 fork**：原版将 CNMT 尾部 32B SHA-256 摘要填零，实机安装器拒装报“未找到内容元数据”（已验证源码位于 `<packer-fork>/source`）。
2. **GCC 15 `-O2` 编译 UB 段错误**（`LaTale ADR-0010`）：Linux/Docker GCC 15.2 下默认 `-O2` 在打印 banner 前段错误 → 改 **`CFLAGS="-O0 -g"`**；Windows 原生 MinGW 编译则跳过 WSL2 `HCS_E_HYPERV_NOT_INSTALLED`（排 `mbedtls/library/net_sockets.c`，加 `-lws2_32 -D_FILE_OFFSET_BITS=64`）。
3. **`>4 GiB` RomFS 必用 `hacbrewpack64.exe`**：防 32 位 PFS0 偏移溢出。
4. **标准命令行**：
   ```bash
   hacbrewpack --keyset <keys> --keygeneration 1 \
     --exefsdir <exefs> --controldir <control> [--romfsdir <romfs> | --noromfs] \
     --nosignncasig2 --nopatchnacplogo --nologo --keepncadir \
     --tempdir <tmp> --ncadir <nca> --nspdir <nsp> --backupdir <bak>
   # DLC 子包（Title ID = Base + 0x1000 + index）：
   hacbrewpack64 --keyset <keys> --keygeneration 1 \
     --addon <base_tid> --titleid <dlc_tid> --romfsdir <dlc_romfs> ...
   ```
   工作目录必须存在 `romfs/` 与 `logo/` 目录（即便为空！）。
5. **密钥安全铁律**：调用子进程前**剥离 `HOME` / `USERPROFILE`**（防静默读 `<user-home>/.switch/<keyset-file>`），重定向 `stdout`/`stderr` 到 `DEVNULL`，严禁复制 `<keyset-file>` 入库/日志，打包前后核验密钥 SHA-256 未变。

---

## 五、突破 FAT32 4 GiB 限制的四大方案与多 NSP 挂载

| 方案 | 优点 | 缺点 | 项目实例与体积 |
| --- | --- | --- | --- |
| **1. ★ 标准 Base + AddOnContent DLC 多 NSP（强烈推荐叠加 HOS 12.0+ 原生 NCA LZ4 压缩层）** | **每包 `<3.8 GiB`**、零分片目录、零 `attrib +A`、零松散 SD 文件、无需 PC 合并，DBI/Tinfoil 直接装；叠加 `hacBrewPackLZ`/`hbptool` 后内核实时透明解压 + 跨文件块级去重，体积再省 **13.6%–75.3%** 且支持仅重装 `01_Base.nsp` 秒级热更新 | 需 NACP `0x3070`、NPDM `aoc:u` 及运行时多挂载；开 NCA LZ4 后需实机 **HOS `>= 12.0.0`**（Eden v0.2.1 不支持） | `AC-SWITCH`（`37.75 → 9.32 GiB` 5×NSP）、`RR3 v0.43.7`（`31.49 → 22.03 GiB` 10×NSP）、`WANGAN v1.4.1`（5 包坍缩至 **3×NSP `9.67 GiB`**）、`FH1 Pass 34–37`（`7.171 → 6.20 GiB` 2×NSP）、`DIRT2`（3×NSP） |
| **2. 小 NSP + 外部 SD 数据 / `<2 GiB` 分卷 `.romfs`** | NSP 仅 **3–5 MB**，增量升级快，易支持 MOD | 首次需拷大 SD 目录 | `AC-SWITCH`（`ACRP`）、`LaTale`（4.88 MB + `switch-external.txt`）、`RR3`（7×`<2 GiB` `.romfs`） |
| **3. Legacy Split-NSP (`00/01/02`)** | 老 Atmosphère 兼容 | 精确 `0xFFFF0000` 切片 + **`attrib +A`** Archive 位 | `DIRT2` 旧脚本 `Pack-Dirt2FullCnNsp.ps1` |
| **4. 单体 `>4 GiB` NSP** | 单文件 | 无法直拷 FAT32，仅限 DBI MTP | `FH1` 单体包（7.172 GiB） |

- **多 NSP 运行时透明挂载模式**（`DIRT2`/`FH1`）：循环 `Base + 0x1001..`，跨 `{NcmStorageId_None, Any, SdCard, BuiltInUser[, GameCard]}` 调 **`romfsMountFromDataArchive(tid, sid, "dlc1")`**（备 `romfsMountDataStorageFromProgram`）；VFS 按 `romfs:` → `dlc1:` → `dlc2:` 只读透明回退，缺失时弹明确指名缺失 NSP 的 Horizon Error Applet。
- **汉化补丁红线**（`DIRT2` 第三方本地化包）：只覆盖 6 个纯数据 `.pssg`/`.lng`，禁带 `xlive.dll`/`msidcrl40.dll`/安装器，且强检 RomFS **0 非 ASCII 路径**。
- **零额外磁盘暂存**：用 NTFS 硬链接（`os.link`）或目录联接（`mklink /J`）瞬间拼出 >8 GiB 临时 `romfs/`！

---

## 六、成品加密回读验收与增量发布纪律

1. **NSP 结构与哈希**：解析 PFS0 头（`<4sIII` + `<QQII`），确认 3 个连续 NCA 且每文件名前缀 == 其 SHA-256[:32]。
2. **`hactool` 与 AES 全解密回读**：校验 Program/Meta 的 `Superblock Hash`/`Hash Table` 与 Control 的 `IVFC Level 0..5` 全 `GOOD`（无签名 CFW 包如实标注签名 `FAIL`）；逐字节比对 `main`、`main.npdm`、`control.nacp`（重点 **`0x3035==0`**）、图标与 CNMT 尾部 32B 摘要。`RR3` `verify-nsp-romfs.py` 执行完整 AES-256-XTS 头 + AES-128-ECB 密钥区 + AES-128-CTR 节 → IVFC L5 逐文件对拍。
3. **NRO 46 项结构门禁**（`WANGAN` `inspect-nro.py`）：验 `HOMEBREW@0x08`、`NRO0@0x10`、`MOD0@0xF0`、ELF64 `ET_DYN` `EM_AARCH64`、`e_entry==0`、`DT_NEEDED==0`、ASCII NACP，配 3 个负控证明有效。
4. **SD 根目录增量发布纪律**（`AC-SWITCH` `create_sd_root.py`）：ZIP 顶层即 SD 根（附 `SHA256SUMS.txt` 与说明）；增量器**硬拦截** `.nro`、`ac_switch_saves`、`joypad`、`small_resources.acrp` 与符号链接/重解析点（`st_file_attributes & 0x400`）；先写 `.incomplete` 再原子重命名；**每次采集设备日志必核 Build ID 与渲染哈希，杜绝“机器有新文件但 HOME 图标跑旧包”的乌龙！**


---

## 补充专题：NSP / NRO / FAT32 发包全流程标准作业书与故障树

打包环节是 Switch 移植工程中最容易出现“**工具退出码为 0，但装机就是紫屏、黑屏、无权限或读不到数据**”的最后一道关口。下面把本工作区跨项目（`AC-SWITCH`、`DIRT2`、`FH1_SWITCH`、`RealRacing3-switch`、`WANGAN_SWITCH_STARTER`、`LaTale-Switch`）验证过的发包流水线拆成可以直接照着执行的操作规程。

### 一、发包前必须锁定的 6 项“产物身份契约”

任何一次对外测试包或里程碑包，绝对不能从“上一次顺手编出来的目录”拼装，而必须在构建回执里硬性绑定以下 6 个字段：

1. **源码提交与补丁集合**：记录主仓库 commit、子模块 SHA 与本次本地补丁清单；只要有任何未提交改动，必须在版本号后追加脏标记，防止复测时无法还原现场。
2. **GNU Build ID 与渲染/物理指纹**：在编译期注入 `BUILD_ID`、渲染后端标签（如 `deko3d` / `dxvk-nvk`）与物理时钟版本，启动第一行日志必须原样打印。历史案例 `AC-SWITCH PKG-04` 曾经出现玩家回传的 `session.log` 包含 6 段会话却**全都是旧版 `2026.10.25D`**，原因就是 SD 卡新包和 HOME 图标实际安装的旧程序不一致。
3. **锁定单份 ELF 导出双产物**：无论是 Homebrew Menu 启动的 `.nro` 还是装到 HOME 的 `.nso`+`.nsp`，必须由**同一份经过符号检查的 AArch64 ELF** 导出，避免出现“NRO 正常而 NSP 失败是因为两份二进制压根不是同一次编译”的假变量。
4. **Control NACP 字段反向回读**：打包完成后必须使用解析脚本从**最终 `.nsp` / `control.nacp` 字节流**中把关键偏移读回来比对，而不是只看构建脚本传了什么参数：
   - **`0x3034`（截图策略）**：确认与游戏需求一致（通常保留开启以便玩家和 QA 留证）。
   - **`0x3035`（自动录像策略）**：若未主动在内存布局中预留录像缓冲，**必须读回确认值为 `0`**！这是 `AC-SWITCH BOOT-01`（`2128-0007 / 0xE80` 系统 `am` 紫屏重启）最直接的实机教训。
   - **`0x3070`（支持语言/启动标志）**：核对与程序默认语言、本地化资源包匹配，避免冷启进入错语言界面。
   - **图标校验**：`icon_*.dat` 必须是合规 **256×256 Baseline JPEG 且体积 ≤100 KiB**（Progressive JPEG 或超大文件会被 HOME 菜单拒显甚至异常）。
5. **NPDM 权限最小化核验**：严禁顺手抄用官方 SDK 的 Debug 文件系统权限位（`PKG-03` 实证非 debug 路径会在交集计算时悄悄抹掉 debug 位，导致模拟器能读 SD 但实机完全没权限！）。同时禁止使用通配符 `*` 服务名，必须列出游戏实际调用的精确服务名（如 `fs`/`nvdrv`/`audout:u`/`hid`/`apm`/`appletOE`/`socket` 等）与精确 SVC 白名单。
6. **CNMT 与分层 SHA-256 校验**：无论是单包还是 Base + DLC 多包，打包后必须重新解开 PFS0 → NCA → ExeFS/RomFS 做**加密回读校验**，逐项验证 `NSO` 段、`.bss` 大小、CNMT 尾部摘要和文件清单哈希。

### 二、FAT32 单文件 `< 4 GiB` 拆分决策树与实战策略

几乎所有普通玩家与开发者的 MicroSD 卡都格式化为 **FAT32**（单文件硬上限 `4,294,967,295 B`，工程上务必控制在 **≤ `3.85 GiB`** 以留出安全冗余）。当游戏本体 + 资源超过 `3.8 GiB` 时，按以下决策树选择拆分方案：

1. **资源可按目录天然切分且游戏走 `sdmc:` 读取**：优先把小体积程序打进小 NSP（甚至几十 MiB 的 `-CleanLoader` 模式），把大容量贴图、音频、赛道/视频放在 `sdmc:/switch/<game>/` 下；若某个单文件自身超过 `4 GiB`，则在打包期切成固定分卷（如 `2 GiB` 卷）由自研 VFS 透明拼接读取，对上层渲染与逻辑完全无感。
2. **必须走 RomFS 挂载且总额在 `4–8 GiB`**：采用 **Base NSP + 1 个或多个 DLC NSP** 的标准分包模式（典型如 `FH1_SWITCH` Pass 31 的双 NSP：`3.380 GiB + 3.792 GiB`）。Base 放主程序 + 必要核心数据，DLC 放后续关卡/车辆/语音包，运行时通过 `aoc` / `fsOpenDataStorageByDataId` 逐个挂载。
3. **超大街机/多模块合集（如 `WANGAN_SWITCH_STARTER` 24 模块 / 13.4 GiB）**：采用 **1 主体 + 4 DLC 共 5×NSP** 的矩阵拆分，每个子包严格校验 `< 4 GiB`；同时建立统一资源清单索引，任何一卷缺失时在首屏直接给出中文明确提示（缺哪一卷、期望路径与哈希），而不是进赛道后突然闪退。
4. **增量更新包（`28E → 14A` 模式）**：增量包顶层目录必须**直接对应 SD 卡根目录**（包含 `switch/` 覆盖层、更新说明与校验清单），涉及地图/模型多件套时必须整组更新，禁止让玩家手动零散覆盖个别文件；发包前必须在一份“干净基底的隔离副本”上完整演练一次覆盖并验证解压层级和资源继承没有遗漏。

### 三、NRO 与 NSP 行为差异排查矩阵（为什么同一个 ELF 结果不一样？）

| 差异维度 | HBL 下的 `.nro` | HOME 安装的 `.nsp`（`.nso`） | 典型故障现象与排查动作 |
| --- | --- | --- | --- |
| **录像内存预留** | HBL  loader 可能默认额外预留 **96 MiB** | 由 `control.nacp` `0x3035` 决定 | NRO 能进、NSP 紫屏 `2128-0007` → 第一步检查 `0x3035` |
| **堆初始化与可用上限** | 受启动模式（Applet vs Title Takeover）强烈影响 | 独立 Application 进程，拿满 3.2–3.5 GiB | 进大图 OOM → 启动日志打印 `appletGetAppletType()` 与实际堆大小 |
| **文件系统权限** | 继承 HBL 已授权的 `sdmc:` 访问权 | 严格受自身 `npdm.json` `fs_access.permissions` 约束 | 模拟器正常、实机读不到配置 → 检查 `0x200000` 并做实机读写自检 |
| **服务与 SVC 白名单** | 往往宽于定制 NPDM | 缺一项 SVC 直接触发 `SVC` 拒绝/异常 | 动态重编译（`SVC 0x73/74/77`）必须对照 NPDM 逐项核验 |
| **退出与 HOME 生命周期** | 返回 Homebrew Menu | 返回 Horizon OS HOME 并触发 `am` `SelfExit` | 直接调 `svcExitProcess()` 报系统错误 → 必须走 `appletMainLoop` / exit mode 1 |
| **旧程序残留** | 覆盖 `.nro` 文件立即生效 | 必须重新执行一次系统安装动作！ | 以为测的是新版其实跑的旧图标 → 核对启动日志第一行 `BUILD_ID` |

### 四、双线合规发布清单（源码审阅版 vs 玩家本地数据流）

无论是维护开源仓库还是做私有审阅快照，都应严格执行 `AC-SWITCH PKG-07` 与 `RealRacing3-switch -CleanLoader` 的双线策略：
- **干净源码/审阅线**：仅包含运行时源码、构建配方、转换器代码、中性界面与许可文本；`.gitignore` 强制屏蔽一切原版资产、ROM、ISO、XEX、`.so`、`.spf/.ldt/.tbl`、固件与密钥。
- **本地合法输入线**：转换脚本与打包脚本显式接收用户本地已授权的游戏目录作为输入参数，在本地产出 NRO/NSP 与数据覆盖层；随包 `SHA256SUMS.txt` 与 `package.manifest` 保证每一步产物可复查、可回滚。

---

## 七、Horizon OS 12.0.0+ 原生 NCA LZ4 压缩层与跨文件块级去重标准方案（`hacBrewPackLZ v1.5.7` / `hbptool.exe`）

自 2026-12-22 至 2026-12-25 起，工作区四大主力大型项目（`AC-SWITCH`、`RealRacing3-switch`、`WANGAN_SWITCH_STARTER`、`FH1_SWITCH`）已全面导入 **Horizon OS 12.0.0+ 原生 NCA 压缩层（Native NCA Compression Layer）**。对于未做极限专有压缩或含大量跨车/跨赛道共享资产的移植游戏，这是**在不改动一行游戏运行时代码的前提下，最高可砍掉 30%–75% 安装体积并直接减少 FAT32 分包数量**的终极封装武器。

### 7.1 核心架构原理与四大工程收益

1. **100% OS 内核透明实时解压（零 VFS 代码入侵、零帧率损耗）**：
   - 不同于需要自己写 VFS 解压器的自定义归档格式，`hacBrewPackLZ v1.5.7` / `hbptool.exe` 直接生成符合 Nintendo Switch **Horizon OS 12.0.0+ 原生 `fssystem` 规范的 NCA Compression Layer**（采用 **LZ4 HC Level 9** 高压缩比编码）。
   - 游戏挂载 `romfs:` 或 `dlc1:`..`dlcN:` 后，由 Horizon OS 文件系统内核（以及原生支持该层的 **Ryujinx**、**Citron**）在底层按块实时流式解压；**游戏 C++ 运行时 VFS、着色器包读取器与资产流送器无需修改任何一行代码**，无需任何外置 sysmodule 插件，无需 PC 端解包工具，也无需处理传统 `00/01` 分片目录的 FAT32 Archive 位（`attrib +A`），实测运行期 **0 FPS 损失**。
2. **16 KiB / 64 KiB 跨文件块级去重（Cross-File Block-Level Deduplication）**：
   - 在按 `16,384 B`（`16 KiB`）或 `65,536 B`（`64 KiB`）切块压缩前，工具会在同一 NCA 的完整 RomFS 镜像内执行**跨文件相同数据块哈希去重**。
   - 这对移植游戏威力极大：例如街机/赛车游戏不同车型目录下完全相同的公共内饰贴图、公共音效库、重复 shader/材质块或对齐填充区，只会在物理 NCA 中存储一份！`WANGAN_SWITCH_STARTER` 的 `02_DLC1_Cars_Tokyo.nsp`（`40,469` 个文件）仅块级去重一项就白省了 **`1.29 GB`**，`FH1_SWITCH` 的 Base 包也仅靠块去重就省下 **`631.1 MB`**。
3. **`--separatedlc` 增量秒级热更新与 SD 可写 MOD 层完美共存**：
   - 压缩时统一开启 `--separatedlc`，保持 Base 主程序包（`0x...8000`）与各个 AddOnContent 数据包（`0x...9001..900N`）物理独立。
   - 日常修复引擎 Bug、调整物理或更新预编译 `.dkpk`/`.dksh` 着色器时，**只需重新压缩并覆盖安装 `01_Base.nsp`（仅 `0.23–2.79 GiB`）**，其余数 GB 乃至二十余 GB 的赛道/车辆 DLC 包 100% 免重打、免重拷、免重装（如 `pack_fh1_nsp.py --lz4 --base-only`）；同时 `sdmc:/switch/<game>/` 下的玩家自制 MOD 与多代存档依然保持最高 VFS 覆盖优先级。
4. **严格的 GPLv2 许可证防火墙隔离**：
   - `hacBrewPackLZ v1.5.7` / `hbptool.exe`（GPLv2）**仅作为宿主机离线打包流水线的最后一道外部独立 CLI 可执行程序**对已生成的 `.nsp` 做容器重封装，绝不静态链接或包含进游戏运行时代码仓，确保 BSD/MIT/洁净室引擎 0 许可证污染。

### 7.2 四大项目实测 NCA LZ4 压缩率与去重账本（全员单文件 `< 3.80 GiB` FAT32 直拷）

| 项目与发包版本 | 压缩前原始规模 | NCA LZ4 参数与最终 FAT32 分包布局 | 实测压缩比 / 净省空间与去重贡献 |
| --- | --- | --- | --- |
| **`AC-SWITCH`** (`2026.12.22B` 单体 / `2026.12.23A` FAT32 5-NSP) | `19,654` 个文件，原始体积 **`37.75 GiB`** (`40,531,402,404 B`，30 赛道 + 190 辆车全量包) | `hbptool convert --level 9 --blocksize 65536` (`lz4-l9-b65536`)：<br>• 单体包：`9.15 GiB` (`9,821,672,152 B`，压缩比 **`24.23%`**)<br>• **FAT32 5×NSP**：`01_Base` **`0.228 GiB`** (`30.4%`) + `02_Tracks1` **`2.130 GiB`** (`20.8%`) + `03_Tracks2` **`2.508 GiB`** (`24.5%`) + `04_Cars1` **`2.148 GiB`** (`26.0%`) + `05_Cars2` **`2.301 GiB`** (`27.8%`) = **`9.32 GiB`** (`10,001,999,192 B`) | **总压缩比 `24.68%`（净省 `75.32%` / `~28.43 GiB`！）**，38 GiB 巨型全量包压进 10 GiB 内 FAT32 直拷 |
| **`RealRacing3-switch`** (`v0.43.7` FAT32 Modular LZ4 10-NSP) | **`31.49 GiB`**（Base + 4 个原版高清资源 DLC + 5 个 AC 车辆/赛道插件 DLC，含 **242 台 AC 车 + 305 条 AC 赛道**） | `hacBrewPackLZ` Level 9（`01000000000c8000` + `9001..9009` 共 **10×NSP**，单包耗时仅 `10.6–15.2 s`）：总计 **`22.03 GiB`**；其中 AC 改装车包 `06` 由 `2.958 → 1.492 GiB` (**`-49.55%`**)、`07` 由 `2.957 → 1.445 GiB` (**`-51.14%`**) | **净省 `30.0%`（省下 `9.46 GiB`）**；玩家可按需选装任意 AC 车辆/赛道插件 NSP |
| **`WANGAN_SWITCH_STARTER`** (`v1.4.0 / v1.4.1` FAT32 3-NSP) | 原始 **`~13.48 GiB`**（未压缩前受 4 GiB 限制必须拆为 **1 Base + 4 DLC 共 5×NSP**） | `hbptool convert --level 9`（Base 用 `b16384`，DLC 用 `b65536`）**直接把 5 包坍缩为 3×NSP**（`01000000000d8000` + `9001..9002`）：<br>• `01_Base`：**`2.79 GiB`** (`2,626` 文件, `lz4-l9-b16384`)<br>• `02_DLC1_Cars_Tokyo`：`4.800 →` **`3.126 GiB`** (`40,469` 文件)<br>• `03_DLC2_UI_Areas`：`5.605 →` **`3.753 GiB`** (`8,687` 文件) | **5×NSP 缩减为 3×NSP，总计 `9.67 GiB`**；其中 `DLC1` 跨文件块去重高达 **`1.29 GB`**，`DLC2` 块去重 **`166.4 MB`** |
| **`FH1_SWITCH`** (`v0.9.5 Pass 34–37` FAT32 2-NSP) | **`7.171 GiB`**（双 NSP：`3.380 GiB + 3.792 GiB`，原盘已高度 XMA/DXT/LZX 压缩） | `hacBrewPackLZ compress --separatedlc --verify --noautoupdate --level 9`：<br>• `1_ForzaHorizon_Base_Main.nsp`：**`2.622–2.631 GiB`**（省 `775.6 MiB`）<br>• `2_ForzaHorizon_Data_DLC.nsp`：**`3.572 GiB`**（省 `225.6 MiB`） | 总计 **`6.193–6.203 GiB`**（净省 **`~1.00 GiB` / `13.6%`**，其中 Base 块去重 **`631.1 MB`** + DLC 块去重 **`74.7 MB`**）；自 Pass 35 起全线切换为 **LZ4-only** 交付 |

> **块大小（`--blocksize`）经验法则**：对包含大量大贴图/模型/赛道包的数据型 DLC 统一采用 **`65536`（`64 KiB`）** 以压榨最高 LZ4 字典窗口与去重率；对频繁随机小粒度读取的程序/配置型 Base 包可采用 **`16384`（`16 KiB`，如 `WANGAN` `01_Base`）** 或 **`65536`**（如 `AC-SWITCH`）。

### 7.3 五条 NCA LZ4 兼容性、回读校验与升级血泪红线（Non-Negotiable！）

1. **实机固件硬门槛 `HOS >= 12.0.0`**：
   - NCA 压缩层由 Nintendo 在 **Horizon OS 12.0.0** 引入内核 `fssystem`。低于 12.0.0 的远古实机系统无法挂载压缩 NCA；发包说明首行必须写明 **“系统要求：Switch 实机系统固件 ≥ 12.0.0 + Atmosphère（需目标自制运行环境支持未签名自制 NSP 挂载）”**。
2. **模拟器兼容矩阵（⚠️ Eden v0.2.1 不兼容红线！）**：
   - **Ryujinx（Vulkan）** 与 **Citron**：**原生完整支持**挂载和运行 NCA LZ4 压缩包，实测加载与运行 **0 帧率损耗**。
   - **Eden v0.2.1**：**不支持 HOS 12.0+ NCA 压缩层！** 直接丢入 LZ4 版 NSP 会加载失败或报损坏。如果项目自动化回归门禁包含 Eden v0.2.1，必须用未压缩 `.nro` 或在 `build_nsp.py` / `pack_fh1_nsp.py` 不传 `--lz4` 产出一份未压缩测试包，**严禁把 Eden v0.2.1 的挂载失败误判为游戏代码崩溃！**
3. **回读校验工具大坑（⚠️ 严禁用传统 `hactool` 验 LZ4 NCA！）**：
   - 传统上游 **`hactool` 不支持解析 NCA Compression Layer**，对合法生成的 LZ4 NSP 执行校验会**稳定误报 NCA 损坏 / Hash FAIL**！
   - **唯一合规的 L3 加密回读手段**：紧跟在压缩步骤之后执行 **`hbptool.exe keptcheck -k <<keyset-file>> <out_lz4.nsp>`** 或 **`hacBrewPackLZ.exe compress ... --verify`**，随后在打包脚本中自行重解析外层 `PFS0` 魔数（`<4sIII` == `b"PFS0"`）、清点 `.nca` / `.cnmt.nca` 条目、计算整包 SHA-256 并硬断言 **`new_size <= FAT32_MAX_BYTES`**（建议安全线 `3.80–3.85 GiB`，硬上限 `0xFFFF0000` / `0xFFFFFFFF`）。
4. **分包数量坍缩后的旧 DLC 孤儿槽位清理规矩**：
   - 当某项目引入 LZ4 后将分包数从 5 包缩减为 3 包（例如 `WANGAN` 废除了旧版 `01000000000d9003` 与 `01000000000d9004`）时，老玩家若直接覆盖安装新 3 包，机器里残留的旧 `DLC3`/`DLC4` 仍会被 `aoc` 枚举挂载，既浪费数 GB 空间又可能造成旧资产覆盖污染！必须在安装说明里置顶提醒：**从旧多包版升级前，先在 DBI / 系统数据管理中彻底卸载旧版残留的额外 DLC 槽位**。
5. **同版本号热更 `01_Base.nsp` 后的模拟器 PPTC 缓存清理**：
   - 在 Ryujinx 上使用 `--separatedlc` 仅重装同 `DisplayVersion` 的 `01_Base.nsp` 后，旧版 AArch64 `.nso` 编译出的 **PPTC（Profiled Persistent Translation Cache）** 不会自动失效，极易引发诡异跳转崩溃；覆盖安装后务必右键游戏执行 **Purge PPTC Cache**（或清空对应 Title 的 `cache/cpu` 目录）。
