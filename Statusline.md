# Statusline & Live Feedback

> What bastra-recall shows while it works — the persistent statusline segment and the live phrases under a running tool call.
> Was bastra-recall während der Arbeit anzeigt — das persistente Statusline-Segment und die Live-Phrasen unter einem laufenden Tool-Call.

---

## 🇬🇧 English

Since 1.1.1, installation and updates preserve a user-selected `refreshInterval` (default: one second). Each tick reads Git status and ahead/behind counts together, with a fallback for Git before 2.17. Resumed Claude sessions resolve terminal width, tty and feed PID independently per parent process.

bastra-recall surfaces its activity in **two** live channels (and optional separate terminal panels) inside Claude Code:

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

### Configuring the segments

The "parts" of the statusline are **segments**, and they can only be changed through a **config file** (CLI flags / env vars only set theme, style and charset). The first file that exists wins:

1. `--config <path>` flag, or the `CLAUDE_POWERLINE_CONFIG` env var (`~` is expanded)
2. `<projectDir>/.claude-powerline.json`
3. `<cwd>/.claude-powerline.json`
4. `~/.claude/claude-powerline.json` ← the usual place for a global config
5. `~/.config/claude-powerline/config.json`

The file is deep-merged onto the built-in defaults, so you only list what you want to change. **One exception:** `display.lines` is an array — if you set it, it *replaces* the default lines wholesale, so list every segment you want on that line.

> ⚠️ `display.style` / `theme` / `charset` set in the file are overridden by the CLI flag in your `statusLine.command` (`--style=…`), which has the highest priority. The **segments** are unaffected — they come only from the file.

**Default-on:** `directory`, `git`, `model`, `weekly`, `context`, `agent`, `bastra`.
**Default-off:** `session`, `today`, `block`, `version`, `tmux`, `sessionId`, `metrics`, `thinking`, `cacheTimer`, `env`.

Every segment takes `enabled: true|false` plus its own options:

