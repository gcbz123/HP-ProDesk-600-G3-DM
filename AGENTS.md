# HP ProDesk 600 G3 DM - Hackintosh OpenCore EFI

## 项目性质

这是一个 **OpenCore Hackintosh 引导配置** 仓库，不是常规软件开发项目。没有源代码需要编译，没有包管理器，没有测试框架。所有可执行产物（`.efi`、`.aml`、`.kext`）均为预编译二进制文件。

## 目录结构

```
/OC/                     # OpenCore EFI 主目录
  config.plist           # ★ 核心配置文件 (plist XML, 1787行)
  config-kopia-beforeAML.plist  # 修改 AML 前的备份配置
  OpenCore.efi           # 引导加载器二进制
  ACPI/                  # 6个 SSDT 表 (编译后的 .aml 二进制, 不可直接编辑)
  ACPI_BACK/             # 原始 DSDT/SSDT 备份
  Drivers/               # 32个 UEFI 驱动 (.efi)
  Kexts/                 # 19个内核扩展 (.kext bundle)
  Tools/                 # 13个 UEFI 工具 (OpenShell, CleanNvram 等)
  Resources/Image/       # 开机画面背景图
/BOOT/                   # OpenCore 引导入口 (BOOTx64.efi)
/Microsoft/Boot/         # Windows 引导管理器 (双系统)
/bios-settings/          # BIOS 设置照片参考
```

## 硬件配置

| 部件 | 型号 |
|------|------|
| 主板 | HP ProDesk 600 G3 DM (Desktop Mini) |
| CPU | Intel Core i7-7700T (Kaby Lake) |
| 显卡 | Intel HD Graphics 630 (原生) |
| 声卡 | Synaptics HD Audio |
| 网卡 | Intel I219-LM |
| WiFi | Realtek RTL8821CE |
| 内存 | 16GB DDR4 2400MHz (单条) |
| 磁盘 | LITEON 256GB SATA + Lenovo 1TB NVMe M.2 |
| OpenCore | 0.8.8 |
| macOS | Ventura 13.2.1 (SMBIOS: iMac18,1) |

## 关键文件操作指引

### config.plist 编辑要点

此文件是**唯一需要频繁修改的文件**，plist XML 格式。注意：

- **DeviceProperties/Add** 中的 `data` 字段是 Base64 编码的二进制数据（如 framebuffer 补丁、EDID），不要用纯文本编辑器随意修改，使用 OCC (OpenCore Configurator) 或 ProperTree 工具编辑
- **Kernel/Add** 中 kext 加载顺序要求：Lilu 必须在所有其他 kext 之前
- **NVRAM/Add/7C436110-.../boot-args** 是引导参数，当前值：`-v keepsyms=1 -uia_ignore_rmcf alcid=28 igfxonln=1 EnableAutoHibernation=1`
- **PlatformInfo** 中的序列号/Board Serial/SystemUUID 是示例值（公开可见），供使用者替换为自己的 iMac18,1 信息
- **Misc/Security/SecureBootModel** = `Default`，**Vault** = `Optional`
- **ACPI/Patch** 中的 Find/Replace 数据是 Base64 编码的 ACPI 机器码补丁
- **ACPI/Add** 的 SSDT 表加载不依赖顺序，但注意 `ssdt.aml`（额外的自定义表）也在数组中

### Kext 结构

所有 kext 在 `OC/Kexts/` 下，每个都是标准 macOS 内核扩展包结构：
```
名称.kext/
  Contents/
    Info.plist     # kext 元信息和依赖
    MacOS/
      名称         # 编译后的二进制文件
```
- 更新 kext：替换整个 `.kext` 目录 + 更新 `config.plist` 中对应 `ExecutablePath` 和 `BundlePath`
- 内核补丁和 kext 禁用使用 `Kernel/Block`（当前禁用 `AppleTyMCEDriver`）
- 强制加载使用 `Kernel/Force`（当前强制加载 `itlwm.kext` 替代内建 `IONetworkingFamily`）

### 引导参数

当前 boot-args：
```
-v              # 啰嗦模式
keepsyms=1      # 保留内核符号（panic 时显示符号名）
-uia_ignore_rmcf  # 忽略 USB 控制器 RMCF 参数
alcid=28        # AppleALC 声卡 layout-id
igfxonln=1      # 强制显卡在线
EnableAutoHibernation=1  # 启用自动休眠
```

### 已确认工作状态

**工作正常**: 睡眠/唤醒、显卡加速（需要双条 RAM 解决闪屏）、USB、声卡 DP 输出、有线网卡、M.2 NVMe SSD、Intel WiFi（AirportItlwm 即插即用）

**已知问题**: Intel 7265 蓝牙不工作

**网络修复脚本**: 安装时如果以太网不通，运行 `network_UP_script_`（`sudo ifconfig en0 media 100baseTX`）

## 常见陷阱

1. **不要运行 npm/cargo/pip 等包管理器** — 此仓库不含任何需要编译的源代码
2. **ACPI 文件是 .aml 二进制** — 编辑需先反编译为 .dsl (使用 iASL)，修改后再编译回 .aml
3. **config.plist 不是 JSON** — 使用 plist 格式，用 ProperTree / OCC 编辑，或 Xcode / `plutil` 命令行
4. **PlatformInfo 中的序列号是示例** — 每台机器必须使用自己的序列号（从 iMac18,1 生成）
5. **非标准 EFI 路径** — 此仓库的 EFI 目录结构直接对应 EFI 系统分区内容，不是从标准 macOS 安装盘提取
6. **双系统共存** — `Microsoft/Boot/` 包含 Windows Boot Manager，修改需要同时维护两个引导链
7. **plist 二进制 data 字段** — 修改 `framebuffer-*`、`device-id`、EDID 等 data 字段时，用 ProperTree 修改编辑，不要手工 Base64
8. **Git 不追踪空目录** — kext 卸载后留空目录不会被 Git 记录

## 更新 kext / OpenCore 版本

1. 下载新版 kext/OpenCore
2. 替换 `OC/Kexts/` 下对应 `.kext` 或 `OC/OpenCore.efi`
3. 检查 `OC/Drivers/` 目录是否需要同步更新
4. 检查 `OC/config.plist` 中 `Kernel/Add`、`UEFI/Drivers` 等配置适配
5. 重启测试
