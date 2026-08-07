# 将 CodexManager 部署到 `api.aqizhike.com`

本文适用于 Ubuntu 22.04/24.04 服务器：源码构建 CodexManager，使用 systemd 常驻运行，使用 Nginx 和 Let's Encrypt 提供 HTTPS。项目的 Web 网关同时承载管理页面、`/api/*`、`/v1/*` 和 WebSocket/SSE 请求。

## 1. DNS 与端口

将 `api` 的 A 记录指向服务器公网 IP（本例为 `111.228.39.156`），并确保安全组/防火墙放行 TCP `80`、`443`。服务自身只监听 `127.0.0.1:48760`（RPC）和 `127.0.0.1:48761`（Web），不直接暴露到公网。

端口用途如下：

- `48760`：后端 RPC/API 服务，只供本机 Web 网关和运维检查使用，不是管理页面。服务器上访问 `/health` 应返回 `ok`；访问根路径 `/` 返回 `401 missing api key` 属于正常鉴权行为。
- `48761`：Web 管理页面和网关，服务器本机可用 `http://127.0.0.1:48761/` 检查，公网统一使用 `https://api.aqizhike.com/`。
- `1455`：OAuth 浏览器回调监听端口，仅在登录流程期间使用，不应通过 Nginx 或防火墙公开。

检查 DNS：

```bash
getent ahostsv4 api.aqizhike.com
```

## 2. 安装构建依赖

```bash
apt-get update
DEBIAN_FRONTEND=noninteractive apt-get install -y \
  build-essential pkg-config libssl-dev ca-certificates nginx certbot

# 官方 Rust CDN 较慢时，可先启用镜像：
# export RUSTUP_DIST_SERVER=https://rsproxy.cn
# export RUSTUP_UPDATE_ROOT=https://rsproxy.cn/rustup
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh -s -- -y --profile minimal
. "$HOME/.cargo/env"

corepack enable
corepack prepare pnpm@10.30.3 --activate
```

网络受限时，Cargo 可临时使用 rsproxy：

```bash
export CARGO_NET_RETRY=10 CARGO_HTTP_TIMEOUT=600
```

## 3. 构建并验证

在仓库根目录执行：

```bash
pnpm -C apps install --frozen-lockfile
pnpm -C apps run build:desktop

cargo --config 'source.crates-io.replace-with="rsproxy"' \
  --config 'source.rsproxy.registry="sparse+https://rsproxy.cn/index/"' \
  build --locked --release \
  -p codexmanager-service -p codexmanager-web -p codexmanager-start
```

本机临时验证：

```bash
env \
  CODEXMANAGER_SERVICE_ADDR=127.0.0.1:48760 \
  CODEXMANAGER_WEB_ADDR=127.0.0.1:48761 \
  CODEXMANAGER_WEB_NO_OPEN=1 \
  CODEXMANAGER_DB_PATH=/tmp/codexmanager-test.db \
  CODEXMANAGER_RPC_TOKEN_FILE=/tmp/codexmanager-test.rpc-token \
  ./target/release/codexmanager-start
```

另开终端检查：

```bash
curl -f http://127.0.0.1:48760/health
curl -f http://127.0.0.1:48761/health
```

按 `Ctrl+C` 停止临时进程。

## 4. 安装为 systemd 服务

```bash
install -d -m 0755 /opt/codexmanager /var/lib/codexmanager
getent passwd codexmanager >/dev/null || \
  useradd --system --home-dir /var/lib/codexmanager \
  --shell /usr/sbin/nologin codexmanager

install -m 0755 target/release/codexmanager-service /opt/codexmanager/codexmanager-service
install -m 0755 target/release/codexmanager-web /opt/codexmanager/codexmanager-web
install -m 0755 target/release/codexmanager-start /opt/codexmanager/codexmanager-start
install -m 0644 deploy/codexmanager.env.example /opt/codexmanager/codexmanager.env
install -m 0644 deploy/systemd/codexmanager.service /etc/systemd/system/codexmanager.service

chown root:root /opt/codexmanager /opt/codexmanager/codexmanager-*
chown root:codexmanager /opt/codexmanager/codexmanager.env
chmod 0755 /opt/codexmanager
chmod 0755 /opt/codexmanager/codexmanager-*
chmod 0640 /opt/codexmanager/codexmanager.env
chown -R codexmanager:codexmanager /var/lib/codexmanager

systemctl daemon-reload
systemctl enable --now codexmanager.service
systemctl status codexmanager.service --no-pager
curl -f http://127.0.0.1:48761/health
```

