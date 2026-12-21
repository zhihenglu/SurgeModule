# Mihomo 配置维护与上游更新

> 核对日期：2026-12-21。`mihomo.json` 是 Sub-Store 配置生成脚本；生成的完整配置及节点列表取决于运行时订阅输入。

## 上游版本

- **最新稳定版：v1.19.35**，发布于 2026-12-12（UTC）。新增 fake-IP redir-host 映射开关、XHTTP HTTP/2 流接收窗口、GOST relay WebSocket，以及 Snell v6 可选 `userkey`；修复包含 IPv6 Hysteria2 端口跳跃链接转换、DIRECT UDP 源端口冲突自循环、TUIC ECH 拨号及其他问题。
- **最新预发布通道：Prerelease-Alpha**（滚动预览，不是固定的语义化版本号），官方页面显示最近同步于 2026-12-21 02:16:46（CST）。新增 Tailscale outbound `advertise-tags`（OAuth client secret 作为 auth-key 时需要标签）、兼容 `type: sudoku` 的 Tsudoku v2、以及 `/group/{name}/delay` 的 `keep-fixed=true` 可选参数；另有 macOS 进程路径回退及 Mieru 更新。
- v1.19.34 的 TUN 自动路由修复通过更新内置 `sing-tun` 到 v0.4.29 带入，涉及 IPv6 自动路由规则优先级/顺序以及不支持内核 IPv6 时的严格路由处理。当前模板启用 IPv6、`tun.auto-route` 和 `strict-route`，因此该引擎修复相关；它没有要求增加或迁移 Mihomo 配置字段。本模板继续显式设置 `tun.stack: mixed`，并保持未设置 `tun.dns-mode`，避免改变既有平台相关 DNS 行为。

## 本仓库配置更新结论

- v1.19.35 新增协议、listener、转换器和可选性能参数均不要求本配置迁移字段；Snell v6 的可选 `userkey` 只在相应节点需要时使用，本模板没有要补写的固定节点参数。
- 最新 Alpha 的 Tailscale `advertise-tags` 与 Tsudoku v2 参数属于具体代理节点；`cleanProxies()` 保留订阅节点的原有字段，但模板没有静态 Tailscale/Sudoku 节点或需统一补写的参数。`keep-fixed=true` 是延迟测试 API 的可选查询参数，不改变省略参数时的既有行为，也不要求修改 YAML。当前模板未启用这些功能，因此不改动 `mihomo.json`。
- 保留 `fake-ip-filter-mode: rule` 下已显式注明 `real-ip` 的过滤规则：`cn_domain` 规则集及 `lan`、`local` 后缀规则均已有动作。
- v1.19.35 提供可选 `fake-ip-disable-mapping`；关闭映射会改变 `real-ip` 过滤结果后续按域名参与路由的行为。本模板的 `cn_domain` 规则集范围较广，不适合仅按“小量过滤 IP”的用例推断应关闭映射，因此不启用该选项。
- v1.19.35 修正 Mihomo 默认 Fake-IP 过滤列表中的 `dns.msftncsi.com`、`www.msftncsi.com` 拼写。本脚本采用显式自定义过滤规则；目前没有确认目标设备因 Windows NCSI 探测出现问题，因此不额外加入规则以避免改变解析行为。
- v1.19.35 的 XHTTP `max-receive-buffer-per-stream` 是可选 HTTP/2 流接收窗口，留空沿用现有默认值；增大可能增加内存和负载延迟。GOST relay WebSocket 与 Snell v6 `userkey` 也只影响使用这些协议/参数的节点。本模板不预设对应节点参数，因此不加入可选字段或改变代理、DNS 行为。
- v1.19.35 已包含 TUIC ECH 拨号修复：此前已有 `ech-opts` 也可能未在 TLS 握手中应用；sniffer skipList 修复避免零字节关闭连接导致缓存污染。二者均不要求本模板迁移。最新 Alpha 的 IPv6 Hysteria2 端口跳跃修复针对链接转换器；当前 `mihomo.json` 不负责 URI 转换，故无需改动。
- 继续采用 `MetaCubeX/meta-rules-dat` 的 `.mrs` 规则集，并保留现有 DNS、分流、策略组、订阅节点筛选及空地区组处理逻辑；不以预发布内核替代稳定版作为验证基线。

## 校验记录

