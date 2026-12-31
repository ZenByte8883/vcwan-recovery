# 附：这台机器上实测的 GitHub 可用通路

记录于 2026-12-31，山西移动家宽（出口 IP 段为国内移动）。目的：搞清"到底是被墙还是配置错"，避免继续在 VPN 参数上瞎调。

## 实测结果

| 目标 | DNS | TCP 443 | TLS 握手 | 结论 |
| --- | --- | --- | --- | --- |
| `github.com` | 正常 | 通 | **0.00s 失败，连续 3 次** | 被阻断（SNI 层） |
| `raw.githubusercontent.com` | 正常 | 通 | 失败 | 被阻断 |
| `gist.github.com` | 正常 | 通 | 失败 | 被阻断 |
| `api.github.com` | 正常 | 通 | **200 正常** | 未被阻断 |
| `codeload.github.com` | 正常 | 通 | **301 正常** | 未阻断 |
| `objects.githubusercontent.com` | 正常 | 通 | 正常 | 未阻断 |
| `google.com` | 正常 | 不通 | — | 不通 |

判读方法：`curl -o NUL -w "%{time_connect} %{time_appconnect}"`。TCP 能连、TLS 秒失败 = TLS 层被重置，不是 DNS 污染，也不是网络慢。这时候改 hosts、换 DNS 都没用。

## 结论先行

**GitHub 的网页和 `git clone`（HTTPS）走 `github.com`，被阻断；但它留了另一条完全没被动过的通道：SSH over 443。**

## 三条今天就能用的路

### 1. SSH over 443（最稳，只影响 git 操作）

`ssh.github.com:443` 在同样的网络下能完整走完 SSH 协议。在 `~/.ssh/config` 里加：

```
Host github.com
  HostName ssh.github.com
  Port 443
  User git
  IdentityFile ~/.ssh/github_key
  IdentitiesOnly yes
```

之后 `git clone git@github.com:user/repo.git`、`git push` 全部照常。公钥挂到 GitHub 的 Settings → SSH and GPG keys 即可。

验证：`ssh -T git@github.com` 返回 `Hi <username>! You've successfully authenticated` 就通了。在此之前返回 `Permission denied (publickey)` 属于正常——通道已经通了，只是这把钥匙还没登记。

### 2. 国内反代（只读、下载用）

`gh-proxy.com`、`ghproxy.net` 这类前缀可以直接拼在 GitHub 原始地址前面，用于下载 release、raw 文件：

```bash
# 拉公开仓库
git ls-remote https://gh-proxy.com/https://github.com/octocat/Hello-World.git
# 下载 raw 文件
curl -O https://gh-proxy.com/https://raw.githubusercontent.com/user/repo/main/file.txt
```

注意：**这条只能读，不能 push**。所以它补不了上传那一步。

### 3. 本地反代加速器（网页要能用才需要）

Watt Toolkit（原 Steam++）在本机起一个 443 反代、改 hosts 把域名指到 127.0.0.1，并往系统根证书区装一张自签 CA。之后浏览器和 git 都能正常访问。

几个必须知道的点：

- **必须常开**：它靠改 hosts 生效，一关就回到被阻断的状态
- git 用 HTTPS 时会因为自己带 CA 包而不认这张自签证书，需要单独指一下：
  ```
  git config --global http.https://github.com/.sslCAInfo "<导出的证书路径>"
  ```
  只对 github.com 生效，不影响 gitee 等其它站点
- 它监听 `0.0.0.0:443`，同局域网设备理论上也能借这台机器出去，公共 WiFi 下要留意

## 完整落地：从零到 `git push` 能通

上面三条是"有哪几条路"，这一节是**照着做就能通**的顺序。全程不装 VPN、不改全局路由，出口仍然是本地宽带。

### 第 1 步：20 秒判定，先分清是"被阻断"还是"自己配错"

```powershell
curl.exe -o NUL -s -w "%{http_code} connect=%{time_connect}s tls=%{time_appconnect}s`n" https://github.com
```

- `tls=0.000000s` 且 `http_code=000` → TLS 层被重置，是阻断，往下走
- `connect` 也超时 → 本地网络/代理的问题，先查这个
- 返回 `200` → 你本来就能通，什么都不用做

### 第 2 步：拿便携版，不要装安装包

官方安装程序在部分机器上点了没反应（自绘界面、UAC 不弹）。直接下便携版 7z，解压即用：

```powershell
# 用国内可达的反代下载，比直连稳
curl.exe -L -o "$env:USERPROFILE\Downloads\Steam++_portable.7z" `
  "https://gh-proxy.com/https://github.com/BeyondDimension/SteamTools/releases/download/3.4.0/Steam++_v3.4.0_win_x64_aot.7z"

# 系统自带的 tar 就能解 7z，不用另装
New-Item -ItemType Directory -Force "$env:USERPROFILE\WattToolkitApp" | Out-Null
tar.exe -xf "$env:USERPROFILE\Downloads\Steam++_portable.7z" -C "$env:USERPROFILE\WattToolkitApp"
```

### 第 3 步：开加速

运行 `%USERPROFILE%\WattToolkitApp\Steam++.exe` → 左侧「网络加速」→ 勾上 **GitHub** → 点「一键加速」→ UAC 点「是」。

