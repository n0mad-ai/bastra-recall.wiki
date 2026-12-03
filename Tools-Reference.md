# Tools Reference / Werkzeugreferenz

[English](#english) · [Deutsch](#deutsch)

## English

This is a compact reference for version 1.3.0. Response metadata such as `score_kind`, `score_arms` and `score_version` matters when interpreting search results; consult [[How Recall Works]] and the linked tool schema.

The daemon exposes these tools over MCP (to AI clients) and REST (`POST /api/v1/<tool>`). The maintained schemas are split into [memory tool definitions](https://github.com/n0mad-ai/bastra-recall/blob/main/packages/daemon/src/tool-defs-memory.ts) and their neighbouring definition modules.

### `recall`

Search the vault. Step 1 of a two-step flow — returns lean candidates, no bodies. Call `load_memory` only for the hits you actually need.

| Param | Type | Default | Notes |
|---|---|---|---|
| `query` | string | — | Natural-language query or a description of what you're about to do. Required unless `queries` is supplied. |
| `k` | number | 5 | Max results (1–20). |
| `scope` | string | — | Exact-match filter, e.g. `my-project`, `user-preference`. |
| `type` | string | — | Exact-match filter, e.g. `lesson`, `decision`, `project-fact`. |
| `verbosity` | `"lean"` \| `"full"` | `"lean"` | `full` adds `matched_terms`, `mode`, `hop`, `topic_path`, the `stages` block, and the untruncated summary. |
| `min_score` | number | REST configured (normally 30), stdio 0 | Filter by rank score, not a confidence probability. See [[How Recall Works]]. |
| `max_tokens` | number | unset | Estimated response budget, including the returned query. A very long query can be shortened in the answer. |

REST and the local stdio MCP forwarder accept the same search options and share the core hit fields. REST can additionally return `conflict: true` for a hit with an unresolved conflict. Stdio leaves out that flag. Set `min_score` explicitly to use the same score floor. REST defaults to the configured floor (normally 30) and stdio defaults to 0. When embeddings are available, even short searches and identifiers use hybrid search. Automatic hook hints have their own routing. The stdio forwarder now rejects invalid arguments. Send one non-empty `query` or two to four non-empty strings in `queries`. Convert one-item batches to `query` and omit `max_tokens` if you previously passed zero for an unlimited budget. The default `k` for a single stdio query is now 5, up from 3. Set `k: 3` explicitly to keep the old limit. The stdio forwarder drops `revision`, `write_origin`, `validator` and `recall_mode` from hits. Load a hit with `load_memory` to get its current metadata and use that revision for `edit_memory.expected_revision`. `score_arms` now lists keyword search and, when active, vector search; full RRF evidence drops `rank_commons`, `commons_weight`, `personal_score` and `rank_personal_list`.

**Lean hit:** `{ id, title, type, scope, summary, score, matched_recall_when }`, with `updated`, `expired_on` and `anchor_strength` where available. **Full hit** additionally: `{ matched_terms, mode, hop, topic_path }` + full summary.

The score is a rank value, not a similarity. On the hybrid path (BM25 + vector) a top hit is high by construction. When the response carries `weak_result: true`, no returned hit matches by `recall_when` or title, so the high scores are likely "best of nothing" and the hits are usually not worth loading. `weak_result` exists only on the hybrid path; without an embedding model (`score_kind: "bm25"`) it never appears, so its absence there says nothing. `recall` itself applies no evidence gate; that gate only filters what the hooks inject.

### `load_memory`

Load one memory's content by id. Step 2 of the recall flow.

| Param | Type | Default | Notes |
|---|---|---|---|
| `id` | string | — | The memory slug (no `.md`). Required unless `queries` is supplied. |
| `verbosity` | `"lean"` \| `"full"` | `"lean"` | `lean` = essential frontmatter + body without the auto-related block. `full` = complete frontmatter (`related_via` cosines, `source`, `confidence`, …) + raw body. |

Lean frontmatter keys: `id, title, type, scope, summary, topic_path, tags, recall_when, related, created, updated`.

### `save_memory`

Persist a memory as a Markdown file with YAML frontmatter. Save autonomously on a memory-worthy moment (correction, durable rule, finalized decision); don't wait to be asked.

Key fields: `title`, `type` (`lesson` \| `preference` \| `user-preference` \| `project-fact` \| `decision` \| `workflow` \| `meta-working` \| `reference`), `summary` (≤400 chars), `body`, `topic_path`, `tags`, `scope`, and **`recall_when`** — 2–4 concrete trigger phrases, the highest-weighted search field. `overwrite: true` updates an existing id instead of erroring. `write_origin` (`user-directed` | `agent-session` | `capture-review`, since v0.8.0) records who authored the memory: set `user-directed` only when the human explicitly asked to remember something — such memories are exempt from automated lifecycle passes (curator); omitted = `agent-session`, and an overwrite without the field preserves the existing provenance. Since v0.8.2 three optional human-memory axes join the schema (see [[Valence and Reflex]]): `salience` (0–1, slows staleness aging and feeds the shadow-gated ranking multiplier), `emotion` (`frustration` \| `success` \| `risk` \| `neutral`, shown as a valence glow in the web UI's vault views), and `recall_mode: "reflex"` (deterministic prompt-triggered injection — set only after explicit user confirmation). An overwrite without these fields preserves existing values.

Admission rules (v0.8.0): no negative capability claims (capture the fix, not the failure as a constraint), no stale-in-7-days artifacts (task progress, PR numbers), declarative facts instead of imperative self-directives. `save_quality` flags obvious violations as advisories.

### `edit_memory`

Update part of an existing memory with a text replacement, appended text or supported frontmatter changes. Read it with `load_memory` first and pass the returned `revision` as `expected_revision` to detect concurrent edits. This tool is available in 1.0; see the [changelog](https://github.com/n0mad-ai/bastra-recall/blob/main/CHANGELOG.md) for release availability. The [tool schema](https://github.com/n0mad-ai/bastra-recall/blob/main/packages/daemon/src/tool-defs-memory.ts) defines exact parameters.

### `archive_memory`

Retire a memory into the vault trash — recoverable, never `rm`. Added in v0.8.5 as the closing move of **intake adoption**: once an imported memory has been rewritten into the full format as a new memory, `archive_memory` clears the original out of the living vault. `superseded_by` is stamped into the archived copy, so a later audit can see from the trash folder where each memory was adopted to.

Takes `id` and an optional `superseded_by`. It is **not** a general delete: use it for intake originals you have just adopted, or for a memory the user explicitly retires — never to tidy up on your own initiative.

### `find_document` / `read_document`

Search and read documents in the vault (PDFs, notes, contracts, code), separate from memories. Recall searches document text that is already stored in the vault; free Recall has no text recognition (OCR) and no PDF text extraction. `find_document` reports `docs_indexed`; when it is 0, an empty result says nothing about whether a document exists.

The document write tools `save_document`, `recategorize_document` and `move_document` are listed only when `BASTRA_DOCUMENT_WRITE=1` is set for the daemon. Without it agents do not see them, and the REST route refuses them.

### `save_product_doc`

Create or update the **product documentation** for one feature area of a project — the living, user-facing doc stored under `dokumentationen/<project>/`. Update-in-place: one doc per area, stable id `doku-<project>-<area>`; the body you send **replaces** the previous one (read the existing doc first, send the complete markdown). See [[Product Docs]] for the capture flow and the `docs.mode`/`docs.language` settings.

| Param | Type | Default | Notes |
|---|---|---|---|
| `project` | string | — | Project the doc belongs to (becomes the folder). Required unless `queries` is supplied. |
| `area` | string | — | Feature area, e.g. `user-guide`, `recall-tab` — slugified into the id. Required unless `queries` is supplied. |
| `title` | string | — | Human-readable doc title. Required unless `queries` is supplied. |
| `summary` | string | — | One sentence, shows in `find_document` hits. Required unless `queries` is supplied. |
| `body` | string | — | The COMPLETE markdown document (replaces the previous body). Required unless `queries` is supplied. |
| `tags` | string[] | `["product-doc", <project>]` | Retrieval tags. |
| `recall_when` | string[] | derived | Trigger phrases for retrieval. |

Returns `{ id, file_path, created, updated }`.

---

### Additional 1.0.1 / 1.1.0 capabilities

- `recall` also accepts `queries` for several phrasings in one call. It can return user-wired `reflex_hits` below top-k; MCP uses the caller project for the scope filter (shadow by default), while explicit `scope` skips it. Evidence/deadline and REST-path differences remain; see [[How Recall Works]].
- `load_memory` checks optional `derived_claims` without changing note or source. See [[Derived Claims]].
- `find_code` locates symbols; `find_affected_files` lists the files that may break when a file or symbol changes, from the repository's import and call graph (also across workspace packages). Its answer is a candidate list with one line of evidence per hit, not proof: the graph has no types, and callers reached through reflection or string-keyed tables are missing. Grep the symbols to confirm. `status: "unavailable"` means the graph is not loaded for that repository. See [[Code Awareness]].
- `review_draft` takes `id` and `decision: "confirm" | "reject"`. Confirmation records a verdict only; it saves nothing and never starts promotion. Rejection closes the draft with a fingerprint against identical recapture. Search-only tool surfaces omit it. See [[Local Drafts]].
- Successful write tools can show a save notice; refusals stay silent. Re-register clients after updating, review Codex hooks, and use `BASTRA_SAVE_NOTICE=0` to disable. See [[Codex Save Notices]].

### Additional 1.1.8 capabilities

- `list_rules` (read-only, on search, write and full surfaces) returns the rulebook catalog in pages: IDs, titles, delivery tier, scope, descriptions, revisions, `catalog_hash`, `total`, `next_cursor` and `end`. Follow `next_cursor` until `end=true`, then load the bodies you need with `load_memory`. See [[Rulebook]].
- `rulebook_check` records the assistant's self-report for the current round: `applicable: [ids]`, optional `not_applicable: [{id, reason}]` and an optional `task` stage (`translate-only`, `draft-for-review`, `approved-copy`, `none`). It is available on every surface. It is not proof of compliance or user approval. See [[Rulebook]].
- `validate_artifact` (write and full surfaces) checks copy-ready text for a size-limited channel, for example `{ "text": "…", "channel": "discord-dm", "normalize": "none" }`. It splits only at paragraph, line, sentence or word boundaries and never shortens or rewrites the text. See the [usage guide](https://github.com/n0mad-ai/bastra-recall/blob/main/docs/USAGE.md).

### Added or changed in 1.2.0

- **Task tools** (`task_*`) are listed on local MCP while tasks are on, which is the default since 1.2.0. Remote MCP never offers them. See [[Proactive Tasks]].
- **Task reports:** `task_report_save` files an agent's final report after larger or autonomous work (one-line `title`, Markdown `body`, optional `project` and `origin` `{client, session}`). Before storage Recall removes injected context blocks, replaces secrets with placeholders and drops invisible control characters. Up to 200 reports are kept; beyond that a new report is refused (`capacity`) and nothing is dropped. `task_report_list` returns metadata, unread first. `task_report_read` returns one report with its body and never marks it read. `task_report_mark` (`{id, read}`, idempotent) sets read or unread. `task_report_delete` removes a report; this cannot be undone. Reports grant no action authority. See [Task reports](Proactive-Tasks#task-reports).
- **Rule proposals in chat:** the agent passes your decision on a rule proposal with `edit_memory` and `expected_revision`. Saving or editing a rule always says whether it applies, is only proposed, is inactive or is a note. See [[Rulebook]].
- **Document write tools** appear only with `BASTRA_DOCUMENT_WRITE=1` (see above).
- `review_save_suggestion` switches a save suggestion off for its project after you rejected it, and `decision:"reset"` restores it (next section).

### Save proposal decisions (since 1.2.0)

`review_save_suggestion` suppresses an exact displayed Stop save proposal in its project after explicit user rejection. It requires `id`, `decision:"reject"`, `write_origin:"user-directed"` and `evidence`; `decision:"reset"` restores eligibility. The tool is available on the write and full surfaces. [[Pending Relay]] documents MCP, HTTP, CLI, identity and privacy limits.

## Deutsch

Dies ist eine Kurzreferenz zur Version 1.3.0. Antwortmetadaten wie `score_kind`, `score_arms` und `score_version` sind für die Auswertung der Suche wichtig; siehe [[How Recall Works]] und das verlinkte Tool-Schema.

Der Daemon stellt diese Tools über MCP (für AI-Clients) und REST (`POST /api/v1/<tool>`) bereit. Die gepflegten Schemas sind in [Memory-Tool-Definitionen](https://github.com/n0mad-ai/bastra-recall/blob/main/packages/daemon/src/tool-defs-memory.ts) und benachbarte Definitionsmodule aufgeteilt.

### `recall`

Vault durchsuchen. Schritt 1 eines Zwei-Schritt-Flows — liefert lean Kandidaten, keine Bodies. `load_memory` nur für die Hits aufrufen, die du wirklich brauchst.

| Param | Typ | Default | Hinweise |
|---|---|---|---|
| `query` | string | — | Natural-Language-Query oder Beschreibung dessen, was du gleich tust. Pflicht, außer wenn `queries` angegeben ist. |
| `k` | number | 5 | Max. Ergebnisse (1–20). |
| `scope` | string | — | Exact-Match-Filter, z.B. `my-project`, `user-preference`. |
| `type` | string | — | Exact-Match-Filter, z.B. `lesson`, `decision`, `project-fact`. |
| `verbosity` | `"lean"` \| `"full"` | `"lean"` | `full` ergänzt `matched_terms`, `mode`, `hop`, `topic_path`, den `stages`-Block und die ungekürzte summary. |
| `min_score` | number | REST konfiguriert (normalerweise 30), stdio 0 | Nach Rangwert filtern, nicht nach einer Vertrauenswahrscheinlichkeit. Siehe [[How Recall Works]]. |
| `max_tokens` | number | nicht gesetzt | Geschätztes Antwortbudget einschließlich der zurückgegebenen Anfrage. Eine sehr lange Anfrage kann in der Antwort gekürzt werden. |

REST und der lokale stdio-MCP-Forwarder unterstützen dieselben Suchoptionen und grundlegenden Trefferfelder. REST kann bei einem ungelösten Konflikt zusätzlich `conflict: true` liefern. Stdio lässt dieses Feld weg. Mit einem expliziten `min_score` gilt dieselbe Score-Grenze. REST verwendet standardmäßig die konfigurierte Grenze (normalerweise 30), stdio den Wert 0. Wenn Embeddings verfügbar sind, verwenden auch kurze Anfragen und Bezeichner die hybride Suche. Automatische Hook-Hinweise haben eine eigene Suchsteuerung. Der stdio-Forwarder lehnt ungültige Argumente jetzt ab. Sende einen nichtleeren `query` oder zwei bis vier nichtleere Texte in `queries`. Übergib Einträge aus einem Einer-Batch als `query`. Lass `max_tokens` weg, wenn du bisher den Wert 0 für ein unbegrenztes Budget übergeben hast. Der Standardwert `k` für einzelne stdio-Anfragen steigt von 3 auf 5. Mit `k: 3` bleibt die bisherige Obergrenze erhalten. In Treffern des stdio-Forwarders entfallen `revision`, `write_origin`, `validator` und `recall_mode`. Lade die aktuellen Metadaten mit `load_memory` und verwende die so gelieferte Revision für `edit_memory.expected_revision`. `score_arms` nennt die Wortsuche und bei aktiven Embeddings die Vektorsuche. Im vollständigen RRF-Nachweis entfallen `rank_commons`, `commons_weight`, `personal_score` und `rank_personal_list`.

**Lean-Treffer:** `{ id, title, type, scope, summary, score, matched_recall_when }`, falls verfügbar mit `updated`, `expired_on` und `anchor_strength`. **Full-Hit** zusätzlich: `{ matched_terms, mode, hop, topic_path }` + volle summary.

Der Score ist ein Rangwert, keine Ähnlichkeit. Auf dem Hybridweg (BM25 + Vektor) ist ein Spitzentreffer schon durch die Berechnung hoch. Trägt die Antwort `weak_result: true`, passt kein gelieferter Treffer über `recall_when` oder Titel; die hohen Werte sind dann wahrscheinlich „das Beste von nichts“, und die Treffer zu laden lohnt sich meist nicht. `weak_result` gibt es nur auf dem Hybridweg; ohne Embedding-Modell (`score_kind: "bm25"`) erscheint es nie, sein Fehlen sagt dort also nichts. `recall` selbst wendet keine Evidenzschwelle an; diese filtert nur, was die Hooks einspielen.

### `load_memory`

Inhalt einer Memory per id laden. Schritt 2 des Recall-Flows.

| Param | Typ | Default | Hinweise |
|---|---|---|---|
| `id` | string | — | Der Memory-Slug (ohne `.md`). **Pflicht.** |
| `verbosity` | `"lean"` \| `"full"` | `"lean"` | `lean` = essenzielle Frontmatter + body ohne Auto-Related-Block. `full` = komplette Frontmatter (`related_via`-Cosines, `source`, `confidence`, …) + roher body. |

Lean-Frontmatter-Keys: `id, title, type, scope, summary, topic_path, tags, recall_when, related, created, updated`.

### `save_memory`

Eine Memory als Markdown-File mit YAML-Frontmatter persistieren. Autonom speichern bei einem memory-würdigen Moment (Korrektur, dauerhafte Regel, finale Entscheidung); nicht auf Aufforderung warten.

Kernfelder: `title`, `type` (`lesson` \| `preference` \| `user-preference` \| `project-fact` \| `decision` \| `workflow` \| `meta-working` \| `reference`), `summary` (≤400 Zeichen), `body`, `topic_path`, `tags`, `scope`, und **`recall_when`** — 2–4 konkrete Trigger-Phrasen, das höchstgewichtete Suchfeld. `overwrite: true` aktualisiert eine bestehende id statt zu erroren. `write_origin` (`user-directed` | `agent-session` | `capture-review`, seit v0.8.0) hält fest, wer die Memory verfasst hat: `user-directed` nur setzen, wenn der Mensch explizit ums Merken gebeten hat — solche Memories sind für automatisierte Lifecycle-Pässe (Curator) tabu; weggelassen = `agent-session`, ein Overwrite ohne das Feld erhält die bestehende Provenance. Seit v0.8.2 ergänzen drei optionale Human-Memory-Achsen das Schema (siehe [[Valence and Reflex]]): `salience` (0–1, verlangsamt das Staleness-Altern und speist den shadow-gegateten Ranking-Multiplikator), `emotion` (`frustration` \| `success` \| `risk` \| `neutral`, in den Vault-Ansichten der Weboberfläche als Valence-Glow gezeigt) und `recall_mode: "reflex"` (deterministische prompt-getriggerte Injektion — nur nach expliziter User-Bestätigung setzen). Ein Overwrite ohne diese Felder erhält bestehende Werte.

Admission-Rules (v0.8.0): keine negativen Capability-Behauptungen (den Fix festhalten, nicht das Scheitern als Constraint), keine In-7-Tagen-stale-Artefakte (Task-Fortschritt, PR-Nummern), deklarative Fakten statt imperativer Selbst-Direktiven. `save_quality` markiert offensichtliche Verstöße als Advisories.

### `edit_memory`

Aktualisiere Teile einer bestehenden Erinnerung durch Textersetzung, Ergänzungen oder unterstützte Metadatenänderungen. Lies sie vorher mit `load_memory` und übergib die zurückgegebene `revision` als `expected_revision`, um gleichzeitige Änderungen zu erkennen. Dieses Tool ist in 1.0 verfügbar; Versionsdetails siehe [Changelog](https://github.com/n0mad-ai/bastra-recall/blob/main/CHANGELOG.md), genaue Parameter siehe [Tool-Schema](https://github.com/n0mad-ai/bastra-recall/blob/main/packages/daemon/src/tool-defs-memory.ts).

### `archive_memory`

Eine Memory in den Vault-Trash zurückziehen — wiederherstellbar, nie `rm`. Seit v0.8.5 der Abschluss der **Intake-Adoption**: Sobald eine importierte Memory als neue Memory ins Vollformat überführt wurde, räumt `archive_memory` das Original aus dem lebenden Vault. `superseded_by` wird in die archivierte Kopie gestempelt, damit ein späteres Audit am Trash-Ordner ablesen kann, wohin adoptiert wurde.

Nimmt `id` und optional `superseded_by`. **Kein** generisches Delete: gedacht für Intake-Originale, die gerade adoptiert wurden, oder für eine Memory, die der Nutzer ausdrücklich zurückzieht — niemals zum eigenmächtigen Aufräumen.

### `find_document` / `read_document`

Dokumente im Vault durchsuchen und lesen (PDFs, Notizen, Verträge, Code), getrennt von Memories. Recall durchsucht Dokumenttext, der schon im Vault liegt; das freie Recall hat keine Texterkennung (OCR) und keine PDF-Textextraktion. `find_document` meldet `docs_indexed`; ist der Wert 0, sagt ein leeres Ergebnis nichts darüber, ob ein Dokument existiert.

Die Dokument-Schreibwerkzeuge `save_document`, `recategorize_document` und `move_document` erscheinen nur, wenn für den Daemon `BASTRA_DOCUMENT_WRITE=1` gesetzt ist. Ohne die Variable sehen Agenten sie nicht, und die REST-Route lehnt sie ab.

### `save_product_doc`

Die **Produkt-Dokumentation** eines Feature-Bereichs anlegen oder aktualisieren — die lebende, User-facing Doku unter `dokumentationen/<projekt>/`. Update-in-place: eine Doku pro Bereich, stabile id `doku-<projekt>-<bereich>`; der gesendete Body **ersetzt** den bisherigen (erst die bestehende Doku lesen, dann das komplette Markdown senden). Capture-Flow und die Settings `docs.mode`/`docs.language`: siehe [[Product Docs]].

| Param | Typ | Default | Hinweise |
|---|---|---|---|
| `project` | string | — | Projekt der Doku (wird der Ordner). **Pflicht.** |
| `area` | string | — | Feature-Bereich, z.B. `user-guide`, `recall-tab` — wird in die id geslugged. **Pflicht.** |
| `title` | string | — | Menschlich lesbarer Doku-Titel. **Pflicht.** |
| `summary` | string | — | Ein Satz, erscheint in `find_document`-Hits. **Pflicht.** |
| `body` | string | — | Das KOMPLETTE Markdown-Dokument (ersetzt den bisherigen Body). **Pflicht.** |
| `tags` | string[] | `["product-doc", <projekt>]` | Retrieval-Tags. |
| `recall_when` | string[] | abgeleitet | Trigger-Phrasen für Retrieval. |

Liefert `{ id, file_path, created, updated }`.

### Weitere Funktionen aus 1.0.1 / 1.1.0

- `recall` akzeptiert auch `queries` für mehrere Formulierungen in einem Aufruf. Es kann vom Nutzer verdrahtete `reflex_hits` unterhalb Top-k liefern; MCP verwendet das Caller-Projekt für den Scope-Filter (standardmäßig Shadow), explizites `scope` überspringt ihn. Evidenz-/Deadline- und REST-Unterschiede bleiben; siehe [[How Recall Works]].
- `load_memory` prüft optionale `derived_claims`, ohne Notiz oder Quelle zu ändern. Siehe [[Derived Claims]].
- `find_code` findet Symbole; `find_affected_files` listet aus dem Import- und Aufrufgraphen des Repositorys die Dateien, die bei einer Änderung an einer Datei oder einem Symbol brechen können (auch über Workspace-Pakete hinweg). Die Antwort ist eine Kandidatenliste mit je einer Belegzeile, kein Beweis: Der Graph kennt keine Typen, und Aufrufer über Reflection oder Tabellen mit Text-Schlüsseln fehlen. Vor dem Handeln die Symbole per Grep bestätigen. `status: "unavailable"` heißt, dass der Graph für dieses Repository nicht geladen ist. Siehe [[Code Awareness]].
- `review_draft` nimmt `id` und `decision: "confirm" | "reject"`. Bestätigung vermerkt nur ein Urteil; sie speichert nichts und startet nie Beförderung. Ablehnung schließt den Entwurf mit einem Fingerabdruck gegen identische erneute Erfassung. Reine Such-Tool-Oberflächen enthalten es nicht. Siehe [[Local Drafts]].
- Erfolgreiche Schreibwerkzeuge können einen Speicherhinweis zeigen; Verweigerungen bleiben still. Nach dem Update Clients neu registrieren, Codex-Hooks prüfen und mit `BASTRA_SAVE_NOTICE=0` deaktivieren. Siehe [[Codex Save Notices]].

### Weitere Funktionen aus 1.1.8

- `list_rules` (nur lesend, auf Such-, Schreib- und Voll-Oberfläche) liefert den Regelbuch-Katalog in Seiten: IDs, Titel, Zustellart, Scope, Beschreibungen, Revisionen, `catalog_hash`, `total`, `next_cursor` und `end`. Folge `next_cursor` bis `end=true` und lade benötigte Texte mit `load_memory`. Siehe [[Rulebook]].
- `rulebook_check` vermerkt die Selbstauskunft des Assistenten für die aktuelle Runde: `applicable: [ids]`, optional `not_applicable: [{id, reason}]` und optional eine `task`-Stufe (`translate-only`, `draft-for-review`, `approved-copy`, `none`). Es steht auf jeder Oberfläche bereit. Es beweist weder Regelbefolgung noch eine Freigabe durch dich. Siehe [[Rulebook]].
- `validate_artifact` (Schreib- und Voll-Oberfläche) prüft kopierfertigen Text für einen Kanal mit Zeichengrenze, zum Beispiel `{ "text": "…", "channel": "discord-dm", "normalize": "none" }`. Es teilt nur an Absatz-, Zeilen-, Satz- oder Wortgrenzen und kürzt oder ändert den Text nie. Siehe [Nutzungshandbuch](https://github.com/n0mad-ai/bastra-recall/blob/main/docs/USAGE.md).

### Neu oder geändert in 1.2.0

- **Aufgabenwerkzeuge** (`task_*`) erscheinen auf lokalem MCP, solange Aufgaben an sind; das ist seit 1.2.0 der Standard. Remote-MCP bietet sie nie an. Siehe [Proaktive Aufgaben](Proactive-Tasks#deutsch).
- **Aufgabenberichte:** `task_report_save` legt den Abschlussbericht eines Agenten nach größerer oder eigenständiger Arbeit ab (einzeiliger `title`, `body` in Markdown, optional `project` und `origin` `{client, session}`). Vor dem Speichern entfernt Recall eingeschleuste Kontextblöcke, ersetzt Geheimnisse durch Platzhalter und entfernt unsichtbare Steuerzeichen. Bis zu 200 Berichte werden gehalten; darüber wird ein neuer Bericht abgewiesen (`capacity`), nichts wird verworfen. `task_report_list` liefert Metadaten, ungelesene zuerst. `task_report_read` liefert einen Bericht mit Text und markiert ihn nie als gelesen. `task_report_mark` (`{id, read}`, idempotent) setzt gelesen oder ungelesen. `task_report_delete` entfernt einen Bericht; das lässt sich nicht rückgängig machen. Berichte geben keine Ausführungsrechte. Siehe [Aufgabenberichte](Proactive-Tasks#aufgabenberichte).
- **Regelvorschläge im Chat:** Der Agent gibt deine Entscheidung zu einem Regelvorschlag mit `edit_memory` und `expected_revision` weiter. Speichern oder Bearbeiten einer Regel sagt immer, ob sie gilt, nur vorgeschlagen, inaktiv oder eine Notiz ist. Siehe [Regelbuch](Rulebook#deutsch).
- **Dokument-Schreibwerkzeuge** erscheinen nur mit `BASTRA_DOCUMENT_WRITE=1` (siehe oben).
- `review_save_suggestion` schaltet einen Speichervorschlag nach deiner Ablehnung für sein Projekt ab; `decision:"reset"` stellt ihn wieder her (nächster Abschnitt).

### Speichervorschlagsentscheidungen (seit 1.2.0)

`review_save_suggestion` blendet nach ausdrücklicher Nutzerablehnung genau den gezeigten Stop-Speichervorschlag in seinem Projekt aus. Erforderlich sind `id`, `decision:"reject"`, `write_origin:"user-directed"` und `evidence`; `decision:"reset"` erlaubt die erneute Lieferung. Das Werkzeug ist auf den Oberflächen write und full verfügbar. [[Pending Relay]] beschreibt MCP, HTTP, CLI, Identität und Datenschutzgrenzen.
