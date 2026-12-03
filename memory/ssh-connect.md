# 场景：SSH 连接与密钥管理

> 目标：**全程免密**，且**任何时候都把自己锁在外面也能救回来**。

---

## 1. 现状（2026-12-03）

- 宿主唯一密钥：`~/.ssh/id_ed25519`（ED25519，注释 `2247367564@qq.com`）—— **勿删**
- `~/.ssh/config` 已创建，含 `Host ubuntu-01` → `ubuntu@192.168.252.2:22`
- `ubuntu-01` 已创建（Ubuntu 24.04.5 LTS，2C / 4G / 20G）
- 公钥已授权：经 `multipass exec` 引导写入（引导例外，一次性完成）
- 免密 SSH 已验证可用：`ssh ubuntu-01 'whoami'` → `ubuntu`
- Host Key 指纹：`SHA256:TRNx3wHFNws5gb/VE/o7NfPF7vT78jaj1ksrjpKcuig`
- 自定义云镜像**无默认密码**，只接受公钥登录

---

## 2. 首次连接一台新实例

> `ubuntu-01` 已完成本节全部步骤（2026-12-03），下面是新实例的通用流程。

### 2.1 宿主执行

```bash
# ① 确认密钥指纹（记录下来，用于和实例侧比对）
ssh-keygen -lf ~/.ssh/id_ed25519.pub

# ② 首次把公钥装上去
#    本体系用自定义云镜像（无默认密码），引导例外：用 multipass exec 写入
multipass exec <id> -- bash -c 'mkdir -p ~/.ssh; chmod 700 ~/.ssh; echo "<公钥内容>" >> ~/.ssh/authorized_keys; chmod 600 ~/.ssh/authorized_keys'

# ③ 验证免密（BatchMode=yes：失败立刻报错，不会卡在密码提示）
ssh -o BatchMode=yes ubuntu@<IP> 'echo OK; whoami; hostname; uptime'

# ④ 记录实例的 Host Key 指纹
ssh-keyscan -t ed25519 <IP> 2>/dev/null | ssh-keygen -lf -
```

### 2.2 写 ~/.ssh/config（幂等追加）

```bash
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

chmod 600 ~/.ssh/config
ssh ubuntu-01 'echo connected'
```

### 2.3 验证别名生效

```bash
ssh -G ubuntu-01 | grep -E '^(hostname|user|port|identityfile) '
```

---

## 3. 改 SSH 认证配置（🔴 防呆）

改 `sshd_config` 前**四件事必须做完**：

| # | 动作 | 命令 | 判据 |
|---|---|---|---|
| ① | 备份 | `sudo cp /etc/ssh/sshd_config /etc/ssh/sshd_config.bak.$(date +%Y%m%d-%H%M%S)` | 文件存在 |
| ② | 兜底通道可用 | 宿主 `multipass console ubuntu-01` 能进去 | 能进 |
| ③ | 语法校验 | `sudo sshd -t` | **无输出 = 通过**；有输出 = 绝对不 reload |
| ④ | 保留会话 + 新会话验证 | `sudo systemctl reload ssh` 后**另开终端** `ssh -o BatchMode=yes ubuntu-01 'echo NEW_SESSION_OK'` | 打印 NEW_SESSION_OK |

**失败救援**（宿主执行）：

```bash
multipass console ubuntu-01          # 进实例本地控制台
# 在控制台里：
sudo cp /etc/ssh/sshd_config.bak.<时间戳> /etc/ssh/sshd_config
sudo systemctl restart ssh
```

**常见错误后果**：

| 错误 | 现象 | 后果 |
|---|---|---|
| 改完直接 `restart` | 现有会话被踢 | 配错就再也连不上 |
| 没跑 `sshd -t` | reload 报错但配置已改 | 服务状态不一致 |
| 忘了放行 ufw 22 | 防火墙挡了 | 同上，只能走控制台 |
| `PermitRootLogin no` + 只用 root 登录 | root 进不去 | 只能走控制台 |

---

## 4. 常用连接姿势

