# Wiki Log — Hermes 知识管理工作流

## [2026-06-02] create | 知识库初始化
- 创建 SCHEMA.md、index.md、log.md
- 录入 3 篇原文 + 3 个概念页

## [2026-06-02] move | 从 ai-education 迁移至此
- 因不属 AI+教育领域，从 `~/wiki/ai-education/` 迁移至本目录
- 补充 [[wikilinks]] 互链
- 创建 moc/hermes-knowledge.md 检索地图
- 升级 index.md 为表格引用格式

## [2026-07-04] ingest | 《Skill 验证、版本与交接》
- 保存原文 raw/articles/skill-verification-handover.md
- 创建概念页 [[concepts/skill-engineering-methodology|Skill 工程方法论]]
- 关联 [[concepts/hermes-kb-guide]]

## [2026-07-08] ingest | AI知识库幻觉原理与应对方案
- 来源：人人都是产品经理（邹叔），头条原文
- 保存原文 raw/articles/2026-07-08-ai-kb-hallucination-analysis.md

## [2026-07-04] ingest | 《从囤积到经营：认知资产库构建》
- 保存原文 raw/articles/from-hoarding-to-cultivating.md
- 创建概念页 [[concepts/cognitive-asset-framework|认知资产库构建框架]]
- 关联已有 3 篇概念页（[[wikilinks]] 已补充）

## [2026-07-04] ingest | 《AI工程的第四次跃迁》
- 保存原文 raw/articles/ai-engineering-four-evolutions.md
- 创建概念页 [[concepts/ai-engineering-four-evolutions|AI工程四次跃迁]]
- EXTEND——与 [[concepts/loop-engineering-framework|循环工程框架]] 形成互补
- 创建概念页 [[concepts/ai-kb-hallucination-solutions|AI知识库幻觉原理与应对方案]]
- 核心内容：LLM"接梗王"本质 → 文档切块上下文断裂 → 三套实操方案对比 → 数据外挂法提升准确率至95%
- 关联：[[concepts/myknowledge-methodology]] [[concepts/hermes-kb-guide]]

## [2026-07-08] ingest | Karpathy LLM Wiki——知识库的复利增长模型
- 来源：今日头条 / AI架构之家，介绍 Karpathy LLM Wiki 理念
- 保存原文 raw/articles/2026-07-08-karpathy-llm-wiki.md
- 创建概念页 [[concepts/karpathy-llm-wiki|Karpathy LLM Wiki——知识库的复利增长模型]]
- 核心框架：三层架构（Raw→Wiki→Schema）→ 三大操作（Ingest→Query→Lint）→ 知识复利闭环
- 本知识库定位：LLM Wiki 提供理论顶层设计，与已有实操方案互补
- 关联：[[concepts/myknowledge-methodology]] [[concepts/hermes-kb-guide]] [[concepts/ai-kb-hallucination-solutions]]

## [2026-09-29] extend | 追加 SECI 模型至「知识治理方法论」（方案 A）
- 来源：微信公众号「AI4KIDs」《云笔记赋能教师个人知识管理》（2025-05-31，源自杭州市 2019 年教师现代教育技术小课题 19X17004）
- **评估结论：不整篇入库**——工具层落点是"云笔记"（印象笔记/有道云笔记），**全文无一次提到 AI**，已被当前"AI+知识库"实践超越；且 采集→组织→深化→应用 循环与本库已有内容重叠
- **执行方案 A（萃取增量）**：
  - 追加 **SECI 模型**（野中郁次郎：隐性↔显性知识四象限——社会化/外在化/组合化/内在化）至 [[concepts/myknowledge-methodology|知识治理方法论]]
  - 建立理论关联：本库"持续编译"原则本质是**最大化「外在化」与「组合化」**（碎片盒捕获隐性经验 → wiki 结构化组合 → Agent 萃取）
  - 追加 **「思维支架」五问**（提炼/联结/批判/迁移/元认知）
  - 保存溯源 raw：raw/articles/2026-05-31-yunbiji-teacher-pkm.md（frontmatter 标注"仅萃取 SECI 模型，未整体入库"）
