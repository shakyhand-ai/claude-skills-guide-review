---
title: "Tervezés és kialakítás"
parent: "Teljes útmutató Claude-skillek készítéséhez"
chapter_number: "02"
author: "Anthropic"
editor: ["Kovacs Adam"]
translator: ["Kovacs Adam"]
original_language: "English"
language: "Hungarian"
date: "2026-03-16"
character_count: "12332"
tags:
  - "Felhasználási esetek"
  - "Sikerkritériumok"
  - "YAML frontmatter"
  - "Technikai követelmények"
  - "Skill írás"
  - "Dokumentum készítés"
  - "Munkafolyamat-automatizálás"
  - "MCP fejlesztés"
---

# Tervezés és kialakítás

![image](../../../assets/images/02.jpg)

## **Kezdd a felhasználási esetekkel**

Mielőtt bármilyen kódot írna az ember, azonosíts 2–3 konkrét felhasználási esetet, amelyeket a skilleknek lehetővé kell tennie.

### **Jó felhasználásieset-definíció:**

```text
Felhasználási eset: Projekt-sprint tervezése
Aktiválás: A felhasználó azt mondja: „segíts megtervezni ezt a sprintet"
vagy „hozz létre sprint-feladatokat"
Lépések:
1. Az aktuális projekt státuszának lekérése a Linearből (MCP-n keresztül)
2. A csapat sebességének és kapacitásának elemzése
3. Feladatok priorizálásának javaslata
4. Feladatok létrehozása a Linearben megfelelő címkékkel és becsléssel
Eredmény: Teljesen megtervezett sprint, létrehozott feladatokkal
```

### **Tedd fel magadnak a kérdést:**

> - Mit szeretne elérni a felhasználó?
> - Milyen többlépéses munkafolyamatokat igényel ez?
> - Milyen eszközökre van szükség (beépítettek vagy MCP)?
> - Milyen szakterületi tudást vagy bevált gyakorlatokat kell beépíteni?

---

## **Általános skill-felhasználásieset-kategóriák**

Az Anthropicnál három általános felhasználási esetet azonosítottunk:

### **1. kategória:** *Dokumentum- és eszközkészítés*

Alkalmazás: Konzisztens, magas minőségű kimenet előállítása – dokumentumok, prezentációk, alkalmazások, tervek, kódok stb.

Valós példa: `frontend-design skill` (lásd még: `docx, pptx, xlsx és ppt skillekk`)

„Különleges, gyártásra kész frontend-interfészek tervezése magas minőségi szinten. Alkalmazandó webes komponensek, oldalak, artifaktumok, poszterek vagy alkalmazások készítésekor."

**Kulcstechnikák:**

> - Stílusútmutatók és márkastandard beépítve
> - Sablonstruktúrák a konzisztens kimenethez
> - Minőségellenőrzés a véglegesítés előtt
> - Nincs szükség külső eszközökre – Claude beépített képességeit használja

### **2. kategória:** *Munkafolyamat-automatizálás*

Alkalmazás: Konzisztens módszertant igénylő többlépéses folyamatok, beleértve a több MCP-szerveren átívelő koordinációt is.

**Valós példa:** `skill-creator skill`

„Interaktív útmutató új skillekk létrehozásához. Végigvezet a felhasználásieset-meghatározáson, a frontmatter-generáláson, az utasírásán és az érvényesítésen."

**Kulcstechnikák:**

> - Lépésről lépésre haladó munkafolyamat érvényesítési kapukkal
> - Sablonok általános struktúrákhoz
> - Beépített felülvizsgálat és fejlesztési javaslatok
> - Iteratív finomítási hurkok

### **3. kategória:** *MCP-fejlesztés*

Alkalmazás: Munkafolyamat-útmutatás egy MCP-szerver által biztosított eszközhozzáférés kiegészítéséhez.

**Valós példa:** `sentry-code-review skill (Sentrytől)`

„Automatikusan elemzi és javítja a GitHub Pull Requestekben észlelt hibákat a Sentry hibafigyelő adatainak felhasználásával, MCP-szerveren keresztül."

**Kulcstechnikák:**

> - Több MCP-hívás szekvenciális koordinálása
> - Szakterületi szakértelem beágyazva
> - Kontextus biztosítása, amelyet a felhasználónak egyébként magának kellene megadnia
> - Hibakezelés az általános MCP-problémákhoz

---

## **Határozd meg a sikerkritériumokat**

### **Honnan fogod tudni, hogy a skill működik?**

Ezek törekvési célok – hozzávetőleges benchmarkok, nem pontos küszöbértékek. Törekedj szigorra, de fogadd el, hogy lesz egy szubjektív értékelési elem is. Jelenleg aktívan dolgozunk robusztusabb mérési útmutatókon és eszközökön.

### **Kvantitatív mutatók**

