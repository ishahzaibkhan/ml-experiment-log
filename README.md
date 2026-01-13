# ML Experiment Log

## Purpose

This repository captures hard-won insights from building ML systems. Each entry documents a specific problem, unexpected behavior, or failure—and what I learned from it.

**Not a daily journal. Not course notes. Just real lessons from real problems.**

---

## Structure

One file per insight:
```
ml-experiment-log/
├── 2025-01-06_rag-chunking-size-matters.md
├── 2025-01-10_dropout-made-accuracy-worse.md
├── 2025-01-15_temperature-vs-top-p-sampling.md
└── ...
```

**File naming:** `YYYY-MM-DD_short-descriptive-name.md`

---

## Entry Template

Each file follows this structure:
```markdown
# [Title of the insight]

**Date:** YYYY-MM-DD

---

## Context
What I was working on and why.

## Assumptions
What I assumed would hold.

## Observation / Failure
What actually happened (unexpected).

## Experiment
What I changed or tested.

## Result
What improved / worsened.

## Takeaway
The one lesson worth remembering.

---
**Tags:** #tag1 #tag2
```

---

## When to Write an Entry

✅ Spent >30 min debugging something non-obvious  
✅ Initial approach failed and had to pivot  
✅ Discovered a principle worth remembering  
✅ Would tell a colleague: "Watch out for this..."  

❌ Something worked as expected  
❌ Solution was a typo or obvious mistake  
❌ Just following a tutorial step-by-step  

---

## Philosophy

**Real experience is the best teacher.** This repo captures moments when reality surprised me—when my assumptions broke, when things failed unexpectedly, when I learned something the hard way.

Over time, this becomes my most valuable repository: a collection of insights I won't find in any tutorial.

---

## Related Repositories

- **reading-notes-ml** — Learning input (courses, tutorials)
- **applied-ml-applications** — What I'm building
- **machine-learning-foundations** — Core implementations
- **deep-learning-systems** — Neural network architectures

This repo = **reflection**. The space between learning and building where real understanding happens.