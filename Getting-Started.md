# Getting Started

Get oriented and build your first module.

---

## Video Walkthrough

> **"Your First Module" (5-7 min)** — A video walkthrough of the complete process from brief to delivery.
>
> *Video coming soon — will be embedded here when available.*
>
> The video covers: Setup, completing a brief, building slides, writing speaker notes, and QA check.

---

## The Fast Path (5 minutes)

1. **Decide your path:** Reworking existing content? Or building new?
2. **Start with a template:** `01-topic-outline-review.md` (rework) or `05-prompt-templates.md` (new)
3. **Always complete Phase 3:** The brief is non-negotiable
4. **Build from templates:** Use `presentation-template.html` and speaker notes spec
5. **QA before delivery:** Run `06-qa-checklist.md`

---

## Folder Setup

Create this structure for your module:

```
{Course}/{Module}/
├── 01_Topic_Outline_Review.md      # If reworking
├── 02_Presentation_Brief.md        # Always required
├── 03_Speaker_Notes.md             # Or .docx
├── {Module}_Presentation.html      # Final deliverable
├── Research/                       # If doing full research
│   ├── NotebookLM_Report_1.md
│   └── Gemini_Report_1.md
└── Prompts/                        # If doing full research
    └── Research_Prompts.md
```

---

## Template Checklist

Copy these templates to your module folder as needed:

| Template | Required? | When |
|----------|-----------|------|
| `01-topic-outline-review.md` | If reworking | Rework Phase 1 |
| `02-presentation-brief.md` | **Always** | Phase 3 |
| `03-speaker-notes-spec.md` | Reference | Phase 4 |
| `05-prompt-templates.md` | If new content | Phase 1-2 |
| `06-qa-checklist.md` | **Always** | Before delivery |
| `presentation-template.html` | **Always** | Phase 4 |

---

## First Module Walkthrough

### Step 1: Set Up Your Module Folder

```bash
mkdir -p "Course 1/Module 1"
cd "Course 1/Module 1"
```

### Step 2: Copy Required Templates

At minimum, copy:
- `02-presentation-brief.md`
- `presentation-template.html`
- `06-qa-checklist.md`

### Step 3: Complete the Brief

Open `02-presentation-brief.md` and fill out:

1. **Module Identification** — What are you building?
2. **Timing Calculations** — How many slides can you have?
3. **Priority Rankings** — What gets the most attention?
4. **Case Study Selection** — What's your anchor example?
5. **Voice and Tone** — How should it sound?

**Do not skip sections.** The brief forces decisions that prevent problems later.

### Step 4: Lock the Brief

When complete, mark status as LOCKED:

```markdown
**Brief Status:** [x] LOCKED
```

From this point forward, follow the brief. No improvising.

### Step 5: Build the Presentation

1. Copy `presentation-template.html` and rename it
2. Update the `<title>` tag
3. Build slides following your brief's structure
4. Check slide count against your budget

### Step 6: Write Speaker Notes

Using the brief and `03-speaker-notes-spec.md`:

1. Create notes document with header block
2. Write each slide's notes as conversational script
3. Include time allocations
4. Add transition cues between slides
5. End with timing summary table

### Step 7: QA Check

Run through `06-qa-checklist.md`:

- [ ] Visual consistency
- [ ] Mandatory slides present
- [ ] Speaker notes complete
- [ ] Timing adds up
- [ ] HTML clean

---

## Using the Scripts (Optional)

If you have Python 3.10+ installed:

### Initialize a New Module

```bash
python scripts/project_init.py \
  --course 2 \
  --module 3 \
  --title "Project Planning Fundamentals" \
  --duration 90
```

### Validate Before Publish

```bash
python scripts/validate_module.py "path/to/module"
```

---

## Getting Help

### Discussions vs Issues

| Use... | For... |
|--------|--------|
| **[Discussions](https://github.com/Baesic-Project-Manager/curriculum-dev-kit/discussions)** | Questions about templates, sharing your work, ideas |
| **Issues** | Bug reports, template errors, specific feature requests |

---

## Next Steps

- [[Four-Phase-Workflow]] — Understand the complete methodology
- [[Templates-Guide]] — Learn what each template does
- [[Speaker-Notes-Best-Practices]] — Write effective delivery scripts
- [[Examples-Gallery]] — See completed examples
- [[FAQ]] — Avoid common mistakes
