---
title: "Teljes útmutató Claude-skillek készítéséhez"
author: "Anthropic"
editor: ["Kovacs Adam"]
translator: ["Kovacs Adam"]
original_language: "English"
language: "Hungarian"
date: "2026-03-16"
character_count: "44774"
tags:
  - "Skill készítés"
  - "Claude testreszabás"
  - "Munkafolyamat-automatizálás"
  - "MCP fejlesztés"
  - "Skill tesztelés"
  - "Skill terjesztés"
  - "Skill bevált gyakorlatok"
  - "Skill tervezési minták"
  - "Skill hibaelhárítás"
  - "Skill ökoszisztéma"
  - "Skill dokumentáció"
  - "Skill példák"
  - "Skill sablonok"
---

# Teljes útmutató Claude-skillek készítéséhez

![image](../../assets/images/00.jpg)

## **Tartalom:**

- Bevezetés
- Alapok
- Tervezés és kialakítás
- Tesztelés és iteráció
- Terjesztés és megosztás
- Minták és hibaelhárítás
- Erőforrások és hivatkozások
- A függelék: Gyors ellenőrzőlista
- B függelék: YAML frontmatter
- C függelék: Teljes skill-példa

---

## Bevezetés

A `skill` (készség) egy egyszerű mappába csomagolt utasításkészlet, amely megtanítja Claude-nak, hogyan kezeljen adott feladatokat vagy munkafolyamatokat. A skillekk az egyik legerőteljesebb módszer arra, hogy Claude-ot a saját igényeidre szabd. Ahelyett, hogy minden egyes beszélgetésben újra elmagyaráznád a preferenciáidat, folyamataidat és szakterületi tudásodat, a skillekkel egyszer megtaníthatod Claude-ot, és minden alkalommal profitálhatsz belőle.

A skillekk akkor igazán hasznosak, ha ismétlődő munkafolyamataid vannak: frontend-tervek generálása specifikációkból, konzisztens módszertanú kutatás végzése, a csapatod stílusútmutatóját követő dokumentumok készítése, vagy többlépéses folyamatok vezénylése. Jól működnek együtt Claude beépített képességeivel, mint a kódvégrehajtás és a dokumentumkészítés. Az MCP-integrációkat fejlesztők számára a skillekk egy újabb erős réteget adnak hozzá, segítve a nyers eszközhozzáférés megbízható, optimalizált munkafolyamattá alakítását.

Ez az útmutató mindent lefed, amit az eredményes skillkészítéshez tudni kell – a tervezéstől és a szerkezettől kezdve a tesztelésen át a terjesztésig. Akár magadnak, akár a csapatodnak, akár a közösségnek készítesz skillt, gyakorlati mintákat és valós példákat találsz itt.

**Mit fogsz megtanulni:**

- A skill-szerkezet technikai követelményei és bevált gyakorlatai
- Önálló skillekre és MCP-fejlesztett munkafolyamatokra vonatkozó minták
- Különböző felhasználási esetekben bevált megközelítések
- Skillk tesztelése, iterálása és terjesztése

**Kinek szól ez az útmutató:**

- Fejlesztőknek, akik azt szeretnék, hogy Claude következetesen kövessen meghatározott munkafolyamatokat
- Haladó felhasználóknak, akik szabályozni kívánják Claude viselkedését
- Csapatoknak, amelyek szervezetük egészére egységesíteni akarják Claude működését

**Két útvonal az útmutatón át:**

Önálló skilleket készítesz? Összpontosíts az Alapokra, a Tervezés és kialakításra, valamint az 1–2. kategóriára. MCP-integrációt fejlesztesz? A *„Skillekk + MCP"* fejezet és a 3. kategória a te utad. Mindkét útvonal ugyanazokra a technikai követelményekre épül, de te döntöd el, mi releváns a te esetedben.

**Mit kapsz tőle:** Az útmutató végére egyetlen ülés alatt képes leszel egy működő skillt összerakni. Az első működő skill elkészítése és tesztelése a skill-creator segítségével nagyjából 15–30 percet vesz igénybe.

Vágjunk bele.

---

## Alapok

![image](../../assets/images/01.jpg)

### **Mi az a skill?**

**Egy skill egy mappából áll, amely tartalmazza:**

> - `SKILL.md` (kötelező): Markdown formátumú utasítások YAML frontmatterrel
> - `scripts/` (opcionális): Futtatható kód (Python, Bash stb.)
> - `references/` (opcionális): Dokumentáció, amelyet szükség esetén tölt be
> - `assets/` (opcionális): Sablonok, betűtípusok, ikonok a kimenethez

### **Alapvető tervezési elvek**

#### **Progresszív közzététel**

A skillekk háromszintű rendszert alkalmaznak:

