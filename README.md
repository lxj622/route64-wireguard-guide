# Route64 免费 IPv6 WireGuard 隧道：小白避坑版教程

> 本教程基于 [小何爱分享的原文](https://blog.imxiaohe.com/2026/12/wireguard-14-ip.html)，补充了实际部署中遇到的问题和解决办法。所有配置都经过实测。
> 仅供网络学习和 IPv6 实验使用，请遵守你所在地区的法律法规，以及 Route64 的公平使用政策。

## 这是什么

[Route64](https://route64.org)（AS212895）是德国的一个非营利网络项目。免费账号可以创建 **1 条** IPv6 Tunnelbroker 隧道，有以下特点：

- 使用 WireGuard 连接，Windows、macOS、iOS、Android 都能用
- 每条隧道分配一个独立的 `/64` IPv6 地址段，可以自己换 IP
- 带宽上限 200M，遵循公平使用政策

**注意：它只提供 IPv6。** 只支持 IPv4 的网站，要靠下面介绍的 DNS64/NAT64 才能访问。

## 一、注册并创建隧道

1. 打开 https://manager.route64.org/account/signup/ 注册。
2. 去邮箱点验证链接。没收到的话，看看垃圾箱。
3. 进入 **Tunnels → + Add Tunnel**，选择 **IPv6 Tunnelbroker**。注意不要选默认高亮的 BGP Tunnel。
4. **选节点**：
   - ⚠️ **东京（r1-tyo-jp）现在只对赞助者开放（★ Supporter only），免费账号选不了。**
   - 亚洲用户推荐 **新加坡 r2-sin-sg**；美国推荐西海岸的 **弗里蒙特 r1-frm-us**。
   - 标着 `Limit reached` 的节点表示已经满额。
5. 隧道类型选 **Wireguard**，MTU 保持 1420，密钥选 **Generate for me**，然后点 **Create IPv6 Tunnelbroker**。
6. 等待大约 30 秒，状态从 `PENDING` 变成 `ACTIVE` 后，进入隧道详情页，在 **Raw Config** 标签下复制配置。

## 二、修改配置（关键步骤）

原始配置有三个问题：

| 问题 | 现象 | 解决 |
| --- | --- | --- |
| 末尾带一行 `ping 2a11:...` | Windows 导入时报错“配置项必须要有一个等于号” | 删掉这一行（连同它上面的注释） |
| 没有设置 DNS | 能连上，但 Google 打不开 | 加上 DNS64 |
| MTU 1420 偏大 | HTTPS 握手偶尔卡住 | 改为 `MTU = 1280` |

改好后的模板如下。尖括号里的内容换成你自己的，**私钥千万别发给别人**：

```ini
[Interface]
PrivateKey = <你的私钥>
Address = <你的前缀>::2/64
DNS = 2001:67c:2960::64, 2001:67c:2960::6464
MTU = 1280

[Peer]
PublicKey = <服务器公钥>
AllowedIPs = ::/1, 8000::/1
Endpoint = <服务器IP>:<端口>
PersistentKeepalive = 15
```

如果这组 DNS64 用不了，可以换备用的：`DNS = 2001:67c:2b0::4, 2001:67c:2b0::6`

**实测结果**（新加坡和弗里蒙特两个节点）：Google、YouTube、X、GitHub、ChatGPT 都能正常打开。

## 三、导入使用

- **电脑**：安装 WireGuard 官方客户端，点“从文件导入隧道”，然后连接。连接前先关掉其他代理软件的 TUN 模式和系统代理。
- **手机**：在 WireGuard App 里扫描隧道详情页的二维码。注意扫码导入的是原始配置，需要手动加上 DNS 和 MTU 两行。

## 四、换 IP

把 `Address` 末尾的 `::2` 改成 `::3`、`::99`、`::1a2b` 之类的任意值，保留 `/64`，然后重新连接，出口就是一个新的 IPv6 地址。

## 五、为什么 IP 检测网站给的分数很低？

很多 IP 检测网站只检测 **IPv4**。你在检测页看到的，其实是 DNS64 背后的**公共 NAT64 网关**（比如德国的 `nat64.level66.services`）。这个网关成千上万人在用，分数自然低。

- 你自己的 IPv6 地址是独立的。Google、YouTube 这类支持 IPv6 的网站看到的是它。
- 我们还试过在隧道上叠加 Cloudflare WARP 来换 IPv4 出口：能连通，但检测站把 WARP 当成“公共代理”，分数反而更低（30 分）。
- 结论：**免费线路的 IPv4 出口都是共享的，分数不会高。** 对 IP 质量要求高的用途（比如做 TikTok 账号），需要付费买独享的静态住宅 IP。

## 六、常见问题

- **导入报错**：检查末尾的 `ping` 行有没有删掉。
- **能连上但网页打不开**：确认 DNS 和 MTU 两行都加了；在 CMD 里执行 `ipconfig /flushdns` 清理 DNS 缓存；换备用的 DNS64。
- **想换国家**：免费账号只能有 1 条隧道，需要先删掉旧隧道再新建。

## 请爱惜公益资源

Route64 靠社区赞助运营。请不要批量注册账号，也不要长时间满速下载。觉得好用的话，可以去官网成为 Supporter 支持他们。