- **2026-12-21**：官方最新稳定版仍为 **v1.19.35**；使用官方稳定版实际运行 `mihomo.json` 的 `main()` 分别生成空订阅及含一个测试 SOCKS5 节点的配置，两份结果执行 `mihomo -t` 均通过。下载资产 SHA-256 与 GitHub Release API 官方摘要一致；最新 Alpha 变化已审阅，本轮无配置迁移项。
- **2026-11-30**：官方最新稳定版仍为 **v1.19.34**；使用官方稳定版实际运行 `mihomo.json` 的 `main()` 分别生成空订阅及含一个测试 SOCKS5 节点的配置，两份结果执行 `mihomo -t` 均通过。下载资产 SHA-256 与 GitHub Release API 的官方摘要一致；Alpha 变更已审阅，本轮未发现应迁移到模板的配置字段。
- **2026-11-23**：官方最新稳定版仍为 **v1.19.34**；使用官方稳定版实际运行 `mihomo.json` 的 `main()` 分别生成空订阅及含一个测试 SOCKS5 节点的配置，两份结果执行 `mihomo -t` 均通过。下载资产 SHA-256 与 GitHub Release API 的官方摘要一致；Alpha 变化已审阅，本轮不改生成脚本或配置行为。
- **2026-11-16**：使用官方 Mihomo **v1.19.34**，通过 `mihomo.json` 的 `main()` 分别生成空订阅及含一个测试 SOCKS5 节点的配置；两者执行 `mihomo -t` 均通过。另确认 IPv6、`mixed` 栈、`auto-route`、`strict-route`、未设置 `dns-mode`、Fake-IP 规则动作、11 个 `.mrs` provider 及最终路由规则等输出不变量。下载资产 SHA-256 与官方发布值一致。
- **2026-11-09**：使用 v1.19.33 对空订阅及示例节点配置进行检查，均通过。

配置解析测试不替代真实订阅、远程规则集加载或目标设备上的 TUN 路由/IPv6 连通性测试。

## 上游更新记录

| 日期 | 版本/通道 | 与本配置相关的结论 |
|---|---|---|
| 2026-09-30（UTC） | v1.19.32（稳定） | TUN 栈默认值更新为 `mips`；本配置显式指定 `mixed`，保持现有行为。 |
| 2026-10-13 22:26:56（CST） | Prerelease-Alpha | DoH 连接管理、Fake-IP 重载状态、Mieru 更新及若干实现修复；不要求迁移配置。 |
| 2026-10-21（UTC） | v1.19.33（稳定） | 新增可选 TUN `dns-mode`；本配置保持未设置以保留原有平台相关 DNS 行为。 |
| 2026-10-25 08:43:14（CST） | Prerelease-Alpha | 新增 Mieru 空闲 TCP 连接关闭及 SOCKS 域名长度溢出修复；无需更改配置。 |
| 2026-10-30 17:50:47（CST） | Prerelease-Alpha | 新增 CLI `ss-password` 生成及 HTTP CONNECT 响应数据保留；无需更改配置。 |
| 2026-11-06 11:18:53（CST） | Prerelease-Alpha | 新增 Snell v6、EasyTier 数据面修复、httpupgrade 链接转换及 Shadowsocks 多用户支持；无需更改本配置。 |
| 2026-11-11（UTC） | v1.19.34（稳定） | 新增 Snell v6、Shadowsocks 多用户及 CLI 能力；内置 sing-tun v0.4.29 修复 TUN IPv6 自动路由；不要求本配置迁移。 |
| 2026-11-15 18:16:49（CST） | Prerelease-Alpha | 修正 `subscription-userinfo` 错误格式符，并为 Snell v6 outbound 增加可选 `userkey`；本配置无需改动。 |
| 2026-11-16（UTC） | 例行核查 | v1.19.34 的空订阅和示例节点生成配置检查通过；不改动生成脚本。 |
| 2026-11-20 08:50:04（CST） | Prerelease-Alpha | 新增 XHTTP 过期连接处理、Fake-IP 映射开关，并修正默认过滤列表的 `msftncsi` 拼写；按本仓库显式过滤规则与稳定性要求，本轮不迁移配置。 |
| 2026-11-23 | 例行核查 | 稳定版仍为 v1.19.34；空订阅和示例节点生成结果均通过稳定版 `-t` 检查。 |
| 2026-11-29 09:21:43（CST） | Prerelease-Alpha | 新增 GOST relay WebSocket 与 XHTTP 可选 HTTP/2 接收窗口；另含 Mieru 更新及 XHTTP、Tailscale、Hysteria、VMess、DNS 修复。本模板无需启用 Alpha 专属字段。 |
| 2026-11-30 | 例行核查 | 稳定版仍为 v1.19.34；空订阅和示例 SOCKS5 节点生成结果均通过稳定版 `-t` 检查。 |
| 2026-12-05 08:22:11（CST） | Prerelease-Alpha | 修复零字节关闭连接导致的 sniffer skipList 污染，并修复 TUIC outbound 拨号时未应用现有 `ech-opts`；不涉及本模板迁移。 |
| 2026-12-07 | 例行核查 | 稳定版仍为 v1.19.34；空订阅和示例 SOCKS5 节点生成结果均通过稳定版 `-t` 检查。 |
| 2026-12-11 15:51（CST） | Prerelease-Alpha | 同步至包含 IPv6 Hysteria2 端口跳跃链接转换修复的 Alpha；不涉及本模板配置生成。 |
| 2026-12-12（UTC） | v1.19.35（稳定） | 发布 Alpha 已有的 Fake-IP 映射开关、XHTTP 接收窗口、GOST WebSocket、Snell v6 `userkey` 等可选能力，并修复转换器及连接问题；不要求本模板迁移。 |
| 2026-12-21 02:16:46（CST） | Prerelease-Alpha | 新增 Tailscale `advertise-tags`、Tsudoku v2 及延迟测试 `keep-fixed=true` 可选 API 参数；另有 macOS 进程路径回退、Mieru 更新。未发现需要迁移本模板的全局配置字段。 |

