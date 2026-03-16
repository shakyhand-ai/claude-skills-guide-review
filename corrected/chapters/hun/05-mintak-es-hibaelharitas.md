---
title: "Minták és hibaelhárítás"
parent: "Teljes útmutató Claude-skillek készítéséhez"
chapter_number: "05"
author: "Anthropic"
editor: ["Kovacs Adam"]
translator: ["Kovacs Adam"]
original_language: "English"
language: "Hungarian"
date: "2026-03-16"
character_count: "11906"
tags:
  - "Skill tervezési minták"
  - "Szekvenciális vezénylés"
  - "Multi-MCP koordináció"
  - "Iteratív finomítás"
  - "Kontextusérzékeny eszközválasztás"
  - "Szakterületi intelligencia"
  - "Hibaelhárítás"
  - "MCP kapcsolati problémák"
---

# Minták és hibaelhárítás

![image](../../../assets/images/05.jpg)

Ezek a minták a korai adopter és belső csapatok által készített skillekből bukkantak elő. Általánosan bevált megközelítéseket képviselnek, nem előíró sablonokat.

## **A megközelítés kiválasztása:** *Probléma-elsőként vs. eszköz-elsőként*

Képzelj el egy barkácsboltot. Bemehetsz egy problémával – „meg kell javítanom a konyhai szekrényt" –, és egy alkalmazott mutatja a megfelelő eszközöket. Vagy választhatsz egy új fúrógépet, és megkérdezed, hogyan használd az adott munkához.

A skillekk ugyanígy működnek:

> - **Probléma-elsőként:** „Be kell állítanom egy projekt-munkaterületet" → A skill vezényeli a megfelelő MCP-hívásokat a megfelelő sorrendben. A felhasználók eredményeket írnak le; a skill kezeli az eszközöket.
> - **Eszköz-elsőként:** „Csatlakoztatva van a Notion MCP" → A skill megtanítja Claude-nak az optimális munkafolyamatokat és bevált gyakorlatokat. A felhasználóknak megvan a hozzáférés; a skill adja a szakértelmet.

A legtöbb skill az egyik irányba hajlik. Annak tudása, melyik keretezés illik a felhasználási esetedhez, segít kiválasztani a megfelelő alábbi mintát.

---

### **1. minta:** Szekvenciális munkafolyamat-vezénylés

**Alkalmazd, amikor:** A felhasználóidnak meghatározott sorrendű, többlépéses folyamatokra van szükségük.

**Példaszerkezet:**

```text
## Munkafolyamat: Új ügyfél onboardingja

### 1. lépés: Fiók létrehozása
MCP-eszköz hívása: 'create_customer'
Paraméterek: name, email, company

### 2. lépés: Fizetés beállítása
MCP-eszköz hívása: 'setup_payment_method'
Várakozás: fizetési mód ellenőrzése

### 3. lépés: Előfizetés létrehozása
MCP-eszköz hívása: 'create_subscription'
Paraméterek: plan_id, customer_id (az 1. lépésből)

### 4. lépés: Üdvözlő e-mail küldése
MCP-eszköz hívása: 'send_email'
Sablon: welcome_email_template
```

**Kulcstechnikák:**

> - Explicit lépéssorrend
> - Függőségek a lépések között
> - Érvényesítés minden szakaszban
> - Visszagörgetési utasítások hibák esetén

---

### **2. minta:** Több MCP-s koordináció

**Alkalmazd, amikor:** A munkafolyamatok több szolgáltatásra terjednek ki.

**Példa:** *Design-fejlesztés átadás*

```text
### 1. fázis: Design-exportálás (Figma MCP)
1. Design-eszközök exportálása Figmából
2. Design-specifikációk generálása
3. Eszközjegyzék létrehozása

### 2. fázis: Eszköztárolás (Drive MCP)
1. Projektmappa létrehozása a Drive-ban
2. Minden eszköz feltöltése
3. Megosztható hivatkozások generálása

### 3. fázis: Feladatlétrehozás (Linear MCP)
1. Fejlesztési feladatok létrehozása
2. Eszközhivatkozások csatolása a feladatokhoz
3. Hozzárendelés a fejlesztői csapathoz

### 4. fázis: Értesítés (Slack MCP)
1. Átadási összefoglaló posztolása a #engineering csatornába
2. Eszközhivatkozások és feladathivatkozások feltüntetésével
```

**Kulcstechnikák:**

> - Egyértelmű fázisszétválasztás
> - Adatátadás az MCP-k között
> - Érvényesítés a következő fázisba lépés előtt
> - Centralizált hibakezelés

---

### **3. minta:** Iteratív finomítás

**Alkalmazd, amikor:** A kimenet minősége iterációval javítható.

**Példa:** *Jelentésgenerálás*

