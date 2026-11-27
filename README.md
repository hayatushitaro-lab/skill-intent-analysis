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
$skill-intent-analysis 请分析下面这条上传规则的设计意图。

只在网络超时时重试，最多重试两次。遇到权限错误时立即停止，并返回错误原因。
```

**示例输出**

> **想达成什么**
>
> 从只在网络超时时重试来看，规则希望上传有机会从短暂的网络故障中自动恢复。
>
> **想防止什么**
>
> 重试上限避免任务在持续超时时一直等待。立即返回权限错误，可以避免反复提交同一个无权执行的请求，并让用户知道该检查权限。
>
> **核心设计理念**
>
> 给可能自行恢复的故障有限的重试机会，并尽早报告需要处理的问题。
