# Ubuntu 自动化运维控制中心

本目录是 **Claude Code 的运维大脑**：所有 Ubuntu 的安装、连接、软件部署、服务运维动作，
都由 Claude Code 在终端里执行，结果回写到 `inventory/` 台账，经验沉淀到 `memory/`。

> **铁律**：本目录只登记 **Ubuntu 实例**。宿主机、其它机器一律不写入台账。

---

## 0. 目录地图

```
Learn/ubuntu/
├── CLAUDE.md              ← 本文件：规则 + 规范 + 命令速查（每次会话自动加载）
├── README.md              ← 人类入口
├── inventory/
│   ├── machines.yaml      ← 单一事实源（机器可读，脚本消费）
│   └── hosts/<id>.md      ← 每个 Ubuntu 实例一份人读台账
├── memory/                ← 常用场景剧本 + Linux 命令速查
│   ├── MEMORY.md
│   └── *.md
├── scripts/               ← 后期自动化脚本（当前仅有接口契约，见 scripts/README.md）
└── docs/PLAN.md           ← 设计 + 后期上线路线图
```

---

## 1. 角色与工作方式（铁律）

1. **一切操作由 Claude Code 通过终端命令执行**，不假设用户在终端手动敲命令。
2. **先读台账再动手**：任何操作前先读 `inventory/machines.yaml` 和对应 `inventory/hosts/*.md`，
   知道"现在是什么状态"，再决定"改成什么状态"。
3. **一次只改一件事，改完立刻验证**。验证 = 有明确成功判据的命令（`systemctl is-active`、
   `curl -fsS http://127.0.0.1:PORT/healthz`、版本号），不是"看着像好了"。
4. **回写台账前先问**：有新事实（装了什么、部署了什么、端口变了）时，
   先列一句"准备记：……"，用户同意后再更新 `inventory/machines.yaml` + `inventory/hosts/<id>.md`。
   重复的、现场能查到的一律不记（详见 §11.4）。
5. **台账只记结果，不记流水**。不写"谁在什么时候敲了哪条命令"的变更日志，
   只写"现在这台机器是什么配置、装了什么、跑着什么"。
6. **危险动作和关键配置先确认**：删数据、删用户、动防火墙、改 SSH 认证、改端口、
   改 `/etc/fstab` / systemd unit / apt 源 / 主机名、清磁盘、`rm -rf` 任意路径 ——
   一律先说清"改什么、影响谁、怎么回滚"，等用户确认再执行。
7. **失败不静默**：命令失败就把错误原文带出来，不要重试掩盖、不要"应该没问题了"。
8. **远端无状态，不依赖"上次的位置"**：每条远程命令都必须**显式**给出目标目录、目标服务名，
   不假设 shell 还停在某个目录、不假设上一条命令留下的环境还在。详见 §3.4。
9. **装软件前先问**：`apt install` / `snap install` / 上游脚本之前，先报
   包名 + 来源 + 用途 + 是否服务，用户同意再装。只查版本（`apt-cache policy`）不用问。详见 §6.0。

---

## 2. 宿主机档案（M5 控制中心）

> 实测于 2026-12-02。变更后需同步更新本节 + `inventory/machines.yaml`。

| 项 | 值 |
|---|---|
| 设备 | MacBook Air（Apple M5，arm64） |
| 内存 | 16 GB |
| 磁盘 | 512 GB（容器 460 GiB；数据卷已用 84 GiB / 剩余 354 GiB） |
| 系统 | macOS 26.3（Build 25D2125） |
| 主机名 | `zhuangrong3000s-MacBook-Air.local` |
| 用户 | `zhuangrong3000` |
| Git 身份 | `aman2025 <2247362934@qq.com>` |
| 包管理 | Homebrew `/opt/homebrew`（17 formula：aria2 c-ares ca-certificates fzf gettext libssh2 libunistring macmon mpdecimal nvm openssl@3 pcre2 python@3.13 readline sqlite xz + nginx） |
| 运行时 | Python 3.13.13 · Node v22.22.0（nvm 管理）· jq 1.7.1 · Vim 9.1 · Make 3.81 · Git 2.50.1 |

