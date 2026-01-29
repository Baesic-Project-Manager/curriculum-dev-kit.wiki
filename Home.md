# Curriculum Dev Kit Wiki

Welcome to the Curriculum Dev Kit wiki! This system provides a structured workflow for creating professional course presentations with comprehensive speaker notes using AI-assisted research.

---

## Quick Links

| Page | Description |
|------|-------------|
| [[Getting-Started]] | Quick setup and first module walkthrough |
| [[Four-Phase-Workflow]] | The complete methodology explained |
| [[Templates-Guide]] | Overview of all templates and when to use them |
| [[FAQ]] | Common questions and mistakes to avoid |

---

## What This System Does

**End-to-end workflow: Research → Structured Planning → Production-Ready Deliverables**

| Before | After |
|--------|-------|
| Ad-hoc slide creation | Template-driven consistency |
| Speaker notes as bullet points | Conversational delivery scripts |
| "Where did I leave off?" | Clear handoff points |
| Inconsistent quality | Repeatable process |

---

## The Core Principle

> *"The Presentation Development Brief is a locked document. Creative deviation during production is scope creep."*

All content decisions are made **before** production begins. This prevents the "just one more slide" problem that derails timing.

---

## Choose Your Path

### Reworking Existing Content
```
Rework Phase 1 → Phase 3 → Phase 4
   (audit)        (brief)    (build)
```
Start with: `01-topic-outline-review.md`

### Building New Content
```
Phase 1 → Phase 2 → Phase 3 → Phase 4
(prompts) (research)  (brief)   (build)
```
Start with: `05-prompt-templates.md`

### Quick Build (Expert Mode)
```
Phase 3 → Phase 4
(brief)   (build)
```
Start with: `02-presentation-brief.md`

---

## Key Features

| Feature | Description |
|---------|-------------|
| **4-Phase Workflow** | Separation of concerns: audit → plan → produce → deliver |
| **Brief-First Methodology** | All content decisions locked before production |
| **Dual-Tool Research** | NotebookLM (depth) + Gemini (breadth) |
| **Conversational Speaker Notes** | Delivery scripts written as you'd actually speak |
| **HTML Presentation System** | Full CSS design system with components |
| **Pre-Delivery QA** | Checklist catches issues before you present |

---

## Repository Structure

```
curriculum-dev-kit/
├── docs/                      # Methodology documentation
├── templates/                 # The templates you'll use
│   ├── 01-topic-outline-review.md
│   ├── 02-presentation-brief.md
│   ├── 03-speaker-notes-spec.md
│   ├── 05-prompt-templates.md
│   ├── 06-qa-checklist.md
│   └── presentation-template.html
├── scripts/                   # Automation helpers
├── examples/                  # Filled-out examples
└── lessons-learned.md
```

---

## Getting Help

- Check the [[FAQ]] for common mistakes
- Review the [examples](https://github.com/Baesic-Project-Manager/curriculum-dev-kit/tree/main/examples) directory for filled-out templates
- Start a [discussion on GitHub](https://github.com/Baesic-Project-Manager/curriculum-dev-kit/discussions) for questions or ideas
