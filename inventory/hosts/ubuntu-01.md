# ubuntu-01

> 首个 Ubuntu 实例。**状态：尚未创建**（宿主尚未安装 Multipass）。
> 本文件既是这台实例的台账，也是新实例的**字段模板** —— 新增实例直接复制本文件改 id/名称。

## 1. 基本配置

| 项 | 值 |
|---|---|
| 实例 id / 名称 | `ubuntu-01` |
| 状态 | `not-created` |
| 角色 | （待定：web / db / dev / worker / test） |
| 提供方式 | Multipass（宿主：M5 MacBook Air） |
| Ubuntu 版本 | 24.04 LTS（Server，无 GUI） |
| CPU | 2 核 |
| 内存 | 2048 MB |
| 磁盘 | 20 GB |
| IP | （待填，Multipass 默认网段 `192.168.64.0/24`） |
| 创建时间 | （待填） |
| 最近核验 | （待填） |

## 2. SSH 连接

| 项 | 值 |
|---|---|
| 别名（`~/.ssh/config`） | `ubuntu-01` |
| 目标 | `ubuntu@<IP>` |
| 端口 | 22 |
| 认证方式 | ed25519 密钥（复用宿主 `~/.ssh/id_ed25519`） |
| 公钥已授权 | ❌ 否 |
| Host Key 指纹 | （待填：`ssh-keygen -lf /etc/ssh/ssh_host_ed25519_key.pub`） |
| 默认密码 | Multipass 镜像默认 `ubuntu` → **首次登录后立即改密码并装公钥** |

```bash
# 宿主侧一次性配好（填上真实 IP 后执行）
ssh-copy-id -i ~/.ssh/id_ed25519.pub ubuntu@<IP>
ssh -o BatchMode=yes ubuntu@<IP> 'echo OK && hostname && uptime'
```

## 3. 已装应用

| 软件 | 版本 | 用途 | 安装方式 | 备注 |
|---|---|---|---|---|
| （待采集） | | | | |

> 首次连上后，用 `memory/system-init.md` 的采集段自动填充本表。

## 4. 已部署服务

| 服务 | 类型 | 端口 | 目录 | systemd unit | 状态 | 健康检查 |
|---|---|---|---|---|---|---|
| （待采集） | | | | | | |

## 5. 中间件 / 数据库

| 组件 | 版本 | 数据目录 | 访问方式 | 状态 |
|---|---|---|---|---|
| （待采集） | | | | |

## 6. 端口占用

| 端口 | 占用者 | 协议 | 对外暴露 |
|---|---|---|---|
| 22 | sshd | TCP | 是 |
| （待采集） | | | |

## 7. 待办 / 已知问题

- [ ] 宿主安装 Multipass：`brew install --cask multipass`
- [ ] 创建实例：`multipass launch --name ubuntu-01 24.04`
- [ ] 扩容并重启生效
- [ ] 首次登录 → 改默认密码
- [ ] `ssh-copy-id` 装公钥 + 写 `~/.ssh/config` 别名
- [ ] 跑初始化剧本 `memory/system-init.md`
- [ ] 采集已装应用 / 服务 / 端口，回填本文件与 `machines.yaml`

## 8. 变更要点

> 只记录"现在和最初配的不一样的地方"，不写操作流水。

- （暂无）
