# Check a release / Release prüfen

[English](#english) · [Deutsch](#deutsch)

## English

For the installed version, run `bastra` or `bastra doctor`; `/health` reports the running daemon version. After an update, the installed package and a still-running daemon can differ. `bastra update --staged` intentionally waits for the next daemon restart. [[Updating]] explains manual and automatic updates.

These pages document stable release **1.3.0**. The [latest GitHub release](https://github.com/n0mad-ai/bastra-recall/releases/latest) identifies which version is currently public and available. Read the [changelog](https://github.com/n0mad-ai/bastra-recall/blob/main/CHANGELOG.md) for changes and the [README support matrix](https://github.com/n0mad-ai/bastra-recall#supported-surfaces) for the tested clients and their limits. Source `main` can contain unreleased work.

### What publication verifies

Maintainers rehearse the release on the tested commit before publishing Wiki changes. The rehearsal needs neither a draft nor a Wiki attestation. The real workflow requires the published English and German Wiki. The maintainer checklist covers how to recover from a failed publication.

The release is staged as a private draft bound to a specific commit. The workflow refuses a dispatch on a different commit or with package versions different from the tag. Assets are built and checked before publishing the npm set; the wrapper package is last. Already-published versions must match the expected artifact. Only after the complete set is verified is the GitHub draft published. Stable versions and prereleases have different latest-release behaviour.

For the maintainer checklist, see [RELEASING.md](https://github.com/n0mad-ai/bastra-recall/blob/main/docs/RELEASING.md).

## Deutsch

Die installierte Version zeigt `bastra` oder `bastra doctor`; `/health` nennt die laufende Daemon-Version. Nach einem Update können installiertes Paket und noch laufender Daemon voneinander abweichen. `bastra update --staged` wartet absichtlich auf den nächsten Daemon-Neustart. [[Updating]] erklärt manuelle und automatische Updates.

Diese Seiten dokumentieren den stabilen Release **1.3.0**. Der [aktuelle GitHub-Release](https://github.com/n0mad-ai/bastra-recall/releases/latest) zeigt, welche Version derzeit öffentlich verfügbar ist. Änderungen stehen im [Changelog](https://github.com/n0mad-ai/bastra-recall/blob/main/CHANGELOG.md), getestete Host-Grenzen in der [README-Support-Matrix](https://github.com/n0mad-ai/bastra-recall#unterstützte-oberflächen). Quellcode auf `main` kann unveröffentlichte Arbeit enthalten.

### Was die Veröffentlichung prüft

Maintainer starten den Probelauf auf dem geprüften Release-Commit vor der Wiki-Veröffentlichung. Der Probelauf braucht weder einen Draft noch die Wiki-Bestätigung. Der echte Workflow setzt die veröffentlichte deutsche und englische Wiki-Doku voraus. Die Maintainer-Checkliste beschreibt auch den Rückweg bei fehlgeschlagener Veröffentlichung.

Der Release wird als privater Draft an einen bestimmten Commit gebunden. Der Workflow verweigert einen Dispatch auf anderem Commit oder mit Paketversionen, die vom Tag abweichen. Assets werden vor dem npm-Paketset gebaut und geprüft; das Wrapper-Paket kommt zuletzt. Bereits veröffentlichte Versionen müssen dem erwarteten Artefakt entsprechen. Erst nach Prüfung des vollständigen Sets wird der GitHub-Draft veröffentlicht. Stabile Versionen und Prereleases behandeln den Latest-Release unterschiedlich.

Die Maintainer-Checkliste steht in [RELEASING.md](https://github.com/n0mad-ai/bastra-recall/blob/main/docs/RELEASING.md#deutsch).
