<div align="center">

<h1>VMore</h1>

<p><strong>Less is More.</strong></p>
<p>Turn disposable VPSes into a self-masquerading HA ingress.<br/>Swap edge nodes with a single DNS flip.</p>

<p>
  <a href="https://github.com/Terminal-Void/VMore/blob/main/LICENSE.txt">
    <img src="https://img.shields.io/badge/License-Apache_2.0-f59e0b?style=flat-square" alt="License" />
  </a>
  <img src="https://img.shields.io/badge/Xray--core-VLESS_%2B_XHTTP-3b82f6?style=flat-square" alt="Xray-core" />
  <img src="https://img.shields.io/badge/Caddy-v2-22b573?style=flat-square&logo=caddy&logoColor=white" alt="Caddy" />
  <img src="https://img.shields.io/badge/Edge-Stateless_%26_Burnable-8b5cf6?style=flat-square" alt="Stateless Edge" />
  <a href="https://github.com/Terminal-Void/VMore/stargazers">
    <img src="https://img.shields.io/github/stars/Terminal-Void/VMore?style=flat-square&color=10b981" alt="GitHub Stars" />
  </a>
</p>
<p>
  <a href="#核心特性">核心特性</a> ·
  <a href="#架构拓扑">结构拓扑</a> ·
  <a href="#快速部署">快速部署</a> ·
  <a href="#高可用与热切换更换-burner">高可用与热切换</a> ·
  <a href="#安全模型说明">安全模型</a>
</p>

</div>

**VMore** 是一套基于 **Caddy + Xray（VLESS + XHTTP + Reverse Tunnel）** 的无状态、仅使用 443 单端口、高可用、自伪装内网反向代理架构模板。

它把廉价、低硬件性能的公网 VPS 变成随时可丢弃、即插即用的“太空卡”边缘接入节点（`burner`）：真实业务服务全部收敛于内网核心（`core`）。

公网`burner`入口只负责被动接受内网`core`核心主动向其建立的基于 VLESS + XHTTP + TLS 的反向代理隧道，且`burner`**直接拿你经由该隧道反向代理的真实业务站点充当 XHTTP 伪装站（什么叫我靠伪装我自己连接我自己并允许我伪装我自己）**。建立隧道后，`burner`即可**通过隧道，反向代理内网核心`core`的服务并作为伪装站本身**。需要更换线路、应对故障或迁移供应商时，**只需部署一台新的 `burner` 并修改一条 DNS 记录，即可完成高可用切换**。

`burner` 与 `core` 之间的反向代理逻辑，实际是真实访问流量传入公网 `burner`，TLS 在 `burner` 入口 Caddy 终结后，由`burner`经由隧道代为向`core`发起TLS连接，并处理好相关转发逻辑，如修改`header`和携带`tls_server_name`。`core`中的caddy对隧道中出来的流量，再次按照`tls_server_name`选择对应的后端并终结第二次TLS。这实际上是一种合法的MITM代理。这样做的好处有很多，一是`core`中具体业务后端实际端口的改动，只需修改`core`内的caddy反向代理端口即可，与`burner`配置彻底解耦；二是就算完全没有可用的`burner`，修改域名DNS记录到`core`本身，`core`即可直接在内网中提供服务；三是如果要添加副站，只要`burner`中的`tls_server_name`与`core`中caddy的反向代理域名有匹配即可，无须任何复杂耦合配置。

同时，公网 `burner` 还可以顺便作为像任何 VPS 一样的 VLESS + XHTTP + TLS 代理节点，供 `parasite` 使用，依托 UUID 区分。

## 核心特性

