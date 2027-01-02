## MODIFIED Requirements

### Requirement: Resident polling separates pulses from fresh admission boundaries
Read-only resident source and visual routes SHALL follow resident-admission-progress.md with the page-read refinement below. Internal command and mailbox polling SHALL use cheap deadline/input/health/lease/file/known-child/group pulses without recursively launching PID1 or broker observations. Fresh complete service/broker boundaries SHALL gate native request dispatch and reply/delivery, and marker acceptance/admission. PID1 batching SHALL preserve existing complete Snapshot, policy, incarnation, job and group bracket predicates and output bounds. A CLOSED read-only enum/dispatcher SHALL expose no generic action or mutable-connection escape; existing effectful/Reconcile and unresolved-journal guards SHALL remain unchanged. Real Session full delivery admission SHALL run after stored readback/encoding/payload assembly and before clearing the original acquisition deadline. Cheap retained Reader/companion, lease, file and group checks SHALL also run during provider progress and actual idle polling; ownership loss SHALL poison the health owner and refuse subsequent work. No cached success, budget increase or weaker effectful/recovery admission SHALL replace these checks.

For ordinary Observe and CaptureSource requests, including destination checks and output readback, Buddy SHALL check input and live ownership before querying the companion broker. It SHALL verify the broker and perform one complete, fresh service check immediately before dispatch and again after receiving a reply, before returning it. Each service check SHALL sample both sides of the process group check. No other full service check is needed before querying the broker on this read-only path. Development capture with a separate request budget, reconnect, mutation, recovery and final provider admission retain their existing checks.

For the immediate source read of ordinary installed native opening, Buddy SHALL issue a closed `Observe` and `CaptureSource` pair on one retained connection with distinct operation IDs. It SHALL perform three complete broker and service boundaries. The first precedes `Observe`. A fresh middle boundary after a successful `Observe` and before any `CaptureSource` both closes `Observe` and admits `CaptureSource`. The final boundary follows `CaptureSource` before either result is returned. The pair SHALL allow no caller callback, unrelated work or connection escape between reads, and SHALL NOT reuse any check result. The capture SHALL use the verified observed page and full order within existing bounds and the applicable page limit. Input, live identity, ownership and health pulses and both original request deadlines SHALL remain in force. All other reads, effectful operations and delivery checks retain their existing boundaries.

At each full session check in the conversation editor, Buddy SHALL read the services as a group before and after checking process group ownership. It SHALL verify that the selected installation remains current, preserve all broker and edit checks and refuse a changed service, policy or owner. It SHALL NOT reuse results across checks.

Within a single live progress check, installed files SHALL share trusted parent directories. Buddy SHALL verify each file by retained descriptor and current name, recheck the directory chain and discard the handles before the next check.

#### Scenario: The installed editor checks selection immediately after inserting a page
- **WHEN** the editor confirms the exact allocated page and order and all insertion checks succeed
- **THEN** the final fresh broker and service check for insertion SHALL also admit the immediate `Observe` on the same connection, without a callback to the caller or any other work between requests
- **AND** the read SHALL use a distinct operation ID, the original overall deadline, its own read limit, fresh input and ownership checks and a complete closing check before returning the selected page
- **AND** a failed read SHALL preserve the insertion receipt and SHALL NOT trigger another insertion or authorize a page write

#### Scenario: The conversation editor already has a connection
- **WHEN** the editor uses its existing connection to display text or receive a draft
- **THEN** Buddy SHALL skip the reconnect preflight and retain the fresh checks around broker access and the editor action, including the edit's progress checks and final delivery check
- **AND** when reconnecting, Buddy SHALL verify the session before retiring the original connection

#### Scenario: A live page read checks input during service queries
- **WHEN** Buddy checks input at a service sampling point or while waiting for the service reply
- **THEN** it SHALL poll the input observer once at that point under the original deadline, honor cancellation and report an input failure as an integrity error
- **AND** it SHALL continue checking input before and after actual ownership work

#### Scenario: Files share a directory during a page read
- **WHEN** the service rechecks installed files with a shared parent while an editor session is active
- **THEN** Buddy SHALL refuse a mismatch at any file comparison or at the final check of each parent directory's name, identity and permissions, even if an earlier file matched

#### Scenario: The idle Reader waits for input or a notebook visit

- **WHEN** the installed Reader is between requests with no active contact, save or composer work
- **THEN** input and watched visit events SHALL wake the wait without a fixed sleep, and each quiet poll SHALL run one fresh service and ownership check
- **AND** in silence the wait SHALL end within 250 ms for the next ownership and input inventory check
- **AND** a held gesture, pending save or active composer SHALL retain its short check interval. A release and its handoff SHALL proceed without an idle wait.

#### Scenario: The editor checks a live conversation

- **WHEN** Buddy checks the session while listening for a draft or writing a reply
- **THEN** each full check uses a fresh pair of grouped service reads, including the recovery helper and any configured companion
- **AND** a failed check prevents the next action or withholds the result without repeating an edit

#### Scenario: Service policy changes while the page is read

- **WHEN** the installed service reads page identity or captures the selected source outside the immediate pair
- **THEN** each successful read uses two complete service checks, independent of the number of transport polls
- **AND** a changed policy at dispatch prevents the read, and a change detected after the reply prevents its delivery

#### Scenario: Open a conversation from an immediate native source read

- **WHEN** ordinary installed native opening immediately observes and captures the source on the same retained connection
- **THEN** Buddy SHALL send two distinct operation IDs and verify three complete fresh broker and service boundaries
- **AND** a failed observation, page bound, or middle check SHALL prevent capture, and a failed capture or final check SHALL withhold the source pair.

#### Scenario: Broker response needs many pipe polls
- **WHEN** one bounded read-only broker query requires additional internal pipe polls
- **THEN** cancellation and identity pulses continue under the original deadline without multiplying full service/broker subprocess observations or authorizing stale dispatch/delivery

#### Scenario: A marker arrives after a service or owner changed
- **WHEN** a mailbox marker or native reply arrives after a required service, broker or known ownership identity changed
- **THEN** its current full boundary refuses onward admission/delivery without retry, fallback, deadline renewal or effect authority

#### Scenario: A retained native child dies during provider work or idle wait
- **WHEN** the owned Reader or companion loses its admitted live identity while a provider request or actual idle Reader poll runs
- **THEN** the cheap real Session pulse poisons the health owner and refuses later delivery/new requests without healthy-watchdog continuation, PID1/broker poll amplification, restart or replay

#### Scenario: Full delivery admission fails after payload preparation
- **WHEN** stored readback, encoding or model-payload construction is followed by changed service/broker ownership or original acquisition expiry
- **THEN** the real Session full boundary refuses the first provider admission before the original deadline is discharged, even if input and health checks alone succeed
