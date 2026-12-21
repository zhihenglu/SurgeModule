# Surge 配置维护与上游更新

> 核对日期：2026-12-21。`Surge.conf` 是可直接导入 Surge 6（iOS/macOS）的完整配置模板；节点与订阅地址需使用者自行填写，规则集引用上游公开仓库地址，不随本仓库分发。

## 上游版本

- **Surge iOS 稳定版：6.1.0**（2026-12-15 前后上架 App Store，取代 6.0.1；6.0.1 约 2026-11-20 上架、取代 5.23.0）。6.0 重构：新 Home 首页（可排布的卡片仪表盘）、iOS 26 Liquid Glass 界面、更快的请求列表、Profile History（每次保存即一版，可比对回滚，编辑器实时校验语法）、MCP 服务端、与 Surge Mac 6.12 共享的引擎。5.23.0（2026-10-12 发布）已退役，其新特性 MASQUE 代理、策略组级代理链（组级 `underlying-proxy`）、`event-script` 事件（`engine-started` / `profile-reloaded`）均已并入 6.0。介绍页：https://nssurge.com/surge-ios-6
- **Surge iOS 6.1.0（已上架 App Store，为当前稳定版）：** Smart Group 3.0（按传输速度选路、Google 全部域名含 YouTube 视为同一站点统一选路、直连 IP 按 ASN 分组、underlying-proxy 指向 Smart 组时握手被断自动换成员重试，**无需改配置**）并新增 Smart Decisions 决策记录页；Linked Profiles（链接配置）来到 iOS；新增 `client-fingerprint`、`ech-config`、`reality-mldsa65-verify`、TrustTunnel `client-random-prefix`、WireGuard / Tailscale `peer-passthrough-ports` 等参数（与 Mac 6.13.0 同步）；脚本内存大幅降低；新版 Web Dashboard；日 / 韩 / 俄本地化；电池诊断。**[IP Rewrite] 的 `reflect` 动作已被移除（因 App Store 政策，旧行被忽略），已随 6.1.0 在稳定版生效**，见下方模块说明。
- **授权变化（6.0 起）：** Surge iOS 6 不再提供免费层级，新用户 7 天试用后需购买授权；Home 新首页、Profile History、MCP 服务端三项新功能需有效更新订阅，其余功能与全部代理协议随更新提供。
- **Surge Mac 6.12.0 正式版**（2026-11-17 发布，与 Surge iOS 6 共享引擎）：新增 **`vless` 代理协议**——RAW / WebSocket / gRPC / XHTTP 传输，TLS / REALITY / VLESS Encryption（`encryption`，ML-KEM-768 + X25519）加密，支持 `xtls-rprx-vision` 流与 `vless://` 分享链接导入；另新增 `ws-http-upgrade=true`（VMess / Trojan / VLESS 切 HTTPUpgrade 传输）、TrustTunnel `client-random-auth-key`、加密 DNS 跟随 `dns-follow-interface`、DNS 查询 1 / 2 / 4 秒重发、5 秒无应答即失败。手册：https://manual.nssurge.com/policies/vless.html 。**Surge iOS 6.0.1 / Mac 6.12.0+ 可用 VLESS**，5.23.0 不支持。
- **Surge Mac 6.11.0 正式版**（2026-11-10 发布）：新增 `[MITM] server-certificates`（用自有证书解密指定域名，适合证书锁定 / 不信任用户 CA 的 App）、`[General] log-file-size-limit`（日志文件大小上限，单位 MB，未设置时 iOS 默认 50 MB、Mac 默认 200 MB；**6.13.0+ 起改为按设备保存的诊断设置，写在配置里会被忽略、保存时移除**）、`socks5-listen` 支持 `username:password@` 认证。
- **Surge Mac 6.13.0 正式版**（2026-12-14 发布，Build 13100；2026-11-19 起 Beta、最新 Beta Build 13090 于 2026-12-13；对应 iOS 6.1.0，已转正）：新增 `client-fingerprint`（TLS-over-TCP 代理发送真实客户端 ClientHello：`apple-26` / `chromium-155` / `auto`（默认，即 `apple-26`）/ `none`（旧行为），适用于 HTTPS / SOCKS5-TLS / HTTP/2 / TrustTunnel / Trojan / AnyTLS 及带 TLS 或 REALITY 的 VMess / VLESS）、`ech-config`（Encrypted Client Hello，需自行提供 ECHConfigList，不可与 REALITY 同用）；Smart Group 改进（出口更稳、故障切换更快、按首兆字节耗时评分，**无需改配置**）。Build 12950 新增：WireGuard `private-key-keystore-name`（私钥放 keystore，不写明文 `private-key`，跨设备同步可用各自不同的密钥）、Tailscale `listen-port`（直连 UDP 走固定端口）、`ecn` 扩展到 TCP 代理（macOS 15+ / iOS 18+）、[Map Local] 远程文件 `update-interval`（0 为 24 小时默认、负值关闭自动更新）、PROCESS-NAME 规则 `include-children`（同时匹配 App 子进程与系统服务，Mac）。Build 13010 新增：Smart Group 3.0（按传输速度选路，选路更稳、故障切换更快、评分更准，**无需改配置**）、VLESS REALITY `reality-mldsa65-verify`（ML-DSA-65 握手签名验证，分享链接对应 `pqv` 参数）、Tailscale `magic-dns-short-name`（裸节点名如 `nas` 也能解析并走 tailnet，默认关闭）、VIF Lockdown 测试版（Mac，`vif-lockdown = true`，增强模式中断时阻止流量直连物理网络）、新版 Web Dashboard（取代 yasd）与 HTTP API `GET /v1/traffic/speed`；**诊断设置改为按设备保存**：`loglevel`、`log-file-size-limit`、`debug-cpu-usage`、`debug-memory-usage` 四个配置键在 6.13.0+ 被忽略、保存配置文件时移除，改在「设置 - 诊断设置」里调；`test-timeout` 也延长 QUIC 代理的握手超时。Build 13090 新增：TrustTunnel `client-random-prefix=<hex>[/<mask>]`（服务端按 client random 前缀放行客户端，不可与 `client-random-auth-key` 同用）、WireGuard / Tailscale `peer-passthrough-ports`（peer access 开启时，peer 连到所列端口的连接原样交系统网络栈、保留真实地址，替代默认屏幕共享端口）；Smart Group 把 Google 全部域名（含 YouTube）与同 ASN 直连 IP 各视为同一站点；MitM 主机证书改用 P-256（新生成 CA 仍为 RSA-2048，可导入 ECDSA CA——更正上轮「新 CA 改用 ECDSA」的说法）；[WireGuard] / [Tailscale] 段 `dns-server = system` 从未生效、新版不再接受；SSH 默认后量子混合密钥交换 `mlkem768x25519-sha256`；VIF 转发的空闲 QUIC 连接保留 180 秒。
- **Surge Mac 6.13.1 Beta（Build 13110，2026-12-17）与 Surge iOS 6.1.1 Release Candidate（TestFlight，2026-12-17）：** 均为修复版——UDP 新会话首包延迟、AnyTLS 崩溃、AND / OR / NOT 子规则的 `update-interval` / `requires-resolve` 保存时丢失（iOS 另修严格证书校验客户端的 HTTPS 解密等），**无新配置语法、无需改配置**。官方 2026-12-16 另称筹备 Surge Mac 7.0、假期暂停 Beta 构建，7.0 授权模式不变、有效更新订阅免费升级。
- **Surge tvOS 6.0**（与 iOS 6 同期发布）：新引擎上 Apple TV，启动页重构，Ponte 多通道配置。
- **Surge iOS 6 引擎其他能力**（与 Mac 6.11 / 6.12 共享）：MCP 服务端（`http-api` + `http-api-mcp = true`，让 AI 客户端控制 Surge，默认关闭）、配置版本历史（Profile History）、规则集条目上限取消、内置 SOCKS5 支持 UDP 转发、QUIC 自适应拦截（仅拦截能回落 TCP 的 App）、Tailscale 出口节点与子网路由、WireGuard 监听端口、`$response.trailers`。
- **Surge 测试版新特性 [IP Rewrite]**：在 VIF 的 IP 层按目标地址处理数据包（`reflect` / `reject` / `drop`），先于任何规则与策略生效。来源：NobyDa 频道 https://t.me/NobyDa/1141 ；本仓库 `surge/LocalDevVPN.module` 即该帖示例模块（本机开发回环），已接入 `Surge.conf` 的 `[Module]` 段。**该模块依赖 `reflect` 动作：iOS 6.1 发布说明称 reflect 已因 App Store 政策移除（手册标注 iOS 6.2.0+ / Mac 6.13.0+，旧行被忽略、不报错），升级到 iOS 6.1.0 / Mac 6.13.0 后 10.7.0.1 回环已失效；仅 iOS 6.0.1 / Mac 6.12.0 及以下可用。引用按现状保留。**
- **规则集上游**（`blackmatrix7/ios_rule_script`，`raw.githubusercontent.com` 直引，2026-11-06 复核全部有效）：
  - 国际：`rule/Surge/Global/Global.list` → 代理
  - 国内：`rule/Surge/China/China.list` → 直连
  - AI：`OpenAI` / `Claude` / `Anthropic` / `Gemini` / `Copilot` → 🤖 AI 助手策略组
