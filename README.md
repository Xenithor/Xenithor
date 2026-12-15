<!--
可直接发布为 Xenithor/Xenithor 仓库的 README.md
不含真实姓名 / 学校 / 邮箱 / Gitee，只保留 GitHub 身份与仓库事实。
数据来自各仓库 README 的实测表，可逐个核对。
-->

<div align="center">

### Xenithor

**AI Agent 工程**：工具调用 · 评测门禁 · 全链路观测　|　也在补 **C++ / Linux**

<img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&size=15&duration=3200&pause=900&color=57606A&center=true&vCenter=true&width=600&lines=Building+agents+that+survive+production;Hand-writing+the+loop+before+trusting+the+framework;Eval+gate+before+every+release" alt="Typing SVG" />

[![Repos](https://img.shields.io/badge/-12%20repos-0969DA?style=flat-square&logo=github&logoColor=white)](https://github.com/Xenithor?tab=repositories)
[![Open to](https://img.shields.io/badge/-open%20to%20internship-0969DA?style=flat-square)](https://github.com/Xenithor)

</div>

---

## 我在做什么

把 Agent 从「demo 能跑」推到「能上线」：工具调用失败可自愈、发布前有评测门禁、线上有 trace 能回放、高风险动作要人确认、出问题能一键回滚。

下面的仓库是这条链路上的几段，不是收藏夹——每个都带可复现的验收脚本或评测集。

## 精选项目

### agent-tool-runtime · 带工具调用的业务助手后端

<sub>`Python` · `Pydantic` · `Redis` · `PostgreSQL` · `Langfuse`</sub>

模型通过 function calling 调真实业务接口（订单 / 库存 / 天气 / 退款），多轮循环、失败自愈、熔断主备；幂等键防重复执行，全过程落库可追溯、可回放。

`成功率 100%（100/100）` `平均 1.01 轮` `超时率 0.00%（129 次）` `缺参自愈 95%（19/20）`

### agent-ops-platform · 能上线的 LangGraph Agent 服务

<sub>`LangGraph` · `PostgreSQL` · `Redis` · `Docker Compose`</sub>

评测门禁、trace 回放、高风险动作人工审批（`interrupt()` + 审批 CLI + `approvals` 审计表）、失败兜底、按 `session_id` 哈希灰度分流 v1/v2 并支持一键回滚。

`50 条三级难度评测集` `4 个工具` `天气 20s / 其余 12s 超时` `重复调用拦截`

### multi-agent-code-review · 多智能体代码审查

<sub>`Python` · `FastAPI` · `deepseek` · `LLM-as-judge`</sub>

reviewer → verifier → summarizer 三个 Agent 分工审查单个 Python 文件，只读工具（`read_file` / `run_linter` / `run_typecheck` / `grep`），verifier 全部否决时打回重审；带离线评测集、检索层评测和事件级回放。

`3 个 Agent` `最多 2 轮重审` `4 个只读工具` `带证据的结构化 issues`

### agent-debug-console · 零依赖 Agent 调试台

<sub>`Python 标准库` · `SQLite` · `单文件`</sub>

给 Agent 项目加一个本地控制台：时间线、每步耗时瀑布、错误定位，事件可回放可导出；接入只需三处埋点，不绑框架（LangGraph / LangChain / 手写循环都能接），不依赖 Flask / FastAPI / Node。

`零第三方依赖` `3 处埋点` `期望工具链自动判 PASS/FAIL`

## 其他仓库

| 仓库 | 是什么 |
|:--|:--|
| **ReAct-Agent-3-Ways** | 同一套工具的手写循环 / LangGraph / Dify 三版对照，看框架到底替你做了什么 |
| **prompt-ab-platform** | 提示词版本化：登记 → diff → 评测 → 发布 → 回滚 → 验收，sha256 指纹贯穿全链路 |
| **llm-context-trim** | 分层上下文裁剪 + 三表成本账本，双口径对账、偏差 >2% 告警 |
| **SSE_rag_chatbot** | SSE 流式对话 + 自研 RAG（embedding + 纯 Python 余弦，无向量库） |
| **Linux_code** | Linux 系统学习笔记：pipe 机制到内核层（环形缓冲区 / 等待队列 / 阻塞唤醒） |
| **CPP-basic** | C++ 语法练习 |

## 技术栈

| | |
|:--|:--|
| **语言** | Python · C++ · SQL |
| **后端** | FastAPI · asyncio · Pydantic v2 · SSE · PostgreSQL · Redis · SQLite |
| **AI 工程** | Function Calling · RAG · 上下文裁剪 · Prompt A/B · LLM-as-judge · 调用链追踪 · Token 成本核算 |
| **基础设施** | Linux · Docker Compose · Git · 事件级 trace 与回放 |

## 我关心的三件事

- **先手写，再上框架。** 同一套工具写三遍（原生循环 / LangGraph / Dify），才知道框架省掉的是哪一层，以及代价是什么。
- **评测先于发布。** 没有评测门禁的 Agent 不算做完——成功率、轮次、超时率、trace 覆盖率都要有数。
- **口径要分开。** TTFT ≠ 总响应时间，服务端 ≠ 客户端，不同配置的数据不混着比。

## GitHub

<p align="center">
  <img height="150" src="https://github-readme-stats.vercel.app/api?username=Xenithor&show_icons=true&hide_border=true&hide_rank=true&count_private=true&title_color=0969DA&icon_color=0969DA&text_color=57606A&bg_color=FFFFFF" alt="stats" />
  <img height="150" src="https://github-readme-stats.vercel.app/api/top-langs/?username=Xenithor&layout=compact&hide_border=true&langs_count=6&title_color=0969DA&text_color=57606A&bg_color=FFFFFF" alt="top langs" />
</p>

## 联系

- GitHub：[@Xenithor](https://github.com/Xenithor)
- 对 AI 应用开发 / C++ 后端方向的实习或科研合作有兴趣，欢迎开 issue 或发 DM。

<img src="https://capsule-render.vercel.app/api?type=waving&color=E6EDF3&height=90&section=footer" width="100%" alt="footer" />
