<div align="center">

# -Clash-config

Zika 自维护的 Clash 配置仓库：配置模板 · 去广告模块 · 分流规则集

适用于 Clash（Project Clash）及其他 mihomo 内核客户端

[🚀 配置](#-配置) · [🧩 模块](#-模块) · [🧭 分流规则集](#-分流规则集) · [📌 更新记录](#-更新记录) · [📖 说明](#-说明)

</div>

## 🚀 配置

<div align="center">

[**订阅版 Zika-Network-Clash.yaml**](https://raw.githubusercontent.com/iZikaLi/-Clash-config/main/Zika-Network-Clash.yaml)
把订阅链接换成自己的即可使用，节点随订阅自动更新

[**手动版 Zika-Network-Clash-Manual.yaml**](https://raw.githubusercontent.com/iZikaLi/-Clash-config/main/Zika-Network-Clash-Manual.yaml)
导入后添加自己的节点，策略组自动识别

两份模板均为 follow-rule 防泄漏 DNS 设计，策略组带图标，规则集引用本仓库文件自动更新

</div>

## 🧩 模块

<div align="center">

共 33 个去广告模块。点模块名在 Clash 里预填添加页，再点「添加」即可；带脚本的模块需开启 HTTPS 解密并装好证书

[高德地图综合去广告 · Zika 2026](clash://install-module?url=https%3A%2F%2Fraw.githubusercontent.com%2FiZikaLi%2F-Clash-config%2Fmain%2FClash%2FModules%2FAmap-No-Ads-Zika-2026.module)

[百度网盘综合去广告 · Zika](clash://install-module?url=https%3A%2F%2Fraw.githubusercontent.com%2FiZikaLi%2F-Clash-config%2Fmain%2FClash%2FModules%2FBaiduNetDisk-No-Ads-Zika.module)

[哔哩哔哩](clash://install-module?url=https%3A%2F%2Fraw.githubusercontent.com%2FiZikaLi%2F-Clash-config%2Fmain%2FClash%2FModules%2FBilibili-No-Ads-Zika-2026.module)

[酷安综合去广告 · Zika](clash://install-module?url=https%3A%2F%2Fraw.githubusercontent.com%2FiZikaLi%2F-Clash-config%2Fmain%2FClash%2FModules%2FCoolapk-No-Ads-Zika-2026.module)

[豆瓣综合去广告 · Zika](clash://install-module?url=https%3A%2F%2Fraw.githubusercontent.com%2FiZikaLi%2F-Clash-config%2Fmain%2FClash%2FModules%2FDouban-No-Ads-Zika.module)

[抖音综合去广告 · Zika](clash://install-module?url=https%3A%2F%2Fraw.githubusercontent.com%2FiZikaLi%2F-Clash-config%2Fmain%2FClash%2FModules%2FDouyin-No-Ads-Zika.module)

[斗鱼综合去广告 · Zika](clash://install-module?url=https%3A%2F%2Fraw.githubusercontent.com%2FiZikaLi%2F-Clash-config%2Fmain%2FClash%2FModules%2FDouyu-No-Ads-Zika-2026.module)

[虎牙直播综合去广告 · Zika](clash://install-module?url=https%3A%2F%2Fraw.githubusercontent.com%2FiZikaLi%2F-Clash-config%2Fmain%2FClash%2FModules%2FHuya-No-Ads-Zika-2026.module)

[爱奇艺综合去广告 · Zika](clash://install-module?url=https%3A%2F%2Fraw.githubusercontent.com%2FiZikaLi%2F-Clash-config%2Fmain%2FClash%2FModules%2FIQiyi-No-Ads.module)

[京东综合去广告 · Zika](clash://install-module?url=https%3A%2F%2Fraw.githubusercontent.com%2FiZikaLi%2F-Clash-config%2Fmain%2FClash%2FModules%2FJD-No-Opening-Ads.module)

[快手综合去广告 · Zika](clash://install-module?url=https%3A%2F%2Fraw.githubusercontent.com%2FiZikaLi%2F-Clash-config%2Fmain%2FClash%2FModules%2FKuaishou-No-Ads-Zika.module)

[美团综合去广告](clash://install-module?url=https%3A%2F%2Fraw.githubusercontent.com%2FiZikaLi%2F-Clash-config%2Fmain%2FClash%2FModules%2FMeituan-No-Opening-Ads.module)

[NGA 综合去广告 · Zika](clash://install-module?url=https%3A%2F%2Fraw.githubusercontent.com%2FiZikaLi%2F-Clash-config%2Fmain%2FClash%2FModules%2FNGA-No-Ads-Zika-2026.module)

[网易云音乐综合去广告 · Zika](clash://install-module?url=https%3A%2F%2Fraw.githubusercontent.com%2FiZikaLi%2F-Clash-config%2Fmain%2FClash%2FModules%2FNeteaseCloudMusic-No-Ads-Zika.module)

[网易新闻综合去广告 · Zika](clash://install-module?url=https%3A%2F%2Fraw.githubusercontent.com%2FiZikaLi%2F-Clash-config%2Fmain%2FClash%2FModules%2FNeteaseNews-No-Ads-Zika.module)

[拼多多综合去广告](clash://install-module?url=https%3A%2F%2Fraw.githubusercontent.com%2FiZikaLi%2F-Clash-config%2Fmain%2FClash%2FModules%2FPinduoduo-No-Ads.module)

[汽水音乐](clash://install-module?url=https%3A%2F%2Fraw.githubusercontent.com%2FiZikaLi%2F-Clash-config%2Fmain%2FClash%2FModules%2FQishui-No-Ads-Zika-2026.module)

[红果短剧综合去广告 · Zika 2026](clash://install-module?url=https%3A%2F%2Fraw.githubusercontent.com%2FiZikaLi%2F-Clash-config%2Fmain%2FClash%2FModules%2FRedFruit-No-Ads-Zika-2026.module)

[Reddit 综合去广告 · Zika](clash://install-module?url=https%3A%2F%2Fraw.githubusercontent.com%2FiZikaLi%2F-Clash-config%2Fmain%2FClash%2FModules%2FReddit-No-Ads-Zika-2026.module)

[Soul 综合去广告 · Zika](clash://install-module?url=https%3A%2F%2Fraw.githubusercontent.com%2FiZikaLi%2F-Clash-config%2Fmain%2FClash%2FModules%2FSoul-No-Ads-Zika-2026.module)

[Spotify 部分解锁 Premium + 去广告 · Zika](clash://install-module?url=https%3A%2F%2Fraw.githubusercontent.com%2FiZikaLi%2F-Clash-config%2Fmain%2FClash%2FModules%2FSpotify-No-Ads-Zika-2026.module)

[淘宝综合去广告](clash://install-module?url=https%3A%2F%2Fraw.githubusercontent.com%2FiZikaLi%2F-Clash-config%2Fmain%2FClash%2FModules%2FTaobao-No-Ads.module)

[腾讯视频综合去广告 · Zika](clash://install-module?url=https%3A%2F%2Fraw.githubusercontent.com%2FiZikaLi%2F-Clash-config%2Fmain%2FClash%2FModules%2FTencentVideo-No-Ads-Zika.module)

[百度贴吧综合去广告 · Zika](clash://install-module?url=https%3A%2F%2Fraw.githubusercontent.com%2FiZikaLi%2F-Clash-config%2Fmain%2FClash%2FModules%2FTieba-No-Ads-Zika.module)

[今日头条综合去广告 · Zika](clash://install-module?url=https%3A%2F%2Fraw.githubusercontent.com%2FiZikaLi%2F-Clash-config%2Fmain%2FClash%2FModules%2FToutiao-No-Ads-Zika.module)

[Twitch 综合去广告 · Zika](clash://install-module?url=https%3A%2F%2Fraw.githubusercontent.com%2FiZikaLi%2F-Clash-config%2Fmain%2FClash%2FModules%2FTwitch-No-Ads-Zika-2026.module)

[微信小程序 · 朋友圈去广告 · Zika 2026](clash://install-module?url=https%3A%2F%2Fraw.githubusercontent.com%2FiZikaLi%2F-Clash-config%2Fmain%2FClash%2FModules%2FWeChat-Zika-2026.module)

[微博综合去广告 · Zika 2026](clash://install-module?url=https%3A%2F%2Fraw.githubusercontent.com%2FiZikaLi%2F-Clash-config%2Fmain%2FClash%2FModules%2FWeibo-No-Ads-Zika-2026.module)

[X（Twitter）综合去广告 · Zika](clash://install-module?url=https%3A%2F%2Fraw.githubusercontent.com%2FiZikaLi%2F-Clash-config%2Fmain%2FClash%2FModules%2FX-No-Ads-Zika-2026.module)

[小红书综合去广告 · Zika 2026](clash://install-module?url=https%3A%2F%2Fraw.githubusercontent.com%2FiZikaLi%2F-Clash-config%2Fmain%2FClash%2FModules%2FXiaoHongShu-No-Ads-Zika-2026.module)

[YouTube 综合去广告 · Zika](clash://install-module?url=https%3A%2F%2Fraw.githubusercontent.com%2FiZikaLi%2F-Clash-config%2Fmain%2FClash%2FModules%2FYouTube-No-Ads-Zika-2026.module)

[优酷综合去广告](clash://install-module?url=https%3A%2F%2Fraw.githubusercontent.com%2FiZikaLi%2F-Clash-config%2Fmain%2FClash%2FModules%2FYouku-No-Ads.module)

[知乎综合去广告 · Zika 2026](clash://install-module?url=https%3A%2F%2Fraw.githubusercontent.com%2FiZikaLi%2F-Clash-config%2Fmain%2FClash%2FModules%2FZhihu-No-Ads-Zika-2026.module)

</div>

## 🧭 分流规则集

<div align="center">

共 31 份自维护规则集，合计 39,171 条，模板已内置引用

AI · 223 条

APNs 推送 · 3 条

去广告补充 · 13 条

Apple · 1,672 条

Apple 国内 · 302 条

中国域名 · 128 条

中国 IP · 5,402 条

Claude · 21 条

加密货币 · 247 条

Disney+ · 224 条

抖音 · 81 条

Github · 66 条

全球 · 27,249 条

Google · 1,086 条

Google IP · 68 条

HTTPDNS · 14 条

局域网域名 · 132 条

局域网 IP · 28 条

Meta · 557 条

Meta IP · 81 条

Microsoft · 758 条

Microsoft 国内 · 189 条

Netflix · 23 条

OpenAI · 28 条

PayPal · 245 条

Steam · 61 条

Steam 国内 · 19 条

Telegram · 21 条

Telegram IP · 12 条

TikTok · 40 条

YouTube · 178 条

</div>

## 📌 更新记录

<div align="center">

**2026-12-07 · 仓库上线**
首发：订阅版与手动版配置模板（防泄漏 DNS、策略组图标）、33 个去广告模块、31 份自维护分流规则集

</div>

## 📖 说明

<details>
<summary>点开看详细说明</summary>

<div align="center">

本仓库内容为自维护：规则集由自有配置名单与官方域名整理，模块由本人 Stash 覆写逐个移植

模块脚本托管于本仓库 Clash/Scripts 目录，模块内引用均为本仓库地址

配置模板的 DNS 设计跟随规则分流，境外域名走境外解析、国内域名走国内解析，避免 DNS 泄漏

本仓库以 MIT 许可证发布

</div>

</details>
