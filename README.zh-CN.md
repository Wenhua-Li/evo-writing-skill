<div align="center">

<img src="docs/assets/banner.svg" alt="EvoWrite banner" width="100%">

# EvoWrite

**面向进化计算（Evolutionary Computation）论文的细分领域感知学术写作 Skill。**

基于 **1997–2023 年 1,517 篇 IEEE TEVC 论文**（1,358 篇质控全文、约 1,070 万词元，严格避开 2023 年后的 LLM 污染）提炼而成。EvoWrite 先自动匹配待修改论文的 EC 细分研究方向，调用对应细分领域专有名词与写作边界，再通过语义重建彻底清除工程腔、AI 比喻词、宣传语和防御性免责声明，同时完整保留所有事实、数值、引用和证据边界。

[English](README.md) · [快速开始](docs/quickstart.md) · [案例](docs/cases.html) · [常用指令](docs/prompts.md) · [对比说明](docs/comparison.md)

[![Release](https://img.shields.io/badge/release-v1.0.0-38bdf8)](https://github.com/Wenhua-Li/evo-writing-skill/releases)
[![Agent Skills](https://img.shields.io/badge/agent--skills-compatible-14b8a6)](https://agentskills.io)
[![License](https://img.shields.io/badge/license-MIT%20%2B%20CC--BY--4.0-blue)](LICENSE)
[![Corpus](https://img.shields.io/badge/TEVC%20corpus-1997--2023-94a3b8)](#证据基础)

</div>

---

## 直接看效果

<table>
<tr><th>修改前：工程腔 + AI 比喻 + 越界主张</th><th>修改后：细分领域平实 EC 学术表达</th></tr>
<tr><td>

> In the realm of multimodal multiobjective optimization, our optimization engine acts as a valve that throttles mutation pressure, using an archive certificate as a yardstick to govern admission along the search trajectory rather than relying on a declared protocol. It is worth noting that the method achieves robust and scalable performance.

</td><td>

> In multimodal multiobjective optimization, the proposed algorithm adjusts the mutation rate during the search and uses an archive acceptance criterion to decide which candidate solutions enter the archive. *(自动移除无依据的 robust/scalable 主张，保留精确的决策空间与目标空间概念。)*

</td></tr>
</table>

**不编造结果，不留工程腔和比喻词，精准对齐细分领域术语。**

## v1.0.0 重大升级

- **两级细分领域优先路由**：先识别论文所属细分方向，按需仅加载匹配的 **16 个 TEVC 细分领域知识包**（跨方向可同时加载 2 个）；若不属于单一细分方向，则自动回退到 **通用 EC 大领域参考包**，用细分领域 + EC 核心专有名词完成润色。
- **语义族级“去比喻 / 去工程腔”拦截**：不再只拦零散单词，而是整族清除**证书/法律/治理类**（`certificate`、`warrant`、`governance`、`admission`、`protocol`）、**尺子/仪表/光学类**（`ruler`、`yardstick`、`gauge`、`lens`）、**阀门/管道/安全护栏类**（`valve`、`throttle`、`lever`、`guardrail`）、**软件工程/SaaS 类**（`engine`、`pipeline`、`menu`、`orchestrate`）以及高频 AI 句法骨架（`rather than`、`not X but Y`、句尾 `, thereby ...` 尾巴），强制按研究含义整段重建。
- **纯内生英文指令体系，零开发残留**：核心规则与领域包全部精炼为直接对齐英文论文语感的纯英文指令，彻底移除历史版本号演进、内部探索记录与外部脚本文件名依赖，任何兼容 Agent Skills 的环境开箱即用。
- **严格 Pre-LLM 语料基线**：全部术语、搭配和比喻词基线均来自 1997–2023 年 IEEE TEVC 已发表论文，排除 2024 年及以后可能受 LLM 润色污染的文本。

## 快速开始

```bash
npx skills add Wenhua-Li/evo-writing-skill
```

或使用安装脚本：

```bash
curl -fsSL https://raw.githubusercontent.com/Wenhua-Li/evo-writing-skill/main/install.sh | bash
```

Windows PowerShell：

```powershell
iwr https://raw.githubusercontent.com/Wenhua-Li/evo-writing-skill/main/install.ps1 | iex
```

然后直接调用：

```text
Use evo-write. Rewrite this section to remove AI phrasing, metaphors, and engineering jargon.
Return only the revised English.
```

更多安装方式见 [`docs/install.html`](docs/install.html) 和 [`docs/quickstart.md`](docs/quickstart.md)。

## 覆盖的 16 个细分领域包 + 通用 EC 回退包

| 细分领域 | 核心专有名词与写作校准重点 |
|---|---|
| **多模态多目标优化（MMOP）** | 等价 Pareto 最优解集、决策空间 vs. 目标空间多样性、`IGDX`、`PSP`、`MMF`/`IDMP` |
| **约束多目标优化（CMOP）** | `CPF`/`UPF`、`CDP`、不可行障碍区、可行率、`MW`/`LIR-CMOP`/`DAS-CMOP` |
| **高维多目标优化（MaOP）** | 选择压力退化、支配抵抗解、参考向量、`SDE`、`DTLZ`/`WFG`/`MaF` |
| **通用多目标优化（MOP/EMO）** | Pareto 支配、`PS`/`PF` 空间区分、`NSGA-II`/`MOEA/D`、`HV`/`IGD+` 与归一化 |
| **昂贵/代理辅助优化（SAEA）** | 真实评价次数 vs. 代理训练开销、Kriging/RBF、`EI`/`LCB`、离线数据防泄漏 |
| **大规模与稀疏优化（LSGO/LSMOP）** | 变量分组（`DG`/`DVA`）、协同进化、分组 FEs 计入总预算、二值-实数稀疏编码 |
| **动态优化（DOP/DMOP）** | 环境变化检测、变化强度与频率（$n_t, \tau_t$）、跟踪能力、`MIGD`/`MHV`、`MPB`/`DF` |
| **单目标约束优化（COP）** | 等式松弛容差 $\delta$、可行性规则、随机排序、可行率、`CEC` 约束集 |
| **单目标多峰与小生境（MMO）** | 小生境（niching）、物种形成、适应度共享、精度阈值 $\varepsilon$、`PR`/`SR` |
| **多任务与迁移优化（EMTO/ETO）** | 统一搜索空间、技能因子、`rmp`、负迁移、单任务基线预算公平性 |
| **双层、噪声与鲁棒优化（BOP/ROOT）** | 上/下层 FEs 分别报告、下层最优性、明确扰动与噪声模型 |
| **组合、调度与路径优化** | 排列合法性、邻域局部搜索、`BKS` 相对偏差、同硬件墙钟时间公平性 |
| **遗传编程与超启发式（GP/GPHH）** | 函数集/终端集、代码膨胀（bloat）、未见测试集泛化、调度规则 |
| **进化机器学习（ENAS/FS/LCS/QD）** | 训练/验证/测试集严格隔离、`GPU days`、`Params`/`FLOPs`、交叉验证 |
| **进化计算理论与运行时间分析** | 期望首次命中时间、漂移分析、马尔可夫链、收敛模式、定理假设边界 |
| **连续黑箱元启发式（DE/PSO/ES/EDA）** | DE `trial vector`、`SHADE`/`L-SHADE`、`CMA-ES` 旋转不变性、局部搜索 FEs 核算 |
| **通用 EC 大领域（回退包）** | 核心 EC 术语体系、符号一致性、统计检验表达、工程与机器人应用 |

## 工作模式

- **改写 / 去 AI 味（默认）**：直接输出改写后的英文论文正文，不附带冗长自检报告。
- **基于笔记起草（Draft）**：严格按已有信息成稿；若仅给出问题、方法名和目标（稀疏输入），自动启用短草稿模式（最多 80 词英文 + 最多 3 项缺失信息提示），绝不凭方法名编造内部机制或实验。
- **作者声音匹配（Voice Match）**：学习样本的句长节奏与直接度，但不复制样本中的违禁词，也不把样本事实混入目标段。
- **投稿前审查（Audit，仅按要求触发）**：输出四段式审查报告（主要问题、证据与范围风险、安全修订文本、待作者确认事项）。

## 证据基础

公开仓库只包含原创写作规范，不含任何受版权保护的原始论文文本：

- **语料范围**：1997–2023 年 IEEE TEVC 已发表论文共 1,517 篇（严格截断在 LLM 普及之前）
- **语言分析集合**：1,358 篇质控全文（约 1,070 万词元），用于细分领域术语挖掘、分章节动词统计与比喻词基线审计
- **明确排除**：2024 年及以后论文与 Early Access 稿件

## 仓库结构

```text
├── SKILL.md               # Skill 入口、领域路由表与强制改写流程
├── references/
│   ├── core/              # 平实 EC 门禁、主张校准、章节与文体、通用 EC 回退包
│   └── subfields/         # 16 个细分领域专有名词与避坑指南
├── docs/                  # 快速开始、指令模板、对比说明与展示页
├── install.sh / install.ps1
└── install-manifest.txt
```

## 使用边界

- EvoWrite 提升技术清晰度、术语准确度与主张严谨性，不承诺论文录用。
- 目标是让 EC 审稿人读着自然可信，而不是针对 AI 检测器做表面对抗。
- 本项目独立于 IEEE 与 TEVC 编辑部，不代表官方政策。
- 绝不编造缺失的基线、引用、实验设置或数值结果。

## 引用

```bibtex
@software{li_evowrite_2026,
  author  = {Li, Wenhua},
  title   = {EvoWrite: Subfield-Aware Academic Writing for Evolutionary Computation},
  year    = {2026},
  version = {1.0.0},
  url     = {https://github.com/Wenhua-Li/evo-writing-skill},
  license = {MIT and CC-BY-4.0}
}
```

## 许可证

- 安装脚本：[MIT License](LICENSE)
- Skill 指令、细分领域参考与文档：[CC BY 4.0](LICENSE-CC-BY-4.0)
