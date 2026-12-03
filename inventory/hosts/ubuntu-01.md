# ubuntu-01

> 第一台 Ubuntu 实例。**尚未创建**（宿主还没装 Multipass）。
> 本文件也是新实例的模板：复制后改 id、IP 即可。

**记录原则**：只写"重启后依然成立"的事实。运行状态请现场用命令查，不要抄进来。
**写入前先问**：先说"准备记哪几条"，用户同意再改；已有的、没变化的不重复记。

## 1. 基本信息

| 项 | 值 |
|---|---|
| id | `ubuntu-01` |
| 状态 | `not-created` |
| 用途 | （待定：web / db / dev / worker / 测试） |
| 承载方式 | Multipass，装在宿主机 M5 MacBook Air 上 |
| 系统 | Ubuntu 24.04 LTS Server（无桌面） |
| 配置 | 2 核 / 4096 MB / 20 GB |
| IP | （待填，Multipass 默认网段 `192.168.64.0/24`） |
| 创建时间 | （待填） |

## 2. SSH

| 项 | 值 |
|---|---|
| 别名 | `ubuntu-01`（写在宿主 `~/.ssh/config`） |
| 登录 | `ubuntu@<IP>`，端口 22 |
| 认证 | ed25519 密钥，复用宿主 `~/.ssh/id_ed25519` |
| 公钥已授权 | ❌ 否 |
| Host Key 指纹 | （待填） |
| 默认密码 | 官方镜像默认 `ubuntu` → **首次登录后立刻改掉并装公钥** |

```bash
# 填好真实 IP 后执行（宿主上）
ssh-copy-id -i ~/.ssh/id_ed25519.pub ubuntu@<IP>
ssh -o BatchMode=yes ubuntu@<IP> 'echo OK && hostname'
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

- [ ] 装 Multipass：`brew install --cask multipass`
- [ ] 建实例：`multipass launch --name ubuntu-01 24.04`
- [ ] 扩容并重启生效
- [ ] 改默认密码
- [ ] 装公钥 + 写 SSH 别名
- [ ] 跑 `memory/system-init.md` 初始化
- [ ] 采集软件 / 服务 / 端口，**先问用户**再回填本文件和 `machines.yaml`

## 8. 变更要点

> 只记"和最初配置不一样的地方"，不写操作流水。

- （暂无）
