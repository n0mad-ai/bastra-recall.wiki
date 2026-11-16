# Local account boundary / Lokale Kontogrenze

[English](#english) · [Deutsch](#deutsch)

## English

Since 1.2.0, on macOS, the [[web UI|Web UI]], the task board and the local task/app API are bound to the macOS account owning the vault directory (#1419). This account check exists only on macOS. The daemon reads the directory's OS UID and requires its own effective UID to match. For a local TCP connection, the macOS-provided `/usr/sbin/lsof` reads the peer process UID and socket endpoints. Recall accepts only the exact reverse connection in `ESTABLISHED` state. The accepted server socket's own UID is never evidence about the client. Missing, conflicting, unavailable or timed-out identity data stays closed with HTTP 403; headers and cookies cannot supply identity.

The check follows the actual live socket and is reused for its keep-alive requests. Closing or reconnecting the socket loses that proof. A lookup has a 250 ms deadline, a 128 KiB output cap and a maximum of eight concurrent lookups per process; excess work is rejected without a queue. No administrator change, native add-on or new system account is involved. If OS inspection is unavailable, the protected interface remains closed.

The assistant-address gateway (`http://<name>/`, such as `http://jarvis/`) checks the browser connection before forwarding. The daemon also checks its own immediate peer. Ordinary hooks and recall without task credentials do not run this lookup. Mapped task credentials activate the same boundary for private task cards attached to hook, REST and MCP replies, before reading/reconciling task data. Native stdio MCP and bridge processes check their own effective UID against the vault owner; an unknown or different owner cannot initialise private task access or background task work. Existing Host, loopback, token, forwarding-header, Origin/CSRF and board-session checks still apply. See [[Proxy Authentication]] and [[Proactive Tasks]].

### What this means in practice

- **macOS:** the web UI is on by default and answers only to programs of the vault owner's account. Once a connection is confirmed, the web UI also shows private memories, vault care notes of private memories and the details of linked private targets. Live updates show private memories only to confirmed callers.
- **Linux and other systems:** there is no account check. The web UI is off until you switch it on and never shows private memories there. Loopback does not prove which OS user is connecting, so on a computer with several user accounts keep the web UI off (`bastra config set ui.enabled false`). On Linux, Recall cannot yet check which local user account a request comes from. Run it there only on a computer with a single user.
- Every program running under your own account counts as you. This boundary does not protect you from software you run yourself.

### Measured cost

A local macOS/Node 24.16.0 fixture used an empty vault and a fast lexical `/hook/recall` query, with 20 sequential requests per series. It measured complete HTTP requests, including the account check where task credentials were present:

| Request series | Median | p90 | Maximum |
|---|---:|---:|---:|
| No task credential, new connection | 1.31 ms | 2.06 ms | 10.01 ms |
| Task credential, new connection | 34.28 ms | 35.16 ms | 39.86 ms |
| Task credential, keep-alive | 0.93 ms | 1.21 ms | 33.93 ms |

The first keep-alive request includes the lookup; later requests reuse the socket proof. These fixture costs fit inside the 500 ms fast-hook client budget. They do not guarantee production recall latency; model/search work has its own cost. An independent IPv4/IPv6 fixture measured the OS lookup itself at 29.04–40.31 ms. Other OSes retain their existing checks; this work adds an OS-account boundary only on macOS. No other real account was changed or used in the tests; rejection cases used injected fixture UIDs.

### Scope and sources

The proof identifies the immediate local OS peer, not a remote human behind an arbitrary proxy. A trusted owner process can relay traffic; the built-in assistant gateway checks its original browser peer. This is not password sign-in, remote identity, protection from the owner account or administrator isolation.

Apple's [getpeereid manual](https://developer.apple.com/library/archive/documentation/System/Conceptual/ManPages_iPhoneOS/man3/getpeereid.3.html) covers UNIX-domain sockets, so it is not used as a TCP credential claim. The shipped lsof backend obtains the OS process UID in [dproc.c](https://github.com/apple-oss-distributions/lsof/blob/main/lsof/dialects/darwin/libproc/dproc.c) and the socket endpoints with `PROC_PIDFDSOCKETINFO` in [dsock.c](https://github.com/apple-oss-distributions/lsof/blob/main/lsof/dialects/darwin/libproc/dsock.c). Apple's [XNU process-info implementation](https://github.com/apple-oss-distributions/xnu/blob/main/bsd/kern/proc_info.c) fills `pbi_uid` from the process credential separately from the real UID; the [lsof manual](https://github.com/apple-oss-distributions/lsof/blob/main/lsof/lsof.8) documents the machine-readable fields.

## Deutsch

Seit 1.2.0 sind unter macOS die [Weboberfläche](Web-UI#deutsch), das Aufgaben-Brett und die lokale Aufgaben-/App-Schnittstelle an das macOS-Konto gebunden, dem das Vault-Verzeichnis gehört (#1419). Diese Kontoprüfung gibt es nur unter macOS. Der Daemon liest die OS-UID des Verzeichnisses; seine eigene effektive UID muss übereinstimmen. Bei einer lokalen TCP-Verbindung liest das macOS-Bordmittel `/usr/sbin/lsof` die UID des Gegenprozesses und die Socket-Endpunkte. Recall akzeptiert ausschließlich die genaue Gegenrichtung der Verbindung im Zustand `ESTABLISHED`. Die eigene UID des angenommenen Server-Sockets ist niemals ein Beleg für das Konto des Clients. Fehlende, widersprüchliche, nicht verfügbare oder zu spät gelieferte Identitätsdaten bleiben mit HTTP 403 geschlossen; Header und Cookies können die Identität nicht liefern.

Die Prüfung ist an den tatsächlich lebenden Socket gebunden und gilt auch für dessen weitere Keep-alive-Anfragen. Schließen oder erneutes Verbinden verliert diesen Beleg. Ein Lookup hat eine Frist von 250 ms, höchstens 128 KiB Ausgabe und maximal acht parallele Lookups pro Prozess; darüber wird ohne Warteschlange abgelehnt. Es gibt weder Admin-Eingriff noch natives Zusatzmodul oder neues Systemkonto. Ist die OS-Prüfung nicht verfügbar, bleibt die geschützte Schnittstelle geschlossen.

Der Gateway für die Assistenten-Adresse (`http://<name>/`, etwa `http://jarvis/`) prüft die Browser-Verbindung vor dem Weiterleiten. Der Daemon prüft zusätzlich seine eigene unmittelbare Gegenseite. Gewöhnliche Hooks und Recall ohne Aufgaben-Zugangsdaten starten keinen Lookup. Gemappte Aufgaben-Zugangsdaten aktivieren dieselbe Grenze für private Aufgabenkarten in Hook-, REST- und MCP-Antworten, bevor Aufgabendaten gelesen oder abgeglichen werden. Native Stdio-MCP- und Bridge-Prozesse vergleichen ihre eigene effektive UID mit dem Vault-Eigentümer; ein unbekannter oder anderer Eigentümer erlaubt weder Initialisierung privater Aufgaben-Zugriffe noch Aufgaben-Hintergrundarbeit. Die bestehenden Host-, Loopback-, Token-, Weiterleitungsheader-, Origin-/CSRF- und Brett-Sitzungsprüfungen gelten weiter. Siehe [[Proxy Authentication]] und [[Proactive Tasks]].

### Was das praktisch bedeutet

- **macOS:** Die Weboberfläche ist standardmäßig an und antwortet nur Programmen des Kontos, dem der Vault gehört. Nach bestätigter Prüfung einer Verbindung zeigt sie auch private Memories, Vault-Pflege-Notizen privater Memories und die Details verlinkter privater Ziele. Live-Updates zeigen private Memories nur bestätigten Aufrufern.
- **Linux und andere Systeme:** Es gibt keine Kontoprüfung. Die Weboberfläche bleibt aus, bis du sie einschaltest, und zeigt dort nie private Memories. Loopback beweist nicht, welcher OS-Benutzer sich verbindet; auf einem Rechner mit mehreren Benutzerkonten die Weboberfläche deshalb ausgeschaltet lassen (`bastra config set ui.enabled false`). Unter Linux kann Recall noch nicht prüfen, von welchem lokalen Benutzerkonto eine Anfrage kommt. Betreibe es dort nur auf einem Rechner mit einem einzigen Benutzer.
- Jedes Programm, das unter deinem eigenen Konto läuft, gilt als du. Diese Grenze schützt nicht vor Software, die du selbst ausführst.

### Gemessene Kosten

Eine lokale macOS-/Node-24.16.0-Fixture verwendete einen leeren Vault und eine schnelle lexikalische `/hook/recall`-Anfrage, mit je 20 aufeinanderfolgenden Anfragen pro Reihe. Gemessen wurden vollständige HTTP-Anfragen einschließlich Kontoprüfung bei vorhandenen Aufgaben-Zugangsdaten:

| Anfragereihe | Median | p90 | Maximum |
|---|---:|---:|---:|
| Ohne Aufgaben-Zugangsdaten, neue Verbindung | 1,31 ms | 2,06 ms | 10,01 ms |
| Mit Aufgaben-Zugangsdaten, neue Verbindung | 34,28 ms | 35,16 ms | 39,86 ms |
| Mit Aufgaben-Zugangsdaten, Keep-alive | 0,93 ms | 1,21 ms | 33,93 ms |

Die erste Keep-alive-Anfrage enthält den Lookup; danach wird der Socket-Beleg wiederverwendet. Diese Fixture-Kosten passen in das 500-ms-Clientbudget der schnellen Hooks. Sie garantieren keine produktive Recall-Latenz; Modell und Suche verursachen eigene Kosten. Eine unabhängige IPv4-/IPv6-Fixture maß den OS-Lookup selbst mit 29,04–40,31 ms. Andere Betriebssysteme behalten ihre bisherigen Prüfungen; diese Arbeit ergänzt die OS-Kontogrenze ausschließlich auf macOS. Für die Tests wurde kein anderes echtes Konto geändert oder verwendet; Ablehnungsfälle nutzten injizierte Fixture-UIDs.

### Umfang und Quellen

Der Beleg identifiziert die unmittelbare lokale OS-Gegenseite, keinen entfernten Menschen hinter einem beliebigen Proxy. Ein vertrauenswürdiger Besitzerprozess kann Verkehr weiterreichen; der eingebaute Assistenten-Gateway prüft seinen ursprünglichen Browser-Peer. Dies ist weder Passwort-Anmeldung noch entfernte Identität, Schutz vor dem Besitzerkonto oder Abschottung gegenüber Administratoren.

Apples [getpeereid-Handbuch](https://developer.apple.com/library/archive/documentation/System/Conceptual/ManPages_iPhoneOS/man3/getpeereid.3.html) behandelt UNIX-Domain-Sockets; daraus wird deshalb kein TCP-Zugangsdatenbeleg abgeleitet. Das mitgelieferte lsof-Backend liest die OS-Prozess-UID in [dproc.c](https://github.com/apple-oss-distributions/lsof/blob/main/lsof/dialects/darwin/libproc/dproc.c) und die Socket-Endpunkte über `PROC_PIDFDSOCKETINFO` in [dsock.c](https://github.com/apple-oss-distributions/lsof/blob/main/lsof/dialects/darwin/libproc/dsock.c). Apples [XNU-Prozessinfo-Implementierung](https://github.com/apple-oss-distributions/xnu/blob/main/bsd/kern/proc_info.c) befüllt `pbi_uid` aus den Prozess-Zugangsdaten getrennt von der realen UID; das [lsof-Handbuch](https://github.com/apple-oss-distributions/lsof/blob/main/lsof/lsof.8) beschreibt die maschinenlesbaren Felder.
