# Updating & Settings

> How bastra-recall detects new releases, how to update, and the opt-in auto-update.
> Wie bastra-recall neue Releases erkennt, wie man aktualisiert, und das Opt-in-Auto-Update.

---

## 🇬🇧 English

For 1.1.8, rerun `bastra install claude-code` or `bastra install codex` after updating to register the new gate/fork hooks; review and trust Codex hooks as described in the Codex guide. Ensure the daemon is restarted after the upgrade (`bastra update` re-registers clients and restarts it). Older code-graph manifests rebuild once. Your statusline refresh interval is preserved. Proactive tasks are off by default until v1.2.0; see [[Proactive Tasks]] before opting in.

### TL;DR

```bash
bastra                              # status panel: version, update, daemon, vault
bastra update                       # update now (npm/brew) + re-register + restart daemon
bastra config set update.mode auto  # opt into hands-off updates at session start
```

### The status panel — `bastra`

Running `bastra` with **no arguments** prints a one-shot status panel:

```
┌ bastra-recall ──────────────────────┐
  version  1.1.8  ✓ up to date
  update   mode: notify
  daemon   ✓ running (port 6723)
  vault    191 memories
└─────────────────────────────────────┘
  bastra help                       all commands
  bastra config set update.mode …   notify | auto | off
```

It probes the local daemon's `/health` for the live version, vault size and update status. If the daemon isn't running, it falls back to the installed package version and says so. For browsing, search and memory care, open the included local [[Vault Map]] with `bastra map`. The native Mac app is a separate project in development.

### Update detection

On startup the daemon checks the latest GitHub release **once per 24 h** (cached in `~/.bastra/update-check.json`) and compares it against the running version. The result is surfaced three ways:

- in `/health` as `update_available`,
- as a dim one-line hint after any `bastra` command (max once/day),
- as a `<bastra-update>` block in the Claude Code SessionStart context, so the assistant can mention it.

The GitHub call is unauthenticated and fail-tolerant — offline or rate-limited, it falls back to the cached result and never blocks anything.

### `update.mode` — three modes

