---
title: "Terjesztés és megosztás"
parent: "Teljes útmutató Claude-skillek készítéséhez"
chapter_number: "04"
author: "Anthropic"
editor: ["Kovacs Adam"]
translator: ["Kovacs Adam"]
original_language: "English"
language: "Hungarian"
date: "2026-03-16"
character_count: "5765"
tags:
  - "Skill terjesztés"
  - "GitHub"
  - "Nyílt szabvány"
  - "Skills API"
  - "Szervezeti skillekk"
  - "Skill pozicionálás"
  - "Telepítési útmutató"
---

# Terjesztés és megosztás

![image](../../../assets/images/04.jpg)

A skillekk teljesebbé teszik az MCP-integrációt. Ahogy a felhasználók összehasonlítják a csatlakozókat, azok, amelyekhez skillekk is tartoznak, gyorsabb értékszerzési utat kínálnak – előnyt biztosítva a csak MCP-vel rendelkező alternatívákkal szemben.

## **Jelenlegi terjesztési modell (2026. január)**

### **Hogyan jutnak hozzá az egyéni felhasználók a skillekhoz:**

1. A skill mappa letöltése
2. A mappa tömörítése (szükség esetén)
3. Feltöltés a Claude.ai-ra a Beállítások > Képességek > Skillekk menün keresztül
4. Vagy elhelyezés a Claude Code skillekk könyvtárában

### **Szervezeti szintű skillekk:**

> - Az adminisztrátorok munkaterület-szinten telepíthetnek skillekket (2025. december 18-án adták ki)
> - Automatikus frissítések
> - Centralizált kezelés

---

## **Nyílt szabvány**

Az Agent Skillekket nyílt szabványként tettük közzé. Az MCP-hez hasonlóan úgy gondoljuk, hogy a skilleknek hordozhatóknak kell lenniük az eszközök és platformok között – ugyanaz a skill működjön, akár Claude-ot, akár más AI-platformokat használsz. Ugyanakkor egyes skillekk úgy készülnek, hogy egy adott platform képességeit maximálisan kihasználják; a szerzők ezt a skill kompatibilitás mezőjében jelezhetik. Az ökoszisztéma tagjaival együttműködve dolgoztuk ki a szabványt, és örömmel látjuk a korai adoptációt.

---

## **Skillekk használata API-n keresztül**

Programmatikus felhasználási esetekhez – például skillekket használó alkalmazások, ügynökök vagy automatizált munkafolyamatok fejlesztéséhez – az API közvetlen vezérlést biztosít a skill-kezelés és -végrehajtás felett.

### **Főbb képességek:**

> - `/v1/skills` végpont a skillekk listázásához és kezeléséhez
> - Skillekk hozzáadása a Messages API kérésekhez a `container.skills` paraméteren keresztül
> - Verziókezelés és -kezelés a Claude Console-on keresztül
> - Működik a Claude Agent SDK-val egyedi ügynökök építéséhez

### **Mikor érdemes a Skills API-t használni a Claude.ai helyett:**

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

## **Ajánlott megközelítés ma**

Kezdd azzal, hogy GitHub-on üzemelteted a skillt egy nyilvános repóban, egyértelmű README fájllal (az emberi látogatóknak – ez elkülönül a skill mappájától, amelynek nem szabad README.md-t tartalmaznia), példahasználattal és képernyőfotókkal. Ezután adj hozzá egy részt az MCP-dokumentációdhoz, amely a skillre mutat, elmagyarázza a kettő együttes használatának értékét, és egy gyors kezdési útmutatót ad.

### 1. **Üzemeltetés GitHubon**

> - Nyilvános repó nyílt forráskódú skillekhez
> - Egyértelmű README telepítési utasításokkal
> - Példahasználat és képernyőfotók

### 2. **Dokumentálás az MCP-repóban**

> - Hivatkozás a skillekre az MCP-dokumentációból
> - A kettő együttes használatának értéke megmagyarázva
> - Gyors kezdési útmutató megadva

### 3. **Telepítési útmutató összeállítása**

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

## **A skill pozicionálása**

Az, ahogy leírod a skillt, meghatározza, hogy a felhasználók megértik-e az értékét, és valóban kipróbálják-e. A README, a dokumentáció vagy a marketinganyagok írásakor tartsd szem előtt az alábbi elveket.

### **Összpontosíts az eredményekre, ne a funkciókra:**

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

### **Emeld ki az MCP + skillekk sztoriját:**

```text
„Az MCP-szerverünk hozzáférést biztosít Claude-nak a Linear
projektjeidhez. A skilljeink megtanítják Claude-nak a csapatod
sprint-tervezési munkafolyamatát. Együtt AI-vezérelt
projektmenedzsmentet tesznek lehetővé."
```

---