### 第 4 步：验证它真的生效了（三项都要看到）

```powershell
# ① hosts 里出现 # Steam++ Start 段
Select-String -Path "$env:windir\System32\drivers\etc\hosts" -Pattern "Steam\+\+ Start"

# ② 有进程在监听 443
Get-NetTCPConnection -LocalPort 443 -State Listen | Select-Object LocalAddress, OwningProcess

# ③ 浏览器和 git 走同一条链，用 curl 验
curl.exe -s -o NUL -w "%{http_code}`n" https://github.com
```

`200` 到手，说明网页这条路通了。

### 第 5 步：让 git 相信这张自签证书

git 自带一套 CA，不认加速器装进系统的那张，会报 `SSL certificate problem: unable to get local issuer certificate`。把证书导出来单独指给 github.com：

```powershell
$cert = Get-ChildItem Cert:\LocalMachine\Root | Where-Object { $_.Subject -like "*SteamTools*" }
Export-Certificate -Cert $cert -FilePath "$env:USERPROFILE\WattToolkitApp\steamtools-ca.cer" | Out-Null
git config --global http.https://github.com/.sslCAInfo "$env:USERPROFILE\WattToolkitApp\steamtools-ca.cer"
```

只对 `github.com` 生效，访问 gitee、公司内网仓库不受影响。

### 第 6 步：配一次凭据，以后静默推送

```powershell
git config --global credential.helper manager
git push -u origin main
```

第一次会弹 `Connect to GitHub` 窗口 → 选浏览器登录 → 授权。之后凭据存在 Windows 凭据管理器里，再 push 不会问任何东西。

> 开了 2FA 也不影响这一步：网页登录要验证码，`git push` 用的是已存的 OAuth token，两条路互不相干。

### 第 7 步：验收

```powershell
git ls-remote origin          # 能列出 refs/heads/main 就算成功
curl.exe -s -o NUL -w "%{http_code}`n" https://raw.githubusercontent.com/<user>/<repo>/main/README.md
```

### 这套方案的边界

- **只覆盖 GitHub 相关域名**，不是全局代理，也不会让你的出口变成境外。所以它解决"打不开 GitHub"，不解决"想访问境外其他站点"。
- **加速器一关就失效**：它靠改 hosts 生效，退出即回到被阻断状态。建议设成开机自启，或者至少在 push 前确认它开着。
- **公共 WiFi 下不要开**：它监听 `0.0.0.0:443`，同网段设备理论上能借这台机器出去。
- **升级/重装后要重来一遍**：hosts 段、根证书、git 的 sslCAInfo 三样都可能被清掉。

## 一个必须记住的判断

**"连上 VPN 就能上 GitHub"是错的**，除非那台 VPN 的出口在境外。判断出口很简单：

```bash
curl https://ipinfo.io/<出口IP>/json
```

看到 `"org": "AS... China Mobile"` 这种，就说明还在国内链路上，被阻断的域名照样打不开。别在 MTU、压缩、路由这些参数上浪费时间。

## 补充：SSH 认证卡在"服务器认了钥匙、客户端不发包"

公钥挂好之后，`ssh -T git@github.com` 依然返回 `Permission denied (publickey)`。看起来像"公钥没生效"，其实不是。`ssh -vvv` 的日志里这两行说明了真相：

```
debug1: Offering public key: ... ED25519 SHA256:hULm5RX...
debug1: Server accepts key: ... ED25519 SHA256:hULm5RX...
debug2: we did not send a packet, disable method
```

`Server accepts key` 是服务端明确表示"这把公钥我在账号里找到了"，也就是说 **GitHub 那边没问题**。紧接着客户端没有发出签名包，直接放弃认证——问题在客户端。

细节上，握手阶段客户端选用了 `publickey-hostbound-v00@openssh.com` 这一带主机绑定的签名变体，签名之后没能完成后续流程。Windows 自带的 OpenSSH（这里是 9.5p2）在这一步有兼容问题。

这种情形下不要去改 GitHub 的公钥、也不要反复重置密码，改的是客户端或换一条认证通路：

```powershell
# 开一个能看到发生在哪一步的日志，重点看最后一行的位置
ssh -vvv -T git@github.com
```

判断口径：

- 停在 `Connection timed out` / `Connection refused` → 网络或端口问题
- 停在 `Server accepts key` 之后没有下文 → 客户端签名问题（本文这一种）
- 停在 `Offering public key` 之后被拒、没有 `Server accepts key` → 公钥确实没挂上或挂错了账号

**绕过办法：改用 HTTPS + Git Credential Manager。**在 Windows 上它随 Git for Windows 一起装上，第一次 push 会弹一个 `Connect to GitHub` 窗口，选浏览器登录走一次 OAuth，之后凭据存在 Windows 凭据管理器里，后续 push 不再询问，也不用再碰 SSH。

```bash
git remote set-url origin https://github.com/<user>/<repo>.git
git config credential.helper manager
git push -u origin main
```

两点补充：

- **开了 2FA 不影响 push**。网页登录要验证码，`git push` 走的是已存的 OAuth token，两条路互不相干。
- 如果确实需要 SSH（比如在服务器上拉私有仓库），换一个 OpenSSH 版本（Git 自带的或更新的官方构建）通常就能绕开这个签名环节，不必重装系统组件。
