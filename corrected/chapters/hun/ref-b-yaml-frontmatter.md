---
title: "B függelék: YAML frontmatter"
parent: "Teljes útmutató Claude-skillek készítéséhez"
chapter_number: "B"
type: "appendix"
author: "Anthropic"
editor: ["Kovacs Adam"]
translator: ["Kovacs Adam"]
original_language: "English"
language: "Hungarian"
date: "2026-03-16"
character_count: "1644"
tags:
  - "YAML frontmatter"
  - "Kötelező mezők"
  - "Opcionális mezők"
  - "Biztonsági korlátozások"
  - "Skill metaadatok"
---

# B függelék: *YAML frontmatter*

## **Kötelező mezők**

```text
---
name: skill-neve-kebab-case-ben
description: Mit csinál és mikor kell használni. Tartalmazzon
specifikus aktiválási kifejezéseket.
---
```

## **Összes opcionális mező**

```text
name: skill-neve
description: [kötelező leírás]
license: MIT # Opcionális: Nyílt forráskódú licenc
allowed-tools: "Bash(python:*) Bash(npm:*) WebFetch" # Opcionális:
Eszközhozzáférés korlátozása
metadata: # Opcionális: Egyedi mezők
    author: Cég neve
    version: 1.0.0
    mcp-server: szerver-neve
    category: productivity
    tags: [project-management, automation]
    documentation: <https://example.com/docs>
    support: <support@example.com>
```

## **Biztonsági megjegyzések**

### **Engedélyezett:**

> - Bármilyen standard YAML-típus (karakterláncok, számok, logikai értékek, listák, objektumok)
> - Egyedi metaadatmezők
> - Hosszú leírások (legfeljebb 1024 karakter)

### **Tiltott:**

> - XML szögletes zárójelek (< >) – biztonsági korlátozás
> - Kódvégrehajtás YAML-ban (biztonságos YAML-értelmezőt használ)
> - „claude" vagy „anthropic" előtaggal ellátott skillekk (fenntartott)

---
