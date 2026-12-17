# Crosby 1.0.0 — API-Entwicklerhandbuch

Die native lokale API und die OpenAI-kompatible Chat-Schnittstelle nutzen denselben lokalen Server. Standard-Basis-URL: `http://127.0.0.1:17719/v1`. Loopback verwenden, sofern Netzwerkzugriff nicht separat abgesichert ist.

| Method | Endpoint |
|---|---|
| GET | `/health` |
| GET | `/v1/models` |
| POST | `/v1/chat/completions` |
| GET | `/crosby/v1/capabilities` |
| GET | `/crosby/v1/hardware` |
| GET | `/crosby/v1/runtime/devices` |
| POST | `/crosby/v1/runtime/plan` |
| GET | `/crosby/v1/models/status` |
| POST | `/crosby/v1/models/load` |
| POST | `/crosby/v1/models/unload` |
| POST | `/crosby/v1/context/plan` |
| GET | `/crosby/v1/telemetry` |
| POST | `/crosby/v1/cancel` |

## Modell laden

Beispiel für ein kompatibles generisches GGUF. Den Pfad durch eine vorhandene Modelldatei ersetzen. Optimiertes MoE-Laden verwendet `provider: strata` und kann einen vorbereiteten Cache-Schlüssel sowie eine allokierbare Kontextkapazität benötigen; vorher Fähigkeiten und Runtime-Plan prüfen.

```json
{
  "model_path": "D:/Models/example.gguf",
  "backend": "auto",
  "provider": "generic",
  "auto_context": true
}
```

Dieses JSON per POST an `/crosby/v1/models/load` senden. `/crosby/v1/models/status` prüfen und nach dem Laden die exakte `id` aus `/v1/models` verwenden. Im Leerlauf per POST mit `{}` an `/crosby/v1/models/unload` entladen.

## Chat-Anfrage

```json
{
  "model": "YOUR_LOADED_MODEL_ID",
  "messages": [{"role": "user", "content": "What is the capital of Germany?"}],
  "max_tokens": 8192,
  "reasoning_effort": "low",
  "stream": true,
  "stream_options": {"include_usage": true}
}
```

An `POST /v1/chat/completions` senden. 8192 ist ein Beispiel, keine allgemeine Vorgabe. `max_completion_tokens` ist eine Alternative; nicht beide senden. Ohne Budget gelten 512 generierte Tokens einschließlich Reasoning. Ohne Reasoning-Angabe gilt `auto`; Wirkung abhängig von Modell und Template.

Im Stream `delta.content` als sichtbaren Text und `delta.reasoning_content` getrennt verarbeiten. Usage-only-Chunks, `finish_reason` und `[DONE]` berücksichtigen. Tokenstatistik im Streaming explizit anfordern; nicht gestreamte Antworten liefern Usage. Native Metriken müssen im SSE nicht enthalten sein. `finish_reason: length` bedeutet ausgeschöpftes Budget und kann vor der sichtbaren Ausgabe auftreten. Kontextüberschreitung kann HTTP 400 auslösen; Nachrichten werden nicht stillschweigend entfernt. Kontext und Budget passend wählen, nicht automatisch erneut anfragen.

## Funktionsumfang

Die Chat-API implementiert einen Teil der OpenAI-Schnittstelle; native OpenAI-Tool-/Function-Calls werden in dieser Version nicht unterstützt. Modellverwaltung erfolgt über native Crosby-Endpunkte; die Modellliste ist kein Verzeichniskatalog. Client-Standards können abweichen. Die Anwendung muss geeignete Generierungsparameter übermitteln und die Antwortfelder auswerten. Lokale Inferenz verursacht keine Cloud-API-Gebühren. Nicht unterstützte Anfragen dem Anwender melden, statt sie stillschweigend zu verändern.
