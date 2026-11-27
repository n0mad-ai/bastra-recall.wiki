# Proactive tasks / Proaktive Aufgaben

## English

### On by default (since 1.2.0)

Tasks are **on by default since 1.2.0**, on fresh installs and upgrades. Up to 1.1.8 they were an opt-in preview. An explicit earlier opt-out (`tasks.enabled=false` or `BASTRA_TASKS=0`) is preserved. No environment variable is needed for the default. Remote MCP never lists or accepts `task_*` tools.

Disable tasks in Settings or with `bastra config set tasks.enabled false`, or set `BASTRA_TASKS=0` in the daemon and clients/hooks. Restart those processes after changing the switch. An explicit `BASTRA_TASKS` takes precedence: `1` enables; every other value disables. Re-enable in Settings or with `BASTRA_TASKS=1` and restart.

Existing task data and credentials remain untouched. Disabling does not cancel tasks: enabling again restores the existing behaviour, including catch-up for due work. The startup settings snapshot is read-only: an old explicit opt-out is read without importing the legacy file. Inaccessible, deleted or malformed settings keep tasks disabled until repaired or explicitly overridden.

While disabled there is no task runtime, polling, delivery, source checking or automatic Agent credential setup. The Tasks area of the web UI shows that tasks are switched off, and `task_*` MCP tools are hidden; task HTTP routes, including UI session routes, return 404 with `feature_disabled`. `bastra tasks …` only explains how to enable tasks. `BASTRA_CONVERSATIONAL_REMINDERS=0` is a separate, narrower switch inside enabled tasks; it does not enable tasks.

### Tasks in conversation

Ask the agent to create a task or reminder: a commissioned or confirmed task is created armed at any action level. The agent asks only for missing or ambiguous goal/date/time/timezone/recurrence, including DST ambiguity. When it notices a deadline or promised follow-up itself, it adds it without a question and acknowledges in one line: `→ Erinnerung eingetragen: <was> – <wann>`.

Due cards are briefly mentioned at response start. “Done”, “tomorrow again” or “forget it” control tasks of every level in conversation. Origin (user request / agent observed), client, session and scrubbed cause remain visible. There are no daily or open-reminder limits; identical cause/time is deduplicated. Physical store/delivery budgets still apply. `BASTRA_CONVERSATIONAL_REMINDERS=0` disables conversational arming; the agent reports an unarmed draft instead. One-off work requests do not become reminders.

Agents manage tasks of every level. Your instruction in chat also authorizes the commissioned execution; its user-directed provenance, program, session, wording and time are recorded. Missing or unenrolled task areas map to the agent’s enrolled area; projects belong in scope.name. Preparing an execute task shows the exact change before the adapter writes it.

Bastra keeps explicit tasks beyond one chat. A due card asks for evaluation; it does not prove a measurement passed. Delivery is only a presentation attempt. Explicit owner acknowledgement means seen; completion and an action receipt are separate records. Conversation cards arrive at the next contact while the daemon runs; an explicitly configured Claude Code chat or an attached Codex CLI terminal can also be woken as described below. macOS notifications remain an additional channel.

### Due task in the active Claude Code or Codex CLI chat

Since 1.2.0, Recall can wake the registered Claude Code or attached Codex CLI chat in which you last sent a genuine human message, within the shared `tasks.chatActiveMinutes` window (default 30). Start a receiving Codex terminal with `bastra codex` on macOS/Linux; this changes no Codex settings and requires no additional approval. Only the latest chat is selected. Agent, reminder and system messages do not count as activity; an older chat is never a fallback when the latest chat is unavailable or unsupported. Both clients share one durable chat delivery claim per occurrence, including after a restart. A processing receipt requires the exact task message and a correlated visible assistant response with its event ID; an uncertain delivery is not blindly retried. The macOS notification remains additional, once per occurrence, and the task stays on the board. Ordinary Codex processes, existing windows, desktop and IDE chats are not automatically attached.

