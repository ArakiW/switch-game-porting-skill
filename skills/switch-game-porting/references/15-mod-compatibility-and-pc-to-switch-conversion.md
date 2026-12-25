# MOD 兼容性架构与 PC→Switch 跨端/跨引擎 MOD 转换工程全书

PC 游戏之所以生命力持久，很大程度在于海量的社区 MOD（车辆、赛道、贴图、物理、界面、脚本）。但在 Nintendo Switch 上直接丢进一个 PC MOD 文件夹几乎必死：**显存爆表、小文件拖死 SD 卡、物理数据冲突、加密模型无法渲染、音频 `.bank` 无 FMOD 运行时、甚至脚本语言根本不存在**。

本章完整记录本工作区落地的 **三大实战体系**：
1. **通用 Switch MOD 兼容架构 6 大铁律**；
2. **PC *Assetto Corsa*（AC）MOD → `AC-SWITCH` 双轨转换与机内原子导入全流程**（注：口语/语音转写有时会把 “AC / Assetto Corsa” 误听为 “Ace Attorney”，本工作区实证的 PC→Switch 车辆/赛道 MOD 转换链路为 `AC-SWITCH` 与 `RealRacing3-switch` 两套真实生产系统，全部工程模式可直接推广至其他游戏）；
3. **跨游戏跨引擎 MOD 移植巅峰案例：PC *Assetto Corsa*（标准 `.kn5`）→ *Real Racing 3*（Switch）完整转换器（`v0.35.0`）**；
4. **跨世代引擎 MOD 转换标杆：PC AC1 → *Assetto Corsa EVO* 原生 `.kspkg` 9 步流水线与 10 大实测陷阱**。

---

## 一、Switch 移植 MOD 兼容架构 6 大铁律

| 铁律 | 核心工程要求 | 反面教训 |
| --- | --- | --- |
| **1. 原 MOD 绝对只读** | 输入目录/ZIP 永远只读打开；所有解包、网格切分、贴图转码、临时文件与备份一律落在隔离工作区（如 `ac_switch_mod_jobs/`） | 直接原地覆写用户 MOD，一旦中途断电/取消就把原文件毁了 |
| **2. 原子双 `rename` 事务与断电恢复** | 新版本完整验证通过后，才执行“旧目录→备份、新目录→正式槽位”切换；启动时自动运行 `recover_native_mod_imports()` 修复双 rename 之间的异常中断 | 转换一半崩掉导致玩家连原本能玩的旧车都丢了 |
| **3. 物理/数据冲突显式仲裁** | 当 `data/`（散装）与 `data.acd`（归档）同时存在且物理 INI/LUT 重叠时，**严禁静默猜一个**；必须弹出/要求用户显式指定 `--physics-source loose|archive` 并写入转换报告 | 静默混读导致车辆动力/悬挂完全错乱且无从排查 |
| **4. 机内 vs PC 容量分流** | Switch 掌机堆有限，超预算资产（如单 KN5 `>96 MiB` 或整车 `>256 MiB`）必须拦截并返回 `needs_pc=true` 引导玩家在电脑上转换 | 强行在 Switch 上解析超大 desktop KN5 直接 OOM 闪退 |
| **5. 严格验证与边界诚实** | 报告必须明确列出**已转换项、跳过项、不支持项（如 CSP Lua / 原始赛道未接入 / 离线音频网格限制）**；失败项绝不伪装为完整可玩包 | 宣称“拖入任何 PC ZIP 都能直接玩”，结果半数车无声/缺路面 |
| **6. 版权与许可证隔离** | 不随包分发原版 FMOD DLL、原游戏声库或密钥资产；GPL 解包器（如 `acs-acd-unpack.exe`）走独立子进程隔离 | 把 GPL `acd.py` 或商业 `fmod64.dll` 直接打进便携核心包 |

---

## 二、PC *Assetto Corsa* MOD → `AC-SWITCH` 双轨转换与导入全流程

`AC-SWITCH` 建立了 **“PC Windows 便携转换器” + “Switch 游戏内原生导入菜单”** 两条互补链路，覆盖从轻量新车到重度加密/带 `.bank` 原音的各类 MOD。

### 2.1 Windows 便携转换器 `acs-converter-0.3.0-win64` 架构

整个便携包免安装、无需用户自备 Python，目录结构与职责严格解耦：

