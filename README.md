# F50 刷入 mu300-linux 实操指北

## 交给 Codex 执行

### 已经安装 OpenWrt：维护与更新

```text
请按 https://github.com/hanxi-p/F50-mu300-linux-guide 检查和维护我的 F50。
先读 AGENTS.md、versions.json、docs/10b-upstream-review-and-update.md 和 docs/11-custom-fixes-and-drivers.md，识别当前系统、内核、模块与自定义改动，对照固定上游发行版的修正。
修改前备份，保留现有面板、登录设置、设备名称映射和有效流量历史，保持当前网络、无线、性能与加速配置；不重复降级、解锁、格式化或重装。
先完成所需的差异审查与兼容性检查，再执行授权范围内的修复。记录将写入的内容、恢复入口和验收结果；需要重启等尚未授权的操作时，先准备具体方案并说明影响。
不把源码审阅或作者在其他系统上的测试记为本机通过。通过、失败、未测分别记录，个人配置与原始日志留在本机。
```

维护步骤：[上游修正与更新](docs/10b-upstream-review-and-update.md)。首次安装基线仍为 v2026.10.11；现有设备另已完成官方 v2026.10.27.2 的 5.4 内核/配套模块维护与源码无线修复验收，保留原 rootfs。整包新 rootfs 尚未在定制面板环境验收，不能据此直接整包升级。

### 首次安装：先按第一章准备，再复制下面的提示词

**安装与后续优化都从这个入口推进。**

```text
请按 https://github.com/hanxi-p/F50-mu300-linux-guide 部署我的 F50。
先读取 README、AGENTS.md 和 docs/10-codex-runbook.md，识别当前设备状态，
按首页各章准备清单和完成标志推进，完成本机备份后，处理需要的降级、解锁、Root 和 SD 原生 OpenWrt 安装。
把各章勾选清单保存为本机 F50-progress.md，每完成并确认一项就自动勾选，记录当前阶段与下一步；重连或中断后读取清单继续。
我已另存需要的用户文件，同意本次降级擦除 userdata，并格式化核对后的目标 SD 卡。
管理地址设为 192.168.50.1，首次登录后修改管理密码，配置这台电脑的 SSH 密钥，保持电脑互联网走主路由网线。
软件准备由你完成：先检查已有环境，再按指南下载链接安装缺少的工具，下载配套固件与安装器，核对 SHA256、固定版本和解压目录，自动更新进度清单。命令执行和检查也由你完成；需要插拔、短接、浏览器选择 USB 或本地输入密码时，集中告诉我。
软件包和固件优先用电脑的主路由网线下载，再通过 USB 传给 F50。SIM 卡只用少量流量核对蜂窝连接、DNS 和网页访问，不自动进行测速、大文件下载或大量外网请求。
安装完成后执行 docs/10a-post-install-optimization.md：核对并安装匹配的系统稳定性组件，再设置密码、SSH 密钥、后台与 Wi-Fi，保存 balanced 动态调频和开机应用，整理日常管理与备份。
遇到问题查 Q&A，按实际日志修复；已完成的阶段直接跳过。
最后保存完整 WRT 备份，交付访问地址、密码的私有保存位置、切换系统方法、备份位置和逐章完成清单。
```

详细执行入口：[Codex 全流程执行入口](docs/10-codex-runbook.md)。已经装好 OpenWrt 的设备使用上面的维护提示词，保留现有设置，按需补齐优化项目。

一张 SD 卡，让 **ZTE F50 / MU300 原生运行 OpenWrt**，同时保留 Android，需要时用命令切换。本指南按准备、备份、降级、解锁、Root、安装和扫尾逐章推进。每章先准备所需材料，再完成操作，达到完成标志后打勾进入下一章。