**网络接口**

| 接口 | 地址 | 介质 | 用途 |
|---|---|---|---|
| `en0` | 192.168.49.25/24 | Wi-Fi | 默认上网（网关 192.168.49.192） |
| `en6` | 192.168.2.8/24 | 有线 1000baseT | 局域网/高速链路 |

**SSH 现状**

- 密钥：`~/.ssh/id_ed25519`（ED25519，注释 `2247367564@qq.com`）—— **这是唯一一把，勿删**
- `~/.ssh/config`：已创建，含 `Host ubuntu-01`（HostName `192.168.252.2`）
- `known_hosts`：`github.com` + `192.168.252.2`（ubuntu-01）

**宿主软件现状**

- **已装**：`multipass` 1.17.2（官方 pkg，2026-12-03）
- 未装但常用：`wget` `tree` `htop` `go` `rustc` `cmake` `docker`

---

## 3. Ubuntu 实例方案（Multipass）

### 3.1 拓扑

```
┌─────────────────────────────────────────────────────────────┐
│ 宿主机：M5 MacBook Air (macOS 26.3)  ← Claude Code 在此运行  │
│   192.168.2.8 (en6 有线) / 192.168.49.25 (en0 Wi-Fi)        │
│                                                             │
│   Homebrew → multipass (宿主侧管理)                         │
│        │                                                    │
│        └──▶ ┌────────────┐   ┌────────────┐                │
│             │ ubuntu-01  │   │ ubuntu-02  │  ... 无 GUI     │
│             │ 192.168.252.x│  │ 192.168.252.x│                │
│             └────────────┘   └────────────┘                │
│              ▲ 原生 ssh (ubuntu@IP) —— 运维唯一入口          │
└─────────────────────────────────────────────────────────────┘
```

### 3.2 命令边界（重要）

| 用途 | 允许的命令 |
|---|---|
| **实例生命周期**（创建/查看/启停/删除实例） | `multipass launch` `multipass list` `multipass info` `multipass stop` `multipass start` `multipass delete` |
| **实例内的一切运维动作** | **原生 `ssh` + Ubuntu 原生命令**（`apt` / `systemctl` / `nginx` / `journalctl` …） |

**禁止**用 `multipass ssh` / `multipass exec` 做运维操作 —— 那些是宿主侧管理命令，
不产生可审计的登录记录、不好复用密钥与跳板配置。统一走 `ssh ubuntu@<ip>`。

**例外（引导阶段）**：SSH 公钥尚未写入实例时，允许用 `multipass exec` 做一次性引导，
例如写 `~/.ssh/authorized_keys`、排查实例内部无法通过 SSH 到达的问题。
公钥打通后，**日常运维仍必须走原生 `ssh`**；过程中注明这是"引导例外"。

### 3.3 Multipass 网络

- 实测网段 `192.168.252.0/24`（Multipass 1.17.2 / macOS 26.3），宿主为 `.1`，实例依次分配 `.2` `.3` …
- 实例**默认只能被宿主访问**，局域网其他机器不可直连
- 需要局域网直连时用桥接模式启动：`multipass launch --name <n> --network bridged <image>`
- 实例 IP 用 `multipass list`（看 IP 列）或实例内 `ip -4 addr show` 确认

### 3.4 远端执行模型（一次 ssh = 一个事务）

**为什么要这样**：`ssh host 'cmd'` 每次都是一条全新的远程 shell，命令结束就没了。
所以 Ubuntu 那边**没有"上次在哪"**，也没有残留的环境变量或已激活的 venv。

这意味着：**Ubuntu 是无状态的，Claude Code 是唯一记得上下文的一方。**

不要试图去"保持远端会话"（tmux 之类的方案已否决，见 §12）。正确做法是**一条命令里自己把现场重建出来**。