- **顺带修复本库索引漂移**（发现时已严重：计数停在 5，实际 10 页）：
  - index.md：计数 5→10；补录遗漏 raw（kb-engineering-practice）；清除 6 处 `🟢` 污染 + 2 处转义残留（`\|`）
  - moc/hermes-knowledge.md：计数 5→10；「我该从哪里找」从 5 页补全至 10 页；「三条脉络」更新（补 Sean 系列与 Karpathy 脉络）

## [2026-10-26] distribute | 碎片摘录集分拣：知识库建设主题并入 4 页
- 素材：`#人机共生的知识库构建之路.txt`，raw 存档 `raw/articles/2026-10-26-fragments-kb-construction.md`（6089B，真实 sha256）
- **4 页追加**：
  - [[concepts/karpathy-llm-wiki]] 加 **「LLM 的角色是图书管理员，不是拆装工」**:知识库应是**人读人写的 Wiki,而不是机器切碎的数据**;AI 是**图书管理员**(整理/关联/维护),不是每次现拆现装;四行对照表(拆装工 vs 图书管理员)
    - ⭐ "图书管理员比程序员更能说明问题:程序员写新代码,图书管理员**不写书,只让已有的书好找、好放、不重、不缺**"
  - [[concepts/cognitive-asset-framework]] 把原 3 行「多角色LLM」**展开为完整章节**(三阶段×做什么×对应 Karpathy 的 Ingest/Lint;**指出"讨论层"是 Karpathy 原框架没有的扩展,正是把 AI 从维护工具变成思维伙伴的关键一步**)
    - 新增 **「从工具到智能体」认知跃迁**:当工具解决问题="有没有知识"(存量)→ 当智能体解决="知识有没有用有没有长"(增量与质量);AI 比喻从**仓库**变成**专家+管家**;**"抛弃软件应用思维,拥抱AI伙伴"**
    - 新增 **「我」不是缺位而是在场**:AI 承担整理关联巡检→人承担"值不值得要/认不认同";**证据=入库请求从"xx,入库"变成"xx,判断入库价值"(人从搬运工变守门人)**
    - 新增 **「让AI定期评价你」**:工作流水帐挪飞书+每日反思 → AI 提炼工作情况提建议;**把反思从靠自觉变成有外部观察者**
  - [[concepts/myknowledge-methodology]] 加 **反面:收藏模式的四种失败** — ①**认知流畅性错觉**("点下收藏那一瞬间,大脑给你快感,好像知识已经是你的了")+**"只拿了个压缩包,根本没解压"** ②**数字骨灰** ③**知道在哪而非知道是什么** ④**"互联网抹平的是信息差,不是知识差,更不是能力差"**(三层差分表)
    - 同页加 **对策:让"待读"有压力**(书签栏挂高高的→每天必看→产生压力;⭐**不是靠自律,是靠环境设计**)
  - [[concepts/skill-engineering-methodology]] 加 **⭐⭐真正的提效=把经验沉淀为Skill**:"真正的提效,不是写更多Prompt,而是把经验沉淀为Skill"/"AI时代的核心竞争力,是把重复劳动变成**数字资产**的能力";六维对照表;**关键差别在"是否可积累"——效率提升是一次性的,资产是可以反复生息的**;判断标准=**这件事我是不是第二次做了?**

## [2026-11-30] create | 入库《Hermes 0.23.5 后的五项变化》
- 来源：今日头条 / 老年人学AI（2026-11-28 发布 0.23.5，文中变化截至 11-29 凌晨），原文全文存入 raw/articles/2026-11-30-hermes-0-23-5-five-changes.md（13080B，真实 sha256）
- 分级：B 级——只收结论层（五项变化各一句 + 影响谁），不抄全文；增量在**第三节的判断**
- 核对：上游 `optional-skills/research/llm-wiki/SKILL.md` 含 `§4. Typed Graph (opt-in)` + `references/typed-graph.md`（relations 字段带 rel/to/source/evidence/since，证据硬门槛，合并需批准）；**本机同名 skill 标 version 2.2.0 但内容不含该章节**
- 判断：本库（ai-education）**现在不上图谱**——entities 仅 1、comparisons 0、tags 粗到无法做 From/To 校验、高频需求是 1–3 页内综合成文而非多跳
- 前置作业改为：补实体页 1→15+ / 补对比页 / 给 cases 加结构化字段（同日已在 ai-education 执行）
- 关联：[[concepts/karpathy-llm-wiki]] [[concepts/skill-engineering-methodology]] [[concepts/kb-engineering-practice]]

