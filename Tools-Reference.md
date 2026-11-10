# Tools Reference

## 🇬🇧 English

This is a compact reference for version 1.1.0. Response metadata such as `score_kind`, `score_arms`, `score_version` and `revision` matters when interpreting results; consult [[How Recall Works]] and the linked tool schema.

The daemon exposes these tools over MCP (to AI clients) and REST (`POST /api/v1/<tool>`). The maintained schemas are split into [memory tool definitions](https://github.com/n0mad-ai/bastra-recall/blob/main/packages/daemon/src/tool-defs-memory.ts) and their neighbouring definition modules.

### `recall`

Search the vault. Step 1 of a two-step flow — returns lean candidates, no bodies. Call `load_memory` only for the hits you actually need.

| Param | Type | Default | Notes |
|---|---|---|---|
| `query` | string | — | Natural-language query or a description of what you're about to do. Required unless `queries` is supplied. |
| `k` | number | 5 | Max results (1–20). |
| `scope` | string | — | Exact-match filter, e.g. `carnexus`, `user-preference`. |
| `type` | string | — | Exact-match filter, e.g. `lesson`, `decision`, `project-fact`. |
| `verbosity` | `"lean"` \| `"full"` | `"lean"` | `full` adds `matched_terms`, `mode`, `hop`, `topic_path`, the `stages` block, and the untruncated summary. |
| `min_score` | number | 30 | Filter by rank score, not a confidence probability. See [[How Recall Works]]. |
| `max_tokens` | number | unset | Optional estimated response budget, available in 1.0. |

**Lean hit:** `{ id, title, type, scope, summary, score }` (summary ~160 chars). **Full hit** additionally: `{ matched_terms, mode, hop, topic_path }` + full summary.

### `load_memory`

Load one memory's content by id. Step 2 of the recall flow.

| Param | Type | Default | Notes |
|---|---|---|---|
| `id` | string | — | The memory slug (no `.md`). Required unless `queries` is supplied. |
| `verbosity` | `"lean"` \| `"full"` | `"lean"` | `lean` = essential frontmatter + body without the auto-related block. `full` = complete frontmatter (`related_via` cosines, `source`, `confidence`, …) + raw body. |

Lean frontmatter keys: `id, title, type, scope, summary, topic_path, tags, recall_when, related, created, updated`.

### `save_memory`

Persist a memory as a Markdown file with YAML frontmatter. Save autonomously on a memory-worthy moment (correction, durable rule, finalized decision); don't wait to be asked.

Key fields: `title`, `type` (`lesson` \| `preference` \| `user-preference` \| `project-fact` \| `decision` \| `workflow` \| `meta-working` \| `reference`), `summary` (≤400 chars), `body`, `topic_path`, `tags`, `scope`, and **`recall_when`** — 2–4 concrete trigger phrases, the highest-weighted search field. `overwrite: true` updates an existing id instead of erroring. `write_origin` (`user-directed` | `agent-session` | `capture-review`, since v0.8.0) records who authored the memory: set `user-directed` only when the human explicitly asked to remember something — such memories are exempt from automated lifecycle passes (curator); omitted = `agent-session`, and an overwrite without the field preserves the existing provenance. Since v0.8.2 three optional human-memory axes join the schema (see [[Valence and Reflex]]): `salience` (0–1, slows staleness aging and feeds the shadow-gated ranking multiplier), `emotion` (`frustration` \| `success` \| `risk` \| `neutral`, rendered as the map's valence glow), and `recall_mode: "reflex"` (deterministic prompt-triggered injection — set only after explicit user confirmation). An overwrite without these fields preserves existing values.

Admission rules (v0.8.0): no negative capability claims (capture the fix, not the failure as a constraint), no stale-in-7-days artifacts (task progress, PR numbers), declarative facts instead of imperative self-directives. `save_quality` flags obvious violations as advisories.

### `edit_memory`

Update part of an existing memory with a text replacement, appended text or supported frontmatter changes. Read it with `load_memory` first and pass the returned `revision` as `expected_revision` to detect concurrent edits. This tool is available in 1.0; see the [changelog](https://github.com/n0mad-ai/bastra-recall/blob/main/CHANGELOG.md) for release availability. The [tool schema](https://github.com/n0mad-ai/bastra-recall/blob/main/packages/daemon/src/tool-defs-memory.ts) defines exact parameters.

### `archive_memory`

Retire a memory into the vault trash — recoverable, never `rm`. Added in v0.8.5 as the closing move of **intake adoption**: once an imported memory has been rewritten into the full format as a new memory, `archive_memory` clears the original out of the living vault. `superseded_by` is stamped into the archived copy, so a later audit can see from the trash folder where each memory was adopted to.

Takes `id` and an optional `superseded_by`. It is **not** a general delete: use it for intake originals you have just adopted, or for a memory the user explicitly retires — never to tidy up on your own initiative.

### `find_document` / `read_document`

Search and read documents in the vault (PDFs, scans with OCR), separate from memories.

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
- `find_code` locates symbols; `find_affected_files` returns import/call dependents for an enabled repository. These are candidates to verify, not proof of complete impact. See [[Code Awareness]].
- `review_draft` takes `id` and `decision: "confirm" | "reject"`. Confirmation records a verdict only; it saves nothing and never starts promotion. Rejection closes the draft with a fingerprint against identical recapture. Search-only tool surfaces omit it. See [[Local Drafts]].
- Successful write tools can show a save notice; refusals stay silent. Re-register clients after updating, review Codex hooks, and use `BASTRA_SAVE_NOTICE=0` to disable. See [[Codex Save Notices]].

### Additional 1.1.8 capabilities

- `list_rules` (read-only, on search, write and full surfaces) returns the rulebook catalog in pages: IDs, titles, delivery tier, scope, descriptions, revisions, `catalog_hash`, `total`, `next_cursor` and `end`. Follow `next_cursor` until `end=true`, then load the bodies you need with `load_memory`. See [[Rulebook]].
- `rulebook_check` records the assistant's self-report for the current round: `applicable: [ids]`, optional `not_applicable: [{id, reason}]` and an optional `task` stage (`translate-only`, `draft-for-review`, `approved-copy`, `none`). It is available on every surface. It is not proof of compliance or user approval. See [[Rulebook]].
- `validate_artifact` (write and full surfaces) checks copy-ready text for a size-limited channel, for example `{ "text": "…", "channel": "discord-dm", "normalize": "none" }`. It splits only at paragraph, line, sentence or word boundaries and never shortens or rewrites the text. See the [usage guide](https://github.com/n0mad-ai/bastra-recall/blob/main/docs/USAGE.md).

### Save proposal decisions on current main

`review_save_suggestion` suppresses an exact displayed Stop save proposal in its project after explicit user rejection. It requires `id`, `decision:"reject"`, `write_origin:"user-directed"` and `evidence`; `decision:"reset"` restores eligibility. The tool is available on the write and full surfaces. [[Pending Relay]] documents MCP, HTTP, CLI, identity and privacy limits.

## 🇩🇪 Deutsch

Dies ist eine Kurzreferenz zur Version 1.1.0. Antwortmetadaten wie `score_kind`, `score_arms`, `score_version` und `revision` sind für die Auswertung wichtig; siehe [[How Recall Works]] und das verlinkte Tool-Schema.

Der Daemon stellt diese Tools über MCP (für AI-Clients) und REST (`POST /api/v1/<tool>`) bereit. Die gepflegten Schemas sind in [Memory-Tool-Definitionen](https://github.com/n0mad-ai/bastra-recall/blob/main/packages/daemon/src/tool-defs-memory.ts) und benachbarte Definitionsmodule aufgeteilt.

### `recall`

Vault durchsuchen. Schritt 1 eines Zwei-Schritt-Flows — liefert lean Kandidaten, keine Bodies. `load_memory` nur für die Hits aufrufen, die du wirklich brauchst.

| Param | Typ | Default | Hinweise |
|---|---|---|---|
| `query` | string | — | Natural-Language-Query oder Beschreibung dessen, was du gleich tust. Pflicht, außer wenn `queries` angegeben ist. |
| `k` | number | 5 | Max. Ergebnisse (1–20). |
| `scope` | string | — | Exact-Match-Filter, z.B. `carnexus`, `user-preference`. |
| `type` | string | — | Exact-Match-Filter, z.B. `lesson`, `decision`, `project-fact`. |
| `verbosity` | `"lean"` \| `"full"` | `"lean"` | `full` ergänzt `matched_terms`, `mode`, `hop`, `topic_path`, den `stages`-Block und die ungekürzte summary. |
| `min_score` | number | 30 | Nach Rangwert filtern, nicht nach einer Vertrauenswahrscheinlichkeit. Siehe [[How Recall Works]]. |
| `max_tokens` | number | nicht gesetzt | Optionales geschätztes Antwortbudget, verfügbar in 1.0. |

**Lean-Hit:** `{ id, title, type, scope, summary, score }` (summary ~160 Zeichen). **Full-Hit** zusätzlich: `{ matched_terms, mode, hop, topic_path }` + volle summary.

### `load_memory`

Inhalt einer Memory per id laden. Schritt 2 des Recall-Flows.

| Param | Typ | Default | Hinweise |
|---|---|---|---|
| `id` | string | — | Der Memory-Slug (ohne `.md`). **Pflicht.** |
| `verbosity` | `"lean"` \| `"full"` | `"lean"` | `lean` = essenzielle Frontmatter + body ohne Auto-Related-Block. `full` = komplette Frontmatter (`related_via`-Cosines, `source`, `confidence`, …) + roher body. |

Lean-Frontmatter-Keys: `id, title, type, scope, summary, topic_path, tags, recall_when, related, created, updated`.

### `save_memory`

Eine Memory als Markdown-File mit YAML-Frontmatter persistieren. Autonom speichern bei einem memory-würdigen Moment (Korrektur, dauerhafte Regel, finale Entscheidung); nicht auf Aufforderung warten.

Kernfelder: `title`, `type` (`lesson` \| `preference` \| `user-preference` \| `project-fact` \| `decision` \| `workflow` \| `meta-working` \| `reference`), `summary` (≤400 Zeichen), `body`, `topic_path`, `tags`, `scope`, und **`recall_when`** — 2–4 konkrete Trigger-Phrasen, das höchstgewichtete Suchfeld. `overwrite: true` aktualisiert eine bestehende id statt zu erroren. `write_origin` (`user-directed` | `agent-session` | `capture-review`, seit v0.8.0) hält fest, wer die Memory verfasst hat: `user-directed` nur setzen, wenn der Mensch explizit ums Merken gebeten hat — solche Memories sind für automatisierte Lifecycle-Pässe (Curator) tabu; weggelassen = `agent-session`, ein Overwrite ohne das Feld erhält die bestehende Provenance. Seit v0.8.2 ergänzen drei optionale Human-Memory-Achsen das Schema (siehe [[Valence and Reflex]]): `salience` (0–1, verlangsamt das Staleness-Altern und speist den shadow-gegateten Ranking-Multiplikator), `emotion` (`frustration` \| `success` \| `risk` \| `neutral`, in der Map als Valence-Glow gerendert) und `recall_mode: "reflex"` (deterministische prompt-getriggerte Injektion — nur nach expliziter User-Bestätigung setzen). Ein Overwrite ohne diese Felder erhält bestehende Werte.

Admission-Rules (v0.8.0): keine negativen Capability-Behauptungen (den Fix festhalten, nicht das Scheitern als Constraint), keine In-7-Tagen-stale-Artefakte (Task-Fortschritt, PR-Nummern), deklarative Fakten statt imperativer Selbst-Direktiven. `save_quality` markiert offensichtliche Verstöße als Advisories.

### `edit_memory`

Aktualisiere Teile einer bestehenden Erinnerung durch Textersetzung, Ergänzungen oder unterstützte Metadatenänderungen. Lies sie vorher mit `load_memory` und übergib die zurückgegebene `revision` als `expected_revision`, um gleichzeitige Änderungen zu erkennen. Dieses Tool ist in 1.0 verfügbar; Versionsdetails siehe [Changelog](https://github.com/n0mad-ai/bastra-recall/blob/main/CHANGELOG.md), genaue Parameter siehe [Tool-Schema](https://github.com/n0mad-ai/bastra-recall/blob/main/packages/daemon/src/tool-defs-memory.ts).

### `archive_memory`

Eine Memory in den Vault-Trash zurückziehen — wiederherstellbar, nie `rm`. Seit v0.8.5 der Abschluss der **Intake-Adoption**: Sobald eine importierte Memory als neue Memory ins Vollformat überführt wurde, räumt `archive_memory` das Original aus dem lebenden Vault. `superseded_by` wird in die archivierte Kopie gestempelt, damit ein späteres Audit am Trash-Ordner ablesen kann, wohin adoptiert wurde.

Nimmt `id` und optional `superseded_by`. **Kein** generisches Delete: gedacht für Intake-Originale, die gerade adoptiert wurden, oder für eine Memory, die der Nutzer ausdrücklich zurückzieht — niemals zum eigenmächtigen Aufräumen.

### `find_document` / `read_document`

Dokumente im Vault durchsuchen und lesen (PDFs, Scans mit OCR), getrennt von Memories.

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
- `find_code` findet Symbole; `find_affected_files` liefert Import-/Aufrufabhängigkeiten für ein aktiviertes Repository. Das sind zu prüfende Kandidaten, kein Beweis vollständiger Auswirkungen. Siehe [[Code Awareness]].
- `review_draft` nimmt `id` und `decision: "confirm" | "reject"`. Bestätigung vermerkt nur ein Urteil; sie speichert nichts und startet nie Beförderung. Ablehnung schließt den Entwurf mit einem Fingerabdruck gegen identische erneute Erfassung. Reine Such-Tool-Oberflächen enthalten es nicht. Siehe [[Local Drafts]].
- Erfolgreiche Schreibwerkzeuge können einen Speicherhinweis zeigen; Verweigerungen bleiben still. Nach dem Update Clients neu registrieren, Codex-Hooks prüfen und mit `BASTRA_SAVE_NOTICE=0` deaktivieren. Siehe [[Codex Save Notices]].

### Weitere Funktionen aus 1.1.8

- `list_rules` (nur lesend, auf Such-, Schreib- und Voll-Oberfläche) liefert den Regelbuch-Katalog in Seiten: IDs, Titel, Zustellart, Scope, Beschreibungen, Revisionen, `catalog_hash`, `total`, `next_cursor` und `end`. Folge `next_cursor` bis `end=true` und lade benötigte Texte mit `load_memory`. Siehe [[Rulebook]].
- `rulebook_check` vermerkt die Selbstauskunft des Assistenten für die aktuelle Runde: `applicable: [ids]`, optional `not_applicable: [{id, reason}]` und optional eine `task`-Stufe (`translate-only`, `draft-for-review`, `approved-copy`, `none`). Es steht auf jeder Oberfläche bereit. Es beweist weder Regelbefolgung noch eine Freigabe durch dich. Siehe [[Rulebook]].
- `validate_artifact` (Schreib- und Voll-Oberfläche) prüft kopierfertigen Text für einen Kanal mit Zeichengrenze, zum Beispiel `{ "text": "…", "channel": "discord-dm", "normalize": "none" }`. Es teilt nur an Absatz-, Zeilen-, Satz- oder Wortgrenzen und kürzt oder ändert den Text nie. Siehe [Nutzungshandbuch](https://github.com/n0mad-ai/bastra-recall/blob/main/docs/USAGE.md).

### Speichervorschlagsentscheidungen auf aktuellem main

`review_save_suggestion` blendet nach ausdrücklicher Nutzerablehnung genau den gezeigten Stop-Speichervorschlag in seinem Projekt aus. Erforderlich sind `id`, `decision:"reject"`, `write_origin:"user-directed"` und `evidence`; `decision:"reset"` erlaubt die erneute Lieferung. Das Werkzeug ist auf den Oberflächen write und full verfügbar. [[Pending Relay]] beschreibt MCP, HTTP, CLI, Identität und Datenschutzgrenzen.
