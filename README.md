<a name="stash-tutorial"></a>

# Stash 使用教程：客户端下载、订阅导入与规则分流

[查看 Eoht 原文](https://eoht.net/serve/antiwall/stash)

**Stash** 使用 YAML 配置管理代理节点、策略组和分流规则。在 iPhone 或 iPad 上，导入服务商提供的 Stash 或兼容 Clash 配置后，即可启动 VPN 并按规则选择出口。

<a name="stash-get-subscription-url"></a>

## 获取订阅地址

登录机场用户中心，打开 **Stash** 或兼容 **Clash** 配置的订阅入口，复制完整配置链接，再[从 URL 导入远程配置](#stash-import-remote-profile)。如果服务商提供的是 YAML 文件，保存后可[从文件导入](#stash-import-local-profile)。

✈️ **VPN机场套餐与价格比较** · [比较机场套餐](https://eoht.net/serve/airport/summary#vpn-airport-plan-comparison)

按价格、流量和套餐类型初筛，再进入详情核对线路、解锁与优惠。

<a name="stash-download"></a>

## Stash 客户端下载

<img src="https://i.eoht.net/logo/stash.webp" alt="" width="28"> **Stash · iPhone、iPad 与 Apple TV** · [前往 App Store](https://apps.apple.com/app/stash/id1596063349)

同一款 App Store 应用覆盖 iOS、iPadOS 和 tvOS。

<img src="https://i.eoht.net/logo/stash.webp" alt="" width="28"> **Stash for Mac** · [查看 Mac 版](https://stash.ws/zh/macos)

支持 Apple 芯片和 Intel Mac，桌面版单独授权。

<img src="https://i.eoht.net/logo/stash.webp" alt="" width="28"> **Stash · Android 抢先体验版** · [前往 Google Play](https://play.google.com/store/apps/details?id=ws.stash.app)

从 Google Play 获取，支持 Android 7.0 及以上。

<img src="https://i.eoht.net/logo/stash.webp" alt="" width="28"> **Stash · Windows 早期版** · [查看 Windows 版](https://stash.ws/zh/windows)

适用于 Windows 11 x64，从官网下载桌面安装包。

| 核对项   | 说明                                                                               |
| -------- | ---------------------------------------------------------------------------------- |
| 平台     | 本文以 iPhone 和 iPad 为例；Apple TV、Mac、Android 和 Windows 的下载入口见下方卡片 |
| 版本范围 | iOS 操作参照官方快速上手指南；Android 为抢先体验版，Windows 为早期版               |
| 导入格式 | 完整配置使用 Stash 或兼容的 Clash YAML；已有配置也可以单独订阅远程节点列表         |
| 权限     | iPhone 或 iPad 首次连接需允许添加 VPN 配置；Windows 安装后台服务需要管理员权限     |

<a name="stash-app-store-purchase"></a>

### 外区 App Store 下载与购买

Stash 的 iPhone、iPad 和 Apple TV 版在中国大陆 App Store 暂未上架，可用自己的美区等已上架地区的 Apple 账号购买。一次 App Store 购买覆盖这三类设备，Mac 版在官网单独授权。

可在账号星球查看[外区 Apple 账号类型与价格](https://eoht.net/serve/sharing/acc#accountboy-apple-id-pricing)和[苹果礼品卡地区与面额](https://eoht.net/serve/sharing/acc#accountboy-itunes-gift-cards)。使用礼品卡时，选与账号商店同一国家或地区的卡，再兑换为账户余额。[Apple 礼品卡兑换说明](https://support.apple.com/zh-cn/108285)

<a name="stash-import-profile"></a>

## Stash 添加订阅教程

<a name="stash-import-remote-profile"></a>

### 从 URL 导入远程配置

1. 打开 Stash，点首页左上角的配置名称，例如 `Default`。
2. 在「配置列表」中点 **从 URL 下载**，粘贴订阅地址并下载。
3. 点选刚下载的配置，确认名称右侧出现勾号，再返回首页。[Stash 官方快速上手](https://stash.wiki/get-started)

<img alt="Stash 首页的配置入口和配置列表中的「从 URL 下载」按钮" src="https://i.eoht.net/cdn-cgi/image/width=1376,fit=scale-down,format=auto,onerror=redirect/docs/stash_ios_import_config.webp" width="688">

<a name="stash-import-local-profile"></a>

### 从文件导入本地配置

在「文件」中打开已保存的 YAML 文件，选择用 Stash 打开。回到 Stash 的配置列表，点选导入的配置，再返回首页。

<a name="stash-proxy-providers"></a>

### 沿用现有规则，只更新节点

如果你已经有一套分流规则，而服务商提供的是含 `proxies` 字段的远程节点列表，可编辑现有配置，在 `proxy-providers` 中给节点列表命名并填写 URL。随后在策略组的 `use` 中引用这个名称，让目标网站的规则指向该策略组。[官方远程代理集示例](https://stash.wiki/proxy-protocols/proxy-providers)

<a name="stash-start-and-select-node"></a>

## 启动代理与切换节点

1. 在首页确认当前配置名称，点右上角 **启动**。首次使用时，按系统提示允许添加 VPN 配置。
2. 使用配置里的分流规则时，在首页确认出站模式为 **规则模式**。
3. 点底部 **策略组**，打开目标规则使用的组。如果组的类型是 `select`，点选要使用的节点；使用自动选择组时，由组内策略决定出口。[Stash 策略组说明](https://stash.wiki/proxy-protocols/proxy-groups)

<a name="stash-verify-routing"></a>

## 验证连接与常见问题

在浏览器打开一个按当前规则应走代理的网站，到 Stash 的请求记录中找到该域名，查看实际使用的策略。Mac 用户也可以在仪表盘按进程查找连接。[iOS 请求记录](https://stash.ws/zh/ios) · [Mac 仪表盘说明](https://stash.wiki/stash-mac)

- **配置下载失败**：检查粘贴的是订阅链接还是机场后台的网址，并确认服务商提供的格式及订阅有效期。
- **策略组没有节点**：使用远程代理集时，核对策略组的 `use` 与代理集名称是否一致，再检查节点名称筛选条件。
- **请求显示 DIRECT**：该域名实际走了直连。查看命中的规则，核对它指向哪个策略组以及组内当前选项。
- **已选节点但网站打不开**：在同一个手动策略组中换一个节点，再访问同一网站，比较两次请求的连接结果。
