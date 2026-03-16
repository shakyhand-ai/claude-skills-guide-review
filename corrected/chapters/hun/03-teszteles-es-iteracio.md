---
title: "Tesztelés és iteráció"
parent: "Teljes útmutató Claude-skillek készítéséhez"
chapter_number: "03"
author: "Anthropic"
editor: ["Kovacs Adam"]
translator: ["Kovacs Adam"]
original_language: "English"
language: "Hungarian"
date: "2026-03-16"
character_count: "6129"
tags:
  - "Skill tesztelés"
  - "Aktiválási tesztek"
  - "Funkcionális tesztek"
  - "Teljesítménymérés"
  - "skill-creator"
  - "Iteráció"
  - "Visszajelzés"
---

# Tesztelés és iteráció

![image](../../../assets/images/03.jpg)

A skillekket az igényektől függően különböző szigorúsági szinten lehet tesztelni:

> - **Kézi tesztelés a Claude.ai-on** – Futtass lekérdezéseket közvetlenül, és figyeld meg a viselkedést. Gyors iteráció, nincs szükség beállításra.
> - **Szkriptelt tesztelés a Claude Code-ban** – Automatizáld a teszteseteket az ismételhető érvényesítéshez változtatások esetén.
> - **Programmatikus tesztelés a Skills API-n keresztül** – Épül kiértékelési rendszereket, amelyek szisztematikusan futnak meghatározott tesztkészletekkel szemben.

Válaszd a minőségi követelményeidnek és a skill láthatóságának megfelelő megközelítést. Egy kis csapat által belsőleg használt skillnek más tesztelési igényei vannak, mint egy ezres nagyságrendű vállalati felhasználóknak szánt skillnek.

**Profi tipp:** Egyetlen feladaton iterálj, mielőtt bővíted a hatókört

Tapasztalataink szerint a legeredményesebb skillkészítők egyetlen kihívást jelentő feladaton iterálnak, amíg Claude sikerrel nem jár, majd a nyerő megközelítést beépítik a skillbe. Ez kihasználja Claude kontextuson belüli tanulását, és gyorsabb visszajelzést ad a széles körű tesztelésnél. Ha megvan a működő alap, bővítsd többszörös tesztesetekre a lefedettség érdekében.

---

## **Ajánlott tesztelési megközelítés**

Korai tapasztalataink alapján a hatékony skill-tesztelés általában három területet fed le:

### 1. **Aktiválási tesztek**

**Cél:** Annak biztosítása, hogy a skill a megfelelő időpontokban töltődjön be.

**Tesztesetek:**

> - `✓` Aktiválódik nyilvánvaló feladatoknál
> - `✓` Aktiválódik átfogalmazott kéréseknél
> - `×` Nem aktiválódik nem kapcsolódó témáknál

**Példa tesztkészlet:**

```text
Aktiválódnia kell:
    - „Segíts beállítani egy új ProjectHub munkaterületet"
    - „Létre kell hoznom egy projektet a ProjectHubban"
    - „Inicializálj egy ProjectHub projektet a Q4 tervezéshez"

NEM szabad aktiválódnia:
    - „Milyen az idő San Franciscóban?"
    - „Segíts Python-kódot írni"
    - „Hozz létre egy táblázatot" (hacsak a ProjectHub skill
      nem kezeli a táblázatokat)
```

### 2. **Funkcionális tesztek**

**Cél:** Annak ellenőrzése, hogy a skill helyes kimeneteket produkál.

**Tesztesetek:**

> - Érvényes kimenetek generálódnak
> - API-hívások sikeresek
> - Hibakezelés működik
> - Szélső esetek lefedve

**Példa:**

```text
Teszt: Projekt létrehozása 5 feladattal
Adott: „Q4 Tervezés" nevű projekt, 5 feladatleírás
Amikor: A skill végrehajtja a munkafolyamatot
Akkor:
    - Projekt létrehozva a ProjectHubban
    - 5 feladat létrehozva helyes tulajdonságokkal
    - Minden feladat hozzárendelve a projekthez
    - Nincsenek API-hibák
```

### 3. **Teljesítmény-összehasonlítás**

**Cél:** Annak bizonyítása, hogy a skill javítja az eredményeket az alapértékhez képest.

Használd a *Sikerkritériumok meghatározása* részben szereplő mutatókat. Íme, hogyan nézhet ki egy összehasonlítás:

**Alapérték összehasonlítás:**

```text
Skill nélkül:
- A felhasználó minden alkalommal megadja az utasításokat
- 15 üzenetváltás
- 3 sikertelen API-hívás újrapróbálkozással
- 12 000 felhasznált token

Skillel:
- Automatikus munkafolyamat-végrehajtás
- Mindössze 2 pontosító kérdés
- 0 sikertelen API-hívás
- 6 000 felhasznált token
```

---

## **A skill-creator skill használata**

A skill-creator skill – amely elérhető a Claude.ai-on a bővítménykönyvtárból vagy letöltve a Claude Code-hoz – segíthet skillekk készítésében és iterálásában. Ha van egy MCP-szervered és ismered a top 2–3 munkafolyamatodat, egyetlen ülés alatt összerakható és tesztelhető egy működő skill – általában 15–30 perc alatt.

### **Skillekk létrehozása**

> - Skillekk generálása természetes nyelvű leírásokból
> - Megfelelően formázott SKILL.md előállítása frontmatterrel
> - Aktiválási kifejezések és struktúra javaslata

### **Skillekk felülvizsgálata**

> - Általános problémák jelzése (homályos leírás, hiányzó aktiválók, strukturális hibák)
> - Potenciális túl- és alulaktiválási kockázatok azonosítása
> - Tesztesetek javaslata a skill deklarált célja alapján

### **Iteratív fejlesztés**

> - Miután használtad a skillt és szélső esetekbe vagy hibákba ütköztél, hozd vissza ezeket a példákat a skill-creatorhoz
> - Példa: „Használd az ebben a csevegésben azonosított problémákat és megoldásokat a skill [konkrét szélső eset] kezelésének javítására"

### **Használathoz:**

```text
„Használd a skill-creator skillt, hogy segíts összerakni egy skillt a [felhasználási esetedhez]"
```

**Megjegyzés:** *A skill-creator segít a skillekk tervezésében és finomításában, de nem hajt végre automatizált tesztkészleteket, és nem produkál kvantitatív kiértékelési eredményeket.*

---

## **Iteráció visszajelzések alapján**

A skillekk élő dokumentumok. Tervezz iterációra az alábbiak alapján:

### **Alulaktiválás jelei:**

> - A skill nem töltődik be, amikor kellene
> - A felhasználók manuálisan engedélyezik
> - Ügyfélszolgálati kérdések arról, mikor kell használni

**Megoldás:** Adj hozzá több részletet és árnyalatot a leíráshoz – ez tartalmazhat kulcsszavakat, különösen technikai kifejezéseket

### **Túlaktiválás jelei:**

> - A skill nem kapcsolódó lekérdezéseknél is betöltődik
> - A felhasználók kikapcsolják
> - Zavartság a célját illetően

**Megoldás:** Adj hozzá negatív aktiválókat, légy konkrétabb

### **Végrehajtási problémák:**

> - Következetlen eredmények
> - API-hívási hibák
> - Felhasználói javítások szükségesek

**Megoldás:** Javítsd az utasításokat, adj hozzá hibakezelést

---
