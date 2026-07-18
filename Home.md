# Bastra.Recall — Wiki

> Persistent teammate memory for any AI assistant — across every surface.
> Ein persistentes Teammate-Gedächtnis für jeden AI-Assistenten — über jede Oberfläche hinweg.

---

## 🇬🇧 English

**Bastra.Recall** (the OSS package `bastra-recall`, a.k.a. *Bastra Bridge*) is a long-term memory layer for AI assistants. One local daemon holds a Markdown vault and serves **every** MCP- or HTTP-speaking client at the same time — Claude Code, Claude Desktop, Cursor, ChatGPT (Custom GPT Actions), and your own scripts.

It does three things, autonomously:

1. **Save** — when a lesson is learned (a correction, a durable rule, a finalized decision), the assistant writes it to the vault without being asked.
2. **Recall** — *before* acting, not only when prompted: before writing code, before a plan, at session start.
3. **Apply** — the recalled lesson changes what the assistant does next.

The single success metric: **the user doesn't have to think for the AI anymore.**

### Install

```bash
npx bastra-recall install all          # zero-install, one-off
# or install the CLI globally:
npm i -g bastra-recall && bastra install all
```

macOS (Apple Silicon), Node 22+ — restart your AI client afterwards. All paths (Homebrew, from-source, manual) are in the [README](https://github.com/n0mad-ai/bastra-recall#install).

### This wiki

| Page | What it covers |
|---|---|
| **[[System Requirements]]** | Supported platforms (macOS today, Windows planned), the three embedding modes (Ollama / OpenAI / BM25) and how to enable them, and the hardware footprint. |
| **[[Architecture]]** | The components (core, daemon, forwarder, skill, statusline), the one-daemon-many-clients model, and the request flow — including the non-obvious path the MCP `recall` tool actually takes. |
| **[[How Recall Works]]** | The ranking pipeline (BM25 → vector → RRF → hops → staleness), the query cache, lean-vs-full payloads, and the score floor. |
| **[[Valence and Reflex]]** | The human-memory axes: `salience`/`emotion` capture rules, salience-slowed aging, the shadow-gated ranking multiplier, the reflex lane (`recall_mode: reflex`, budgeted query-less injection), curator promotion and episodic→semantic consolidation. |
| **[[Tools Reference]]** | `recall`, `load_memory`, `save_memory`, `find_document` — parameters, the `verbosity` flag, and the exact lean/full shapes. |
| **[[Vault Map]]** | The local interactive map on `/ui` (`bastra map`): the Mindspace universe (default), Clouds / Ring / Semantic views, the search copilot, live mode with session history, the areas manager, valence glow + usage heat, care flags, and the open graph endpoints any viewer can render from. |
| **[[Importing Memories]]** | Skipping the cold start: the persona-aware onboarding interview (map, CLI or session), plus `bastra import` for memory lists (ChatGPT/Claude/Gemini), chunk-wise mining of a full `conversations.json` export, and local rules files — imports go through the `import-review.md` gate, nothing saved without your accept. |
| **[[Claude Desktop]]** | Autonomous memory in the Desktop app without hooks: first-call session context, read-only tool annotations, server instructions, the one-time preferences setup — plus the Code tab's full Claude Code parity and the Cowork limitation. |
| **[[Statusline]]** | The two live-feedback channels in Claude Code — the persistent statusline segment (per-turn calls/hits/ms + banter) and the progress line under a running tool call. Setup, banter config (`BASTRA_BANTER*`), and limits. |
| **[[Updating]]** | The status panel (`bastra`), release detection, `update.mode` (notify/auto/off), the opt-in session-start auto-update, and `bastra update`. |
| **[[Product Docs]]** | Opt-in living product documentation per project (`dokumentationen/<project>/`): the `docs.mode`/`docs.language` settings, the capture flow on feature completion, and the `save_product_doc` tool. |

### Status

🟢 Early beta. Read path (recall/load) and save path are functional; the reflex layer ships seven quiet hooks by default (SessionStart context, PreToolUse recall hints, prompt/todo/bash instrumentation, Stop save-eval). The vault is plain Markdown + YAML frontmatter, Obsidian-compatible, and lives on your own machine.

---

## 🇩🇪 Deutsch

**Bastra.Recall** (das OSS-Paket `bastra-recall`, alias *Bastra Bridge*) ist eine Langzeitgedächtnis-Schicht für AI-Assistenten. Ein lokaler Daemon hält einen Markdown-Vault und bedient **gleichzeitig** jeden MCP- oder HTTP-fähigen Client — Claude Code, Claude Desktop, Cursor, ChatGPT (Custom GPT Actions) und eigene Skripte.

Er tut drei Dinge, autonom:

1. **Speichern** — wenn eine Lesson entsteht (eine Korrektur, eine dauerhafte Regel, eine finale Entscheidung), schreibt der Assistent sie ungefragt in den Vault.
2. **Abrufen (Recall)** — *vor* dem Handeln, nicht nur auf Aufforderung: vor Code, vor Plänen, beim Session-Start.
3. **Anwenden** — die abgerufene Lesson verändert, was der Assistent als Nächstes tut.

Die eine Erfolgsmetrik: **Der User muss nicht mehr für die AI mitdenken.**

### Installation

```bash
npx bastra-recall install all          # ohne Installation, einmalig
# oder die CLI global installieren:
npm i -g bastra-recall && bastra install all
```

macOS (Apple Silicon), Node 22+ — danach den AI-Client neu starten. Alle Wege (Homebrew, from-source, manuell) stehen im [README](https://github.com/n0mad-ai/bastra-recall#install).

### Dieses Wiki

| Seite | Inhalt |
|---|---|
| **[[System Requirements]]** | Unterstützte Plattformen (macOS heute, Windows geplant), die drei Embedding-Modi (Ollama / OpenAI / BM25) und ihre Aktivierung, plus der Hardware-Fußabdruck. |
| **[[Architecture]]** | Die Komponenten (core, daemon, forwarder, skill, statusline), das Ein-Daemon-viele-Clients-Modell und der Request-Flow — inklusive des nicht-offensichtlichen Pfads, den das MCP-`recall`-Tool tatsächlich nimmt. |
| **[[How Recall Works]]** | Die Ranking-Pipeline (BM25 → Vector → RRF → Hops → Staleness), der Query-Cache, lean-vs-full-Payloads und der Score-Floor. |
| **[[Valence and Reflex]]** | Die Human-Memory-Achsen: `salience`/`emotion`-Capture-Regeln, salience-verlangsamtes Altern, der shadow-gegatete Ranking-Multiplikator, die Reflex-Lane (`recall_mode: reflex`, budgetierte Injektion ohne Suchanfrage), Curator-Promotion und episodisch→semantische Konsolidierung. |
| **[[Tools Reference]]** | `recall`, `load_memory`, `save_memory`, `find_document` — Parameter, das `verbosity`-Flag und die genauen lean/full-Formen. |
| **[[Vault Map]]** | Die lokale interaktive Karte auf `/ui` (`bastra map`): das Mindspace-Universum (Default), Clouds-/Ring-/Semantic-Ansichten, der Search-Copilot, Live-Modus mit Session-History, der Areas-Manager, Valence-Glow + Nutzungs-Heat, Care-Flags und die offenen Graph-Endpoints, aus denen jeder Viewer rendern kann. |
| **[[Importing Memories]]** | Den Kaltstart überspringen: das persona-bewusste Onboarding-Interview (Map, CLI oder Session), plus `bastra import` für Memory-Listen (ChatGPT/Claude/Gemini), Chunk-weises Mining eines kompletten `conversations.json`-Exports und lokale Rules-Dateien — Importe laufen durch das `import-review.md`-Gate, nichts wird ohne dein Okay gespeichert. |
| **[[Claude Desktop]]** | Autonomes Gedächtnis in der Desktop-App ohne Hooks: First-Call-Session-Kontext, Read-only-Tool-Annotations, Server-Instructions, das einmalige Präferenzen-Setup — plus die volle Claude-Code-Parität des Code-Tabs und die Cowork-Einschränkung. |
| **[[Statusline]]** | Die zwei Live-Feedback-Kanäle in Claude Code — das persistente Statusline-Segment (Pro-Turn calls/hits/ms + Banter) und die Progress-Zeile unter einem laufenden Tool-Call. Einrichtung, Banter-Konfig (`BASTRA_BANTER*`) und Grenzen. |
| **[[Updating]]** | Das Status-Panel (`bastra`), Release-Erkennung, `update.mode` (notify/auto/off), das Opt-in-Auto-Update am Session-Start und `bastra update`. |
| **[[Product Docs]]** | Opt-in lebende Produkt-Doku pro Projekt (`dokumentationen/<projekt>/`): die Settings `docs.mode`/`docs.language`, der Capture-Flow bei Feature-Abschluss und das Tool `save_product_doc`. |

### Status

🟢 Frühe Beta. Read-Pfad (recall/load) und Save-Pfad funktionieren; die Reflex-Schicht installiert standardmäßig sieben ruhige Hooks (SessionStart-Kontext, PreToolUse-Recall-Hints, Prompt-/Todo-/Bash-Instrumentierung, Stop-Save-Eval). Der Vault ist reines Markdown + YAML-Frontmatter, Obsidian-kompatibel, und liegt auf deinem eigenen Rechner.
