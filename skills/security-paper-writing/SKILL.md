---
name: security-paper-writing
description: English academic prose style guide distilled from Fengyu Liu (LFY) for drafting and polishing security and systems papers. Focuses strictly on sentence clarity, rhythm, factual precision, and anti-AI-gloss writing.
---

# Academic Prose Style Guide (LFY Style)

Apply this guide to all English academic drafting, revising, and polishing. Focus strictly on **prose quality and factual precision**—do not alter paper structure or section layout unless explicitly asked.

## 1. Sentence Craft & Information Flow

- **One main job per sentence**: Pick up old information from the previous sentence and land new information at the end. Split when switching actor, denominator, or evidence source.
- **Main clause first**: Keep the core clause easy to recover. Place restrictive modifiers (`only`, sample, setting, time) directly beside the term they limit. Ensure every participle or `By + V-ing` clause is executed by the grammatical subject.
- **Subject follows responsibility**: Use `We` for human choices, sampling, verification, and reporting; use the system name for operations it actually performs; keep passive voice only when the actor is unknown or immaterial.
- **Verb matches evidence level**: Preserve the gap between `estimate` and `measure`, `flag` and `confirm`, `observe` and `prove`, `may reflect` and `cause`. Prefer concrete verbs (`groups`, `counts`, `compares`) over nominalizations (`performs an analysis of`).
- **Consistent terminology & clear references**: Reuse the exact same noun for the same concept rather than swapping synonyms. Follow `this`/`these` with a concrete noun whenever ambiguity is possible.

## 2. Cadence & Transitions

- **Target rhythm**: Aim for 20–23 words per sentence on average and at most 7.5 passives per 1,000 words. Use short sentences to mark a boundary, decision, or comparison pivot.
- **Earned transitions only**:
  - Prefer plain noun repetition over unnecessary connectors.
  - `However`: use only when overturning an expectation set by the previous sentence.
  - `Specifically` / `For example`: use only to narrow scope, give criteria, or instantiate.
  - `Therefore` / `Thus`: use only for a decision or inference supported by the preceding claim.
  - `thereby + V-ing`: use only when the main action directly produces that result; use `to` for design intent.
  - Re-read without transition words; fix the logic before keeping signposts.

## 3. Anti-AI-Gloss & Concision

- **Zero hype fillers**: Never use `Notably`, `Crucially`, `Remarkably`, `delve`, `tapestry`, `realm`, `landscape`, `pivotal`, `paramount`, `seamless(ly)`, `cutting-edge`, `groundbreaking`, `game-changer`, `revolutionize`, `unleash`, `meticulous(ly)`, `testament`, `underscore the importance`, `To tackle`, or unsupported praise like `effective and efficient`.
- **Abstract prose** (when editing an abstract): Single paragraph, 165–200 words, no raw math, no `\textbf{}`/`\texttt{}` clutter, no citations, and no undefined acronyms.

## 4. Factual Fidelity & Edit Discipline

- **Zero drift**: Preserve every immutable fact, condition, sample size, denominator, unit, baseline, citation, and uncertainty. Never upgrade a design goal, sample estimate, or correlation into a proved general claim.
- **Strict scope**: Edit only the explicitly requested text. Keep unrequested paragraphs, formatting, comments, labels, and LaTeX macros untouched.
