# Slidesmith

**Transform any document into a fully interactive HTML presentation — instantly.**

Slidesmith converts structured documents (Markdown, text, internal wiki pages) into self-contained HTML presentations that work like Keynote or PowerPoint — no software installation required.

## Background

Creating presentations has always been a tedious process:

1. Read source material
2. Extract key points
3. Design slides manually
4. Write speaker notes
5. Reformat for different contexts

This workflow hasn't changed since the 1990s. Meanwhile, AI assistants like Claude and ChatGPT have revolutionized how we write, code, and research. Why not presentations?

**Slidesmith bridges this gap** by letting AI do what it does best: understand content, extract structure, and generate output — leaving humans to focus on what matters: the ideas.

## Why Slidesmith?

| Traditional Approach | Slidesmith |
|---------------------|------------|
| Hours of manual work | Seconds to generate |
| Requires design skills | No design knowledge needed |
| Software installation | Browser-only, zero dependencies |
| File sharing/syncing | Single HTML file, shareable link |
| Static output | Real-time editing, live updates |
| Speaker notes separate | Notes integrated, dual-screen ready |
| Template monotony | Dynamic themes, flexible layouts |
| Knowledge locked in files | Structured, searchable content |

## Key Features

### 🎯 One-Command Generation
Feed any document to an AI assistant with Slidesmith skill, get a complete presentation.

### 📄 Self-Contained Output
A single `.html` file with everything built-in:
- Slide engine (no external libraries)
- Responsive scaling (16:9, any screen)
- All styling embedded

### 🎨 Beautiful by Default
HTML presentations break free from template monotony:
- Dynamic color themes per section (dark, blue, purple, teal, orange, red)
- Flexible layouts: two-column, cards, flow diagrams, tables
- Code blocks with syntax highlighting
- Professional typography and spacing
- No more "death by bullet points"

### 🎮 Presentation Controls
Full keyboard navigation:
- `←/→` or `Space`: Navigate
- `F`: Fullscreen
- `G`: Grid overview
- `P`: Presenter view (dual-screen)
- `B/W`: Black/white screen
- `E`: Edit mode
- `T/R`: Timer start/reset

### 🎤 Speaker Notes
Every slide includes extracted speaker notes, displayed in:
- Control bar (default view)
- Presenter window (dual-screen)

### ✏️ Live Editing
Press `E` to enter edit mode:
- Click any text to modify
- Changes auto-saved to localStorage
- Export edited version as new HTML

### 🖥️ Dual-Screen Support
Press `P` to open presenter view:
- Current slide (large)
- Next slide preview
- Speaker notes
- Timer
- Synchronized via BroadcastChannel

## Use Cases

### Internal Presentations
Project updates, team meetings, tech talks — generate slides from your documentation in seconds.

### Knowledge Sharing
Transform wiki pages, research notes, and technical docs into presentation-ready format.

### Training & Onboarding
Convert onboarding materials into interactive slides with speaker guidance.

### Conference Talks
Draft from your paper or outline, refine with edit mode, present with presenter view.

### Sales Pitches
Quickly generate proposals from product specs or customer requirements.

## Quick Start

### Prerequisites
- An AI assistant with Slidesmith skill (Claude, etc.)
- A source document (URL, file, or pasted text)

### Basic Usage

```
User: /doc-to-presentation https://internal.wiki/project-spec

[AI reads document and generates slides]

AI: Created presentation with 15 slides:
    1. Cover: Project Overview
    2. Problem Statement
    3. Proposed Solution
    ...
    15. Q&A
    
    Shortcuts: →/← navigate, F fullscreen, G overview, P presenter
```

### Output Format
```html
<!DOCTYPE html>
<html>
<head>
  <style>/* slide styles */</style>
  <style id="ppt-engine-style">/* engine styles */</style>
</head>
<body>
  <div class="slide bg-dark">...</div>
  <div class="speech">Speaker notes...</div>
  ...
  <script>/* engine + edit system */</script>
</body>
</html>
```

## How It Works