**短命令：直接单引号，`&&` 串起来**

```bash
ssh ubuntu-01 'cd /opt/apps/myapp/current && npm ci && npm run build'
```

**多步操作：写成脚本整段送过去（推荐，最好读）**

```bash
cat > /tmp/deploy.sh <<'EOS'
set -euo pipefail

# ① 探测：只读，现场取真值
echo "who=$(whoami)@$(hostname) time=$(date -Is)"

# ② 动作：显式 cd 到目标目录
cd /opt/apps/myapp/current
npm ci && npm run build

# ③ 断言：失败就非零退出
sudo systemctl restart myapp
systemctl is-active --quiet myapp
curl -fsS http://127.0.0.1:3000/healthz
EOS

ssh ubuntu-01 'bash -s' < /tmp/deploy.sh
```

三条规矩：

1. **探测 / 动作 / 断言写在同一次 ssh 里**。分开执行就没有"当前状态"了。
2. **`set -euo pipefail` 代替会话上下文**：任何一步失败立刻中止并返回非零码。
3. **目标目录、服务名显式写死**，不靠约定去猜。


---

## 4. 安装 Ubuntu（Multipass，Server 无 GUI）

### 4.1 装 Multipass

```bash
brew install --cask multipass
multipass --version
multipass list
```

> 国内直连 GitHub 很慢，cask 下载 URL 又写死 GitHub；本机 Homebrew 还是 Gitee fork。
> 实测可用方式：官方 pkg + `ghfast.top` 加速 + sha256 校验，完整步骤见
> [`memory/multipass-install.md`](memory/multipass-install.md)。
>
> **当前状态（2026-12-03）**：已装 Multipass `1.17.2+mac`（官方 pkg），无需重复安装。

### 4.2 拉取并启动实例

> **当前状态**：`ubuntu-01` 已创建 —— 24.04.5 LTS / 2C / 4G / 20G / `192.168.252.2`，
> 用自定义云镜像 + `file://` 创建（见 `memory/multipass-install.md` §3.3）。下面是通用流程。

```bash
# 1) 拉镜像（会下载几百 MB，用后台任务跑，别在前台等）
multipass launch --name ubuntu-01 24.04

# 2) 确认状态与 IP
multipass list

# 3) 扩容（按需）：CPU 核数 / 内存 MB / 磁盘 GB
multipass set ubuntu-01 cpus=4
multipass set ubuntu-01 memory=4096
multipass set ubuntu-01 disk=40

# 4) 重启生效
multipass stop ubuntu-01 && multipass start ubuntu-01
```

### 4.3 首次操作（无默认密码）

本体系用自定义云镜像（cloudimg），**没有默认密码，只接受公钥登录**。
公钥写入前无法用原生 `ssh`，这一段只能走 §3.2 的"引导例外"：

```bash
# 引导例外（一次性）：公钥未写入时，用 multipass exec 进入实例
multipass exec ubuntu-01 -- bash -lc 'sudo apt update && sudo apt -y upgrade'
```

> 首次必须先按 §5.2 用 `multipass exec` 写入公钥；公钥打通后，所有运维一律走原生 `ssh`，
> 不再使用 `multipass exec`。

### 4.4 实例内初始化（一次性）

```bash
ssh ubuntu@<IP> 'bash -s' < memory/system-init.md
```

`memory/system-init.md` 含：时区/主机名、`ubuntu` 用户 sudo、`fail2ban`、
`ufw` 防火墙（放行 22）、`htop tree jq` 等基础工具、自动安全更新。

### 4.5 镜像与实例管理速查

```bash
multipass list                      # 所有实例 + 状态 + IP
multipass info ubuntu-01            # 详情（CPU/内存/磁盘/加载）
multipass images                    # 本地已有镜像
multipass find ubuntu               # 可用远程镜像
multipass suspend ubuntu-01         # 挂起
multipass restart ubuntu-01
multipass delete ubuntu-01          # 删实例（需确认）
multipass export ubuntu-01 out.img  # 导出快照
multipass import out.img new-01
```

