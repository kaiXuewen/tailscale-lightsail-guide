# 换了 Wi-Fi，为什么还能连回同一台 Lightsail？

从 Wi-Fi 切到手机热点，电脑的公网出口通常会变化。如果 Lightsail 防火墙只允许原出口的 `/32` 地址访问服务，新连接就可能超时。

一种做法是让电脑和云服务器加入同一个 Tailscale 私人网络。客户端始终连接服务器的私网地址，管理员在 Tailscale 里决定谁能访问哪个端口。**日常换网不需要给电脑分配固定公网 IP，也不需要更新 AWS 防火墙。**

> 所有设备名称、地址、端口、账号和标签均为教学示例。请在自己的环境中核对并替换相应参数。下图只追踪 Clash 规则选中 AWS 线路的一次请求，直连流量和其他线路另走各自的路径。

## 一次请求经过哪里

```mermaid
flowchart TB
    A["浏览器"] <--> B["Clash 规则选择"]
    B <-->|"AWS 线路"| C["本机 Tailscale 客户端"]
    C <-->|"端到端加密 · 直连或中继"| D["Lightsail 上的 Tailscale<br/>100.100.20.10"]
    D <-->|"TCP 8443"| E["sing-box<br/>校验个人凭据"]
    E <-->|"另建出站连接"| F["目标网站"]
    B -.->|"DIRECT"| G["本地网络出口"]
```

1. 浏览器向系统代理发出请求，Clash 按规则选择线路。这里假设命中 AWS 线路。
2. Clash 连接 `100.100.20.10:8443`。Tailscale 在两台设备间传递加密数据。网络条件允许时可以直连，也可能经加密中继转发。
3. 服务器端的 Tailscale 按策略允许访问服务端口。sing-box 随后校验成员的独立凭据。通过端口测试只代表第一层可达。
4. sing-box 向目标网站发起连接。网站通常看到云服务器的出口地址，响应沿对应连接返回浏览器。只安装 Tailscale 不会自动把所有网页流量送到这台服务器。

