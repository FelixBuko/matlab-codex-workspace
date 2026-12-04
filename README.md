# matlab-codex-workspace

Entwicklungsumgebung für agentische MATLAB- und Simulink-Entwicklung mit OpenAI Codex.

## Projektstruktur

| Verzeichnis | Inhalt |
| --- | --- |
| `src/` | Wiederverwendbare MATLAB-Funktionen und -Klassen |
| `models/` | Simulink-Modelle und zugehörige Bibliotheken |
| `scripts/` | Einstiegsskripte für Simulationen, Analysen und Auswertungen |
| `tests/` | Automatisierte MATLAB- und Simulink-Tests |
| `data/` | Eingabe- und Referenzdaten für Entwicklung und Tests |
| `docs/` | Projektdokumentation |
| `results/` | Lokal erzeugte Simulationsergebnisse und Auswertungen |

## Entwicklung

Öffne das Repository-Stammverzeichnis in MATLAB. Die für konkrete Modelle
und Skripte erforderlichen MATLAB-Releases und Toolboxen werden dokumentiert,
sobald sie feststehen.

Sobald Tests im Verzeichnis `tests/` vorliegen, kannst du sie vom
Stammverzeichnis aus mit `runtests('tests', 'IncludeSubfolders', true)` ausführen.
Die Entwicklungsregeln für Codex stehen in [AGENTS.md](AGENTS.md).
