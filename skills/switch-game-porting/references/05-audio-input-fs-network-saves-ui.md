# 05 · 音频、输入、文件系统、多代存档容灾、日志、联网与 UI 字体

本文完整汇总 各移植工作区 全部 Switch 项目在音视频（`audout`/FMOD/FFmpeg XMA/`libmpv`）、输入与固定物理时钟、SD 存储与容器格式、12 代原子存档与故障注入、可靠日志、`curl`/`mbedTLS`/`ldn:u` 联网，以及 720p UI 可读性与中文字体合规上的生产实现规范。

---

## 一、音频与视频子系统

### 1.1 `audout` 48 kHz / 2 ch / Int16 工程范式对照
Switch 自制音频最稳定的硬件契约是 **`48000 Hz / 2 ch / PcmFormat_Int16`**，五个项目的实证方案如下：
1. **`RealRacing3-switch` (`fmod_audout.cpp` + `fmod_shim.cpp`)**：
   - 独立音频线程绑 **Core 2（备 Core 1，排除 Core 0）**，栈 `0x20000`、优先级 `0x2c`。
   - **16 个环形缓冲槽**，每槽 `alignas(4096) int16_t samples[4096 * 2]`（`static_assert(sizeof % 4096 == 0)`），延迟上限 `8192` 帧；**每次 `audoutAppendAudioOutBuffer` 前必调 `armDCacheFlush`**；`epoch` 代计数防清会话竞态；`UEvent` 唤醒；HOME/Sleep 自动 `audoutStopAudioOut`。
   - **为何没直接跑原版 `libfmodex.so`（4.44.65）**：无 OpenSL ES 闭环下挂死 → 直接用 C++ 重实现全部 **52 个 mangled FMOD Ex 符号**（`objdump -T` 对齐），用 `libnx RMutex` + 锁外延迟回调队列；**池初始化必设 `released=true`**（漏设导致 `0xf1f` 无声！）；嵌入 CC0 `minimp3` 流式解码。
2. **`FH1_SWITCH` (`switch_audio_system.cpp` + `build_ffmpeg_switch.py`)**：
   - 12 × 4 KiB 槽（保持 10 槽 ≈ 53 ms 缓冲，guest 限 8 帧 ≈ 42 ms），线程提优先级 **`0x28`**（高于默认 `0x2C`），按 **`5,333,333 ns`（187.5 Hz）** 精准 `svcSleepThread`。
   - ARM64 NEON `ConvertFloatStereoToS16`（`vcvtaq_s32_f32` + `vqmovn_s32`）；检测墙钟跳变 >200 ms 或满队卡 20 tick 自动 `Stop/Reset/Start` 恢复。
   - 精选 161 个 FFmpeg C/NEON `.S` 文件（`fft_neon.S`, `mdct_neon.S`, `float_dsp_neon.S`, `wmaprodec.c`, `mpegaudiodsp_neon.S`）静链成 `libffmpeg_xma_switch.a`。
3. **`WANGAN_SWITCH_STARTER`**：
   - `nsAdrv.dll` 请求 ALSA 6ch / S32_LE / 48 kHz / 256 帧（拒开直接 `exit(1)`），改 7 入口适配器降混 6ch S32_LE → 2ch S16_LE 喂 `audout`。
   - **HOS 3.0.0 版本坑**：`audoutFlushAudioOutBuffers`（4.0+ API）必返 **`0x4b59` (`IncompatSysVer`)**！安全退出改为等释放 → `Stop` → `Contains` 确认无服务持有 → 释放。
4. **`LaTale-Switch`**：
   - `libmpg123` + `libsamplerate`（44.1 kHz MP3）+ 48 kHz WAV SFX；限声道（Music 1 / Ambience 1 / Char 4 / FX 8-16 / UI 2）。Wave 14 把队列自旋锁改为 `std::mutex` 根治 Horizon 跨优先级活锁；切房保持共享 BGM 相位连续。
5. **`AC-SWITCH` 离线采样 `switch_audio.acsa`**：
   - 绝不随包分发 FMOD DLL！工作器读取用户明确选择的本地 AC `.bank` 按有限 RPM/负荷网格离线采样（V1/V2 16B 头；V3 EV 加 `axis tag 1` + scale `100`）；把 1.49 s 短循环扩成 **~10 s 长循环**（30 ms attack / 120 ms release，消除明显接缝重复）。

