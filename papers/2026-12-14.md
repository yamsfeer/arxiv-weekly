# 📚 每周论文精选 · 2026年12月14日

> 共 6 篇 · AI 编码 / 编程代理 2 · LLM 应用工程 2 · Web 全栈 / 前端工程 1 · 开发者工具 / 测试 / 工程效率 1

## 1. 衡量编程智能体成本的六大陷阱：来自代码模式跨提供商研究的证据

**[Six Pitfalls in Measuring the Cost of Coding Agents: Evidence from a Cross-provider Study of Code Mode](https://arxiv.org/abs/2612.15434)**

AI 编码 / 编程代理 · 2026-12-09 · 🆕 新论文 · cs.SE

通过跨五家提供商六种模型的预注册比较，量化代码模式成本测量中的六大陷阱：token量不等于成本、缓存配置属处理条件、计费数据可能缺失、执行顺序影响成本、脱离质量谈成本会误导、单一任务套件不足。研究给出成本测量清单并开源网关、日志与分析代码。

💡 揭示coding agent成本度量六大陷阱，有代码数据，实用性极强

✍️ Max Reischl、Alexander Feurer

[arXiv:2612.15434](https://arxiv.org/abs/2612.15434) · [PDF](https://arxiv.org/pdf/2612.15434)

---

## 2. Spec2Repo：从行为规范生成软件的编程智能体基准测试

**[Spec2Repo: Benchmarking Coding Agents on Software Generation from Behavioral Specifications](https://arxiv.org/abs/2612.13254)**

AI 编码 / 编程代理 · 2026-12-08 · 🆕 新论文 · cs.SE

Spec2Repo基准涵盖5种语言、150个任务，要求模型仅凭行为规范与空工作区生成软件仓库，并以16,597个测试经公开接口验证。按1,962项能力计算功能完成率（FCR），评测六种前沿模型与两种框架。最佳模型完成73.2%的能力，仅解决8.7%的问题；错误多发生于组件交接处，智能体常因自写单元测试通过而停止。

💡 从规格生成整仓的严谨基准，测试与任务公开可复现

✍️ Chuan Xiao、Zhengbo Jiao、Yiming Cheng

[arXiv:2612.13254](https://arxiv.org/abs/2612.13254) · [PDF](https://arxiv.org/pdf/2612.13254)

---

## 3. ADMIT：面向文档问答智能体的支持门控记忆写入准入

**[ADMIT: Support-Gated Memory-Write Admission for Document QA Agents](https://arxiv.org/abs/2612.18217)**

LLM 应用工程 · 2026-12-11 · 🆕 新论文 · cs.CL / cs.IR

将证据约束记忆准入（ECMA）形式化，并提出ADMIT，分离答案交付与自动复用：检查提议值是否见于读者可见文本，每次写入至多重读一次；未通过者不进入可复用记忆，原答案仍作暂定输出。三种智能体设计中词汇污染由13.67%降至零，下游问答优于持续存储与随机扣留，并可迁移至十八种流程和五种数据设置。

💡 agent 记忆写入准入规则清晰可落地，代码开源、多管线可复现

✍️ Joongmin Shin、Gyuho Shim、Hyeonseok Moon

[arXiv:2612.18217](https://arxiv.org/abs/2612.18217) · [PDF](https://arxiv.org/pdf/2612.18217)

---

## 4. CHARMED：协调运行框架与智能体检索的用药推荐

**[CHARMED: Coordinating Harnesses and Agentic Retrieval for Medication Recommendation](https://arxiv.org/abs/2612.17860)**

LLM 应用工程 · 2026-12-11 · 🆕 新论文 · cs.LG / cs.AI

提出CHARMED，结合小模型规划选择、确定性执行控制与候选压缩，用于电子病历用药推荐。MIMIC-IV上，强框架将Qwen3-1.7B候选召回从0.9105提至0.9565，无效动作终止从243降至零；Top-30压缩减少输入63.0%但召回降至0.8042。固定规划证据后，GRPO较SFT将平均F1从0.4465提至0.4931；MIMIC-III结果类似。

✍️ Kyungkeon Chung、Hyejin Lee、Junyoung Park

[arXiv:2612.17860](https://arxiv.org/abs/2612.17860) · [PDF](https://arxiv.org/pdf/2612.17860)

---

## 5. AMoRE：面向Web应用端到端蜕变测试的智能体框架

**[AMoRE: An agentic framework for end-to-end metamorphic testing of web applications](https://arxiv.org/abs/2611.37418)**

Web 全栈 / 前端工程 · 2026-11-27 · 🆕 新论文 · cs.SE

提出AMoRE，一种自动发现并生成网站蜕变测试的智能体工具，采用视觉语言模型探索界面与确定性编译执行相结合的混合架构：模型基于Set-of-Mark清单提出结构化蜕变关系，随后编译为Playwright测试并由确定性引擎成对执行评估，无需额外模型调用。在五个商业网站的初步评估中，100次探索生成并编译63条蜕变关系，48个测试成功执行。

💡 代理自动生成Web端到端变异测试，可直接落地

✍️ Andrei Coman、José Luis Fernández Alemán、Begoña Moros Valle

[arXiv:2611.37418](https://arxiv.org/abs/2611.37418) · [PDF](https://arxiv.org/pdf/2611.37418)

---

## 6. LegoReview：利用拉取请求历史中的验证信号规模化代码审查数据

**[LegoReview: Scaling Code Review Data with Verification from Pull Request Histories](https://arxiv.org/abs/2612.00862)**

开发者工具 / 测试 / 工程效率 · 2026-12-01 · 🆕 新论文 · cs.SE

随着编码智能体大量编写代码，自动代码审查愈发必要。审查发现为开放自然语言，难用测试验证。利用 PR 历史中讨论与修订隐含的验证信号，提出 LegoReview，从 55.6 万已合并 PR 构建 16.8 万任务与 6 万轨迹。微调 Qwen3.5-35B-A3B-Base 后 F1 由 5.7 升至 56.1，并提升编码任务表现。

💡 用PR历史构造可验证审查数据，微调收益显著

✍️ Ruoyu Wang、Jierun Chen、Yuxin Jiang

[arXiv:2612.00862](https://arxiv.org/abs/2612.00862) · [PDF](https://arxiv.org/pdf/2612.00862)

---

*由 GitHub Actions + DeepSeek 自动生成 · 数据来源 arXiv & Semantic Scholar*
