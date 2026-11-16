# Architecture / Architektur

## English

Bastra Recall uses one shared daemon for connected clients. It loads readable Markdown memories, watches changes and answers keyword search; optional embeddings add semantic matching. A thin MCP forwarder connects each supported client to the daemon; short-lived hooks request context at session start and around actions. The default local HTTP port is **6723**. Custom REST integration is available, while the finished ChatGPT Custom GPT Actions integration remains planned. See the [support matrix](https://github.com/n0mad-ai/bastra-recall#supported-surfaces).

### One daemon, many clients

```text
Markdown vault <-> shared daemon (HTTP :6723)
                        ^
                        | local HTTP
                MCP forwarders / hooks / web UI
                        ^
                        | MCP
                Claude Code / Claude Desktop / Codex
                (ChatGPT web and app over remote MCP)
```

The daemon exits after 30 minutes without activity and restarts on demand through the forwarder; `/health` probes do not count as activity. For `/api/v1/*`, direct local tools with both a loopback peer and a loopback Host skip token authentication by default (`BASTRA_AUTH_LOOPBACK_SKIP=1`); `0` requires the token locally too. Requests with a browser Origin need an allowed origin and a token even locally; remote API requests also need a configured token. `/health` and hook endpoints are loopback-only. Review the REST/authentication guide before exposing the service.

Use [[Doctor]] to inspect the running daemon's origin and configuration. Since 1.0.1, a forwarder-spawned daemon drops client-only settings and uses stored `daemon.env` pins. Since 1.1.0, an installed macOS managed service gets up to ten seconds before fallback spawn, and headless service retries back off up to thirty seconds. Remote/TLS endpoints do not trigger a local fallback. Linux managed setup is a separate open item. [[Updating]] explains restart/staging behaviour.

The local [[Web UI]], [[Telemetry]], optional [[Code Awareness]], [[Local Drafts]] and [[Pending Relay]] use the same service. Storage being local does not make a cloud assistant offline; retrieved context and reviewed quotes reach the client. [[Privacy]] describes network access, controls and retention.

For contributor-level modules, MCP-versus-REST differences, HTTP authentication, custom endpoints and budgets, use the maintained [architecture reference](https://github.com/n0mad-ai/bastra-recall/blob/main/docs/architecture.md#english) and [usage guide](https://github.com/n0mad-ai/bastra-recall/blob/main/docs/USAGE.md#rest-api-for-non-mcp-clients). Do not expose the daemon remotely without reviewing those authentication instructions.

Since 1.2.0, the [[Local App Database]] holds local application state and a shared [[Settings]] registry drives both the settings page and `bastra config`. Memories remain Markdown. The database guide explains adoption, retained originals and downgrade. Hook session bookkeeping, load timestamps and the Bash failure throttle also use the database; warm hook reads remain in memory.

### Hooks and their time budgets

On Claude Code and Codex, short-lived hooks ask the daemon for context. Each lane has a fixed time budget; a hook that runs out answers with nothing, and the client continues as if there had been nothing to say. `SessionStart` has 1500 ms, the Stop hook 1000 ms, the assertion lane of `UserPromptSubmit` 1000 ms, the other prompt and Write/Edit lanes 600 ms, and the Bash lanes and the gate before every tool 500 ms. `bastra install claude-code` registers the Stop hook by default (`--no-stop-hook` leaves it out); the re-registration in `bastra update` keeps an existing Stop hook and adds none. Clients without hooks get no automatic context and read the rulebook with `list_rules`. Details: [hooks guide](https://github.com/n0mad-ai/bastra-recall/blob/main/docs/hooks.md).

### Generated REST contract

`npm run openapi:check` rejects unsupported route guards instead of silently dropping them, including string bracket access such as `u["pathname"]`. Ordinary `u.pathname` dot access with whitespace is supported. Template-literal bracket access and parenthesized receivers are outside the agreed check scope. The exact OAuth `register`/`authorize`/`token` endpoints, OAuth well-known metadata (including the MCP protected-resource suffix), and `/api/v1/mcp` are explicitly excluded because they have separate protocol contracts. Other routes with these prefixes are still checked. See the [generator guide](https://github.com/n0mad-ai/bastra-recall/blob/main/docs/openapi-generation.md) for regeneration and contract limits.

## Deutsch

Bastra Recall verwendet einen gemeinsamen Daemon für verbundene Clients. Er lädt lesbare Markdown-Erinnerungen, beobachtet Änderungen und beantwortet Stichwortsuche; optionale Embeddings ergänzen semantische Treffer. Ein schlanker MCP-Forwarder verbindet jeden unterstützten Client mit dem Daemon; kurzlebige Hooks fordern Kontext beim Sitzungsstart und rund um Aktionen an. Der lokale HTTP-Standardport ist **6723**. Eigene REST-Integration ist verfügbar, die fertige ChatGPT-Custom-GPT-Actions-Integration bleibt geplant. Siehe [Support-Matrix](https://github.com/n0mad-ai/bastra-recall#unterstützte-oberflächen).

### Ein Daemon, viele Clients

```text
Markdown-Vault <-> gemeinsamer Daemon (HTTP :6723)
                         ^
                         | lokales HTTP
                 MCP-Forwarder / Hooks / Weboberfläche
                         ^
                         | MCP
                 Claude Code / Claude Desktop / Codex
                 (ChatGPT Web und App über Remote-MCP)
```

Der Daemon beendet sich nach 30 Minuten ohne Aktivität und startet bei Bedarf durch den Forwarder neu; `/health`-Abfragen zählen nicht als Aktivität. Für `/api/v1/*` überspringen direkte lokale Tools mit Loopback-Peer und Loopback-Host standardmäßig Token-Authentifizierung (`BASTRA_AUTH_LOOPBACK_SKIP=1`); mit `0` ist das Token auch lokal nötig. Anfragen mit Browser-Origin brauchen auch lokal einen erlaubten Origin und ein Token; entfernte API-Anfragen ebenfalls ein konfiguriertes Token. `/health` und Hook-Endpunkte sind nur über Loopback erreichbar. Prüfe vor dem Bereitstellen die REST-/Auth-Anleitung.

Prüfe Ursprung und Konfiguration des laufenden Daemons mit [[Doctor]]. Seit 1.0.1 verwirft ein vom Forwarder gestarteter Daemon reine Client-Einstellungen und nutzt gespeicherte `daemon.env`-Pins. Seit 1.1.0 bekommt ein installierter verwalteter macOS-Dienst bis zu zehn Sekunden vor einem Fallback-Start; Headless-Dienstversuche warten zunehmend bis dreißig Sekunden. Entfernte/TLS-Endpunkte lösen keinen lokalen Fallback aus. Verwaltete Linux-Einrichtung ist ein eigener offener Punkt. [[Updating]] erklärt Neustart-/Staging-Verhalten.

Die lokale [Weboberfläche](Web-UI#deutsch), [[Telemetry]], optionale [[Code Awareness]], [[Local Drafts]] und [[Pending Relay]] verwenden denselben Dienst. Lokale Speicherung macht einen Cloud-Assistenten nicht offline; abgerufener Kontext und geprüfte Zitate erreichen den Client. [[Privacy]] beschreibt Netzwerkzugriffe, Steuerung und Aufbewahrung.

Module für Mitwirkende, MCP-/REST-Unterschiede, HTTP-Authentifizierung, eigene Endpunkte und Budgets stehen in der gepflegten [Architekturreferenz](https://github.com/n0mad-ai/bastra-recall/blob/main/docs/architecture.md#deutsch) und dem [Nutzungshandbuch](https://github.com/n0mad-ai/bastra-recall/blob/main/docs/USAGE.md#rest-api-für-nicht-mcp-clients). Stelle den Daemon nicht entfernt bereit, ohne diese Authentifizierungsanleitung zu prüfen.

Seit 1.2.0 hält die [lokale App-Datenbank](Local-App-Database#deutsch) den lokalen App-Zustand, und ein gemeinsames [Einstellungsregister](Settings#deutsch) steuert Einstellungsseite und `bastra config`. Erinnerungen bleiben Markdown. Der Datenbankleitfaden erklärt Umzug, Originaldateien und Rückkehr. Auch Hook-Sitzungszustand, Load-Zeitstempel und Bash-Fehlerdrossel liegen in der Datenbank; warme Hook-Lesezugriffe bleiben im Speicher.

### Hooks und ihre Zeitbudgets

In Claude Code und Codex fragen kurzlebige Hooks den Daemon nach Kontext. Jede Spur hat ein festes Zeitbudget; läuft es ab, antwortet der Hook leer, und der Client macht weiter, als gäbe es nichts zu sagen. `SessionStart` hat 1500 ms, der Stop-Hook 1000 ms, die Behauptungsspur von `UserPromptSubmit` 1000 ms, die übrigen Prompt- und Write/Edit-Spuren 600 ms und die Bash-Spuren sowie die Prüfung vor jedem Werkzeug 500 ms. `bastra install claude-code` registriert den Stop-Hook standardmäßig (`--no-stop-hook` lässt ihn weg); die Neuregistrierung durch `bastra update` behält einen vorhandenen Stop-Hook und fügt keinen hinzu. Clients ohne Hooks bekommen keinen automatischen Kontext und lesen das Regelbuch mit `list_rules`. Details: [Hook-Anleitung](https://github.com/n0mad-ai/bastra-recall/blob/main/docs/hooks.md).

### Erzeugter REST-Vertrag

`npm run openapi:check` weist nicht unterstützte Routenbedingungen zurück, statt sie still auszulassen. Dazu gehört String-Klammerzugriff wie `u["pathname"]`. Normaler `u.pathname`-Punktzugriff mit Leerraum wird unterstützt. Template-Literal-Klammerzugriff und eingeklammerte Empfänger liegen außerhalb des vereinbarten Prüfumfangs. Genau die OAuth-Endpunkte `register`/`authorize`/`token`, OAuth-Well-known-Metadaten (einschließlich des MCP-Suffixes für geschützte Ressourcen) und `/api/v1/mcp` sind ausdrücklich ausgenommen, weil sie eigene Protokollverträge haben. Andere Routen mit diesen Präfixen werden weiterhin geprüft. Der [Generatorleitfaden](https://github.com/n0mad-ai/bastra-recall/blob/main/docs/openapi-generation.md) beschreibt Neuerzeugung und Vertragsgrenzen.