- **耗材化边缘（Burnable Edge）**：`burner` 不保存任何核心业务状态与敏感内网配置。VPS 宕机、到期或线路劣化时，随手销毁、开新机、改 DNS 即可恢复。
- **改 DNS 即高可用（DNS-Driven Failover）**：`core` 通过域名主动向 `burner` 建立反向隧道。切换入口节点无需修改内网配置，只需更新主域名 DNS 解析即可自动重连并接管流量。
- **真实业务自伪装（Self-Masquerading）**：无需搭建虚假静态页面。主域名正常路径全部实时回源至真实业务（如 NetBird 面板、API、gRPC、WebSocket），仅隐藏路径分流至 XHTTP 入站。
- **全协议无痛兼容**：公网与内网间采用端到端回源 TLS + `flush_interval -1`，借助 ALPN 自动协商 HTTP/2 与 HTTP/1.1，原生兼容 gRPC 长连接与 WebSocket（如 NetBird `/relay`）同域名混跑。
- **一机双用与严格隔离（Optional Parasite）**：可选在同一 `burner` 上挂载个人正向代理（`parasite`）。`CORE_UUID` 绑定 `reverse` 后天然禁止正向出网；`PARASITE_UUID` 仅走 `direct` 出网；`core` 端通过 `freedom.firewall` 强制锁定仅放行 `127.0.0.1:443`。

## 为什么采用双端 TLS（“合法 MITM”）？

公网访客的请求在 `burner` 的 Caddy 完成第一次 TLS 终结后，由 `burner` 经反向隧道代为向 `core` 发起第二次 TLS 连接，并透传原始 `Host` 头与 SNI（`tls_server_name`）；`core` 的 Caddy 收到隧道流量后，依据 SNI 与 `Host` 匹配对应站点、终结第二次 TLS，再转发给本地后端。这本质上是一种自己授权给自己的**合法 MITM（TLS Bridging）**，带来了三个工程收益：

1. **后端彻底解耦**：`core` 内部服务的端口或路由调整只需修改 `core` 的 Caddy，完全不用碰 `burner`。
2. **随时可降级回纯内网**：即便没有任何可用的 `burner`，只需将域名 DNS 指向 `core` 本身，即可直接在内网无缝提供 HTTPS 服务（可按需暂停 `core` 端 Xray 避免无效重连日志）。
3. **零成本扩展副站**：新增任意副站域名时，只需在 `burner` 的 Caddyfile 中添加一行 `import to_core <域名>` 并与 `core` 的 Caddy 站点匹配，无需修改任何 Xray 配置。

## 架构拓扑

