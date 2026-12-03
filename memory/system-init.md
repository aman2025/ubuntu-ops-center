# 场景：新 Ubuntu 实例一次性初始化

> 适用：Multipass 刚创建的 Ubuntu 实例，第一次连上之后做一次。
> **幂等**：重复执行不报错、不重复加行。
> 执行位置：实例内（`ssh ubuntu-01` 之后），除非标注「宿主」。
>
> ⚠️ 本文含**装包**（§1/§6/§7）和**关键配置修改**（§2 主机名、§3 sudoers、§4 sshd、§5 ufw）。
> 执行前先跟用户说明这一段要改什么，**逐段确认**，不要一口气跑完。

---

## 0. 前置（宿主执行）

Multipass 安装与建实例已在本体系一次性完成，步骤见
[`multipass-install.md`](multipass-install.md)。当前状态：

- `ubuntu-01` 已创建：Ubuntu 24.04.5 LTS / 2C / 4G / 20G / `192.168.252.2`
- 公钥已授权，免密 SSH 可用

```bash
ssh ubuntu-01 'echo OK && hostname'     # 从这一条开始

# 如需扩容（磁盘扩容必须停机才生效）：
# multipass set ubuntu-01 cpus=4
# multipass set ubuntu-01 memory=4096
# multipass set ubuntu-01 disk=40
# multipass stop ubuntu-01 && multipass start ubuntu-01
```

---

## 1. 系统更新与基础包

```bash
sudo apt update
sudo DEBIAN_FRONTEND=noninteractive apt -y upgrade
sudo DEBIAN_FRONTEND=noninteractive apt install -y \
  build-essential cmake pkg-config \
  curl wget git rsync aria2 \
  vim tree htop jq unzip zip \
  net-tools lsof chrony \
  ufw fail2ban
```

**验证**：

```bash
for c in git curl wget tree htop jq rsync; do
  printf "%-8s " "$c"; command -v "$c" >/dev/null && echo OK || echo MISSING
done
```

---

## 2. 主机名 / 时区 / NTP

```bash
sudo hostnamectl set-hostname ubuntu-01
sudo timedatectl set-timezone Asia/Shanghai
timedatectl status
sudo timedatectl set-ntp true
```

```bash
# /etc/hosts 里把 127.0.1.1 改成实际主机名，避免 sudo 变慢
sudo sed -i 's/^127\.0\.1\.1.*$/127.0.1.1\tubuntu-01/' /etc/hosts
```

---

## 3. 用户与 sudo

```bash
# 已存在的用户加免密 sudo（幂等：重复写同一行不会出错）
echo 'ubuntu ALL=(ALL) NOPASSWD:ALL' | sudo tee /etc/sudoers.d/99-ubuntu-nopasswd
sudo chmod 440 /etc/sudoers.d/99-ubuntu-nopasswd
sudo visudo -c                 # 校验 sudoers 语法

# 建服务运行账号（不要用 root 跑应用）
sudo useradd --system --create-home --home-dir /opt/apps --shell /usr/sbin/nologin app 2>/dev/null || true
sudo mkdir -p /opt/apps
sudo chown -R app:app /opt/apps
```

---

## 4. SSH 加固（**先读防呆段**）

⚠️ 完整防呆流程见 [`../CLAUDE.md` §5.3](../CLAUDE.md)。核心三条：

1. 改前**备份** `/etc/ssh/sshd_config`
2. 改后先 `sudo sshd -t` **校验语法**，通过才 reload
3. **不要关掉当前这个已登录的会话**，另开终端用新配置验证能连上，才算成功

```bash
# 备份
sudo cp /etc/ssh/sshd_config /etc/ssh/sshd_config.bak.$(date +%Y%m%d-%H%M%S)

# 基础加固项（逐条 sed，幂等）
sudo sed -i 's/^#\?PermitRootLogin.*/PermitRootLogin prohibit-password/' /etc/ssh/sshd_config
sudo sed -i 's/^#\?PasswordAuthentication.*/PasswordAuthentication yes/' /etc/ssh/sshd_config
sudo sed -i 's/^#\?X11Forwarding.*/X11Forwarding no/' /etc/ssh/sshd_config

# 校验 → reload（不是 restart，不影响现有会话）
sudo sshd -t && sudo systemctl reload ssh && echo "ssh reloaded"

# 兜底通道确认可用（改认证前必须能走通）
multipass console ubuntu-01     # 宿主执行
```