```text
acs-converter-0.3.0-win64/
  acs-convert.exe             # 零第三方依赖 C++17 核心（仅 vendored stb_image.h v2.30）
  acs-converter-gui.exe       # 原生 Windows GUI（拖入目录/ZIP、冲突选择、进度与取消）
  acs-mod-worker.exe          # 冻结 Python 工作器（含 ZIP 解包、冲突检测与音频离线录制）
  acs-acd-unpack.exe          # 独立 GPL 子进程：解包 data.acd（源码附于 acd-helper-source/）
  libstdc++-6.dll / libgcc_s_seh-1.dll / libwinpthread-1.dll   # GCC 运行时递归审计产物
  START_CONVERTER.cmd / START_CLI.cmd   # 必须 ASCII + CRLF！
  package.manifest / runtime-dependencies.json / VERSION
  THIRD_PARTY_NOTICES.md / WINPTHREADS-LICENSE.txt / GCC-RUNTIME-EXCEPTION.txt / GPL-3.0.txt
```

**五个不可妥协的工程细节**：
1. **MinGW 递归 PE 依赖审计**：早期只查 `acs-convert.exe` 直接依赖，漏掉了 `libstdc++-6.dll` / `libgcc_s_seh-1.dll` 传递依赖的 `libwinpthread-1.dll`（`0.2.3` 修复）。构建脚本必须用 `objdump -p` 递归遍历全部 EXE/DLL 导入图，并在**不含开发工具的干净 Windows `PATH`** 下完成自检。
2. **启动脚本必须 ASCII + CRLF**：旧 `.cmd` 含 UTF-8 中文 + 裸 LF 导致双击直接乱码报错（`DATA-05`）。正确做法是 `.cmd` 纯 ASCII+CRLF、正确引用含中文和空格的路径、子进程退出立刻打印退出码。
3. **Windows UTF-8 中文路径终极修复（`core/utf8_path.hpp`）**：当控制台代码页是 `65001` 而系统 ACP 是 `936`（中文 Windows 极其常见！）时，`std::filesystem::path(const std::string&)` 会把 UTF-8 当 GBK 解析并抛出未捕获的 `filesystem_error`！修复方案：
   - CLI 端用 `-municode` 开启 `wmain`，读 **UTF-16** 命令行显式转为 UTF-8（`cli/argv_utf8.cpp`）；
   - Core 端统一通过 `core/utf8_path.hpp` 的 `std::filesystem::u8path` 构造路径，零平台头文件、零新增链接依赖。
