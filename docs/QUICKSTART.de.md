# Crosby 1.0.0 — Schnellstart

## 1. Installation

Verwende die veröffentlichte Windows-x64-Distribution von [GitHub Releases](https://github.com/AsDiMedia/Crosby-Releases/releases) und beachte die versionsbezogenen Installationshinweise. Bei manueller Installation der modularen ZIPs Core, CPU und benötigte GPU-Pakete in dasselbe leere Verzeichnis entpacken; relative Pfade erhalten. CUDA benötigt CUDA-Shared und das passende Architekturpaket oder den Universal-Fallback. Passenden GPU-Treiber und bei Bedarf Microsoft VC++ x64 Runtime separat installieren. Keine Versionen mischen. Modelle sind nicht enthalten.

## 2. Server starten

Die folgenden Befehle im Windows-CMD aus dem Installationsstamm ausführen. Die beschreibbaren Datenverzeichnisse sind Beispiele und frei wählbar.

```cmd
mkdir "%LOCALAPPDATA%\AsDiTech\Crosby\Profiles"
mkdir "%LOCALAPPDATA%\AsDiTech\Crosby\Preparation"
mkdir "%LOCALAPPDATA%\AsDiTech\Crosby\Workers"
core\bin\crosby_server.exe --bind 127.0.0.1 --port 17719 --profile-root "%LOCALAPPDATA%\AsDiTech\Crosby\Profiles" --prepare-root "%LOCALAPPDATA%\AsDiTech\Crosby\Preparation" --worker-root "%LOCALAPPDATA%\AsDiTech\Crosby\Workers"
```

```cmd
curl.exe http://127.0.0.1:17719/health
curl.exe http://127.0.0.1:17719/crosby/v1/capabilities
curl.exe http://127.0.0.1:17719/v1/models
```

## 3. Modell auswählen

Die Modellliste ist leer, bis ein lokales Modell geladen wurde. Verwende die native Modellverwaltung aus dem [API Developer Guide](API-DEVELOPER-GUIDE.de.md). Der optimierte MoE-Pfad kann einen kompatiblen vorbereiteten Cache benötigen; nicht alle GGUF-Dateien sind austauschbar. Verwende die exakte ID aus `/v1/models` für Chat-Anfragen.

## 4. Optimieren und Fehler prüfen

Beginne mit automatischer Auswahl. Der [Technical Guide](TECHNICAL-GUIDE.de.md) beschreibt unterstützte Einstellungen und explizite Anfragebudgets. Für lokale Nutzung auf Loopback bleiben. Server vor Austausch von Runtime-Dateien beenden; Modelle und Profile bei Updates erhalten.
