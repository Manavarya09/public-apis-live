# Benchmark

_Measured 2026-12-23 from the live, reachability-verified dataset. Regenerated daily._

How the major public-API lists actually hold up once **every link is checked**.
Working = the server responded; dead = DNS/connection failure, 5xx, or 404; unknown = timeout.
Per-source rows count an entry under every list it appears in, so they overlap; the merged row is
deduped. This table is produced by the same verification that builds the directory — reproducible,
not hand-curated.

| Source | APIs | ✅ working | ❌ dead | ❔ unknown | working rate | dead rate |
|---|---|---|---|---|---|---|
| public-apis-live (merged, deduped) | 5635 | 4121 | 333 | 1181 | 73.1% | 5.9% |
| APIs.guru | 2069 | 1246 | 178 | 645 | 60.2% | 8.6% |
| n0shake/Public-APIs | 480 | 351 | 27 | 102 | 73.1% | 5.6% |
| public-api-lists/public-api-lists | 837 | 692 | 26 | 119 | 82.7% | 3.1% |
| public-apis/public-apis | 2879 | 2357 | 114 | 408 | 81.9% | 4% |
