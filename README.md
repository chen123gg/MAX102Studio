# 小白尘 MAX120键盘驱动

**作者 / ID：小白尘**　·　版本 **2.2.0**（v2.2.0 稳定性与固件安全强化版）

一个原生的 Windows 桌面键盘配置中心（WPF / .NET Framework 4.8），外观参考罗技 G HUB / VGN HUB 的电竞风格：**黑武士底色 + 电光黄绿（#D4FF3F）主色 + 青色选中高亮**，顶部横向导航、大号设备主视觉、键帽质感键盘、环形 RGB 预览和独立固件刷写向导。
直接通过原生 HID 使用 VIA 协议与键盘通信，**不需要浏览器 / WebHID / 联网**，单 exe 运行。

> 适配硬件：MAX102 系列三模机械键盘（USB `VID_342D / PID_E537`，VIA v12，5 层，101 个布局键位）。软件按作者要求命名为「小白尘 MAX120键盘驱动」；设备信息卡仍如实显示检测到的硬件型号（如 `MAX102-2.4G` / `MAX102`）。

---

## v2.2.0 更新（审查修复）

本版针对源码审查逐项修复了稳定性、固件刷写安全、安装卸载与体验问题，不改变既有界面布局：

- **向导关闭安全**：等待 DFU 时取消/关闭向导会立即停止轮询并标记关闭，已关闭的向导绝不会在之后检测到 DFU 时自动刷写；驱动安装期间禁止误关闭。
- **固件备份更安全**：自动备份默认保存在 `文档\小白尘 MAX120键盘驱动\firmware-backups\`（不再放在安装目录里；文档目录不可写时回退 `%LOCALAPPDATA%\XiaobaichenMAX120Driver\firmware-backups`；高级用户可用环境变量 `MAX120_BACKUP_DIR` 自定义）。备份先写入 `.part`，大小 / ARM 向量表 / 非全 0-FF / SHA-256 全部通过才改名为最终 `.bin`，失败自动清理。
- **回滚先校验**：恢复界面只列出通过大小、向量表、SHA-256 以及 `.json` 元数据哈希比对的备份；写入前与写入时再次校验，损坏或被替换的备份会被拒绝。
- **刷写结果验证增强**：写入补丁后先尝试从 DFU 回读 69,632 字节与内置补丁逐字节比对；复位命令的退出码/输出会被检查；若复位后设备仍停留在 DFU 会明确报错。回滚后会等待键盘以正常固件重新枚举并读取 VIA 版本/层数，确认后才显示成功。
- **卸载不丢备份**：卸载前把旧版安装目录中的固件备份迁移到上述稳定目录；只删除安装清单（`install-manifest.txt`）记录的属于本程序的文件，不再整目录递归删除；非空的自定义安装目录不会被当作安装位置；`--purge` 会校验目标确实是本程序的安装目录。
- **HID 传输重写**：Overlapped I/O 改为使用非托管、生命周期稳定的缓冲区与 OVERLAPPED 结构；超时取消作用在正确的操作地址上并等待内核确认取消完成；构造失败不再泄漏句柄。
- **音乐律动增强**：音频设备被拔出 / 切换导致采集停止时，状态会变为错误并自动停止、恢复原灯效；写入节奏自适应链路耗时，颜色约每秒最多 6 次、亮度保持全速；采集缓冲与 UI 画刷复用，减少 GC；灵敏度 / 基础亮度 / 配色预设会记忆到本地缓存。
- **档案导入更可靠**：严格校验来源应用、设备 VID/PID、6×19 矩阵、文件大小与 `lightingValid`；导入前完整读取键盘现状作为快照，中途失败自动回滚已写入的键位并重新读取设备实际内容，避免界面与键盘不一致。
- **BOOT 层重新锁定**：重新连接或切换模式后 BOOT 层解锁状态自动复位。
- **其他**：修正蓝牙电池 DEVPROP 类型常量；缓存写入改为临时文件替换、日志按大小轮转；构建时校验全部内嵌固件的 SHA-256；主程序与安装器版本号统一来源 `app\BuildInfo.cs`；QA 开关只在 `-Qa` 构建中编入；构建脚本支持可选代码签名（`-CertPath` / `-CertPassword`）。

> 仍待处理：完整服务层拆分（`MainWindow` 仍然较大，已先抽出统一读取快照、音乐引擎与备份存储）；代码签名需要你自己的证书；固件刷写 / 回滚的新增验证路径未在真实 DFU 硬件上再次执行（本轮键盘不在 DFU 模式，仅验证了界面、工具解压校验、HID 通信、音乐律动与安装卸载）。

---

## 音乐律动（v2.1.0 新增）

顶部导航「音乐律动」→ 打开音乐播放器，点击「开启音乐律动」即可让键盘灯光跟着电脑里正在播放的系统音频律动。

- **音源**：实时捕获系统默认播放设备的回环输出（WASAPI Loopback，`AUDCLNT_STREAMFLAGS_LOOPBACK`）。耳机、扬声器、蓝牙耳机均可；不需要开麦克风，不录音、不上传。
- **实时音频分析**：内置 2048 点 FFT + Hann 窗，提取低频（30–200 Hz）、中频（200–2000 Hz）、高频（2–12 kHz）、24 段对数频谱与低音瞬态节拍；带自适应攻击/释放包络与节拍检测。
- **键盘驱动**：每约 33 ms（~30 FPS）把低音驱动的脉冲亮度与频谱驱动的色相实时写入键盘（VIA RGB 通道 3 的亮度 id1 / 颜色 id4）；约每 3 帧写入一次颜色。开启时临时切换到「单色响应」作为基础灯效，**不保存为默认灯效**；停止、断开连接、进入固件向导或退出程序时自动恢复你原来的灯效（亮度 / 效果 / 速度 / 颜色）。
- **配色预设**：电光脉冲（电光黄绿→青）、彩虹律动、熔岩（红橙黄）、极光（青蓝紫）。
- **可调参数**：灵敏度 30%–260%，基础亮度 10–180。静音或暂停时自动回落到低亮度待机。
- **实时频谱预览**：界面内 24 条对数频段柱状图 + 呼吸脉冲光球，显示当前能量 %、采集中状态、音频格式（采样率 / 声道 / 位深）与配色。
- **安全**：音乐律动运行期间暂停电池轮询，并暂时禁用灯效应用 / 改键 / 档案写入等其它 HID 操作，避免命令互相抢占；停止后自动恢复轮询与按钮。

> 局限：灯效由本程序实时计算并写入；使用 2.4G 接收器时建议把键盘放近一点以获得稳定的命令响应。强制结束进程（任务管理器）不会触发恢复，重新打开程序或重新上电/切换灯效即可恢复。若系统正在播放但界面能量一直为 0，请检查系统默认播放设备是否为实际输出设备、应用是否使用了独占模式音频输出。

---

## 界面预览

- `dist\screenshots\01-device.png` —— 设备总览（英雄区 + 电量卡 + 快捷操作）
- `dist\screenshots\02-keys.png` —— 可视化按键映射（电竞键帽风）
- `dist\screenshots\03-keys-picker.png` —— 按键功能选择抽屉
- `dist\screenshots\04-light.png` —— 灯光效果工作室
- `dist\screenshots\04a-music.png` —— 音乐律动页面（待机）
- `dist\screenshots\music-live.png` —— 音乐律动运行中（真实音频驱动）
- `dist\screenshots\04b-firmware.png` —— 固件与电量
- `dist\screenshots\05-profiles.png` —— 配置档案
- `dist\screenshots\06-about.png` —— 关于与诊断
- `dist\screenshots\wizard-intro.png` / `wizard-wait-dfu.png` —— 固件刷写向导

---

## 功能

| 模块 | 说明 |
|---|---|
| 设备总览 | 大号 MAX120 主视觉、真实键盘预览、连接方式 / VIA 版本 / 层数 / 矩阵，右上角常驻电池徽标与连接状态。 |
| 按键映射 | 按 VIA 定义绘制 101 个键位的真实布局，支持全部 5 个可编程层；点击键位在右侧搜索 / 分类选择新功能，写入后回读校验；已修改键位以电光黄绿色标记，当前选中以青色描边；BOOT 层默认锁定。 |
| 灯光效果 | 读取 / 写入 RGB Matrix（通道 3）：18 种固件灯效、亮度、速度、HSV 色相 / 饱和度、16 色预设色板、实时环形预览，应用后保存并回读校验。彩虹 / 色相类自动生成颜色的灯效会自动禁用颜色控件并说明。 |
| 音乐律动 | 系统音频回环采集（WASAPI Loopback）+ 实时 FFT 频谱 / 节拍分析，约 30FPS 实时写入颜色与亮度驱动键盘随音乐律动；4 套配色预设、灵敏度与基础亮度调节、实时频谱可视化；停止自动恢复原灯效。 |
| 固件与电量 | **内置完整刷写套件**：电量补丁固件 + WB32 官方 DFU CLI + libusb + WinUSB DFU 驱动。一键向导自动引导进入 DFU、先完整备份 256 KB 原固件并校验、再刷入、复位并验证 VIA 0x14 电量读取；失败可回滚。 |
| 电量显示 | 顶栏电池徽标 + 设备总览电量卡片。数据源优先级：键盘固件 VIA 0x14（每 3 秒刷新）→ Windows 蓝牙低功耗电池服务（蓝牙模式下原厂固件也可显示）→ 不可用时明确提示原因。带「刷新」与「?」说明按钮。 |
| 配置档案 | 整机全部层键位 + 灯效参数一键导出 JSON；导入恢复并逐层回读校验、灯效写入并保存。 |
| 关于与诊断 | 运行日志、数据目录、版本与作者信息、DFU 刷机说明。 |
| 稳定性 | HID 原始接口热插拔自动检测与重连（USB 有线 / 2.4G 接收器）；协议错误与 I/O 错误区分处理；可移植数据目录（exe 同目录 `data\`，不可写时回退 `%APPDATA%\XiaobaichenMAX120Driver\`）。 |

### 固件与电量 · 自动引导刷写

左侧顶部导航「固件与电量」页 → 点击「一键刷入电量补丁固件…」：

1. 向导提示用 USB 数据线连接键盘，并按 `Fn → 右Shift → Esc` 进入 DFU；程序每 0.9 秒自动检测 `VID_342D&PID_DFA0`。
2. 首次使用若缺少驱动，向导会提示点击「安装 DFU 驱动…」（调用 `pnputil /add-driver`，弹出管理员授权）。
3. 检测到 DFU 后自动读取 **256 KB** 完整固件到 `文档\小白尘 MAX120键盘驱动\firmware-backups\max102_backup_<时间>.bin`（附 `.json` 元数据），校验大小、ARM 向量表、非空内容与 SHA-256；**备份不通过立即中止，绝不写入**，临时 `.part` 文件会被清理。
4. 备份通过后自动刷入内置电量补丁固件（`max102_patched_battery.bin`，69,632 字节，SHA-256 `A0655C711987318D2B2842B74E208AFF73EECF2071A57A632E622A8B784F6EF4`）。
5. 自动复位键盘并轮询 VIA `0x14` 验证电量，成功显示当前百分比；异常时错误界面可直接「回滚到备份固件…」。
6. 页面还提供「从备份恢复原厂固件…」入口；只列出通过校验的备份，损坏文件会被忽略并提示数量。

**内置的刷写工具**（全部嵌入主 exe，首次使用按需释放到 `data\firmware-tools\`）：
- `max102_patched_battery.bin`（来自社区开源项目 Banxiaxiala/weikav-max102-re，仅新增 VIA 0x14 电量命令）
- `wb32-dfu-updater_cli.exe 1.0.0`（WestberryTech 官方，MSYS2 mingw64 包）+ `libusb-1.0.dll 1.0.30`
- `wb_device_in_dfu_mode.inf` / `.cat` / WinUSB coinstaller（WB WinUSB DFU 驱动 1.0.0.0）

> 本机实测（2026-12-16）：刷前已完整备份 256 KB（SHA-256 `958689739DC9A4B3E9457CD01EDBC81DE4EB81A5B0E49A3FE1F60AA2ED91678C`，连续读取两次一致）；刷入补丁并复位后，`VIA 0x14` 返回电量 100%，程序自动显示「2.4G 无线 · 100%」/「USB 有线 · 100%」。刷机记录与手动备份在 `firmware-kit\刷机记录.md` 与 `firmware-kit\backup\`。刷写时请保持 USB 供电，勿拔线或断电。

---

## 安装 / 使用

**方式一：安装包（推荐）** — 双击 `dist\小白尘MAX120键盘驱动-Setup-2.2.0.exe`
- 深色电竞风安装界面，署名 **by 小白尘**
- 默认按用户安装到 `%LOCALAPPDATA%\Programs\MAX120Driver`，无需管理员权限
- 可自定义路径、创建桌面快捷方式、安装完成后启动
- 开始菜单快捷方式 + Windows「已安装的应用」卸载入口；卸载保留键盘硬件内的键位 / 灯效配置
- 未做数字签名：首次运行如出现 SmartScreen 提示请点「更多信息 → 仍要运行」；如安全软件拦截快捷方式/注册项，程序文件仍会装好并在完成页提示

**方式二：绿色免安装** — 直接运行 `dist\小白尘MAX120键盘驱动.exe`。

**连接键盘：** USB 数据线或 2.4G 接收器；蓝牙模式没有 VIA 接口，无法改键 / 调灯，但可读取 Windows 蓝牙电量。插上键盘后程序自动检测并连接。

**数据目录：** exe 同目录 `data\`（`cache.json`、`studio.log`、`firmware-tools\` 等运行数据）；若不可写则回退 `%APPDATA%\XiaobaichenMAX120Driver\`。

**固件备份目录：** 默认 `文档\小白尘 MAX120键盘驱动\firmware-backups\`，独立于安装目录，卸载不会删除；旧版位于安装目录 `data\firmware-backups\` 或 `%APPDATA%\XiaobaichenMAX120Driver\firmware-backups\` 的备份会自动迁移（只复制、不删除源文件）。可用环境变量 `MAX120_BACKUP_DIR` 指定自定义目录。

---

## 文件结构

```
小白尘MAX120键盘驱动/
  app/                  应用源码（WPF / C#，.NET Framework 4.x）
    MainWindow.xaml/.cs 电竞风主界面与全部逻辑
    MusicSync.cs        音乐律动：WASAPI 回环采集 + FFT 频谱分析 + HID 灯光流式引擎
    FirmwareWizard.xaml/.cs 引导刷写 / 回滚向导
    FirmwareTools.cs    内嵌固件、DFU 工具与驱动的释放、校验、调用
    Hid.cs / KeyCodes.cs / Layout.cs / WindowsBattery.cs / Program.cs / AssemblyInfo.cs
    embedded/           固件补丁、wb32 CLI、libusb、WinUSB 驱动（构建时嵌入 exe）
    app.ico / app.manifest
  installer/            安装 / 卸载程序源码（Installer.xaml/.cs、SetupInfo.cs）
  firmware-kit/         刷机记录、手动备份、按需参考工具
  build.ps1             编译主程序（csc.exe，无第三方依赖）
  build-installer.ps1   编译主程序 + 打包嵌入 payload + 编译安装程序
  dist/                 成品：主程序、安装包、绿色压缩包、说明、screenshots\
  tools/                调试与界面截图 QA 输出