- **模块**：`[Module]` 段仅引用 `LocalDevVPN.module`（测试版特性示例），通过 `raw.githubusercontent.com/zhihenglu/SurgeModule/master/surge/` 直引，随本仓库更新自动生效；本仓库自有模块未接入本配置。

## 本轮适配结论（2026-12-21）

- **上游头条变化：Surge Mac 6.13.0 正式版（Build 13100，2026-12-14）与 Surge iOS 6.1.0（App Store，2026-12-15 前后）转正**，上一轮预置的 Beta / 发布说明能力（Smart Group 3.0、Smart Decisions、Linked Profiles（iOS）、`client-fingerprint`、`ech-config`、`reality-mldsa65-verify`、TrustTunnel `client-random-prefix`、WireGuard / Tailscale `peer-passthrough-ports` 等）成为稳定版能力；**`reflect` 移除随之在稳定版生效**，`LocalDevVPN.module` 在 iOS 6.1.0 / Mac 6.13.0 上已失效（旧行被忽略、不报错），引用按既有口径保留、不下线，SideStore 等本机开发工具需改回专用 LocalDevVPN 类 App。2026-12-17 的 Mac 6.13.1 Beta / iOS 6.1.1 RC 均为修复、无新语法。规则集地址、规则分类（AI / 国际 / 国内）与策略组结构无变化，`[Rule]` 段保持不变。
- 本轮适配为版本口径更新：配置头部适用版本改为 iOS 6.1.0+ / Mac 6.13.0+、核对日期改为 2026-12-21，各注释示例的「Beta」标注改为正式版口径，默认仍不启用；README 同步改写上游版本与本轮结论。既有注释示例不变：TrustTunnel `client-random-prefix`、WireGuard / Tailscale `peer-passthrough-ports` 与 `dns-server = system` 失效说明（说明文字形式预置，本配置未建对应段落）、[Module] 段 reflect 移除警告、VLESS REALITY `reality-mldsa65-verify`、Tailscale `magic-dns-short-name`、`vif-lockdown = true`（功能仍为 Beta，Mac）——以上均为 iOS 6.1.0 / Mac 6.13.0 正式版能力。其余既有注释示例不变：`block-quic = all-proxy`（全局 QUIC 策略，5.14.6+）、`http-api` + `http-api-mcp`（Surge 6 MCP，密钥即全部权限、仅限可信网络；Home、Profile History、MCP 三项需有效更新订阅）、MASQUE 代理行（5.22.0+）、`event-script` 事件脚本（5.22.0+）、组级 `underlying-proxy` 代理链说明（5.22.0+）、VLESS 代理示例三行（RAW + REALITY + Vision、WebSocket + TLS、XHTTP + REALITY，另附 `encryption` 与 `ws-http-upgrade` 说明，**App Store 6.0.1 / Mac 6.12.0+ 稳定版能力**）、`[MITM] server-certificates`（6.11.0+）、`[General] log-file-size-limit`（6.11.0+，**6.13.0+ 起改为设备设置、配置键被忽略**）、`client-fingerprint` 与 `ech-config`（iOS 6.1.0 / Mac 6.13.0 正式版；前者默认 auto 即 apple-26，显式设置才需改行，后者需自行提供 ECHConfigList）、`ecn`（TCP 代理，iOS 6.1.0 / Mac 6.13.0，macOS 15+ / iOS 18+）、WireGuard `private-key-keystore-name` 与 Tailscale `listen-port`（iOS 6.1.0 / Mac 6.13.0，说明文字形式预置，本配置未建对应段落）、[Map Local] 远程文件 `update-interval`（iOS 6.1.0 / Mac 6.13.0）、PROCESS-NAME 规则 `include-children`（Mac 6.13.0）。
- **注意 iOS 6.1.0 / Mac 6.13.0 起的诊断设置变化（已在稳定版生效）：** `loglevel`、`log-file-size-limit`、`debug-cpu-usage`、`debug-memory-usage` 改为按设备保存，配置里的写法会被忽略、保存时移除。本配置保留 `loglevel = notify` 这一行（6.12.0 及以下仍以配置为准），并在行首加了注释说明；`log-file-size-limit` 的注释也已同步。升级后如需调日志级别或大小，改在「设置 - 诊断设置」里调。
- `extended-matching` 仍需 Surge 5.8.0+；Surge 6 已取消规则集条目上限，本配置的规则量级不受影响。

