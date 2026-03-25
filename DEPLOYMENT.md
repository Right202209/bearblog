# 部署文档

这份文档只说明当前仓库怎么部署，不假设你用 Bear 的官方平台。

当前项目本质上是：

- Django 5 + Gunicorn
- PostgreSQL
- WhiteNoise 静态文件
- Caddy 或任意反向代理
- Redis 可选

如果你的目标是“个人 note 站”，推荐把它当作一个单站部署，而不是继续按多租户博客平台来理解。

## 1. 先理解这个项目的域名行为

这个项目有一个很重要的分流规则：

- `MAIN_SITE_HOSTS` 里的域名会走主站逻辑，命中 `/` 时返回 `landing.html`
- 不在 `MAIN_SITE_HOSTS` 里的域名，会尝试按“博客自定义域名”去匹配 `Blog.domain`
- `*.MAIN_SITE_HOSTS` 形式的子域名，会按 `Blog.subdomain` 去匹配博客

这意味着：

- 如果你想让 `notes.example.com` 或 `example.com` 直接显示你的个人站，不要把这个公开域名放进 `MAIN_SITE_HOSTS`
- 更稳妥的做法是准备一个后台/平台入口域名，例如 `admin.example.com`，把它放进 `MAIN_SITE_HOSTS`
- 你的公开站域名，例如 `notes.example.com`，应写进某个博客记录的 `domain` 字段

个人站推荐拓扑：

- `MAIN_SITE_HOSTS=admin.example.com`
- 公开站域名：`notes.example.com`
- Django 后台和主站入口：`https://admin.example.com`
- 个人 note 站：在数据库里把某个 `Blog.domain` 设成 `notes.example.com`

## 2. 服务器准备

建议环境：

- Linux VPS
- Python `3.13`（仓库里的 `.python-version` 是 `3.13`）
- PostgreSQL
- Caddy
- Redis 可选

常见系统依赖：

```bash
sudo apt update
sudo apt install -y python3.13 python3.13-venv python3-pip build-essential libpq-dev postgresql postgresql-contrib caddy
```

如果你要启用 Redis：

```bash
sudo apt install -y redis-server
```

## 3. 获取代码

```bash
git clone <your-repo-url> /srv/blog
cd /srv/blog/bearblog
python3.13 -m venv .venv
source .venv/bin/activate
pip install --upgrade pip
pip install -r requirements.txt
```

## 4. 环境变量

项目通过 `.env` 读取环境变量。最少要准备下面这些。

### 必填

```env
SECRET=replace-with-a-long-random-string
DEBUG=False
ENVIRONMENT=prod
MAIN_SITE_HOSTS=admin.example.com
DATABASE_URL=postgres://bloguser:strongpassword@127.0.0.1:5432/blogdb
SALT=replace-with-another-random-string
```

说明：

- `SECRET`：Django `SECRET_KEY`
- `DEBUG`：生产环境必须为 `False`
- `ENVIRONMENT`：建议用 `prod`
- `MAIN_SITE_HOSTS`：逗号分隔，例如 `admin.example.com,www.admin.example.com`
- `DATABASE_URL`：生产环境建议只用 PostgreSQL，不要继续用 sqlite
- `SALT`：用于部分哈希逻辑，不要留空

### 强烈建议

```env
ADMIN_PASSPORT=replace-me
STAFF_API_KEY=replace-me
ADMIN_USER_AGENT=MyNoteSiteBot/1.0
SENTRY_DSN=
```

说明：

- `ADMIN_PASSPORT`：部分后台逻辑会读取
- `STAFF_API_KEY`：如果会用 staff api，需要设置
- `ADMIN_USER_AGENT`：项目里有主动请求自己站点和远程资源的逻辑，建议设置
- `SENTRY_DSN`：生产建议接错误监控

### 按功能启用

邮件：

```env
MAILGUN_PASSWORD=
```

缓存 / Session：

```env
REDISCLOUD_URL=redis://127.0.0.1:6379/0
```

媒体上传（DigitalOcean Spaces / S3 兼容）：

```env
SPACES_ACCESS_KEY_ID=
SPACES_SECRET=
```

Cloudflare 缓存清理：

```env
CLOUDFLARE_API_KEY=
CLOUDFLARE_EMAIL=
CLOUDFLARE_ZONE_ID=
```

支付 / 订阅：

```env
LEMONSQUEEZY_SIGNATURE=
LEMON_SQUEEZY_KEY=
```

自定义域名监控脚本：

```env
DO_TOKEN=
```

## 5. 初始化数据库

先创建 PostgreSQL 数据库和用户，例如：

```sql
CREATE DATABASE blogdb;
CREATE USER bloguser WITH PASSWORD 'strongpassword';
GRANT ALL PRIVILEGES ON DATABASE blogdb TO bloguser;
```

然后执行迁移：

```bash
source .venv/bin/activate
python manage.py migrate
python manage.py collectstatic --noinput
```

## 6. 必须补的初始化数据

这个项目创建博客时依赖一条默认 `Stylesheet` 记录。

如果没有这条记录，创建博客时会在 `Blog.save()` 里报错，因为代码会直接取：

```python
Stylesheet.objects.filter(identifier="default").first().css
```

所以第一次部署后，务必执行一次：

