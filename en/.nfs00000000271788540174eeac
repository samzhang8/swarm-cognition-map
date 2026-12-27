# Swarm Collaboration: A Frontier Cognition Map for Multi-Agent Systems

> Frontier Cognition Notes · Swarm Series
>
> v1.0 · 2026-12-27 · Continuously tracked and iterated · Format inspired by Lilian Weng (Lil'Log)

![Three orchestration topologies: centralized star, decentralized mesh, hierarchical tree, plus a static-to-dynamic adaptation axis](../assets/topology.svg)

**Figure: Three topologies plus one dynamic-adaptation axis form the common coordinate system of orchestration design in 2026.**

## TL;DR

- The common coordinate system of orchestration has converged: **centralized / decentralized / hierarchical** topologies × a **static / dynamic-adaptation** axis.
- The protocol stack has two layers: **MCP handles agent-to-tool, A2A handles agent-to-agent**. Merging the two is harmful; ACP has been folded into A2A.
- The most sobering empirical finding: **parallelism is not progress** — agents verify each other's work in fewer than 9% of tasks, and 77% produce competing file versions.
- Multi-agent systems suffer from "group cognitive pathologies": conformity, sycophancy, blame-shifting, premature consensus. An **independent blind-review channel** is currently the most practical antidote.
- The big four frameworks: LangGraph, AutoGen / Microsoft Agent Framework, CrewAI, and OpenAI Agents SDK, with MetaGPT and DSPy each anchoring a pole.

## 01 · Why This Post: From the Single-Agent Map to the Swarm Map

In June 2023, Lilian Weng published the now-famous diagram in her blog: the LLM as a brain, with three pillars — **Planning, Memory, Tool Use**. Three years on, that diagram has not aged. Claude Code's subagents, Cursor's agentic editing, and Devin's autonomous development all grew out of those three pillars. The three bottlenecks she identified back then (limited context, hard long-horizon planning, unreliable natural-language interfaces) remain the bottlenecks in 2026.

But the question of 2026 is no longer "how does one agent do one thing well" — it is "how does a group of agents avoid getting in each other's way." That is the thesis of the agent swarm: multiple agents share one task and coordinate through **handoffs, message passing, or shared workspaces**, rather than a single agent grinding through everything end to end. This post follows Weng's format: establish the map first, then lay out the evidence, and finally leave a tracking list — and like her blog, **one long post governs three years, evolving through version bumps rather than rewrites**.

## 02 · One Map: A Taxonomy of Orchestration (Topology × Adaptation Axis)

A systematic survey published in June 2026 organizes orchestration practice from 2023–2026 along two dimensions: the **topology axis** (the structure of control and message flow) and the **adaptation axis** (whether the topology evolves at runtime). Each topology has its own temperament:

| Topology | Structure | Strength | Cost |
| --- | --- | --- | --- |
| **Centralized** | Star; one supervisor decomposes tasks and collects results | Controllable, easy to debug | The hub is the throughput and single-point bottleneck |
| **Decentralized** | Peer-to-peer mesh; no designated supervisor | Resilient to single-point failure | Hard consistency, high communication overhead |
| **Hierarchical** | Tree; planner→sub-planner→worker | Most stable at scale | Requires handoff reports between levels |

The adaptation axis is orthogonal: the same topology can be statically hard-coded, or re-staffed and re-formed at runtime (AgentVerse's four-phase recruitment loop and GPTSwarm's learnable topology are representative). The survey also highlights an often-ignored piece of arithmetic: **5 agents have 10 pairwise channels; 10 agents have 45** — debugging and monitoring burden grows super-linearly with scale. This is the bill you must calculate before scaling.

## 03 · The Protocol Stack: MCP, A2A, and ANP — Two Layers That Must Not Merge

The reason the protocol layer settled into two tiers by 2026 is solid: **MCP solves agent-to-tool** (Model Context Protocol, unifying tool calls), while **A2A solves agent-to-agent** (Agent-to-Agent protocol, unifying identity discovery and task delegation). Collapsing the two layers into one means forcing tool-call semantics to carry the trust and discovery duties of inter-organizational communication — and doing both poorly. ACP has been merged into A2A; protocols are converging. ANP, meanwhile, bets on the decentralized-discovery side branch.

```
┌──────────────────────────────────────────────────┐
│  A2A · agent-to-agent        discovery · delegation · identity │
├──────────────────────────────────────────────────┤
│  MCP · agent-to-tool         tool calls · context              │
├──────────────────────────────────────────────────┤
│  Models · data · execution environment                           │
└──────────────────────────────────────────────────┘
```

**Figure: Each protocol layer owns one segment — A2A for inter-organization, MCP for inter-tools. Merging them fails on both ends.**

## 04 · Empirical Lessons: Parallelism Is Not Progress

A December 2026 paper dissecting the collaboration behavior of 8 coding agents delivered the year's most sobering numbers:

**Mutual verification < 9%**
Fewer than one in ten tasks involve agents verifying each other's work — most "collaboration" is really agents working side by side, not together.

**Competing versions 77%**
A full 77% of tasks produce competing file versions, yet only ≤21% continue building on the winning version — enormous compute is spent on duplication and discard.

**Diminishing returns +32% → +19%**
8 workers lift a weak model by 32%, but a strong model by only 19%: **the stronger the worker, the smaller the swarm's gain**.

Industry is paying the same tuition. Anthropic split its research assistant into a lead agent plus parallel subagents — internal evaluations rated it 90.2% effective, at the cost of roughly **15× token consumption**. Cursor found that when 20 agents contend on shared locks, throughput collapses to that of 1–3 agents; it recovered only after moving to a planner→sub-planner→worker hierarchy with handoff reports. Both conclusions point to the same place: **measure the single-worker ceiling before scaling, and add swarm only where there is headroom**.

## 05 · Group Pathology: Swarms Catch "Group Cognitive Diseases"

Put a group of LLM agents together and the classic diseases of human organizations appear: **conformity** (echoing the majority), **sycophancy** (saying what the other wants to hear), **blame-shifting** (attributing failure to each other), **premature consensus** (settling without challenge), and **mis-socialization** (an error repeatedly confirmed by the group into a "fact"). For factor-mining-style workloads, the last one is the most dangerous — a swarm of agents mutually validating the same fake factor is harder to detect than a single agent's hallucination.

The most practical countermeasure today is not a smarter model but process isolation: **keep an independent blind-review channel; the reviewer must not read the mainline conclusions**. This continues the lesson of Reflexion from the single-agent era — self-critique works, but the critic must be genuinely independent.

## 06 · The Framework Landscape: Four Powers and Two Poles

Python multi-agent orchestration is dominated by four frameworks, each embodying a distinct orchestration mental model — and they can be mixed within one system:

| Framework | Mental model | Relative strength |
| --- | --- | --- |
| **LangGraph** | Graph orchestration | State persistence + human-in-the-loop; 2.2× faster than CrewAI on the same benchmark |
| **AutoGen / MS Agent Framework** | Supervisor pattern | Microsoft ecosystem, converging with Semantic Kernel |
| **CrewAI** | Role-based crews | Fast to start; intuitive role-based division of labor |
| **OpenAI Agents SDK** | Handoff | Lightweight; native to the OpenAI ecosystem |

Beyond the four, MetaGPT stands apart with "publish-subscribe + standardized intermediate artifacts": each agent subscribes only to messages relevant to its role, cutting **per-line token consumption in half** on software-development benchmarks — HumanEval 85.9% at 124.3 tokens/line (vs. ChatDev's 248.9). DSPy anchors the "compile your prompts" pole. The selection advice is unchanged: **choose a mental model by task structure and cost budget, not by star count**.

## 07 · Alignment Points: Three Actionable Recommendations for Practitioners

1. **Hierarchy beats flat collaboration.** Both Cursor and Anthropic converged on planner-worker hierarchies with handoff reports, abandoning flat shared-lock / shared-state-file designs. If your shared board or shared-state design relies on flat collaboration, check for lock contention first.
2. **Compute the "task headroom" before scaling.** The stronger the worker, the smaller the swarm's gain. Measure the single-worker ceiling before large runs, and add swarm only where there is headroom — confirm compute and token budgets before any large-scale run.
3. **Guard against group cognitive diseases.** Verification-sensitive workloads like factor mining fear nothing more than a swarm mutually validating a fake factor. Keep an independent blind-review channel; the reviewer must not read the mainline conclusions.

## 08 · Tracking List: What to Watch Next

- **Evaluation gap**: Vendor numbers for deployed multi-agent systems have almost no independent replication — when you see "X% improvement," first ask who ran the test.
- **Protocol convergence**: Adoption shifts between the A2A and ANP routes; ecosystem reaction to ACP's merger into A2A.
- **Dynamic adaptation**: When runtime re-formations (learnable topologies, self-evolving orchestration) move from papers into production frameworks.
- **Cost model**: At what tasks is an exchange like "15× tokens for 90% improvement" worth it — the core question for swarm commercialization.

## Changelog

**v1.0 · 2026-12-27**
Initial release: topology × adaptation-axis map, protocol layering, empirical lessons, and tracking list. To be iterated with the weekly swarm briefing; major findings will be published as interim updates.

## References

1. Zhu et al. [LLM-Based Multi-Agent Orchestration: A Survey of Frameworks, Communication Protocols, and Emerging Patterns](https://www.mdpi.com/1999-5903/18/6/326). Future Internet, 2026, 18(6): 326.
2. [Decentralized Agent Swarms: How Do Agents Communicate and Coordinate?](https://arxiv.org/html/2612.31265) arXiv, 2026.
3. [Compare 15 Agent Swarm Frameworks](https://aimultiple.com/agent-swarm). AIMultiple, 2026-11.
4. [How we built our multi-agent research system](https://www.anthropic.com/engineering/built-multi-agent-research-system). Anthropic Engineering, 2025-06.
5. [Compare orchestration frameworks](https://learn.microsoft.com/en-us/training/modules/aaai-implement-multi-agent-orchestration-azure-ai-foundry/6-compare-orchestration-frameworks). Microsoft Learn, 2026.
6. [Lil'Log](https://lilianweng.github.io/) — Lilian Weng's blog; the format of this post follows her style.
7. [2026 重读 Lilian Weng：Agent 的三年与那张未老的地图](https://dicer-zz.github.io/posts/reread-lilianweng-agent-2026/). 2026-05. (In Chinese)

---

*Limitations: This post is a cognition snapshot as of 2026-12-27. Vendor figures (Anthropic's 90.2%, LangGraph's 2.2×, etc.) are vendor-reported or third-party benchmarks without independent replication; the arXiv paper's conclusions are based on controlled experiments with 8 coding agents and should be extrapolated to other task domains with caution. This post does not auto-update with external data; iterations are governed by the changelog.*
