# Meta-Knowledge Translator (`meta-knowledge-translator`)

[English](./README.md) | [中文文档](./README_CN.md)

**You don't need to know the jargon to get expert-level results.**

`meta-knowledge-translator` is an Agent Skill that bridges the gap between **plain everyday language** and **domain-expert execution**. Instead of letting the AI give you a mediocre "average" answer (or lecturing you first), it silently diagnoses the underlying domain principles, surfaces 1–2 decisive professional "keys" (*e.g., Progressive Disclosure, Ablation Study, Barbell Strategy, Monte Carlo Simulation*), and delivers expert-grade output **by default in the same turn**.

---

## Why This Exists

Most people hit a ceiling with AI not because the AI lacks knowledge, but because **plain language has low information density**:

| What You Say (Plain Language) | Generic AI Output | With `meta-knowledge-translator` (Unlocked Key) |
| :--- | :--- | :--- |
| *"Make a presentation deck—it always looks fancy but lacks focus."* | Dumps pretty slides with scattered bullet points and weak flow. | Applies the **Pyramid Principle** — leads with the core conclusion, groups supporting arguments logically, and enforces one clear takeaway per slide. |
| *"Here is past team data—predict who wins the World Cup match."* | Either refuses to predict or guesses vague odds off the top of its head. | Applies **Monte Carlo Simulation** — models team stats and random variables over thousands of simulated matches to output a grounded probability distribution. |
| *"Generate a product promo video—the motion always feels stiff."* | Produces flat, mechanical transitions without weight or timing. | Applies **Disney's 12 Principles of Animation** — introduces anticipation, ease-in/ease-out, and follow-through for fluid, watchable motion. |
| *"Build an HTML page or product demo—the UI is cluttered with everything on one screen."* | Dumps every button, setting, and beginner tooltip onto the main canvas. | Applies **Progressive Disclosure** — keeps only frequent core actions on the main view while tucking advanced options into secondary layers on demand. |
| *"Generate 4+ original IP characters at once—they all look the same."* | Changes outfit colors while keeping identical faces, builds, and poses. | Applies the **Silhouette Principle** — forces distinct heights, proportions, silhouettes, and signature traits so every character is recognizable even as a black shadow. |

> **Domain-Agnostic by Design**: Works across UX design, finance, statistics, storytelling, animation, pedagogy, supply chain, negotiation, and any field with established mental models.

---

## Before vs. After (Real Output Example)

**Prompt:** *"I want to build a tool for my team, but beginners say it's hard to learn and power users say it's annoying."*

- **Without this skill:** *"Sure! Here are 10 tips: add a sidebar, write a user manual, add tooltips everywhere, include an FAQ page..."* (generic, cluttered).
- **With this skill:**
  > Applying **Progressive Disclosure** (keep primary flows clean; fold low-frequency settings into secondary views while keeping blocking errors immediately visible) and **Hick's Law** (reduce top-level choices):
  > 1. Primary Canvas: only the 3 daily core actions...
  > 2. Contextual Guardrails: inline validation on upload instead of a static wall of warnings...

---

## Key Features

- **Same-Turn Delivery by Default**: No stalling, no "let me teach you a 10-minute course first." Only pauses to ask if critical user context would materially flip the solution.
- **Smart Trigger Boundaries**: Automatically stays out of the way for casual chat, routine translation, simple rewrites, or *"just give me a quick rough draft"* requests.
- **Token-Efficient**: Uses progressive disclosure—only brief metadata is loaded when idle, and better Turn-1 framing helps avoid multi-turn rework.
- **No Jargon Theater**: Never force-fits buzzwords; distinguishes proven principles from heuristics and untested assumptions.

---

## Quick Installation

Works with any agent supporting the `SKILL.md` standard (**Antigravity**, **Claude Code**, **Codex**, **Cursor**, etc.):

```bash
git clone https://github.com/yuanxin060716-bit/meta-knowledge-translator.git
```

### Antigravity
```bash
# Global (macOS / Linux)
mkdir -p ~/.gemini/config/skills && cp -r meta-knowledge-translator ~/.gemini/config/skills/
```
```powershell
# Global (Windows PowerShell)
New-Item -ItemType Directory -Force "$env:USERPROFILE\.gemini\config\skills" | Out-Null
Copy-Item -Recurse .\meta-knowledge-translator "$env:USERPROFILE\.gemini\config\skills\"
```

### Claude Code
```bash
mkdir -p ~/.claude/skills && cp -r meta-knowledge-translator ~/.claude/skills/
```

### Codex
```bash
mkdir -p ~/.agents/skills && cp -r meta-knowledge-translator ~/.agents/skills/
```

### Try It Right Away
After installing, paste a plain-language prompt like:
> *"I want to negotiate a vendor contract where they refuse to budge on price—how do I keep the deal alive while getting better terms?"*

---

## Repository Structure

```text
meta-knowledge-translator/
├── SKILL.md                        # Core instruction & trigger boundaries
├── references/
│   └── domain-examples.md          # Few-shot cross-domain mapping patterns
├── README.md
├── README_CN.md
└── LICENSE
```

---

## Support

If this skill helps you get sharper results from AI, please give it a **Star ⭐**! Issues and PRs sharing great cross-domain "keys" are always welcome.

## Acknowledgements

Inspired by Xiaohongshu creator **大师的AI小灶** on unlocking AI's expert capabilities through domain meta-knowledge, further generalized and engineered into a domain-agnostic Agent Skill.

## License

[MIT](./LICENSE)
