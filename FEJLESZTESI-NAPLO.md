# UniOS – Fejlesztési napló

**Állapot:** v0.3 Beta – Cloud Edition  
**Napló dátuma:** 2026. december 21.  
**Projektgazda:** Bálint  
**Nyelv:** magyar  
**Éles oldal:** https://naxae88.github.io/unios/  
**Forráskód:** https://github.com/Naxae88/unios

## 1. Küldetés

Az UniOS egy személyre szabott egyetemi tanulási rendszer. Célja, hogy a nyers tananyagtól a megértésen, aktív felidézésen és önálló kifejtésen át a vizsgafelkészülésig minden folyamat egy alkalmazásban történjen. Nem a tanulással töltött idő maximalizálása, hanem a tartós tudás a cél.

## 2. Verziótörténet

A korai verziók leírása a fejlesztési beszélgetések alapján rekonstruált; pontos kiadási dátumuk nincs külön igazolva. A v0.3 ZIP tartalmát a napló készítésekor ellenőriztük.

| Verzió | Fő változás |
|---|---|
| v0.1 | Offline alapalkalmazás, tantárgyak, jegyzetek, tanulókártyák, tesztek, tervezés, import/export. |
| v0.2 | Világoskék-sötét arculat, tantárgyi könyvtár, kategorizált fogalmak, személyek, részletesebb napi terv, animációk. |
| v0.2.1 | Fókuszfunkciók, Smart Study, tudástérkép és további gyakorlási lehetőségek alapváltozatai. |
| v0.2.2 | Tantárgyakból és témakörökből történő visszanavigálás javítása. |
| v0.3 Beta | Online működés, Supabase Auth, felhőmentés, verzióellenőrzés, mobil/tablet elrendezés, telepíthető webalkalmazás. |

## 3. Jelenlegi technikai állapot

- Statikus HTML/CSS/JavaScript alkalmazás, GitHub Pages tárhely, Supabase Free háttérrendszer.
- Éles kiadási csomag: `UniOS-v0.3-beta.zip`. Fájljai: `index.html`, `app.js`, `cloud.js`, `style.css`, `manifest.json`, `icon-192.png`, `icon-512.png`, `sample.unios`, `README.txt`.
- `app.js`: felület, tanulási funkciók, állapotkezelés, import/export. `cloud.js`: Auth REST API, mentés, munkamenet, adatverzió és távoli változások ellenőrzése.
- Supabase `public.unios_data`: felhasználónként egy sor; `user_id` (UUID), `data` (JSONB), `revision` (BIGINT), `updated_at` (TIMESTAMPTZ). A revision értékét trigger növeli. RLS szabályok célja a saját sorhoz való hozzáférés biztosítása.
- A mentés revision-feltételes PATCH kéréssel történik. Ütközéskor a kliens nem írja felül automatikusan a távoli adatot; helyi exportot és felhőből újratöltést ajánl.
- Távoli változás ellenőrzése 12 másodpercenként, illetve fókuszváltáskor; a friss adatok betöltése felhasználói művelet. Ez nem folyamatos realtime adatösszefésülés.
- Munkamenet: sessionStorage. Internet szükséges. A fájlok a JSON adatállomány részei, 2 MB/fájl korláttal. Nincs külön Storage-integráció.
- Nincs beépített AI, nyilvános regisztrációs felület vagy e-mailes jelszó-visszaállítás. A nyilvános regisztráció kikapcsolása javasolt; a tényleges beállítást ellenőrizni kell.
- A publikus klienskulcs nem titkos kulcs; service-role kulcsot, jelszót és későbbi AI API-kulcsot tilos a publikus repositoryba tenni.

## 4. Tesztelési napló

| Teszt | Állapot |
|---|---|
| GitHub Pages közzététel és bejelentkezés | Felhasználó visszaigazolta. |
| Felhőmentés és eszközközi szinkronizálás | Felhasználó működést jelzett; részletes tesztesetek eredménye nincs külön rögzítve. |
| Telefonos és tabletes felület | Pozitív felhasználói visszajelzés, tablet külön megerősítve. |
| Alkalmazásként telepítés | Felhasználó visszaigazolta. |
| Két külön fiók adatelkülönítése | Még tesztelendő. |
| Egyidejű szerkesztés, hálózati hiba, újracsatlakozás | Még tesztelendő. |
| Export/import és visszaállítás | Még tesztelendő éles környezetben. |
| Kijelentkezés, lejárt munkamenet, több böngészőfül | Még tesztelendő. |

## 5. Tanulócsomag-formátum

A v0.3 mintafájlja JSON, `format: "unios-package"`, `version: 1`, `subject` objektummal. A tantárgy neve (`name`), féléve (`semester`) és témái (`topics`) szerepelnek benne. A témákban `title`, `notes`, `glossary`, `cards`, `questions` mezők találhatók. A fogalmak `term`, `definition`, opcionális `category` mezőkkel, a kártyák `front`, `back`, opcionális `priority` mezőkkel készülnek. A teljes mezőkészlethez az importáló kód és a mintafájl az irányadó. A teljes adatmentés külön `unios-backup`, version 1 formátum; importja felülírhatja az aktuális adatokat.

## 6. Következő kiadás – v0.4 (terv)