```text
## Iteratív jelentéskészítés

### Kezdeti vázlat
    1. Adatok lekérése MCP-n keresztül
    2. Első vázlat jelentés generálása
    3. Mentés ideiglenes fájlba

### Minőségellenőrzés
    1. Érvényesítési szkript futtatása: 'scripts/check_report.py'
    2. Problémák azonosítása:
    - Hiányzó fejezetek
    - Inkonzisztens formázás
    - Adatérvényesítési hibák

### Finomítási hurok
    1. Minden azonosított probléma kezelése
    2. Az érintett fejezetek újragenerálása
    3. Újraérvényesítés
    4. Ismétlés, amíg el nem éri a minőségi küszöbértéket

### Véglegesítés
    1. Végső formázás alkalmazása
    2. Összefoglaló generálása
    3. Végső verzió mentése
```

**Kulcstechnikák:**

> - Explicit minőségi kritériumok
> - Iteratív fejlesztés
> - Érvényesítési szkriptek
> - Tudni, mikor kell abbahagyni az iterálást

---

### **4. minta:** Kontextusérzékeny eszközválasztás

**Alkalmazd, amikor:** Ugyanaz az eredmény, de eltérő eszközökkel a kontextustól függően.

**Példa:** *Fájltárolás*

```text
## Intelligens fájltárolás

### Döntési fa
    1. Fájltípus és méret ellenőrzése
    2. Legjobb tárolási hely meghatározása:
    - Nagy fájlok (>10 MB): Felhőtárolás MCP használata
    - Együttműködési dokumentumok: Notion/Docs MCP
    - Kódfájlok: GitHub MCP
    - Ideiglenes fájlok: Helyi tárolás

### Tárolás végrehajtása

Döntés alapján:
    - Megfelelő MCP-eszköz hívása
    - Szolgáltatásspecifikus metaadatok alkalmazása
    - Hozzáférési hivatkozás generálása

### Kontextus biztosítása a felhasználónak

Magyarázd el, miért azt a tárolást választottad
```

**Kulcstechnikák:**

> - Egyértelmű döntési kritériumok
> - Tartalék lehetőségek
> - Átláthatóság a döntések kapcsán

---

### **5. minta:** Szakterületi intelligencia

**Alkalmazd, amikor:** A skill az eszközhozzáférésen túlmutató speciális tudást ad hozzá.

**Példa:** *Pénzügyi megfelelőség*

```text
## Fizetésfeldolgozás megfelelőségi ellenőrzéssel

### Feldolgozás előtt (Megfelelőségi ellenőrzés)
1. Tranzakció részleteinek lekérése MCP-n keresztül
2. Megfelelőségi szabályok alkalmazása:
    - Szankciós listák ellenőrzése
    - Joghatósági engedélyek ellenőrzése
    - Kockázati szint felmérése
3. Megfelelőségi döntés dokumentálása

### Feldolgozás
HA megfelelőség teljesül:
    - Fizetésfeldolgozó MCP-eszköz hívása
    - Megfelelő csalásszűrők alkalmazása
    - Tranzakció feldolgozása
EGYÉB esetben:
    - Megjelölés felülvizsgálatra
    - Megfelelőségi eset létrehozása

### Auditnaplók
    - Minden megfelelőségi ellenőrzés naplózása
    - Feldolgozási döntések rögzítése
    - Auditjelentés generálása
```

**Kulcstechnikák:**

> - Szakterületi szakértelem beágyazva a logikába
> - Megfelelőség cselekvés előtt
> - Átfogó dokumentáció
> - Egyértelmű irányítás

---

## Hibaelhárítás

### **A skill nem töltődik fel**

#### **Hiba:** *„Nem található SKILL.md a feltöltött mappában"*

**Ok:** A fájl neve nem pontosan `SKILL.md`

**Megoldás:**

> - Nevezd át `SKILL.md`-re (kis-nagybetű érzékeny)
> - Ellenőrizd ezzel: `ls -la` – `SKILL.md`-nek kell megjelennie

#### **Hiba:** *„Érvénytelen frontmatter"*

**Ok:** YAML formázási probléma

Általános hibák:

```text
# Hibás – hiányzó határolók
name: my-skill
description: Dolgokat csinál

# Hibás – lezáratlan idézőjelek
name: my-skill
description: "Dolgokat csinál

# Helyes
---
name: my-skill
description: Dolgokat csinál
---
```

#### **Hiba:** *„Érvénytelen skill-név"*

Ok: A névben szóköz vagy nagybetű szerepel

```text
# Hibás
name: My Cool Skill

# Helyes
name: my-cool-skill
```

---

### **A skill nem aktiválódik**

**Tünet:** A skill soha nem töltődik be automatikusan

**Javítás:**

Módosítsd a description mezőt. Lásd *A description mező* részt a jó és rossz példákért.

**Gyors ellenőrzőlista:**