## [2026-12-04] ingest | 人工智能时代的知识管理（徐光涛，中国教育报 2026-12-01 第04版）
- **触发**：刘老师发纯链接 → 评估后拍板 **A 案**
- **体裁**：署名评论短文，**正文仅 827 中文字**；第04版「智慧教育」有多篇，这是单篇非整版
- **处置**：**不新建页**，并入 `concepts/myknowledge-methodology`（6,216 → **12,384B**）
- **raw**：`raw/articles/2026-12-01-jyb-ai-era-knowledge-management.md`（3,328B，sha256 `117ecfc8…` 已独立复算校验）
- **抓取**：paper.jyb.cn 必须 curl（IIS 老 SSL），UTF-8；正文在 `id="ozoom"` 内，止于 `SourcePh`

### 按 A 执行时的实际取舍：只取三分之一
本篇的三条转向里，**两条库内已有更强的版本**，因此**不做全文转述**：
| 文章说法 | 库内更强的地方 | 处理 |
|---|---|---|
| 静态知识 → 人机协同动态认知（"人定目标/AI加工/人决策"） | `ai-integration-when-to-add` 给了可执行判断条件 | 只记一句"它存在" |
| 被动接收 → 批判性意义建构（"校验辨析、过滤拆解融合"） | `content-verification-evaluation-guide` 拆成四个可观测动作 + 三级量规 | 只记一句"它存在" |
| 封闭个体建构 → 开放知识生态共生 | —— | ⚠️ **作为反方意见保留** |

### 两处真增量
1. ⭐ **「学习主权」**（库内零覆盖）。价值在于：库内已有提法（教师主导／人类主导／最终决策底线／功能性支持非主体性责任）**全在回答"谁决策"**；这个词回答 **"谁定义方向"**。补上「责任 / 分工 / **方向**」三维里一直空着的第三维。已接到框架指标 12「创新发展思维」。
2. ⭐⭐ **「拿到多少 ≠ 消化多少」**。把它放进本页已有的"收藏模式四种失败"链条，成为**第三代**：
   - 收藏时代 = 收藏了以为拥有了（失败一 认知流畅性错觉）
   - 搜索时代 = 能定位≠能使用（失败三 知道在哪）
   - **AI 时代 = 拿到完整答案就以为是自己知识**（新增）
   > **AI 把前两代失败合并了**：前两代至少还得自己读、自己拼；AI 直接给成品，于是"拿到"和"消化"第一次**看起来完全一样**。

### ⚠️ 一处明确的不同意（已写进页里，不悄悄抹掉）
文章称"传统个人知识管理倾向于搭建**独立、封闭**的个人知识库……需要主动融入开放的知识生态"。三条理由反对：
1. **「个人」≠「封闭」**：本库就是独立个人库，但有 raw 原文层、双向链接、作者索引、跨库关联。**独立是所有权，封闭是结构。**
2. **病因归错了**：真正让知识库失效的不是"独立"，是**没有输出**。文章自己后半句说"公开发表的思考"——那是输出的问题，不是结构的问题。
3. **「开放生态共生」全文无任何操作路径**：没说参与什么、怎么参与、谁组织、成本多少。**是主张，不是方法。**
> 处理：作为反方意见保留，不作为结论；不因作者是教授就默认他对。

### 双向关联
- `cognitive-asset-framework` ← **两页对照读**：那页主张"建自己的认知资产库"，本篇恰好质疑这条路
- `content-verification-evaluation-guide`（ai-education）← 本页讲"为什么必须内化"，那页讲"怎么看出内化了没有"
- `national-ai-literacy-framework-2026`（ai-education）← 学习主权 ↔ 指标 12

### 局限（已写进页里）
827 字无数据无案例无操作路径；作者视角偏高等教育与教师教育，"学生把 AI 材料当自己知识"未说明学段；"开放生态"最空；**没有回答学校/教研部门该做什么**（是写给学习者的）