---

## 5. SSH 连接与凭据管理

### 5.1 当前状态

- 已有密钥 `~/.ssh/id_ed25519`，**复用它，不要为每台机器单独造密钥**
- `~/.ssh/config` 已创建，别名 `ubuntu-01` 可用（`ssh ubuntu-01`）
- `ubuntu-01` 已完成公钥授权（2026-12-03，经 `multipass exec` 引导写入），免密 SSH 可用

### 5.2 首次连接流程（在宿主机执行）

```bash
# 1) 确认密钥指纹
ssh-keygen -lf ~/.ssh/id_ed25519.pub

# 2) 首次把公钥装上去
#    本体系用自定义云镜像（无默认密码），只能走 §3.2"引导例外"，用 multipass exec 写入
multipass exec ubuntu-01 -- bash -c 'mkdir -p ~/.ssh; chmod 700 ~/.ssh; echo "<公钥内容>" >> ~/.ssh/authorized_keys; chmod 600 ~/.ssh/authorized_keys'

# 3) 验证免密
ssh -o BatchMode=yes ubuntu@<IP> 'echo OK; hostname; uptime'

# 4) 写 ~/.ssh/config（幂等追加）
cat >> ~/.ssh/config <<'EOF'

Host ubuntu-01
    HostName 192.168.252.2
    User ubuntu
    Port 22
    IdentityFile ~/.ssh/id_ed25519
    IdentitiesOnly yes
    ServerAliveInterval 60
    ServerAliveCountMax 3
    StrictHostKeyChecking accept-new
EOF

# 5) 用别名连
ssh ubuntu-01 'echo connected'
```

### 5.3 🔴 防呆段：改 SSH 认证配置前必读

改 `sshd_config`（关密码登录、换端口、改 `PermitRootLogin`）有把自己锁在门外的风险。
**必须按顺序执行，每步验证通过才做下一步：**

```bash
# ① 先备份
sudo cp /etc/ssh/sshd_config /etc/ssh/sshd_config.bak.$(date +%Y%m%d-%H%M%S)

# ② 改完先做语法校验 —— 不过就绝对不 reload
sudo sshd -t && echo "config OK"

# ③ reload 而不是 restart（不中断现有会话）
sudo systemctl reload ssh

# ④ 【关键】不要关掉当前这个已登录的会话！
#    另开一个终端，用【新配置】再连一次，验证能连上：
ssh -o BatchMode=yes ubuntu-01 'echo NEW_SESSION_OK'

# ⑤ 只有 ④ 成功之后，才可以关掉旧会话、才可以进一步收紧策略
```

**兜底通道（改认证前必须确认存在）：**

- Multipass 的宿主侧控制台：`multipass console ubuntu-01`（可直接进入实例，不需要 SSH）
- 或宿主机 `multipass exec ubuntu-01 -- bash` 走本地通道改回配置

> 任一条兜底通道不可用 → **不要动 SSH 配置**。

### 5.4 SSH 常用命令

```bash
ssh ubuntu-01                          # 别名连接
ssh -p 2222 user@host                   # 自定义端口
ssh -J jump-host user@target            # 经跳板机（ProxyJump）
ssh -N -L 8080:127.0.0.1:80 ubuntu-01   # 本地端口转发
ssh -N -R 9000:127.0.0.1:9000 ubuntu-01 # 远程端口转发
ssh -N -D 1080 ubuntu-01               # SOCKS5 代理
scp file ubuntu-01:/tmp/                # 单文件传输
rsync -avz --progress src/ ubuntu-01:/opt/apps/app/   # 增量同步（部署首选）
```

---

## 6. Ubuntu 内软件安装规范（只针对 Ubuntu）

### 6.0 装之前先问（硬性）