> - **Első szint (YAML frontmatter):** Mindig betöltődik Claude rendszerpromptjába. Éppen annyi információt ad, amennyiből Claude tudja, mikor kell az egyes skillekket alkalmazni – anélkül, hogy mindent a kontextusba töltene.
> - **Második szint (SKILL.md törzse):** Akkor töltődik be, amikor Claude úgy ítéli, hogy a skill releváns az aktuális feladathoz. Tartalmazza a teljes utasítást és iránymutatást.
> - **Harmadik szint (Kapcsolt fájlok):** A skill könyvtárában elhelyezett kiegészítő fájlok, amelyeket Claude csak szükség esetén keres elő és olvas be.

Ez a progresszív közzététel minimalizálja a tokenfelhasználást, miközben megőrzi a szakterületi tudást.

#### **Összeilleszthetőség**

Claude egyszerre több skillt is betölthet. A te skillkedd jól működjön együtt másokkal – ne feltételezze, hogy ő az egyetlen elérhető képesség.

#### **Hordozhatóság**

A skillekk azonos módon működnek a Claude.ai-on, a Claude Code-ban és az API-n keresztül. Egyszer készítsd el, és minden felületen módosítás nélkül használhatod – feltéve, hogy a környezet támogatja a skill esetleges függőségeit.

---

### **MCP-fejlesztőknek: Skillekk + csatlakozók**

*Önálló skillekket készítesz MCP nélkül? Ugorj a Tervezés és kialakítás részre – visszatérhetsz ide bármikor.*

Ha már van egy **működő MCP-szervered**, a nehezén túl vagy. A skillekk a tudásréteg fölötte – rögzítik azokat a munkafolyamatokat és bevált gyakorlatokat, amelyeket már ismersz, hogy Claude következetesen alkalmazhassa őket.

### **A konyhai hasonlat**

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

### **Miért fontos ez az MCP-felhasználóid szempontjából**

#### **Skillekk nélkül:**

> - A felhasználók csatlakoztatják az MCP-t, de nem tudják, mi a következő lépés
> - Ügyfélszolgálati jegyek: „Hogyan csináljak X-et az integrációddal?"
> - Minden beszélgetés nulláról indul
> - Következetlen eredmények, mert a felhasználók különbözőképpen promptolnak
> - A felhasználók a csatlakozódat hibáztatják, holott valójában munkafolyamat-útmutatás hiányzik

#### **Skillekkel:**

> - Az előre elkészített munkafolyamatok szükség esetén automatikusan aktiválódnak
> - Következetes, megbízható eszközhasználat
> - Bevált gyakorlatok minden interakcióba beépítve
> - Alacsonyabb tanulási görbe az integráció használatához

---

## Tervezés és kialakítás

![image](../../assets/images/02.jpg)

### **Kezdd a felhasználási esetekkel**

Mielőtt bármilyen kódot írna az ember, azonosíts 2–3 konkrét felhasználási esetet, amelyeket a skilleknek lehetővé kell tennie.

#### **Jó felhasználásieset-definíció:**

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

#### **Tedd fel magadnak a kérdést:**

> - Mit szeretne elérni a felhasználó?
> - Milyen többlépéses munkafolyamatokat igényel ez?
> - Milyen eszközökre van szükség (beépítettek vagy MCP)?
> - Milyen szakterületi tudást vagy bevált gyakorlatokat kell beépíteni?

---

### **Általános skill-felhasználásieset-kategóriák**

Az Anthropicnál három általános felhasználási esetet azonosítottunk:

#### **1. kategória:** *Dokumentum- és eszközkészítés*

Alkalmazás: Konzisztens, magas minőségű kimenet előállítása – dokumentumok, prezentációk, alkalmazások, tervek, kódok stb.

Valós példa: `frontend-design skill` (lásd még: `docx, pptx, xlsx és ppt skillekk`)

„Különleges, gyártásra kész frontend-interfészek tervezése magas minőségi szinten. Alkalmazandó webes komponensek, oldalak, artifaktumok, poszterek vagy alkalmazások készítésekor."

**Kulcstechnikák:**

> - Stílusútmutatók és márkastandard beépítve
> - Sablonstruktúrák a konzisztens kimenethez
> - Minőségellenőrzés a véglegesítés előtt
> - Nincs szükség külső eszközökre – Claude beépített képességeit használja

#### **2. kategória:** *Munkafolyamat-automatizálás*

Alkalmazás: Konzisztens módszertant igénylő többlépéses folyamatok, beleértve a több MCP-szerveren átívelő koordinációt is.

**Valós példa:** `skill-creator skill`

„Interaktív útmutató új skillekk létrehozásához. Végigvezet a felhasználásieset-meghatározáson, a frontmatter-generáláson, az utasírásán és az érvényesítésen."

**Kulcstechnikák:**

