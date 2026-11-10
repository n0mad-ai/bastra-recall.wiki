# Pending suggestions / Weitergereichte Vorschläge

[English](#english) · [Deutsch](#deutsch)

## English

The pending relay carries unsaved suggestions into a later session; it never saves a vault note. Claude Code can receive a Stop suggestion in the same turn (`<save-eval-now>`), once per heuristic per session; Codex, missing session IDs and `BASTRA_STOP_SAME_TURN=0` keep the relay path.

**Recency** is delivered once at the next SessionStart and expires after seven days. **Trends** can be presented for their configured number of session starts, then retire. Taxonomy drift returns when a new cluster appears or a cluster has doubled since retirement, not on every count change. Retired entries do not occupy the trends cap.

The Stop hook books a session; after 30 quiet minutes the daemon reads its transcript and offers up to three unsaved user quotes. Claude Code's SessionEnd can make a finished session eligible at the next pass. Codex keeps the idle rule. Injected harness turns are excluded, and vault duplicates are checked. Unreadable transcripts are logged as skipped, not empty successful sessions. `bastra logs --stats` reports harvest counts and the observable later-save rate. See [[Local Drafts]] for the separate local capture/review path.

### Explicit rejection of a save proposal

Stop save proposals carry a stable `proposal_id` based on the complete proposal evidence and project. Only when the user explicitly rejects that proposal does the agent call `review_save_suggestion({id, decision:"reject", write_origin:"user-directed", evidence:"<explicit user rejection>"})`. The HTTP equivalent is `POST /api/v1/review_save_suggestion` with the same JSON and the normal project/authentication headers. CLI: `bastra suggestions reject <proposal_id> user-directed "<explicit user rejection>"`.

This suppresses only that exact proposal in that project, including a later re-enqueue and a proposal already waiting in the relay. Other proposals retain their strength. Silence, not saving, or the agent deciding a hint is unhelpful never count as rejection. No user-text rejection detector or category weighting is added; binding rules remain unaffected. The agent attests the user's instruction; this does not independently authenticate it. Proposals without a confidently identified project have no project dismissal control.

After the user asks to restore the proposal, call the same tool with `decision:"reset"` and `write_origin:"user-directed"`, or run `bastra suggestions reset <proposal_id> user-directed`. Reset permits future delivery; it does not replay consumed relay entries or reset the existing once-per-session delivery limit. Decision state stores only the project, proposal hash and suppression flag in the local app database; the rejection quote and full proposal evidence are not retained there. These decisions are separate from local draft rejection and `bastra drafts purge`.

### Controls and privacy

- `BASTRA_PENDING_RELAY=0` stops all shared relay writers and delivery without reading or deleting retained rows.
- `BASTRA_SESSION_HARVEST=0` stops harvest booking/capture/background work and new harvest writes; `BASTRA_DRAFT_HINTS=0` stops the separate hint band. Restart the daemon after environment changes.
- `bastra drafts purge` clears drafts, vectors, decision receipts and relay even if delivery is off. It validates the relay before deleting drafts, preserves unreadable/invalid files and reports failure. An empty file is accepted; failed draft deletion leaves the relay unchanged. It does not clear harvest queue, optional training capture or promoted notes. Stop capture first to prevent new entries.

Since 1.1.0 recognizable credentials are redacted before relay storage/delivery and legacy rows on ordinary writes; files use 0600. Vault duplicate comparisons still see original quotes. Busy hook reads skip immediately; Stop writes defer contention to daemon background work. Existing unreadable or non-array relay files are preserved with a text-free warning; only a missing file starts an empty relay. Redaction is heuristic; see [[Secret Redaction]] and [[Privacy]]. The quote reaches the assistant and its cloud provider when applicable.

On current main, relay records use the [[Local App Database]]. Migration-time `.pre-db` originals and database backups are retained for rollback; clearing live relay records does not erase those recovery artifacts.

## Deutsch

Der Pending-Relay reicht ungespeicherte Vorschläge an eine spätere Sitzung weiter; er speichert nie eine Vault-Notiz. Claude Code kann einen Stop-Vorschlag im selben Turn erhalten (`<save-eval-now>`), einmal pro Heuristik und Sitzung; Codex, fehlende Sitzungs-IDs und `BASTRA_STOP_SAME_TURN=0` bleiben beim Relay-Weg.

**Recency** wird einmal beim nächsten SessionStart geliefert und verfällt nach sieben Tagen. **Trends** können für ihre konfigurierte Zahl an Sitzungsstarts erscheinen und gehen danach in Ruhestand. Taxonomie-Drift kehrt zurück, wenn ein neuer Cluster entsteht oder ein Cluster seit dem Ruhestand doppelt so groß geworden ist, nicht bei jeder Zähländerung. Ruhende Einträge belegen keinen Platz im Trends-Cap.

Der Stop-Hook merkt eine Sitzung vor; nach 30 ruhigen Minuten liest der Daemon ihr Transkript und bietet bis zu drei ungespeicherte Nutzerzitate an. Claude Codes SessionEnd kann eine abgeschlossene Sitzung beim nächsten Durchlauf qualifizieren. Codex bleibt bei der Leerlaufregel. Eingeschleuste Harness-Turns werden ausgeschlossen, Vault-Dubletten geprüft. Unlesbare Transkripte gelten im Log als übersprungen, nicht als erfolgreich gelesene leere Sitzungen. `bastra logs --stats` zeigt Harvest-Zahlen und die beobachtbare spätere Speicherrate. [[Local Drafts]] erklärt den separaten lokalen Capture-/Prüfweg.

### Ausdrückliche Ablehnung eines Speichervorschlags

Stop-Speichervorschläge tragen eine stabile `proposal_id` aus vollständigem Vorschlagsbeleg und Projekt. Erst wenn der Nutzer genau diesen Vorschlag ausdrücklich ablehnt, ruft der Agent `review_save_suggestion({id, decision:"reject", write_origin:"user-directed", evidence:"<ausdrückliche Ablehnung des Nutzers>"})` auf. HTTP: `POST /api/v1/review_save_suggestion` mit demselben JSON und den üblichen Projekt-/Authentifizierungsheadern. CLI: `bastra suggestions reject <proposal_id> user-directed "<ausdrückliche Ablehnung des Nutzers>"`.

Nur genau dieser Vorschlag wird in diesem Projekt ausgeblendet, auch beim erneuten Einstellen oder wenn er bereits im Relay wartet. Andere Hinweise behalten ihre Stärke. Schweigen, Nicht-Speichern oder die Einschätzung des Agenten zählen nie als Ablehnung. Es kommen weder Wortlauterkennung für Ablehnungen noch Kategoriegewichte hinzu; verbindliche Regeln bleiben unberührt. Der Agent bezeugt die Nutzeranweisung; sie wird dadurch nicht unabhängig authentifiziert. Ohne zuverlässig erkanntes Projekt gibt es keine projektbezogene Ablehnungssteuerung.

Auf Wunsch des Nutzers stellt dasselbe Werkzeug mit `decision:"reset"` und `write_origin:"user-directed"` den Vorschlag wieder frei; alternativ `bastra suggestions reset <proposal_id> user-directed`. Das erlaubt künftige Zustellung, spielt aber keine verbrauchten Relay-Einträge erneut ab und setzt die bestehende Zustellgrenze pro Sitzung nicht zurück. In der lokalen App-Datenbank stehen nur Projekt, Vorschlagshash und Ausblendestatus; Ablehnungszitat und vollständiger Vorschlagsbeleg werden dort nicht gespeichert. Diese Entscheidungen sind von der Ablehnung lokaler Entwürfe und `bastra drafts purge` getrennt.

### Steuerung und Datenschutz

- `BASTRA_PENDING_RELAY=0` stoppt alle gemeinsamen Relay-Schreiber und die Lieferung, ohne bestehende Zeilen zu lesen oder zu löschen.
- `BASTRA_SESSION_HARVEST=0` stoppt Harvest-Vormerken/Capture/Hintergrundarbeit und neue Harvest-Schreibvorgänge; `BASTRA_DRAFT_HINTS=0` stoppt das getrennte Hinweisband. Nach Umgebungsänderungen den Daemon neu starten.
- `bastra drafts purge` leert Entwürfe, Vektoren, Entscheidungsbelege und Relay auch bei abgeschalteter Lieferung. Es validiert den Relay vor dem Löschen der Entwürfe, erhält unlesbare/ungültige Dateien und meldet Fehler. Eine leere Datei ist erlaubt; fehlgeschlagenes Entwurflöschen lässt den Relay unverändert. Harvest-Queue, optionale Trainingsaufzeichnung und beförderte Notizen bleiben bestehen. Capture zuerst stoppen, um neue Einträge zu verhindern.

Seit 1.1.0 werden erkennbare Zugangsdaten vor Relay-Speicherung/Lieferung und bei gewöhnlichen Schreibvorgängen in alten Zeilen geschwärzt; Dateien haben 0600. Vault-Dublettenvergleiche sehen weiterhin Originalzitate. Beschäftigte Hook-Lesungen überspringen sofort; Stop-Schreibvorgänge überlassen Lock-Konflikte dem Daemon-Hintergrund. Vorhandene unlesbare Relay-Dateien oder Nicht-Array-Inhalte bleiben mit einer textfreien Warnung erhalten; nur eine fehlende Datei startet einen leeren Relay. Schwärzung ist heuristisch; siehe [[Secret Redaction]] und [[Privacy]]. Das Zitat erreicht den Assistenten und gegebenenfalls dessen Cloud-Anbieter.

Auf dem aktuellen main liegen Relay-Datensätze in der [[lokalen App-Datenbank|Local App Database]]. Originale vom Umzug (`.pre-db`) und Datenbanksicherungen bleiben für den Rückweg erhalten; Leeren aktueller Relay-Datensätze entfernt diese Wiederherstellungsdateien nicht.
