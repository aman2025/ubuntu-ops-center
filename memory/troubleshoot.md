# 场景：故障排查手册

> 面向 Ubuntu 实例。按症状分类，每条都给出**排查顺序**和**判据**。

**怎么执行**：下面的命令都跑在实例里。在宿主上执行时，整块放进一条 ssh：

```bash
cat > /tmp/check.sh <<'EOS'
systemctl status myapp
journalctl -u myapp -n 100 --no-pager
ss -tulnp | grep 3000
EOS
ssh ubuntu-01 'bash -s' < /tmp/check.sh
```

不要一条一条开 ssh——那样"上一次的输出"下一条就看不到了。

---

## 0. 通用排查顺序

```bash
# 1. 服务在不在
systemctl status <svc>

# 2. 最近报了什么
journalctl -u <svc> -n 100 --no-pager

# 3. 端口在不在听
ss -tulnp | grep <port>

# 4. 本地能不能通
curl -v http://127.0.0.1:<port>

# 5. 资源够不够
df -h && free -h && uptime

# 6. 防火墙挡没挡
sudo ufw status verbose

# 7. 内核层面有没有异常
dmesg -T | tail -30
```

---

## 1. SSH 连不上

### 症状：连接超时或拒绝

```bash
# 1. 网络层
ping -c 3 <IP>              # 不通 → 网络/路由问题
nc -zv <IP> 22              # 不通 → sshd 没起 或 防火墙挡

# 2. 实例内（如果还能进）
sudo systemctl status ssh
sudo ss -tulnp | grep :22
sudo ufw status verbose      # 忘了放行 22 是最常见原因

# 3. 客户端侧
ssh -v ubuntu-01 2>&1 | grep -iE 'offering|can continue|denied|refused|timed out'
```

### 症状：Permission denied (publickey)

```bash
# 客户端侧确认用的是哪把钥匙
ssh -v ubuntu@<IP> 2>&1 | grep -iE 'offering|identity file'
ssh -G ubuntu-01 | grep identityfile

# 实例侧确认 authorized_keys
ls -la ~/.ssh/authorized_keys        # 权限必须 600，目录 700
cat ~/.ssh/authorized_keys | ssh-keygen -lf -   # 指纹比对
```

### 症状：把自己锁在外面了

```bash
# 兜底通道（宿主执行）
multipass console ubuntu-01
# 控制台里回滚配置
sudo cp /etc/ssh/sshd_config.bak.<时间戳> /etc/ssh/sshd_config
sudo sshd -t && sudo systemctl restart ssh
```

> 见 [`ssh-connect.md`](ssh-connect.md) §3 防呆段。

---

## 2. 服务起不来

```bash
systemctl status <svc>                    # 看 exit code 和最后的错误
journalctl -u <svc> -n 200 --no-pager
journalctl -u <svc> -p err --no-pager

# 常见 exit code
# 1  = 应用自身抛错 → 看日志里的 stack trace
# 2  = 命令行/用法错误
# 203 = systemd 单元文件语法错误 → systemd-analyze verify <unit>
# 226 = 路径不存在 → WorkingDirectory/ExecStart 路径错

# 校验 unit
sudo systemd-analyze verify /etc/systemd/system/<svc>.service
cat /opt/apps/<app>/current/VERSION      # 确认指向的版本存在
```

**排查清单**：

| 检查 | 命令 |
|---|---|
| unit 路径 | `systemctl cat <svc>` 看真实加载的文件 |
| `ExecStart` 文件在不在 | `ls -l $(systemctl show -p ExecStart --value <svc> \| awk '{print $2}')` |
| `WorkingDirectory` 在不在 | `ls -ld /opt/apps/<app>/current` |
| 软链有没有断 | `readlink -f /opt/apps/<app>/current` |
| `.env` 能不能读 | `sudo -u app test -r /opt/apps/<app>/shared/.env && echo ok` |
| 端口被占 | `ss -tulnp \| grep <port>` |
| 权限 | `namei -l /opt/apps/<app>/current/server.js` |

---

## 3. 磁盘满

```bash
df -h                                     # 谁满了
sudo du -sh /var/* | sort -h | tail
sudo du -sh /var/log/* | sort -h | tail
```

### 常见清理

```bash
# systemd 日志
sudo journalctl --disk-usage
sudo journalctl --vacuum-time=1d

# 大日志文件（先看清楚是什么再清）
sudo find /var/log -type f -size +500M -exec ls -lh {} \;
sudo truncate -s 0 /var/log/huge.log        # 清空（先确认没人写）

# Docker（⚠️ 会删未使用的镜像/卷/网络）
docker system df
docker system prune -f
docker volume ls                            # 确认卷再 prune --volumes

# 日志轮转
sudo logrotate -f /etc/logrotate.conf
```

