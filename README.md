# iOS System Design Tools

Working notes and diagrams from my YouTube videos on iOS system design.

## Storage

- [iOS Local Storage Notes](storage/ios-local-storage.md) — Companion notes and diagrams for *How to Nail iOS Local Storage in System Design Interviews*:
  1. Choosing a database (GRDB in WAL mode, Core Data / SwiftData, raw `sqlite3`)
  2. Storing media files on iOS (`Library/Caches` vs. `Application Support`)
  3. SQL performance for read-heavy feeds, write-heavy editors, and FTS5 search
  4. App extensions and cross-process SQLite access
  5. Durable disk state vs. in-memory state, dirty flags, and safe migrations

All diagrams from the video are in [`storage/diagrams/`](storage/diagrams/).
