# 手机端同步与分享服务部署

返回 [客户端 README](../README.md)。

## 服务端部署

推荐在自建云服务器（VPS）或 NAS 上部署 `Sync Server`（同步中枢）与 `Share Server`（分享服务），以获取全家桶的完整功能。

### 一、部署 LX Music Sync Server (数据同步服务)

Sync Server 负责将手机端与电脑端的歌单、黑名单和 CRDT 听歌统计保持实时一致。

#### 方式 1：Docker 一键部署 (推荐)

创建 `docker-compose.yml` 文件：

```yaml
version: "3.8"

services:
  lx-music-sync:
    image: lyswhut/lx-music-sync-server:latest
    container_name: lx-music-sync
    restart: unless-stopped
    ports:
      - "9527:9527"
    environment:
      - PORT=9527
      - BIND_IP=0.0.0.0
      - LX_USER_user1=YourStrongSyncPassword123
    volumes:
      - ./data:/server/data
      - ./logs:/server/logs
```

启动服务：

```bash
docker compose up -d
```

> **参数说明**：
> - `LX_USER_<用户名>`：指定用户的连接密钥（例如 `LX_USER_user1=YourStrongSyncPassword123`），客户端配置时输入该密钥即可。
> - `PORT`：服务监听端口，默认 `9527`。

#### 方式 2：Node.js 源码直接运行

```bash
git clone https://github.com/lyswhut/lx-music-sync-server.git
cd lx-music-sync-server
npm install
npm run build

# 启动服务
npm start
```

若需常驻后台，可使用 PM2 守护：

```bash
npm install -g pm2
pm2 start dist/index.js --name "lx-sync"
```

#### 配置 Nginx 反向代理与 SSL (必看)

公网环境下建议配置域名与 HTTPS 证书，并务必开启 WebSocket 支持：

```nginx
server {
    listen 80;
    server_name sync.example.com;
    return 301 https://$host$request_uri;
}

server {
    listen 443 ssl http2;
    server_name sync.example.com;

    ssl_certificate     /etc/letsencrypt/live/sync.example.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/sync.example.com/privkey.pem;
    ssl_protocols TLSv1.2 TLSv1.3;

    location / {
        proxy_pass http://127.0.0.1:9527;
        proxy_http_version 1.1;
        
        # 核心：必须配置 WebSocket 升级，否则多端实时数据无法握手
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection "upgrade";
        
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        
        proxy_connect_timeout 60s;
        proxy_read_timeout 300s;
        proxy_send_timeout 300s;
    }
}
```

#### 手机端连接配置步骤

1. 打开手机 App，从左侧侧边栏进入“设置” -> “同步”；
2. 勾选“启用同步功能”；
3. 服务器地址填写：`https://sync.example.com`（局域网测试填 `http://局域网IP:9527`）；
4. 填入连接码（如 `YourStrongSyncPassword123`）；
5. 点击“连接”，提示已连接后即可享受手机与电脑的实时无缝互通。

---

### 二、部署 LX Music Share Server (私有云音乐分享服务)

Share Server 接收 App 推送的单曲元数据，转存流媒体并生成专属 Web 播放单页。**本仓库已在 `server/` 目录内置了完整服务端代码与配置文件！**

#### 1. 环境准备与服务安装

```bash
# 1. 进入本仓库的 server 目录 (或将 server 目录拷贝至服务器 /opt/lx-music-share)
cd server

# 2. 创建 Python 虚拟环境 (建议 Python 3.10+)
python3 -m venv venv
source venv/bin/activate

# 3. 安装依赖 (已提供 requirements.txt)
pip install -r requirements.txt
```

#### 2. Systemd 守护进程运行

使用仓库内置的 `server/lx-music-share.service` 模板（根据实际路径和域名微调后放入系统）：

```ini
[Unit]
Description=LX Music Share Web Service
After=network.target

[Service]
Type=simple
User=root
WorkingDirectory=/opt/lx-music-share
ExecStart=/opt/lx-music-share/venv/bin/uvicorn server:app --host 127.0.0.1 --port 8920 --workers 2
Restart=always
RestartSec=5

# 环境变量 (按实际配置修改)
Environment="BASE_URL=https://music.example.com"
Environment="DATA_DIR=/opt/lx-music-share/data"
Environment="DEFAULT_TTL_DAYS=7"
# Environment="SHARE_TOKEN=YourCustomSecurityToken"  # 可选安全鉴权 Token

[Install]
WantedBy=multi-user.target
```

启动并守护：

```bash
sudo cp server/lx-music-share.service /etc/systemd/system/
sudo systemctl daemon-reload
sudo systemctl enable --now lx-music-share
```

#### 3. Nginx 反向代理配置 (关键：Range 206 静态直出)

> **避坑提醒**：iOS Safari 与微信网页环境对音频播放有严苛的规范，必须支持 HTTP 206 Partial Content 分片传输。
> 直接使用仓库内提供的 `server/nginx-music-share.conf`，将静态媒体请求委托给 Nginx 原生模块处理，不仅性能极佳，而且能完美支持音频进度条精准 Seek 和断点续传。

```nginx
server {
    listen 80;
    server_name music.example.com;
    return 301 https://$host$request_uri;
}

server {
    listen 443 ssl http2;
    server_name music.example.com;

    ssl_certificate     /etc/letsencrypt/live/music.example.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/music.example.com/privkey.pem;
    ssl_protocols TLSv1.2 TLSv1.3;
    ssl_ciphers HIGH:!aNULL:!MD5;

    client_max_body_size 100M;

    # 1. 媒体资源直出 (Nginx 原生 Range 206 分片响应，适配 iOS Safari、微信与移动端)
    location /media/ {
        alias /opt/lx-music-share/data/media/;
        expires 7d;
        add_header Accept-Ranges bytes;
        add_header Access-Control-Allow-Origin *;
        add_header Cache-Control "public, max-age=604800";
        access_log off;
        error_page 404 = @fastapi;
    }

    location @fastapi {
        proxy_pass http://127.0.0.1:8920;
        proxy_http_version 1.1;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }

    # 2. 动态 API 与 Web 单页反代到 FastAPI
    location / {
        proxy_pass http://127.0.0.1:8920;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection "upgrade";
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;

        proxy_connect_timeout 60s;
        proxy_read_timeout 120s;
        proxy_send_timeout 120s;
    }
}
```

重载 Nginx 配置：

```bash
sudo nginx -t && sudo systemctl reload nginx
```

#### 手机端配置与使用

1. 打开手机 App，从侧边栏进入“设置” -> “基本设置”；
2. 找到“分享方式”，选中“推送到私有云”；
3. “服务器地址”填入自建服务的公网域名，如：`https://music.example.com`；
4. 若服务端配置了 `SHARE_TOKEN`，在 Token 框内填写，否则留空；
5. 在歌曲列表点击歌曲右侧更多菜单 -> “分享歌曲”，即刻弹出“分享音乐至私有云”浮窗，选择有效期（1天、3天、7天、30天或永久），点击生成链接，随后即可选择“复制链接”、“微信/系统分享”或“浏览器试听”。

---
