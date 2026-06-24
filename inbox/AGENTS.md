# inbox/ · 素材流（理解世界 · 外部来的）

> 一条闭环，三个产物共用这一份 schema：
> `article → source（概括）→ 多轮讨论 → qa（用户纠结过的问答）`，沿途提炼的概念沉淀进 `tech`。
> `sources/` 只读、只做概括；深度在 `tech/`；`qa/` 记真正有价值的问答。

## 闭环总览

1. **给一篇文章 / 链接** → Ingest：打分（`rating 1-5`）、写**简短概括 + 链接**进 `sources/`，不照抄原文（全文见 frontmatter 的 `url`）。这是 Ingest **唯一**的自动产物。
2. **qa**：默认不建，仅当用户明确说「记进 qa」时才落盘（详见下）。
3. **tech**：默认不提炼，仅当用户明确说「记成 tech」时才建（详见下）。

## 链接架构（source 是中枢 · 唯一真相源）

```
tech ← source → qa
```

- source 同时链 **qa**（`qa` 字段）与**衍生 tech**（`derived`）。
- qa **只回链 source**，不链 tech；一篇文章 ↔ 一个 qa 文件。
- tech 回链 source，并与其他 tech 互链。
- `craft/` 是另一条产线，不从 source 衍生、不被 source 链接。

## 子目录（只放数据）

| 目录 | 内容 |
|-|-|
| `sources/articles/` | 素材概括 + 链接，**read-only** |
| `qa/` | 一篇文章 ↔ 一个 `<slug>-qa.md` |
| `tech/<主题>/` | 提炼后的技术概念，按主题分类 |

---

## source schema

文件名 `YYYY-MM-DD-slug.md`。frontmatter：

```yaml
---
type: source-article
title: <原标题>
url: <原文链接>
author: <作者>
created: <入库日期 YYYY-MM-DD>
rating: <1-5>
tags: [<topic>, ...]
qa: [[<slug>-qa]]              # 有 qa 时才填（1:1）
derived: [[[tech/...]], ...]   # 衍生出的 tech entity
---
```

正文（从简，不照抄原文）：`## 摘要`（3-5 句客观概括）/ `## Agent 洞察`（读后推论）/ `## 事实核查`（关键主张的佐证或反例）。存疑 / 问题不写在 source 里，要沉淀就进 qa。

---

## qa schema

**落盘时机**：默认不建，仅当用户明确说「记进 qa / 沉淀这几条」时才写——agent 不自动倒、不自动建议。价值在于"真的纠结过、想搞懂"，宁缺毋滥。

**命名**：`<对应文章 slug>-qa.md`（Obsidian 按全库文件名解析链接，加 `-qa` 后缀避免与 source 撞名）。

```yaml
---
type: qa
title: <文章标题> · 问答
created: <YYYY-MM-DD>
updated: <YYYY-MM-DD>
tags: [<topic>, ...]
source: [[<article-slug>]]   # 唯一外链：回指 source
---
```

正文一段一个问答（问题在前、结论在后）：`## Q：<问题>` / `A：<结论>`。写完在对应 source 补上 `qa: [[<slug>-qa]]`。

---

## tech schema

**落盘时机**：默认不提炼，仅当用户明确说「记成 tech / 沉淀这个概念」时才建——否则基础概念全塞进来又乱又费 token。只记真正想留的。

**分类**：`tech/<主题>/<概念>.md`，按主题分文件夹、按需新建（例：`languages/`、`os/`、`network/`、`ai/` …）。

```yaml
---
type: tech-concept
title: <概念名>
created: <YYYY-MM-DD>
updated: <YYYY-MM-DD>
tags: [<topic>, ...]
sources: [[[<article-slug>]], ...]   # 来源（可选）
links: [[[<其他概念>]], ...]          # 相关概念（可选）
---
```

正文建议：一句话定义 → 关键点 → 与其他概念的关系 → 我的应用 / 判断。
