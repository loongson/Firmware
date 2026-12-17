# Loongson UEFI Firmware Binaries for the Community (V5.0.0731-stable202611)

## 1. 版本概述

本次更新主要涵盖关键组件更新、启动管理、文件系统、平台适配及安全与管理等功能，并更新芯片相关 PCIe PHY 及控制器逻辑参数、BMC 通信 IPMI 协议、Ext2/3/4 文件系统（EfiFs）和 Option ROM 模拟器（MultiArchUefiPkg）等模块。

本次更新涵盖龙芯 3A6000、2K3000/3B6000M、3B6000、3C6000/S、3C6000/D 和 3C6000/Q 处理器，以及配套的 7A2000 桥片。

> [!NOTE]
> **关于 V5.0.0732-stable202611**
>
> 在多设备 Option ROM 模拟场景下，较大的内存消耗可能触发 EDK II 内存分配对齐问题。针对该问题，TD622E0 和 TD622Z0 板卡在 V5.0.0731-stable202611 基础上增加了规避措施，固件版本更新至 V5.0.0732-stable202611。其余更新内容与 V5.0.0731-stable202611 保持一致。

## 2. 基础模块升级

部分芯片初始化、硬件管理及平台相关模块的具体版本和实现细节不在公开发布范围内。下表列出面向社区用户的主要变化。

| 模块 | 更新后版本 | 主要变化 |
|---|---|---|
| Loongson-FwSdk | V5.0.0731-stable202611 | 更新平台初始化、固件卷布局、启动管理、固件更新和板级适配。 |
| EDK II（公共代码） | edk2-stable202608 | 引入 LoongArch64 栈保护和新的 GPT 分区库，完善异常处理、可信计算及固件更新兼容性。 |
| PCIe 基础模块 | - | 完善 PCIe 资源管理及读写顺序控制，解决特定场景下触发的数据错误和超时。 |
| IPMI 支持模块 | - | 新增用于控制 BMC 通信的设置项，调整 IPv6 配置界面，修复账户管理和双网口配置问题。 |
| Ext2/Ext3/Ext4 文件系统驱动 | EfiFs v1.13 | 更新至 GRUB 2.16 代码基线，引入磁盘缓存，支持 64 位时间戳。 |
| EmulatorDxe 模拟器 | V1.2 | 启用 LoongArch64 事件回调封装，完善事件初始化和镜像加载失败时的资源清理。 |

## 3. 芯片与平台适配

### 3.1 2K3000/3B6000M 系列平台

- 关闭 2K3000CA 的硬件页表遍历（HPTW）功能，与其他芯片版本保持一致；
- 完善 AVS、内存控制器及 PCIe 低功耗相关配置；
- 调整 PCIe 最大读请求大小（MRRS），将上限设为 4096 字节以优化 PCIe 性能；
- 优化 PCIe 初始化流程；
- 修复 SATA PHY 复位控制问题，使受影响的机械硬盘能够建立链路；
- 提升部分平台固件更新期间的鲁棒性。

### 3.2 3A6000 平台

- 修复安全引擎（SE）与处理器之间的缓存一致性问题；
- 调整部分型号的电压与频率对应关系。

### 3.3 3B6000/3C6000 系列平台

- 优化多节点平台处理器 LCL 互联及 PCIe 初始化流程，提升系统启动稳定性；
- 优化 PCIe 设备初始化及 DMA 传输稳定性，解决特定场景下外设超时或数据不一致的问题；
- 新增多节点 PCIe MultiDev 配置选项，支持在固件设置界面调整特定设备的 SR-IOV 虚拟功能（VF）数量上限；
- 修复多节点平台上部分 SR-IOV 虚拟功能无法访问配置空间的问题，解决启用 Mellanox ConnectX-6 Lx 网卡的特定虚拟功能时出现的超时问题；
- 隐藏固件设置界面中不适用的 7A PCIe 插槽配置项。

### 3.4 7A 系列桥片

- 提升 7A2000 平台进入 S3 期间 USB 唤醒功能的可靠性；
- 支持在 7A2000 早期显示阶段使用 32 位和 64 位 PCIe 内存空间。

### 3.5 板卡与外设

- 降低 XB6MXC0 板卡在配置不当时误写内存 SPD 数据的风险；
- 规避 AC612A0 板卡搭配 BMC 卡运行 Loongnix Server 23.3 时，Release 版固件偶发重启失败的问题。

