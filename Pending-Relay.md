# Pending suggestions / Weitergereichte Vorschläge

[English](#english) · [Deutsch](#deutsch)

## English

In Claude Code, a Stop save suggestion can appear in the turn that generated it. In Codex, it can appear on the next prompt of the same conversation. Each kind of suggestion is delivered once per session. Recall reserves space for the active conventions and other prompt context first. If the advice does not fit, Recall holds it for a later prompt in that conversation. `BASTRA_STOP_SAME_TURN=0` disables the Stop suggestion path on both clients.

Session start delivers eligible Curator notices through the pending relay. Save suggestions, harvest quotes and topic-drift notices no longer arrive at session start.

**Recency** is delivered once at the next SessionStart and expires after seven days. **Trends** can be presented for their configured number of session starts, then retire. Taxonomy drift returns when a new cluster appears or a cluster has doubled since retirement, not on every count change. Retired entries do not occupy the trends cap.

The Stop hook books a session for harvesting from its transcript. Eligible unconfirmed drafts can surface on a later search. Claude Code can also harvest reviewed misses before compaction. See [[Local Drafts]] for local capture and review controls.

### Explicit rejection of a save proposal

Stop save proposals carry a stable `proposal_id` based on the complete proposal evidence and project. Only when the user explicitly rejects that proposal does the agent call `review_save_suggestion({id, decision:"reject", write_origin:"user-directed", evidence:"<explicit user rejection>"})`. The HTTP equivalent is `POST /api/v1/review_save_suggestion` with the same JSON and the normal project/authentication headers. CLI: `bastra suggestions reject <proposal_id> user-directed "<explicit user rejection>"`.

This suppresses only that exact proposal in that project, including a proposed reminder that has yet to appear. Other proposals retain their strength. Silence, not saving, or the agent deciding a hint is unhelpful never count as rejection. No user-text rejection detector or category weighting is added; binding rules remain unaffected. The agent attests the user's instruction; this does not independently authenticate it. Proposals without a confidently identified project have no project dismissal control.

After the user asks to restore the proposal, call the same tool with `decision:"reset"` and `write_origin:"user-directed"`, or run `bastra suggestions reset <proposal_id> user-directed`. Reset permits future delivery; the once-per-session delivery limit still applies. Decision state stores only the project, proposal hash and suppression flag in the local app database; the rejection quote and full proposal evidence are not retained there. These decisions are separate from local draft rejection and `bastra drafts purge`.

### Controls and privacy

- `BASTRA_PENDING_RELAY=0` stops all shared relay writers and delivery without reading or deleting retained rows.
- `BASTRA_SESSION_HARVEST=0` stops harvest booking/capture/background work and new harvest writes; `BASTRA_DRAFT_HINTS=0` stops the separate hint band. Restart the daemon after environment changes.
- `bastra drafts purge` clears drafts, vectors, decision receipts and relay even if delivery is off. It validates the relay before deleting drafts, preserves unreadable/invalid files and reports failure. An empty file is accepted; failed draft deletion leaves the relay unchanged. It does not clear harvest queue, optional training capture or promoted notes. Stop capture first to prevent new entries.

Credential redaction applies to eligible relay text by default. See [[Secret Redaction]] and [[Privacy]] for settings and scope. Delivered context reaches the assistant and its cloud provider when applicable.

Since 1.2.0, relay records use the [[Local App Database]]. Migration-time `.pre-db` originals and database backups are retained for rollback; clearing live relay records does not erase those recovery artifacts.

## Deutsch

In Claude Code kann ein Speichervorschlag aus dem Stop-Hook in der Runde erscheinen, in der er entstanden ist. In Codex kann er bei der nächsten Nachricht derselben Unterhaltung erscheinen. Jede Art von Vorschlag wird einmal pro Sitzung angezeigt. Recall reserviert zuerst Platz für aktive Konventionen und den übrigen Kontext. Passt der Vorschlag nicht hinein, wartet er auf eine spätere Nachricht in dieser Unterhaltung. `BASTRA_STOP_SAME_TURN=0` schaltet die Speichervorschläge aus dem Stop-Hook für beide Clients ab.

Beim Sitzungsstart liefert der Pending-Relay berechtigte Hinweise des Kurators. Speichervorschläge, Zitate aus dem Harvest und Hinweise auf neue Themengruppen entfallen beim Start.

**Recency** wird einmal beim nächsten SessionStart geliefert und verfällt nach sieben Tagen. **Trends** können für ihre konfigurierte Zahl an Sitzungsstarts erscheinen und gehen danach in Ruhestand. Taxonomie-Drift kehrt zurück, wenn ein neuer Cluster entsteht oder ein Cluster seit dem Ruhestand doppelt so groß geworden ist, nicht bei jeder Zähländerung. Ruhende Einträge belegen keinen Platz im Trends-Cap.

Der Stop-Hook merkt eine Sitzung zur Auswertung ihres Transkripts vor. Passende unbestätigte Entwürfe können später bei einer Suche erscheinen. Claude Code kann außerdem vor dem Komprimieren bereits geprüfte Abruflücken erfassen. Siehe [Lokale Entwürfe](Local-Drafts#deutsch) für Erfassung und Prüfung.

### Ausdrückliche Ablehnung eines Speichervorschlags

Stop-Speichervorschläge tragen eine stabile `proposal_id` aus vollständigem Vorschlagsbeleg und Projekt. Erst wenn der Nutzer genau diesen Vorschlag ausdrücklich ablehnt, ruft der Agent `review_save_suggestion({id, decision:"reject", write_origin:"user-directed", evidence:"<ausdrückliche Ablehnung des Nutzers>"})` auf. HTTP: `POST /api/v1/review_save_suggestion` mit demselben JSON und den üblichen Projekt-/Authentifizierungsheadern. CLI: `bastra suggestions reject <proposal_id> user-directed "<ausdrückliche Ablehnung des Nutzers>"`.

Nur genau dieser Vorschlag wird in diesem Projekt ausgeblendet, auch wenn der Vorschlag noch auf seine Anzeige wartet. Andere Hinweise behalten ihre Stärke. Schweigen, Nicht-Speichern oder die Einschätzung des Agenten zählen nie als Ablehnung. Es kommen weder Wortlauterkennung für Ablehnungen noch Kategoriegewichte hinzu; verbindliche Regeln bleiben unberührt. Der Agent bezeugt die Nutzeranweisung; sie wird dadurch nicht unabhängig authentifiziert. Ohne zuverlässig erkanntes Projekt gibt es keine projektbezogene Ablehnungssteuerung.

Auf Wunsch des Nutzers stellt dasselbe Werkzeug mit `decision:"reset"` und `write_origin:"user-directed"` den Vorschlag wieder frei; alternativ `bastra suggestions reset <proposal_id> user-directed`. Das erlaubt künftige Zustellung, und lässt die Zustellgrenze pro Sitzung bestehen. In der lokalen App-Datenbank stehen nur Projekt, Vorschlagshash und Ausblendestatus; Ablehnungszitat und vollständiger Vorschlagsbeleg werden dort nicht gespeichert. Diese Entscheidungen sind von der Ablehnung lokaler Entwürfe und `bastra drafts purge` getrennt.

### Steuerung und Datenschutz

- `BASTRA_PENDING_RELAY=0` stoppt alle gemeinsamen Relay-Schreiber und die Lieferung, ohne bestehende Zeilen zu lesen oder zu löschen.
- `BASTRA_SESSION_HARVEST=0` stoppt Harvest-Vormerken/Capture/Hintergrundarbeit und neue Harvest-Schreibvorgänge; `BASTRA_DRAFT_HINTS=0` stoppt das getrennte Hinweisband. Nach Umgebungsänderungen den Daemon neu starten.
- `bastra drafts purge` leert Entwürfe, Vektoren, Entscheidungsbelege und Relay auch bei abgeschalteter Lieferung. Es validiert den Relay vor dem Löschen der Entwürfe, erhält unlesbare/ungültige Dateien und meldet Fehler. Eine leere Datei ist erlaubt; fehlgeschlagenes Entwurflöschen lässt den Relay unverändert. Harvest-Queue, optionale Trainingsaufzeichnung und beförderte Notizen bleiben bestehen. Capture zuerst stoppen, um neue Einträge zu verhindern.

Erkennbare Zugangsdaten werden in den unterstützten Relay-Texten standardmäßig geschwärzt. Einstellungen und Umfang stehen unter [Schwärzung](Secret-Redaction#deutsch) und [Datenschutz](Privacy#deutsch). Gelieferter Kontext erreicht den Assistenten und gegebenenfalls seinen Cloud-Anbieter.

Seit 1.2.0 liegen Relay-Datensätze in der [[lokalen App-Datenbank|Local App Database]]. Originale vom Umzug (`.pre-db`) und Datenbanksicherungen bleiben für den Rückweg erhalten; Leeren aktueller Relay-Datensätze entfernt diese Wiederherstellungsdateien nicht.
