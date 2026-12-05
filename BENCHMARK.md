# Benchmark

_Measured 2026-12-05 from the live, reachability-verified dataset. Regenerated daily._

How the major public-API lists actually hold up once **every link is checked**.
Working = the server responded; dead = DNS/connection failure, 5xx, or 404; unknown = timeout.
Per-source rows count an entry under every list it appears in, so they overlap; the merged row is
deduped. This table is produced by the same verification that builds the directory — reproducible,
not hand-curated.

| Source | APIs | ✅ working | ❌ dead | ❔ unknown | working rate | dead rate |
|---|---|---|---|---|---|---|
| public-apis-live (merged, deduped) | 5407 | 3902 | 329 | 1176 | 72.2% | 6.1% |
| APIs.guru | 2069 | 1238 | 179 | 652 | 59.8% | 8.7% |
| n0shake/Public-APIs | 480 | 356 | 26 | 98 | 74.2% | 5.4% |
| public-api-lists/public-api-lists | 837 | 691 | 30 | 116 | 82.6% | 3.6% |
| public-apis/public-apis | 2650 | 2144 | 109 | 397 | 80.9% | 4.1% |
