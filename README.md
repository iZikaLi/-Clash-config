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

共 33 个去广告模块。点模块名打开模块文件，复制该文件的链接，到 Clash「添加模块」里粘贴即可；带脚本的模块需开启 HTTPS 解密并装好证书

[高德地图综合去广告 · Zika 2026](https://raw.githubusercontent.com/iZikaLi/-Clash-config/main/Clash/Modules/Amap-No-Ads-Zika-2026.module)

[百度网盘综合去广告 · Zika](https://raw.githubusercontent.com/iZikaLi/-Clash-config/main/Clash/Modules/BaiduNetDisk-No-Ads-Zika.module)

[哔哩哔哩](https://raw.githubusercontent.com/iZikaLi/-Clash-config/main/Clash/Modules/Bilibili-No-Ads-Zika-2026.module)

[酷安综合去广告 · Zika](https://raw.githubusercontent.com/iZikaLi/-Clash-config/main/Clash/Modules/Coolapk-No-Ads-Zika-2026.module)

[豆瓣综合去广告 · Zika](https://raw.githubusercontent.com/iZikaLi/-Clash-config/main/Clash/Modules/Douban-No-Ads-Zika.module)

[抖音综合去广告 · Zika](https://raw.githubusercontent.com/iZikaLi/-Clash-config/main/Clash/Modules/Douyin-No-Ads-Zika.module)

[斗鱼综合去广告 · Zika](https://raw.githubusercontent.com/iZikaLi/-Clash-config/main/Clash/Modules/Douyu-No-Ads-Zika-2026.module)

[虎牙直播综合去广告 · Zika](https://raw.githubusercontent.com/iZikaLi/-Clash-config/main/Clash/Modules/Huya-No-Ads-Zika-2026.module)

[爱奇艺综合去广告 · Zika](https://raw.githubusercontent.com/iZikaLi/-Clash-config/main/Clash/Modules/IQiyi-No-Ads.module)

[京东综合去广告 · Zika](https://raw.githubusercontent.com/iZikaLi/-Clash-config/main/Clash/Modules/JD-No-Opening-Ads.module)

[快手综合去广告 · Zika](https://raw.githubusercontent.com/iZikaLi/-Clash-config/main/Clash/Modules/Kuaishou-No-Ads-Zika.module)

[美团综合去广告](https://raw.githubusercontent.com/iZikaLi/-Clash-config/main/Clash/Modules/Meituan-No-Opening-Ads.module)

[NGA 综合去广告 · Zika](https://raw.githubusercontent.com/iZikaLi/-Clash-config/main/Clash/Modules/NGA-No-Ads-Zika-2026.module)

[网易云音乐综合去广告 · Zika](https://raw.githubusercontent.com/iZikaLi/-Clash-config/main/Clash/Modules/NeteaseCloudMusic-No-Ads-Zika.module)

[网易新闻综合去广告 · Zika](https://raw.githubusercontent.com/iZikaLi/-Clash-config/main/Clash/Modules/NeteaseNews-No-Ads-Zika.module)

[拼多多综合去广告](https://raw.githubusercontent.com/iZikaLi/-Clash-config/main/Clash/Modules/Pinduoduo-No-Ads.module)

[汽水音乐](https://raw.githubusercontent.com/iZikaLi/-Clash-config/main/Clash/Modules/Qishui-No-Ads-Zika-2026.module)

[红果短剧综合去广告 · Zika 2026](https://raw.githubusercontent.com/iZikaLi/-Clash-config/main/Clash/Modules/RedFruit-No-Ads-Zika-2026.module)

[Reddit 综合去广告 · Zika](https://raw.githubusercontent.com/iZikaLi/-Clash-config/main/Clash/Modules/Reddit-No-Ads-Zika-2026.module)

[Soul 综合去广告 · Zika](https://raw.githubusercontent.com/iZikaLi/-Clash-config/main/Clash/Modules/Soul-No-Ads-Zika-2026.module)

[Spotify 部分解锁 Premium + 去广告 · Zika](https://raw.githubusercontent.com/iZikaLi/-Clash-config/main/Clash/Modules/Spotify-No-Ads-Zika-2026.module)

[淘宝综合去广告](https://raw.githubusercontent.com/iZikaLi/-Clash-config/main/Clash/Modules/Taobao-No-Ads.module)

[腾讯视频综合去广告 · Zika](https://raw.githubusercontent.com/iZikaLi/-Clash-config/main/Clash/Modules/TencentVideo-No-Ads-Zika.module)

[百度贴吧综合去广告 · Zika](https://raw.githubusercontent.com/iZikaLi/-Clash-config/main/Clash/Modules/Tieba-No-Ads-Zika.module)

[今日头条综合去广告 · Zika](https://raw.githubusercontent.com/iZikaLi/-Clash-config/main/Clash/Modules/Toutiao-No-Ads-Zika.module)

[Twitch 综合去广告 · Zika](https://raw.githubusercontent.com/iZikaLi/-Clash-config/main/Clash/Modules/Twitch-No-Ads-Zika-2026.module)

[微信小程序 · 朋友圈去广告 · Zika 2026](https://raw.githubusercontent.com/iZikaLi/-Clash-config/main/Clash/Modules/WeChat-Zika-2026.module)

[微博综合去广告 · Zika 2026](https://raw.githubusercontent.com/iZikaLi/-Clash-config/main/Clash/Modules/Weibo-No-Ads-Zika-2026.module)

[X（Twitter）综合去广告 · Zika](https://raw.githubusercontent.com/iZikaLi/-Clash-config/main/Clash/Modules/X-No-Ads-Zika-2026.module)

[小红书综合去广告 · Zika 2026](https://raw.githubusercontent.com/iZikaLi/-Clash-config/main/Clash/Modules/XiaoHongShu-No-Ads-Zika-2026.module)

[YouTube 综合去广告 · Zika](https://raw.githubusercontent.com/iZikaLi/-Clash-config/main/Clash/Modules/YouTube-No-Ads-Zika-2026.module)

[优酷综合去广告](https://raw.githubusercontent.com/iZikaLi/-Clash-config/main/Clash/Modules/Youku-No-Ads.module)

[知乎综合去广告 · Zika 2026](https://raw.githubusercontent.com/iZikaLi/-Clash-config/main/Clash/Modules/Zhihu-No-Ads-Zika-2026.module)

</div>

## 🧭 分流规则集

<div align="center">

共 31 份自维护规则集，合计 39,171 条，模板已内置引用

[AI](https://raw.githubusercontent.com/iZikaLi/-Clash-config/main/Clash/Rules/AI.list) · 223 条

[APNs 推送](https://raw.githubusercontent.com/iZikaLi/-Clash-config/main/Clash/Rules/APNs.list) · 3 条

[去广告补充](https://raw.githubusercontent.com/iZikaLi/-Clash-config/main/Clash/Rules/AntiADSupplement.list) · 13 条

[Apple](https://raw.githubusercontent.com/iZikaLi/-Clash-config/main/Clash/Rules/Apple.list) · 1,672 条

[Apple 国内](https://raw.githubusercontent.com/iZikaLi/-Clash-config/main/Clash/Rules/AppleCN.list) · 302 条

[中国域名](https://raw.githubusercontent.com/iZikaLi/-Clash-config/main/Clash/Rules/ChinaDomain.list) · 128 条

[中国 IP](https://raw.githubusercontent.com/iZikaLi/-Clash-config/main/Clash/Rules/ChinaIP.list) · 5,402 条

[Claude](https://raw.githubusercontent.com/iZikaLi/-Clash-config/main/Clash/Rules/Claude.list) · 21 条

[加密货币](https://raw.githubusercontent.com/iZikaLi/-Clash-config/main/Clash/Rules/Crypto.list) · 247 条

[Disney+](https://raw.githubusercontent.com/iZikaLi/-Clash-config/main/Clash/Rules/DisneyPlus.list) · 224 条

[抖音](https://raw.githubusercontent.com/iZikaLi/-Clash-config/main/Clash/Rules/Douyin.list) · 81 条

[Github](https://raw.githubusercontent.com/iZikaLi/-Clash-config/main/Clash/Rules/Github.list) · 66 条

[全球](https://raw.githubusercontent.com/iZikaLi/-Clash-config/main/Clash/Rules/Global.list) · 27,249 条

[Google](https://raw.githubusercontent.com/iZikaLi/-Clash-config/main/Clash/Rules/Google.list) · 1,086 条

[Google IP](https://raw.githubusercontent.com/iZikaLi/-Clash-config/main/Clash/Rules/GoogleIP.list) · 68 条

[HTTPDNS](https://raw.githubusercontent.com/iZikaLi/-Clash-config/main/Clash/Rules/HTTPDNS.list) · 14 条

[局域网域名](https://raw.githubusercontent.com/iZikaLi/-Clash-config/main/Clash/Rules/LanDomain.list) · 132 条

[局域网 IP](https://raw.githubusercontent.com/iZikaLi/-Clash-config/main/Clash/Rules/LanIP.list) · 28 条

[Meta](https://raw.githubusercontent.com/iZikaLi/-Clash-config/main/Clash/Rules/Meta.list) · 557 条

[Meta IP](https://raw.githubusercontent.com/iZikaLi/-Clash-config/main/Clash/Rules/MetaIP.list) · 81 条

[Microsoft](https://raw.githubusercontent.com/iZikaLi/-Clash-config/main/Clash/Rules/Microsoft.list) · 758 条

[Microsoft 国内](https://raw.githubusercontent.com/iZikaLi/-Clash-config/main/Clash/Rules/MicrosoftCN.list) · 189 条

[Netflix](https://raw.githubusercontent.com/iZikaLi/-Clash-config/main/Clash/Rules/Netflix.list) · 23 条

[OpenAI](https://raw.githubusercontent.com/iZikaLi/-Clash-config/main/Clash/Rules/OpenAI.list) · 28 条

[PayPal](https://raw.githubusercontent.com/iZikaLi/-Clash-config/main/Clash/Rules/PayPal.list) · 245 条

[Steam](https://raw.githubusercontent.com/iZikaLi/-Clash-config/main/Clash/Rules/Steam.list) · 61 条

[Steam 国内](https://raw.githubusercontent.com/iZikaLi/-Clash-config/main/Clash/Rules/SteamCN.list) · 19 条

[Telegram](https://raw.githubusercontent.com/iZikaLi/-Clash-config/main/Clash/Rules/Telegram.list) · 21 条

[Telegram IP](https://raw.githubusercontent.com/iZikaLi/-Clash-config/main/Clash/Rules/TelegramIP.list) · 12 条

[TikTok](https://raw.githubusercontent.com/iZikaLi/-Clash-config/main/Clash/Rules/TikTok.list) · 40 条

[YouTube](https://raw.githubusercontent.com/iZikaLi/-Clash-config/main/Clash/Rules/YouTube.list) · 178 条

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