Tailscale 的协调服务帮助设备发现彼此、分发网络信息和策略。它不需要代为处理每个网页请求。直连和中继属于底层传输路径，与选择哪个应用代理是两个问题。[控制面与数据面](https://tailscale.com/docs/concepts/control-data-planes) · [直连与中继](https://tailscale.com/docs/reference/connection-types)

## 换网时，什么变了？

| 地址或状态 | 家里 Wi-Fi | 手机热点 |
|---|---|---|
| 电脑所在网络的公网出口示例 | `192.0.2.18` | `198.51.100.27` |
| 电脑在私人网络的地址 | `100.100.10.12` | `100.100.10.12` |
| 服务端私网目标 | `100.100.20.10:8443` | `100.100.20.10:8443` |
| 底层网络路径 | 当前可用路径 | 重新确认可用路径 |
| Lightsail 公网入站规则 | 保留原规则 | 无需为新来源追加规则 |

```mermaid
sequenceDiagram
    participant C as 客户端
    participant T as 两端的 Tailscale
    participant S as 云上服务
    participant W as 目标网站
    C->>T: 连接固定的私网目标
    T->>S: 设备与端口策略允许
    S->>S: 校验应用凭据
    S->>W: 建立出站连接
    W-->>S: 返回响应
    S-->>T: 通过已建立的连接返回
    T-->>C: 响应到达
    Note over C,T: Wi-Fi 切换到热点，公网出口可能变化
    T->>T: 更新可用路径，必要时采用中继
    C->>T: 使用同一私网目标重试
    T->>S: 重新建立可用的连接
```

**能自动恢复，不代表每个已有连接都能不断流。** 网络切换期间，长下载、通话或 SSH 会话可能中断。新网络需要完成门户认证且允许 Tailscale 通信。重新连接后，应用可能还要重试请求。

## 这个稳定地址怎么得到

1. 在服务器和成员电脑安装 [Tailscale](https://tailscale.com/download)，登录同一个受管理的私人网络。服务器加入后，管理员按需审批设备。
2. 打开 [Machines](https://console.tailscale.com/admin/machines)，按主机名核对服务器和地址。也可以在服务器运行 `tailscale ip -4`。不要把电脑自己的地址填到客户端的服务器字段。
3. Tailscale 默认自动分配地址。设备持续注册且管理员未改址的情况下，地址会保持稳定。移除设备、重装丢失设备身份或重新注册后需要重新核对。[地址生命周期](https://tailscale.com/docs/concepts/ip-and-dns-addresses)
4. 确认服务监听在私网可达的接口上，并检查主机防火墙。现有 Clash 配置中只调整对应节点的目标地址和端口，保留匹配服务端的协议、TLS 和个人凭据。下方仅展示这两个字段。

```yaml
server: 100.100.20.10
port: 8443
```

例如，在已经安装 Tailscale 的全新 Linux 服务器上，可以用下面的命令加入网络并核对地址。第一行需要在打开的授权页确认私人网络。若服务器已经连上，只运行后两行即可。不要公开授权链接或原始状态输出。

```sh
sudo tailscale up --hostname=demo-cloud --accept-dns=false
tailscale ip -4
tailscale status
```

这里的主机名只用于辨认设备，`--accept-dns=false` 用于保留原来的 DNS 设置。Tailscale 在设备注册时分配私网地址。无需在 Linux 网卡上手动填写这个地址，也不要把它填进路由器的静态 DHCP 租约。[Tailscale CLI](https://tailscale.com/docs/reference/tailscale-cli)

### 什么时候才需要 Lightsail 静态公网 IP？

如果域名、合作方 IP 允许列表或其他业务依赖固定的服务器公网 IPv4，可在 Lightsail 的 **Networking → Create static IP** 中选同一区域并关联实例。关联前要核对引用旧地址的 DNS、客户端、出口限制和监控。固定服务器公网地址无法固定笔记本换网后的公网出口。[AWS 静态 IP 指南](https://docs.aws.amazon.com/lightsail/latest/userguide/lightsail-create-static-ip.html)

## 进阶示例　同一台电脑访问两个网络

只访问一个私人网络时，用普通客户端即可。如果桌面客户端已登录网络 A，可以用 [tsnet](https://tailscale.com/docs/features/tsnet) 为网络 B 的指定服务构建独立转发程序。它有自己的设备身份和状态目录。

```mermaid
flowchart TB
    A["本机应用"] --> B["桌面版 Tailscale"] --> C["网络 A 中的服务"]
    D["Clash 的 AWS 线路"] --> E["本机回环入口<br/>127.0.0.1:18443"]
    E --> F["独立 tsnet 身份"] --> G["网络 B 中的 AWS 服务<br/>100.100.20.10:8443"]
```

这个示例中的独立程序只监听本机回环地址。它在网络 B 中识别目标机器，校验服务器标签和设备身份，新连接时读取对端当前的私网地址，只转发到指定 TCP 端口。两个网络之间没有配置路由转发。上述功能需要在转发程序中实现。未运行该程序的电脑应直接使用服务器的私网地址。

## 新增一位成员

| 谁操作 | 操作 | 需要核对 |
|---|---|---|
| 管理员 | 在 Users 邀请成员，角色选 Member | 实际登录邮箱，必要时审批用户 |
| 成员 | 在电脑上登录受邀网络 | 网页接受邀请后还要登录客户端 |
| 管理员 | 在 Machines 审批 | 设备名、系统、归属人。只给服务器设置服务标签 |
| 管理员 | 在现有策略中授权目标端口 | 校验变更预览，保留其他成员与测试 |
| 管理员 | 在服务端创建新的个人凭据 | 做备份并验证配置，按需安排服务重启 |
| 成员 | 导入只属于自己的客户端配置 | 先验证端口，再验证节点和实际出口 |

以下仅展示 `grants` 数组中的一条示例规则。实际使用时先声明并限制标签所有权，给目标服务器分配该标签。如果已有对应规则，只向它的 `src` 添加新成员。不要直接覆盖整个策略。

```json
{
  "src": ["autogroup:owner", "member@example.com"],
  "dst": ["tag:private-service"],
  "ip": ["tcp:8443"]
}
```

按邮箱授权会覆盖该账号下符合条件的设备。若希望逐台把关，还要启用设备审批。授权规则会叠加，请核对是否还存在允许所有设备互通的规则。[成员邀请](https://tailscale.com/docs/features/sharing/how-to/invite-any-user) · [设备审批](https://tailscale.com/docs/features/access-control/device-management/device-approval) · [Grants](https://tailscale.com/docs/features/access-control/grants/grants-explained)

服务端仍要管理独立的应用凭据和出站限制。Tailscale 不会把某个应用 UUID 自动绑定到某个邮箱。原公网端口如果仍有放行规则，仍然存在独立入口。不要在 Lightsail 把整个 `100.64.0.0/10` 加成公网来源，地址段本身无法证明设备的身份。

## 怎样确认真的生效了

在**运行普通 Tailscale 客户端且登录目标私人网络**的电脑上验证。以下命令使用示例值，请换成自己的地址与端口。

Windows PowerShell

```powershell
Test-NetConnection 100.100.20.10 -Port 8443
```

macOS 或 Linux

```sh
nc -vz 100.100.20.10 8443
```

在双网络示例中，应验证本机转发入口并进行实际应用测试。桌面客户端的 `tailscale status` 只反映它当前连接的网络。

| 现象 | 优先检查 |
|---|---|
| 对方在 Users 里，Machines 里没有电脑 | 是否只在网页接受了邀请，客户端是否选错网络 |
| 设备在线，端口超时 | 设备审批、授权、服务器监听地址和主机防火墙 |
| 端口可达，节点测速失败 | 个人凭据、协议、TLS 配置和转发目标 |
| 测速通过，网站出口不对 | 检查 Clash 连接记录，该请求可能走了 DIRECT 或其他线路 |
| 换网后很慢 | 确认新网络已联网，检查客户端到服务器的路径是否使用中继 |

**验收方法**　在原 Wi-Fi 上选中目标节点，确认请求确实经过它，记录出口。改用手机热点，不修改任何防火墙规则，等网络恢复后发起新的请求并核对出口。只有比较这两次结果，才能确认本次换网测试成功。

**撤销成员**　移除对应的网络授权、成员设备和应用凭据，保留其他成员。若发放过包含第三方线路的完整配置，需要单独处理那些凭据。不要公开任何实际配置、密钥、订阅链接、设备状态目录或管理后台截图。
