# Focus Timer Legacy

Ein einfacher Browser-Timer für konzentriertes Arbeiten mit Zielen und automatischen Pausen.

Diese KI-unterstützte Version bleibt als Referenz erhalten. Die selbst geschriebene Neufassung entsteht separat im Repository [focustimer](https://github.com/crnly/focustimer); dafür ist der Name `focus-timer` vorgesehen.

**[Timer öffnen](https://crnly.github.io/focus-timer-legacy/)**

## Funktionen

- Ziele eingeben, Fokus- und Pausendauer wählen und starten.
- Während der Fokuszeit den Countdown sehen; die Pause startet automatisch.
- In der Pause die Ziele wiedersehen und einen kurzen Rückblick als Commit speichern.
- Gespeicherte Commits im selben Browser ansehen, ohne Konto.
- Klänge markieren das Ende von Fokuszeit und Pause.

Neuladen oder Schließen beendet die laufende Sitzung.

## Lokal starten

Die Anwendung besteht aus HTML, CSS und JavaScript und benötigt keinen Build-Schritt. Mit Python 3 im Projektordner starten:

```sh
python3 -m http.server 8000 --bind 127.0.0.1
```

Anschließend [localhost:8000](http://127.0.0.1:8000) im Browser öffnen. Mit Strg+C beenden.

## Lizenz

Für das Projekt wurde noch keine Lizenz festgelegt. Das [Fokussignal](assets/focus-end.mp3) ist ein gekürzter Ausschnitt aus [dieser externen Aufnahme](https://www.youtube.com/watch?v=u7Djn-G6uSk); eine Lizenzangabe dazu ist im Repository nicht dokumentiert. Das [Pausensignal](assets/break-end.mp3) wurde für das Projekt synthetisch erzeugt.
