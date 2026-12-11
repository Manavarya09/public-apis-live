# Benchmark

_Measured 2026-12-11 from the live, reachability-verified dataset. Regenerated daily._

How the major public-API lists actually hold up once **every link is checked**.
Working = the server responded; dead = DNS/connection failure, 5xx, or 404; unknown = timeout.
Per-source rows count an entry under every list it appears in, so they overlap; the merged row is
deduped. This table is produced by the same verification that builds the directory — reproducible,
not hand-curated.

| Source | APIs | ✅ working | ❌ dead | ❔ unknown | working rate | dead rate |
|---|---|---|---|---|---|---|
| public-apis-live (merged, deduped) | 5465 | 3951 | 326 | 1188 | 72.3% | 6% |
| APIs.guru | 2069 | 1231 | 177 | 661 | 59.5% | 8.6% |
| n0shake/Public-APIs | 480 | 353 | 27 | 100 | 73.5% | 5.6% |
| public-api-lists/public-api-lists | 837 | 698 | 27 | 112 | 83.4% | 3.2% |
| public-apis/public-apis | 2708 | 2198 | 107 | 403 | 81.2% | 4% |
