# 🎆 Fireworks Composer

**Tür 21** im App-Adventskalender [24times26](https://github.com/24times26/mng-overview) · Montag, 21. Dezember 2026 · Art

> Komponiere eine Feuerwerk-Show auf der Zeitleiste und teile sie.

## MVP / PoC

- [x] 30-s-Timeline
- [x] Tippen auf den Himmel setzt eine Rakete zum aktuellen Zeitpunkt (Typ: Kugel, Palme, Ring; Farbe)
- [x] Abspielen mit Partikeln und Knall (WebAudio)
- [x] Show als Link teilen (Daten in der URL)

**Fertig, wenn** Ich baue eine 30-s-Show und schicke sie per Link.

## Optionale Ziel-Funktionen

- [x] Eigene Musik dazu (Stille Nacht, gemeinfrei, Musik-Box-Klang)
- [x] Skyline-Hintergründe: Zürich (Grossmünster, Prime Tower, Limmat), Alpenpanorama mit Schneekappen, Winterdorf mit Kirche
- [ ] Video-Export
- [x] Zufalls-Show (Auto-Generator, beat-synchron zur Musik, Finale + Gruss)

## Rahmen

- Eine einzelne `index.html`, kein Build-Schritt, läuft im Handy-Browser
- Daten nur lokal (localStorage oder URL), kein Login, kein eigener Server
- Max. 2h aktives Prompting · geschätzt 1.5h
- Technik: web
- Ähnlichster bekannter Titel: 35% Fireworks Mania

## Bauen

Den Inhalt von [`PROMPT.md`](PROMPT.md) in Claude, ChatGPT oder ein anderes Modell geben und das Ergebnis als `index.html` speichern.

## Log

- Modell(e): Vibe Code (mistral-large-4-0), umgesetzt auf Basis von PROMPT.md
- Aktive Prompting-Zeit: 1 Session
- Von Hand korrigiert: nein
- Bester Prompt: PROMPT.md unverändert
- Link: https://24times26.github.io/21-fireworks-composer/

## V2 – Review-Umsetzung (6/10 → Art-App)

- **Dichterer Himmel:** 130 funkelnde Sterne, Mond mit Glow, ziehende Wolken, Farbverlauf bis zum Horizont
- **Realistische Effekte:** Raketenflug mit Leuchtspur, Bursts als Kugel/Palme/Ring, **Rauchwolken** (wachsend, langsam steigend), **nachglühende Glut-Funken** (funkelnd, Farbe kühlt von Gold zu Rot ab), additives 'lighter'-Compositing für Glow
- **3 Hintergründe** (🌃 Zürich / 🏔️ Alpen / 🎄 Winterdorf), wählbar, in localStorage + URL (`&bg=`), als Silhouetten mit Lichtern und Schneekappen
- **Wasserspiegelung:** Szene + Feuerwerk + Mond werden gespiegelt ins Wasser gezeichnet (8 Waber-Streifen, Alpha-Verlauf, Glanzstreifen)
- **Musik + synchrone Choreografie:** 🔇/🔊 Stille Nacht (gemeinfrei) als Musikbox mit Bass; ✨ Zufalls-Show generiert Raketen auf dem Beat-Raster (leiser Anfang, dichtes Finale 24–29,5 s, Gruss am Schluss)
- **Weihnachtsgruss im Himmel:** 💌-Rakete (Typ 3) malt den Text (Default «FROHE WEIHNACHTEN», eigenes Feld) als glühende Buchstaben aus sampled Text-Punkten
- **Share-Format kompatibel:** `#d=t,x,y,type,color[,text];…` — alte Links laden weiter (Typ 3 wird dort ignoriert)
