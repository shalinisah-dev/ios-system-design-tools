# iOS Local Storage

Companion notes and diagrams for the video *How to Nail iOS Local Storage in System Design Interviews*.

---

## 1. Choosing a Database

Name your default, explain why, and state the conditions that would make you switch.

- **Default for modern Swift apps: GRDB on top of SQLite in WAL mode.**
  - In traditional SQLite journaling, readers and writers can block each other, so a scrolling feed can stutter while background sync writes posts.
  - In **Write-Ahead Logging (WAL)** mode, new writes append to a separate `-wal` file first. You still have one writer at a time, but multiple UI readers can read concurrently without blocking. Keep read transactions short so the WAL file does not keep growing.
  - GRDB adds `DatabasePool` (concurrent readers + one writer), `ValueObservation` (live UI updates), migrations, and SQLite's built-in FTS5 text search.
- **When to use Core Data or SwiftData:** Apple-only apps where iCloud sync (`NSPersistentCloudKitContainer` / SwiftData CloudKit) is the plan. They support custom conflict merging and shared stores as well, though they add more coordination overhead than owning your SQL directly as queries get more complex.
- **When to use raw `sqlite3`:** Third-party iOS SDKs (analytics, payments) where you cannot ship external dependencies. Pulling GRDB into an SDK can cause version conflicts with a host app using an incompatible version of GRDB. `libsqlite3` already ships on every iPhone.

![SQLite WAL Mode](diagrams/01-sqlite-wal-mode.png)

![Database Decision Matrix](diagrams/02-database-decision.png)

---

## 2. Storing Media Files on iOS

Two rules cover most media storage decisions:

1. **Keep large files out of SQLite.** Full-resolution photos, videos, and PDFs (over ~100 KB) bloat the database file and slow down checkpoints. Save them on disk. Small thumbnails (5-15 KB) can live in a separate `attachments` table so scanning the main list table never pulls image bytes into memory.
   - Link SQLite rows to disk files by **`attachment_id`** (plus version and width if multiple sizes exist: `{attachment_id}_{version}_{width}.jpg`), not by remote CDN URLs. Signed URLs expire and cause unnecessary re-downloads.
2. **Choose the folder based on whether you can recreate the bytes.**
   - **`Library/Caches` (`URL.cachesDirectory`):** Downloaded remote media with a size cap (for example, 250-500 MB LRU). If iOS purges it under storage pressure, you can re-download.
   - **`Application Support/PendingUploads/`:** Un-uploaded files created by the user until the server confirms the upload. Never store these in `Caches`.

Because the file system and SQLite do not share a transaction, save media in order:
1. Write the file atomically (temp file, then move into place).
2. Insert the row in SQLite.
3. Periodically clean up orphaned files in the background after a short grace period.

![Media Storage on iOS](diagrams/03-media-storage-ios.png)

---

## 3. SQL Performance & Offline Search (FTS5)

Let the app's read/write workload shape the SQL design.

### Read-heavy workload (News Feed)
- Insert a fetched page (e.g., 30 posts) in **one transaction**, not 30 separate writes.
- Save your pagination cursor or `sync_token` in a small metadata table inside that **same SQLite transaction**, not in `UserDefaults`, so a crash between saves cannot leave posts and cursor out of sync.
- Add a composite index matching the UI sort order plus a unique `id` tie-breaker:
  ```sql
  CREATE INDEX idx_feed ON posts(feed_id, ranked_at DESC, id DESC);
  ```
  - **Column order:** Treat it like a phone book sorted by `(Last Name, First Name)`. Put the equality filter first (`feed_id`), then the sort columns.
  - **Why `id`:** If two posts share the same timestamp, paginating on timestamp alone can skip or duplicate a post on page 2.
- Only index what you query. Every index adds maintenance overhead on inserts, updates, and deletes. Always profile on real devices rather than guessing.

![News Feed SQL and Indexing](diagrams/04-news-feed-sql-indexing.png)

