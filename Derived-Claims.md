# Check claims against sources / Aussagen gegen Quellen prüfen

[English](#english) · [Deutsch](#deutsch)

## English

A memory can declare `derived_claims`: each claim has `id`, a vault-relative `source` and `resolver`. `load_memory` checks these read-only and returns `derived.claims` alongside the note, including in lean output. It changes neither note nor source. No claims means no source is read.

| Resolver | Check |
|---|---|
| `count.markdown-numbered-list.v1` | Count numbered items and compare with `expect`; without it return the observed count |
| `quote.v1` | Find `exact` text in the source |
| `sha256.v1` | Compare the digest of the file's bytes with the recorded digest |

Verdicts are `matches`, `differs`, `gone` (quote absent), `ambiguous` (more than one occurrence), or `unverifiable`. Sources outside the vault, escaping symlinks, directories, missing files and files over 1 MB are unverifiable. Counted lists respect fenced code; quotes are normalized and source reads are bounded. `bastra doctor` lists differences, gone and ambiguous claims and counts unverifiable ones without changing its exit code. A difference asks the reader to decide; it does not change the memory automatically. See the [memory schema](https://github.com/n0mad-ai/bastra-recall/blob/main/docs/memory-schema.md) for complete field shapes.

## Deutsch

Eine Erinnerung kann `derived_claims` deklarieren: Jeder Claim hat `id`, eine vault-relative `source` und einen `resolver`. `load_memory` prüft sie nur lesend und liefert `derived.claims` neben der Notiz, auch in Lean-Ausgabe. Weder Notiz noch Quelle werden geändert. Ohne Claims wird keine Quelle gelesen.

| Resolver | Prüfung |
|---|---|
| `count.markdown-numbered-list.v1` | Nummerierte Einträge zählen und mit `expect` vergleichen; ohne diesen Wert die beobachtete Zahl liefern |
| `quote.v1` | `exact`-Text in der Quelle suchen |
| `sha256.v1` | Digest der Dateibytes mit dem vermerkten Digest vergleichen |

Urteile sind `matches`, `differs`, `gone` (Zitat fehlt), `ambiguous` (mehr als ein Vorkommen) oder `unverifiable`. Quellen außerhalb des Vaults, herausführende Symlinks, Ordner, fehlende Dateien und Dateien über 1 MB sind nicht prüfbar. Listenzählungen beachten Code-Fences; Zitate werden normalisiert und Quell-Lesungen begrenzt. `bastra doctor` listet Abweichungen, verschwundene und mehrdeutige Claims und zählt nicht prüfbare, ohne den Exit-Code zu ändern. Eine Abweichung fordert den Leser zur Entscheidung auf; sie ändert die Erinnerung nicht automatisch. Vollständige Feldformen stehen im [Memory-Schema](https://github.com/n0mad-ai/bastra-recall/blob/main/docs/memory-schema.md).