每次安装前先向用户报三件事，得到"装"的答复再动手：

1. **包名 + 来源**：apt / snap / 上游源
2. **用途**：一句话说清为什么需要它
3. **是不是服务**：要不要 `enable --now`，会不会占端口

用户同意后才 `apt install`。**只查版本不用问**（`apt-cache policy <pkg>`、`apt search`）。
不同意就停，不要换个包名接着装。

### 6.1 来源优先级

```
apt 发行版仓库  >  snap  >  官方 PPA/上游源  >  官方二进制/安装脚本
```

**默认走 apt**。只有以下情况才用其它源：
- 软件官方明确要求特定版本（如 Node 22、Postgres 17）→ 走上游官方源/GPG key 流程
- apt 仓库版本过旧且无官方替代 → snap 或上游源

### 6.2 标准安装流程（每次都走这 5 步）

```bash
# ① 更新索引
sudo apt update

# ② 安装（-y 免交互；带 DEBIAN_FRONTEND=noninteractive 防止弹窗卡住）
sudo DEBIAN_FRONTEND=noninteractive apt install -y <pkg>

# ③ 验证（要明确判据，不是"没报错就算过"）
command -v <pkg> && <pkg> --version

# ④ 若是服务 → 启用并检查
sudo systemctl enable --now <svc>
systemctl is-active <svc>          # 期望输出：active

# ⑤ 回写台账：inventory/machines.yaml 的 apps + inventory/hosts/<id>.md
```

**必须做到**：
- 装完 **立刻验证**并把版本号写进台账
- 固定版本时用 `apt install <pkg>=<version>` 或上游源的版本锁定，避免下次 `apt upgrade` 意外跳版本
- 需要商业/私有源时，GPG key 走 `gpg --dearmor` 落到 `/usr/share/keyrings/`，
  源文件用 `signed-by=` 指明 keyring，**不要把 key 直接放在 /etc/apt/sources.list.d 里**
- **不在全局装 Python 包**：用 `pipx`（命令行工具）或 venv（项目依赖）
- **不在全局装 npm 包**：用 nvm 管理 node 版本，项目内用 `npm ci`

### 6.3 常用软件安装清单

| 用途 | 命令 |
|---|---|
| 基础编译 | `sudo apt install -y build-essential cmake pkg-config` |
| 传输/下载 | `sudo apt install -y curl wget rsync aria2` |
| 编辑/终端 | `sudo apt install -y vim tree htop` |
| 工具 | `sudo apt install -y jq net-tools lsof unzip zip` |
| 运维 | `sudo apt install -y ufw fail2ban chrony` |
| Nginx | `sudo apt install -y nginx` |
| Docker | 官方源 + `docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin` |
| Node.js | NodeSource 官方源装 Node 20/22 LTS，再用 `nvm` 管多版本 |
| Python | `sudo apt install -y python3 python3-pip python3-venv pipx` |
| 数据库客户端 | `sudo apt install -y postgresql-client mysql-client redis-tools` |

完整步骤见 `memory/install-software.md`。

---

## 7. 前后端服务部署规范（只针对 Ubuntu）

### 7.1 目录约定

```
/opt/apps/<app-name>/
├── current -> releases/20261202-143000      # 软链，指向当前生效版本
├── releases/<时间戳>-<git短sha>/            # 每次发布一个新目录
└── shared/
    ├── .env                                  # 环境变量，权限 600，属主为服务用户
    └── uploads/                              # 用户上传等持久化数据
```

**规则**：
- 软链 `current` 切换 = **原子发布**，秒级完成，失败可秒级回滚
- 代码放 `releases/`，**不可变**；数据/配置放 `shared/`，跨版本共享
- 服务统一用非 root 的系统用户 `app` 运行；`shared/.env` 属主 `app`，权限 `600`

### 7.2 后端部署流程

