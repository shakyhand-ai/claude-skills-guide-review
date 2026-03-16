---
title: "A függelék: Gyors ellenőrzőlista"
parent: "Teljes útmutató Claude-skillek készítéséhez"
chapter_number: "A"
type: "appendix"
author: "Anthropic"
editor: ["Kovacs Adam"]
translator: ["Kovacs Adam"]
original_language: "English"
language: "Hungarian"
date: "2026-03-16"
character_count: "1946"
tags:
  - "Ellenőrzőlista"
  - "Skill validálás"
  - "Fejlesztési folyamat"
  - "Minőségbiztosítás"
---

# A függelék: *Gyors ellenőrzőlista*

Ezzel az ellenőrzőlistával érvényesítsd a skillt feltöltés előtt és után. Ha gyorsabb kezdést szeretnél, a skill-creator skillel generálj egy első vázlatot, majd futtasd végig ezt a listát, hogy ne maradjon ki semmi.

## **Kezdés előtt**

> - [ ] 2–3 konkrét felhasználási eset azonosítva
> - [ ] Eszközök azonosítva (beépített vagy MCP)
> - [ ] Ez az útmutató és a példa skillekk átnézve
> - [ ] Mappaszerkezet megtervezve

## **Fejlesztés közben**

> - [ ] Mappa kebab-case névvel
> - [ ] SKILL.md fájl létezik (pontos helyesírással)
> - [ ] YAML frontmatter `---` határolókkal
> - [ ] name mező: kebab-case, szóköz és nagybetű nélkül
> - [ ] description tartalmaz MIT és MIKOR információt
> - [ ] Nincs XML-tag (< >) sehol
> - [ ] Az utasítások egyértelműek és cselekvőképesek
> - [ ] Hibakezelés beépítve
> - [ ] Példák megadva
> - [ ] References egyértelműen hivatkozva

## **Feltöltés előtt**

> - [ ] Aktiválás tesztelve nyilvánvaló feladatokon
> - [ ] Aktiválás tesztelve átfogalmazott kéréseken
> - [ ] Ellenőrizve, hogy nem kapcsolódó témáknál nem aktiválódik
> - [ ] Funkcionális tesztek átmentek
> - [ ] Eszközintegráció működik (ha alkalmazható)
> - [ ] .zip fájlként tömörítve

## **Feltöltés után**

> - [ ] Tesztelve valós beszélgetésekben
> - [ ] Figyeld az al- és túlaktiválást
> - [ ] Gyűjtsd a felhasználói visszajelzéseket
> - [ ] Iterálj a leíráson és az utasításokon
> - [ ] Frissítsd a verziót a metaadatokban

---
