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

## 一个必须记住的判断

**"连上 VPN 就能上 GitHub"是错的**，除非那台 VPN 的出口在境外。判断出口很简单：

```bash
curl https://ipinfo.io/<出口IP>/json
```

看到 `"org": "AS... China Mobile"` 这种，就说明还在国内链路上，被阻断的域名照样打不开。别在 MTU、压缩、路由这些参数上浪费时间。
