# craft/ · 个人工程经验

> 用户本地实践沉淀的做法：不来自外部文章、不连 source。用户给一份草稿，Agent 提炼成一条自包含的经验。

## 落盘时机（手动）

只有用户明确说「沉淀进 craft / 记成一条做法」时才写，agent 不自动提炼。每次记录或升级都在对话里告知用户。

## 怎么写

一个场景一条，放 `craft/practices/`。正文：背景 → 做法 → 适用边界 → 证据。

```yaml
---
type: craft-practice
title: <实践名>
created: <YYYY-MM-DD>
updated: <YYYY-MM-DD>
confidence: <emerging|established|validated>   # 想法 → 印证过 → 已内化
tags: [<topic>, ...]
---
```
