# Template Changelog

Version history for curriculum-dev-kit templates.

---

## Version Numbering

Templates follow semantic versioning:
- **Major** (X.0.0): Breaking changes, restructured sections
- **Minor** (2.X.0): New sections, expanded guidance
- **Patch** (2.0.X): Typo fixes, clarifications

---

## Version 2.0.0 (January 2025)

Major update with enhanced guidance and validation support.

### 01-topic-outline-review.md
- Added structured priority ranking table
- Added explicit timing estimation section
- Improved consolidation candidate identification

### 02-presentation-brief.md
- **Breaking:** Added explicit "Brief Status: LOCKED" checkbox (required)
- Expanded Voice and Tone section with DO/AVOID examples
- Added Bias Check Topics section
- Added calculated slide budget formula
- Improved case study selection criteria

### 03-speaker-notes-spec.md
- Clarified section label requirements
- Added timing summary table template
- Expanded voice guidelines with more examples
- Added transition cue requirements

### 04-speaker-notes-sample.md
- Updated to match new spec format
- Added more transition cue examples
- Added timing verification table

### 05-prompt-templates.md
- Added domain-specific vocabulary hints
- Improved research prompt structure
- Added external validation prompts

### 06-qa-checklist.md
- Added pre-delivery technical checks
- Reorganized into categories (Visual, Content, Technical)
- Added HTML validation patterns
- Added accessibility checks

### presentation-template.html
- Added version comment header
- Improved CSS variables documentation
- Added print-friendly styles
- Enhanced component library integration

### component-library.md
- Added new callout box variants
- Added accessible table patterns
- Added responsive image patterns

### design-system.md
- Updated color palette with accessibility notes
- Added spacing scale documentation
- Added typography guidelines

---

## Version 1.0.0 (Initial Release)

Initial template set establishing the Teaching at Scale methodology.

### Templates Created
- `01-topic-outline-review.md` - Content audit for rework scenarios
- `02-presentation-brief.md` - Locked content decisions document
- `03-speaker-notes-spec.md` - Speaker notes format specification
- `04-speaker-notes-sample.md` - Example speaker notes
- `05-prompt-templates.md` - AI research prompts
- `06-qa-checklist.md` - Pre-delivery quality check
- `presentation-template.html` - HTML slide template
- `component-library.md` - Reusable HTML patterns
- `design-system.md` - CSS documentation

---

## Checking Your Version

Each template includes a version header at the top:

```html
<!--
Template: Presentation Development Brief
Version: 2.0.0
Last Updated: 2025-01-29
Changelog: https://github.com/Baesic-Project-Manager/curriculum-dev-kit/wiki/Template-Changelog
-->
```

If your templates don't have this header, you're on version 1.0.0.

---

## Upgrading

See [[Template-Migration]] for step-by-step upgrade instructions.

---

## See Also

- [[Template-Migration]] — How to upgrade existing modules
- [[Templates-Guide]] — Overview of all templates
- [[Getting-Started]] — First module walkthrough
