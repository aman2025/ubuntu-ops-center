# memory —— 常用场景剧本与命令速查

> 这里放**能直接照着做**的东西：场景剧本（怎么办）+ 命令速查（敲什么）。
> 规范和铁律在 [`../CLAUDE.md`](../CLAUDE.md)，这里是它的操作层。

## 索引

| 文件 | 场景 | 什么时候看 |
|---|---|---|
| [`multipass-install.md`](multipass-install.md) | macOS 下载安装 Multipass、拉 Ubuntu 镜像 | 宿主还没装 Multipass / 要新建实例 |
| [`system-init.md`](system-init.md) | 新 Ubuntu 实例一次性初始化 | 实例刚建好，还没做任何配置 |
| [`ssh-connect.md`](ssh-connect.md) | SSH 连接与密钥授权 | 要连上某台实例、或要改 SSH 认证 |
| [`install-software.md`](install-software.md) | 在 Ubuntu 内安装软件 | 要装 apt/snap/上游源的软件 |
| [`deploy-backend.md`](deploy-backend.md) | 部署后端服务 | 要发布 Node/Python/Java 后端 |
| [`deploy-frontend.md`](deploy-frontend.md) | 部署前端站点 | 要发布静态站 / SPA |
| [`service-ops.md`](service-ops.md) | 服务日常运维 | 启停、看日志、看端口、看资源 |
| [`troubleshoot.md`](troubleshoot.md) | 故障排查手册 | 服务起不来 / 磁盘满 / 变慢 / 连不上 |
| [`linux-cheatsheet.md`](linux-cheatsheet.md) | Linux 常用命令速查 | 手边要敲命令、想不起语法 |

## 通用前缀

```bash
# 宿主机 → 实例（别名来自 ~/.ssh/config）
ssh ubuntu-01 '<命令>'

# 远程提权
ssh ubuntu-01 'sudo <命令>'

# 传文件
scp <本地文件> ubuntu-01:/tmp/
rsync -avz --progress <本地目录>/ ubuntu-01:/opt/apps/<app>/releases/<版本>/

# 一次性执行多行脚本
ssh ubuntu-01 'bash -s' < ./local-script.sh
```

## 使用约定

1. 剧本里的命令**都假定在实例内执行**（`ssh ubuntu-01` 之后），除非明确标注"宿主执行"
2. 剧本里的 `apt install` 段落**先问用户再执行**（包名 / 来源 / 用途 / 是否服务）
3. 每个剧本结尾都有「完成后回写台账」清单 —— **先问用户记哪几条，同意后再写**；重复的、不重要的不记
4. 遇到剧本没覆盖的情况，把新套路补进对应剧本，别只在对话里解决

## 🔴 一条铁律：一次 ssh = 一个事务

`ssh ubuntu-01 'cmd'` 每次都是**全新的远程 shell**，用完即销毁。
`cd` 只活在当前这条命令里，下一条 ssh 回到 `$HOME`。

所以：**能一条 ssh 做完的事，不要拆成多条。** 需要多步就写成一个脚本：

```bash
ssh ubuntu-01 'bash -s' < ./step.sh
```

细节见 [`ssh-connect.md`](ssh-connect.md) 第 8 节，规范见 [`../CLAUDE.md`](../CLAUDE.md) §3.4。
