# Claude skills

Skills I use with Claude, cleaned up so they work for anyone.

| Plugin | Skill | What it does |
| :- | :- | :- |
| `writing` | [write-with-intent](plugins/writing/skills/write-with-intent/SKILL.md) | Has Claude shape every sentence around what you mean and what the reader will conclude. Good for messages, emails, docs and resumes. |
| `writing` | [write-for-ai](plugins/writing/skills/write-for-ai/SKILL.md) | Has Claude give another AI the purpose and everything already known, and leave the method to it. Good for prompts, handoffs and context. |

## Install

**Claude app:** open **Customize > Plugins**, click **Add > Add marketplace > Add from a repository**, and enter `xchen909/skills`. Then install `writing`.

**Claude Code:**

```bash
claude plugin marketplace add xchen909/skills
claude plugin install writing@xchen909-skills
```

**Just one skill:** download its `SKILL.md`, attach it in a Claude chat, and ask Claude to follow it or save it as a skill.
