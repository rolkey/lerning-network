非常理解。之前因为是排错，我们一直是“打地鼠”式的修补，确实容易让人迷失。既然 AP 已经上线，网络链路也通了，我们现在把之前的碎片全部丢掉，**从头到尾，按照正确的逻辑，梳理一遍完整的设计和配置流程**。

在华为 WLAN 架构中，让员工（MAC 认证）和访客（免密）上网，总共分为 **三大独立机制**：
1. **AP 上线机制**：AP 怎么获取 IP，怎么找到 AC，怎么被 AC 信任。
2. **终端接入机制**：手机连上 Wi-Fi 时，AC 是直接放行（访客），还是查 MAC 花名册（员工）。
3. **网络转发机制**：终端拿到 IP 后，数据是怎么回到核心交换机并上外网的。

下面，我们按照这三步，一步步把整个工程的配置脉络理清。

---

### 第一阶段：让 AP 成功上线（“修路与认亲”）
**目标**：让 AP4 拿到管理 IP，并成功在 AC 上注册。

1. **底层网络与 DHCP（核心交换机 SW-01）**
   AP 需要 IP 才能找 AC。你需要确保 SW-01 上有 VLAN 11 的网关，并开启了 DHCP。
2. **接入层打通（接入交换机 SW-010301）**
   连接 AP 的接口必须是 Access VLAN 11，让 AP 发出的 DHCP 报文能顺利进入管理网。
3. **AC 的“大门”（AC 全局配置）**
   * 告诉 AC 用哪个 IP 对外接客：`capwap source interface Vlanif11`。
   * 告诉 AC 认准这台 AP：把 AP 的 MAC 录入白名单（`ap auth-mode mac-auth` 是默认的，所以只需把 AP 加上去）。

**当前状态**：你这步已经做完了，`display ap all` 能看到 AP4 状态为 `nor`。

---

### 第二阶段：配置“终端接入的模板”（“办证与设卡”）
**目标**：定义员工和访客连上 Wi-Fi 时，AC 需要走的检查流程。这是你目前卡住的地方。
这里有一个核心概念：**在华为 AC 中，所有的认证策略，都不是直接写在 VAP 里的，而是像“搭积木”一样，由底层往高层组装。**

为了满足你的需求，我们需要搭两组积木：

#### 积木组 A：员工（免密码，但查 MAC 名单）
*   **安全模板（Security Profile）**：设为 `open`（开放），因为员工不用输密码。
*   **MAC 接入模板（Mac-access-profile）**：定义“怎么认 MAC”（用户名是用带横杠的格式，还是不带横杠的格式？密码统一定义成啥？）。
*   **认证模板（Authentication-profile）**：把上面的“MAC 接入模板”装进去，打包成一个完整的“员工认证方案”。
*   **员工 VAP 模板（EMP-VAP）**：把 Wi-Fi 名字（SSID）、安全模板、认证模板全绑在一起，并指定业务 VLAN 为 10。

#### 积木组 B：访客（免密码，不查名单）
*   **安全模板（Security Profile）**：设为 `open`（开放）。
*   **访客 VAP 模板（GUEST-VAP）**：绑定 Wi-Fi 名字、开放安全模板，指定业务 VLAN 为 40。**注意：访客 VAP 里绝对不能挂认证模板**，这样连上来直接放行。

#### 最后，把积木发给 AP
*   **AP 组（ap-group）**：把 EMP-VAP 和 GUEST-VAP 下发给对应的 AP 射频。

---

### 第三阶段：配置“本地花名册”与“业务网络”（“发通行证与通网”）
**目标**：员工终端连上后能通，且数据能回到核心交换机。

1. **本地花名册（AC 的 AAA 配置）**
   既然员工用的是 AC 本地认证，你就必须在 AC 里建一个本地用户，**用户名就是员工手机的 MAC**。如果花名册里没有这个人，AC 在第二阶段就会把他拦下来。
2. **业务网段与 DHCP（核心交换机 SW-01）**
   员工连上 Wi-Fi 后，数据会通过 CAPWAP 隧道进入 AC，AC 打上 VLAN 10 的标签送回核心交换机。所以 SW-01 上必须有 VLAN 10 的网关和 DHCP 池。同理，访客需要 VLAN 40 的网关和 DHCP 池。

---

### 如何一步步落实配置？（请按顺序执行）

根据上面的机制，你现在需要补的课其实只有两块：**修正认证模板的创建**、**录入员工 MAC**。

**步骤 1：彻底清查积木是否完整**
在 AC 上依次执行以下命令，看看哪些是缺的：
```text
display mac-access-profile configuration    # 查 MAC 接入模板有没有
display authentication-profile configuration # 查 认证模板有没有
display security-profile configuration      # 查 安全模板有没有
display vap-profile configuration           # 查 VAP 模板有没有
```
**你目前的状态**：`mac-access-profile` 报错说不存在，说明积木压根没搭起来。

**步骤 2：在系统视图下，重新搭建员工的底层积木**
注意：一定要在系统视图 `[AC-01]` 下敲！
```text
system-view

# 1. 创建 MAC 接入模板 (定义认 MAC 的规则)
mac-access-profile name emp-mac
 mac-authen username macaddress format without-hyphen password cipher Huawei@123
 quit

# 2. 创建认证模板，并把 MAC 接入模板绑进去
authentication-profile name emp-auth
 mac-access-profile emp-mac
 quit
```

**步骤 3：将认证模板绑定到员工的 VAP 上**
```text
wlan
vap-profile name EMP-VAP
 authentication-profile emp-auth
 quit
```

**步骤 4：给员工发“通行证”（录入 MAC）**
你的 STA1 MAC 是 `54-89-98-D9-13-1D`。因为我们步骤 2 里配了 `without-hyphen`，所以用户名要写成 `548998d9131d`。
```text
aaa
 local-user 548998d9131d password cipher Huawei@123
 local-user 548998d9131d service-type 8021x
 quit
```
*(注意：这里的密码 `Huawei@123` 必须和步骤 2 里配的密码一模一样！)*

**步骤 5：确保核心交换机（SW-01）有业务 DHCP**
检查 SW-01 是否有 VLAN 10 和 VLAN 40 的 DHCP 池，并且 AC 与 SW-01 之间的 Trunk 链路放通了 VLAN 10 和 40。

**步骤 6：测试验证**
现在，在模拟器里让 STA1 连 `emp-wifi`。由于你配了正确的本地用户，它应该能成功连上，并获取到 `192.168.10.x` 的 IP。

---
**总结**：你现在的任务，不是在 VAP 里敲 `authentication-profile`，而是先退回到系统视图，用 `mac-access-profile` 把底层积木造出来。按上面的步骤一步步敲，遇到报错立刻停下，看看是哪一个视图没进去。