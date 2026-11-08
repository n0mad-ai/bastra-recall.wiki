# Proxy authentication / Anmeldung hinter Proxys

## English

This hardening is on `main`, not yet in a new release. Requests carrying `Forwarded`, `X-Forwarded-For` or `X-Forwarded-Host` require a valid Bearer token for `/api/v1/*`, `/hook/*`, `/ui` and `/ui/*`. Empty header values and values claiming localhost also count. The built-in assistant gateway preserves this evidence and the Authorization header.

Direct local clients without those headers keep their existing access. This is proxy detection, not proof of the caller's operating-system account. A proxy that removes every forwarding header and rewrites Host to localhost remains indistinguishable from a direct local caller. Preserve the public Host and verify an unauthenticated request from outside returns 401. Keep hooks and the UI private; the API token is not a username/password browser login.

`BASTRA_AUTH_LOOPBACK_SKIP=0` disables the API's local exception, but can require changes to local clients. Follow the [remote-access guide](https://github.com/n0mad-ai/bastra-recall/blob/main/docs/REMOTE-ACCESS.md) for tunnel setup and the external check. The separate username/password login is still a plan, not shipped behavior.

## Deutsch

Diese Härtung liegt auf `main`, noch nicht in einem neuen Release. Anfragen mit `Forwarded`, `X-Forwarded-For` oder `X-Forwarded-Host` brauchen für `/api/v1/*`, `/hook/*`, `/ui` und `/ui/*` ein gültiges Bearer-Token. Auch leere Headerwerte und localhost-Angaben zählen. Der eingebaute Assistenten-Gateway erhält diese Merkmale und den Authorization-Header.

Direkte lokale Clients ohne diese Header behalten ihren bisherigen Zugriff. Das erkennt Proxys, beweist aber nicht das Betriebssystem-Konto des Aufrufers. Entfernt ein Proxy alle Weiterleitungsheader und ersetzt Host durch localhost, bleibt er von einem direkten lokalen Aufrufer ununterscheidbar. Öffentlichen Host erhalten und von außen prüfen, dass eine Anfrage ohne Anmeldung 401 liefert. Hooks und UI bleiben privat; das API-Token ist keine Browser-Anmeldung mit Nutzername und Passwort.

`BASTRA_AUTH_LOOPBACK_SKIP=0` schaltet die lokale API-Ausnahme ab, kann aber Anpassungen lokaler Clients erfordern. Die [Fernzugriff-Anleitung](https://github.com/n0mad-ai/bastra-recall/blob/main/docs/REMOTE-ACCESS.md) beschreibt Tunnel und Außenprüfung. Die getrennte Anmeldung mit Nutzername und Passwort ist weiterhin ein Plan, keine ausgelieferte Funktion.
