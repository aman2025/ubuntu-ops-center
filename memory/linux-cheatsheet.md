# Linux 常用命令速查（Ubuntu）

> 分类速查表。命令按「什么时候用得上」排序，最常用的在最前。

---

## 文件与目录

```bash
ls -la                      # 全部文件含隐藏，含权限属主大小
ls -lhS                     # 按大小倒序
ls -ltr                     # 按时间倒序（新的在下）
cd -                        # 回到上一个目录
pwd                         # 当前目录
mkdir -p a/b/c              # 递归建目录
cp -a src/ dst/             # 递归复制并保留属性
cp -i                       # 覆盖前询问
mv src dst                  # 移动/改名
rm -f                       # 强制删文件
rm -rf /path/               # 递归删目录 —— 执行前确认路径！
ln -s /real/path /link      # 建软链
readlink -f /link           # 软链指向的真实路径
realpath file               # 绝对路径
find . -name "*.log" -mtime -7    # 7 天内修改过的 log
find . -type f -size +100M        # 大于 100M 的文件
find /var/log -mtime +30 -delete  # 30 天前的日志清理
du -sh /var/log/*           # 各目录占用
du -sh --exclude=node_modules . # 排除大目录
df -h                       # 分区使用率
df -i                       # inode 使用率
tree -L 2 -d                # 目录树（限 2 层，只看目录）
```

## 查看与文本处理

```bash
cat file                   # 全文
less file                  # 分页（q 退出，/ 搜索）
head -n 50 file            # 前 50 行
tail -n 100 file           # 后 100 行
tail -f /var/log/syslog    # 实时跟踪
less +F file               # 跟随模式下自动切普通模式
grep -rn "keyword" .       # 递归搜索，带行号
grep -in "keyword" file    # 忽略大小写
grep -E "a|b|c" file       # 扩展正则
grep -v "exclude" file     # 反选
sed -n '10,20p' file       # 打印 10-20 行
sed -i 's/old/new/g' f     # 原地替换（改前先备份：sed -i.bak）
awk '{print $1}' file      # 第一列
awk -F: '{print $1}' /etc/passwd
cut -d: -f1,7 /etc/passwd  # 指定分隔符取列
sort file | uniq -c | sort -rn   # 去重计数并按频次排序
wc -l file                 # 行数
diff a b                   # 比较
diff -u a b                # 统一格式差异（更好读）
tee file                   # 管道输出同时写文件
column -t -s: file         # 对齐列
jq . data.json             # 美化 JSON
jq -r '.items[].name' d.json   # 取字段（raw 字符串）
base64 -w0 file            # base64
xxd file | head            # 十六进制查看
```

## 权限与用户

```bash
ls -l                      # 看 rwx 位
chmod 600 file             # rw-------
chmod 755 script.sh        # rwxr-xr-x
chmod +x script.sh         # 加执行位
chown user:group file      # 改属主属组
chown -R user:group dir/   # 递归
umask                      # 默认掩码
id                         # 当前用户信息
whoami                     # 当前用户名
sudo -l                    # 我能用什么 sudo
visudo                     # 安全编辑 sudoers（别用 vi 直接改）
useradd -m -s /bin/bash svc # 建用户并给家目录
usermod -aG group user     # 加到附加组
passwd user                # 改密码
chage -l user              # 看密码有效期
```

## 进程

```bash
ps aux                     # 所有进程
ps aux --sort=-%mem | head -10   # 按内存排序
top / htop                 # 实时资源
kill <PID>                 # 优雅终止（SIGTERM）
kill -9 <PID>              # 强制杀
pkill -f "node server.js"  # 按命令行匹配杀
killall node
jobs                       # 当前 shell 的后台任务
fg / bg                    # 前后台切换
nohup cmd > out.log 2>&1 & # 脱离终端运行
disown %1                  # 从 shell 任务表移除
lsof -i :3000              # 谁占用了 3000 端口
lsof -p <PID>              # 进程打开了哪些文件
pgrep -a -f pattern        # 找 PID 并显示完整命令行
watch -n 2 'cmd'           # 每 2 秒跑一次
```

## systemd 服务

```bash
systemctl status <svc>             # 状态（含最近日志）
systemctl start|stop|restart <svc>
systemctl reload <svc>             # 平滑重载（优先于 restart）
systemctl enable <svc>             # 开机自启
systemctl disable <svc>
systemctl enable --now <svc>       # 开机自启 + 立即启动
systemctl is-active <svc>          # 期望 active（退出码 0）
systemctl is-enabled <svc>         # 期望 enabled
systemctl cat <svc>                # 看 unit 实际内容+来源路径
systemctl list-units --type=service --state=running
systemctl list-units --failed
systemctl daemon-reload            # 改完 unit 文件必执行
systemctl edit <svc>               # 安全改 unit（写 drop-in）

# 日志
journalctl -u <svc> -f             # 实时跟
journalctl -u <svc> --since "1 hour ago"
journalctl -u <svc> -n 200 --no-pager
journalctl -u <svc> -p err         # 只看错误级
journalctl --disk-usage
journalctl --vacuum-time=7d        # 只保留 7 天日志
journalctl -b -p err               # 本次开机以来的错误
```

## 网络

```bash
ip -4 addr show             # 本机 IPv4
ip -4 a | grep inet         # 只要 IP 行
ip route                   # 路由表
ip link                    # 网卡状态
ss -tulnp                  # 监听端口 + 占用进程（ss 取代 netstat）
ss -tn state established    # 已建立的连接
ping -c 4 host
traceroute host
dig example.com            # DNS 查询
host example.com
nslookup example.com
curl -I https://x.com       # 只看响应头
curl -fsS -o /dev/null -w '%{http_code}\n' https://x.com   # 只看状态码
curl -fsSL https://x.com/install.sh -o /tmp/i.sh   # 下载（不执行）
nc -zv host 22             # 测端口通不通
wget https://x.com/file
mtr host                   # 持续 ping + 路由
```