```mermaid
flowchart TB
    User(["🌐 公网访客"])
    Internet(("🌍 公网目标"))

    subgraph parasite["parasite"]
        direction TB
        P_IN["Xray Inbound<br/>SOCKS5 · 127.0.0.1:10808<br/>(TCP / UDP)"]
        P_OUT["Xray Outbound [proxy]<br/>VLESS + XHTTP + TLS (h2, chrome)<br/>PARASITE_UUID"]
    end

    subgraph burner["burner"]
        direction TB
        B_CADDY["Caddy :443 · 自动 HTTPS<br/>主站(兼伪装): netbird.example.com<br/>副站: auth.example.com"]

        subgraph B_XRAY["Xray"]
            direction TB
            BX_T["Inbound [caddy-public-entrance]<br/>tunnel · 127.0.0.1:18444<br/>rewrite → 127.0.0.1:443"]
            BX_X["Inbound [caddy-xhttp-entrance]<br/>VLESS + XHTTP · 127.0.0.1:18443<br/>security: none · sniffing: on"]
            BX_VOUT{{"虚拟 Outbound [core-caddy]<br/>由 CORE_UUID reverse 动态注册"}}
            BX_DIR["Outbound [direct]<br/>freedom"]
        end
    end

    subgraph core["core"]
        direction TB
        subgraph C_XRAY["Xray"]
            direction TB
            CX_R["Outbound [to-entry-reverse]<br/>VLESS + XHTTP + TLS (h2, chrome)<br/>CORE_UUID · reverse → [reverse-in]"]
            CX_F["Outbound [to-local-caddy]<br/>freedom · redirect 127.0.0.1:443<br/>firewall: 仅放行 127.0.0.1:443/tcp"]
        end

        C_CADDY["Caddy :443 · DNS-01 证书<br/>trusted_proxies 127.0.0.1/32"]

        subgraph C_APPS["本地业务后端"]
            direction LR
            APP_NB["NetBird<br/>gRPC(h2c) / API / Relay :8081<br/>Dashboard :8080"]
            APP_AUTH["Authentik / 其他服务<br/>:9000"]
        end
    end

    %% ① 反向隧道建立（橙色）
    CX_R ==>|"① 主动外连 :443 穿透 NAT<br/>主站 /YOUR_SECRET_PATH (DNS → burner)"| B_CADDY
    BX_X -.->|"① CORE_UUID<br/>注册反向通道"| BX_VOUT

    %% ① & ③ 共用隐藏路径分流（紫色）
    B_CADDY -->|"①③ 命中主站 /YOUR_SECRET_PATH*<br/>明文 h2c"| BX_X

    %% ② 公网访客业务回源（蓝色）
    User -->|"② 第 1 次 TLS 握手<br/>HTTPS :443 正常业务请求"| B_CADDY
    B_CADDY -->|"② 正常路径 / 副站 · 第 2 次 TLS<br/>SNI=原域名 · flush_interval -1"| BX_T
    BX_T -->|"② routing → core-caddy"| BX_VOUT
    BX_VOUT -.->|"② 经已建立的反向隧道回源"| CX_R
    CX_R -->|"② routing: reverse-in"| CX_F
    CX_F -->|"② 终结第 2 次 TLS<br/>127.0.0.1:443"| C_CADDY
    C_CADDY -->|"② netbird.example.com"| APP_NB
    C_CADDY -->|"② auth.example.com"| APP_AUTH

    %% ③ parasite 正向代理（绿色）
    P_IN -->|"③ 本地代理流量"| P_OUT
    P_OUT ==>|"③ HTTPS :443<br/>主站 /YOUR_SECRET_PATH"| B_CADDY
    BX_X -->|"③ PARASITE_UUID<br/>routing → direct"| BX_DIR
    BX_DIR -->|"③ 直连出公网"| Internet

    linkStyle 0,1 stroke:#f59e0b,stroke-width:2px
    linkStyle 2 stroke:#8b5cf6,stroke-width:2px
    linkStyle 3,4,5,6,7,8,9,10 stroke:#3b82f6,stroke-width:2px
    linkStyle 11,12,13,14 stroke:#10b981,stroke-width:2px
```

```mermaid
sequenceDiagram
    autonumber
    participant Parasite as parasite<br/>(可选 · SOCKS5 :10808)
    participant User as 公网访客
    participant BCaddy as burner Caddy<br/>(:443)
    participant BXray as burner Xray<br/>(:18443 / :18444)
    participant CXray as core Xray<br/>(内网)
    participant CCaddy as core Caddy & 业务<br/>(:443)

    rect rgba(245, 158, 11, 0.10)
        Note over BCaddy, CXray: 阶段一：隧道建立（core 主动穿透 NAT，无需公网 IP 与入站端口）
        CXray->>BCaddy: DNS 解析主站域名，主动外连 HTTPS :443<br/>VLESS + XHTTP + TLS (h2) · /YOUR_SECRET_PATH
        BCaddy->>BXray: 命中 @xhttp 隐藏路径，明文 h2c 转发至 :18443
        BXray-->>CXray: 校验 CORE_UUID 通过，动态注册虚拟出站 [core-caddy] 并保活
    end

    rect rgba(59, 130, 246, 0.10)
        Note over User, CCaddy: 阶段二：真实业务回源（主站自伪装 + 副站复用 + 保留真实访客 IP）
        User->>BCaddy: 第 1 次 TLS 握手，访问主站正常路径或副站<br/>(netbird.example.com / auth.example.com)
        BCaddy->>BXray: 写入 X-Forwarded-For，带原始 SNI 发起第 2 次 TLS<br/>转交本地 :18444 [caddy-public-entrance] (tunnel)
        BXray->>CXray: 目标重写为 127.0.0.1:443，经 [core-caddy] 隧道倒灌回 core
        CXray->>CCaddy: 打标 [reverse-in]，经 firewall 白名单仅放行 127.0.0.1:443/tcp
        CCaddy-->>User: 终结第 2 次 TLS (DNS-01)，trusted_proxies 还原真实 IP<br/>交由本地业务处理并原路返回
    end

    rect rgba(16, 185, 129, 0.10)
        Note over Parasite, BXray: 阶段三：个人正向代理（可选 · 复用同端口与伪装站，与 core 完全隔离）
        Parasite->>BCaddy: 携带 PARASITE_UUID 访问主站 /YOUR_SECRET_PATH<br/>VLESS + XHTTP + TLS (h2)
        BCaddy->>BXray: 命中 @xhttp 隐藏路径，明文 h2c 转发至 :18443
        BXray->>BXray: 校验为 PARASITE_UUID + sniffing 嗅探<br/>经 [direct] 直连公网（不进 core 隧道）
    end

    rect rgba(139, 92, 246, 0.10)
        Note over User, CXray: 阶段四：热切换 burner（换机或故障时，改 DNS 即恢复高可用）
        CXray->>BCaddy: 旧隧道断开，DNS TTL 过期后解析新 burner IP 自动重连
        User->>BCaddy: 访客流量随 DNS 切入新 burner（自动签证书），core 全程零改动
    end
```

