# 场景：在 Ubuntu 内安装软件

> 规范见 [`../CLAUDE.md` §6](../CLAUDE.md)。本剧本是它的执行版。
> 执行位置：实例内（`ssh ubuntu-01` 之后）。

---

## 0. 先问，同意再装

装之前先向用户报：

- **包名 + 来源**（apt / snap / 上游源）
- **用途**（为什么需要）
- **是不是服务**（要不要 `enable --now`、会不会占端口）

用户说"装"才继续。只查版本不用问：`apt-cache policy <pkg>` / `apt search <关键字>`。

---

## 1. 五步标准流程

```bash
# ① 更新索引
sudo apt update

# ② 安装（-y 免交互，noninteractive 防止弹窗卡住）
sudo DEBIAN_FRONTEND=noninteractive apt install -y <pkg>

# ③ 验证 —— 要明确判据，不是"没报错就算过"
command -v <pkg> && <pkg> --version

# ④ 是服务就启用并检查
sudo systemctl enable --now <svc>
systemctl is-active <svc>          # 期望 active

# ⑤ 回写台账（软件名 + 版本 + 用途 + 安装方式）
```

**版本锁定**（防止下次 `apt upgrade` 意外跳版本）：

```bash
apt-cache policy <pkg>              # 先看可用版本
sudo apt install -y <pkg>=<版本>
sudo apt-mark hold <pkg>            # 锁住，不再自动升级
```

---

## 2. 来源优先级

```
apt 发行版仓库  >  snap  >  官方 PPA / 上游源  >  官方二进制 / 安装脚本
```

**默认走 apt。** 只有这些情况才换源：

- 官方要求特定版本（Node 22、Postgres 17）→ 官方上游源
- apt 版本过旧且无官方替代 → snap 或上游源
- 闭源商业软件 → 官方源

---

## 3. 常用软件安装

### 3.1 基础工具

```bash
sudo apt install -y build-essential cmake pkg-config \
  curl wget git rsync aria2 \
  vim tree htop jq unzip zip \
  net-tools lsof chrony
```

### 3.2 Nginx

```bash
sudo apt install -y nginx
sudo systemctl enable --now nginx
sudo nginx -t
curl -I http://127.0.0.1
```

### 3.3 Docker（官方源 + GPG key）

```bash
sudo apt install -y ca-certificates curl gnupg
sudo install -m 0755 -d /etc/apt/keyrings

# 拉 key 并落地到 keyring（不放进 sources.list）
curl -fsSL https://download.docker.com/linux/ubuntu/gpg \
  | sudo gpg --dearmor -o /etc/apt/keyrings/docker.gpg
sudo chmod a+r /etc/apt/keyrings/docker.gpg

# 写源文件，signed-by 指定 keyring
echo "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.gpg] \
https://download.docker.com/linux/ubuntu $(. /etc/os-release && echo $VERSION_CODENAME) stable" \
  | sudo tee /etc/apt/sources.list.d/docker.list

sudo apt update
sudo apt install -y docker-ce docker-ce-cli containerd.io \
  docker-buildx-plugin docker-compose-plugin

sudo systemctl enable --now docker
sudo usermod -aG docker $USER     # 免 sudo 用 docker，需重新登录生效
docker run --rm hello-world
docker compose version
```

### 3.4 Node.js（NodeSource 官方源 + nvm）

```bash
curl -fsSL https://deb.nodesource.com/setup_22.x | sudo -E bash -
sudo apt install -y nodejs
node -v && npm -v

# 多版本管理（推荐装在宿主或部署用户下）
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.40.1/install.sh | bash
source ~/.bashrc
nvm install 22 && nvm alias default 22
nvm ls
```

> ⚠️ 不用 `nvm install` 的全局包做项目依赖；项目内一律 `npm ci`。

### 3.5 Python

```bash
sudo apt install -y python3 python3-pip python3-venv python3-dev pipx build-essential

# 命令行工具用 pipx（隔离）
pipx install httpie

# 项目依赖用 venv
python3 -m venv /opt/apps/myapp/.venv
source /opt/apps/myapp/.venv/bin/activate
pip install -r requirements.txt
```

> **不要 `sudo pip install` 到系统 Python** —— 会破坏 apt 的依赖管理。

### 3.6 数据库客户端 / 中间件

```bash
sudo apt install -y postgresql-client mysql-client redis-tools
```

服务端按需：

```bash
sudo apt install -y postgresql          # 服务端
sudo systemctl enable --now postgresql
sudo -u postgres psql -c "SELECT version();"
```

### 3.7 Docker 版数据库（轻量替代）

```bash
docker run -d --name mysql \
  -e MYSQL_ROOT_PASSWORD='<强密码>' \
  -e MYSQL_DATABASE=appdb \
  -p 3306:3306 \
  -v mysql-data:/var/lib/mysql \
  mysql:8.4

docker run -d --name redis \
  -p 6379:6379 \
  redis:7-alpine
```

> 密码不写进本目录，存进 macOS Keychain 或实例的 `.env`（600 权限）。

### 3.8 第三方源 / PPA

```bash
sudo apt install -y software-properties-common
sudo add-apt-repository ppa:<owner>/<ppa>
sudo apt update

# 手动加源的正确写法（带 keyring + signed-by）
curl -fsSL <url>.asc | sudo gpg --dearmor -o /etc/apt/keyrings/<name>.gpg
echo "deb [signed-by=/etc/apt/keyrings/<name>.gpg] <repo-url> <suite> main" \
  | sudo tee /etc/apt/sources.list.d/<name>.list
```

> **规则**：GPG key 落地到 `/etc/apt/keyrings/`，源文件用 `signed-by=` 指明。
> 不把 key 内嵌在 sources.list 里。

---

## 4. 批量装 + 收集清单

```bash
PKGS="nginx git vim htop tree jq rsync"
sudo DEBIAN_FRONTEND=noninteractive apt install -y $PKGS

# 装完列出全部包及版本（用于回写台账）
dpkg-query -W -f='${Package}\t${Version}\n' | sort > /tmp/packages.tsv
cat /tmp/packages.tsv
```

---

## 5. 卸载

```bash
sudo apt remove <pkg>        # 保留配置
sudo apt purge <pkg>         # 连配置一起删
sudo apt autoremove          # 清理不再需要的依赖
```

---

## 6. 注意事项

- **不装来路不明的包**：`sudo apt install <随机名>` 之前先 `apt-cache policy` 看来源
- **不执行来源不明的 `curl | bash`**：先 `curl -fsSL -o /tmp/i.sh` 落盘，读一遍再执行
- **不全局装 pip 包**、**不全局装 npm 包**
- **装完必验证**，版本号记下来（写进台账前先问用户）
- **服务类包装完必须 `enable --now`** 并 `is-active` 校验

---

## 完成后回写清单

> 先问用户"准备记这几条"，同意后再写。台账里已有的、没变化的不要重复记。

- [ ] `inventory/machines.yaml` → `apps`（name / version / purpose / source）
- [ ] `inventory/hosts/<id>.md` → 第 3 节「已装应用」表
- [ ] 若装了服务 → 第 4 节「已部署服务」表 + 第 6 节端口占用
