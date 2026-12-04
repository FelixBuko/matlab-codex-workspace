# Entwicklungsregeln

- Halte Änderungen auf die Aufgabe begrenzt und nutze vorhandene Funktionen,
  Modelle und Konventionen. Führe zusätzliche Abhängigkeiten oder neue
  Architektur nur bei konkretem Bedarf und nach Abstimmung ein.
- Lege wiederverwendbaren MATLAB-Code in `src/`, Modelle in `models/`,
  ausführbare Abläufe in `scripts/` und automatisierte Tests in `tests/` ab.
  Dokumentiere erforderliche MATLAB-Releases, Toolboxen und Ausführungsschritte
  in der README oder in `docs/`.
- Verwende für Skripte projektbezogene Pfade. Vermeide fest codierte
  maschinenspezifische Pfade und dauerhafte Änderungen am globalen MATLAB-Pfad.
- Halte Änderungen an Simulink-Modellen klein. Dokumentiere bei relevanten
  Modelländerungen die betroffenen Blöcke oder Parameter und ihre Auswirkungen.
- Prüfe Änderungen mit den passenden vorhandenen Tests. Aktualisiere oder
  simuliere geänderte Modelle in passenden Szenarien, sofern MATLAB, Simulink
  und die benötigten Toolboxen verfügbar sind. Gib an, welche Prüfungen
  durchgeführt wurden und welche offen sind.
- Speichere erzeugte Ausgaben in `results/`. Versioniere Eingabe- und
  Referenzdaten in `data/` nur, wenn sie für das Projekt freigegeben und
  für Git geeignet sind.
- Erstelle Git-Commits und lade Änderungen auf Remotes ausschließlich nach
  ausdrücklicher Anweisung.
