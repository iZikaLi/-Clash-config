<div align="center">

<img src="https://raw.githubusercontent.com/iZikaLi/-Stash-config/main/assets/image.GIF" width="720" alt="Zika Nexus">

![Zika Nexus · Clash 配置中心](https://raw.githubusercontent.com/iZikaLi/-Clash-config/main/assets/banner.svg)

![](https://img.shields.io/github/stars/iZikaLi/-Clash-config?color=A16207&style=flat-square) ![](https://img.shields.io/github/forks/iZikaLi/-Clash-config?color=1E293B&style=flat-square) ![](https://img.shields.io/github/last-commit/iZikaLi/-Clash-config?color=1E293B&style=flat-square) ![](https://img.shields.io/github/license/iZikaLi/-Clash-config?color=1E293B&style=flat-square)

Zika 自维护的 Clash 配置模板、分流规则集与去广告模块集合。

简体中文 | [English](./README_en.md)

[🚀 配置](#-配置) · [🚫 去广告](#-去广告) · [🧭 分流规则集](#-分流规则集) · [📌 更新记录](#-更新记录) · [📖 说明](#-说明)

---

## 🚀 配置

| 版本 | 适合谁 | 入口 |
| --- | --- | --- |
| 📡 订阅版 | 填入自己的订阅链接，导入即可 | 👉 [**复制**](https://raw.githubusercontent.com/iZikaLi/-Clash-config/main/Zika-Network-Clash.yaml) |
| 🖥️ 手动版 | 导入后添加自己的节点，策略组自动识别 | 👉 [**复制**](https://raw.githubusercontent.com/iZikaLi/-Clash-config/main/Zika-Network-Clash-Manual.yaml) |

---

## 🚫 去广告

Zika 自维护的去广告模块，按分类折叠，点击分类展开，点「一键导入」会跳到 Clash 的添加模块页，点「添加」即完成：

<details>
<summary><strong>🎬 视频娱乐（11 个）</strong></summary>

<br>

**哔哩哔哩** · [**一键导入**](https://izikali.github.io/-Clash-config/install.html?m=Bilibili-No-Ads-Zika-2026.module&n=%E5%93%94%E5%93%A9%E5%93%94%E5%93%A9)<br>
Zika Bilibili 去广告：开屏广告、首页推荐广告、首页 Banner、直播间 Banner、商品悬浮窗等

**🥝 爱奇艺** · [**一键导入**](https://izikali.github.io/-Clash-config/install.html?m=IQiyi-No-Ads.module&n=%F0%9F%A5%9D%20%E7%88%B1%E5%A5%87%E8%89%BA)<br>
移除爱奇艺 App 可直接拦截的开屏相关、信息流、贴片、Banner、弹窗及广告请求

**▶️ 优酷** · [**一键导入**](https://izikali.github.io/-Clash-config/install.html?m=Youku-No-Ads.module&n=%E2%96%B6%EF%B8%8F%20%E4%BC%98%E9%85%B7)<br>
移除优酷 App 开屏、信息流、贴片、Banner、弹窗及广告资源

**🎬 腾讯视频** · [**一键导入**](https://izikali.github.io/-Clash-config/install.html?m=TencentVideo-No-Ads-Zika.module&n=%F0%9F%8E%AC%20%E8%85%BE%E8%AE%AF%E8%A7%86%E9%A2%91)<br>
Zika 自维护的腾讯视频去广告规则

**🍅 红果短剧** · [**一键导入**](https://izikali.github.io/-Clash-config/install.html?m=RedFruit-No-Ads-Zika-2026.module&n=%F0%9F%8D%85%20%E7%BA%A2%E6%9E%9C%E7%9F%AD%E5%89%A7)<br>
Zika 自维护的红果短剧广告过滤规则｜开屏、插播、全屏、信息流及广告回传｜2026

**🎵 抖音** · [**一键导入**](https://izikali.github.io/-Clash-config/install.html?m=Douyin-No-Ads-Zika.module&n=%F0%9F%8E%B5%20%E6%8A%96%E9%9F%B3)<br>
Zika 自维护的抖音去广告规则

**⚡ 快手** · [**一键导入**](https://izikali.github.io/-Clash-config/install.html?m=Kuaishou-No-Ads-Zika.module&n=%E2%9A%A1%20%E5%BF%AB%E6%89%8B)<br>
Zika 自维护的快手去广告规则，只拦截明确的广告请求与素材，不影响正常视频与直播

**🐯 虎牙直播** · [**一键导入**](https://izikali.github.io/-Clash-config/install.html?m=Huya-No-Ads-Zika-2026.module&n=%F0%9F%90%AF%20%E8%99%8E%E7%89%99%E7%9B%B4%E6%92%AD)<br>
Zika 自维护的虎牙直播去广告规则，拦截已确认的广告域、广告素材接口与广告监测上报，不处理拉流与业务接口

**🐟 斗鱼** · [**一键导入**](https://izikali.github.io/-Clash-config/install.html?m=Douyu-No-Ads-Zika-2026.module&n=%F0%9F%90%9F%20%E6%96%97%E9%B1%BC)<br>
Zika 自维护的斗鱼去广告规则，针对优量汇 SDK 投放通道，不处理斗鱼业务接口

**▶️ YouTube** · [**一键导入**](https://izikali.github.io/-Clash-config/install.html?m=YouTube-No-Ads-Zika-2026.module&n=%E2%96%B6%EF%B8%8F%20YouTube)<br>
Zika 自维护的 YouTube 去广告模块：清除播放器、信息流、搜索与 Shorts 中的广告，拦截广告统计回传与 initplayback 广告请求；不隐藏任何按钮，字幕自动译简中，不做域名级拦截

**🎮 Twitch** · [**一键导入**](https://izikali.github.io/-Clash-config/install.html?m=Twitch-No-Ads-Zika-2026.module&n=%F0%9F%8E%AE%20Twitch)<br>
Zika 自维护的 Twitch 去广告规则（域名版），只处理显示类广告边缘域；直播流内缝合广告网络层不可拦截

</details>

<details>
<summary><strong>🎵 音乐（3 个）</strong></summary>

<br>

**🎵 网易云音乐** · [**一键导入**](https://izikali.github.io/-Clash-config/install.html?m=NeteaseCloudMusic-No-Ads-Zika.module&n=%F0%9F%8E%B5%20%E7%BD%91%E6%98%93%E4%BA%91%E9%9F%B3%E4%B9%90)<br>
Zika 自维护的网易云音乐广告拦截规则

**🥤 汽水音乐** · [**一键导入**](https://izikali.github.io/-Clash-config/install.html?m=Qishui-No-Ads-Zika-2026.module&n=%F0%9F%A5%A4%20%E6%B1%BD%E6%B0%B4%E9%9F%B3%E4%B9%90)<br>
Zika 汽水音乐去广告：视频广告、通用广告、广告弹窗、我的页面推广、热门搜索等

**🎧 Spotify** · [**一键导入**](https://izikali.github.io/-Clash-config/install.html?m=Spotify-No-Ads-Zika-2026.module&n=%F0%9F%8E%A7%20Spotify)<br>
Zika 自维护。部分解锁 Premium + 去广告：改写账户属性、过滤信息流广告段、拦截广告投放与追踪接口；音质「超高」不支持

</details>

<details>
<summary><strong>💬 社交资讯（13 个）</strong></summary>

<br>

**📕 小红书** · [**一键导入**](https://izikali.github.io/-Clash-config/install.html?m=XiaoHongShu-No-Ads-Zika-2026.module&n=%F0%9F%93%95%20%E5%B0%8F%E7%BA%A2%E4%B9%A6)<br>
Zika 自维护的小红书去广告规则｜开屏优先

**🟥 微博** · [**一键导入**](https://izikali.github.io/-Clash-config/install.html?m=Weibo-No-Ads-Zika-2026.module&n=%F0%9F%9F%A5%20%E5%BE%AE%E5%8D%9A)<br>
Zika 自维护的微博 2026 去广告规则｜开屏优先

**🟦 知乎** · [**一键导入**](https://izikali.github.io/-Clash-config/install.html?m=Zhihu-No-Ads-Zika-2026.module&n=%F0%9F%9F%A6%20%E7%9F%A5%E4%B9%8E)<br>
Zika 自维护的知乎去广告规则｜开屏优先

**📰 今日头条** · [**一键导入**](https://izikali.github.io/-Clash-config/install.html?m=Toutiao-No-Ads-Zika.module&n=%F0%9F%93%B0%20%E4%BB%8A%E6%97%A5%E5%A4%B4%E6%9D%A1)<br>
Zika 自维护的今日头条广告拦截规则

**📰 网易新闻** · [**一键导入**](https://izikali.github.io/-Clash-config/install.html?m=NeteaseNews-No-Ads-Zika.module&n=%F0%9F%93%B0%20%E7%BD%91%E6%98%93%E6%96%B0%E9%97%BB)<br>
Zika 自维护的网易新闻去广告规则，只拦截已识别的广告投放请求，不影响新闻与视频内容

**🏮 百度贴吧** · [**一键导入**](https://izikali.github.io/-Clash-config/install.html?m=Tieba-No-Ads-Zika.module&n=%F0%9F%8F%AE%20%E7%99%BE%E5%BA%A6%E8%B4%B4%E5%90%A7)<br>
Zika 自维护的百度贴吧 2026 去广告规则，优先处理开屏、Feed 广告及明确广告请求

**🎬 豆瓣** · [**一键导入**](https://izikali.github.io/-Clash-config/install.html?m=Douban-No-Ads-Zika.module&n=%F0%9F%8E%AC%20%E8%B1%86%E7%93%A3)<br>
Zika 自维护的豆瓣去广告规则，只拦截已确认的广告请求，不影响内容、评论、电影与小组功能

**💬 微信** · [**一键导入**](https://izikali.github.io/-Clash-config/install.html?m=WeChat-Zika-2026.module&n=%F0%9F%92%AC%20%E5%BE%AE%E4%BF%A1)<br>
Zika 自维护｜微信朋友圈与小程序广告过滤｜2026

**🆒 酷安** · [**一键导入**](https://izikali.github.io/-Clash-config/install.html?m=Coolapk-No-Ads-Zika-2026.module&n=%F0%9F%86%92%20%E9%85%B7%E5%AE%89)<br>
Zika 自维护的酷安去广告规则，只处理联盟 SDK 的广告接口，酷安自有 API 不做处理以免影响功能

**🗡️ NGA** · [**一键导入**](https://izikali.github.io/-Clash-config/install.html?m=NGA-No-Ads-Zika-2026.module&n=%F0%9F%97%A1%EF%B8%8F%20NGA)<br>
Zika 自维护的 NGA 去广告规则，只处理已有实证的联盟广告接口，论坛内容域不做处理

**💜 Soul** · [**一键导入**](https://izikali.github.io/-Clash-config/install.html?m=Soul-No-Ads-Zika-2026.module&n=%F0%9F%92%9C%20Soul)<br>
Zika 自维护的 Soul 去广告规则，只拦截已确认的自有广告域名与接口，不影响广场、聊天等功能

**𝕏 X** · [**一键导入**](https://izikali.github.io/-Clash-config/install.html?m=X-No-Ads-Zika-2026.module&n=%F0%9D%95%8F%20X)<br>
Zika 自维护的 X 去广告规则，仅适用于浏览器 / PWA 打开的 x.com；原生 App 存在证书锁定，对其无效

**👽 Reddit** · [**一键导入**](https://izikali.github.io/-Clash-config/install.html?m=Reddit-No-Ads-Zika-2026.module&n=%F0%9F%91%BD%20Reddit)<br>
Zika 自维护的 Reddit 去广告规则，过滤经典 Listing 响应中的推广帖，并拦截第一方追踪上报

</details>

<details>
<summary><strong>🛒 购物生活（4 个）</strong></summary>

<br>

**🍔 美团** · [**一键导入**](https://izikali.github.io/-Clash-config/install.html?m=Meituan-No-Opening-Ads.module&n=%F0%9F%8D%94%20%E7%BE%8E%E5%9B%A2)<br>
移除美团 App 开屏、信息流、Banner、弹窗及广告资源

**🛒 京东** · [**一键导入**](https://izikali.github.io/-Clash-config/install.html?m=JD-No-Opening-Ads.module&n=%F0%9F%9B%92%20%E4%BA%AC%E4%B8%9C)<br>
移除京东 App 已确认的广告、开屏及营销请求，尽量避免影响正常功能

**🛍️ 淘宝** · [**一键导入**](https://izikali.github.io/-Clash-config/install.html?m=Taobao-No-Ads.module&n=%F0%9F%9B%8D%EF%B8%8F%20%E6%B7%98%E5%AE%9D)<br>
移除淘宝 App 开屏、信息流、弹窗及广告请求

**🛍️ 拼多多** · [**一键导入**](https://izikali.github.io/-Clash-config/install.html?m=Pinduoduo-No-Ads.module&n=%F0%9F%9B%8D%EF%B8%8F%20%E6%8B%BC%E5%A4%9A%E5%A4%9A)<br>
移除拼多多 App 可直接拦截的广告请求

</details>

<details>
<summary><strong>🧰 工具（2 个）</strong></summary>

<br>

**☁️ 百度网盘** · [**一键导入**](https://izikali.github.io/-Clash-config/install.html?m=BaiduNetDisk-No-Ads-Zika.module&n=%E2%98%81%EF%B8%8F%20%E7%99%BE%E5%BA%A6%E7%BD%91%E7%9B%98)<br>
Zika 自维护的百度网盘去广告规则｜2026

**📍 高德地图** · [**一键导入**](https://izikali.github.io/-Clash-config/install.html?m=Amap-No-Ads-Zika-2026.module&n=%F0%9F%93%8D%20%E9%AB%98%E5%BE%B7%E5%9C%B0%E5%9B%BE)<br>
Zika 自维护的高德地图推广内容过滤规则｜2026

</details>

---

## 🧭 分流规则集

引用时以 rule-providers 指向本仓库地址即可，配置模板已内置引用。每份适合什么、怎么用，见底部 [📖 说明](#-说明) 里的「规则集说明」。

<details>
<summary><strong>🌍 国外服务（19 个）</strong></summary>

<br>

**Meta** · 557 条<br>
[Meta.list](https://github.com/iZikaLi/-Clash-config/blob/main/Clash/Rules/Meta.list) · [MetaIP.list](https://github.com/iZikaLi/-Clash-config/blob/main/Clash/Rules/MetaIP.list)（81 条）

**Google** · 1,086 条<br>
[Google.list](https://github.com/iZikaLi/-Clash-config/blob/main/Clash/Rules/Google.list) · [GoogleIP.list](https://github.com/iZikaLi/-Clash-config/blob/main/Clash/Rules/GoogleIP.list)（68 条）

**AI** · 223 条<br>
[AI.list](https://github.com/iZikaLi/-Clash-config/blob/main/Clash/Rules/AI.list) · [OpenAI.list](https://github.com/iZikaLi/-Clash-config/blob/main/Clash/Rules/OpenAI.list)（28 条） · [Claude.list](https://github.com/iZikaLi/-Clash-config/blob/main/Clash/Rules/Claude.list)（21 条）

**流媒体**<br>
[YouTube.list](https://github.com/iZikaLi/-Clash-config/blob/main/Clash/Rules/YouTube.list)（178 条） · [Netflix.list](https://github.com/iZikaLi/-Clash-config/blob/main/Clash/Rules/Netflix.list)（23 条） · [DisneyPlus.list](https://github.com/iZikaLi/-Clash-config/blob/main/Clash/Rules/DisneyPlus.list)（224 条） · [TikTok.list](https://github.com/iZikaLi/-Clash-config/blob/main/Clash/Rules/TikTok.list)（40 条）

**社交与工具**<br>
[Telegram.list](https://github.com/iZikaLi/-Clash-config/blob/main/Clash/Rules/Telegram.list)（21 条） · [TelegramIP.list](https://github.com/iZikaLi/-Clash-config/blob/main/Clash/Rules/TelegramIP.list)（12 条） · [Github.list](https://github.com/iZikaLi/-Clash-config/blob/main/Clash/Rules/Github.list)（66 条）

**系统与平台**<br>
[Apple.list](https://github.com/iZikaLi/-Clash-config/blob/main/Clash/Rules/Apple.list)（1,672 条） · [Microsoft.list](https://github.com/iZikaLi/-Clash-config/blob/main/Clash/Rules/Microsoft.list)（758 条） · [Steam.list](https://github.com/iZikaLi/-Clash-config/blob/main/Clash/Rules/Steam.list)（61 条）

**支付与加密**<br>
[PayPal.list](https://github.com/iZikaLi/-Clash-config/blob/main/Clash/Rules/PayPal.list)（245 条） · [Crypto.list](https://github.com/iZikaLi/-Clash-config/blob/main/Clash/Rules/Crypto.list)（247 条）

</details>

<details>
<summary><strong>🇨🇳 国内直连（8 个）</strong></summary>

<br>

**国内域名与 IP**<br>
[ChinaDomain.list](https://github.com/iZikaLi/-Clash-config/blob/main/Clash/Rules/ChinaDomain.list)（128 条，精简版） · [ChinaIP.list](https://github.com/iZikaLi/-Clash-config/blob/main/Clash/Rules/ChinaIP.list)（5,402 条） · [Douyin.list](https://github.com/iZikaLi/-Clash-config/blob/main/Clash/Rules/Douyin.list)（81 条）

**国内分区**<br>
[AppleCN.list](https://github.com/iZikaLi/-Clash-config/blob/main/Clash/Rules/AppleCN.list)（302 条） · [MicrosoftCN.list](https://github.com/iZikaLi/-Clash-config/blob/main/Clash/Rules/MicrosoftCN.list)（189 条） · [SteamCN.list](https://github.com/iZikaLi/-Clash-config/blob/main/Clash/Rules/SteamCN.list)（19 条）

**局域网**<br>
[LanDomain.list](https://github.com/iZikaLi/-Clash-config/blob/main/Clash/Rules/LanDomain.list)（132 条） · [LanIP.list](https://github.com/iZikaLi/-Clash-config/blob/main/Clash/Rules/LanIP.list)（28 条）

</details>

<details>
<summary><strong>🧰 基础与兜底（4 个）</strong></summary>

<br>

[Global.list](https://github.com/iZikaLi/-Clash-config/blob/main/Clash/Rules/Global.list)（27,249 条，国外兜底） · [HTTPDNS.list](https://github.com/iZikaLi/-Clash-config/blob/main/Clash/Rules/HTTPDNS.list)（14 条） · [APNs.list](https://github.com/iZikaLi/-Clash-config/blob/main/Clash/Rules/APNs.list)（3 条） · [AntiADSupplement.list](https://github.com/iZikaLi/-Clash-config/blob/main/Clash/Rules/AntiADSupplement.list)（13 条，去广告自维护补充）

</details>

---

## 📌 更新记录

### 2026-12-07 · 仓库上线

整套 Clash 配置仓库上线（订阅版＋手动版）

DNS 为 follow-rule 防泄漏设计，策略组带自有图标

33 个去广告模块上线

自建分流规则集 31 份上线（Clash/Rules/）

---

## 📖 说明

**通用特性**

`🇨🇳 中国大陆域名与 IP 直连` · `🌎 国际服务分流` · `🍎 Apple 服务与 APNs 推送分流` · `🌐 DNS 分流与防泄漏（follow-rule）` · `🚫 QUIC 拦截（非国内 UDP 443 默认 REJECT）` · `🎨 策略组图标`

<details>
<summary><strong>通用特性逐条说明（点开看）</strong></summary>

<br>

🇨🇳 中国大陆域名与 IP 直连：国内域名与 IP 段走直连，不绕代理节点

🌎 国际服务分流：国外服务按服务各自成组，分别选择出口策略

🍎 Apple 服务与 APNs 推送分流：苹果服务与系统推送单独分流，推送不中断

🌐 DNS 分流与防泄漏（follow-rule）：DNS 解析跟随分流规则走，国内域名用国内解析、国外域名用国外解析，不经本地运营商 DNS

🚫 QUIC 拦截：非国内 UDP 443 默认 REJECT，防止 QUIC 流量绕过分流规则

🎨 策略组图标：策略组使用自维护透明图标，浅色与深色模式均可辨认

</details>

**配置说明**

订阅版：填入自己的订阅链接即可使用；按服务分流，DNS 为 follow-rule 防泄漏设计。适合已经有订阅、想导入后直接用的人。

手动版：不使用订阅，只带一个示例节点占位；导入前请先把示例节点换成自己的节点（App 不接受没有任何节点的配置，会提示「未找到节点」），导入后也可在 App 里继续添加，策略组以 include-all 自动识别。适合自建节点、节点固定的人。

两个版本共用同一套分流规则与 DNS 防泄漏设计，区别只在节点来源。

**模块说明**

33 个去广告模块为本人自维护，脚本托管于本仓库 `Clash/Scripts/`，模块内引用均为本仓库地址。带脚本的模块需开启 HTTPS 解密并装好证书。

一键导入通过 `clash://` 唤起 App：若手机同时装了其他代理 App，这个唤起可能被其他 App 接管、打开的不是 Clash。遇到这种情况点取消，在中转页点「复制文件链接」，再到 Clash 里手动添加即可。

**规则集说明**

Zika 自维护的分流规则集共 31 份，存放在 `Clash/Rules/`，由自有配置、上游原始数据与官方域名筛选整理。其中：国外服务 19 份（Meta、Google 为全量版，各含域名与 IP 两份）、国内直连 8 份、基础与兜底 4 份。内容只来自三类来源：自己配置里已有的名单、上游原始数据（MetaCubeX geosite / geoip）自己筛选、各服务官方域名。

用法都一样：在配置里以 rule-providers 引用，再挂到对应策略组——国外服务挂代理出口、国内挂直连、广告类挂 REJECT。每份的用途：

<details>
<summary><strong>规则集逐份说明（点开看）</strong></summary>

<br>

**国外服务（19 份）**

**Meta.list**：Meta 全家桶（Facebook、Instagram、WhatsApp 等）域名，与 MetaIP 配套用

**MetaIP.list**：Meta 的 IP 段，补上直接以 IP 访问 Meta 的情况

**Google.list**：Google 全系服务域名，与 GoogleIP 配套用

**GoogleIP.list**：Google 的 IP 段，配合 Google.list

**AI.list**：AI 服务合集，不想细分时用这一份即可

**OpenAI.list**：OpenAI / ChatGPT 专用，只想单独分流 ChatGPT 时用

**Claude.list**：Claude 专用

**YouTube.list**：YouTube 域名，挂流媒体出口

**Netflix.list**：Netflix 域名

**DisneyPlus.list**：Disney+ 域名

**TikTok.list**：TikTok 国际版域名

**Telegram.list**：Telegram 域名

**TelegramIP.list**：Telegram 的 IP 段，配合 Telegram.list

**Github.list**：GitHub 域名

**Apple.list**：苹果国外服务域名（App Store、iCloud 等）

**Microsoft.list**：微软国外服务域名

**Steam.list**：Steam 国际版域名

**PayPal.list**：PayPal 域名

**Crypto.list**：加密货币相关站点域名

**国内直连（8 份）**

**ChinaDomain.list**：中国大陆域名合集，判断直连的主力

**ChinaIP.list**：中国大陆 IP 段，配合 ChinaDomain 一起判直连

**Douyin.list**：抖音相关域名，直连用

**AppleCN.list**：苹果国内服务域名，直连

**MicrosoftCN.list**：微软国内服务域名，直连

**SteamCN.list**：Steam 国内域名，直连

**LanDomain.list**：局域网与本地域名（路由器、家里设备等），直连

**LanIP.list**：局域网 IP 段，直连

**基础与兜底（4 份）**

**Global.list**：国外兜底合集，没被前面规则命中的国外流量走这一份

**HTTPDNS.list**：常见 HTTPDNS 域名，防止 App 用 HTTPDNS 绕过分流

**APNs.list**：苹果推送 APNs 专用域名，保障推送分流

**AntiADSupplement.list**：去广告补充域名，在模块之外再加一层域名级拦截

</details>

**自维护原则**

自己维护，自己测试：配置与规则先在自己的设备上实测通过，再更新到仓库

不隐藏未知问题：模块与规则的覆盖范围如实标注，测不准的如实说明

规则尽量针对实际请求编写：按真实请求与官方域名整理，不整段套用现成规则

保持配置结构清晰：分组与命名保持清楚，方便长期维护

</div>