```bash
ssh ubuntu-01                          # 别名
ssh -p 2222 user@host                   # 自定义端口
ssh -J jump@host target                # 经跳板机
ssh -J ubuntu-01 user@10.0.0.5         # 跳板机在实例上
ssh -N -L 8080:127.0.0.1:80 ubuntu-01  # 本地转发：本地 8080 → 实例 80
ssh -N -R 9000:127.0.0.1:9000 ubuntu-01# 远程转发：实例 9000 → 本地 9000
ssh -N -D 1080 ubuntu-01               # SOCKS5 代理
ssh -o ServerAliveInterval=60 ubuntu-01# 长连接保活
ssh -tt ubuntu-01 'sudo journalctl -u svc -f'   # 强制分配 TTY（sudo 提权时需要）
```

---

## 5. 文件传输

```bash
scp ./dist.tar.gz ubuntu-01:/tmp/
scp ubuntu-01:/etc/nginx/nginx.conf ./backup/
rsync -avz --progress ./dist/ ubuntu-01:/opt/apps/web/current/   # 部署首选
rsync -avz --delete --exclude 'node_modules' ./dist/ ubuntu-01:/opt/apps/web/current/
rsync -avz -e 'ssh -p 2222' ./dist/ ubuntu-01:/opt/apps/web/current/
```

**大文件先压缩再传**（在局域网也建议）：

```bash
tar czf /tmp/dist.tar.gz -C ./dist .
scp /tmp/dist.tar.gz ubuntu-01:/tmp/
ssh ubuntu-01 'sudo tar xzf /tmp/dist.tar.gz -C /opt/apps/web/releases/<版本>/'
```

---

## 6. 密钥管理

```bash
ssh-keygen -t ed25519 -C "标签" -f ~/.ssh/keys/xxx   # 生成（一般不需要，宿主已有）
ssh-add -l                                          # 看 agent 里的密钥
ssh-add ~/.ssh/id_ed25519                           # 加入 agent
ssh-keygen -R 192.168.252.2                         # 换机后清掉旧 host key
```

**规则**：

- 一把密钥复用所有实例，**不为每台机器单独造**
- 私钥权限 `600`，`.ssh` 目录权限 `700`
- 私钥**不复制**进本目录、不进任何仓库
- 换机器前 `ssh-keygen -R` 清掉旧指纹

---

## 7. 排查连不上

```bash
# 1. 网络通不通
ping -c 3 <IP>
nc -zv <IP> 22

# 2. 端口开没开
sudo ss -tulnp | grep :22

# 3. 防火墙
sudo ufw status verbose

# 4. sshd 在跑吗
sudo systemctl status ssh
sudo journalctl -u ssh -n 50 --no-pager

# 5. 密钥被拒的原因
ssh -v ubuntu@<IP> 2>&1 | grep -iE 'offering|authentications that can continue|denied|publickey'

# 6. 兜底
multipass console ubuntu-01
```

---

## 8. 远端执行模型（重要）

**每条 `ssh host 'cmd'` 都是一条全新的远程 shell，命令结束就销毁。**
所以远端没有"上次在哪"、没有残留的环境变量、没有已激活的 venv。
本机终端里 `cd testcli` 之后再敲命令还在 `testcli`，在 Claude Code 里**不会**。

正确做法：**一条命令里把现场重建出来**。

```bash
# 短命令：单引号 + && 串
ssh ubuntu-01 'cd /opt/apps/myapp/current && npm ci && npm run build'

# 多步：写成本地脚本，整段送过去（最清晰）
cat > /tmp/run.sh <<'EOS'
set -euo pipefail
echo "who=$(whoami)@$(hostname) time=$(date -Is)"   # 探测
cd /opt/apps/myapp/current                          # 动作
npm ci && npm run build
sudo systemctl restart myapp                        # 断言
systemctl is-active --quiet myapp
curl -fsS http://127.0.0.1:3000/healthz
EOS
ssh ubuntu-01 'bash -s' < /tmp/run.sh
```

要点：

- **不要拆成多条 ssh**：拆开就没有"当前状态"了，前一条的 `cd` 下一条看不见
- `set -euo pipefail` 是"会话上下文"的替代品：出错立刻停，返回非零码
- 多行脚本更清晰时，用 `ssh ubuntu-01 'bash -s' < ./script.sh`
- **不用 tmux/screen 保会话**：重启即灭，而且抓输出拿不到退出码

---

## 完成后回写清单

- [ ] `inventory/machines.yaml`：`pubkey_authorized`、`host_key_fingerprint`、`ssh_config_alias`
- [ ] `inventory/hosts/<id>.md` 第 2 节：别名、认证方式、指纹
