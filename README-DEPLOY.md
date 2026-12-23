# relay 部署到 Render 免费档

## 前提
- 一个 Render 账号（GitHub 登录即可，免费档不需要绑卡）
- 一个 GitHub 账号，用来放这份代码（Render 从 Git 仓库部署）

## 步骤
1. 把本目录（index.js、package.json、render.yaml）推到你自己的 GitHub 仓库。
   不要把 secret env 文件推上去，里面是凭据。
2. Render 控制台 → New → Blueprint，选这个仓库，它会读 render.yaml 创建
   free web service（Singapore 区）。
3. 在服务的 Environment 里填 CONFIG_JSON，值从单独交付的 secret 文件复制。
4. Deploy，等日志出现 `config loaded from CONFIG_JSON: /ws-us` 和 `listening on`。
5. 打开服务根路径 https://<你的服务名>.onrender.com/ ，应返回 200 静态页。
6. 把客户端 YAML 模板里的 REPLACE_WITH_RENDER_DOMAIN 换成你的 onrender.com
   域名，导入 Clash Verge，选 relay 节点，查 ipinfo.io 验证出口。

## 免费档预期
- 15 分钟无入站流量休眠，下次连接唤醒约 1 分钟（首连会慢/失败一次，重试即可）
- 每月 750 实例小时（单服务常开约够一个月）、5GB 带宽（超了会受限/停服到下月）
- 只转 TCP，不转 UDP；客户端 UDP 443 需回落 TCP
- 平台条款对代理用途不友好，有被停服风险；重要用途别只靠这一条线，
  直连配置保留作备份