---

## 角色与目录结构

```text
VMore/
├── burner/               # 公网可弃式边缘节点（只需开放 80/443）
│   ├── Caddyfile         # 自动 HTTPS、隐藏路径 h2c 分流、其余路径回源隧道
│   └── config.jsonc      # Xray：18443 接 XHTTP、18444 接业务回源、分流 core/parasite
├── core/                 # 内网真实业务节点（无需公网 IP 与端口映射）
│   ├── Caddyfile         # DNS-01 自动签发证书、trusted_proxies 透传真实 IP、本地服务反代
│   └── config.jsonc      # Xray：主动连 burner 建反向隧道、freedom.firewall 锁定 127.0.0.1:443
└── parasite/             # 可选：复用同一伪装站的个人日常正向代理
    └── config.jsonc      # Xray：本地 SOCKS5 :10808，使用独立 PARASITE_UUID 出公网
```

---

## 环境要求

- **Xray-core**：需使用支持 `XHTTP` 传输、VLESS 原生 `reverse`、`tunnel` 协议及 `freedom` `firewall` 规则的最新版本。
- **Caddy**：
  - `burner` 端：标准官方二进制即可（公网直接走 HTTP-01 / TLS-ALPN-01 自动签发证书）。
  - `core` 端：需编译对应 DNS 服务商插件（示例中为 `caddy-dns/cloudflare`，用于无公网环境下的 DNS-01 签发）。

---

## 快速部署

### 1. 规划并替换占位符

复制各目录配置前，统一生成并替换以下参数：

| 占位符                  | 说明                                                    | 涉及文件                                                                                   |
| ----------------------- | ------------------------------------------------------- | ------------------------------------------------------------------------------------------ |
| `netbird.example.com` | 主业务域名，同时作为 XHTTP 伪装站与隧道接入点           | `burner/Caddyfile`、`core/Caddyfile`、`core/config.jsonc`、`parasite/config.jsonc` |
| `auth.example.com`    | 副业务域名示例（可按需增删，直接复用已有隧道）          | `burner/Caddyfile`、`core/Caddyfile`                                                   |
| `/YOUR_SECRET_PATH`   | XHTTP 隐藏路径，建议使用高熵随机字符串                  | `burner/*`、`core/config.jsonc`、`parasite/config.jsonc`                             |
| `CORE_UUID`           | `core` 反向隧道专用 UUID（`xray uuid` 生成）        | `burner/config.jsonc`、`core/config.jsonc`                                             |
| `PARASITE_UUID`       | `parasite` 正向代理专用 UUID（不需要可整块删除）      | `burner/config.jsonc`、`parasite/config.jsonc`                                         |
| `CF_API_TOKEN`        | Cloudflare DNS API Token（环境变量传入 `core` Caddy） | `core/Caddyfile`                                                                         |

