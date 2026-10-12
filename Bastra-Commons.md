# Bastra Commons

[English](#english) · [Deutsch](#deutsch)

## English

Commons is an optional public collection of engineering recipes and verification records, separate from your private vault. It is off by default. After enabling it and restarting the daemon, recall adds read-only keyword-search hits under `scope: commons`, weighted below personal memories; on an ID collision your personal memory wins. Check each recipe's environment and works/fails evidence before using it.

### Start and control

```bash
bastra commons enable
bastra commons status
bastra commons update
bastra commons disable
bastra commons verify <recipe-id> works|fails ["env note"]
```

`enable` clones the repository and turns it on; restart the daemon to apply the change. `update` pulls with `--ff-only`. `disable` stops loading it and retains the clone. The default repository is `github.com/n0mad-ai/bastra-commons`, stored at `~/.bastra/commons` (`BASTRA_COMMONS_PATH` can override the location).

### Privacy and contribution

The daemon never writes the read-only clone or automatically exports your private notes. Verification is an explicit submission: the command records your result and attempts a small public PR, subject to review. Check what you submit, including the environment note. The verifier filename uses a hash of Git email; the PR is public and is not anonymous.

`BASTRA_COMMONS_REPO` changes the target. Only `github.com/n0mad-ai/…` is accepted by default; deliberately using another target needs `BASTRA_ALLOW_REMOTE_COMMONS=1`, and each clone/submission prints that target. Bridge scrubbing is best-effort; human review remains necessary. A cloud assistant can still receive recalled context through its ordinary client path; see [[Privacy]].

### Current limits

Commons recipes are keyword-indexed and read-only. Learned bridges have their own opt-in; local bridges live outside the Commons checkout in `~/.bastra/bridges`. Query expansion stays shadow by default, and contribution requires measured held-out evidence. See [[Learned Bridges]] for commands, language handling and limits; do not treat a learned link as a proven improvement.

Recipe text is CC BY 4.0 (credit authors); code snippets are CC0 1.0. [Complete guide and reference](https://github.com/n0mad-ai/bastra-recall/blob/main/docs/commons.md).

## Deutsch

Commons ist eine optionale öffentliche Sammlung von Engineering-Rezepten und Verifikationsbelegen, getrennt von deinem privaten Vault. Es ist standardmäßig aus. Nach dem Einschalten und Daemon-Neustart ergänzt Recall nur lesende Stichworttreffer mit `scope: commons`, unterhalb persönlicher Erinnerungen gewichtet; bei gleicher ID gewinnt deine persönliche Erinnerung. Prüfe Umgebung und Works-/Fails-Belege eines Rezepts vor der Nutzung.

### Starten und steuern

```bash
bastra commons enable
bastra commons status
bastra commons update
bastra commons disable
bastra commons verify <recipe-id> works|fails ["env note"]
```

`enable` klont das Repository und schaltet es ein; starte zum Anwenden den Daemon neu. `update` zieht mit `--ff-only` nach. `disable` beendet das Laden und behält den Klon. Standard-Repository ist `github.com/n0mad-ai/bastra-commons`, gespeichert unter `~/.bastra/commons` (`BASTRA_COMMONS_PATH` kann den Ort überschreiben).

### Datenschutz und Beiträge

Der Daemon schreibt nie den nur lesenden Klon und exportiert keine privaten Notizen automatisch. Eine Verifikation ist eine ausdrückliche Einreichung: Der Befehl vermerkt dein Ergebnis und versucht einen kleinen öffentlichen PR zur Prüfung. Prüfe die eingereichten Angaben einschließlich der Umgebungsnotiz. Der Verifier-Dateiname verwendet einen Hash der Git-E-Mail; der PR ist öffentlich und nicht anonym.

`BASTRA_COMMONS_REPO` ändert das Ziel. Standardmäßig ist nur `github.com/n0mad-ai/…` erlaubt; ein bewusst anderes Ziel verlangt `BASTRA_ALLOW_REMOTE_COMMONS=1`, und jeder Klon-/Einreichungsvorgang nennt es. Bridge-Schwärzung ist best-effort; menschliche Prüfung bleibt nötig. Ein Cloud-Assistent kann weiterhin abgerufenen Kontext über seinen gewöhnlichen Client-Weg erhalten; siehe [[Privacy]].

### Heutige Grenzen

Commons-Rezepte sind stichwortindiziert und nur lesend. Gelernte Bridges haben ein eigenes Opt-in; lokale Bridges liegen außerhalb des Commons-Checkouts in `~/.bastra/bridges`. Query-Expansion bleibt standardmäßig Shadow, Beiträge verlangen gemessene Evidenz aus zurückgehaltenen Daten. [[Learned Bridges]] erklärt Befehle, Sprachen und Grenzen; eine gelernte Verbindung ist kein bewiesener Nutzen.

Rezepttexte sind CC BY 4.0 (Autoren nennen), Code-Snippets CC0 1.0. [Vollständige Anleitung und Referenz](https://github.com/n0mad-ai/bastra-recall/blob/main/docs/commons.md#deutsch).
