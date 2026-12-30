# 👋 Hi, I'm showkw

> I study how language models learn and remember. I also build tools that let AI agents run code in isolation.

---

[![showkw's all-time token usage, estimated cost, and rank on Tokscale](https://tokscale.ai/api/embed/showkw/svg)](https://tokscale.ai/u/showkw)
[![Tokscale Stats](https://tokscale.ai/api/embed/showkw/svg?template=graph&tokens=compact&cost=compact)](https://tokscale.ai/u/showkw)

## 🧠 About Me

- 🧬 **LLM architecture** · I explore brain-inspired networks that combine short-term context with longer-term memory.
- 🔍 **Learning and memory** · I like small experiments. If I change only the destination mentioned a few turns earlier, will the model revise its route?
- ⚡ **Training and inference** · Which architecture learns more given the same data and compute? How much time and memory does each need to generate the same number of tokens?
- 🛠️ **Agent harnesses** · I vary how an agent manages context and calls tools while keeping the model and task fixed. I track success rates, token usage, and elapsed time.

---

## 🏗️ Tech Stack

**Language Models & Experiments**

- I build small prototypes to test sparse computation, recurrent networks, and memory across different timescales.
- I pretrain models on Chinese and English text, then compare validation loss and perplexity with the answers models give in multi-turn conversations.

**Local AI & Speech**

- I've used **MLX** and **Breeze TTS 2** on Apple Silicon to synthesize Chinese speech offline.
- I'm exploring how voice assistants can stop speaking when interrupted, listen to a correction, and respond in real time.

**Agents & Systems Engineering**

- I experiment with **Codex** and **Claude Code**, using **MCP** to give agents tools to run code and check the results.
- I build local tools in **Rust** and **Python** and explore how **Linux**, **WebAssembly**, and **microVMs** can isolate code and restrict file and network access.

---

## 🧰 Featured Project

[**MimoBox**](https://github.com/showkw/mimobox) is a local sandbox for AI agents. It runs model-generated code with restricted permissions and integrates with agents through a [Python SDK](https://github.com/showkw/mimobox/blob/master/docs/python-sdk.md) or an [MCP server](https://github.com/showkw/mimobox/blob/master/docs/mcp-server.md).