### 1.2 `libmpv` + NVDEC 硬解避坑（`ani-switch`）
- **mpv 0.38+ `loadfile` 参数变更**：`flags` 和 `options` 间新增 `insert_index`（检测 `MPV_MAKE_VERSION(2, 3)`）。
- **三层日志**：同时记录提交 `rc`、`MPV_EVENT_COMMAND_REPLY`、`MPV_EVENT_END_FILE`（读 `mpv_event_end_file->reason/error` 而非通用 `event.error`）。
- **`mpv_stream_cb` 契约**：未知长度必须返回 `MPV_ERROR_UNSUPPORTED`（绝不猜字节数防 tail-probe 挂死）；`seek_fn` 是字节偏移且不可越界 clamp 后假返成功；绝不可在回调内重入 libmpv API（死锁）。
- **NVDEC 自动降级（v33）**：连续捕获 **3 次** `Error while decoding frame (hardware decoding)` 即自动切换 `hwdec=no` + `vd-lavc-threads=4`（NEON 4 线程软解），避开 Eden NVDEC 绿紫条纹与不兼容流。

---

## 二、输入、触控、陀螺仪、震动与固定物理时钟

### 2.1 Switch 手柄、扳机、触控与传感器（`RR3`, `FH1`, `LaTale`, `dust2`）
- **GameCube 模拟扳机陷阱**：`HidNpadStyleSet_NpadStandard` **不含** GC 手柄！必须叠加 **`| HidNpadStyleTag_NpadGc`** 才会填充 `padGetGcTriggerPos()`；同时调用 `hidEnableUsbFullKeyController(true)`。
- **硬件触控安全保护**（`RR3`）：调 `hidGetTouchScreenStates()` 前**必查 `hidGetSharedmemAddr() != nullptr`**（未映射必 `0x1159` abort！）；支持 `touch-hw-noinit.flag` 跳过易被拒绝的 `hidInitializeTouchScreen()`（共享内存仍正常送触控）；**瞬时同帧 down+up 会被游戏忽略**（实测 144 次点击 0 响应！），点击必须持续 **≥2 帧**（`Begin` → 维持 → `End`）。
- **SixAxis 与 HD Rumble**：`JoyDual` 取 2 句柄，其余 1 句柄；`freq_low=160 Hz / freq_high=320 Hz`，暂停/失焦/退出/Dock 切换必发零包并重同步句柄。
- **断连/重连安全与上下文栈**（`LaTale`）：断连立即本地暂停 + `InputMapper::clear_all()`；重连**保持暂停**直至显式 `acknowledge()`（防按住 `B` 变攻击）；触控跨 HOME/Dock 切换须抬手重按；`ActionRouter` 上下文栈（`Gameplay`/`Dialogue`/`List`/`Popup`/`TextEntry`）杜绝同键串域；支持横握单 Joy-Con（`SL/SR → L/R`）。
- **`swkbd` 软键盘**：弹窗前暂停 `audout` 并清零震动（`DIRT2` 上务必切回 SDL 主线程调用）。
- **出货默认红线**（`RR3`）：发包脚本硬检 `autopilot=0` 且 `rr3-pad.txt` 为空（防止自动化脚本残留覆盖真实手柄！）。

### 2.2 赛车输入保护与 333 Hz 固定物理时钟（`AC-SWITCH`）
- **双键换挡释放屏障**：同时按住升挡+降挡曾因输出双清零引发 `1→0→1` 伪造降挡沿！修复：在合成有效输出前先查原始键，同时按下则将两键加入释放屏障直至各自物理松开；跨零步帧用 **8 项有界队列**（连按间插合成释放步）。
- **逐轴菜单→驾驶归零门禁**：曾用 `|norm|<=0.30` 判回中导致 `+0.20` 误踩油门！改为**逐轴严格回零**方可接入（单向例外：捕获正油门时直拉负刹车可立刻生效）。
- **随速转向与陀螺仪豁免**：手柄随速限角取 PC X360 曲线与 Switch 辅助的**更严项**（绝不相乘！）；陀螺仪 ±90° 绝对转向（`1.570796327 rad`）**永不受**随速/速率限制；右摇杆尾刹禁做固定时长斜坡；`Countdown` 不拦截油门。
- **333 Hz 固定世界时钟（`V63`）**：将玩家输入、换挡、车辆、碰撞、AI、计圈全包进单一 `1/333 s` 外层回调；`double` 累积器 + **0.1 s（34 tick）追赶上限**；**致命精度坑**：`double(1.0/333.0)` 走 333 步后 `floor()` 得 **`999,999 µs`**（丢 1 µs！），须加 **`+1e-12` epsilon**！
- **PC 遥测对标注意点**：采 `acpmf_physics` (580 B) 完整飞驰圈 + 同入口状态单变量 A/B；INI 必剥尾 `\r`（曾致 `LIMITER_HZ=120\r` 读成 `0`）；支持 1-based TC 曲线（如 TS040）；`brake_bias_percent==0` 是出厂哨兵而非 0%。