> - Túl általános? („Segít a projektekkel" nem fog működni)
> - Tartalmaz olyan aktiválási kifejezéseket, amelyeket a felhasználók valóban mondanának?
> - Szükség esetén megemlíti a releváns fájltípusokat?

**Hibakeresési megközelítés:**

**Kérdezd meg Claude-ot:** „Mikor használnád a [skill neve] skillt?" Claude visszaidézi a leírást. Igazítsd a hiányzók alapján.

---

### **A skill túl gyakran aktiválódik**

**Tünet:** A skill nem kapcsolódó lekérdezéseknél is betöltődik

**Megoldások:**

#### 1. Negatív aktiválók hozzáadása

```text
description: Fejlett adatelemzés CSV-fájlokhoz. Statisztikai
modellezéshez, regresszióhoz, klaszterezéshez alkalmazandó.
NE HASZNÁLD egyszerű adatfeltáráshoz (helyette használd a
data-viz skillt).
```

#### 2. Legyél konkrétabb

```text
# Túl általános
description: Dokumentumokat dolgoz fel

# Konkrétabb
description: PDF jogi dokumentumokat dolgoz fel szerződésvizsgálathoz
```

#### 3. Hatókör pontosítása

```text
description: PayFlow fizetésfeldolgozás e-kereskedelemhez.
Kifejezetten online fizetési munkafolyamatokhoz alkalmazandó,
nem általános pénzügyi lekérdezésekhez.
```

---

### **MCP-kapcsolati problémák**

**Tünet:** A skill betöltődik, de az MCP-hívások sikertelenek

**Ellenőrzőlista:**

#### 1. Ellenőrizd, hogy az MCP-szerver csatlakoztatva van-e

> - Claude.ai: Beállítások > Bővítmények > [Szolgáltatásod]
> - „Csatlakoztatva" állapotot kell mutatnia

#### 2. Ellenőrizd a hitelesítést

> - API-kulcsok érvényesek és nem jártak le
> - Megfelelő engedélyek/hatókörök megadva
> - OAuth-tokenek frissítve

#### 3. Teszteld az MCP-t önállóan

> - Kérd meg Claude-ot, hogy közvetlenül hívja meg az MCP-t (skill nélkül)
> - „Használd a [Szolgáltatás] MCP-t a projektek lekéréséhez"
> - Ha ez sikertelen, a probléma az MCP-ben van, nem a skillben

#### 4. Ellenőrizd az eszközneveket

> - A skill a megfelelő MCP-eszköznevekre hivatkozik
> - Ellenőrizd az MCP-szerver dokumentációját
> - Az eszköznevek kis-nagybetű érzékenyek

---

### **Az utasítások nem követhetők**

**Tünet:** A skill betöltődik, de Claude nem követi az utasításokat

**Általános okok:**

#### 1. **Az utasítások túl hosszúak**

> - Tartsd az utasításokat tömören
> - Használj felsorolásokat és számozott listákat
> - Mozgasd a részletes hivatkozásokat külön fájlokba

#### 2. **Az utasítások el vannak temetve**

> - Helyezd a kritikus utasításokat az elejére
> - Használj `## Fontos` vagy `## Kritikus` fejléceket
> - Szükség esetén ismételd meg a kulcspontokat

#### 3. **Kétértelmű megfogalmazás**

```text
# Rossz
Győződj meg arról, hogy mindent megfelelően érvényesítesz

# Jó
KRITIKUS: A create_project hívása előtt ellenőrizd:
- A projektnév nem üres
- Legalább egy csapattag hozzá van rendelve
- A kezdési dátum nem a múltban van
```

**Haladó technika:** Kritikus érvényesítéseknél fontold meg egy olyan szkript mellékletét, amely programmatikusan végzi el az ellenőrzéseket, ahelyett, hogy nyelvi utasításokra támaszkodna. A kód determinisztikus; a nyelvi értelmezés nem az. Lásd az `Office skillekk`-et erre a mintára példaként.

#### 4. **Modell „lustaság"** – Adj hozzá explicit bátorítást

```text
## Teljesítményjegyzetek
- Végezd ezt alaposan
- A minőség fontosabb a sebességnél
- Ne hagyd ki az érvényesítési lépéseket
```

**Megjegyzés:** *Ezt a felhasználói promptokhoz adni hatékonyabb, mint a `SKILL.md`-be.*

---

### **Nagy kontextus problémái**

**Tünet:** A skill lassúnak tűnik, vagy a válaszok minősége romlik

**Okok:**

> - A skill tartalma túl nagy
> - Egyszerre túl sok skill engedélyezve
> - Minden tartalom betöltődik progresszív közzététel helyett

**Megoldások:**

#### 1. **Optimalizáld a SKILL.md méretét**

> - Mozgasd a részletes dokumentumokat a `references/` mappába
> - Hivatkozz a references-ekre ahelyett, hogy beillesztenéd
> - Tartsd a SKILL.md-t 5000 szó alatt

#### 2. **Csökkentsd az engedélyezett skillekket**

> - Értékeld, ha 20–50-nél több skill van egyszerre engedélyezve
> - Javasolj szelektív engedélyezést
> - Fontold meg skill „csomagok" létrehozását kapcsolódó képességekhez

---
