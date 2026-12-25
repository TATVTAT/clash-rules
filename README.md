# clash-rules

自用的 Mihomo / Clash 规则集与订阅模板。基于 [Loyalsoldier/clash-rules](https://github.com/Loyalsoldier/clash-rules) 的构建流程改了一版，额外拆出了 `ai.txt`（OpenAI、Claude、Gemini 等域名），去掉了容易误拦正常跳转链接的广告规则。

GitHub Actions 每天 `06:30`（UTC+8）自动同步上游数据，构建产物推送到 `release` 分支并刷新 jsDelivr 缓存。

## 路由模板

`release` 分支包含一份单节点白名单模板 `config.yaml`（仅保留一个 `PROXY` 组，启用 `fake-ip` 与 `sniffer`，国内直连、其余走代理）：

```text
https://raw.githubusercontent.com/TATVTAT/clash-rules/release/config.yaml
```

配合 3x-ui 使用时，在订阅设置的全局路由规则中填入上述地址，并勾选 `Use DNS from remote rules`。需要全部流量走代理时直接切客户端的 `Global` 模式。

## 规则集

文件均发布在 `release` 分支，按网络环境选择 Raw 或 jsDelivr：

```text
https://raw.githubusercontent.com/TATVTAT/clash-rules/release/<文件名>
https://cdn.jsdelivr.net/gh/TATVTAT/clash-rules@release/<文件名>
```

| 文件 | behavior | 说明 |
| :--- | :--- | :--- |
| `ai.txt` | `domain` | OpenAI / Claude / Gemini 等海外 AI 服务 |
| `direct.txt` | `domain` | 国内直连域名 |
| `proxy.txt` | `domain` | 常见海外代理域名 |
| `private.txt` | `domain` | 局域网及私有域名 |
| `apple.txt` | `domain` | Apple 大陆服务 |
| `icloud.txt` | `domain` | iCloud 服务 |
| `google.txt` | `domain` | Google 特定域名 |
| `gfw.txt` | `domain` | GFWList |
| `tld-not-cn.txt` | `domain` | 非 `.cn` 顶级域 |
| `cncidr.txt` | `ipcidr` | 中国大陆 IPv4 段 |
| `lancidr.txt` | `ipcidr` | 局域网保留 IP 段 |
| `telegramcidr.txt` | `ipcidr` | Telegram IP 段 |
| `applications.txt` | `classical` | BT 下载器及内网工具进程（直连） |

## 数据来源

- [Loyalsoldier/clash-rules](https://github.com/Loyalsoldier/clash-rules) / [v2ray-rules-dat](https://github.com/Loyalsoldier/v2ray-rules-dat) / [geoip](https://github.com/Loyalsoldier/geoip)
- [MetaCubeX/meta-rules-dat](https://github.com/MetaCubeX/meta-rules-dat)
- [felixonmars/dnsmasq-china-list](https://github.com/felixonmars/dnsmasq-china-list)
