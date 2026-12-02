# 案例页结构化字段与反查（cases 三字段 + research_basis）

> 建立日期：2026-11-30｜维护脚本：`~/.hermes/scripts/wiki_case_relations.py`
> 目的：让「某种方法/某个工具/某份政策，被哪些课例用过」这类**跨页查询**不用临时 grep，一条命令出结果。
> 这是 [[../concepts/…|graph-mode]] 的低成本替代：不上知识图谱，只把关系写成可查询的字段。

---

## 一、字段定义（写在 `cases/**/*.md` 的 frontmatter）

| 字段 | 含义 | 取值规则（只有两种证据来源，不猜） |
|---|---|---|
| `methods` | 方法 / 框架 | 正文里指向 `concepts/` 且 scope ∈ {practice, theory} 或带教学法标签（lesson-design、教学设计、pbl、evaluation…）的 wikilink |
| `tools` | 工具 / 平台 | ① 指向 scope=product 或 tags 含 product/tool/ai-agent 的页面；② 正文**字面出现**的具名产品（脚本内置 `TOOL_NAMES` 表，命中记原词，不造链接） |
| `policy_basis` | 政策依据 | ① 指向 scope=policy 或 tags 含 policy 的页面；② 正文出现「《…教育…规划/意见/通知/纲要/办法/指南/标准/方案…》」式文件名 |
| `research_basis` | 研究/报告依据 | 其余指向 `concepts/` 的报告、综述、认知分析页——**只给"凭什么这样说"，不给做法，所以不与 methods 混用** |

写法示例：

```yaml
methods:
  - "[[concepts/dick-carey-evidence-chain]]"
tools:
  - "即梦"
policy_basis:
  - "《教育强国建设规划纲要（2024—2035年）》"
research_basis:
  - "[[concepts/oecd-digital-education-2026]]"
```

**硬规矩**：证据不足就留空，不写 `key: []`。空字段不是缺陷，是「这页还没内容」的可见标记。

---

## 二、反查（不用装插件）

```bash
# 某个方法被哪些课例用过
python3 ~/.hermes/scripts/wiki_case_relations.py --lib ai-education --query methods

# 某个工具出现在哪些课例
python3 ~/.hermes/scripts/wiki_case_relations.py --lib ai-education --query tools

# 只看含关键词的一类
python3 ~/.hermes/scripts/wiki_case_relations.py --lib ai-education --query methods --keyword 苏格拉底

# 重新扫描并写入（幂等：字段已存在则覆盖为最新扫描结果）
python3 ~/.hermes/scripts/wiki_case_relations.py --lib ai-education            # 预演
python3 ~/.hermes/scripts/wiki_case_relations.py --lib ai-education --apply    # 写入
```

**增量入库后必做**：新案例页写完后跑一次 `--apply`，字段自动补上；页面正文补了新链接也跑一次。
**新工具名要加进脚本的 `TOOL_NAMES` 列表**——这是唯一需要手工维护的地方。

---

## 三、Obsidian Dataview（装了插件再用）

```dataview
TABLE methods, tools, policy_basis, research_basis
FROM "cases"
WHERE scope
SORT file.name ASC
```

按方法反查（对任意方法页通用，把 `dick-carey-evidence-chain` 换掉即可）：

```dataview
LIST
FROM "cases"
WHERE contains(methods, [[concepts/dick-carey-evidence-chain]])
```

工具点名：

```dataview
TABLE tools
FROM "cases"
WHERE contains(tools, "即梦")
```

---

## 四、当前覆盖率（2026-11-30 首次扫描）

- 案例页 25 个，可落字段 **41 条**，已写入 **9 个文件**
- **16 个空壳页**：正文只有基本信息+摘要+关键词，无 wikilink、无工具名、无政策引用 —— 字段自然为空

空壳页清单（补内容后才会有字段）：
ai-grading-system、digital-footprint-analysis、edu-doc-management-ai、english-writing-diagnosis、mental-health-monitor、primary-oa-platform、poetry-image-review、boat-building-ai、calendar-secret-ai、english-words-ai、forest-english-ai、fraction-addition-ai、graph-rotation-ai、paper-green-ai、tree-planting-ai、water-saving-ai

> ⚠️ 这批是**旧有欠账**，不是本次字段方案的缺陷：8 个文件 600–900 字节，只有 school/teacher/摘要/关键词四段。它们对任何查询手段（含知识图谱）都不可见。
> 判断：**先把这 16 页补到含 3 条以上 wikilink 的长度，再谈覆盖率**。

---

## 五、关联

- 判断依据与取舍记录：`hermes-knowledge/concepts/hermes-0-23-5-five-changes.md`（为什么暂不上 Typed Graph）
- 治理规范：[[wiki-harness]]、[[wiki-governance]]
