# 场景：部署后端服务

> 规范见 [`../CLAUDE.md` §7](../CLAUDE.md)。
> 核心思路：**代码不可变 + 软链原子切换 + 健康检查 + 一键回滚**。

---

## 1. 目录约定

```
/opt/apps/<app-name>/
├── current -> releases/20261202-143000     # 软链，指向当前生效版本
├── releases/
│   ├── 20261202-143000-a1b2c3d/            # 每次发布一个新目录
│   └── 20261128-091500-9f8e7d6/            # 保留上一版用于回滚
└── shared/
    ├── .env                                # 环境变量，权限 600，属主 app
    └── uploads/                            # 持久化数据
```

```bash
sudo mkdir -p /opt/apps/<app>/{releases,shared}
sudo chown -R app:app /opt/apps/<app>
```

---

## 2. systemd unit 模板

`/etc/systemd/system/<app>.service`：

```ini
[Unit]
Description=<App> backend
After=network-online.target
Wants=network-online.target

[Service]
Type=simple
User=app
Group=app
WorkingDirectory=/opt/apps/<app>/current
EnvironmentFile=/opt/apps/<app>/shared/.env
Environment=NODE_ENV=production
ExecStart=/usr/bin/node /opt/apps/<app>/current/server.js
Restart=always
RestartSec=5
StandardOutput=journal
StandardError=journal
# 安全加固
NoNewPrivileges=true
PrivateTmp=true
ProtectSystem=strict
ProtectHome=true
ReadWritePaths=/opt/apps/<app>/shared

[Install]
WantedBy=multi-user.target
```

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now <app>
systemctl is-active <app>
```

> **unit 文件改动后必须 `daemon-reload`**，否则不生效。

---

## 3. 发布流程

### 3.1 宿主：构建并打包

```bash
cd /path/to/project
npm ci                       # 用锁文件，不要 npm install
npm run build

# 记录版本号（写进包名和 VERSION 文件，便于回滚时辨认）
VERSION=$(date +%Y%m%d-%H%M%S)
SHA=$(git rev-parse --short HEAD 2>/dev/null || echo nogit)
tar czf /tmp/app-$VERSION.tar.gz dist package.json .env.example
```

### 3.2 上传

```bash
scp /tmp/app-$VERSION.tar.gz ubuntu-01:/tmp/
```

### 3.3 实例：解包 → 切软链 → 重启 → 断言（一次 ssh 做完）

```bash
# 注意：/tmp/app-$VERSION.tar.gz 已在 3.2 上传；这里的 $VERSION / $SHA 是宿主侧变量
cat > /tmp/release.sh <<EOS
set -euo pipefail
APP=<app>
R=/opt/apps/\$APP/releases/$VERSION
mkdir -p "\$R"
tar xzf /tmp/app-$VERSION.tar.gz -C "\$R"
echo '$VERSION-$SHA' > "\$R/VERSION"
ln -sfn "\$R" /opt/apps/\$APP/current
rm -f /tmp/app-$VERSION.tar.gz

# 断言：任何一步失败 → 非零退出 → 本命令整体失败 → 回滚
sudo systemctl restart \$APP
sleep 3
systemctl is-active --quiet \$APP
curl -fsS http://127.0.0.1:<port>/healthz
EOS
ssh ubuntu-01 'bash -s' < /tmp/release.sh
```

**健康检查不通过 → 立刻回滚**（见 §5）。

---

## 4. 环境变量

```bash
# 实例上创建（内容不写进本目录）
sudo install -m 600 -o app -g app /dev/null /opt/apps/<app>/shared/.env
sudo tee -a /opt/apps/<app>/shared/.env > /dev/null <<'EOF'
NODE_ENV=production
PORT=3000
DATABASE_URL=postgres://user:xxx@127.0.0.1:5432/appdb
EOF
sudo chown app:app /opt/apps/<app>/shared/.env
sudo chmod 600 /opt/apps/<app>/shared/.env
```

**规则**：

- `.env` 权限 `600`，属主 `app`
- **密码/token 不写进本目录的任何文件**
- 变更后 `sudo systemctl restart <app>` 生效
- 需要热加载的用 `systemctl reload`，但 env 变更必须 restart

---

## 5. 回滚

```bash
# 1. 看有哪些版本
ssh ubuntu-01 'ls -lt /opt/apps/<app>/releases/'

# 2. 切回上一版 + 重启
ssh ubuntu-01 'ln -sfn /opt/apps/<app>/releases/<上一版目录> /opt/apps/<app>/current && \
               sudo systemctl restart <app> && sleep 3 && systemctl is-active <app>'

# 3. 验证
ssh ubuntu-01 'curl -fsS http://127.0.0.1:<port>/healthz'
```

---

## 6. 数据库迁移

```bash
# 在 release 目录里跑迁移（用 current 软链，保证和线上代码同版本）
ssh ubuntu-01 'cd /opt/apps/<app>/current && \
  sudo -u app /opt/apps/<app>/current/.venv/bin/alembic upgrade head'
# 或 node: sudo -u app node dist/migrate.js
```

> 迁移**不自动回滚** —— 数据库 schema 变更要人工确认。回滚代码前先想清楚 schema 兼容性。

---

## 7. Python 后端差异

```bash
# venv 建在 shared 里，跨版本复用，避免每次发布重装依赖
ssh ubuntu-01 'sudo mkdir -p /opt/apps/<app>/shared/venv && \
  sudo chown -R app:app /opt/apps/<app>/shared && \
  sudo -u app python3 -m venv /opt/apps/<app>/shared/venv'

ssh ubuntu-01 'sudo -u app /opt/apps/<app>/shared/venv/bin/pip install \
  -r /opt/apps/<app>/current/requirements.txt'
```

unit 里改成：

```ini
ExecStart=/opt/apps/<app>/shared/venv/bin/gunicorn -w 4 -b 127.0.0.1:3000 app:application
```

---

## 8. 反向代理（nginx）

```nginx
server {
    listen 80;
    server_name api.example.com;

    location / {
        proxy_pass http://127.0.0.1:3000;
        proxy_http_version 1.1;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_read_timeout 60s;
    }
}
```

```bash
ssh ubuntu-01 'sudo nginx -t && sudo systemctl reload nginx'
```

---

## 9. 排查发布失败

```bash
ssh ubuntu-01 'systemctl status <app>'
ssh ubuntu-01 'journalctl -u <app> -n 100 --no-pager'
ssh ubuntu-01 'journalctl -u <app> -p err --since "10 min ago" --no-pager'
ssh ubuntu-01 'ss -tulnp | grep <port>'
ssh ubuntu-01 'curl -v http://127.0.0.1:<port>/healthz'
ssh ubuntu-01 'sudo -u app test -r /opt/apps/<app>/shared/.env && echo env-ok'
```

---

## 完成后回写清单

- [ ] `inventory/machines.yaml` → `services`（name / type / port / path / unit / status / health）
- [ ] `inventory/hosts/<id>.md` → 第 4 节「已部署服务」+ 第 6 节端口占用
- [ ] `inventory/hosts/<id>.md` → 第 8 节「变更要点」记录当前生效版本