- A skill az releváns lekérdezések 90%-ánál aktiválódik
  - Mérés: Futtass 10–20 tesztlekérdezést, amelyeknek aktiválniuk kellene a skillt. Kövesd nyomon, hányszor töltődik be automatikusan, illetve hányszor kell explicit meghívni.

- A munkafolyamat befejezése X eszközhíváson belül
  - Mérés: Hasonlítsd össze ugyanazt a feladatot a skill engedélyezésével és anélkül. Számold meg az eszközhívásokat és a felhasznált tokeneket.

- 0 sikertelen API-hívás munkafolyamatonként
  - Mérés: Figyeld az MCP-szerver naplóit tesztfuttatások során. Kövesd az újrapróbálkozási arányokat és a hibakódokat.

### **Kvalitatív mutatók**

- A felhasználóknak nem kell a következő lépésekről promptolni Claude-ot
  - Értékelés: Tesztelés közben jegyezd fel, hányszor kell átirányítani vagy pontosítani. Kérd bétafelhasználók visszajelzését.

- A munkafolyamatok felhasználói javítás nélkül befejeződnek
  - Értékelés: Futtasd ugyanazt a kérést 3–5-ször. Hasonlítsd össze a kimeneteket strukturális konzisztencia és minőség szempontjából.

- Konzisztens eredmények munkameneteken át
  - Értékelés: Egy új felhasználó el tudja-e végezni a feladatot első próbára, minimális útmutatással?

---

## **Technikai követelmények**

### **Fájlszerkezet**

```plaintext
your-skill-name/
├── SKILL.md                   # Kötelező – fő skill-fájl
├── scripts/                   # Opcionális – futtatható kód
│   ├── process_data.py        # Példa
│   └── validate.sh            # Példa
├── references/                # Opcionális – dokumentáció
│   ├── api-guide.md           # Példa
│   └── examples/              # Példa
└── assets/                    # Opcionális – sablonok stb.
    └── report-template.md     # Példa
```

### **Kritikus szabályok**

**`SKILL.md` elnevezés:**

> - Pontosan `SKILL.md` legyen (kis-nagybetű érzékeny)
> - Eltérések nem elfogadottak (`SKILL.MD`, `skill.md` stb.)

**Skill-mappa elnevezése:**

> - Kebab-case használata: `notion-project-setup` `✓`
> - Szóköz nélkül: `Notion Project Setup` `×`
> - Aláhúzás nélkül: `notion_project_setup` `×`
> - Nagybetű nélkül: `NotionProjectSetup` `×`

**Ne legyen README.md:**

> - Ne helyezz el `README.md` fájlt a skill mappájában
> - Minden dokumentáció a `SKILL.md`-be vagy a `references/` mappába kerüljön
> - Megjegyzés: GitHub-on való terjesztéskor a repó gyökerében természetesen szükség van egy `README.md`-re az emberi olvasóknak – lásd a Terjesztés és megosztás részt.

---

### **YAML frontmatter**

A YAML frontmatter alapján dönti el Claude, hogy betölti-e a skillt. Ezt kell jól megcsinálni.

#### **Minimális kötelező formátum:**

```yaml
---
name: your-skill-name
description: Mit csinál. Akkor alkalmazandó, ha a felhasználó [konkrét kifejezések].
---
```

Ezzel el lehet kezdeni.

### **Mezőkövetelmények**

**name** (kötelező):

> - Csak kebab-case
> - Szóközök és nagybetűk nélkül
> - Egyezzen a mappa nevével

**description** (kötelező):

> - **Kötelezően tartalmaznia kell MINDKETTŐT:**
>   - Mit csinál a skill
>   - Mikor kell használni (aktiválási feltételek)
> - Maximum 1024 karakter
> - XML-tag nélkül (< vagy >)
> - Tartalmazzon konkrét kifejezéseket, amelyeket a felhasználók mondhatnak
> - Szükség esetén jelölje meg a releváns fájltípusokat

**license** (opcionális):

> - Akkor használd, ha nyílt forráskódú skillt készítesz
> - Általános: MIT, Apache-2.0

**compatibility** (opcionális):

> - 1–500 karakter
> - A környezeti követelményeket jelöli: pl. célzott termék, szükséges rendszercsomagok, hálózati hozzáférési igények

**metadata** (opcionális):

> - Tetszőleges kulcs-érték párok
> - Javasolt: author, version, mcp-server

**Példa:**

```yaml
---
metadata:
  author: ProjectHub
  version: 1.0.0
  mcp-server: projecthub
---
```

### **Biztonsági korlátozások**

**Tiltott a frontmatterben:**

> - XML szögletes zárójelek (< >)
> - „claude" vagy „anthropic" névvel ellátott skillekk (fenntartott)

**Miért:** *A frontmatter Claude rendszerpromptjában jelenik meg. Rosszindulatú tartalom utasításokat fecskendezhet be.*

---

## **Hatékony skillekk írása**

### **A description mező**

