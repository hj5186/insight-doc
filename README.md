# RegModel Learn Design System

> A polished educational design language for technical documentation. Extracted from real UVM learning materials.

## What this skill does

Gives AI coding assistants a design vocabulary for creating **educational technical documentation** that is:
- Card-based with semantic color coding (7 card types)
- GitHub-dark palette with tinted neutrals
- CQRS-narrative driven (story -> card -> code pattern)
- Large, readable typography (18px base, 2.0 line-height)
- Responsive single-column layout

## Install

```bash
npx skills add https://github.com/hj5186/regmodel-learn-skill
```

Or manually: copy `SKILL.md` into your project's `.claude/skills/` directory.

## Design Philosophy

Every component exists to fix a **fracture point** in information flow. Visual design follows the same principle: every visual element exists to fix a **cognitive fracture point** in understanding.

## Card System (7 variants)

| Card | Color | Use |
|------|-------|-----|
| `.why` | Orange | Motivation, "Why does this exist?" |
| `.deep` | Purple | Deep principles, architecture insights |
| `.bug` | Red | Common mistakes, wrong patterns |
| `.fix` | Green | Solutions, correct patterns, guides |
| `.story` | Cyan | Stories, analogies, metaphors |
| `.law` | Pink | Design laws, universal principles |
| `.qa` | Blue | Q&A format, clarification |

## License

MIT
