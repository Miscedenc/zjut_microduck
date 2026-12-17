# Microduck Studio 与 SSH 排障指南

适用于烧录完成后排查 Studio 网页加载、SSH 登录和启动介质。镜像写入问题见 [ZERO 3W 安装排障指南](microduck-emmc-troubleshooting.md)。

## 1. Studio 地址可达，但网页一直加载

用板载热点时，在连接该热点的设备上尝试 `http://10.42.0.1:8000/`。板子已加入局域网时，在同一网络上使用它当前的局域网 IP。以下命令中的地址是示例，请换成实际值。

```powershell
$boardIp = "192.0.2.10"
curl.exe --noproxy "*" --connect-timeout 5 --max-time 10 -i "http://${boardIp}:8000/"
```

如果这条命令拿到了首页 HTML，先用浏览器开发者工具的 **Network** 面板找第一个失败或长期等待的请求。脚本未加载时，记下请求路径和状态码。若仅 SSH 设置页异常，点击“刷新 SSH 状态”，查看 `/api/ssh` 的响应与耗时。案例镜像中的该状态请求超时为 15 秒，异常时会显示“连不上鸭子，检查网络后重试”。直接请求首页成功后，可以暂缓重刷，继续定位这些具体请求。

## 2. 分别验证 SSH 和启动介质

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

- 首个失败或长时间等待的请求，注明路径、状态码和耗时。
- 22 端口的测试结果、SSH 登录提示及启动介质的核对结果。分享日志前去掉个人路径、实际局域网地址、密码和令牌。
