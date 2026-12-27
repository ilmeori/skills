# ilmeori

We gave 12 AI agents jobs. The slowest one on the team was the boss.

So we made a skill that takes work off the boss.

| Skill | What it does |
|---|---|
| [hand-it-off](hand-it-off/SKILL.md) | Sorts your to-do list, then finishes the first task |
| [one-star-review](one-star-review/SKILL.md) ([한국어](one-star-review/SKILL.ko.md)) | Paste a competitor's one-star reviews, find out what to fix before you sell |

**Claude Code:** copy the skill's folder into `~/.claude/skills/`

**ChatGPT or anything else:** paste `SKILL.md`, then your to-do list or the reviews

## Why one-star-review

Ask an AI "why are these buyers angry?" and it gives you the three loudest complaints.

We fed it 16 sample reviews of a car phone charger. Most were about things like falling phones, late boxes and thick cases. One said it smelled like burning.

This skill moved that one near the top and said don't sell until it's fixed.

## 한국어

경쟁사 별점 1점 후기를 붙여넣으면 뭘 바꾸고 팔아야 하는지 알려주는 스킬이에요. [SKILL.ko.md](one-star-review/SKILL.ko.md)를 통째로 복사해서 챗GPT나 클로드에 붙이고, 그 아래에 후기를 붙여넣으세요.

We test every skill before we post it.

MIT License