## 4. 通用（公共层）功能增强与优化

### 4.1 新增功能

- 支持从同一磁盘的 EFI 系统分区（ESP）识别多个操作系统。固件会为每个系统创建包含完整加载路径的启动项，并以“系统名称（磁盘描述）”的格式显示；
- 完善 RAID/SAS 磁盘的启动项命名；
- 新增独立的 IPv4 和 IPv6 HTTP 启动开关；
- 新增对 UEFI Capsule 更新的初步支持，与传统更新共用进度界面；
- 支持选择截图保存位置。在固件界面按 `Ctrl+F7` 后可选择目标设备，并以当前界面语言查看保存结果、卷标、路径、文件名和大小；
- 新增 NumLock 指示灯设置，默认开启；
- 新增 PCIe 设备详情页，并支持在适配的板卡上通过 SMBIOS 报告物理插槽号；
- 新增 SMBIOS Type 41，用于描述板载显卡、网卡、SATA 和 NVMe 控制器等设备及其 PCI 信息；
- 新增龙芯特有的 OEM SMBIOS Type 236，供 BMC 模块读取板卡南桥信息；
- 新增向 BMC 模块通知 POST 完成状态的功能。

### 4.2 功能优化与调整

- 更新 Ext2/Ext3/Ext4 文件系统驱动至 EfiFs v1.13，采用 GRUB 2.16 代码基线，引入磁盘缓存以改善读取性能，并支持 64 位时间戳；
- 调整默认配置，禁用 ISO 9660 文件系统驱动，要求系统镜像通过标准 ESP 方式引导，解决 Debian 等操作系统的安装镜像在默认配置下无法引导的问题；
- 取消内置 UEFI Shell 启动项在 Secure Boot 启用时的自动注册，与 EDK II 保持一致；
- 完善 TPM 启动、自检及 PCR 同步的错误处理和诊断功能；
- 调整 BMC 用户安全策略，管理界面在设置或修改密码时拒绝弱密码；
- 调整 BMC 网络设置布局，将 IPv6 选项移至子页面，并默认关闭 BMC IPv6 网络功能；
- 支持各平台单独控制是否启用 BMC 通信接口；
- 设置早期显示的默认分辨率为 1024 × 768；
- 调整交流电恢复策略的设置位置，将其移至“电源管理”菜单。进入 S4/S5 时按策略配置来电恢复行为；
- 压缩固件卷中的 SMC 固件和开机 Logo 数据，调整桌面和服务器镜像中 PEI 与 DXE 的空间分配；
- 减少 PCI 设备和厂商信息占用的固件空间和内存；
- 精简缺乏诊断意义的 POST 状态码日志；
- 更新 EFI 系统表中的固件厂商标识为 `LOONGSON`，可在 Linux 启动日志中查看。

## 5. 通用（公共层）问题修复

### 5.1 安全与系统管理

- **修复 CVE-2026-97631 漏洞；**
- 完善固件早期启动阶段的随机数服务；
- 修复启用 TPM 等功能时可能发生的意外热重启问题；
- 修复双网口 BMC 模块的 IPv6 配置问题，完善 IPMI 接口禁用状态下的异常处理；
- 修正仅启用 BMC 温度功能时的 DVFS 标志，避免操作系统误判调频功能已启用。

### 5.2 启动与固件更新

- 完善固件卷信息读取失败时的异常处理，避免系统无响应；
- 修复快速启动时按回车键可能触发重启的问题；
- 修复启动 Memtest86+ 时，特定情况下设备 DMA 未停止工作导致内存校验出错的问题；
- 修复 `spi -u` 和固件更新界面在多文件系统环境下可能加载错误固件镜像的问题；
- 修复取消固件备份后仍生成空文件的问题。

### 5.3 显示与设置界面

- 修复部分配置下开机 Logo 不显示或显示过晚的问题；
- 修复重启后控制台输出模式丢失的问题；
- 修复在其他设置页按 `F9` 无法恢复默认模式的问题；
- 修复桌面平台恢复默认设置后 Above 4G 选项被意外关闭的问题；
- 修复部分 RAID 卡和网卡的 Option ROM 设置界面排版错乱的问题；
- 修正 PCIe 信息页显示的 I/O BAR 可预取属性和 64 位可预取窗口基地址。设备名称缺失时显示厂商或设备编号，名称过长时截断显示。

