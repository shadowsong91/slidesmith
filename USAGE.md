# Slidesmith Usage Guide

## For AI Assistants

This guide helps AI assistants generate presentations using the Slidesmith engine.

## Quick Start

```
User: Generate a presentation from [document]

AI: [Reads document] → [Generates HTML] → [Outputs presentation.html]
```

## Input Formats

- **URL** → fetch/read
- **File path** → read file system
- **Pasted text** → use directly

## Generation Process

### Phase 1: Analyze

1. Read document
2. Extract: title, sections, key points, tables, code
3. Plan 12-20 slides (1-3 per section)

### Phase 2: Generate HTML

```html
<head>
  <style>/* slide styles */</style>
  <style id="ppt-engine-style">/* engine styles */</style>
</head>
<body>
  <div class="slide bg-dark">...</div>
  <div class="speech">Speaker notes...</div>
  <script>window._originalHTML = ...</script>
  <div id="edit-bar">...</div>
  <script>/* engine code */</script>
</body>
```

### Phase 3: Inject Engine

Copy from `ppt-engine.html`:
1. Engine CSS (`id="ppt-engine-style"`)
2. Original HTML capture script
3. Edit bar + engine script

## Slide Types

| Type | Use Case |
|------|----------|
| Cover | Title, subtitle, metadata |
| Chapter | Section number, title |
| Content | Headings, bullets |
| Two-column | Concept + code/details |
| Table | Data comparison |
| Summary | Key takeaways |
| Q&A | Closing |

## Color Themes

- `bg-dark` — Default
- `bg-blue` — Technical
- `bg-purple` — Architecture
- `bg-teal` — Success
- `bg-orange` — Warning
- `bg-red` — Critical

## Speaker Notes

Every slide needs a `.speech` div:
- Start with `<strong>【演讲文本】</strong>`
- Use only source content
- 3-6 sentences
- `<br><br>` for paragraphs

## Output Checklist

- [ ] 12-20 slides
- [ ] Cover + Q&A included
- [ ] All slides have `.speech`
- [ ] Engine injected
- [ ] Shortcuts mentioned: `→/←` `F` `G` `P` `E`
