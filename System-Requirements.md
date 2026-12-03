# System Requirements / Systemvoraussetzungen

## English

Start with the [guided installer](https://github.com/n0mad-ai/bastra-recall#install). The [README support matrix](https://github.com/n0mad-ai/bastra-recall#supported-platforms) is the canonical platform and client list.

### Platforms

| Platform | Support |
|---|---|
| macOS — Apple Silicon and Intel | Supported: Homebrew or npm, optional LaunchAgent, Claude Desktop extension and compiled hook client |
| Linux — x86_64 and arm64 | Not yet tested in real use; the test suite runs on Linux in CI, real-use testing follows. Daemon, CLI, MCP and hooks through npm. No macOS account check for the web UI and tasks, no Mac notifications, no macOS LaunchAgent, `.mcpb` extension installation, `open_document` or Homebrew install path |
| Windows | Experimental preparation only, not part of 1.3.0. npm daemon, CLI and MCP paths with opt-in Task Scheduler autostart are prepared; real Windows use is not validated |

Since 1.3.0, **Node 24.16 or newer** is required. The supported range is Node 24.16 to 26. The Node.js 24 binaries require macOS 13.5 or later on Mac. Check with `node --version` and update Node before updating Recall. On supported platforms, the MCP forwarder starts the shared daemon when needed. On macOS, `bastra autostart on` optionally keeps it running; it is not required for normal MCP use.

### Choose a search mode

| Mode | Setup | Processing |
|---|---|---|
| Keyword search | Works by default | Local; no embedding model required |
| Local semantic search | `bastra embeddings on` | Ollama adds meaning-based matching to keyword search |
| Remote semantic search | Explicit OpenAI provider choice and API credentials | Queries and indexed memory text go to OpenAI |

Use `bastra embeddings off` to return to keyword-only search. Check `bastra embeddings status` for the active provider and `bastra doctor` for setup problems. Model installation requires a download and additional disk space.

Local semantic search uses the configured Ollama model, normally `embeddinggemma`. Memory use and first-query latency depend on the model variant, runtime, hardware and vault size. A model's advertised quantized size is not a measurement of the whole running service; this guide does not promise a fixed RAM footprint.

A cold model can take longer to answer. Before changing keep-alive settings, check the active mode and [troubleshooting guide](https://github.com/n0mad-ai/bastra-recall/blob/main/docs/USAGE.md#troubleshooting).

For local text-model RAM tiers and downloads (`tev1:4b` / `gemma4:12b`), see [[Model Recommendations]]. Text models are separate from embeddings and existing installs are never switched automatically. [[Battery Saver]] can pause background Ollama work on battery.

### Privacy

Local search and local storage do not make a cloud-backed assistant offline. Retrieved text is passed to your client as context. See [[Privacy]] for embeddings, import, file synchronization and other network use.

## Deutsch

Beginne mit dem [geführten Installer](https://github.com/n0mad-ai/bastra-recall#installation). Die [README-Support-Matrix](https://github.com/n0mad-ai/bastra-recall#unterstützte-plattformen) ist die verbindliche Liste für Plattformen und Clients.

### Plattformen

| Plattform | Unterstützung |
|---|---|
| macOS — Apple Silicon und Intel | Unterstützt: Homebrew oder npm, optionaler LaunchAgent, Claude-Desktop-Extension und kompilierter Hook-Client |
| Linux — x86_64 und arm64 | Im echten Einsatz noch nicht getestet; die Testsuite läuft in der CI unter Linux, Tests im echten Einsatz folgen. Daemon, CLI, MCP und Hooks über npm. Keine macOS-Kontoprüfung für Weboberfläche und Aufgaben, keine Mac-Mitteilungen, kein macOS-LaunchAgent, keine `.mcpb`-Extension-Installation, kein `open_document` oder Homebrew-Installationsweg |
| Windows | Nur experimentell vorbereitet, nicht Teil von 1.3.0. Daemon, CLI und MCP über npm mit optionalem Task-Scheduler-Autostart sind vorbereitet; echter Windows-Einsatz ist nicht geprüft |

Seit 1.3.0 ist **Node 24.16 oder neuer** Pflicht. Unterstützt werden Node 24.16 bis 26. Auf dem Mac setzen die Node.js-24-Binaries macOS 13.5 oder neuer voraus. Mit `node --version` prüfen und Node vor dem Recall-Update aktualisieren. Auf unterstützten Plattformen startet der MCP-Forwarder den gemeinsamen Daemon bei Bedarf. Auf macOS hält `bastra autostart on` ihn optional dauerhaft bereit; für normale MCP-Nutzung ist das nicht erforderlich.

### Suchmodus wählen

| Modus | Einrichtung | Verarbeitung |
|---|---|---|
| Stichwortsuche | Standardmäßig verfügbar | Lokal; kein Embedding-Modell nötig |
| Lokale semantische Suche | `bastra embeddings on` | Ollama ergänzt bedeutungsbasierte Treffer zur Stichwortsuche |
| Entfernte semantische Suche | Ausdrückliche OpenAI-Provider-Wahl und API-Zugangsdaten | Suchanfragen und indizierte Erinnerungstexte gehen an OpenAI |

Mit `bastra embeddings off` kehrst du zur Stichwortsuche zurück. `bastra embeddings status` zeigt den aktiven Provider, `bastra doctor` prüft die Einrichtung. Die Modelleinrichtung benötigt einen Download und zusätzlichen Speicherplatz.

Lokale semantische Suche verwendet das konfigurierte Ollama-Modell, normalerweise `embeddinggemma`. Speicherbedarf und Laufzeit der ersten Abfrage hängen von Modellvariante, Laufzeitumgebung, Hardware und Vault-Größe ab. Die beworbene quantisierte Modellgröße ist keine Messung des gesamten laufenden Dienstes; diese Anleitung verspricht keinen festen RAM-Verbrauch.

Ein kaltes Modell kann länger zum Antworten brauchen. Prüfe vor Änderungen an Keep-alive-Einstellungen den aktiven Modus und die [Fehlerbehebung](https://github.com/n0mad-ai/bastra-recall/blob/main/docs/USAGE.md#fehlerbehebung).

RAM-Klassen und Downloads lokaler Textmodelle (`tev1:4b` / `gemma4:12b`) erklärt [[Model Recommendations]]. Textmodelle sind von Embeddings getrennt; bestehende Installationen werden nie automatisch umgestellt. [[Battery Saver]] kann Ollama-Hintergrundarbeit auf Akku pausieren.

### Datenschutz

Lokale Suche und Speicherung machen einen cloudbasierten Assistenten nicht offline. Abgerufener Text wird deinem Client als Kontext übergeben. [[Privacy]] erklärt Embeddings, Import, Datei-Sync und weitere Netzwerkzugriffe.