---

## 三、文件系统、`sdmc:` 四大雷区与高效容器规范

### 3.1 `sdmc:` 底层四大雷区
1. **严禁在 `sdmc:` 上运行 SQLite**（`ani-switch` v0–v5）：无论 `journal_mode=OFF` / `synchronous=OFF` / `locking_mode=EXCLUSIVE`，均稳定报 `EIO (1802)` / `CANTOPEN (28)`（devoptab 下 `open+mmap+fsync` 不稳）。**替代方案**：单文件原子 JSON（`tmp + rename`）或自定义二进制容器。
2. **严禁裸调抛异常的 `std::filesystem`**：`exists`/`directory_iterator` 遇 SD 异常会抛未捕获 `filesystem_error` 直接崩溃 → 改 `stat`/`opendir`/`readdir` 或 `std::error_code` 重载 + `main()` 顶层 `try/catch`。
3. **避开 POSIX `realpath()`**：Switch 上会错误地给 `sdmc:/`/`acpack:/` 拼上 CWD。
4. **HOS `open()` 不可开目录**（`WANGAN`）：忽略 `O_DIRECTORY` 报错 → 用 `DIR*` 支持 `getdents64` 与相对 `*at`；`libnx _close_r` 在回调前已消耗 fd，绝不可对旧 fd 重试 `close`。

### 3.2 四种经过验证的资源容器规格
1. **`ACRP` 小文件归并包（`AC-SWITCH` `ACSRP001` v1）**：未压缩小端只读归档，单包 `<4 GiB`（FAT32）、上限 65,536 条、单条 **≤64 KiB**、索引 ≤16 MiB。
   - **32 B 文件头**：`magic[8]="ACSRP001"`, `version (u32=1)`, `count (u32)`, `index_bytes (u32)`, `reserved (u32=0)`, `archive_bytes (u64)`。
   - **索引项（28 B + path）**：`path_bytes (u16)`, `flags (u16=0)`, `offset (u64)`, `bytes (u64)`, `crc32 (u32 IEEE)`, `reserved (u32=0)`, ASCII 路径（拒 `..`、盘符、保留字符、大小写冲突与重叠区间）。
   - 通过 `devoptab_t` + `AddDevice` 挂为 `acpack:/`（松散 SD 文件优先覆盖，写返 `EROFS`），将 **17,948 个小文件（~68 MiB）压为 1 包，SD 总条目 `24,241 → 6,294`（-74.04%）**。
2. **FAT32 `<2 GiB` 分卷 RomFS（`RR3`）**：7 个基础卷（8.97 GiB / 41,019 文件）+ 可选 HD 卷，`romfsMountFromFsdev()` 挂为 `rr3core:` 等；配独立 `PINNED` 槽锁住高频 4.2 MB `asset_list_base.txtCache.txt`（防被 8 槽 LRU 挤出卡 120s+）。
3. **64 MiB 只读 LRU 块缓存 + `vfs_index.bin`（`FH1`）**：`1024 × 64 KiB` 覆盖 56.6 MiB 热工作集；`vfs_index.bin` 免启动遍历 2,400+ 文件；`MappedMemory` 上限 64 MiB。
4. **结构优先 `BinaryReader` + 32 行条带流式 PNG（`LaTale`）**：无魔数格式按结构探测（`LDT → TBL → SPF`）；64-bit 乘法防溢出；自研 `inflate` + 32×32 无损瓦片压缩（房间 920 `16.68M→3.51M`，解码峰值仅 1.11 MiB）。