```bash
python manage.py shell -c "from blogs.models import Stylesheet; Stylesheet.objects.get_or_create(identifier='default', defaults={'title': 'Default', 'css': ''})"
```

然后再创建管理员：

```bash
python manage.py createsuperuser
```

后台地址不是默认的 `/admin/`，而是：

```text
/mothership/
```

## 7. 启动 Gunicorn

当前仓库的 `Procfile` 对应命令是：

```bash
gunicorn conf.wsgi --log-file - --timeout 24 --graceful-timeout 5 --max-requests 10000
```

在 VPS 上建议固定监听本机端口：

```bash
gunicorn conf.wsgi \
  --bind 127.0.0.1:8000 \
  --workers 3 \
  --log-file - \
  --timeout 24 \
  --graceful-timeout 5 \
  --max-requests 10000
```

## 8. systemd 服务示例

新建 `/etc/systemd/system/blog.service`：

```ini
[Unit]
Description=Personal Note Site
After=network.target

[Service]
User=www-data
Group=www-data
WorkingDirectory=/srv/blog/bearblog
EnvironmentFile=/srv/blog/bearblog/.env
ExecStart=/srv/blog/bearblog/.venv/bin/gunicorn conf.wsgi --bind 127.0.0.1:8000 --workers 3 --log-file - --timeout 24 --graceful-timeout 5 --max-requests 10000
Restart=always
RestartSec=3

[Install]
WantedBy=multi-user.target
```

然后：

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now blog
sudo systemctl status blog
```

## 9. Caddy 配置示例

WhiteNoise 已经负责静态文件，所以 Caddy 只需要做 TLS 和反向代理。

一个适合“后台域名 + 公开站域名”的简单配置如下：

```caddy
admin.example.com, notes.example.com {
    encode gzip zstd
    reverse_proxy 127.0.0.1:8000
}
```

重载：

```bash
sudo caddy validate --config /etc/caddy/Caddyfile
sudo systemctl reload caddy
```

## 10. 首次上线后的后台操作

### 方案 A：直接用子域名

如果你准备让博客跑在 `myname.admin.example.com`：

- `MAIN_SITE_HOSTS=admin.example.com`
- 新建博客时把 `subdomain` 设成 `myname`
- 访问 `https://myname.admin.example.com`

### 方案 B：绑定你自己的公开域名

如果你准备让博客跑在 `notes.example.com`：

1. 先让 `MAIN_SITE_HOSTS=admin.example.com`
2. 在后台创建博客
3. 把这条博客的 `domain` 设成 `notes.example.com`
4. 确保 DNS 已把 `notes.example.com` 指向你的服务器
5. 用 `https://notes.example.com` 访问

注意：

- `notes.example.com` 不要放进 `MAIN_SITE_HOSTS`
- 放进去以后，它会走主站 landing，不会显示你的 note 站

## 11. PaaS 部署说明

如果你部署到支持 `Procfile` 的平台，可以直接复用仓库里的定义：

- `release`: `python manage.py migrate`
- `web`: `gunicorn conf.wsgi --log-file - --timeout 24 --graceful-timeout 5 --max-requests 10000`

但仍然要额外处理两件事：

1. 配置 `.env` 对应的环境变量
2. 初始化默认 `Stylesheet` 记录

## 12. 升级流程

```bash
cd /srv/blog/bearblog
git pull
source .venv/bin/activate
pip install -r requirements.txt
python manage.py migrate
python manage.py collectstatic --noinput
sudo systemctl restart blog
```

## 13. 健康检查

建议至少检查这些地址：

- `https://admin.example.com/`
- `https://admin.example.com/mothership/`
- `https://notes.example.com/`
- `https://notes.example.com/feed/`
- `https://notes.example.com/robots.txt`
- `https://notes.example.com/sitemap.xml`

如果你要保留自定义域名探测逻辑，还要确认：

- `/ping/` 可以返回正确状态
- 页面源码里存在站点验证标记：

```html
<meta name="your-subdomain" content="site-verification-token">
```

## 14. 已知坑

### `MAIN_SITE_HOSTS` 配错

这是最常见的问题。

- 放进去的域名会走主站
- 不放进去的域名才会按 `Blog.domain` 匹配自定义域名

### 缺少默认 `Stylesheet`

不补这条初始化数据，创建博客会失败。

### 自定义域名 CSRF

项目用了自定义中间件 `AllowAnyDomainCsrfMiddleware` 处理这个问题。

不要把这个中间件删掉：

- `blogs.middleware.AllowAnyDomainCsrfMiddleware`

### 邮件、上传、支付变量未配置

项目可以启动，但对应功能会不可用：

- 邮件订阅 / 登录邮件
- 媒体上传
- LemonSqueezy webhook / 订阅
- Cloudflare 缓存清理

## 15. 最小可运行部署清单

如果你只想先把个人 note 站跑起来，最小需要：

- Python 3.13
- PostgreSQL
- `SECRET`
- `DEBUG=False`
- `ENVIRONMENT=prod`
- `MAIN_SITE_HOSTS`
- `DATABASE_URL`
- `SALT`
- 执行 `migrate`
- 执行 `collectstatic`
- 手动创建默认 `Stylesheet`
- Gunicorn + Caddy

做到这一步，站点已经能跑。邮件、Redis、对象存储、Cloudflare、支付都可以后补。
