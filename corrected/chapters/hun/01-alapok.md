---
title: "Alapok"
parent: "Teljes útmutató Claude-skillek készítéséhez"
chapter_number: "01"
author: "Anthropic"
editor: ["Kovacs Adam"]
translator: ["Kovacs Adam"]
original_language: "English"
language: "Hungarian"
date: "2026-03-16"
character_count: "4014"
tags:
  - "Skill szerkezet"
  - "SKILL.md"
  - "Progresszív közzététel"
  - "Összeilleszthetőség"
  - "Hordozhatóság"
  - "MCP csatlakozók"
---

# Alapok

## **Mi az a skill?**

![image](../../../assets/images/01.jpg)

**Egy skill egy mappából áll, amely tartalmazza:**

> - `SKILL.md` (kötelező): Markdown formátumú utasítások YAML frontmatterrel
> - `scripts/` (opcionális): Futtatható kód (Python, Bash stb.)
> - `references/` (opcionális): Dokumentáció, amelyet szükség esetén tölt be
> - `assets/` (opcionális): Sablonok, betűtípusok, ikonok a kimenethez

## **Alapvető tervezési elvek**

### **Progresszív közzététel**

A skillekk háromszintű rendszert alkalmaznak:

> - **Első szint (YAML frontmatter):** Mindig betöltődik Claude rendszerpromptjába. Éppen annyi információt ad, amennyiből Claude tudja, mikor kell az egyes skillekket alkalmazni – anélkül, hogy mindent a kontextusba töltene.
> - **Második szint (SKILL.md törzse):** Akkor töltődik be, amikor Claude úgy ítéli, hogy a skill releváns az aktuális feladathoz. Tartalmazza a teljes utasítást és iránymutatást.
> - **Harmadik szint (Kapcsolt fájlok):** A skill könyvtárában elhelyezett kiegészítő fájlok, amelyeket Claude csak szükség esetén keres elő és olvas be.

Ez a progresszív közzététel minimalizálja a tokenfelhasználást, miközben megőrzi a szakterületi tudást.

### **Összeilleszthetőség**

Claude egyszerre több skillt is betölthet. A te skillkedd jól működjön együtt másokkal – ne feltételezze, hogy ő az egyetlen elérhető képesség.

### **Hordozhatóság**

A skillekk azonos módon működnek a Claude.ai-on, a Claude Code-ban és az API-n keresztül. Egyszer készítsd el, és minden felületen módosítás nélkül használhatod – feltéve, hogy a környezet támogatja a skill esetleges függőségeit.

---

## **MCP-fejlesztőknek: Skillekk + csatlakozók**

*Önálló skillekket készítesz MCP nélkül? Ugorj a Tervezés és kialakítás részre – visszatérhetsz ide bármikor.*

Ha már van egy **működő MCP-szervered**, a nehezén túl vagy. A skillekk a tudásréteg fölötte – rögzítik azokat a munkafolyamatokat és bevált gyakorlatokat, amelyeket már ismersz, hogy Claude következetesen alkalmazhassa őket.

## **A konyhai hasonlat**

> **Az MCP biztosítja a profi konyhát:** hozzáférést az eszközökhöz, alapanyagokhoz és berendezésekhez.
>
> **A skillekk adják a recepteket:** lépésről lépésre szóló utasításokat arra, hogyan alkoss valami értékeset.

Együtt lehetővé teszik, hogy a felhasználók bonyolult feladatokat végezzenek el anélkül, hogy minden egyes lépést maguknak kellene kitalálniuk.

Hogyan működnek együtt:

| MCP (Kapcsolódás) | Skillekk (Tudás) |
|---|---|
| Csatlakoztatja Claude-ot a szolgáltatásodhoz (Notion, Asana, Linear stb.) | Megtanítja Claude-nak, hogyan használja hatékonyan a szolgáltatásodat |
| Valós idejű adathozzáférést és eszközhívást biztosít | Rögzíti a munkafolyamatokat és bevált gyakorlatokat |
| Mit tud tenni Claude | Hogyan tegye azt Claude |

## **Miért fontos ez az MCP-felhasználóid szempontjából**

### **Skillekk nélkül:**

> - A felhasználók csatlakoztatják az MCP-t, de nem tudják, mi a következő lépés
> - Ügyfélszolgálati jegyek: „Hogyan csináljak X-et az integrációddal?"
> - Minden beszélgetés nulláról indul
> - Következetlen eredmények, mert a felhasználók különbözőképpen promptolnak
> - A felhasználók a csatlakozódat hibáztatják, holott valójában munkafolyamat-útmutatás hiányzik

### **Skillekkel:**

> - Az előre elkészített munkafolyamatok szükség esetén automatikusan aktiválódnak
> - Következetes, megbízható eszközhasználat
> - Bevált gyakorlatok minden interakcióba beépítve
> - Alacsonyabb tanulási görbe az integráció használatához

---
