# SSRULE

国外 AI 应用分流规则（Shadowrocket / Quantumult X），覆盖 ChatGPT / OpenAI、Claude / Anthropic、Gemini / Google AI、Muse / Meta AI。

## 文件

| 文件 | 说明 |
|---|---|
| `shadowrocket/ai.list` | Shadowrocket 精简版（152 条，推荐） |
| `shadowrocket/ai-full.list` | Shadowrocket 完整版（186 条，含共享第三方域名） |
| `quantumult-x/ai.list` | Quantumult X 精简版（策略名 `AI`，改成自己的策略组名） |
| `quantumult-x/ai-full.list` | Quantumult X 完整版 |

精简版剔除了共享第三方基础设施规则（如整个 Vultr ASN、apis.google.com、storage.googleapis.com、stripe.com、auth0.com、sentry.io、intercom.io 等整后缀），避免无关站点被拉进 AI 策略组；代价是 ChatGPT 语音 LiveKit、验证码、Stripe 支付页等共享域名走原有国外规则。若 AI 节点是唯一国外出口，用完整版。

规则须放在 GEOIP / DIRECT 兜底规则之前。

## 使用

Shadowrocket `[Rule]` 远程引用：

```
RULE-SET,https://raw.githubusercontent.com/ZheYang/SSRULE/main/shadowrocket/ai.list,AI
```

Quantumult X `[filter_remote]` 远程引用：

```
https://raw.githubusercontent.com/ZheYang/SSRULE/main/quantumult-x/ai.list, tag=AI, force-policy=AI, update-interval=86400, opt-parser=false, enabled=true
```

## 来源

- [VPSDance/ai-proxy-rules](https://github.com/VPSDance/ai-proxy-rules)：AI 服务分流规则集，每日自动更新。取其 `openai`、`anthropic`、`google-ai`、`meta-ai` 四个服务的 Shadowrocket / Quantumult X 规则为主体。
- [blackmatrix7/ios_rule_script](https://github.com/blackmatrix7/ios_rule_script)：老牌 iOS 规则库。取其 Shadowrocket 的 OpenAI / Claude / Gemini 规则补漏（该库规则更新停留在 2025-06 前后，仅作补充）。

本仓库规则为上述来源的提取、合并与再加工，版权归原作者，遵循各自仓库许可。

## 处理与变更

- 2026-12-25 初版：两源合并去重共 186 条（ChatGPT 66、Claude 42、Gemini 65、Muse/Meta 13），去掉 iOS 无用的 PROCESS-NAME 规则；Quantumult X 版由 Shadowrocket 版转换（DOMAIN→host、DOMAIN-SUFFIX→host-suffix、DOMAIN-KEYWORD→host-keyword、IP-CIDR→ip-cidr、IP-CIDR6→ip6-cidr，IP-ASN 圈 X 不支持已注释）。
- 2026-12-25 精简版：复查发现 34 条共享第三方基础设施规则会误伤无关站点，剔除后保留 152 条（ChatGPT 42、Claude 36、Gemini 62、Muse/Meta 12），作为默认推荐的 `ai.list`；完整版保留为 `ai-full.list`。
- 后续每 7 天自动搜寻上游规则更新，验证（来源可信、规则语法、误伤范围）后再合并更新，并在本节记录变更。
