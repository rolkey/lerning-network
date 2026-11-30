排查华为 AC/AP 无法上线或业务连不通时，最稳妥的思路是**按“控制通道建立 → AP 上线与业务转发 → 无线空口与终端接入”分层正向排查**，每一步都用明确的状态命令做“卡点验证”，而不是零散敲命令。

### 整体分层排查思路

1. **底层连通与时间/认证前提**：AC 与 AP 之间三层路由是否可达、地址池是否正常分配 IP、AC 源接口或 CAPWAP 源地址是否一致、AP 认证模式是否匹配。
2. **CAPWAP 控制隧道状态**：AP 能否找到 AC 并建立 `CAPWAP` 隧道（这是 AP 受控下发配置和上线的核心通道）。
3. **AP 上线状态与版本/组配置**：AP 是否处于 `normal` 状态，是否卡在 `ver-mismatch`（版本不匹配）或 `fault`（故障/配置失败）。
4. **业务转发与无线接入**：数据转发方式（直接转发/隧道转发）、VLAN 与安全模板、SSID/认证方式是否放通，终端能否拿到 IP 并上网。

---

### 核心逐层检查命令与验证标准

在 AC 上按顺序执行以下命令，定位断在哪个阶段：

* **查 CAPWAP 隧道与 AP 整体状态**
```text
display capwap configuration
display ap all

```


* **验证标准**：`display ap all` 中目标 AP 的 **State** 显示为 `normal`；若为空或一直 `idle`，说明 CAPWAP 尚未建连或被安全策略拦截。


* **查 AP 离线或异常的具体原因**
```text
display ap offline-record all
display ap state-history ap-id <ID>

```


* **验证标准**：能看到明确的历史状态变迁与离线原因（如版本不匹配、心跳超时、认证失败），避免盲猜。


* **查 AP 获取 IP 与 AC 源接口配置**
```text
display ip pool name <池名> used
display capwap source interface

```


* **验证标准**：AP 拿到了合法 Management/VLAN IP，且 AC 配置的 `capwap source interface`（或 IP）与 AP 发现 AC 的目标地址一致。


* **查射频状态、VAP 业务下发与终端接入**
```text
display radio all
display vap ssid <SSID名称>
display station all

```


* **验证标准**：射频状态为 `on`（非 `disable`），目标 `vap` 状态为 `UP`，终端能关联上线并在对应 VLAN 获取到 IP。



---

### 最容易卡住的 4 个高频坑点

* **CAPWAP 源地址/源接口未指定或变动**：AC 上未配置 `capwap source ip address` 或 `capwap source interface`，导致 AP 发现或建连失败。
* **AP 认证方式与序列号/MAC 不一致**：AC 默认或域下认证模式与实际录入的 AP 信息不符，AP 无法通过认证上线。
* **管理 VLAN / 业务 VLAN 放行不完整**：交换机透传或 Hybrid/Trunk 接口漏放管理 VLAN、业务 VLAN，或转发模式（直接转发 vs 隧道转发）与 VLAN 规划冲突。
* **防火墙/安全策略拦截 CAPWAP 端口**：AC 与 AP 之间若经过防火墙或三层 ACL，需确认 UDP `5246`（控制）和 UDP `5247`（数据）等 CAPWAP 通信未被丢弃。

---