> - Lépésről lépésre haladó munkafolyamat érvényesítési kapukkal
> - Sablonok általános struktúrákhoz
> - Beépített felülvizsgálat és fejlesztési javaslatok
> - Iteratív finomítási hurkok

#### **3. kategória:** *MCP-fejlesztés*

Alkalmazás: Munkafolyamat-útmutatás egy MCP-szerver által biztosított eszközhozzáférés kiegészítéséhez.

**Valós példa:** `sentry-code-review skill (Sentrytől)`

„Automatikusan elemzi és javítja a GitHub Pull Requestekben észlelt hibákat a Sentry hibafigyelő adatainak felhasználásával, MCP-szerveren keresztül."

**Kulcstechnikák:**

> - Több MCP-hívás szekvenciális koordinálása
> - Szakterületi szakértelem beágyazva
> - Kontextus biztosítása, amelyet a felhasználónak egyébként magának kellene megadnia
> - Hibakezelés az általános MCP-problémákhoz

---

### **Határozd meg a sikerkritériumokat**

#### **Honnan fogod tudni, hogy a skill működik?**

Ezek törekvési célok – hozzávetőleges benchmarkok, nem pontos küszöbértékek. Törekedj szigorra, de fogadd el, hogy lesz egy szubjektív értékelési elem is. Jelenleg aktívan dolgozunk robusztusabb mérési útmutatókon és eszközökön.

#### **Kvantitatív mutatók**

- A skill az releváns lekérdezések 90%-ánál aktiválódik
  - Mérés: Futtass 10–20 tesztlekérdezést, amelyeknek aktiválniuk kellene a skillt. Kövesd nyomon, hányszor töltődik be automatikusan, illetve hányszor kell explicit meghívni.

- A munkafolyamat befejezése X eszközhíváson belül
  - Mérés: Hasonlítsd össze ugyanazt a feladatot a skill engedélyezésével és anélkül. Számold meg az eszközhívásokat és a felhasznált tokeneket.

- 0 sikertelen API-hívás munkafolyamatonként
  - Mérés: Figyeld az MCP-szerver naplóit tesztfuttatások során. Kövesd az újrapróbálkozási arányokat és a hibakódokat.

#### **Kvalitatív mutatók**

- A felhasználóknak nem kell a következő lépésekről promptolni Claude-ot
  - Értékelés: Tesztelés közben jegyezd fel, hányszor kell átirányítani vagy pontosítani. Kérd bétafelhasználók visszajelzését.

- A munkafolyamatok felhasználói javítás nélkül befejeződnek
  - Értékelés: Futtasd ugyanazt a kérést 3–5-ször. Hasonlítsd össze a kimeneteket strukturális konzisztencia és minőség szempontjából.

- Konzisztens eredmények munkameneteken át
  - Értékelés: Egy új felhasználó el tudja-e végezni a feladatot első próbára, minimális útmutatással?

---

### **Technikai követelmények**

#### **Fájlszerkezet**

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

#### **Kritikus szabályok**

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

#### **YAML frontmatter**

A YAML frontmatter alapján dönti el Claude, hogy betölti-e a skillt. Ezt kell jól megcsinálni.

##### **Minimális kötelező formátum:**

```yaml
---
name: your-skill-name
description: Mit csinál. Akkor alkalmazandó, ha a felhasználó [konkrét kifejezések].
---
```

Ezzel el lehet kezdeni.

#### **Mezőkövetelmények**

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

#### **Biztonsági korlátozások**

**Tiltott a frontmatterben:**

> - XML szögletes zárójelek (< >)
> - „claude" vagy „anthropic" névvel ellátott skillekk (fenntartott)

**Miért:** *A frontmatter Claude rendszerpromptjában jelenik meg. Rosszindulatú tartalom utasításokat fecskendezhet be.*

---

### **Hatékony skillekk írása**

#### **A description mező**

Az Anthropic `mérnöki blogjának` megfogalmazása szerint: „Ez a metaadat... éppen annyi információt ad, amennyiből Claude tudja, mikor kell az egyes skillekket alkalmazni – anélkül, hogy mindent a kontextusba töltene." Ez a progresszív közzététel első szintje.

##### **Szerkezet:**

```plaintext
[Mit csinál] + [Mikor kell használni] + [Főbb képességek]
```

##### **Jó leírások példái:**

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

##### **Rossz leírások példái:**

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

#### **A főutasítások megírása**

A frontmatter után Markdown formátumban írd meg a tényleges utasításokat.

##### **Javasolt szerkezet:**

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

### **Példák**

#### 1. példa: [Általános forgatókönyv]

A felhasználó azt mondja: *„Állíts be egy új marketingkampányt"*

Műveletek:
>
> 1. Meglévő kampányok lekérése MCP-n keresztül
> 2. Új kampány létrehozása a megadott paraméterekkel

