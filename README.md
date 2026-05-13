# ContractorJobManagement
# CJM — Contractor Job Management

A React Native mobile application for contractors to manage jobs, notes, and site videos — with full offline-first support.

---

## 1. App Architecture

```
CJM/
├── src/
│   ├── api/                  # Axios client + typed API calls
│   │   ├── apiClient.ts      # Token injection, base URL, error normalisation
│   │   ├── apiConfig.ts      # API_BASE_URL constant
│   │   ├── authApi.ts        # register / login
│   │   └── jobsApi.ts        # jobs, notes, video CRUD
│   │
│   ├── context/
│   │   ├── AuthContext.tsx   # JWT token + user state, persisted via Keychain
│   │   └── SyncContext.tsx   # isOnline, isSyncing, syncJustCompleted, triggerSync
│   │
│   ├── navigation/
│   │   ├── types.ts          # AppParamList, AuthParamList
│   │   └── RootNavigator.tsx # Auth stack / App stack gating
│   │
│   ├── Screens/
│   │   ├── AuthScreens/      # SignIn, CreateAccount
│   │   └── App/              # Jobs, JobDetails, CreateJob, EditJob
│   │
│   ├── components/
│   │   └── EditableNoteCard  # Offline-aware note edit card
│   │
│   ├── storage/
│   │   └── offlineDb.ts      # AsyncStorage CRUD for jobs, notes, video queue
│   │
│   └── sync/
│       └── syncEngine.ts     # Ordered sync runner: jobs → notes → videos
│
└── App.tsx                   # AuthProvider > SyncProvider > NavigationContainer
```

**Stack:**
- React Native 0.85 / React 19 / TypeScript
- React Navigation (native-stack v7) for screen routing
- AsyncStorage for local persistence
- Keychain for secure token storage
- `@react-native-community/netinfo` for network state
- Axios with automatic token injection

**Provider hierarchy:**

```
AuthProvider           — user session, token
  └─ SyncProvider      — network state, sync orchestration
       └─ NavigationContainer
            └─ RootNavigator (Auth stack | App stack)
```

---

## 2. Local Storage Strategy

All data is stored in AsyncStorage under three fixed keys:

| Key | Contents |
|-----|----------|
| `CJM_OFFLINE_JOBS` | Array of `LocalJob` |
| `CJM_OFFLINE_NOTES` | Array of `LocalNote` |
| `CJM_OFFLINE_VIDEO_QUEUE` | Array of `LocalVideoQueueItem` |

### LocalJob

```ts
type LocalJob = {
  localId: string;       // client-generated, stable across app restarts
  _id: string | null;    // null until server assigns one
  clientJobId: string;   // idempotency key sent to server
  title: string;
  location: string;
  description: string;
  budget: number;
  createdAt: string;
  updatedAt: string;
  syncStatus: 'pending' | 'synced' | 'failed';
  isUpdate: boolean;     // true = edit of already-synced job
};
```

### Key design decisions

- **Dual-key pattern:** every record carries both `localId` (permanent, client) and `_id` (nullable, server). This lets child records (notes, video) reference a job before the server has assigned it an `_id`.
- **Server data is cached into AsyncStorage** via `cacheServerJobs` / `cacheServerNotes`. Upsert logic skips records whose `syncStatus !== 'synced'` so a pending local edit is never overwritten by a stale server response.
- **Server-origin records** use `_id` as their `localId` (they are immediately `synced`).
- No database library is used — AsyncStorage + typed helpers in `offlineDb.ts` is sufficient given the expected data volume for a single contractor account.

---

## 3. Sync Approach

### Trigger points

| Event | Action |
|-------|--------|
| App start (online) | `runSync()` once |
| Offline → Online transition | `runSync()` automatically |
| Pull-to-refresh (online) | `triggerSync()` + reload list |

There is **no manual sync button**. The `SyncContext` listens to `NetInfo.addEventListener` and fires `runSync` whenever `isConnected` transitions from `false` → `true`. A `syncInProgress` ref prevents concurrent runs.

### Sync order — `syncEngine.ts`

```
1. Jobs (creates then updates)
      ↓ propagates server _id to child notes and video queue entries
2. Notes (skipped if parent job still has no server _id)
      ↓ independent per-note, failure does not block siblings
3. Video uploads (skipped if parent job still has no server _id)
```

### Jobs sync

- **New job** (`isUpdate: false`, `_id: null`): calls `createJob`, stores the returned server `_id`, propagates it to all notes and video items that reference this `localId`.
- **Edited job** (`isUpdate: true`, `_id` present): calls `updateJob` with the known server `_id`.

### Notes sync

- **New note** (`isUpdate: false`): calls `addJobNote`. The `clientNoteId` field ensures the server can deduplicate if the same request is retried.
- **Edited note** (`isUpdate: true`): calls `updateJobNote`.
- Notes whose parent job has no server `_id` yet are **skipped** this pass and retried next time.

### Video sync

- Calls `uploadSiteVideo` (multipart form). Skipped if parent job has no server `_id`.
- One video slot per job — new selection replaces the previous queue entry for the same job.

---

## 4. Offline Scenario Handling

### Creating a job offline

1. Form is submitted → `saveLocalJob({ ..., syncStatus: 'pending' })`.
2. Jobs list immediately shows the new job with a yellow left-border and "Pending" badge.
3. On reconnect, SyncEngine creates it on the server, updates `_id` and `syncStatus: 'synced'`, propagates `_id` to any child notes.

