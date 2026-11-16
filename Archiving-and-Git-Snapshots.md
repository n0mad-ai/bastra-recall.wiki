# Archiving rm and Git snapshots / Archivierendes rm und Git-Schnappschüsse

[English](#english) · [Deutsch](#deutsch)

## English

An optional safety path for **Claude Code Bash**, off by default. Eligible deletes move to an archive; supported Git commands preserve the work they discard before running. The receipt says what was saved and how to restore it. The archive and Git-snapshot feature were designed and implemented by [@zzallirog](https://github.com/zzallirog).

### Enable and disable

```bash
bastra config set archive.enabled on
bastra config set archive.enabled off
bastra archive list
bastra archive restore <path-or-ref>
bastra archive reconcile --yes
```

`BASTRA_RM_ARCHIVES=1` in the daemon environment enables the same opt-in; the environment wins over stored settings. Re-run `bastra install` once to add the Claude Code client marker; Doctor warns if it is missing. With the opt-in on, `BASTRA_RM_SHIM=0` leaves out rm archiving and `BASTRA_GIT_SHIM=0` leaves out Git snapshots. A command requiring both shims is not rewritten if either is off. A host with its own archiving rm can use `BASTRA_RM_ARCHIVES=host` for receipt text without rewriting.

### Archiving rm

For eligible rm-only commands (optionally with supported cd/Git acts), the hook puts Bastra's shim before rm and allows the reversible form. Targets move to `~/.bastra/archive`; `BASTRA_ARCHIVE_DIR` sets another archive directory. It must belong to your own user. If it is yours but open to others, Recall closes it to you alone and uses it. Recall does not use a directory or link that belongs to another account, or a directory that directly holds a link or an entry of another account (this also covers a link you made there yourself). Then nothing is archived and nothing is removed, and the message names the entry; move it out of the archive directory to use the archive again. Temporary directories are really removed. Root, home and system directories are refused. Mixed commands, file-writing redirection, sudo/absolute/remote rm, rm/PATH redefinitions and unsupported forms keep the safety warning. User permission rules still apply.

Default retention is one day for junk, two for Git-tracked and other user entries; `archive.retain` / `BASTRA_ARCHIVE_RETAIN` control user retention. The daemon checks expiry hourly. Limits:

| Command | Default | Environment override |
|---|---|---|
| `bastra config set archive.cap 5GB` | 10 GB total | `BASTRA_ARCHIVE_CAP` |
| `bastra config set archive.max-item 2GB` | no individual target limit; `off` removes a stored limit | `BASTRA_ARCHIVE_MAX_ITEM` |

Eviction removes junk first, then Git-backed items, and never a user entry younger than user retention. An oversized target stays in place: it is neither archived nor deleted, and rm fails with the limit and ways out. Temp targets remain real deletions. Doctor shows effective limits while enabled.

### Git snapshots

| Command | Preserved work |
|---|---|
| `git clean -f…` | The exact paths listed by the equivalent dry run move to the archive |
| `git reset --hard` | Uncommitted tracked changes, including the index, pinned as a snapshot |
| `git checkout [<tree>] -- <paths>` / `git restore …` | Work the path operation discards, including index changes where applicable |
| `git branch -D` | Each deleted branch tip |
| `git stash drop` / `git stash clear` | Each discarded stash commit |

Untracked files a supported operation would overwrite are archived first. Receipts name refs under `refs/bastra-archive/` and their restore commands; `bastra archive restore <ref-or-sha>` runs the recorded supported restore shape. The ordinary stash list is unchanged by snapshot creation. Pins appear in `git log --all` until retention cleanup; **`git push --mirror` would publish them**.

### Known limits

- Archiving is a move and frees no space on a full disk: it refuses with ENOSPC. On another volume, targets use `<mount>/.bastra-archive` there or are refused if no archive can be made.
- Restore never silently overwrites a collision. Restore a parent before a nested child; receipts use resolved paths when a symlink spelling no longer exists.
- Git operations are refused when repository hooks/config would execute extra code, objects would be fetched by a partial clone, or no safe snapshot can hold the changes (for example an unmerged index, recursive submodules or special index flags). Git 2.26+ is needed. Unsupported flags, environment/command overrides, mixed or background commands stay outside the allow path.
- Snapshots during a merge/rebase/cherry-pick are refused. Ordinary branch switching and unrelated Git commands are not granted an allow by this feature. Other clients, including Codex, keep the existing safety path. There is no MCP file-restore tool.

[Full command boundaries, refusal cases and restoration guide](https://github.com/n0mad-ai/bastra-recall/blob/main/docs/archiving-rm-and-git-snapshots.md).

## Deutsch

Ein optionaler Schutzweg für **Claude Code Bash**, standardmäßig aus. Geeignete Löschvorgänge verschieben Dateien ins Archiv; unterstützte Git-Befehle erhalten zuerst die Arbeit, die sie verwerfen. Der Beleg sagt, was gesichert wurde und wie du es wiederherstellst. Archivierung und Git-Schnappschüsse wurden von [@zzallirog](https://github.com/zzallirog) entworfen und implementiert.

### Ein- und ausschalten

```bash
bastra config set archive.enabled on
bastra config set archive.enabled off
bastra archive list
bastra archive restore <path-or-ref>
bastra archive reconcile --yes
```

`BASTRA_RM_ARCHIVES=1` in der Daemon-Umgebung aktiviert dasselbe Opt-in; die Umgebung gewinnt vor gespeicherten Einstellungen. Führe `bastra install` einmal erneut aus, um den Claude-Code-Client-Marker hinzuzufügen; Doctor warnt, wenn er fehlt. Bei aktivem Opt-in lässt `BASTRA_RM_SHIM=0` die rm-Archivierung aus und `BASTRA_GIT_SHIM=0` die Git-Schnappschüsse. Ein Befehl, der beide Shims braucht, wird bei einem ausgeschalteten nicht umgeschrieben. Ein Host mit eigenem archivierendem rm kann `BASTRA_RM_ARCHIVES=host` für Belegtext ohne Umschreiben nutzen.

### Archivierendes rm

Bei geeigneten rm-only-Befehlen (optional mit unterstützten cd-/Git-Aktionen) setzt der Hook Bastras Shim vor rm und erlaubt die rückgängig machbare Form. Ziele wandern nach `~/.bastra/archive`; `BASTRA_ARCHIVE_DIR` legt ein anderes Archivverzeichnis fest. Es muss dem eigenen Benutzer gehören. Gehört es dir, ist aber für andere offen, schließt Recall es für dich allein und nutzt es. Nicht genutzt wird ein Verzeichnis oder Link, das einem anderen Konto gehört, oder ein Verzeichnis, in dem direkt ein Link oder ein Eintrag eines anderen Kontos liegt (das gilt auch für einen Link, den du selbst dort angelegt hast). Dann wird nichts archiviert und nichts gelöscht, und die Meldung nennt den Eintrag; verschiebe ihn aus dem Archivverzeichnis, um das Archiv wieder zu nutzen. Temporäre Ordner werden tatsächlich entfernt. Root-, Home- und Systemordner werden verweigert. Gemischte Befehle, dateischreibende Umleitungen, sudo/absolutes/entferntes rm, rm-/PATH-Umdefinitionen und nicht unterstützte Formen behalten die Sicherheitswarnung. Nutzerberechtigungsregeln gelten weiterhin.

Standardaufbewahrung ist ein Tag für Junk, zwei für Git-getrackte und andere Nutzereinträge; `archive.retain` / `BASTRA_ARCHIVE_RETAIN` steuern Nutzeraufbewahrung. Der Daemon prüft Ablauf stündlich. Grenzen:

| Befehl | Standard | Umgebungs-Override |
|---|---|---|
| `bastra config set archive.cap 5GB` | 10 GB insgesamt | `BASTRA_ARCHIVE_CAP` |
| `bastra config set archive.max-item 2GB` | keine Einzelzielgrenze; `off` entfernt eine gespeicherte Grenze | `BASTRA_ARCHIVE_MAX_ITEM` |

Verdrängung entfernt zuerst Junk, dann Git-abgesicherte Einträge, nie einen Nutzereintrag jünger als die Nutzeraufbewahrung. Ein übergroßes Ziel bleibt liegen: Es wird weder archiviert noch gelöscht; rm scheitert mit Grenze und Auswegen. Temporäre Ziele bleiben echte Löschungen. Doctor zeigt bei aktivem Archiv die wirksamen Grenzen.

### Git-Schnappschüsse

| Befehl | Erhaltene Arbeit |
|---|---|
| `git clean -f…` | Genau die Pfade des entsprechenden Dry-run wandern ins Archiv |
| `git reset --hard` | Uncommittete getrackte Änderungen einschließlich Index, als Schnappschuss gepinnt |
| `git checkout [<tree>] -- <paths>` / `git restore …` | Verworfenes der Pfadoperation, gegebenenfalls einschließlich Indexänderungen |
| `git branch -D` | Spitze jedes gelöschten Branches |
| `git stash drop` / `git stash clear` | Jeder verworfene Stash-Commit |

Ungetrackte Dateien, die eine unterstützte Operation überschreiben würde, werden zuerst archiviert. Belege nennen Refs unter `refs/bastra-archive/` und ihre Wiederherstellungsbefehle; `bastra archive restore <ref-or-sha>` führt die vermerkte unterstützte Form aus. Die gewöhnliche Stash-Liste bleibt durch Schnappschusserstellung unverändert. Pins erscheinen bis zur Retention-Bereinigung in `git log --all`; **`git push --mirror` würde sie veröffentlichen**.

### Bekannte Grenzen

- Archivierung ist Verschieben und schafft auf voller Platte keinen Platz: Sie verweigert mit ENOSPC. Auf einem anderen Volume nutzen Ziele dort `<mount>/.bastra-archive` oder werden verweigert, wenn kein Archiv angelegt werden kann.
- Wiederherstellung überschreibt Kollisionen nie still. Stelle einen Elternordner vor einem verschachtelten Kind wieder her; Belege nutzen aufgelöste Pfade, wenn eine Symlink-Schreibweise nicht mehr existiert.
- Git-Aktionen werden verweigert, wenn Repository-Hooks/-Konfiguration zusätzlichen Code ausführen würden, ein Partial Clone Objekte nachladen würde oder kein sicherer Schnappschuss die Änderungen halten kann (etwa ungemergter Index, rekursive Submodule oder besondere Indexflags). Git 2.26+ ist nötig. Nicht unterstützte Flags, Umgebungs-/Befehls-Overrides, gemischte oder Hintergrundbefehle bleiben außerhalb des Allow-Wegs.
- Schnappschüsse während Merge/Rebase/Cherry-pick werden verweigert. Gewöhnlicher Branch-Wechsel und andere Git-Befehle erhalten durch diese Funktion kein Allow. Andere Clients einschließlich Codex behalten den vorhandenen Schutzweg. Es gibt kein MCP-Dateiwiederherstellungswerkzeug.

[Vollständige Befehlsgrenzen, Verweigerungen und Wiederherstellung](https://github.com/n0mad-ai/bastra-recall/blob/main/docs/archiving-rm-and-git-snapshots.md#deutsch).
