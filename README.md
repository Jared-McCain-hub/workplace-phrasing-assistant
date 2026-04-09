# Workplace Phrasing Assistant

A **Cursor / Agent Skill** that helps polish **Chinese workplace communication**: turn rough drafts or situational descriptions into polite, natural, send-ready messages—without empty flattery or greasy “EQ scripts.”

**[简体中文说明 → README.zh-CN.md](README.zh-CN.md)**

---

## What it does

- **Scenario-based phrasing**: From a real situation, produce text you can paste into WeChat, email, etc.
- **Draft cleanup**: Soften blunt, vague, overly humble, or “passing the buck” wording.
- **Multiple variants**: By default offers recommended / smoother / short-chat versions.
- **Audience-aware**: Adjusts tone for manager, peer, client, HR.
- **Boundaries**: Helps say no, push back, or explain limits while staying respectful.
- **Praise & thanks replies**: Strong at responding to compliments and appreciation in a grounded way.

## Repository layout

```text
workplace-phrasing-assistant/
├── README.md           # This file (English, default on GitHub)
├── README.zh-CN.md     # Chinese readme
├── SKILL.md            # Agent instructions (Chinese) — load for Chinese UI / domestic use
├── SKILL_EN.md         # Agent instructions (English) — load for English UI
├── examples.md         # Extra scenarios (Chinese)
└── examples.en.md      # Extra scenarios (English prompts + Chinese sample outputs)
```

## How to use

1. **In Cursor / AstronClaw / any client that supports Skills**  
   Point the skill directory at this folder (or zip upload per platform rules).  
   - Chinese-first assistants: use **`SKILL.md`**.  
   - English-first assistants: use **`SKILL_EN.md`**.

2. **Trigger with natural language**  
   e.g. “How do I ask for leave politely?” / “Boss praised me—how do I reply without sounding fake?”

3. **Outputs are in Chinese**  
   The skill targets **Mainland Chinese workplace** wording. `SKILL_EN.md` is written in English so the *model* follows the workflow; the **generated messages stay in Chinese** unless the user explicitly asks for English.

## Principles (summary)

- Acknowledge → state your point → suggest a next step.  
- Polite, not servile; clear, not waffle.  
- No manipulative or abusive language; no fake excuses for leave or blame.

## License & caution

Use as communication assistance only. For labor law, contracts, or disputes, rely on professionals and your own judgment.
