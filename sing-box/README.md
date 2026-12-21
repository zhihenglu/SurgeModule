# sing-box 配置维护与上游更新

> 上游版本核对日期：2026-12-21；规则集链接验证日期：2026-10-24。配置由 `box.json` 与 Sub-Store 脚本 `sub-store.js` 共同生成；完整运行配置取决于订阅节点及脚本处理结果。

## 上游版本

- **最新稳定版：v1.14.10**，发布于 2026-12-18（UTC）。移除 CCM/OCM 服务（建议改用 ADE），并停止提供 Windows x86、Linux armv7l 桌面客户端构建；另含修复与改进。
- **最新预发布版：v1.15.0-beta.4**，发布于 2026-12-19（UTC）。新增 HTTP/2、HTTP/3 客户端连接轮换，WireGuard/Tailscale 协议嗅探与 `resolve` 动作的 `route_only`；NaiveProxy 的 `stream_receive_window` 现表示单流窗口，连接窗口用 `connection_receive_window`，旧 `quic_session_receive_window` 计划在 1.17.0 移除。**最新 Alpha：v1.15.0-alpha.18**（12 月 11 日），增加 Tailscale 端点重新认证支持。此前 beta.2 还加入 SSTP、按用户分配地址、`gateway_mac_address` 规则项及 TLS `disorder` 分片等能力，并弃用布尔型 `fragment`/`tls_fragment`、`record_fragment` 与 `tls_record_fragment`（均计划在 1.17.0 移除）；beta.3 仅列出修复与改进。
- 1.15 预览系列自 alpha.3 起引入 sing-tun 自有 TCP/IP 协议栈，并弃用 TUN 的 `stack` 字段。当前模板没有显式设置该字段；v1.14.10、beta.4 与 alpha.18 的说明没有要求迁移本模板的规则或代理字段，因此保留现有配置，不把预览功能当作稳定版能力。

## 本仓库配置与维护结论

- `box.json` 是含空地区策略组的模板；`sub-store.js` 会填充订阅节点与策略组、清理失效 `detour`，并为无匹配节点的组补入兼容出口。模板不能单独代表订阅生成后的完整运行配置。
- 当前 TUN 配置包含 `172.19.0.1/30`、`fdfe:dcba:9876::1/126`、`route_address: 10.7.0.1/32` 与 `loopback_address: 10.7.0.1`。官方文档注明 `route_address` 自 v1.10.0、`loopback_address` 自 v1.12.0 支持；v1.14.9 Linux CLI 对生成结果的配置检查通过。启用 `auto_route` 时 `route_address` 用自定义路由替代默认路由；当前只列出 `10.7.0.1/32`，实际设备上的路由及 loopback 连通效果未测试。本轮保留字段，避免未经确认地移除其回环行为。
- **Apple App Store 兼容性**：v1.14.9 起，iOS/tvOS App Store 构建会拒绝使用 `tun.loopback_address`；因此本模板原样不适用于这些 App Store 构建。Linux CLI 的检查通过不能证明 App Store 客户端可载入。若目标是 App Store 客户端，需移除此字段并接受回环行为改变后再针对目标客户端验证；本仓库未注明目标平台，故本轮只记录限制、不擅自改变配置行为。
- `box.json` 与生成脚本未使用 CCM/OCM 服务、`quic_session_receive_window`、`record_fragment`、`tls_record_fragment` 或布尔型 TLS 分片字段；Beta.4 的窗口语义调整及 Beta.2 的新增/弃用字段不要求当前模板迁移。真实运行配置仍受订阅输入影响。
- 当前 DNS、路由规则使用非 legacy 的 `action` 语法，规则集使用二进制 `srs` 格式。v1.14.10、beta.4 与 alpha.18 发布说明未指出本模板需要迁移的 DNS、路由或代理字段；本轮不改动配置或生成脚本。
- `box.json` 中 15 条规则集 URL 已使用 jsDelivr CDN 地址（`https://cdn.jsdelivr.net/gh/MetaCubeX/meta-rules-dat@sing/<path>`）；规则集内容、格式及其余配置保持不变。非规则集用途的 UI 下载地址不在该调整范围。
- 节点名处理与分组逻辑保持不变：台区旗帜统一映射为 `🇨🇳` 并补齐旗帜与名称间的空格；日本组可纳入韩国节点，美国组可纳入德国、澳大利亚及英国节点。

