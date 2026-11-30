# 📚 每周论文精选 · 2026年11月30日

> 共 6 篇 · AI 编码 / 编程代理 2 · LLM 应用工程 2 · Web 全栈 / 前端工程 1 · 开发者工具 / 测试 / 工程效率 1

## 1. 编码智能体过度编辑多少，为何？仓库级智能体补丁中非必要编辑的实证研究

**[How Much Do Coding Agents Over-Edit, and Why? An Empirical Study of Unneeded Edits in Repository-Level Agent Patches](https://arxiv.org/abs/2611.34875)**

AI 编码 / 编程代理 · 2026-11-25 · 🆕 新论文 · cs.SE / cs.AI

智能体补丁大于开发者补丁，但大小不能说明额外编辑是否必要、类型与来源。提出DRA，将补丁块追溯至写入步骤并回退重跑测试判定必要性。分析18个模型在SWE-bench与DeepSWE上的7660条轨迹。智能体代码必要性与开发者相当；SWE-bench上约11%代码单元仍非必要，89%改变行为。建议基准报告代码必要性并采用框架级剪枝。

💡 大规模实证拆解agent多余改动，直接指导编程agent补丁质量优化

✍️ Aakash Goel、Benjamin Steenhoek、Yu Hu

[arXiv:2611.34875](https://arxiv.org/abs/2611.34875) · [PDF](https://arxiv.org/pdf/2611.34875)

---

## 2. 并行子智能体何时对编码有效？面向仓库构建的实证研究

**[When Are Parallel Subagents Effective for Coding? An Empirical Study on Repository Construction](https://arxiv.org/abs/2611.33893)**

AI 编码 / 编程代理 · 2026-11-25 · 🆕 新论文 · cs.MA / cs.AI

研究主智能体委派并行子智能体在仓库构建任务中的效果。在NL2Repo与ProgramBench上按等时间、等成本比较并做干预分析。随机任务中并行子智能体仅提升隐藏测试通过率约1–5个百分点，成本最高达3.8倍。困难任务收益较大，机制为自检、新上下文与模块化：提示先探测参考程序、定期新会话或模块化代码可复现收益。否则主要增加成本。

💡 量化并行子agent的成本收益与替代机制，可直接指导agent架构设计

✍️ Zhiheng Lyu、Chengyu Yin、Lingming Zhang

[arXiv:2611.33893](https://arxiv.org/abs/2611.33893) · [PDF](https://arxiv.org/pdf/2611.33893)

---

## 3. MultiVerse：面向框架下真实任务委派的可靠工具使用基准

**[MultiVerse: A Trustworthy Tool-Use Benchmark for Real-World Task Delegation under Harnesses](https://arxiv.org/abs/2611.37957)**

LLM 应用工程 · 2026-11-27 · 🆕 新论文 · cs.AI / cs.CL

MultiVerse是跨服务工具使用基准，在沙箱中模拟35项服务、809个工具。任务含行为指令与多轮设置，检验智能体能否向沉默用户索取缺失信息，并比较12个模型在裸框架与4种终端框架下的表现。最佳组合成功率70.0%，开源模型52.4%；29.5%多轮尝试未咨询用户；无框架始终最优。基准可区分基础设施与框架等错误。

💡 工具调用基准贴近agent落地，覆盖多harness与真实服务

✍️ Sohee Yang、Selcuk Gun、Nora Kassner

[arXiv:2611.37957](https://arxiv.org/abs/2611.37957) · [PDF](https://arxiv.org/pdf/2611.37957)

---

## 4. SkillACE：通过自适应错误分类法的细粒度智能体技能演化

**[SkillACE: Fine-Grained Agent Skill Evolution via an Adaptive Error Taxonomy](https://arxiv.org/abs/2611.37670)**

LLM 应用工程 · 2026-11-27 · 🆕 新论文 · cs.CL

技能自演化使LLM智能体无需更新参数即可积累可复用过程知识。现有方法将经验整合为单一技能或技能库，但共享技能的任务常因不同原因失败，修订会混合无关错误并相互干扰。SkillACE从失败中归纳自适应错误分类，每类配一个仅用该类失败修订的细粒度技能。四个基准上平均较无技能提升11.5分，技能可迁移至其他LLM。

💡 错误分类驱动agent技能进化，可复现且增益明显

✍️ Kangcheng Luo、Weijia Zhang、Jue Zhang

[arXiv:2611.37670](https://arxiv.org/abs/2611.37670) · [PDF](https://arxiv.org/pdf/2611.37670)

---

## 5. SecretSifter：面向实时Web流量的运行时密钥检测引擎

**[SecretSifter: A Runtime Secret-Detection Engine for Live Web Traffic](https://arxiv.org/abs/2611.28168)**

Web 全栈 / 前端工程 · 2026-11-20 · 🆕 新论文 · cs.SE / cs.CR

客户端交付的Web产物中可能嵌入凭据，形成仓库期扫描无法观察的运行时攻击面。SecretSifter开源运行时密钥检测引擎，检查实时Web流量并在凭据送达浏览器时报告。它结合格式锚定与上下文门控规则、语义键名提取、香农熵评分及CryptoJS/AES硬编码检测，提供Burp、Chrome扩展和桌面版及REST/MCP接口。在GT-198基准上默认配置召回79.8%、精确率86.8%，F1最高。检测核心以MIT许可开源。

💡 运行时密钥检测工具开源可落地，评测较完整

✍️ Hemanth Gorijala

[arXiv:2611.28168](https://arxiv.org/abs/2611.28168) · [PDF](https://arxiv.org/pdf/2611.28168)

---

## 6. 面向安全LLM代码生成的静态分析引导

**[Static Analysis Guidance for Secure LLM Code Generation](https://arxiv.org/abs/2611.26312)**

开发者工具 / 测试 / 工程效率 · 2026-11-19 · 🆕 新论文 · cs.SE

本文提出以静态分析反馈引导安全LLM代码生成：警报时回滚，将发现以注释或用户消息注入，并与迭代修复及无分析器基线比较。生成中引导成本低且有效；在RiskyPy上功能且安全程序由52.5%升至64.4%，接近最佳迭代66.2%且token不足其1/5。局部修复规则获益最大；警报冲突或需重构时不宜使用。

💡 静态分析告警注入生成阶段，低成本提升AI编码安全

✍️ Daniele Lunghi、Alberick Euraste Djiré、Zacharie Chenail-Larcher

[arXiv:2611.26312](https://arxiv.org/abs/2611.26312) · [PDF](https://arxiv.org/pdf/2611.26312)

---

*由 GitHub Actions + DeepSeek 自动生成 · 数据来源 arXiv & Semantic Scholar*