查看日志：

```bash
journalctl -u codexmanager.service -f
```

更新二进制后：

```bash
systemctl restart codexmanager.service
```

## 5. 配置 Nginx

第一次申请证书时，先准备 ACME challenge 目录并安装不依赖证书的 HTTP 启动配置：

```bash
install -d -m 0755 /var/www/letsencrypt/.well-known/acme-challenge
install -m 0644 deploy/nginx/api.aqizhike.com.http.conf \
  /etc/nginx/conf.d/api.aqizhike.com.conf
nginx -t && systemctl enable --now nginx
```

申请证书（DNS 已生效且公网 80 端口可访问时执行）：

```bash
certbot certonly --webroot -w /var/www/letsencrypt \
  -d api.aqizhike.com --agree-tos --register-unsafely-without-email \
  --non-interactive

install -m 0644 deploy/nginx/api.aqizhike.com.conf \
  /etc/nginx/conf.d/api.aqizhike.com.conf
install -D -m 0755 deploy/letsencrypt/reload-nginx.sh \
  /etc/letsencrypt/renewal-hooks/deploy/reload-nginx.sh
nginx -t && systemctl reload nginx
```

验证：

```bash
curl -I https://api.aqizhike.com/
curl -f https://api.aqizhike.com/health
```

## 6. 首次安全设置

域名一旦公开，建议首次打开 `https://api.aqizhike.com/` 后立即进入“设置 -> 访问控制”，设置 Web 访问密码并选择“访问密码”模式。不要把管理页面长期暴露在无认证的公网。

OpenAI 兼容客户端的地址使用：

```text
https://api.aqizhike.com/v1
```

平台 Key 在管理页面的“平台密钥”中创建；客户端的 `Authorization: Bearer <平台Key>` 由网关校验。

## 7. 远程 Web 添加 ChatGPT 账号

### 7.1 为什么会跳转到 `localhost:1455`

浏览器授权使用 OpenAI 登记的回调地址 `http://localhost:1455/auth/callback`。桌面版中，浏览器和 CodexManager 在同一台电脑，所以这个地址能回到桌面程序；远程 Web 版中，浏览器在你的电脑上，而回调监听器在服务器上，因此浏览器里的 `localhost` 指向你的电脑，页面会显示无法访问。

这不是 Nginx 配置错误，也不能把 `localhost:1455` 直接改成 `api.aqizhike.com`：OAuth 客户端通常只允许已登记的回调地址。

### 7.2 推荐方式：设备码登录

在 `账号管理 -> 新增账号` 中将“登录方式”切换为“设备码登录”，点击“生成设备验证码”，在任意能打开验证页的设备完成授权。设备码不会跳转到本机 `localhost:1455`。

如果页面提示 `device code request failed with status 403`，说明服务器访问 OpenAI 登录接口时被出口地区策略拒绝。此时需要给 systemd 服务配置一个 OpenAI 支持地区的 HTTP/HTTPS 代理（向代理服务商获取地址）：

```bash
sudoedit /opt/codexmanager/codexmanager.env
```

加入代理环境变量（示例值请替换成真实代理，不要提交到 Git）：

```ini
HTTPS_PROXY=http://用户名:密码@代理主机:端口
HTTP_PROXY=http://用户名:密码@代理主机:端口
NO_PROXY=127.0.0.1,localhost,::1
```

然后重启并查看日志：

```bash
sudo systemctl restart codexmanager.service
sudo journalctl -u codexmanager.service -n 100 --no-pager
```

可先用同一个代理验证服务器出口（不要把代理密码写入命令历史）：

```bash
curl -x http://代理主机:端口 -sS -o /dev/null -w '%{http_code}\n' https://auth.openai.com/
```

### 7.3 浏览器登录的两个替代方案

如果服务器已经配置了可用代理，可以选择“浏览器登录”，然后任选其一：

1. 在“手动解析回调”框中粘贴浏览器地址栏里的完整回调 URL（必须包含 `code` 和 `state`），点击“解析”。
2. 在发起登录的那台电脑建立 SSH 隧道，让电脑的 `localhost:1455` 转发到服务器：

   ```bash
   ssh -N -L 1455:127.0.0.1:1455 root@111.228.39.156
   ```

   隧道保持运行，再回到浏览器完成授权。不要把 1455 端口放行到公网。

手动粘贴和 SSH 隧道只解决“浏览器回调回不到服务器”的问题；令牌兑换仍由服务器执行，所以服务器出口被 403 拒绝时，二者仍需要代理。