## 校验记录

- **2026-12-21**：官方最新稳定版为 **v1.14.10**，最新预发布版为 **v1.15.0-beta.4**（最新 Alpha 为 **v1.15.0-alpha.18**）；使用官方 v1.14.10 实际运行 `sub-store.js`，分别输入空节点列表和一个测试 SOCKS5 节点；两份生成配置均通过 `sing-box check`。下载资产 SHA-256 与 GitHub Release API 官方摘要一致。配置与脚本未改；App Store 构建的 `tun.loopback_address` 兼容限制仍适用。
- **2026-11-30**：官方最新稳定版为 **v1.14.6**，最新预览版为 **v1.15.0-alpha.15**；使用官方 v1.14.6 实际运行 `sub-store.js`，分别输入空节点列表和一个测试 SOCKS5 节点；两份生成配置均通过 `sing-box check`。下载资产 SHA-256 与 GitHub Release API 的官方摘要一致；配置与生成脚本无迁移项。
- **2026-11-27**：核对官方 GitHub Releases、tag 与 `testing` 分支变更日志；最新稳定版为 **v1.14.5**，最新已发布预览版为 **v1.15.0-alpha.14**。`testing` 分支已出现 alpha.15 变更日志条目，但还没有 alpha.15 tag/Release。两项已发布版本的说明没有要求当前模板进行配置迁移。本轮只更新上游核查文档，未重新运行生成脚本或 `sing-box check`；最近一次实际配置检查仍是下列 2026-11-23 记录。
- **2026-11-23**：官方最新稳定版仍为 **v1.14.4**，最新预览版仍为 **v1.15.0-alpha.13**；使用官方 v1.14.4 实际运行 `sub-store.js`，分别输入空节点列表和一个测试 SOCKS5 节点；两份生成配置均通过 `sing-box check`。下载资产 SHA-256 与 GitHub Release API 的官方摘要一致；本轮无配置或生成脚本迁移项。
- **2026-11-16**：使用官方 sing-box **v1.14.4** 实际运行 `sub-store.js`，分别输入空节点列表和一个测试 SOCKS5 节点；两份生成配置均通过 `sing-box check`，策略组非空且出口引用有效。另确认两份输出保留当前 TUN 地址、`route_address` 和 `loopback_address`。下载资产 SHA-256 与官方发布值一致。
- **2026-10-24**：对 15 条 jsDelivr 规则集 URL 执行 HTTP Range GET，均返回 `206 Partial Content` 及非空 `application/octet-stream` 数据；用户确认测试 URL 可在手机上下载。

这些是配置结构及生成结果检查，不等同于真实订阅、规则集完整下载与解析，或目标设备上的 TUN 路由、loopback 连通性测试。

## 上游更新记录