```

### 从源码重新构建

```powershell
pwsh -NoProfile -File .\build.ps1
pwsh -NoProfile -File .\build-installer.ps1
# 产物：
# dist\小白尘MAX120键盘驱动.exe
# dist\小白尘MAX120键盘驱动-Setup-2.2.0.exe
```

版本号只需修改 `app\BuildInfo.cs`。构建时会校验 `app\embedded\` 下全部固件/工具/驱动文件的 SHA-256，任何文件被替换则构建失败。签名可选：

```powershell
pwsh -NoProfile -File .\build-installer.ps1 -CertPath .\your-cert.pfx -CertPassword '<密码>'
```

未提供证书时产物不带数字签名（与旧版相同）。`installer\payload.zip` 与 `installer\payload-stage\` 属于构建中间产物。

### QA 模式

发布版（`dist\`）不包含测试入口：`--shots`、`--musicqa`、`--fwprep` 等开关只在 QA 构建中生效。需要做界面/自动化回归时先构建 QA 版本：

```powershell
.\build.ps1 -Qa -OutDir .\tools\qa-build
.\tools\qa-build\小白尘MAX120键盘驱动.exe --selftest                 # 构造窗口并显示 5 秒
.\tools\qa-build\小白尘MAX120键盘驱动.exe --shots <目录>              # 渲染全部页面截图
.\tools\qa-build\小白尘MAX120键盘驱动.exe --fwwizardshot <目录>       # 仅渲染固件向导界面（不访问 DFU）
.\tools\qa-build\小白尘MAX120键盘驱动.exe --fwprep                    # 仅释放并校验内置固件工具
.\tools\qa-build\小白尘MAX120键盘驱动.exe --lighttest                 # 以当前灯效值走一遍应用并保存
.\tools\qa-build\小白尘MAX120键盘驱动.exe --batteryshot <目录>        # 电量 UI 演示截图（演示数据）
.\tools\qa-build\小白尘MAX120键盘驱动.exe --musicqa <目录> <测试.wav>  # 音乐律动端到端 QA：开启→播放测试音频→截图→停止并恢复灯效
```

安装器同理：`.\build-installer.ps1 -Qa` 会把带 `--qa-install` / `--shots` / `--yes` 的测试安装器输出到 `tools\qa-installer\`，不会污染 `dist\`。

---

## 说明与限制

- 不提供宏录制 / 宏编辑；聚焦改键、灯效、配置档案、电量、固件刷写与诊断。
- 不刷写除内置电量补丁以外的固件；刷机有风险，自动备份是回滚保障。
- 当前硬件实测：VIA v12、5 层、101 布局键位（6×19 矩阵）；支持 USB 与 2.4G 配置，蓝牙仅电量。
- 内置补丁固件来自社区逆向社会开源项目；你的原厂固件与该补丁基线版本不同，但本机刷入后功能正常（原始固件已完整备份在 `firmware-kit\backup\`）。
- 软件名称为作者指定的「小白尘 MAX120键盘驱动」，硬件型号显示仍以设备实际回报（MAX102）为准。

*小白尘 MAX120键盘驱动 v2.2.0 · by 小白尘 · 本地、离线、非官方工具。*