Stored in `~/.bastra/cli-settings.json` (separate from the Mac app's `config.json`). Default: `notify`.

| Mode | Behaviour |
|---|---|
| `notify` | Detect + show hints. You run `bastra update` yourself. **(default)** |
| `auto` | Detect + **stage** the update automatically at session start (see below). |
| `off` | No detection, no hints, no auto. |

Set it with:

```bash
bastra config get update.mode
bastra config set update.mode auto
```

The env var `BASTRA_UPDATE_CHECK=off` is a hard kill-switch that overrides the stored mode.

### Auto-update (`mode = auto`)

When auto is on, a **new** Claude Code session (`startup`/`resume` only — never mid-session) triggers a **staged** update, throttled to once per day:

1. A detached `bastra update --staged` swaps the files only (`npm i -g` / `brew upgrade` + re-register) — it does **not** restart the running daemon, so your current session is never disrupted.
2. The new code goes live on the **next daemon restart** — automatically after 30 min idle, or immediately when you restart your AI clients.
3. The session context tells you an update is being applied and to restart your clients when convenient.

This is deliberately conservative: updates are never forced onto a running daemon, and `auto` is opt-in — package-manager installs + a restart are too invasive to enable silently.

### `bastra update` — manual

`bastra update` detects how bastra was installed (Homebrew / npm-global / source checkout) and runs the matching update, re-registers every surface (idempotent), and restarts the daemon:

```bash
bastra update            # update + re-register + restart
bastra update --dry-run  # show what would happen, change nothing
bastra update --staged   # swap files only, no restart (what auto-mode uses)
```

---

### Assistant-link launcher migration on main

The next code after 1.1.8 migrates an already managed macOS assistant-link launcher at its first new daemon start, including upgrades performed by an older updater. Staged updates wait for that restart. It preserves the system socket job, hosts and browser settings and changes no vault files. Interrupted migration resumes on a later start. The original launcher/runtime state is retained in `~/.bastra/assistant-address/protocol-1-backup.json`; old pinned code stays available. For a deliberate downgrade, restore the old installation first, then the backup's `launcher` text to `launch.sh`. This backup does not undo later setup, removal, hosts or browser changes. Diagnose with `bastra address status`; explicit repair uses `bastra address setup --yes`. See the [usage guide](https://github.com/n0mad-ai/bastra-recall/blob/main/docs/USAGE.md).

### Assistant link: bounded socket helpers

New confirmed macOS address setups use one persistent `Wait=true` job per loopback family. Each launcher replaces itself with Node; launchd admits at most one process per job before any launcher runs. The pair has two managed helper processes, with eight active connections per family; extra connections receive 503 and `Retry-After`. The fixture tests cover real inherited listeners, parallel requests, overload, retirement and the two-job rollback. They do not certify native launchd activation.

Existing root `Wait=false` installations remain compatible and can still start shells outside the Node-slot limit. A daemon/runtime update alone does not change that system configuration. After reviewing the system change, use `bastra address setup <name> --yes` to migrate. `bastra address status` reports `processBound` only when both job files and loaded jobs are confirmed; `processBoundUpgrade` names the migration command otherwise. Before downgrading after this migration, remove both jobs with the current version, then install and configure the earlier version, which does not know the IPv6 companion.

### After updating to 1.1.0

Re-run `bastra install claude-code` / `bastra install codex` if the new save-notice matcher is missing; [[Doctor]] distinguishes this from broken recall hooks. Trust the Codex write-tool hook in `/hooks`. [[Model Recommendations]] describes the local text-model question: `switch`, `later` (seven days) or `dismiss`, never an automatic switch, even in auto-update mode. Settings that exist but cannot be read are preserved; writing commands stop instead of replacing them.

[[Release Check]] explains complete publication checks. The macOS forwarder gives a managed service up to ten seconds before spawning a fallback; headless service retries back off up to thirty seconds. This adds no setting and makes no Linux managed-service claim.

## 🇩🇪 Deutsch

Bei 1.1.8 nach dem Update `bastra install claude-code` oder `bastra install codex` erneut ausführen, um die neuen Gate-/Fork-Hooks zu registrieren; Codex-Hooks wie in der Codex-Anleitung prüfen und vertrauen. Danach muss der Daemon neu gestartet sein (`bastra update` registriert Clients neu und startet ihn neu). Alte Code-Graph-Manifeste werden einmal neu gebaut. Dein Statusline-Intervall bleibt erhalten. Proaktive Aufgaben sind bis v1.2.0 standardmäßig aus; vor dem Opt-in siehe [[Proactive Tasks]].

### TL;DR

```bash
bastra                              # Status-Panel: Version, Update, Daemon, Vault
bastra update                       # jetzt aktualisieren (npm/brew) + neu registrieren + Daemon-Neustart
bastra config set update.mode auto  # freihändige Updates am Session-Start aktivieren
```

### Das Status-Panel — `bastra`

`bastra` **ohne Argument** gibt ein einmaliges Status-Panel aus:

```
┌ bastra-recall ──────────────────────┐
  version  1.1.8  ✓ up to date
  update   mode: notify
  daemon   ✓ running (port 6723)
  vault    191 memories
└─────────────────────────────────────┘
  bastra help                       all commands
  bastra config set update.mode …   notify | auto | off
```

Es fragt `/health` des lokalen Daemons nach Live-Version, Vault-Größe und Update-Status ab. Läuft der Daemon nicht, fällt es auf die installierte Paketversion zurück und sagt das. Zum Stöbern, Suchen und Pflegen öffnest du die enthaltene lokale [[Vault Map]] mit `bastra map`. Die native Mac-App ist ein separates Projekt in Entwicklung.

### Update-Erkennung

Beim Start prüft der Daemon **einmal pro 24 h** den neuesten GitHub-Release (gecacht in `~/.bastra/update-check.json`) und vergleicht ihn mit der laufenden Version. Das Ergebnis erscheint an drei Stellen:

- in `/health` als `update_available`,
- als dezenter Einzeiler nach jedem `bastra`-Befehl (max. 1×/Tag),
- als `<bastra-update>`-Block im Claude-Code-SessionStart-Kontext, damit der Assistent es erwähnen kann.

Der GitHub-Aufruf ist unauthentifiziert und fehlertolerant — offline oder rate-limited fällt er auf den Cache zurück und blockiert nie etwas.

### `update.mode` — drei Modi

Gespeichert in `~/.bastra/cli-settings.json` (getrennt von der `config.json` der Mac App). Default: `notify`.

| Modus | Verhalten |
|---|---|
| `notify` | Erkennen + Hinweise zeigen. Du führst `bastra update` selbst aus. **(Default)** |
| `auto` | Erkennen + Update am Session-Start automatisch **stagen** (siehe unten). |
| `off` | Keine Erkennung, keine Hinweise, kein Auto. |

Setzen mit:

```bash
bastra config get update.mode
bastra config set update.mode auto
```

Die Umgebungsvariable `BASTRA_UPDATE_CHECK=off` ist ein harter Kill-Switch, der den gespeicherten Modus übersteuert.

### Auto-Update (`mode = auto`)

Ist Auto aktiv, löst eine **neue** Claude-Code-Session (nur `startup`/`resume` — nie mitten in einer Session) ein **gestagetes** Update aus, gedrosselt auf 1×/Tag:

1. Ein detached `bastra update --staged` tauscht nur die Dateien (`npm i -g` / `brew upgrade` + neu registrieren) — es startet den laufenden Daemon **nicht** neu, deine aktuelle Session wird also nie gestört.
2. Der neue Code wird beim **nächsten Daemon-Neustart** aktiv — automatisch nach 30 min Leerlauf, oder sofort, wenn du deine AI-Clients neu startest.
3. Der Session-Kontext teilt dir mit, dass ein Update angewendet wird und du deine Clients bei Gelegenheit neu starten sollst.

Bewusst konservativ: Updates werden einem laufenden Daemon nie aufgezwungen, und `auto` ist Opt-in — Paketmanager-Installs + Neustart sind zu invasiv, um sie still zu aktivieren.

### `bastra update` — manuell

`bastra update` erkennt, wie bastra installiert wurde (Homebrew / npm-global / Source-Checkout), führt das passende Update aus, registriert alle Surfaces neu (idempotent) und startet den Daemon neu:

```bash
bastra update            # Update + neu registrieren + Neustart
bastra update --dry-run  # zeigt, was passieren würde, ändert nichts
bastra update --staged   # nur Dateien tauschen, kein Neustart (was Auto-Mode nutzt)
```

### Launcher-Migration des Assistenten-Links auf main

Der nächste Code nach 1.1.8 migriert einen bereits verwalteten macOS-Assistenten-Launcher beim ersten Start des neuen Daemons, auch nach einem Update durch einen älteren Updater. Gestufte Updates warten auf diesen Neustart. Systemdienst, Hosts und Browser-Einstellungen bleiben erhalten; Vault-Dateien ändern sich nicht. Abgebrochene Migrationen werden beim späteren Start fortgesetzt. Alter Launcher und Laufzeitstand bleiben in `~/.bastra/assistant-address/protocol-1-backup.json` erhalten, ebenso der alte gepinnte Code. Für eine bewusste Rückkehr zuerst die alte Installation wiederherstellen, danach den `launcher`-Text der Sicherung nach `launch.sh` schreiben. Die Sicherung nimmt keine späteren Einrichtungs-, Entfernungs-, Hosts- oder Browser-Änderungen zurück. `bastra address status` dient zur Diagnose; `bastra address setup --yes` repariert auf ausdrücklichen Aufruf. Siehe [Nutzungshandbuch](https://github.com/n0mad-ai/bastra-recall/blob/main/docs/USAGE.md).

### Assistenten-Link: begrenzte Socket-Helfer

Neue bestätigte Mac-Adresseinrichtungen verwenden je Loopback-Familie einen dauerhaften `Wait=true`-Job. Der Launcher ersetzt sich durch Node; launchd lässt je Job höchstens einen Prozess zu, bevor der Launcher läuft. Das Paar hat zwei verwaltete Helferprozesse und je Familie acht aktive Verbindungen; weitere erhalten 503 und `Retry-After`. Die Fixtures prüfen echte geerbte Listener, parallele Anfragen, Überlastung, Retirement und die gemeinsame Rücknahme beider Jobs. Sie zertifizieren keine native launchd-Aktivierung.

Bestehende Root-`Wait=false`-Einrichtungen bleiben kompatibel und können weiterhin Shells außerhalb der Node-Platzgrenze starten. Ein Daemon-/Laufzeitupdate ändert diese Systemkonfiguration nicht. Nach Prüfung der Systemänderung migriert `bastra address setup <name> --yes` die Einrichtung. `bastra address status` meldet `processBound` nur bei bestätigten Dateien und geladenen Jobs beider Familien; andernfalls nennt `processBoundUpgrade` den Migrationsbefehl. Nach dieser Migration vor einem Downgrade beide Jobs mit der aktuellen Version entfernen und dann die frühere Version installieren/einrichten; sie kennt den IPv6-Begleiter nicht.

### Nach dem Update auf 1.1.0

Führe `bastra install claude-code` / `bastra install codex` erneut aus, wenn der neue Speicherhinweis-Matcher fehlt; [[Doctor]] trennt das von defekten Recall-Hooks. Bestätige in Codex den Schreib-Tool-Hook in `/hooks`. [[Model Recommendations]] erklärt die Frage zum lokalen Textmodell: `switch`, `later` (sieben Tage) oder `dismiss`, nie eine automatische Umstellung, auch nicht im Auto-Update-Modus. Vorhandene unlesbare Einstellungen bleiben erhalten; schreibende Befehle brechen ab, statt sie zu ersetzen.

[[Release Check]] erklärt vollständige Veröffentlichungsprüfungen. Der macOS-Forwarder gibt einem verwalteten Dienst bis zu zehn Sekunden vor einem Fallback-Start; Headless-Dienstversuche warten zunehmend bis dreißig Sekunden. Das führt keinen Schalter ein und behauptet keine verwaltete Linux-Dienstunterstützung.
