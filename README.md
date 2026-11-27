# Skill Intent Analysis

`skill-intent-analysis` 帮你分析复杂 skill、提示词或脚本背后的设计意图。它把分散的规则归纳成几个核心决策，解释这些决策要解决什么问题、要防止哪些具体失误，以及它们背后的共同原则。

分析会简短引用关键条款，并在行文中区分原文明确表达的意图和根据规则推断的意图。完整指令见 [SKILL.md](SKILL.md)。

## 安装到 Codex

用 Git 把仓库克隆到个人技能目录 `~/.agents/skills/skill-intent-analysis`。这样可以在不同项目中使用同一个 skill。

**macOS / Linux**

```bash
mkdir -p "$HOME/.agents/skills"
git clone https://github.com/hayatushitaro-lab/skill-intent-analysis.git "$HOME/.agents/skills/skill-intent-analysis"
```

**Windows PowerShell**

```powershell
$skillRoot = Join-Path $HOME '.agents/skills'
New-Item -ItemType Directory -Path $skillRoot -Force | Out-Null
git clone https://github.com/hayatushitaro-lab/skill-intent-analysis.git (Join-Path $skillRoot 'skill-intent-analysis')
```

安装后，`SKILL.md` 应位于 `~/.agents/skills/skill-intent-analysis/SKILL.md`。如果列表里没有出现这个 skill，重启 Codex。 [Codex 技能文档](https://learn.chatgpt.com/docs/build-skills#where-codex-loads-local-skills)

## 使用

在 Codex 中选择 `skill-intent-analysis`，然后贴上待分析的内容，或给出 Codex 能读取的文件路径。在 Codex CLI 或 IDE 扩展中，可以输入 `$` 并选择该 skill。 [Codex 技能调用说明](https://learn.chatgpt.com/docs/build-skills#how-chatgpt-and-codex-use-skills)

## 简单例子

**输入**

```text
分析一下skill-intent-analysis 这条skill的意图
```

**回答**

这条 skill 的核心意图，是让 AI 从一堆规则里还原作者做过的几个关键判断。读完分析，用户应该能说清楚：这些规则为什么会一起出现，它们在保护什么？

### 想达成什么

把分散的步骤、分支和禁令归并到它们共同服务的设计决定上。一条规则单看可能只是格式要求，几条放在一起才看得出作者在意什么。比如，这条 skill 要求先读完整份材料，又要求合并重叠规则，说明它希望 AI 先看出规则之间的关系，再决定哪些细节值得讲。

它把「想达成什么」和「想防止什么」分开，是为了让读者同时看到设计的收益和代价。前者解释作者想让什么发生，后者追问少了某个约束，具体会在哪里出错。

### 想防止什么

- **把分析写成规则复述。** 逐条解释能让人知道每条规则怎么用，却容易漏掉多条规则在解决同一个问题。
- **把具体判断压成空话。** 它特意点名「提高可靠性」这一类表述。压缩之后，读者仍然要能说出哪里会出错、哪条规则在应对它，以及哪些取舍需要单独保留。
- **把文本线索写成作者的真实心理。** 它允许从防护条款推断作者可能在担心什么，要求推断有文本依据。条款能提供线索，作者是否亲历过某种失败仍需额外证据。

### 核心设计哲学

把规则当作设计判断留下的证据，用最少的概括保留真正影响行为的取舍。