核心项目与安装器来自 **[dikeckaan/mu300-linux](https://github.com/dikeckaan/mu300-linux)**。本仓库由 [hanxi-p](https://github.com/hanxi-p) 整理为 Windows 用户的社区实操指北。感谢作者 [dikeckaan](https://github.com/dikeckaan) 和 [kanoqwq / Minikano](https://github.com/kanoqwq) 等上游贡献者，完整致谢见 [CREDITS](CREDITS.md)。

下面的勾选框由 **Codex 自动维护执行进度**。Codex 将各章清单保存到本机 `F50-progress.md`，每完成并确认一项，就把对应的 `[ ]` 改为 `[x]`，同时记录当前阶段与下一步；重连或中断后读取清单继续。执行命令见各章链接。

## 第一章：准备电脑、线材、SD 卡和网络

**用户准备什么：** 能运行 Codex 的 Windows 11 x64 电脑、网线、可上网的主路由（保证你的Codex能上网）、可靠的 USB 数据线、一张可清空的 SD 卡、可用 SIM 卡、本机备份空间。16 GB SD 卡就足够；使用已有更大容量的卡也可以。

**需要做什么：** 先让电脑保持独立联网，再识别 F50，准备后续各阶段的软件。

**SIM 卡要不要插？** 要完成本指南的蜂窝上网验证，请在 F50 断电时插入一张已开通数据业务、有少量剩余流量的 SIM 卡。降级、解锁、Root 和 SD 安装本身不依赖 SIM 卡；没有卡也能先安装，蜂窝验证等插卡后再完成。小规模联网检查不要求大流量套餐，具体耗量随检查内容与后台业务变化。

- [ ] 电脑网线接主路由，确认能访问互联网。
- [ ] F50 断电时插好 SD 卡和 SIM 卡，确认 SIM 卡可上网且有少量剩余流量；没有卡时记录蜂窝验证待完成。
- [ ] F50 用 USB 数据线直连电脑；需要进入 Android 管理页时，电脑 Wi-Fi 再连接 F50。
- [ ] 核对网卡名称，把主路由网线设为优先互联网出口，F50 接口用于管理。
- [ ] 另存 SD 卡文件和 Android 中需要保留的用户文件。

**以下软件准备由 Codex 自动完成，下载链接见第 0 章：**

- [ ] Codex 检查已有环境，按需下载并安装 PowerShell 7、Git、Python 3 / lz4 模块、ADB / Fastboot、SPD 驱动与下载工具、Chrome / Edge、Magisk 和 scrcpy，核对可执行路径与设备接口。
- [ ] Codex 下载配套 B09、工程 U-Boot 和固定版本的 mu300-linux 安装器，校验来源与 SHA256，解压到工作目录，完成后自动勾选。

**完成标志：** 电脑联网不依赖 F50，所需文件已准备好，USB 接口与驱动已识别。

详细步骤与所有软件下载链接：[文件下载与工作目录](docs/00-files-and-workspace.md)、[系统、硬件、驱动与网络优先级](docs/01-preparation.md)。

## 第二章：保存本机原始备份

**准备什么：** 配套下载工具、足够的本地磁盘空间，以及另一处备份保存位置。

**为什么先做：** 保存这台设备自己的启动链、NV 和校准数据，为恢复提供依据。降级会清空 Android 用户数据。

- [ ] 记录当前系统版本、活动槽、分区表和设备布局。
- [ ] 读取并保存原始启动链、NV / 校准等对应分区。
- [ ] 核对备份的文件大小与哈希，复制到第二处保存位置。
- [ ] 用户文件已经另存，确认后再进入降级阶段。

**完成标志：** 本机备份可定位、可校验，用户文件已另存。

详细步骤：[原始备份与降级](docs/02-downgrade-unlock.md)、[读取与校验命令](docs/02a-flash-commands.md)。

## 第三章：降级到配套 B09

**准备什么：** 已校验的配套 B09、SPD 驱动、下载工具，以及第二章的原始备份。

**为什么要降级：** 本指南的解锁和 Root 路线使用配套 B09 环境，先统一系统与启动文件版本。已经满足本文 B09 条件的设备，核对后直接进入下一章。

- [ ] 核对 B09 文件、目标分区和本机布局。
- [ ] 先启动工具等待连接，再按提示让 F50 断电、插线进入下载模式。
- [ ] 执行 B09 写入与用户数据清理，保持 USB 连接和供电。
- [ ] 读回核对写入内容，确认 B09 正常启动。

**完成标志：** B09 已正常开机，版本与目标槽位符合配套路线。

详细步骤：[B09 降级](docs/02-downgrade-unlock.md)、[具体刷写命令](docs/02a-flash-commands.md)。

## 第四章：解锁 Bootloader

**准备什么：** 正常启动的 B09、配套工程 U-Boot、Chrome / Edge 和 subut 页面。

**为什么要解锁：** 后续需要启动 Magisk 修补镜像和 Linux 启动镜像。

- [ ] 按配套说明写入工程启动程序并校验。
- [ ] 进入对应解锁模式，在浏览器中选择实际 USB 设备。
- [ ] 按 subut 流程完成签名解锁。
- [ ] 核对解锁属性；完成配套恢复步骤，确认 Android 仍能正常启动。

**完成标志：** 解锁状态已确认，Android B09 正常开机。

详细步骤：[Bootloader 解锁](docs/02-downgrade-unlock.md)、[解锁与恢复命令](docs/02a-flash-commands.md)。出现 USB 或启动异常时查 [Q&A](docs/08-troubleshooting.md)。

## 第五章：安装 Magisk，取得 Root

**准备什么：** 本机对应 B09 原始启动镜像、Magisk 30.7、ADB / Fastboot 和 scrcpy。

**为什么要 Root：** mu300-linux 安装器需要读取本机运行资源、部署启动支持并写入目标启动槽。

- [ ] 使用本机对应的原始 B09 boot 镜像进行 Magisk 修补。
- [ ] 保存修补输出与哈希，按说明写入 Android 的 `boot_a`。
- [ ] 启动 Android，通过 scrcpy 完成 Magisk 环境安装。
- [ ] 开启 USB 调试，为 ADB Shell 授予 Root。
- [ ] 执行 `adb shell su -c id`，确认返回 `uid=0`。

**完成标志：** Android 正常启动，安装器能通过 ADB 获得 Root。

详细步骤：[Magisk Root](docs/03-root.md)。

## 第六章：把 OpenWrt 安装到 SD 卡

**准备什么：** 已解锁并 Root 的 Android B09、插好的目标 SD 卡、固定版本的 mu300-linux 安装器。

**为什么安装到 SD：** OpenWrt 根文件系统放在卡上，保留 Android 分区大小与内置 GPT 布局。Linux 安装器写入 `boot_b` 和 `misc` 启动控制数据，内部启动槽负责启动卡上的系统。

- [ ] 先运行安装器只读检查，核对 SD 卡设备节点与容量。
- [ ] 选择 SD 存储、带 MU300 LuCI 面板的 OpenWrt、厂商 5.4 内核和默认 Linux 启动。
- [ ] 设置自己的管理密码；Wi-Fi 按安装器选项从 Android 导入。
- [ ] 核对格式化与写入摘要，再确认 `ERASE` / `INSTALL`。
- [ ] 等待安装成功和镜像读回校验，确认 SD 根挂载、SSH、LuCI 与蜂窝 WAN 可用。

**完成标志：** 接电进入 SD 上的原生 OpenWrt，管理页面和蜂窝网络可用。

详细步骤：[SD 安装、交互选择与首次启动](docs/04-sd-openwrt.md)。

## 第七章：修改管理密码，配置地址、SSH 和 Wi-Fi

**准备什么：** 能登录 OpenWrt 的 USB 管理连接、首次登录密码、自己选定的新密码和这台电脑的 SSH 公钥。

**需要做什么：** 把安装后的系统配置为自己的日常管理环境。

- [ ] 首次登录后设置自己的 root 管理密码；SSH 中执行 `passwd`，或使用 LuCI 的“系统 → 管理权”。长临时密码的读取方式见详细步骤。
- [ ] 将管理地址改为 `192.168.50.1`，同步 MU300 LAN 文件和 USB 主机租约。
- [ ] 生成本机专用 Ed25519 密钥，导入公钥并配置 `ssh f50`。
- [ ] 给 USB 管理电脑保留直连地址，设置不接收 F50 的默认网关和 DNS，确认电脑互联网仍走主路由网线。
- [ ] 设置自己的 Wi-Fi 名称和密码，重新连接手机；无线密码与 root 管理密码分别设置。
- [ ] 核对时区、时间和对应版本的软件源，保存最终配置。

**完成标志：** 新密码能登录 LuCI，`ssh f50` 能用密钥登录，手机 Wi-Fi 可用，电脑互联网出口正确。

详细步骤：[管理密码、地址与 SSH](docs/05-network-and-management.md)、[Wi-Fi、时间、软件源和日常更新](docs/05b-daily-management.md)。

## 第八章：掌握系统切换

**准备什么：** OpenWrt 的 SSH 连接，以及 Android 端的 ADB / Root 连接方式。

- [ ] 在 OpenWrt 使用 `mu300-next-boot android`，再执行 `reboot` 切到 Android。
- [ ] 在 Android 使用 `adb shell su -c mu300-linux` 返回 Linux。
- [ ] 区分两套管理地址：本文 OpenWrt 为 `192.168.50.1`，Android 原厂通常为 `192.168.0.1`。
- [ ] 确认正常重启与断电接电后，默认 Linux 能恢复启动。

**完成标志：** 能按需进入两套系统，理解默认启动与 SD 卡回退行为。

详细步骤：[系统切换](docs/04-sd-openwrt.md#46-系统切换)。

## 第九章：保存完整备份，完成交付

**准备什么：** 配置完成的 OpenWrt、本地备份空间和归档校验工具。

- [ ] 保存整个 SD 持久文件系统及启动恢复数据。
- [ ] 核对备份大小、SHA256 和归档成员，记录恢复方法。
- [ ] 保存管理地址、密码的私有保存位置、系统切换命令和备份位置。
- [ ] 按 [分阶段核对表](docs/09-checklist.md) 完成最后核对。

**完成标志：** 安装、管理、切换与恢复材料齐全，可以日常使用。

详细步骤：[完整备份与换卡恢复](docs/07-backup-and-restore.md)。

## 第十章：安装后优化、日常管理与最终备份

**准备什么：** 已能登录的 OpenWrt、USB 管理连接、自己选定的密码、电脑 SSH 公钥和本地备份目录。

**需要做什么：** 按日常使用需求配置后台、无线与动态调频，优化后再保存最终系统。

- [ ] 设置自己的管理密码，区分后台 / SSH 密码与 Wi-Fi 密码。
- [ ] 核对专用 SSH 密钥与 `ssh f50`，整理后台地址和管理端口。
- [ ] 配置无线名称、加密方式和 DHCP 租期，确认手机连接与电脑联网顺序。
- [ ] 保存 balanced 动态调频与开机应用，掌握温度监控和可选 eco 模式。
- [ ] 整理时间、软件源、系统更新和流量管理入口。
- [ ] 保存优化后的管理配置与完整系统备份，记录切换和恢复方法。

**完成标志：** 管理配置可用，性能选择已保存，日常维护和最终恢复材料齐全。

详细步骤：[安装后优化：密码、SSH、后台、性能、管理与备份](docs/10a-post-install-optimization.md)。

## 第十一章：基于原版的报错修复与驱动定制优化

**准备什么：** 当前系统与模块版本、实际错误日志、可校验备份、匹配源码及管理恢复通道。

**需要做什么：** 区分官方修正、社区无线源码补丁和面板/后台修改，按实际症状维护已运行系统。

- [ ] 对照原版、官方 5.4 底座与定制部分，保留已完成的安装和个人配置。
- [ ] 按现象定位 AP ARP/DNS、EDMA 回压/重复重试、常规日志或用户态问题。
- [ ] 需要定制驱动时固定源码、工具链和配置，核对 CRC/CFI，准备原模块与回退材料。
- [ ] 安排必要的重载/重启，核对实际加载 build ID、双向传输、统计与服务。
- [ ] 分别记录通过、失败、未测和剩余告警，补齐维护后的恢复材料。

**完成标志：** 原版改动、适用范围、实际运行版本与回退方法可追溯，验收结果和未测项清楚。

详细步骤：[原版报错修复与无线驱动定制](docs/11-custom-fixes-and-drivers.md)。本章按需执行，不要求首次安装套用全部补丁。

## 面板与功能扩展已独立维护

刷好系统后，进入 **[F50 OpenWrt 面板与功能扩展](https://github.com/hanxi-p/F50-OpenWrt-Dashboard)**：

- [页面美化与流量套餐面板](https://github.com/hanxi-p/F50-OpenWrt-Dashboard/blob/main/docs/install.md)：实时双曲线、今日峰值、套餐与历史、CPU/温度、六个快捷控制。
- [其他可选功能](https://github.com/hanxi-p/F50-OpenWrt-Dashboard/blob/main/docs/sms-email.md)：短信邮件、代理与过滤配置入口。
- [故障修复与优化](https://github.com/hanxi-p/F50-OpenWrt-Dashboard/blob/main/docs/troubleshooting.md)：DNS、热点、超时、互斥、流量与历史风险。
- [日志、报错与维护](https://github.com/hanxi-p/F50-OpenWrt-Dashboard/blob/main/docs/operations.md)：每分钟流量记录、两类各5GB日志、诊断和恢复。


## Q&A

遇到安装问题或需要增加功能时，进入 [Q&A：问题与解决方法](docs/08-troubleshooting.md)。

## 项目与更新地址

- 本指南：[hanxi-p/F50-mu300-linux-guide](https://github.com/hanxi-p/F50-mu300-linux-guide)。
- 作者软件更新：[mu300-linux Releases](https://github.com/dikeckaan/mu300-linux/releases)。
- 配套版本、固定提交和 SHA256：[versions.json](versions.json)。

本文对应 Windows 11 x64、F50 B15 → B09、Android 槽 a / Linux 槽 b、SD 存储路线。其他 PCB、分区布局或版本，先按作者对应说明核对；新版本先阅读作者更新说明。

本仓库发布安装文档、资源链接、校验值和恢复说明。设备备份、NV / 校准数据、密钥、密码与订阅保存在使用者本机。原始文档采用 [CC BY 4.0](LICENSE.md)，上游软件与固件保留各自许可。

已有F50的后台组件增量维护：[2026-10-30源码与兼容条件](extras/system-reliability/selective-20261030/README.md)。保留原安装基线和定制内核，完整升级中断自动恢复尚未包含。

ODI设备识别：[完整方案](docs/odi/PLAN-V2.md) · [实施进度与下一步](docs/odi/PROGRESS.md)。当前影子引擎不自动合并设备或迁移权限。

通用面板与ODI的独立复制项目：[其他路由器通用面板 · OpenWrt-ODI](https://github.com/hanxi-p/OpenWrt-ODI)。保留现有仓库，本阶段不自动迁移已安装设备。
