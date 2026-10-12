# Check a release / Release prüfen

[English](#english) · [Deutsch](#deutsch)

## English

For the installed version, run `bastra` or `bastra doctor`; `/health` reports the running daemon version. After an update, the installed package and a still-running daemon can differ. `bastra update --staged` intentionally waits for the next daemon restart. [[Updating]] explains manual and automatic updates.

The current stable release is **1.1.0** (11 October 2026). Read the [changelog](https://github.com/n0mad-ai/bastra-recall/blob/main/CHANGELOG.md) for 1.0.1 and 1.1.0 changes, including dependency-security limits. Downloads come from the [latest GitHub release](https://github.com/n0mad-ai/bastra-recall/releases/latest); the [README support matrix](https://github.com/n0mad-ai/bastra-recall#supported-platforms) names platform and client limits. Source `main` can contain unreleased work.

### What publication verifies

The release is staged as a private draft bound to a specific commit. The workflow refuses a dispatch on a different commit or with package versions different from the tag. Assets are built and checked before publishing the npm set; the wrapper package is last. Already-published versions must match the expected artifact. Only after the complete set is verified is the GitHub draft published. Stable versions and prereleases have different latest-release behaviour.

Since 1.1.0, `node scripts/publish-release-set.mjs --verify` checks the entire npm set in one five-minute window, polling only unfinished packages with increasing pauses capped at 30 seconds. Registry reads share the deadline; late-visible manifests still must match the release. On timeout it names all unfinished packages. **Verification never publishes.** This command belongs in a built source checkout, not a user update command.

Repository maintainers should also check README and Wiki in both languages, hook/command changes and links before releasing. See the [release scripts](https://github.com/n0mad-ai/bastra-recall/blob/main/scripts/bump.mjs). A successful build or a version label alone does not prove publication is complete.

## Deutsch

Die installierte Version zeigt `bastra` oder `bastra doctor`; `/health` nennt die laufende Daemon-Version. Nach einem Update können installiertes Paket und noch laufender Daemon voneinander abweichen. `bastra update --staged` wartet absichtlich auf den nächsten Daemon-Neustart. [[Updating]] erklärt manuelle und automatische Updates.

Der aktuelle stabile Release ist **1.1.0** (11. Oktober 2026). Lies im [Changelog](https://github.com/n0mad-ai/bastra-recall/blob/main/CHANGELOG.md) die Änderungen aus 1.0.1 und 1.1.0 einschließlich Grenzen der Dependency-Sicherheit. Downloads kommen aus dem [aktuellen GitHub-Release](https://github.com/n0mad-ai/bastra-recall/releases/latest); die [README-Support-Matrix](https://github.com/n0mad-ai/bastra-recall#unterstützte-plattformen) nennt Plattform- und Client-Grenzen. Quellcode auf `main` kann unveröffentlichte Arbeit enthalten.

### Was die Veröffentlichung prüft

Der Release wird als privater Draft an einen bestimmten Commit gebunden. Der Workflow verweigert einen Dispatch auf anderem Commit oder mit Paketversionen, die vom Tag abweichen. Assets werden vor dem npm-Paketset gebaut und geprüft; das Wrapper-Paket kommt zuletzt. Bereits veröffentlichte Versionen müssen dem erwarteten Artefakt entsprechen. Erst nach Prüfung des vollständigen Sets wird der GitHub-Draft veröffentlicht. Stabile Versionen und Prereleases behandeln den Latest-Release unterschiedlich.

Seit 1.1.0 prüft `node scripts/publish-release-set.mjs --verify` das gesamte npm-Set in einem gemeinsamen Fünf-Minuten-Fenster. Nur unfertige Pakete werden erneut abgefragt, mit wachsenden Pausen bis 30 Sekunden. Registry-Lesungen teilen die Frist; verspätet sichtbare Manifeste müssen weiterhin zum Release passen. Nach Fristablauf nennt es alle unfertigen Pakete. **Verifikation veröffentlicht nie.** Dieser Befehl gehört in einen gebauten Quellcode-Checkout, nicht in ein Nutzer-Update.

Maintainer sollten vor dem Release auch README und Wiki in beiden Sprachen, Hook-/Befehlsänderungen und Links prüfen. Siehe [Release-Skripte](https://github.com/n0mad-ai/bastra-recall/blob/main/scripts/bump.mjs). Ein erfolgreicher Build oder eine Versionszeile allein beweist keine vollständige Veröffentlichung.
