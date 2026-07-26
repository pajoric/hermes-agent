# RCA: SQLite session database corruption on 2026-07-26

**Status:** Resolved
**Affected version:** Hermes Agent v0.19.0
**Affected component:** SQLite session-state database

## Summary

On July 26, 2026, the Hermes dashboard returned HTTP 500 errors while reading
session data. The Models page failed and displayed the main model as unset,
while the messaging gateway remained running. Repeated failures originated
from `GET /api/sessions` and ended with:

```text
sqlite3.DatabaseError: database disk image is malformed
```

The active SQLite session-state database was corrupt. The configured
GPT-5.6 Sol model was not the cause: model configuration remained intact
throughout the incident. Cloudflare was not in the failing request path;
reproduction and verification used the private VPN endpoint directly.

Recovery was performed only on copies after Hermes was quiesced. A validated
candidate was installed atomically, the original database and sidecars were
retained for rollback, and both Hermes services restarted successfully.

## Impact

- The dashboard Sessions API repeatedly returned HTTP 500.
- The Models page returned HTTP 500 and showed the main model as unset.
- Session-dependent dashboard views were unavailable or incomplete.
- The gateway process remained running, so this was not a complete Hermes
  outage.
- Some session-state data could not be recovered; the retained and
  unrecoverable totals are documented below.

## Detection

Application logs repeatedly traced failures in `GET /api/sessions` through
the rich session-list query to SQLite. The minimal error establishing the
failure was:

```text
GET /api/sessions
sqlite3.DatabaseError: database disk image is malformed
```

Direct requests through the private VPN reproduced the failure. This excluded
Cloudflare and its routing or caching behavior from the failing request path.
Configuration inspection also confirmed that the `openai-codex` provider and
GPT-5.6 Sol settings were present, separating the displayed "unset" model from
the underlying cause.

## Timeline

All events occurred on July 26, 2026.

1. The Models page and `GET /api/sessions` were observed returning HTTP 500.
   The gateway remained running.
2. Logs identified `sqlite3.DatabaseError: database disk image is malformed`
   in the active session-state database.
3. The active database, process ownership, sidecars, available storage, and
   service configuration were identified before any recovery action.
4. Both Hermes services were cleanly quiesced. The database and its WAL and
   SHM sidecars were copied byte-for-byte into a timestamped backup set.
5. Read-only `quick_check` and `integrity_check` diagnostics confirmed
   corruption. Their output was retained.
6. Recovery proceeded on copies. Multiple candidates were evaluated without
   modifying the production database in place.
7. The final candidate passed SQLite, schema, application-query, FTS, and
   trigram-index validation.
8. The validated candidate was staged on the production filesystem and
   installed by atomic rename with the original ownership and permissions.
   The former production database and sidecars were retained as rollback
   artifacts.
9. Both Hermes services restarted successfully.
10. An unauthenticated page check redirected to the expected dashboard login.
    Subsequent authenticated GUI verification confirmed the recovered counts,
    healthy pages, gateway state, and unchanged model configuration.

## Root cause

The proximate cause was corruption of the SQLite session-state database. The
corruption affected normal session enumeration and related indexes, causing
`list_sessions_rich()` to fail and propagate HTTP 500 responses from
`GET /api/sessions`.

The precise initiating event could not be established from the available
evidence. In particular:

- GPT-5.6 Sol configuration was intact and did not cause the database error.
- Cloudflare was not involved in the reproduced request path.
- SQLite 3.45.1 caused Hermes to select its expected
  `journal_mode=DELETE` safety fallback. That fallback was not itself treated
  as an incident or recovery failure, and this investigation did not establish
  it as the cause of the existing corruption.

## Recovery and validation

The recovery followed a preserve-first process:

1. Identify the exact database used by the active services rather than
   assuming a default path.
2. Quiesce both Hermes services and confirm that no live process retained a
   database handle.
3. Create a timestamped, byte-identical backup of the original database and
   its WAL and SHM sidecars.
