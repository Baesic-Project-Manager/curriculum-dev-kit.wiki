# Templates Guide

Overview of all templates and when to use them.

---

## Quick Reference

| Template | Phase | Required? | Time |
|----------|-------|-----------|------|
| `01-topic-outline-review.md` | Rework Phase 1 | If reworking | 30-60 min |
| `02-presentation-brief.md` | Phase 3 | **Always** | 2-3 hours |
| `03-speaker-notes-spec.md` | Phase 4 | Reference | — |
| `04-speaker-notes-sample.md` | Phase 4 | Reference | — |
| `05-prompt-templates.md` | Phase 1-2 | If new content | 3-6 hours |
| `06-qa-checklist.md` | Pre-delivery | **Always** | 30-45 min |
| `presentation-template.html` | Phase 4 | **Always** | — |

---

## 01-topic-outline-review.md

**Purpose:** Structured content audit for existing presentations

**Use when:** Reworking or updating existing slides

**What it captures:**
- Current slide structure and content
- Priority rankings (High/Medium/Low)
- Instructor decisions (Keep/Modify/Cut)
- Problem areas and improvement opportunities
- Consolidation candidates

**Output:** Clear direction for Phase 3 brief

---

## 02-presentation-brief.md

**Purpose:** Lock ALL content decisions before production

**Use when:** Always. This is the non-negotiable template.

**What it captures:**
- Module identification
- Timing calculations (work backwards from reality)
- Content priorities with specific slide allocations
- Case study selection with justification
- Voice and tone (including what to AVOID)
- Mandatory elements checklist

**Critical rule:** Once marked LOCKED, follow it exactly. No improvising.

### The Timing Math Section

```
Total session:        90 min
- Activities:        -15 min
- Discussion:        -10 min
- Buffer:             -5 min
= Presentation:       60 min

60 min ÷ 2.5 min/slide = 24 slides maximum
```

**Tool:** Use the [Timing Calculator](https://github.com/Baesic-Project-Manager/curriculum-dev-kit/blob/master/tools/timing-calculator.html) to calculate your slide budget automatically.

### The Priority Budget Section

| Topic | Priority | Slides |
|-------|----------|--------|
| Topic A | HIGH | 10 |
| Topic B | MEDIUM | 6 |
| Topic C | LOW | 4 |
| Intro/Close | — | 4 |
| **Total** | | **24** |

---

## 03-speaker-notes-spec.md

**Purpose:** Format specification for speaker notes

**Use when:** Writing delivery scripts in Phase 4

**Key requirements:**
- Conversational tone (write as you'd speak)
- Full sentences, not bullet points
- Time allocations per section
- Transition cues between slides
- Timing summary table at end

### Wrong vs. Right

```
❌ WRONG:
• Cover project charter
• Explain stakeholders
• Discuss timeline

✓ RIGHT:
"We've established why initiation matters — now let's get specific
about what you actually produce during this phase. There are six
key components, and I want to be clear: you don't always create
all six on every project. Context matters."
```

---

## 04-speaker-notes-sample.md

**Purpose:** Example of properly formatted speaker notes

**Use when:** Reference while writing your own notes

Shows:
- Header block format
- Slide-by-slide note structure
- Transition language examples
- Timing allocation format
- Summary table format

---

## 05-prompt-templates.md

**Purpose:** AI research prompts for new content development

**Use when:** Building modules from scratch (Phase 1-2)

**Contains:**
- Research prompts (for gathering sources)
- Reporting prompts (for synthesis)
- External research prompts (for practitioner perspectives)

### Prompt Categories

| Category | Tool | Purpose |
|----------|------|---------|
| Research | NotebookLM | Gather 70-80 sources |
| Reporting | NotebookLM | Synthesize into 4 reports |
| External | Gemini | Get practitioner perspectives |

---

## 06-qa-checklist.md

**Purpose:** Pre-delivery quality check

**Use when:** Always, before presenting

**Checks:**
- Visual consistency (colors, spacing, callouts)
- Mandatory slides present (title, objectives, summary)
- Slide numbers sequential
- HTML patterns valid (no banned patterns)
- Timing adds up
- Speaker notes complete

**Why it matters:** Catches the small issues that undermine credibility.

---

## presentation-template.html

**Purpose:** HTML slide template with design system

**Use when:** Building final presentation in Phase 4

**Includes:**
- CSS design system
- Color variables
- Slide structure templates
- Component library (callouts, lists, etc.)
- Print-friendly styles

### Customization

1. Copy and rename for your module
2. Update `<title>` tag
3. Optionally adjust CSS variables for colors
4. Build slides following the structure

---

## Supporting Templates

### component-library.md

Copy-paste HTML patterns for common slide elements:
- Callout boxes
- Two-column layouts
- Bullet lists
- Quote blocks
- Image placements

### design-system.md

CSS documentation:
- Color palette
- Typography scale
- Spacing system
- Responsive breakpoints

---

## See Also

- [[Four-Phase-Workflow]] — How templates fit into the process
- [[Getting-Started]] — First module walkthrough
- [[FAQ]] — Common template questions
