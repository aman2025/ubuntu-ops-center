# 设计说明与上线路线图

> 最后更新：2026-12-02 · 对应 `CLAUDE.md` v1

---

## 1. 目标

把 `Learn/ubuntu/` 做成一个**全自动、可追踪的 AI 自动化运维控制中心**：

- Claude Code 作为运维代理，通过终端命令完成 Ubuntu 的安装、连接、部署、运维
- 每台 Ubuntu 的**当前状态**有据可查（台账）
- 常用场景与命令沉淀成剧本，随用随查（memory）
- 规范先于实现，脚本只是规范的执行体

### 非目标（明确不做）

- 不做监控告警平台、不做 CI/CD、不做配置管理数据库
- 不把宿主机或与本体系无关的机器纳入台账
- 不引入对宿主机系统级设置的自动改动

---

## 2. 关键决策（含被否掉的方案）

| 决策 | 选择 | 否决的替代方案 | 原因 |
|---|---|---|---|
| Ubuntu 承载方式 | **Multipass（Server 无 GUI）** | UTM / VMware Fusion / VirtualBox / Docker | UTM 图形友好但 CLI 脚本化弱；VMware/Fusion 授权与体积重；Docker 隔离弱、不是真 VM。Multipass 有 `multipass` CLI 且天然无 GUI，适合纯 SSH 运维 |
| 运维入口 | **原生 `ssh` + Ubuntu 原生命令** | `multipass ssh` / `multipass exec` | 自带命令不产生可审计的登录记录、无法复用 `~/.ssh/config` 跳板与密钥策略。`multipass` 命令仅限实例生命周期管理 |
| 台账形态 | **结果态**（现在是什么配置/装了什么/跑着什么） | 变更流水 / CHANGELOG | 流水信息量大、可读性差，实际排查时用不上。变更要点只在单台台账里留一小段 |
| 台账范围 | **只记 Ubuntu 实例** | 连带记录宿主机和其它机器 | 混入无关机器会让台账失焦，也容易被误当成待运维目标 |
| 事实源 | **`machines.yaml`（机器可读）** | 只用 markdown 台账 | Markdown 是给人看的，脚本无法消费；YAML 是给机器看的，Markdown 由它派生 |
| 凭据处理 | **写步骤、不落盘、不代执行** | 密码进文件 / 直接改远端 sshd | 密码落盘即泄露；改 SSH 认证有把自己锁死的风险，必须由人确认时点 |
| 交付节奏 | **P0 文档先行，P2/P3 自动化后置** | 一上来就写脚本 | 规范没稳定就脚本化，会把错误的理解固化进代码 |
| 危险操作 | **先说明影响范围再执行** | 直接跑 | 删数据、改防火墙、改 SSH 认证属于不可逆或难回滚操作 |
| 远端执行模型 | **一次 ssh = 一个事务**（探测 + 动作 + 断言写在一起） | tmux/screen 保持远端会话 | 远端 shell 无状态，`cd` 只活在单条命令里；tmux 会话重启即灭、`capture-pane` 无退出码 |
| 命令改写 | **不自动改写**，路径由显式参数给 | PreToolUse hook 注入 `cd` | 隐式改写会让人看到的命令和实际执行的不一致，破坏可审计性 |
| 台账内容 | **只记重启后成立的持久态** | 连会话态一起记（cwd/running/PID） | 会话态重启即失效，写进去第二天就不准 |

### 目录形态

```
Learn/ubuntu/
├── CLAUDE.md              规则 + 规范 + 命令速查（每次会话自动加载）
├── README.md              人类入口
├── inventory/
│   ├── machines.yaml      单一事实源（机器可读）
│   └── hosts/<id>.md      单实例台账（人读）
├── memory/                场景剧本 + 命令速查
├── scripts/               自动化脚本（当前只有契约）
└── docs/PLAN.md           本文件
```

---

## 3. 上线路线图

| 阶段 | 内容 | 前置 | 状态 |
|---|---|---|---|
| **P0** | CLAUDE.md / 台账 / memory / 命令速查 | — | ✅ 完成 |
| **P1** | 装 Multipass → 建 `ubuntu-01` → 改默认密码 → 装公钥 → 写 SSH 别名 → 跑初始化剧本 | 宿主机 `brew install --cask multipass` | ⏳ 待执行 |
| **P2** | `scripts/` 五个脚本 + `Makefile` 入口 | P1 至少一台实例可连 | ⏳ 待实现（契约见 `scripts/README.md`） |
| **P3** | 运维 Skill `~/.claude/skills/ubuntu-ops/`，把常用场景封装成可调用 Skill | P2 脚本就位 | ⏳ 待实现 |
| **P4** | `doctor.sh` 定时巡检 + 报告 | P2 | ⏳ 待实现 |

**贯穿原则**：P2/P3/P4 只是把 P0 已写清的规范脚本化，不引入新语义。
**规范永远先写在 `CLAUDE.md` 和 `memory/`，脚本只是它的执行体。**

---

## 4. 待决事项

- [ ] 实例角色划分（web / db / dev / worker 各几台）
- [ ] 单台实例的资源规格基线（CPU/内存/磁盘）
- [ ] 是否需要桥接网络让局域网直连实例（默认 Multipass 为 NAT，仅宿主可访问）
- [ ] 是否需要多机 SSH 互信（实例之间互访）
- [ ] 端口分配表是否需要按实例隔离

---

## 5. 已知的坑（踩过的记这里）

| 现象 | 原因 | 处理 |
|---|---|---|
| 实例只宿主能访问 | Multipass 默认 NAT | 需要局域网直连就 `--network bridged` 启动 |
| Multipass 磁盘扩容后容量没变 | `multipass set disk` 需停机才生效 | `multipass stop` → `set` → `start` |
| `ssh` 卡在密码提示 | 密钥未授权 | 加 `-o BatchMode=yes` 让它立刻失败，别让会话卡死 |
| 改完 sshd 连不上 | 配置错误或服务没 reload | `sshd -t` 先校验；用 `multipass console` 兜底 |
| 多条 ssh 命令之间"状态丢了" | 每次 ssh 都是新 shell，cwd/env 不继承 | 合成一条 ssh，用 `set -euo pipefail` + 显式 `cd`（见 CLAUDE.md §3.4） |
