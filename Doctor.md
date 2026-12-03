# Check and repair setup / Einrichtung prüfen und reparieren

[English](#english) · [Deutsch](#deutsch)

## English

Doctor identifies an existing Graphify setup without editing it. The tool-list line estimates the size for clients that load descriptions on demand and for those that load the complete catalog. The credential-redaction line shows the active setting.

Run `bastra doctor` after installation or an update. `bastra doctor --fix` repairs registrations; it never enables intentionally disabled features.

The **features** section lists hooks, Stop hook and skill for registered clients, memory language (unset means English), onboarding, semantic recall and reflex memories. Each off item names its enable command. Optional code awareness, change-impact hints, product docs, bridges and archiving appear as intentional opt-ins. The web UI line shows whether it is on; on macOS it is on by default, elsewhere off until you switch it on. This section does not change the exit code.

Doctor also reports narrowed MCP entries (`BASTRA_TOOL_SURFACE=search` removes write tools; `BASTRA_MCP_SESSION_CONTEXT=0` disables tool-start context). Edit the named client entry when that restriction is unintended.

### Missing save notices

Since 1.1.0 a missing save-notice matcher alone keeps otherwise healthy Claude Code or Codex recall hooks active. Re-run `bastra install claude-code` or `bastra install codex`; in Codex review/trust the write-tool hook in `/hooks`. Missing required recall hooks or malformed settings still need repair. [[Codex Save Notices]] explains rendering limits; `BASTRA_SAVE_NOTICE=0` disables notices.

### Replay your own prompts (1.1.8)

`bastra doctor --replay [--days N]` shows how recall behaves on your vault with your real prompts. It reads your Claude Code transcripts of the last 14 days (or N days) and sends each of your messages through the running daemon again, the same way the prompt hook does. This runs in shadow mode: nothing is written to the vault, the statusline does not change, and `bastra logs --stats` does not count it. Its own log goes to `replay-YYYY-MM-DD.jsonl` next to the normal logs.

The report shows how many prompts got a hint, which notes appear most often, how often the assistant then loaded a shown note, and how fast hints arrived. `--json` prints the same report as JSON. To compare two settings, start a second daemon on another port, point the replay at it with `BASTRA_DAEMON_URL` and use `--compare <report.json>`. Without transcripts in the window the report says "not evaluable". Timings vary between runs. A daemon older than 1.1.8 is refused rather than driven live. Details: [usage guide](https://github.com/n0mad-ai/bastra-recall/blob/main/docs/USAGE.md).

### Daemon configuration and storage

The **daemon origin** section reports how the daemon started and warns if its `config_fingerprint` differs from configured behaviour settings. It compares `daemon.env` pins and, on macOS, managed LaunchAgent environment; paths, secrets and client-only settings are excluded. This warning does not change the exit code. Forwarder-spawned daemons drop client-only keys and apply the stored daemon settings. A registered macOS managed service gets up to ten seconds before a local fallback spawn; Linux managed setup remains outside this change.

Archive limits are shown when enabled (default cap 10 GB, no item limit). Doctor lists unimported client memory folders, enabled code repositories, bridge learning/demotion/archive status and derived source claims that differ, are gone or ambiguous; unverifiable claims are counted. Use [[Importing Memories]], [[Code Awareness]], [[Learned Bridges]], [[Derived Claims]] and [[Archiving and Git Snapshots]] for the relevant controls.

If an existing `cli-settings.json` cannot be read, setting-writing commands stop rather than replacing it with defaults. Fix access before retrying. A previously recorded missing vault root is not recreated: mount its drive or select the intended vault. See [[Privacy]] and the [usage guide](https://github.com/n0mad-ai/bastra-recall/blob/main/docs/USAGE.md#troubleshooting).

## Deutsch

Doctor erkennt ein vorhandenes Graphify-Setup und lässt es unverändert. Die Zeile zur Werkzeugliste schätzt die Größe für Clients, die Beschreibungen bei Bedarf oder den gesamten Katalog laden. Die Zeile zur Zugangsdaten-Schwärzung zeigt den aktiven Wert.

Führe nach Einrichtung oder Update `bastra doctor` aus. `bastra doctor --fix` repariert Registrierungen; absichtlich ausgeschaltete Funktionen werden nie eingeschaltet.

Der Abschnitt **features** zeigt Hooks, Stop-Hook und Skill registrierter Clients, Memory-Sprache (ohne Einstellung Englisch), Onboarding, semantischen Recall und Reflex-Erinnerungen. Jeder ausgeschaltete Eintrag nennt seinen Einschaltbefehl. Optionale Code-Awareness, Change-Impact-Hinweise, Produkt-Doku, Bridges und Archivierung erscheinen als bewusste Opt-ins. Die Zeile zur Weboberfläche zeigt, ob sie an ist; unter macOS ist sie standardmäßig an, sonst aus, bis du sie einschaltest. Dieser Abschnitt ändert den Exit-Code nicht.

Doctor meldet auch eingeschränkte MCP-Einträge (`BASTRA_TOOL_SURFACE=search` entfernt Schreibwerkzeuge; `BASTRA_MCP_SESSION_CONTEXT=0` deaktiviert Kontext beim ersten Tool-Aufruf). Bearbeite den genannten Client-Eintrag, wenn die Einschränkung unbeabsichtigt ist.

### Fehlende Speicherhinweise

Seit 1.1.0 lässt ein allein fehlender Speicherhinweis-Matcher ansonsten gesunde Recall-Hooks von Claude Code oder Codex aktiv. Führe `bastra install claude-code` oder `bastra install codex` erneut aus; prüfe und bestätige in Codex den Schreib-Tool-Hook in `/hooks`. Fehlende erforderliche Recall-Hooks oder beschädigte Einstellungen brauchen weiterhin Reparatur. [[Codex Save Notices]] erklärt Darstellungsgrenzen; `BASTRA_SAVE_NOTICE=0` deaktiviert Hinweise.

### Eigene Prompts nachspielen (1.1.8)

`bastra doctor --replay [--days N]` zeigt, wie Recall auf deinem Vault mit deinen echten Prompts arbeitet. Der Befehl liest deine Claude-Code-Verläufe der letzten 14 Tage (oder N Tage) und schickt jede deiner Nachrichten noch einmal durch den laufenden Dienst, so wie es der Prompt-Hook tut. Das läuft im Schattenbetrieb: Nichts wird im Vault gespeichert, die Statusline ändert sich nicht und `bastra logs --stats` zählt den Lauf nicht mit. Sein eigenes Log liegt in `replay-JJJJ-MM-TT.jsonl` neben den normalen Logs.

Der Bericht zeigt, wie viele Prompts einen Hinweis bekamen, welche Notizen am häufigsten auftauchen, wie oft der Assistent eine gezeigte Notiz danach geladen hat und wie schnell die Hinweise kamen. `--json` gibt denselben Bericht als JSON aus. Zum Vergleich zweier Einstellungen startest du einen zweiten Dienst auf einem anderen Port, richtest den Lauf mit `BASTRA_DAEMON_URL` darauf aus und nutzt `--compare <bericht.json>`. Ohne Verläufe im Zeitraum meldet der Bericht „not evaluable“. Zeiten schwanken von Lauf zu Lauf. Gegen einen Dienst älter als 1.1.8 bricht der Befehl ab, statt echte Hinweise auszulösen. Details: [Nutzungshandbuch](https://github.com/n0mad-ai/bastra-recall/blob/main/docs/USAGE.md).

### Daemon-Konfiguration und Speicher

**daemon origin** meldet den Startweg und warnt, wenn der `config_fingerprint` von den konfigurierten Verhaltenseinstellungen abweicht. Verglichen werden `daemon.env`-Pins und unter macOS die Umgebung des verwalteten LaunchAgent; Pfade, Geheimnisse und reine Client-Einstellungen sind ausgenommen. Diese Warnung ändert den Exit-Code nicht. Vom Forwarder gestartete Daemons verwerfen reine Client-Schlüssel und verwenden gespeicherte Daemon-Einstellungen. Ein registrierter verwalteter macOS-Dienst bekommt bis zu zehn Sekunden vor einem lokalen Fallback-Start; verwaltete Linux-Einrichtung ist nicht Teil dieser Änderung.

Bei eingeschalteter Archivierung zeigt Doctor die Grenzen (Standardcap 10 GB, keine Einzelgrenze). Er nennt noch nicht importierte Client-Memory-Ordner, aktivierte Code-Repositories, Bridge-Lernen/Herabstufung/Archivierung und abweichende, verschwundene oder mehrdeutige abgeleitete Quell-Claims; nicht prüfbare Claims werden gezählt. Die Steuerung erklären [[Importing Memories]], [[Code Awareness]], [[Learned Bridges]], [[Derived Claims]] und [[Archiving and Git Snapshots]].

Ist eine vorhandene `cli-settings.json` nicht lesbar, brechen schreibende Einstellungsbefehle ab, statt sie durch Defaults zu ersetzen. Repariere den Zugriff vor dem nächsten Versuch. Ein zuvor vermerkter verschwundener Vault-Root wird nicht neu angelegt: Hänge sein Laufwerk ein oder wähle den vorgesehenen Vault. Siehe [[Privacy]] und [Nutzungshandbuch](https://github.com/n0mad-ai/bastra-recall/blob/main/docs/USAGE.md#fehlerbehebung).
