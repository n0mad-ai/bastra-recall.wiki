# Bastra Recall — Wiki

[English](#english) · [Deutsch](#deutsch)

## English

**Version 1.2.0** adds tasks and reminders that are on for everyone, agents' final reports in Recall, and the rebuilt [[web UI|Web UI]] (UI v2, on by default on macOS). Tasks arise in conversation, your instruction in chat is the approval, due tasks can show up as Mac notifications and in the chat you last used. Local state moves once into the [[Local App Database]]; memories stay Markdown. Node 22.22 to 26 are supported. Updating from 1.1.8 with an `npm install -g bastra-recall` install needs one extra step; see [[Updating]]. Version 1.2.1 brings security and bug fixes, no new features. All changes: [changelog](https://github.com/n0mad-ai/bastra-recall/blob/main/CHANGELOG.md).

**Tested clients:** Claude Code (CLI), Codex (CLI), Claude Desktop, ChatGPT (web and phone app, over remote MCP) and the ChatGPT desktop app with Codex. Other MCP clients may work but are not tested; they are added once they are tested. **Platforms:** macOS is supported. On Linux the test suite runs in CI, but real use is not yet properly tested; that follows. Windows is an experimental preparation and not part of 1.2.0.

**Less repeating yourself. One shared memory for your AI tools.**

Bastra Recall keeps preferences, decisions and lessons in readable Markdown files on your computer. Connected assistants can retrieve that context in later sessions; supported integrations also help them save and recall during normal work.

**Version 1.2.1 is available.** Start with the [README](https://github.com/n0mad-ai/bastra-recall#install) for installation and the [support matrix](https://github.com/n0mad-ai/bastra-recall#supported-surfaces) for each app’s tested status. Published downloads are in the [latest release](https://github.com/n0mad-ai/bastra-recall/releases/latest).

### Start here

| You want to… | Guide |
|---|---|
| Check your computer and search options | [[System Requirements]] |
| Connect Claude Desktop | [[Claude Desktop]] |
| Connect Codex or ChatGPT Desktop | [Codex guide](https://github.com/n0mad-ai/bastra-recall/blob/main/docs/CODEX.md) |
| Use Recall from ChatGPT on the web or the phone app | [Remote access guide](https://github.com/n0mad-ai/bastra-recall/blob/main/docs/REMOTE-ACCESS.md) |
| Check authentication behind a local proxy | [[Proxy Authentication]] |
| Understand the macOS account boundary | [[Local Account Boundary]] |
| Read the historical approval-key investigation | [[Owner Approval Key Isolation]] |
| Bring in existing memories | [[Importing Memories]] |
| Use the web UI: dashboard, vault views, memory browser, agent window | [[Web UI]] |
| Understand what stays local | [[Privacy]] |
| Update or remove registrations | [[Updating]] |
| See activity in Claude Code and Codex | [[Statusline]] |
| Receive saved rules, confirm chat proposals and review lasting guidance | [[Rulebook]] |
| Manage tasks and execution authorized in chat | [[Proactive Tasks]] |
| Read reports, open questions and progress | [Task reports](Proactive-Tasks#task-reports) |
| Receive due tasks in the active Claude Code or attached Codex CLI chat | [[Active Chat Notifications]] |
| Watch local project, worktree, task-phase and metadata state | [[Local Task State Adapters]] |
| Integrate a local task app | [[Local Task App API]] |
| Maintain user guides for your projects | [[Product Docs]] |
| Use community recipes | [[Bastra Commons]] |
| Check setup and configuration | [[Doctor]] |
| Configure Recall, environment options, personality and login registration | [[Settings]] |
| Understand local state and rollback | [[Local App Database]] |
| Review unsaved local context | [[Local Drafts]] |
| Control pending suggestions | [[Pending Relay]] |
| Understand credential redaction limits | [[Secret Redaction]] |
| Choose a local text model | [[Model Recommendations]] |
| Compare measured local models | [[Local Model Comparison]] |
| Explore code dependencies (experimental) | [[Code Awareness]] |
| Read recall activity and costs | [[Telemetry]] |
| Understand optional training data capture | [[Training Capture]] |
| Set up Codex save notices | [[Codex Save Notices]] |
| Opt into reversible shell operations | [[Archiving and Git Snapshots]] |
| Compare copies of one vault | [[Vault Reconciliation]] |
| Reduce background work on battery | [[Battery Saver]] |
| Check claims against their sources | [[Derived Claims]] |
| Understand learned vocabulary links | [[Learned Bridges]] |
| Check a complete published release | [[Release Check]] |

### Go deeper

[[How Recall Works]] explains retrieval and its limits. [[Valence and Reflex]] covers priority and reminder signals. [[Tools Reference]] describes the API; [[Architecture]] is for contributors.

For examples and troubleshooting, use the [usage guide](https://github.com/n0mad-ai/bastra-recall/blob/main/docs/USAGE.md). Questions are welcome in [Discussions](https://github.com/n0mad-ai/bastra-recall/discussions).

## Deutsch

**Version 1.2.0** bringt Aufgaben und Erinnerungen, die für alle an sind, Abschlussberichte der Agenten in Recall und die neu gebaute [Weboberfläche](Web-UI#deutsch) (UI v2, unter macOS standardmäßig an). Aufgaben entstehen im Gespräch, deine Anweisung im Chat ist die Freigabe, fällige Aufgaben können als Mac-Mitteilung und im zuletzt benutzten Chat erscheinen. Lokaler Zustand zieht einmalig in die [lokale App-Datenbank](Local-App-Database#deutsch) um; Memories bleiben Markdown. Unterstützt werden Node 22.22 bis 26. Wer von 1.1.8 kommt und mit `npm install -g bastra-recall` installiert hat, braucht beim Update einen zusätzlichen Schritt; siehe [Aktualisieren](Updating#deutsch). Version 1.2.1 bringt Sicherheits- und Fehlerkorrekturen, keine neuen Funktionen. Alle Änderungen: [Changelog](https://github.com/n0mad-ai/bastra-recall/blob/main/CHANGELOG.md).

**Getestete Clients:** Claude Code (CLI), Codex (CLI), Claude Desktop, ChatGPT (Web und Handy-App, über Remote-MCP) und die ChatGPT-Desktop-App mit Codex. Andere MCP-Clients können funktionieren, sind aber nicht getestet; sie werden aufgenommen, sobald sie getestet sind. **Plattformen:** macOS wird unterstützt. Unter Linux läuft die Testsuite in der CI, im echten Einsatz ist es aber noch nicht richtig getestet; das wird nachgeholt. Windows ist eine experimentelle Vorbereitung und nicht Teil von 1.2.0.

**Weniger wiederholen. Ein gemeinsames Gedächtnis für deine KI-Tools.**

Bastra Recall bewahrt Vorlieben, Entscheidungen und Erkenntnisse als lesbare Markdown-Dateien auf deinem Rechner. Verbundene Assistenten können diesen Kontext in späteren Sitzungen abrufen; unterstützte Integrationen helfen außerdem beim Speichern und Erinnern während der Arbeit.

**Version 1.2.1 ist verfügbar.** Die [README](https://github.com/n0mad-ai/bastra-recall#installation) führt durch die Einrichtung; die [Support-Matrix](https://github.com/n0mad-ai/bastra-recall#unterstützte-oberflächen) nennt den Prüfstatus jeder App. Veröffentlichte Downloads stehen im [aktuellen Release](https://github.com/n0mad-ai/bastra-recall/releases/latest).

### Hier anfangen

| Du möchtest… | Anleitung |
|---|---|
| Recall, Umgebungsoptionen, Persönlichkeit und Login-Registrierung einstellen | [Einstellungen](Settings#deutsch) |
| Lokalen Zustand und Rückweg verstehen | [Lokale App-Datenbank](Local-App-Database#deutsch) |
| Rechner und Suchoptionen prüfen | [[System Requirements]] |
| Claude Desktop verbinden | [[Claude Desktop]] |
| Codex oder ChatGPT Desktop verbinden | [Codex-Anleitung](https://github.com/n0mad-ai/bastra-recall/blob/main/docs/CODEX.md) |
| Recall aus ChatGPT im Web oder in der Handy-App nutzen | [Fernzugriff-Anleitung](https://github.com/n0mad-ai/bastra-recall/blob/main/docs/REMOTE-ACCESS.md) (Englisch) |
| Anmeldung hinter einem lokalen Proxy prüfen | [[Proxy Authentication]] |
| Die macOS-Kontogrenze verstehen | [[Local Account Boundary]] |
| Historische Untersuchung der Freigabeschlüssel lesen | [[Owner Approval Key Isolation]] |
| Vorhandene Erinnerungen übernehmen | [[Importing Memories]] |
| Die Weboberfläche nutzen: Dashboard, Vault-Ansichten, Memory-Browser, Agentenfenster | [Weboberfläche](Web-UI#deutsch) |
| Verstehen, was lokal bleibt | [[Privacy]] |
| Aktualisieren oder Registrierungen entfernen | [[Updating]] |
| Aktivität in Claude Code und Codex sehen | [[Statusline]] |
| Gespeicherte Regeln empfangen, Chat-Vorschläge bestätigen und dauerhafte Vorgaben prüfen | [[Rulebook]] |
| Aufgaben und im Chat beauftragte Ausführung nutzen | [Proaktive Aufgaben](Proactive-Tasks#deutsch) |
| Berichte, offene Rückfragen und Fortschritt lesen | [Aufgabenberichte](Proactive-Tasks#aufgabenberichte) |
| Fällige Aufgaben im aktiven Claude-Code- oder angebundenen Codex-CLI-Chat empfangen | [Einrichtung und Grenzen](Active-Chat-Notifications#deutsch) |
| Lokale Projekt-, Worktree-, Aufgabenphasen- und Metadatenzustände beobachten | [[Local Task State Adapters]] |
| Eine lokale Aufgaben-App anbinden | [[Lokale Aufgaben-App-Schnittstelle|Local Task App API]] |
| Projektanleitungen pflegen lassen | [[Product Docs]] |
| Community-Rezepte nutzen | [[Bastra Commons]] |
| Einrichtung und Konfiguration prüfen | [[Doctor]] |
| Ungespeicherten lokalen Kontext prüfen | [[Local Drafts]] |
| Weitergereichte Vorschläge steuern | [[Pending Relay]] |
| Grenzen der Geheimnisschwärzung verstehen | [[Secret Redaction]] |
| Ein lokales Textmodell wählen | [[Model Recommendations]] |
| Gemessene lokale Modelle vergleichen | [[Local Model Comparison]] |
| Code-Abhängigkeiten erkunden (experimentell) | [[Code Awareness]] |
| Abrufaktivität und Kosten lesen | [[Telemetry]] |
| Optionale Trainingsaufzeichnung verstehen | [[Training Capture]] |
| Codex-Speicherhinweise einrichten | [[Codex Save Notices]] |
| Rückgängig machbare Shell-Aktionen einschalten | [[Archiving and Git Snapshots]] |
| Kopien eines Vaults vergleichen | [[Vault Reconciliation]] |
| Hintergrundarbeit auf Akku verringern | [[Battery Saver]] |
| Aussagen gegen ihre Quellen prüfen | [[Derived Claims]] |
| Gelernte Wortverbindungen verstehen | [[Learned Bridges]] |
| Einen vollständig veröffentlichten Release prüfen | [[Release Check]] |

### Mehr erfahren

[[How Recall Works]] erklärt Suche und Grenzen. [[Valence and Reflex]] beschreibt Prioritäts- und Erinnerungssignale. [[Tools Reference]] dokumentiert die API; [[Architecture]] richtet sich an Mitwirkende.

Beispiele und Fehlerbehebung stehen im [Nutzungshandbuch](https://github.com/n0mad-ai/bastra-recall/blob/main/docs/USAGE.md). Fragen sind in den [Discussions](https://github.com/n0mad-ai/bastra-recall/discussions) willkommen.