Eredmény: Kampány létrehozva megerősítő hivatkozással

(*Adj hozzá további példákat szükség szerint*)

### **Hibaelhárítás**

#### Hiba: [Általános hibaüzenet]

**Ok:** [Miért fordul elő]

**Megoldás:** [Hogyan javítható]

(*Adj hozzá további hibaesetet szükség szerint*)

### Az utasítások bevált gyakorlatai

#### **Legyél konkrét és cselekvőképes**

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

#### **Foglald bele a hibakezelést**

```text
## Általános problémák

### MCP-kapcsolat sikertelen
Ha „Connection refused" üzenetet látsz:
    1. Ellenőrizd, hogy az MCP-szerver fut-e: Beállítások > Bővítmények
    2. Ellenőrizd, hogy az API-kulcs érvényes-e
    3. Próbálj újracsatlakozni: Beállítások > Bővítmények > [Szolgáltatásod] > Újracsatlakozás
```

#### **Hivatkozz egyértelműen a mellékelt erőforrásokra**

```text
Lekérdezések írása előtt olvasd el a 'references/api-patterns.md'
fájlt, amelyben megtalálod:
    - Rate limiting útmutatót
    - Paginációs mintákat
    - Hibakódokat és kezelésüket
```

#### **Alkalmazz progresszív közzétételt**

Tartsd a `SKILL.md`-t a törzsutasítások körül. A részletes dokumentációt helyezd a `references/` mappába, és hivatkozz rá. (Lásd az *Alapvető tervezési elvek* részt a háromszintű rendszer működéséről.)

---

## Tesztelés és iteráció

![image](../../assets/images/03.jpg)

A skillekket az igényektől függően különböző szigorúsági szinten lehet tesztelni:

> - **Kézi tesztelés a Claude.ai-on** – Futtass lekérdezéseket közvetlenül, és figyeld meg a viselkedést. Gyors iteráció, nincs szükség beállításra.
> - **Szkriptelt tesztelés a Claude Code-ban** – Automatizáld a teszteseteket az ismételhető érvényesítéshez változtatások esetén.
> - **Programmatikus tesztelés a Skills API-n keresztül** – Épül kiértékelési rendszereket, amelyek szisztematikusan futnak meghatározott tesztkészletekkel szemben.

Válaszd a minőségi követelményeidnek és a skill láthatóságának megfelelő megközelítést. Egy kis csapat által belsőleg használt skillnek más tesztelési igényei vannak, mint egy ezres nagyságrendű vállalati felhasználóknak szánt skillnek.

**Profi tipp:** Egyetlen feladaton iterálj, mielőtt bővíted a hatókört

Tapasztalataink szerint a legeredményesebb skillkészítők egyetlen kihívást jelentő feladaton iterálnak, amíg Claude sikerrel nem jár, majd a nyerő megközelítést beépítik a skillbe. Ez kihasználja Claude kontextuson belüli tanulását, és gyorsabb visszajelzést ad a széles körű tesztelésnél. Ha megvan a működő alap, bővítsd többszörös tesztesetekre a lefedettség érdekében.

---

### **Ajánlott tesztelési megközelítés**

Korai tapasztalataink alapján a hatékony skill-tesztelés általában három területet fed le:

#### 1. **Aktiválási tesztek**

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

#### 2. **Funkcionális tesztek**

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

#### 3. **Teljesítmény-összehasonlítás**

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

### **A skill-creator skill használata**

A skill-creator skill – amely elérhető a Claude.ai-on a bővítménykönyvtárból vagy letöltve a Claude Code-hoz – segíthet skillekk készítésében és iterálásában. Ha van egy MCP-szervered és ismered a top 2–3 munkafolyamatodat, egyetlen ülés alatt összerakható és tesztelhető egy működő skill – általában 15–30 perc alatt.

#### **Skillekk létrehozása**

> - Skillekk generálása természetes nyelvű leírásokból
> - Megfelelően formázott SKILL.md előállítása frontmatterrel
> - Aktiválási kifejezések és struktúra javaslata

#### **Skillekk felülvizsgálata**

> - Általános problémák jelzése (homályos leírás, hiányzó aktiválók, strukturális hibák)
> - Potenciális túl- és alulaktiválási kockázatok azonosítása
> - Tesztesetek javaslata a skill deklarált célja alapján

#### **Iteratív fejlesztés**

> - Miután használtad a skillt és szélső esetekbe vagy hibákba ütköztél, hozd vissza ezeket a példákat a skill-creatorhoz
> - Példa: „Használd az ebben a csevegésben azonosított problémákat és megoldásokat a skill [konkrét szélső eset] kezelésének javítására"

#### **Használathoz:**

```text
„Használd a skill-creator skillt, hogy segíts összerakni egy skillt a [felhasználási esetedhez]"
```

