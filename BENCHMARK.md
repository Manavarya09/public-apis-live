# Benchmark

_Measured 2026-12-17 from the live, reachability-verified dataset. Regenerated daily._

How the major public-API lists actually hold up once **every link is checked**.
Working = the server responded; dead = DNS/connection failure, 5xx, or 404; unknown = timeout.
Per-source rows count an entry under every list it appears in, so they overlap; the merged row is
deduped. This table is produced by the same verification that builds the directory — reproducible,
not hand-curated.

| Source | APIs | ✅ working | ❌ dead | ❔ unknown | working rate | dead rate |
|---|---|---|---|---|---|---|
| public-apis-live (merged, deduped) | 5555 | 4038 | 334 | 1183 | 72.7% | 6% |
| APIs.guru | 2069 | 1246 | 179 | 644 | 60.2% | 8.7% |
| n0shake/Public-APIs | 480 | 351 | 27 | 102 | 73.1% | 5.6% |
| public-api-lists/public-api-lists | 837 | 691 | 28 | 118 | 82.6% | 3.3% |
| public-apis/public-apis | 2799 | 2274 | 115 | 410 | 81.2% | 4.1% |