### 防止复发

在应用日志里加轮转配置 `/etc/logrotate.d/<app>`：

```
/opt/apps/<app>/shared/*.log {
    daily
    rotate 14
    compress
    delaycompress
    missingok
    notifempty
    copytruncate
}
```

---

## 4. 内存不足 / 被 OOM Kill

```bash
free -h
ps aux --sort=-%mem | head -10
dmesg -T | grep -iE 'killed process|out of memory'   # 确认是不是被 OOM 杀
cat /sys/fs/cgroup/memory.max 2>/dev/null              # cgroup 限制
```

**处置**：

```bash
# 1. 加 swap（Ubuntu 实例常用）
sudo fallocate -l 2G /swapfile
sudo chmod 600 /swapfile
sudo mkswap /swapfile
sudo swapon /swapfile
echo '/swapfile none swap sw 0 0' | sudo tee -a /etc/fstab

# 2. 调高 service 的内存上限
sudo systemctl edit <svc>
# [Service]
# MemoryMax=2G
# MemoryHigh=1500M

# 3. 找出内存泄漏进程
sudo -u app /opt/apps/<app>/current/scripts/heapdump.sh   # 视项目而定
```

---

## 5. 负载高 / 变慢

```bash
uptime                                    # load average
ps aux --sort=-%cpu | head -10
top -H -p <PID>                          # 线程级，看哪个线程吃 CPU
iostat -x 1 5                            # 磁盘 IO（需 sysstat）
vmstat 1 5                               # 进程/IO/CPU 概况
```

**判读**：

| load | CPU | 结论 |
|---|---|---|
| 高 | 高 | CPU 瓶颈 → 找出高 CPU 进程 |
| 高 | 低 | IO 等待（磁盘慢）或 D 状态进程多 → `ps aux \| awk '$8~/D/'` |
| 高 | 低 | 内存不足在换页 → 看 `free -h` 和 `si/so` |

```bash
ps aux | awk '$8 ~ /D/'                  # 不可中断睡眠（卡 IO）
```

---

## 6. nginx 502 / 504 / 503

```bash
# 1. nginx 配置对不对
sudo nginx -t
sudo nginx -T | head -50

# 2. upstream 服务活着吗
sudo ss -tulnp | grep <port>
systemctl is-active <app>

# 3. 直连 upstream 测（绕过 nginx）
curl -v http://127.0.0.1:<port>/healthz

# 4. nginx 错误日志
sudo tail -50 /var/log/nginx/error.log
sudo tail -50 /var/log/nginx/access.log
```

| 状态码 | 含义 | 多半原因 |
|---|---|---|
| 502 | 网关错误 | upstream 没起来 / 端口错 / 被拒连 |
| 504 | 网关超时 | upstream 太慢 / 超时太短 |
| 503 | 服务不可用 | upstream 达到连接上限 / 服务在重启 |
| 413 | 请求体过大 | `client_max_body_size` 太小 |
| 429 | 限流 | `limit_req` 触发 |

**调超时**：

```nginx
proxy_read_timeout 120s;
proxy_connect_timeout 10s;
client_max_body_size 50m;
```

---

## 7. 前端白屏

```bash
# 1. index.html 能取到吗
curl -I http://127.0.0.1/ -H "Host: example.com"

# 2. 资源在不在
curl -s http://127.0.0.1/ | grep -oE '/assets/[^"]+' | head
ls /opt/apps/<app>-web/current/assets/

# 3. nginx 指向的软链对不对
readlink -f /opt/apps/<app>-web/current
```

**最常见原因**：旧 `index.html` 被缓存，指向了已经删掉的旧 hash 资源。
→ 修 nginx 的 `location = /index.html` 加 `Cache-Control: no-cache`。

---

## 8. 证书过期

```bash
sudo certbot certificates
echo | openssl s_client -connect example.com:443 -servername example.com 2>/dev/null \
  | openssl x509 -noout -dates
```

**续期**：

```bash
sudo certbot renew --dry-run        # 先试
sudo certbot renew
sudo systemctl reload nginx
sudo systemctl list-timers | grep certbot    # 确认自动续期定时器在
```

---

## 9. 时间不对（证书报错、任务错乱）

```bash
timedatectl                          # 看是否 synchronized
sudo timedatectl set-ntp true
timedatectl set-timezone Asia/Shanghai
timedatectl status
```

---

## 10. 排查记录纪律

- 排查过程中**每条命令的输出都要看**，不要"跑完就下一步"
- 找到根因后：① 修复 ② **验证** ③ 把这条踩坑写进本文件 ④ 回写台账
- 修不好要如实说"没解决，卡在 X"，不要谎报成功