### Editing a job offline

Same flow — `saveLocalJob({ ..., syncStatus: 'pending', isUpdate: true })`. The server-assigned `_id` is already known so no propagation step is needed.

### Adding a note offline

1. Note is saved to AsyncStorage as `pending` **before** any network call.
2. If online, API is attempted immediately in a `try/catch` — success marks it `synced`, failure leaves it `pending`.
3. If offline, a "Saved Offline" alert is shown; SyncEngine pushes it next time online.

### Editing a note offline

Same write-local-first pattern in `EditableNoteCard`:
1. `updateLocalNoteById(localId, { text, syncStatus: 'pending', isUpdate: true })` — written immediately.
2. API call attempted if online; failure is silent (SyncEngine retries).

### Viewing jobs / notes offline

- `JobsScreen.loadJobs` always reads local DB. When online it also calls the API, caches the response, then merges server + local pending records.
- `JobDetailsScreen.loadJobDetails` calls `cacheServerNotes` after a successful API response. Offline, it reads only local DB — all previously fetched notes are visible.

### Video offline

1. User selects a video → `saveVideoQueueItem({ syncStatus: 'pending' })`.
2. If online: upload is attempted immediately; on failure the queue item stays `pending`.
3. If offline: item queued, SyncEngine uploads on reconnect.
4. The selected video is played from its local URI until the server URL is available.

---

## 5. Failure and Retry Handling

| Failure type | Behaviour |
|---|---|
| Job create/update fails | `syncStatus → 'failed'`; red left-border + "Sync failed" badge on card |
| Note add/update fails | That note marked `'failed'`; other notes unaffected |
| Video upload fails | Queue item marked `'failed'`; retried on next sync pass |
| API call during background refresh (loadJobDetails) | Error silently swallowed; local cache shown |
| `isOnline` true but actual request fails | Write-local-first ensures data is already saved; silent catch leaves record `pending` |

**Retry cadence:** every offline → online transition triggers a full `runSync` pass, which re-attempts all `pending` and `failed` records. There is no exponential back-off or maximum retry count — items stay in the queue indefinitely until they succeed.

**Idempotency:** `clientJobId` and `clientNoteId` (client-generated UUIDs sent with every create request) allow the server to deduplicate if a timeout causes a retry of an already-processed request.

---

## 6. Known Limitations

1. **No conflict resolution.** If the same job is edited on two devices while offline, whichever syncs last wins. There is no merge strategy.

2. **AsyncStorage size cap.** React Native's AsyncStorage has a per-item default limit of ~6 MB on Android. Large datasets or many queued videos could approach this. A SQLite-backed store (e.g. WatermelonDB) would remove this constraint.

3. **No pagination.** `getJobs` fetches all jobs in one request. This will degrade as the job list grows.

4. **Video stored as URI reference, not blob.** The queue stores only the local URI. If the OS evicts the file (e.g. cache purge) before the upload succeeds, the upload will fail permanently.

5. **Single-user, single-device assumption.** The local DB is not namespaced per user. Logging in as a different user on the same device would mix their data.

6. **No background sync.** Sync only runs while the app is foregrounded. A job created offline and never reopened will not sync until the user opens the app while online.

7. **`failed` records require user awareness.** There is no in-app mechanism to manually retry a `failed` record — the user must wait for the next online transition.

---

## 7. What I Would Improve in a Production System

### Storage layer
Replace AsyncStorage with **WatermelonDB** (SQLite under the hood). It supports real queries, indexes, relations, and lazy loading — essential once data volume grows beyond a few hundred records.

### Conflict resolution
Add a **vector clock or last-write-wins with server timestamp** strategy. Expose a conflict UI so users can choose which version to keep when a true conflict is detected.

### Background sync
Use **react-native-background-fetch** or a headless JS task to run `runSync` periodically even when the app is backgrounded, so offline changes propagate without requiring the user to reopen the app.

### Retry with back-off
Replace the "retry on every online event" approach with **exponential back-off** (e.g. 5 s → 30 s → 5 min) for `failed` items to avoid hammering a struggling server.

### Pagination and infinite scroll
Replace the single `getJobs` call with a cursor-based paginated endpoint. Cache pages incrementally rather than replacing the full local list each time.

### Per-user data isolation
Namespace AsyncStorage keys by `userId` (e.g. `CJM_OFFLINE_JOBS_<userId>`) so multi-account devices don't bleed data between sessions.

### Video handling
Store video files in the app's **Documents directory** (not the camera roll or tmp cache) and record the stable file path rather than the picker URI. This prevents OS-level eviction before upload.

### Observability
Add structured logging (e.g. via **Sentry** breadcrumbs) for each sync event — what was synced, how long it took, what failed — so sync failures in the field are diagnosable without a device in hand.

### Optimistic UI for edits
Currently the edit form stays open until the local write completes. In production, close the form immediately on tap (the local write is fast) and show an unobtrusive error badge only if the eventual sync fails.

### E2E and integration tests
Add **Detox** (E2E) tests that simulate offline/online transitions and verify data survives across app restarts. Unit-test the sync engine with mocked AsyncStorage to cover ordering and failure propagation logic.
# ContractorJobManagement
