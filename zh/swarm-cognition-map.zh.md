# 蜂群协作：多智能体系统的前沿认知地图

> 前沿认知梳理 · 蜂群专题
>
> v1.0 · 2026-12-27 · 持续跟踪与迭代 · 体例参考 Lilian Weng（Lil'Log）

![三种编排拓扑示意：集中式星形、去中心化网状、层级式树形，外加一条静态→动态适应轴](../assets/topology.svg)

**图：三种拓扑加一条动态适应轴，是 2026 年编排设计的公共坐标系。**

## TL;DR

- 编排的公共坐标系已经收敛：**集中式 / 去中心化 / 层级式**三种拓扑 × **静态 / 动态适应**一条轴。
- 协议栈分成两层：**MCP 管 agent 对工具，A2A 管 agent 对 agent**，两层合并是有害的；ACP 已并入 A2A。
- 最扎手的实证结论：**并行不等于进展**——agent 互相验证工作的比例不到 9%，77% 产生竞争性文件版本。
- 多智能体有「群体认知病」：从众、迎合、甩锅、过早共识；**独立盲评通道**是当前最实用的解药。
- 框架四强：LangGraph、AutoGen / Microsoft Agent Framework、CrewAI、OpenAI Agents SDK，外加 MetaGPT、DSPy 各占一极。

## 01 · 为什么写这篇：从单智能体地图到蜂群地图

2023 年 6 月，翁荔（Lilian Weng）在博客里画了那张著名的图：LLM 是大脑，外挂 **Planning、Memory、Tool Use** 三根柱子。三年过去，这张图没有老——Claude Code 的 subagent、Cursor 的 agentic editing、Devin 的自主开发，都长在这三根柱子上。她当年写下的三道坎（上下文有限、长期规划难、自然语言接口不可靠），到 2026 年依然是瓶颈。

但 2026 年的问题已经不再是「一个 agent 怎么做好一件事」，而是「一群 agent 怎么不打架」。这正是蜂群（agent swarm）的命题：多个 agent 共担一个任务，通过**交接（handoff）、消息传递或共享工作区**协调，而不是单体的「一竿子捅到底」。这篇博客按翁荔的体例来做：先立地图，再摆证据，最后留一份跟踪清单——并且像她的博客一样，**一篇长文管三年，靠版本迭代而不是靠重写**。

## 02 · 一张地图：编排的分类学（拓扑 × 适应轴）

2026 年 6 月的一篇系统综述把 2023–2026 年的编排实践整理成两维分类：**拓扑维**（控制权和消息流向的结构）和**适应维**（拓扑是否在运行时演化）。三个拓扑各有脾气：

| 拓扑 | 结构 | 长处 | 代价 |
| --- | --- | --- | --- |
| **集中式** | 星形，一个 supervisor 拆任务、收结果 | 可控、好调试 | 中心是吞吐与单点瓶颈 |
| **去中心化** | 对等网状，无指定主管 | 抗单点故障 | 一致性难，通信开销大 |
| **层级式** | 树形，planner→sub-planner→worker | 规模化最稳 | 层级间需要交接报告 |

适应轴是正交的：同一套拓扑可以静态写死，也可以在运行时换人、换队形（AgentVerse 的四阶段招募循环、GPTSwarm 的可学习拓扑是代表）。综述还点破了一个常被忽略的算术：**5 个 agent 有 10 条两两通道，10 个 agent 有 45 条**——调试和监控负担随规模超线性增长，这是扩展前必须算的账。

## 03 · 协议栈：MCP、A2A 与 ANP，两层不能合并

协议层在 2026 年基本定型为两层的理由很硬：**MCP 解决 agent 对工具**（模型上下文协议，统一工具调用），**A2A 解决 agent 对 agent**（智能体间协议，统一身份发现与任务委托）。把两层压成一层，等于让工具调用的语义去承担组织间通信的信任与发现职责，两头都做不好。ACP 已并入 A2A，协议在收敛；ANP 则押注去中心化发现这条支线。

```
┌─────────────────────────────────────────────────┐
│  A2A · agent 对 agent          发现 · 委托 · 身份  │
├─────────────────────────────────────────────────┤
│  MCP · agent 对工具             工具调用 · 上下文   │
├─────────────────────────────────────────────────┤
│  模型 · 数据 · 执行环境                             │
└─────────────────────────────────────────────────┘
```

**图：两层协议各管一段——A2A 管组织间，MCP 管工具间，合并会两头失守。**

## 04 · 实证教训：并行不等于进展

2026 年 12 月一篇拆解 8 个编程 agent 协作行为的论文给出了全年最扎手的数字：

**互相验证 < 9%**
agent 之间会去验证同伴工作的任务不到一成——大多数「协作」其实是各干各的。

**竞争版本 77%**
高达七成七的任务产生竞争性文件版本，但只有 ≤21% 会在胜出版本上继续构建——大量算力花在重复与丢弃上。

**边际递减 +32% → +19%**
8 个 worker 对弱模型能提升 32%，对强模型只剩 19%：**worker 越强，蜂群增益越小**。

