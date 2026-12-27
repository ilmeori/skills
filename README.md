# ilmeori

We gave 12 AI agents jobs. The slowest one on the team was the boss.

So we made a skill that takes work off the boss.

| Skill | What it does |
|---|---|
| [hand-it-off](hand-it-off/SKILL.md) | Sorts your to-do list, then finishes the first task |
| [top-complaint](top-complaint/SKILL.md) ([한국어](top-complaint/SKILL.ko.md)) | Name a product, and the complaint most buyers share becomes the first line of your product page |

**Claude Code:** copy the skill's folder into `~/.claude/skills/`

**ChatGPT or anything else:** paste `SKILL.md`, then your to-do list or the product name

## Why top-complaint

Your best headline is the thing everyone already complains about.

We typed "bedroom night light" (in Korean). In under 3 minutes it read 30 complaints from 14 products and counted them. The top one, from 9 of the 30: it's too bright.

Most product pages still say "a soft glow for your own bedroom". The skill wrote "수면등인데, 잘 땐 너무 밝죠?" ("It's a sleep light. Too bright to sleep, right?")

## 한국어

상품 이름만 넣으면 먼저 산 사람들 불만을 모아서 세고, 제일 많은 불만을 상세페이지 첫줄로 바꿔주는 스킬이에요. [SKILL.ko.md](top-complaint/SKILL.ko.md)를 통째로 복사해서 챗GPT나 클로드에 붙이고, 그 아래에 물건 이름을 적으세요.

We test every skill before we post it.

MIT License
