# Claude Desktop

## English

Connect Claude Desktop to the same memory vault as your other AI tools. This page covers the regular chat integration. The Code tab and Cowork use different execution environments; do not assume they inherit every chat permission or hook setting.

### Install

**macOS extension:** download `bastra-recall-<version>.mcpb` from the [latest release](https://github.com/n0mad-ai/bastra-recall/releases/latest) and open it in Claude Desktop's extension installer. Choose your vault folder. The bundle includes the MCP forwarder; the shared daemon starts on first use.

**CLI:**

```bash
bastra install claude-desktop
```

Restart Claude Desktop after registration. If you already use the CLI and want the extension, `bastra install claude-desktop --extension` opens that setup and offers to remove the config-file registration to avoid duplicate tools.

### Make memory available in chats

1. Open the Bastra connector or extension settings in Claude Desktop and enable its tools. UI labels can vary by app version.
2. Choose the access level you want for read tools. These retrieve vault text and pass it to Claude; see [[Privacy]].
3. Add this to your personal instructions if you want memory-first behavior:

```text
I use bastra-recall for persistent memory. At the start of a conversation,
retrieve relevant context with recall. Search it before answering questions
about my previous decisions, preferences or stored documents. Save durable
preferences and lessons when appropriate, and confirm briefly when you do.
```

Then try the [first-memory example](https://github.com/n0mad-ai/bastra-recall#try-your-first-memory). Check the saved wording and retrieve it in a new conversation.

### How the integration works

The regular chat path uses MCP tool guidance and context attached to the first tool call of a client session. It does not rely on Claude Code's edit hooks. The assistant must make a tool call before that first-call context is available. Server instructions and tool descriptions provide guidance, but the assistant's behavior and client permissions determine when it uses the tools.

`BASTRA_MCP_SESSION_CONTEXT=0` disables first-call context. The read-only tool annotations help the client distinguish retrieval from writes.

For the Code tab, use the Claude Code installation and verify hook availability in that environment. Cowork may have different sandbox access and permission persistence; verify that the vault connection is available in the session you are using. Client settings can change with app updates.

Bastra can coexist with Claude's built-in memory. Its purpose is to keep a readable memory collection available across connected tools. You decide which system to use for a particular fact.

## Deutsch

Verbinde Claude Desktop mit demselben Gedächtnis wie deine anderen KI-Tools. Diese Seite beschreibt die normale Chat-Integration. Code-Tab und Cowork verwenden andere Ausführungsumgebungen; gehe nicht davon aus, dass sie sämtliche Chat-Freigaben oder Hook-Einstellungen übernehmen.

### Installation

**macOS-Extension:** Lade `bastra-recall-<version>.mcpb` aus dem [aktuellen Release](https://github.com/n0mad-ai/bastra-recall/releases/latest) und öffne es in Claude Desktops Extension-Installer. Wähle deinen Vault-Ordner. Das Paket enthält den MCP-Forwarder; der gemeinsame Daemon startet bei der ersten Nutzung.

**CLI:**

```bash
bastra install claude-desktop
```

Starte Claude Desktop nach der Registrierung neu. Wenn du die CLI bereits nutzt und zur Extension wechseln möchtest, öffnet `bastra install claude-desktop --extension` die Einrichtung und bietet an, die Konfigurationsdatei-Registrierung zu entfernen, damit keine doppelten Tools entstehen.

### Gedächtnis im Chat bereitstellen

1. Öffne die Einstellungen des Bastra-Connectors oder der Extension in Claude Desktop und aktiviere die Tools. Die Bezeichnungen können je nach App-Version abweichen.
2. Wähle den gewünschten Zugriff für Lese-Tools. Sie rufen Vault-Texte ab und übergeben sie an Claude; siehe [[Privacy]].
3. Ergänze deine persönlichen Anweisungen, wenn du ein gedächtnisorientiertes Verhalten möchtest:

```text
Ich nutze bastra-recall als dauerhaftes Gedächtnis. Rufe beim Beginn einer
Unterhaltung relevanten Kontext mit recall ab. Suche dort, bevor du Fragen
zu meinen früheren Entscheidungen, Vorlieben oder gespeicherten Dokumenten
beantwortest. Speichere dauerhafte Vorlieben und Erkenntnisse, wenn es passt,
und bestätige das kurz.
```

Probiere danach das [Beispiel zur ersten Erinnerung](https://github.com/n0mad-ai/bastra-recall#probiere-deine-erste-erinnerung-aus). Prüfe die gespeicherte Formulierung und rufe sie in einer neuen Unterhaltung ab.

### So arbeitet die Integration

Der normale Chat-Weg nutzt MCP-Tool-Anleitungen und Kontext beim ersten Tool-Aufruf einer Client-Sitzung. Er setzt nicht auf Claude Codes Edit-Hooks. Der Assistent muss ein Tool aufrufen, bevor der First-Call-Kontext verfügbar ist. Serveranweisungen und Tool-Beschreibungen geben Orientierung; Verhalten des Assistenten und Client-Freigaben bestimmen, wann er die Tools nutzt.

`BASTRA_MCP_SESSION_CONTEXT=0` deaktiviert diesen Anfangskontext. Read-only-Annotationen helfen dem Client, Abrufe von Schreibzugriffen zu unterscheiden.

Nutze für den Code-Tab die Claude-Code-Installation und prüfe die Hooks in dieser Umgebung. Cowork kann andere Sandbox-Zugriffe und eine andere Dauer für Freigaben haben; prüfe die Vault-Verbindung in der tatsächlich verwendeten Sitzung. App-Updates können Client-Einstellungen verändern.

Bastra kann neben Claudes eingebautem Gedächtnis verwendet werden. Es soll eine lesbare Sammlung von Erinnerungen über verbundene Tools hinweg verfügbar machen. Du bestimmst, welches System du für eine Information nutzen möchtest.
