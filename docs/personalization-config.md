# Personalization configuration maintenance

Manager edits the shared Reader and Writer preference through Buddy's configuration
writer. On a compatible running Buddy, a verified change applies to the next
request. An answer or draft already underway finishes with its original preference.
Earlier installations with the personalization command support stopped-service
editing. If the command is absent, Manager reports that editing is unavailable.
The installed version determines which receipts Manager can show.
[Buddy implementation](https://github.com/s116821/ReMarkableBuddies/pull/249) · [Manager editor](https://github.com/s116821/ReMarkableBuddiesManager/pull/92)

The optional `Config.personalization` field defaults to:

```json
{"schema_version":1,"enabled":false,"text":""}
```

Text is UTF-8, at most16384 **bytes**, and contains no NUL. The JSON codec preserves
CRLF/LF, multiline Unicode, tabs and leading/trailing whitespace without trimming
or normalization. Empty text is ineffective even when enabled. Disable retains
the text; clear resets it to empty and disabled. It is a portable preference,
separate from source/document content, history, handwriting learning, subject
memory, credentials and operation/safety grants. Current explicit requests and
fixed source/page/operation protections outrank it when consumers are integrated.

## Fixed CLI and Manager handoff

Select an existing config using the already supported absolute
`REMARKABLE_BUDDIES_CONFIG` environment variable. The only new argv surface is:

```text
reader-buddy --personalization-operation inspect
reader-buddy --personalization-operation set
reader-buddy --personalization-operation disable
reader-buddy --personalization-operation clear
```

Commands run before dotenv/API-key/model/device startup. They accept no prompt,
path, arbitrary command or provider credential in the JSON request. Inspect reads
the explicitly selected config without opening or initializing a Store. Mutations
take one strict JSON object through stdin, at most131072 bytes. Invalid UTF-8,
duplicate/unknown fields, unsupported contract version or oversized text refuse.

Inspect returns a version1 JSON report, including the complete-file
`config_sha256` revision and exact editor value. Set input is:

```json
{"contract_version":1,"expected_config_sha256":"EXACT_64_HEX_REVISION_FROM_INSPECT","enabled":true,"text":"  First line\r\n第二行 🦊\n "}
```

Disable and clear accept only:

```json
{"contract_version":1,"expected_config_sha256":"EXACT_64_HEX_REVISION_FROM_INSPECT"}
```

Encode user text as JSON and send its bytes on stdin. On set, disable and clear,
the updated Manager sets the fixed environment variable
`REMARKABLE_BUDDIES_PERSONALIZATION_NEXT_REQUEST=1`. The original invocation
keeps the version-1 offline behavior. Older Buddies ignore the variable.

Read the structured `status` field after the command exits. A verified write
returns `ok`, `disk_reload_verified:true`, the whole-file `config_sha256` and
the exact editor value. Manager interprets `runtime_activation` as follows.

| Verified write receipt | What Manager can tell the user |
| --- | --- |
| `next-request` | The running Buddy saved and published the preference. Its next accepted request will use it, unless another edit supersedes it. |
| `restart-required` | Buddy saved the preference on disk. Start or restart the service to use it. |
| `unverified` | The file contains the saved preference. Runtime use is unconfirmed. |

Inspect also reports `unverified`. It reads the file independently of the service.

Statuses are `ok`, `invalid-input`, `unavailable`, `unsupported`, `busy`, `conflict`
and `failed`. Failure reports have no prompt/config contents or exception paths.
Any unsuccessful/missing response after dispatch can be an uncertain write outcome;
inspect fresh before deciding whether to retry. Never assume a failed receipt means
the previous file survived. Explicit editor readback contains the text; do not put
its raw stdout or input into routine logs, telemetry, screenshots or issue comments.

## Ownership, reload and request boundary

Each edit requires an existing saved configuration and exclusive ownership of its
Store. The offline command acquires the existing maintenance lease. When a
compatible ordinary Linux service already owns that Store, an opted-in write goes
through that service. An unrelated owner or an older caller still receives Busy
when the Store is occupied. A default installation without a saved configuration
uses the existing first-save setup. Legacy Drive sync and selected configurations
retain their existing maintenance rules. The scoped personalization admission
validates ownership and the existing generation under one retained lease. Legacy
format1 remains supported; legacy selected/feedback formats2/3 remain refused.
An already-ready ordinary notebook format4 is supported only with exact current
actor/contract/capability readiness, complete local manifests, absent/empty selected
and retained history, and validated absent/LocalOnly mode. It does not initialize or
repair missing markers/directories, clean staging files or publish metadata. This
entry point belongs to shared storage and does not need subject-memory or Reader
runtime modules for offline edits. Both write paths compare the whole-file revision
and use the Store's checked atomic replacement.
Only the personalization JSON member changes. Other raw saved values, omissions,
sparse objects and supported null declarations remain unchanged after decoding;
file formatting/member order may change. Set, disable and clear write the complete
existing personalization value, without materializing unrelated Config defaults.
The config must remain outside data/cache/credentials categories. History and
learning records are not cleared. Existing records must pass normal recovery
validation; unavailable commits refuse maintenance. External same-user hostile
writes and power-loss behavior are not new
guarantees of this command.

The owner verifies the reloaded setting and the exact file digest while it holds
the Store. The offline writer releases its lease before emitting the report.
The running service keeps its existing lease and publishes the verified
preference in memory before acknowledging the edit. A lost reply calls for a
fresh inspection of the file.

At request acceptance, ordinary Reader and Writer take the latest published
preference, or the startup preference if no live edit has been published. They
keep it through completion. Reader uses it when composing the verified answer.
Writer uses it once per applicable prose-generation call, including whole-notebook
summaries and synthesis. Handwriting recognition and retrieval run independently.
Debug output redacts the text.

## Verification and unfinished work

Focused public controls:

```text
cargo test --locked --lib config::personalization::tests
cargo test --locked --test personalization_config --test storage_config --bin reader-buddy
cargo fmt --check
```

The command tests exercise file readback and refusal with a temporary Store.
Linux tests also cover the running owner's socket, an edit during Writer generation
and a second Reader request in the same service. Packaged Manager integration
checks the acknowledgements in both browser and Electron. The remaining physical
check is a save from a wired Manager followed by a request on a compatible tablet.
The controlled runs use test data. [Buddy tests and evidence](https://github.com/s116821/ReMarkableBuddies/pull/249#issuecomment-7287111779) · [Manager integration](https://github.com/s116821/ReMarkableBuddiesManager/pull/92)
