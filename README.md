# my-ops-toolkits

个人运维与服务器常用脚本工具集。

## 脚本列表

### 1. `komari-push-notification-by-serverchan.js`

Komari 面板的 Server酱 中文通知模板脚本，支持官方 11 种通知事件与北京时间格式化。

- **接口支持**：以 **Server酱 Max（SCMax）** 为主接口，同时兼容 **Server酱³** 与 **Server酱 Turbo**。
- **SendKey 路由与校验**：
  - `scx-<UID>-<Token>`：路由至 `https://<UID>.max.ft07.com/<SendKey>.send`（严格校验 `scx-` 格式，无效时直接报错而不回退）。
  - `sctp<UID>t...`：路由至 `https://<UID>.push.ft07.com/send/<SendKey>.send`（严格校验 `sctp` 格式，无效时直接报错而不回退）。
  - 其他有效 SendKey（如 `SCT...`）：路由至 `https://sctapi.ftqq.com/<SendKey>.send`。
- **使用方式**：修改脚本顶部的 `SENDKEY` 与 `PANEL_URL` 后填入 Komari 通知脚本配置中（保留固定入口 `sendMessage` 和 `sendEvent`）。

### 2. `aaa-vps-initialization.sh`

Debian VPS 一键初始化脚本（需 `root` / `sudo` 权限执行）。

- 设置主机名与 `/etc/hosts`
- 配置 2GB `/swapfile` 虚拟内存
- 开启 TCP BBR 拥塞控制
- 配置全局常用 Bash 与 `docker compose` 别名
- 安装常用基础工具、可选安装配置 Cloudflare Tunnel (`cloudflared`)
- 安装 Docker CE 并配置当前用户免 `sudo` 权限及 `loginctl enable-linger`
- 配置 SSH 端口与 UFW 防火墙放行规则

```bash
sudo bash aaa-vps-initialization.sh -h <主机名> [-t <Cloudflare_Token>] [-p <SSH端口>]
```
