# 案例二：把它改成 OpenVPN 服务端，以及一个反直觉的结论

盒子恢复命令行之后，顺手把原本的 `vc_Client`（客户端实例）停掉，改成 `vc_Server`，用来做多地点内网互通。

## 配置要点

| 项目 | 取值 |
| --- | --- |
| 监听 | UDP 1194 |
| 隧道网段 | `tun0` = `10.8.0.1/24` |
| 加密 | AES-128-GCM + SHA256 |
| 附加认证 | `tls-auth ta.key 1` |
| 防火墙 | 放行 WAN 侧 UDP 1194 |

操作顺序：

1. LuCI → VPN → OpenVPN，先停用旧的 `vc_Client` 实例（同时开着两个会抢同一个 tun 设备）
2. 新建服务端实例，生成/沿用 CA 与服务器证书，勾选 `tls-auth`
3. 生成客户端证书，导出 `.ovpn` 与 `ta.key`
4. 防火墙 → 通信规则，新增：WAN 入站、UDP、目标端口 1194、接受

## 踩过的坑

- **easy-rsa 在老 OpenSSL 上很慢**：默认生成 2048 位 DH 参数，D2550 这种弱 CPU 上要等很久。改用 EECDH（`dh none`，指定 `ecdh-curve prime256v1`）可以跳过这段等待。
- **旧固件的 opkg 源可能已经失效**：SNAPSHOT 源不可用时换成对应版本的 19.07.10 源，否则 `opkg install` 全报 404。
- **客户端和盒子在同一局域网时会有 hairpin 问题**：外层 UDP 被引到内网网卡绕回，服务端收不到包，表现为卡在 `UDPv4 link remote` 不动。解决办法是让外层流量走主路由出口。
- **客户端配置目录只有一个**：OpenVPN GUI 只认 `C:\Program Files\OpenVPN\config`，在用户目录再放一份同名 `.ovpn` 会报"同名配置文件已存在"。

## 反直觉的结论：这条隧道不是用来"上外网"的

连上以后，服务端下发的控制消息是这样的（已脱敏）：

```
PUSH: Received control message: 'PUSH_REPLY,route 192.0.2.0 255.255.255.0,
route-gateway 10.8.0.1,topology subnet,ping 10,ping-restart 120,
ifconfig 10.8.0.2 255.255.255.0,peer-id 0,cipher AES-256-GCM'
```

注意里面**没有 `redirect-gateway def1`，也没有 `dhcp-option DNS`**。也就是说：

- 隧道只把盒子内网那一个网段（`192.0.2.0/24` 这一段）拉给客户端
- 客户端其余流量仍然走本地宽带，压根不进隧道

所以"连上 VPN 却打不开 Google / GitHub 就掉线"根本不是配置坏了，而是**它本来就不负责出外网**。而且就算手动加上全局路由也没用：盒子那条静态宽带的出口仍然是国内运营商（实测 AS56042 中国移动），被阻断的域名在 TLS 阶段照样被重置，只多了一层 MTU 掉线的风险。

**结论：要访问被阻断的站点，需要境外出口；家宽 VPN 解决的是"回内网"，不是"翻墙"。**这两件事一开始就该分开设计，否则会一直在错误的方向上调参数。
