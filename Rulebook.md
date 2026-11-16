# Rulebook / Regelbuch

[English](#english) · [Deutsch](#deutsch)

## English

New in 1.1.8. The rulebook makes sure the rules you saved in your vault actually reach the assistant, in full, and that the assistant checks them before it changes things. Technical details: [rulebook design notes](https://github.com/n0mad-ai/bastra-recall/blob/main/docs/rulebook.md).

### What counts as a rule

A rule is an ordinary memory with two optional fields:

- `rulebook: always` — the complete text is delivered at every session start.
- `rulebook: on-demand` — only a short description is delivered; the assistant loads the full text with `load_memory` when the rule applies.
- `applies_when` — one sentence, in any language, saying when the rule applies. The assistant decides from this description. Bastra uses no keyword lists or search scores to decide which rules are in the rulebook.

Memories you asked to save yourself (`write_origin: user-directed`) get a sensible default without any file change: active conventions become `always`; preferences, working agreements and reflex memories become `on-demand`. Older memories that might be rules but were never confirmed are only counted, never added automatically. `bastra doctor` shows both numbers.

### Accepting or rejecting proposals

Rule proposals are confirmed in chat on your explicit instruction. The assistant first loads the complete proposal and its revision, then uses `edit_memory` with `expected_revision` and `rulebook_decision` (`decision: accept` or `reject`, `write_origin: user-directed`). The answer states whether the rule is active. Rejecting a proposal preserves an existing bound rule. The origin field attests your instruction; it is not independent human authentication, and agents must never self-confirm.

From the relevant project directory, `bastra rules proposals` displays full proposals and revisions. `bastra rules confirm|reject <id> <revision> user-directed` applies the same decision. MCP uses `list_rules({proposals:true})`, `load_memory` and `edit_memory`; HTTP uses their existing `/api/v1/` endpoints with normal authentication. Stale revisions are refused. No web confirmation page is required. Historical archive proposals use `archive_memory` separately on your instruction.

### When the rules arrive

On supported hook hosts (Claude Code and Codex) the rulebook is delivered at session start, resume, clear, compact and fork, and again after 25 tool calls without a new prompt. Always rules are never cut off. Their fixed budget is 8,000 characters. A rule that does not fit is named as overflow, and doctor suggests shortening it or switching it to on-demand.

The complete catalog is always reachable with `list_rules`. It returns pages with a total count, a catalog ID and `end=true` on the last page.

### The check before changes

Since 1.2.0, repeated procedure guidance and active-convention explanations are shorter when unchanged. The first delivery, rule or language changes, and reset/clear/compact restore the full guidance. Each round still carries its current check, exceptions, rule IDs/revisions and validator parameters. A successful HTTP response confirms delivery to the hook client; it does not prove native-host inclusion or compliance. Repetition of the central MCP server instructions by Codex's host projection remains an open host issue.

In each new round the assistant reports which rules apply with `rulebook_check` (for example `applicable: ["rule-id"]`, or `applicable: []` when none applies). This is an honest self-report, not proof.

Since 1.2.0, structural task notifications and agent messages preserve the current round, its check and loaded-rule evidence. Actual owner prompts still start a round. Nested saves in opaque Codex `functions.exec` now count only through successful daemon handler receipts bound to session, actor, context and round. Without transport attribution, the agent supplies `session_id` and its worker `agent_id` (main omits the latter) as with rule loads. Native timestamps must establish that the save completed after the event; missing or equal times keep the reminder open. Failed writes, holds, unrelated actors and new contexts cannot clear it. JavaScript source and aggregate output are never execution evidence. These adapter checks do not certify every native host version.

- Reading is never blocked.
- Before the first action that may change something, a missing check is refused at most **twice per round**. After that the action runs and is logged as unchecked.
- Before the answer, Claude Code and the tested Codex CLI versions can pause the answer **once per round** if the check is missing.
- If Bastra itself is slow or down, nothing is blocked (fail-open). The next prompt reports the unchecked steps.
- No question is put to you. Autonomous runs keep working without you.

Clients without hooks (for example Claude Desktop, or ChatGPT over remote MCP) get no automatic delivery: they receive the rules only by reading the catalog with `list_rules` and loading the bodies with `load_memory`. Their guidance is advisory; nothing is refused or paused there.

For messages you will copy somewhere else, the assistant can also report the task stage (`translate-only`, `draft-for-review`, `approved-copy` or `none`). This is the assistant's own report. It is not your approval, and Bastra never sends anything itself. Length checks for size-limited channels use `validate_artifact`; see [[Tools Reference]].

### Writing lasting rules

Since 1.2.0, saving or editing a rule or pending rule proposal returns a `rule_text_review` request. The assistant reviews the complete resulting title, summary, body and applicability: lasting guidance belongs in the rule, temporary progress belongs in a work-state note or issue, and addenda should be integrated. Incident dates, quoted examples and explicit time limits you decided remain valid. Ordinary notes receive no rule review.

The server does not scan or classify wording. `status: not-assessed` means review is requested, not that an error was found. This advice does not rewrite, reject or activate anything, and a successful write should not be repeated just to acknowledge it.

### "Like last time"

References such as "like last time" or "as we did before" make the assistant search memory first. If no matching rule exists, it says so. Repeated corrections can trigger a reminder to save a rule. The curator can suggest reflex mode for frustration memories you saved yourself; this needs your confirmation.

### After updating

Since 1.2.0, `bastra update` registers the hooks for Claude Code and Codex itself. Coming from 1.1.8 or older with an `npm install -g bastra-recall` install, first run `npm install -g bastra-recall@latest` once. In Codex, review and trust new hooks in `/hooks`. See [[Updating]].

### See what happened

`bastra logs --conventions` (last seven days, or `--since 1d`) reads your local logs offline: which rules were shown and loaded, refusals, timeouts and validator receipts. `bastra doctor` shows the rule counts and any overflow. See [[Doctor]] and [[Telemetry]].

The [synthetic E2E probe](https://github.com/n0mad-ai/bastra-recall/tree/main/tools/probes/convention-e2e) records a small controlled bridge observation: five Codex outputs met pre-registered fixture criteria, while five unauthenticated Claude attempts remained blocked. Both first and eventual correctness are 5/10, with zero repair generations needed. Controller-supplied loads and context do not establish autonomous rule use or native hook inclusion; requested models are distinct from unknown confirmed backend versions. The reliability target remains unmeasured.

### Limits

- The assistant decides whether a rule applies, and it can be wrong. Bastra checks that a decision was made, not that the answer follows the rule. Only rules with a validator (such as a length limit) are checked mechanically.
- Agents can edit existing rules directly, including weakening them. Review rule changes in your vault.
- The reliability target is not measured yet.

## Deutsch

Neu in 1.1.8. Das Regelbuch sorgt dafür, dass die Regeln aus deinem Vault den Assistenten wirklich vollständig erreichen und dass er sie prüft, bevor er etwas verändert. Technische Details: [Entwurfsnotizen zum Regelbuch](https://github.com/n0mad-ai/bastra-recall/blob/main/docs/rulebook.md).

### Was als Regel zählt

Eine Regel ist eine normale Erinnerung mit zwei optionalen Feldern:

- `rulebook: always` – der vollständige Text kommt bei jedem Sitzungsstart an.
- `rulebook: on-demand` – nur eine kurze Beschreibung kommt an; der Assistent lädt den vollständigen Text mit `load_memory`, wenn die Regel passt.
- `applies_when` – ein Satz in beliebiger Sprache, wann die Regel gilt. Der Assistent entscheidet anhand dieser Beschreibung. Bastra nutzt keine Wortlisten und keine Suchwerte, um festzulegen, welche Regeln ins Regelbuch gehören.

Erinnerungen, die du selbst speichern lassen hast (`write_origin: user-directed`), bekommen ohne Dateiänderung einen sinnvollen Standard: Aktive Konventionen werden `always`; Vorlieben, Arbeitsabsprachen und Reflex-Erinnerungen werden `on-demand`. Ältere Erinnerungen, die Regeln sein könnten, aber nie bestätigt wurden, werden nur gezählt und nie automatisch aufgenommen. `bastra doctor` zeigt beide Zahlen.

### Vorschläge annehmen oder ablehnen

Regelvorschläge werden auf deine ausdrückliche Anweisung im Chat bestätigt. Der Assistent lädt zuerst den vollständigen Vorschlag samt Revision und verwendet dann `edit_memory` mit `expected_revision` und `rulebook_decision` (`decision: accept` oder `reject`, `write_origin: user-directed`). Die Antwort nennt, ob die Regel gilt. Ablehnung erhält eine bereits geltende Regel. Das Herkunftsfeld attestiert deinen Auftrag; es ist keine unabhängige Nutzerprüfung. Agenten dürfen sich nicht selbst bestätigen.

Im passenden Projektverzeichnis zeigt `bastra rules proposals` vollständige Vorschläge und Revisionen. `bastra rules confirm|reject <id> <revision> user-directed` setzt dieselbe Entscheidung um. MCP verwendet `list_rules({proposals:true})`, `load_memory` und `edit_memory`; HTTP nutzt ihre bestehenden `/api/v1/`-Endpunkte mit üblicher Authentifizierung. Veraltete Revisionen werden verweigert. Eine Web-Bestätigungsseite ist nicht erforderlich. Historische Archivvorschläge nutzen getrennt `archive_memory` auf deinen Auftrag.

### Wann die Regeln ankommen

Auf unterstützten Hook-Hosts (Claude Code und Codex) kommt das Regelbuch bei Sitzungsstart, Fortsetzen, Clear, Kompaktierung und Fork an, und erneut nach 25 Toolaufrufen ohne neuen Prompt. Always-Regeln werden nie abgeschnitten. Ihr festes Budget ist 8.000 Zeichen. Eine Regel, die nicht passt, wird als Überlauf genannt; Doctor empfiehlt dann Kürzen oder die Zustellart on-demand.

Der vollständige Katalog ist immer über `list_rules` erreichbar. Er kommt in Seiten mit Gesamtzahl, Katalogkennung und `end=true` auf der letzten Seite.

### Die Prüfung vor Änderungen

Seit 1.2.0 werden unveränderte Verfahrenshinweise und Erläuterungen aktiver Konventionen kürzer. Beim ersten Mal, nach Regel- oder Sprachänderungen und nach Reset/Clear/Compact kommt wieder die Vollfassung. Jede Runde enthält weiter ihre aktuelle Prüfpflicht, Ausnahmen, Regel-IDs/Revisionen und Validatorparameter. Eine erfolgreiche HTTP-Antwort bestätigt die Zustellung zum Hook-Client, nicht die Übernahme oder Befolgung durch den nativen Host. Die Wiederholung der zentralen MCP-Serveranweisung durch die Codex-Hostprojektion bleibt ein offenes Hostproblem.

In jeder neuen Runde meldet der Assistent mit `rulebook_check`, welche Regeln passen (zum Beispiel `applicable: ["regel-id"]` oder `applicable: []`, wenn keine passt). Das ist eine ehrliche Selbstauskunft, kein Beweis.

Seit 1.2.0 erhalten strukturelle Task-Benachrichtigungen und Agentennachrichten die aktuelle Runde samt Prüfung und Ladebelegen. Echte Nutzerprompts beginnen weiterhin eine Runde. Verschachtelte Saves in opakem Codex-`functions.exec` zählen jetzt nur über erfolgreiche Handlerbelege, gebunden an Sitzung, Akteur, Kontext und Runde. Ohne Transportzuordnung meldet der Agent wie beim Laden `session_id` und seine Worker-`agent_id` (Main lässt letztere weg). Native Zeitstempel müssen die Speicherung nach dem Ereignis belegen; fehlende oder gleiche Zeiten lassen den Hinweis offen. Fehlgeschlagene Writes, Holds, fremde Akteure und neue Kontexte zählen nicht. JavaScript-Quelltext und Sammelausgaben sind keine Ausführungsbelege. Diese Adapterprüfungen zertifizieren nicht jede native Host-Version.

- Lesen wird nie gesperrt.
- Vor der ersten Aktion, die etwas verändern kann, wird eine fehlende Prüfung höchstens **zweimal pro Runde** abgelehnt. Danach läuft die Aktion weiter und wird als ungeprüft erfasst.
- Vor der Antwort können Claude Code und die geprüften Codex-CLI-Versionen die Antwort **einmal pro Runde** anhalten, wenn die Prüfung fehlt.
- Ist Bastra selbst langsam oder nicht erreichbar, wird nichts gesperrt. Der nächste Prompt meldet die ungeprüften Schritte.
- Du wirst nichts gefragt. Autonome Läufe arbeiten ohne dich weiter.

Clients ohne Hooks (zum Beispiel Claude Desktop oder ChatGPT über Remote-MCP) erhalten keine automatische Zustellung: Sie bekommen die Regeln nur, indem sie den Katalog mit `list_rules` lesen und die Texte mit `load_memory` laden. Dort bleibt es bei Empfehlungen; nichts wird verweigert oder angehalten.

Bei Nachrichten, die du woanders einfügst, kann der Assistent zusätzlich die Aufgabenstufe melden (`translate-only`, `draft-for-review`, `approved-copy` oder `none`). Das ist die eigene Auskunft des Assistenten. Sie ist nicht deine Freigabe, und Bastra versendet selbst nie etwas. Längenprüfungen für Kanäle mit Zeichengrenze laufen über `validate_artifact`; siehe [[Tools Reference]].

### Dauerhafte Regeln schreiben

Seit 1.2.0 liefert das Speichern oder Ändern einer Regel oder eines Regelvorschlags die Prüfbitte `rule_text_review`. Der Assistent prüft den vollständigen resultierenden Titel, die Zusammenfassung, den Body und die Anwendungsbeschreibung: Dauerhafte Vorgaben gehören in die Regel, Zwischenstände in eine Arbeitsstand-Notiz oder ein Issue; Nachträge sollen eingearbeitet werden. Vorfalldaten, zitierte Beispiele und von dir ausdrücklich beschlossene Zeitgrenzen bleiben erlaubt. Gewöhnliche Notizen erhalten keinen Regelhinweis.

Der Server durchsucht oder klassifiziert keinen Wortlaut. `status: not-assessed` bedeutet eine Prüfbitte, keinen erkannten Fehler. Dieser Hinweis schreibt nichts um, lehnt nichts ab und aktiviert keine Regel. Ein erfolgreicher Schreibaufruf wird nicht allein zur Bestätigung wiederholt.

### „Wie letztes Mal“

Verweise wie „wie letztes Mal“ oder „wie wir es schon gemacht haben“ lassen den Assistenten zuerst im Gedächtnis suchen. Gibt es keine passende Regel, sagt er das. Wiederholte Korrekturen können eine Erinnerung zum Speichern einer Regel auslösen. Der Kurator kann für selbst gespeicherte Frust-Erinnerungen den Reflex-Modus vorschlagen; das braucht deine Bestätigung.

### Nach dem Update

Seit 1.2.0 registriert `bastra update` die Hooks für Claude Code und Codex selbst. Wer von 1.1.8 oder älter kommt und mit `npm install -g bastra-recall` installiert hat, führt zuerst einmal `npm install -g bastra-recall@latest` aus. Prüfe und bestätige in Codex neue Hooks unter `/hooks`. Siehe [Aktualisieren](Updating#deutsch).

### Nachsehen, was passiert ist

`bastra logs --conventions` (letzte sieben Tage, oder `--since 1d`) liest deine lokalen Logs offline: welche Regeln gezeigt und geladen wurden, Ablehnungen, Zeitüberschreitungen und Prüfbelege. `bastra doctor` zeigt die Regelzahlen und jeden Überlauf. Siehe [[Doctor]] und [[Telemetry]].

Die [synthetische E2E-Probe](https://github.com/n0mad-ai/bastra-recall/tree/main/tools/probes/convention-e2e) erfasst eine kleine kontrollierte Beobachtung: Fünf Codex-Ausgaben erfüllten vorab festgelegte Fixture-Kriterien; fünf Claude-Versuche ohne isolierte Authentisierung blieben blockiert. Erste und abschließende Korrektheit betragen jeweils 5/10; Reparaturgenerationen waren nicht nötig. Vom Controller geladene Regeln und Kontext belegen keine autonome Regelnutzung oder native Hook-Übernahme. Angeforderte Modelle sind von unbekannten bestätigten Backend-Versionen getrennt. Das Zuverlässigkeitsziel bleibt ungemessen.

### Grenzen

- Der Assistent entscheidet, ob eine Regel passt, und kann sich irren. Bastra prüft, dass eine Entscheidung getroffen wurde, nicht, dass die Antwort der Regel folgt. Nur Regeln mit Validator (etwa eine Längengrenze) werden mechanisch geprüft.
- Agenten können bestehende Regeln direkt ändern, auch abschwächen. Prüfe Regeländerungen in deinem Vault.
- Das Zuverlässigkeitsziel ist noch nicht gemessen.