### 3.3 便携转换器安全规范（`AC-SWITCH` `converter/`）
- **GPL-2.0 进程隔离**：`acd.py` 编成独立 `acs-acd-unpack.exe`（附源码），严禁链入 `converter/core`。
- **`data/` 与 `data.acd` 物理冲突**：`--physics-source auto` 检出重叠即停止，须显式指定 `loose` 或 `archive` 整目录一致。
- **ZIP 解压硬守卫**：预检全包（≤100,000 文件 / ≤100 GiB、拒 `..`、盘符、尾空格点、Windows 保留名 `CON/PRN/AUX/NUL/COM1-9/LPT1-9`、symlink、加密、大小写冲突、`free_space >= total + 64 MiB`）。
- **断点续传**：校 4 要素缓存键 + 存在/大小/SHA-256（**永不用 mtime**）。

---

## 四、12 代原子存档、故障注入矩阵与可靠日志

### 4.1 `LaTale-Switch` v3 `GenerationStore` + `AutoSavePolicy`
- **容器布局**：`<slot>.g<seq>` + `<slot>.g<seq>.meta`（`{bytes, fnv1a64}`）；Switch 保留 **12 代**（最低 8 代）。
- **7 步原子提交**：写 candidate → 校验 candidate → 写 sidecar → 发布 payload → 发布 sidecar → **回读确认** → 清理旧代。
- **10 行故障注入矩阵（`lt_save_fault_harness`）**：`CandidateWrite/Fail`、`ShortWrite`、`CandidateVerify/CorruptPayload`、`ChecksumWrite/CorruptChecksum`、`PublishPayload/Fail`、`PublishChecksum/Fail`（无 sidecar 孤立 payload 永不认作可恢复）、`PublishedVerify/CorruptPublished`、`Prune/Fail`（回退 G2）、`StaleSequence`（修 `ISS-014`：读档后 `note_committed(seq)` 防序号回绕）、`retry_after_fault`。
- **恢复 UI 铁律**：损坏槽绝不显示角色名/等级，确认时绝不自动跳回旧槽（返 `NotSelectable`）。
- **`AutoSavePolicy`**：Critical/Manual/Suspend 绕冷却；`Interval` 默认 60 s；失败指数退避 `5→10→20→40→80→160 s`；单调 `revision` 防旧覆盖新；**45-tick 合并刷盘**（Wave 20 根治 Eden `Service.FS rc=-1`）。
- **设置解耦（`settings.cfg` v2）**：越界视损坏（不静默 clamp），备份 `<path>.bad` 后载默认。
- **`AC-SWITCH` 双槽二进制（`"ACSS"` `0x53534341`）**：`session_a/b.dat` 选最高 `generation` + 尾 FNV-1a + 回读验证；新增持久化用独立 magic（防 14-bool 掩码截断及老测试偏移破坏）。

### 4.2 可靠日志三大范式
1. **逐行 `open+write+close`**（`FH1`, `ani-switch` v29.2/v30）：绕开 Eden `fsdev_write`/`IFile::Flush` 丢末行及崩溃前 FAT32 未提交大小问题。
2. **有界异步 `devoptab_t`**（`AC-SWITCH`）：`stdout`/`stderr` 共用单 `FILE*` 防双游标；私有盘句柄 `_IONBF`；**严禁调 `fflush(NULL)`**（主线程撞后台 SD `FILE` 锁卡死！只刷 `stdout`/`stderr`）；退出仍有在途 SD 写则 `svcExitProcess()`。
3. **2-pass `vsnprintf` + 4 MiB 单级轮转 + 有界 `stdout` 环泵**（`LaTale`, `ani-switch`）：首错置 `file_lost=true` 脱离磁盘防每帧 syscall；256 槽环形队列绕开 Eden `stdout` socket IPC 死锁（`WriteBuffer 0x100 > 0x80`）。

---

## 五、网络、TLS、DNS、多人联机与 720p 中文 UI

