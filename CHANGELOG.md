# Changelog

## 0.3.0

### Breaking
- `rank()` and the `RankOptions` / `RankEngine` types removed: the `/api/rank` endpoint no longer exists.

### Changed
- `search()`: `SearchOptions.engine` is deprecated and ignored (no longer sent); `SearchEngine` is now
  `string` so existing code still compiles. The service picks the search source itself.
