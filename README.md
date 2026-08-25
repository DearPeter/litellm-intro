# 🚅 LiteLLM 开源 AI Gateway 介绍页

深入了解 **LiteLLM** 的单页 HTML 介绍网站 —— 统一调用 100+ 大模型的 AI 网关（AI Gateway）。

🌐 **在线预览：** <https://dearpeter.github.io/litellm-intro/>（GitHub Pages）

## 关于 LiteLLM

LiteLLM 是 [BerriAI](https://github.com/BerriAI) 开源维护的项目（Y Combinator W23），一个拥有 Rust 核心 + Python SDK 的 AI 网关：

- 🎯 **统一接口**：用 OpenAI 格式调用 100+ LLM 提供商（OpenAI、Anthropic、Gemini、Bedrock、Azure 等）
- 🗝️ **虚拟密钥**：为团队/项目/用户签发受限 Key
- 💰 **成本追踪**：多租户预算与用量管理
- ⚖️ **负载均衡**：重试、故障转移、按权重路由
- 🛡️ **Guardrails**：内容安全、PII 脱敏
- 📈 **Admin UI**：内置管理面板
- 🚀 **高性能**：Rust 内核，P95 延迟 8ms @ 1k RPS

## 页面内容

| 区块 | 说明 |
| --- | --- |
| Hero | 项目简介 + 实时数据统计（Stars / Forks / 版本） |
| 什么是 LiteLLM | 定位、痛点与价值 |
| 两种使用方式 | Python SDK vs AI Gateway 对比 |
| 快速开始 | 可切换 Tab 的 4 段代码示例（SDK / 代理 / 客户端 / 部署） |
| 核心功能 | 12 张功能卡片 |
| 提供商 | 28 家主流提供商标签（云 + 本地推理） |
| 性能与部署 | 基准数据 + 6 种部署方式 |
| 采用者 / 许可 / 时间线 / 参考链接 | 全面索引 |

## 本地运行

```bash
# 任意静态服务器即可
python3 -m http.server 8000
# 打开 http://127.0.0.1:8000
```

## 技术说明

- 单文件 `index.html`，零外部依赖（无 CDN），离线可用
- 深色科技风格、响应式布局（移动端适配）
- 滚动渐入动画 + 数字滚动统计
- 手写轻量代码高亮，无需构建工具

## 数据来源

- [GitHub BerriAI/litellm](https://github.com/BerriAI/litellm)
- [官方文档 docs.litellm.ai](https://docs.litellm.ai)
- [PyPI litellm](https://pypi.org/project/litellm/)

数据截至 2026-08-25（Stars 57.2k、Forks 10.8k、v1.98.0）。

---

*仅供学习研究，请以官方文档为准。*