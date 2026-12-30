# 👋 你好，我是 showkw

> 我希望 AI 说「修好了」时，能给我看一条修改前失败、修改后通过的测试。

---

[![showkw 的 Tokscale 累计用量、估算费用和排名](https://tokscale.ai/api/embed/showkw/svg)](https://tokscale.ai/u/showkw)

## 🧠 关于我

- 🦀 我在做 [**MimoBox**](https://github.com/showkw/mimobox)，让 AI Agent 在本地沙箱里运行代码，限制它能访问的文件和网络。
- 🛠️ 我用 **Codex** 和 **Claude Code** 写代码，也喜欢把复现问题、运行测试和检查改动这些步骤串起来。
- 🔍 我对 **Agent 如何排错** 很感兴趣。比如，面对上千行编译日志，模型需要看到哪几行才能定位问题？

---

## 🏗️ 技术栈

**AI Agent 与工具调用**

- **MCP** · 让智能体调用本地工具，执行命令、读写文件并获取运行结果。
- **LangChain / OpenAI Agents SDK** · 把代码执行接入智能体工作流。

**沙箱与运行时**

- **Rust / Python** · 用 Rust 构建运行时，通过 Python SDK 让智能体调用沙箱。
- **Linux / WebAssembly / microVM** · 研究不同隔离方式对启动速度和资源占用的影响。

**编程自动化**

- **测试与评估** · 在独立沙箱里运行不同的修复方案，用同一组测试比较结果。
- **性能与成本** · 关注沙箱启动耗时、工具调用次数和完成一次任务的 Token 用量。

[MimoBox 快速上手](https://github.com/showkw/mimobox/blob/master/docs/getting-started.md) · [MCP 接入指南](https://github.com/showkw/mimobox/blob/master/docs/mcp-server.md)