```bash
# ① 本地构建并打包
npm ci && npm run build
tar czf app.tar.gz dist package.json

# ② 上传
scp app.tar.gz ubuntu-01:/tmp/

# ③ 解包 → 切软链 → 重启 → 断言，一步做完（一次 ssh = 一个事务）
cat > /tmp/release.sh <<'EOS'
set -euo pipefail
R=/opt/apps/myapp/releases/$(date +%Y%m%d-%H%M%S)
mkdir -p "$R" && tar xzf /tmp/app.tar.gz -C "$R"
ln -sfn "$R" /opt/apps/myapp/current
sudo systemctl restart myapp
systemctl is-active --quiet myapp
curl -fsS http://127.0.0.1:3000/healthz
EOS
ssh ubuntu-01 'bash -s' < /tmp/release.sh
# 任一步失败 → 整体非零退出 → 走回滚（见 §7.5）
```

**systemd unit 模板**（`/etc/systemd/system/myapp.service`）：

```ini
[Unit]
Description=MyApp backend
After=network-online.target
Wants=network-online.target

[Service]
Type=simple
User=app
WorkingDirectory=/opt/apps/myapp/current
EnvironmentFile=/opt/apps/myapp/shared/.env
ExecStart=/usr/bin/node /opt/apps/myapp/current/server.js
Restart=always
RestartSec=5
StandardOutput=journal
StandardError=journal

[Install]
WantedBy=multi-user.target
```

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now myapp
```

### 7.3 前端部署流程

```bash
# ① 构建（锁死 node 版本，用 npm ci 不用 npm install）
npm ci && npm run build

# ② 同步产物到 release 目录
rsync -avz --delete dist/ ubuntu-01:/opt/apps/myapp-web/releases/20261202-143000/

# ③ 切软链 → 校验 nginx → 重载，一步做完
ssh ubuntu-01 'set -euo pipefail; \
  ln -sfn /opt/apps/myapp-web/releases/20261202-143000 /opt/apps/myapp-web/current; \
  sudo nginx -t; \
  sudo systemctl reload nginx; \
  curl -fsS -o /dev/null -w "%{http_code}\n" http://127.0.0.1/'