### 5.1 网络与 TLS 实战（`ani-switch`, `RR3`, `FH1`, `LaTale`）
- **`mbedTLS 2.28.10` 仅支持 TLS 1.2（无 TLS 1.3）**：`conf_sig_hashes`/`conf_curves`/`set_hostname` **必在 `mbedtls_ssl_setup` 之后**调用；`ca-bundle.crt` 须放 `sdmc:`（libcurl `fopen` 看不到 `romfs:`）。
- **三级原始 UDP DNS 回退**：`8.8.8.8 → 223.5.5.5 → 119.29.29.29`（5s 超时，小端 u32 常量）+ 内存缓存；**绝不硬编码 Cloudflare anycast IP**（每日轮换 TCP RST）。
- **禁用 `cpr::GlobalThreadPool`**（高并发死锁）；**`switch-ffmpeg 7.1-5` 无 `ff_https_protocol`**（HTTPS 须经 `cpr+mbedTLS` 喂 `mpv_stream_cb` 或回环 HTTP）。
- **离线容错**：`RR3` `connect()` 立返 `ECONNREFUSED` + 进程内答复 Cloudcell（槽位 `8→64`）；`FH1` `socket()` 败置 `offline_stub_=true` 防 DirectPlay 空指针崩。
- **3 层 Switch 多人（`LaTale ADR-0012`）**：本地 2–4P + 懒初始化 `ldn:u` & BSD UDP（端口 `27420`，离线零 IPC，**`Suspend`/退出必同步拆 `ldn`/`bsd:u` 防休眠卡死**）+ 中继接口。

### 5.2 720p UI 可读性与中文字体合规
- **逻辑安全边距**（`LaTale readability.md`）：掌机 `32/16 px`、底座 `24/12 px`、宿主 `16/8 px`；老 800×600 UI 1× 居中 `(240,60)` 不拉伸；`TtfFont::draw` 按基线 `y` 绘制（居中加 `+ pixel_height - 2`）。
- **三大中文字体方案**：① **`ani-switch` v31**：直接调用 `plGetSharedFontByType(PlSharedFontType_ChineseSimplified)` 复用系统字库（零 RomFS 体积！）；② **`AC-SWITCH`**：离线烘焙 `Noto Sans SC Variable`（OFL-1.1）`384×384 RGBA` 图集（242 字形 / 589 KB；**已清除涉版权风险的微软雅黑位图**！）；③ **`RR3`**：`AlibabaPuHuiTi-3` 7,540 字形子集 + 槽位 `6→16` + **`r3_symbols.ttf` 按精确字节数 `125,764 B` 门禁**（防错用 SD 上的 `72,468 B` 同名坏文件）。


---

## 补充专题：跨平台输入、音频泵、原子多代存档与 720p UI/本地化工程规范

如果说图形和 CPU 决定了游戏“能不能流畅跑”，那么 **输入、音频、存档、网络与中文字体 UI** 决定了游戏“像不像一台真正的 Switch 主机成品”。本节把各项目反复踩过的细节沉淀为可直接复制的工程规范。

### 一、输入系统全维度防坑矩阵（手柄 / 陀螺仪 / 扳机 / 触屏 / 换挡）

1. **手柄与 Joy-Con 单/双持及断连重连**：使用 `padConfigureInput` 初始化标准布局，每次切出 HOME 或蓝牙手柄休眠重连后，必须在帧循环头部正确重置边沿状态（`held` 位掩码），否则重连瞬间可能触发一次虚假的 `A` 键确认或 `B` 键退出。
2. **模拟扳机 vs 数字扳机**：Switch 原生 Joy-Con/Pro 手柄的 ZL/ZR 是纯数字按钮，而第三方 GameCube 适配手柄或部分控制器具备模拟行程。赛车类游戏应提供柔和的按键爬坡/回弹曲线与可调死区，同时避免与“物理层随速限角”二次相乘（`AC-SWITCH PHY-04`：原版配置与 Switch 限制**取较严的一项**）。
3. **固定物理步下的输入边沿不丢失、不重复消费（`AC-SWITCH PHY-05`）**：
   - 当某帧渲染很快导致执行了 `0` 个物理步时，玩家按下的换挡边沿必须**挂起保留到下一个物理步**，绝不能直接丢弃！
   - 当某帧执行了多个物理步时，单次按键边沿只能**被消费一次**，绝不能连升两挡。
   - **双键互斥释放屏障**：曾真实复现同时按住升降挡再松开其中一个键，导致另一键在边沿检测 `curr & ~prev` 之外产生伪造新沿。务必为每个按键维护独立的物理释放状态，按真实释放解除屏障。
4. **视觉与物理读同一份状态**：方向盘模型、驾驶员手臂与物理前轮转角必须读取完全相同的物理输出状态；在零物理步的显示帧中保留上一物理步的结果，消除画面方向盘与车轮不同步的撕裂感。
5. **触屏与实体键共存及安全区**：所有菜单按钮和虚拟控件必须同时支持手柄焦点导航与触屏点击（按 `1280×720` 逻辑坐标归一化），并在失去焦点、切后台或切换 Dock 时立刻清空触摸按下态。

