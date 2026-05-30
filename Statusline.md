# Statusline & Live Feedback

> What bastra-recall shows while it works — the persistent statusline segment and the live phrases under a running tool call.
> Was bastra-recall während der Arbeit anzeigt — das persistente Statusline-Segment und die Live-Phrasen unter einem laufenden Tool-Call.

---

## 🇬🇧 English

bastra-recall surfaces its activity in **two** live channels inside Claude Code:

1. the **statusline segment** — the persistent powerline at the very bottom.
2. the **progress line** — the text under a running tool call (`Calling bastra-recall …`).

### 1. The statusline segment

Package `@bastra-recall/statusline` (owloops/claude-powerline vendored + a native `bastra` segment). It reads a per-session feed that the daemon's MCP forwarder writes to `~/.bastra/statusline/<claude-session-pid>.json`, and renders one of three states:

| State | Looks like | When |
|---|---|---|
| **idle** | `bastra · 182 memories` | no bastra tool call this turn |
| **done (loads only)** | `✓ bastra · 2 calls · 12ms · Krame im Gedächtnis …` | tool calls finished, no recall |
| **done (with recall)** | `✓ bastra · 3 calls · 14 hits · 142ms · Da, bitte.` | a recall ran this turn |

- **calls** — every bastra tool call this turn (`recall` + `load_memory` / `save_memory` / `find_document` / …).
- **hits** — recalls only; omitted when 0.
- **ms** — summed duration of all bastra calls this turn (e.g. two ~6 ms loads → ~12 ms; a recall ~120 ms).
- the trailing **phrase** persists for ~10 s (TTL), then the banner drops back to the bare stats.

