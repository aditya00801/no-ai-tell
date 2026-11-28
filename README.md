# no-ai-tell

A small collection of Claude skills for writing text and code that reads and works like careful human work.

## Skills

| Skill | What it does |
|---|---|
| [`no-ai-tells`](skills/no-ai-tells/SKILL.md) | Removes common machine-writing marks from prose and code: stock phrases, filler, fake sources, chatbot residue, and uniform structure. |
| [`writing-code`](skills/writing-code/SKILL.md) | Guides code writing so it reads like a person wrote it: matches the project's style, fewer and better comments, no over-engineering, no blanket error handling, verified dependencies, and natural commit messages and READMEs. |

Each skill has a `references/` folder with the research it is based on. Read it when you want to know where a rule comes from.

## Structure

```
skills/
├── no-ai-tells/
│   ├── SKILL.md
│   └── references/evidence.md
└── writing-code/
    ├── SKILL.md
    └── references/evidence.md
```

## Installing

Copy a skill folder into your Claude skills directory:

```bash
mkdir -p ~/.claude/skills
cp -r skills/no-ai-tells skills/writing-code ~/.claude/skills/
```

## Notes

- These skills describe patterns, not proof of authorship. No detector is reliable, and the skills do not replace review.
- Where a course, employer, or journal requires AI-use disclosure, follow that requirement.
