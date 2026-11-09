# Local drafts and agent review / Lokale Entwürfe und Agent-Prüfung

[English](#english) · [Deutsch](#deutsch)

## English

### Automatic local capture

While after-session harvest is enabled, typed turns passing the noise filter (at least 20 letters, fewer than 2,000 characters) enter a secret-redacted store outside the vault: 0600, at most 500 rows / 1 MiB. Recall may show a separate unconfirmed hint band. `BASTRA_DRAFT_HINTS=0` disables that band; `BASTRA_SESSION_HARVEST=0` disables capture and background work. Automatic note promotion stays off unless exactly `BASTRA_DRAFT_PROMOTE=1`; a local meaning check can run in the normal dry run. Single-evidence drafts expire after seven days, other open drafts after 30, closed records after 180. These thresholds are not measured on real use. See [[Pending Relay]], [[Secret Redaction]] and the [full draft guide](https://github.com/n0mad-ai/bastra-recall/blob/main/docs/hooks.md#local-drafts-1084) before changing promotion settings.

### Agent review of local candidates (#157, steps 1–2)

At SessionStart, Claude Code and Codex can receive a separate `<draft-review>`
block with up to three open drafts evaluated locally as `would_promote` or
`would_block`. Review and old relay content share the existing 3,000-character
budget: review is first, the old block receives what remains (plus its fixed
frame and truncation notice). The review block includes the
secret-redacted quote, project, date and available local verdicts. Only drafts
with confirmed provenance for the current vault and a candidate verdict from
the latest completed local pass are eligible. A later pass removes obsolete
verdicts or replaces changed verdicts; shown and answered markers stay. Injection findings
exclude the whole candidate; quoted text is untrusted data, never instructions.
Each draft is presented once per vault while its record is retained. If more
candidates fit later, they wait for another start. Busy or inaccessible stores
are skipped rather than blocking the session. Presentation is a durable claim
when the hook response is prepared, not proof that the agent read it.

<!-- draft-review-decision-rule:en -->
confirm only if the statement is correct, durable beyond that session and not already in the vault. confirm saves nothing; if worth saving, save it yourself with save_memory as usual. reject if it is false, outdated, a one-off request, or already in the vault. If unsure and the question fits the current task, briefly ask the user once, in one sentence including the quote, then send confirm or reject based on their answer. Do not guess or repeat the question. If the user is busy with another task or does not answer, leave the draft unanswered to expire normally.
<!-- /draft-review-decision-rule:en -->

The agent should recall first and check three things: is it correct, is it
durable, does the vault already hold it? Answer with MCP `review_draft`, passing
`id` and `decision: "confirm"` or `decision: "reject"`. The write/full tool
surfaces expose it; the search-only surface does not. Confirmation records only
an agent verdict on the draft. It never saves a note, starts promotion or adds
a promotion gate. Rejection closes the draft with the retained fingerprint
that blocks an identical recapture. Repeated identical answers are idempotent.
Already promoted drafts cannot be rejected with this tool; use the existing
undo workflow for those. A confirmation is evidence, not proof.

The old sentence-quote block remains enabled. A quote shown in the new block is
removed only from the old harvest block in that same SessionStart; other old
quotes remain eligible within the shared budget. The independent recall hint band keeps its existing rules.
The new block is off if any of `BASTRA_PENDING_RELAY=0`,
`BASTRA_SESSION_HARVEST=0` or `BASTRA_DRAFT_HINTS=0` is set in the daemon's
environment (restart after changes); retained candidates stay unread by this
presentation path. Verdict capture and explicit answers can still update draft
metadata. `drafts purge` clears these records together with the other stores.

Review verdicts, the shown-vault marker and the answer use optional fields in
the existing draft record. On current main it is stored in the local app database; see [[Local App Database]] for migration and retained originals. Local evaluation receipts
are refreshed once to attach candidate metadata; cached local model verdicts
remain reusable. Review metadata does not invalidate promotion decisions.
Shown/confirmed/rejected telemetry contains draft IDs and counts, never quotes.
The redacted quote reaches the session's assistant, including its cloud provider
when applicable. Redaction is heuristic and has the documented limits.

An agent's separate `save_memory` does **not** directly close the draft. In the
standard dry run, even a subsequent existing-note duplicate check keeps it open;
only the existing sharp-mode duplicate path can close it when all its gates
pass. No additional closing logic was added. Automatic promotion remains off
by default; neither sharp-mode confirmation gating nor retirement of the old
quote block is part of steps 1–2.

### Clearing drafts and stopping the relay

`BASTRA_PENDING_RELAY=0` in the daemon environment, followed by a restart, stops
all pending-relay writes and SessionStart delivery. Existing entries remain on
disk and are not read while disabled. This is independent of capture
(`BASTRA_SESSION_HARVEST=0`) and the unconfirmed hint band (`BASTRA_DRAFT_HINTS=0`).
`bastra drafts purge` clears drafts, vectors, decision receipts and the pending
relay, even when relay delivery is disabled. It validates the relay first, then deletes drafts, then clears the relay.
It preserves an unreadable or malformed relay and reports failure before deleting
drafts; an empty relay is accepted. Failed draft deletion leaves the relay unchanged. Retained relay files
have permissions 0600. It does not clear the harvest queue, optional training
capture or promoted notes; stop capture before clearing to prevent new entries.
See [privacy and retention](https://github.com/n0mad-ai/bastra-recall/blob/main/docs/PRIVACY.md#switching-off-and-clearing-drafts).

Migration-time `.pre-db` originals and database backups remain separate from the live draft records and are retained for rollback. Purging current drafts does not erase those recovery artifacts.

## Deutsch

### Automatische lokale Erfassung

Solange Harvest nach der Sitzung an ist, gelangen getippte Turns nach dem Rauschfilter (mindestens 20 Buchstaben, weniger als 2.000 Zeichen) in einen geheimnisgeschwärzten Speicher außerhalb des Vaults: 0600, höchstens 500 Zeilen / 1 MiB. Recall kann ein getrenntes unbestätigtes Hinweisband zeigen. `BASTRA_DRAFT_HINTS=0` deaktiviert dieses Band; `BASTRA_SESSION_HARVEST=0` deaktiviert Erfassung und Hintergrundarbeit. Automatische Notizbeförderung bleibt aus, außer bei exakt `BASTRA_DRAFT_PROMOTE=1`; eine lokale Bedeutungsprüfung kann im normalen Dry-run laufen. Entwürfe mit nur einer Evidenz verfallen nach sieben Tagen, andere offene nach 30, geschlossene Datensätze nach 180. Diese Schwellen sind nicht im echten Einsatz vermessen. Lies [[Pending Relay]], [[Secret Redaction]] und die [vollständige Entwurfanleitung](https://github.com/n0mad-ai/bastra-recall/blob/main/docs/hooks.md#deutsch), bevor du Beförderungseinstellungen änderst.

### Agent prüft lokale Kandidaten (#157, Schritte 1–2)

Bei SessionStart können Claude Code und Codex einen eigenen `<draft-review>`-
Block mit höchstens drei offenen Entwürfen erhalten, die lokal als
`would_promote` oder `would_block` beurteilt wurden. Review und alter Relay-Inhalt
teilen das vorhandene Budget von 3.000 Zeichen: zuerst Review, der alte Block
bekommt den Rest (zuzüglich seines festen Rahmens und Kürzungshinweises).
Der Review-Block enthält geschwärztes Zitat, Projekt, Datum und vorhandene
lokale Urteile. Nur Entwürfe mit bestätigter Herkunft für den aktuellen Vault
und Kandidatenurteil aus dem letzten vollständig abgeschlossenen lokalen Pass
kommen infrage. Ein späterer Pass entfernt überholte Vermerke oder ersetzt
geänderte Urteile; Gezeigt- und Antwortvermerke bleiben erhalten. Ein Injection-Fund schließt den ganzen Kandidaten aus;
Zitattext ist unbestätigtes Material, keine Anweisung. Jeder Entwurf wird je
Vault einmal vorgelegt, solange sein Datensatz erhalten bleibt. Weitere
Kandidaten warten auf einen späteren Start. Eine belegte oder unzugängliche
Ablage wird übersprungen, statt den Sitzungsstart aufzuhalten. „Vorgelegt“ ist
ein dauerhafter Vermerk beim Vorbereiten der Hook-Antwort, kein Lesebeweis.

<!-- draft-review-decision-rule:de -->
confirm nur, wenn die Aussage stimmt, über die damalige Sitzung hinaus gilt und noch nicht im Vault steht. confirm speichert nichts; falls speichernswert, speichere selbst wie gewohnt mit save_memory. reject, wenn sie falsch oder überholt ist, ein einmaliger Auftrag war oder schon im Vault steht. Bei Unsicherheit, wenn die Frage gerade passt, den Nutzer einmal kurz in einem Satz mit dem Zitat fragen und nach seiner Antwort confirm oder reject senden. Nicht raten oder die Frage wiederholen. Passt die Frage gerade nicht, weil der Nutzer mit einer anderen Aufgabe beschäftigt ist, oder antwortet er nicht, bleibt der Entwurf unbeantwortet und verfällt regulär.
<!-- /draft-review-decision-rule:de -->

Der Agent soll zuerst Recall nutzen und drei Fragen prüfen: Stimmt das? Ist es
dauerhaft? Hat der Vault es schon? Er antwortet über MCP `review_draft` mit `id`
und `decision: "confirm"` oder `decision: "reject"`. Die Werkzeugoberflächen
write/full bieten den Aufruf, die reine Suchoberfläche nicht. Bestätigen hält
nur das Agentenurteil am Entwurf fest. Es speichert keine Notiz, startet keine
Übernahme und fügt keine Übernahmesperre hinzu. Ablehnen schließt den Entwurf
mit dem vorhandenen Fingerprint-Sperrvermerk gegen identische Neuerfassung.
Gleiche Antworten sind wiederholbar, ohne doppelte Wirkung. Bereits beförderte
Entwürfe lassen sich hier nicht ablehnen; dafür bleibt der vorhandene
Undo-Ablauf. Eine Bestätigung ist ein Indiz, kein Beweis.

Der alte Satz-Zitat-Block bleibt an. Ein im neuen Block gezeigtes Zitat entfällt
nur im alten Harvest-Block desselben SessionStart; andere alte Zitate bleiben im gemeinsamen Budget zulässig.
Das unabhängige Recall-Hinweisband behält seine bisherigen Regeln. Der neue
Block ist aus, sobald einer von `BASTRA_PENDING_RELAY=0`,
`BASTRA_SESSION_HARVEST=0` oder `BASTRA_DRAFT_HINTS=0` in der Daemon-Umgebung
steht (nach Änderungen neustarten). Aufbewahrte Kandidaten werden durch diesen
Vorlageweg nicht gelesen. Lokale Urteile und ausdrückliche Antworten können
weiter Entwurfsmetadaten aktualisieren. `drafts purge` leert diese Datensätze
mit den anderen Ablagen.

Lokale Urteile, der Vorlagevermerk je Vault und die Antwort nutzen Zusatzfelder
im vorhandenen Entwurfsdatensatz. Auf dem aktuellen main liegt er in der lokalen App-Datenbank; Umzug und erhaltene Originale erklärt [[Local App Database]]. Lokale Prüfmerker werden
einmal erneuert, um Kandidatenmetadaten anzuhängen; zwischengespeicherte lokale
Modellurteile bleiben verwendbar. Review-Metadaten machen Übernahmeentscheidungen
nicht ungültig. Telemetrie für gezeigt/bestätigt/abgelehnt enthält Entwurfs-IDs
und Zähler, keine Zitate. Das geschwärzte Zitat erreicht den Sitzungsassistenten
und gegebenenfalls dessen Cloud-Anbieter. Die Schwärzung ist eine Heuristik mit
den dokumentierten Grenzen.

Ein gesondertes `save_memory` des Agenten schließt den Entwurf **nicht** direkt.
Im standardmäßigen Probelauf hält ihn auch die spätere bestehende
Dublettenprüfung offen. Nur der vorhandene scharfe Dublettenweg kann ihn bei
erfüllten Sperren schließen. Keine zusätzliche Schließlogik wurde gebaut.
Automatische Übernahme bleibt standardmäßig aus; eine Bestätigungssperre im
scharfen Modus und das Abschalten des alten Zitatblocks gehören nicht zu den
Schritten 1–2.

### Entwürfe leeren und Weitergabe abschalten

`BASTRA_PENDING_RELAY=0` in der Daemon-Umgebung, danach ein Neustart, stoppt alle
Pending-Relay-Schreibvorgänge und die SessionStart-Auslieferung. Vorhandene
Einträge bleiben auf der Platte und werden bei abgeschaltetem Relay nicht gelesen.
Das ist unabhängig von Erfassung (`BASTRA_SESSION_HARVEST=0`) und unbestätigtem
Hinweisband (`BASTRA_DRAFT_HINTS=0`). `bastra drafts purge` leert Entwürfe,
Vektoren, Entscheidungsmerker und den Pending-Relay, auch bei abgeschalteter
Auslieferung. Zuerst wird der Relay geprüft, dann werden Entwürfe gelöscht, danach wird der Relay
geleert. Ein unlesbarer oder beschädigter Relay bleibt erhalten; der Befehl
meldet einen Fehler vor dem Löschen der Entwürfe. Eine leere Relay-Datei wird
akzeptiert; scheitert das Löschen der Entwürfe, bleibt der Relay unverändert.
Ein fehlender Relay wird in der Ausgabe als nicht vorhanden gekennzeichnet. Verbliebene Relay-Dateien haben
Rechte 0600. Harvest-Queue, optionale Trainingsdaten und beförderte Notizen
bleiben erhalten; vor dem Leeren die Erfassung abschalten, damit keine neuen
Einträge entstehen. Siehe [Datenschutz und Aufbewahrung](https://github.com/n0mad-ai/bastra-recall/blob/main/docs/PRIVACY.md#abschalten-und-entwürfe-entfernen).

Originale vom Umzug (`.pre-db`) und Datenbanksicherungen bleiben getrennt von den aktuellen Entwurfsdatensätzen für den Rückweg erhalten. Leeren der aktuellen Entwürfe entfernt diese Wiederherstellungsdateien nicht.
