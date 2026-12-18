---
title: "daVinci-Searcher: 2000 条轨迹撬动深度研究型 Deep Research Agent"
date: 2026-12-18
time: "20:18"
source: arXiv
url: https://arxiv.org/abs/2612.29038
paper_url: https://arxiv.org/abs/2612.29038
github_url: https://github.com/GAIR-NLP/daVinci-Searcher
tags: [#Agent, #RAG, #Search, #DeepResearch, #SFT, #DataEfficiency]
---

# daVinci-Searcher: Eliciting Deep Research Capabilities Data Efficiently

## 1. 项目概述

### 1.1 项目名称
daVinci-Searcher（GAIR-NLP，arXiv 2612.29038，cs.CL，ICLR 2027 投稿）

### 1.2 一句话概述
用**仅 2000 条精选轨迹**做纯 SFT，就把 35B 底座训成有竞争力的深度研究 Agent：BrowseComp 66.4%、BrowseComp-zh 60.8%、六项研究基准宏平均 62.8%，超过同底座用规模大得多的 S1-DR / Red-Searcher 数据集微调的结果。

### 1.3 详细描述
深度研究 Agent（deep research agent）需要长时间搜索 + 证据整合 + 报告撰写。现阶段的通行做法是"合成海量轨迹再大规模 SFT"，成本高且质量不稳定。daVinci-Searcher 提出的问题很直接：**一小撮高质量轨迹，能不能仅靠 SFT 就把深度研究能力激发出来？**

答案是能，而且关键不在"更多数据"，而在两件事：
1. **任务合成要可验证、难度可控**：用 Wikidata 构造挑战性的多实体问题，用**实体混淆（obfuscated entities）+ 跨实体约束**控制难度，迫使模型持续搜索而不是一次命中。
2. **轨迹过滤要识别"原地打转"**：作者发现教师轨迹里存在 **looping reasoning**（助手回合过长、反复重访同一假设而无进展）。用**单回合推理长度最大值**作为 looping 的代理指标做 loop-aware 过滤 —— 关键在于**不需要教师给出正确答案也能提升性能**。

### 1.4 所属领域
- [x] Agent/IAG（Deep Research Agent、工具使用）
- [x] RAG/知识库（搜索-证据整合、检索质量）
- [x] 训练/部署（SFT 数据合成与筛选）

### 1.5 标签
`#Agent` `#RAG` `#DeepResearch` `#Search` `#SFT` `#DataEfficiency`

---

## 2. 项目来源

| 链接类型 | URL |
|---------|-----|
| 论文 | https://arxiv.org/abs/2612.29038 |
| 代码 | https://github.com/GAIR-NLP/daVinci-Searcher（Apache-2.0） |
| 模型权重 | https://huggingface.co/LibraTree/davinciSearcher-35B |
| 轨迹数据集 | https://huggingface.co/datasets/LibraTree/davinciSearcher-Trajectory-2K |
| 发布日期 | 2026-12-17 |
| 作者 | Yikun Wang, Zhen Huang, Xuefeng Li, Chenglin Li, Shijie Xia, Pengfei Liu（GAIR-NLP） |

---

## 3. 项目优势

### 3.1 核心创新点

**创新点 1：可验证的难度受控任务合成（Wikidata 管线）**
- 用超链接维基文章构造**证据图**，从图中抽取线索并做实体混淆，生成"必须多方搜索才能确定"的多实体问题。
- 难度由"跨实体约束数量"控制，而不是拍脑袋调 prompt。

**创新点 2：loop-aware 轨迹过滤（不依赖正确答案）**
- 教师轨迹里"重复假设、无进展"是污染 SFT 数据的主因。作者用**单轮推理长度上限**做代理信号做过滤。
- 亮点在于：**即使过滤掉教师答错/无最终答案的轨迹，性能依然提升** —— 说明起作用的是"行为质量"而非"答案正确性"。

**创新点 3：数据规模的甜点区间**
- 在 4B 与 35B 两个尺度上，**2000 条轨迹**已到收益甜点，继续放大没有一致增益。这对"数据越多越好"的默认直觉是直接反驳。

### 3.2 技术优势
| 优势类别 | 具体优势 | 量化指标 |
|---------|---------|---------|
| 成本降低 | SFT 轨迹需求降到 2000 条 | 甜点 2,000（4B/35B 一致） |
| 效果提升 | 超过同底座 + 大规模数据集的微调 | 六基准宏平均 62.8% |
| 中文能力 | BrowseComp-zh 60.8% | 与英文版差距仅 5.6pp |

### 3.3 应用场景
1. **企业深度研究助手**：内部知识/外网检索的多跳问答，低成本自建而非调闭源 API。
2. **数据预算受限的团队**：用 Wiki 图合成 + 行为质量过滤替代"买更多合成数据"。
3. **训练数据审计**：loop-aware 过滤思路可迁移到任何长轨迹 SFT 数据流水线。

### 3.4 适用人群
- [x] 研究人员（Agent 后训练、轨迹数据合成）
- [x] 开发者（要搭自己的 deep research agent）
- [ ] 企业/产品经理（需要更多真实业务验证）

---

## 4. 技术细节

### 4.1 核心方法

**整体流程**
```
Step 1: Wikidata 证据图 → 抽取线索 → 实体混淆 → 生成多实体可验证问题
Step 2: 教师模型产出搜索轨迹（含 looping reasoning）
Step 3: loop-aware 过滤：单轮推理长度最大值作 looping 代理，剔除无进展轨迹
Step 4: 保留 2,000 条轨迹 → 纯 SFT（无 RL）
Step 5: 35B/4B 学生模型 → 六个研究基准评测
```

**关键技术**
| 技术组件 | 说明 |
|---------|-----|
| Wikidata 合成管线 | 可验证多实体问题 + 难度可控 |
| 实体混淆 | 抹掉可被直接检索到的表面线索，迫使持续搜索 |
| Loop-aware 过滤器 | 代理指标：max per-turn reasoning length |
| 纯 SFT | 无 RL、无奖励模型，数据效率是核心卖点 |

### 4.2 模型结构
| 参数 | 规模 |
|------|-----|
| 底座 | Qwen3.5-35B-A3B（35B 总参 / A3B 激活） |
| 学生规模 | 4B 与 35B 均验证 |
| 部署 | SGLang 0.5.12.post1，BF16，262,144 token 上下文，参考部署 H200 |

### 4.3 技术栈
| 类别 | 技术 |
|------|------|
| 推理框架 | SGLang 0.5.12.post1 / Transformers 5.6.0 |
| 检索 | Serper（Google Search + 页面抽取）、BrowseComp-Plus SQLite FTS5 固定语料 |
| 代码执行 | SandboxFusion（字节，Docker） |
| 评测 | gpt-oss-120b 作为 summary/judge，SC@5 投票 + Pass@k |

### 4.4 开源相关
| 项目 | 状态 |
|------|------|
| 开源代码 | [x] 已开源（Apache-2.0，含推理/评测/数据集工具/单测） |
| 开源模型 | [x] 已发布（LibraTree/davinciSearcher-35B） |
| 数据集 | [x] 已公开（davinciSearcher-Trajectory-2K） |
| API | N/A（需自建模型服务） |

---

## 5. 实验流程与结果

### 5.1 实验设置
- 任务：深度研究 / 持续搜索型问答。
- 训练：纯 SFT，2000 条轨迹；对照为同底座在 S1-DR、Red-Searcher 等更大数据集上的微调。
- 评测：BrowseComp / BrowseComp-zh / BrowseComp-Plus / GAIA / HLE / xbench 系列，共六个研究基准。

### 5.2 主实验结果
| 方法 | BrowseComp | BrowseComp-zh | 六基准宏平均 |
|------|------------|----------------|--------------|
| **daVinci-Searcher-35B** | **66.4%** | **60.8%** | **62.8%** |
| 同底座 + 大规模 S1-DR / Red-Searcher | 更低 | 更低 | 更低 |

**数据规模**
| 轨迹数 | 4B | 35B |
|--------|----|-----|
| 2,000 | 甜点 | 甜点 |
| 继续放大 | 无一致增益 | 无一致增益 |

> ⚠️ **关键发现**：**数据规模不是瓶颈，轨迹行为质量才是**。2000 条经过 loop-aware 过滤的轨迹 > 数量多得多但含大量原地打转的轨迹。这条结论对所有做 Agent 轨迹后训练的团队都直接相关。

### 5.3 局限性分析
1. **教师轨迹质量是天花板**：过滤只能识别 looping，无法凭空创造高质量搜索行为。
2. **合成任务与真实用户任务分布不同**：Wiki 多实体问题结构性强，真实业务问题更模糊。
3. **未验证 RL 收益**：纯 SFT 路线成立，但与 RL（见 Cirrus-Search）叠加后的效果未知。
4. **内部评测与外部基准混用**：部分结果基于内部评测集，外部可复现性有限。

---

## 6. 资源与链接
| 资源类型 | 链接 |
|---------|-----|
| 论文 | https://arxiv.org/abs/2612.29038 |
| 代码 | https://github.com/GAIR-NLP/daVinci-Searcher |
| 模型 | https://huggingface.co/LibraTree/davinciSearcher-35B |
| 数据 | https://huggingface.co/datasets/LibraTree/davinciSearcher-Trajectory-2K |

---

## 7. 总结与评价

### 7.1 项目评分
| 维度 | 评分 | 说明 |
|------|------|------|
| 创新性 | ⭐⭐⭐⭐ | 数据效率视角 + looping 代理指标有新意 |
| 实用性 | ⭐⭐⭐⭐⭐ | 代码/权重/数据全开源，2 万字文档齐全，可直接跑 |
| 实验完整性 | ⭐⭐⭐⭐ | 六个基准 + 规模消融，部分内部评测扣分 |
| 代码质量 | ⭐⭐⭐⭐⭐ | Apache-2.0，含单测、批推理、评测脚本、论文 LaTeX |
| 文档清晰度 | ⭐⭐⭐⭐⭐ | README 结构化程度罕见地高 |

### 7.2 综合评价
一篇非常"工程诚实"的 Agent 后训练论文：不靠 RL、不靠更大模型，靠 2000 条干净轨迹把 35B 训成有竞争力的深度研究 Agent，并反超同底座 + 大规模数据的 SOTA 微调结果。最有价值的不是分数，而是三个可迁移的判断：任务合成的难点控制要靠"实体混淆 + 跨实体约束"这种可验证机制，而不是 prompt 技巧；教师轨迹里"原地打转"是污染 SFT 数据的主要形式，可以用**单轮推理长度上限**这种零成本代理指标筛掉；以及数据规模的甜点在 2000 条附近，再往上没有一致收益。适合正在做 Agent 轨迹后训练、且预算有限的团队直接抄作业。局限是合成任务偏结构化、纯 SFT 未探索 RL 叠加、部分评测含内部集成分量。

### 7.3 值得关注的点
1. **loop-aware 过滤可立刻复用**：任何长轨迹 SFT 数据流水线都能加这一道筛。
2. **实体混淆式难度控制**：比"请生成困难问题"有效得多。
3. **先量行为质量再谈数据量**：2000 条干净 > 十万条脏。
4. **完整可复现栈**：SGLang + SandboxFusion + Serper + BrowseComp-Plus 一条龙，是少见的能端到端复现的深研 Agent 配方。

---

## 8. 附录

### 8.1 术语表
| 术语 | 定义 |
|------|------|
| Deep Research Agent | 长程搜索 + 证据整合 + 报告生成的自助式 Agent |
| Looping Reasoning | 助手反复重访同一假设而没有进展的推理退化 |
| BrowseComp | 难解的浏览式问答基准（需多跳实时检索） |

### 8.2 参考文献
1. daVinci-Searcher — arXiv 2612.29038 — Yikun Wang et al. — 2026
2. Agents-A1（harness 来源）— https://github.com/InternScience/Agents-A1
3. GeoVista（文档结构来源）— https://github.com/ekonwang/GeoVista

### 8.3 更新日志
| 日期 | 更新内容 |
|------|---------|
| 2026-12-18 | 首次创建 |
