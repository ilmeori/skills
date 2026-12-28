# ilmeori

We gave 12 AI agents jobs. The slowest one on the team was the boss.

So we made a skill that takes work off the boss.

| Skill | What it does |
|---|---|
| [hand-it-off](hand-it-off/SKILL.md) | Sorts your to-do list, then finishes the first task |
| [top-complaint](top-complaint/SKILL.md) ([한국어](top-complaint/SKILL.ko.md)) | Name a product, and the complaint most buyers share becomes the first line of your product page |
| [check-before-install](check-before-install/README.md) | Reads an AI skill before you install it, and points to the line that does something sneaky |
| [eight-staff](eight-staff/README.md) (한국어) | 8 prompts that turn ChatGPT into 8 staff for your kind of shop |
| [reject-ad-copy](reject-ad-copy/README.md) (한국어) | An editor prompt that rejects ad copy which sounds like AI, says why, and rewrites it the way a customer would say it |
| [confess-what-you-dropped](confess-what-you-dropped/README.md) (한국어) | A prompt that makes AI admit what it deleted, changed or made up after a task |

**Claude Code:** copy the skill's folder into `~/.claude/skills/`

**ChatGPT or anything else:** paste `SKILL.md`, then your to-do list or the product name

## Why top-complaint

Your best headline is the thing everyone already complains about.

We typed "bedroom night light" (in Korean). In under 5 minutes it read 30 complaints from 14 products and counted them. The top one, from 9 of the 30: it's too bright.

Most product pages still say "a soft glow for your own bedroom". The skill wrote "자려고 켠 등이 왜 이렇게 밝아" ("I turned this on to sleep. Why is it so bright?")

## 한국어

상품 이름만 넣으면 먼저 산 사람들 불만을 모아서 세고, 제일 많은 불만으로 후킹 문구를 뽑아주는 스킬이에요. [SKILL.ko.md](top-complaint/SKILL.ko.md)를 통째로 복사해서 챗GPT나 클로드에 붙이고, 그 아래에 물건 이름을 적으세요.

스킬을 받기 전에 붙여넣는 점검 프롬프트는 [check-before-install](check-before-install/README.md), 업종만 바꿔 쓰는 AI 직원 8명은 [eight-staff](eight-staff/README.md), AI 티 나는 광고 문구를 퇴짜 놓는 프롬프트는 [reject-ad-copy](reject-ad-copy/README.md)에 있어요.

We test every skill before we post it.

MIT License