> **注意**：`CORE_UUID` 与 `PARASITE_UUID` 必须严格区分。`burner` 侧为 `CORE_UUID` 配置了 `reverse` 字段，不能被 `parasite` 复用。

### 2. 配置 DNS 解析

将所有需要经 `burner` 暴露的域名（如 `netbird.example.com`、`auth.example.com`）的 `A` / `AAAA` 记录指向 `burner` 的公网 IP。建议将 **TTL 设为 60s**（或使用短 TTL）以便快速切换。

### 3. 启动 `burner`（公网 VPS）

确保防火墙仅放行公网 `80/tcp`、`443/tcp`（及可选 `443/udp`），分别启动 Xray 与 Caddy：

```bash
xray run -c burner/config.jsonc
caddy run --config burner/Caddyfile
```

### 4. 启动 `core`

配置好 `CF_API_TOKEN` 环境变量后，启动内网 Caddy 与 Xray：

```bash
export CF_API_TOKEN="your_cloudflare_api_token"
caddy run --config core/Caddyfile
xray run -c core/config.jsonc
```

`core` 的 Xray 会自动通过 `netbird.example.com:443` 发起 `VLESS + XHTTP + TLS (h2)` 连接到 `burner` 并建立反向隧道。连接成功后，外部即可直接通过 `https://netbird.example.com` 和 `https://auth.example.com` 访问内网服务。

### 5. （可选）启动 `parasite`

在个人设备上运行：

```bash
xray run -c parasite/config.jsonc
```

将系统或代理软件指向 `socks5://127.0.0.1:10808`，即可复用同一 `burner` 节点与真实业务伪装站出网。

## 高可用与热切换（更换 Burner）

当现有公网 VPS 需要下线、更换机房或遭遇故障时：

1. 在新 VPS 上部署完全相同的 `burner/Caddyfile` 与 `burner/config.jsonc` 并启动服务。
2. 将 DNS 解析中的 `netbird.example.com` 及所有副站域名指向新 VPS 的公网 IP。
3. 等待 DNS TTL 过期后：
   - 新 `burner` 自动通过 ACME 完成证书签发；
   - `core` 检测到连接中断并解析到新 IP，自动重连建立反向隧道；
   - 外部流量无缝切入新节点，**全程无需登录修改 `core` 配置**。

当无公网 VPS 可用时，也可切换到 core 本身，提供仅内网服务：

1. 无须任何修改，将 DNS 解析中的 `netbird.example.com` 及所有副站域名指向 core 的 IP 即可。
2. 可按需暂停 core 端 Xray 以免产生无效自指重连日志

## 安全模型说明

- **内网最小权限隔离**：`core/config.jsonc` 的 `to-local-caddy` 出口内置了 `firewall` 白名单，仅允许隧道流量访问 `127.0.0.1:443`（TCP），其余任何目标 IP 与端口均直接 `block`。即便 `burner` 沦陷，攻击者也无法借隧道横向扫描或探测内网其他端口。
- **TLS 终结边界（TLS Bridging）**：业务请求会在 `burner` 的 Caddy 完成一次 TLS 终结，再经反向隧道与 `core` 的 Caddy 建立第二次 TLS 握手（带原始域名 SNI）。这种设计免除了复杂的协议分流配置、天然支持同域名 gRPC + WebSocket 混跑，但意味着 `burner` 内存中可见七层业务明文（若业务本身自带端到端加密，如 NetBird Relay 内的 WireGuard 流量，则数据面仍不可见）。请勿在完全不可信的第三方机器上托管高敏感明文控制面。
- **真实来源 IP 透传**：`core/Caddyfile` 已配置 `trusted_proxies static 127.0.0.1/32`，确保后端日志与鉴权服务能正确获取访客真实 IP，而非 `127.0.0.1`。

## License

Licensed under the [Apache-2.0](LICENSE.txt) License.
