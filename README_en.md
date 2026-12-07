<div align="center">

<img src="https://raw.githubusercontent.com/iZikaLi/-Stash-config/main/assets/image.GIF" width="720" alt="Zika Nexus">

![Zika Nexus · Clash Config Center](https://raw.githubusercontent.com/iZikaLi/-Clash-config/main/assets/banner.svg)

![](https://img.shields.io/github/stars/iZikaLi/-Clash-config?color=A16207&style=flat-square) ![](https://img.shields.io/github/forks/iZikaLi/-Clash-config?color=1E293B&style=flat-square) ![](https://img.shields.io/github/last-commit/iZikaLi/-Clash-config?color=1E293B&style=flat-square) ![](https://img.shields.io/github/license/iZikaLi/-Clash-config?color=1E293B&style=flat-square)

Clash config templates, routing rule sets and ad-blocking modules, self-maintained by Zika.

[简体中文](./README.md) | English

[🚀 Profiles](#-profiles) · [🚫 Ad Blocking](#-ad-blocking) · [🧭 Rule Sets](#-rule-sets) · [📌 Changelog](#-changelog) · [📖 Notes](#-notes)

---

## 🚀 Profiles

| Version | Who it's for | Get it |
| --- | --- | --- |
| 📡 Subscription | Paste in your own subscription link and import | 👉 [**Copy**](https://raw.githubusercontent.com/iZikaLi/-Clash-config/main/Zika-Network-Clash.yaml) |
| 🖥️ Manual | Import, then add your own nodes; policy groups pick them up automatically | 👉 [**Copy**](https://raw.githubusercontent.com/iZikaLi/-Clash-config/main/Zika-Network-Clash-Manual.yaml) |

---

## 🚫 Ad Blocking

Ad-blocking modules maintained by Zika, grouped in collapsible categories. Tap a category to expand it, then tap “One-tap import” to jump to Clash's Add Module page and tap “Add”:

<details>
<summary><strong>🎬 Video & Entertainment (11)</strong></summary>

<br>

**Bilibili** · [**One-tap import**](https://izikali.github.io/-Clash-config/install.html?m=Bilibili-No-Ads-Zika-2026.module&n=Bilibili)<br>
Zika's Bilibili ad blocking: splash ads, home-feed ad cards, home banners, live-room banners, product pop-ups and more

**🥝 iQIYI** · [**One-tap import**](https://izikali.github.io/-Clash-config/install.html?m=IQiyi-No-Ads.module&n=%F0%9F%A5%9D%20iQIYI)<br>
Removes iQIYI splash, feed, pre-roll, banner and pop-up ads and the ad requests that can be blocked directly

**▶️ Youku** · [**One-tap import**](https://izikali.github.io/-Clash-config/install.html?m=Youku-No-Ads.module&n=%E2%96%B6%EF%B8%8F%20Youku)<br>
Removes Youku splash, feed, pre-roll, banner and pop-up ads and ad resources

**🎬 Tencent Video** · [**One-tap import**](https://izikali.github.io/-Clash-config/install.html?m=TencentVideo-No-Ads-Zika.module&n=%F0%9F%8E%AC%20Tencent%20Video)<br>
Tencent Video ad-blocking rules maintained by Zika

**🍅 RedFruit** · [**One-tap import**](https://izikali.github.io/-Clash-config/install.html?m=RedFruit-No-Ads-Zika-2026.module&n=%F0%9F%8D%85%20RedFruit)<br>
RedFruit ad filtering maintained by Zika — splash, mid-roll, full-screen and feed ads plus ad callbacks | 2026

**🎵 Douyin** · [**One-tap import**](https://izikali.github.io/-Clash-config/install.html?m=Douyin-No-Ads-Zika.module&n=%F0%9F%8E%B5%20Douyin)<br>
Douyin ad-blocking rules maintained by Zika

**⚡ Kuaishou** · [**One-tap import**](https://izikali.github.io/-Clash-config/install.html?m=Kuaishou-No-Ads-Zika.module&n=%E2%9A%A1%20Kuaishou)<br>
Kuaishou ad-blocking rules maintained by Zika; only clear ad requests and assets are blocked, normal videos and live streams are untouched

**🐯 Huya** · [**One-tap import**](https://izikali.github.io/-Clash-config/install.html?m=Huya-No-Ads-Zika-2026.module&n=%F0%9F%90%AF%20Huya)<br>
Huya ad-blocking rules maintained by Zika; confirmed ad domains, ad-asset endpoints and ad tracking beacons are blocked, streaming and business endpoints are untouched

**🐟 Douyu** · [**One-tap import**](https://izikali.github.io/-Clash-config/install.html?m=Douyu-No-Ads-Zika-2026.module&n=%F0%9F%90%9F%20Douyu)<br>
Douyu ad-blocking rules maintained by Zika, targeting the YLH SDK delivery channel; Douyu business endpoints are untouched

**▶️ YouTube** · [**One-tap import**](https://izikali.github.io/-Clash-config/install.html?m=YouTube-No-Ads-Zika-2026.module&n=%E2%96%B6%EF%B8%8F%20YouTube)<br>
YouTube ad-blocking module maintained by Zika: clears ads from the player, feed, search and Shorts, blocks ad-stat callbacks and initplayback ad requests; hides no buttons, auto-translates captions to Simplified Chinese, no domain-level blocking

**🎮 Twitch** · [**One-tap import**](https://izikali.github.io/-Clash-config/install.html?m=Twitch-No-Ads-Zika-2026.module&n=%F0%9F%8E%AE%20Twitch)<br>
Twitch ad-blocking rules (domain edition) maintained by Zika; only display-ad edge domains are handled — ads stitched into the live stream cannot be blocked at the network layer

</details>

<details>
<summary><strong>🎵 Music (3)</strong></summary>

<br>

**🎵 NetEase Cloud Music** · [**One-tap import**](https://izikali.github.io/-Clash-config/install.html?m=NeteaseCloudMusic-No-Ads-Zika.module&n=%F0%9F%8E%B5%20NetEase%20Cloud%20Music)<br>
NetEase Cloud Music ad-blocking rules maintained by Zika

**🥤 Soda Music** · [**One-tap import**](https://izikali.github.io/-Clash-config/install.html?m=Qishui-No-Ads-Zika-2026.module&n=%F0%9F%A5%A4%20Soda%20Music)<br>
Zika's Soda Music ad blocking: video ads, general ads, ad pop-ups, profile-page promos, hot-search promos and more

**🎧 Spotify** · [**One-tap import**](https://izikali.github.io/-Clash-config/install.html?m=Spotify-No-Ads-Zika-2026.module&n=%F0%9F%8E%A7%20Spotify)<br>
Maintained by Zika. Partial Premium unlock + ad blocking: rewrites account attributes, filters ad segments from the feed, blocks ad delivery and tracking endpoints; “Very High” audio quality is not supported

</details>

<details>
<summary><strong>💬 Social & News (13)</strong></summary>

<br>

**📕 Xiaohongshu** · [**One-tap import**](https://izikali.github.io/-Clash-config/install.html?m=XiaoHongShu-No-Ads-Zika-2026.module&n=%F0%9F%93%95%20Xiaohongshu)<br>
Xiaohongshu ad-blocking rules maintained by Zika | splash ads first

**🟥 Weibo** · [**One-tap import**](https://izikali.github.io/-Clash-config/install.html?m=Weibo-No-Ads-Zika-2026.module&n=%F0%9F%9F%A5%20Weibo)<br>
Weibo 2026 ad-blocking rules maintained by Zika | splash ads first

**🟦 Zhihu** · [**One-tap import**](https://izikali.github.io/-Clash-config/install.html?m=Zhihu-No-Ads-Zika-2026.module&n=%F0%9F%9F%A6%20Zhihu)<br>
Zhihu ad-blocking rules maintained by Zika | splash ads first

**📰 Toutiao** · [**One-tap import**](https://izikali.github.io/-Clash-config/install.html?m=Toutiao-No-Ads-Zika.module&n=%F0%9F%93%B0%20Toutiao)<br>
Toutiao ad-blocking rules maintained by Zika

**📰 NetEase News** · [**One-tap import**](https://izikali.github.io/-Clash-config/install.html?m=NeteaseNews-No-Ads-Zika.module&n=%F0%9F%93%B0%20NetEase%20News)<br>
NetEase News ad-blocking rules maintained by Zika; only identified ad-delivery requests are blocked, news and video content is untouched

**🏮 Baidu Tieba** · [**One-tap import**](https://izikali.github.io/-Clash-config/install.html?m=Tieba-No-Ads-Zika.module&n=%F0%9F%8F%AE%20Baidu%20Tieba)<br>
Baidu Tieba 2026 ad-blocking rules maintained by Zika, prioritising splash ads, feed ads and clear ad requests

**🎬 Douban** · [**One-tap import**](https://izikali.github.io/-Clash-config/install.html?m=Douban-No-Ads-Zika.module&n=%F0%9F%8E%AC%20Douban)<br>
Douban ad-blocking rules maintained by Zika; only confirmed ad requests are blocked, content, comments, movies and groups are untouched

**💬 WeChat** · [**One-tap import**](https://izikali.github.io/-Clash-config/install.html?m=WeChat-Zika-2026.module&n=%F0%9F%92%AC%20WeChat)<br>
Maintained by Zika | WeChat Moments and mini-program ad filtering | 2026

**🆒 Coolapk** · [**One-tap import**](https://izikali.github.io/-Clash-config/install.html?m=Coolapk-No-Ads-Zika-2026.module&n=%F0%9F%86%92%20Coolapk)<br>
Coolapk ad-blocking rules maintained by Zika; only alliance-SDK ad endpoints are handled, Coolapk's own API is left alone to avoid breaking features

**🗡️ NGA** · [**One-tap import**](https://izikali.github.io/-Clash-config/install.html?m=NGA-No-Ads-Zika-2026.module&n=%F0%9F%97%A1%EF%B8%8F%20NGA)<br>
NGA ad-blocking rules maintained by Zika; only proven alliance ad endpoints are handled, forum content domains are untouched

**💜 Soul** · [**One-tap import**](https://izikali.github.io/-Clash-config/install.html?m=Soul-No-Ads-Zika-2026.module&n=%F0%9F%92%9C%20Soul)<br>
Soul ad-blocking rules maintained by Zika; only confirmed first-party ad domains and endpoints are blocked, the plaza, chats and other features are untouched

**𝕏 X** · [**One-tap import**](https://izikali.github.io/-Clash-config/install.html?m=X-No-Ads-Zika-2026.module&n=%F0%9D%95%8F%20X)<br>
X ad-blocking rules maintained by Zika; only works for x.com opened in a browser / PWA — the native app uses certificate pinning and is not affected

**👽 Reddit** · [**One-tap import**](https://izikali.github.io/-Clash-config/install.html?m=Reddit-No-Ads-Zika-2026.module&n=%F0%9F%91%BD%20Reddit)<br>
Reddit ad-blocking rules maintained by Zika; filters promoted posts from classic Listing responses and blocks first-party tracking beacons

</details>

<details>
<summary><strong>🛒 Shopping & Life (4)</strong></summary>

<br>

**🍔 Meituan** · [**One-tap import**](https://izikali.github.io/-Clash-config/install.html?m=Meituan-No-Opening-Ads.module&n=%F0%9F%8D%94%20Meituan)<br>
Removes Meituan splash, feed, banner and pop-up ads and ad resources

**🛒 JD** · [**One-tap import**](https://izikali.github.io/-Clash-config/install.html?m=JD-No-Opening-Ads.module&n=%F0%9F%9B%92%20JD)<br>
Removes JD's confirmed ad, splash and marketing requests while avoiding impact on normal features

**🛍️ Taobao** · [**One-tap import**](https://izikali.github.io/-Clash-config/install.html?m=Taobao-No-Ads.module&n=%F0%9F%9B%8D%EF%B8%8F%20Taobao)<br>
Removes Taobao splash, feed and pop-up ads and ad requests

**🛍️ Pinduoduo** · [**One-tap import**](https://izikali.github.io/-Clash-config/install.html?m=Pinduoduo-No-Ads.module&n=%F0%9F%9B%8D%EF%B8%8F%20Pinduoduo)<br>
Removes Pinduoduo ad requests that can be blocked directly

</details>

<details>
<summary><strong>🧰 Tools (2)</strong></summary>

<br>

**☁️ Baidu Netdisk** · [**One-tap import**](https://izikali.github.io/-Clash-config/install.html?m=BaiduNetDisk-No-Ads-Zika.module&n=%E2%98%81%EF%B8%8F%20Baidu%20Netdisk)<br>
Baidu Netdisk ad-blocking rules maintained by Zika | 2026

**📍 Amap** · [**One-tap import**](https://izikali.github.io/-Clash-config/install.html?m=Amap-No-Ads-Zika-2026.module&n=%F0%9F%93%8D%20Amap)<br>
Amap promo-content filtering rules maintained by Zika | 2026

</details>

---

## 🧭 Rule Sets

Reference them with rule-providers pointing at this repository — the config templates already do. For what each set is for and how to use it, see “Rule set notes” in [📖 Notes](#-notes) below.

<details>
<summary><strong>🌍 International services (19)</strong></summary>

<br>

**Meta** · 557 entries<br>
[Meta.list](https://github.com/iZikaLi/-Clash-config/blob/main/Clash/Rules/Meta.list) · [MetaIP.list](https://github.com/iZikaLi/-Clash-config/blob/main/Clash/Rules/MetaIP.list)（81 entries）

**Google** · 1,086 entries<br>
[Google.list](https://github.com/iZikaLi/-Clash-config/blob/main/Clash/Rules/Google.list) · [GoogleIP.list](https://github.com/iZikaLi/-Clash-config/blob/main/Clash/Rules/GoogleIP.list)（68 entries）

**AI** · 223 entries<br>
[AI.list](https://github.com/iZikaLi/-Clash-config/blob/main/Clash/Rules/AI.list) · [OpenAI.list](https://github.com/iZikaLi/-Clash-config/blob/main/Clash/Rules/OpenAI.list)（28 entries） · [Claude.list](https://github.com/iZikaLi/-Clash-config/blob/main/Clash/Rules/Claude.list)（21 entries）

**Streaming**<br>
[YouTube.list](https://github.com/iZikaLi/-Clash-config/blob/main/Clash/Rules/YouTube.list)（178 entries） · [Netflix.list](https://github.com/iZikaLi/-Clash-config/blob/main/Clash/Rules/Netflix.list)（23 entries） · [DisneyPlus.list](https://github.com/iZikaLi/-Clash-config/blob/main/Clash/Rules/DisneyPlus.list)（224 entries） · [TikTok.list](https://github.com/iZikaLi/-Clash-config/blob/main/Clash/Rules/TikTok.list)（40 entries）

**Social & tools**<br>
[Telegram.list](https://github.com/iZikaLi/-Clash-config/blob/main/Clash/Rules/Telegram.list)（21 entries） · [TelegramIP.list](https://github.com/iZikaLi/-Clash-config/blob/main/Clash/Rules/TelegramIP.list)（12 entries） · [Github.list](https://github.com/iZikaLi/-Clash-config/blob/main/Clash/Rules/Github.list)（66 entries）

**Systems & platforms**<br>
[Apple.list](https://github.com/iZikaLi/-Clash-config/blob/main/Clash/Rules/Apple.list)（1,672 entries） · [Microsoft.list](https://github.com/iZikaLi/-Clash-config/blob/main/Clash/Rules/Microsoft.list)（758 entries） · [Steam.list](https://github.com/iZikaLi/-Clash-config/blob/main/Clash/Rules/Steam.list)（61 entries）

**Payments & crypto**<br>
[PayPal.list](https://github.com/iZikaLi/-Clash-config/blob/main/Clash/Rules/PayPal.list)（245 entries） · [Crypto.list](https://github.com/iZikaLi/-Clash-config/blob/main/Clash/Rules/Crypto.list)（247 entries）

</details>

<details>
<summary><strong>🇨🇳 China direct (8)</strong></summary>

<br>

**China domains & IPs**<br>
[ChinaDomain.list](https://github.com/iZikaLi/-Clash-config/blob/main/Clash/Rules/ChinaDomain.list)(128 entries, lite edition) · [ChinaIP.list](https://github.com/iZikaLi/-Clash-config/blob/main/Clash/Rules/ChinaIP.list)（5,402 entries） · [Douyin.list](https://github.com/iZikaLi/-Clash-config/blob/main/Clash/Rules/Douyin.list)（81 entries）

**China regional**<br>
[AppleCN.list](https://github.com/iZikaLi/-Clash-config/blob/main/Clash/Rules/AppleCN.list)（302 entries） · [MicrosoftCN.list](https://github.com/iZikaLi/-Clash-config/blob/main/Clash/Rules/MicrosoftCN.list)（189 entries） · [SteamCN.list](https://github.com/iZikaLi/-Clash-config/blob/main/Clash/Rules/SteamCN.list)（19 entries）

**LAN**<br>
[LanDomain.list](https://github.com/iZikaLi/-Clash-config/blob/main/Clash/Rules/LanDomain.list)（132 entries） · [LanIP.list](https://github.com/iZikaLi/-Clash-config/blob/main/Clash/Rules/LanIP.list)（28 entries）

</details>

<details>
<summary><strong>🧰 Basics & fallback (4)</strong></summary>

<br>

[Global.list](https://github.com/iZikaLi/-Clash-config/blob/main/Clash/Rules/Global.list)(27,249 entries, international fallback) · [HTTPDNS.list](https://github.com/iZikaLi/-Clash-config/blob/main/Clash/Rules/HTTPDNS.list)（14 entries） · [APNs.list](https://github.com/iZikaLi/-Clash-config/blob/main/Clash/Rules/APNs.list)（3 entries） · [AntiADSupplement.list](https://github.com/iZikaLi/-Clash-config/blob/main/Clash/Rules/AntiADSupplement.list)(13 entries, self-maintained ad-blocking supplement)

</details>

---

## 📌 Changelog

### 2026-12-07 · Repository launch

The full Clash config repository goes live (Subscription + Manual)

Leak-proof follow-rule DNS design; policy groups carry custom icons

33 ad-blocking modules released

31 self-built routing rule sets released (Clash/Rules/)

---

## 📖 Notes

**Features**

`🇨🇳 China domains & IPs go direct` · `🌎 Per-service routing for international services` · `🍎 Apple services & APNs routing` · `🌐 Split DNS with leak protection (follow-rule)` · `🚫 QUIC blocking (non-China UDP 443 REJECT by default)` · `🎨 Policy-group icons`

<details>
<summary><strong>Feature details (tap to expand)</strong></summary>

<br>

🇨🇳 China domains & IPs go direct: mainland domains and IP ranges connect directly, never via proxy nodes

🌎 Per-service routing: international services are grouped per service, each with its own exit policy

🍎 Apple services & APNs: Apple services and system push are routed separately, so push never breaks

🌐 Split DNS with leak protection (follow-rule): DNS follows the routing rules — China domains resolve with China resolvers, international domains with international resolvers, never through the local carrier's DNS

🚫 QUIC blocking: non-China UDP 443 is REJECT by default, so QUIC traffic cannot bypass the routing rules

🎨 Policy-group icons: self-maintained transparent icons, legible in light and dark mode

</details>

**Profile notes**

Subscription: paste in your own subscription link and go; per-service routing with leak-proof follow-rule DNS. For people who already have a subscription and want to import and use it right away.

Manual: no subscription; it ships with one example node as a placeholder — replace it with your own node before importing (the app rejects configs with no nodes at all), then keep adding nodes in the app; policy groups pick them up automatically with include-all. For people with self-hosted or fixed nodes.

Both versions share the same routing rules and leak-proof DNS design; they differ only in where the nodes come from.

**Module notes**

The 33 ad-blocking modules are self-maintained; their scripts are hosted in this repository under `Clash/Scripts/`, and every reference inside the modules points at this repository. Modules with scripts need HTTPS decryption on and the certificate installed.

One-tap import wakes the app through `clash://`: if another proxy app is installed on the same phone, it may claim that wake-up and open instead of Clash. If that happens, tap Cancel, use “Copy file link” on the landing page, and add the module manually in Clash.

**Rule set notes**

The 31 routing rule sets maintained by Zika live in `Clash/Rules/`, curated from her own configs, upstream raw data and official domains: 19 international services (Meta and Google are full editions, each with a domain and an IP set), 8 China-direct sets and 4 basics & fallback sets. Content comes from only three sources: lists already in her own configs, upstream raw data (MetaCubeX geosite / geoip) screened by hand, and official service domains.

They all work the same way: reference them with rule-providers in a config and attach them to a policy group — international services to a proxy exit, China sets to DIRECT, ad sets to REJECT. What each set is for:

<details>
<summary><strong>Every rule set explained (tap to expand)</strong></summary>

<br>

**International services (19)**

**Meta.list**: the Meta family (Facebook, Instagram, WhatsApp and more); use together with MetaIP

**MetaIP.list**: Meta IP ranges, covering direct-IP access to Meta

**Google.list**: Google service domains; use together with GoogleIP

**GoogleIP.list**: Google IP ranges, companion to Google.list

**AI.list**: an AI services bundle — use this one if you don't want finer splits

**OpenAI.list**: OpenAI / ChatGPT only, for routing ChatGPT on its own

**Claude.list**: Claude only

**YouTube.list**: YouTube domains, attach to a streaming exit

**Netflix.list**: Netflix domains

**DisneyPlus.list**: Disney+ domains

**TikTok.list**: TikTok (international) domains

**Telegram.list**: Telegram domains

**TelegramIP.list**: Telegram IP ranges, companion to Telegram.list

**Github.list**: GitHub domains

**Apple.list**: Apple international service domains (App Store, iCloud and more)

**Microsoft.list**: Microsoft international service domains

**Steam.list**: Steam international domains

**PayPal.list**: PayPal domains

**Crypto.list**: cryptocurrency-related site domains

**China direct (8)**

**ChinaDomain.list**: the mainland-China domain bundle, the main direct-connection test

**ChinaIP.list**: mainland-China IP ranges, used with ChinaDomain for direct decisions

**Douyin.list**: Douyin-related domains, for direct connections

**AppleCN.list**: Apple China service domains, direct

**MicrosoftCN.list**: Microsoft China service domains, direct

**SteamCN.list**: Steam China domains, direct

**LanDomain.list**: LAN and local domains (routers, home devices), direct

**LanIP.list**: LAN IP ranges, direct

**Basics & fallback (4)**

**Global.list**: the international catch-all bundle; foreign traffic not matched earlier lands here

**HTTPDNS.list**: common HTTPDNS domains, stopping apps from bypassing routing via HTTPDNS

**APNs.list**: Apple Push (APNs) domains, keeping push routing intact

**AntiADSupplement.list**: supplementary ad domains, adding a domain-level layer on top of the modules

</details>

**Maintenance principles**

Maintained and tested by hand: configs and rules are verified on a real device first, then published here

No hidden unknowns: what modules and rules cover is stated as it is, and anything unverified is labelled as such

Rules are written against real requests and official domains, never copied wholesale from ready-made sets

Config structure stays clear: groups and names stay readable for long-term maintenance

</div>
