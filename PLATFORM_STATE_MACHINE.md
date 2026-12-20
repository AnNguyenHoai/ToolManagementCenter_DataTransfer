# Platform State Machine — CenterManager

> Baseline: `b10c5857d0979d1d7eb979c30fad091c314c4199`. This is a conceptual state model derived from approved requirements/workflows. It is not a substitute for exact enum names or implementation state variables.

## 1. Separate state dimensions

Do not collapse these into one “app mode” boolean:

1. **Application lifecycle:** process/bootstrap/login/runtime.
2. **Data trust:** remote MAIN identity/OID, runtime DB integrity, SQLCipher and schema verification.
3. **Collaboration mode:** READ vs exclusive WRITE/edit session.
4. **Authorization:** current user's capability permissions.
5. **Recovery evidence:** pending/reviewed diagnostic cases and capture completeness.

Recovery state is not WRITE authority and is not a second source of truth.

## 2. Application lifecycle

```mermaid
stateDiagram-v2
  [*] --> Launch
  Launch --> Bootstrap
  Bootstrap --> ResolveConfiguration
  ResolveConfiguration --> VerifyGitAuthority
  VerifyGitAuthority --> PreserveArtifacts
  PreserveArtifacts --> MaterializeRuntime
  MaterializeRuntime --> VerifyDatabase
  VerifyDatabase --> MigrationGate
  MigrationGate --> Login
  Login --> ReadRuntime
  ReadRuntime --> Shutdown
  Shutdown --> [*]
  VerifyGitAuthority --> SafeFailure: identity / OID failure
  VerifyDatabase --> SafeFailure: key / integrity / schema failure
  MigrationGate --> SafeFailure: incompatible migration state
  SafeFailure --> Shutdown
```

A verified offline READ path may be supported by independently authenticated cache provenance. It must never grant WRITE. Do not infer that an offline path is safe merely because a local DB file exists.

## 3. Collaboration state

```mermaid
stateDiagram-v2
  [*] --> READ
  READ --> WRITE_REQUESTED: Start Editing
  WRITE_REQUESTED --> READ: denied / busy / timeout / unknown owner
  WRITE_REQUESTED --> WRITE_ACTIVE: exclusive remote lease + exact base verified
  WRITE_ACTIVE --> FINISHING: Finish Editing
  WRITE_ACTIVE --> READ: lease lost / authority invalidated
  FINISHING --> PUBLISHING: local transaction quiesced
  PUBLISHING --> READ: remote CAS verified and lease released
  PUBLISHING --> WRITE_ACTIVE: recoverable failure with valid ownership (verify implementation)
  PUBLISHING --> SAFE_HOLD: uncertain remote publication / ownership
  SAFE_HOLD --> READ: explicit revalidation / recovery procedure
```

- READ permits authorized browsing, not business mutation.
- WRITE_ACTIVE means the platform has verified exclusive remote ownership for the current accepted base. It does not bypass service capability/domain validation.
- Never assume a timeout means the lease was not granted; resolve remote ownership before retrying.
- Exact post-failure transition must be verified in current CollaborationManager implementation and issue acceptance criteria.

## 4. Mutation admission predicate

A domain mutation should be admitted only when all required independent predicates hold:

```text
authenticated_user
AND capability_allowed(command, resource)
AND domain_state_valid(command)
AND verified_write_authority
AND valid_transaction_context
AND runtime_data_integrity_verified
```

Not all read operations require WRITE. Administrative operations may have additional policy checks. A UI-enabled button is never sufficient evidence.

## 5. Finish Editing / publication

```mermaid
flowchart TD
  A[Finish Editing] --> B[Reject duplicate/invalid completion]
  B --> C[Quiesce writers and finalize DB work]
  C --> D[Attempt Recovery evidence capture]
  D --> E[Verify lease owner and accepted base OID]
  E --> F[Git CAS publication]
  F --> G{Remote new commit verified?}
  G -- Yes --> H[Record accepted publication]
  H --> I[Release lease and return to READ]
  G -- No / uncertain --> J[Preserve evidence and ownership state]
  J --> K[Show explicit failure / uncertain result]
```

Recovery capture is observability/best effort. Its failure must be surfaced but must not veto an independently valid Finish Editing publication. Never claim a recovery record exists if capture failed. Never claim publication success until the remote accepted commit is verified.

## 6. Recovery review state

```mermaid
stateDiagram-v2
  [*] --> NoPendingCase
  NoPendingCase --> PendingReview: authenticated case/notice discovered
  PendingReview --> Reviewed: user acknowledges this case
  PendingReview --> PendingReview: defer / close / skip
  Reviewed --> [*]
```

- Reviewed applies only to the specific case.
- Defer/Skip leaves it pending for later.
- Neither action modifies Git MAIN, DB business rows, tuition, accounting transactions or WRITE permissions.
- No automatic replay, auto-merge or auto-publish of historical local DB state.
- Pending or invalid Recovery evidence alone does not deny startup, login, Start Editing, WRITE mutation or independently confirmed Finish Editing.
- Independent safety gates (Git identity/OID, DB integrity, SQLCipher/schema, permission, lease, preservation/backup requirements) remain fail-closed.

## 7. Data trust checkpoints

| Checkpoint | Must be established before |
|---|---|
| Correct configured Git repository and branch | Fetch/materialize |
| Authenticated remote identity and accepted MAIN OID | Treating remote data as authoritative |
| Preservation of previous DB/WAL/SHM/attachments | Destructive replacement |
| SQLCipher/key and artifact verification | Opening runtime DB |
| Physical schema and Alembic compatibility | Normal app startup / migration |
| Signed/authenticated offline receipt (if offline READ) | Offline READ |
| Exclusive remote lease and exact base OID | WRITE_ACTIVE |
| Verified remote CAS result | Reporting Finish Editing success |

## 8. State-machine implementation review checklist

- [ ] Locate actual enums/state holders in `platform/collaboration/`, `platform/sync/` and `app.py`.
- [ ] Confirm lease expiry, heartbeat, owner identity and retry behavior.
- [ ] Confirm ambiguous network timeout handling (unknown is not denied).
- [ ] Confirm state transitions after process crash and forced termination.
- [ ] Confirm Recovery notice does not reintroduce a READ-only latch.
- [ ] Confirm UI state is a projection of platform authority, not an authority source.
- [ ] Add transition tests for every failure edge before changing the protocol.
