# vcwan-recovery

一台旧 OpenWrt x86 盒子（VCWAN D2550）的抢救记录，以及把它改造成 OpenVPN 服务端之后得到的一个反直觉结论。

另外，中途被"GitHub 打不开"卡住的那一段，已经单独成篇：[cn-github-access](https://github.com/ZenByte8883/cn-github-access)——不装 VPN、不改全局路由，把国内网络下的 GitHub 用到能正常 `git push`。

## 为什么值得看

网上讲 OpenWrt 排障的内容，大多假设你还能 SSH 进去。真正让人卡死的场景恰恰相反：**网页后台进得去，命令行一个都连不上**，于是所有"改配置"的手段全部失效。这份记录就是从这个死角里出来的。

- 盒子：VCWAN D2550（x86_64，OpenWrt 18/19 系老固件，Dropbear 0.52 级别）
- 操作端：Windows 11 + OpenSSH / PuTTY
- 症状：LuCI 可以登录（root/root），但 7000 端口 Dropbear 登录被拒，22 端口未监听

> 本仓库所有公网 IP、内网网段、密码、证书都替换成了占位符（`<BOX_LAN_IP>`、`<PUBLIC_IP>`、`<ROOT_PASSWORD>`）。真实备份包里带着 root 密码和私钥，永远不要提交到仓库——见 `.gitignore`。

## 目录

| 文件 | 内容 |
| --- | --- |
| `docs/01-root-shell-false.md` | 主案例：root shell 被改成 `/bin/false`，靠配置备份离线修改恢复 |
| `docs/02-openvpn-server.md` | 把盒子改成 OpenVPN 服务端的过程与踩坑 |
| `docs/03-github-access.md` | 已迁出：[cn-github-access](https://github.com/ZenByte8883/cn-github-access)——国内网络下把 GitHub 用到能 push 的完整方案 |
| `docs/04-serial-zero-bytes.md` | 串口打开成功却收 0 字节：把"没有输出"拆成六个可验证的假设 |

## 按症状找

| 你遇到的现象 | 直接看 |
| --- | --- |
| 网页后台能登进去，SSH 一直 `Permission denied`，改密码没用 | `01` |
| 连上 VPN 却打不开网站，或者一连就掉线 | `02` 最后一节 |
| 浏览器打开 GitHub 一直转圈、`git clone` 卡住 | [cn-github-access](https://github.com/ZenByte8883/cn-github-access) |
| `ssh -T git@github.com` 报 publickey 被拒，但公钥明明加了 | [cn-github-access](https://github.com/ZenByte8883/cn-github-access) 末节 |
| 串口打开不报错，但一个字节都收不到 | `04` |
| 不确定某个操作会不会把设备搞砖 | 每篇末尾的"别踩的坑" |

## 一句话结论

如果你也遇到「LuCI 能进、SSH 全拒、密码怎么改都没用」，先去看系统日志里有没有这一行：

```
User 'root' has invalid shell, rejected
```

有的话，问题不在密码，在 `/etc/passwd` 里 root 的 shell 被设成了 `/bin/false`。Dropbear 认为 shell 非法，直接拒绝登录，而此时 LuCI 的改密码接口只写 `/etc/shadow`，根本管不到 shell——这就是它为什么看起来"怎么都改不好"。

## 免责声明

这些操作会改动设备配置，做之前务必先生成一份完整配置备份，并按 `docs/01-root-shell-false.md` 的顺序操作。恢复的是**配置包**，不是固件；不要把配置备份当固件刷写。
