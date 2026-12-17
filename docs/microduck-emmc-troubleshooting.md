# Microduck ZERO 3W 安装排障指南

适用于用 Windows 和 RKDevTool 为带板载 eMMC 的 Radxa ZERO 3W 安装 Microduck Replica。这份指南来自 `microduck-replica-20261104` 镜像的排障记录。工具界面和 Studio 接口可能随版本变化。

## 先确定卡在哪一步

| 现象 | 先看哪里 |
| --- | --- |
| RKDevTool 看不到 Maskrom 设备 | 驱动、板上 OTG 接口、USB 数据线和进入 Maskrom 的步骤 |
| 能识别 eMMC，但镜像写不进去 | 日志里的目标存储、首条写入错误和已写入字节数 |
| Studio 首页能返回 HTML，浏览器却一直加载 | 浏览器代理、前端资源与 API 请求 |
| SSH 设置页提示“连不上鸭子” | 网页里的 SSH 状态请求、TCP 22、实际登录，分别验证 |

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

存储目标正确后，如果连设备测试也反复失败，可以先更换一根已知可传数据的短线，直连电脑 USB 口，再检查板端 OTG 接口和连接是否稳定。每次只改一个条件，保留日志里的首条错误。该案例没有确认最终故障点，也没有验证切换到 v2.86 能解决问题。

## 3. Studio 地址可达，但网页一直加载

用板载热点时，在连接该热点的设备上尝试 `http://10.42.0.1:8000/`。板子已加入局域网时，在同一网络上使用它当前的局域网 IP。以下命令中的地址是示例，请换成实际值。

```powershell
$boardIp = "192.0.2.10"
curl.exe --noproxy "*" --connect-timeout 5 --max-time 10 -i "http://${boardIp}:8000/"
```

如果这条命令拿到了首页 HTML，先用浏览器开发者工具的 **Network** 面板找第一个失败或长期等待的请求。脚本未加载时，记下请求路径和状态码。若仅 SSH 设置页异常，点击“刷新 SSH 状态”，查看 `/api/ssh` 的响应与耗时。案例镜像中的该状态请求超时为 15 秒，异常时会显示“连不上鸭子，检查网络后重试”。直接请求首页成功后，可以暂缓重刷，继续定位这些具体请求。

## 4. 分别验证 SSH 和启动介质

在 Windows PowerShell 中使用同一个 `$boardIp`。将 `radxa` 换成镜像实际配置的用户。

```powershell
Test-NetConnection $boardIp -Port 22
ssh "radxa@${boardIp}"
```

记录端口是否可达，以及是否真正登录成功。进入主板 Linux 后，核对根文件系统所在磁盘。

```sh
findmnt -no SOURCE /
lsblk -o NAME,SIZE,TYPE,MOUNTPOINTS
```

如果根分区属于 `mmcblkN`，把 `N` 换成对应磁盘编号，再读取 `/sys/block/mmcblkN/device/type`。对这种板载存储，`MMC` 对应 eMMC，`SD` 对应 SD 卡。案例中已观察到 Studio 首页响应，最终的 eMMC 启动与 SSH 登录仍缺少验证结果。

## 提交问题时附上

- 板卡型号和 eMMC 容量、镜像文件名及校验结果、RKDevTool 与 Loader 版本。
- 出现错误的步骤和前后几行日志，注明目标介质和写入字节数。
- 网页卡住时的请求路径、状态码、耗时，以及端口测试结果。贴日志前去掉个人路径、局域网地址、密码和令牌。
