# Meta-Knowledge Translator (`meta-knowledge-translator`)

[English](./README.md) | [中文文档](./README_CN.md)

**You don't need to know the jargon to get expert-level results.**

`meta-knowledge-translator` is an Agent Skill that bridges the gap between **plain everyday language** and **domain-expert execution**. Instead of letting the AI give you a mediocre "average" answer (or lecturing you first), it silently diagnoses the underlying domain principles, surfaces 1–2 decisive professional "keys" (*e.g., Progressive Disclosure, Ablation Study, Barbell Strategy, Monte Carlo Simulation*), and delivers expert-grade output **by default in the same turn**.

---

## Why This Exists

Most people hit a ceiling with AI not because the AI lacks knowledge, but because **plain language has low information density**:

| What You Say (Plain Language) | Generic AI Output | With `meta-knowledge-translator` (Unlocked Key) |
| :--- | :--- | :--- |
| *"Make a workbench that both beginners and power users like."* | Dumps every button, tooltip, and edge-case warning onto one cluttered screen. | Applies **Progressive Disclosure** & **Hick's Law** — keeps core flows clean while surfacing advanced options & real-time errors appropriately. |
| *"I collected 30 viral copywriting rules, why are results still hit-or-miss?"* | Blindly tries to satisfy all 30 rules at once, producing stiff copy. | Designs an **Ablation Study** — removes one rule at a time to isolate what actually drives real-world engagement. |
| *"Invest my savings for high upside without losing my shirt."* | Lists generic "balanced" fund categories. | Applies **Barbell Strategy** — pairs an ultra-safe floor with a small, asymmetric high-upside allocation to cap downside risk. |
| *"Use game-like motivation for students, but not just points and badges."* | Suggests a basic leaderboard and point counter. | Combines **Self-Determination Theory (SDT)** & **Flow** — designs autonomy, competence, and matched challenge progression. |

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

## License

[MIT](./LICENSE)
