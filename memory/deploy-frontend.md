# 场景：部署前端站点

> 规范见 [`../CLAUDE.md` §7](../CLAUDE.md)。
> 核心思路：**构建产物不可变 + 软链原子切换 + nginx 静态托管**。

---

## 1. 目录约定

```
/opt/apps/<app>-web/
├── current -> releases/20261202-143000
├── releases/
│   ├── 20261202-143000/
│   └── 20261128-091500/
└── shared/
```

```bash
sudo mkdir -p /opt/apps/<app>-web/{releases,shared}
sudo chown -R app:app /opt/apps/<app>-web
```

---

## 2. 宿主：构建

```bash
cd /path/to/frontend

# Node 版本必须和构建机一致（否则可能产物不一致）
node -v                       # 记录到 VERSION

# 用锁文件，可复现
npm ci                        # 不要 npm install

# 或 pnpm / yarn
# pnpm install --frozen-lockfile
# yarn install --frozen-lockfile

npm run build                 # 产物通常在 dist/

# 校验产物存在且非空
ls -la dist/ | head
test -f dist/index.html && echo "build OK"
```

**版本标记**：

```bash
VERSION=$(date +%Y%m%d-%H%M%S)
SHA=$(git rev-parse --short HEAD 2>/dev/null || echo nogit)
echo "$VERSION-$SHA" > dist/VERSION
```

---

## 3. 上传 + 原子切换

```bash
# 3.1 传到新 release 目录（用 rsync 增量，注意 --delete 只作用于目标新目录）
ssh ubuntu-01 "sudo mkdir -p /opt/apps/<app>-web/releases/$VERSION && \
               sudo chown -R app:app /opt/apps/<app>-web/releases/$VERSION"

rsync -avz --delete --exclude '.git' --exclude 'node_modules' \
  dist/ ubuntu-01:/opt/apps/<app>-web/releases/$VERSION/

# 3.2 切软链 → 校验 nginx → 重载 → 断言，一次 ssh 做完
cat > /tmp/frontend.sh <<EOS
set -euo pipefail
ln -sfn /opt/apps/<app>-web/releases/$VERSION /opt/apps/<app>-web/current
ls -l /opt/apps/<app>-web/current
sudo nginx -t
sudo systemctl reload nginx
curl -fsS -o /dev/null -w 'http=%{http_code}\n' http://127.0.0.1/
EOS
ssh ubuntu-01 'bash -s' < /tmp/frontend.sh
```

> `mkdir` 和 `rsync` 之间必须分开执行（rsync 从宿主发起），这是唯一拆开的地方。

> `ln -sfn` 是原子操作：`current` 瞬间指向新版本，没有中间态，**不需要停服**。

---

## 4. nginx 配置模板

```nginx
server {
    listen 80;
    server_name example.com;
    root /opt/apps/<app>-web/current;
    index index.html;

    # 压缩
    gzip on;
    gzip_vary on;
    gzip_min_length 1024;
    gzip_types text/plain text/css application/javascript application/json image/svg+xml;

    # 安全响应头
    add_header X-Content-Type-Options nosniff always;
    add_header X-Frame-Options SAMEORIGIN always;
    add_header Referrer-Policy strict-origin-when-cross-origin always;

    # SPA history 路由回退
    location / {
        try_files $uri $uri/ /index.html;
    }

    # 带 hash 的构建产物：长缓存 + immutable
    location /assets/ {
        expires 1y;
        add_header Cache-Control "public, immutable";
        access_log off;
    }

    # index.html 不缓存，保证发版后立刻生效
    location = /index.html {
        add_header Cache-Control "no-cache, no-store, must-revalidate";
    }

    # 字体/图片等静态资源
    location ~* \.(jpg|jpeg|png|gif|svg|ico|woff2?)$ {
        expires 30d;
        access_log off;
    }
}
```

```bash
ssh ubuntu-01 'sudo nginx -t && sudo systemctl reload nginx'
```

> **关键**：`index.html` 不缓存，否则发版后用户拿到旧 HTML 指向已删除的旧 hash 资源 → 白屏。

---

## 5. HTTPS（Let's Encrypt）

```bash
sudo apt install -y certbot python3-certbot-nginx

# DNS 先解析到本机 IP，再签发
sudo certbot --nginx -d example.com -d www.example.com --agree-tos -m <email>

# 续期定时器（certbot 自带）
sudo systemctl status certbot.timer
sudo certbot renew --dry-run

# 签发后 certbot 会自动改 nginx 配置
sudo nginx -t && sudo systemctl reload nginx
```

**自动续期验证**（重载 nginx 不影响续期）：

```bash
sudo systemctl list-timers | grep certbot
```

---

## 6. 回滚

```bash
ssh ubuntu-01 'ls -lt /opt/apps/<app>-web/releases/'
ssh ubuntu-01 'ln -sfn /opt/apps/<app>-web/releases/<上一版> /opt/apps/<app>-web/current && \
               sudo nginx -t && sudo systemctl reload nginx'
```

> 回滚只切软链，**秒级完成**，不重新构建。

---

## 7. 清理旧版本

```bash
# 只保留最近 5 个版本
ssh ubuntu-01 'cd /opt/apps/<app>-web/releases && ls -dt */ | tail -n +6 | xargs -r rm -rf'
```

> 清理前先确认软链没指向要删的目录：`readlink -f /opt/apps/<app>-web/current`

---

## 8. 排查

```bash
ssh ubuntu-01 'sudo nginx -t'                              # 配置语法
ssh ubuntu-01 'curl -I http://127.0.0.1/ -H "Host: example.com"'  # 带 Host 头测
ssh ubuntu-01 'ls -l /opt/apps/<app>-web/current/ | head'  # 软链对不对
ssh ubuntu-01 'sudo tail -50 /var/log/nginx/error.log'
ssh ubuntu-01 'sudo tail -50 /var/log/nginx/access.log'
```

**白屏排查**：浏览器 F12 看 Network → 是 `index.html` 404 还是 `assets/xxx.js` 404？
后者 = 缓存策略错了（index.html 被缓存），改 nginx 的 `index.html` 缓存规则。

---

## 完成后回写清单

- [ ] `inventory/machines.yaml` → `services`（name=web / port=80 / path / status）
- [ ] `inventory/hosts/<id>.md` → 第 4 节「已部署服务」+ 第 8 节「变更要点」（记录当前版本）
- [ ] 记下域名、证书到期日
