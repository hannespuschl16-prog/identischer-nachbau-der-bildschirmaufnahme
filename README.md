# TCL Sport — identischer Nachbau der Bildschirmaufnahme

Ein pixelgetreuer, voll interaktiver Nachbau der Fitness-/Trainings-App **„TCL Sport"**
aus einer Bildschirmaufnahme. Umgesetzt als eigenständige Single-File-Web-App
(React über CDN, kein Build-Schritt).

## Öffnen

Die ganze App steckt in **`index.html`**. Einfach im Browser öffnen – fertig.
Am besten auf einem Smartphone bzw. in der mobilen Ansicht; auf dem Desktop wird
die App in einem iPhone-Rahmen dargestellt.

## Enthaltene Screens

- **Today** – Begrüßung, Streak-Karte, Level-/XP-Ring, Workout- und Kalorien-Kacheln,
  „Start a workout"-Templates (Push/Pull/Legs + leeres Workout)
- **Exercises** – Muskelgruppen-Raster → Übungsliste → Übungsdetail mit animierter
  Vorschau, Slow/Normal/Fast-Umschalter, Tags, Target/Also works und „How to do it"
- **Nutrition** – Kalorien-Ring (Target/Eaten/Burned), Makro-Balken (Protein/Carbs/Fat),
  Mahlzeiten mit Food-Logging
- **History** – „Volume · last 8 weeks"-Balkendiagramm und Workout-Verlauf
- **Active Workout** – Live-Timer, Sätze mit kg × Wdh, Abhaken, Rest-Timer
- **Share Achievement** – teilbare „Workout done"-Karte

## Interaktion

Workout starten → Sätze eintragen und abhaken → „Finish" öffnet die Share-Karte.
XP, Level, Streak, History und Kalorien werden live aktualisiert und pro Browser
lokal (localStorage) gespeichert.

## Technik

- Eine einzige HTML-Datei, kein Build, keine Abhängigkeiten im Repo.
- React 18 + Babel-standalone werden zur Laufzeit per CDN geladen.
- Kein Backend; alle Daten liegen im Browser des Betrachters.

## Hinweis

Das Original im Video ist eine native iOS-App (SwiftUI). Dieser Nachbau ist eine
optisch und funktional identische Web-Variante, die überall ohne Xcode/Mac läuft.
