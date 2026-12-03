# Ubuntu 自动化运维控制中心

Claude Code 的运维大脑。**所有 Ubuntu 的安装、连接、部署、运维动作都在这里记录和执行。**

## 快速入口

| 我想… | 看这里 |
|---|---|
| 了解规则、规范、常用命令 | [`CLAUDE.md`](CLAUDE.md) |
| 查某台 Ubuntu 现在是什么配置 | [`inventory/hosts/`](inventory/hosts/) |
| 查机器可读清单（脚本用） | [`inventory/machines.yaml`](inventory/machines.yaml) |
| 照着做某个场景（初始化/连 SSH/装软件/部署/排障） | [`memory/`](memory/) |
| 看 Linux 命令速查 | [`memory/linux-cheatsheet.md`](memory/linux-cheatsheet.md) |
| 看设计与后期路线图 | [`docs/PLAN.md`](docs/PLAN.md) |
| 看后期自动化脚本的接口约定 | [`scripts/README.md`](scripts/README.md) |

## 一句话架构

```
M5 MacBook Air (本机·Claude Code)
   └─ Homebrew → multipass → Ubuntu 实例 (无 GUI, 192.168.252.x)
                                  ↑ 原生 ssh 运维
```

- Ubuntu 实例用 **Multipass** 装在宿主机本地，**Server 版无图形界面**
- 运维动作**一律原生 `ssh` + Ubuntu 原生命令**（`apt` / `systemctl` / `nginx` / `journalctl`）
- `multipass` 自带命令**只用于实例生命周期管理**（创建/查看/启停/删除）
- **远端无状态**：一次 ssh = 一个事务，命令里自己 `cd`、自己断言

## 核心约定

1. 动手前先读 `inventory/machines.yaml` 和对应台账 —— 知道现状再改
2. **装软件前先问**：报清包名 / 来源 / 用途 / 是否服务，同意后再装
3. 装完必验证（有没有记进台账，看第 4 条）
4. **写台账前先问**：只说"准备记哪几条"，重复的、不重要的、现场能查到的一律不写
5. 台账**只记重启后依然成立的事**（装了什么、开机自启、配置），运行状态现场查，不记变更流水
6. **危险动作和关键配置先确认**：SSH 认证 / 防火墙 / `/etc/fstab` / systemd unit / apt 源 / 删数据
7. 密码、token、私钥**一律不落盘**进本目录

## 现状

- 宿主机：M5 MacBook Air / 16 GB / 512 GB / macOS 26.3，已装 Homebrew
- Multipass：**1.17.2 已安装**（官方 pkg）
- Ubuntu 实例：`ubuntu-01` **已创建** —— 24.04.5 LTS / 2C / 4G / 20G / `192.168.252.2`
- 凭据：复用宿主 `~/.ssh/id_ed25519`，公钥已授权（`multipass exec` 引导写入），`ssh ubuntu-01` 免密可用
- 待办：实例初始化（`memory/system-init.md`）未跑；实例角色未定

