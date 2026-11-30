**在真实物理华为 S5700 上是可以的，但前提是硬件芯片和软件版本支持、方向选对（通常是监控上联/接入方向的 `inbound`），且流分类/ACL 写法要规避无状态匹配带来的回包问题**；但在 **eNSP 模拟器（尤其是老版本 `V200R001C00` 镜像）** 上，Trunk 口下带 VLAN Tag 的报文匹配 L4 字段（`tcp-flag`、`icmp-type`）经常仿真异常，容易出现不命中或误拦。

如果在物理设备上确实想把策略放在 **Trunk 口**（例如核心/汇聚上只剩一个 Trunk 口承载监控流量），建议采用“流分类只抓监控主动发往员工的流量 + 流行为直接 `deny`”的思路，而不是用 `permit` 放行后靠默认 `deny` 兜底。

---

### 在 Trunk 口用 `traffic-policy` 实现单向隔离的配置思路

1. **只匹配“要拦截的流量”并 `deny`：**
在流行为中配置 `deny`，让所有**未被流分类命中的流量**（包括 VLAN 10/11/100 正常流量、以及员工访问监控后的回包）自然放行。
2. **明确匹配源/目的网段（必要时加 `if-match vlan-id 80`）：**
流分类使用 `operator and` 同时匹配 VLAN 80 和“监控 `192.168.80.0/24` → 员工 `192.168.120.0/23`”的 ACL；若硬件报组合匹配冲突，可去掉 `if-match vlan-id 80`，仅用 ACL 匹配源/目的网段。

1. **创建匹配监控主动访问员工网段的 ACL 3003:** 准备拦截 ACL.
注意：在 `behavior deny` 的流策略场景下，`acl 3003` 中写 `permit` 表示“选中该流量并执行 `deny` 丢弃”：

```text
system-view
acl number 3003
 rule 5 permit ip source 192.168.80.0 0.0.0.255 destination 192.168.120.0 0.0.1.255
 quit
```

*Verification:* 执行 `display acl 3003`，确认 `rule 5` 为 `permit ip` 且源/目的网段准确。


2. **创建流分类（AND）、流行为（deny）与流策略:** 配置 MQC.
定义流分类 `c_trunk_iso`、流行为 `b_trunk_drop` 和流策略 `p_trunk_iso`（若版本不支持 `statistic enable`，可省略该行）：

```text
traffic classifier c_trunk_iso operator and
 if-match vlan-id 80
 if-match acl 3003
 quit
traffic behavior b_trunk_drop
 deny
 statistic enable
 quit
traffic policy p_trunk_iso
 classifier c_trunk_iso behavior b_trunk_drop
 quit
```

*Verification:* 执行 `display traffic policy user-defined`，确认 `Operator: AND` 且流行为为 `Deny`。


3. **在 Trunk 口入方向下发流策略并验证单向访问:** 应用与验证.
进入目标 Trunk 口（例如 `GigabitEthernet0/0/8`）的 `inbound` 方向应用 `p_trunk_iso`：

```text
interface GigabitEthernet0/0/8
 traffic-policy p_trunk_iso inbound
 return
```

*Verification:*

1. 监控侧主动 Ping/访问员工网段应**失败**，且 `display traffic policy statistics interface GigabitEthernet 0/0/8 inbound` 中 `Matched` / `Dropped` 计数增长。
2. 员工侧访问监控网段应**正常**。


---

### 需要注意的两个边界条件

* **纯无状态 `deny ip` 会连带拦截回包：** 如果你的业务里**必须**让监控网段对员工发起的 TCP/ICMP 产生“回包”且能在交换机上放行，纯三层 `deny ip` 无法区分“请求”与“回包”，必须依赖 `tcp-flag` / `icmp-type` 或状态防火墙/安全策略；若在 Trunk 口上测试 `tcp-flag` / `icmp-type` 出现匹配异常，还是建议回到**接入口 `traffic-filter**` 或**网关/防火墙**上实现。
* **多条 Trunk 路径问题：** 如果监控流量可能从多个 Trunk 口进出核心交换机，只挂在单条 Trunk 口上会出现绕行绕过隔离的情况，需确认该 Trunk 口是唯一路径。