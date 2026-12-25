# FW-01 SSL VPN 配置操作步骤文档

> 说明：本文档以 `FW-01.cfg` 最终配置为依据，按配置依赖关系还原实施步骤。配置文件中的默认值回显（如 `v-gateway` 块内的 `ssl timeout`、`role default`、`vpndb` 等）不列为手工操作项。命令以设备实际语法为准，密码字段为密文，不展开。

---

## 一、配置目标

通过 GE1/0/6（192.168.80.1）的 TCP/UDP 1443 端口对外提供 SSL VPN 接入，VPN 用户地址池 172.10.1.0/24，网络扩展手动路由访问内网 192.168.10.0/24 与 192.168.20.0/24，采用证书认证。

---

## 二、操作步骤

### 步骤 1：基础系统与接口/区域配置

```bash
system-view
sysname FW-01
undo telnet server enable
undo telnet ipv6 server enable

interface GigabitEthernet0/0/0
 undo shutdown
 ip binding vpn-instance default
 ip address 192.168.0.1 255.255.255.0

interface GigabitEthernet1/0/0
 undo shutdown
 ip address 152.23.12.23 255.255.255.0
 service-manage ping permit

interface GigabitEthernet1/0/1
 undo shutdown
 ip address 192.168.10.1 255.255.255.0
 service-manage ping permit

interface GigabitEthernet1/0/5
 undo shutdown
 ip address 151.23.12.23 255.255.255.0
 service-manage ping permit

interface GigabitEthernet1/0/6
 undo shutdown
 ip address 192.168.80.1 255.255.255.0
 service-manage http permit
 service-manage https permit
 service-manage ping permit
 service-manage ssh permit
 service-manage snmp permit

firewall zone trust
 add interface GigabitEthernet0/0/0
 add interface GigabitEthernet1/0/1

firewall zone untrust
 add interface GigabitEthernet1/0/0
 add interface GigabitEthernet1/0/5
 add interface GigabitEthernet1/0/6

ip route-static 0.0.0.0 0.0.0.0 151.23.12.22
```

### 步骤 2：创建 SSL VPN 服务对象

```bash
ip service-set port_1443 type object 16
 service 0 protocol tcp destination-port 1443
```

### 步骤 3：创建 SSL VPN 网关 `sslvpn_main`

仅需创建网关并绑定接口、端口、别名；SSL 版本/套件仅在需要覆盖默认值时配置。

```bash
v-gateway sslvpn_main interface GigabitEthernet1/0/6 port 1443 private
v-gateway sslvpn_main udp-port 1443
v-gateway sslvpn_main alias sslvpn_main

# 如需覆盖默认 SSL 参数：
v-gateway sslvpn_main
 ssl version tlsv11 tlsv12
 ssl ciphersuit custom aes256-sha non-des-cbc3-sha aes128-sha
```

> `v-gateway public` 的 SSL 参数为系统默认/自动带出，无需单独手工配置。

### 步骤 4：配置网络扩展与地址池

```bash
v-gateway sslvpn_main
 service
  network-extension enable
  network-extension keep-alive enable
  network-extension netpool 172.10.1.1 172.10.1.200 255.255.255.0
  network-extension mode manual
  network-extension manual-route 192.168.10.0 255.255.255.0
  network-extension manual-route 192.168.20.0 255.255.255.0
```

> `netpool 172.10.1.1 default`、`keep-alive interval 120` 为默认/自动关联，可不单独敲。

### 步骤 5：配置认证与安全策略（网关内）

```bash
v-gateway sslvpn_main
 security
  certification cert-anonymous cert-field user-filter subject cn group-filter subject cn
  certification cert-anonymous filter-policy permit-all
  certification cert-challenge cert-field user-filter subject cn
```

> `policy-default-action permit vt-src-ip`、`user-cert-filter key-usage any`、`undo public-user enable` 为默认行为，无需显式配置；`vpndb group /default`、`role default condition all` 为创建网关后自动生成，不列为手工操作。

### 步骤 6：AAA 域与管理员用户

```bash
aaa
 domain default
  service-type ssl-vpn

# 管理员用户（密码为密文，此处仅示意结构）
manager-user admin
 service-type web terminal
 level 15
manager-user mana1
 service-type web ssh
 level 15
manager-user vpnuser
 service-type web ssh

bind manager-user admin role system-admin
bind manager-user mana1 role system-admin
bind manager-user audit-admin role audit-admin
```

### 步骤 7：安全策略放行

```bash
security-policy
 rule name sslvpn
  source-zone untrust
  destination-zone local
  destination-address 192.168.80.1 mask 255.255.255.255
  service port_1443
  action permit

 rule name sslvpn_user
  source-zone untrust
  destination-zone trust
  source-address 172.10.1.0 mask 255.255.255.0
  destination-address 192.168.10.0 mask 255.255.255.0
  action permit
```

### 步骤 8：管理面加固

```bash
undo ssh server compatible-ssh1x enable
stelnet server enable
ssh authentication-type default password
ssh server cipher aes256_ctr aes128_ctr
ssh server hmac sha2_256 sha1

web-manager security version tlsv1.1 tlsv1.2
web-manager enable
web-manager security enable
```

### 步骤 9：验证

1. 检查接口状态与默认路由可达。
2. 确认 `sslvpn`、`sslvpn_user` 策略命中计数增长。
3. 客户端经 192.168.80.1:1443 接入，获取 172.10.1.x 地址。
4. 验证到 192.168.10.0/24 的访问；同时测试 192.168.20.0/24 是否可达。

---

## 三、需确认/修正事项

| 事项 | 说明 | 建议 |
|---|---|---|
| `sslvpn_user` 策略与手动路由不一致 | 手动路由含 192.168.20.0/24，但策略仅放行到 192.168.10.0/24 | 补充 `destination-address 192.168.20.0 mask 255.255.255.0` |
| `vpnuser` 未绑定角色 | 仅配置 service-type web ssh，未见角色绑定 | 确认是否需 `bind manager-user vpnuser role ...` |
| `v-gateway public` 参数来源 | 配置文件有 public 网关 SSL 参数 | 确认为系统默认回显，无需手工配置 |

---

## 四、默认值/自动生成项对照（无需手工输入）

| 配置项 | 来源 |
|---|---|
| `ssl timeout 5`、`ssl lifecycle 1440` | 默认值 |
| `role default condition all`、`vpndb group /default` | 创建网关自动生成 |
| `policy-default-action permit vt-src-ip` | 默认行为 |
| `undo public-user enable` | 默认关闭 |
| `certification user-cert-filter key-usage any` | 默认值 |
| `network-extension keep-alive interval 120` | 默认值 |
| `netpool 172.10.1.1 default` | 地址池自动关联 |
| `hostchecker`、`cachecleaner` | 空配置，无需显式敲 |

---

以上文档将"手工操作项"与"默认/自动生成项"分离，第 3 步仅保留创建 `sslvpn_main` 及绑定接口/端口/别名的核心命令，符合实际配置过程。