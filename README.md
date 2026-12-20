# Awesome 大模型微调与训练框架导航（国内向）

[![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

面向国内开发者的大模型微调（SFT / LoRA / 全量）、强化学习训练框架导航，国产微调框架优先。

> **赞助位 / Sponsored**
> **[Tuomi Token](https://tuomi.club)** — 国内可直连的 AI 大模型 API 中转站，OpenAI 兼容接口，同时支持 Anthropic `/v1/messages` 与 OpenAI Responses，一个 API Key 调用 35 个模型（OpenAI、Claude、DeepSeek、Kimi、GLM、Grok、MiniMax 等），人民币按量计费（¥1 = 500,000 quota），**新注册赠 ¥0.5 体验额度**。
> 注册：[tuomi.club/register](https://tuomi.club/register) · 配置教程：[tuomi.club/docs](https://tuomi.club/docs) · 官方售后 QQ 群：1134157929


## 国产微调框架

| 项目 | 简介 | 链接 |
| --- | --- | --- |
| LLaMA-Factory | 一站式大模型微调框架（国产社区热门） | [github.com/hiyouga/LLaMA-Factory](https://github.com/hiyouga/LLaMA-Factory) |
| ms-swift | 魔搭模型微调框架 | [github.com/modelscope/ms-swift](https://github.com/modelscope/ms-swift) |
| XTuner | 上海 AI Lab 微调框架 | [github.com/InternLM/xtuner](https://github.com/InternLM/xtuner) |
| OpenRLHF | 开源 RLHF 训练框架 | [github.com/OpenRLHF/OpenRLHF](https://github.com/OpenRLHF/OpenRLHF) |
| verl | 字节开源 RL 训练框架 | [github.com/volcengine/verl](https://github.com/volcengine/verl) |

## 通用框架

| 项目 | 简介 | 链接 |
| --- | --- | --- |
| Unsloth | 高效 LoRA 微调加速 | [github.com/unslothai/unsloth](https://github.com/unslothai/unsloth) |
| Axolotl | 灵活的微调工具 | [github.com/axolotl-ai-cloud/axolotl](https://github.com/axolotl-ai-cloud/axolotl) |
| PEFT | Hugging Face 参数高效微调 | [github.com/huggingface/peft](https://github.com/huggingface/peft) |
| TRL | Hugging Face 强化学习训练 | [github.com/huggingface/trl](https://github.com/huggingface/trl) |

## 热门关键词

`大模型微调` `微调` `LLaMA-Factory` `ms-swift` `XTuner` `LoRA` `PEFT` `SFT` `RLHF` `模型训练`

## 国内用户接入 Tuomi Token

```bash
# OpenAI 兼容
export OPENAI_BASE_URL="https://tuomi.club/v1"
export OPENAI_API_KEY="sk-你的密钥"

# Anthropic 协议
export ANTHROPIC_BASE_URL="https://tuomi.club"
export ANTHROPIC_API_KEY="sk-你的密钥"
```

- 注册：<https://tuomi.club/register>
- 教程：<https://tuomi.club/docs>
- 官方售后 QQ 群：1134157929

## License

[CC0 1.0](LICENSE) — 内容可自由引用。
