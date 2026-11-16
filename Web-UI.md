# Web UI / Weboberfläche

[English](#english) · [Deutsch](#deutsch)

## English

The web UI is the local browser interface of Bastra Recall. Since 1.2.0 it is the new **UI v2**; the previous interface was removed. The local daemon serves it at `http://127.0.0.1:6723/ui/`. It runs on your computer and is not reachable from the network.

### Switching it on and opening it

```bash
bastra map        # alias: bastra ui — starts the daemon if needed and opens the browser
```

| Platform | Default since 1.2.0 |
|---|---|
| macOS | **On.** The web UI answers only to programs of the macOS account that owns the vault ([[Local Account Boundary]]). |
| Linux and other systems | **Off** until you switch it on: `bastra map` offers to do that, or run `bastra config set ui.enabled true`. |

A stored choice always wins: if you switched the web UI off, it stays off after the update; if you switched it on, it stays on. The setup (`bastra install`) preselects the current state. The setting `ui.enabled` is read on every request, so switching needs no restart. In the web UI it sits in **Settings › General**; after switching it off there, the page can no longer be opened. `bastra status` shows the address while the web UI is on. Linux is covered by the test suite in CI but not yet tested in real use; there is no account check there, so on a computer with several user accounts keep the web UI off. Windows is an experimental preparation and not part of 1.2.0.

The web UI follows your language setting (`language.primary`): `de` shows German, every other value English.

### Layout

- **Navigation (left):** Dashboard, Vault (the vault views and the memory browser), Telemetry, Tasks, Areas, Import and Settings.
- **Header:** the current area on the left; in the middle a **ticker** with unread task reports first, then due tasks (click one to open it or to ask Recall about it); on the right the number of memories and links, the **Live** switch (live updates, with the number of new events), the **weather** chip and the button for the right panel.
- **Right panel:** tabs that depend on the area (listed below). At the bottom: **Report a bug** and **Suggest an idea** open the GitHub issue forms.
- **Footer:** the agent window (labelled with your assistant's name, default "Recall") and a **timeline** that filters the vault views by update date.

### Dashboard

A board of widgets you add and arrange. Widgets: **Today** (what is due and what comes next), **Weather** (now, the sun's arc, the next twelve hours and five days), **Tasks** (due and upcoming), **Deadlines** (countdown to due dates), **Memory** (new memories per day and the busiest areas) and **Reports** (unread task reports first; a click opens the report). **Arrange** lets you move a widget by its grip and resize it at its edges. In the right panel, **Widgets** adds or removes widgets and **Layout** sets the row height (Compact, Regular, Fit view), starts from a preset (Morning briefing, Deep work) or resets the board.

### Vault views

| View | What it shows |
|---|---|
| **Mindspace** | Your vault as a navigable universe, with areas as galaxies. |
| **Clouds** | One cloud per area along your folder structure. Drag a cloud by its name to move it; *Reset layout* discards the arrangement. |
| **Semantic** | Memories arranged by meaning (from the embedding index). Dashed strands are connections you never wrote. Needs the embedding index. |
| **Ring** | A wheel over the memory building blocks. Since 1.2.0 it draws links as arcs, with link kinds (written or derived) and a legend. |

The views **Chronos**, **Radiant**, **Spiral**, **Half-life** and **Weave** are marked "Recall Pulse · coming soon" and cannot be opened. Recall Pulse will be a paid version of Bastra Recall with many additional features; it is not available yet.

Clicking a memory zooms to it and opens a card (memories, links, *Open in browser*, *Ask Recall*); the view pauses while the card is open. Nodes can glow by emotion (from the optional `emotion` field, see [[Valence and Reflex]]) and by how often a memory is recalled.

Right panel for the vault views:

- **Areas:** your areas with their memory counts; filter them or click one to focus it.
- **Signals:** connections, unwritten notes (linked but not written yet), bridge nodes (linking two or more areas) and open care flags. Click one to filter the view. Below: the state of the daemon, semantic recall, the embedding model and the vault.
- **View:** choose the vault view and its display options, for example structure (clusters or building blocks), activity flares and the weather tint.
- **Live:** what happened in this session: new, changed, read and deleted memories, including the hits `recall` and `load_memory` handed to an agent. With **Live** off in the header, nothing new arrives here.

### Memory browser

Opens from **Vault › Browser** or from a card. Search titles, summaries and text; sort by recent, most recalled or unused; hits found by meaning are marked **AI**. A bar shows how many memories were created in the last 90 days. The reader shows the summary, *recall when*, a 30-day recall curve, how often a memory was recalled and acted on, linked memories and the file fields. *Show in Ring* / *Show in view* jumps back to a vault view.

- **Edit** turns summary, text, tags and the rule fields (no rule, rule on demand, rule always, *applies when*) into fields in place. **Save** uses the same `edit_memory` path agents use, with the revision the reader showed. If the memory changed meanwhile, nothing is overwritten and your draft stays in the fields; *Reload* fetches the current version and your draft can be put back. A note you turn into a rule here applies at once. A pending agent proposal shows *Adopt as rule* / *Discard proposal*. A chip next to the type says whether a rule applies, is proposed, is inactive or the memory is a note.
- **Archive** moves the memory into the vault trash (`.bastra/trash/`); **Undo** brings it back right away.
- Title, type, area, sensitivity and recall mode cannot be edited here yet (#1558). There is no command yet to restore an archived memory later from the CLI or MCP; use Undo (#1471).

**Vault care.** Under a memory you can set a flag for a later AI session: *edit*, *delete* or *note*, with a short text. Flags land as checkbox lines in `vault-care.md` at the vault root; your next AI session sees the open flags and offers to work through them with you. A saved flag can be edited later; a flag that was changed or removed meanwhile is reported, never overwritten. **Improve text** hands the note to your local model (Ollama, `generation.model`): filler words and repetitions go, names, numbers and IDs stay, the language stays the note's own. The result replaces the text with **Undo** beside it; nothing is stored until you save. The small local model can change wording, so check the result.

### Agent window

A small assistant in the footer. It uses your local generation model (Ollama) and keeps all text on your computer. It searches your vault and answers grounded in the memories it found; the sources are listed and marked on the map. It answers questions about tasks from your real task list in every area and opens an area when you ask. Each area offers suggested questions. Without a local model it still searches and lists the matching memories. The free version is text only.

Conversations are kept in the [[Local App Database]] and can be reopened or deleted under **Conversations**. Under each answer, **Save as memory** opens an editable preview (title, type, area, text). Only **Save** writes exactly one memory, marked as directed by you. If one source of the answer is private, the new memory is private too. A memory with the same title, or one that already covers the same situation, is named and nothing is saved.

### Tasks, Telemetry and Settings

- **Tasks:** calendar, due cards, new-task form, details and controls, archive and the **Reports** view for agents' final reports. Full description: [Proactive Tasks › Tasks area](Proactive-Tasks#tasks-area-and-browser-access) and [Task reports](Proactive-Tasks#task-reports). The calendar styles Flow, Stream and Relay are marked "Recall Pulse · coming soon". `bastra tasks` opens the web UI but not the Tasks area directly (#1560).
- **Telemetry:** recall activity, context use and latency from your local logs. See [[Telemetry]].
- **Settings:** all settings in groups, including assistant name, personality, background image and the web UI switch. See [[Settings]].

### Areas and Import

- **Areas** opens a dialog to create, rename and delete top-level areas. Rename and delete move whole folders; memory IDs and their links stay intact. Delete moves the area into the vault trash (`.bastra/trash/areas/`). System areas are locked.
- **Import** opens a dialog: paste a memory list from ChatGPT, Claude or Gemini (one fact per line) or choose a file. Candidates are staged in `import-review.md`; your next AI session works through them with you, and nothing becomes a memory without your accept. A whole folder of memory files can also be imported directly into its own set under `memories/imported/`. Full chat exports (`conversations.json`) go through `bastra import <file>`. See [[Importing Memories]].
- On a fresh vault the **onboarding interview** opens by itself: a few questions whose answers become profile memories. You can skip it or postpone it.

### Assistant name, address and personality

In **Settings › Agent and personality** you set the assistant's name in any language and script. It is shown in the footer and in the agent window. Recall derives a short local address from it, for example `http://jarvis/`. On macOS, saving sets up that address after asking once for the administrator password; on other systems an administrator sets it up. If no address can be derived from a name, the name still applies. The same group holds the **personality**: Balanced (default), Direct, Warm, Playful or Sparring partner, plus your own words on how you want to be treated. It applies to the agent window and to new sessions of connected assistants. It does not learn from your conversations yet (#1504). Details: [Settings › Agent and personality](Settings#agent-and-personality).

### Background image and weather

**Settings › Appearance** sets a background image behind every view: presets that ship with Recall or your own pictures (PNG, JPEG or WebP, up to 8 MB, at most 24 stored). Uploads stay on this computer and can be removed again. Darkening and soft focus are adjustable. Footer and timeline styles are kept per browser.

Weather is off until you choose a place, by searching for it or by GPS. Nothing is sent before you search or use GPS. The place search sends the text you type to Open-Meteo; the forecast sends the place's coordinates, rounded to one decimal (about 11 km), to Open-Meteo. With GPS, the browser also asks BigDataCloud for the place name, with the same rounded coordinates. These requests go from your browser directly to the services, not through the daemon. See [[Privacy]].

### Private memories

On macOS, once the connection is confirmed as coming from the vault owner's account, the web UI shows private memories too, including vault care notes of private memories and linked private targets. On other systems it never shows private memories. Live updates show private memories only to confirmed callers.

### Not in UI v2 yet

Three actions of the previous interface have no place in UI v2 yet (#1561): an image for the centre of the Ring view, marking an unwritten node as a skill from the map (`bastra skills add` still declares skills) and the *write* flag for unwritten notes in vault care.

### Data access for other tools

The vault views read the same local endpoints any other tool can use, under the normal `/api/v1` access rules ([[Architecture]]):

```
GET /api/v1/graph            # nodes, edges, clusters, unwritten notes, bridges
GET /api/v1/graph/node?id=…  # one note's full body
GET /api/v1/graph/semantic   # positions by meaning + unwritten connections
```

---

## Deutsch

Die Weboberfläche ist die lokale Browser-Oberfläche von Bastra Recall. Seit 1.2.0 ist sie die neue **UI v2**; die bisherige Oberfläche wurde entfernt. Der lokale Daemon liefert sie unter `http://127.0.0.1:6723/ui/` aus. Sie läuft auf deinem Rechner und ist aus dem Netz nicht erreichbar.

### Einschalten und öffnen

```bash
bastra map        # Alias: bastra ui — startet bei Bedarf den Daemon und öffnet den Browser
```

| Plattform | Standard seit 1.2.0 |
|---|---|
| macOS | **An.** Die Weboberfläche antwortet nur Programmen des macOS-Kontos, dem der Vault gehört ([Lokale Kontogrenze](Local-Account-Boundary#deutsch)). |
| Linux und andere Systeme | **Aus**, bis du sie einschaltest: `bastra map` bietet das an, oder `bastra config set ui.enabled true`. |

Eine gespeicherte Wahl gilt immer: Wer die Weboberfläche ausgeschaltet hat, behält das nach dem Update; wer sie eingeschaltet hat, ebenso. Die Einrichtung (`bastra install`) wählt den aktuellen Zustand vor. Die Einstellung `ui.enabled` wird bei jeder Anfrage gelesen; Umschalten braucht keinen Neustart. In der Weboberfläche liegt sie unter **Settings › Allgemein**; nach dem Ausschalten dort lässt sich die Seite nicht mehr öffnen. `bastra status` zeigt die Adresse, solange die Weboberfläche an ist. Linux ist durch die Testsuite in der CI abgedeckt, im echten Einsatz aber noch nicht getestet; dort gibt es keine Kontoprüfung, deshalb auf einem Rechner mit mehreren Benutzerkonten die Weboberfläche ausgeschaltet lassen. Windows ist eine experimentelle Vorbereitung und nicht Teil von 1.2.0.

Die Weboberfläche folgt deiner Spracheinstellung (`language.primary`): `de` zeigt Deutsch, jeder andere Wert Englisch.

### Aufbau

- **Navigation (links):** Dashboard, Vault (die Vault-Ansichten und der Memory-Browser), Telemetry, Aufgaben, Areas, Import und Settings.
- **Kopfleiste:** links der aktuelle Bereich; in der Mitte ein **Laufband** mit ungelesenen Aufgabenberichten zuerst, dann fälligen Aufgaben (ein Klick öffnet sie oder fragt Recall danach); rechts die Zahl der Memories und Verbindungen, der Schalter **Live** (Live-Updates, mit der Zahl neuer Ereignisse), der **Wetter**-Chip und der Knopf für den rechten Seitenbereich.
- **Rechter Seitenbereich:** Reiter, die vom Bereich abhängen (siehe unten). Ganz unten öffnen **Fehler melden** und **Idee vorschlagen** die GitHub-Formulare.
- **Fußleiste:** das Agentenfenster (mit dem Namen deines Assistenten beschriftet, Standard „Recall“) und eine **Zeitleiste**, die die Vault-Ansichten nach Änderungsdatum filtert.

### Dashboard

Ein Board aus Widgets, die du hinzufügst und anordnest. Widgets: **Heute** (was fällig ist und was als Nächstes kommt), **Wetter** (jetzt, Sonnenbogen, die nächsten zwölf Stunden und fünf Tage), **Aufgaben** (fällig und anstehend), **Fristen** (Countdown bis zu Fälligkeiten), **Memory** (neue Memories pro Tag und die aktivsten Bereiche) und **Berichte** (ungelesene Aufgabenberichte zuerst; ein Klick öffnet den Bericht). Mit **Anordnen** verschiebst du ein Widget am Griff und änderst seine Größe an den Rändern. Im rechten Seitenbereich fügt **Widgets** Widgets hinzu oder entfernt sie, **Layout** stellt die Zeilenhöhe ein (Kompakt, Normal, Einpassen), startet von einer Vorlage (Morgenüberblick, Konzentriert arbeiten) oder setzt das Board zurück.

### Vault-Ansichten

| Ansicht | Was sie zeigt |
|---|---|
| **Mindspace** | Dein Vault als navigierbares Universum, die Bereiche als Galaxien. |
| **Clouds** | Eine Wolke je Bereich entlang deiner Ordnerstruktur. Eine Wolke am Namen ziehen verschiebt sie; *Layout zurücksetzen* verwirft die Anordnung. |
| **Semantic** | Memories nach Bedeutung angeordnet (aus dem Embedding-Index). Gestrichelte Stränge sind Verbindungen, die du nie geschrieben hast. Braucht den Embedding-Index. |
| **Ring** | Ein Rad über die Gedächtnis-Grundbausteine. Seit 1.2.0 zeichnet es Verbindungen als Bögen, mit Verbindungsart (geschrieben oder abgeleitet) und Legende. |

Die Ansichten **Chronos**, **Radiant**, **Spiral**, **Half-life** und **Weave** sind als „Recall Pulse · coming soon“ markiert und lassen sich nicht öffnen. Recall Pulse wird eine bezahlte Version von Bastra Recall mit vielen zusätzlichen Funktionen; sie ist noch nicht erhältlich.

Ein Klick auf ein Memory zoomt dorthin und öffnet eine Karte (Memories, Verbindungen, *Im Browser öffnen*, *Recall fragen*); solange die Karte offen ist, pausiert die Ansicht. Knoten können nach Emotion leuchten (aus dem optionalen Feld `emotion`, siehe [[Valence and Reflex]]) und danach, wie oft ein Memory abgerufen wird.

Rechter Seitenbereich der Vault-Ansichten:

- **Areas:** deine Bereiche mit der Zahl ihrer Memories; filtern oder per Klick einen Bereich hervorheben.
- **Signale:** Verbindungen, ungeschriebene Notizen (verlinkt, aber noch nicht geschrieben), Brückenknoten (verbinden zwei oder mehr Bereiche) und offene Pflegemarken. Ein Klick filtert die Ansicht. Darunter der Zustand von Daemon, semantischem Abruf, Embedding-Modell und Vault.
- **Ansicht:** Vault-Ansicht und Darstellungsoptionen wählen, etwa Struktur (Cluster oder Grundbausteine), Aktivitätsblitze und Wetterfärbung.
- **Live:** was in dieser Sitzung passiert ist: neue, geänderte, gelesene und gelöschte Memories, auch die Treffer, die `recall` und `load_memory` einem Agenten geliefert haben. Ist **Live** in der Kopfleiste aus, kommt hier nichts Neues an.

### Memory-Browser

Öffnet sich über **Vault › Browser** oder aus einer Karte. Titel, Zusammenfassungen und Text durchsuchen; nach neu, am häufigsten abgerufen oder ungenutzt sortieren; Treffer, die über die Bedeutung gefunden wurden, tragen **AI**. Ein Balken zeigt, wie viele Memories in den letzten 90 Tagen entstanden sind. Die Leseansicht zeigt Zusammenfassung, *recall when*, eine 30-Tage-Abrufkurve, wie oft ein Memory abgerufen und genutzt wurde, verlinkte Memories und die Dateifelder. *Im Ring zeigen* / *In der Ansicht zeigen* springt zurück in eine Vault-Ansicht.

- **Bearbeiten** macht Zusammenfassung, Text, Tags und die Regelfelder (keine Regel, Regel bei Bedarf, Regel immer, *gilt wenn*) an Ort und Stelle zu Eingabefeldern. **Speichern** nutzt denselben `edit_memory`-Weg wie Agenten, mit der Revision, die die Leseansicht gezeigt hat. Hat sich das Memory zwischendurch geändert, wird nichts überschrieben und dein Entwurf bleibt in den Feldern; *Neu laden* holt die aktuelle Fassung, dein Entwurf lässt sich danach zurücklegen. Eine Notiz, die du hier zur Regel machst, gilt sofort. Ein offener Agentenvorschlag zeigt *Als Regel übernehmen* / *Vorschlag verwerfen*. Ein Chip neben dem Typ sagt, ob eine Regel gilt, vorgeschlagen oder inaktiv ist oder das Memory eine Notiz ist.
- **Archivieren** legt das Memory in den Vault-Papierkorb (`.bastra/trash/`); **Rückgängig** holt es sofort zurück.
- Titel, Typ, Bereich, Sichtbarkeit und Abrufmodus lassen sich hier noch nicht bearbeiten (#1558). Einen archivierten Memory später per CLI oder MCP zurückzuholen geht noch nicht; Rückgängig gleich nutzen (#1471).

**Vault-Pflege.** Unter einem Memory setzt du eine Markierung für eine spätere KI-Sitzung: *bearbeiten*, *löschen* oder *Notiz*, mit kurzem Text. Die Markierungen landen als Checkbox-Zeilen in `vault-care.md` im Vault-Stammordner; deine nächste KI-Sitzung sieht die offenen Markierungen und bietet an, sie mit dir abzuarbeiten. Eine gespeicherte Markierung lässt sich später bearbeiten; wurde sie zwischendurch geändert oder entfernt, wird das gemeldet und nichts überschrieben. **Text verbessern** gibt die Notiz an dein lokales Modell (Ollama, `generation.model`): Füllwörter und Wiederholungen fallen weg, Namen, Zahlen und IDs bleiben, die Sprache bleibt die der Notiz. Das Ergebnis ersetzt den Text, daneben steht **Rückgängig**; gespeichert wird erst, wenn du speicherst. Das kleine lokale Modell kann Formulierungen verändern, deshalb das Ergebnis prüfen.

### Agentenfenster

Ein kleiner Assistent in der Fußleiste. Er nutzt dein lokales Generierungsmodell (Ollama) und behält alle Texte auf deinem Rechner. Er durchsucht deinen Vault und antwortet auf Grundlage der gefundenen Memories; die Quellen werden aufgelistet und auf der Karte markiert. Fragen zu Aufgaben beantwortet er in jedem Bereich aus deiner echten Aufgabenliste, und auf Wunsch öffnet er einen Bereich. Jeder Bereich bietet Vorschlagsfragen. Ohne lokales Modell sucht er trotzdem und listet die passenden Memories. Die freie Version arbeitet nur mit Text.

Gespräche liegen in der [lokalen App-Datenbank](Local-App-Database#deutsch) und lassen sich unter **Gespräche** wieder öffnen oder löschen. Unter jeder Antwort öffnet **Als Memory speichern** eine bearbeitbare Vorschau (Titel, Typ, Bereich, Text). Erst **Speichern** schreibt genau ein Memory, als von dir veranlasst markiert. Ist eine Quelle der Antwort privat, wird auch das neue Memory privat. Gibt es schon ein Memory mit gleichem Titel oder eines, das dieselbe Situation abdeckt, wird es genannt und nichts gespeichert.

### Aufgaben, Telemetrie und Einstellungen

- **Aufgaben:** Kalender, fällige Karten, Formular für neue Aufgaben, Details und Steuerung, Archiv und die Ansicht **Berichte** für die Abschlussberichte der Agenten. Vollständige Beschreibung: [Proaktive Aufgaben › Aufgabenbereich](Proactive-Tasks#aufgabenbereich-und-browser-zugang) und [Aufgabenberichte](Proactive-Tasks#aufgabenberichte). Die Kalenderstile Flow, Stream und Relay sind als „Recall Pulse · coming soon“ markiert. `bastra tasks` öffnet die Weboberfläche, springt aber nicht direkt in den Aufgabenbereich (#1560).
- **Telemetrie:** Abrufaktivität, Kontextverbrauch und Laufzeiten aus deinen lokalen Logs. Siehe [[Telemetry]].
- **Einstellungen:** alle Einstellungen in Gruppen, darunter Assistentenname, Persönlichkeit, Hintergrundbild und der Schalter der Weboberfläche. Siehe [Einstellungen](Settings#deutsch).

### Areas und Import

- **Areas** öffnet einen Dialog zum Anlegen, Umbenennen und Löschen von Überbereichen. Umbenennen und Löschen verschieben ganze Ordner; Memory-IDs und ihre Verknüpfungen bleiben erhalten. Löschen legt den Bereich in den Vault-Papierkorb (`.bastra/trash/areas/`). Systembereiche sind gesperrt.
- **Import** öffnet einen Dialog: eine Memory-Liste aus ChatGPT, Claude oder Gemini einfügen (ein Fakt pro Zeile) oder eine Datei wählen. Die Kandidaten landen in `import-review.md`; deine nächste KI-Sitzung geht sie mit dir durch, und ohne deine Zustimmung wird nichts zum Memory. Ein ganzer Ordner mit Memory-Dateien lässt sich auch direkt in einen eigenen Satz unter `memories/imported/` importieren. Komplette Chat-Exporte (`conversations.json`) laufen über `bastra import <datei>`. Siehe [[Importing Memories]].
- Bei einem frischen Vault öffnet sich das **Onboarding-Interview** von selbst: ein paar Fragen, deren Antworten Profil-Memories werden. Du kannst es überspringen oder verschieben.

### Name, Adresse und Persönlichkeit des Assistenten

Unter **Settings › Agent und Persönlichkeit** gibst du dem Assistenten einen Namen in jeder Sprache und Schrift. Er erscheint in der Fußleiste und im Agentenfenster. Recall leitet daraus eine kurze lokale Adresse ab, etwa `http://jarvis/`. Unter macOS richtet das Speichern diese Adresse nach einmaliger Abfrage des Administratorpassworts ein; auf anderen Systemen richtet sie ein Administrator ein. Lässt sich aus einem Namen keine Adresse ableiten, gilt der Name trotzdem. In derselben Gruppe liegt die **Persönlichkeit**: Ausgewogen (Standard), Direkt, Warm, Locker oder Sparringspartner, dazu deine eigenen Worte, wie du behandelt werden möchtest. Sie gilt für das Agentenfenster und für neue Sitzungen verbundener Assistenten. Sie lernt noch nicht aus deinen Gesprächen (#1504). Details: [Einstellungen › Agent und Persönlichkeit](Settings#agent-und-persönlichkeit).

### Hintergrundbild und Wetter

**Settings › Darstellung** setzt ein Hintergrundbild hinter alle Ansichten: mitgelieferte Vorlagen oder eigene Bilder (PNG, JPEG oder WebP, bis 8 MB, höchstens 24 gespeichert). Hochgeladene Bilder bleiben auf diesem Rechner und lassen sich wieder entfernen. Abdunkeln und Weichzeichnen sind einstellbar. Footer- und Zeitleisten-Stil werden je Browser gespeichert.

Das Wetter bleibt aus, bis du einen Ort wählst, per Suche oder per GPS. Bevor du suchst oder GPS nutzt, wird nichts gesendet. Die Ortssuche sendet den eingetippten Text an Open-Meteo; die Vorhersage sendet die Koordinaten des Orts, auf eine Nachkommastelle gerundet (etwa 11 km), an Open-Meteo. Bei GPS fragt der Browser zusätzlich BigDataCloud nach dem Ortsnamen, mit denselben gerundeten Koordinaten. Diese Anfragen gehen direkt vom Browser an die Dienste, nicht über den Daemon. Siehe [Datenschutz](Privacy#deutsch).

### Private Memories

Unter macOS zeigt die Weboberfläche auch private Memories, sobald die Verbindung als vom Konto des Vault-Besitzers stammend bestätigt ist, einschließlich Vault-Pflege-Notizen privater Memories und verlinkter privater Ziele. Auf anderen Systemen zeigt sie nie private Memories. Live-Updates zeigen private Memories nur bestätigten Aufrufern.

### Noch nicht in der UI v2

Drei Aktionen der bisherigen Oberfläche haben in der UI v2 noch keinen Platz (#1561): ein Bild für die Mitte der Ring-Ansicht, das Markieren eines ungeschriebenen Knotens als Skill auf der Karte (`bastra skills add` deklariert Skills weiterhin) und die Pflegemarke *write* für ungeschriebene Notizen.

### Datenzugriff für andere Werkzeuge

Die Vault-Ansichten lesen dieselben lokalen Endpunkte, die jedes andere Werkzeug nutzen kann, nach den normalen `/api/v1`-Zugriffsregeln ([[Architecture]]):

```
GET /api/v1/graph            # Knoten, Kanten, Cluster, ungeschriebene Notizen, Brücken
GET /api/v1/graph/node?id=…  # vollständiger Text einer Notiz
GET /api/v1/graph/semantic   # Positionen nach Bedeutung + ungeschriebene Verbindungen
```
