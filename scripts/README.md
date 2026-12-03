# scripts/ —— 自动化脚本的接口契约（实现待上线）

> **当前状态：只有契约，没有实现。**
> 规范已经写在 [`../CLAUDE.md`](../CLAUDE.md) 里，本目录的脚本将来只是把那些规范**脚本化**，
> 不引入新语义。**先有规范，后有脚本** —— 不要用脚本反过来定义行为。

## 目录约定

```
scripts/
├── remote.sh          # 统一远程执行入口（所有远程动作都走它）
├── audit.sh           # 采集实例快照 → 生成/刷新台账
├── bootstrap.sh       # 新实例一次性初始化
├── install-pkg.sh     # 幂等安装软件
├── deploy.sh          # 发布（前端/后端）
└── doctor.sh          # 健康巡检
```

宿主侧统一入口（`Makefile`，待实现）：

```bash
make list                     # 列出所有实例 + 状态 + IP
make ssh ubuntu-01            # 交互式登录
make ssh ubuntu-01 -- <cmd>   # 执行单条命令
make audit ubuntu-01          # 采集并刷新台账
make install ubuntu-01 <pkg>  # 幂等装软件
make deploy ubuntu-01 <app>   # 发布
make doctor                   # 全量巡检
```

---

## `remote.sh` —— 统一远程执行入口

**这是"全程留痕、可追踪"的核心。** 所有远程命令必须经过它，不允许裸 `ssh host cmd`。

```bash
scripts/remote.sh <instance-id> <command...>
scripts/remote.sh --dir <远端目录> <instance-id> <command...>   # 先 cd 再执行
scripts/remote.sh --script <本地脚本> <instance-id>              # 整个脚本一次送过去
```

**行为约定**：

1. 从 `inventory/machines.yaml` 解析实例的 IP / 用户 / 端口（不硬编码）
2. 用 `ssh`（非 `multipass ssh`）执行，强制 `BatchMode=yes`（免密失败即报错，不卡在密码提示）
3. **执行前打印**：`目标 = <alias>@<ip>:<port>` + 完整命令
4. 退出码透传（远端非 0 → 本地非 0）
5. 日志落盘：`logs/YYYY-MM-DD/<instance-id>-<HHMMSS>.log`
   - 含：时间戳、实例 id、命令、退出码、stdout、stderr
6. **不吞错误**：stderr 原样输出到终端
7. **无状态**：不记"上次在哪个目录"。要 cd 就 `--dir` 显式给；多步就 `--script` 整段送
8. `--dir` 等价于远端 `cd <dir> && <command>`，并加 `set -euo pipefail`

**环境变量**：
- `REMOTE_TIMEOUT`（默认 `120`）—— 单条命令超时秒数
- `REMOTE_DRY_RUN=1` —— 只打印不执行（改 SSH 认证等高危操作前先试）

---

## `audit.sh` —— 自动采集实例快照

```bash
scripts/audit.sh <instance-id>          # 采集并打印差异（默认不写文件）
scripts/audit.sh <instance-id> --write  # 写台账，只写新增/变化项
```

**采集内容**（全部只读命令）：

| 类别 | 采集项 | 采集方式 |
|---|---|---|
| 系统 | OS 版本、内核、主机名、时区、uptime | `cat /etc/os-release` `uname -a` `hostnamectl` `timedatectl` `uptime` |
| 硬件 | CPU 核数、内存、磁盘用量、挂载点 | `nproc` `free -m` `df -h` `lsblk` |
| 软件 | 已装包及版本 | `dpkg-query -W -f='${Package}\t${Version}\n'` |
| 服务 | systemd 服务与运行状态 | `systemctl list-units --type=service --state=running` |
| 端口 | 监听端口及占用进程 | `ss -tulnp` |
| 容器 | docker 容器与镜像 | `docker ps -a` `docker images` |
| 目录 | `/opt/apps` 下的应用 | `ls -l /opt/apps` |

**输出**：
- 默认只打印"和台账相比新增/变化了什么"，**不写文件**
- `--write` 才写，且只写新增/变化项，已有的不重复写
- 写之前先打印将变更的条目，脚本不替用户决定记不记

**原则**：**只读，不改任何远端状态**。台账是"扫描出来的现状"，不是"配置出来的意图"。

---

## `bootstrap.sh` —— 新实例初始化

```bash
scripts/bootstrap.sh <instance-id>
```

**幂等要求**：重复执行不报错、不重复加行、不覆盖已有配置。

**执行内容**（与 `memory/system-init.md` 保持一致）：
1. 系统更新：`apt update && apt -y upgrade`
2. 基础工具：build-essential curl wget git vim tree htop jq rsync ufw fail2ban
3. 时区/主机名/NTP
4. 用户与 sudo、SSH 配置（**改前备份 + `sshd -t` 校验 + 保留会话**，见 CLAUDE.md §5.3）
5. 防火墙 ufw：放行 22
6. 创建服务用户 `app`
7. 建立目录骨架 `/opt/apps`（权限归 `app`）

---

## `install-pkg.sh` —— 幂等装软件

```bash
scripts/install-pkg.sh <instance-id> <pkg> [<pkg>...]
```

- **先打印包名 / 版本 / 来源 / 是否服务，等用户确认**；加 `--yes` 才真正 `apt install`
- `apt update` → `apt install -y` → **验证 `command -v` 与 `--version`**
- 服务类包额外 `systemctl enable --now` + `systemctl is-active` 校验
- 结束后**自动回写台账**（调用 audit 的软件部分）
- 版本锁定的包用 `pkg=version` 语法传入

---

## `deploy.sh` —— 发布

```bash
scripts/deploy.sh <instance-id> <app-name> [--frontend|--backend]
```

- 后端：构建 → 打包 → 上传 → 解到新 `releases/<时间戳>` → 切 `current` 软链 → `systemctl restart` → 健康检查
- 前端：`npm ci` → `npm run build` → `rsync` 到 release 目录 → 切软链 → `nginx -t` → `reload`
- **健康检查不通过 → 自动回滚到上一版 release**（软链切回 + restart）

---

## `doctor.sh` —— 健康巡检

```bash
scripts/doctor.sh              # 全量实例
scripts/doctor.sh <id>         # 单台
```

检查项：磁盘占用 > 80% / 内存可用 < 15% / 关键 systemd 服务非 active / 端口被非预期进程占用 /
证书 30 天内过期 / 无人登录的 root 账号 / 最近一次 backup 时间。

输出：终端表格 + `logs/doctor/YYYY-MM-DD.md` 报告。

---

## 通用约束

- **Shell 规范**：所有脚本 `#!/usr/bin/env bash` + `set -euo pipefail` + `IFS=$'\n\t'`
- **凭据**：脚本**不接收明文密码**。需要密码时走宿主 Keychain 或先装公钥
- **危险操作**：`rm -rf`、`mkfs`、`dd`、`iptables -F`、`systemctl stop ssh` 一律要求 `--yes` 显式确认
- **幂等**：所有脚本可重复执行
- **不联网安装未知源**：加第三方源前必须人工确认 GPG key 与源地址
- **日志不落敏感**：日志里对 `password|token|secret|key` 字段做脱敏