### 二、音频子系统与“静音/卡顿/变调”四大经典故障速查

| 故障现象 | 典型项目与根因 | 标准修复方案 |
| --- | --- | --- |
| **启动后完全静音** | `RealRacing3-switch`：Android 版 FMOD Ex 没有自有播放线程，一直在等 Java `FMODAudioDevice` 调用 `fmodGetInfo`/`fmodProcess` | 在 Switch 端建立独立音频泵线程按缓冲区大小定时拉取 PCM16 喂给 `audout` |
| **引擎声音调异常或卡帧** | `FH1_SWITCH` Pass 31：音频逻辑降频下限 30 Hz，帧率微跌破 57 FPS 时反而自动退回全频 1 暴增 3× CPU | 下限降至 **≥15 Hz**，将跳过帧时间累计进 `carried` 并在下次执行时一次性补加到 `dt` |
| **转换 PC MOD 后无引擎声** | `AC-SWITCH DATA-07`：只搬了 `.bank` 文件但没用本机原版 FMOD 离线录制为 `switch_audio.acsa` | 强制走本机原版 FMOD 有限转速/负荷网格离线采样，明确检查 GUID 与事件参数单位；`--no-audio` 仅限更新已有车辆 |
| **播放视频/音频时 UI 抽搐** | `ani-switch`：`mpv` 回调时间戳存在缓冲阶梯跳变，或 Hi10P 硬解连续报错 | 引入 `DanmakuClockSmoother` 平滑插值时钟；NVDEC 连续报错 **3 次**自动降级 4 线程 NEON 软解 |

### 三、12 代原子存档（`GenerationStore`）设计模式与断电保护

掌机玩家随时会按电源键休眠、电量耗尽或强行关机，**原地覆盖写存档文件（`fopen("w")`）是绝对禁区！** 本工作区标准存档模式包含 4 道保险：
1. **写临时文件 + 校验和 + `fsync`/刷盘关闭** → 确保新文件字节完整落盘。
2. **多代号槽位轮转（Generation Counter）**：每代存档带单调递增序号、结构版本与 SHA-256/CRC32 校验，加载时优先选**校验合法的最高代号**；若最新一代在断电中损坏，自动无缝回退到上一合法代号并记录诊断日志。
3. **区分“格式兼容”与“规则/身份兼容”（`AC-SWITCH PHY-07`）**：旧存档即使字节格式能正常反序列化，若新版本的物理摘要、赛制规则或车辆身份已变更，必须显式提示玩家“可保留生涯资产但不可恢复当前进行中的比赛/不计入新成绩榜”，绝不能静默错乱加载。
4. **异步落盘不挡主线程**：参考 `LaTale-Switch`（45-tick 合并刷盘 + 异步存档，`53.1 ms → 0.007 ms`），游戏逻辑线程仅把快照投递给低优存档线程，避免在冲线或过图瞬间产生 50 ms 卡顿。

### 四、720p 中文 UI、字体瘦身与本地化工程细节

1. **优先复用系统共享 CJK 字体（`plGetSharedFontByType`）**：正如 `ani-switch` 实证，把完整中文字体塞进 RomFS 会白白膨胀 **16–32 MB**；直接映射 Switch 系统共享字体后，本地字库支撑仅需几十 KB。若需要定制风格或覆盖极生僻字符，再按 UI 实际文案做子集化图集（subset atlas），并随包携带 OFL 许可文本（如 `Noto-CJK-OFL.txt`）。
2. **UTF-8 安全折行红线**：所有对长文本进行字符截断或自动换行的函数（如 `mod_import_menu.cpp` 中的 `wrapped()`），**必须检查 UTF-8 多字节延续位 `(byte & 0xC0) == 0x80`** 并回退到合法字符边界，否则必然把中文汉字截成半个乱码甚至导致字形渲染器异常！
3. **长文本预排版缓存**：`LaTale-Switch` 将对话排版从每帧计算改为内容变更时预计算（`19.6 → 10.9 ms`），所有 2D/UI 框架在 Switch 上均应避免每帧对长字符串重复测量字宽。
4. **语言默认值与玩家已存配置分离（`DATA-08`）**：冷启时必须同时验证“无存档新用户默认跟随系统中文/英文”与“老用户已手动修改过的语言选项不被新包覆盖重置”。
