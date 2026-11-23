# Surge 配置维护与上游更新

> 核对日期：2026-11-23。`Surge.conf` 是可直接导入 Surge 6（iOS/macOS）的完整配置模板；节点与订阅地址需使用者自行填写，规则集引用上游公开仓库地址，不随本仓库分发。

## 上游版本

- **Surge iOS 稳定版：6.0.1**（约 2026-11-20 上架 App Store，取代 5.23.0 成为稳定版）。6.0 重构：新 Home 首页（可排布的卡片仪表盘）、iOS 26 Liquid Glass 界面、更快的请求列表、Profile History（每次保存即一版，可比对回滚，编辑器实时校验语法）、MCP 服务端、与 Surge Mac 6.12 共享的引擎。5.23.0（2026-10-12 发布）已退役，其新特性 MASQUE 代理、策略组级代理链（组级 `underlying-proxy`）、`event-script` 事件（`engine-started` / `profile-reloaded`）均已并入 6.0。介绍页：https://nssurge.com/surge-ios-6
- **授权变化（6.0 起）：** Surge iOS 6 不再提供免费层级，新用户 7 天试用后需购买授权；Home 新首页、Profile History、MCP 服务端三项新功能需有效更新订阅，其余功能与全部代理协议随更新提供。
- **Surge Mac 6.12.0 正式版**（2026-11-17 发布，与 Surge iOS 6 共享引擎）：新增 **`vless` 代理协议**——RAW / WebSocket / gRPC / XHTTP 传输，TLS / REALITY / VLESS Encryption（`encryption`，ML-KEM-768 + X25519）加密，支持 `xtls-rprx-vision` 流与 `vless://` 分享链接导入；另新增 `ws-http-upgrade=true`（VMess / Trojan / VLESS 切 HTTPUpgrade 传输）、TrustTunnel `client-random-auth-key`、加密 DNS 跟随 `dns-follow-interface`、DNS 查询 1 / 2 / 4 秒重发、5 秒无应答即失败。手册：https://manual.nssurge.com/policies/vless.html 。**Surge iOS 6.0.1 / Mac 6.12.0+ 可用 VLESS**，5.23.0 不支持。
- **Surge Mac 6.11.0 正式版**（2026-11-10 发布）：新增 `[MITM] server-certificates`（用自有证书解密指定域名，适合证书锁定 / 不信任用户 CA 的 App）、`[General] log-file-size-limit`（日志文件大小上限，单位 MB，未设置时 iOS 默认 50 MB、Mac 默认 200 MB）、`socks5-listen` 支持 `username:password@` 认证。
- **Surge Mac 6.13.0 Beta**（2026-11-19 发布，iOS 随后跟进）：新增 `client-fingerprint`（TLS-over-TCP 代理发送真实客户端 ClientHello：`apple-26` / `chromium-155` / `auto`（默认，即 `apple-26`）/ `none`（旧行为），适用于 HTTPS / SOCKS5-TLS / HTTP/2 / TrustTunnel / Trojan / AnyTLS 及带 TLS 或 REALITY 的 VMess / VLESS）、`ech-config`（Encrypted Client Hello，需自行提供 ECHConfigList，不可与 REALITY 同用）；Smart Group 改进（出口更稳、故障切换更快、按首兆字节耗时评分，**无需改配置**）。
- **Surge tvOS 6.0**（与 iOS 6 同期发布）：新引擎上 Apple TV，启动页重构，Ponte 多通道配置。
- **Surge iOS 6 引擎其他能力**（与 Mac 6.11 / 6.12 共享）：MCP 服务端（`http-api` + `http-api-mcp = true`，让 AI 客户端控制 Surge，默认关闭）、配置版本历史（Profile History）、规则集条目上限取消、内置 SOCKS5 支持 UDP 转发、QUIC 自适应拦截（仅拦截能回落 TCP 的 App）、Tailscale 出口节点与子网路由、WireGuard 监听端口、`$response.trailers`。
- **Surge 测试版新特性 [IP Rewrite]**：在 VIF 的 IP 层按目标地址处理数据包（`reflect` / `reject` / `drop`），先于任何规则与策略生效。来源：NobyDa 频道 https://t.me/NobyDa/1141 ；本仓库 `surge/LocalDevVPN.module` 即该帖示例模块（本机开发回环），已接入 `Surge.conf` 的 `[Module]` 段。**该模块需含 [IP Rewrite] 的版本（5.23.0+ / Surge 6 均已支持）**。
- **规则集上游**（`blackmatrix7/ios_rule_script`，`raw.githubusercontent.com` 直引，2026-11-06 复核全部有效）：
  - 国际：`rule/Surge/Global/Global.list` → 代理
  - 国内：`rule/Surge/China/China.list` → 直连
  - AI：`OpenAI` / `Claude` / `Anthropic` / `Gemini` / `Copilot` → 🤖 AI 助手策略组
- **模块**：`[Module]` 段仅引用 `LocalDevVPN.module`（测试版特性示例），通过 `raw.githubusercontent.com/zhihenglu/SurgeModule/master/surge/` 直引，随本仓库更新自动生效；本仓库自有模块未接入本配置。

## 本轮适配结论（2026-11-23）

- **上游头条变化：Surge iOS 6 已上架 App Store（6.0.1，约 11 月 20 日），取代 5.23.0 成为稳定版；Surge Mac 6.12.0 正式版 11 月 17 日发布；Surge tvOS 6.0 同期发布。** 配置头部的适用版本与 VLESS / MCP 注释已按新稳定版改写；规则集地址、规则分类（AI / 国际 / 国内）与策略组结构均无上游破坏性变化，`[Rule]` 段保持不变。
- 新版本能力以**注释示例**形式预置在配置中，默认不启用，需要时取消注释即可：`block-quic = all-proxy`（全局 QUIC 策略，5.14.6+）、`http-api` + `http-api-mcp`（Surge 6 MCP，密钥即全部权限、仅限可信网络；Home、Profile History、MCP 三项需有效更新订阅）、MASQUE 代理行（5.22.0+）、`event-script` 事件脚本（5.22.0+）、组级 `underlying-proxy` 代理链说明（5.22.0+）、VLESS 代理示例三行（RAW + REALITY + Vision、WebSocket + TLS、XHTTP + REALITY，另附 `encryption` 与 `ws-http-upgrade` 说明，**现已是 App Store 6.0.1 / Mac 6.12.0+ 稳定版能力**）、`[MITM] server-certificates`（6.11.0+）、`[General] log-file-size-limit`（6.11.0+）；本轮新增：`client-fingerprint` 与 `ech-config` 注释示例（6.13.0 Beta，Mac；iOS 随后跟进；前者默认 auto 即 apple-26，显式设置才需改行，后者需自行提供 ECHConfigList）。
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
4. `extended-matching` 相关规则若提示不支持，请将 Surge 升级到 5.8.0 以上；想用 `LocalDevVPN.module` 的本机回环功能需 Surge 6（或 5.23.0+）。
5. 首次导入建议在代理可用网络下进行（规则集托管在 `raw.githubusercontent.com`）。

## 文件说明

| 文件 | 说明 |
|---|---|
| `Surge.conf` | 完整配置模板：通用、代理、策略组、规则、重写、MITM、模块 |
| `README.md` | 本说明：上游版本核对与维护结论 |
| `LocalDevVPN.module` | 测试版 [IP Rewrite] 示例模块：本机开发回环（来源 NobyDa） |
| `*.module` / `*.sgmodule` / `*.list` | 本仓库自有 Surge 模块与规则片段 |
