---
name: skill-intent-analysis
description: Reverse-engineer the underlying design intent and author motivations of a complex skill, prompt, or script. Use when the user asks to analyze a skill's intent (意图识别), uncover the author's original ideas (初衷/出发点), distill what a skill aims to achieve or prevent (要达成什么、要防止什么), or strip away implementation details to understand why a skill was designed the way it was.
---

# Skill Intent Analysis

Strip away step-by-step procedures and implementation details to reveal the few core ideas driving a complex skill, prompt, or script.

## Core Principle

Complex rules, branches, and guardrails are only the *how*; behind them usually sit a small number of real motivations, the *why*. Read the whole artifact first, compress scattered or derived rules into root design decisions, and explain the author's thinking like an experienced peer rather than a compliance auditor.

## Output Structure

Organize the analysis into three clear parts. Merge overlapping rules so the reader gets the big picture at a glance, without flattening genuinely distinct trade-offs into vague labels like "improve reliability":

1. **What It Aims to Achieve**: Distill the core problems the artifact exists to solve and the outcomes it enables.
2. **What It Aims to Prevent**: Group defensive rules, prohibitions, and edge-case handlers into concrete failure modes, misconceptions, or real-world pitfalls the author is guarding against.
3. **Core Design Philosophy**: Close with a single, sharp sentence capturing the overarching principle behind the entire artifact.

Let the material determine the number of points. When a safeguard overlaps with a goal, include it in the prevention section only if it reveals a concrete pitfall the reader has not already seen.

## Writing Guidelines

- **Prioritize insight over walkthroughs**: Explain *why* a group of rules exists; cite concrete clauses or tool names only briefly when they anchor a point.
- **Stay honest without clutter**: Distinguish naturally in prose between what the text explicitly states and what you infer from its guardrails (e.g., "from X, the author is likely guarding against Y"). Never attach robotic tags like `[stated]` or `[inferred]`. If a motive cannot be supported by the text, note it briefly instead of inventing backstory.
- **Match the user's language**: Write in fluent, concrete, easy-to-scan prose rather than academic or audit jargon.