工业界同样在交学费。Anthropic 把研究助手拆成 lead agent 加并行 subagent，内部评估效果好 90.2%，代价是约 **15 倍的 token 消耗**；Cursor 实测 20 个 agent 共享锁时，吞吐量掉到相当于 1–3 个 agent，改成 planner→sub-planner→worker 层级加交接报告才恢复。结论指向同一处：**扩展前先测单 worker 上限，蜂群只加在有余量的环节**。

## 05 · 群体病理：蜂群会得「群体认知病」

把一群 LLM agent 放在一起，会出现人类组织里的经典病：**从众**（附和多数意见）、**迎合**（说对方想听的）、**甩锅**（失败后互相归咎）、**过早共识**（没人挑战就定案）和**错误社会化**（一个错误被群体反复确认成「事实」）。对因子挖掘这类场景，最后一条尤其危险——一群 agent 互相印证同一个假因子，比单 agent 的幻觉更难发现。

当前最实用的对策不是更聪明的模型，而是流程隔离：**保留独立盲评通道，reviewer 不读主线结论**。这与单智能体时代 Reflexion 的教训一脉相承——自我批评有用，但批评者必须真的独立。

## 06 · 框架格局：四强与两极

Python 多智能体编排由四家主导，代表四种编排心智模型，且可在同一系统混用：

| 框架 | 心智模型 | 相对优势 |
| --- | --- | --- |
| **LangGraph** | 图编排 | 状态持久化 + human-in-the-loop；同一基准里比 CrewAI 快 2.2 倍 |
| **AutoGen / MS Agent Framework** | 监督者模式 | 微软系生态，与 Semantic Kernel 融合 |
| **CrewAI** | 角色班组 | 上手快，角色化分工直观 |
| **OpenAI Agents SDK** | handoff 交接 | 轻量，与 OpenAI 生态原生衔接 |

此外 MetaGPT 靠「发布-订阅 + 标准化中间产物」独树一帜：每个 agent 只订阅与角色相关的消息，软件开发基准里**每行代码 token 消耗减半**，HumanEval 85.9%、124.3 tokens/行（对照 ChatDev 的 248.9）；DSPy 则代表「编译提示词」这一极。选型建议不变：**按任务结构和成本预算选心智模型，不按 star 数选**。

## 07 · 对齐点：给实践者的三条可执行建议

1. **层级化优于平等协作。** Cursor 和 Anthropic 都收敛到 planner-worker 层级加交接报告，放弃了共享锁 / 共享状态文件的平等模式。如果你的看板或共享状态设计依赖平等协作，先对照检查锁竞争问题。
2. **扩展前算「任务余量」。** worker 越强、蜂群增益越小。大规模跑之前先测单 worker 上限，蜂群只加在有 headroom 的环节——大规模跑之前确认算力与 token 预算。
3. **防群体认知病。** 因子挖掘这类验证敏感场景，最怕一群 agent 互相印证假因子。保留独立盲评通道，reviewer 不读主线结论。

## 08 · 跟踪清单：接下来盯什么

- **评测缺口**：部署级多智能体系统的厂商数字，几乎没有独立复现——看到「提升 X%」先查是谁测的。
- **协议收敛**：A2A 与 ANP 两条路线的采用度变化；ACP 并入 A2A 后的生态反应。
- **动态适应**：运行时换队形（可学习拓扑、自进化编排）何时从论文走进生产框架。
- **成本模型**：15 倍 token 换 90% 提升这类交换比，什么任务下划算——这是蜂群商业化的核心问题。

## 更新日志

**v1.0 · 2026-12-27**
初版：建立拓扑 × 适应轴地图、协议分层、实证教训与跟踪清单。后续随蜂群周报迭代，重大发现即插播。

## 参考文献

1. Zhu et al. [LLM-Based Multi-Agent Orchestration: A Survey of Frameworks, Communication Protocols, and Emerging Patterns](https://www.mdpi.com/1999-5903/18/6/326). Future Internet, 2026, 18(6): 326.
2. [Decentralized Agent Swarms: How Do Agents Communicate and Coordinate?](https://arxiv.org/html/2612.31265) arXiv, 2026.
3. [Compare 15 Agent Swarm Frameworks](https://aimultiple.com/agent-swarm). AIMultiple, 2026-11.
4. [How we built our multi-agent research system](https://www.anthropic.com/engineering/built-multi-agent-research-system). Anthropic Engineering, 2025-06.
5. [Compare orchestration frameworks](https://learn.microsoft.com/en-us/training/modules/aaai-implement-multi-agent-orchestration-azure-ai-foundry/6-compare-orchestration-frameworks). Microsoft Learn, 2026.
6. [Lil'Log](https://lilianweng.github.io/) — 翁荔博客，本文体例参照。
7. [2026 重读 Lilian Weng：Agent 的三年与那张未老的地图](https://dicer-zz.github.io/posts/reread-lilianweng-agent-2026/). 2026-05.

---

*限制说明：本文为 2026-12-27 的认知快照。厂商数字（Anthropic 90.2%、LangGraph 2.2 倍等）为厂商自报或第三方基准，未经独立复现；arXiv 论文结论基于 8 个编程 agent 的受控实验，外推到其他任务域需谨慎。本文不随外部数据自动更新，迭代以更新日志为准。*
