# Template Migration Guide

How to update existing modules when templates change.

---

## Do I Need to Migrate?

**Check your template version:**

Look for the version header at the top of your templates:
```html
<!--
Template: Presentation Development Brief
Version: 2.0.0
...
-->
```

If you don't see a version header, you're on **v1.0.0** and should consider migrating.

**When to migrate:**
- Starting new modules (always use latest)
- Revising existing modules (good opportunity to update)
- Before substitute instructors deliver (v2.0 notes are clearer)

**When migration is optional:**
- Module is already published and won't be revised
- No issues with current format

---

## Migrating from v1.x to v2.0.0

### Brief Updates (02-presentation-brief.md)

If you have existing briefs from v1.x:

#### 1. Add the Brief Status Checkbox

Add at the top of your brief:

```markdown
**Brief Status:** [ ] DRAFT | [x] LOCKED

> Once locked, follow this brief exactly. No improvising.
```

#### 2. Add Voice and Tone Section

If your brief doesn't have explicit voice guidance, add:

```markdown
## Voice and Tone

### USE this tone:
> [Example sentence in your desired voice]

### AVOID this tone:
> [Example of what NOT to sound like]

### Key characteristics:
- [Characteristic 1]
- [Characteristic 2]
- [Characteristic 3]
```

#### 3. Add Bias Check Topics Section

Add near the end of your brief:

```markdown
## Bias Check Topics

Areas requiring careful, balanced treatment:

| Topic | Consideration |
|-------|---------------|
| [Topic 1] | [What to watch for] |
| [Topic 2] | [What to watch for] |
```

#### 4. Verify Timing Math

Ensure your brief has the calculation formula:

```markdown
## Timing Calculations

Total session time:           XX minutes
Minus planned activities:     -X minutes
Minus structured discussion:  -X minutes
Minus transitions/buffer:     -X minutes
= Actual presentation time:   XX minutes

÷ 2.5 minutes per slide =     XX slides maximum
```

---

### Speaker Notes Updates (03-speaker-notes-spec.md)

#### 1. Verify Transition Cues

Every slide should have a transition cue (except the last):

```markdown
**Transition Cue:**

"[Sentence connecting to next slide's topic]"
```

Check your notes and add missing transitions.

#### 2. Add Timing Summary Table

At the end of your speaker notes, add:

```markdown
## Timing Summary

| Section | Slides | Duration |
|---------|--------|----------|
| Opening | 1-3 | X minutes |
| [Section 1] | 4-10 | X minutes |
| [Section 2] | 11-20 | X minutes |
| Closing | 21-24 | X minutes |
| **Total** | | **XX minutes** |

Buffer: X minutes
Session Duration: XX minutes
```

#### 3. Check Section Labels

Each slide section should have:
- Slide number and title
- Time allocation in brackets
- Content delivery section
- Key takeaway
- Transition cue

```markdown
---

## Slide 4: [Slide Title]
[X minutes]

**Content Delivery:**

"[Conversational script]"

**Key Takeaway:**

"[One memorable sentence]"

**Transition Cue:**

"[Connection to next slide]"

---
```

---

### QA Checklist Updates (06-qa-checklist.md)

The v2.0 checklist is reorganized into categories. You can either:

1. **Replace entirely:** Copy the new template and use it
2. **Add missing checks:** Add these to your existing checklist:

```markdown
## Technical Checks
- [ ] HTML validates (no unclosed tags)
- [ ] No banned patterns (inline styles, deprecated tags)
- [ ] Images have alt text
- [ ] Links work

## Accessibility Checks
- [ ] Color contrast sufficient
- [ ] Text readable at standard zoom
- [ ] Slide numbers sequential
```

---

### Adding Version Headers

Add this header to the top of each template file:

```html
<!--
Template: [Template Name]
Version: 2.0.0
Last Updated: [Date you updated]
Changelog: https://github.com/Baesic-Project-Manager/curriculum-dev-kit/wiki/Template-Changelog
-->
```

---

## Migration Checklist

Use this checklist when migrating a module:

### Brief
- [ ] Added Brief Status checkbox
- [ ] Added or updated Voice and Tone section
- [ ] Added Bias Check Topics section
- [ ] Verified timing calculations present
- [ ] Added version header

### Speaker Notes
- [ ] All slides have transition cues
- [ ] Added timing summary table
- [ ] Section labels match spec format
- [ ] Added version header

### QA Checklist
- [ ] Updated to v2.0 format OR added missing checks
- [ ] Added version header

### Presentation
- [ ] HTML template has version header
- [ ] CSS variables documented

---

## Automated Validation

Use the brief validator script to check compliance:

```bash
python scripts/validate_brief.py path/to/your/brief.md
```

This checks for:
- Required sections present
- Brief status marked
- Timing calculations included
- Version header present

---

## Getting Help

If you encounter issues during migration:

1. **Check the changelog:** [[Template-Changelog]] for what changed
2. **See examples:** Look at updated examples in the `examples/` folder
3. **Ask questions:** [GitHub Discussions](https://github.com/Baesic-Project-Manager/curriculum-dev-kit/discussions)

---

## See Also

- [[Template-Changelog]] — What changed in each version
- [[Templates-Guide]] — Overview of all templates
- [[Examples-Gallery]] — See migrated examples
