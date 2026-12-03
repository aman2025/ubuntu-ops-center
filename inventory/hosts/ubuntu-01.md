# ubuntu-01

> 第一台 Ubuntu 实例。**已创建**（2026-12-03）。
> 本文件也是新实例的模板：复制后改 id、IP 即可。

**记录原则**：只写"重启后依然成立"的事实。运行状态请现场用命令查，不要抄进来。
**写入前先问**：先说"准备记哪几条"，用户同意再改；已有的、没变化的不重复记。

## 1. 基本信息

| 项 | 值 |
|---|---|
| id | `ubuntu-01` |
| 状态 | `created` |
| 用途 | （待定：web / db / dev / worker / 测试） |
| 承载方式 | Multipass，装在宿主机 M5 MacBook Air 上 |
| 系统 | Ubuntu 24.04.5 LTS Server（无桌面） |
| 配置 | 2 核 / 4096 MB / 20 GB |
| IP | `192.168.252.2`（实测网段 `192.168.252.0/24`） |
| 创建时间 | 2026-12-03 15:20（+08:00） |

## 2. SSH

| 项 | 值 |
|---|---|
| 别名 | `ubuntu-01`（写在宿主 `~/.ssh/config`） |
| 登录 | `ubuntu@192.168.252.2`，端口 22 |
| 认证 | ed25519 密钥，复用宿主 `~/.ssh/id_ed25519` |
| 公钥已授权 | ✅ 是（2026-12-03，经 `multipass exec` 引导写入） |
| Host Key 指纹 | `SHA256:TRNx3wHFNws5gb/VE/o7NfPF7vT78jaj1ksrjpKcuig` |
| 默认密码 | 自定义云镜像无默认密码，只接受公钥登录 |

```bash
# 无默认密码，公钥经 multipass exec 引导写入（引导例外，宿主上执行）
multipass exec ubuntu-01 -- bash -c 'mkdir -p ~/.ssh; chmod 700 ~/.ssh; echo "<公钥内容>" >> ~/.ssh/authorized_keys; chmod 600 ~/.ssh/authorized_keys'
ssh -o BatchMode=yes ubuntu-01 'echo OK && hostname'
```

## 3. 已装软件

| 软件 | 版本 | 用途 |
|---|---|---|
| （待采集） | | |

> 第一次连上后，用 `memory/system-init.md` 的采集段自动填。

## 4. 已部署服务

| 服务 | 端口 | 目录 | systemd unit | 开机自启 | 健康检查 |
|---|---|---|---|---|---|
| （待采集） | | | | | |

> "开机自启"填 `enabled` / `disabled`，是持久配置，可以记。
> 服务此刻有没有在跑不要记——`systemctl status <unit>` 现场看。

## 5. 数据库 / 中间件

| 组件 | 版本 | 数据目录 | 访问方式 |
|---|---|---|---|
| （待采集） | | | |

## 6. 端口占用

| 端口 | 谁在用 | 对外暴露 |
|---|---|---|
| 22 | sshd | 是 |
| （待采集） | | |

## 7. 待办

- [x] 装 Multipass：`brew install --cask multipass`（实际用官方 pkg 1.17.2 安装）
- [x] 建实例：本地镜像 + `file://` 创建，规格 2C/4G/20G
- [x] 公钥授权：无默认密码，经 `multipass exec` 引导写入（2026-12-03）
- [ ] 跑 `memory/system-init.md` 初始化
- [ ] 采集软件 / 服务 / 端口，**先问用户**再回填本文件和 `machines.yaml`

## 8. 变更要点

> 只记"和最初配置不一样的地方"，不写操作流水。

- 镜像：USTC 镜像站 `noble-server-cloudimg-arm64.img`，sha256 与官方一致（`50e24e1f...`）
- 实测网段 `192.168.252.0/24`
- Multipass 1.17.2；默认镜像索引拉取超时 10s，会回落到缓存
