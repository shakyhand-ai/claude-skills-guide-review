# Error Log — PDF to Markdown Conversion

**Document:** The Complete Guide to Building Skills for Claude  
**Source:** Anthropic (Jan 2026)  
**Reviewed by:** Kovacs Adam  
**Review date:** 2026-03-16  
**Total errors found:** 12  
**Review method:** Manual, line-by-line — no AI assistance

---

## Error classification

| Category | Count |
|----------|-------|
| Critical — breaks downstream systems | 4 |
| Technical term corruption | 3 |
| Number / letter swap | 1 |
| Filename / path corruption | 2 |
| Markdown syntax errors | 2 |

---

## Critical errors

These errors would silently corrupt any RAG pipeline, code generator,
or documentation system relying on this content.

---

### ERR-01 — API endpoint corruption

**Location:** Distribution and Sharing chapter → "Using skills via API" → Key capabilities  
**Original (PDF):** `/vl/skills`  
**Corrected:** `/v1/skills`  
**Error type:** OCR — lowercase `l` substituted for digit `1`

**Impact:** Any developer copying this endpoint into code would get a 404.
A RAG system asked "what is the skills API endpoint?" would return the wrong value.
This is the most dangerous class of OCR error — it looks plausible at a glance.

---

### ERR-02 — Technical term corruption

**Location:** Resources and References chapter → Official Documentation  
**Original (PDF):** `MOP Documentation`  
**Corrected:** `MCP Documentation`  
**Error type:** OCR — `C` misread as `O`

**Impact:** Any semantic search for "MCP" documentation would miss this chunk.
In a knowledge base, this effectively makes the reference invisible.
MCP (Model Context Protocol) is the central integration technology the entire
document is built around — this error corrupts the most important reference in
the Resources chapter.

---

### ERR-03 — Corrupted code example (allowed-tools field)

**Location:** Reference B — YAML Frontmatter → All optional fields  
**Original (PDF):** `"Bashfpython:*) Bash(npπκ*) WebFetch"`  
**Corrected:** `"Bash(python:*) Bash(npm:*) WebFetch"`  
**Error type:** OCR — multiple character corruptions in a single line (`f` for `(`, Greek letters `π` and `κ` for `m` and `*`)

**Impact:** The most visually obvious error in the document.
The code example is completely non-functional. A developer using this
as a reference would produce invalid YAML that Claude would reject.

---

### ERR-04 — Version number corrupted

**Location:** Planning and Design chapter → Field requirements → metadata example  
**Original (PDF):** `version: 1.Q.Q`  
**Corrected:** `version: 1.0.0`  
**Error type:** OCR — digit `0` misread as letter `Q`

**Impact:** Directly misleads about valid YAML metadata syntax.
A developer following this example would produce invalid version strings
in their skill metadata.

---

## Technical term errors

---

### ERR-05 — Filename rendered with wrong punctuation (repeated)

**Location:** Multiple — Fundamentals, Core Design Principles, Patterns chapter, Troubleshooting  
**Original (PDF):** `SKILL∙md` (interpunct / middle dot `·`)  
**Corrected:** `SKILL.md` (standard period `.`)  
**Error type:** OCR / encoding — `·` substituted for `.`  
**Occurrences:** 3 separate instances

**Impact:** This is the single most important filename in the entire document —
every skill is built around it. The document itself states the name is
case-sensitive and no variations are accepted. Ironically, the PDF's own OCR
violated this rule. Any automated system parsing filenames from this document
would extract the wrong value.

---

### ERR-06 — Skill name example violates its own rule

**Location:** Planning and Design chapter → YAML Frontmatter → Minimal required format  
**Original (PDF):** `your-skiLl-name`  
**Corrected:** `your-skill-name`  
**Error type:** OCR — stray capital `L`

**Impact:** The document explicitly states skill names must be kebab-case
with no capitals. The example in the code block violated this rule —
directly contradicting the instruction it was meant to illustrate.

