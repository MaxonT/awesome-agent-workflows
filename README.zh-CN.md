<div align="center">

<img src="banner.svg" width="100%" alt="精选 Agent 工作流"/>

# 精选 Agent 工作流

<p><i>GitHub 上知名的 Agent / Harness / 工作流项目，按 Stars 排名</i></p>

[![Awesome](https://awesome.re/badge-flat2.svg)](https://awesome.re) [![GitHub stars](https://img.shields.io/badge/%E2%AD%90%20stars-repo-black?style=for-the-badge)](https://github.com/MaxonT/awesome-agent-workflows/stargazers) [![License](https://img.shields.io/badge/license-CC0-0a7bbb?style=for-the-badge)](https://github.com/MaxonT/awesome-agent-workflows/blob/main/LICENSE)

![条目](https://img.shields.io/badge/%E6%9D%A1%E7%9B%AE-48-blueviolet?style=for-the-badge) ![总 Stars](https://img.shields.io/badge/%E6%80%BB%20Stars-3.3M-gold?style=for-the-badge) ![更新于](https://img.shields.io/badge/%E6%9B%B4%E6%96%B0%E4%BA%8E-2026--11--23-brightgreen?style=for-the-badge)

[English](README.md) · **简体中文**


<a href="assets/demo/demo.zh.mp4"><img src="assets/demo/cover.zh.png" width="100%" alt="演示视频封面"/></a>

<sub>▶ 点击图片观看演示视频</sub>


<img src="assets/how-it-works.zh.gif" width="100%" alt="工作原理：抓取 → 判定 → 按 Stars 排名 → 渲染双语榜单 → 自动刷新"/>

<a href="assets/how-it-works.zh.html">▶ 看可交互版（播放/暂停·进度条·上一步/下一步）</a>

</div>

---

## 目录

- [🏆 精选 Top](#top-picks)
- [Coding Agents & Harnesses](#sec-1) · 12
- [Agent Frameworks](#sec-2) · 12
- [Workflow Platforms](#sec-3) · 12
- [Patterns & Guides](#sec-4) · 12
- [📖 关于本列表](#about)

<a id="top-picks"></a>

## 🏆 精选 Top

| # | 项目 | ⭐ Stars | 语言 | 更新 | 简介 |
|:-:|:--|--:|:-:|:-:|:--|
| 1 | [**morluto/rea**](https://github.com/morluto/rea) | 474.7k | TypeScript | 2026-11-23 | Reverse engineer anything with agents, from app behavior down to native binaries. |
| 2 | [**affaan-m/ECC**](https://github.com/affaan-m/ECC) | 309.2k | JavaScript | 2026-11-23 | The agent harness performance optimization system. Skills, instincts, memory, security, and research-first de… |
| 3 | [**deepseek-ai/deepseek-harness**](https://github.com/deepseek-ai/deepseek-harness) | 285.8k | TypeScript | 2026-11-22 | DeepSeek Harness: Everything is a Plugin. |
| 4 | [**NousResearch/hermes-agent**](https://github.com/NousResearch/hermes-agent) | 265.5k | Python | 2026-11-23 | The agent that grows with you |
| 5 | [**langgenius/dify**](https://github.com/langgenius/dify) | 161.7k | Python | 2026-11-23 | Build Agentic workflows, RAG pipelines, with rich AI model and tool support on one collaborative workspace. D… |

<a id="sec-1"></a>

## Coding Agents & Harnesses

| # | 项目 | ⭐ Stars | 语言 | 更新 | 简介 |
|:-:|:--|--:|:-:|:-:|:--|
| 1 | [**morluto/rea**](https://github.com/morluto/rea) | 474.7k | TypeScript | 2026-11-23 | Reverse engineer anything with agents, from app behavior down to native binaries. |
| 2 | [**affaan-m/ECC**](https://github.com/affaan-m/ECC) | 309.2k | JavaScript | 2026-11-23 | The agent harness performance optimization system. Skills, instincts, memory, security, and research-first de… |
| 3 | [**NousResearch/hermes-agent**](https://github.com/NousResearch/hermes-agent) | 265.5k | Python | 2026-11-23 | The agent that grows with you |
| 4 | [**stablyai/orca**](https://github.com/stablyai/orca) | 133.6k | TypeScript | 2026-11-23 | Orca lets you run a fleet of bots with your own subscription (e.g. Claude Code, Grok, Agy, Codex). Available… |
| 5 | [**thedotmack/claude-mem**](https://github.com/thedotmack/claude-mem) | 119.2k | TypeScript | 2026-11-23 | Persistent Context Across Sessions for Every Agent – Captures everything your agent does during sessions, com… |
| 6 | [**paperclipai/paperclip**](https://github.com/paperclipai/paperclip) | 116.1k | TypeScript | 2026-11-23 | The open-source app everyone uses to manage agents at work |
| 7 | [**ruvnet/ruflo**](https://github.com/ruvnet/ruflo) | 82.3k | TypeScript | 2026-11-23 | 🌊 The original agent harness. Deploy intelligent multi-player swarms, coordinate autonomous workflows, and bu… |
| 8 | [**shareAI-lab/learn-claude-code**](https://github.com/shareAI-lab/learn-claude-code) | 80.8k | Python | 2026-11-15 | Bash is all you need - A nano claude code–like 「agent harness」, built from 0 to 1 |
| 9 | [**openinterpreter/openinterpreter**](https://github.com/openinterpreter/openinterpreter) | 68.9k | Rust | 2026-11-23 | A coding agent for open models like Kimi K3.1 and GLM 5.3 |
| 10 | [**bojieli/ai-agent-book**](https://github.com/bojieli/ai-agent-book) | 59.4k | Python | 2026-11-23 | 《深入理解 AI Agent：设计原理与工程实践》（李博杰 著）开源主仓库：全书正文、编译版 PDF 与按章配套代码 |

<details>
<summary>展开其余 2 项</summary>

| # | 项目 | ⭐ Stars | 语言 | 更新 | 简介 |
|:-:|:--|--:|:-:|:-:|:--|
| 11 | [**codewhale-hq/Codewhale**](https://github.com/codewhale-hq/Codewhale) | 41.2k | Rust | 2026-11-23 | An open-source coding agent for your terminal, written in Rust. It works with any model, can split one task a… |
| 12 | [**QwenLM/qwen-code**](https://github.com/QwenLM/qwen-code) | 30.9k | TypeScript | 2026-11-23 | An open-source AI coding agent that lives in your terminal. |

</details>

<a id="sec-2"></a>

## Agent Frameworks

| # | 项目 | ⭐ Stars | 语言 | 更新 | 简介 |
|:-:|:--|--:|:-:|:-:|:--|
| 1 | [**deepseek-ai/deepseek-harness**](https://github.com/deepseek-ai/deepseek-harness) | 285.8k | TypeScript | 2026-11-22 | DeepSeek Harness: Everything is a Plugin. |
| 2 | [**langchain-ai/langchain**](https://github.com/langchain-ai/langchain) | 150.0k | Python | 2026-11-23 | The agent engineering platform. |
| 3 | [**browser-use/browser-use**](https://github.com/browser-use/browser-use) | 121.8k | Python | 2026-11-22 | Open-source Python library for AI browser agents, plus Browser Use Cloud: stealth browsers and a hosted agent… |
| 4 | [**google-gemini/gemini-cli**](https://github.com/google-gemini/gemini-cli) | 109.0k | TypeScript | 2026-11-23 | An open-source AI agent that brings the power of Gemini directly into your terminal. |
| 5 | [**bytedance/deer-flow**](https://github.com/bytedance/deer-flow) | 85.6k | Python | 2026-11-23 | An open-source long-horizon SuperAgent harness that researches, codes, and creates. With the help of sandboxe… |
| 6 | [**microsoft/ai-agents-for-beginners**](https://github.com/microsoft/ai-agents-for-beginners) | 80.8k | Jupyter Notebook | 2026-11-17 | 18 Lessons to Get Started Building AI Agents |
| 7 | [**FoundationAgents/MetaGPT**](https://github.com/FoundationAgents/MetaGPT) | 71.4k | Python | 2026-01-21 | 🌟 The Multi-Agent Framework: First AI Software Company, Towards Natural Language Programming |
| 8 | [**code-yeongyu/oh-my-openagent**](https://github.com/code-yeongyu/oh-my-openagent) | 71.1k | TypeScript | 2026-11-23 | OmO: Just type "mass ulw" keyword with your prompt. Now you are the master of graph engineering. |
| 9 | [**HKUDS/nanobot**](https://github.com/HKUDS/nanobot) | 50.3k | Python | 2026-11-23 | Your lightweight open-source personal agent. |
| 10 | [**zhayujie/CowAgent**](https://github.com/zhayujie/CowAgent) | 48.0k | Python | 2026-11-23 | Open-source personal AI assistant & Agent Harness. Plans tasks, runs tools and skills, self-evolves with memo… |

<details>
<summary>展开其余 2 项</summary>

| # | 项目 | ⭐ Stars | 语言 | 更新 | 简介 |
|:-:|:--|--:|:-:|:-:|:--|
| 11 | [**wshobson/agents**](https://github.com/wshobson/agents) | 42.8k | Python | 2026-11-23 | Plugins, agents, skills, and commands for Claude Code, Codex CLI, Cursor, OpenCode, Antigravity CLI, GitHub C… |
| 12 | [**HKUDS/Vibe-Trading**](https://github.com/HKUDS/Vibe-Trading) | 38.7k | Python | 2026-11-22 | "Vibe-Trading: Your Personal Trading Agent" |

</details>

<a id="sec-3"></a>

## Workflow Platforms

| # | 项目 | ⭐ Stars | 语言 | 更新 | 简介 |
|:-:|:--|--:|:-:|:-:|:--|
| 1 | [**langgenius/dify**](https://github.com/langgenius/dify) | 161.7k | Python | 2026-11-23 | Build Agentic workflows, RAG pipelines, with rich AI model and tool support on one collaborative workspace. D… |
| 2 | [**shanraisshan/claude-code-best-practice**](https://github.com/shanraisshan/claude-code-best-practice) | 69.3k | HTML | 2026-11-23 | from vibe coding to agentic engineering - practice makes claude perfect |
| 3 | [**simstudioai/sim**](https://github.com/simstudioai/sim) | 30.2k | TypeScript | 2026-11-23 | Sim is the collaborative workspace to build, deploy, and monitor AI agents and workflows. Used by 100,000+ bu… |
| 4 | [**cft0808/edict**](https://github.com/cft0808/edict) | 17.1k | Python | 2026-09-28 | 🏛️ 三省六部制 · OpenClaw Multi-Agent Orchestration System — 9 specialized AI agents with real-time dashboard, mode… |
| 5 | [**The-Pocket/PocketFlow**](https://github.com/The-Pocket/PocketFlow) | 11.3k | Python | 2026-07-26 | Pocket Flow: 100-line LLM framework. Let Agents build Agents! |
| 6 | [**ykdojo/claude-code-tips**](https://github.com/ykdojo/claude-code-tips) | 10.4k | HTML | 2026-09-25 | 45+ tips for getting the most out of Claude Code, from basics to advanced - includes a custom status line scr… |
| 7 | [**iflytek/astron-agent**](https://github.com/iflytek/astron-agent) | 8.9k | Java | 2026-11-23 | Enterprise-grade, commercial-friendly agentic workflow platform for building next-generation SuperAgents. |
| 8 | [**JetBrains/thinkrail**](https://github.com/JetBrains/thinkrail) | 8.4k | TypeScript | 2026-11-23 | ThinkRail is the agentic IDE that gets better every time you use it |
| 9 | [**kyegomez/swarms**](https://github.com/kyegomez/swarms) | 7.4k | Python | 2026-11-22 | The Enterprise-Grade Multi-Agent Orchestration Framework. Website: https://swarms.ai |
| 10 | [**ModelEngine-Group/nexent**](https://github.com/ModelEngine-Group/nexent) | 6.2k | Python | 2026-11-23 | Nexent is a zero-code platform for auto-generating production-grade AI agents using Harness Engineering princ… |

<details>
<summary>展开其余 2 项</summary>

| # | 项目 | ⭐ Stars | 语言 | 更新 | 简介 |
|:-:|:--|--:|:-:|:-:|:--|
| 11 | [**Tencent/LoopForge**](https://github.com/Tencent/LoopForge) | 5.8k | Go | 2026-11-23 | Self-hosted workflows for coding-agent delivery. Orchestrate CodeBuddy, Codex and Claude Code with scripts an… |
| 12 | [**AhmadHassan-BTed/AutoSwarm-Shadow-Adapter**](https://github.com/AhmadHassan-BTed/AutoSwarm-Shadow-Adapter) | 5.2k | Python | 2026-11-09 | Zero-modification Human-in-the-Loop adapter for OpenOPC's agentic DAG runtime. |

</details>

<a id="sec-4"></a>

## Patterns & Guides

| # | 项目 | ⭐ Stars | 语言 | 更新 | 简介 |
|:-:|:--|--:|:-:|:-:|:--|
| 1 | [**cobusgreyling/loop-engineering**](https://github.com/cobusgreyling/loop-engineering) | 11.8k | TypeScript | 2026-11-23 | Practical patterns, starters & CLI tools for loop engineering with AI coding agents. Design systems that prom… |
| 2 | [**xindoo/agentic-design-patterns**](https://github.com/xindoo/agentic-design-patterns) | 8.6k | HTML | 2026-08-30 | 谷歌新书Agent设计模式(agentic design patterns)最佳中文版，持续优化。附：在线阅读、pdf和epub电子书下载。 |
| 3 | [**panaversity/learn-agentic-ai**](https://github.com/panaversity/learn-agentic-ai) | 4.4k | Jupyter Notebook | 2025-10-26 | Learn Agentic AI using Dapr Agentic Cloud Ascent (DACA) Design Pattern and Agent-Native Cloud Technologies: O… |
| 4 | [**evoiz/Agentic-Design-Patterns**](https://github.com/evoiz/Agentic-Design-Patterns) | 4.2k | Jupyter Notebook | 2026-07-24 | — |
| 5 | [**Mathews-Tom/Agentic-Design-Patterns**](https://github.com/Mathews-Tom/Agentic-Design-Patterns) | 1.9k | — | 2025-09-05 | Agentic Design Patterns |
| 6 | [**6551Team/claude-code-design-guide**](https://github.com/6551Team/claude-code-design-guide) | 881 | JavaScript | 2026-04-15 | From Early Internet Design Patterns to AI Agent Implementation — A Deep Dive into Claude Code for Developers |
| 7 | [**microsoft/agenticai-design-patterns**](https://github.com/microsoft/agenticai-design-patterns) | 697 | Python | 2026-11-05 | — |
| 8 | [**fjb040911/ai-rules**](https://github.com/fjb040911/ai-rules) | 423 | JavaScript | 2026-10-10 | ai-rules is a governance framework designed to solve "Architectural Decay" in AI-driven development. It force… |
| 9 | [**fzy2012/rhzl-Agentic-Design-Patterns-cn**](https://github.com/fzy2012/rhzl-Agentic-Design-Patterns-cn) | 395 | Python | 2026-06-20 | 智能体设计模式 |
| 10 | [**huangjia2019/agent-design-patterns**](https://github.com/huangjia2019/agent-design-patterns) | 353 | HTML | 2026-11-18 | A 7×6 framework for agent architecture. 28 patterns, each placed at a coordinate, runnable Python code with v… |

<details>
<summary>展开其余 2 项</summary>

| # | 项目 | ⭐ Stars | 语言 | 更新 | 简介 |
|:-:|:--|--:|:-:|:-:|:--|
| 11 | [**likaku/Mck-ppt-design-skill**](https://github.com/likaku/Mck-ppt-design-skill) | 351 | Python | 2026-11-03 | Consulting firm-style PowerPoint design system for AI agents. 70 layout patterns, flat design, python-pptx. 麦… |
| 12 | [**ningg/Agentic-Design-Patterns-CN**](https://github.com/ningg/Agentic-Design-Patterns-CN) | 332 | Python | 2026-08-17 | 《Agentic Design Patterns 智能体设计模式》 最佳中文版 pdf，中英文版本，持续优化，包含原文 + 中文批注，A Hands-On Guide to Building Intelligent S… |

</details>

<a id="about"></a>

## 📖 关于本列表

本列表从 GitHub 自动采集，经过去重、链接检查，按 Stars 排名（Stars 相同时按最近更新排序），并定时自动刷新，数据始终保持最新。

---

<div align="center">

<sub>自动生成 · 定时刷新 · 按 GitHub Stars 排名 · 2026-11-23</sub>

</div>