**Megjegyzés:** *A skill-creator segít a skillekk tervezésében és finomításában, de nem hajt végre automatizált tesztkészleteket, és nem produkál kvantitatív kiértékelési eredményeket.*

---

### **Iteráció visszajelzések alapján**

A skillekk élő dokumentumok. Tervezz iterációra az alábbiak alapján:

#### **Alulaktiválás jelei:**

> - A skill nem töltődik be, amikor kellene
> - A felhasználók manuálisan engedélyezik
> - Ügyfélszolgálati kérdések arról, mikor kell használni

**Megoldás:** Adj hozzá több részletet és árnyalatot a leíráshoz – ez tartalmazhat kulcsszavakat, különösen technikai kifejezéseket

#### **Túlaktiválás jelei:**

> - A skill nem kapcsolódó lekérdezéseknél is betöltődik
> - A felhasználók kikapcsolják
> - Zavartság a célját illetően

**Megoldás:** Adj hozzá negatív aktiválókat, légy konkrétabb

#### **Végrehajtási problémák:**

> - Következetlen eredmények
> - API-hívási hibák
> - Felhasználói javítások szükségesek

**Megoldás:** Javítsd az utasításokat, adj hozzá hibakezelést

---

## Terjesztés és megosztás

![image](../../assets/images/04.jpg)

A skillekk teljesebbé teszik az MCP-integrációt. Ahogy a felhasználók összehasonlítják a csatlakozókat, azok, amelyekhez skillekk is tartoznak, gyorsabb értékszerzési utat kínálnak – előnyt biztosítva a csak MCP-vel rendelkező alternatívákkal szemben.

### **Jelenlegi terjesztési modell (2026. január)**

#### **Hogyan jutnak hozzá az egyéni felhasználók a skillekhoz:**

1. A skill mappa letöltése
2. A mappa tömörítése (szükség esetén)
3. Feltöltés a Claude.ai-ra a Beállítások > Képességek > Skillekk menün keresztül
4. Vagy elhelyezés a Claude Code skillekk könyvtárában

#### **Szervezeti szintű skillekk:**

> - Az adminisztrátorok munkaterület-szinten telepíthetnek skillekket (2025. december 18-án adták ki)
> - Automatikus frissítések
> - Centralizált kezelés

---

### **Nyílt szabvány**

Az Agent Skillekket nyílt szabványként tettük közzé. Az MCP-hez hasonlóan úgy gondoljuk, hogy a skilleknek hordozhatóknak kell lenniük az eszközök és platformok között – ugyanaz a skill működjön, akár Claude-ot, akár más AI-platformokat használsz. Ugyanakkor egyes skillekk úgy készülnek, hogy egy adott platform képességeit maximálisan kihasználják; a szerzők ezt a skill kompatibilitás mezőjében jelezhetik. Az ökoszisztéma tagjaival együttműködve dolgoztuk ki a szabványt, és örömmel látjuk a korai adoptációt.

---

### **Skillekk használata API-n keresztül**

Programmatikus felhasználási esetekhez – például skillekket használó alkalmazások, ügynökök vagy automatizált munkafolyamatok fejlesztéséhez – az API közvetlen vezérlést biztosít a skill-kezelés és -végrehajtás felett.

#### **Főbb képességek:**

> - `/v1/skills` végpont a skillekk listázásához és kezeléséhez
> - Skillekk hozzáadása a Messages API kérésekhez a `container.skills` paraméteren keresztül
> - Verziókezelés és -kezelés a Claude Console-on keresztül
> - Működik a Claude Agent SDK-val egyedi ügynökök építéséhez

#### **Mikor érdemes a Skills API-t használni a Claude.ai helyett:**

| Felhasználási eset | Legjobb felület |
|---|---|
| Végfelhasználók közvetlenül interakcióba lépnek a skillekkel | Claude.ai / Claude Code |
| Kézi tesztelés és iteráció fejlesztés közben | Claude.ai / Claude Code |
| Egyéni, ad-hoc munkafolyamatok | Claude.ai / Claude Code |
| Skillekket programmatikusan használó alkalmazások | API |
| Éles üzemű, nagyméretű telepítések | API |
| Automatizált csővezetékek és ügynökrendszerek | API |

**Megjegyzés:** *Az API-ban lévő skillekk a Code Execution Tool bétát igénylik, amely biztosítja a skillekk futtatásához szükséges biztonságos környezetet.*

**A megvalósítás részleteiért lásd:**

> - Skills API Quickstart
> - Egyedi skillekk létrehozása
> - Skillekk az Agent SDK-ban

---

### **Ajánlott megközelítés ma**

