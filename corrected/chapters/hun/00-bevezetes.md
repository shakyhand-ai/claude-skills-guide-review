---
title: "Bevezetés"
parent: "Teljes útmutató Claude-skillek készítéséhez"
chapter_number: "00"
author: "Anthropic"
editor: ["Kovacs Adam"]
translator: ["Kovacs Adam"]
original_language: "English"
language: "Hungarian"
date: "2026-03-16"
character_count: "2847"
tags:
  - "Skill alapfogalmak"
  - "MCP integráció"
  - "Munkafolyamat-automatizálás"
  - "Claude testreszabás"
---

# Bevezetés

A `skill` (készség) egy egyszerű mappába csomagolt utasításkészlet, amely megtanítja Claude-nak, hogyan kezeljen adott feladatokat vagy munkafolyamatokat. A skillekk az egyik legerőteljesebb módszer arra, hogy Claude-ot a saját igényeidre szabd. Ahelyett, hogy minden egyes beszélgetésben újra elmagyaráznád a preferenciáidat, folyamataidat és szakterületi tudásodat, a skillekkel egyszer megtaníthatod Claude-ot, és minden alkalommal profitálhatsz belőle.

A skillek akkor igazán hasznosak, ha ismétlődő munkafolyamataid vannak: frontend-tervek generálása specifikációkból, konzisztens módszertanú kutatás végzése, a csapatod stílusútmutatóját követő dokumentumok készítése, vagy többlépéses folyamatok vezénylése. Jól működnek együtt Claude beépített képességeivel, mint a kódvégrehajtás és a dokumentumkészítés. Az MCP-integrációkat fejlesztők számára a skillek egy újabb erős réteget adnak hozzá, segítve a nyers eszközhozzáférés megbízható, optimalizált munkafolyamattá alakítását.

Ez az útmutató mindent lefed, amit az eredményes skillkészítéshez tudni kell – a tervezéstől és a szerkezettől kezdve a tesztelésen át a terjesztésig. Akár magadnak, akár a csapatodnak, akár a közösségnek készítesz skillt, gyakorlati mintákat és valós példákat találsz itt.

**Mit fogsz megtanulni:**

- A skill-szerkezet technikai követelményei és bevált gyakorlatai
- Önálló skillekre és MCP-fejlesztett munkafolyamatokra vonatkozó minták
- Különböző felhasználási esetekben bevált megközelítések
- Skillek tesztelése, iterálása és terjesztése

**Kinek szól ez az útmutató:**

- Fejlesztőknek, akik azt szeretnék, hogy Claude következetesen kövessen meghatározott munkafolyamatokat
- Haladó felhasználóknak, akik szabályozni kívánják Claude viselkedését
- Csapatoknak, amelyek szervezetük egészére egységesíteni akarják Claude működését

**Két útvonal az útmutatón át:**

Önálló skilleket készítesz? Összpontosíts az Alapokra, a Tervezés és kialakításra, valamint az 1–2. kategóriára. MCP-integrációt fejlesztesz? A *„Skillekk + MCP"* fejezet és a 3. kategória a te utad. Mindkét útvonal ugyanazokra a technikai követelményekre épül, de te döntöd el, mi releváns a te esetedben.

**Mit kapsz tőle:** Az útmutató végére egyetlen ülés alatt képes leszel egy működő skillt összerakni. Az első működő skill elkészítése és tesztelése a skill-creator segítségével nagyjából 15–30 percet vesz igénybe.

Vágjunk bele.

---