```

**nginx 静态站模板**：

```nginx
server {
    listen 80;
    server_name example.com;

    root /opt/apps/myapp-web/current;
    index index.html;

    gzip on;
    gzip_types text/plain text/css application/javascript application/json;

    location / {
        try_files $uri $uri/ /index.html;    # SPA history 路由回退
    }

    # 带 hash 的静态资源长缓存
    location /assets/ {
        expires 1y;
        add_header Cache-Control "public, immutable";
    }
}
```

### 7.4 端口分配（避免多实例冲突）

| 端口 | 用途 |
|---|---|
| 22 | SSH |
| 80 / 443 | nginx 对外 |
| 3000 | 后端应用（内部监听，不直接对外） |
| 8080 | 备用后端 / 测试服务 |
| 5432 | PostgreSQL（仅本机） |
| 3306 | MySQL（仅本机） |
| 6379 | Redis（仅本机） |

> 部署前先 `ss -tulnp | grep <port>` 确认没被占用；占用情况记入台账。

### 7.5 发布回滚

```bash
ssh ubuntu-01 'ls -lt /opt/apps/myapp/releases/'                    # 找上一版
ssh ubuntu-01 'ln -sfn /opt/apps/myapp/releases/<上一版> /opt/apps/myapp/current && sudo systemctl restart myapp'
```

---

## 8. Linux 常用命令速查

> 完整版见 `memory/linux-cheatsheet.md`。

| 分类 | 命令 |
|---|---|
| 文件 | `ls -la` `cd -` `pwd` `mkdir -p` `cp -a` `mv` `rm -rf` `ln -s` `find . -name "*.log"` `du -sh *` `df -h` |
| 查看 | `cat` `less` `head -n 50` `tail -f` `grep -rn "kw" .` `sed -n '1,20p'` `awk '{print $1}'` `cut -d: -f1` `wc -l` `diff` `file` |
| 权限 | `chmod 600` `chmod +x` `chown app:app` `umask` `id` `sudo -l` `visudo` |
| 进程 | `ps aux` `top` `kill -9 PID` `pkill -f 关键字` `lsof -i :3000` `nohup cmd &` |
| 服务 | `systemctl start/stop/restart/status/enable/disable <svc>` `systemctl cat <svc>` `journalctl -u <svc> -f` `journalctl -u <svc> --since "1 hour ago"` `systemctl daemon-reload` |
| 网络 | `ip -4 a` `ip r` `ss -tulnp` `ping` `traceroute` `dig` `curl -I` `nc -zv host port` |
| 软件 | `sudo apt update` `sudo apt install -y` `apt-cache search` `dpkg -l \| grep` `snap list` `pipx list` `npm ls -g` |
| 磁盘 | `lsblk` `mount` `sudo fdisk -l` `sudo mkfs.ext4 /dev/sdX` `sudo fsck` |
| 备份传输 | `tar czf x.tar.gz dir/` `tar xzf` `rsync -avz --delete src/ dst/` `scp -r` |
| 定时 | `crontab -e` `crontab -l` `systemctl list-timers` |
| 防火墙 | `sudo ufw status` `sudo ufw allow 22/tcp` `sudo ufw enable` |
| Docker | `docker ps -a` `docker images` `docker logs -f <c>` `docker compose up -d` `docker exec -it <c> bash` |
| Nginx | `sudo nginx -t` `sudo systemctl reload nginx` `sudo tail -f /var/log/nginx/error.log` |
| 文本/JSON | `jq . file.json` `jq -r '.data[].name' file.json` `base64` `xxd` |
| 环境 | `env \| grep` `export K=V` `source ~/.bashrc` `alias` `history \| grep` |

---

## 9. 目录与文件约定

| 路径 | 用途 | 写入时机 |
|---|---|---|
| `inventory/machines.yaml` | **单一事实源**，所有实例的机器可读清单 | 任何实例状态变化 |
| `inventory/hosts/<id>.md` | 单实例人读台账（配置/凭据方式/已装应用/已部署服务/端口/待办） | 任何实例状态变化 |
| `memory/*.md` | 场景剧本 + 命令速查 | 踩坑后、出现新套路后 |
| `scripts/` | 自动化脚本（后期实现） | 见 `scripts/README.md` 契约 |
| `docs/PLAN.md` | 设计 + 路线图 | 阶段推进时 |

**命名**：实例 id 用 `ubuntu-NN`（`ubuntu-01`、`ubuntu-02`…）；台账文件同名 `.md`；
发布目录用 `YYYYMMDD-HHMMSS`。

---

## 10. 安全规则

- **密码不落盘**：任何密码、密钥、token 一律不写进本目录的 md/yaml/脚本，也不写进 shell history。
  需要保存就存 macOS Keychain 或 `~/.ssh/config` 之外的环境变量。
- **SSH 私钥只放 `~/.ssh/`，权限 600**，不复制进本目录。
- **`.env` 权限 600**，属主为服务用户；不提交到任何仓库。
- **默认密钥认证**，关闭密码登录前必须走 §5.3 防呆流程。
- **执行命令前确认作用域**：目标机、目标路径、目标服务名三者对齐再动手。
- **不执行来源不明的 `curl | bash`**；必须装时先下载脚本、读一遍再执行。
- **不主动修改宿主机系统级设置**（除非用户明确要求并确认）。

---

## 11. 台账维护规则

### 11.1 只记"重启后依然成立"的事

台账的唯一标准：**Ubuntu 重启之后，这条信息还对不对？**
对的才写，不对的（会话态）一律不写。

| 可以写 ✅ | 不要写 ❌ |
|---|---|
| 装了什么包、什么版本 | 当前 shell 在哪个目录 |
| 服务是否 `enabled`（开机自启） | 服务此刻是 running 还是 stopped |
| systemd unit 的 `ExecStart` / `WorkingDirectory` | 进程 PID、内存占用、负载 |
| 端口规划、健康检查地址 | 当前谁连着、连了几个会话 |
| 目录规范、配置文件的最终内容 | 中间过程的临时文件 |

> 一句话：**运行状态现场用命令查（`systemctl status` / `curl healthz`），不要抄进台账。**
> 抄进去了，第二天它就不准了。

### 11.2 每台实例记什么

1. **基本配置**：id、Ubuntu 版本、CPU/内存/磁盘、IP、创建时间
2. **SSH**：别名、用户、端口、认证方式、公钥是否已授权、Host Key 指纹
3. **已装应用**：名称 + 版本 + 用途 + 安装方式
4. **已部署服务**：名称 + 端口 + 目录 + unit 名 + **是否 enabled** + 健康检查地址
5. **数据库/中间件**：版本、数据目录、访问方式
6. **待办 / 已知问题**

### 11.3 写法要求

- **简洁**：一行说清，不写形容词，不写背景故事
- **直白**：用"装了什么、跑在哪个端口"这种话，不用术语堆砌
- **可核对**：写进去的每一条，都能用一条命令在实例上验证

**写入时机**：装软件、部署服务、扩缩容、改 IP/端口之后，**立刻**更新。一次改完，别攒着。

### 11.4 写入前先问

**不要自动回写。** 每次发现新事实，先说一句：

> 准备记：已装 nginx 1.24.0（apt，开机自启）

用户点头再改文件。以下情况**不问，直接跳过**：

- 台账里已经有，且这次没变化
- 一眼就能现场查到的（`systemctl status` 的输出、当前内存用量、当前负载）
- 过程细节（这次跑了几条命令、花了多久、中间试错了什么）

目的：台账只留**新增的、重要的、长期有效**的事实，不堆重复内容，保持干净可维护。

---

## 12. 后期自动化路线图（当前仅预留契约）

| 阶段 | 交付 | 状态 |
|---|---|---|
| P0 文档 | CLAUDE.md / 台账 / memory / 命令速查 | ✅ 本轮完成 |
| P1 装 Multipass | 官方 pkg 1.17.2 + 建 `ubuntu-01` + `multipass exec` 引导公钥 + SSH 别名 | 🟡 实例与 SSH 已就绪，初始化剧本待跑 |
| P2 脚本化 | `scripts/remote.sh` `audit.sh` `bootstrap.sh` `install-pkg.sh` + `Makefile` | ⏳ 待实现（契约见 `scripts/README.md`） |
| P3 运维 Skill | `~/.claude/skills/ubuntu-ops/` 封装常用场景为可调用 Skill | ⏳ 待实现 |
| P4 巡检 | 定时健康巡检（磁盘/内存/服务状态）→ 输出报告 | ⏳ 待实现 |

**贯穿原则**：P2/P3 只是把 P0 已写清的规范**脚本化**，不引入新语义。
规范永远先写在 `CLAUDE.md` 和 `memory/`，脚本只是它的执行体。

### 12.1 已评估、明确不做

| 方案 | 为什么不采用 |
|---|---|
| **tmux / screen 保持远端会话** | 会话重启即灭；`capture-pane` 是屏幕抓取，**拿不到退出码**，无法断言成败。需要 TTY 时用 `ssh -tt` 单次即可；长期进程用 systemd |
| **PreToolUse hook 自动改写 ssh 命令** | 会在暗中修改命令，破坏"transcript 里看到的命令 = 实际执行的命令"。目录靠显式参数给（§3.4），不需要隐式注入 |
| **台账记录会话态**（cwd / running / PID） | 重启即失效，违反 §11.1 |

F4 巡检如果需要"长时间对话上下文"，用 `claude --bg` 起后台会话（会话记录可 `attach` / `logs`）。
它保持的是 **Claude Code 的对话上下文**，与远端 cwd 无关——两件事不要混。