| 日期（UTC） | 版本/事项 | 与本配置相关的结论 |
|---|---|---|
| 2026-10-09 | v1.14.3（稳定） | 发布说明为修复与改进；无要求本模板迁移的字段。 |
| 2026-10-11 | v1.15.0-alpha.12（预览） | 发布说明为修复与改进；保留不显式设置 TUN `stack` 的策略。 |
| 2026-10-19 | 例行核查 | 最新稳定版及预览版未变化；实际生成脚本的空订阅与示例节点配置通过稳定版检查。 |
| 2026-10-23 | 手动核查 | 官方稳定版仍为 v1.14.3，预览版仍为 v1.15.0-alpha.12；没有发现迁移项。 |
| 2026-10-24 | 规则集链接 | 15 条规则集 URL 改用 jsDelivr CDN 并通过连通性验证。 |
| 2026-10-24 | v1.14.4（稳定） | 发布说明为修复与改进；本模板无需迁移。 |
| 2026-10-24 | v1.15.0-alpha.13（预览） | 发布说明为修复与改进；不采纳未经验证的预览行为。 |
| 2026-10-26 | 例行核查 | 稳定版校验通过；配置和生成脚本无需改动。 |
| 2026-11-02 | 例行核查 | 稳定版与预览版均未变化；v1.14.4 对空订阅和示例节点的生成配置检查通过。 |
| 2026-11-07 | TUN 配置 | 增加自定义 `route_address` 与 `loopback_address`；稳定版结构检查通过，目标设备连通性仍待实测。 |
| 2026-11-09 | 例行核查 | 稳定版及预览版未变化；新增 TUN 配置在空订阅和示例节点生成结果中均通过 v1.14.4 检查。 |
| 2026-11-16 | 例行核查 | 稳定版及预览版未变化；当前 TUN 配置的空订阅和示例节点生成结果均通过 v1.14.4 检查。 |
| 2026-11-23 | 例行核查 | 稳定版 v1.14.4 与预览版 v1.15.0-alpha.13 未变化；两种生成结果均通过稳定版检查，未发现迁移要求。 |
| 2026-11-27 | v1.14.5（稳定）、v1.15.0-alpha.14（预览）；testing 分支出现 alpha.15（未发布） | alpha.14 提高编译 Go 最低版本并更新依赖；两版均修复 Linux SFL 与 CLI 包冲突。未发现当前配置模板需迁移的字段；alpha.15 尚无正式 tag/Release。 |
| 2026-11-28 | v1.14.6（稳定）、v1.15.0-alpha.15（预览） | 两个版本发布说明均为修复与改进；本轮使用 v1.14.6 对空订阅及示例节点生成结果进行检查，未发现配置迁移要求。 |
| 2026-12-01 | v1.14.7（稳定）、v1.15.0-alpha.16（预览） | 两个版本发布说明均为修复与改进；未发现配置迁移要求。 |
| 2026-12-06 | v1.14.8（稳定）、v1.15.0-alpha.17（预览） | alpha.17 更新 Tailscale 至 v1.106.3；两个版本未列出本模板相关字段变化。12 月 7 日使用 v1.14.8 验证生成结果通过。 |
| 2026-12-11—12 | v1.14.9（稳定）、v1.15.0-alpha.18 与 v1.15.0-beta.1（预览） | 稳定版禁止 iOS/tvOS App Store 构建使用 `tun.loopback_address`；本模板保留该字段以避免行为改变，并在文档标明兼容限制。beta.1 增加 IKEv2 端点及改善 MASQUE 客户端，alpha.18 增加 Tailscale 重新认证；无需迁移当前代理/规则配置。 |
| 2026-12-18—19 | v1.14.10（稳定）、v1.15.0-beta.2—beta.4（预览） | 稳定版移除 CCM/OCM 服务并停止部分 32 位桌面构建；beta.4 调整 NaiveProxy 接收窗口语义并弃用 `quic_session_receive_window`。本模板/脚本未使用这些项，配置检查通过。 |

## 官方来源

- [sing-box 稳定版 v1.14.10 发布说明](https://github.com/SagerNet/sing-box/releases/tag/v1.14.10)
- [sing-box 预览版 v1.15.0-beta.4 发布说明](https://github.com/SagerNet/sing-box/releases/tag/v1.15.0-beta.4)
- [sing-box v1.15.0-beta.3 发布说明](https://github.com/SagerNet/sing-box/releases/tag/v1.15.0-beta.3)
- [sing-box v1.15.0-beta.2 发布说明](https://github.com/SagerNet/sing-box/releases/tag/v1.15.0-beta.2)
- [sing-box Alpha v1.15.0-alpha.18 发布说明](https://github.com/SagerNet/sing-box/releases/tag/v1.15.0-alpha.18)
- [v1.14.9 App Store 构建禁止 `loopback_address` 的提交](https://github.com/SagerNet/sing-box/commit/62d6fd375b2533dbb398c7bc6d200150708af62b)
- [sing-box 上游发布列表](https://github.com/SagerNet/sing-box/releases)
- [sing-box testing 分支官方变更日志](https://github.com/SagerNet/sing-box/blob/testing/docs/changelog.md)
- [sing-box v1.15.0-alpha.18 对应提交](https://github.com/SagerNet/sing-box/commit/d23e153a336c860df9c918ee823b22ce1f94bc38)
- [sing-box 官方变更日志](https://sing-box.sagernet.org/changelog/)
- [sing-box TUN 官方配置说明](https://sing-box.sagernet.org/configuration/inbound/tun/)

> 上游巡检与必要维护由仓库外的定时任务执行；仓库本身不包含自动更新器。每轮是否调整配置均以官方变更、配置适用性和实际校验结果为准。