## 上游来源

- [Mihomo v1.19.35 发布说明](https://github.com/MetaCubeX/mihomo/releases/tag/v1.19.35)
- [Mihomo Prerelease-Alpha 发布说明](https://github.com/MetaCubeX/mihomo/releases/tag/Prerelease-Alpha)
- [Mihomo v1.19.34 的 TUN 自动路由修复提交](https://github.com/MetaCubeX/mihomo/commit/478af2a57c48bdb8e85f6ed93b2c3735e90ceabd)
- [Mihomo Alpha Fake-IP 映射开关变更](https://github.com/MetaCubeX/mihomo/pull/3496)
- [Mihomo Alpha 默认 Fake-IP 过滤列表拼写修复](https://github.com/MetaCubeX/mihomo/pull/3481)
- [Mihomo XHTTP 可选接收窗口](https://github.com/MetaCubeX/mihomo/pull/3331)
- [Mihomo GOST relay WebSocket 支持](https://github.com/MetaCubeX/mihomo/pull/3507)
- [Mihomo DNS 网络重置时清除在途查询](https://github.com/MetaCubeX/mihomo/pull/3533)
- [Mihomo sniffer skipList 零字节连接修复](https://github.com/MetaCubeX/mihomo/pull/3550)
- [Mihomo TUIC 正确应用 ECH 配置修复](https://github.com/MetaCubeX/mihomo/pull/3564)
- [Mihomo 保留 IPv6 Hysteria2 端口跳跃链接转换修复](https://github.com/MetaCubeX/mihomo/pull/3610)
- [Mihomo 修复 DIRECT UDP 源端口冲突自循环](https://github.com/MetaCubeX/mihomo/pull/3616)
- [Mihomo Tailscale outbound `advertise-tags`](https://github.com/MetaCubeX/mihomo/pull/3632)
- [Mihomo 延迟测试保留固定选择（`keep-fixed=true`）](https://github.com/MetaCubeX/mihomo/pull/3626)
- [Mihomo Tsudoku v2 支持](https://github.com/MetaCubeX/mihomo/pull/3643)
- [Mihomo macOS 进程路径回退](https://github.com/MetaCubeX/mihomo/pull/3630)
- [Mihomo Mieru 版本更新](https://github.com/MetaCubeX/mihomo/pull/3638)
- [sing-tun v0.4.28 至 v0.4.29 变更](https://github.com/MetaCubeX/sing-tun/compare/v0.4.28...v0.4.29)
- [Mihomo 上游发布列表](https://github.com/MetaCubeX/mihomo/releases)
- [Mihomo TUN 官方配置说明](https://wiki.metacubex.one/en/config/inbound/tun/)
- [Mihomo DNS 官方配置说明](https://wiki.metacubex.one/en/config/dns/)

> 上游巡检与必要维护由仓库外的定时任务执行；仓库本身不包含自动更新器。每轮是否调整配置均以官方变更、配置适用性和实际校验结果为准。
