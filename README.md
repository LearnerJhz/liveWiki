# liveWiki · 上手指南

一个**人机双读、零依赖**的个人知识库：内容只是 Markdown + `[[wikilink]]`，由
**Agent** 作为操作中枢、**Obsidian** 作为人侧界面、**Git** 做版本与同步。灵感来自
Andrej Karpathy 的 LLM Wiki 理念。

核心思路是**写入侧摊销**：在写入时就把工作做完（提炼、交叉引用、矛盾标注），查询时
直接消费"熟"的知识——和 RAG 在查询时现切的思路相反。

本文档讲**怎么从零搭起来**。搭好之后日常怎么用（Ingest / Query / Lint），由仓库根目录
的 `AGENTS.md` 在每次会话自动加载，无需记忆。

---

## 一、准备软件环境（一次性）

三件套，缺一不可：

### 1. Git（版本 + 同步）

```bash
# macOS：自带或 brew install git
git --version            # 确认已安装
git config --global user.name  "你的名字"   # 首次使用配置一次
git config --global user.email "你的邮箱"
```

知识库就是一个普通 git 仓库，提交历史就是你的"成长记录"。要多端同步，推到任意
远程（GitHub / 私有仓库均可）即可。

### 2. Obsidian（人侧界面）

到 [obsidian.md](https://obsidian.md) 下载安装。**不需要任何插件、不需要账号**——
它只是一个把文件夹当 vault 来渲染 Markdown 和 `[[wikilink]]` 的本地编辑器。

> 关于 `.obsidian/` 文件夹：它是 Obsidian 打开某个文件夹作为 vault 时自动生成的
> 配置目录。本仓库的 `builder.sh` 已**预先种好一份最小配置**（反向链接 / graph /
> 全局搜索 / properties 开箱即用，并开启重命名时自动更新 `[[wikilink]]`），所以你
> 打开就能用，不用手动调。其中 `workspace.json`（窗口布局，每台机器各异）已被
> `.gitignore` 忽略，不进版本库。

### 3. 一个能自动加载 `AGENTS.md` 的 Agent（操作中枢）

例如 **Cursor** 或 **Claude Code**。它进入仓库时会自动读取根目录 `AGENTS.md`，
从而知道这套库的 schema 与三个动词工作流。

> 可移植性：内容是纯 Markdown，与任何工具无关。唯一与工具相关的，是**谁自动加载
> `AGENTS.md`**。Claude Code 把 `AGENTS.md` 复制/软链为 `CLAUDE.md` 即可；其他壳层
> 直接让它"先读 `AGENTS.md`"，或改名成该工具的约定文件名。

---

## 二、一键搭建

新建一个空文件夹，把脚本指过去即可：

```bash
# builder.sh 在 skill/liveWiki-builder/ 下
./skill/liveWiki-builder/builder.sh ~/my-wiki
```

脚本做三件事（确定性产出，不依赖任何外部文件，换台机器也能跑）：

1. 建好目录骨架（`inbox/` `craft/` `thoughts/` `logs/` `memory/` …）+ `.gitkeep`；
2. 写入各级 `AGENTS.md` 与框架文件（内容内嵌在脚本里，逐字复刻）；
3. 预置 `.obsidian/` 最小配置，并把本 skill 原样复制进 `<目标>/skill/`（自带
   builder，可在任意机器上再生）。

> 不传目录则默认建在 `./liveWiki`。

---

## 三、收尾

```bash
cd ~/my-wiki
git init && git add -A && git commit -m "init liveWiki framework"
```

然后：

- **Obsidian**：File → Open vault → 选 `~/my-wiki`。反向链接面板、graph view 直接可用。
- **Agent**：用 Cursor / Claude Code 打开 `~/my-wiki`，`AGENTS.md` 自动加载，开始对话。

试一下闭环：丢一篇文章链接给 Agent 说"Ingest 这篇"，它会打分、写简短概括进
`inbox/sources/`、更新 `index.md` 与 `logs/`。这条跑通，整套就活了。

---

## 四、日常三个动词（搭好后由 `AGENTS.md` 驱动，这里只是速览）

| 动词 | 触发 | 行为 |
|-|-|-|
| **Ingest** | 丢入文章 / 书 / 笔记链接 | 打分 → 简短概括进 `inbox/sources/`（只读，不照抄原文）→ 更新 `index.md` / `logs/`。source 是唯一自动产物；`qa` / `tech` 仅在你明说时才落盘。 |
| **Query** | 提问 | 先读 `AGENTS.md` 与 `index.md`，再顺 `[[wikilink]]` 深读相关 entity 后作答。 |
| **Lint** | 定期（建议每月） | 扫断链、查重、补 frontmatter、标矛盾，把稳定结论提炼进 `memory/USER.md`。 |

`craft/`（个人工程经验）是另一条产线，只在你明说"沉淀进 craft"时手动落盘；`thoughts/`
是低摩擦捕获区，记录即可。细节见各目录下的 `AGENTS.md`。

---

## 五、定制化（skill = 你的偏好层）

`skill/liveWiki-builder/` 不只是 builder，它也是这套库的**定制化场景层**：把"用户偏好
怎么用这套库"沉淀在这里，让任意 Agent 进来都按你的习惯走。

- 已有：**低摩擦行写入**——一句话、一行即可入库，不强求结构（见 `thoughts/`、`todo.md`、
  `logs/` 的单行写法）。
- 待建（交给 Agent 发挥）：其他个性化工作流随用随加。把你反复出现的用法描述清楚，
  让 Agent 把它固化进 `SKILL.md` / `templates.md`，下次自动复用。

## 实际操作示范
直接在对话里说人话就行，比如：

「这篇文章看下 https://… 」→ 触发 Ingest  
「刚那篇里关于 X 的，记进 qa」→ 落一条问答  
「把 RAG 这个概念记成 tech」→ 建一个 tech-concept  
「我刚踩的这个坑沉淀进 craft」→ 记一条工程经验  
「random 想法：…」→ 低摩擦扔进 thoughts/  
「lint 一下」→ 月度维护  