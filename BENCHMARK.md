# Benchmark

_Measured 2026-12-29 from the live, reachability-verified dataset. Regenerated daily._

How the major public-API lists actually hold up once **every link is checked**.
Working = the server responded; dead = DNS/connection failure, 5xx, or 404; unknown = timeout.
Per-source rows count an entry under every list it appears in, so they overlap; the merged row is
deduped. This table is produced by the same verification that builds the directory — reproducible,
not hand-curated.

| Source | APIs | ✅ working | ❌ dead | ❔ unknown | working rate | dead rate |
|---|---|---|---|---|---|---|
| public-apis-live (merged, deduped) | 5708 | 4146 | 338 | 1224 | 72.6% | 5.9% |
| APIs.guru | 2069 | 1232 | 179 | 658 | 59.5% | 8.7% |
| n0shake/Public-APIs | 480 | 352 | 29 | 99 | 73.3% | 6% |
| public-api-lists/public-api-lists | 837 | 691 | 29 | 117 | 82.6% | 3.5% |
| public-apis/public-apis | 2952 | 2396 | 117 | 439 | 81.2% | 4% |
