# Proactive tasks / Proaktive Aufgaben

## English

Tasks in 1.1.1 are an **opt-in preview, off by default until v1.2.0** on new installations and upgrades. Set `BASTRA_TASKS=1` in the daemon and every client/hook/CLI process, then restart them. Service-managed daemons need the variable in their service environment too.

Without opt-in, task runtime, polling, source checking, delivery, automatic Agent access, `task_*` tools and the Tasks tab are disabled; task HTTP/UI session routes return 404 / `feature_disabled`. Existing task data and credentials are retained. Remove the variable or set `BASTRA_TASKS=0` and restart to disable again. Re-enabling restores due-work catch-up; disabling does not cancel tasks.

The existing prepare/execute approval policy remains in place. Only the registered reversible local UTF-8 adapter is supported; email, Slack, GitHub, cloud and provider actions are unsupported. Follow the complete [preview guide](https://github.com/n0mad-ai/bastra-recall/blob/main/docs/Proactive%20Tasks.md) for setup, controls and limits.

## Deutsch

Aufgaben in 1.1.1 sind eine **Opt-in-Vorschau, bis v1.2.0 standardmäßig aus**, bei Neuinstallationen und Upgrades. `BASTRA_TASKS=1` beim Daemon und jedem Client-/Hook-/CLI-Prozess setzen und diese neu starten. Bei Diensten muss die Variable zusätzlich in der Dienstumgebung stehen.

Ohne Opt-in sind Aufgaben-Laufzeit, Polling, Quellenprüfung, Zustellung, automatischer Agent-Zugang, `task_*`-Werkzeuge und Aufgaben-Tab aus; Aufgaben-HTTP-/UI-Sitzungsrouten antworten mit 404 / `feature_disabled`. Vorhandene Aufgabendaten und Zugänge bleiben erhalten. Zum Ausschalten die Variable entfernen oder `BASTRA_TASKS=0` setzen und neu starten. Erneutes Einschalten holt fällige Arbeit nach; Ausschalten storniert keine Aufgaben.

Die bestehende Prepare-/Execute-Freigabepolitik bleibt erhalten. Unterstützt ist nur der registrierte rückrollbare lokale UTF-8-Adapter; E-Mail, Slack, GitHub, Cloud und Anbieter-Aktionen sind nicht unterstützt. Einrichtung, Bedienung und Grenzen stehen vollständig in der [Vorschau-Anleitung](https://github.com/n0mad-ai/bastra-recall/blob/main/docs/Proaktive%20Aufgaben.md).