- [ ] A v0.3 kód és személyes adatok külön biztonsági mentése.
- [ ] Meglévő funkciók auditja: megtartás, összevonás vagy törlés; törlés előtt felhasználói döntés.
- [ ] Rövid, konkrét magyar szövegek; egységes ikonok; letisztult menü és vizuális áttekintés.
- [ ] Három tanulási mód egy témakörhöz: **Olvasd el az anyagot!** (összefüggő magyarázat), **Kezdjük kicsiben!** (egy fogalom/kérdés kártyánként), **Fejtsd ki!** (rövid és hosszabb kifejtés, esszé, mintaválasz, értékelési szempontok).
- [ ] Külön mérni az olvasási haladást, a felidézést és az önálló kifejtést. AI nélkül a kifejtés önértékeléses, nem automatikusan hitelesített.
- [ ] Tanulócsomag-formátum bővítése; v1 import megőrzése, migráció tesztelése. A mezőnevek még nincsenek véglegesítve.
- [ ] Intelligens ismétlés, vizsgaterv, üres lap módszer, szóbeli gyakorlás, tudástérkép és vészhelyzeti mód felülvizsgálata; nem mindegyik kötelező a kiadáshoz.
- [ ] Mobil/tablet/laptop regressziós és biztonsági teszt.

## 7. AI és hosszú távú irány

A cél az alkalmazáson belüli PDF/PPTX/jegyzet feldolgozás: összefüggő tananyag, fogalomtár, kártyák, tesztek, esszék, mintaválaszok. Jelenleg ezt ChatGPT-ben kell elvégezni, majd importálni. A Studio és az AI-integráció tervezett, nem kész funkció.

A projektgazda az esetleges ChatGPT Plus díján felül legfeljebb havi 4–5 ezer Ft-ot szán az alkalmazásra. Elsőként 500–1000 Ft-os próbaüzem javasolt; aktuális API-árak és magyar nyelvű minőség ellenőrzésével. A Plus nem tartalmaz API-keretet. Nincs kiválasztott végleges AI-modell vagy szolgáltató. A becslések nem garantált díjak.

AI-kulcs csak szerveroldalon (például Supabase Edge Function), hitelesített kérések, felhasználói kvóta, maximális dokumentum- és tokenméret, ismételt kérések elleni védelem, költségfigyelés és szerveroldali leállítás. A forráshűséget és az adatkezelési feltételeket külön ellenőrizni kell. Az AI nélküli tanulás továbbra is működjön.

Később: zárt baráti béta, külön fiókokkal; előtte RLS- és adatvédelmi teszt. Közösségi funkciók csak igény alapján. Az ingyenes infrastruktúra keretei nem garantáltak korlátlan használatra.

## 8. Fejlesztési munkarend

1. Az aktuális GitHub-kód vagy kiadási ZIP legyen a kiindulópont, ne egy régebbi verzió.
2. Változtatás előtt forráskódmentés és külön személyes adatexport. Személyes mentés ne kerüljön a publikus repóba.
3. Kis, tesztelhető módosítások; kiadási ZIP, verziószám és naplófrissítés.
4. Ellenőrzés: szintaxis, import, navigáció, mentés, három készülék, adatbiztonság.
5. Közzététel csak a teszteredmények és ismert hibák dokumentálásával; szükség esetén visszaállás az előző kiadásra.

## 9. Új naplóbejegyzés sablonja

- Dátum / verzió:
- Cél:
- Módosított fájlok:
- Elkészült változások:
- Eltávolított funkciók és indok:
- Adatmodell / kompatibilitás:
- Elvégzett tesztek és eredmények:
- Ismert hibák / korlátok:
- Következő lépés:

**Folytatás új beszélgetésben:** add át ezt a naplót és a legfrissebb forráskódot. A napló nem helyettesíti a tényleges kód ellenőrzését. A következő feladat a v0.4 funkcióauditja, nem az AI azonnali beépítése.

## v0.4 Beta – 2026-12-21
- Új ikon, szabad bejelentkezési elrendezés, 1500 ms SVG animáció.
- Középre igazított főcímek, navigációs ikonok, világosabb naptár, nagyítható görgethető napnézet, felugró eseményszerkesztő.
- Mentett kézi és automatikus tanulási blokkok, szerkesztés és teljesítés; korábbi automatikus javaslatok megőrzése külön nézetben.
- Nagyobb mutatók, 30/90/180 napos aktivitásnézet, CSS átmenetek.
- Fókuszlogika és három új tanulási mód nem része a kiadásnak.
- JS szintaxis ellenőrizve. Éles GitHub/Supabase és vizuális eszközteszt még szükséges. Az animációk teljes listája nem külön tesztelt; egyes átmenetek általános CSS animációk.

## v0.4.1 – Usability Update
- Tartós kék logóvonal, 1,5 s animáció; dátum az oldalsávban, mobilon rejtve.
- Eseményelőnézet, magasabb napablak, tantárgy szerinti témakörválasztás.
- Háromoszlopos áttekintés, tantárgylista és hőtérkép eltávolítása; adatok megőrzése.
- JavaScript szintaktikai ellenőrzés; éles böngészős és felhőteszt szükséges.

## v0.4.2 – Quality of Life
Kereső, tantárgybeállítások, jegyzetkönyvjelző, betűméret, eseménymásolás, tervelőnézet, témakörtörlés visszavonása, exportemlékeztető és utolsó tantárgynézet folytatása. Böngészős és felhőteszt szükséges.

## v0.4.3 Studio Alpha
- Gemini integráció, PDF/TXT/PPTX szöveg, előnézet és hozzáfűzés.
- Külön telepítendő SQL és Edge Function; 10/fiók és 450/projekt napi kérés.
- Böngészős és élő integrációs teszt szükséges.

## 0.4.3.1 – Studio Fix
- PDF.js helyi szövegkinyerés, oldalszámláló, szkennelt PDF figyelmeztetés.
- Edge: egy tartalék modellkérés, külön kvótafoglalással.
- Élő böngészős teszt szükséges.
