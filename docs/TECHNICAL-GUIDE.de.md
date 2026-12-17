# Crosby 1.0.0 — Technische Konfiguration

## Serveroptionen

`core\bin\crosby_server.exe --help` zeigt die maßgeblichen Optionen des installierten Programms. Die folgenden Beispiele sind keine universellen Empfehlungen. Relative Pfade beziehen sich auf den Distributionsstamm.

| Option | Funktion |
|---|---|
| `--port N` | Port; Standard 17719 |
| `--bind 127.0.0.1` | Loopback |
| `--settings FILE` | Persistente Einstellungsdatei |
| `--save-settings` | Port speichern und beenden |
| `--profile-root DIRECTORY` | Lokale Optimierungsprofile |
| `--prepare-root DIRECTORY` | Nativer Aufbereitungscache |
| `--worker-root DIRECTORY` | Worker-Dateien |
| `--api-key-file FILE` | Optionale API-Authentifizierung |

## Generierung und Kontext

| Parameter | Empfehlung |
|---|---|
| `max_tokens` oder `max_completion_tokens` | Ausgabebudget explizit setzen; ohne Angabe 512 einschließlich Reasoning. Nicht beide senden. |
| `reasoning_effort` | Für einen kurzen Ersttest `low` verwenden; Standard `auto`. Wirkung abhängig von Modell und Template. |
| `temperature`, `top_p` | Nur bei Unterstützung durch die gewählte Runtime ändern. Für Vergleiche konstant halten. |
| `context`, `context_capacity`, `auto_context` | Native Ladeparameter; physikalische Kapazität und Backendgrenzen beachten. |

Prompt, Verlauf und Ausgabebudget müssen in den effektiven Kontext passen. Die generische Kontextplanung unterstützt in dieser Version bis zu 32.768 Tokens. Der deklarierte Modellkontext garantiert keine Allokation. Vor optionalen Funktionen die Runtime-Fähigkeiten abfragen.

## Auto-Tweak und Expertenoptimierung

Mit `backend: auto` und separatem lokalen Profilverzeichnis beginnen. Die Runtime kann validierte Profile wiederverwenden. MTP-Tiefe, Verify-Fenster, Expertencache, PCIe-Balance und CPU-Worker-Zahl beeinflussen sich gegenseitig. Eine öffentliche portable Override-Schnittstelle für sämtliche internen Worker-Flags ist noch nicht etabliert. Keine fremden Rohprofile oder privaten Worker-Rezepte übernehmen; installierte CLI-Hilfe und unterstützte API-Felder verwenden. Nicht jedes Backend bietet dieselben Stellschrauben.

## Benchmarks

Modell/Quantisierung, Backend, Hardware, Treiber, tatsächlichen Kontext, Ein-/Ausgabetokens, Reasoning und Sampling erfassen. Identische Prompts und Budgets mehrfach vergleichen, Ausgabequalität prüfen und nativen Decode-Durchsatz vom Gesamtdurchsatz unterscheiden. Vor Experimenten das letzte funktionierende Profil sichern. Keine privaten Profile, Prompts, lokalen Pfade oder Logs veröffentlichen.
