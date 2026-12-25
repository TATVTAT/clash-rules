# clash-rules

自托管的 **Clash / Mihomo 规则集（RULE-SET）与 3x-ui 订阅路由模板**，参考 [@Loyalsoldier/clash-rules](https://github.com/Loyalsoldier/clash-rules) 架构构建，通过 GitHub Actions **北京时间每天早上 06:30 自动同步更新** 并发布至 `release` 分支与 jsDelivr CDN。

## 特性

- **极简界面**：仅保留唯一 `PROXY` 策略组（单节点无冗余测速组与地区组），客户端界面清爽。
- **白名单分流 + AI 专线置顶**：中国大陆与局域网流量直连（`DIRECT`），ChatGPT / OpenAI、Claude / Anthropic 等海外 AI 域名置顶最高优先级走代理（`PROXY`），其余海外流量自动走代理。
- **Fake-IP + Sniffer 防风控**：内置 `fake-ip` 与域名嗅探，海外及 AI 请求不在本地触发运营商 DNS 解析，防 DNS 污染与 ECS 地理位置泄露；国内域名走阿里/腾讯 DoH 获取最优 CDN。
- **无广告拦截误杀**：默认不包含 `reject` 规则集，避免误拦正常推广/跳转链接。

## 在线地址

### 1. 3x-ui 全局路由模板（`config.yaml`）

在 3x-ui **面板设置 -> 订阅设置 -> Clash / Mihomo** 中：
- 开启 **启用路由**
- 开启 **Use DNS from remote rules**
- **全局路由规则** 填入：
  ```text
  https://raw.githubusercontent.com/TATVTAT/clash-rules/release/config.yaml
  ```

### 2. 规则集（`release` 分支）

| 文件名 | 类型 (`behavior`) | 说明 | jsDelivr 地址 |
| :--- | :--- | :--- | :--- |
| `ai.txt` | `domain` | 海外 AI（OpenAI / ChatGPT / Claude / Gemini 等） | `https://cdn.jsdelivr.net/gh/TATVTAT/clash-rules@release/ai.txt` |
| `applications.txt` | `classical` | 常见 BT 下载软件与内网工具进程直连 | `https://cdn.jsdelivr.net/gh/TATVTAT/clash-rules@release/applications.txt` |
| `private.txt` | `domain` | 私有网络 / 局域网域名 | `https://cdn.jsdelivr.net/gh/TATVTAT/clash-rules@release/private.txt` |
| `icloud.txt` | `domain` | iCloud 域名 | `https://cdn.jsdelivr.net/gh/TATVTAT/clash-rules@release/icloud.txt` |
| `apple.txt` | `domain` | Apple 中国大陆服务域名 | `https://cdn.jsdelivr.net/gh/TATVTAT/clash-rules@release/apple.txt` |
| `google.txt` | `domain` | Google 特定域名列表 | `https://cdn.jsdelivr.net/gh/TATVTAT/clash-rules@release/google.txt` |
| `proxy.txt` | `domain` | 常见海外代理域名 | `https://cdn.jsdelivr.net/gh/TATVTAT/clash-rules@release/proxy.txt` |
| `direct.txt` | `domain` | 中国大陆直连域名 | `https://cdn.jsdelivr.net/gh/TATVTAT/clash-rules@release/direct.txt` |
| `lancidr.txt` | `ipcidr` | 局域网保留 IP 段 | `https://cdn.jsdelivr.net/gh/TATVTAT/clash-rules@release/lancidr.txt` |
| `cncidr.txt` | `ipcidr` | 中国大陆 IPv4 地址段 | `https://cdn.jsdelivr.net/gh/TATVTAT/clash-rules@release/cncidr.txt` |
| `telegramcidr.txt` | `ipcidr` | Telegram IP 地址段 | `https://cdn.jsdelivr.net/gh/TATVTAT/clash-rules@release/telegramcidr.txt` |

## 客户端切换“规则 / 全局”模式

- **日常（规则模式 / Rule）**：客户端默认即为 `Rule` 模式，国内直连、海外及 GPT/Claude 自动走代理。
- **全局走代理（全局模式 / Global）**：在客户端顶部模式栏点击切换为 `Global`（并在全局策略中选中你的节点或 `PROXY`），所有流量即 100% 走代理。

## 致谢

- [@Loyalsoldier/clash-rules](https://github.com/Loyalsoldier/clash-rules)
- [@Loyalsoldier/v2ray-rules-dat](https://github.com/Loyalsoldier/v2ray-rules-dat)
- [@Loyalsoldier/geoip](https://github.com/Loyalsoldier/geoip)
- [@MetaCubeX/meta-rules-dat](https://github.com/MetaCubeX/meta-rules-dat)
- [@felixonmars/dnsmasq-china-list](https://github.com/felixonmars/dnsmasq-china-list)
