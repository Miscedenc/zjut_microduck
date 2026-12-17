# Microduck ZERO 3W 安装排障指南

适用于用 Windows 和 RKDevTool 为带板载 eMMC 的 Radxa ZERO 3W 安装 Microduck Replica。这份指南来自 `microduck-replica-20261104` 镜像的排障记录。工具界面可能随版本变化。

## 先确定卡在哪一步

| 现象 | 先看哪里 |
| --- | --- |
| RKDevTool 看不到 Maskrom 设备 | 驱动、板上 OTG 接口、USB 数据线和进入 Maskrom 的步骤 |
| 能识别 eMMC，但镜像写不进去 | 日志里的目标存储、首条写入错误和已写入字节数 |

## 1. 烧录前确认目标和镜像

- 确认板卡为带 eMMC 的 **Radxa ZERO 3W**，并备份 eMMC 上需要保留的数据。整盘写入会覆盖原有分区和数据。
- 从 [Microduck Replica 镜像发布页](https://github.com/fanhao375/microduck-replica/releases/tag/microduck-replica-image-20261104)下载对应镜像。如发布页提供校验值，在 PowerShell 中运行 `Get-FileHash .\microduck-replica-20261104.img.xz -Algorithm SHA256` 并比对。解压得到 `.img`，核对其大小低于工具识别的 eMMC 容量。
- 按 [Radxa 的 ZERO 3 eMMC 说明](https://docs.radxa.com/zero/zero3/low-level-dev/install-os-on-emmc)和 [RKDevTool 操作指南](https://docs.radxa.com/zero/zero3/low-level-dev/rkdevtool)进入 Maskrom。用对应板卡的 Loader，加上解压后的整盘 Image，确认目标介质为 eMMC。若工具沿用了其他板卡的配置，检查是否勾选了 SPI NOR 或单独的 `idbloader`、`u-boot.itb` 条目。

## 2. 读 RKDevTool 日志

实际案例中，RKDevTool v2.96 成功加载 Boot、进入 Maskrom 并识别 eMMC，随后发生了两类失败。

| 日志 | 该怎么判断 |
| --- | --- |
| `EMMC → SPINOR`，随后 `err=-8` | 工具尝试切到 SPI NOR。改回 eMMC 后，确认该次运行的日志显示 `EMMC → EMMC`。 |
| `WriteFile failed, err=995`、`ResetPipe err=121` | 记录当时处于写 IDB、写镜像还是设备测试阶段。案例里这几类操作都曾报错。 |
| `Written(0)`、`RetCode(-3)` | 本次镜像写入没有进展。案例里首个 1 MiB 数据块就失败了，即使前一步 IDB 写入成功。 |

**本次解决办法是切换 RKDevTool 版本。** v2.96 在改回 eMMC 后仍报错，切换版本后重新写入成功。遇到相同症状时，可以在确认 Loader、镜像和目标介质正确后，试用另一版 RKDevTool，并记录切换前后的版本和写入结果。当天排查时选用的备选版本为 v2.86。

## 提交问题时附上

- 板卡型号和 eMMC 容量、镜像文件名及校验结果、RKDevTool 与 Loader 版本。
- 出现错误的步骤和前后几行日志，注明目标介质和写入字节数。

烧录完成后的网页和终端问题见 [Studio 与 SSH 排障指南](microduck-studio-ssh-troubleshooting.md)。