The feed is namespaced by the `claude` ancestor PID — Claude Code sends no session id to MCP servers ([anthropics/claude-code#41836](https://github.com/anthropics/claude-code/issues/41836)) — so concurrent sessions never clobber each other's counters. The turn boundary is detected via a `turn_id` the prompt-hook stamps, so `recall_count` stays correct even across parallel recalls.

**Setup** (`bastra install claude-code` wires this for you):

```json
"statusLine": {
  "type": "command",
  "command": "node …/packages/statusline/dist/index.mjs --style=powerline",
  "refreshInterval": 1
}
```

`refreshInterval` is in **seconds**, minimum `1`.

### 2. The progress line (`Calling bastra-recall …`)

During a tool call the forwarder sends MCP `notifications/progress` with a banter phrase; Claude Code renders it under the collapsed tool call, e.g. `└ Krame im Gedächtnis … (100%)`.

- **recall** streams one phrase per pipeline stage (`query.parse → bm25.search → vector.search → …`), so the line changes as the recall progresses — phrase-first, e.g. `Stichwörter durchforsten … · 15ms`.
- **non-streaming tools** (`load_memory`, `save_memory`, …) emit one phrase per call; a series of them shows changing banter.
- Requires Claude Code **≥ 2.1.153** — earlier versions did not render MCP progress in the collapsed tool view ([anthropics/claude-code#51713](https://github.com/anthropics/claude-code/issues/51713)).

### Banter configuration

| env var | values | effect |
|---|---|---|
| `BASTRA_BANTER` | `on` (default) · `terse` · `off` | `terse`/`off` → no phrases (statusline falls back to the raw stage name) |
| `BASTRA_BANTER_LANG` | `en` (default) · `de` | language of the phrases |

Set these in the MCP server's `env` block in `~/.claude.json` (the forwarder reads them). Phrases live in `@bastra-recall/core` (`recall-banter.ts`): per-stage pools for `recall`, plus per-tool pools for `load_memory` & co.

### Notes & limits

- The statusline refreshes at most ~1×/s plus on events, with a hardcoded ~300 ms debounce — enough for the done-banner, **not** for animating a sub-second recall. The live, changing phrases therefore appear in the **progress line**, not the statusline; the statusline's job is the persistent per-turn summary.
- `hits`/`ms` are entangled only at render time: `hits` show only with a recall, `ms` whenever any tool ran — so a `load_memory`-only turn reads `2 calls · 12ms` with no misleading `0 hits`.

---

## 🇩🇪 Deutsch

bastra-recall zeigt seine Aktivität in **zwei** Live-Kanälen innerhalb von Claude Code:

1. das **Statusline-Segment** — die persistente Powerline ganz unten.
2. die **Progress-Zeile** — der Text unter einem laufenden Tool-Call (`Calling bastra-recall …`).

### 1. Das Statusline-Segment

Paket `@bastra-recall/statusline` (owloops/claude-powerline vendored + ein natives `bastra`-Segment). Es liest einen Per-Session-Feed, den der MCP-Forwarder des Daemons nach `~/.bastra/statusline/<claude-session-pid>.json` schreibt, und rendert einen von drei Zuständen:

| Zustand | Sieht so aus | Wann |
|---|---|---|
| **idle** | `bastra · 182 memories` | kein bastra-Tool-Call in diesem Turn |
| **done (nur Loads)** | `✓ bastra · 2 calls · 12ms · Krame im Gedächtnis …` | Tool-Calls fertig, kein recall |
| **done (mit recall)** | `✓ bastra · 3 calls · 14 hits · 142ms · Da, bitte.` | ein recall lief in diesem Turn |

- **calls** — jeder bastra-Tool-Call dieses Turns (`recall` + `load_memory` / `save_memory` / `find_document` / …).
- **hits** — nur recalls; bei 0 weggelassen.
- **ms** — Summe der Dauern aller bastra-Calls dieses Turns (z. B. zwei ~6 ms-Loads → ~12 ms; ein recall ~120 ms).
- die abschließende **Phrase** bleibt ~10 s stehen (TTL), danach fällt der Banner auf die nackten Stats zurück.

Der Feed wird über die `claude`-Vorfahren-PID namespaced — Claude Code sendet keine Session-ID an MCP-Server ([anthropics/claude-code#41836](https://github.com/anthropics/claude-code/issues/41836)) — sodass parallele Sessions sich nicht gegenseitig die Zähler überschreiben. Die Turn-Grenze wird über eine `turn_id` erkannt, die der Prompt-Hook stempelt; so bleibt `recall_count` auch bei parallelen Recalls korrekt.

**Einrichtung** (`bastra install claude-code` erledigt das für dich):

```json
"statusLine": {
  "type": "command",
  "command": "node …/packages/statusline/dist/index.mjs --style=powerline",
  "refreshInterval": 1
}
```

`refreshInterval` ist in **Sekunden**, Minimum `1`.

### 2. Die Progress-Zeile (`Calling bastra-recall …`)

Während eines Tool-Calls sendet der Forwarder MCP-`notifications/progress` mit einer Banter-Phrase; Claude Code rendert sie unter dem collapsed Tool-Call, z. B. `└ Krame im Gedächtnis … (100%)`.

- **recall** streamt eine Phrase pro Pipeline-Stage (`query.parse → bm25.search → vector.search → …`), die Zeile wechselt also mit dem Recall-Fortschritt — Phrase zuerst, z. B. `Stichwörter durchforsten … · 15ms`.
- **nicht-streamende Tools** (`load_memory`, `save_memory`, …) feuern eine Phrase pro Call; eine Serie zeigt wechselnde Banter.
- Benötigt Claude Code **≥ 2.1.153** — frühere Versionen rendern MCP-Progress nicht im collapsed Tool-View ([anthropics/claude-code#51713](https://github.com/anthropics/claude-code/issues/51713)).

### Banter-Konfiguration

| env-Variable | Werte | Wirkung |
|---|---|---|
| `BASTRA_BANTER` | `on` (Default) · `terse` · `off` | `terse`/`off` → keine Phrasen (Statusline fällt auf den rohen Stage-Namen zurück) |
| `BASTRA_BANTER_LANG` | `en` (Default) · `de` | Sprache der Phrasen |

Im `env`-Block des MCP-Servers in `~/.claude.json` setzen (der Forwarder liest sie). Die Phrasen liegen in `@bastra-recall/core` (`recall-banter.ts`): Pro-Stage-Pools für `recall` plus Pro-Tool-Pools für `load_memory` & Co.

### Hinweise & Grenzen

- Die Statusline rendert höchstens ~1×/s plus bei Events, mit einem hartcodierten ~300 ms-Debounce — genug für den Done-Banner, **nicht** für eine Animation eines Sub-Sekunden-Recalls. Die lebendigen, wechselnden Phrasen erscheinen deshalb in der **Progress-Zeile**, nicht in der Statusline; die Statusline liefert die persistente Pro-Turn-Zusammenfassung.
- `hits`/`ms` sind nur beim Rendern entkoppelt: `hits` erscheinen nur mit einem recall, `ms` sobald irgendein Tool lief — ein reiner `load_memory`-Turn liest sich also `2 calls · 12ms` ohne irreführende `0 hits`.
