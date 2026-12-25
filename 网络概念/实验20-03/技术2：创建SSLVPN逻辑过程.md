下面基于这份 `FW-01.cfg`，把"配置过程"按逻辑顺序梳理成可操作的步骤。需要说明：配置文件是**结果快照**，不是命令历史，所以以下顺序是按配置依赖关系还原的合理流程，具体命令以设备实际语法为准。

## 配置过程总结（按实施顺序）

### 第 1 步：基础系统与网络准备
- 设置设备名 `FW-01`，关闭 Telnet（`undo telnet server enable` / IPv6 同理）。
- 配置各接口 IP 并划入安全区域：
  - GE1/0/6：192.168.80.1/24 → **untrust**，开启 http/https/ping/ssh/snmp 管理
  - GE1/0/0：152.23.12.23/24 → untrust（ping permit）
  - GE1/0/5：151.23.12.23/24 → untrust（ping permit）
  - GE1/0/1：192.168.10.1/24 → trust（ping permit）
  - GE0/0/0：192.168.0.1/24 → trust，绑定 vpn-instance default
- 配置默认路由 `0.0.0.0/0 → 151.23.12.22`，确保外网可达。

### 第 2 步：定义 SSL VPN 服务对象
- 创建服务集 `port_1443`（object 16），TCP 目的端口 1443。

### 第 3 步：配置 SSL VPN 网关（v-gateway）
- 创建网关 `sslvpn_main`，绑定接口 **GE1/0/6**、端口 **1443**（TCP private + UDP 1443），别名 `sslvpn_main`。
- 配置 SSL 参数：版本 TLSv1.1/1.2，超时 5 分钟，生命周期 1440 分钟，自定义加密套件（aes256-sha、non-des-cbc3-sha、aes128-sha）。
- 另配置公共网关 `public` 的 SSL 版本与套件。

### 第 4 步：配置网络扩展与地址池
- 启用 `network-extension` 及 keep-alive（间隔 120 秒）。
- 地址池：172.10.1.1–172.10.1.200/24，默认池 172.10.1.1。
- 模式设为 manual，添加手动路由：
  - 192.168.10.0/24
  - 192.168.20.0/24

### 第 5 步：配置认证与安全策略（网关内）
- 默认策略动作 `permit vt-src-ip`。
- 证书认证：匿名证书（cert-anonymous）+ 挑战证书（cert-challenge），按 subject cn 过滤用户/组，过滤策略 permit-all；用户证书 key-usage any。
- 关闭公共用户（`undo public-user enable`）。
- 配置 hostchecker、cachecleaner、vpndb（/default 组）和 default 角色（条件 all）。

### 第 6 步：配置 AAA 与用户
- default 域 service-type 加入 `ssl-vpn`（已有 internetaccess、l2tp、ike）。
- 创建管理员用户（admin、mana1、audit-admin、api-admin、vpnuser 等），绑定角色（system-admin、audit-admin 等）。
- 配置用户同步与单点登录（TSM/AD/RADIUS）。

### 第 7 步：配置安全策略放行
- `sslvpn`：untrust → local，目的 192.168.80.1/32，服务 port_1443，permit（放行 VPN 接入）。
- `sslvpn_user`：untrust → trust，源 172.10.1.0/24，目的 192.168.10.0/24，permit（放行 VPN 用户访问内网）。
- 另有 `untrust-to-trust` 放行 https 到 192.168.10.0/24、192.168.20.0/24，以及 untrust/local 的 https、icmp 规则。

### 第 8 步：SSH 与管理面加固
- 关闭 SSH1x 兼容，启用 stelnet，认证方式 password，限制 cipher/hmac。
- 管理面：web-manager 启用并限制 TLSv1.1/1.2；数据面到管理面默认 drop。

### 第 9 步：验证与收尾
- 检查接口状态、路由可达性。
- 确认安全策略命中（尤其是 `sslvpn` 与 `sslvpn_user`）。
- 测试客户端通过 192.168.80.1:1443 接入，获取 172.10.1.x 地址，验证到 192.168.10.0/24 的访问。

## 需要特别注意的两点
1. **策略与路由不一致**：手动路由含 192.168.20.0/24，但 `sslvpn_user` 策略只放行到 192.168.10.0/24，访问 192.168.20.0/24 会被阻断，需补一条策略。
2. **vpnuser 未绑定角色**：`vpnuser` 配置了 service-type web ssh 但未见 `bind manager-user vpnuser role ...`，若该用户用于 VPN 登录需确认角色绑定是否缺失。

以上为按配置依赖还原的实施过程，实际部署时建议先做接口/路由，再建网关与地址池，最后放行策略并测试。