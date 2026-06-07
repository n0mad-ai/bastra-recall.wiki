# Bastra.Recall — System Requirements

> What you need to run the local daemon, and how the embedding (semantic-recall) options trade off.
> Was du brauchst, um den lokalen Daemon zu betreiben, und wie die Embedding-Optionen (semantischer Recall) sich unterscheiden.

---

## 🇬🇧 English

### Platforms

| Platform | Status |
|---|---|
| **macOS — Apple Silicon** | ✅ Supported |
| macOS — Intel | ⚠️ Untested |
| **Windows** | 🛣️ Planned — see the [Windows Support milestone](https://github.com/n0mad-ai/bastra-recall/milestone/11) ([epic #86](https://github.com/n0mad-ai/bastra-recall/issues/86)) |
| Linux | ❌ Not yet (the daemon is Node, but the installer + autostart are macOS-only) |

bastra-recall is **macOS-only today**: the daemon runs as a launchd LaunchAgent, config and vault live under `~/Library/Application Support`, and the document/OCR path is darwin-only. Windows is on the roadmap — the port is broken down into a service manager, cross-platform paths, a Windows Ollama bundle, and a document/OCR backend (see the milestone).

### Recall modes (embeddings)

Recall is **hybrid**: a lexical half (BM25) always works; a semantic half needs an embedding provider. You pick the provider with `BASTRA_EMBEDDING_PROVIDER`:

| Mode | Enable | Local cost | Privacy | Recall quality |
|---|---|---|---|---|
| **Ollama (local)** — recommended | `BASTRA_EMBEDDING_PROVIDER=ollama` (model `embeddinggemma`) | tiny — see below | 🔒 everything stays on your machine | full semantic + BM25 |
| **OpenAI (cloud)** | `BASTRA_EMBEDDING_PROVIDER=openai` + `OPENAI_API_KEY` | ~none | ⚠️ vault text is sent to OpenAI | full semantic + BM25 |
| **BM25 only** *(default if unset)* | leave unset | none | 🔒 local | keyword only — no semantic matches |

> ⚠️ **Heads-up:** with no provider set, recall silently runs **BM25-only** — you lose semantic matches and get no warning. Activating Ollama is currently a manual step, not done by `bastra install` ([#79](https://github.com/n0mad-ai/bastra-recall/issues/79)).

**Ollama note:** on macOS, Ollama is **bundled** (`~/Library/Application Support/Bastra/ollama/`) — you don't install it separately. You do need to pull the model once and set the env:

```bash
ollama pull embeddinggemma            # ~621 MB download, one time
# then set in the daemon env / LaunchAgent:
#   BASTRA_EMBEDDING_PROVIDER=ollama
#   BASTRA_EMBEDDING_MODEL=embeddinggemma
#   BASTRA_OLLAMA_URL=http://localhost:11434
```

### Hardware (macOS)

The embedding model — Google's [EmbeddingGemma](https://ai.google.dev/gemma/docs/embeddinggemma) (308M params) — is built for phones and laptops and stays **under ~200 MB RAM when quantized**. So the bar is low:

| | Minimum | Comfortable |
|---|---|---|
| **BM25 / OpenAI mode** | any Apple Silicon Mac, 8 GB RAM | — |
| **Ollama (local embeddings)** | any Apple Silicon Mac, **8 GB RAM** | 16 GB if you also run other local models |

- **Disk:** ~621 MB for `embeddinggemma` + a few hundred MB for the bundled Ollama. The vault itself is plain Markdown (negligible).
- **CPU/GPU:** Apple Silicon (Metal) is what makes local embeddings fast; Intel Macs are untested.

> 💡 **Cold-start caveat:** if the daemon went idle and has to reload the model, the **first** recall after a pause can stall — and on Claude Desktop that can surface as *"no access to the MCP server"* ([#78](https://github.com/n0mad-ai/bastra-recall/issues/78)). The fix is to keep the model and daemon warm (`OLLAMA_KEEP_ALIVE=-1`, and don't let the daemon self-terminate when it runs as a LaunchAgent). This is a load-time delay, **not** a RAM-pressure problem — EmbeddingGemma is small.

---

## 🇩🇪 Deutsch

### Plattformen

| Plattform | Status |
|---|---|
| **macOS — Apple Silicon** | ✅ Unterstützt |
| macOS — Intel | ⚠️ Ungetestet |
| **Windows** | 🛣️ Geplant — siehe [Windows-Support-Milestone](https://github.com/n0mad-ai/bastra-recall/milestone/11) ([Epic #86](https://github.com/n0mad-ai/bastra-recall/issues/86)) |
| Linux | ❌ Noch nicht (der Daemon ist Node, aber Installer + Autostart sind macOS-only) |

bastra-recall ist **heute macOS-only**: Der Daemon läuft als launchd-LaunchAgent, Config und Vault liegen unter `~/Library/Application Support`, und der Dokument-/OCR-Pfad ist darwin-only. Windows steht auf der Roadmap — der Port ist aufgeteilt in Service-Manager, plattformübergreifende Pfade, ein Windows-Ollama-Bundle und ein Dokument-/OCR-Backend (siehe Milestone).

### Recall-Modi (Embeddings)

Recall ist **hybrid**: Die lexikalische Hälfte (BM25) funktioniert immer; die semantische Hälfte braucht einen Embedding-Provider. Den Provider wählst du mit `BASTRA_EMBEDDING_PROVIDER`:

| Modus | Aktivierung | Lokale Last | Privacy | Recall-Qualität |
|---|---|---|---|---|
| **Ollama (lokal)** — empfohlen | `BASTRA_EMBEDDING_PROVIDER=ollama` (Modell `embeddinggemma`) | minimal — siehe unten | 🔒 alles bleibt auf deiner Maschine | voll semantisch + BM25 |
| **OpenAI (Cloud)** | `BASTRA_EMBEDDING_PROVIDER=openai` + `OPENAI_API_KEY` | ~null | ⚠️ Vault-Text geht an OpenAI | voll semantisch + BM25 |
| **Nur BM25** *(Default, wenn nicht gesetzt)* | nichts setzen | keine | 🔒 lokal | nur Stichwort — keine semantischen Treffer |

> ⚠️ **Achtung:** Ohne gesetzten Provider läuft Recall still im **BM25-only**-Modus — du verlierst semantische Treffer, ohne Warnung. Ollama zu aktivieren ist aktuell ein manueller Schritt, den `bastra install` nicht erledigt ([#79](https://github.com/n0mad-ai/bastra-recall/issues/79)).

**Ollama-Hinweis:** Auf macOS ist Ollama **gebundlet** (`~/Library/Application Support/Bastra/ollama/`) — du installierst es nicht separat. Du musst aber einmalig das Modell ziehen und die Env setzen:

```bash
ollama pull embeddinggemma            # ~621 MB Download, einmalig
# dann in der Daemon-Env / im LaunchAgent setzen:
#   BASTRA_EMBEDDING_PROVIDER=ollama
#   BASTRA_EMBEDDING_MODEL=embeddinggemma
#   BASTRA_OLLAMA_URL=http://localhost:11434
```

### Hardware (macOS)

Das Embedding-Modell — Googles [EmbeddingGemma](https://ai.google.dev/gemma/docs/embeddinggemma) (308M Parameter) — ist für Handys und Laptops gebaut und bleibt **quantisiert unter ~200 MB RAM**. Die Hürde ist also niedrig:

| | Minimum | Komfortabel |
|---|---|---|
| **BM25- / OpenAI-Modus** | jeder Apple-Silicon-Mac, 8 GB RAM | — |
| **Ollama (lokale Embeddings)** | jeder Apple-Silicon-Mac, **8 GB RAM** | 16 GB, wenn du nebenbei weitere lokale Modelle fährst |

- **Disk:** ~621 MB für `embeddinggemma` + ein paar hundert MB für das gebundlete Ollama. Der Vault selbst ist reines Markdown (vernachlässigbar).
- **CPU/GPU:** Apple Silicon (Metal) macht lokale Embeddings schnell; Intel-Macs sind ungetestet.

> 💡 **Cold-Start-Hinweis:** Wenn der Daemon idle war und das Modell neu laden muss, kann der **erste** Recall nach einer Pause hängen — auf Claude Desktop äußert sich das als *„kein Zugriff auf den MCP-Server"* ([#78](https://github.com/n0mad-ai/bastra-recall/issues/78)). Der Fix: Modell und Daemon warm halten (`OLLAMA_KEEP_ALIVE=-1`, und den Daemon nicht self-terminaten lassen, wenn er als LaunchAgent läuft). Das ist eine Lade-Verzögerung, **kein** RAM-Druck-Problem — EmbeddingGemma ist klein.