| Key | Part | Options (beyond `enabled`) |
|---|---|---|
| `directory` | working dir | `style: basename \| fish` |
| `git` | git status | `showSha, showWorkingTree, showOperation, showTag, showTimeSinceCommit, showStashCount, showUpstream, showRepoName` |
| `model` | active model | — |
| `session` | session cost/tokens | `type: tokens \| cost \| both`, `costSource`, `showUnits` |
| `today` | today's cost | `type: cost \| tokens \| both \| breakdown`, `showUnits` |
| `block` | 5h billing block | `type, burnType, displayStyle` |
| `weekly` | weekly usage | `displayStyle`, `pace, barLength, spanDays, sleep` ([pace view](#weekly-pace-view)) |
| `context` | context usage | `showPercentageOnly, displayStyle, autocompactBuffer, percentageMode: remaining \| used` |
| `metrics` | turn metrics | `showResponseTime, showLastResponseTime, showDuration, showMessageCount, showLinesAdded, showLinesRemoved` |
| `agent` | sub-agent | `showLabel` |
| `thinking` | thinking status | `showEnabled, showEffort` |
| `cacheTimer` | prompt-cache TTL | `displayMode: elapsed \| remaining, ttlSeconds` |
| `bastra` | bastra-recall status | — |
| `version` / `tmux` / `sessionId` / `env` | misc | `sessionId.showIdLabel`, `env.variable` (required), `env.prefix` |

Minimal example — drop the cost segments, show the git SHA, split across two lines:

```json
{
  "display": {
    "lines": [
      { "segments": {
        "directory": { "enabled": true, "style": "basename" },
        "git": { "enabled": true, "showSha": true },
        "model": { "enabled": true },
        "context": { "enabled": true },
        "bastra": { "enabled": true }
      } },
      { "segments": {
        "weekly": { "enabled": true },
        "agent": { "enabled": true }
      } }
    ]
  }
}
```

Changes apply on the next render (a new prompt) — no rebuild needed. For the full set of themeable colors and display styles see the upstream engine, [owloops/claude-powerline](https://github.com/Owloops/claude-powerline).

### Weekly pace view

The `weekly` segment can show your weekly usage against an even pace instead of a plain fill. The view is off by default. Turn it on in the statusline config file (see above) with `pace: true` plus a bar style. The example shows only the `weekly` entry; because `display.lines` replaces the default lines, keep the other segments you want on that line:

```json
{
  "display": {
    "lines": [
      { "segments": {
        "weekly": {
          "enabled": true,
          "pace": true,
          "displayStyle": "blocks-eighths",
          "barLength": 28,
          "spanDays": 2,
          "sleep": { "start": 23, "end": 7 }
        }
      } }
    ]
  }
}
```

The bar shows a window around a time mark (`┃`, or `|` for ASCII bars). The mark always sits in the middle and stands where an even pace across the week would be right now. The fill is what you have used: if it ends before the mark, the blue part up to the mark is the reserve you can still spend without getting ahead of pace; fill past the mark is usage ahead of pace. Used quota is drawn dark. The label is the weekly used percentage; this view does not show the time until the reset.

| Option | Default | Meaning |
|---|---|---|
| `pace` | `false` | Turns the pace view on. |
| `displayStyle` | `text` | Bar style. With `text` the segment shows only the percentage, no bar. Any bar style works; the new style `blocks-eighths` fills in steps of 1/8 cell. |
| `barLength` | `10` | Number of bar cells, 1 to 60. |
| `spanDays` | `2` | Days shown on each side of the mark. Usage further ahead or behind runs to the edge of the bar. |
| `sleep` | none | Local sleep hours as `{ "start": 23, "end": 7 }` (whole hours, may cross midnight). Sleeping hours are left out of the even pace, so the mark stands still at night. |

Limits: the pace view exists only in the Claude Code status line with the styles `powerline`, `minimal` and `capsule`. The style `tui` ignores it, and the cmux panel and the Codex panel do not show it. The 50 % and 80 % warning colours of the normal weekly segment do not apply in the pace view; the segment keeps its theme colours. The bar colours follow the colour depth (`colorCompatibility`, `NO_COLOR`): without colours the bar is drawn without colour codes, and used quota and reserve then look the same. Contributed by @zzallirog ([#1761](https://github.com/n0mad-ai/bastra-recall/pull/1761)).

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

- At the default one-second interval, the statusline refreshes at most ~1×/s plus on events, with a hardcoded ~300 ms debounce — enough for the done-banner, **not** for animating a sub-second recall. The live, changing phrases therefore appear in the **progress line**, not the statusline; the statusline's job is the persistent per-turn summary.
- `hits`/`ms` are entangled only at render time: `hits` show only with a recall, `ms` whenever any tool ran — so a `load_memory`-only turn reads `2 calls · 12ms` with no misleading `0 hits`.

---

### Codex Powerline panel

`bastra-codex-statusline --cmux` opens a compact live Powerline panel below the
Codex terminal in cmux. Run it from the Codex terminal's shell (or pass its
`CMUX_SURFACE_ID` as `--surface UUID` from another terminal). It binds to that
surface's registered Codex session, never whichever session happens to be newest.

The first row shows project/branch, model/reasoning, reported usage windows,
context usage, and the live vault size. The second shows successful searches,
returned candidates, memory/document loads, saves/edits, elapsed tool time, and
failures. Calls include other Bastra tools as well. Counters reset when Codex
reports `task_started` or `turn_started` with a changed or missing turn ID.
The live search stage comes from the existing Bastra feed; finished calls come
from Codex's transcript, so they are not counted twice.

```sh
bastra-codex-statusline --cmux
bastra-codex-statusline --session <id> --watch
bastra-codex-statusline --transcript /path/to/rollout.jsonl --json
bastra-codex-statusline --demo
```

For a source checkout, use `node packages/statusline/bin/bastra-codex-statusline`
after `npm run build --workspace=@bastra-recall/statusline`.

Usage percentages mean **used**, and quota windows are labeled by their actual
duration. Missing windows are omitted; missing context is `—`. Context is the
latest reported request token total divided by the reported context window;
it is a snapshot, not a tokenizer for messages still being composed. The token
counter is cumulative session usage, including repeated input. It is not the
context size or a cost estimate.

The panel reads local metadata only, never evaluates tool arguments and never
sends messages to Codex. It refreshes at 200 ms, reads JSONL incrementally and
supports resize, `--ascii`, `--no-color` and `NO_COLOR`. Close its tab or press
Ctrl-C to stop it. Start it again for a new session; it stays pinned to its original
session. cmux may enforce a minimum height for a pane (a split terminal area)
larger than the two display rows.

This is a separate panel, not a custom item in Codex's native footer. It requires
legacy JSONL history; paginated-only histories are not supported. Codex's rollout
format is version-dependent: unrecognized rows are ignored, unavailable sources
are shown as unavailable, and no missing measurement is replaced with a fake zero.

### Experimental Neural Console

`--design classic` preserves the first Neural Console; `--design orbital`
selects the alien cockpit; `--design ember` selects the borderless ember field.
All three read the same data and are independently selectable. In cmux follow mode, the panel returns to its waiting state when its Codex process exits, including without a final hook event. It stays open and follows a new session started in that pane. Reopen running panels after updating. [Live panel setup](https://github.com/n0mad-ai/bastra-recall/tree/main/packages/statusline#experimental-neural-console).

Ember is borderless and structured by tinted bands: header, the Recall sieve
with context and limits, a Recall row for the current activity, and a two-line
footer for repository and session. The sieve reads left to right: a cloud of
small dots represents the vault, then one large dot per returned candidate
since the last human prompt, then one per load (capped by the available room; the numbers above stay
exact). Next to it Ember lists the titles of the
memories loaded in this turn, newest first. Titles come from the tool results
in the local transcript and are only held in the panel's memory. All three designs
show loaded titles. The five-hour limit and API time appear when the client
reports them. In live mode, the cloud shimmers and sparks fly between the stages
only during real Recall activity or its labelled afterglow. Ember's full color
appearance needs truecolor and at least 90 columns; narrower
panes get a seven-line text summary.

```sh
bastra-recall-panel --session <claude-session-id> --watch --design orbital
bastra-recall-panel --session <claude-session-id> --watch --design classic
bastra-recall-panel --session <claude-session-id> --watch --design ember
bastra-recall-panel --client codex --session <codex-session-id> --watch --design orbital
bastra-recall-panel --client codex --cmux
```

Ember colors the context readout by how full the window is: green, yellow from
40 %, orange from 60 %, red from 70 %, and from 40 % a line of text below the
free tokens says what to do. The bar is its own scale, so the color of the
part still ahead is visible. These stops are a working convention against
context rot, not measured thresholds: published measurements describe a gradual
decline that depends on token count and task, not a share of the window. They
live in `src/panel/context-level.ts`; currently only Ember imports them.

All three designs have a compact view: header, one line with the context, five-hour and
seven-day gauges plus the Recall counts, and the activity row. Click the arrow
at the right of the header or press `m` in the panel; `--compact` starts in it.
The half-moon next to it (or `h`, or `--light`) changes to a light skin on warm paper.
While the panel listens for clicks, select text with Shift held.

`bastra-recall-panel --ensure --design ember --compact` is meant for a Claude
Code `SessionStart` hook: inside cmux it opens the panel under the session's
pane unless one is already running there, prints nothing and never fails;
outside cmux it does nothing. A panel opened
with `--cmux` resizes its pane to the rows it draws whenever the view changes.

Codex autostart is installed with `bastra-recall-panel --install-codex-hook --design ember --compact`.
It preserves existing hooks, backs up the hook file, and adds a normal `SessionStart`
hook for startup/resume. Review and enable it in Codex `/hooks`; the installer never
writes trust hashes. `--ensure --client codex` uses the exact hook session's cmux
registration when a shared daemon does not supply a surface environment variable.
If that registration is absent it quietly waits for a later start instead of
opening under an unrelated tab. Existing panels are reused.

The Codex reader uses local JSONL history, whose format is version-dependent;
paginated-only history is still unsupported. Model-reported token and rate-limit
fields are used as supplied. See the official [Codex hooks guide](https://learn.chatgpt.com/docs/hooks)
and [app-server protocol](https://learn.chatgpt.com/docs/app-server).

Opened with `--cmux` and without `--session`, the panel follows the pane it was
opened under instead of one session: once per second it asks cmux which tab is
selected there and shows the Claude or Codex session cmux last recorded for
that tab. A new session in the same tab, or switching tabs, rebinds the panel;
a tab without an agent shows a waiting state. `--session` keeps the old fixed
binding.

Live mode reads the native Claude statusline snapshot published by
`dist/claude-panel-feed.mjs --renderer '<original statusLine.command>'`.
This wrapper receives Claude's JSON on stdin, writes only the small session
metadata snapshot under `~/.bastra/panels/claude/`, and delegates to the original
renderer so the existing footer stays intact. Without `--renderer` it only publishes the snapshot and prints nothing, for
setups where the panel replaces the footer. It is configured as Claude's
`statusLine.command`, with your chosen `refreshInterval` (default `1`); back up settings before changing
that command. Claude reloads it automatically. Replacing that command later
also removes the feed, which the panel reports as stale instead of keeping old values.

Context is Claude's native **used** percentage, not the footer's remaining value.
Weekly usage comes only from `rate_limits.seven_day.used_percentage`. Missing
measurements stay unknown. After ten seconds without a native update, values
are marked unavailable. Recall counts are deduplicated from this session's
main-thread transcript and count successful Recall/document searches, returned
candidates, loads/reads and saves/edits. Claude resets them on a new human prompt;
Codex resets them on `task_started` or `turn_started` with a changed or missing
turn ID. Automatic prompt hints are not completed tool searches; directly loading a hinted memory can therefore show a load with zero searches or hits. Failed calls appear
in the activity text. `Recall` uses the exact same forwarder duration as the old
Bastra footer when the session, turn and completed-call count match. `Client`
measures invocation-to-result time including the client's transport/dispatch
overhead. These are distinct boundaries, so the Client number can be higher.
If the forwarder feed cannot be matched safely, only Client time is shown.

The metadata row shows Git branch and short SHA, staged/modified/new files,
conflicts and ahead/behind relative to local upstream refs. Git is read without
network or index locks, at most once per five seconds. It does not fetch remote
changes; failed Git reads are shown as unavailable. Only positive ahead/behind counts are shown: `↑N` means local commits ahead of
the local upstream copy, and `↓M` is a known minimum from that copy. Zero and
unknown counts are omitted; if both are zero the whole arrow part disappears.
A missing `↓` means the remote state is not known, not that the repository is
current. The panel never fetches: new remote commits can be reflected only
after you manually run `git fetch` in this repository. Check Git separately
when that distinction matters. When supplied by the
client, session duration, reasoning effort, estimated list-price cost, cache-hit
ratio and changed-line counts are displayed. Codex also reports cumulative
session tokens. Cost and API duration missing from Codex's stream remain unknown. Its reported cached input tokens divided by cumulative input tokens appear as `Cache-Eingabe`; this is distinct from Claude's reported request cache-hit ratio.
The Codex context readout uses its own reported effective context window and
latest request token usage; it does not borrow Claude's window size or quota.
The shared vault count remains current across sessions. A matching fresh feed
supplies in-flight stages. In all three themes, the activity signal follows the
current Claude or Codex turn. A Codex final answer or completion event, or a Claude
Stop hook, ends the signal immediately; fresh stage data, pending transcript tools
and a tool completion afterglow cannot keep a finished turn moving. Claude Code
fires no hook when you press Esc and fires StopFailure instead of Stop when an API
error ends the turn. The panel treats StopFailure like Stop and otherwise takes the
turn end from the session transcript: the turn's duration row, or the interrupt row
Claude Code writes on Esc. The next turn is shown as working again. During a turn,
the orbital core reacts to Recall tools and keeps a labelled five-second
completion afterglow, so a fast call is visible even between refreshes. Unchanged
rows are not redrawn; clocks and other changing values can still update while idle.
Changed rows are painted with synchronized terminal
updates instead of clearing the screen. No prompts or memory bodies are retained
in the feed.

`bastra-recall-panel --demo --watch` previews the selected design (`orbital` by
default) with example context/usage values, Recall results and animated activity.
It is intentionally marked **DESIGN / DEMO**. Live data is selected separately
with `--session`.

Use `--cmux --surface UUID --workspace UUID --demo` to place the preview below a
specific terminal. `--snapshot FILE` displays an explicit `NeuralData` JSON
snapshot instead; it is marked SNAPSHOT and never animates a fake search.
Close the preview tab or press Ctrl-C there to stop it.

---

## 🇩🇪 Deutsch

Seit 1.1.1 behalten Installation und Updates ein selbst gewähltes `refreshInterval` (Standard: eine Sekunde). Jeder Tick liest Git-Status und voraus/zurück gemeinsam, mit einem Fallback für Git vor 2.17. Fortgesetzte Claude-Sitzungen bestimmen Terminalbreite, tty und Feed-PID unabhängig je Elternprozess neu.

bastra-recall zeigt seine Aktivität in **zwei** Live-Kanälen (und optionalen separaten Terminal-Panels) innerhalb von Claude Code:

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

### Die Segmente konfigurieren

Die „Parts" der Statusline sind **Segmente**, und die lassen sich **nur über eine Config-Datei** anpassen (CLI-Flags / Env-Variablen setzen nur Theme, Style und Charset). Die erste existierende Datei gewinnt:

1. `--config <pfad>`-Flag oder die Env-Variable `CLAUDE_POWERLINE_CONFIG` (`~` wird expandiert)
2. `<projektDir>/.claude-powerline.json`
3. `<cwd>/.claude-powerline.json`
4. `~/.claude/claude-powerline.json` ← der übliche Ort für eine globale Config
5. `~/.config/claude-powerline/config.json`

Die Datei wird per Deep-Merge über die eingebauten Defaults gelegt — du gibst also nur an, was du ändern willst. **Eine Ausnahme:** `display.lines` ist ein Array — wenn du es setzt, *ersetzt* es die Default-Zeilen komplett; liste also jedes Segment auf, das auf dieser Zeile erscheinen soll.

> ⚠️ `display.style` / `theme` / `charset` aus der Datei werden vom CLI-Flag in deinem `statusLine.command` (`--style=…`) übersteuert, das die höchste Priorität hat. Die **Segmente** sind davon nicht betroffen — die kommen ausschließlich aus der Datei.

**Standardmäßig an:** `directory`, `git`, `model`, `weekly`, `context`, `agent`, `bastra`.
**Standardmäßig aus:** `session`, `today`, `block`, `version`, `tmux`, `sessionId`, `metrics`, `thinking`, `cacheTimer`, `env`.

Jedes Segment nimmt `enabled: true|false` plus eigene Optionen:

| Key | Part | Optionen (über `enabled` hinaus) |
|---|---|---|
| `directory` | Arbeitsverzeichnis | `style: basename \| fish` |
| `git` | Git-Status | `showSha, showWorkingTree, showOperation, showTag, showTimeSinceCommit, showStashCount, showUpstream, showRepoName` |
| `model` | aktives Modell | — |
| `session` | Session-Kosten/Tokens | `type: tokens \| cost \| both`, `costSource`, `showUnits` |
| `today` | Tageskosten | `type: cost \| tokens \| both \| breakdown`, `showUnits` |
| `block` | 5h-Abrechnungsblock | `type, burnType, displayStyle` |
| `weekly` | Wochenverbrauch | `displayStyle`, `pace, barLength, spanDays, sleep` ([Tempo-Ansicht](#tempo-ansicht-der-wochennutzung)) |
| `context` | Kontext-Auslastung | `showPercentageOnly, displayStyle, autocompactBuffer, percentageMode: remaining \| used` |
| `metrics` | Turn-Metriken | `showResponseTime, showLastResponseTime, showDuration, showMessageCount, showLinesAdded, showLinesRemoved` |
| `agent` | Sub-Agent | `showLabel` |
| `thinking` | Thinking-Status | `showEnabled, showEffort` |
| `cacheTimer` | Prompt-Cache-TTL | `displayMode: elapsed \| remaining, ttlSeconds` |
| `bastra` | bastra-recall-Status | — |
| `version` / `tmux` / `sessionId` / `env` | div. | `sessionId.showIdLabel`, `env.variable` (Pflicht), `env.prefix` |

Minimal-Beispiel — Kosten-Segmente raus, Git-SHA zeigen, auf zwei Zeilen aufgeteilt:

```json
{
  "display": {
    "lines": [
      { "segments": {
        "directory": { "enabled": true, "style": "basename" },
        "git": { "enabled": true, "showSha": true },
        "model": { "enabled": true },
        "context": { "enabled": true },
        "bastra": { "enabled": true }
      } },
      { "segments": {
        "weekly": { "enabled": true },
        "agent": { "enabled": true }
      } }
    ]
  }
}
```

Änderungen greifen beim nächsten Render (neuer Prompt) — kein Rebuild nötig. Für die komplette Palette an Theme-Farben und Display-Styles siehe die Upstream-Engine, [owloops/claude-powerline](https://github.com/Owloops/claude-powerline).

### Tempo-Ansicht der Wochennutzung

Das Segment `weekly` kann die Wochennutzung statt als einfache Füllung im Vergleich zu einem gleichmäßigen Tempo zeigen. Die Ansicht ist standardmäßig aus. Du schaltest sie in der Statusline-Config (siehe oben) mit `pace: true` und einem Balkenstil ein. Das Beispiel zeigt nur den Eintrag `weekly`; weil `display.lines` die Standardzeilen ersetzt, führe die übrigen gewünschten Segmente dieser Zeile mit auf:

```json
{
  "display": {
    "lines": [
      { "segments": {
        "weekly": {
          "enabled": true,
          "pace": true,
          "displayStyle": "blocks-eighths",
          "barLength": 28,
          "spanDays": 2,
          "sleep": { "start": 23, "end": 7 }
        }
      } }
    ]
  }
}
```

Der Balken zeigt einen Ausschnitt um eine Zeitmarke (`┃`, bei ASCII-Balken `|`). Die Marke steht immer in der Mitte und dort, wo ein gleichmäßiges Tempo über die Woche jetzt stünde. Die Füllung ist dein Verbrauch: Endet sie vor der Marke, ist der blaue Teil bis zur Marke die Reserve, die du noch verbrauchen kannst, ohne dem Tempo vorauszulaufen. Füllung hinter der Marke ist Verbrauch vor dem Tempo. Verbrauchtes Kontingent ist dunkel gezeichnet. Die Zahl daneben ist der verbrauchte Wochenanteil in Prozent; die Zeit bis zum Reset zeigt diese Ansicht nicht.

| Option | Standard | Bedeutung |
|---|---|---|
| `pace` | `false` | Schaltet die Tempo-Ansicht ein. |
| `displayStyle` | `text` | Balkenstil. Mit `text` zeigt das Segment nur die Prozentzahl, keinen Balken. Jeder Balkenstil funktioniert; der neue Stil `blocks-eighths` füllt in Schritten von 1/8 Zelle. |
| `barLength` | `10` | Anzahl der Balkenzellen, 1 bis 60. |
| `spanDays` | `2` | Tage, die links und rechts der Marke sichtbar sind. Verbrauch, der weiter vor- oder zurückliegt, läuft bis an den Balkenrand. |
| `sleep` | keiner | Schlafenszeit in Ortszeit als `{ "start": 23, "end": 7 }` (volle Stunden, darf über Mitternacht gehen). Schlafstunden zählen nicht zum gleichmäßigen Tempo, die Marke steht nachts still. |

Grenzen: Die Tempo-Ansicht gibt es nur in der Claude-Code-Statuszeile mit den Stilen `powerline`, `minimal` und `capsule`. Der Stil `tui` ignoriert sie, das cmux-Panel und das Codex-Panel zeigen sie nicht. Die Warnfarben des normalen Wochensegments bei 50 % und 80 % gelten in der Tempo-Ansicht nicht; das Segment behält seine Theme-Farben. Die Balkenfarben folgen der Farbtiefe (`colorCompatibility`, `NO_COLOR`): Ohne Farben wird der Balken ohne Farbcodes gezeichnet, Verbrauch und Reserve sehen dann gleich aus. Beitrag von @zzallirog ([#1761](https://github.com/n0mad-ai/bastra-recall/pull/1761)).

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

- Mit dem Standardintervall von einer Sekunde rendert die Statusline höchstens ~1×/s plus bei Events, mit einem hartcodierten ~300 ms-Debounce — genug für den Done-Banner, **nicht** für eine Animation eines Sub-Sekunden-Recalls. Die lebendigen, wechselnden Phrasen erscheinen deshalb in der **Progress-Zeile**, nicht in der Statusline; die Statusline liefert die persistente Pro-Turn-Zusammenfassung.
- `hits`/`ms` sind nur beim Rendern entkoppelt: `hits` erscheinen nur mit einem recall, `ms` sobald irgendein Tool lief — ein reiner `load_memory`-Turn liest sich also `2 calls · 12ms` ohne irreführende `0 hits`.

---

### Codex-Powerline-Panel

`bastra-codex-statusline --cmux` öffnet ein kompaktes Powerline-Panel unter dem
Codex-Terminal in cmux. Starte den Befehl in dessen Shell oder übergib von einem
anderen Terminal aus dessen `CMUX_SURFACE_ID` als `--surface UUID`. Das Panel
bindet sich an die für diese Surface registrierte Codex-Sitzung, nicht an die
zufällig neueste Sitzung.

Die erste Zeile zeigt Projekt/Branch, Modell/Reasoning, gemeldete Nutzungsfenster,
Kontextbelegung und die aktuelle Vault-Größe. Die zweite zeigt erfolgreiche
Suchen, zurückgegebene Kandidaten, geladene Erinnerungen/Dokumente,
Speicher-/Änderungsaufrufe, Werkzeuglaufzeit und Fehler. Die Aufrufzahl umfasst
auch andere Bastra-Werkzeuge. Die Zähler beginnen neu, wenn Codex `task_started`
oder `turn_started` mit einer geänderten oder fehlenden Turn-ID meldet.
Die laufende Suchphase stammt aus dem bestehenden Bastra-Feed, abgeschlossene
Aufrufe aus dem Codex-Transcript; so werden sie nicht doppelt gezählt.

```sh
bastra-codex-statusline --cmux
bastra-codex-statusline --session <id> --watch
bastra-codex-statusline --transcript /path/to/rollout.jsonl --json
bastra-codex-statusline --demo
```

Nach `npm run build --workspace=@bastra-recall/statusline` startest du aus einem
Quellcode-Checkout `node packages/statusline/bin/bastra-codex-statusline`.

Nutzungsprozente bedeuten **verbraucht**; Kontingentfenster tragen ihre tatsächliche
Dauer als Beschriftung. Fehlende Fenster werden ausgelassen, fehlender Kontext
erscheint als `—`. Die Kontextbelegung ist die zuletzt gemeldete Tokenzahl einer
Anfrage geteilt durch das gemeldete Kontextfenster. Sie ist eine Momentaufnahme,
keine Tokenzählung für Nachrichten, die du noch schreibst. Der Tokenzähler summiert
die Sitzungsnutzung einschließlich wiederholter Eingaben. Er bezeichnet weder
die Kontextgröße noch geschätzte Kosten.

Das Panel liest nur lokale Metadaten, wertet keine Werkzeugargumente aus und
sendet keine Nachrichten an Codex. Es aktualisiert alle 200 ms, liest JSONL
fortlaufend und unterstützt Größenänderungen, `--ascii`, `--no-color` und
`NO_COLOR`. Schließe seinen Tab oder drücke Ctrl-C, um es zu beenden. Für eine neue
Sitzung startest du es erneut; es bleibt an seine ursprüngliche Sitzung gebunden.
cmux kann für einen Pane (einen aufgeteilten Terminalbereich) eine Mindesthöhe
vorgeben, die über den zwei Anzeigezeilen liegt.

Es ist ein separates Panel, kein eigener Eintrag in Codex' nativer Fußzeile.
Es braucht die bisherige JSONL-Historie; ausschließlich paginierte Historien
werden nicht unterstützt. Codex' Rollout-Format hängt von der Version ab:
Unbekannte Zeilen werden ignoriert, nicht verfügbare Quellen als nicht verfügbar
angezeigt. Fehlende Messwerte werden nicht durch erfundene Nullen ersetzt.

### Experimentelle Neural Console

Im cmux-Folgemodus kehrt das Panel beim Ende des Codex-Prozesses auch ohne letztes Hook-Ereignis in den Wartezustand zurück. Es bleibt offen und folgt einer neuen Sitzung im selben Pane. Öffne laufende Panels nach dem Update neu. [Einrichtung der Live-Panels](https://github.com/n0mad-ai/bastra-recall/tree/main/packages/statusline#experimentelle-neural-console).

`--design classic` wählt die erste Neural Console, `--design orbital` das
Alien-Cockpit und `--design ember` das randlose Glutfeld. Alle drei lesen dieselben
Daten und lassen sich unabhängig voneinander wählen.

Ember hat keine Rahmen; farbig hinterlegte Bänder gliedern Kopfzeile,
Recall-Sieb mit Kontext und Limits, Recall-Zeile für die aktuelle Aktivität und
zweizeiligen Fußbereich für Repo und Sitzung. Das Sieb liest sich von links nach
rechts: Eine Wolke kleiner Punkte stellt den Vault dar, danach folgt ein großer
Punkt je zurückgegebenem Kandidaten seit dem letzten menschlichen Prompt, dann
einer je Ladevorgang (begrenzt durch den Platz; die Zahlen darüber bleiben exakt).
Daneben zeigt Ember die Titel der in diesem Turn geladenen Erinnerungen, neueste
zuerst. Die Titel stammen aus den Werkzeugergebnissen im lokalen Transcript und
bleiben nur im Arbeitsspeicher des Panels. Alle drei Designs zeigen geladene
Titel. Das Fünf-Stunden-Limit und die API-Zeit erscheinen, soweit der Client sie meldet.
Im Live-Modus schimmert die Wolke und Funken fliegen zwischen den Stufen nur während echter
Recall-Aktivität oder ihres gekennzeichneten Nachklangs. Für die vollständige
Farbdarstellung braucht Ember Truecolor und mindestens 90 Spalten; schmalere
Panes zeigen eine siebenzeilige Textansicht.

```sh
bastra-recall-panel --session <claude-session-id> --watch --design orbital
bastra-recall-panel --session <claude-session-id> --watch --design classic
bastra-recall-panel --session <claude-session-id> --watch --design ember
bastra-recall-panel --client codex --session <codex-session-id> --watch --design orbital
bastra-recall-panel --client codex --cmux
```

Ember färbt die Kontextanzeige nach der Belegung des Fensters: grün, ab 40 % gelb,
ab 60 % orange und ab 70 % rot. Ab 40 % steht unter den freien Tokens auch eine
Handlungsempfehlung. Der Balken hat eine eigene Skala, damit die Farbe des noch
vor dir liegenden Bereichs sichtbar ist. Diese Stufen sind eine Arbeitskonvention
gegen Kontextverfall, keine gemessenen Schwellen: Veröffentlichte Messungen
beschreiben einen allmählichen Rückgang, abhängig von Tokenzahl und Aufgabe,
nicht vom Anteil des Fensters. Die Stufen stehen in `src/panel/context-level.ts`;
derzeit importiert nur Ember sie.

Alle drei Designs haben eine kompakte Ansicht: Kopfzeile, eine Zeile mit Kontext,
Fünf-Stunden- und Sieben-Tage-Anzeige samt Recall-Zählern sowie die Aktivitätszeile.
Klicke auf den Pfeil rechts in der Kopfzeile oder drücke `m` im Panel;
`--compact` startet in dieser Ansicht. Der Halbmond daneben (oder `h` oder
`--light`) wechselt zu einer hellen Darstellung auf warmem Papier. Solange das
Panel Klicks entgegennimmt, hältst du zum Markieren von Text die Shift-Taste gedrückt.

`bastra-recall-panel --ensure --design ember --compact` ist für einen
Claude-Code-Hook bei `SessionStart` gedacht: In cmux öffnet es das Panel unter
dem Pane der Sitzung, falls dort noch keines läuft. Es gibt nichts aus und
meldet keinen Fehler; außerhalb von cmux tut es nichts. Ein mit `--cmux`
geöffnetes Panel passt die Pane-Höhe bei jedem Ansichtswechsel an seine Zeilen an.

Den Codex-Autostart richtest du mit
`bastra-recall-panel --install-codex-hook --design ember --compact` ein.
Der Installer erhält bestehende Hooks, sichert die Hook-Datei und ergänzt einen
normalen `SessionStart`-Hook für startup/resume. Prüfe und aktiviere ihn in Codex
unter `/hooks`; der Installer schreibt keine Trust-Hashes.
`--ensure --client codex` verwendet die cmux-Registrierung genau dieser
Hook-Sitzung, wenn ein gemeinsam verwendeter Daemon keine Surface-Umgebungsvariable
liefert. Fehlt die Registrierung, wartet es still auf einen späteren Start,
statt unter einem fremden Tab zu öffnen. Vorhandene Panels werden wiederverwendet.

Der Codex-Leser verwendet die lokale JSONL-Historie, deren Format von der Version
abhängt; ausschließlich paginierte Historien werden weiterhin nicht unterstützt.
Token- und Limit-Felder des Modells werden so verwendet, wie sie gemeldet werden.
Siehe die offizielle [Codex-Hook-Anleitung](https://learn.chatgpt.com/docs/hooks)
und das [App-Server-Protokoll](https://learn.chatgpt.com/docs/app-server).

Mit `--cmux` und ohne `--session` folgt das Panel dem Pane, unter dem es geöffnet
wurde, statt einer festen Sitzung: Einmal pro Sekunde fragt es cmux nach dem dort
ausgewählten Tab und zeigt die Claude- oder Codex-Sitzung, die cmux zuletzt dafür
vermerkt hat. Eine neue Sitzung im selben Tab oder ein Tab-Wechsel bindet das
Panel neu; ein Tab ohne Agent zeigt einen Wartezustand. `--session` erhält die
feste Bindung.

Der Live-Modus liest den nativen Claude-Statusline-Snapshot, den
`dist/claude-panel-feed.mjs --renderer '<original statusLine.command>'` schreibt.
Dieser Wrapper erhält Claudes JSON über stdin, schreibt nur den kleinen
Snapshot der Sitzungsmetadaten unter `~/.bastra/panels/claude/` und ruft den
ursprünglichen Renderer auf, damit die bestehende Fußzeile erhalten bleibt.
Ohne `--renderer` schreibt er nur den Snapshot und gibt nichts aus, für Setups,
in denen das Panel die Fußzeile ersetzt. Trage ihn als Claudes
`statusLine.command` mit deinem gewählten `refreshInterval` (Standard `1`) ein; sichere die Einstellungen,
bevor du diesen Befehl änderst. Claude lädt ihn automatisch neu. Ersetzt du den
Befehl später, entfällt auch der Feed; das Panel meldet ihn als veraltet, statt
alte Werte weiterzuzeigen.

Kontext bezeichnet Claudes nativen Prozentsatz **belegt**, nicht den Restwert
der Fußzeile. Die Wochennutzung stammt ausschließlich aus
`rate_limits.seven_day.used_percentage`. Fehlende Messwerte bleiben unbekannt.
Nach zehn Sekunden ohne native Aktualisierung werden Werte als nicht verfügbar
markiert. Die Recall-Zähler werden aus dem Haupt-Transcript dieser Sitzung
dedupliziert und zählen erfolgreiche Recall-/Dokumentsuchen, zurückgegebene
Kandidaten, Lade-/Leseaufrufe und Speicher-/Änderungsaufrufe. Claude setzt sie mit
einem neuen menschlichen Prompt zurück; Codex bei `task_started` oder
`turn_started` mit einer geänderten oder fehlenden Turn-ID. Automatische Prompt-Hinweise sind keine
abgeschlossenen Werkzeugsuchen; lädst du eine direkt vorgeschlagene Erinnerung,
kann daher ein Ladevorgang bei null Suchen und Treffern erscheinen. Fehlgeschlagene
Aufrufe stehen im Aktivitätstext. `Recall` verwendet dieselbe Forwarder-Laufzeit
wie die alte Bastra-Fußzeile, wenn Sitzung, Turn und Zahl der abgeschlossenen
Aufrufe übereinstimmen. `Client` misst die Zeit vom Aufruf bis zum Ergebnis,
einschließlich Transport und Zustellung durch den Client. Das sind verschiedene
Messgrenzen; der Client-Wert kann deshalb höher liegen. Lässt sich der
Forwarder-Feed nicht sicher zuordnen, wird nur die Client-Zeit angezeigt.

Die Metadatenzeile zeigt Git-Branch und kurze SHA, gestagte/geänderte/neue Dateien,
Konflikte sowie voraus/zurück relativ zu lokalen Upstream-Refs. Git wird ohne
Netzwerk- oder Indexsperren höchstens einmal alle fünf Sekunden gelesen.
Entfernte Änderungen werden nicht abgerufen; fehlgeschlagene Git-Lesungen
erscheinen als nicht verfügbar. Nur positive voraus/zurück-Zähler werden gezeigt: `↑N` nennt lokale Commits
relativ zur lokalen Upstream-Kopie, `↓M` einen belegten Mindestwert aus dieser
Kopie. Null und unbekannte Werte entfallen; sind beide null, entfällt der ganze
Pfeilteil. Ein fehlendes `↓` heißt „Remote-Stand nicht bekannt“, nicht „aktuell“.
Das Panel holt nie selbst: Neue Remote-Commits werden erst nach einem manuellen
`git fetch` in diesem Ordner berücksichtigt. Prüfe Git separat, wenn diese
Unterscheidung wichtig ist. Soweit der Client sie liefert, erscheinen
Sitzungsdauer, Reasoning-Aufwand, geschätzte Kosten nach Listenpreis,
Cache-Trefferquote und geänderte Zeilen. Codex meldet außerdem kumulierte
Sitzungstokens. Kosten und API-Zeit, die im Codex-Datenstrom fehlen, bleiben
unbekannt. Die gemeldeten gecachten Eingabetokens geteilt durch die kumulierten
Eingabetokens erscheinen als `Cache-Eingabe`; das ist eine andere Größe als
Claudes gemeldete Cache-Trefferquote der Anfrage.
Die Codex-Kontextanzeige verwendet dessen eigenes gemeldetes effektives
Kontextfenster und die Tokenzahl der letzten Anfrage; sie übernimmt weder
Claudes Fenstergröße noch dessen Kontingent.
Die gemeinsame Vault-Zahl bleibt über Sitzungen hinweg aktuell. Ein passender
frischer Feed liefert laufende Phasen. In allen drei Designs folgt das
Aktivitätssignal dem aktuellen Claude- oder Codex-Turn. Eine finale Codex-Antwort
oder ein Abschlussereignis beziehungsweise ein Claude-Stop-Hook beendet das
Signal sofort; frische Phasendaten, ausstehende Transcript-Werkzeuge und der
Nachklang eines Werkzeugabschlusses halten einen beendeten Turn nicht in Bewegung.
Drückst du Esc, löst Claude Code keinen Hook aus, und beendet ein API-Fehler den
Turn, kommt StopFailure statt Stop. Das Panel behandelt StopFailure wie Stop und
liest das Turn-Ende sonst aus dem Sitzungs-Transcript: aus der Zeile mit der Dauer
des Turns oder aus der Abbruchzeile, die Claude Code bei Esc schreibt. Der nächste
Turn erscheint wieder als laufend.
Während eines Turns reagiert der Orbital-Kern auf Recall-Werkzeuge und zeigt
einen gekennzeichneten fünfsekündigen Nachklang, damit schnelle Aufrufe auch
zwischen Aktualisierungen sichtbar sind. Unveränderte Zeilen werden nicht neu
gezeichnet; Uhren und andere veränderliche Werte können sich auch im Leerlauf
weiter aktualisieren. Geänderte Zeilen werden mit synchronisierten
Terminal-Aktualisierungen gezeichnet, statt den Bildschirm zu leeren. Der Feed
bewahrt keine Prompts oder Erinnerungsinhalte auf.

`bastra-recall-panel --demo --watch` zeigt das gewählte Design (standardmäßig
`orbital`) mit Beispielwerten für Kontext/Nutzung, Recall-Ergebnissen und
animierter Aktivität. Es ist ausdrücklich als **DESIGN / DEMO** markiert.
Live-Daten wählst du getrennt mit `--session` aus.

Mit `--cmux --surface UUID --workspace UUID --demo` öffnest du die Vorschau
unter einem bestimmten Terminal. `--snapshot FILE` zeigt stattdessen einen
ausdrücklich gewählten `NeuralData`-JSON-Snapshot; er ist als SNAPSHOT markiert
und animiert keine erfundene Suche. Schließe den Vorschau-Tab oder drücke dort
Ctrl-C, um die Vorschau zu beenden.

---

## 🇬🇧 License & attribution

The statusline engine is **[owloops/claude-powerline](https://github.com/Owloops/claude-powerline)**, MIT-licensed, vendored into `packages/statusline`. The upstream license is kept verbatim at `packages/statusline/LICENSE`:

> MIT License — Copyright (c) 2025 Owloops

bastra-recall's own additions (the native `bastra` segment, the per-session feed, the banter integration) are likewise MIT. Under the MIT terms, using and redistributing the statusline only requires keeping that `LICENSE` file and its copyright notice intact — which the package and every release tarball already do (`"files": ["dist", "bin", "src", "LICENSE"]` in `package.json`, and the engine is credited in the package `description`). No further obligation applies.

## 🇩🇪 Lizenz & Attribution

Die Statusline-Engine ist **[owloops/claude-powerline](https://github.com/Owloops/claude-powerline)**, MIT-lizenziert, nach `packages/statusline` vendored. Die Upstream-Lizenz liegt unverändert unter `packages/statusline/LICENSE`:

> MIT License — Copyright (c) 2025 Owloops

Die eigenen Ergänzungen von bastra-recall (das native `bastra`-Segment, der Per-Session-Feed, die Banter-Integration) sind ebenfalls MIT. Nach den MIT-Bedingungen erfordert Nutzung und Weitergabe der Statusline lediglich, dass diese `LICENSE`-Datei samt Copyright-Hinweis erhalten bleibt — was Package und jedes Release-Tarball bereits tun (`"files": ["dist", "bin", "src", "LICENSE"]` in der `package.json`, und die Engine ist in der Package-`description` genannt). Keine weitere Pflicht.
