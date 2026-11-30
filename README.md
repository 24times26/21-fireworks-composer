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

- [ ] Eigene Musik dazu
- [ ] Skyline (z.B. Seebecken)
- [ ] Video-Export
- [ ] Zufalls-Show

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