Kezdd azzal, hogy GitHub-on üzemelteted a skillt egy nyilvános repóban, egyértelmű README fájllal (az emberi látogatóknak – ez elkülönül a skill mappájától, amelynek nem szabad README.md-t tartalmaznia), példahasználattal és képernyőfotókkal. Ezután adj hozzá egy részt az MCP-dokumentációdhoz, amely a skillre mutat, elmagyarázza a kettő együttes használatának értékét, és egy gyors kezdési útmutatót ad.

#### 1. **Üzemeltetés GitHubon**

> - Nyilvános repó nyílt forráskódú skillekhez
> - Egyértelmű README telepítési utasításokkal
> - Példahasználat és képernyőfotók

#### 2. **Dokumentálás az MCP-repóban**

> - Hivatkozás a skillekre az MCP-dokumentációból
> - A kettő együttes használatának értéke megmagyarázva
> - Gyors kezdési útmutató megadva

#### 3. **Telepítési útmutató összeállítása**

```text
## A [Szolgáltatásod] skill telepítése

1. Töltsd le a skillt:
    - Klónozd a repót: 'git clone https://github.com/cegednev/skills'
    - Vagy töltsd le a ZIP-et a Releases menüből

2. Telepítés Claude-ba:
    - Nyisd meg a Claude.ai > Beállítások > Skillekk menüt
    - Kattints a „Skill feltöltése" gombra
    - Válaszd ki a skill mappáját (tömörítve)

3. Engedélyezd a skillt:
    - Kapcsold be a [Szolgáltatásod] skillt
    - Győződj meg arról, hogy az MCP-szerver csatlakoztatva van

4. Tesztelés:
    - Kérd meg Claude-ot: „Állíts be egy új projektet a [Szolgáltatásodban]"
```

---

### **A skill pozicionálása**

Az, ahogy leírod a skillt, meghatározza, hogy a felhasználók megértik-e az értékét, és valóban kipróbálják-e. A README, a dokumentáció vagy a marketinganyagok írásakor tartsd szem előtt az alábbi elveket.

#### **Összpontosíts az eredményekre, ne a funkciókra:**

`✓` **Jó:**

```text
„A ProjectHub skill lehetővé teszi a csapatok számára, hogy
másodpercek alatt teljes projekt-munkatereket állítsanak fel –
beleértve az oldalakat, adatbázisokat és sablonokat –, ahelyett,
hogy 30 percet töltenének kézi beállítással."
```

`×` **Rossz:**

```text
„A ProjectHub skill egy YAML frontmattert és Markdown utasításokat
tartalmazó mappa, amely MCP-szerver eszközöket hív meg."
```

#### **Emeld ki az MCP + skillekk sztoriját:**

```text
„Az MCP-szerverünk hozzáférést biztosít Claude-nak a Linear
projektjeidhez. A skilljeink megtanítják Claude-nak a csapatod
sprint-tervezési munkafolyamatát. Együtt AI-vezérelt
projektmenedzsmentet tesznek lehetővé."
```

---

## Minták és hibaelhárítás

![image](../../assets/images/05.jpg)

Ezek a minták a korai adopter és belső csapatok által készített skillekből bukkantak elő. Általánosan bevált megközelítéseket képviselnek, nem előíró sablonokat.

### **A megközelítés kiválasztása:** *Probléma-elsőként vs. eszköz-elsőként*

Képzelj el egy barkácsboltot. Bemehetsz egy problémával – „meg kell javítanom a konyhai szekrényt" –, és egy alkalmazott mutatja a megfelelő eszközöket. Vagy választhatsz egy új fúrógépet, és megkérdezed, hogyan használd az adott munkához.

A skillekk ugyanígy működnek:

> - **Probléma-elsőként:** „Be kell állítanom egy projekt-munkaterületet" → A skill vezényeli a megfelelő MCP-hívásokat a megfelelő sorrendben. A felhasználók eredményeket írnak le; a skill kezeli az eszközöket.
> - **Eszköz-elsőként:** „Csatlakoztatva van a Notion MCP" → A skill megtanítja Claude-nak az optimális munkafolyamatokat és bevált gyakorlatokat. A felhasználóknak megvan a hozzáférés; a skill adja a szakértelmet.

A legtöbb skill az egyik irányba hajlik. Annak tudása, melyik keretezés illik a felhasználási esetedhez, segít kiválasztani a megfelelő alábbi mintát.

---

#### **1. minta:** Szekvenciális munkafolyamat-vezénylés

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

#### **2. minta:** Több MCP-s koordináció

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

#### **3. minta:** Iteratív finomítás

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

#### **4. minta:** Kontextusérzékeny eszközválasztás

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

#### **5. minta:** Szakterületi intelligencia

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

### Hibaelhárítás

#### **A skill nem töltődik fel**

##### **Hiba:** *„Nem található SKILL.md a feltöltött mappában"*

**Ok:** A fájl neve nem pontosan `SKILL.md`

**Megoldás:**

