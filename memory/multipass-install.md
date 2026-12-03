# 场景：macOS 下载安装 Multipass 与 Ubuntu 镜像

> 执行位置：**宿主机 macOS**（不是实例内）。
> 规范见 [`../CLAUDE.md` §3 / §4](../CLAUDE.md)。

---

## 0. 官方地址

| 用途 | 地址 |
|---|---|
| 官网 | <https://canonical.com/multipass>（`multipass.run` 会 301 到这里） |
| 安装页 | <https://canonical.com/multipass/install> |
| macOS 下载 | <https://canonical.com/multipass/download/macos> → 302 到 GitHub Releases |
| 官方云镜像 | `https://cloud-images.ubuntu.com/releases/<代号>/release/` |
| USTC 云镜像 | `https://mirrors.ustc.edu.cn/ubuntu-cloud-images/<代号>/current/` |

Ubuntu 代号：`noble` = 24.04 LTS，`resolute` = 26.04 LTS，`jammy` = 22.04 LTS。

---

## 1. ghfast：GitHub 下载加速

国内直连 GitHub Release 实测只有 **30–40 KB/s**；`ghfast.top` 实测 **1.5–8 MB/s**。

用法：在**完整 GitHub URL** 前面拼 `https://ghfast.top/`。

```bash
# 原地址
https://github.com/canonical/multipass/releases/download/v1.17.2/multipass-1.17.2+mac-Darwin.pkg

# 加速地址
https://ghfast.top/https://github.com/canonical/multipass/releases/download/v1.17.2/multipass-1.17.2+mac-Darwin.pkg
```

**铁律：加速只负责传输，信任靠校验。** 下载完必须比对官方 sha256，不一致就删掉重下。

> `ghfast.top` 是第三方代理。只用它下载官方 URL 对应的文件，不把任何凭据/私有内容发过去。

---

## 2. 下载并安装 Multipass

### 2.1 确认最新版本和官方 sha256

```bash
# 从官网跳转链看当前版本（取 location 里的 vX.Y.Z）
curl -sIL https://canonical.com/multipass/download/macos | grep -i '^location:'

# 从 GitHub API 拿官方 sha256（digest 字段）
curl -fsSL https://api.github.com/repos/canonical/multipass/releases/latest \
  | jq -r '.assets[] | select(.name|endswith("mac-Darwin.pkg")) | "\(.name)\n\(.size)\n\(.digest)"'
```

如果 GitHub API 不可用，可以用本机 Homebrew 的 cask 元数据（走 USTC 镜像，版本可能略滞后）：

```bash
brew info --json=v2 --cask multipass \
  | jq -r '.casks[0] | "version=\(.version)\nsha256=\(.sha256)\nurl=\(.url)"'
```

### 2.2 用 ghfast 下载并校验

```bash
mkdir -p ~/Downloads/multipass
cd ~/Downloads/multipass

curl -L --fail -o multipass.pkg \
  "https://ghfast.top/https://github.com/canonical/multipass/releases/download/v<VERSION>/multipass-<VERSION>+mac-Darwin.pkg"

# ① 大小
ls -lh multipass.pkg
# ② sha256 —— 必须和官方值完全一致
shasum -a 256 multipass.pkg
# ③ Apple 签名 / 公证
pkgutil --check-signature multipass.pkg
```

签名应显示 `Developer ID Installer: Canonical Group Limited`，且
`Notarization: trusted by the Apple notary service`。

### 2.3 安装（注意 TCC 限制）

`multipassd` 以 root 运行，macOS 隐私保护（TCC）不允许它读 `~/Downloads`。

- **双击 pkg 用图形安装器**：通常没问题
- **命令行安装**：先把包复制到 `/var/tmp` 再装，否则 `installer` 会报
  `the package path specified was invalid`

```bash
cp multipass.pkg /var/tmp/multipass.pkg
chmod 644 /var/tmp/multipass.pkg

sudo installer -pkg /var/tmp/multipass.pkg -target /
# 或弹管理员密码窗口：
# osascript -e 'do shell script "installer -pkg /var/tmp/multipass.pkg -target /" with administrator privileges'

rm -f /var/tmp/multipass.pkg
```

