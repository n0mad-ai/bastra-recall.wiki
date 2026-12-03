# Updating / Aktualisieren

> How Bastra Recall detects new releases, how to update, and the opt-in auto-update.
> Wie Bastra Recall neue Releases erkennt, wie man aktualisiert, und das Opt-in-Auto-Update.

[English](#english) · [Deutsch](#deutsch)

## English

### Updating to 1.2.0

1. When updating specifically to 1.2.0, check that `node --version` shows **22.22 or newer** (supported range 22.22 to 26). Check the 1.3.0 requirements below before installing the latest release.
2. Run `bastra update`. It installs the new version, registers the hooks for Claude Code and Codex itself and restarts the background service. You do not need to run `bastra install claude-code` or `bastra install codex` again.
3. Restart your AI clients.
4. If you keep local patches (`bastra patches`): run `bastra patches status`. 1.2.0 reformats the source code once, so a patch can conflict; recreate it on the new code.

**Installed with `npm install -g bastra-recall` and coming from 1.1.8 or older?** The update is run by the version you have, and up to 1.1.8 it tried the wrong npm package. `bastra update` and the automatic update then stop with an error and change nothing. Update once by hand, then let the new version finish:

```bash
npm install -g bastra-recall@latest
bastra update
```

The second command runs the newly installed release and does the re-registration and restart. From 1.2.0 on, `bastra update` handles this install itself. Homebrew installs (including the macOS installer) and `npm install -g @bastra-recall/daemon` installs just run `bastra update`.

What changes with 1.2.0: [[Proactive Tasks]] are on by default (an explicit earlier opt-out stays), local state moves once into the [[Local App Database]], and the [[Web UI]] is the new UI v2 (on macOS on by default, on Linux off until you switch it on). See the [changelog](https://github.com/n0mad-ai/bastra-recall/blob/main/CHANGELOG.md).

### Updating to 1.3.0

Once 1.3.0 is published, check that Node is at least 24.16, run `bastra update`, then restart your AI clients. A normal update refreshes their registrations. If Recall’s Claude Code Stop hook is registered, the update adds its PreCompact companion. A fresh registration uses `bastra install claude-code`. Reopen each running cmux live panel to load its new code. On Linux, hook state defaults to `~/.bastra/hook-state`; an existing `BASTRA_HOOK_STATE_DIR` still takes precedence.

Bastra Commons was removed. Its commands, setting and recipe lookup are gone. Your old Commons checkout stays on disk. Local learned bridges still work, and the first daemon start or a local `bastra bridges` operation can copy an eligible local pool from the former Commons folder. Updating the built-in skill removes the former `commons.md` reference by name, without comparing its content, so copy out any edits you made to it before updating. Files you added under other names stay.

`bastra bridges contribute` was removed; local learned bridges and `bastra bridges verify` stay. The scope `commons` is no longer global: memories with `scope: commons` now count as an ordinary project scope. Recall does not rewrite them; change the scope to `all-projects` if a memory should still apply everywhere.

Credential redaction now covers an unquoted multi-word value such as `password: correct horse battery staple` up to the end of the line or the next field or flag. Other text on that line after the value is redacted with it. See [[Secret Redaction]].

To return to 1.2.1, back up the report store first. The old daemon refuses to open it if any active report contains notes (including completed ones), a follow-up link or an Outdated mark. While still running 1.3.0, delete every note from the active reports you want to keep, clear all Outdated marks and remove linked follow-up reports from the active list. A follow-up link cannot be cleared in place.

### Updating to 1.2.1

1.2.1 is a security and bug-fix release. Run `bastra update`, then restart your AI clients. There is nothing to migrate and no default values change. If you are still on 1.1.8 with an `npm install -g bastra-recall` install, you still need the one-time manual command from the section above first.

### TL;DR

```bash
bastra                              # status panel: version, update, daemon, vault
bastra update                       # update now (npm/brew) + re-register + restart daemon
bastra config set update.mode auto  # opt into hands-off updates at session start
```

### The status panel — `bastra`

Running `bastra` with **no arguments** prints a one-shot status panel (shown here after updating to 1.3.0):

```
┌ bastra-recall ──────────────────────┐
  version  1.3.0  ✓ up to date
  update   mode: notify
  daemon   ✓ running (port 6723)
  vault    191 memories
└─────────────────────────────────────┘
  bastra help                       all commands
  bastra config set update.mode …   notify | auto | off
```

It probes the local daemon's `/health` for the live version, vault size and update status. If the daemon isn't running, it falls back to the installed package version and says so. For browsing, search, tasks and memory care, open the local [[Web UI]] with `bastra map`. The native Mac app is a separate project in development.

### Update detection

On startup the daemon checks the latest GitHub release **once per 24 h** (cached in `~/.bastra/update-check.json`) and compares it against the running version. The result is surfaced three ways:

- in `/health` as `update_available`,
- as a dim one-line hint after any `bastra` command (max once/day),
- as a `<bastra-update>` block in the Claude Code SessionStart context, so the assistant can mention it.

The GitHub call is unauthenticated and fail-tolerant — offline or rate-limited, it falls back to the cached result and never blocks anything.

### `update.mode` — three modes

Stored in the local settings (since 1.2.0 in the [[Local App Database]]; before that `~/.bastra/cli-settings.json`), separate from the Mac app's `config.json`. Default: `notify`. The [[Settings]] page shows it in the General group.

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

`bastra update` updates Bastra Recall the way you installed it, then registers it again with your AI clients (idempotent) and restarts the background service:

| Installed with | What `bastra update` runs |
|---|---|
| The macOS installer or `curl … \| bash` (both use Homebrew), or `brew install` | `brew upgrade bastra-recall` |
| `npm install -g bastra-recall` (the README's npm install) | `npm install -g bastra-recall@latest` |
| `npm install -g @bastra-recall/daemon` | `npm install -g @bastra-recall/daemon@latest` |
| A source checkout | nothing — run `git pull && npm ci && npm run build:deploy` yourself first; `bastra update` then checks the build and re-registers |

It tells the two npm packages apart by where it runs from. If it cannot tell (for example when started with `npx`) and npm fails, the message names both manual commands. The re-registration keeps a Stop hook you already have but adds none; a new Stop hook comes only from `bastra install`.

```bash
bastra update            # update + re-register + restart
bastra update --dry-run  # show what would happen, change nothing
bastra update --staged   # swap files only, no restart (what auto-mode uses)
```

### Assistant link: first upgrade from an older launcher (1.2.0)

Since 1.2.0, Recall migrates an already managed macOS assistant-link launcher at its first new daemon start, including upgrades performed by an older updater. Staged updates wait for that restart. It preserves the system socket job, hosts and browser settings and changes no vault files. Interrupted migration resumes on a later start. The original launcher/runtime state is retained in `~/.bastra/assistant-address/protocol-1-backup.json`; old pinned code stays available. For a deliberate downgrade, restore the old installation first, then the backup's `launcher` text to `launch.sh`. This backup does not undo later setup, removal, hosts or browser changes. Diagnose with `bastra address status`; explicit repair uses `bastra address setup --yes`. See the [usage guide](https://github.com/n0mad-ai/bastra-recall/blob/main/docs/USAGE.md).

### Assistant link: bounded socket helpers

New confirmed macOS address setups use one persistent `Wait=true` job per loopback family. Each launcher replaces itself with Node; launchd admits at most one process per job before any launcher runs. The pair has two managed helper processes, with eight active connections per family; extra connections receive 503 and `Retry-After`. The fixture tests cover real inherited listeners, parallel requests, overload, retirement and the two-job rollback. They do not certify native launchd activation.

Existing root `Wait=false` installations remain compatible and can still start shells outside the Node-slot limit. A daemon/runtime update alone does not change that system configuration. After reviewing the system change, use `bastra address setup <name> --yes` to migrate. `bastra address status` reports `processBound` only when both job files and loaded jobs are confirmed; `processBoundUpgrade` names the migration command otherwise. Before downgrading after this migration, remove both jobs with the current version, then install and configure the earlier version, which does not know the IPv6 companion.

### After updating to 1.1.0

Re-run `bastra install claude-code` / `bastra install codex` if the new save-notice matcher is missing; [[Doctor]] distinguishes this from broken recall hooks. Trust the Codex write-tool hook in `/hooks`. [[Model Recommendations]] describes the local text-model question: `switch`, `later` (seven days) or `dismiss`, never an automatic switch, even in auto-update mode. Settings that exist but cannot be read are preserved; writing commands stop instead of replacing them.

[[Release Check]] explains complete publication checks. The macOS forwarder gives a managed service up to ten seconds before spawning a fallback; headless service retries back off up to thirty seconds. This adds no setting and makes no Linux managed-service claim.

## Deutsch

### Update auf 1.2.0

1. Speziell für das Update auf 1.2.0 muss `node --version` **22.22 oder neuer** zeigen (unterstützt wurde 22.22 bis 26). Prüfe vor dem Update auf die aktuelle Version die Anforderungen für 1.3.0 unten.
2. `bastra update` ausführen. Es installiert die neue Version, registriert die Hooks für Claude Code und Codex selbst und startet den Hintergrunddienst neu. `bastra install claude-code` oder `bastra install codex` musst du nicht erneut ausführen.
3. KI-Clients neu starten.
4. Wer lokale Patches pflegt (`bastra patches`): `bastra patches status` ausführen. 1.2.0 formatiert den Quellcode einmalig um; ein Patch kann deshalb Konflikte bekommen und muss dann am neuen Code neu erstellt werden.

**Mit `npm install -g bastra-recall` installiert und von 1.1.8 oder älter kommend?** Das Update führt deine aktuelle Version aus, und bis 1.1.8 versucht sie das falsche npm-Paket. `bastra update` und das automatische Update brechen dann mit einem Fehler ab und ändern nichts. Einmal von Hand aktualisieren und danach die neue Version den Rest erledigen lassen:

```bash
npm install -g bastra-recall@latest
bastra update
```

Der zweite Befehl läuft mit der gerade installierten Version und erledigt Neuregistrierung und Neustart. Ab 1.2.0 kann `bastra update` diese Installation selbst aktualisieren. Homebrew-Installationen (auch über den macOS-Installer) und Installationen mit `npm install -g @bastra-recall/daemon` führen einfach `bastra update` aus.

Was sich mit 1.2.0 ändert: [Aufgaben](Proactive-Tasks#deutsch) sind standardmäßig an (eine ausdrückliche frühere Abschaltung bleibt), lokaler Zustand zieht einmalig in die [lokale App-Datenbank](Local-App-Database#deutsch) um, und die [Weboberfläche](Web-UI#deutsch) ist die neue UI v2 (unter macOS standardmäßig an, unter Linux aus, bis du sie einschaltest). Siehe [Changelog](https://github.com/n0mad-ai/bastra-recall/blob/main/CHANGELOG.md).

### Update auf 1.3.0

Sobald 1.3.0 veröffentlicht ist, prüfe, dass Node mindestens 24.16 ist. Führe dann `bastra update` aus und starte deine KI-Clients neu. Ein reguläres Update aktualisiert ihre Registrierungen. Ist Recalls Stop-Hook für Claude Code registriert, ergänzt das Update dessen PreCompact-Hook. Eine neue Registrierung startest du mit `bastra install claude-code`. Öffne laufende cmux-Live-Panels neu, damit sie den aktualisierten Code laden. Unter Linux liegt der Hook-Zustand standardmäßig in `~/.bastra/hook-state`. Eine Vorgabe über `BASTRA_HOOK_STATE_DIR` hat weiterhin Vorrang.

Bastra Commons wurde entfernt. Die Befehle, die Einstellung und die Rezeptsuche entfallen. Dein alter Commons-Checkout bleibt auf der Festplatte. Lokale gelernte Bridges funktionieren weiter. Der erste Start des Daemons oder ein lokaler `bastra bridges`-Vorgang kann einen passenden alten Pool aus dem früheren Commons-Ordner kopieren. Beim Aktualisieren des mitgelieferten Skills entfällt die frühere Referenz `commons.md`, erkannt am Dateinamen und ohne Vergleich des Inhalts. Kopiere eigene Änderungen daran vor dem Update heraus. Selbst hinzugefügte Dateien mit anderem Namen bleiben erhalten.

`bastra bridges contribute` wurde entfernt; lokale gelernte Bridges und `bastra bridges verify` bleiben. Der Scope `commons` gilt nicht mehr global: Memories mit `scope: commons` zählen jetzt als gewöhnlicher Projekt-Scope. Recall schreibt sie nicht um; ändere den Scope auf `all-projects`, wenn eine Memory weiter überall gelten soll.

Die Schwärzung von Zugangsdaten erfasst einen unquotierten Wert aus mehreren Wörtern wie `password: correct horse battery staple` jetzt bis zum Zeilenende oder bis zum nächsten Feld oder Flag. Weiterer Text auf dieser Zeile nach dem Wert wird mitgeschwärzt. Siehe [Schwärzung von Geheimnissen](Secret-Redaction#deutsch).

Sichere vor einer Rückkehr zu 1.2.1 den Berichtsspeicher. Der alte Daemon öffnet ihn nicht, wenn ein aktiver Bericht Anmerkungen (auch erledigte), eine Rückfrage-Verknüpfung oder eine Veraltet-Markierung enthält. Lösche noch unter 1.3.0 alle Anmerkungen aus den aktiven Berichten, die du behalten möchtest, entferne alle Veraltet-Markierungen und nimm verknüpfte Folgeberichte aus der aktiven Liste. Eine Rückfrage-Verknüpfung lässt sich im bestehenden Bericht nicht aufheben.

### Update auf 1.2.1

1.2.1 ist ein Sicherheits- und Fehlerbehebungs-Release. `bastra update` ausführen, danach die KI-Clients neu starten. Es ist nichts zu migrieren, und keine Standardwerte ändern sich. Wer noch auf 1.1.8 mit einer Installation über `npm install -g bastra-recall` ist, braucht weiter zuerst den einmaligen Handbefehl aus dem Abschnitt darüber.

### TL;DR

```bash
bastra                              # Status-Panel: Version, Update, Daemon, Vault
bastra update                       # jetzt aktualisieren (npm/brew) + neu registrieren + Daemon-Neustart
bastra config set update.mode auto  # freihändige Updates am Session-Start aktivieren
```

### Das Status-Panel — `bastra`

`bastra` **ohne Argument** gibt ein einmaliges Status-Panel aus (hier nach dem Update auf 1.3.0):

```
┌ bastra-recall ──────────────────────┐
  version  1.3.0  ✓ up to date
  update   mode: notify
  daemon   ✓ running (port 6723)
  vault    191 memories
└─────────────────────────────────────┘
  bastra help                       all commands
  bastra config set update.mode …   notify | auto | off
```

Es fragt `/health` des lokalen Daemons nach Live-Version, Vault-Größe und Update-Status ab. Läuft der Daemon nicht, fällt es auf die installierte Paketversion zurück und sagt das. Zum Stöbern, Suchen, für Aufgaben und zur Pflege öffnest du die lokale [Weboberfläche](Web-UI#deutsch) mit `bastra map`. Die native Mac-App ist ein separates Projekt in Entwicklung.

### Update-Erkennung

Beim Start prüft der Daemon **einmal pro 24 h** den neuesten GitHub-Release (gecacht in `~/.bastra/update-check.json`) und vergleicht ihn mit der laufenden Version. Das Ergebnis erscheint an drei Stellen:

- in `/health` als `update_available`,
- als dezenter Einzeiler nach jedem `bastra`-Befehl (max. 1×/Tag),
- als `<bastra-update>`-Block im Claude-Code-SessionStart-Kontext, damit der Assistent es erwähnen kann.

Der GitHub-Aufruf ist unauthentifiziert und fehlertolerant — offline oder rate-limited fällt er auf den Cache zurück und blockiert nie etwas.

### `update.mode` — drei Modi

Gespeichert in den lokalen Einstellungen (seit 1.2.0 in der [lokalen App-Datenbank](Local-App-Database#deutsch), davor `~/.bastra/cli-settings.json`), getrennt von der `config.json` der Mac App. Default: `notify`. Die [Einstellungsseite](Settings#deutsch) zeigt ihn in der Gruppe Allgemein.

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

`bastra update` aktualisiert Bastra Recall so, wie du es installiert hast, registriert es danach erneut bei deinen KI-Clients (idempotent) und startet den Hintergrunddienst neu:

| Installiert mit | Was `bastra update` ausführt |
|---|---|
| macOS-Installer oder `curl … \| bash` (beide nutzen Homebrew) oder `brew install` | `brew upgrade bastra-recall` |
| `npm install -g bastra-recall` (die npm-Installation aus der README) | `npm install -g bastra-recall@latest` |
| `npm install -g @bastra-recall/daemon` | `npm install -g @bastra-recall/daemon@latest` |
| Quellcode-Checkout | nichts — vorher selbst `git pull && npm ci && npm run build:deploy` ausführen; `bastra update` prüft danach den Build und registriert neu |

Die beiden npm-Pakete unterscheidet es daran, von wo es läuft. Kann es das nicht erkennen (etwa beim Start über `npx`) und scheitert npm, nennt die Meldung beide Befehle zum Selbstausführen. Die Neuregistrierung behält einen vorhandenen Stop-Hook, fügt aber keinen hinzu; einen neuen Stop-Hook richtet nur `bastra install` ein.

```bash
bastra update            # Update + neu registrieren + Neustart
bastra update --dry-run  # zeigt, was passieren würde, ändert nichts
bastra update --staged   # nur Dateien tauschen, kein Neustart (was Auto-Mode nutzt)
```

### Assistenten-Link: erstes Update von einem älteren Launcher (1.2.0)

Seit 1.2.0 migriert Recall einen bereits verwalteten macOS-Assistenten-Launcher beim ersten Start des neuen Daemons, auch nach einem Update durch einen älteren Updater. Gestufte Updates warten auf diesen Neustart. Systemdienst, Hosts und Browser-Einstellungen bleiben erhalten; Vault-Dateien ändern sich nicht. Abgebrochene Migrationen werden beim späteren Start fortgesetzt. Alter Launcher und Laufzeitstand bleiben in `~/.bastra/assistant-address/protocol-1-backup.json` erhalten, ebenso der alte gepinnte Code. Für eine bewusste Rückkehr zuerst die alte Installation wiederherstellen, danach den `launcher`-Text der Sicherung nach `launch.sh` schreiben. Die Sicherung nimmt keine späteren Einrichtungs-, Entfernungs-, Hosts- oder Browser-Änderungen zurück. `bastra address status` dient zur Diagnose; `bastra address setup --yes` repariert auf ausdrücklichen Aufruf. Siehe [Nutzungshandbuch](https://github.com/n0mad-ai/bastra-recall/blob/main/docs/USAGE.md).

### Assistenten-Link: begrenzte Socket-Helfer

Neue bestätigte Mac-Adresseinrichtungen verwenden je Loopback-Familie einen dauerhaften `Wait=true`-Job. Der Launcher ersetzt sich durch Node; launchd lässt je Job höchstens einen Prozess zu, bevor der Launcher läuft. Das Paar hat zwei verwaltete Helferprozesse und je Familie acht aktive Verbindungen; weitere erhalten 503 und `Retry-After`. Die Fixtures prüfen echte geerbte Listener, parallele Anfragen, Überlastung, Retirement und die gemeinsame Rücknahme beider Jobs. Sie zertifizieren keine native launchd-Aktivierung.

Bestehende Root-`Wait=false`-Einrichtungen bleiben kompatibel und können weiterhin Shells außerhalb der Node-Platzgrenze starten. Ein Daemon-/Laufzeitupdate ändert diese Systemkonfiguration nicht. Nach Prüfung der Systemänderung migriert `bastra address setup <name> --yes` die Einrichtung. `bastra address status` meldet `processBound` nur bei bestätigten Dateien und geladenen Jobs beider Familien; andernfalls nennt `processBoundUpgrade` den Migrationsbefehl. Nach dieser Migration vor einem Downgrade beide Jobs mit der aktuellen Version entfernen und dann die frühere Version installieren/einrichten; sie kennt den IPv6-Begleiter nicht.

### Nach dem Update auf 1.1.0

Führe `bastra install claude-code` / `bastra install codex` erneut aus, wenn der neue Speicherhinweis-Matcher fehlt; [[Doctor]] trennt das von defekten Recall-Hooks. Bestätige in Codex den Schreib-Tool-Hook in `/hooks`. [[Model Recommendations]] erklärt die Frage zum lokalen Textmodell: `switch`, `later` (sieben Tage) oder `dismiss`, nie eine automatische Umstellung, auch nicht im Auto-Update-Modus. Vorhandene unlesbare Einstellungen bleiben erhalten; schreibende Befehle brechen ab, statt sie zu ersetzen.

[[Release Check]] erklärt vollständige Veröffentlichungsprüfungen. Der macOS-Forwarder gibt einem verwalteten Dienst bis zu zehn Sekunden vor einem Fallback-Start; Headless-Dienstversuche warten zunehmend bis dreißig Sekunden. Das führt keinen Schalter ein und behauptet keine verwaltete Linux-Dienstunterstützung.
