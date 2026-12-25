# clash-rules

[![Build](https://github.com/TATVTAT/clash-rules/actions/workflows/run.yml/badge.svg)](https://github.com/TATVTAT/clash-rules/actions/workflows/run.yml) ![GitHub Release](https://img.shields.io/github/v/release/TATVTAT/clash-rules?logo=github) ![GitHub Downloads](https://img.shields.io/github/downloads/TATVTAT/clash-rules/total?logo=github) [![jsDelivr](https://data.jsdelivr.com/v1/package/gh/TATVTAT/clash-rules/badge)](https://www.jsdelivr.com/package/gh/TATVTAT/clash-rules)

适用于 [Mihomo](https://github.com/MetaCubeX/mihomo) 与 Clash Premium 内核的规则集（RULE-SET）及订阅路由模板，兼容 [FlClash](https://github.com/chen08209/FlClash)、[Clash Verge Rev](https://github.com/clash-verge-rev/clash-verge-rev)、[Mihomo Party](https://github.com/mihomo-party-org/mihomo-party)、[Clash Meta for Android](https://github.com/MetaCubeX/ClashMetaForAndroid)、[OpenClash](https://github.com/vernesong/OpenClash) 等客户端。通过 GitHub Actions 于北京时间每日 `06:30` 自动构建并发布至 [`release`](https://github.com/TATVTAT/clash-rules/tree/release) 分支。

## 说明

本项目规则集数据来源于以下上游仓库：

- 基础域名分流数据：[@Loyalsoldier/v2ray-rules-dat](https://github.com/Loyalsoldier/v2ray-rules-dat)、[@Loyalsoldier/domain-list-custom](https://github.com/Loyalsoldier/domain-list-custom)
- 海外 AI 服务域名（`ai.txt`）：[@MetaCubeX/meta-rules-dat](https://github.com/MetaCubeX/meta-rules-dat)（`category-ai-!cn`）
- `apple.txt` 与 `google.txt` 域名数据：[@felixonmars/dnsmasq-china-list](https://github.com/felixonmars/dnsmasq-china-list)
- IPv4 CIDR 地址段数据：[@Loyalsoldier/geoip](https://github.com/Loyalsoldier/geoip)

## 在线地址（URL）

> 若网络环境无法直连 `raw.githubusercontent.com`，可使用下方的 `cdn.jsdelivr.net` 地址。每次自动构建完成后会触发 jsDelivr 缓存刷新。

### 完整路由模板

- **Mihomo / 3x-ui 路由与 Fake-IP 模板 `config.yaml`**：
  - [https://raw.githubusercontent.com/TATVTAT/clash-rules/release/config.yaml](https://raw.githubusercontent.com/TATVTAT/clash-rules/release/config.yaml)
  - [https://cdn.jsdelivr.net/gh/TATVTAT/clash-rules@release/config.yaml](https://cdn.jsdelivr.net/gh/TATVTAT/clash-rules@release/config.yaml)

### 规则集（RULE-SET）

- **海外 AI 服务域名列表 `ai.txt`**：
  - [https://raw.githubusercontent.com/TATVTAT/clash-rules/release/ai.txt](https://raw.githubusercontent.com/TATVTAT/clash-rules/release/ai.txt)
  - [https://cdn.jsdelivr.net/gh/TATVTAT/clash-rules@release/ai.txt](https://cdn.jsdelivr.net/gh/TATVTAT/clash-rules@release/ai.txt)
- **直连域名列表 `direct.txt`**：
  - [https://raw.githubusercontent.com/TATVTAT/clash-rules/release/direct.txt](https://raw.githubusercontent.com/TATVTAT/clash-rules/release/direct.txt)
  - [https://cdn.jsdelivr.net/gh/TATVTAT/clash-rules@release/direct.txt](https://cdn.jsdelivr.net/gh/TATVTAT/clash-rules@release/direct.txt)
- **代理域名列表 `proxy.txt`**：
  - [https://raw.githubusercontent.com/TATVTAT/clash-rules/release/proxy.txt](https://raw.githubusercontent.com/TATVTAT/clash-rules/release/proxy.txt)
  - [https://cdn.jsdelivr.net/gh/TATVTAT/clash-rules@release/proxy.txt](https://cdn.jsdelivr.net/gh/TATVTAT/clash-rules@release/proxy.txt)
- **私有网络专用域名列表 `private.txt`**：
  - [https://raw.githubusercontent.com/TATVTAT/clash-rules/release/private.txt](https://raw.githubusercontent.com/TATVTAT/clash-rules/release/private.txt)
  - [https://cdn.jsdelivr.net/gh/TATVTAT/clash-rules@release/private.txt](https://cdn.jsdelivr.net/gh/TATVTAT/clash-rules@release/private.txt)
- **Apple 中国大陆可直连域名列表 `apple.txt`**：
  - [https://raw.githubusercontent.com/TATVTAT/clash-rules/release/apple.txt](https://raw.githubusercontent.com/TATVTAT/clash-rules/release/apple.txt)
  - [https://cdn.jsdelivr.net/gh/TATVTAT/clash-rules@release/apple.txt](https://cdn.jsdelivr.net/gh/TATVTAT/clash-rules@release/apple.txt)
- **iCloud 域名列表 `icloud.txt`**：
  - [https://raw.githubusercontent.com/TATVTAT/clash-rules/release/icloud.txt](https://raw.githubusercontent.com/TATVTAT/clash-rules/release/icloud.txt)
  - [https://cdn.jsdelivr.net/gh/TATVTAT/clash-rules@release/icloud.txt](https://cdn.jsdelivr.net/gh/TATVTAT/clash-rules@release/icloud.txt)
- **Google 中国大陆可直连域名列表 `google.txt`**：
  - [https://raw.githubusercontent.com/TATVTAT/clash-rules/release/google.txt](https://raw.githubusercontent.com/TATVTAT/clash-rules/release/google.txt)
  - [https://cdn.jsdelivr.net/gh/TATVTAT/clash-rules@release/google.txt](https://cdn.jsdelivr.net/gh/TATVTAT/clash-rules@release/google.txt)
- **GFWList 域名列表 `gfw.txt`**：
  - [https://raw.githubusercontent.com/TATVTAT/clash-rules/release/gfw.txt](https://raw.githubusercontent.com/TATVTAT/clash-rules/release/gfw.txt)
  - [https://cdn.jsdelivr.net/gh/TATVTAT/clash-rules@release/gfw.txt](https://cdn.jsdelivr.net/gh/TATVTAT/clash-rules@release/gfw.txt)
- **非中国大陆顶级域名列表 `tld-not-cn.txt`**：
  - [https://raw.githubusercontent.com/TATVTAT/clash-rules/release/tld-not-cn.txt](https://raw.githubusercontent.com/TATVTAT/clash-rules/release/tld-not-cn.txt)
  - [https://cdn.jsdelivr.net/gh/TATVTAT/clash-rules@release/tld-not-cn.txt](https://cdn.jsdelivr.net/gh/TATVTAT/clash-rules@release/tld-not-cn.txt)
- **中国大陆 IP 地址列表 `cncidr.txt`**：
  - [https://raw.githubusercontent.com/TATVTAT/clash-rules/release/cncidr.txt](https://raw.githubusercontent.com/TATVTAT/clash-rules/release/cncidr.txt)
  - [https://cdn.jsdelivr.net/gh/TATVTAT/clash-rules@release/cncidr.txt](https://cdn.jsdelivr.net/gh/TATVTAT/clash-rules@release/cncidr.txt)
- **局域网及保留 IP 地址列表 `lancidr.txt`**：
  - [https://raw.githubusercontent.com/TATVTAT/clash-rules/release/lancidr.txt](https://raw.githubusercontent.com/TATVTAT/clash-rules/release/lancidr.txt)
  - [https://cdn.jsdelivr.net/gh/TATVTAT/clash-rules@release/lancidr.txt](https://cdn.jsdelivr.net/gh/TATVTAT/clash-rules@release/lancidr.txt)
- **Telegram IP 地址列表 `telegramcidr.txt`**：
  - [https://raw.githubusercontent.com/TATVTAT/clash-rules/release/telegramcidr.txt](https://raw.githubusercontent.com/TATVTAT/clash-rules/release/telegramcidr.txt)
  - [https://cdn.jsdelivr.net/gh/TATVTAT/clash-rules@release/telegramcidr.txt](https://cdn.jsdelivr.net/gh/TATVTAT/clash-rules@release/telegramcidr.txt)
- **需直连的常见客户端进程列表 `applications.txt`**：
  - [https://raw.githubusercontent.com/TATVTAT/clash-rules/release/applications.txt](https://raw.githubusercontent.com/TATVTAT/clash-rules/release/applications.txt)
  - [https://cdn.jsdelivr.net/gh/TATVTAT/clash-rules@release/applications.txt](https://cdn.jsdelivr.net/gh/TATVTAT/clash-rules@release/applications.txt)

## 使用方式

### 1. 3x-ui 订阅面板引用

在 3x-ui `面板设置` -> `订阅设置` -> `Clash / Mihomo` 中启用路由，如需同时下发模板内置的 `dns`（Fake-IP）与 `sniffer` 配置，勾选 `Use DNS from remote rules`，并在全局路由规则中填入：

```text
https://raw.githubusercontent.com/TATVTAT/clash-rules/release/config.yaml
```

### 2. Clash / Mihomo 配置文件引用

在配置文件中添加以下 `rule-providers` 与白名单模式 `rules`（需存在名为 `PROXY` 的策略组或节点）：

```yaml
rule-providers:
  applications:
    type: http
    behavior: classical
    url: "https://cdn.jsdelivr.net/gh/TATVTAT/clash-rules@release/applications.txt"
    path: ./ruleset/applications.yaml
    interval: 86400

  private:
    type: http
    behavior: domain
    url: "https://cdn.jsdelivr.net/gh/TATVTAT/clash-rules@release/private.txt"
    path: ./ruleset/private.yaml
    interval: 86400

  ai:
    type: http
    behavior: domain
    url: "https://cdn.jsdelivr.net/gh/TATVTAT/clash-rules@release/ai.txt"
    path: ./ruleset/ai.yaml
    interval: 86400

  icloud:
    type: http
    behavior: domain
    url: "https://cdn.jsdelivr.net/gh/TATVTAT/clash-rules@release/icloud.txt"
    path: ./ruleset/icloud.yaml
    interval: 86400

  apple:
    type: http
    behavior: domain
    url: "https://cdn.jsdelivr.net/gh/TATVTAT/clash-rules@release/apple.txt"
    path: ./ruleset/apple.yaml
    interval: 86400

  proxy:
    type: http
    behavior: domain
    url: "https://cdn.jsdelivr.net/gh/TATVTAT/clash-rules@release/proxy.txt"
    path: ./ruleset/proxy.yaml
    interval: 86400

  direct:
    type: http
    behavior: domain
    url: "https://cdn.jsdelivr.net/gh/TATVTAT/clash-rules@release/direct.txt"
    path: ./ruleset/direct.yaml
    interval: 86400

  lancidr:
    type: http
    behavior: ipcidr
    url: "https://cdn.jsdelivr.net/gh/TATVTAT/clash-rules@release/lancidr.txt"
    path: ./ruleset/lancidr.yaml
    interval: 86400

  cncidr:
    type: http
    behavior: ipcidr
    url: "https://cdn.jsdelivr.net/gh/TATVTAT/clash-rules@release/cncidr.txt"
    path: ./ruleset/cncidr.yaml
    interval: 86400

  telegramcidr:
    type: http
    behavior: ipcidr
    url: "https://cdn.jsdelivr.net/gh/TATVTAT/clash-rules@release/telegramcidr.txt"
    path: ./ruleset/telegramcidr.yaml
    interval: 86400

rules:
  - RULE-SET,applications,DIRECT
  - RULE-SET,private,DIRECT
  - RULE-SET,ai,PROXY
  - RULE-SET,icloud,DIRECT
  - RULE-SET,apple,DIRECT
  - RULE-SET,proxy,PROXY
  - RULE-SET,direct,DIRECT
  - RULE-SET,lancidr,DIRECT,no-resolve
  - RULE-SET,cncidr,DIRECT,no-resolve
  - RULE-SET,telegramcidr,PROXY,no-resolve
  - MATCH,PROXY
```

## 致谢

- [@Loyalsoldier/clash-rules](https://github.com/Loyalsoldier/clash-rules)
- [@Loyalsoldier/v2ray-rules-dat](https://github.com/Loyalsoldier/v2ray-rules-dat)
- [@Loyalsoldier/domain-list-custom](https://github.com/Loyalsoldier/domain-list-custom)
- [@Loyalsoldier/geoip](https://github.com/Loyalsoldier/geoip)
- [@MetaCubeX/meta-rules-dat](https://github.com/MetaCubeX/meta-rules-dat)
- [@felixonmars/dnsmasq-china-list](https://github.com/felixonmars/dnsmasq-china-list)
