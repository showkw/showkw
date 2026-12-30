# 👋 你好，我是 showkw

> 我研究大语言模型的架构、记忆与推理效率，探索类脑语言模型，也关注 Agent Harness 和沙盒。

---

[![showkw 的 Tokscale 累计用量、估算费用和排名](https://tokscale.ai/api/embed/showkw/svg)](https://tokscale.ai/u/showkw)

## 🧠 关于我

- 🧬 **大模型架构** · 我在探索类脑网络，研究模型如何同时保留眼前的上下文和更早的记忆。
- 🔍 **学习与记忆** · 我喜欢用小实验检验模型。比如，只改掉几轮前的目的地，模型会重新规划路线吗？
- ⚡ **训练与推理** · 在相同的算力和数据预算下，哪种架构学得更好？生成同样长度的回答，又要用多少时间和内存？
- 🛠️ **Harness 效率** · 固定模型和任务，调整上下文和工具调用策略，比较任务完成率、Token 消耗和耗时。

---

## 🏗️ 技术栈

**语言模型与实验**

- 用小规模原型验证新架构，研究稀疏计算、循环网络和多时间尺度记忆。
- 做中英文预训练和多轮对话评估，对照验证集损失、困惑度与模型实际生成的答案。

**本地 AI 与语音**

- 在 Apple Silicon 上用 **MLX** 和 **Breeze TTS 2** 做过离线中文语音合成实验。
- 对实时语音交互感兴趣，尤其是如何让助手在被打断时停下来，听懂用户补充的内容。

**智能体与系统工程**

- 用 **Codex、Claude Code** 做编程实验，通过 **MCP** 让智能体调用工具、执行代码并检查结果。
- 用 **Rust、Python** 开发本地工具，研究如何用 **Linux、WebAssembly、microVM** 隔离代码执行，限制文件和网络访问。

---

## 🧰 公开项目

[**MimoBox**](https://github.com/showkw/mimobox) · 为 AI Agent 构建的本地沙箱，让模型生成的代码在受限环境中运行。支持 [Python SDK](https://github.com/showkw/mimobox/blob/master/docs/python-sdk.md) 和 [MCP](https://github.com/showkw/mimobox/blob/master/docs/mcp-server.md)。
