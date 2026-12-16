# Routekit（已归档）

规则更新已经迁出本仓库。这里保留历史源码、署名和恢复基线，旧文件不再更新。正式下载地址不变。

## 手机使用

在 Shadowrocket 的配置页面添加以下远程配置，下载后选择使用：

```text
https://rules.577748.xyz/sr_top500_banlist_ad.conf
```

保留手机已有代理节点，开启已登录的 Tailscale；若当前版本有“使用 Tailscale 子网”，需启用。重新连接 VPN，再用 Termius 连接 operator 的 `10.10.10.30:22` 或 J1900 后方已有授权的设备。

使用旧链接的手机请把远程地址改成上面的 HTTPS 地址，点更新并确认下载成功。客户端可以开启自动更新。

分流规则不扩大 tailnet 或网关防火墙权限。当前手机的 J1900 侧授权为 `192.168.1.81:22`；子网内其他访问仍需对应服务的准入。不要将存储地址 `10.10.20.30` 用作手机 SSH 目标。

## 来源与许可

原规则作者为 Moshel、h2y、Johnshall 及上游贡献者；本仓库修改者为 wasting2806。保留上游署名和 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) 许可；本仓库的定制内容采用相同许可，详见 LICENSE。补充域名来自 v2fly/domain-list-community，保留 V2Ray 的 MIT 署名与许可全文，见 [licenses/v2fly-MIT.txt](licenses/v2fly-MIT.txt)；生成配置中也附有该许可。基础配置原有的 AppleNews 远程 RULE-SET 引用保持不变，由该上游维护。