> - Nevezd át `SKILL.md`-re (kis-nagybetű érzékeny)
> - Ellenőrizd ezzel: `ls -la` – `SKILL.md`-nek kell megjelennie

##### **Hiba:** *„Érvénytelen frontmatter"*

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

##### **Hiba:** *„Érvénytelen skill-név"*

Ok: A névben szóköz vagy nagybetű szerepel

```text
# Hibás
name: My Cool Skill

# Helyes
name: my-cool-skill
```

---

#### **A skill nem aktiválódik**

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

#### **A skill túl gyakran aktiválódik**

**Tünet:** A skill nem kapcsolódó lekérdezéseknél is betöltődik

**Megoldások:**

##### 1. Negatív aktiválók hozzáadása

```text
description: Fejlett adatelemzés CSV-fájlokhoz. Statisztikai
modellezéshez, regresszióhoz, klaszterezéshez alkalmazandó.
NE HASZNÁLD egyszerű adatfeltáráshoz (helyette használd a
data-viz skillt).
```

##### 2. Legyél konkrétabb

```text
# Túl általános
description: Dokumentumokat dolgoz fel

# Konkrétabb
description: PDF jogi dokumentumokat dolgoz fel szerződésvizsgálathoz
```

##### 3. Hatókör pontosítása

```text
description: PayFlow fizetésfeldolgozás e-kereskedelemhez.
Kifejezetten online fizetési munkafolyamatokhoz alkalmazandó,
nem általános pénzügyi lekérdezésekhez.
```

---

#### **MCP-kapcsolati problémák**

**Tünet:** A skill betöltődik, de az MCP-hívások sikertelenek

**Ellenőrzőlista:**

##### 1. Ellenőrizd, hogy az MCP-szerver csatlakoztatva van-e

> - Claude.ai: Beállítások > Bővítmények > [Szolgáltatásod]
> - „Csatlakoztatva" állapotot kell mutatnia

##### 2. Ellenőrizd a hitelesítést

> - API-kulcsok érvényesek és nem jártak le
> - Megfelelő engedélyek/hatókörök megadva
> - OAuth-tokenek frissítve

##### 3. Teszteld az MCP-t önállóan

> - Kérd meg Claude-ot, hogy közvetlenül hívja meg az MCP-t (skill nélkül)
> - „Használd a [Szolgáltatás] MCP-t a projektek lekéréséhez"
> - Ha ez sikertelen, a probléma az MCP-ben van, nem a skillben

##### 4. Ellenőrizd az eszközneveket

> - A skill a megfelelő MCP-eszköznevekre hivatkozik
> - Ellenőrizd az MCP-szerver dokumentációját
> - Az eszköznevek kis-nagybetű érzékenyek

---

#### **Az utasítások nem követhetők**

**Tünet:** A skill betöltődik, de Claude nem követi az utasításokat

**Általános okok:**

##### 1. **Az utasítások túl hosszúak**

> - Tartsd az utasításokat tömören
> - Használj felsorolásokat és számozott listákat
> - Mozgasd a részletes hivatkozásokat külön fájlokba

##### 2. **Az utasítások el vannak temetve**

> - Helyezd a kritikus utasításokat az elejére
> - Használj `## Fontos` vagy `## Kritikus` fejléceket
> - Szükség esetén ismételd meg a kulcspontokat

##### 3. **Kétértelmű megfogalmazás**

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

##### 4. **Modell „lustaság"** – Adj hozzá explicit bátorítást

```text
## Teljesítményjegyzetek
- Végezd ezt alaposan
- A minőség fontosabb a sebességnél
- Ne hagyd ki az érvényesítési lépéseket
```

**Megjegyzés:** *Ezt a felhasználói promptokhoz adni hatékonyabb, mint a `SKILL.md`-be.*

---

#### **Nagy kontextus problémái**

**Tünet:** A skill lassúnak tűnik, vagy a válaszok minősége romlik

**Okok:**

> - A skill tartalma túl nagy
> - Egyszerre túl sok skill engedélyezve
> - Minden tartalom betöltődik progresszív közzététel helyett

**Megoldások:**

##### 1. **Optimalizáld a SKILL.md méretét**

> - Mozgasd a részletes dokumentumokat a `references/` mappába
> - Hivatkozz a references-ekre ahelyett, hogy beillesztenéd
> - Tartsd a SKILL.md-t 5000 szó alatt

##### 2. **Csökkentsd az engedélyezett skillekket**

> - Értékeld, ha 20–50-nél több skill van egyszerre engedélyezve
> - Javasolj szelektív engedélyezést
> - Fontold meg skill „csomagok" létrehozását kapcsolódó képességekhez

---

## Erőforrások és hivatkozások

![image](../../assets/images/06.jpg)

Ha az első skilledet építed, kezdd a Bevált Gyakorlatok Útmutatójával, majd szükség esetén hivatkozz az API-dokumentációra.

