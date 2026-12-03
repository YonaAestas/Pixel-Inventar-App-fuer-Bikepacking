# 🚲 Bikepacking Pixel-Inventar

Ein kleines Pixel-Look-3D-Inventar für mein Bikepacking-Setup: ein drehbares Marin DSX mit Tetrarack-ähnlichem Träger (jetzt Mica Rat Tail), AtranVelo-Frontträger und Ortlieb-Taschen. Taschen und Gadgets lassen sich ans Rad andocken, wieder abnehmen und mit Ausrüstung befüllen. Gewicht und Volumen werden live berechnet.

Alles steckt in **einer einzigen Datei** (`index.html`). Three.js r128 ist direkt eingebettet, es gibt keinen Build-Schritt und keine Abhängigkeiten.

## Benutzen

- **Lokal:** `index.html` einfach im Browser öffnen (Doppelklick).
- **Drehen:** wischen bzw. mit der Maus ziehen. Zoom über `+` / `−` oder Mausrad.
- **Teile ziehen:** Taschen und Gadgets abnehmen/verschieben. Nahe am Platz loslassen = andocken.
- **Befüllen:** Tasche antippen und Ausrüstung hineinlegen.
- **Hell/Dunkel:** Knopf oben rechts. Nachts leuchten Lichter, Handy und Fahrradcomputer.
- Der Zustand (was ist angedockt, was liegt in welcher Tasche, Theme) wird im Browser per `localStorage` gespeichert (`bp-inv`, `bp-theme`). Zurücksetzen: Website-Daten im Browser löschen.

## Auf GitHub Pages veröffentlichen

1. Neues Repository anlegen und diese Dateien hochladen (oder `git init`, `git add .`, `git commit`, `git push`).
2. Im Repository: **Settings → Pages → Build and deployment → Source: Deploy from a branch**.
3. Branch `main`, Ordner `/ (root)` auswählen und speichern.
4. Nach ein bis zwei Minuten ist die App unter `https://<dein-name>.github.io/<repo-name>/` erreichbar.

## Daten anpassen (VS Code)

Alles Wichtige steht im letzten `<script>` in `index.html`. Suche nach diesen Stellen:

| Was | Suchbegriff | Format |
| --- | --- | --- |
| Taschen und Gadgets | `const ITEMS=[` | `{id, n:'Name', k:'bag'/'gadget', a:[x,y,z] (Position), s:[B,H,T] (Größe), w: Gewicht in kg, v: Volumen in L, t: Neigung}` |
| Ausrüstung zum Befüllen | `const GEAR=[` | `['Name', Gewicht in kg, Volumen in L]` |
| Was beim Start am Rad hängt | `const defAtt=[` | Liste von `id`s aus `ITEMS` |

Hinweise:

- Gewichte stehen in **Kilogramm** (`.290` = 290 g).
- Ein paar Werte sind geschätzt und lassen sich dort korrigieren, zum Beispiel das Gewicht der beiden Rücklichter (`rl_acid`, `rl_roxar`) und der Kleidung.
- Die 3D-Modelle der Taschen werden in der Funktion `build(it)` gezeichnet, der Rahmen, die Räder und die Träger weiter oben im Skript.
- Nach Änderungen an Items am besten einmal den `localStorage` leeren, damit alte gespeicherte Zustände nicht stören.

## Umgebung

Pixel-Rendering mit Low-Res-Canvas, Schatten, Himmel, Wolken, Berge, Dorf mit Kirche, Scheune, Kühe, Bäume und Büsche. Der Tag-Nacht-Wechsel blendet nachts Wolken und Kühe aus und zeigt Mond und Sterne.

## Lizenz / Drittanbieter

- Three.js ist unter MIT-Lizenz (https://github.com/mrdoob/three.js) und in `index.html` eingebettet.
- Marken und Produktnamen (Marin, Ortlieb, Topeak, Mica Cycles usw.) gehören ihren jeweiligen Inhabern. Das Projekt ist ein privates Fan-Inventar und steht in keiner Verbindung zu den Herstellern.
- Für den eigenen Code habe ich bewusst noch keine Lizenz gewählt. Wenn du das Repo öffentlich machst, ergänze eine `LICENSE`-Datei deiner Wahl.
