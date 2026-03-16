# Claude Skills Guide — PDF to Markdown Conversion & Editorial Review

**Type:** PDF → Markdown conversion + editorial QA + Notion knowledge base  
**Source:** Anthropic official guide *(publicly available, Jan 2026)*  
**Tools used:** VS Code, Claude, Notion  
**OCR error review:** Manual, line-by-line — no AI assistance  
**Languages:** English (original) + Hungarian (translation)  
**Author of this work:** Kovacs Adam  
**Not affiliated with Anthropic.**

> **📖 Read the corrected guide online:**  
> [English (Notion)]() · [Hungarian (Notion)]() · [English (Markdown)](./corrected/full/guide-corrected-en.md) · [Hungarian (Markdown)](./corrected/full/guide-corrected-hu.md)

---

## What this project is

Anthropic published *The Complete Guide to Building Skills for Claude* as a PDF.
This repository contains:

- A clean, structured Markdown conversion of the full document
- A Hungarian translation of the full document
- Both versions split into individual chapter files for easier navigation and RAG ingestion
- Notion pages for both languages for easy online reading
- A documented log of all errors found and corrected

The conversion and error review was done manually — without AI assistance — as a deliberate
practice exercise in document QA, editorial review, and knowledge base preparation.
AI was used for subsequent tasks: translation, structural review, and Notion formatting.

---

## Why this matters for RAG pipelines

PDF-to-text conversion introduces silent errors that are invisible to casual
readers but critically damaging in retrieval systems. A few examples from this
document:

| OCR error found | Correct value | RAG impact |
|-----------------|---------------|------------|
| `MOP Documentation` | `MCP Documentation` | Queries for "MCP" will miss this chunk entirely |
| `/vl/skills` | `/v1/skills` | Any code generated from this would fail silently |
| `SKILL∙md` | `SKILL.md` | Filename matching logic breaks — throughout the doc |
| `Bash(npπκ*)` | `Bash(npm:*)` | Code block is non-executable garbage |

**12 errors were found and corrected in total.** See [`analysis/errors-found.md`](./analysis/errors-found.md) for the full log.

This is one of the most common and underappreciated problems in knowledge base
construction: the source material looks fine to a human skimming it, but poisons
downstream retrieval.

---

## Repository structure

```
claude-skills-guide-review/
├── README.md
├── original/
│   └── The-Complete-Guide-to-Building-Skill-for-Claude.pdf
├── corrected/
│   ├── full/
│   │   ├── guide-corrected-en.md          ← Full corrected English version
│   │   └── guide-corrected-hu.md          ← Full Hungarian translation
│   └── chapters/
│       ├── eng/
│       │   ├── 00-introduction.md
│       │   ├── 01-fundamentals.md
│       │   ├── 02-planning-and-design.md
│       │   ├── 03-testing-and-iteration.md
│       │   ├── 04-distribution-and-sharing.md
│       │   ├── 05-patterns-and-troubleshooting.md
│       │   ├── 06-resources-and-references.md
│       │   ├── ref-a-quick-checklist.md
│       │   ├── ref-b-yaml-frontmatter.md
│       │   └── ref-c-complete-skill-examples.md
│       └── hun/
│           ├── 00-bevezetes.md
│           ├── 01-alapok.md
│           ├── 02-tervezes-es-kialakitas.md
│           ├── 03-teszteles-es-iteracio.md
│           ├── 04-terjesztes-es-megosztas.md
│           ├── 05-mintak-es-hibaelharitas.md
│           ├── 06-eroforrasok-es-hivatkozasok.md
│           ├── ref-a-gyors-ellenorzolista.md
│           ├── ref-b-yaml-frontmatter.md
│           └── ref-c-teljes-skill-pelda.md
├── assets/
│   └── images/
│       ├── 00.jpg
│       ├── 01.jpg
│       ├── 02.jpg
│       ├── 03.jpg
│       ├── 04.jpg
│       ├── 05.jpg
│       ├── 06.jpg
│       └── 07.jpg
└── analysis/
    └── errors-found.md
```

---

## What I changed structurally

Beyond error correction, the Markdown version improves on the PDF in several ways:

- **YAML frontmatter** added to all files (title, author, editor, date, tags) — ready for ingestion into any RAG system or knowledge base without additional preprocessing
- **Consistent heading hierarchy** (H2 → H3 → H4 → H5) — the PDF's visual formatting implied structure that wasn't encoded; this makes it explicit
- **Code blocks with language hints** (`yaml`, `bash`, `plaintext`, `text`) — enables syntax highlighting and improves chunking quality in RAG pipelines
- **Checkbox syntax corrected** (`- [ ]` instead of `- []`) — the PDF's checkboxes were non-functional in Markdown
- **Chapter files split** — each chapter is an independent, self-contained document for flexible retrieval

---

## Original source

**Title:** The Complete Guide to Building Skills for Claude  
**Publisher:** Anthropic  
**Original PDF:** https://resources.anthropic.com/hubfs/The-Complete-Guide-to-Building-Skill-for-Claude.pdf  
**Published:** January 2026

This repository is an independent editorial and conversion project.
All intellectual property in the original content belongs to Anthropic.

---
