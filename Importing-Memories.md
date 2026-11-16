# Importing Memories

## 🇬🇧 English

Bring useful context from other tools with `bastra import`. Memory lists, chat extracts and rules are staged in **`import-review.md`** for review with your assistant. Whole-folder imports are different: `bastra import vault` writes into a separate intake area without reviewing each memory first. Onboarding answers are also saved directly, because you supply them yourself.

### 0. No exports? The onboarding interview

A fresh vault offers to seed itself even without anything to import: pick what your memory will mainly hold — code & projects, company & decisions, life & knowledge, or a mix — and answer a handful of persona-aware questions (7 total, 3 optional). Every answer becomes a profile memory immediately (`write_origin: "user-directed"` — you answered in person, no review gate needed). Three surfaces, one interview: the [[web UI|Web UI]] opens it by itself on a fresh vault, `bastra onboard` runs it in the terminal, and your AI session offers it conversationally — the most adaptive of the three. `bastra onboard skip` stops the nudge; re-running the interview overwrites your profile memories in place.

### 1. Memory lists

```bash
bastra import memories.txt             # a file
pbpaste | bastra import - chatgpt      # or paste via stdin
```

Where to get the list:

| Tool | Path |
|---|---|
| ChatGPT | Settings → Personalization → Manage memories → copy |
| Claude | Settings → memory text → copy |
| Gemini | Settings → Saved Info → copy |

One fact per line; bullets, numbering and JSON string arrays are all fine. The source label (`chatgpt`, `claude`, `gemini`, `text`) is detected from the filename or passed as the second argument. The [[web UI|Web UI]] carries a visual sibling of this path: the dialog behind **Import** in the navigation.

### 2. Full chat history (conversations.json)

```bash
bastra import conversations.json       # the official ChatGPT/Claude data export
```

This never stages raw chat history. The CLI keeps only **your own messages** (assistant turns are dropped), and queues them locally under `~/.bastra/` — the queue is deleted when mining completes, and `bastra import clear` discards it anytime. Your assistant reads chunks to extract memories; a cloud-backed assistant may process that text with its provider. See [[Privacy]].

Your AI session does the actual extraction — a session-grade model, not a local 4b one. The session hook announces a pending queue, so you can just say *"mine the imported chat history"*: the session runs `bastra import mine` (one chunk of ~16k characters, newest conversations first), distills durable lessons, decisions and preferences, stages them as candidates, and repeats until the queue is drained. This is where years of chat history pay out.

### 3. Local rules files

```bash
bastra import rules
```

Scans the working directory for `CLAUDE.md`, `AGENTS.md`, `.cursorrules` and `.cursor/rules/`, plus the global `~/.claude/CLAUDE.md`, and stages their **list lines** (prose, headings and fenced code stay out — rules files encode one rule per bullet). Rules files are dense with durable preferences; the review step is where project-specific noise gets filtered.

### 4. Whole folders (no review gate)

```bash
bastra import vault <dir> [label]
```

Imports a whole folder of foreign memory files in one command — the exception to the review gate, meant for bulk migrations of an existing vault-like collection. A tolerant Claude-Code adapter reads both frontmatter variants, files with or without wikilinks, and frontmatter-less legacy notes; everything else falls back to a generic markdown adapter (title from the first H1 or filename). The set lands isolated under `memories/imported/<label>/` with namespaced ids and its own scope: nothing existing is read or modified, re-import is idempotent, and deleting that one folder removes the whole set. Hand-maintained index files are recognized as navigation and skipped. The import dialog of the [[web UI|Web UI]] has a matching folder section with a directory picker.

### The review gate

Foreign memories are exactly what the vault's admission rules warn about: stale facts, negative capability claims, imperative self-directives. That is why lists, chat extracts and rules stage candidates for review; the whole-folder path above is the explicit exception. Your next AI session sees the open candidates via the session hook and offers to distill them: accepted items become real memories (typed, triggered, deduped, stamped `write_origin: "capture-review"`); rejected ones are ticked off and never resurface — the staging file dedupes against every entry, including rejected ones.

### Intake adoption *(v0.8.5)*

`bastra import vault` lands foreign memories in an isolated intake area (`memories/imported/<label>/`, scope = the import label, tag `imported`). They are findable immediately, but they carry only transcribed metadata: no real `recall_when`, no relations. Writing all of that up front would mean inventing triggers for memories nobody has used yet.