---

### ERR-07 — "AI" rendered as "Al" (repeated)

**Location:** Distribution and Sharing chapter; Patterns chapter  
**Original (PDF):** `Al-powered` / `Al platforms`  
**Corrected:** `AI-powered` / `AI platforms`  
**Error type:** OCR — capital `I` misread as lowercase `l`  
**Occurrences:** 2 instances

**Impact:** Lower severity, but noteworthy — a knowledge base query for
"AI platforms" or "AI-powered" would not match chunks containing "Al".

---

## Number / letter swap errors

---

### ERR-08 — Sequential step number corrupted

**Location:** Patterns and Troubleshooting chapter → Pattern 2: Multi-MCP coordination  
**Original (PDF):** `Phase A: Notification (Slack MCP)`  
**Corrected:** `Phase 4: Notification (Slack MCP)`  
**Error type:** OCR — digit `4` misread as letter `A`

**Impact:** Breaks the sequential numbering of a 4-phase workflow example
(Phase 1 → Phase 2 → Phase 3 → Phase A makes no sense).
Any system parsing this workflow structure would miscount the steps.

---

## Filename / path errors

---

### ERR-09 — Path separator corrupted

**Location:** Planning and Design chapter → Best Practices → Reference bundled resources  
**Original (PDF):** `references∕api-patterns.md` (fraction slash `∕`)  
**Corrected:** `references/api-patterns.md` (standard forward slash `/`)  
**Error type:** OCR / encoding — Unicode fraction slash substituted for standard path separator

**Impact:** Any system parsing file paths from this document would produce
an invalid path. The fraction slash (`U+2215`) is visually identical to a
forward slash but functionally different in all file systems and URL parsers.

---

### ERR-10 — Extraneous space in tool name

**Location:** Testing and Iteration chapter → Using the skill-creator skill  
**Original (PDF):** `skill- creator skill`  
**Corrected:** `skill-creator skill`  
**Error type:** OCR — space inserted into hyphenated name

**Impact:** The skill name `skill-creator` would not match if a user searched
for it or invoked it with the space-corrupted version.

---

## Markdown syntax errors

These errors were introduced not by OCR but by the conversion process —
the PDF's visual formatting was not faithfully translated to functional Markdown.

---

### ERR-11 — Non-functional checkboxes

**Location:** Reference A — Quick Checklist (throughout)  
**Original (PDF/conversion):** `- []` (no space inside brackets)  
**Corrected:** `- [ ]` (space inside brackets)  
**Error type:** Markdown syntax — GitHub-Flavored Markdown requires a space

**Impact:** All 20 checkboxes in the checklist rendered as plain text
instead of interactive checkboxes. The entire Reference A section
was non-functional as a Markdown document.

---

### ERR-12 — Ambiguous YAML delimiter representation

**Location:** Reference A — Quick Checklist → "During development"  
**Original:** `— delimiters` (em dash used to represent `---`)  
**Corrected:** `---` (three hyphens, the actual YAML delimiter syntax)  
**Error type:** Typographic substitution

**Impact:** A developer reading this checklist item would not know what
the actual delimiter syntax looks like. The document elsewhere correctly
uses `---` in code blocks, but the checklist used a decorative em dash.

---

## Summary for RAG pipeline builders

If you are using this document as a source in a knowledge base or RAG system,
the following retrieval queries would have returned wrong or empty results
from the uncorrected PDF:

| Query | Problem in original | Status in corrected version |
|-------|--------------------|-----------------------------|
| "MCP documentation" | Returns nothing (chunk says "MOP") | ✓ Fixed |
| "skills API endpoint" | Returns `/vl/skills` — wrong | ✓ Fixed |
| "SKILL.md" | Matches `SKILL∙md` inconsistently | ✓ Fixed |
| "allowed-tools syntax" | Returns garbage code example | ✓ Fixed |
| "AI-powered" | Misses chunks with "Al-powered" | ✓ Fixed |

---