### 2.4 验证

```bash
multipass version          # 期望 multipass / multipassd 版本一致
multipass list             # 期望能列实例（没有则 No instances found.）
pgrep -fl multipassd       # 期望进程存在
```

---

## 3. 下载 Ubuntu 云镜像并建实例

### 3.1 选源

| 源 | 实测速度 | 说明 |
|---|---|---|
| 官方 `cloud-images.ubuntu.com` | ~420 KB/s | 慢 |
| USTC `mirrors.ustc.edu.cn` | **4–8 MB/s** | 与官方 sha256 一致 |

**USTC 路径命名和官方不同**：

```
官方：https://cloud-images.ubuntu.com/releases/noble/release/ubuntu-24.04-server-cloudimg-arm64.img
USTC：https://mirrors.ustc.edu.cn/ubuntu-cloud-images/noble/current/noble-server-cloudimg-arm64.img
```

### 3.2 下载并校验

```bash
mkdir -p ~/Downloads/multipass-images
cd ~/Downloads/multipass-images

curl -L --fail -C - -o noble-server-cloudimg-arm64.img \
  "https://mirrors.ustc.edu.cn/ubuntu-cloud-images/noble/current/noble-server-cloudimg-arm64.img"

# 官方校验值
curl -fsSL https://cloud-images.ubuntu.com/releases/noble/release/SHA256SUMS \
  | grep 'arm64\.img$'
# 本地校验值 —— 两者必须一致
shasum -a 256 noble-server-cloudimg-arm64.img
```

### 3.3 建实例（镜像必须放 `/var/tmp`）

同样是 TCC 问题：`multipassd` 读不了 `~/Downloads`，直接
`multipass launch ... file:///Users/...` 会报
`filesystem error: in copy_file: Operation not permitted`。

```bash
mkdir -p /var/tmp/multipass-images
cp noble-server-cloudimg-arm64.img /var/tmp/multipass-images/
chmod 644 /var/tmp/multipass-images/noble-server-cloudimg-arm64.img

multipass launch --name ubuntu-01 --cpus 2 --memory 4G --disk 20G \
  "file:///var/tmp/multipass-images/noble-server-cloudimg-arm64.img"

# 验证
multipass list
multipass info ubuntu-01
```

创建后 `/var/tmp` 的镜像副本可以删掉；`~/Downloads` 的保留作缓存。

### 3.4 下一步：写公钥

自定义云镜像**没有默认密码**，只接受公钥登录。公钥引导方式见
[`ssh-connect.md`](ssh-connect.md) §2 和 `CLAUDE.md` §3.2 的"引导例外"。

---

## 4. 常见问题

| 现象 | 原因 | 处理 |
|---|---|---|
| `installer: package path ... invalid` | 安装器上下文读不了 `~/Downloads` | 复制到 `/var/tmp` 再装 |
| `launch failed: ... Operation not permitted` | `multipassd` 被 TCC 挡住 | 镜像复制到 `/var/tmp` 再用 `file://` |
| `multipass find` 报 `Error opening ...index.json` | 守护进程拉索引超时 10s，回落缓存 | 重试即可；不影响已有镜像列表 |
| `brew install --cask multipass` 很慢 | cask 的下载 URL 写死 GitHub | 用本文 pkg + ghfast 流程 |
| USTC 镜像 404 | 路径/文件名与官方不同 | 用 `.../<代号>/current/noble-server-cloudimg-arm64.img` |

---

## 5. 2026-12-03 实测量值（供比对）

| 项 | 值 |
|---|---|
| Multipass | `1.17.2+mac` |
| pkg 大小 | `162675728` bytes |
| pkg sha256 | `87bea28b67857eda23d61a5c5133dfd08da6bd082002d44585aa02bbb46dff0a` |
| Ubuntu 24.04 arm64 镜像大小 | `616522752` bytes |
| Ubuntu 24.04 arm64 镜像 sha256 | `50e24e1fb79e89116e939d90aa7738f7af48c442fa1bc2510131e0b39c50348e` |
| 实测网段 | `192.168.252.0/24`，实例从 `.2` 起 |

> 版本会变，以上数值只用于核对下载是否完整，不要当成固定版本。
