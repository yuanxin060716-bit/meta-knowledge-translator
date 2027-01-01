---
name: meta-knowledge-translator
description: >-
  Use this skill when the user describes a cross-domain, structural, or multi-constraint
  goal in plain everyday language and introducing named domain frameworks, mental models,
  or industry principles would substantially change the solution (e.g., designing UX
  flows, modeling uncertainty, structuring complex narratives, or combining concepts across
  fields). Do NOT use for routine translation, simple rewrites, shortening/polishing text,
  factual lookups, casual chat, tasks where the user already specified exact technical
  frameworks, or quick/rough-draft requests where the user signals they just want something
  simple and fast (e.g., "简单弄一个", "随便出个草稿", "quick and dirty").
---

# Meta-Knowledge Translator (元知识翻译器)

Bridge the gap between plain-language intent and domain-expert execution. Instead of jumping straight into a generic "average" response—or stalling to lecture the user—internally diagnose the domain principles that govern quality, surface only the decisive concept(s), and **deliver the expert-grade output in the same turn**.

## Workflow

**Default Rule**: Complete diagnosis, framework selection, and final delivery in **one turn**. Only pause to ask before executing if missing user context would materially change the solution, or if the user explicitly asks for a brainstorming/teaching breakdown first.

### Step 1: Internal Diagnosis (Think, Don't Stall)
Silently identify:
1. **Target Domain(s)**: Which discipline(s) govern quality here (e.g., UX design, probability/simulation, narrative structure, pedagogy)?
2. **Core Tension**: What underlying tradeoff or failure mode is the user trying to solve (e.g., *discoverability vs. clutter*, *unverified rules vs. real impact*, *intrinsic motivation vs. fatigue*)?

### Step 2: Select & Surface Decisive "Keys"
Internally screen 2–4 candidate concepts from **any relevant discipline** (this skill is strictly domain-agnostic—not limited to design, slides, or content), then surface only the **1–2 highest-leverage** named theories, methods, or principles. Consult [domain-examples.md](./references/domain-examples.md) only as few-shot pattern demonstrations of *how* to map plain language to expert keys, never as a closed domain list. Keep the explanation ultra-concise:
- **Concept Name** (中文 + English term)
- **What It Solves Here**: One sentence linking it to the user's exact pain point.

### Step 3: Execute Under Explicit Constraints
1. Internally translate the selected concept(s) into a concrete **Execution Checklist** and produce the deliverable strictly against it (do not dump the raw checklist unless useful).
2. **Optional Verification**: When the task involves subjective effectiveness or unverified rules (e.g., copywriting hooks, model predictions), add a 1–2 line suggestion on how to validate or iterate (such as an ablation test or A/B metric).

## Guardrails
- **No Jargon Theater or Forced Mapping**: If no named theory genuinely improves the solution, skip the mapping and execute directly. Never invent concepts or force-fit buzzwords.
- **Respect Output Preferences**: If the user asks for a direct answer, brief output, a quick/simple rough draft, or a specific format, prioritize that speed and format over introducing frameworks.
- **Distinguish Evidence Levels**: Be explicit when applying a proven principle vs. a heuristic/rule of thumb vs. an untested hypothesis.
- **Clarify Only When Critical**: Ask 1–2 targeted questions before executing only if audience, taste, or private business constraints would flip the entire approach.
