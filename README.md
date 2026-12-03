# PLAYR-Launcher

Ein Zufallsgenerator für deine Steam-Spiele, mit der alten Bibliothek als zweitem Tab. Du weißt nicht, was du spielen sollst? Ein Klick auf „Würfeln“, ein Cover-Streifen läuft durch und bleibt bei einem Spiel stehen. Mit „Starten“ geht es direkt los.

![Würfeln](screenshots/wuerfeln.png)

![Bibliothek als Liste](screenshots/liste.png)

![Bibliothek als Karten](screenshots/karten.png)

*Screenshots von Version 1.7.0 mit Platzhalter-Daten und erfundenen Spielen.*

- Würfelt aus allen Spielen, die Steam auf deinem PC kennt, mit Titelbild, Spielzeit, zuletzt gespielt, Größe und Erfolgsfortschritt
- Filter, was gewürfelt werden darf: nie gespielt, unter 2 Stunden, lange nicht gespielt, dazu deine Steam-Sammlungen als Topf
- Nicht installierte Spiele lassen sich dazunehmen; kommt eines, öffnet „Installieren“ Steams Installationsdialog
- Die letzten Gewinner kommen so schnell nicht wieder dran
- Der Spin klickt für jedes Cover, das vorbeiläuft, und endet mit einem kurzen Klang (alles im Programm erzeugt, mit M ausschaltbar)
- Zweiter Tab „Bibliothek“: alle Spiele als Liste oder Karten, mit Suche, Sortierung, eigenen Kategorien (auch aus Steam-Sammlungen) und Drag-and-drop
- Bedienung per Maus oder Tastatur: Leertaste würfelt, Enter startet das Spiel, F11 Vollbild

Geschrieben in C++ mit der Win32-API und GDI+, ohne weitere Abhängigkeiten. Einstellungen und Bilder liegen unter `%APPDATA%\PLAYR-Launcher`. Die App liest Steams Dateien nur und schreibt nur in diesen Ordner.

## Herunterladen

Der einfachste Weg: Unter [Releases](https://github.com/DasToblerone/playr-launcher/releases/latest) die Datei `PLAYR-Launcher.exe` herunterladen und doppelklicken. Installieren musst du nichts.

Zeigt Windows „Der Computer wurde durch Windows geschützt“, klick auf „Weitere Informationen“ und dann auf „Trotzdem ausführen“. Die Warnung kommt, weil die Datei nicht signiert ist.

## Selbst bauen (Schritt für Schritt)

Du brauchst nur einen Windows-PC (10 oder 11) und etwa 15 Minuten. Programmieren musst du nicht können.

**Schritt 1: Werkzeug installieren (nur beim ersten Mal)**

1. Drück die Windows-Taste, tipp `cmd` und drück Enter. Ein schwarzes Fenster geht auf.
2. Kopier diese Zeile, füg sie mit Rechtsklick in das Fenster ein und drück Enter:
   ```
   winget install Microsoft.VisualStudio.2022.BuildTools --override "--wait --passive --add Microsoft.VisualStudio.Workload.VCTools --includeRecommended"
   ```
3. Fragt Windows „Möchten Sie zulassen …?“, klick auf „Ja“.
4. Warte, bis die Installation fertig ist (etwa 3 GB, je nach Internet 5 bis 15 Minuten). Dann kannst du das Fenster schließen.

**Schritt 2: Quellcode herunterladen**

1. Klick oben auf dieser Seite auf den grünen Knopf „Code“ und dann auf „Download ZIP“.
2. Rechtsklick auf die heruntergeladene ZIP-Datei → „Alle extrahieren …“ → als Ziel `C:\playr-launcher` eintragen → „Extrahieren“.

**Schritt 3: Das richtige Fenster öffnen**

Drück die Windows-Taste, tipp `x64 Native` und öffne „x64 Native Tools Command Prompt for VS 2022“. Wichtig: Das normale `cmd` aus Schritt 1 funktioniert hier nicht.

**Schritt 4: Bauen**

Gib diese drei Zeilen nacheinander ein und drück nach jeder Zeile Enter:
```
cd C:\playr-launcher\playr-launcher-main
cmake -S . -B build -G Ninja -DCMAKE_BUILD_TYPE=Release
cmake --build build
```
Die letzte Zeile braucht etwa eine halbe Minute.

**Schritt 5: Starten**

Öffne im Explorer den Ordner `C:\playr-launcher\playr-launcher-main\build` und doppelklick auf `PLAYR-Launcher.exe`. Fertig!

**Wenn etwas nicht klappt**

- „Das System kann den angegebenen Pfad nicht finden“: Schau im Explorer nach, wie der Ordner genau heißt, und pass die `cd`-Zeile an.
- „cmake wird nicht erkannt“: Du bist im falschen Fenster (siehe Schritt 3), oder die Installation aus Schritt 1 ist noch nicht fertig.
- Eine andere Fehlermeldung: Öffne ein [Issue](https://github.com/DasToblerone/playr-launcher/issues) und kopier den Text der Meldung hinein.

## Projektstruktur

```
src/
  main.cpp      Einstiegspunkt
  app/          Nachrichten der Hintergrundthreads ans Fenster
  model/        Spiel und Sammlungen
  steam/        Steam-Dateien lesen: Bibliotheken, Spielzeit, Sammlungen
  storage/      Einstellungen und Caches unter %APPDATA%
  net/          HTTP und Steam-Store-Abfragen (Cover, Spiele erkennen)
  ui/           Fenster, Würfel-Logik (Randomizer), Layout, Zeichnen mit GDI+, Eingabe
  util/         Text, VDF/JSON-Parser
  platform/     Win32- und GDI+-Header
resources/      Icon und Ressourcendatei
```

## Datenschutz

Die App hat keinen Server, kein Konto und keine Telemetrie, der Entwickler erhält keine Daten. Für Titelbilder und Spielinformationen ruft sie den Steam-Store und das Steam-CDN ab, dabei sehen deren Betreiber deine IP-Adresse und die App-IDs deiner Spiele. Details stehen in der [Datenschutzerklärung](PRIVACY.md).

## Hinweise

- **KI-generiert:** Der Quellcode, die Oberfläche, die Dokumentation und die Screenshot-Demodaten dieses Projekts wurden mit Hilfe von KI erstellt (Claude von Anthropic) und von DasToblerone angeleitet und geprüft. Die Commits tragen entsprechende `Co-Authored-By`-Zeilen. Wie bei jeder Software können Fehler vorkommen, Rückmeldungen sind willkommen.
- PLAYR-Launcher ist ein unabhängiges Projekt und steht in keiner Verbindung zu Valve. „Steam“ ist eine Marke der Valve Corporation, Titelbilder und Spielnamen gehören ihren jeweiligen Inhabern. Die Bilder werden zur Laufzeit von Steam geladen und nicht mit der App verteilt.
- Die fertige `.exe` ist nicht signiert. Windows SmartScreen oder dein Virenscanner können deshalb warnen.
- Lizenz: [MIT](LICENSE). Das Projekt ist kostenlos, quelloffen und nicht kommerziell. Fragen und Fehler gern als [Issue](https://github.com/DasToblerone/playr-launcher/issues).
