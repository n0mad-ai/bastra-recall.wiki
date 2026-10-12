# Learned bridges / Gelernte Bridges

[English](#english) · [Deutsch](#deutsch)

## English

Bridges learn vocabulary links from owner-typed prompts and explicit MCP recall calls. Harness/tool queries and rows without a lane do not teach them. Shared recall is optional. The local pool lives in `~/.bastra/bridges` (override `BASTRA_BRIDGES_PATH`); the upgrade copies an old Commons-local pool once and keeps the originals, never overwriting a new pool.

A first independent reach writes an unconfirmed candidate. It expires after 30 days without another reach; a second independent occasion confirms it. Evidence counts caller sessions, or days when no session is known. Confirmed bridges can be demoted after at least 20 fires in 30 days without load/acted-on outcomes and archived after another 30 days without one. An outcome restores a demoted bridge. Shadow fires do not count towards demotion; the archive is reversible and logged.

**Expansion is shadow by default.** `bastra bridges status` and `bastra doctor` show live/shadow; `bastra bridges live on` opts into ranking changes. Run `bastra bridges verify [days]` first: it uses held-out folds and near/far slices plus a foreign-expansion null. `bastra bridges contribute` stages only confirmed, measured, non-demoted candidates meeting the slice/loss/null gates for a reviewed PR; it never pushes automatically. The maintainer's recorded pool did not pass those gates; shadow is not a claim of useful live expansion.

Languages select storage folders, not query partitions. Without `bastra bridges language` override, a query checks all folders; two shared trigger terms normally fire a bridge (all for a one-term bridge, half for an unconfirmed one). Unknown languages use `und`; Unicode letters/marks are retained. Word segmentation for scripts without spaces remains limited. See the [usage guide](https://github.com/n0mad-ai/bastra-recall/blob/main/docs/USAGE.md#commons-verification-and-bridge-language) and [Commons guide](https://github.com/n0mad-ai/bastra-recall/blob/main/docs/commons.md).

## Deutsch

Bridges lernen Wortverbindungen aus vom Nutzer getippten Prompts und expliziten MCP-Recall-Aufrufen. Harness-/Tool-Anfragen und Zeilen ohne Lane lehren sie nicht. Shared Recall ist optional. Der lokale Pool liegt in `~/.bastra/bridges` (Override `BASTRA_BRIDGES_PATH`); das Update kopiert einen alten Commons-lokalen Pool einmal und erhält die Originale, ohne einen neuen Pool zu überschreiben.

Die erste unabhängige Nutzung schreibt einen unbestätigten Kandidaten. Ohne weitere Nutzung verfällt er nach 30 Tagen; eine zweite unabhängige Gelegenheit bestätigt ihn. Evidenz zählt Caller-Sitzungen oder ohne bekannte Sitzung Tage. Bestätigte Bridges können nach mindestens 20 Auslösungen in 30 Tagen ohne Load-/Acted-on-Ergebnis herabgestuft und nach weiteren 30 Tagen ohne Ergebnis archiviert werden. Ein Ergebnis stellt eine herabgestufte Bridge wieder her. Shadow-Auslösungen zählen nicht zur Herabstufung; das Archiv ist rückgängig machbar und protokolliert.

**Expansion ist standardmäßig Shadow.** `bastra bridges status` und `bastra doctor` zeigen live/shadow; `bastra bridges live on` aktiviert Ranking-Änderungen. Führe zuerst `bastra bridges verify [days]` aus: Es verwendet zurückgehaltene Folds und Nah-/Fern-Slices plus eine Nullkontrolle mit fremder Expansion. `bastra bridges contribute` bereitet nur bestätigte, gemessene, nicht herabgestufte Kandidaten vor, die Slice-/Verlust-/Null-Gates bestehen, für einen geprüften PR; es pusht nie automatisch. Der vermerkte Maintainer-Pool bestand diese Gates nicht; Shadow behauptet keine nützliche Live-Expansion.

Sprachen wählen Speicherordner, keine Suchpartitionen. Ohne `bastra bridges language`-Override prüft eine Anfrage alle Ordner; normalerweise lösen zwei gemeinsame Triggerwörter aus (alle bei einem Ein-Wort-Trigger, die Hälfte bei unbestätigten Bridges). Unbekannte Sprachen verwenden `und`; Unicode-Buchstaben/Markierungen bleiben erhalten. Wortsegmentierung für Schriften ohne Leerzeichen bleibt eingeschränkt. Siehe [Nutzungshandbuch](https://github.com/n0mad-ai/bastra-recall/blob/main/docs/USAGE.md#commons-verifikation-und-bridge-sprache) und [Commons-Anleitung](https://github.com/n0mad-ai/bastra-recall/blob/main/docs/commons.md#deutsch).
