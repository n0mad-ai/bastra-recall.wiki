# How Recall Works / Wie der Abruf funktioniert

## English

Bastra Recall searches for memories that may help with the current task. It first returns short candidates; the assistant loads the full text of the ones it needs. A search result is a starting point for checking relevance, not proof that the memory answers the question.

### From question to context

1. Keyword search matches the question against memory titles, summaries, tags, triggers and bodies.
2. If configured and available, embeddings add matches based on meaning.
3. The service combines rankings, applies the relevant filters and returns candidates. The current branch also includes relevance evidence and per-call context-budget handling; see the [changelog](https://github.com/n0mad-ai/bastra-recall/blob/main/CHANGELOG.md) for release availability.
4. The assistant checks the candidates and uses `load_memory` to read the useful entries before applying them.

`recall_when` describes situations where a memory should be useful. Clear, concrete triggers help retrieval. Outdated or irrelevant memories still need review; finding a note does not make its contents correct.

### Reading scores

| Field | How to interpret it |
|---|---|
| `score_kind: rrf` | A combined rank score. A high value reflects position in the search lists, not a probability of relevance. |
| `score_kind: bm25` | A keyword-search score on a different scale. Do not apply fused score bands to it. |
| `score_arms`, `score_version` | Scores are comparable only within the same arm set and formula version. |
| `weak_result`, degradation or evidence metadata | Read these alongside the title and summary. A high-ranked candidate can still lack evidence of relevance. |

`min_score` is a score filter, not a confidence threshold. Increasing it does not prove that the remaining results are useful. An empty result can be the appropriate answer when the vault has no relevant memory.

### Context and performance

Lean results avoid loading every full note into the conversation. This reduces the search response size; it is not a promise about total session token use. `verbosity: "full"` adds diagnostic details. Where available, `max_tokens` limits the estimated size of one recall response; the session-wide budget is a separate feature and currently measured in shadow mode.

The service caches queries and can fall back to keyword search when semantic search is unavailable. Runtime measurements depend on the vault, query, model and warm-up state. For exact ranking, cache and lifecycle behavior, use the maintained [architecture reference](https://github.com/n0mad-ai/bastra-recall/blob/main/docs/architecture.md#search-and-recall) and [tool definitions](https://github.com/n0mad-ai/bastra-recall/blob/main/packages/daemon/src/tool-defs-memory.ts).

## Deutsch

Bastra Recall sucht nach Erinnerungen, die bei der aktuellen Aufgabe helfen könnten. Zuerst liefert es kurze Kandidaten; der Assistent lädt den vollständigen Text der benötigten Einträge. Ein Suchtreffer ist ein Ausgangspunkt zur Relevanzprüfung, kein Beweis dafür, dass die Erinnerung die Frage beantwortet.

### Von der Frage zum Kontext

1. Die Stichwortsuche gleicht die Frage mit Titeln, Zusammenfassungen, Tags, Auslösern und Texten ab.
2. Wenn eingerichtet und verfügbar, ergänzen Embeddings Treffer anhand ihrer Bedeutung.
3. Der Dienst verbindet Ranglisten, wendet passende Filter an und liefert Kandidaten. Der aktuelle Branch enthält außerdem Relevanzevidenz und Kontextbudgets pro Aufruf; den Veröffentlichungsstand nennt der [Changelog](https://github.com/n0mad-ai/bastra-recall/blob/main/CHANGELOG.md).
4. Der Assistent prüft die Kandidaten und liest nützliche Einträge mit `load_memory`, bevor er sie anwendet.

`recall_when` beschreibt Situationen, in denen eine Erinnerung nützlich sein soll. Klare, konkrete Auslöser erleichtern den Abruf. Veraltete oder unpassende Erinnerungen benötigen weiterhin Prüfung; das Finden einer Notiz macht ihren Inhalt nicht automatisch richtig.

### Scores verstehen

| Feld | Bedeutung |
|---|---|
| `score_kind: rrf` | Ein kombinierter Rangwert. Ein hoher Wert beschreibt die Position in Suchlisten, keine Wahrscheinlichkeit für Relevanz. |
| `score_kind: bm25` | Ein Stichwort-Suchwert auf einer anderen Skala. Die Score-Bänder kombinierter Rangwerte gelten hier nicht. |
| `score_arms`, `score_version` | Werte sind nur bei gleichen Sucharmen und gleicher Formelversion vergleichbar. |
| `weak_result`, Hinweise auf Fallback oder Relevanzevidenz | Zusammen mit Titel und Zusammenfassung prüfen. Auch ein hoch platzierter Kandidat kann ohne passende Relevanzevidenz sein. |

`min_score` filtert einen Rangwert und ist keine Vertrauensschwelle. Ein höherer Wert beweist nicht, dass die verbleibenden Treffer nützlich sind. Ein leeres Ergebnis kann richtig sein, wenn der Vault keine passende Erinnerung enthält.

### Kontext und Laufzeit

Kompakte Treffer verhindern, dass jede vollständige Notiz direkt in der Unterhaltung landet. Das verkleinert die Suchantwort; es verspricht keine bestimmte Token-Ersparnis für die gesamte Sitzung. `verbosity: "full"` ergänzt Diagnosedetails. Soweit verfügbar, begrenzt `max_tokens` die geschätzte Größe einer einzelnen Abrufantwort; das globale Sitzungsbudget ist eine separate Funktion und wird derzeit im Shadow-Modus gemessen.

Der Dienst speichert Suchergebnisse zwischen und kann bei nicht verfügbarer semantischer Suche auf Stichwörter zurückfallen. Laufzeiten hängen von Vault, Anfrage, Modell und Aufwärmzustand ab. Genaue Details zu Ranking, Cache und Lebenszyklus stehen in der gepflegten [Architekturreferenz](https://github.com/n0mad-ai/bastra-recall/blob/main/docs/architecture.md#search-and-recall) und den [Tool-Definitionen](https://github.com/n0mad-ai/bastra-recall/blob/main/packages/daemon/src/tool-defs-memory.ts).
