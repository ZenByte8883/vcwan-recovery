# 案例一：LuCI 能登录，SSH 一直 Permission denied

## 现象

| 端口 | 协议 | 状态 |
| --- | --- | --- |
| 80 | LuCI（HTTP） | 可访问，root/<ROOT_PASSWORD> 可登录 |
| 7000 | Dropbear（SSH） | 端口通，登录被拒 |
| 22 | OpenSSH | 未监听 |

重置密码、换用户、换客户端都一样；`ssh -v` 显示密码认证走到最后一步被服务端拒绝，不是超时也不是密钥问题。

## 关键证据

LuCI → 系统 → 系统日志（认证部分）里能找到这一行：

```
User 'root' has invalid shell, rejected
```

这一行把范围直接缩小了：**不是密码错，是 shell 非法**。查 `/etc/passwd`：

```
root:x:0:0:root:/root:/bin/false
```

问题在最后一段。Dropbear 在认证通过后会检查登录 shell，发现 `/bin/false` 不是合法的登录 shell，于是拒绝会话——客户端看到的就是 `Permission denied (publickey,password)`。

为什么改密码没用：LuCI 的「修改密码」只调用系统改密接口，写的是 `/etc/shadow`；而 LuCI 并不提供用户管理页面，没有地方改 shell 字段。于是密码其实一直是新的，登录却始终失败。

## 恢复步骤

前提：**已经能从 LuCI 进去**，并且能生成配置备份。

1. LuCI → 系统 → 备份/升级 → 生成备份，下载 `backup-*.tar.gz`
2. 在电脑上解压（Linux/macOS 用 `tar -xzf`，Windows 用 7-Zip 或 `tar -xf`）
3. 只改 `etc/passwd`：把 root 那一行末尾的 `/bin/false` 换成 `/bin/ash`，其余字段一个字符都不要动
4. 重新打包，保持 `etc/` 这一层结构：

   ```bash
   tar -czf root-shell-fix.tar.gz etc
   ```

5. LuCI → 系统 → 备份/升级 → 恢复配置，上传 `root-shell-fix.tar.gz`，等它提示恢复完成
6. 重启盒子（或等它自动重启），再用 7000 端口登录

## 验证

```bash
ssh -p 7000 root@<BOX_LAN_IP>
# BusyBox v1.xx.x () built-in shell (ash)
```

## 几个坑

- **不要把配置备份包当固件刷**。在 failsafe（急救）页面里刷配置包会被拒绝，甚至可能让设备进入更麻烦的状态。配置包只能通过「恢复配置」入口。
- 打包时如果多套了一层目录（`backup/etc/passwd` 而不是 `etc/passwd`），恢复会静默失败——解压出来第一层必须是 `etc/`。
- 有的旧固件里 Dropbear 版本很老，只认 `ssh-rsa` 主机算法。用 Paramiko 之类的库连它，需要在客户端补回 `ssh-rsa` 主机密钥算法和 SHA1 签名，否则会报算法协商失败，看起来像"服务器不响应"。
- 恢复后记得把 root 密码换成一个新的，并把这次用的备份包从下载目录里清掉或加密存放。
