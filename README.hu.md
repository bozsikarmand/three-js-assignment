[English](README.md) · **Magyar**

# Bár projekt (three.js beadandó)

Interaktív 3D-s bárhelyiség [three.js](https://threejs.org) r96-tal, számítógépes grafika beadandóként (programtervező informatikus BSc, 5. félév, 2018/19).

Élő változat: <https://bar.armands.dev>

## Állapot

Egyetemi beadandó, 2018/19-ben készült el. 2026-ban átkerült a Cloudflare-re és megkapta ezt a leírást. Azóta az alkalmazásban csak egy angol/magyar nyelvváltó készült a feliratokhoz (jobb alul; a választást a `localStorage` őrzi, alapból a böngésző nyelvét követi); maga a színtér változatlan.

## Funkciók

A feladat egy bár modellezése volt beépített three.js geometriákból, animációval, interakcióval és megvilágítással:

- **Színtér:** padló, falak és plafon; egy teljes bárpult (könyöklő, italos polc, sörcsap, poharak) és egy biliárdasztal (zöld posztó, golyók, dákók), valamint további bútorok (asztalok, bárszékek, zenegép, hűtő).
- **Animáció:** billentyűzettel nyitható és csukható ajtó (tween) és egy magától forgó mennyezeti ventilátor.
- **Interakció:** a színtér egérrel körbeforgatható és nagyítható; a plafon és két fal eltüntethető; az F1 nyomva tartása alatt információs panelek mutatják a szerzőt, a szakot és a billentyűk listáját.
- **Megvilágítás:** ambiens fény, kapcsolható pontfény, reflektorfény, Lambert- és Phong-anyagok.
- **Extrák:** textúrázott objektumok (GIMP-ben készült textúrák), Blenderben modellezett és UV-kiterített biliárdgolyó (OBJ + MTL), térbeli hang a zenegépből, FPS-számláló.

## A feladat követelményei

A beadandó értékelési szempontjai, részenként a pontszámokkal:

- **Statikus geometriai modellek (3 pont):** a bár helyisége (padló, falak, plafon), a plafon és két szomszédos fal eltüntethető; egy teljes bárpult és egy biliárdasztal, mindkettő legalább négy beépített three.js geometriából; legalább három további statikus tereptárgy.
- **Beépített three.js geometriák használata (1 pont).**
- **Animáció (2 pont):** legalább két animált tereptárgy, az egyik billentyűvel vagy egérrel mozgatható (az ajtó), a másik időzítővel önállóan mozog (a ventilátor).
- **Interakció (1 pont):** a színtér körbeforgatható; bal felül a szerző neve, szakja és a tanév; jobb felül a használható billentyűk listája; a szövegek az F1-gyel ki- és bekapcsolhatók.
- **Megvilágítás (2 pont):** ambiens fény, legalább egy be- és kikapcsolható pontfény, legalább egy reflektorfény, megvilágításra reagáló anyag (Lambert vagy Phong).
- **Pluszpontok (legfeljebb 4 pont):** textúrázott objektumok, Blender-textúrázás (1 pont), tween-animáció (1 pont), további fejlett funkciók (1–2 pont): térbeli hang (PositionalAudio) a zenegéphez és FPS-statisztika.

## Helyi futtatás

Az oldal XHR-rel tölti be a modelleket, textúrákat és hangokat, amit a böngészők `file://` alatt letiltanak, ezért a mappát HTTP-n kell kiszolgálni. Nincs build-lépés és nincsenek függőségek: a three.js és a betöltői a `js-r96/` mappában vannak.

```sh
git clone https://github.com/bozsikarmand/three-js-assignment.git
cd three-js-assignment
python3 -m http.server 8000      # bármely szabad port megfelel
# megnyitás: http://localhost:8000/
```

Bármilyen statikus szerver megfelel (például `npx serve .`). Automatizált tesztek nincsenek.

## Irányítás

| Bevitel | Művelet |
|---|---|
| Egérhúzás / görgő | forgatás és nagyítás (TrackballControls) |
| F1 (nyomva tartva) | az információs panelek: szerző és szak, billentyűlista |
| EN / HU (jobb alul) | a feliratok nyelvének váltása |
| 1 / 2 | a plafon és két fal eltüntetése / visszaállítása |
| 3 / 4 | pontfény ki / be |
| 5 / 6 | a többi fény ki / be |
| `-` / `+` (a numerikus billentyűzeten is; amerikai/brit kiosztáson `-` és `=`) | a zenegép zenéjének szüneteltetése / folytatása |
| C / V | az ajtó kinyitása / becsukása |

A böngészők csak felhasználói művelet után indítanak hangot, ezért ha a zene nem indul el, nyomd meg egyszer a `+` billentyűt.

## Fájlok

| Útvonal | Tartalom |
|---|---|
| `index.html` | a teljes színtér (beágyazott szkript) |
| `js-r96/` | three.js r96, OBJ/MTL-betöltők, TrackballControls, tween.js, stats.js, dat.GUI |
| `assets/models/`, `assets/texture/`, `assets/sound/` | modellek, textúrák, zene |
| `assets/sources/` | GIMP- (`.xcf`) és Blender- (`.blend`) forrásfájlok |
| `wrangler.toml`, `_headers`, `.assetsignore` | Cloudflare static assets telepítés (bar.armands.dev) |

A textúrák forrásfájljai egy friss GIMP-pel nyithatók meg.

## A biliárdgolyó modellezése

I. A textúrakép GIMP-ben:

1. 512×512 px. Kettő hatványa, így sem a three.js-nek, sem a böngészőnek nem kell átméreteznie, és nincs figyelmeztetés.
2. Kitöltés fekete háttérszínnel.
3. Rácsvonalak beállítása.
4. Átlátszó rétegen szabályos kör alakú kijelölés az Ellipszis eszközzel, a rácshoz igazítva.
5. A kijelölés kitöltése fehérrel.
6. A szám felírása sans-serif betűtípussal, 62 px méretben (élsimítás, hinting: közepes, doboz: dinamikus).

II. Blender:

1. Az alapértelmezett kocka törlése.
2. UV Sphere hozzáadása, majd anyag és textúra hozzárendelése.
3. UV-térkép hozzáadása.
4. A textúra beállításainál a leképezés UV-re állítása és az UV-térkép kiválasztása.
5. UV Editing módban egy szélességi kör mentén élhurok kijelölése (Alt).
6. A gömb sávokra osztása (Ctrl+E → Mark Seam).
7. Az elemek kijelölése és kiterítése (Unwrap).
8. A megjelenő körlapok a helyükre igazítása.
9. Exportálás OBJ formátumba.

## Telepítés

Cloudflare Workers static assets (`wrangler.toml`, `bar-armands-dev` worker, `directory = "."`), telepítés: `npx wrangler deploy`. A `_headers` `Cache-Control: no-cache` fejlécet állít be; az `.assetsignore` kizárja a tárolói fájlokat a feltöltésből.

## Licenc

Nincs licencfájl. Minden jog fenntartva. A `js-r96/` mappában lévő külső könyvtárak megtartják saját licencüket.

Zene (`assets/sound/free.mp3`): Rolemusic, [„The Pirate And The Dancer”](https://freemusicarchive.org/music/Rolemusic/The_Pirate_And_The_Dancer/04_rolemusic_-_the_pirate_and_the_dancer/) (Free Music Archive), licenc: [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). A fájl változatlan. A jelenet információs panelje ugyanezt a forrásmegjelölést mutatja.

## Szerző

Bozsik Armand Viktor
