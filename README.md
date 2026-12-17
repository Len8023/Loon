# Loon 终极配置

文件：`Loon-Ultimate.conf`（适用 Loon 3.2.3+，建议最新版）

## 导入步骤（3 步）

1. **导入配置**：把 `Loon-Ultimate.conf` 发到 iPhone，用 Loon 打开导入，设为当前配置。
2. **加订阅**：Loon 里「配置 → 节点 → 订阅节点 → +」粘贴机场订阅链接。配置里不含订阅链接，节点会按地区自动筛选分组（香港/台湾/新加坡/日本/韩国/美国），机场信息节点（官网/流量/到期）自动排除。
3. **选节点**：策略页里 🚀 节点选择 选地区或 ♻️ 自动选择。📲 Telegram、✨ Muse 建议从组内「所有节点」固定选单个低延迟节点（港/新/日），长期别换。

可选：要用插件（默认带 Bilibili 去广告，关闭状态），先在 Loon 设置里生成、安装并信任 MitM 证书，再把插件和 `[MITM]` 的开关打开。

## 里面有什么

- **策略组 21 个**：节点选择、自动选择、6 个地区组、流媒体、AI、Muse（单独组）、Telegram、Twitter、Facebook、GitHub、Apple、游戏、广告拦截、国外网站、全球直连、漏网之鱼。
- **远程规则 19 条**（blackmatrix7 Loon 规则集）：局域网、广告、Telegram、Netflix/Disney+/YouTube/HBO/Spotify/TikTok、OpenAI/Claude/Gemini、Twitter、Facebook、Apple、游戏、GitHub、国外网站、国内直连。
- **Muse 规则**：eulac-dev 的 QuantumultX Muse.list 是 QX 的 `host/host-suffix` 格式，Loon 远程规则不认，已转换成 `[Rule]` 本地规则（本地优先级最高），走 ✨ Muse 组。覆盖 muse.ai、metaaivm.com、meta.ai、metaaiusercontent.com、museai.com、hatch 相关域、OHTTP 中继、Meta 登录鉴权域等 23 条；Meta 全家桶可选条目默认注释。
- **Telegram/Turrit 优化**：远程 Telegram 规则（含 t.me、telegram.org、telegra.ph、telesco.pe 等域名 + DC 机房 IP 段）排在流媒体/AI/国内规则之前；DC 机房 IP 段另外写进本地规则带 `no-resolve`，Turrit 直连机房 IP 时立刻命中、不等 DNS/GEOIP。`udp-fallback-mode = REJECT` 防止 UDP 回落直连；通话需选支持 UDP 的节点。

## Turrit 转圈慢的排查

配置侧已做：域名规则优先、IP 规则 no-resolve、测速间隔 600 秒容差 50~100ms（不频繁跳节点）、`ip-mode = prefer-v4`、系统 DNS 打头。
你侧要做：① 📲 Telegram 组固定单个港/新/日低延迟节点，别用自动测速组；② Loon 保持常开，别每次冷启动；③ 节点延迟本身高就换节点/机场，配置救不了。

## 注意

- 节点地区筛选靠节点名正则，机场命名太奇葩时某地区组可能为空，去「筛选节点」里看一眼，必要时改正则。
- 「倍率」节点默认保留（是真节点）；不想要在 `[Remote Filter]` 正则里加 `|倍率`。
- 未在 Loon App 内实测；语法按官方手册（nsloon.app 文档 / LoonManual）与社区维护配置核对，远程规则链接 2026-12-17 逐条验证存在。
