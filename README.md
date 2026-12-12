# daily-news-feeds

Data only. This public repository holds a signed snapshot of recent articles from public
news feeds, read by the owner's FreshRSS instance and exported by a Raspberry Pi. It is
force-pushed as a single orphan commit every 20 minutes, so it has no history.

- `snapshot.json`: recent feed items (schema `daily-news-feed-snapshot/1`).
- `snapshot.json.sig`: an SSH signature of `snapshot.json`, namespace
  `daily-news-feed-snapshot`, principal `daily-news-pi`.

The daily-news pipeline uses a snapshot only when the signature verifies against the key
pinned in its own `.pipeline/snapshot_signers`, and treats every field as untrusted feed
data. Nothing here is code, and nothing here should ever be executed.
