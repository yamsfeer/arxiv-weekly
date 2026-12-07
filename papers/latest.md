# 📚 每周论文精选 · 2026年12月7日

> 共 6 篇 · AI 编码 / 编程代理 2 · LLM 应用工程 2 · Web 全栈 / 前端工程 1 · 开发者工具 / 测试 / 工程效率 1

## 1. 不要过度工程化：AI 编程智能体编写了过多代码，简短提示即可减少

**[Don't Over-Engineer It: AI Coding Agents Write Too Much Code, and a Short Prompt Reduces It](https://arxiv.org/abs/2612.04613)**

AI 编码 / 编程代理 · 2026-12-02 · 🆕 新论文 · cs.SE / cs.AI / cs.CL

将智能体生成远超需求的代码、测试、文档与重构定义为过度工程，提出 OES 指标。基于 SWE-bench Verified 的 6790 个智能体—任务对，发现该现象普遍；补丁规模为参考解 1–1.5 倍时解决率最高。简短系统提示要求最小改动、勿增测试文档等，使 14 个模型中 13 个平均 OES 降 40%，主要减少无关文件与测试代码编辑，部分输入 token 降 42%；其他基准 OES 亦降，总体解决率无显著变化。

💡 一句提示抑制过度工程，14模型验证，立即可用于agent提示

✍️ Jay Desai、Fanyou Wu、Srinivasan H. Sengamedu

[arXiv:2612.04613](https://arxiv.org/abs/2612.04613) · [PDF](https://arxiv.org/pdf/2612.04613)

---

## 2. HarnessTax：运行框架对编程智能体有多重要？

**[HarnessTax: How Much Does the Harness Matter for Coding Agents?](https://arxiv.org/abs/2612.05657)**

AI 编码 / 编程代理 · 2026-12-03 · 📊 被引 1 次（高影响 1） · cs.AI / cs.LG / cs.SE

系统研究编程智能体框架及组件对成本与成功率的影响。在四基准上评估 8 模型、3 框架，发现固定模型时框架对成功率影响小、对成本影响大，称为“框架税”。如 Claude Code 成本为 Pi 的 2.1 倍，成功率无显著差异；仅四工具的 Pi 位于成本—成功帕累托前沿。额外成本主要来自重复发送的系统提示、工具定义和上下文；启用 Codex 子智能体使成本增至 3 倍而成功率未升。

💡 系统量化harness成本差异，做agent工具者必读，结论可直接用

✍️ Melissa Z. Pan、Shuo Yang、Negar Arabzadeh

[arXiv:2612.05657](https://arxiv.org/abs/2612.05657) · [PDF](https://arxiv.org/pdf/2612.05657)

---

## 3. 我们究竟在测量什么？面向智能体基准的框架敏感性审计（HSA）

**[What Are We Actually Measuring? A Harness Sensitivity Audit (HSA) for Agent Benchmarks](https://arxiv.org/abs/2612.06911)**

LLM 应用工程 · 2026-12-04 · 🆕 新论文 · cs.AI

智能体常由单一框架下的任务成功率（TSR）评判。提出框架敏感性审计（HSA），逐次改变一个框架设置（七类 19 项），并考察 TSR 及路由、依据、验证、恢复行为。在 SOP-Bench 上测试 5 族 11 个模型，效应因模型而异：真实工具后加 30 个相似工具可使 TSR 降达 9 个百分点，打乱后达 24 个百分点。智能体常在不可知字段填值；简短重查询规则可挽回 57–70% 因空结果损失的成功率，弃权选项减少自信错答。

💡 系统性审计agent脚手架设置对成功率影响，工程落地价值高

✍️ Rohith Nama、Sai Muralidhar Jayanti、Mohammad Rostami

[arXiv:2612.06911](https://arxiv.org/abs/2612.06911) · [PDF](https://arxiv.org/pdf/2612.06911)

---

## 4. EdgeVDB：面向亚毫秒级端侧 RAG 的 324 KB 向量数据库

**[EdgeVDB: A 324 KB Vector Database for Sub-Millisecond On-Device RAG](https://arxiv.org/abs/2612.07423)**

LLM 应用工程 · 2026-12-04 · 🆕 新论文 · cs.DB / cs.AI / cs.IR

提出 EdgeVDB，一个 324 KB 开源嵌入式向量数据库，C++17 实现并具统一 C 接口，集成 HNSW、BM25 和设备间复制。在四款 Android 设备、57,638 个句向量上，以 0.994 recall@10 实现最快检索：旗舰机查询中位 0.48 ms，中端机 0.61–0.72 ms，比 hnswlib/zvec 快 1.7–2.3 倍，比 sqlite-vec 快约两个数量级。并指出仅按距离裁剪 HNSW 邻居会丢失长程链接，提出每节点一字节的低内存多样化方法。

💡 开源嵌入式向量库，端侧RAG实测数据齐全可直接用

✍️ Jigyansha Jeevan Rout、Amlan Anurag

[arXiv:2612.07423](https://arxiv.org/abs/2612.07423) · [PDF](https://arxiv.org/pdf/2612.07423)

---

## 5. BRIEF：面向基于大语言模型的程序修复的证据评估修复意图接口

**[BRIEF: An Evidence-Assessed Repair-Intent Interface for LLM-Based Program Repair](https://arxiv.org/abs/2611.38455)**

Web 全栈 / 前端工程 · 2026-11-28 · 📊 被引 1 次 · cs.SE / cs.AI

针对 LLM 程序修复意图难复用难评估的问题，提出 BRIEF：将文档、失败测试与代码上下文综合为结构化修复计划，评估器依据证据审核并精炼，仅将接受计划传给后端。在 Defects4J 的 835 个缺陷、两后端和两 LLM 上，四种配置正确修复数增加 117–197（相对提升 60.9%–333.9%），并修复 86–206 个基线无合理补丁的缺陷。结构化计划与评估精炼进一步提升修复数；多数配置成本下降，迭代均减少。

💡 外部化修复意图接口，可与自建代码修复工具直接结合

✍️ Yi Su、Zhenghang Zhao、Wei Cheng

[arXiv:2611.38455](https://arxiv.org/abs/2611.38455) · [PDF](https://arxiv.org/pdf/2611.38455)

---

## 6. AI代码审查员需要多少努力？来自Claude 5.5模型在貌似合理但错误补丁上的证据

**[How Much Effort Does an AI Code Reviewer Need? Evidence from Claude 5.5 Models on Plausible-but-Wrong Patches](https://arxiv.org/abs/2611.33639)**

开发者工具 / 测试 / 工程效率 · 2026-11-25 · 🆕 新论文 · cs.AI / cs.LG / cs.SE

AI代码审查可用努力档位权衡成本与审慎。Claude 5.5三款模型以低、中、高努力审查90个Django补丁（强化测试下55错、35对）。各模型高努力均比低努力少接受错误补丁；Opus中档在15个百分点内非劣于高档且省20%，Sonnet与Haiku中档更省但未证非劣。无档位构成强门控，均至少接受45%错误补丁。

💡 量化 AI 审查所需算力与漏检权衡，预注册且有数据

✍️ Zax Shen、Hanling Zhang、Zixu Wang

[arXiv:2611.33639](https://arxiv.org/abs/2611.33639) · [PDF](https://arxiv.org/pdf/2611.33639)

---

*由 GitHub Actions + DeepSeek 自动生成 · 数据来源 arXiv & Semantic Scholar*
