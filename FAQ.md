# FAQ & Troubleshooting

Common questions and mistakes to avoid.

---

## Common First-Timer Mistakes

### Mistake 1: Skipping the Brief

**The temptation:** "I'll just start making slides."

**The problem:** You'll run out of time, exceed your slide budget, or miss key content.

**The fix:** Complete Phase 3 first. Always. The brief is non-negotiable.

---

### Mistake 2: Bullet Point Speaker Notes

**The temptation:**
```
• Cover project charter
• Explain stakeholders
• Discuss timeline
```

**The problem:** These don't help you deliver. They're outlines, not scripts.

**The fix:** Write as you would speak. Full sentences, conversational tone.

```
"We've established why initiation matters — now let's get specific
about what you actually produce during this phase."
```

---

### Mistake 3: Ignoring the Timing Math

**The temptation:** "I'll just see how many slides I need."

**The problem:** You'll end up with 50 slides for a 45-minute session.

**The fix:** Calculate your slide budget first:

```
Total time - activities - discussion - buffer = presentation time
Presentation time ÷ 2.5 min/slide = maximum slides
```

Allocations must sum to maximum. No exceptions.

---

### Mistake 4: Research Without Prompts

**The temptation:** "I'll just ask the AI about the topic."

**The problem:** Shallow, unfocused responses. Missing perspectives.

**The fix:** Design your prompts in Phase 1 before executing research in Phase 2.

---

### Mistake 5: Modifying the Brief During Production

**The temptation:** "I just need one more slide for this concept."

**The problem:** This is scope creep. One slide becomes three. Timing breaks.

**The fix:** The brief is LOCKED. If something truly needs to change, stop production, update the brief formally, and adjust allocations elsewhere.

---

## Frequently Asked Questions

### Do I really need to do all four phases?

**For new content:** Yes. Skipping phases leads to shallow content and structural problems.

**For rework:** Use the shortened path (Rework Phase 1 → Phase 3 → Phase 4).

**For expert-mode:** If you deeply know the content, you can skip to Phase 3. But still complete the brief.

---

### How strict is the slide budget?

Very strict. The timing math exists because 2.5 minutes per slide is realistic for teaching. If you have 60 minutes of presentation time, you get 24 slides. Not 25. Not "24 plus a few extras."

If you find yourself needing more slides:
1. Check if content should be cut (Priority LOW → remove)
2. Check if slides can be combined
3. Check if you underestimated your time available

---

### What if the instructor wants changes after the brief is locked?

Reopen the brief, make the change, and adjust allocations to compensate. Don't just add slides.

Example: Adding a new section means removing slides from somewhere else to stay within budget.

---

### Can I use PowerPoint instead of HTML?

Yes, but you lose:
- Version control (HTML is text, diffs easily)
- Component consistency
- Design system enforcement

If you use PowerPoint, still use the brief and speaker notes templates.

---

### How long should speaker notes be?

For a 90-minute session: 8-12 pages of conversational script is typical.

Each slide should have 2-4 paragraphs of delivery notes, plus transition cues.

---

### What's the difference between NotebookLM and Gemini research?

| NotebookLM | Gemini |
|------------|--------|
| Synthesizes YOUR curated sources | Searches the open web |
| Depth — what the literature says | Breadth — what practitioners say |
| Academic/formal perspective | Real-world perspective |

Using both gives you 8 reports covering topics from different angles.

---

## Troubleshooting

### Problem: Slides feel unfocused

**Cause:** Brief wasn't completed or wasn't followed

**Fix:** Return to Phase 3, complete/revise brief, rebuild slides from the brief

---

### Problem: Running out of time during delivery

**Cause:** Timing calculations were optimistic

**Fix:**
1. Recalculate with realistic buffers
2. Reduce slide count
3. Cut LOW priority content

---

### Problem: Speaker notes feel generic

**Cause:** Voice/tone not defined in brief

**Fix:** Review `03-speaker-notes-spec.md`, revise with specific audience in mind

---

### Problem: Research feels thin

**Cause:** Single-tool research or skipped Phase 1-2

**Fix:** Execute full dual-tool methodology

---

### Problem: HTML looks broken

**Cause:** Invalid HTML patterns or missing CSS

**Fix:**
1. Run `validate_module.py` if using scripts
2. Check against `06-qa-checklist.md` HTML section
3. Compare to `presentation-template.html` structure

---

## See Also

- [[Getting-Started]] — First module walkthrough
- [[Four-Phase-Workflow]] — Full methodology
- [[Templates-Guide]] — Template details
