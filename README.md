# insight-doc

> "Don't just tell me what it is. Show me how you figured it out."

**insight-doc** is a design skill for AI coding assistants that produces educational technical documentation driven by insights, not facts. Born from real UVM verification learning materials.

## Philosophy

Most documentation answers "what?". Insight-driven documentation answers "how did we figure this out?".

Every component exists to fix a **fracture point**. Every visual element fixes a **cognitive fracture point**.

**Pattern**: Story -> Card -> Code -> Why

## Install

```bash
npx skills add https://github.com/hj5186/insight-doc
```

Or copy `insight-doc.md` into `.claude/skills/`.

## Design System

| Card | Color | Use |
|------|-------|-----|
| `.why` | Orange | "Why does this exist?" |
| `.deep` | Purple | Deep principles |
| `.bug` | Red | Wrong patterns |
| `.fix` | Green | Correct patterns |
| `.story` | Cyan | Analogies |
| `.law` | Pink | Universal principles |
| `.qa` | Blue | Questions |

## License

MIT
