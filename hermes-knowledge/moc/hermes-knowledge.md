# Hermes 知识管理 — 检索地图

> 知识库 `~/wiki/hermes-knowledge/` 的主题总览页。
> 最后更新：2026-12-04 | 总页面数：11

---

## 这个主题是什么

关于 Hermes Agent 知识库搭建方法、知识管理方法论、自动化工作流设计的知识集合。三篇文章构成一条从理论到实践再到原始灵感的完整链条。

---

## 我该从哪里找

**找理论框架和原则：**
- [[concepts/myknowledge-methodology|知识治理方法论]] — myknowledge-skill 的四原则四步法；**含 SECI 模型（隐性↔显性知识转化）与「思维支架」五问**
- [[concepts/ai-engineering-four-evolutions|AI工程四次跃迁]] — Prompt→Context→Harness→Loop 演进框架

**找实操落地指南：**
- [[concepts/hermes-kb-guide|Hermes 知识库搭建指南]] — 3 天搭建 Hermes 知识库的详细步骤
- [[concepts/kb-engineering-practice|知识库工程化实践]] — 目录即状态、脚本三连、三层防线

**找原始灵感和系统设计：**
- [[concepts/hermes-autocli-workflow|Hermes+AutoCLI 知识系统方案]] — 自动入库三流程的原始方案
- [[concepts/cognitive-asset-framework|认知资产库构建框架]] — Sean 七步闭环，三层架构 + 多角色 LLM

**找原理和解决方案：**
- [[concepts/ai-kb-hallucination-solutions|AI知识库幻觉原理与应对方案]] — LLM"接梗王"本质 + RAG三大陷阱 + 三套实战方案
- [[concepts/skill-engineering-methodology|Skill 工程方法论]] — Skill 验证/版本/交接四层诊断框架

**找顶层哲学与产品化：**
- [[concepts/karpathy-llm-wiki|Karpathy LLM Wiki——知识库的复利增长模型]] — LLM 是知识工程师，知识是编译一次永久复用的资产
- [[concepts/kb-productization-methodology|知识库产品化方法论]] — 从自用到开源，框架与内容分离

**找「要不要上某个新东西」的判断：**
- [[concepts/hermes-0-23-5-five-changes|Hermes 0.23.5 后的五项变化]] — 五项变化的结论层；Typed Graph（带类型的知识图谱）机制核对 + 我们暂不上的三条数据理由

---

## 三条脉络

知识治理方法论 ←理论指导→ Hermes 知识库搭建指南 ←工程化→ 知识库工程化实践
知识治理方法论 ←演进自→ Hermes+AutoCLI 知识系统方案
Karpathy LLM Wiki ←顶层哲学→ 知识库产品化方法论 ←同源→ 知识库工程化实践（Sean 系列）
认知资产库构建框架 ←同源→ 知识库工程化实践（Sean 系列：认知资产→工程实践→产品化）
Hermes 0.23.5 五项变化 ←工程化延伸→ Karpathy LLM Wiki（Typed Graph 是「有页面」到「有关系」的下一步，本库暂缓并给出前置作业）

---

## 近期变化

| 日期 | 变更 |
|------|------|
| 2026-12-04 | 扩写 [[concepts/myknowledge-methodology\|知识治理方法论]]（+徐光涛《人工智能时代的知识管理》，中国教育报 12-01 第04版，827字，6216→12384B）—— **只取两处增量**：⭐**「学习主权」**（库内零覆盖：已有提法全在回答"谁决策"，这个词回答"**谁定义方向**"，恰好补上「责任/分工/方向」三维里的第三维）+ ⭐⭐**「拿到多少 ≠ 消化多少」**（收藏时代＝以为拥有了／搜索时代＝能定位≠能使用／**AI 时代＝拿到完整答案就以为是自己知识**，三代失败合成一条链）。⚠️ **另一条主张作为反方保留**：文章称"独立封闭的个人知识库正在失效"，本页明确**不同意**（独立是所有权、封闭是结构；真正的病因是没有输出而非独立；"开放生态"全文无操作路径）——**不因作者是教授就默认他对** |
| 2026-11-30 | 入库《Hermes 0.23.5 后的五项变化》——今日头条 / 老年人学AI。只收结论层（5 条），增量在**第三节的判断**：核对上游 `§4 Typed Graph` 与 `references/typed-graph.md` 机制后，判本库**现在不上图谱**（实体页仅 1、comparisons 0、tags 粗到无法做 From/To 校验），前置作业改为「补实体页 + 给 cases 加结构化字段」；同时记下本地 skill 标 2.2.0 但内容不含该章节 |
| 2026-09-29 | **追加 SECI 模型 + 「思维支架」五问** 至 [[concepts/myknowledge-methodology|知识治理方法论]]（萃取自 AI4KIDs《云笔记赋能教师个人知识管理》，仅取理论内核，工具层未入库）；同时修复索引漂移（计数 5→10、MOC 补全 5 页、清除 🟢 与转义污染） |
| 2026-07-08 | 入库《Karpathy LLM Wiki——知识库的复利增长模型》——今日头条，Karpathy 三层架构+三大操作+知识复利理念 |
| 2026-07-08 | 入库《AI知识库幻觉原理与应对方案》——人人都是产品经理，LLM原理+RAG三大陷阱+三套方案 |
| 2026-06-02 | 知识库创建，3 篇原文 + 3 个概念页 |
| 2026-06-02 | 从 ai-education 迁移至此（因不属于 AI+教育领域） |
| 2026-06-02 | 补充 wikilinks 互链 + MOC 检索地图 |