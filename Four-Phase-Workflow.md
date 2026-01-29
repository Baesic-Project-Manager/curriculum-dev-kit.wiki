# The Four-Phase Workflow

Complete each phase before moving to the next. Skipping or combining phases degrades output quality.

---

## Overview

```
REWORK PATH (existing content):
┌──────────────┐     ┌──────────────┐     ┌──────────────┐
│ Rework Ph. 1 │────▶│   Phase 3    │────▶│   Phase 4    │
│ Content Audit│     │    Brief     │     │  Production  │
└──────────────┘     └──────────────┘     └──────────────┘

NEW CONTENT PATH (from scratch):
┌──────────────┐     ┌──────────────┐     ┌──────────────┐     ┌────────┐
│   Phase 1    │────▶│   Phase 2    │────▶│   Phase 3    │────▶│Phase 4 │
│  Research    │     │  Dual-Tool   │     │    Brief     │     │  Build │
│ Architecture │     │   Research   │     │   (Locked)   │     │        │
└──────────────┘     └──────────────┘     └──────────────┘     └────────┘
```

---

## Rework Phase 1: Content Audit

**Time:** 30-60 minutes
**Use when:** Revising existing presentations
**Output:** Completed Topic Outline Review with locked decisions

### Goal

Before any development, get instructor decisions on what to keep, cut, and prioritize.

### Actions

1. Analyze existing presentation structure
2. Create Topic Outline Review using `01-topic-outline-review.md`
3. Instructor completes priority ratings and decisions
4. Review feedback for consolidation opportunities

### Why This Matters

- Prevents wasted work on content instructor wants cut
- Identifies problem areas ("I misspeak on this section")
- Catches structural issues early
- Gets buy-in before production begins

**After completing:** Skip to Phase 3.

---

## Phase 1: Research Architecture (New Content Only)

**Time:** 1-2 hours
**Use when:** Building new modules from scratch
**Output:** Three sets of prompts ready for execution

### Goal

Define what you need to learn before you try to learn it.

### Actions

1. Open `05-prompt-templates.md`
2. Customize Research Prompts for your topic
3. Customize Reporting Prompts for synthesis
4. Customize External Research Prompts for validation

### Key Principle

Don't start researching until you know what questions you're answering:

- Core concepts and frameworks
- Common distinctions that confuse learners
- Practitioner reality vs. textbook theory
- Concrete examples and case studies

---

## Phase 2: Dual-Tool Research (New Content Only)

**Time:** 2-4 hours
**Use when:** After Phase 1 prompts are ready
**Output:** 8 research reports (4 from each tool)

### Stream A: NotebookLM (Internal Analyst)

1. Create a new NotebookLM notebook
2. Use Research Prompts to gather 70-80 sources
3. Use Reporting Prompts to generate 4 synthesis reports
4. Export reports as markdown

### Stream B: Gemini Deep Research (External Researcher)

1. Use External Research Prompts to generate 4 parallel reports
2. Save reports as markdown

### Why Two Tools?

| Tool | Strength | Perspective |
|------|----------|-------------|
| NotebookLM | Synthesizes from curated sources | Depth — what the literature says |
| Gemini | Researches from the open web | Breadth — what practitioners say |

**Combined:** 8 reports covering the same 4 topics from different angles.

---

## Phase 3: Content Development

**Time:** 2-3 hours
**Use when:** After Rework Phase 1 OR Phase 2
**Output:** Completed Presentation Development Brief (LOCKED)

### Goal

Make ALL strategic content decisions before any slide creation.

### Actions

1. Open `02-presentation-brief.md`
2. Complete ALL sections:
   - Module identification
   - Timing calculations
   - Content priorities with slide allocations
   - Case study selection
   - Voice and tone definition
3. Lock the brief — no changes during production

### The Timing Math

Always calculate backwards from delivery:

```
Total session time:           _____ minutes
Minus planned activities:     -_____ minutes
Minus discussion time:        -_____ minutes
Minus transitions/buffer:     -_____ minutes
= Actual presentation time:   _____ minutes

÷ 2.5 minutes per slide =     _____ slides maximum
```

### The Priority Budget

| Priority | Coverage Depth | Typical Allocation |
|----------|---------------|-------------------|
| HIGH | Comprehensive, multiple examples | 8-12 slides |
| MEDIUM | Solid coverage, key concepts | 4-6 slides |
| LOW | Overview only | 2-4 slides |

**Allocations must sum to your slide maximum.**

### Critical Rule

> *The brief is a locked document. Creative deviation during production is scope creep.*

---

## Phase 4: Production

**Time:** 3-5 hours
**Use when:** After Phase 3 brief is LOCKED
**Output:** HTML presentation + Speaker notes

### For the Presentation

1. Copy `presentation-template.html`
2. Rename for your module
3. Build slides following your brief
4. **Verify slide count matches brief**

### For the Speaker Notes

1. Reference `03-speaker-notes-spec.md` for structure
2. Write notes as conversational script
3. Include time allocations
4. Add transition cues
5. End with timing summary

### Quality Check

Run `06-qa-checklist.md`:

- [ ] Visual consistency
- [ ] Mandatory slides present
- [ ] Slide numbers sequential
- [ ] Timing adds up

---

## Key Principles

### Separation of Concerns

Research, synthesis, content strategy, and production are distinct activities. Do them separately.

### Constraint-Driven Design

Establish hard limits (slide budgets, timing) BEFORE creative work begins.

### Brief-First Methodology

The brief is locked. Follow it.

### Dual-Perspective Validation

NotebookLM (depth) + Gemini (breadth) = stronger content.

---

## See Also

- [[Getting-Started]] — First module walkthrough
- [[Templates-Guide]] — Template details
- [[FAQ]] — Common problems and solutions
