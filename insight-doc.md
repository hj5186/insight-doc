# RegModel Learn Design System

> Extracted from `Reg_model_learn.html` — a polished educational design language for technical documentation.

---

## Color System (GitHub-Dark Inspired)

```
Background:  #0d1117
Card:        #161b22
Border:      #30363d
Text:        #e6edf3
Dim:         #8b949e
Accent:      #58a6ff  (blue — highlights, links, emphasis)
Green:       #3fb950  (fixes, correct patterns, Part titles)
Orange:      #d29922  (warnings, why cards, emphasis)
Red:         #f85149  (bugs, errors, wrong patterns)
Purple:      #bc8cff  (deep insights, philosophy)
Cyan:        #39d2c0  (Q&A, queries, questions)
Pink:        #f778ba  (laws, principles, rules)
```

## Typography

- Font stack: `-apple-system, "PingFang SC", "Microsoft YaHei", sans-serif`
- Base: `18px`, line-height: `2.0` (generous for readability)
- h2: `1.5rem`, accent blue, bottom border `2px solid border`
- h3: `1.15rem`, cyan
- h4: `1rem`, orange
- Code: `"Fira Code", monospace`, `0.82rem`, green text on dark bg
- Strong/emphasis: accent blue (`color: var(--accent)`), em in orange

## Card System

Cards are the primary content unit. ALL cards follow this pattern:
```css
.card {
  background: var(--card); border: 1px solid var(--border);
  border-radius: 12px; padding: 22px; margin: 16px 0;
}
```

7 card variants — distinguished by LEFT BORDER color + colored LABEL PILL:

| Variant | Left Border | Label Color | Use Case |
|---------|------------|-------------|----------|
| `.why`  | `#d29922` (orange) | orange | "Why does this exist?", motivation |
| `.deep` | `#bc8cff` (purple) | purple | Deep principles, architecture insights |
| `.bug`  | `#f85149` (red)    | red    | Common mistakes, wrong approaches |
| `.fix`  | `#3fb950` (green)  | green  | Solutions, correct patterns, guides |
| `.story`| `#39d2c0` (cyan)   | cyan   | Stories, analogies, metaphors |
| `.law`  | `#f778ba` (pink)   | pink   | Design laws, universal principles |
| `.qa`   | `#58a6ff` (accent) | accent | Q&A format, clarification |

Label pill style:
```css
.card-label {
  display: inline-block; padding: 3px 12px;
  border-radius: 12px; font-size: 0.78rem;
  font-weight: bold; margin-bottom: 10px;
}
```

## Layout Components

### Hero Section
- Centered, gradient background `linear-gradient(135deg, #1a1e2e, #0d1117, #1a2332)`
- h1 in accent blue, `2rem`
- Subtitle in dim
- Thread banner: pill with accent border, transparent accent background

### Sticky Navigation
- `position: sticky; top: 0`, `backdrop-filter: blur(10px)`
- Pill-shaped links: `border-radius: 14px`, hover accent background

### Part Title
- `1.8rem`, green color, centered
- `border: 2px solid green`, `border-radius: 16px`
- Light green transparent background

### Two-Column Compare Grid
```css
.compare { display: grid; grid-template-columns: 1fr 1fr; gap: 14px; }
.compare .col { background: card; border-radius: 12px; padding: 18px; }
/* Optionally: colored top border on each column */
```
On mobile (<640px): stack to single column.

### Flow Diagram
- Flexbox with `align-items: center; justify-content: center`
- Nodes: colored rounded rectangles
- Arrows: Unicode `→` in dim color
- Gaps (断裂点): dashed red border, red text

### Highlight Box
```css
.highlight {
  background: rgba(58,166,255,0.1);
  border-left: 3px solid var(--accent);
  padding: 12px 16px; margin: 10px 0;
  border-radius: 0 8px 8px 0;
}
```

### Essence Box
- `background: linear-gradient(135deg, #1a2332, #0d1117)`
- `border: 2px solid accent`
- `border-radius: 16px; padding: 28px`
- Title in accent, Formula in green monospace

### Code Block (`.sv-code`)
```css
.sv-code {
  background: #0d1117; border: 1px solid var(--border);
  border-radius: 8px; padding: 14px;
  font-family: "Fira Code", monospace;
  font-size: 0.82rem; line-height: 1.55;
  overflow-x: auto; color: var(--green);
  white-space: pre;
}
```

### Step Number
```css
.step-num {
  display: inline-block; width: 26px; height: 26px;
  line-height: 26px; text-align: center;
  border-radius: 50%; background: accent;
  color: background; font-weight: bold;
}
```

### Tables
- Header: `rgba(88,166,255,0.1)` background, accent text
- Striped rows: `tr:nth-child(even)` with card-bg tint
- Font: `0.92rem`

## Content Patterns

### Information Flow = Fracture Points
- EVERY component exists to fix a fracture point in the information flow
- 6 fracture points → 5 components (adapter appears twice: reg2bus + bus2reg)
- Visual: `A → [gap: 断裂N] → B` chain diagram

### CQRS as Central Theme
- Command path (write) and Query path (read/mirror) are separate
- Two-column compare for decoupling explanations

### Story → Card Pattern
- Start with a relatable analogy (快递公司, 仓库, 翻译)
- Then show how the analogy maps to UVM components
- Use `.story` card class

### Q&A → Clarify Misconceptions
- "Q: [misunderstanding]" → `.qa` card
- "A: [correction]" with strong emphasis

### "Why You Didn't Think of This"
- Explicitly lists the cognitive biases
- Each bias gets a `.bug` card + root cause analysis

## Responsive Rules
- Container: `max-width: 960px; margin: 0 auto; padding: 20px`
- Breakpoint 640px: smaller fonts, single-column, reduced padding
- `@media(max-width:640px)` is the only breakpoint needed

## Anti-Patterns
- NEVER pure black — always tinted (`#0d1117`, `#161b22`)
- NEVER center text in cards unless it's a Part title or Hero
- NEVER use generic gray on colored backgrounds
- NEVER multi-line centered paragraphs — left-align body text
- Cards ALWAYS have a label pill — never a bare card
- Story ALWAYS comes before deep analysis
