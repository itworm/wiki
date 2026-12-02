---
title: Hermes 0.23.5 后的五项变化——以及「带类型的知识图谱」该不该上
created: 2026-11-30
updated: 2026-11-30
type: concept
status: current
objects:
  - Hermes Agent 0.23.5
  - llm-wiki 2.2.0（Typed Graph 模式）
  - dynamic-workflow 2.1.0
  - 微信/钉钉/企业微信插件化
---

# Hermes 0.23.5 后的五项变化——以及「带类型的知识图谱」该不该上

> 只记结论，不抄全文。原文见 [[raw/articles/2026-11-30-hermes-0-23-5-five-changes|今日头条 / 老年人学AI]]（2026-11-28 发布 0.23.5，文中变化截至 11-29 凌晨）。
> 本页的增量不在「Hermes 又更新了什么」，在**第三节**——把这五项放进我们自己这套库的条件里判断，哪些立刻可用、哪些现在不能上。

---

## 一、五项变化的结论层

| # | 变化 | 一句话结论 | 影响谁 |
|---|---|---|---|
| 1 | llm-wiki 2.2.0 增 `Typed Graph`（可选） | 关系要有类型、指向、来源、原文证据；可带 `since` 时间；重复实体先提候选再合并 | 已积累长期专题库的人 |
| 2 | dynamic-workflow 2.1.0 | 三条分工规则：无依赖就并行 / 需全局理解的任务留一个总负责人 / 不可逆操作前交人确认 | 用多 Agent 处理大批资料的人 |
| 3 | `/mute 30m\|2h\|1d` | 静音期新消息在**网关层拦下、不进模型**，所以不产生推理消耗；可跨网关重启保留 | 把 Hermes 接进工作群的人 |
| 4 | 缓存 live / cold 状态 + `/usage` | 用来看长对话为什么贵；作者明确反对「为保温缓存而制造请求」 | 长会话用户 |
| 5 | 微信/钉钉/企微迁出核心 | 微信=官方插件；钉钉、企微=Labs 社区层级，**不承诺持续修复** | 靠聊天入口跑日常业务的人 |

第 2 条的判据值得单独记：**分工本身有成本**（分发背景、检查结果、处理冲突），并行省下的时间要先覆盖这部分才算净赚。所以先问「任务能不能干净地切开」，再决定开几个 Agent。

第 5 条对我们基本无感——微信入口已停用，只剩 QQ + WebUI。真要重启微信入口，安装命令是 `hermes plugins install weixin`，但要接受它归 Hermes 官方插件（比 Labs 强一档，仍是可撤的）。

---

## 二、Typed Graph 的机制（核对过源码，不是照抄文章）

上游 `optional-skills/research/llm-wiki/SKILL.md` 有 `§4. Typed Graph (opt-in)`，配套 `references/typed-graph.md`，落地方式：

1. **先写能力问题（competency questions）**，5–10 个 —— 它们是规格，也是验收用例。
2. `SCHEMA.md` 加 `## Relations` 段：关系名 / From 类型 / To 类型 三列，规则是**精确动词**（`ACQUIRED`、`CITES`），不许 `RELATED_TO`；类型必须用现有 taxonomy 的 tag。
3. 页面 frontmatter 增可选字段：
   ```yaml
   relations:
     - rel: ACQUIRED
       to: "[[target-company]]"
       source: raw/articles/xxx.md
       evidence: "原文里断言这条关系的那一句"
       since: 2026-03-03
   ```
4. **证据硬门槛**：原文没断言就不许记 —— 「两人在同一篇文章里出现」不等于关系。抽查精度目标 90%，低于就返工。
5. **别名合并不自动做**：先提候选（同名同类型 + 共享邻居），人批了才合。

四条硬约束：**逐库 opt-in**（SCHEMA 没有 `## Relations` 段就等于没开）、**附加式**（不动已有 wikilink）、**合并与批量改写必须批准**、**不做存量回填**。

---

## 三、⭐ 我们的判断：现在不上，但把它当前置作业清单

### 一个必须先说的事实

本机 `~/.hermes/skills/research/llm-wiki/SKILL.md`（2026-07-02 安装）frontmatter 标 `version: 2.2.0`，但**全文没有 Typed Graph 章节，也没有 `references/typed-graph.md`**。版本号对得上、内容是旧的。要用得先重装；`hermes skills list` 的 index-cache 也是 11-11 的，不反映这次更新。

### 三条理由（带数据）

1. **实体基数不够。** `~/wiki/ai-education` 237 个 md：concepts 92、cases 29、raw 103，而 **entities 1 个、comparisons 0 个**。图谱最核心的两台机器（实体规范名、别名合并）几乎没有承载体。
2. **问题类型不匹配。** skill 自己写的 scope test：关系查询/多跳提问才划算，单页检索就别上。我们的高频需求是「写讲义 / 评课例 / 判入库价值」，都是 1–3 页内综合成文，不是沿关系链跳三次。
3. **tags 撑不起 domain/range 校验。** 库里 tags 现状：`ai` 89 次、`education` 86 次、`practice` 47 次，混着中文 `教学设计`/`框架`。粗到这个程度，做 From/To 校验就是垃圾进垃圾出。**要上图谱，前置是把 tags 变成类型体系**，那是另一个更大的活。

### 真正该先做的两件事

| 顺序 | 动作 | 现状 |
|---|---|---|
| 1 | **补实体页** 1 → 15+（政策文件、机构、区域、持续出现的作者） | 全库只有 1 个（`ai-education/entities/liuxin-teaching-design.md`） |
| 2 | **补对比页** 0 → 若干（同类工具/同类课例横向比） | 空 |
| — | 轻量替代：给 cases 加 `methods` / `tools` / `policy_basis` 三字段（见 [[concepts/kb-engineering-practice]] 的「结构即查询」思路） | 2026-11-30 起执行 |

**判断要点**：图谱是给「关系本身就是数据」的领域用的（公司-产品-模型）。教育教研库的资产是**判断与课例**，不是关系网；多跳需求存在但低频，用 frontmatter 结构化字段 + 反查脚本能拿到八成收益，零维护税。

---

## 四、未验证项（据实标注）

- 上游 Typed Graph **未在本机运行过**，上述机制读的是 GitHub `main` 上的 SKILL.md 与 references，不是实测。
- 文章说 0.23.5 是「发布后主分支变化」，**本地版本号未核对**（本机在跑的 Hermes 版本与这五项是否都已落地，我没查）。
- `/mute` 的「网关层拦下不计费」是文章说法，未实测。

---

## 五、关联页面

- [[concepts/karpathy-llm-wiki|Karpathy LLM Wiki]] — 本页第 1 条是它的工程化延伸：从「有页面」到「有关系」
- [[concepts/skill-engineering-methodology|Skill 工程方法论]] — 第 2 条的三条分工规则属于同一层：Skill 指导层更新，不动运行时
- [[concepts/kb-engineering-practice|知识库工程化实践]] — 结构即查询：先把字段定死，再谈图谱
- [[concepts/ai-engineering-four-evolutions|AI工程的四次跃迁]] — Prompt→Context→Harness→Loop，Typed Graph 属 Context 层
