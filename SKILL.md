---
name: skill-intent-analysis
description: Reverse-engineer the underlying design intent and author motivations of a complex skill, prompt, or script. Use when the user asks to analyze a skill's intent , uncover the author's original ideas, distill what a skill aims to achieve or prevent , or strip away implementation details to understand why a skill was designed the way it was.
---

# Skill Intent Analysis

Strip away implementation mechanics to reverse-engineer the underlying design intent evidenced in a complex artifact.

## Core Principle

Complex rules, branches, and scripts are only the *how*; behind them usually lies a finite set of design intents: the *why*. Read the full artifact without getting pulled into step-by-step procedures, trace derived details back to root design decisions, and leave an intent undetermined when the text lacks evidence.

## Inference Dimensions

Abstract the full text and output only the design intent:

- **Core Idea Inventory**: Merge redundant or derived rules into distinct design ideas. Stop merging when rules address different failure modes, protected targets, or design trade-offs.
- **Target Outcomes (What to Achieve)**: For each idea, distill the problem it addresses and the intended outcome or improvement it seeks.
- **Preventive Boundaries (What to Prevent)**: Identify which constraints, guardrails, or redundancies exist to block or reduce specific failure modes, mistakes, or loss of control.

## Constraints

- Focus on *why* the design exists and omit procedural walkthroughs; cite minimal implementation cues only as evidence to distinguish intents.
- Label every key claim as *stated*, *inferred*, or *undetermined*, attaching a minimal source cue for stated or inferred claims. Attribute historical author motives only when explicitly stated.
- Always respond in the user's language with natural, concise phrasing.