### 7.4 没有独立代理时：通过登录电脑建立临时 SSH 隧道

如果你有一台能够正常打开 ChatGPT 的电脑，可以让这台电脑同时充当回调端和临时 SOCKS5 出口。在这台电脑上执行（Windows PowerShell、macOS、Linux 的 OpenSSH 都可）：

```bash
ssh -N \
  -L 1455:127.0.0.1:1455 \
  -R 127.0.0.1:1080 \
  root@111.228.39.156
```

保持该终端运行，然后在服务器上编辑 `/opt/codexmanager/codexmanager.env`，加入：

```ini
HTTPS_PROXY=socks5h://127.0.0.1:1080
HTTP_PROXY=socks5h://127.0.0.1:1080
ALL_PROXY=socks5h://127.0.0.1:1080
NO_PROXY=127.0.0.1,localhost,::1
```

重启服务：

```bash
sudo systemctl restart codexmanager.service
```

之后重新发起“浏览器登录”。`-L` 会把浏览器访问的 `localhost:1455` 转发到服务器，`-R` 会让服务器访问 OpenAI 时通过登录电脑的网络出去。SSH 断开后登录和上游请求都会停止；不要把远程转发端口绑定到 `0.0.0.0`。登录完成后如不再需要该隧道，可删除上述代理变量并再次重启服务。

### 7.5 没有服务器代理时：桌面版导出后导入

在能正常登录的桌面版中使用“账号管理 -> 导出账号”，将导出的 JSON 文件通过 HTTPS 上传到服务器 Web 版的“批量导入”。导入完成后立即删除传输过程中的临时文件，并不要把账号 JSON、回调 URL 或 token 发给他人；这些内容等同于登录凭据。

也可以按项目文档使用 ChatGPT 的 `/api/auth/session` JSON 批量导入：

`docs/zh-CN/report/不登陆Codex使用ChatGPT-auth-session导入账号.md`

## 8. 排障

- `502 Bad Gateway`：检查 `systemctl status codexmanager.service`，再检查 `curl http://127.0.0.1:48761/health`。
- HTTPS 证书申请失败：确认 DNS 已解析到当前公网 IP、TCP 80 可从公网访问，且没有其他 Nginx 规则拦截 `/.well-known/acme-challenge/`。
- SSE/长请求中断：确认使用仓库提供的 Nginx 配置，其中已关闭代理缓冲并设置 3600 秒读取/发送超时。
- 客户端返回 401：确认使用管理页面创建的平台 Key，而不是上游 ChatGPT/Codex 的 `access_token`。

## 9. 常用运维命令

### 日常启动和停止 CodexManager

日常只需要操作项目自己的 `codexmanager.service`，不需要停止 Nginx：

```bash
# 查看状态
sudo systemctl status codexmanager.service --no-pager

# 启动、停止、重启项目
sudo systemctl start codexmanager.service
sudo systemctl stop codexmanager.service
sudo systemctl restart codexmanager.service

# 查看项目日志
sudo journalctl -u codexmanager.service -n 200 --no-pager
```

停止 `codexmanager.service` 后，Nginx 仍会监听域名，但转发到后端时会返回 `502 Bad Gateway`；重新启动该服务即可恢复。

设置项目开机自动启动：

```bash
sudo systemctl enable --now codexmanager.service
```

取消项目开机自动启动并立即停止：

```bash
sudo systemctl disable --now codexmanager.service
```

### Mihomo 代理服务

本机代理由 `mihomo.service` 管理，HTTP 代理监听 `127.0.0.1:7890`，SOCKS5 代理监听 `127.0.0.1:7891`，不会暴露到公网。CodexManager 的 systemd 单元配置为在 Mihomo 之后启动。

常用命令：

```bash
# 查看状态
sudo systemctl status mihomo.service --no-pager

# 启动、停止、重启
sudo systemctl start mihomo.service
sudo systemctl stop mihomo.service
sudo systemctl restart mihomo.service

# 查看日志
sudo journalctl -u mihomo.service -n 200 --no-pager
```

设置开机自动启动并立即启动：

```bash
sudo systemctl enable --now mihomo.service
```

取消开机自动启动并立即停止：

```bash
sudo systemctl disable --now mihomo.service
```

修改 `/root/.config/mihomo/config.yaml` 后，先检查配置再重启：

```bash
sudo /root/.local/bin/mihomo -t -d /root/.config/mihomo
sudo systemctl restart mihomo.service
```
