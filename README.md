# 金方砖官网（guanwang-jfz）

jinfangzhuan.cn 的纯静态单页官网，从 `shenhui` 仓库拆出，单独维护。

官网本身不含任何后端逻辑：页面里的两个入口按钮只是跳到业务系统的公网地址，地址写在 `assets/demo-config.js` 里。业务系统（综合业务管理平台）的代码与部署脚本不在本仓库，见 `shenhui` 仓库。

## 目录结构

```
index.html                 官网首页（单页）
assets/
  demo-config.js           两个入口按钮的跳转地址（唯一需要改的配置）
  logo.png / logo-mark.webp
  favicon.png
  case-*.jpg / .webp       案例配图（webp 优先，jpg 回退）
  cards/*.webp             模型能力卡片图
deploy/
  nginx-website.conf       官网静态站的 Nginx 配置
```

## 入口按钮地址

只改 `assets/demo-config.js` 两行：

```js
window.DEMO_URL_PMS = "http://121.43.152.108:5005/";   // PMS 项目管理系统
window.DEMO_URL = "http://121.43.152.108:8081/";       // 综合业务管理平台
```

- 地址结尾必须带 `/`，且与 Nginx 实际监听地址一致；
- 首页所有 `data-demo-link="pms"` / `="workbench"` 的按钮共用这两行；
- 改完刷新官网即生效，不需要重启服务（Nginx 对该文件设了 `no-store` 不缓存）。

## 本地预览

```bash
python -m http.server 8080
# 打开 http://127.0.0.1:8080
```

## 部署（Nginx 静态站）

静态文件落在 `/var/www/jinfangzhuan/`，即本仓库根目录的内容：

```bash
sudo mkdir -p /var/www/jinfangzhuan
sudo cp -a index.html assets /var/www/jinfangzhuan/
sudo chown -R www-data:www-data /var/www/jinfangzhuan

sudo cp deploy/nginx-website.conf /etc/nginx/sites-available/jinfangzhuan
sudo ln -sfn /etc/nginx/sites-available/jinfangzhuan /etc/nginx/sites-enabled/jinfangzhuan
sudo nginx -t && sudo systemctl reload nginx
```

80 端口已被其它站点占用时，去掉配置里的 `default_server`，把 `server_name` 换成 `jinfangzhuan.cn www.jinfangzhuan.cn`。

也可以直接放 COS / OSS / GitHub Pages 等静态托管，只要 `index.html` 与 `assets/demo-config.js` 保持同级可访问，并把两行地址改成绝对公网地址。

### Cloudflare 隧道

在 Zero Trust 后台的 `Public Hostname` 添加 `jinfangzhuan.cn` / `www.jinfangzhuan.cn`，服务填 **`http://127.0.0.1:80`**（不是 `https://`，80 是明文 HTTP，填 https 会 TLS 握手失败返回 502）。HTTPS 由 CF 边缘终止，回源走 HTTP，服务器上不用装证书。

## HTTPS

```bash
sudo apt install -y certbot python3-certbot-nginx
sudo certbot --nginx -d jinfangzhuan.cn -d www.jinfangzhuan.cn
```

用 Cloudflare 隧道时不需要这一步。

## 上线检查清单

```bash
curl -I http://IP/                          # 200，首页标题正常
curl -I http://IP/assets/case-console.png   # 200，配图没丢
curl -s http://IP/assets/demo-config.js | grep DEMO_URL   # 两个地址是实际公网地址，不能是 127.0.0.1
```

再在浏览器里点首页两个按钮，确认分别跳到 PMS（5005）与业务平台（8081）并正常打开。

## 与 shenhui 仓库的关系

- 业务系统（Flask + PostgreSQL）代码、部署脚本：`shenhui` 仓库 `main` 分支；
- 官网只需要知道业务系统的**公网地址**，两边通过 `assets/demo-config.js` 解耦；
- 业务系统换服务器或换端口时，改这里的两行地址即可，无需动业务系统代码。
