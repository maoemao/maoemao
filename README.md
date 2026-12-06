<div align="center">

# Hi 👋 我是 Tony（猫哥）

**前端背景（App / Web）· 以思路与架构驱动 AI 落地全栈与 Agent 应用**

[![Blog](https://img.shields.io/badge/个人博客-blog.tonyzou.biz-0f766e?style=flat-square&logo=googlechrome&logoColor=white)](https://blog.tonyzou.biz/)
[![AI Notes](https://img.shields.io/badge/AI%20学习站-tonyzou.biz-2563eb?style=flat-square&logo=bookstack&logoColor=white)](https://tonyzou.biz/)
[![Email](https://img.shields.io/badge/Email-tonyzou2027%40qq.com-ea4335?style=flat-square&logo=gmail&logoColor=white)](mailto:tonyzou2027@qq.com)

> *"AI 时代，判断力比代码量更值钱。做 AI 的协作者，而不是被替代者。"*

</div>

---

## 🚀 关于我

- 🧠 **思路与架构驱动开发**：前端（App / Web）出身，现在把具体编码交给 AI，自己专注产品想法、系统架构、技术取舍与质量验收，独立交付完整项目；
- 🧪 **偏爱极简、白盒、低配可跑的务实工程**：在 8G Mac 上搭本地+云端 RAG 对比实验室，在 1GB VPS 上跑全栈博客与 Agentic RAG 助手；
- 📝 **用真实日志和踩坑复盘沉淀认知**：把每一次召回调优、幻觉排查与架构演进都记录在 [个人博客](https://blog.tonyzou.biz/)。

---

## 📸 项目实拍预览

| MyNote · 双引擎 Hybrid RAG 白盒对比实验室 | 个人全栈博客 · Agentic RAG 与专栏矩阵 |
| :---: | :---: |
| <a href="https://github.com/maoemao/my_note"><img src="./assets/mynote-rag-compare.png" alt="MyNote 双引擎 RAG 对比" /></a> | <a href="https://blog.tonyzou.biz/"><img src="./assets/blog-home.png" alt="Tony's Blog 首页" /></a> |

| Chat Agent Lab · ReAct 工具调用与执行轨迹 | GitHub Sort Out · AI 仓库智能整理与检索 |
| :---: | :---: |
| <a href="https://github.com/maoemao/chat_agent_learning"><img src="./assets/chat-agent-learning.png" alt="Chat Agent Learning" /></a> | <a href="https://github.com/maoemao/github_sort_out"><img src="./assets/github-sort-out.png" alt="GitHub Sort Out" /></a> |

<p align="center">
  <a href="https://fun.tonyzou.biz/"><img src="./assets/grab-popcorn.png" width="76%" alt="吃瓜整活局 AI 省流与神吐槽" /></a>
  <br />
  <sub><b>Grab Popcorn（吃瓜整活局）</b> · Next.js + Gemini 三模型池自动抓取与 AI 三句话省流</sub>
</p>

---: | :---: |
| <a href="https://github.com/maoemao/my_note"><img src="./assets/mynote-rag-compare.png" alt="MyNote 双引擎 RAG 对比" /></a> | <a href="https://blog.tonyzou.biz/"><img src="./assets/blog-home.png" alt="Tony's Blog 首页" /></a> |

---

## 🤖 近期 AI / RAG / Agent 实战项目

| 项目 | 定位与核心架构 | 在线 / 仓库 |
| :--- | :--- | :--- |
| **MyNote · 双引擎 RAG 笔记实验室** | **Pipeline RAG** 白盒对比实验台：8G Mac 本地 Ollama（`qwen3.5:4b` + `bge-m3`）与云端 Gemini 同屏对比，SQLite FTS5 + L2 向量融合、切块合并、动态同文限流、6 步白盒 Trace、长文无损入库与 JSONL 复盘日志 | [maoemao/my_note](https://github.com/maoemao/my_note) |
| **个人全栈博客 & AI 助手** | **Agentic RAG** 生产实践（1GB VPS 零重型依赖）：ReAct 智能体闭环（SQLite 持久记忆 + `search_blog_articles` / `read_article` 工具调用 + Harness 链接防编造护栏 + Gemini 三模型容灾池 + 全站 SSO） | [maoemao/blog_backend](https://github.com/maoemao/blog_backend) · [在线访问](https://blog.tonyzou.biz/) |
| **Chat Agent & 学习实验室** | 从 0 拆解 Agent 运行时（Memory / Graph / Tools / Harness / Eval），分层设计并接入 Telegram，配套大白话实战手册 | [maoemao/chat_agent](https://github.com/maoemao/chat_agent) · [chat_agent_learning](https://github.com/maoemao/chat_agent_learning) |
| **GitHub Sort Out** | 面向个人开源收藏库的 AI 自动分析、智能归类与语义检索工具 | [maoemao/github_sort_out](https://github.com/maoemao/github_sort_out) |
| **Grab Popcorn** | Next.js + Gemini 三模型池构建的自动化热榜抓取与 AI 摘要站 | [maoemao/grab_popcorn](https://github.com/maoemao/grab_popcorn) · [在线访问](https://fun.tonyzou.biz/) |
| **LLM Gateway** | 探索多厂商大模型统一协议、路由转发与网关层的实现原理 | [maoemao/llm_gateway](https://github.com/maoemao/llm_gateway) |
| **AI 工程学习体系** | 个人 AI 工程化学习路线、工作流沉淀与 50 课实战配套代码 | [AI-learning-kit](https://github.com/maoemao/AI-learning-kit) · [my-ai-journey](https://github.com/maoemao/my-ai-journey) · [ai_work_flow](https://github.com/maoemao/ai_work_flow) |

---

## 🛠️ 技术关注点

- **AI 工程**：Pipeline RAG / Agentic RAG · Hybrid Search（Vector + SQLite FTS5 + RRF）· Ollama（本地量化模型）· Gemini API · MCP · Prompt Guardrails & Eval
- **前端 & 移动端**：TypeScript / JavaScript · React / Next.js / Vue / Tailwind CSS · Flutter / Swift / Objective-C
- **后端 & 运维**：Python（FastAPI / Flask）· Node.js · SQLite / PostgreSQL · Docker / Nginx / systemd / Cloudflare

---

<details>
<summary>📦 更多全栈练手与历史仓库（点击展开）</summary>

- [maoemao/my_portal](https://github.com/maoemao/my_portal) — 应用统一入口与单点登录（Next.js + 微前端架构）
- [maoemao/bmp_backend](https://github.com/maoemao/bmp_backend) — 审批流后台系统实践
- [maoemao/hr_sys](https://github.com/maoemao/hr_sys) — 基于 Next.js + Ant Design 的全栈 HR 练习项目
- [maoemao/full_stack_plan](https://github.com/maoemao/full_stack_plan) — 个人全栈学习路线记录

</details>

---

## 📫 联系与交流

- **个人博客**：[https://blog.tonyzou.biz](https://blog.tonyzou.biz/)
- **AI 学习笔记**：[https://tonyzou.biz](https://tonyzou.biz/)
- **Email**：`tonyzou2027@qq.com`