### **Hivatalos dokumentáció**

#### **Anthropic erőforrásai:**

> - Bevált Gyakorlatok Útmutatója
> - Skillekk Dokumentációja
> - API Hivatkozás
> - MCP Dokumentáció

#### **Blogbejegyzések:**

> - Az Agent Skillekk bemutatása
> - Mérnöki blog: Ügynökök felszerelése a valódi világhoz
> - Skillekk magyarázata
> - Hogyan készíts skillekket Claude-hoz
> - Skillekk készítése Claude Code-hoz
> - Frontend-tervek javítása skillekk segítségével

### **Példa skillekk**

#### **Nyilvános skillekk repóban:**

> - GitHub: anthropics/skills
> - Anthropic által készített, testreszabható skillekket tartalmaz

### **Eszközök és segédprogramok**

#### **skill-creator skill:**

> - Beépített a Claude.ai-ba, és letölthető a Claude Code-hoz
> - Skillekket generálhat leírásokból
> - Felülvizsgál és javaslatokat tesz
> - Használat: „Segíts összerakni egy skillt a skill-creator segítségével"

#### **Érvényesítés:**

> - A skill-creator értékeli a skillekeket
> - Kérdezd meg: „Vizsgáld felül ezt a skillt, és javasolj fejlesztéseket"

### **Támogatás kérése**

#### **Technikai kérdésekhez:**

> - Általános kérdések: Közösségi fórumok a `Claude Developers Discord`-on

#### **Hibajelentésekhez:**

> - GitHub Issues: `anthropics/skills/issues`
> - Add meg: skill neve, hibaüzenet, reprodukálás lépései

---

## A függelék: *Gyors ellenőrzőlista*

Ezzel az ellenőrzőlistával érvényesítsd a skillt feltöltés előtt és után. Ha gyorsabb kezdést szeretnél, a skill-creator skillel generálj egy első vázlatot, majd futtasd végig ezt a listát, hogy ne maradjon ki semmi.

### **Kezdés előtt**

> - [ ] 2–3 konkrét felhasználási eset azonosítva
> - [ ] Eszközök azonosítva (beépített vagy MCP)
> - [ ] Ez az útmutató és a példa skillekk átnézve
> - [ ] Mappaszerkezet megtervezve

### **Fejlesztés közben**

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

### **Feltöltés előtt**

> - [ ] Aktiválás tesztelve nyilvánvaló feladatokon
> - [ ] Aktiválás tesztelve átfogalmazott kéréseken
> - [ ] Ellenőrizve, hogy nem kapcsolódó témáknál nem aktiválódik
> - [ ] Funkcionális tesztek átmentek
> - [ ] Eszközintegráció működik (ha alkalmazható)
> - [ ] .zip fájlként tömörítve

### **Feltöltés után**

> - [ ] Tesztelve valós beszélgetésekben
> - [ ] Figyeld az al- és túlaktiválást
> - [ ] Gyűjtsd a felhasználói visszajelzéseket
> - [ ] Iterálj a leíráson és az utasításokon
> - [ ] Frissítsd a verziót a metaadatokban

---

## B függelék: *YAML frontmatter*

### **Kötelező mezők**

```text
---
name: skill-neve-kebab-case-ben
description: Mit csinál és mikor kell használni. Tartalmazzon
specifikus aktiválási kifejezéseket.
---
```

### **Összes opcionális mező**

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

### **Biztonsági megjegyzések**

#### **Engedélyezett:**

> - Bármilyen standard YAML-típus (karakterláncok, számok, logikai értékek, listák, objektumok)
> - Egyedi metaadatmezők
> - Hosszú leírások (legfeljebb 1024 karakter)

#### **Tiltott:**

> - XML szögletes zárójelek (< >) – biztonsági korlátozás
> - Kódvégrehajtás YAML-ban (biztonságos YAML-értelmezőt használ)
> - „claude" vagy „anthropic" előtaggal ellátott skillekk (fenntartott)

---

## C függelék: *Teljes skill-példák*

Az útmutatóban bemutatott mintákat demonstráló, gyártásra kész skillekért lásd:

> - **Dokumentum skillekk** – `PDF`, `DOCX`, `PPTX`, `XLSX` készítés
> - **Példa skillekk** – Különböző munkafolyamat-minták
> - **Partner Skillekk Könyvtára** – Különböző partnerek skilljeinek megtekintése, például: `Asana`, `Atlassian`, `Canva`, `Figma`, `Sentry`, `Zapier` és mások

Ezek a repók naprakészek maradnak, és az itt bemutatottakon túl további példákat is tartalmaznak. Klónozd le, igazítsd a felhasználási esetedhez, és használd sablonként.

![image](../../assets/images/07.jpg)

---
