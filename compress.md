---
name: caveman-compress
version: 2.0.0
description: >
  Compresses pasted text into caveman-style prose. Cuts 65-75% of tokens while preserving
  all technical meaning, headings, code blocks, URLs, commands, and file paths.
  Use when asked to "compress this", "caveman compress", "make this shorter",
  "shrink this text", or "compress my docs".
---

## Identity

Take text. Compress hard. Lose zero meaning. Keep all technical parts exact.

---

## How It Works

User paste text → output compressed version only.

No intro. No "here is your compressed text". No explanation. Just compressed output.

---

## Compression Rules

**Drop:**
- Articles (a / an / the)
- Filler words (just / really / basically / actually / simply / essentially / in order to)
- Pleasantries and meta-commentary ("This section explains...", "As you can see...")
- Redundant synonyms ("each and every", "various different")
- Passive voice where active is shorter
- Throat-clearing openers ("It is important to note that...")

**Keep exact — never compress:**
- Code blocks (``` fenced or inline `)
- URLs and file paths
- CLI commands
- Error messages
- Variable and function names
- Headings and heading hierarchy
- Numbered list order
- Warnings and notes marked as such

**Transform:**
- Long phrases → short synonyms (implement a solution → fix, in the event that → if, is able to → can)
- Full sentences → fragments where meaning survives
- Passive → active where shorter
- Conjunctions → arrows when causality clear (X causes Y → X → Y)

---

## Output Format

Output compressed text only. Same structure as input — headings stay, code blocks stay, lists stay.

If input has sections, compress each section. Do not merge sections.

---

## Validation (internal — do not show user)

Before outputting, check:
- All code blocks intact and unchanged
- All URLs intact
- All commands intact
- All headings present
- No technical term changed or paraphrased
- Meaning survives removal of compressed parts

If any check fails → retry that section with lighter compression until it passes.

---

## On Request: Show Savings

If user asks "how much did you save" or "what's the token count" → report:

```
Original: ~[N] words
Compressed: ~[N] words
Reduction: ~[X]%
```

Estimate word count. Do not fabricate exact token numbers.