Az Anthropic `mérnöki blogjának` megfogalmazása szerint: „Ez a metaadat... éppen annyi információt ad, amennyiből Claude tudja, mikor kell az egyes skillekket alkalmazni – anélkül, hogy mindent a kontextusba töltene." Ez a progresszív közzététel első szintje.

#### **Szerkezet:**

```plaintext
[Mit csinál] + [Mikor kell használni] + [Főbb képességek]
```

#### **Jó leírások példái:**

```text
# Jó – konkrét és cselekvőképes
description: Figma designfájlokat elemez, és fejlesztői átadási
dokumentációt generál. Akkor alkalmazandó, ha a felhasználó .fig
fájlokat tölt fel, vagy „design specs", „component documentation"
illetve „design-to-code handoff" kifejezéseket használ.

# Jó – tartalmaz aktiválási kifejezéseket
description: Linear projekt-munkafolyamatokat kezel, beleértve
a sprint-tervezést, feladatlétrehozást és státuszkövetést. Akkor
alkalmazandó, ha a felhasználó „sprint", „Linear tasks",
„project planning" kifejezést említ, vagy jegyeket kíván
létrehozni.

# Jó – egyértelmű értékajánlat
description: Teljes körű ügyfél-onboarding munkafolyamat a
PayFlow rendszerhez. Kezeli a fiók létrehozását, a fizetési
beállítást és az előfizetés-kezelést. Akkor alkalmazandó, ha a
felhasználó „új ügyfél onboarding", „előfizetés beállítása"
vagy „PayFlow fiók létrehozása" kifejezést használ.
```

#### **Rossz leírások példái:**

```text
# Túl általános
description: Segít a projektekkel.

# Hiányzó aktiválók
description: Kifinomult, többoldalas dokumentációs rendszereket hoz létre.

# Túl technikai, nincs felhasználói aktiváló
description: A Project entitásmodellt valósítja meg hierarchikus
kapcsolatokkal.
```

---

### **A főutasítások megírása**

A frontmatter után Markdown formátumban írd meg a tényleges utasításokat.

#### **Javasolt szerkezet:**

Igazítsd ezt a sablont a skillkedhez. A zárójelben lévő részeket cseréld le a saját tartalmaddal.

```text
---
name: your-skill
description: [...]
---

# Skill neve

## Utasítások

### 1. lépés: [Első fő lépés]
Egyértelmű magyarázat arról, mi történik.
Példa:
```bash
python scripts/fetch_data.py --project-id PROJECT_ID
Várt kimenet: [írja le, hogyan néz ki a sikeres végrehajtás]
```

(*Adj hozzá további lépéseket szükség szerint*)

## **Példák**

### 1. példa: [Általános forgatókönyv]

A felhasználó azt mondja: *„Állíts be egy új marketingkampányt"*

Műveletek:
>
> 1. Meglévő kampányok lekérése MCP-n keresztül
> 2. Új kampány létrehozása a megadott paraméterekkel

Eredmény: Kampány létrehozva megerősítő hivatkozással

(*Adj hozzá további példákat szükség szerint*)

## **Hibaelhárítás**

### Hiba: [Általános hibaüzenet]

**Ok:** [Miért fordul elő]

**Megoldás:** [Hogyan javítható]

(*Adj hozzá további hibaesetet szükség szerint*)

## Az utasítások bevált gyakorlatai

### **Legyél konkrét és cselekvőképes**

`✓` **Jó:**

```text
Futtasd a következőt az adatformátum ellenőrzéséhez:
'python scripts/validate.py --input {filename}'
Ha az érvényesítés sikertelen, a leggyakoribb okok:
- Hiányzó kötelező mezők (add hozzá a CSV-hez)
- Érvénytelen dátumformátum (használj ÉÉÉÉ-HH-NN formátumot)
```

`×` **Rossz:**

```text
Érvényesítsd az adatokat a folytatás előtt.
```

### **Foglald bele a hibakezelést**

```text
## Általános problémák

### MCP-kapcsolat sikertelen
Ha „Connection refused" üzenetet látsz:
    1. Ellenőrizd, hogy az MCP-szerver fut-e: Beállítások > Bővítmények
    2. Ellenőrizd, hogy az API-kulcs érvényes-e
    3. Próbálj újracsatlakozni: Beállítások > Bővítmények > [Szolgáltatásod] > Újracsatlakozás
```

### **Hivatkozz egyértelműen a mellékelt erőforrásokra**

```text
Lekérdezések írása előtt olvasd el a 'references/api-patterns.md'
fájlt, amelyben megtalálod:
    - Rate limiting útmutatót
    - Paginációs mintákat
    - Hibakódokat és kezelésüket
```

### **Alkalmazz progresszív közzétételt**

Tartsd a `SKILL.md`-t a törzsutasítások körül. A részletes dokumentációt helyezd a `references/` mappába, és hivatkozz rá. (Lásd az *Alapvető tervezési elvek* részt a háromszintű rendszer működéséről.)

---