**公钥授权（宿主执行）**：

```bash
# 本体系用自定义云镜像（无默认密码），引导例外：用 multipass exec 写入公钥
multipass exec ubuntu-01 -- bash -c 'mkdir -p ~/.ssh; chmod 700 ~/.ssh; echo "<公钥内容>" >> ~/.ssh/authorized_keys; chmod 600 ~/.ssh/authorized_keys'
ssh -o BatchMode=yes ubuntu@<IP> 'echo OK && whoami'
```

**确认免密可用了，才把密码登录关掉**：

```bash
# 实例内
sudo sed -i 's/^#\?PasswordAuthentication.*/PasswordAuthentication no/' /etc/ssh/sshd_config
sudo sshd -t && sudo systemctl reload ssh
```

```bash
# 宿主另开终端验证 —— 必须成功
ssh -o BatchMode=yes ubuntu-01 'echo NEW_SESSION_OK'
```

---

## 5. 防火墙

```bash
sudo ufw default deny incoming
sudo ufw default allow outgoing
sudo ufw allow 22/tcp          # SSH —— 先放行再 enable！
sudo ufw allow 80/tcp
sudo ufw allow 443/tcp
sudo ufw enable
sudo ufw status verbose
```

> ⚠️ 顺序不能反。先 `ufw enable` 再放行 22 会把自己锁在外面。

---

## 6. fail2ban

```bash
sudo systemctl enable --now fail2ban
sudo fail2ban-client status
sudo fail2ban-client status sshd
sudo fail2ban-client set sshd banip 1.2.3.4
```

---

## 7. 自动安全更新

```bash
sudo apt install -y unattended-upgrades
sudo dpkg-reconfigure -plow unattended-upgrades
sudo systemctl enable --now unattended-upgrades
```

---

## 8. 免交互 sudo（给部署脚本用）

```bash
# 已在 §3 配好 NOPASSWD；确认：
sudo -n true && echo "sudo nopasswd OK"
```

---

## 9. 采集现状 → 回写台账

```bash
{
  echo "=== OS ==="; . /etc/os-release; echo "$PRETTY_NAME"; uname -r
  echo "=== CPU/MEM ==="; nproc; free -m | awk '/Mem:/{print $2"MB total, "$7"MB available"}'
  echo "=== DISK ==="; df -h / | awk 'NR==2{print $2" total, "$4" avail"}'
  echo "=== PACKAGES ==="; dpkg-query -W -f='${Package}\t${Version}\n' | sort
  echo "=== SERVICES ==="; systemctl list-units --type=service --state=running --no-pager --no-legend | awk '{print $1}'
  echo "=== PORTS ==="; ss -tulnp
  echo "=== HOSTKEY ==="; ssh-keygen -lf /etc/ssh/ssh_host_ed25519_key.pub
} 2>&1 | tee /tmp/audit.txt
```

把输出整理进 `inventory/hosts/<id>.md` 的「已装应用 / 已部署服务 / 端口占用」，并同步
`inventory/machines.yaml` 的 `apps` / `services` / `open_ports` / `last_verified`。

> 写之前先问用户"准备记这几条"。初始化时装的包很多，**只记用户会用到的和占端口的**，
> 不要把一个 `dpkg -l` 全抄进去。

---

## 完成后回写清单

- [ ] `inventory/machines.yaml`：状态、IP、spec、host_key_fingerprint、`pubkey_authorized: true`
- [ ] `inventory/hosts/<id>.md`：第 1/2/3/6 节填实
- [ ] `~/.ssh/config`：写入别名（宿主执行）
- [ ] 记录磁盘/内存是否需要扩容