## 软件包

```bash
sudo apt update
sudo apt upgrade
sudo apt install -y <pkg>
sudo apt remove <pkg>          # 保留配置
sudo apt purge <pkg>           # 连配置一起删
sudo apt autoremove
apt-cache search <kw>
apt-cache policy <pkg>         # 看可用版本
apt list --installed | grep <pkg>
dpkg -l | grep <pkg>
dpkg -L <pkg>                  # 包装了哪些文件
dpkg -S /usr/bin/xxx           # 反查文件属于哪个包
sudo apt-get install -y ./local.deb

snap list
snap install <name>
snap refresh --all
sudo add-apt-repository ppa:<ppa>
pipx list
pipx install <tool>
python3 -m venv .venv && source .venv/bin/activate
npm ls -g
nvm ls && nvm use 22
```

## 磁盘与文件系统

```bash
lsblk                      # 块设备
lsblk -f                   # 带文件系统类型和挂载点
sudo fdisk -l              # 分区表
sudo parted /dev/sdX print
sudo mkfs.ext4 /dev/sdX1   # 格式化（不可逆！）
sudo mount /dev/sdX1 /mnt
sudo umount /mnt
sudo fsck -y /dev/sdX1     # 检查修复（必须先卸载）
sudo swapon --show
sudo swapon /swapfile && sudo swapon -a
```

## 压缩与传输

```bash
tar czf archive.tar.gz dir/      # 打包 gzip
tar xzf archive.tar.gz -C /opt/  # 解包
tar tf archive.tar.gz             # 查看内容不解包
zip -r a.zip dir/
unzip a.zip
rsync -avz --progress src/ dst/          # 增量同步（保留属主权限）
rsync -avz --delete src/ dst/            # 目标端删除多余文件
rsync -avz --exclude 'node_modules' --exclude '.git' src/ dst/
scp file host:/path/
scp -r dir/ host:/path/
rsync -avz -e 'ssh -p 2222' src/ host:/path/
```

## 定时任务

```bash
crontab -e                  # 编辑当前用户 cron
crontab -l                  # 查看
crontab -r                  # 删除（谨慎）
# /etc/cron.d/ 放的是系统级，注意权限要 644 且属主 root
# 格式：分 时 日 月 周 命令
0 3 * * * /usr/local/bin/backup.sh >> /var/log/backup.log 2>&1

systemctl list-timers                   # 看 systemd timer
systemctl enable --now mytimer.service
```

## 防火墙

```bash
sudo ufw status verbose
sudo ufw allow 22/tcp
sudo ufw allow 3000/tcp
sudo ufw deny 3000/tcp
sudo ufw delete allow 3000/tcp
sudo ufw enable
sudo ufw disable
sudo nft list ruleset           # 低层规则
sudo iptables -L -n -v          # 传统规则
```

## Docker

```bash
docker ps -a
docker ps -a --format "table {{.Names}}\t{{.Status}}\t{{.Ports}}"
docker images
docker logs -f --tail 100 <container>
docker exec -it <container> bash
docker inspect <container> | jq '.[0].State'
docker system df
docker system prune -a         # 清理未使用（不可逆，慎）
docker compose up -d
docker compose logs -f
docker compose restart <svc>
docker compose down            # 停止并移除容器
```

## Nginx

```bash
sudo nginx -t                  # 配置语法校验（改完必跑）
sudo systemctl reload nginx    # 平滑重载（不中断）
sudo systemctl status nginx
sudo tail -f /var/log/nginx/error.log
sudo tail -f /var/log/nginx/access.log
sudo nginx -T                  # 导出完整生效配置
```

## 编码 / 环境变量

```bash
env | grep -i proxy
export K=V
echo $PATH
source ~/.bashrc
alias ll='ls -la'
history | grep cmd
set -euo pipefail              # 严格模式（脚本用）
```

## 磁盘满应急

```bash
df -h                                    # 谁满了
du -sh /var/lib/* | sort -h | tail       # 大头在哪
sudo du -sh /var/log/*                   # 日志占多少
sudo journalctl --vacuum-time=1d         # 清 systemd 日志
sudo find /var/log -type f -size +500M -exec ls -lh {} \;   # 找出大日志文件
sudo truncate -s 0 /var/log/huge.log      # 清空大文件（先确认没人用）
# Docker 撑爆磁盘
docker system df
docker system prune -a --volumes          # 危险，先确认
```

## 内存 / 负载排查

```bash
free -h
ps aux --sort=-%mem | head -10
ps aux --sort=-%cpu | head -10
top -H -p <PID>                    # 线程级 CPU
cat /proc/<PID>/status | grep VmRSS
cat /proc/meminfo | head
uptime                               # load average: 1/5/15 分钟负载
dmesg -T | tail -50                 # 内核日志（OOM 会在里面）
dmesg -T | grep -i "killed process"
```

## 排查顺序（通用）

```bash
# 1. 服务状态
systemctl status <svc>
# 2. 最近日志
journalctl -u <svc> -n 100 --no-pager
# 3. 端口有没有在听
ss -tulnp | grep <port>
# 4. 本地 curl 通不通
curl -v http://127.0.0.1:<port>
# 5. 资源够不够
df -h && free -h && uptime
# 6. 防火墙挡没挡
sudo ufw status
```