### 5.4 SMBIOS 与硬件信息

- 修复 SMBIOS Type 1 系统 UUID 首次更新不生效的问题；
- 提高在线更新 SMBIOS 字符串时的系统稳定性；
- 修正 SMBIOS Type 17 对 DIMM 和 SO-DIMM 模组的识别；
- 修正内存传输速率的单位为 MT/s，与以 MHz 表示的总线频率分开显示。

## 6. 注意事项

> [!WARNING]
> 本版固件要求 **SPI Flash 容量不小于 8 MB**，不再支持从 4 MB SPI Flash 启动。

- **PXE 安全更新**　建议使用 IPv4 或 IPv6 PXE 网络启动的用户及时升级，以修复 CVE-2026-97631 漏洞；
- **启动介质兼容性**　本版默认关闭 ISO 9660 文件系统驱动。请按介质类型放置 EFI 引导程序；
  - **硬盘或 U 盘**　将引导程序放入 EFI 系统分区（ESP），LoongArch64 可移动介质的默认启动路径为 `\EFI\BOOT\BOOTLOONGARCH64.EFI`，在 FAT 文件系统中，该路径的目录名和文件名均不区分大小写；
  - **光盘 ISO 镜像**　在 ISO 中嵌入 FAT 格式的 EFI 启动映像，将引导程序放在映像内的上述路径，并在 El Torito 启动目录中添加指向该映像的 EFI 启动项，仅将 `.efi` 文件放入普通 ISO 9660 目录无法通过此方式启动。
- **主线内核 DVFS 驱动适配版本**
  - **本版（stable202611）**　主线内核 DVFS 驱动支持仍以社区预览形式发布。支持该驱动的固件镜像文件名带有 `_mainline-dvfs` 后缀（如 `[...]_mainline-dvfs.fd`），但 BIOS 设置界面显示的固件版本不包含 `_mainline-dvfs` 字样；
  - **下一个发布版（stable202702）**　将正式支持主线内核 DVFS 驱动，并默认启用该支持。为兼容 2K3000 系列平台上的旧版内核，我们计划在 BIOS 设置界面中增加 DVFS 模式切换选项；
- **2K3000 系列显存大小设置**　应社区用户需求，我们已完成 2K3000 系列平台显存大小调整功能的开发。该功能将随下一个发布版 stable202702 提供，届时用户可在 BIOS 设置界面中调整显存大小；
- **SMBIOS 信息存储**　持久化存储格式已改为 V1 结构。在线更新 UUID、厂商等主板信息时，请注意这一变化；
- **固件截图保存**　目标设备须含有 `ScreenShot.flag` 标记文件，且至少有 50 MB 可用空间。截图以 `YYYYMMDDHHMMSS.bmp` 保存到所选设备根目录。

## 7. 参考链接

- 202608 版中文变更说明（V5.0.0639-stable202608） <https://github.com/loongson/Firmware/blob/main/docs/changelist_V5.0.0639-stable202608-CN.md>
- EDK II 公共代码基线（edk2-stable202608 发布说明） <https://github.com/tianocore/edk2/releases/tag/edk2-stable202608>
- EDK II PXE 驱动安全公告（CVE-2026-97631） <https://github.com/tianocore/edk2/security/advisories/GHSA-99cj-7hg9-mp4m>
- EDK II LoongArch64 CLANGDWARF 支持 <https://github.com/tianocore/edk2/pull/12515>
- EDK II LoongArch64 栈保护支持 <https://github.com/tianocore/edk2/pull/12677>
- EDK II 关于 Secure Boot 与内置 UEFI Shell 的讨论 <https://github.com/tianocore/edk2/issues/10471>
- EDK II 内存分配对齐问题及修复方案 <https://github.com/tianocore/edk2/pull/13564>
- EfiFs v1.13 文件系统驱动发布说明 <https://github.com/pbatard/EfiFs/releases/tag/v1.13>
- EmulatorDxe V1.2 在 LoongArch64 上启用事件回调封装 <https://github.com/kilaterlee/MultiArchUefiPkg/pull/2>
- UEFI 2.11 §13.3.2.1（ISO-9660 与 El Torito 光盘启动规范） <https://uefi.org/specs/UEFI/2.11/13_Protocols_Media_Access.html#iso-9660-and-el-torito>
