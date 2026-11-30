从你贴出的配置，问题一下子就定位到了，而且有两个非常关键的技术点：

1. **接口是 Trunk 口（`port link-type trunk`）：**
在华为 S5700（尤其是 `V200R001C00` 早期硬件芯片，如 S5700-LI/SI 系列）上，**`Trunk` 端口下带 802.1Q VLAN Tag 的数据帧直接应用 `traffic-filter inbound acl 3001` 时，交换芯片对带 Tag 报文的三层/四层字段（如 `icmp-type`、`tcp-flag` 甚至部分 IP 规则）匹配存在硬件兼容问题**，经常导致过滤失效或只按二层放行（直接走了默认的 `permit`），所以才会出现“监控也能 Ping 通员工”的情况。
2. **你把策略挂在了既走 VLAN 10 又走 VLAN 80 的汇聚 Trunk 口（`GigabitEthernet0/0/8`）上：**
该口同时放行了 `vlan 10 to 11 80 100`，如果它既接了监控接入交换机，又接了员工/其他接入交换机，或者监控设备本身在另一台接入交换机上通过多个路径互通，也可能导致匹配异常。

---

### 解决办法（S5700 V200R001C00 针对 Trunk 口的两种方案）

#### 方案一：用 MQC 流策略（`traffic-policy`）在 `GigabitEthernet0/0/8` 物理口下发（推荐，支持匹配 VLAN Tag）

前面 `Vlanif80` 视图不支持 `traffic-policy`，但**物理接口 `GigabitEthernet0/0/8` 是支持 `traffic-policy inbound` 的**。而且你在之前已经创建好了 `c_cam_limit`，用流策略匹配 `acl 3001` 时，交换机底层走的是不同的 TCAM 芯片模板，对 `Trunk` 口带 VLAN Tag 报文的解析比直接 `traffic-filter` 准确得多（甚至可以精确限定 `if-match vlan-id 80`）。

1. **移除接口上的 traffic-filter:** GigabitEthernet0/0/8.
先取消 `GigabitEthernet0/0/8` 上直接应用的 `traffic-filter`：

```text
system-view
interface GigabitEthernet0/0/8
 undo traffic-filter inbound acl 3001
 quit

```

*Verification:* 执行 `display this`（在 `GigabitEthernet0/0/8` 下），确认 `traffic-filter` 已移除。


2. **完善流行为与流策略，并限定 VLAN 80 流量:** MQC 流策略.
在之前已建的 `c_cam_limit` 中加上 `if-match vlan-id 80`（仅对 VLAN 80 进来的帧做三层过滤，不影响 VLAN 10/11/100），再创建流行为和流策略：

```text
traffic classifier c_cam_limit operator and
 if-match vlan-id 80
 if-match acl 3001
 quit
traffic behavior b_cam_limit
 permit
 quit
traffic policy p_cam_limit
 classifier c_cam_limit behavior b_cam_limit
 quit

```

*Verification:* 执行 `display traffic policy user-defined`，确认 `p_cam_limit` 下绑定了 `c_cam_limit`（`operator AND`，包含 `acl 3001` 和 `vlan-id 80`）及 `b_cam_limit`。


3. **在 GigabitEthernet0/0/8 下发流策略并测试双向 Ping:** 应用与测试.
在 `GigabitEthernet0/0/8` 的 `inbound` 方向绑定流策略 `p_cam_limit`：

```text
interface GigabitEthernet0/0/8
 traffic-policy p_cam_limit inbound
 return

```

*Verification:*

1. 员工 PC（VLAN 10）Ping 监控 IP（VLAN 80）：**通**。
2. 监控设备（VLAN 80）Ping 员工 PC（VLAN 10）：**不通（超时）**。
测试通过后执行 `save` 保存。


---

#### 方案二：在核心交换机上配置全局 `vlan-mapping` 或在**下联接入交换机**的 Access 口过滤

如果 `GigabitEthernet0/0/8` 下还不支持 `traffic-policy`（或 `if-match vlan-id 80` 与 `acl 3001` 组合报芯片资源冲突）：

1. **去掉 `icmp-type echo-reply` 测试基线：** 先确认 `acl 3001` 里仅用 `rule 10 deny ip source 192.168.80.0 0.0.0.255 destination 192.168.120.0 0.0.1.255` 时，在 `GigabitEthernet0/0/8` 上是否能拦截监控 Ping 员工。如果能拦截，说明就是早期芯片对 `icmp-type` 关键字解析有 Bug；如果连 `deny ip` 在 `Trunk` 口都不拦截，则是该款型芯片不支持在 `Trunk` 口直接对带 Tag 帧做 `traffic-filter`，必须改用**方案一的 MQC 流策略**，或者把 `traffic-filter` 下发到连接监控设备的**接入交换机 Access 端口**上。
2. **确认网络拓扑：** 还要确认一点——监控设备是不是只接在 `GigabitEthernet0/0/8` 下？如果核心交换机上还有其他口接了监控或防火墙，监控去往员工网段的流量可能根本没经过 `GigabitEthernet0/0/8`。你可以在监控侧发起长 Ping（`ping -t 192.168.120.x`）时，在 `SW-01` 上执行 `display mac-address` 查监控 IP 对应的 MAC 地址到底是从哪个物理口学到的。