4. Run read-only `quick_check` and `integrity_check` diagnostics against the
   damaged data and retain their output.
5. Perform all extraction, recovery, import, and index rebuilding on copies.
   The production database was never repaired in place.
6. Validate the final recovery candidate with:
   - `quick_check`;
   - `integrity_check`;
   - foreign-key validation;
   - schema inspection and table counts;
   - application-level representative session queries;
   - FTS row counts and representative `MATCH` queries; and
   - trigram-index row counts and representative queries.
7. Stage the validated candidate on the production filesystem, preserve the
   original owner and mode, and install it atomically.
8. Restart both Hermes services and verify the authenticated dashboard.

The final candidate passed every listed validation before replacement.

## Data retained and unrecoverable data

The installed recovery contained:

| Data set         | Recovered |
| ---------------- | --------: |
| Sessions         |       129 |
| Messages         |     4,764 |
| Model-usage rows |       130 |
| Delegations      |         6 |

Compared with the clean pre-update snapshot, the recovery preserved an
additional 12 sessions and 847 messages.

The following data was documented as unrecoverable and was not synthesized:

| Data set                       |                           Unrecoverable |
| ------------------------------ | --------------------------------------: |
| Sessions                       |                                       2 |
| Associated or damaged messages |                                     526 |
| Already-completed delegations  |                                       2 |
| Delivery ledger                | Corrupted; not retained as trusted data |

## Authentication-redirect clarification

After restart, an unauthenticated dashboard request returned:

```http
HTTP/1.1 302 Found
Location: /login?next=%2Fsessions
```

This was the expected dashboard authentication redirect, not a recovery
failure. Verification continued through the supported authenticated GUI flow.
No authentication bypass, signing-secret misuse, password extraction, forged
session, or credential disclosure was attempted.

## Rollback provisions

The former production database and its WAL and SHM sidecars were moved intact
to the timestamped recovery area's rollback set. The earlier byte-identical
backup was also retained. No recovery or rollback artifact was deleted.

Rollback therefore remained possible by stopping both services, preserving the
current state, and atomically restoring the retained set with its original
ownership and permissions. No rollback was required.

## Lessons learned

- A running gateway does not prove that session-backed dashboard endpoints are
  healthy.
- Model configuration displayed as unset can be a downstream symptom of a
  failed session query rather than a provider or model configuration problem.
- SQLite recovery must preserve the database and all sidecars before working
  on copies.
- Passing SQLite integrity checks is necessary but insufficient; Hermes-level
  session queries and FTS/trigram behavior must also be validated.
- HTTP redirect handling must distinguish an expected authentication gate from
  an application failure without weakening authentication.
- Recovery evidence and rollback artifacts should remain available until
  post-recovery application verification is complete.

## Preventive follow-up recommendations

The following are **proposed follow-ups**, not changes implemented by this
incident response:

- Schedule read-only SQLite integrity checks with alerting on non-`ok` results.
- Create and regularly test periodic backups, including restoration drills.
- Retain WAL and SHM sidecars with offline file-copy backups.
- Quiesce services before file-copy snapshots, or use SQLite's supported online
  backup mechanism when services must remain live.
- Monitor disk health and free space independently of application health.
- Add startup health checks that exercise session-database readability and a
  representative session-list query.
- Teach verification scripts to follow and authenticate through expected
  same-host login redirects while rejecting unexpected destinations.
- Publish and test a database-recovery runbook covering evidence capture,
  copy-only recovery, validation, atomic replacement, and rollback.

## Final status

The validated database was installed atomically with the original ownership
and permissions. Both Hermes services restarted successfully. Final
authenticated GUI verification confirmed:

- the Sessions page loaded and showed 129 sessions and 4,764 messages;
- the Models page loaded without HTTP 500;
- the gateway was running;
- the provider remained `openai-codex`;
- the default model remained `gpt-5.6-sol`; and
- `agent.reasoning_effort` remained `medium`.

The incident is resolved. Rollback and recovery artifacts remain retained, and
the preventive items above remain recommendations until separately
implemented and verified.