So the missing structure is minted at the one moment it exists for free — **when a memory actually proves useful**. If a hit from the intake area genuinely helps the task at hand, it is adopted right there: rewritten into the full format, with `recall_when` built from the trigger that just fired, links to the memories it connects with, and `source: "migrated:<original-id>"`. The original then goes to the trash via [`archive_memory`](https://github.com/n0mad-ai/bastra-recall/wiki/Tools-Reference#archive_memory) with `superseded_by` stamped on it, so the adoption stays auditable from both ends. At most one adoption per turn — it must never derail the work you were doing.

The curator watches for intake memories that keep earning their recalls (≥ 2 acted-on recalls in 30 days, `BASTRA_ADOPTION_PROMOTION_MIN`) and proposes them as adoption candidates through the pending-suggestions relay. It only ever proposes; it never rewrites a memory by itself.

---

### Import client memory folders (1.0.1)

`bastra doctor` lists Claude Code project memory folders and `~/.codex/memories`, with counts not yet in the vault. `bastra import clients --dry-run` previews and `bastra import clients` imports them under separate labels through the folder-import path (adapter, audit trail, idempotent reruns). Home-directory projects use the neutral `claude-code-home` label; an old user-name label is migrated without duplicating notes. Folder import warns about repaired/cut triggers, keeps Unicode letters/marks and skips notes containing only a type word with no meaningful text. See [[Doctor]] and [[Vault Reconciliation]].

## 🇩🇪 Deutsch

Übernimm nützlichen Kontext aus anderen Tools mit `bastra import`. Memory-Listen, Chat-Auszüge und Regeln landen in **`import-review.md`** zur gemeinsamen Prüfung mit deinem Assistenten. Ordnerimporte funktionieren anders: `bastra import vault` schreibt ohne Einzelprüfung in einen getrennten Importbereich. Auch Onboarding-Antworten werden direkt gespeichert, weil du sie selbst eingibst.

### 0. Keine Exporte? Das Onboarding-Interview

Ein frischer Vault bietet an, sich auch ohne Import-Material zu befüllen: Du wählst, was dein Gedächtnis hauptsächlich halten soll — Code & Projekte, Firma & Entscheidungen, Leben & Wissen oder ein Mix — und beantwortest eine Handvoll persona-bewusster Fragen (7 insgesamt, 3 optional). Jede Antwort wird sofort ein Profil-Memory (`write_origin: "user-directed"` — du hast selbst geantwortet, kein Review-Gate nötig). Drei Oberflächen, ein Interview: Die [Weboberfläche](Web-UI#deutsch) öffnet es bei frischem Vault von selbst, `bastra onboard` führt es im Terminal, und deine AI-Session bietet es im Gespräch an — die adaptivste der drei. `bastra onboard skip` beendet die Erinnerung; ein erneuter Durchlauf überschreibt die Profil-Memories an Ort und Stelle.

### 1. Memory-Listen

```bash
bastra import memories.txt             # eine Datei
pbpaste | bastra import - chatgpt      # oder Paste via stdin
```

Wo du die Liste findest:

| Tool | Pfad |
|---|---|
| ChatGPT | Settings → Personalization → Manage memories → kopieren |
| Claude | Settings → Memory-Text → kopieren |
| Gemini | Settings → Saved Info → kopieren |

Ein Fakt pro Zeile; Bullets, Nummerierung und JSON-String-Arrays funktionieren alle. Das Quell-Label (`chatgpt`, `claude`, `gemini`, `text`) wird aus dem Dateinamen erkannt oder als zweites Argument übergeben. Die [Weboberfläche](Web-UI#deutsch) trägt das visuelle Pendant dieses Wegs: den Dialog hinter **Import** in der Navigation.

### 2. Komplette Chat-History (conversations.json)

```bash
bastra import conversations.json       # der offizielle ChatGPT-/Claude-Daten-Export
```

Hier wird nie rohe Chat-History gestaged. Die CLI behält nur **deine eigenen Messages** (Assistant-Antworten fliegen raus) und queued sie lokal unter `~/.bastra/` — die Queue wird nach dem Mining gelöscht, und `bastra import clear` verwirft sie jederzeit. Dein Assistent liest Abschnitte zur Extraktion; ein cloudbasierter Assistent kann diese bei seinem Anbieter verarbeiten. Siehe [[Privacy]].

Die eigentliche Extraktion macht deine AI-Session — ein Session-Modell, kein lokales 4b-Modell. Der Session-Hook meldet eine wartende Queue, du sagst einfach *„durchsuche die importierte Chat-History"*: Die Session ruft `bastra import mine` auf (ein Chunk mit ~16k Zeichen, neueste Conversations zuerst), destilliert dauerhafte Lessons, Entscheidungen und Präferenzen, staged sie als Kandidaten und wiederholt das, bis die Queue leer ist. Hier zahlen sich Jahre an Chat-History aus.

### 3. Lokale Rules-Dateien

```bash
bastra import rules
```

Scannt das Arbeitsverzeichnis nach `CLAUDE.md`, `AGENTS.md`, `.cursorrules` und `.cursor/rules/` plus das globale `~/.claude/CLAUDE.md` und staged deren **Listen-Zeilen** (Prosa, Überschriften und Code-Fences bleiben draußen — Rules-Dateien codieren eine Regel pro Bullet). Rules-Dateien sind dicht an dauerhaften Präferenzen; im Review-Schritt wird projekt-spezifisches Rauschen gefiltert.

### 4. Ganze Ordner (ohne Review-Gate)

```bash
bastra import vault <dir> [label]
```

Importiert einen ganzen Ordner fremder Memory-Dateien in einem Befehl — die Ausnahme vom Review-Gate, gedacht für Bulk-Migrationen einer bestehenden vault-artigen Sammlung. Ein toleranter Claude-Code-Adapter liest beide Frontmatter-Varianten, Dateien mit und ohne Wikilinks sowie frontmatter-lose Legacy-Notizen; alles andere fängt ein generischer Markdown-Adapter ab (Titel aus erster H1 oder Dateiname). Das Set landet isoliert unter `memories/imported/<label>/` mit namespaced ids und eigenem Scope: Nichts Bestehendes wird gelesen oder verändert, Re-Import ist idempotent, und das Löschen dieses einen Ordners entfernt das ganze Set. Hand-gepflegte Index-Dateien werden als Navigation erkannt und übersprungen. Der Import-Dialog der [Weboberfläche](Web-UI#deutsch) hat eine passende Ordner-Sektion mit Verzeichnis-Picker.

### Das Review-Gate

Fremde Memories sind genau das, wovor die Admission-Rules des Vaults warnen: veraltete Fakten, negative Capability-Claims, imperative Selbst-Anweisungen. Deshalb werden Listen, Chat-Auszüge und Regeln zur Prüfung vorbereitet; der Ordnerimport oben ist die ausdrückliche Ausnahme. Deine nächste AI-Session sieht die offenen Kandidaten über den Session-Hook und bietet die Destillation an: Akzeptierte werden echte Memories (typisiert, mit Triggern, dedupliziert, gestempelt mit `write_origin: "capture-review"`); abgelehnte werden abgehakt und tauchen nie wieder auf — die Staging-Datei dedupliziert gegen jeden Eintrag, auch abgelehnte.

### Intake-Adoption *(v0.8.5)*

`bastra import vault` legt fremde Memories in einem isolierten Intake-Bereich ab (`memories/imported/<label>/`, Scope = das Import-Label, Tag `imported`). Sie sind sofort auffindbar, tragen aber nur übernommene Metadaten: kein echtes `recall_when`, keine Beziehungen. All das vorab zu schreiben hieße, Trigger für Memories zu erfinden, die noch niemand benutzt hat.

Die fehlende Struktur entsteht deshalb in dem einen Moment, in dem sie umsonst zu haben ist — **wenn eine Memory sich tatsächlich als nützlich erweist**. Hilft ein Treffer aus dem Intake-Bereich wirklich bei der laufenden Aufgabe, wird er genau dort adoptiert: ins Vollformat überführt, mit einem `recall_when` aus dem Trigger, der gerade gefeuert hat, mit Verknüpfungen zu den Memories, an die er anschließt, und mit `source: "migrated:<original-id>"`. Das Original wandert per [`archive_memory`](https://github.com/n0mad-ai/bastra-recall/wiki/Tools-Reference#archive_memory) in den Trash, `superseded_by` eingestempelt — die Adoption bleibt von beiden Seiten nachvollziehbar. Höchstens eine Adoption pro Zug; die eigentliche Arbeit darf sie nie unterbrechen.

Der Curator beobachtet, welche Intake-Memories ihre Recalls wiederholt verdienen (≥ 2 acted-on Recalls in 30 Tagen, `BASTRA_ADOPTION_PROMOTION_MIN`), und schlägt sie über den Pending-Suggestions-Kanal als Adoptionskandidaten vor. Er schlägt nur vor — er schreibt nie selbst um.

### Client-Memory-Ordner importieren (1.0.1)

`bastra doctor` listet Claude-Code-Projekt-Memory-Ordner und `~/.codex/memories` mit der Zahl noch nicht im Vault enthaltener Notizen. `bastra import clients --dry-run` zeigt die Vorschau, `bastra import clients` importiert sie unter getrennten Labels über den Ordnerimport (Adapter, Audit-Spur, idempotente Wiederholung). Home-Verzeichnis-Projekte heißen neutral `claude-code-home`; ein altes Benutzername-Label wird ohne Notiz-Dubletten migriert. Der Ordnerimport warnt über reparierte/gekürzte Trigger, erhält Unicode-Buchstaben/Markierungen und überspringt Notizen nur mit einem Typwort ohne sinnvollen Text. Siehe [[Doctor]] und [[Vault Reconciliation]].