4. **标准转换命令与状态机**：
   ```powershell
   # 完整车辆转换（自动检测 data/ 与 data.acd 冲突，显式择一）
   START_CLI.cmd convert --input "<input-dir>/vehicle_mod.zip" --output "<output-dir>" `
     --physics-source archive --no-audio

   # 直接操作已选定物理源的工作目录（支持 --json 输出 JSONL 事件流）
   acs-convert.exe scan   "<input-dir>/vehicle_mod" --hash
   acs-convert.exe plan   "<input-dir>/vehicle_mod" --full-car --source-quality --profile switch_desktop_224mib
   acs-convert.exe convert "<input-dir>/vehicle_mod" --out "<work-dir>" --full-car --source-quality --profile switch_desktop_224mib
   acs-convert.exe validate "<work-dir>/<job_id>"
   acs-convert.exe export   "<work-dir>/<job_id>" --out "<sd-staging-dir>"
   ```
   - 预设 `--profile switch_desktop_224mib` 保留源尺寸与作者已有编码 DDS mip；明确声明 **224 MiB 是估算预算而非实机帧率承诺**。
   - **原始赛道完整烘焙**未接入该 GUI，检测到原始赛道会直接报错拒绝，绝不产出残缺包。
5. **离线 FMOD `.bank` → `switch_audio.acsa` 音频捕获**：
   - 绝不随包分发 `fmod64.dll`、`fmodstudio64.dll` 或 `common.bank`。
   - 运行时只读取**用户显式选择的本机原版 AC 目录**中的 FMOD DLL + `common.bank` + MOD 自己的 `.bank` / `GUIDs.txt`。
   - 在有限的 **转速 × 负荷网格** 上离线录制真实原版事件 PCM，封装为 `switch_audio.acsa`。
   - **能力边界诚实声明**：不能替代原版实时 FMOD 混音、空间化与任意作者脚本；未核对单位的电机事件会明确拒绝；`--no-audio` 仅适用于更新已有有效 `switch_audio.acsa` 的同名车辆！

### 2.2 Switch 游戏内原生 MOD 导入器（`mod_import_menu.cpp` + `native_mod_import.hpp`）

对于尺寸合理的车辆 MOD，玩家可直接放在 `sdmc:/switch/Assetto Corsa/mods/{cars,tracks}/<id>/` 内，在游戏内一键导入。关键设计如下（逐条来自实测源码）：

1. **容量硬阈值防 OOM（`NativeModImportLimits`）**：
   ```cpp
   struct NativeModImportLimits {
       std::size_t files = 32768;
       std::uint64_t file_bytes = 8ull * 1024 * 1024 * 1024;
       std::uint64_t total_bytes = 16ull * 1024 * 1024 * 1024;
       // The portable car converter parses a whole KN5. Large desktop assets
       // must be converted on the PC instead of exhausting the game heap.
       std::uint64_t conversion_kn5_bytes = 96ull * 1024 * 1024;
       std::uint64_t car_kn5_total_bytes = 256ull * 1024 * 1024;
   };
   ```
   超出 `96 MiB` 单 KN5 或 `256 MiB` 整车总额时，立刻返回 `needs_pc = true`，避免在游戏进程内爆堆崩溃。
2. **独立 `1 MiB` 线程栈后台导入**：
   ```cpp
   // Conversion never runs on the presentation/input thread. A separate
   // explicit 1 MiB stack also avoids the libnx default small-thread-stack
   // limit while parsing nested source data.
   Result rc = threadCreate(&worker, run_job, &job, nullptr, 1024 * 1024, 0x2c, -2);
   ```
   导入期间 UI 线程持续保持 60 FPS 刷新进度条与 stage 文本，按 **`B` 键可安全协同取消**（保留原始目录与旧版本内容）。
3. **同名替换二次确认与备份**：如果目标 ID 已安装（`candidates[selected].installed`），UI 强制弹出确认框；只有完整校验通过后才替换，并将旧目录保留在 `ac_switch_mod_jobs/` 备份目录，供异常断电后由 `recover_native_mod_imports()` 恢复。

---

## 三、跨游戏跨引擎 MOD 移植巅峰案例：PC AC（标准 `.kn5`）→ *Real Racing 3*（Switch）

`RealRacing3-switch` 沉淀了一套工业级标准的 **跨引擎 3D 资产只读探测 + 几何/贴图/物理格式转译 + 独立几何判据校验 + VFS Overlay 对接** 全流程（`AC2RR3Converter-v0.35.0.exe`）。即使目标游戏本身完全不是 AC，也能把 PC 社区合法未加密的高精度车模与赛道无缝搬进 Switch 的 *Real Racing 3*（在 `v0.43.7` 模块化插件版中已稳定支撑 **242 台车辆 + 305 条赛道**）。

### 3.1 容器只读预检与受保护资产 Fail-Closed 边界

1. **标准 `sc6969` `.kn5` 头与尾部扩展信封探测**：
   - 转换器首步以只读方式校验魔数 `sc6969`、版本号、材质与贴图字典以及层级网格节点树。
   - **尊重作者保护边界（Fail-Closed）**：若在文件尾部检测到第三方作者保护/加密扩展信封，转换器明确将其标记为 `PROTECTED_SKIPPED` 并安全退出（绝不输出顶点扰动或占位贴图的损坏半成品）；同时对仅包裹在非标扩展外套内但内部实为标准 `FBX`/无保护载荷的特殊资产（如部分维修区摆件）做精确区分，避免误报错。
2. **网格切分、贴图转码与容器级校验**：
   - **`.m3g` 32,000 顶点硬上限自动切块**：目标引擎单个 `.m3g` 网格块索引上限为 `32,000` 顶点，转换器按材质组自动切分超限高模，并对每个产出的 `.m3g` 重新计算校验 **Adler32**。
   - **`.dxt.dds.z` 纹理转码**：将源 PNG/DDS 统一重编码为 Switch GPU 友好的 DXT 压缩 mip 链并封装 zlib 流（`.dxt.dds.z`），回读验证 100% 可解压且尺寸/格式对齐。

### 3.2 独立几何真值判据与物理参数自动映射

- **严禁依赖“自洽残差”，必须使用独立几何判据**：
  - 任何坐标系变换（左手系↔右手系、轴交换、UV 翻转）若只检查内部往返残差，即使镜像翻反了也会“自洽通过”。
  - **两项独立真值门禁**：① **法线与三角形绕向（Winding Order）一致率**必须接近 **`~100%`**（若跌至 `~50%` 或全面反转说明法线/绕向失配）；② **主车身包围盒尺寸与独立碰撞体 `collider.kn5` 交叉核对**（例如实测转换后车身宽 `2.6015 m` vs 碰撞体 `2.5958 m`，偏差仅 **`5.7 mm`**）。
- **整车端到端验证标杆（66 网格 / 39 贴图样本）**：
  - 贴图 **39/39**、网格 **66/66**（`118,238` 顶点 / `179,773` 三角）；从原车 `data/` 自动提取物理参数（如质量 `kg`、马力 `bhp`、扭矩 `Nm`、驱动形式 `RWD/AWD/FWD`、极速 `km/h`）；
  - 产出标准 RR3 车模包（37 文件 / `19,436,895 B`，含 `21/21` `.dxt.dds.z`、`11/11` `.m3g` 全部通过 Adler32 + 32k 顶点门禁），打包 EXE 与 Python 参考管线 **同名同尺寸 0 差异**。

### 3.3 Switch 端 `mod_manager.cpp` 对接与双独立 EXE 防呆设计

产物直接解压到 `sdmc:/switch/rr3-native-rehost/mods/{cars,tracks}/<id>/`，按 overlay 机制覆盖原车/原赛道槽位：
- **车辆侧 `mod.json`**：`id`、`name`、`donor`（映射至 `files/.depot/vehicles/<donor>/`）、`power_scale`（夹限 `0.35–3.0`）、`brake_scale`（`0.45–2.5`）、`top_speed_kmh`（`70–480`）、`physics.{mass_kg,bhp,torque_nm,brake_torque_nm,drivetrain}`（端口采用扁平文本扫描，嵌套键同样可取）。
- **赛道侧 `mod.json`**：`donor_folder`（如 `Brands_Hatch`）、`donor`（如 `hatch-indy` → `gamemodes/hatch-indy.evt`）、`donor_track_id`（槽位 ID，如 `22`）、`length_m`（**细节坑**：端口 `extractJsonInt` 用 `strtol` 整数截断，`3194.6` 会被读成 `3194`！）。
- **双独立 EXE 防误操作**：通过环境变量 `AC2RR3AppMode` 锁死生成车辆专用与赛道专用独立转换入口，喂错资产类型直接退出码 `2`，杜绝产出半成品。

---

## 四、其他项目 MOD / 扩展包 / 覆盖层方案与通用 10 条设计清单

| 项目 | 扩展 / 覆盖机制 | 关键设计要点 |
| --- | --- | --- |
| **`DIRT2`** | VFS 内存覆盖 9 份 EGO XML + 独立 DLC RomFS 挂载 | 完全不改原版游戏文件；画质调优与 DLC 资源可随时无损回滚 |
| **`FH1_SWITCH`** | Title Update v4 双地址宏 + Multi-NSP DLC | `kV4 ? v4_addr : base_addr` 同时兼容原版与 TU v4；>4 GiB 资源切为双 NSP 绕开 FAT32 限制 |
| **`dust2-switch`** | `cstrike` 散文件/地图/ZBot 目录覆盖 | 保留标准 PC 目录层级，玩家可直接放入兼容地图与脚本 |
| **`LaTale-Switch`** | 外部合法 SPF/LDT/TBL 目录挂载 + 格式探针 `lt_probe` | 不分发任何原版游戏包，仅靠探针验证用户合法输入版本 |
| **`RealRacing3-switch`** | `files/.depot/` VFS overlay + RC4 133 步 plist 双档配置 | 支持 `--activate` 写入 `rr3-switch.conf` 的 `active_car_mod=<id>` 开机即生效 |

### 通用 PC→Switch MOD 转换器 10 条验收清单
1. 输入只读、工作区隔离、输出与输入严禁同目录。
2. 遇到压缩包先检查路径穿越与目录嵌套；冲突数据（如 `data/` vs `data.acd`）显式仲裁并落入报告。
3. 坐标系与网格转换必须有**独立于转换实现本身的几何真值判据**（如法线-绕向一致率、包围盒尺寸与碰撞体对照）。
4. 对受第三方保护/加密的 MOD 资产执行 Fail-Closed 跳过；任何降级/近似几何处理必须默认关闭并在报告显著标注 `APPROXIMATE`。
5. 转换产物按目标平台格式做容器级校验（如 `.m3g` Adler32+32k 顶点上限、`.dxt.dds.z` 可解压、`.acsa` 事件名检查）。
6. 超出 Switch 堆预算的资产自动分流至 PC 转换器（`needs_pc`）。
7. Windows 便携包：纯 ASCII+CRLF `.cmd`、`wmain` + `u8path` 支持中文/空格路径、`objdump -p` 递归审计全部 DLL、在无开发工具 `PATH` 下跑通自检。
8. 机内导入器必须走独立 ≥1 MiB 线程栈，支持进度回报与 `B` 键安全取消，原子双 rename 切换 + 启动断电恢复。
9. 明确告知并诚实列出能力边界（不支持的 Lua/脚本/实时混音/原版赛道烘焙）。
10. 随包保留 `package.manifest`（SHA-256）、第三方许可文本及 GPL 辅助工具对应源码。


---

## 补充专题：把 PC MOD 转换方案推广到任意其他游戏的通用架构模板

虽然本章以 `AC-SWITCH`（PC *Assetto Corsa* → Switch *Assetto Corsa*）和 `RealRacing3-switch`（PC *Assetto Corsa* 标准 `.kn5` → Switch *Real Racing 3*）两大真实生产系统为蓝本，但背后的工程模式完全可以平移到**任何支持社区 MOD 的 Switch 移植游戏**（例如赛道/车辆包、角色皮肤、地图模组、多语言本地化包、高清纹理包、语音包、或轻量脚本扩展）。

### 一、四阶段通用转换管线（`Probe → Normalize → Convert → Verify`）

设计任何一个新的 PC→Switch MOD 转换器时，强烈建议直接复用 `acs-convert` 的 **4 阶段无状态流水线**，并让每个阶段输出结构化 JSONL 事件流（GUI 与 CLI 共用同一套后端工作器！）：

1. **阶段 1：只读探测（`scan` / `probe`）**
   - 识别输入类型（单目录 / ZIP 压缩包 / 单文件 / 错误资产类型立即返回退出码 `2`）。
   - 检查 ZIP 安全边界（禁止 `..` 路径穿越、检测多一层冗余包装目录并自动剥离）。
   - 识别容器魔数与保护状态；受保护资产明确归类跳过，而无保护载荷的标准容器绝不误报错误。
   - 检测双来源冲突（如 `data/` 与 `data.acd` 同时存在、散装覆盖层与打包归档重叠），记录清单供下一步显式仲裁。
2. **阶段 2：规划与预算评估（`plan`）**
   - 根据目标 Switch 端口的能力矩阵（例如是否支持某些扩展着色器、是否有音频离线捕获环境、最大顶点/纹理限制）输出一份可读的**兼容评估报告**。
   - 明确划分三大集合：**完全支持项**、**降级/近似转换项（需用户显式勾选）**、**不支持/缺失项（如 CSP Lua、未核对单位的电机事件、受保护第三方包）**。
   - 若涉及超过 Switch 机内转换堆阈值的资产（如 `>96 MiB` 单模型或 `>256 MiB` 整包），立刻标记 `needs_pc` 建议在 PC 端执行。
3. **阶段 3：隔离转换（`convert`）**
   - 所有解包、贴图转码、网格切分（如 `.m3g` 的 `32,000` 顶点上限）、音频离线采样全部放在独立的临时作业目录，且缓存键严格绑定全部转换参数防止命中陈旧产物。
   - 几何与贴图转换必须通过**独立真值闸门**（容器头校验、绕向一致率、包围盒尺寸合理性）。
   - 支持优雅取消标记（GUI 按钮 / Switch `B` 键 / CLI `--cancel-after`），取消时立即清理半成品作业并保持原输入和旧版本完好无损。
4. **阶段 4：容器回读校验与原子导出（`validate` → `export` / `install`）**
   - **必须由转换器反向读回刚刚生成的目标文件**，验证容器头、校验和（如 Adler32 / CRC32 / SHA-256）、尺寸、顶点数、纹理能否正常解压、引用表（如 `mod.json` 的 `donor`/`chunks`/`textures`）与实际文件一一对应。
   - 生成目标 SD 根目录结构与 `manifest.json`；若涉及工具自身升级，保留 `.backup/` 支持一键 `rollback`。

### 二、针对跨引擎 MOD 移植的 4 个隐藏细节陷阱

1. **元数据解析类型失配**：转换器写出的 JSON 字段必须逐个对照 Switch 端 C++ 解析源码核验！如 `RealRacing3-switch` `mod_manager.cpp` 里 `extractJsonInt` 对 `length_m` 调用 `strtol`，导致 `3194.6` 被截断为整数 `3194`；端口采用扁平扫描读取嵌套 `physics` 键时，还必须防范不同对象里出现同名字段被误命中。
2. **母体槽位（Donor）映射与物理缩放夹限**：跨引擎移入一辆新车/赛道时，必须显式绑定目标游戏的母体槽位（`donor` / `donor_folder` / `donor_track_id`），同时核实目标端口对 `power_scale`（`0.35–3.0`）、`brake_scale`（`0.45–2.5`）、`top_speed_kmh`（`70–480`）的夹限范围，防止夸张数值在目标物理引擎里导致翻车或飞天。
3. **小网格几何校验的降级标注**：当某些微型摆件子网格仅含二十余个顶点时，三角形数量不足以做统计性的法线-绕向投票；此时应结合贴图与父节点包围盒校验，并在报告里坦诚注明“小网格免统计投票”。
4. **便携 Windows 交付包的“零开发机依赖”验收**：打包结束后，在一套**只含 Windows 系统目录的干净 `PATH`** 下分别执行 GUI 自检、CLI 自检、工作器自检和 GPL 辅助进程自检，核对 `package.manifest` 中每个文件的 SHA-256、字节数与相对路径。这一步能抓出 99% “在我电脑上双击能开、发给别人就报缺 `libwinpthread-1.dll`”的尴尬事故！


---

## 补充专题：`AC-SWITCH` 便携转换器 `acs-convert.exe` 全套命令与退出码契约速查

| 命令 | 职责 | 关键行为与约束 |
| --- | --- | --- |
| **`scan <path> [--hash]`** | 只读扫描 | 永不写磁盘；输出内容识别与哈希 |
| **`plan <path> --full-car ...`** | 规划与能力评估 | 列出找到/缺失依赖、能力裁决、`BLOCKING` 问题与降级选项菜单 |
| **`convert <path> --out <dir>`** | 隔离转换 | 配合 `--physics-source auto|loose|archive` 与 `--no-audio`；支持 `--cancel-after <n>`（退出码 **`40`**） |
| **`validate <job_dir>`** | 运行时回读校验 | 发布前自动执行，检查产出容器合法性与引用闭环 |
| **`export <job_dir> --out <dir>`** | 导出待拷 SD 目录 | 封闭文件集：仅导出 `manifest.json` 声明且逐文件复核哈希的成员 |
| **`install <pkg> --target <dir>`** | 工具自身原地更新 | 覆盖前打印完整差异清单，保留 `.backup/` 供 `rollback <target>` 回滚；**严禁指向游戏内容目录** |
| **`doctor` / `version` / `capabilities`** | 环境诊断 | `--json` 仅向 stdout 输出 JSONL，诊断文本走 stderr |

*(附：`AC-SWITCH` 转换器单元测试与打包脚本 `converter/packaging/build-package.ps1 -Verify <extracted-dir>` 可随时离线复核完整 `package.manifest`！)*


---

## 补充专题（重磅）：AC1 MOD → *Assetto Corsa EVO*（`ac2evo-converter`）全链路转换工程实战

除了 PC→Switch 转换（`AC-SWITCH` 与 `AC→RR3`），本工作区在 **`evo-converter/`**（以及开源工具 **`ac2evo-converter`**）完整跑通了 **PC AC1 车辆 MOD → PC *Assetto Corsa EVO* 0.10 原生 `.kspkg` + `.json` 车包** 的工业级全链路（代表作：`vehicle_mod_candidate_p20`，最终实测交付版 **`48042fac`**，**323 个资源，683 MiB**，已通过 Steam 零售版 `0.10.0+release.105` 车库/晴天/雨天/双屏/灯具/后视镜/雨刷全套实测）。

这套方法论可直接类推到**任何“老一代 MOD 生态 → 新一代官方 SDK/Protobuf 引擎”的自动转换器开发**（包括 AC1→AC EVO、PC→Switch、老版本游戏→新重制版）。

### 一、AC1 → AC EVO 转换管线总览（9 步严格依赖顺序，禁乱序覆盖）

| 步骤 | 模块 / 脚本（`evo-converter/`） | 核心职责与产出 | 为什么必须严格按此顺序 |
| --- | --- | --- | --- |
| **1** | `staging_pkg` / `tools/build_base.py` | 初次 AC1 → EVO 转换，解出 **273 项**原生 SDK 资源与基础 `.kspkg`/`.json` | 冻结上游基准，后续每一层只叠增量且可逐字节复现 |
| **2** | `dynamics/make_dynamics.py` → `cockpit/build_overlay.py` | 合并 **24 份**原生物理 protobuf（`.car`/`.tyre`/`.coilover`/`.gearbox`/`.curve`），再叠 **35 份**座舱/驾驶员/方向盘/踏板/雨刷/照明/显示资源 | 物理与座舱分离，保留输入 `.actor` 中的摄像机与非本模块字段 |
| **3** | `wheelqa/repair_wheels.py` → `infotainment/build_center.py` | 修复四轮静态/高速网格材质槽与涂装归属；接入三页原生 Cohtml 车机（行车/圈时/轮胎），用 `patch_actor_bytes()` 定点改 `.actor` | 先修正轮圈再改车机显示字段，避免整体覆盖丢失前层配置 |
| **4** | `tools/body_paint.py` → `tools/author_native_test.py` | 绑定 4K `4096×4096` **BC7** 13 级 mip 钢灰车漆，写入编辑器加速测试配置 | 单独锁定外观贴图与原生测试元数据 |
| **5** | `compat/patch_mesh_streams.py` | 为 **11 份网格、21 档 LOD** 补齐第 **3、4 组全零 UV**（`+17,264,237 B`） | 对齐官方 GR86（76 档）与样车前轮的四组 UV 约定；几何全部定稿后再跑！ |
| **6** | `compat_cockpit/{led_only,animations_only}` | 应用 1 份 LED 系统（26 项过滤参数、3 级主灯）与 7 份原生动画（基础姿势 201 帧，踏板/拨片 22 帧） | 按输入/输出 SHA-256 逐份校验应用 |
| **7** | `compat/wheels/split_tyres.py` | **分离四条独立可视轮胎与轮圈**（生成 20 份车轮适配资源），同时保留车机与驾驶舱配置 | **绝杀崩溃！** 未分离前引擎图形加载 1–6 ms 内直接数组越界闪退！ |
| **8** | `glass/repair_glazing.py` + `lamp_fix/*` + `mirror/*` + `wipe_fix/bake_windshield.py` | 按最终几何依次重建 8 块透明车窗、前后透明灯罩与发光参数、后转向导光条位移、三面后视镜朝向、烘焙 **2048² 前挡雨刷贴合图**（48 MiB） | 任何后续网格改动必须从上一层产出读取，防止把车灯/车窗/雨刷烘回旧版 |
| **9** | `display_fix/*` + `screen_material_fix/repair_surfaces.py` + 打包回读 | 对齐两块实体屏的 **`INT_DISPLAY*` 大写材质引用、128 倍数分辨率、继承公共 `INT_DISPLAY.material` 与点火生命周期**，生成缩略图并逐项 SHA-256 校验打包 | 最后统一装配并由 `install_verified_revision.py` 校验哈希后安装到 `%USERPROFILE%\Saved Games\ACE\mods\` |

### 二、AC1 → AC EVO 实测踩爆的 10 个核心兼容性大坑与根治方案

这些坑是做“AC MOD → 新引擎 Converter”时最隐蔽、最容易耗掉几天时间的真问题，**全部经过零售版 `0.10.0+release.105` 实机逐一证伪与修复**：

| # | 现象 / 实测故障 | 查实的根本原因 | 根治方案与验证数据 |
| --- | --- | --- | --- |
| **1** | **图形加载 1–6 ms 后引擎报数组越界闪退**（`e46611f2` / `d14e651b` / `afd537da` / `e12abcb5`） | 初期先后修 UV、补车灯、对齐 7 段动画帧数均无效！真正根因是**可视轮圈与轮胎未分离**，4 个可视轮胎路径数组为空（对齐官方 `CompatibleRim` 规范） | `split_tyres.py` 分离四条轮胎与轮圈后，`757dd066` **图形载入 0.83 s 一次进车库并上赛道开到 2 挡/倒挡！** |
| **2** | **默认转换器把整条黑色橡胶轮胎刷成“轮圈漆”** | 原转换器找不到 `EXT_RIM` 批次时，**把三角面最多的一批改名为 `EXT_RIM`**——近景最大批恰恰是 `21,420` 面的轮胎橡胶！远景又反过来导致切 LOD 换涂装部位 | `wheelqa/repair_wheels.py` 按原 KN5 材质逐组核对（双向最大差 `0.00003 mm`），分离轮圈/橡胶/镀铬/气门嘴/徽标，高速轮同样保留独立材质槽 |
| **3** | **全车玻璃变成纯黑不透明铁板** | 基础转换将 8 块车窗归入通用 `UberVehicleMaterial`，并用一张 `64×64` 黑色 BC3（RGBA `0,0,0,64`）同时作底色与不透明度；材质名还被灯罩/车顶共用 | `glass/repair_glazing.py` 仅针对与原 KN5 逐三角核实的 8 块车窗（前后挡、4 侧窗、2 三角窗）挂载官方公共透明玻璃材质引用 |
| **4** | **踩刹车尾灯完全不亮、后转向灯看不见** | 射线遮挡实测：正面 **2,458** 投射器面、背面 **218** 制动面、**34** 倒车面全被转成不透明车身材质的外灯罩挡死！后转向导光条 **126/20** 面被不透明红反射片挡住 | 分离前后透明灯罩 `13_headlighting_glass` / `35_back_headlighting_glass`；补齐 `VehicleLight` 11 项遮罩与动态强度（初值保持 0）；将后转向导光条移到透明盖后 `3.2–4.4 mm` 长槽；补 `blinker_compat.py`（0.5 s 亮/灭）；实测刹车亮红像素 `0→285`、`161→258` |
| **5** | **中央后视镜天空在下、路面在上（上下颠倒）** | 未对齐 EVO 三面镜子各自的左右与垂直 UV 取图方向 | `orient_mirrors.py` 在两档 LOD 逐镜校正方向，实测座舱内镜天空在上、路面在下 |
| **6** | **雨天缺前挡湿润/雨刷贴合纹理报错** | 缺失 `generated/windshield/bakedNormals.texture` 与 `bakedPositions.texture` | `wipe_fix/bake_windshield.py` 用最终 `INT_WINDSHIELD` 离线烘焙两张 **`2048×2048`** 连续行无瓦图（共 `48 MiB`；法线 RGB8 存 **X,Z,Y**，`[-1,1]→[0,255]`；位置 RGBA `binary16` 局部米制 XYZ 向零取整）。与官方 GR86/GTI/M4 CSL 重烘对照：**遮罩 IoU > `99.9996%`**、位置 P99 误差 **`0`**！ |
| **7** | **实体仪表与中控屏全黑（即使日志显示 JS 回调正常且 HUD 在翻页！）** | 多重叠加根因：① 材质引用用小写且覆盖了分层着色；② 分配尺寸 **`320×368`、`1024×480` 不是 128 整数倍**（原厂 100 个显示目标**全部是 128 倍数**！）；③ DOM 初始日志为 `0×0`；④ 字体请求到 `coui://content/fonts/` 而实际目录为 `uiresources/fonts/` | 四管齐下：① `INT_DISPLAY*` 大写引用并继承公共 `INT_DISPLAY.material`；② 改 **`512×512` 与 `1024×512`** 并显式写死 HTML/body/容器像素尺寸；③ 接入点火生命周期与 `kgt_native_bridge.js`；④ 修正字体路径；**同时用原厂 GR86 同雨天同配置对照排除全局问题** → `48042fac` **实车双屏与三页翻页（行车→胎压 `31.0 psi/40°C`→圈时 `0:24.59`）全部点亮！** |
| **8** | **网格顶点流缺第 3、4 组 UV** | GR86 76 档 LOD 与官方样车前轮均带 4 组 UV，初转车包省略了后两组 | `patch_mesh_streams.py` 补两组定长全零 UV（并反验清零后序列化逐字节一致） |
| **9** | **轮胎物理/视觉与发动机曲线映射失真** | AC1 UI 数据（如 1780 kg / 245 bhp / 370 Nm）与实际物理 INI/LUT（1855 kg / 1.15 bar 推导约 346 Nm、233.1 hp）口径不一致；**EVO protobuf 原生字段拼写怪癖**（胎压拼作 **`tyre_pression`**！） | 一律以物理文件为真值源；保留未增压 21 采样点+独立涡轮与 7 速 DSG 速比（1 挡 `3.400`/倒挡 `−2.900`/主减 `4.167`）；**无对应字段的刷子胎热物性诚实保留官方 Road 样胎初值**，并在 `dynamics/README.md` 逐项披露 |
| **10** | **同款车改款多版本共存 & 存档 PGUID 陷阱** | `2022` 红款（`vehicle_mod_candidate_22r`）若复用旧标识会覆盖 2020 款；本机车库 PGUID（如 `43c5701a-...`）**绝不能横向写入他人存档** | 独立车型 ID、场景标识、资产关联与 SHA-256 校验重建（`2022/rebuild.py`）；仅通过目录增量化与游戏日志双重确认选中目标车 |

### 三、从 `ac2evo-converter` 提炼的“跨代 MOD 转换器”通用 6 条设计准则

无论是做 **AC1 → AC EVO**、**PC → Switch** 还是其他任何“老一代 MOD 自动转新一代引擎”工具，都可以直接复用这 6 条架构准则：
1. **用官方 SDK Protobuf / Schema 做强校验回读，绝不手拼二进制**：所有 `.car`/`.tyre`/`.gearbox`/`.curve` 均通过同一版 SDK 描述符生成并反向解析验证。
2. **分层 Overlay + 严格有序重建（严禁“一步到位大泥球”）**：拆分为 `基础转换 → 物理 → 座舱 → 轮圈 → 车机 → 车漆 → UV 兼容 → 动画 → 轮胎分离 → 玻璃 → 灯具 → 镜面 → 雨刷烘焙 → 屏幕材质/视口`，每层只写自己负责的少数文件并记录 SHA-256，实现“空目录一键逐字节可复现”（如 `757dd066` 316 项资源逐字节一致）。
3. **只引用官方公共材质/音源/驾驶员，绝不打包原厂副本**：本车包只引 EVO 自带的 Golf GTI Mk8 声库、Street 驾驶员、公共 `INT_DISPLAY.material` 与玻璃材质，既合法合规又大幅减重。
4. **先拿同安装同天气的原厂车做“对照组”**：如 `display_fix` 实测双屏黑屏时，立刻切原厂 **GR86** 在同雨天同设置下对照，瞬间排除玩家全局设置问题；`wipe_fix` 把自研烘焙器在 **GR86 / GTI / M4 CSL** 上重烘比对（IoU > `99.9996%`），证明算法正确且零抄袭。
5. **用原生共享内存遥测 + 像素取样取代“我觉得亮了”**：EVO 实测接入 `Local\acevo_pmf_*` 共享内存记录数千个变化物理样本（速度/转速/挡位/转向/制动曲线），配合固定机位**亮红/暖色像素计数**验收刹车灯与转向灯（区分车身对照区保持 0）。
6. **尊重作者保护与边界诚实**：开源转换管线与社区同类工具（`lsp-converter`）均**默认跳过受保护/加密的第三方 `.kn5` 文件**，仅转换未加密授权 MOD，且在报告中明确区分“文件级解析通过”“离线浏览器预览通过”与“零售版实机赛道验证通过”。