### Write-heavy workload & offline search (Notes Editor)
- Writing to SQLite on every keystroke hammers disk I/O, re-runs live queries, and drains battery.
- Keep active typing in memory, commit discrete actions (pin, delete) immediately, and **debounce saves to 1 second after typing stops with a 5-second ceiling** for continuous typing. Flush pending edits when leaving the editor or backgrounding (`scenePhase` + `beginBackgroundTask`).
- **Offline search with FTS5:** Avoid `LIKE '%term%'` scans across thousands of notes. Create a companion FTS5 virtual table (`notes_fts`) in your migration linked by `note_id`, and query with `MATCH 'gro*'`.
- **Defer search re-indexing:** Updating FTS5 on every typing save multiplies writes on long notes. Add a `fts_dirty` flag column on your main `notes` table, set it to `1` during normal saves, and copy updated text into `notes_fts` a few seconds later when the user pauses or closes the note.

![Notes Debounce and FTS5](diagrams/05-notes-debounce-fts5.png)

---

## 4. App Extensions & Cross-Process Writes

App extensions do not automatically need direct access to SQLite.

- **Widgets (~30 MB memory limit):** Write a small JSON snapshot to the App Group whenever data changes and call `WidgetCenter.shared.reloadTimelines`. Keep SQLite private to the main app.
- **Share Extensions:** Drop the shared item into a shared App Group inbox folder and dismiss. The main app imports it into its private SQLite database on next open.

Only put SQLite inside an App Group when an extension genuinely needs to query or edit live data (such as a Share Sheet with a searchable folder picker). Sharing one SQLite file across processes adds three requirements:
1. **Cross-process UI refresh:** GRDB's `ValueObservation` does not automatically detect writes from another process, so send an explicit refresh signal (e.g., Darwin notification).
2. **Lock contention:** Configure a short `busyTimeout` and handle `SQLITE_BUSY` retries.
3. **Background suspension (`0xdead10cc`):** iOS can terminate an app suspended while holding a lock in a shared container. Release locks cleanly on backgrounding (wire GRDB's suspend and resume notifications into your app lifecycle).

![App Extensions and Cross-Process Writes](diagrams/06-app-extensions-sqlite.png)

---

## 5. SQLite vs. Memory & Safe Migrations

Before persisting a field to SQLite, ask whether it needs to survive an app crash or is temporary UI state.

### Store raw data, not UI objects
Do not archive `NSAttributedString` into SQLite (even for a styled title). It ties you to Apple's format (harder to sync to Android/Web), bakes in current fonts and colors (breaks Dark Mode and Dynamic Type), and turns text into a binary blob you cannot search in SQL. Store plain text, Markdown, or JSON, and convert to `AttributedString` off `@MainActor` when displaying.

### Keep "currently syncing" in memory
Add a `sync_state` column defaulting new local edits to pending:
```sql
sync_state INTEGER NOT NULL DEFAULT 0
-- 0 = pending (retries stay 0)
-- 1 = synced
-- 2 = permanent_failure (needs user action)
```
Keep the set of currently uploading IDs in memory inside your sync manager instead of persisting `"syncing"` to SQLite. If iOS kills the app mid-upload, a persisted `"syncing"` row stays stuck forever, whereas keeping it in memory leaves the row `pending` on disk so it retries cleanly on next launch. (Background `URLSession` uploads that outlive the process are the exception: persist and reconcile those operation IDs.)

![SQLite vs Memory](diagrams/07-sqlite-vs-memory.png)

### Mutation queue vs. dirty flag
- **Mutation queue (separate table of ordered actions):** Use when every action must reach the server in order (chat messages, payments, email outbox). Attach a client message ID so retries deduplicate.
- **Dirty flag (`sync_state` on your existing table):** Use when only the latest state matters (profile bio, settings, notes). A partial index (`WHERE sync_state = 0`) keeps pending lookups small without an extra table. For offline deletes, keep a `deleted` flag on the row until the server confirms the delete.

### Handling the in-flight edit race
If the user makes a new edit while the previous upload is still in flight, blindly marking the row `synced` on `200 OK` drops the newer edit.

Fix it with a `local_version` integer column that increments on every save:
```sql
UPDATE notes
SET sync_state = 1
WHERE id = ? AND local_version = ?;
```
Send an idempotency key tied to that version (`{device_id}:{item_id}:{local_version}`) so retries after a dropped response do not create duplicates.

### Safe mobile migrations
- Always run migrations off the main thread behind a loading screen to avoid launch watchdog kills (`0x8badf00d`).
- Prefer additive columns with defaults over rewriting large tables.
- Version your content format (`v1` -> `v2`) so rows can upgrade lazily when opened.
- Test upgrades from older app versions, since users skip releases.

![Sync Queues and Safe Migrations](diagrams/08-sync-queues-migrations.png)
