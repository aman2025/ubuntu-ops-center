# 场景：服务日常运维

> 面向 Ubuntu 实例的日常操作手册。规范见 [`../CLAUDE.md` §7](../CLAUDE.md)。

---

## 1. 服务状态

```bash
systemctl status <svc>                     # 完整状态 + 最近日志
systemctl is-active <svc>                  # active/inactive（脚本判据）
systemctl is-enabled <svc>                 # enabled/disabled
systemctl list-units --type=service --state=running --no-pager
systemctl list-units --failed              # 所有失败的
systemctl cat <svc>                        # 看实际生效的 unit（含 drop-in）
systemctl show <svc> -p MainPID,MemoryCurrent,CPUUsageNSec
```

---

## 2. 启停

```bash
sudo systemctl start <svc>
sudo systemctl stop <svc>
sudo systemctl restart <svc>
sudo systemctl reload <svc>                # 平滑重载，优先于 restart
sudo systemctl enable --now <svc>          # 开机自启 + 立即启动
sudo systemctl disable <svc>
```

**改了 unit 文件必须**：

```bash
sudo systemctl daemon-reload
sudo systemctl restart <svc>
```

---

## 3. 日志

```bash
journalctl -u <svc> -f                             # 实时跟踪
journalctl -u <svc> -n 200 --no-pager              # 最近 200 行
journalctl -u <svc> --since "1 hour ago"           # 时间范围
journalctl -u <svc> -p err                         # 只看错误
journalctl -u <svc> --since "10 min ago" -o cat    # 纯文本（不带元数据头）
journalctl -u <svc> --since today | grep -i timeout
journalctl _PID=<PID>                              # 按 PID 跟
journalctl --disk-usage
journalctl --vacuum-time=7d                        # 只留 7 天
```

**服务没日志时**，检查 unit 里的 `StandardOutput` / `StandardError`；
nginx 在 `/var/log/nginx/`，应用自己的日志在 `/opt/apps/<app>/shared/` 或 `/var/log/<app>/`。

---

## 4. 端口与占用

```bash
ss -tulnp                          # 所有监听端口 + 进程
ss -tulnp | grep :3000             # 找占 3000 的
ss -tn state established            # 已建立的连接
lsof -i :3000                      # 同上（老办法）
lsof -p <PID>                      # 进程打开了什么
```

**处理端口冲突**：

```bash
# 1. 找到占用进程
sudo ss -tulnp | grep :3000
# 2. 确认是这个服务再停
sudo systemctl stop <svc>
# 3. 或者改服务端口，改完 daemon-reload + restart
```

---

## 5. 资源

```bash
free -h                             # 内存
uptime                             # 负载（1/5/15 分钟）
ps aux --sort=-%mem | head -10     # 内存 TOP10
ps aux --sort=-%cpu | head -10     # CPU TOP10
df -h                              # 磁盘
du -sh /var/log/* | sort -h | tail # 日志占用
dmesg -T | tail -50                # 内核日志
dmesg -T | grep -i "killed process" # OOM 记录
```

---

## 6. 定时任务

```bash
crontab -l                          # 当前用户
sudo crontab -l -u root
crontab -e                          # 编辑
# 系统级放 /etc/cron.d/（属主 root，权限 644，不要带 . 扩展名）
systemctl list-timers --all         # systemd timer
```

**cron 环境变量极简**：cron 里没有 `PATH`、`HOME`，脚本里要用绝对路径，
并显式 `source /opt/apps/<app>/shared/.env`。

```bash
# /etc/cron.d/backup  (644 root:root)
0 3 * * * app /usr/local/bin/backup.sh >> /var/log/backup.log 2>&1
```

---

## 7. 防火墙

```bash
sudo ufw status verbose
sudo ufw allow 22/tcp
sudo ufw allow 443/tcp
sudo ufw deny 3306/tcp
sudo ufw delete allow 3306/tcp
sudo ufw enable
```

> ⚠️ 先放行 22 再 `ufw enable`。

---

## 8. Docker 运维

```bash
docker ps -a --format "table {{.Names}}\t{{.Status}}\t{{.Ports}}"
docker logs -f --tail 100 <c>
docker exec -it <c> bash
docker stats --no-stream
docker inspect <c> | jq '.[0].State'
docker compose up -d
docker compose logs -f
docker compose ps
docker compose restart <svc>
docker compose down                 # 停止并移除容器
docker system df
docker system prune -a --volumes    # ⚠️ 危险
```

---

## 9. 备份

```bash
# 目录备份
sudo tar czf /backup/<app>-$(date +%F).tar.gz /opt/apps/<app>
sudo ls -lh /backup/

# 数据库备份
sudo -u postgres pg_dump appdb | gzip > /backup/appdb-$(date +%F).sql.gz
mysqldump -u root -p appdb | gzip > /backup/appdb-$(date +%F).sql.gz

# 恢复
gunzip -c /backup/appdb-2026-12-02.sql.gz | sudo -u postgres psql appdb

# 定时（放 /etc/cron.d/backup，644 root:root）
0 3 * * * root /usr/local/bin/backup.sh >> /var/log/backup.log 2>&1
```

---

## 10. 安全检查

```bash
# 最近登录
last -20
lastb -20                              # 失败登录
sudo journalctl _UID=0 --since "7 days ago"   # root 动过的操作

# 监听端口全览
sudo ss -tulnp

# 用户与家目录
cat /etc/passwd | awk -F: '$3>=1000 && $3<65534'
sudo ls -la /home

# crontab 全量
sudo crontab -l -u root; for u in $(awk -F: '$3>=1000 && $3<65534{print $1}' /etc/passwd); do echo "== $u"; sudo crontab -l -u $u; done
```

---

## 11. 变更后回写台账

任何一次运维动作之后，按这个顺序回写：

1. `inventory/machines.yaml` → 对应实例的 `services` / `apps` / `open_ports` / `last_verified`
2. `inventory/hosts/<id>.md` → 第 4 节（服务）、第 6 节（端口）、第 8 节（变更要点）
3. 只写**结果**，不写"什么时候敲了哪条命令"