```
┌─────────────┐
│   Source    │
│  Document   │  ← Markdown, text, wiki page, PDF
└──────┬──────┘
       │
       ▼
┌─────────────┐
│     AI      │
│  Assistant  │  ← Reads, understands, extracts structure
│ (with skill)│
└──────┬──────┘
       │
       ▼
┌─────────────┐
│    HTML     │
│ Presentation│  ← 12-20 slides, styled, interactive
└─────────────┘
```

The AI performs three phases:

1. **Analysis**: Extract title, sections, key concepts, data points
2. **Generation**: Create slides with appropriate layouts (cover, content, two-column, table, etc.)
3. **Assembly**: Inject presentation engine and edit system

## Slide Types

Slidesmith automatically selects appropriate layouts:

- **Cover slide**: Title, subtitle, metadata
- **Chapter divider**: Large section number, title
- **Content slide**: Headings, bullet points
- **Two-column**: Concept left, details/code right
- **Table slide**: Data comparison
- **Flow diagram**: Process visualization
- **Summary**: Key takeaways
- **Q&A**: Closing slide

## Customization

### Color Themes
Each slide can use different backgrounds:
- `bg-dark`: Default dark (professional)
- `bg-blue`: Information/technical
- `bg-purple`: Architecture/system
- `bg-teal`: Success/process
- `bg-orange`: Warning/important
- `bg-red`: Critical/security

### Edit Mode
All visual elements are editable:
- Titles and content
- Speaker notes
- Color themes (by editing HTML classes)

## Technical Details

### No External Dependencies
Everything is self-contained:
- No CDN links
- No npm packages
- No build step

### Browser Support
Works in all modern browsers:
- Chrome 80+
- Firefox 75+
- Safari 13+
- Edge 80+

### File Size
Typical output: 30-80KB (including engine)

### BroadcastChannel
Dual-screen sync uses `BroadcastChannel` API. Works with:
- `http://` and `https://` (cross-origin isolated)
- `file://` (same-file windows)

Note: Some browsers may restrict `file://` BroadcastChannel. For guaranteed dual-screen, serve via HTTP:
```bash
python3 -m http.server 8000
```

## Comparison

| Feature | Keynote | PowerPoint | Google Slides | Slidesmith |
|---------|---------|------------|---------------|------------|
| Setup | App install | App install | Account | None |
| AI Generation | ❌ | ❌ | Limited | ✅ |
| Design required | Yes | Yes | Yes | No |
| Speaker notes | ✅ | ✅ | ✅ | ✅ |
| Dual-screen | ✅ | ✅ | Limited | ✅ |
| Live editing | Limited | Limited | Real-time | Local |
| Output format | `.key` | `.pptx` | Cloud | `.html` |
| Shareability | File transfer | File transfer | Link | File or link |
| Knowledge integration | ❌ | ❌ | ❌ | ✅ |

## Limitations

Slidesmith is optimized for **content-focused presentations**:

### Not Ideal For
- Complex animations (morphing, 3D)
- Video/audio embedding
- Real-time collaboration (multiple editors)
- Enterprise approval workflows

### Best For
- Technical presentations
- Project updates
- Knowledge sharing
- Training materials
- Conference talks

## Philosophy

**Tools should disappear.**

Traditional presentation software asks: "How do you want your slides to look?"

Slidesmith asks: "What do you want to say?"

The difference is fundamental. When tools require design decisions, they distract from content. Slidesmith flips this: content first, presentation automatically derived.

This is possible because AI has crossed a threshold — it can now understand structure, extract key points, and generate appropriate layouts. The human role shifts from "making slides" to "curating ideas."

## Future Roadline

Potential enhancements:

- [ ] More input formats (PDF, DOCX, Notion)
- [ ] Team templates (brand customization)
- [ ] Animation support
- [ ] Charts/graphs from data
- [ ] Export to PDF/PPTX
- [ ] Web-based editor
- [ ] Integration with knowledge bases

## Contributing

Contributions welcome! Areas of interest:

- Additional slide layouts
- New color themes
- Export formats
- Input format parsers
- Accessibility improvements

## License

MIT License — use freely for personal and commercial projects.

## Acknowledgments

Inspired by:
- The pain of creating slides manually
- The promise of AI-assisted content creation
- The simplicity of single-file web apps

---

**Slidesmith**: Because your ideas deserve presentation, not slide-making.