## 本仓库配置与维护结论

- `Surge.conf` 不含任何节点信息：`[Proxy]` 仅保留直连出口，节点由 `[Proxy Group]` 中的「🚀 我的节点」经 `policy-path` 订阅托管引入。使用者必须把 `你的订阅地址` 替换为自己的订阅链接，否则策略组无可用节点。
- 规则只分三类：AI（→ 🤖 AI 助手）、国际（→ ✈️ 节点选择）、国内（→ DIRECT），另有 LAN 与 GEOIP 兜底；不含去广告等附加规则集。
- `[General]` 中 `ipv6 = true` 为显式开启；若所在网络 IPv6 异常导致测速失败，可改回 `false`。
- 策略组采用「可见业务组 + 隐藏地区 smart 组」两层结构（节点选择 / AI 助手 / 地区组），地区组按节点名正则自动归类；订阅节点命名不含地区关键词时，对应地区组为空，属正常现象。
- `[MITM]` 默认仅占位：`ca-passphrase` 为示例值必须修改；`hostname = %APPEND%:` 保留各模块自带域名，使用抓包/重写类模块前需在 Surge 内生成并信任 CA 证书。
- 中国大陆网络首次导入时，`raw.githubusercontent.com` 可能直连不可达：规则集更新失败不影响已缓存规则的运行，但新设备首次导入建议在代理可用环境下进行。
- 规则集由上游仓库维护，本仓库不做快照；上游更新后 Surge 会自动拉取，无需手动同步。

## 快速上手

1. 把 `Surge.conf` 导入 Surge（iCloud Drive / 文件分享 / 托管配置均可）。
2. 在「策略组」里找到「🚀 我的节点」，填入订阅地址并更新。
3. 需要模块功能（去广告、任务、Cookie 等）时：生成并信任 MITM 证书后，在「模块」中启用对应模块。
4. `extended-matching` 相关规则若提示不支持，请将 Surge 升级到 5.8.0 以上；想用 `LocalDevVPN.module` 的本机回环功能需 iOS 6.0.1 / Mac 6.12.0 及以下（reflect 已在 iOS 6.1 / Mac 6.13.0 移除，升级后失效）。
5. 首次导入建议在代理可用网络下进行（规则集托管在 `raw.githubusercontent.com`）。

## 文件说明

| 文件 | 说明 |
|---|---|
| `Surge.conf` | 完整配置模板：通用、代理、策略组、规则、重写、MITM、模块 |
| `README.md` | 本说明：上游版本核对与维护结论 |
| `LocalDevVPN.module` | 测试版 [IP Rewrite] 示例模块：本机开发回环（来源 NobyDa） |
| `*.module` / `*.sgmodule` / `*.list` | 本仓库自有 Surge 模块与规则片段 |