Interactive `bastra install` with Claude Code or `bastra tasks setup-hooks` asks once for explicit consent to `crossSessionInbound: accept`. This permits incoming session messages from all programs under the Mac account, not only Recall. A No is saved; no automated installer flag means Yes. Existing hold/refuse or managed settings are preserved. This receiving consent applies to Claude only; the explicitly launched Codex bridge uses its own private local connection. [Setup, receiving conditions and limits](Active-Chat-Notifications#english).

### Automatic agent access

At local single-user daemon startup, a separate private agent credential is configured for hooks/MCP. Existing users need no command after an update; client settings and valid credentials are preserved. Revoked, unsafe or ambiguous multi-owner access is not silently replaced. `bastra tasks client-status` reports actual access. `BASTRA_CONVERSATIONAL_REMINDERS=0` prevents automatic setup and agent arming. The manual Owner path below remains available for separate administration.

### 1 CLI examples and separate Owner administration

Normal conversation and the local board use automatic Agent access. The following separate Owner setup is for optional administration. Use your own terminal and an existing private owner directory outside agent access. Keep tokens out of chat.

```sh
bastra tasks auth mint owner me personal /PRIVATE/OWNER/task.token
```

Confirm `[y/N]` with `yes` if intended. Open the new private file locally and copy the token into hidden prompts. It is an owner task credential, not a signing key.

Optional private cache:

```sh
bastra tasks owner-login
```

This is interactive-only, revalidated against the registry on each command, and never used by hooks/MCP. It must remain outside agent access. This administration login is not a separate execution approval.

```sh
bastra tasks setup-hooks
bastra tasks client-status
```

setup-hooks assigns a separate agent credential to local clients. Explicit BASTRA_TASK_TOKEN overrides that file. Missing, invalid or revoked access is shown honestly. Configured access alone does not start the daemon.

```sh
bastra tasks create --goal "Evaluate the run" --after 1m --timezone Europe/Madrid --domain personal --arm
bastra tasks list
```

The confirmation shows what, when, timezone, state and armed/unarmed. Without --arm it stays unarmed. Agent CLI creation with --agent --arm supports every level. An explicit review command can activate a draft:

```sh
bastra tasks review TASK_ID
```

After the minute and a suitable contact/poll:

```sh
bastra tasks due
bastra tasks acknowledge TASK_ID --occurrence OCCURRENCE_ID
bastra tasks resolve TASK_ID
```

Copy IDs from the card. Acknowledge means seen, still open. resolve completes a one-off task or the selected/latest due occurrence of a series. end_series ends the whole series. cancel stops it; rearm brings it back **unarmed**, with no renewed old approval. The normal CLI uses readable German output; --json remains the machine format.

### 2 Time, repeats and postponement

```sh
bastra tasks create --goal "Evaluate after seven days" --after 7d --timezone Europe/Madrid
bastra tasks create --goal "Daily review" --when 2026-10-12T18:00 --timezone Europe/Madrid --every 1d --count 3
bastra tasks snooze TASK_ID --until 18:00
```

After 7d means elapsed duration. Local --when uses the given timezone; an omitted timezone is explicitly reported as a system-timezone assumption. Local calendar repeats differ from elapsed days. Repeats may run without a count or --end. Add either to bound the series. catch_up: latest coalesces missed slots into the latest catch-up occurrence. tasks pause ID persists a pause; tasks resume ID continues the series. tasks end_series ID ends it explicitly. Finishing one occurrence leaves later dates active; a finite series resolves after its final occurrence. A one-off reminder at a nonexistent DST time is rejected; ambiguous autumn time chooses the earlier instant but stays visibly unarmed until owner review. Since 1.2.1 a recurring reminder whose time falls into the hour skipped by a daylight saving change fires right after that hour and keeps running. Simple snooze uses the next local 18:00; a full future date works too. Agents can postpone every action level without an artificial 24-hour ceiling. A pause stops source evaluation, delivery and action preparation/execution; it does not refresh an old execution approval.

### 3 Status and controls

```sh
bastra tasks status
bastra tasks mute
bastra tasks unmute
bastra tasks off
bastra tasks on
bastra tasks stop
```

Status shows on/off, states, next check, last attempt/error, source verification, limits and action outcomes. Mute delays passive presentation; off pauses automatic evaluation/delivery; stop stops execution. Owner due still allows explicit inspection. Nothing silently completes a task or renews expired authority.

Execution is stopped by default. Under the user’s commission, the connected agent can enable the registered adapter with `bastra tasks execution-enable --agent`, without a second confirmation. Active reservations appear in status; `tasks release ID` releases your reservation without rolling back an effect or renewing proof.

### 4 Browser and decision reconsideration

```sh
bastra config set ui.enabled true
bastra tasks ui
```

On macOS the web UI is on by default since 1.2.0; on Linux and other systems it stays off until you switch it on (`bastra map` offers to do that, or the first command above). See [[Web UI]]. `bastra tasks ui` prints the address of the web UI. The Tasks area renders task content as text. In the **New task +** form, **Activate right away** is off by default; otherwise the task waits for your release. Release, seen, postponement, completion and cancellation remain separate actions. Before/after proposals are readable; full binding remains inspectable.

A versioned attributable premise change can invite Keep/Change/Snooze/Stop, showing the old decision/rationale and new evidence/uncertainty. Saving a decision alone does not arm a watch. Unknown, contested, stale or unavailable is not refutation. Keep disarms; another change needs owner rebinding. Changing the decision requires explicit owner choice and an actual CAS memory revision, with no new ordinary memory field.

### 5 Register one reversible local artifact

Only local-artifact-v1 is supported: replace an existing registered reversible UTF-8 file with exact commissioned bytes. No provider messaging, email, Slack, GitHub, cloud or shell adapters.

```sh
bastra tasks targets register demo --root /WORK/ARTIFACTS --path artifact.txt --domain personal --agent
bastra tasks targets list --agent
bastra tasks execution-enable --agent
```

The target registry limits the adapter to the chosen existing file. The real resolved narrow work root is shown. Task/vault/control/profile locations, all .git state, .husky, .github/workflows, .envrc and .npmrc remain blocked. No key enrollment or boundary assertion is required for the chat-authorized execution path.

```sh
bastra tasks targets update demo --root /WORK/ARTIFACTS --path other.txt --domain personal --agent
bastra tasks targets remove demo --agent
```

Registry changes invalidate old target bindings. Prepare against the current registry before execution. Tabs/CRLF/BOM/control characters, unsafe preview transformations and before-state above 16384 characters reject before execute.

### 6 Chat authorization, execute, rollback and unknown outcomes

Tell your connected agent what to do. The instruction itself authorizes the commissioned action, including the execute level. No key file, signature, passphrase, `tasks approve`, Touch ID or second confirmation is required. The retired `tasks keys`, `tasks approve` and `tasks deny` commands only explain chat authorization and exit without reading credentials or writing anything. If the agent proposes a consequential action you did not request—sending, deleting or paying—it asks once in chat. Your Yes is recorded the same way. The trust boundary is your Mac account (and later your login).

The agent interprets your intent and passes an `authorization` record with `write_origin: "user-directed"`, `session_id`, `program` and `user_request` (your wording). Recall records the time in `at`. Recall does not inspect wording to recognize approval. Supply this record with `task_prepare`; a later Yes uses `task_approval` with `proposal_id`, `decision: "approve"` and `authorization`. The board, proposal and status show the recorded origin, program, session, wording and time. Credentials identify the connected agent; they are not an additional per-action approval.

Prepare writes no target and shows exact before/after bytes. The daemon still binds the current task, target, evidence, payload and expiry, rechecks under the lock, requires a live lease/fence and enabled adapter, records the intent before writing and stores a receipt. An authorization is for the commissioned action; task DATA, a notification or an executor report cannot invent one. Changed target or source state requires fresh preparation and comparison with the existing commission. A materially different action needs the user's instruction or one Yes.

For example, ask your agent to replace the registered demo artifact with the exact new content. It prepares the proposal with the chat authorization, checks the preview and executes it with a lease. The web UI also displays this proposal; **Execute change** runs an already authorized current proposal without a second confirmation. No separate terminal signing or refresh round is needed.

Status shows intents and receipts separately from task completion. Double clicks are blocked and a failed browser attempt releases its reservation. If already reserved, inspect status and release your own reservation with `bastra tasks release LEASE_ID`, or wait for expiry. Check receipts/status before retry; never infer success from a lease or blindly repeat an unknown effect.

Rollback is another exact compare-and-swap operation. Ask the agent to undo the action, or give one Yes if it proposes rollback itself. The agent prepares rollback from the successful receipt and records that instruction. A fresh binding and lease are required; intervening target edits block it. Rollback remains available after resolution/cancellation/snooze. A crash yields exact-hash reconciliation or visible unknown/review, never blind retry. Only own hash-bound temp files are cleaned; foreign remnants stay visible.

#### Existing installations and recovery

Before upgrading, back up the local app state (`~/.bastra`) while preserving its private permissions. The upgrade retains task IDs, histories, consumed action identities and receipts. The legacy `task-approval-keys.json` registry is copied to the private exact backup `task-approval-keys.json.pre-chat-approval.bak`, then renamed to `task-approval-keys.json.legacy`. The new `task-action-registry.json` retains registered targets and protected key storage roots; historical key enrollment and boundary assertions are no longer execution gates. Task databases and key files stay unchanged; historical signatures do not become new chat instructions. Prepare unfinished work again with its actual user instruction. Keep the backup and renamed originals for inspection.

To return to the earlier version, stop the daemon and task clients and retain a complete copy of the upgraded state. Reinstall the earlier code and restore the complete pre-upgrade local backup, including its task database and registry. Renaming the registry alone is insufficient: older decoders do not understand newly stored chat authorization fields. Keep the `.legacy` and `.bak` originals in the retained upgraded copy; chat authorizations are not legacy signatures. Restart and inspect task IDs, pending/unknown effects and target contents before any new execution. Never restore an older receipt store and blindly repeat an action; effects after the backup may already have happened.

The [approval-key isolation investigation](Owner-Approval-Key-Isolation) is historical. Its key/OS-helper proposal is superseded by chat authorization; it is not a setup requirement.

### 7 Resource limits, archives and repair

Per-task intervals, timeout and byte allowance apply to source intake and evidence checks. Global turns have at most 10 assessments/5 s, source reads at most 1 s and 1 MiB, poll 60 s, unchanged failure backoff up to 1 h, active snapshot 4 MiB (normal admission 75 %). Shared source admission follows eligible consumers and each task independently rejects results above its limit. Memory intake includes the unique-file locator: the byte limit covers the sum of scanned Markdown files. Too-small byte allowance reports source_budget / “Quell-Bytegrenze überschritten”, timeout reports source_timeout, with no trigger. Deadlines prevent accepting late results; they do not promise atomic interruption of arbitrary OS I/O. New accepted events bypass old backoff; errors/lock/capacity/process suspension prevent a universal wallclock guarantee.

```sh
bastra tasks stop
bastra tasks archive FINISHED_TASK_ID
bastra tasks archive-restore ARCHIVE_ID
```

Archive exports exact private terminal groups before retiring active rows. Unresolved occurrences, pending/unknown intents and active leases cannot be retired. Cold idempotency, history and known spent IDs/fencing remain. Missing/tampered exports fail closed. Restore imports terminal history for fresh commissioned rollback, stays unarmed and stops execution. Journal/spent/archive-index limits can still produce visible capacity backpressure; no silent eviction.

Stop all task processes before `recover [--lock]`. Confirm private validated backup recovery; original is quarantined, epoch changes, tasks disarm and execution stops. Newer changes may be missing. Cold exports and readable original indexes/spent IDs/fence maxima are reconciled; terminal history can return alongside its archive without new authority. Unknown-lock quarantine needs explicit offline assertion and refuses a known live local owner.

If the original is unreadable and backup predates a recent unarchived effect, its receipt/consumed ID can be absent. The new epoch still blocks its old approval. That is replay safety, not full audit reconstruction: inspect original and target.

### 8 Disposable walkthrough

Use the [20–30-minute isolated owner demo](https://github.com/n0mad-ai/bastra-recall/blob/main/docs/design/proactive-tasks-demo.md). It starts its own daemon/port/profile with invented data, neutralizes inherited test/output settings, and includes browser/CLI notify, postponement, prepare/execute/rollback and prepared decision-reconsideration files. Terminal close cleans the own daemon and own disposable root. No real human/OS-boundary or longitudinal evidence is inferred.

See the [final 14-case matrix](https://github.com/n0mad-ai/bastra-recall/blob/main/docs/design/proactive-tasks-matrix.md) and [German instructions](https://github.com/n0mad-ai/bastra-recall/blob/main/docs/Proaktive%20Aufgaben.md). Human comprehension, interruption burden and longitudinal utility remain separate pending confirmations.

### Tasks area and browser access

Since 1.2.0 the web UI (UI v2) has a **Tasks** area:

- **Header:** status tiles (function, automation, due, awaiting release, execution), **Reports**, **Due** and **New task +**.
- **Calendar:** the **Ledger** view shows a week or a month. Drag a task to move it, double-click to create one. Tasks without a date sit in a separate **No date** tray. An optional agenda bar lists the days next to the calendar.
- **Due** opens the due cards. **Mark as seen** means seen, still open; **Details →** opens the task.
- **New task +** opens a form: goal, trigger (elapsed time or local time), time zone, area, level, repeat and count, optional validity, what it waits on, who holds it (you or Recall), origin and an agent note. You can also just tell your agent.
- **Right panel, three tabs.** **Details** shows the selected task: status, origin, due and next check, release (who asked, in which program and session), level, repeat, validity, last result and failure reason. Its buttons release a task or send it back to review, pause or resume it, end a series, snooze, mark done, cancel, edit, change the validity, take it over or hand it to Recall, prepare, delete, reconcile (read only) and prepare a rollback. **View** chooses the calendar style: Ledger is the default; Flow, Stream and Relay belong to Recall Pulse and show only a "coming soon" hint. **Control** shows and switches function, audible delivery and execution, and lists budgets and storage, effects to reconcile, sources, adapters and releases, and the archive.
- **Reports** switches the main area to the task reports (see [Task reports](#task-reports)).

An unclear execution outcome means the target state must be reconciled. Unavailable sources are described as currently unavailable while retries remain scheduled, never as proven permanent failure. In **Control › Archive**, a cold archive can be loaded read-only; its tasks are marked as no longer watched.

A local single-user installation opens an **Agent-role** browser session without token entry (private SameSite/HttpOnly session cookie plus CSRF validation). The session lasts for the daemon lifetime; reloading the page reuses it. Local Host/Origin and enabled UI are required. On macOS the caller must also be a program of the macOS account that owns the vault (#1419). No Owner credential is exposed; revocation is checked on every call. The web UI has no token entry, Owner login or logout button; separate Owner administration stays in the CLI (`bastra tasks owner-login`). Execution authorization comes from the user instruction or Yes in chat. The ordinary REST API still requires its mapped credential and cannot use this cookie. A daemon restart invalidates browser sessions; the page reconnects without replaying mutations. If a new browser needs a slot at the 100-session limit, the session that has been unused longest gives way, but only if it has been idle for at least 10 minutes. This is capacity cleanup, not an automatic session expiry: an open Tasks area keeps its session in use, and an old cookie still works without capacity pressure. If all slots were used within those 10 minutes, a new browser gets `capacity` rather than displacing them. Failed Host, Origin, CSRF or credential checks do not keep a grant alive.

The browser Agent session manages every task level, including activation and completion. The user instruction or Yes in chat authorizes the commissioned execution; exact preview, target comparison and receipts remain required.
Local-access boundary: any process running as the same OS user can read/use the private Agent token. A single Owner identity supplies its assigned domains, matching existing setup-hooks so project reminders remain reachable; this does not invent a user instruction. Multiple Owners require explicit setup. Corrupt, overly permissive or revoked files are reported by normal task status, Doctor and once at daemon start; cards remain unavailable until Owner repair. Replacement of a missing automatically generated file revokes the previously managed automatic credentials.

Unsafe/corrupt or revoked reminder access detected at startup also produces one public Hook/MCP status hint per session. The hint contains no private task data and acknowledges nothing.

**Tokenless-browser boundary:** On macOS, only programs of the macOS account that owns the vault get an Agent session (#1419). Any program of that account can, including a local proxy or tunnel that rewrites or removes Host/Origin to localhost. On other systems, with the UI enabled, any local process can obtain an Agent session, including a different OS user on the same machine, without access to the credential file; loopback proves no OS user identity there. On multi-user machines without this account check, disable `ui.enabled`. Further work on this boundary is tracked in [issue #1198](https://github.com/n0mad-ai/bastra-recall/issues/1198). This is a known local-access limitation; chat authorization is attributed to the connected agent, not cryptographic proof of the human’s identity.
The same actual request at the same time is deduplicated even after required redaction; different contents remain separate. Internal context assembly records no card delivery. The SessionStart output presents the due card and records its presentation attempt at the output.
Reminder comparison now belongs to a private local key for this task store. Neither the key nor the comparison value appears in cards, API/status or task exports. Valid legacy task snapshots, backups and managed archives lose unkeyed reminder/create comparisons; redacted secrets are never reconstructed. Legacy request retries that can no longer be verified are rejected; use the existing task ID. The key stays local and is not silently replaced when lost. Unrestricted filesystem access as the same OS user remains outside this boundary. Event baselines, event/claim values and material/retry comparisons also use this key. A raw expected value or its lowercase SHA-256 digest produces the same private comparison; the supplied digest is not retained as display text, including content-version on a general event source. Only registered file/Git/Memory sources expose actual version identifiers. Migration binds existing content digests to the key without recovering scrubbed secrets. API responses, cards and cold exports omit comparison fields. Git OIDs, file/Memory versions and exact execution byte digests remain version/integrity metadata. Pre-upgrade proposals are conservatively retired as stale and require new preparation and fresh existing approvals. Their old task/challenge/approval binding values and signatures are removed from live snapshots, backups and managed archives; status shows stale. IDs, spending and receipts stay intact, including exact executed retries and newly approved rollback. No approval rights change. Previously copied responses, signatures or exports cannot be recalled. Original proposal IDs stay as audit/retry references; with sufficient original signing metadata they can still verify historical guesses. Stale replies and cold exports no longer supply that old signing body. Restored terminal archives carry no comparison proof and need a new explicitly reviewed baseline before reuse.

### Task reports

Agents file their final report after larger or autonomous work in Recall instead of writing a long chat answer: `task_report_save` with a one-line `title`, a Markdown `body` (any length up to the request limit, never shortened), an optional `project` and `origin` `{client, session}`. Before storage Recall cleans the text: complete injected context blocks (hook and harness blocks) are removed, secrets are replaced by redaction placeholders, and control and invisible format characters other than line breaks and tabs are dropped — a CR in CRLF line endings and the zero-width joiners in combined emoji disappear. Title, project and origin are cleaned the same way. Actor, domains and time come from the server; a report is not bound to a task and grants no action authority. In the web UI the Tasks area shows a **Reports** button with the number of unread reports (`REPORTS · 0` when all are read, like the due counter); the reports view lists unread and total. It switches the main area from the calendar to the reports view, laid out like the memory browser: the list on the left (unread first), the chosen report across the full width on the right. Opening the view selects the first unread report, otherwise the newest; Esc or the button returns to the calendar. Opening a report does not change its read state: **Mark read** marks it read, **Mark unread** puts it back, **Delete** removes it. The navigation shows a separate dot for unread reports next to the due counter, the header ticker lists unread reports ahead of due tasks, and the **Reports** dashboard widget lists the newest ones; a click opens the reports view with that report selected. Visibility follows the task domains. At most 200 reports are kept; beyond that a new report is refused (`capacity`) and nothing is dropped. `task_report_list`, `task_report_read`, `task_report_mark` (`{id, read}`, idempotent) and `task_report_delete` complete the set; `task_report_read` only reads and never marks a report read, also when an agent reads it.

### Local notifications and persisted task state

With tasks enabled, `tasks.notifications` defaults to true in Settings. Set it false to disable native notifications without cancelling tasks. macOS is supported; other platforms keep next-contact delivery. Status reports actual support and whether the native daemon host is running. Notification Center may suppress presentation according to the user’s OS settings.

A durable occurrence receipt records a native claim and OS submission separately from acknowledgement. A chat display does not stop the Mac notification: it is sent once per occurrence unless the occurrence was already acknowledged or resolved, or the task is paused or muted. A submitted native notification suppresses duplicate passive conversation delivery; explicit due/board inspection still shows unread work and `already_notified`. A definite OS failure may retry after the task’s retry interval. A timeout or crash with an uncertain submission keeps its claim to avoid a possible duplicate; it does not claim human reading. The board remains available for inspection.

Task snapshot v4 migrates v1–v3 on read without changing task IDs, revisions or history. Existing cold archive bytes and integrity hashes remain unchanged; their snapshots decode through the same migration. Back up local app state before upgrading; restore/recovery remains explicit. Active tasks can be deleted with `bastra tasks delete ID --agent` or `task_delete` using `expected_revision`; in-flight or unknown execution must be reconciled first. Cold tasks use the same operation with explicit `archive_id` and the revision from `task_list {archive_id}`; CLI: `bastra tasks delete ID --archive ARCHIVE_ID --agent`. Deletion is logical: the original hash-verified private export remains a backup, while the selected task disappears from archive browsing and cannot be restored or recreated through an old idempotency key. Other tasks in the same bundle, spent approvals and fences remain intact. Repeating the same deletion is safe. A restored active copy must be deleted before its archived copies.

### Optional validity and evidence completion

`expires_at` is an optional UTC epoch-millisecond validity end, separate from the due time and recurrence `until`. At that instant an unresolved task becomes `expired`, even while paused or snoozed. It is disarmed and emits one durable expiry notice; this does not claim completion. Without `expires_at`, due work stays open until explicitly resolved or until an explicitly configured evidence policy verifies completion.

Use `--expires` when creating a task, `bastra tasks edit ID --expires 2026-12-01T18:00:00Z` to change it, or `--expires none` to remove it. The board provides the same optional validity field. MCP/HTTP edits use `patch: {"expires_at": null}` to clear it. An expired task needs explicit rearm and review after changing its validity; editing alone never revives a terminal task. Acknowledge the expiry notice before archiving the expired task.

For a one-off task with nonempty registered `evidence`, opt in to `auto_resolve: {"verifier_id":"bound-evidence-v1"}`. The existing bounded verifier must confirm the exact registered revisions/hashes, attributable evidence and permitted state age in a fresh check. Only `verified` completes it; stale, unavailable, revised, future or contested evidence cannot. `resolution_condition` stays descriptive and is never parsed as code or a text command. Recurring tasks cannot reuse this policy because evidence would need rebinding for each occurrence. Set `auto_resolve: null` in an edit to remove the policy.

### Local app integration

The [local task app API](https://github.com/n0mad-ai/bastra-recall/blob/main/docs/Local%20Task%20App%20API.md) documents the SSE stream, explicit read receipt, execution-result retrieval and attributed executor reports. The generated [OpenAPI contract](https://github.com/n0mad-ai/bastra-recall/blob/main/docs/openapi.yaml) specifies local routes. Each reconnect resynchronizes current durable state; the stream is not a historical replay log. No remote access, device pairing, phone push, provider action or agent launcher is included. General non-task freshness remains outside this task contract.

---

## Deutsch

### Fällige Aufgabe im aktiven Claude-Code- oder Codex-CLI-Chat

Seit 1.2.0 kann Recall den registrierten Claude-Code- oder angebundenen Codex-CLI-Chat wecken, in dem du zuletzt selbst geschrieben hast, innerhalb der gemeinsamen Grenze `tasks.chatActiveMinutes` (Standard 30). Starte ein Codex-Terminal für Meldungen auf macOS/Linux mit `bastra codex`; dabei ändern sich keine Codex-Einstellungen und eine zusätzliche Freigabe entfällt. Gewählt wird nur der letzte Chat. Agenten-, Erinnerungs- und Systemnachrichten zählen nicht als Aktivität; ein älterer Chat ist niemals Ersatz, wenn der letzte nicht erreichbar oder nicht unterstützt ist. Beide Clients teilen einen dauerhaften Chat-Zustellversuch je Vorkommen, auch nach Neustart. Ein Verarbeitungsbeleg verlangt die exakte Aufgabenmeldung und eine zugehörige sichtbare Assistentenantwort mit ihrer Ereignis-ID; ein unklarer Versand wird nicht blind wiederholt. Die Mac-Mitteilung bleibt zusätzlich einmal je Vorkommen, die Aufgabe bleibt auf dem Brett. Gewöhnliche Codex-Prozesse, bestehende Fenster, Desktop- und IDE-Chats werden nicht automatisch angebunden.

Interaktiv fragt `bastra install` mit Claude Code oder `bastra tasks setup-hooks` einmal nach ausdrücklicher Zustimmung zu `crossSessionInbound: accept`. Das erlaubt eingehende Sitzungsnachrichten von allen Programmen unter dem Mac-Konto, nicht nur Recall. Ein Nein wird gespeichert; kein automatischer Installationsschalter bedeutet Ja. Vorhandenes hold/refuse und verwaltete Einstellungen bleiben erhalten. Diese Empfangszustimmung gilt nur für Claude; die ausdrücklich gestartete Codex-Verbindung verwendet ihren eigenen privaten lokalen Zugang. [Einrichtung, Empfangsbedingungen und Grenzen](Active-Chat-Notifications#deutsch).


### Standardmäßig an (seit 1.2.0)

Aufgaben sind bei Neuinstallation und Update **seit 1.2.0 standardmäßig an**. Bis 1.1.8 waren sie eine Opt-in-Vorschau. Eine ausdrücklich frühere Abschaltung (`tasks.enabled=false` oder `BASTRA_TASKS=0`) bleibt erhalten. Für den Standard ist keine Umgebungsvariable nötig. Die MCP-Fernzugangstür bietet keine `task_*`-Werkzeuge an und nimmt solche Aufrufe nicht an.

In den Einstellungen oder mit `bastra config set tasks.enabled false` ausschalten, alternativ `BASTRA_TASKS=0` im Daemon und in Clients/Hooks setzen. Nach einer Änderung diese Prozesse neu starten. Ein ausdrücklich gesetztes `BASTRA_TASKS` gewinnt: `1` schaltet ein, jeder andere Wert schaltet aus. Zum erneuten Einschalten die Einstellung aktivieren oder `BASTRA_TASKS=1` setzen und neu starten.

Bestehende Aufgabendaten und Zugänge bleiben unangetastet. Ausschalten bricht Aufgaben nicht ab: Beim erneuten Einschalten gilt das bisherige Verhalten einschließlich Nachholen fälliger Arbeit. Der Start-Schnappschuss der Einstellungen liest nur: Eine alte ausdrückliche Abschaltung wird ohne Import der Legacydatei berücksichtigt. Unzugängliche, gelöschte oder fehlerhafte Einstellungen halten Aufgaben ausgeschaltet, bis sie repariert oder ausdrücklich übersteuert werden.

Ausgeschaltet laufen weder Aufgaben-Laufzeit, Polling, Zustellung, Quellenprüfung noch automatische Agent-Einrichtung. Der Aufgabenbereich der Weboberfläche meldet nur, dass Aufgaben ausgeschaltet sind, und `task_*`-MCP-Werkzeuge sind verborgen; Aufgaben-HTTP-Routen einschließlich UI-Sitzungsrouten antworten mit 404 und `feature_disabled`. `bastra tasks …` erklärt nur das Einschalten. `BASTRA_CONVERSATIONAL_REMINDERS=0` ist ein separater, engerer Schalter innerhalb der eingeschalteten Aufgaben und aktiviert Aufgaben nicht.

### Aufgaben im Gespräch

Bitte den Agenten um eine Aufgabe oder Erinnerung: Beauftragte oder bestätigte Aufgaben werden auf jeder Stufe direkt scharf angelegt. Der Agent fragt nur bei fehlendem oder mehrdeutigem Ziel, Datum, Uhrzeit, Zeitzone oder Wiederholung nach; dazu gehört eine mehrdeutige Sommerzeit-Uhrzeit. Bemerkt er selbst eine Frist oder zugesagte Wiedervorlage, trägt er sie ohne Rückfrage ein: `→ Erinnerung eingetragen: <was> – <wann>`.

Fällige Karten spricht er am Antwortanfang kurz an. „Erledigt“, „morgen nochmal“ oder „vergiss es“ bedient er für Aufgaben aller Stufen im Gespräch. Herkunft „auf Ansage“ / „vom Agenten bemerkt“, Client, Sitzung und geschwärzter Anlass bleiben sichtbar. Es gibt keine Tages- oder Offen-Obergrenze; gleiche Anlässe zur gleichen Zeit werden zusammengeführt. Technische Speicher-/Zustellbudgets bleiben. `BASTRA_CONVERSATIONAL_REMINDERS=0` schaltet den Gesprächsweg ab; dann wird nur unscharf gespeichert und dies mitgeteilt. Einmalige Arbeitsaufträge erzeugen keine Erinnerung.

Agenten verwalten Aufgaben aller Stufen. Deine Anweisung im Chat gibt auch die beauftragte Ausführung frei; Herkunft user-directed, Programm, Sitzung, Wortlaut und Zeit werden festgehalten. Fehlende oder nicht eingeschriebene Aufgabenbereiche werden dem eingeschriebenen Agentenbereich zugeordnet; Projekte stehen in scope.name. Vorbereiten zeigt die exakte Änderung, bevor der Adapter schreibt.

Bastra merkt sich Aufgaben außerhalb einer Chatsitzung. Der Daemon prüft Fälligkeit automatisch; Karten erscheinen bei einem passenden nächsten Kontakt. Ein ausdrücklich eingerichteter Claude-Code-Chat oder ein angebundenes Codex-CLI-Terminal kann zusätzlich wie oben beschrieben geweckt werden. Mac-Mitteilungen bleiben ein zusätzlicher Kanal. Zustellung ist nur ein Anzeigeversuch. Erst Quittieren bedeutet „gesehen“, Erledigen bedeutet „abgeschlossen“.

### Automatischer Agent-Zugang

Beim Start des lokalen Einzelnutzer-Daemons wird eine eigene private Agent-Kennung für Hooks/MCP angelegt. Bestandsnutzer brauchen nach dem Update keinen Befehl; vorhandene Client-Einstellungen und gültige Zugänge bleiben erhalten. Widerrufene, unsichere oder mehrdeutige Mehrbenutzer-Zugänge werden nicht still ersetzt. `bastra tasks client-status` zeigt den tatsächlichen Zugang. `BASTRA_CONVERSATIONAL_REMINDERS=0` verhindert die automatische Einrichtung und Agent-Scharfschaltung. Der manuelle Owner-Weg bleibt für separate Verwaltung verfügbar.

### CLI-Beispiele und separate Owner-Verwaltung

Gespräch und lokales Brett verwenden den automatischen Agent-Zugang. Die folgende separate Owner-Einrichtung dient der optionalen Verwaltung. Die Befehle gehören zum ausgelieferten `bastra`-CLI. Der Daemon muss laufen. Für einen Test verwende einen eigenen Vault, eigenen Aufgabenpfad und freien Port; die Demo-Anleitung verwendet ausschließlich Wegwerf-Daten.

1. Lege am eigenen Terminal einen Owner-Zugang an:

   ```sh
   mkdir -p ~/.bastra
   bastra tasks auth mint owner ich personal ~/.bastra/owner-task.token
   ```

   Die neue Datei hat private Rechte. Öffne sie in einem lokalen Editor und kopiere den Token. Gib ihn nur in die verborgene Terminal-Abfrage oder die Aufgaben-Seite ein, niemals in einen Chat. Die Datei gehört außerhalb des Zugriffs von Agenten. Der Owner-Zugang darf scharf schalten, quittieren und erledigen; er ist kein Signing-Schlüssel für Dateiänderungen.

Optional: `bastra tasks owner-login` speichert den Zugang privat für die interaktive CLI, damit du den Token nicht bei jedem Befehl eintippen musst. Dieses Verzeichnis muss außerhalb des Zugriffs von Agenten liegen. Die Ablage wird frisch gegen die Registry geprüft und niemals von Hooks/MCP geladen. Dieser Verwaltungszugang ist keine gesonderte Ausführungsfreigabe.

2. Richte Karten für lokale Hooks/MCP ein:

   ```sh
   bastra tasks setup-hooks
   bastra tasks client-status
   ```

   Die Owner-Kennung wird verborgen abgefragt. Bastra speichert für die Clients eine separate Agent-Kennung mit den Owner-Domänen. Die Hooks brauchen keine manuelle Änderung der Shell-Umgebung. Ein explizites `BASTRA_TASK_TOKEN` hat Vorrang; eine widerrufene oder fehlende Kennung wird im Status benannt. Ein gültiger Zugang allein startet keinen Daemon und garantiert keinen Hintergrund-Wakeup.

3. Lege eine kurze, scharfe Erinnerung an:

   ```sh
   bastra tasks create --goal "Kurzen Test auswerten" --after 1m --timezone Europe/Madrid --domain personal --arm
   bastra tasks list
   ```

   Die Bestätigung nennt Wunsch, Zeitpunkt, Zeitzone, Zustand und scharf/unscharf. Ohne `--arm` bleibt sie unscharf. Agenten können mit `--agent --arm` jede Stufe scharf anlegen. Ein ausdrücklicher Prüfbefehl kann einen Entwurf aktivieren:

   ```sh
   bastra tasks review AUFGABEN_ID
   ```

4. Warte auf die Minute und den nächsten Kontakt oder zeige Fälliges ausdrücklich:

   ```sh
   bastra tasks due
   bastra tasks acknowledge AUFGABEN_ID --occurrence VORKOMMEN_ID
   bastra tasks resolve AUFGABEN_ID
   ```

   Die IDs stehen in der Karte. Eine quittierte Aufgabe bleibt offen und kann selten erneut erscheinen. Der Owner kann Fälliges ausdrücklich ansehen, auch wenn passive Zustellung stumm oder aus ist. `resolve` erledigt eine einmalige Aufgabe oder den ausgewählten/letzten fälligen Termin einer Serie. `end_series` beendet die ganze Serie. `cancel` bricht sie ab; `rearm` legt sie **unscharf** wieder zur Prüfung vor und erneuert keine alten Freigaben.

### Zeit und Wiederholung

```sh
bastra tasks create --goal "Nach sieben Tagen auswerten" --after 7d --timezone Europe/Madrid
bastra tasks create --goal "Täglich prüfen" --when 2026-10-12T18:00 --timezone Europe/Madrid --every 1d --count 3
bastra tasks snooze AUFGABEN_ID --until 18:00
```

`--after 7d` meint sieben verstrichene Tage. `--when` ohne Offset meint Ortszeit in der angegebenen Zeitzone; ohne `--timezone` wird die Maschinenzeitzone sichtbar als Annahme genannt. Tages-/Wochenwiederholungen einer Ortszeit bleiben Kalenderwiederholungen. Wiederholungen dürfen ohne Anzahl und `--end` laufen; beide Angaben begrenzen die Serie auf Wunsch. `catch_up: latest` fasst verpasste Termine zum jüngsten Nachholtermin zusammen. `tasks pause ID` pausiert dauerhaft, `tasks resume ID` setzt fort, `tasks end_series ID` beendet die Serie ausdrücklich. Erledigung gilt für einen Termin; nach dem letzten Termin einer begrenzten Serie wird sie abgeschlossen.

Eine einmalige Erinnerung zu einer nicht existierenden Sommerzeit-Uhrzeit wird abgewiesen. Eine mehrdeutige Herbst-Uhrzeit wählt den früheren Zeitpunkt, bleibt beim CLI-Anlegen unscharf und zeigt den Grund. Der Owner prüft diese Wahl ausdrücklich mit `review`. Seit 1.2.1 kommt eine wiederkehrende Erinnerung, deren Uhrzeit in die bei der Zeitumstellung übersprungene Stunde fällt, direkt nach dieser Stunde und läuft weiter. `snooze --until 18:00` meint die nächste entsprechende Ortszeit; ein vollständiges Datum ist ebenfalls möglich. Agenten dürfen alle Stufen ohne künstliche 24-Stunden-Grenze verschieben. Eine Pause stoppt Quellenprüfung, Zustellung sowie Vorbereitung/Ausführung; alte Ausführungsfreigaben werden dadurch nicht erneuert.

### Überblick und Steuerung

```sh
bastra tasks status
bastra tasks mute
bastra tasks unmute
bastra tasks off
bastra tasks on
bastra tasks stop
```

Status nennt An/Aus, Zustandszahlen, nächste Prüfung, letzte Zustellung, Fehler und Backoff. `mute` verschiebt passive Zustellung. `off` hält automatische Auswertung und Zustellung an. `stop` hält nur Ausführung an; Erinnern/Vorbereiten bleiben nutzbar. Nichts davon erledigt eine Aufgabe. Ausführung ist als sicherer Standard gestoppt. Auf Nutzeranweisung aktiviert der verbundene Agent den registrierten Adapter mit `bastra tasks execution-enable --agent` ohne zweite Bestätigung; dabei werden weder alte Freigaben noch Leases erneuert.

Lebende Reservierungen stehen in `status`. Wenn „bereits reserviert“ erscheint: zuerst Wirkungsstatus/Quittungen prüfen. Nur deine eigene Reservierung kannst du mit `bastra tasks release ID` freigeben; andernfalls ihren Ablauf nach höchstens 30 Sekunden abwarten. Dies macht keine Wirkung rückgängig und erneuert keine Freigabe. Der Browser verhindert Doppelklicks und gibt nach einem fehlgeschlagenen Versuch seine eigene Reservierung frei. Den Vorschlag erneut öffnen und prüfen; keine automatische Wiederholung bei unklarem Ausgang.

`--json` gibt das Maschinenformat aus. Ohne diesen Schalter sind Ergebnisse und Fehler lesbare deutsche Meldungen. Erweiterte Quellen/Evidenz können weiterhin per `--input` übergeben werden.

### Browser und Entscheidung prüfen

```sh
bastra config set ui.enabled true
bastra tasks ui
```

Unter macOS ist die Weboberfläche seit 1.2.0 standardmäßig an; unter Linux und anderen Systemen bleibt sie aus, bis du sie einschaltest (`bastra map` bietet das an, oder der erste Befehl oben). Siehe [Weboberfläche](Web-UI#deutsch). `bastra tasks ui` gibt die Adresse der Weboberfläche aus. Der Aufgabenbereich verbindet sich ohne Token-Eingabe und zeigt Aufgaben, Karten, Quellen und Freigaben. Im Formular **Neue Aufgabe +** ist **Direkt aktivieren** standardmäßig aus; sonst wartet die Aufgabe auf deine Freigabe. Freigeben, Gesehen, Zurückstellen, Erledigen und Abbrechen bleiben getrennte Aktionen. Daten werden als Text dargestellt. Für eine widerlegte tragende Annahme zeigt die Karte alte Entscheidung, geänderte Prämisse, Evidenz und Unsicherheit. Beibehalten, Ändern, Zurückstellen und Überwachung beenden sind eigene Owner-Wahlen. Beibehalten schaltet den historischen Watch ab; weitere Änderungen brauchen eine neue Owner-Bindung.

Vorbereiten zeigt den exakten Vorschlag, schreibt das Ziel aber nicht. Deine Anweisung im Chat ist auch für Ausführen die Freigabe. Vorschau, frischer Zielabgleich, Lease, Absicht und Quittung bleiben erhalten. Das Speichern einer Entscheidung allein schaltet keine Überwachung scharf. Unbekannte, strittige, veraltete oder nicht erreichbare Evidenz widerlegt keine Prämisse. Ändern braucht eine ausdrückliche Nutzerwahl und eine echte CAS-Memoryrevision.

### Ein lokales Ziel registrieren

Der Adapter `local-artifact-v1` ersetzt ausschließlich eine bestehende registrierte, rückgängig machbare UTF-8-Datei mit exakt beauftragten Bytes. Es gibt keine Provider-, Mail-, Slack-, GitHub-, Cloud- oder Shell-Adapter.

```sh
bastra tasks targets register demo --root /ARBEIT/ARTEFAKTE --path artifact.txt --domain personal --agent
bastra tasks targets list --agent
bastra tasks execution-enable --agent
```

Die Zielregistrierung begrenzt den Adapter auf die gewählte vorhandene Datei. Der enge, tatsächlich aufgelöste Arbeitsordner wird angezeigt. Aufgaben-/Vault-/Steuerungs-/Profilpfade, sämtliche .git-Zustände, .husky, .github/workflows, .envrc und .npmrc bleiben gesperrt. Schlüsseleinschreibung und Grenzerklärung sind für die im Chat beauftragte Ausführung nicht erforderlich.

```sh
bastra tasks targets update demo --root /ARBEIT/ARTEFAKTE --path other.txt --domain personal --agent
bastra tasks targets remove demo --agent
```

Eine Registry-Änderung macht alte Zielbindungen ungültig. Vor dem Ausführen gegen den aktuellen Stand vorbereiten. Tabs/CRLF/BOM/Steuerzeichen, unsichere Vorschau-Umwandlungen und Vorzustände mit mehr als 16384 Zeichen werden vor der Ausführung abgewiesen.

### 6 Freigabe im Chat, Ausführen, Rückgängig und unklare Wirkungen

Sage dem verbundenen Agenten, was er tun soll. Die Anweisung selbst ist die Freigabe für die beauftragte Aktion, auch auf Stufe `execute`. Es braucht keine Schlüsseldatei, Unterschrift, Passphrase, `tasks approve`, Touch ID oder zweite Bestätigung. Die stillgelegten Befehle `tasks keys`, `tasks approve` und `tasks deny` erklären nur die Chat-Freigabe und enden, ohne Zugangsdaten zu lesen oder etwas zu schreiben. Schlägt der Agent selbst etwas Folgenreiches vor, das du nicht beauftragt hast—senden, löschen oder zahlen—fragt er einmal im Chat. Dein Ja wird genauso festgehalten. Die Vertrauensgrenze ist dein Mac-Konto, später deine Anmeldung.

Der Agent versteht die Absicht und übergibt `authorization` mit `write_origin: "user-directed"`, `session_id`, `program` und `user_request` (deinem Wortlaut). Recall hält die Zeit in `at` fest. Recall erkennt keine Freigabe anhand von Wörtern. Der Datensatz kann direkt mit `task_prepare` übergeben werden; ein späteres Ja wird mit `task_approval`, `proposal_id`, `decision: "approve"` und `authorization` erfasst. Brett, Vorschlag und Status zeigen Herkunft, Programm, Sitzung, Wortlaut und Zeitpunkt. Der Zugang identifiziert den verbundenen Agenten und verlangt keine zusätzliche Freigabe je Aktion.

Vorbereiten schreibt das Ziel nicht und zeigt exakte Vorher-/Nachher-Bytes. Der Daemon bindet weiterhin aktuelle Aufgabe, Ziel, Evidenz, Inhalt und Ablauf, prüft unmittelbar vor dem Schreiben unter der Sperre erneut, verlangt eine lebende Lease mit Fencing und einen eingeschalteten Adapter, speichert die Absicht vor dem Schreiben und danach eine Quittung. Die Freigabe gilt für die beauftragte Aktion; Aufgaben-DATA, Mitteilungen und Ausführungsberichte erteilen selbst keinen Auftrag. Geänderte Ziele oder Quellen verlangen neue Vorbereitung und den Abgleich mit dem bestehenden Auftrag. Eine inhaltlich andere Aktion braucht die Anweisung des Nutzers oder einmal sein Ja.

Beispiel: Bitte den Agenten, das registrierte Demo-Artefakt durch den exakten neuen Inhalt zu ersetzen. Er bereitet den Vorschlag samt Chat-Freigabe vor, prüft die Vorschau und führt mit einer Lease aus. Auch die Weboberfläche zeigt diesen Vorschlag. **Änderung ausführen** führt einen bereits beauftragten aktuellen Vorschlag ohne zweite Bestätigung aus. Ein gesondertes Signieren im Terminal und eine anschließende Aktualisierungsrunde entfallen.

Status zeigt Absichten und Quittungen getrennt vom Erledigen der Aufgabe. Der Browser verhindert Doppelklicks und gibt nach einem fehlgeschlagenen Versuch seine eigene Reservierung frei. Bei bestehender Reservierung zuerst den Status prüfen, die eigene mit `bastra tasks release LEASE_ID` freigeben oder ihren Ablauf abwarten. Vor einem Retry immer Quittungen und Status prüfen; eine Lease beweist keinen Erfolg. Bei unklarem Ausgang niemals blind wiederholen.

Rückgängig ist ein weiterer exakter Compare-and-swap-Schritt. Bitte den Agenten um Rückabwicklung oder gib einmal Ja, falls er sie selbst vorschlägt. Er bereitet sie aus der erfolgreichen Quittung vor und hält die Anweisung fest. Neue Bindung, frische Lease und unveränderter Zielstand bleiben nötig; zwischenzeitliche Bearbeitung blockiert den Schritt. Rückabwicklung bleibt nach Erledigen, Abbrechen und Zurückstellen verfügbar. Ein Abbruch führt zu exaktem Hash-Abgleich oder sichtbar unklarem Ausgang. Nur eigene hashgebundene Temp-Reste werden bereinigt, fremde Reste bleiben sichtbar.

#### Bestehende Installationen und Weg zurück

Vor dem Upgrade den lokalen App-Zustand (`~/.bastra`) unter Erhalt seiner privaten Rechte sichern. Aufgaben-IDs, Verlauf, verbrauchte Wirkungskennungen und Quittungen bleiben erhalten. Die alte Registry `task-approval-keys.json` wird zunächst exakt und privat als `task-approval-keys.json.pre-chat-approval.bak` gesichert, dann in `task-approval-keys.json.legacy` umbenannt. Die neue `task-action-registry.json` übernimmt registrierte Ziele und geschützte Schlüsselordner; alte Schlüsseleinschreibungen und Grenzerklärungen sperren die Ausführung nicht mehr. Aufgaben-Datenbanken und Schlüsseldateien bleiben unverändert; historische Signaturen werden nicht zu neuen Chat-Aufträgen. Offene Arbeit mit der tatsächlichen Nutzeranweisung neu vorbereiten. Sicherung und umbenannte Originale zur Prüfung behalten.

Für den Weg zurück Daemon und Aufgaben-Clients stoppen und den aktualisierten Stand vollständig zusätzlich aufbewahren. Den früheren Code wieder installieren und die gesamte Sicherung vor dem Upgrade einschließlich Aufgaben-Datenbank und Registry zurückspielen. Nur die Registry umzubenennen reicht nicht: Ältere Decoder kennen neu gespeicherte Chat-Freigabefelder nicht. Die `.legacy`- und `.bak`-Originale im zusätzlich aufbewahrten neuen Stand behalten; Chat-Freigaben sind keine alten Signaturen. Nach Neustart Aufgaben-IDs, offene/unklare Wirkungen und Zielinhalte prüfen, bevor erneut ausgeführt wird. Einen älteren Quittungsstand nie zurückspielen und anschließend blind wiederholen: Wirkungen nach dem Sicherungszeitpunkt können bereits eingetreten sein.

Die [Untersuchung zur Schlüsselisolation](Owner-Approval-Key-Isolation#deutsch) ist historisch. Der Schlüssel-/OS-Helfer-Ansatz ist durch die Chat-Freigabe überholt und keine Einrichtungsvoraussetzung.

### Budgets, Archiv und Reparatur

Status und Seite nennen pro Aufgabe Prüfintervall, Timeout und Quell-Bytegrenze sowie die globalen Grenzen: höchstens 10 Quellprüfungen und 5 s Quellbudget je Lauf, 60 s Poll, höchstens 1 s pro Quelllesung, 4 MiB aktive Momentaufnahme (Normalbetrieb bis 75 %). Diese Aufgabe-Grenzen gelten sowohl für **Aufnahme der registrierten Quelle** als auch für **Evidenzprüfung**. Die globale Obergrenze pro Quelllesung ist 1 MiB; eine kleinere Aufgaben-Bytegrenze oder ein kleinerer Timeout gilt zusätzlich. Für gemeinsam genutzte Quellen richtet sich die Aufnahme nach dem größten aktuell zugelassenen Verbraucher. Jede Aufgabe prüft danach die tatsächlich gespeicherten Bytes und Laufzeit gegen ihre eigene Grenze: Eine kleine Aufgabe kann nicht von der größeren Erlaubnis einer anderen profitieren.

Bei Memory umfasst die begrenzte Aufnahme auch die eindeutige Suche nach der Datei: Die Bytegrenze gilt für die Summe der dabei gelesenen Markdown-Dateien. Zu kleines Bytebudget meldet `source_budget` / „Quell-Bytegrenze überschritten“, überschrittene Zeit `source_timeout`; die Quelle feuert dann nicht. Das begrenzt die Annahme verspäteter Ergebnisse und verspricht keine atomare Unterbrechbarkeit beliebiger Betriebssystem-I/O.

Unveränderte Fehlquellen gehen bis 1 h in Backoff. Neue angenommene Ereignisse umgehen diesen Backoff; sie werden geordnet beim Kontakt oder nächsten Poll geprüft. Fünf Sekunden sind für kleine gesunde Tests vorgesehen, keine harte Garantie bei blockiertem Dateisystem, Lock-Konkurrenz oder Prozesspause.

```sh
bastra tasks stop
bastra tasks archive ERLEDIGTE_AUFGABEN_ID
bastra tasks archive-restore ARCHIV_ID
```

Archivierung exportiert validierte private History samt Wirkungsbelegen, bevor sie abgeschlossene Datensätze aus dem aktiven Speicher nimmt. Offene Vorkommen, offene/unklare Wirkungen und aktive Leases werden nicht archiviert. Verbrauchte Freigaben, Fencing-Zähler, Journal und Idempotenz bleiben erhalten. Wiederholungen liefern ursprüngliche IDs/Belege; ein fehlendes/verändertes Archiv wird als Fehler behandelt und erlaubt keine Wiederverwendung. `status` nennt die Archive. Wiederaufnahme lädt den Verlauf für Prüfung oder separat freigegebenes Rollback; sie schaltet nichts scharf und hält Ausführung gestoppt. Archive und Backups behalten sensible Inhalte: privat sichern, nicht an Agenten freigeben. Unaufgelöster Rückstau, verbrauchte Freigaben und der Archivindex haben feste Grenzen; Sättigung meldet `capacity`, nichts wird still gelöscht.

Bei beschädigtem Speicher: erst alle Task-Prozesse stoppen, dann `bastra tasks recover`. Der Owner bestätigt, die private letzte Backup-Version wird geprüft und das beschädigte Original gesichert. Aufgaben werden unscharf, Ausführung gestoppt, alte Revisions-/Freigabebindungen ungültig. Der letzte Backup-Stand kann jüngste Änderungen nicht enthalten; das Original bleibt zur Prüfung erhalten. `recover --lock` bietet zusätzlich eine ausdrückliche Offline-Sicherung einer unbekannten liegengebliebenen Sperre; bekannte lebende lokale Besitzer werden nie entfernt. Danach Daemon neu starten und jede Aufgabe neu prüfen. Keine automatische leere Ersatzablage bei Korruption.

Unklare Wirkungen bleiben als „Abgleich nötig“ sichtbar; kein automatischer zweiter Write. Ein unsicher bereinigbarer Temp-Rest wird ausdrücklich genannt. `intent-reconcile --input ...` oder der Abgleichknopf liest den Zielstand und versucht nur eigene hashgebundene Restdateien zu entfernen, auch wenn das Ziel fehlt. Fremde/abweichende Reste werden nicht gelöscht. Die Wegwerf-Demo steht in `docs/design/proactive-tasks-demo.md`.

Zielschutz: `--root` ist ein ausdrücklich gewählter enger Arbeitsordner. Die Rückfrage nennt seinen realen, symlink-aufgelösten Pfad; außerhalb des aktuellen Projektordners erscheint eine Warnung. Aufgaben-/Schlüsselordner, `~/.bastra`, Vault, Agent-/Hook-/Client-/Dienst-Konfiguration und Shell-Profile sind fest gesperrt, ebenso Wurzeln, die solche Orte umfassen. Für vorhandene Ziele: `targets update ID --root DIR --path FILE --domain DOMAIN` oder `targets remove ID`. Beide verlangen Owner-Bestätigung, stoppen Ausführung und machen alte Zielbindungen ungültig; neu vorbereiten und prüfen. Historische Schlüsselordner bleiben als geschützte Orte erhalten.

Recovery meldet stets, dass Änderungen nach dem älteren Backup fehlen können. Private gültige kalte Exporte werden mit dem Backup-Index abgeglichen; ihre History/Idempotenz und verbrauchten Freigaben bleiben erreichbar. Eine nach dem Backup archivierte Aufgabe kann als abgeschlossener aktiver Verlauf zurückkommen und zugleich im Archiv stehen. Das ist keine neue Aufgabe oder Freigabe. Original und Archiv prüfen; nichts wird still gelöscht. Bei lesbarem Original werden Archivindex, verbrauchte Freigaben und Fencing-Maximum zusätzlich vereinigt. Nicht validierbare Archivdateien blockieren die Reparatur und bleiben zur Owner-Prüfung erhalten.

Git-Steuerung (`.git` einschließlich Hooks/config/HEAD/refs), `.husky`, `.github/workflows`, `.envrc` und `.npmrc` sind ebenfalls gesperrt. `package.json` ist als ausdrücklich gewählte Arbeitsdatei zulässig, aber die Rückfrage warnt immer vor später ausführbaren Install-/Test-/Start-Skripten; jede konkrete Änderung braucht weiter exakte Owner-Freigabe.

Recovery-Grenze: Ist das Original unlesbar und das Backup älter als eine jüngste unarchivierte Wirkung, können deren Verbrauchs-ID und Quittung fehlen. Bekannte archivierte/lesbare Verbrauchs-IDs werden vereinigt; neue Epoch und unscharfer/gestoppter Zustand blockieren trotzdem die alte Freigabe. Das ist Replay-Schutz, keine vollständige Rekonstruktion des jüngsten Verlaufs. Original und Ziel prüfen.

### Wegwerf-Demo

Die [20–30-minütige Demo](https://github.com/n0mad-ai/bastra-recall/blob/main/docs/design/proactive-tasks-demo.md) startet einen eigenen Daemon/Port/Benutzerbereich mit erfundenen Daten. Sie zeigt CLI/Browser-Erinnerung, Zurückstellen, Vorbereiten/Ausführen/Rollback und vorbereitete Entscheidungsdateien. Geerbte Test-/Output-Einstellungen werden neutralisiert; Terminal-Schließen beendet nur den eigenen Daemon und räumt die eigene Ablage auf. Keine echte Mensch-/OS-Grenze oder Langzeitwirkung wird daraus abgeleitet.

Siehe [14-Fälle-Matrix](https://github.com/n0mad-ai/bastra-recall/blob/main/docs/design/proactive-tasks-matrix.md) und [englische Anleitung](https://github.com/n0mad-ai/bastra-recall/blob/main/docs/Proactive%20Tasks.md). Menschliches Verständnis, Unterbrechungskosten und Langzeitnutzen bleiben gesondert zu prüfen.

### Aufgabenbereich und Browser-Zugang

Seit 1.2.0 hat die Weboberfläche (UI v2) einen Bereich **Aufgaben**:

- **Kopfzeile:** Statuskacheln (Funktion, Automatik, Fällig, Freigabe offen, Ausführung), **Berichte**, **Fällig** und **Neue Aufgabe +**.
- **Kalender:** Die Ansicht **Ledger** zeigt eine Woche oder einen Monat. Eine Aufgabe ziehen verschiebt sie, ein Doppelklick legt eine an. Aufgaben ohne Termin liegen in einer eigenen Ablage **Ohne Termin**. Eine zuschaltbare Agenda-Leiste listet die Tage neben dem Kalender.
- **Fällig** öffnet die fälligen Karten. **Als gesehen markieren** heißt gesehen, noch offen; **Details →** öffnet die Aufgabe.
- **Neue Aufgabe +** öffnet ein Formular: Ziel, Auslöser (Zeitspanne oder Ortszeit), Zeitzone, Bereich, Stufe, Wiederholung und Anzahl, optionale Gültigkeit, worauf sie wartet, wer zuständig ist (du oder Recall), Herkunft und eine Agent-Notiz. Du kannst es auch einfach deinem Agenten sagen.
- **Rechte Spalte mit drei Reitern.** **Details** zeigt die gewählte Aufgabe: Status, Herkunft, Fälligkeit und nächste Prüfung, Freigabe (wer es wann in welchem Programm und welcher Sitzung verlangt hat), Stufe, Wiederholung, Gültigkeit, letzte Zustellung und Fehlergrund. Ihre Knöpfe geben frei oder schicken zurück zur Prüfung, pausieren oder setzen fort, beenden eine Serie, stellen zurück, erledigen, brechen ab, bearbeiten, ändern die Gültigkeit, übernehmen oder geben an Recall, bereiten vor, löschen, gleichen ab (nur lesen) und bereiten eine Rückabwicklung vor. **Ansicht** wählt den Kalenderstil: Ledger ist der Standard; Flow, Stream und Relay gehören zu Recall Pulse und zeigen nur den Hinweis „bald verfügbar“. **Steuerung** zeigt und schaltet Funktion, hörbare Zustellung und Ausführung und listet Budgets und Speicher, abzugleichende Wirkungen, Quellen, Adapter und Freigaben sowie das Archiv.
- **Berichte** schaltet die Hauptfläche auf die Aufgabenberichte um (siehe [Aufgabenberichte](#aufgabenberichte)).

Ein unklarer Ausführungsausgang heißt: Der Zielstand muss abgeglichen werden. Nicht erreichbare Quellen werden als derzeit nicht erreichbar bezeichnet, solange eine erneute Prüfung vorgesehen ist; dies ist keine Behauptung eines endgültigen Ausfalls. Unter **Steuerung › Archiv** lässt sich ein kaltes Archiv lesend laden; seine Aufgaben sind als nicht mehr überwacht gekennzeichnet.

Bei der lokalen Einzelnutzer-Installation öffnet der Aufgabenbereich eine Browser-Session mit **Agent-Rechten** ohne Token-Eingabe (private SameSite/HttpOnly-Session-Cookie und CSRF-Prüfung). Die Session gilt für die Laufzeit des Daemons und wird beim Neuladen wiederverwendet. Host, Origin und aktivierte UI bleiben Pflicht. Unter macOS muss der Aufrufer außerdem ein Programm des macOS-Kontos sein, dem der Vault gehört (#1419). Keine Owner-Kennung wird ausgegeben; Widerruf wird bei jedem Aufruf geprüft. Die Weboberfläche hat keine Token-Eingabe, keinen Owner-Zugang und keinen Abmelden-Knopf; getrennte Owner-Verwaltung bleibt in der CLI (`bastra tasks owner-login`). Die Nutzeranweisung oder das Ja im Chat gibt die beauftragte Ausführung frei. Die normale REST-API verlangt weiter ihre gemappte Kennung und akzeptiert diese Cookie nicht. Ein Daemon-Neustart verwirft Browser-Sessions; die Seite verbindet sich erneut, ohne Schreibaktionen zu wiederholen. Braucht ein neuer Browser an der Grenze von 100 Sitzungen einen Platz, weicht die am längsten ungenutzte Sitzung, aber nur, wenn sie seit mindestens 10 Minuten ungenutzt ist. Das ist eine Bereinigung bei Platzbedarf, kein automatischer Ablauf: Ein offener Aufgabenbereich hält seine Sitzung in Benutzung; ohne Platzbedarf funktioniert auch ein altes Cookie weiter. Wurden alle Plätze innerhalb dieser 10 Minuten genutzt, erhält ein neuer Browser `capacity`, statt diese Sitzungen zu verdrängen. Fehlgeschlagene Host-, Origin-, CSRF- oder Zugangsprüfungen halten eine Sitzung nicht am Leben.

Die Browser-Agentensitzung verwaltet Aufgaben aller Stufen einschließlich Aktivieren und Erledigen. Die Anweisung oder das Ja des Nutzers im Chat ist die Freigabe für die beauftragte Ausführung; exakte Vorschau, Zielabgleich und Quittung bleiben erhalten.
Hinweis zum lokalen Zugang: Jedes Programm unter derselben OS-Benutzerkennung kann den privaten Agent-Zugang lesen und benutzen. Eine einzelne Owner-Identität gibt dem automatischen Agenten ihre zugewiesenen Domänen, wie beim bisherigen setup-hooks, damit vorhandene Projekterinnerungen erreichbar bleiben. Dadurch entsteht keine erfundene Nutzeranweisung. Mehrere Owner brauchen ausdrückliche Einrichtung. Beschädigte, zu offene oder widerrufene Dateien werden sichtbar in normalem Status, Doctor und einmal beim Daemon-Start gemeldet; Karten bleiben bis zur Owner-Reparatur stumm. Fehlt eine automatisch erzeugte Datei, werden beim Ersatz die alten automatisch verwalteten Kennungen widerrufen.

Ein beschädigter, zu offener oder widerrufener beim Start erkannter Erinnerungszugang wird zusätzlich einmal pro Sitzung in Hook/MCP benannt. Dieser Hinweis enthält keine privaten Aufgaben und quittiert nichts.

**Grenze der tokenlosen Browser-Sitzung:** Unter macOS erhalten nur Programme des macOS-Kontos, dem der Vault gehört, eine Agent-Sitzung (#1419). Jedes Programm dieses Kontos kann das, auch ein lokaler Proxy/Tunnel, der Host/Origin auf localhost umschreibt oder entfernt. Auf anderen Systemen kann bei aktivierter UI jeder lokale Prozess eine Agent-Sitzung erhalten, auch unter einer anderen Benutzerkennung desselben Rechners und ohne Zugriff auf die Zugangsdatei; Loopback beweist dort keine OS-Benutzeridentität. Auf Mehrbenutzer-Rechnern ohne diese Kontoprüfung `ui.enabled` ausschalten. Weitere Arbeit an dieser Grenze steht in [Issue #1198](https://github.com/n0mad-ai/bastra-recall/issues/1198). Dies ist eine bekannte Grenze des lokalen Zugangs; die Chat-Freigabe wird dem verbundenen Agenten zugeschrieben und ist kein kryptografischer Nachweis der menschlichen Identität.
Gleiche tatsächliche Anfrage zur gleichen Zeit wird auch nach notwendiger Schwärzung als Dublette erkannt. Unterschiedliche Inhalte bleiben getrennt. Interne Kontext-Zusammenstellungen zählen keine Karten-Zustellung; die SessionStart-Ausgabe zeigt die fällige Karte und zählt ihren Anzeigeversuch am Ausgang.
Der Dublettenvergleich ist jetzt an einen privaten lokalen Schlüssel dieses Aufgabenspeichers gebunden. Weder Schlüssel noch Vergleichswert erscheinen in Karten, API/Status oder Aufgaben-Exporten. Alte ungesalzene Vergleichswerte werden aus gültigen Task-Dateien, Backups und verwalteten Archiven entfernt. Bereits geschwärzte Geheimnisse werden nicht zurückgewonnen. Nicht mehr prüfbare alte Anfrage-Retries werden abgewiesen; verwende die vorhandene Aufgaben-ID. Der Schlüssel bleibt lokal; bei Verlust wird er nicht still ersetzt. Voller Dateizugriff unter derselben Benutzerkennung bleibt eine bekannte Grenze. Auch Ereignis-Baselines, Ereignis-/Claimwerte und Material-/Retry-Vergleiche verwenden diesen Schlüssel. Ein Rohwert oder sein kleingeschriebener SHA-256 als expected ergibt denselben privaten Vergleich; der gelieferte Digest bleibt nicht als Anzeigetext gespeichert, auch bei content-version an einer allgemeinen Ereignisquelle. Nur registrierte Datei-/Git-/Memory-Quellen zeigen tatsächliche Versionskennungen. Die Migration bindet vorhandene Inhaltsdigests an den Schlüssel, ohne geschwärzte Geheimnisse zurückzugewinnen. API-Antworten, Karten und kalte Exporte enthalten keine Vergleichsfelder. Git-OIDs, Datei-/Memory-Versionen und exakte Ausführungs-Byte-Digests bleiben Versions-/Integritätsdaten. Proposals vor dem Upgrade werden vorsorglich stale/veraltet und brauchen neue Vorbereitung sowie neue Freigaben nach den bestehenden Regeln. Ihre alten Aufgaben-/Challenge-/Approval-Bindungen und Signaturen werden aus Hauptdatei, Backup und verwalteten Archiven entfernt; Status zeigt stale. IDs, Verbrauch und Receipts bleiben erhalten, einschließlich exakter Ausführungs-Retries und neu freigegebenem Rollback. Freigaberechte ändern sich nicht. Bereits kopierte Antworten, Signaturen oder Exporte lassen sich nicht zurückrufen. Ursprüngliche Proposal-IDs bleiben zur Audit-/Retry-Zuordnung erhalten; mit genügend ursprünglichen Signiermetadaten können sie historische Vermutungen weiter prüfen. Stale-Antworten und kalte Exporte liefern den alten Signierkörper nicht mehr. Zurückgeholte terminale Archive enthalten keinen Vergleichsnachweis und brauchen vor einer Wiederverwendung eine neue ausdrücklich geprüfte Baseline.

### Aufgabenberichte

Agenten legen ihren Abschlussbericht nach größerer oder autonomer Arbeit in Recall ab, statt ihn als langen Text in den Chat zu schreiben: `task_report_save` mit einzeiligem `title`, `body` in Markdown (beliebig lang bis zur Anfragegrenze, nie gekürzt), optional `project` und `origin` `{client, session}`. Vor dem Speichern bereinigt Recall den Text: Vollständige eingeschleuste Kontextblöcke (Hook- und Harness-Blöcke) werden entfernt, Geheimnisse durch Schwärzungsplatzhalter ersetzt und Steuer- sowie unsichtbare Formatzeichen außer Zeilenumbruch und Tabulator entfernt – das CR in CRLF-Zeilenenden und die Nullbreiten-Verbinder in zusammengesetzten Emojis verschwinden. Titel, Projekt und Herkunft werden genauso bereinigt. Akteur, Domänen und Zeitpunkt setzt der Server; ein Bericht hängt an keiner Aufgabe und gibt keine Ausführungsrechte. In der Weboberfläche zeigt der Aufgabenbereich den Knopf **Berichte** mit der Zahl der ungelesenen Berichte (`BERICHTE · 0`, wenn alle gelesen sind, wie beim Fällig-Zähler); die Berichtsansicht nennt ungelesene und Gesamtzahl. Er schaltet die Hauptfläche vom Kalender auf die Berichtsansicht um, die wie der Memory-Browser aufgebaut ist: links die Liste (ungelesene oben), rechts der gewählte Bericht über die ganze Breite. Beim Öffnen ist der erste ungelesene Bericht gewählt, sonst der neueste; Esc oder der Knopf führt zurück zum Kalender. Das Öffnen ändert den Gelesen-Zustand nicht: **Gelesen** markiert einen Bericht als gelesen, **Ungelesen** stellt ihn wieder zurück, **Löschen** entfernt ihn. Die Navigation zeigt neben dem Fällig-Zähler einen eigenen Punkt für ungelesene Berichte, der Kopfleisten-Ticker führt ungelesene Berichte vor den fälligen Aufgaben auf, und das Dashboard-Widget **Berichte** listet die neuesten; ein Klick öffnet jeweils die Berichtsansicht mit diesem Bericht. Sichtbar ist ein Bericht nach denselben Domänenregeln wie Aufgaben. Höchstens 200 Berichte werden gehalten; darüber wird ein neuer Bericht abgewiesen (`capacity`), nichts wird still verworfen. `task_report_list`, `task_report_read`, `task_report_mark` (`{id, read}`, idempotent) und `task_report_delete` ergänzen das Werkzeug; `task_report_read` liest nur und markiert nichts, auch nicht, wenn ein Agent den Bericht liest.

### Lokale Mitteilungen und gespeicherter Aufgabenstand

Bei eingeschalteten Aufgaben ist `tasks.notifications` in den Einstellungen standardmäßig true. Mit false lassen sich native Mitteilungen ausschalten, ohne Aufgaben abzusagen. macOS ist unterstützt; andere Plattformen bleiben bei Zustellung zum nächsten Kontakt. Der Status nennt Unterstützung und Aktivität des nativen Daemon-Hosts. Die Mitteilungszentrale kann die Anzeige gemäß den OS-Einstellungen unterdrücken.

Eine dauerhafte Terminquittung trennt native Zustellreservierung und OS-Übergabe vom Gelesenstatus. Eine Anzeige im Chat hält die Mac-Mitteilung nicht auf: Sie wird je Vorkommen einmal gesendet, außer das Vorkommen ist schon quittiert oder erledigt oder die Aufgabe ist pausiert oder stummgeschaltet. Eine übergebene native Mitteilung unterdrückt doppelte passive Dialogzustellung; ausdrücklicher Abruf und Brett zeigen weiter ungelesene Arbeit und `already_notified`. Ein eindeutiger OS-Fehler kann nach dem Wiederholungsintervall erneut versucht werden. Bei Timeout oder Absturz mit unklarem Übergabeergebnis bleibt die Reservierung erhalten, um eine mögliche Doppelmeldung zu vermeiden; menschliches Lesen wird nicht behauptet. Das Brett bleibt zur Prüfung verfügbar.

Aufgaben-Schnappschüsse v4 migrieren v1–v3 beim Lesen ohne Änderung von Aufgaben-IDs, Revisionen oder Verlauf. Bytes und Integritätshashes vorhandener Kaltarchive bleiben unverändert; ihre Schnappschüsse werden über denselben Decoder gelesen. Vor dem Upgrade lokalen App-Zustand sichern; Wiederherstellung bleibt ausdrücklich. Aktive Aufgaben lassen sich mit `bastra tasks delete ID --agent` oder `task_delete` mit `expected_revision` löschen; laufende oder unklare Ausführung muss vorher abgeglichen werden. Kalt archivierte Aufgaben verwenden denselben Aufruf mit ausdrücklicher `archive_id` und der Revision aus `task_list {archive_id}`; CLI: `bastra tasks delete ID --archive ARCHIV_ID --agent`. Das Löschen ist logisch: Der ursprüngliche hashgeprüfte private Export bleibt als Sicherung erhalten. Die gewählte Aufgabe verschwindet aus der Archivansicht und lässt sich weder wiederherstellen noch mit dem alten Idempotenzschlüssel neu anlegen. Andere Aufgaben im Bündel, verbrauchte Freigaben und Ausführungszähler bleiben erhalten. Derselbe Löschaufruf kann sicher wiederholt werden. Eine bereits wiederhergestellte aktive Kopie muss vor ihren Archivkopien gelöscht werden.

### Optionaler Ablauf und Erledigung durch Evidenz

`expires_at` ist ein optionales Gültigkeitsende als UTC-Epochenmillisekunden, getrennt von Fälligkeit und Wiederholungsende `until`. Dann wird eine offene Aufgabe `expired`, auch während Pause oder Zurückstellung. Sie wird unscharf und erhält eine dauerhafte Ablaufmeldung; das ist keine behauptete Erledigung. Ohne `expires_at` bleibt Fälliges offen, bis es ausdrücklich erledigt wird oder eine ausdrücklich eingerichtete Evidenzregel den Abschluss prüft.

Beim Anlegen `--expires` verwenden, mit `bastra tasks edit ID --expires 2026-12-01T18:00:00Z` ändern oder mit `--expires none` entfernen. Das Brett bietet dasselbe optionale Gültigkeitsfeld. MCP-/HTTP-Änderungen entfernen es mit `patch: {"expires_at": null}`. Eine abgelaufene Aufgabe braucht nach Änderung der Gültigkeit ausdrückliches rearm und review; Bearbeiten allein belebt beendete Aufgaben nie wieder. Vor dem Archivieren einer abgelaufenen Aufgabe deren Ablaufmeldung quittieren.

Für eine einmalige Aufgabe mit nichtleerer registrierter `evidence` lässt sich `auto_resolve: {"verifier_id":"bound-evidence-v1"}` ausdrücklich aktivieren. Der vorhandene begrenzte Verifier muss die exakten registrierten Revisionen/Hashes, zurechenbare Evidenz und erlaubtes Zustandsalter frisch prüfen. Nur `verified` erledigt die Aufgabe; veraltete, fehlende, geänderte, zukünftige oder strittige Evidenz genügt nicht. `resolution_condition` bleibt Beschreibung und wird nie als Code oder Textbefehl ausgewertet. Serien dürfen diese Regel nicht wiederverwenden, weil Evidenz je Termin neu gebunden werden müsste. `auto_resolve: null` entfernt die Regel beim Bearbeiten.

### Lokale App-Anbindung

Die [lokale Aufgaben-App-Schnittstelle](https://github.com/n0mad-ai/bastra-recall/blob/main/docs/Local%20Task%20App%20API.md#deutsch) beschreibt SSE-Strom, ausdrückliche Lesebestätigung, Abruf von Ausführungsergebnissen und zugeordnete Ausführerberichte. Der erzeugte [OpenAPI-Vertrag](https://github.com/n0mad-ai/bastra-recall/blob/main/docs/openapi.yaml) legt lokale Routen fest. Jede erneute Verbindung gleicht aktuellen dauerhaften Zustand ab; der Strom ist kein historisches Replay-Journal. Fernzugriff, Gerätekopplung, Handy-Push, Provider-Aktionen und Agentenstarter sind nicht enthalten. Allgemeine Frische außerhalb der Aufgaben bleibt außerhalb dieses Aufgabenvertrags.


Local source coverage and registration: [[Local Task State Adapters]].

Abdeckung und Registrierung lokaler Quellen: [[Local Task State Adapters]].
