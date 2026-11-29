# Tsukikaze

## Projektstruktur

```text
index.html                 Einstiegspunkt (nur die Seitenstruktur, kein Code)
css/styles.css             Gestaltung von Spiel, HUD und Menüs
assets/                    Spieldaten, eine Datei pro Modell/Textur (Tiere, Bäume, Requisiten, Lexikon …)
assets/index.json          Liste aller Datendateien
js/loader.js               Lädt Daten und Code in der richtigen Reihenfolge
js/game/manifest.json      Reihenfolge der Code-Dateien
js/game/core/              Grundgerüst, Steuerung, Physik, Hauptschleife
js/game/render/            Grafik, Shader, Nachbearbeitung
js/game/world/             Gelände, Wasser, Pflanzen, Gebäude, Siedlungen
js/game/characters/        Skelette, Animationen, Spieler, NPCs, Gegner, Tiere
js/game/items_combat/      Waffen, Gegenstände, Kampf, Requisiten
js/game/effects/           Partikel, Blut, Feuer, Wetter-Effekte
js/game/story/             Missionen und Zwischensequenzen
js/game/ui/                HUD, Menüs, Lexikon
js/game/audio/             Musik und Geräusche
js/game/online/            Mehrspieler
js/game/systems/           Meer, Alltagsleben, Innenräume, Kleidung, Reisfelder, Staub …
js/game/debug/             Werkzeuge für Screenshots (nur mit ?debug)
```

Keine HTML-, CSS- oder JS-Datei ist länger als 550 Zeilen. Längere Teile werden beim
Erzeugen automatisch auf `…_part2.js`, `…_part3.js` usw. aufgeteilt. Alle Code-Dateien
werden in der Reihenfolge aus `manifest.json` zusammen als ein Modul gestartet.

## Starten

Über einen lokalen Webserver öffnen (zum Beispiel VS Code „Live Server“ oder
`python3 -m http.server` in diesem Ordner) und dann `index.html` aufrufen.
Three.js und Rapier werden über die in `index.html` eingetragenen CDN-Adressen geladen.
