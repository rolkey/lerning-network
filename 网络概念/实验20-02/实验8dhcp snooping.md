在华为 S3700 接入交换机上全局开启 DHCP Snooping，核心命令是两条：先启用 DHCP 功能，再开启 Snooping 总开关。但仅全局开启还不够，必须配合接口配置才能生效。

### 核心配置步骤

1.  **进入系统视图并启用 DHCP 功能**
    DHCP Snooping 依赖 DHCP 功能，必须先开启。
    ```
    <HUAWEI> system-view
    [HUAWEI] dhcp enable
    ```

2.  **全局开启 DHCP Snooping**
    建议指定 `ipv4`，让设备仅处理 IPv4 报文，有助于节省 CPU 资源。
    ```
    [HUAWEI] dhcp snooping enable ipv4
    ```
    > **注意**：`dhcp snooping enable` 是总开关。若后续执行 `undo` 关闭，设备上所有相关的 Snooping 配置（包括接口信任状态等）都会被删除并恢复默认。

### 必须配合的接口配置（关键）

全局开启后，如果不配置接口，Snooping 不会对报文进行有效过滤。S3700 的接口默认处于“非信任”状态。

- **连接用户的接口**：必须单独开启 Snooping，否则该接口下的用户报文不受监控。
    ```
    [HUAWEI] interface GigabitEthernet 0/0/1
    [HUAWEI-GigabitEthernet0/0/1] dhcp snooping enable
    ```
- **连接 DHCP 服务器（或上行至核心）的接口**：必须配置为“信任”接口。否则，S3700 会丢弃来自合法服务器的 DHCP 回应报文，导致用户无法获取 IP 地址。
    ```
    [HUAWEI] interface GigabitEthernet 0/0/24  // 假设上行口
    [HUAWEI-GigabitEthernet0/0/24] dhcp snooping trusted
    ```

### 验证命令

配置完成后，可以使用以下命令检查状态：
```
[HUAWEI] display dhcp snooping configuration
```
主要查看输出中是否有 `dhcp snooping enable ipv4`（全局）以及对应接口下的 `dhcp snooping enable` 和 `dhcp snooping trusted` 信息。

---

* dhcp其实是在核心交换机S5700上实现的，按理应该在接入上做dhcp snooping还是要要在S3700上做？

--- 

应该在 **S3700 接入交换机**上做 DHCP Snooping，而不是在作为 DHCP 服务器的 S5700 核心交换机上。

原因在于，DHCP Snooping 的主要安全作用是防止用户侧私接路由器或伪造 DHCP 服务器。这个“防线”必须建立在离用户最近的地方，才能精确控制每个用户端口的报文。华为官方文档也明确建议将 DHCP Snooping 部署在接入交换机上，因为这样接口控制更准确。

### 为什么不是 S5700 核心交换机？

你的 S5700 是 DHCP 服务器，负责分配 IP。如果在它上面开启 DHCP Snooping，它无法有效区分来自合法用户和恶意用户的报文，因为攻击流量已经从接入层混进来了。S5700 作为服务器，本身是信任的源头，真正需要防范的是它“下面”的接入侧。

### 你的 S3700 上具体该怎么配？

结合你 S5700 做 DHCP 服务器的架构，S3700 的关键配置逻辑如下：

1.  **全局开启**：在 S3700 上执行 `dhcp enable` 和 `dhcp snooping enable ipv4`。
2.  **上行口设为信任**：将 S3700 连接 S5700（核心）的那个上行端口，配置 `dhcp snooping trusted`。这允许来自合法服务器的 DHCP 回应报文通过。
3.  **用户端口开启**：将所有连接 PC 的用户端口，配置 `dhcp snooping enable`。这些端口默认是非信任的，会丢弃来自用户侧的 DHCP 服务器回应报文，从而阻断私接路由器。

这样，S3700 就能在用户接入的第一时间拦截掉伪造的 DHCP 响应，确保用户只能从你的 S5700 获取 IP。