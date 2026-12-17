# MAX102 Studio —— MAX102 键盘桌面配置中心

**作者 / 维护：搞机小白尘**　·　版本 1.2.0

一个原生 Windows 可视化键盘配置程序（WPF / .NET Framework 4.8），通过系统原生 HID 接口直接配置 MAX102，不依赖浏览器 WebHID、不需要联网、不安装后台驱动服务。

## 下载（GitHub Releases）

发布页：https://github.com/chen123gg/MAX102Studio/releases/tag/v1.2.0

| 文件 | 说明 |
|---|---|
| [`MAX102Studio-Setup-1.2.0.exe`](https://github.com/chen123gg/MAX102Studio/releases/download/v1.2.0/MAX102Studio-Setup-1.2.0.exe) | 安装包（按用户安装，含卸载器，署名 by 搞机小白尘） |
| [`MAX102Studio-1.2.0-portable.zip`](https://github.com/chen123gg/MAX102Studio/releases/download/v1.2.0/MAX102Studio-1.2.0-portable.zip) | 绿色免安装版（解压后运行 `MAX102Studio.exe`） |
| [`MAX102Studio-v1.2.0-source.zip`](https://github.com/chen123gg/MAX102Studio/releases/download/v1.2.0/MAX102Studio-v1.2.0-source.zip) | 完整应用源码、安装器源码、构建脚本、固件资料与最终文档快照 |
| [`SHA256SUMS.txt`](https://github.com/chen123gg/MAX102Studio/releases/download/v1.2.0/SHA256SUMS.txt) | 发布文件校验值 |

> 安装包、卸载器与程序均为本项目自行构建的未签名二进制；Windows SmartScreen 首次运行可能提示，请核对文件校验值后选择“更多信息 → 仍要运行”。

## 主要功能

- **自动识别连接**：USB 或 2.4G 下自动寻找 MAX102 的 VIA 原始 HID 接口，热插拔自动恢复。
- **可视化改键**：101 个可编程键位、5 个可编程层，约 180 个常用功能可搜索选择；写入后逐键回读校验。
- **RGB 灯效调节**：亮度、速度、颜色、18 种灯效实时预览，应用后保存并回读。
- **配置档案**：全部键位层与灯效导出 / 恢复 JSON，恢复时逐层验证。
- **BOOT 层保护**：默认锁定刷机救援组合键所在层，避免误改。
- **固件与电量向导（v1.2）**：内置 MAX102 电量补丁固件、WB32 DFU 更新器与 WinUSB 驱动资料；先备份并校验 256 KB 全量固件，再刷入，可回滚。
- **纯本地运行**：日志、缓存、备份均保存在本机用户目录，不联网、不上传键盘配置。

## 使用

1. 用 USB 数据线或 2.4G 无线接收器连接 MAX102（蓝牙通道没有 VIA 接口，无法改键）。
2. 启动 `MAX102Studio.exe`；检测到设备后左侧状态卡片变绿，自动读取键位和灯效。
3. 在“按键映射 / 灯光效果 / 配置档案 / 固件与电量”页面操作。

固件刷写有风险：仅建议在 USB 有线连接、电量充足且已成功备份原始固件时使用；本项目为个人自制的非官方工具，与任何键盘厂商无关。

## 署名与来源说明

- MAX102 Studio 的原创实现、界面、构建脚本、文档：**搞机小白尘**。
- 程序内嵌的 `wb32-dfu-updater_cli.exe`、`libusb`、WB WinUSB DFU Driver 等第三方组件版权归各自权利人，遵循其原许可证；详见源码包内文档与 `firmware-kit/driver`。
- 早期版本曾署名为“小白尘”，自本版起所有界面、程序集信息、安装器、卸载注册信息与文档统一为 **搞机小白尘**。